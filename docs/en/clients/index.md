---
layout: page
title: Customer Stories
description: "Real-world deployment cases of Xigua Daping in poker venues: tournament display, multi-screen sync, and timer management."
permalink: /en/clients/
lang: en
case_category: 合作案例
---

The following cases come from real poker venues using Xigua Daping for tournament display and management.

{% assign en_posts = site.posts | where: "lang", "en" %}
{% assign posts = en_posts | where_exp: "post", "post.categories[0] == page.case_category" | sort: "date" | reverse %}

{% for post in posts %}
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
    <a href="{{ post.url | relative_url }}">Read more →</a>
  </p>
</article>
{% endfor %}

{% if posts.size == 0 %}
No customer stories yet. Check back later or contact us to share your experience.
{% endif %}