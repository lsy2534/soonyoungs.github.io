---
layout: post
title: Kafka·Flink·Prometheus·Grafana로 실시간 파이프라인 로컬 환경 구축기 (WSL Docker)
date: 2026-12-03 17:00 +0900
last_modified_at: 2026-12-03 17:00:00 +0900
tags: [Kafka, Flink, Prometheus, Grafana, Docker, Data Pipeline, Monitoring, Troubleshooting]
categoie: [Data Engineering, Streaming]
topic: true
---

**Kafka 4.1 + Flink 2.2 + Prometheus + Grafana를 WSL Docker 위에 `docker compose` 한 번으로 띄우고, 부하 Producer로 초당 200~300건을 흘려 처리량·지연 지표를 보는 환경을 만들었다.** 버전 고르는 기준, 지표 심는 방법, 그리고 중간에 만난 에러들을 정리한다.

{: .message }

## 1. 목표와 전체 구성

목표는 두 가지였다.

- 실제 데이터가 들어오기 전에 **예상 유입량(초당 200~300건)을 흉내 내는 Producer**로 파이프라인을 미리 돌려 본다.
- Kafka → Flink 구간의 **처리량·지연·적체(lag)를 Prometheus 지표로 만들고 Grafana로 본다.**

```
 [부하 Producer] ──▶ [Kafka 4.1.2] ──▶ [Flink 2.2.1 Job] ──▶ [Kafka 결과 토픽]
      :7072 지표        :7071 지표          :9249 지표
          │                 │   [kafka-exporter :9308] ← 컨슈머 lag
          └─────────────────┴───────────┴──────▶ [Prometheus :9090] ──▶ [Grafana :3000]
```

모든 컨테이너는 `dp-net`이라는 고정된 Docker 네트워크에 붙어 있다. 그래서 컨테이너끼리는 `kafka:19092`, WSL·Windows에서는 `localhost:9092`로 접속한다.

| 서비스 | 역할 | 포트 |
|---|---|---|
| kafka | Kafka 4.1.2 (KRaft, ZooKeeper 없음) | 9092 |
| kafka-ui | 토픽·메시지 확인용 웹 화면 | 8080 |
| producer | 부하 Producer (Java) | 7072(지표) |
| flink-jobmanager / taskmanager | Flink 2.2.1, Job 자동 실행 | 8081(Web UI) |
| prometheus | 지표 수집 | 9090 |
| grafana | 대시보드 | 3000 |
| kafka-exporter | 컨슈머 lag 수집 | 9308 |
| jmx-agent-init, kafka-init | agent jar 다운로드·토픽 생성 후 종료 | - |

`jmx-agent-init`과 `kafka-init`은 할 일만 하고 끝나는 컨테이너다. `docker ps`에 안 보인다고 죽은 게 아니다. `docker compose ps -a`에서 `Exited (0)`이면 정상이다.

## 2. 버전 고르기

### Kafka 4.1.2

- Kafka 4.x는 ZooKeeper 없이 KRaft로만 동작한다.
- Kafka 4.0부터 **브로커는 Java 17**, 클라이언트는 Java 11 이상이 필요하다.
- 4.x 브로커는 2.1 이상 클라이언트를 지원하기 때문에, Flink Kafka 커넥터 3.4(Flink 1.20), 4.0(Flink 2.0), 5.0(Flink 2.1~2.2) 모두 붙을 수 있다.

### Flink 2.2.1 (2.3이 아니라)

작업 시점의 Flink 최신은 2.3이었다. 그런데 **Kafka 커넥터가 따라오지 못한 상태**였다. 다운로드 페이지 기준으로 Kafka Connector 5.0.0의 호환 버전은 2.1.x와 2.2.x였다. 새 커넥터 태그(5.1.0)는 있었지만 Maven 배포는 확인되지 않았다.

그래서 **Flink 2.2.1 + `flink-connector-kafka:5.0.0-2.2`** 조합으로 정했다.

> Flink는 본체와 커넥터의 릴리스 주기가 따로라서, 최신 본체를 고르기 전에 **쓸 커넥터가 그 버전을 지원하는지** 먼저 봐야 한다.

Docker 이미지는 Docker Hub에 명시된 `flink:2.2.1-java21` 태그를 썼다.

## 3. 부하 Producer

Java + `kafka-clients`로 만든 간단한 Producer다. 핵심은 **일정한 속도로 보내기**다.

