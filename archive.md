---
layout: page
title: Archive
permalink: /archive/
---

<p class="archive-intro">기록한 기술 노트를 날짜순으로 모아볼 수 있습니다.</p>

<nav class="archive-shortcuts" aria-label="아카이브 분류">
  <a href="{{ '/dates/' | relative_url }}">날짜별 보기</a>
  <a href="{{ '/categories/' | relative_url }}">카테고리별 보기</a>
  <a href="{{ '/tags/' | relative_url }}">태그별 보기</a>
</nav>

<h2>전체 게시글 <small>({{ site.posts.size }})</small></h2>

<ul class="post-list-by-taxonomy archive-post-list">
  {% for post in site.posts %}
    <li>
      <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
      &raquo;
      <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      {% if post.categories and post.categories.size > 0 %}
        <span class="archive-post-category">{{ post.categories | join: ", " }}</span>
      {% endif %}
    </li>
  {% endfor %}
</ul>
