---
layout: page
title: 客户案例
description: "西瓜大屏在真实扑克场馆的部署案例：赛事显示、多屏同步、计时管理的实际应用。"
permalink: /clients/
---

以下案例来自真实部署的扑克场馆，展示西瓜大屏在实际赛事环境中的使用情况。

{% assign cat = "合作案例" %}
{% assign posts = site.posts | sort: "date" | reverse %}

{% for post in posts %}
  {% if post.lang == 'en' or post.layout == 'knowledge' %}{% continue %}{% endif %}
  {% unless post.categories contains cat %}{% continue %}{% endunless %}
<article class="blog-entry">
  <h2>
    <a href="{{ post.url | relative_url }}">
      {{ post.title | escape }}
    </a>
  </h2>

  <p class="post-meta">
    <time datetime="{{ post.date | date_to_xmlschema }}">
      {{ post.date | date: "%Y-%m-%d" }}
    </time>

    {% for tag in post.tags %}
      <span class="tag">{{ tag | escape }}</span>
    {% endfor %}
  </p>

  {% if post.description %}
    <p>{{ post.description | escape }}</p>
  {% else %}
    <p>{{ post.excerpt | strip_html | normalize_whitespace | truncate: 180 }}</p>
  {% endif %}

  <p>
    <a href="{{ post.url | relative_url }}">阅读全文 →</a>
  </p>
</article>
{% endfor %}

{% assign has_posts = false %}
{% for post in site.posts %}
  {% if post.categories contains cat %}{% assign has_posts = true %}{% break %}{% endif %}
{% endfor %}
{% unless has_posts %}
暂无客户案例。部署后欢迎联系我们分享使用体验。
{% endunless %}