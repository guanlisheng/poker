---
layout: page
title: Customer Stories
description: "Real-world deployment cases of Xigua Daping in poker venues: tournament display, multi-screen sync, and timer management."
permalink: /en/clients/
lang: en
---

The following cases come from real poker venues using Xigua Daping for tournament display and management.

{% assign cat = "合作案例" %}
{% assign posts = site.posts | where: "lang", "en" | sort: "date" | reverse %}

{% for post in posts %}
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
    <a href="{{ post.url | relative_url }}">Read more →</a>
  </p>
</article>
{% endfor %}

{% assign has_posts = false %}
{% for post in site.posts %}
  {% if post.lang == 'en' and post.categories contains cat %}{% assign has_posts = true %}{% break %}{% endif %}
{% endfor %}
{% unless has_posts %}
No customer stories yet. Check back later or contact us to share your experience.
{% endunless %}