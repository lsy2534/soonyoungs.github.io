---
layout: post
title: 노트북 3대로 k3s 쿠버네티스 클러스터 만들고 카프카 올리기
date: 2026-12-07 11:50 +0900
last_modified_at: 2026-12-07 11:50:00 +0900
tags: [Kubernetes, k3s, Kafka, Strimzi, Headlamp, AlmaLinux, Troubleshooting]
categoie: [Kubernetes, Infra]
topic: true
---

**노트북 3대로 k3s 쿠버네티스 클러스터를 만들고, 그 위에 카프카까지 올려 메시지를 주고받는 데 성공했다.** 이 글은 그 과정 중 쿠버네티스 부분만 정리한 기록이다.

{: .message }

## 들어가며

| 항목 | 내용 |
| --- | --- |
| 노드 구성 | 마스터 1대(node1) + 워커 2대(node2, node3) |
| OS | AlmaLinux 9.9 |
| 쿠버네티스 배포판 | k3s v1.37.3+k3s1 |
| 웹 UI | Headlamp |
| 메시징 | Strimzi 오퍼레이터로 배포한 카프카(KRaft 모드) |

OS 설치, Wi-Fi와 IP 설정 같은 네트워크 준비 과정은 이 글에서 다루지 않는다. 각 노트북의 호스트 이름은 서로 다르게(node1~3) 지정해 두었고, 연습용이라 방화벽(firewalld)은 꺼 두었다.

## 마스터와 워커

마스터는 클러스터를 관리하고, 워커는 실제 애플리케이션(Pod)을 실행한다.

```
node1 · 마스터 (control-plane)
├─ API 서버
├─ 스케줄러
├─ 컨트롤러 매니저
└─ etcd (클러스터 정보 저장)
      │
      │  Pod 배치 지시 ↓    ↑ 상태 보고
      │
      ├── node2 · 워커 : kubelet, containerd, kube-proxy → [Pod] [Pod] [Pod]
      └── node3 · 워커 : kubelet, containerd, kube-proxy → [Pod] [Pod]
```

마스터가 Pod 배치를 지시하면 워커의 kubelet이 containerd로 컨테이너를 띄우고 상태를 보고한다. kubectl 명령은 마스터에서 실행하고, 워커에 직접 접속해서 할 일은 거의 없다.

마스터와 워커를 나누는 이유는 다음과 같다.

| 이유 | 설명 |
| --- | --- |
| 안정성 | 앱이 자원을 다 써도 관리 기능은 영향을 받지 않는다 |
| 장애 격리 | 워커 1대가 죽으면 마스터가 Pod를 다른 워커로 옮긴다 |
| 보안 | 클러스터 정보와 Secret이 담긴 etcd를 앱과 분리한다 |
| 확장성 | 부하가 늘면 워커만 추가하면 된다 |

## 1. k3s 마스터 설치

k3s는 설치 스크립트 한 줄로 마스터(server)가 설치된다. node1에서 root로 실행했다.

```bash
curl -sfL https://get.k3s.io | sh -
```

설치가 끝나면 노드 상태를 확인한다.

```bash
kubectl get nodes
```

```
NAME    STATUS   ROLES           AGE    VERSION
node1   Ready    control-plane   110s   v1.37.3+k3s1
```

ROLES에 `master`가 아니라 `control-plane`으로 표시된다. 쿠버네티스가 용어를 `master`에서 `control-plane`으로 바꾸면서 최신 버전에서는 `master` 라벨이 빠졌다. 즉 `control-plane`이 마스터다.

## 2. 일반 사용자로 kubectl 쓰기

일반 계정으로 `kubectl`을 실행하면 권한 에러가 난다. k3s의 설정 파일 `/etc/rancher/k3s/k3s.yaml`은 root만 읽을 수 있기 때문이다.

```
error: error loading config file "/etc/rancher/k3s/k3s.yaml": open /etc/rancher/k3s/k3s.yaml: permission denied
```

매번 `sudo`를 붙여도 되지만, 설정 파일을 내 계정으로 복사해 두면 이후로는 `sudo` 없이 쓸 수 있다.

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

## 3. 워커 노드 붙이기

워커는 마스터의 IP와 조인 토큰만 있으면 한 줄로 붙는다. 먼저 마스터(node1)에서 두 값을 확인한다.

```bash
ip -4 addr show wlo1                              # 마스터 IP
sudo cat /var/lib/rancher/k3s/server/node-token   # 조인 토큰
```

워커(node2, node3)에서는 에이전트로 설치한다.

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<마스터IP>:6443 K3S_TOKEN=<토큰> sh -
```

마스터에서 `kubectl get nodes`를 실행해 노드 3개가 모두 `Ready`이면 클러스터 구성이 끝난다.

## 4. k3s 마스터는 워커 역할도 한다

k3s 마스터는 관리 기능과 함께 kubelet, containerd도 설치되기 때문에 기본적으로 일반 Pod도 실행한다. 그래서 워커 없이 마스터 1대만 있어도 바로 연습할 수 있다. 어느 노드에서 Pod가 도는지는 아래 명령으로 확인한다.

```bash
kubectl get pods -A -o wide
```

| 배포판 | 마스터에 일반 Pod 배치 |
| --- | --- |
| k3s | 기본으로 허용 (작은 환경용) |
| kubeadm | Taint가 걸려 있어 기본으로 막힘 |

마스터를 관리 전용으로 쓰려면 워커를 붙인 뒤 Taint를 건다. 워커가 없을 때 걸면 새 Pod가 갈 곳이 없어 `Pending`에 멈춘다.

```bash
# 마스터에 새 Pod 배치 금지
kubectl taint nodes node1 node-role.kubernetes.io/control-plane:NoSchedule

