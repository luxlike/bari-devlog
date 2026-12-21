---
title: "보관함"
permalink: /archive/
author_profile: true
---

달마다 모은 개발일지입니다. 주제로 찾으려면 [태그]({{ '/tags/' | relative_url }})를 보세요.

{% assign months = site.posts | group_by_exp: "post", "post.date | date: '%Y년 %-m월'" %}
{% for month in months %}
<h2 id="{{ month.items.first.date | date: '%Y-%m' }}">{{ month.name }} <small>({{ month.size }}편)</small></h2>
<ul>
{% for post in month.items %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
{% endfor %}