- `rate.min ~ rate.max`(200~300) 사이에서 목표 TPS를 뽑고 **10초마다 다시 뽑는다.** 실제 유입량이 출렁이는 모습을 흉내 내기 위해서다.
- 전송 간격을 `1초 / 목표 TPS`로 나눠 **나노초 단위로 균등하게** 보낸다. 한꺼번에 몰아서 보내지 않는다.
- 많이 뒤처지면(GC 등) 따라잡으려고 폭주하지 않도록 기준 시각을 다시 잡는다.
- `docker stop`(SIGTERM)을 받으면 남은 메시지를 `flush()`한 뒤 종료한다.
- 설정은 `-D` 옵션 > 환경변수 > 설정 파일 순으로 덮어쓴다. compose의 `environment`만 고치면 된다.

```java
long intervalNs = 1_000_000_000L / currentTargetRate;
...
long wait = nextSendNs - System.nanoTime();
if (wait > 0) { LockSupport.parkNanos(wait); continue; }
producer.send(record, callback);
nextSendNs += intervalNs;
```

## 4. Kafka 지표를 Prometheus로: JMX Exporter

Kafka는 지표를 **JMX로만** 내보낸다. 그래서 Prometheus가 바로 읽지 못한다. 그 사이를 이어 주는 게 **Prometheus JMX Exporter**다. Java agent로 브로커 JVM에 붙이는 방식을 권장한다.

```yaml
kafka:
  environment:
    KAFKA_OPTS: "-javaagent:/opt/jmx/jmx_prometheus_javaagent.jar=7071:/opt/jmx-config/kafka-broker.yml"
```

- agent jar는 `jmx-agent-init` 컨테이너가 GitHub 릴리스에서 받아 공유 볼륨에 넣어 둔다.
- 변환 규칙(yml)에서 `BrokerTopicMetrics`(토픽별 유입량), `RequestMetrics`(요청 처리 시간), `ReplicaManager` 등을 골라 Prometheus 이름으로 바꾼다.
- Producer JVM에도 같은 agent를 붙였다(7072). 앱 자체 지표(목표 TPS, 전송·ACK·실패 누적)는 MBean으로 등록해서 같이 나가게 했다.

컨슈머 lag은 브로커 JMX만으로 보기 어렵다. 그래서 `kafka-exporter`를 따로 붙였다.

### 주의 1: `KAFKA_OPTS`는 CLI 도구에도 붙는다

`KAFKA_OPTS`에 agent를 넣으면, 같은 컨테이너에서 `kafka-topics.sh` 같은 CLI를 돌릴 때도 agent가 같은 포트(7071)로 또 뜨려다 실패한다. CLI를 쓸 때는 비워야 한다.

```bash
docker exec -e KAFKA_OPTS= kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:19092 --list
```

healthcheck 명령도 같은 이유로 `KAFKA_OPTS= ` 를 앞에 붙였다.

### 주의 2: kafka-exporter의 기본 프로토콜 버전

`danielqsj/kafka-exporter`는 `--kafka.version` 기본값이 오래된 버전이다. Kafka 4.0은 구 프로토콜을 제거했기 때문에, `--kafka.version=3.6.0`처럼 명시해 주었다.

## 5. Grafana: 데이터 소스와 대시보드를 파일로

Grafana는 지표를 직접 모으지 않는다. **Prometheus에 쌓인 지표를 PromQL로 조회해 그리는 화면**이다. 그래서 흐름은 다음과 같다.

1. 지표를 노출한다 (exporter, agent, Flink 리포터).
2. Prometheus가 수집한다.
3. Grafana에 Prometheus 데이터 소스를 등록한다.
4. 패널 하나에 PromQL 하나를 넣는다.

3·4번을 화면에서 하면 컨테이너를 새로 띄울 때마다 다시 해야 한다. 그래서 **프로비저닝(provisioning) 파일**로 넣었다.

```yaml
# provisioning/datasources/prometheus.yml
apiVersion: 1
datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    url: http://prometheus:9090
    isDefault: true
```

대시보드 JSON은 손으로 쓰기 길어서 **Python 스크립트로 생성**했다. 패널을 고칠 땐 스크립트를 고치고 다시 실행하면, Grafana가 30초 안에 반영한다.

자주 쓴 PromQL은 이 정도다.

