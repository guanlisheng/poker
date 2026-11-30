---
layout: page
title: Product updates
description: Guides, feature notes and product news for Xigua Daping.
permalink: /en/blog/
---

# Product updates

Guides, feature notes and use cases that help you understand the product before a full deployment.

{% assign posts = site.posts | where: "lang", "en" | sort: "date" | reverse %}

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
There are no posts yet. Please check back later.
{% endif %}