# 되돌리기 (끝에 -)
kubectl taint nodes node1 node-role.kubernetes.io/control-plane:NoSchedule-
```

## 5. 워커 자원 관리

워커의 CPU, 메모리도 마스터가 파악하고 관리한다. 흐름은 네 단계다.

1. **보고**: 각 노드의 kubelet이 자원 상태를 마스터에 계속 보고한다.
2. **배치**: 스케줄러가 남은 자원을 보고 Pod를 놓을 노드를 고른다.
3. **제한**: 노드가 Pod별 한도를 넘지 않게 막는다(cgroups).
4. **축출**: 메모리나 디스크가 부족하면 우선순위가 낮은 Pod부터 내보낸다(Eviction).

Pod에는 `requests`(최소 보장, 배치 기준)와 `limits`(최대 한도)를 지정한다.

```yaml
resources:
  requests:
    cpu: "250m"      # 0.25코어
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

CPU가 한도를 넘으면 속도가 느려지고, 메모리가 한도를 넘으면 Pod가 강제 종료(OOMKilled)된다. `requests`를 비워 두면 스케줄러가 자원을 계산하지 못해 한 노드에 Pod가 몰릴 수 있다.

```bash
kubectl top nodes             # 노드별 실제 사용량 (k3s는 metrics-server 기본 포함)
kubectl top pods -A           # Pod별 사용량
kubectl describe node node2   # 전체 용량, 할당 가능량, 예약된 양
```

## 6. 웹 UI: Headlamp

클러스터 상태를 웹에서 보기 위해 Headlamp를 설치했다. 예전에 많이 쓰던 Kubernetes Dashboard는 2026년 1월 아카이브되어 더 이상 유지보수되지 않고, 쿠버네티스 SIG UI는 후속으로 Headlamp를 권장한다([Kubernetes 공식 블로그](https://kubernetes.io/blog/2026/06/01/dashboard-to-headlamp/)).

1. 설치

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/headlamp/main/kubernetes-headlamp.yaml
```

2. 외부 접속용 NodePort로 변경 후 포트 확인

```bash
kubectl -n kube-system patch svc headlamp -p '{"spec":{"type":"NodePort"}}'
kubectl -n kube-system get svc headlamp   # 80:3xxxx/TCP 의 3xxxx
```

3. 로그인 토큰 발급 (연습용 관리자 권한)

```bash
kubectl -n kube-system create serviceaccount headlamp-admin
kubectl create clusterrolebinding headlamp-admin \
  --clusterrole=cluster-admin --serviceaccount=kube-system:headlamp-admin
kubectl -n kube-system create token headlamp-admin --duration=24h
```

4. 브라우저에서 `http://<마스터IP>:3xxxx`로 접속해 토큰을 입력한다.

cluster-admin 토큰은 클러스터의 모든 권한을 가지므로 연습용으로만 쓰고 외부에 노출하지 않는다.

## 7. Strimzi로 카프카 배포

쿠버네티스에서는 특정 노드에 직접 설치하지 않고 클러스터에 배포하면 스케줄러가 노드를 고른다. 카프카는 전용 오퍼레이터인 Strimzi를 썼다([Strimzi 퀵스타트](https://strimzi.io/quickstarts/)). 최신 카프카는 ZooKeeper 없이 KRaft 모드로 동작한다.

```bash
# 1) 오퍼레이터 설치
kubectl create namespace kafka
kubectl create -f 'https://strimzi.io/install/latest?namespace=kafka' -n kafka

# 2) 단일 노드 카프카 클러스터 생성
kubectl apply -f https://strimzi.io/examples/latest/kafka/kafka-single-node.yaml -n kafka

# 3) 준비 대기
kubectl wait kafka/my-cluster --for=condition=Ready --timeout=300s -n kafka
kubectl get pods -n kafka
```

터미널 2개를 열어 메시지를 주고받아 확인한다. 보내기 쪽에 입력한 글자가 받기 쪽에 나오면 성공이다.

```bash
# 보내기 (Producer)
kubectl -n kafka run kafka-producer -ti --image=quay.io/strimzi/kafka:1.3.1-kafka-4.3.2 --rm=true --restart=Never -- bin/kafka-console-producer.sh --bootstrap-server my-cluster-kafka-bootstrap:9092 --topic my-topic

# 받기 (Consumer)
kubectl -n kafka run kafka-consumer -ti --image=quay.io/strimzi/kafka:1.3.1-kafka-4.3.2 --rm=true --restart=Never -- bin/kafka-console-consumer.sh --bootstrap-server my-cluster-kafka-bootstrap:9092 --topic my-topic --from-beginning
```

카프카는 메모리를 2GB 이상 쓰므로 `kubectl top nodes`로 여유를 확인한다. 저장소는 k3s에 기본 포함된 local-path를 사용한다.

## 마치며

k3s 덕분에 설치 자체는 명령어 몇 줄로 끝났고, 오히려 권한(kubeconfig)이나 용어(control-plane) 같은 작은 차이에서 시간을 썼다. 다음에는 워커 1대를 꺼서 Pod가 다른 노드로 옮겨지는지 확인하고, 브로커 3개로 복제하는 카프카 구성을 해 볼 계획이다.

## 참고

- [From Kubernetes Dashboard to Headlamp](https://kubernetes.io/blog/2026/06/01/dashboard-to-headlamp/)
- [Strimzi Quickstarts](https://strimzi.io/quickstarts/)
- [k3s 설치 스크립트](https://get.k3s.io)