```promql
# Producer 목표 vs 실제 ACK TPS
load_producer_target_rate
rate(load_producer_acked_total[1m])

# 브로커 기준 토픽별 유입 TPS
sum by (topic) (rate(kafka_server_brokertopicmetrics_messagesinpersec_total[1m]))

# Flink 컨슈머 lag
sum by (consumergroup) (kafka_consumergroup_lag)
```

PromQL 검증은 Prometheus 바이너리를 받아, 실제 JMX Exporter와 가짜 MBean을 띄운 테스트 환경에 대시보드 쿼리를 전부 실행해 보는 방식으로 했다. 이때 **정규식 이스케이프 실수**(`\\.`)를 하나 잡았다. JSON 안에 PromQL 문자열을 넣을 때 역슬래시가 두 번 풀리는 것을 조심해야 한다.

## 6. Flink Job

Java DataStream API로 작성했다. 처리 단계는 네 개다.

```
raw 토픽 ─▶ ① 파싱·검증 ─┬─▶ (불량) ─────────────────────▶ dlq 토픽
                        └─▶ 워터마크 ─▶ ② 중복 제거 ─┬─▶ clean 토픽
                                                    ├─▶ ③ 1분 집계 ─▶ agg 토픽
                                                    └─▶ ④ 상태 변화 감지 ─▶ alert 토픽
```

- **① 파싱·검증**: 규격에 맞지 않는 메시지는 버리지 않고 **사유를 붙여 DLQ 토픽**으로 보낸다. 사유별 카운터를 지표로 남긴다.
- **② 중복 제거**: 키별로 시퀀스 번호를 보고 재전송된 메시지를 거른다. (아래 트러블슈팅 참고)
- **③ 1분 집계**: event time 기준 텀블링 윈도. 워터마크 지연 5초를 준다.
- **④ 상태 변화 감지**: 상태가 **바뀔 때만** 이벤트를 낸다. 같은 상태가 이어지는 동안 알림이 폭주하지 않게 하기 위해서다.
- 결과는 **Kafka Sink 하나**로 보낸다. 레코드마다 토픽을 지정해서 여러 결과 토픽에 나눠 쓴다.
- 전송 보장은 `AT_LEAST_ONCE`로 두었다. 재처리 때 중복이 생길 수 있으니 하류에서 중복을 거르는 전제다.

### Docker로 띄우기: Application 모드

Job jar를 Flink 이미지에 넣고, JobManager를 `standalone-job` 명령으로 띄우면 컨테이너가 뜨면서 Job도 자동으로 시작된다.

```yaml
flink-jobmanager:
  command: standalone-job --job-classname com.example.PipelineJob
  environment:
    FLINK_PROPERTIES: |
      jobmanager.rpc.address: flink-jobmanager
      execution.checkpointing.dir: file:///flink-data/checkpoints
      state.backend.type: hashmap
      metrics.reporter.prom.factory.class: org.apache.flink.metrics.prometheus.PrometheusReporterFactory
      metrics.reporter.prom.port: 9249
```

- Flink 2.x는 설정 키 이름이 바뀐 게 있다. 예를 들어 체크포인트 경로는 `execution.checkpointing.dir`이다. 이번엔 실제 jar에서 키 이름을 꺼내 확인하고 썼다.
- Prometheus 리포터는 배포판 `plugins/metrics-prometheus`에 기본으로 들어 있다. 설정만 켜면 된다.
- 이미지의 `docker-entrypoint.sh`는 `FLINK_PROPERTIES`를 한 줄씩 `키: 값`으로 읽고 **공백을 지운다.** 그래서 값에 공백을 넣으면 안 된다.

### 로컬 검증

PyPI의 `apache-flink-libraries` 패키지 안에 Flink 배포판 jar가 들어 있다. 그걸로 **로컬 MiniCluster에서 Job 로직을 실제로 돌려 볼 수 있었다.** 정상·중복·불량 데이터를 섞어 넣고 건수를 맞춰 봤다.

| 항목 | 기대 | 결과 |
|---|---|---|
| 중복 200건 | 모두 제거 | 모두 제거 |
| 불량 7종 | DLQ 7건, 사유 정확 | 일치 |
| 윈도 집계 합계 | clean 건수와 같음 | 일치 |
| 상태 변화 시나리오 | 5건 감지 | 일치 |

## 7. 트러블슈팅

### 7.1 컨테이너 이름 충돌

```
Conflict. The container name "/kafka" is already in use
```

compose 프로젝트 이름(`name:`)을 바꾸고 다시 띄웠더니, 예전 프로젝트로 만든 `kafka` 컨테이너와 이름이 겹쳤다. `container_name`을 고정해 두면 프로젝트가 달라도 이름은 하나만 쓸 수 있다. 예전 컨테이너를 지우고 다시 올려서 해결했다.

### 7.2 중복 제거가 정상 데이터를 버림

처음엔 "지금까지 본 최대 시퀀스 이하면 중복"이라는 단순한 규칙을 썼다. 로컬 테스트에서 **정상 데이터 약 3,000건이 중복으로 버려졌다.** 같은 키의 데이터가 병렬 경로로 갈라지면서 순서가 조금 섞였기 때문이다.

Kafka에서는 같은 키가 같은 파티션으로 들어와 순서가 지켜지지만, 이 규칙은 순서가 조금만 틀어져도 깨진다. 그래서 TCP나 IPsec의 재전송 방지 창처럼 **최대값 + 그 아래 1,024개를 비트맵으로 기억하는 방식**으로 바꿨다.

- 처음 보는 번호면 순서가 바뀌어 와도 통과
- 이미 본 번호면 중복
- 창보다 훨씬 오래된 번호는 판단할 수 없으니 버리고 따로 센다

무작위로 순서를 섞은 108만 건을 `HashSet` 기준과 대조해서 불일치 0건을 확인했다.

### 7.3 Prometheus 라벨에서 한글이 `_____`로

Flink 연산자 이름을 한글(`① 파싱·검증`)로 붙였다. 그랬더니 Prometheus 라벨 `operator_name`에서 전부 `_`로 바뀌어 **어느 단계인지 구분할 수 없었다.** 연산자 이름은 영문(`parse-validate`, `dedup` …)으로 두는 게 좋다.

### 7.4 `package org.slf4j does not exist`

로컬에서는 Flink 배포판 jar(slf4j 포함)로 컴파일해서 몰랐다. Maven 빌드에서는 Flink 2.x 의존성이 slf4j를 끌어오지 않아 에러가 났다. 런타임엔 배포판에 있으니 `provided`로 추가했다.

```xml
<dependency>
  <groupId>org.slf4j</groupId>
  <artifactId>slf4j-api</artifactId>
  <version>1.7.36</version>
  <scope>provided</scope>
</dependency>
```

### 7.5 `mkdir: cannot create directory '/flink-data': Permission denied`

Flink 공식 이미지의 Dockerfile은 마지막에 `USER flink`로 바뀐다. 그래서 그 위에 쌓는 `RUN`은 일반 사용자 권한으로 돈다. 필요한 순간만 root로 바꿨다가 되돌렸다.

```dockerfile
USER root
RUN mkdir -p /flink-data/checkpoints && chown -R flink:flink /flink-data
USER flink
```

### 7.6 TPS 그래프가 1분에 걸쳐 비스듬히 떨어짐

브로커가 느려진 건지, Producer가 느려진 건지 헷갈렸다. 판단 근거는 이랬다.

- **ACK 지연과 실패율은 그대로**였다 → 브로커 문제가 아니다.
- **Producer 전송, ACK, 브로커 유입이 같이** 떨어졌다 → 실제로 전송이 멈췄다.
- 비스듬한 기울기는 `rate(...[1m])`가 **최근 1분 평균**이어서 생긴다. 전송이 뚝 끊겨도 그래프는 1분에 걸쳐 내려간다.

이번엔 메모리가 부족한 상황에서 Producer 컨테이너가 재시작된 것으로 보였다. `docker inspect`의 `OOMKilled`, `RestartCount`로 확인할 수 있다.

### 7.7 lag이 톱니 모양

Flink Kafka Source는 **체크포인트가 끝날 때** offset을 커밋한다. 체크포인트가 10초 간격이면 lag이 10초 동안 쌓였다가 커밋 순간 뚝 떨어진다. 톱니의 **바닥이 계속 올라가지 않으면** 정상이다.

### 7.8 메모리와 디스크

- Flink JM·TM, Kafka, Kafka UI 등을 합치면 5GB 안팎이다. WSL은 기본적으로 호스트 메모리의 절반까지만 쓴다. 부족하면 `.wslconfig`로 늘리거나 각 컨테이너 메모리를 줄인다.
- 초당 수백 건이라도 **하루 만에 토픽 용량이 10GB를 넘었다.** Kafka 기본 보관 기간은 7일이다. 테스트 환경은 보관 기간을 줄여 두는 게 좋다.
- WSL은 디스크를 `ext4.vhdx` 하나로 쓴다. 안에서 지워도 Windows 쪽 파일 크기는 줄지 않는다. 공간을 되찾으려면 `wsl --shutdown` 후 가상 디스크를 압축해야 한다.
- 실행 중인 Kafka의 로그 디렉터리를 손으로 지우면 안 된다. 보관 기간(`retention.ms`)을 줄이거나 컨테이너를 새로 만드는 방식으로 지운다.

## 8. 같이 정리한 개념

### 메트릭 · 로그 · 트레이스

| | 메트릭 | 로그 | 트레이스 |
|---|---|---|---|
| 한마디로 | 숫자의 시간 흐름 | 사건 기록 한 줄 | 요청 하나가 지나간 경로 |
| 답하는 질문 | 얼마나? | 왜? | 어디서? |
| 도구 | Prometheus, Grafana | Loki, Elasticsearch | Jaeger, Tempo, OpenTelemetry |

보통 메트릭으로 이상을 감지하고, 트레이스로 단계를 좁히고, 로그로 원인을 확인한다.

### p50 / p95 / p99

지연을 빠른 순으로 줄 세웠을 때 50%, 95%, 99% 지점의 값이다. 평균은 가끔 튀는 느린 건을 가린다. 세 선을 함께 그리면 문제를 구분할 수 있다.

- 셋이 다 오른다 → 전체가 느려졌다.
- p99만 튄다 → 일부만 늦다 (특정 파티션, GC, 체크포인트 등).

목표를 정할 때도 "평균 1초" 대신 "p95 1초, p99 3초"처럼 잡는다.

### Hot 서빙 저장소

- **Hot**: 최근 데이터, 자주 조회, 빨라야 함. (Warm은 가끔 조회, Cold는 장기 보관)
- **Serving**: 처리 층(Kafka·Flink)이 만든 결과를 대시보드·API에 내주는 층

조회 형태에 따라 후보가 갈린다. 키로 최신값을 볼 땐 Redis, 최근 구간 집계는 ClickHouse·Pinot·Druid, 시계열 그래프는 TimescaleDB·InfluxDB 등이다.

### Airflow와 Trino의 자리

- **Airflow**는 배치 오케스트레이터다. Hot → Cold 주기 적재, 일 단위 집계, 재처리를 맡는다. Hot 저장소의 TTL보다 먼저 돌아야 하고, 늦게 도착하는 데이터를 고려해 여유를 두고 실행한다. 파티션을 덮어쓰는 방식으로 다시 돌려도 같은 결과가 나오게 만든다.
- **Trino**는 데이터를 저장하지 않는 분산 SQL 엔진이다. Cold 저장소(S3 + Iceberg 등)나 여러 DB를 SQL 한 문장으로 조회할 때 쓴다. 응답은 초 단위라 실시간 서빙용은 아니다.

### Kafka + Keycloak 인증

1. **Kafka 기본 SASL/OAUTHBEARER**: Keycloak 토큰을 JWKS로 검증하고, 권한은 Kafka ACL로 관리한다. Kafka 4.x부터는 토큰·JWKS 주소를 JVM 시스템 속성 `org.apache.kafka.sasl.oauthbearer.allowed.urls`로 허용해야 한다.
2. **Strimzi kafka-oauth**: Keycloak Authorization Services로 토픽 권한까지 Keycloak에서 관리한다.
3. **UI 로그인만**: Kafka UI·Grafana만 OAuth2 로그인을 붙인다.

권한을 Keycloak 한 곳에서 관리할 필요가 없다면 1번부터 시작하는 게 단순하다.

## 9. 남은 과제

- Hot 서빙 저장소 선택과 Flink Sink 연결
- 처리 지연 목표(SLO)를 정하고 Grafana 임계선·알람 설정
- Kafka 보관 기간과 컨테이너 메모리 조정
- Keycloak 인증 적용 방식 결정
- 운영 서버(RHEL 계열) 이전 시 SELinux 볼륨 라벨(`:z`), 방화벽 정리

## 마무리

이번 작업에서 가장 도움이 된 건 **"돌려 보고 숫자로 확인하기"**였다. 버전 호환표, 설정 키 이름, PromQL, 중복 제거 로직은 모두 문서만 보고 넘어갔으면 틀렸을 것들이다. 실제 jar와 바이너리로 한 번씩 돌려 보면서 잡았다. 다음엔 Hot 저장소를 붙여서 마지막 구간까지 지연을 재 보는 게 목표다.
