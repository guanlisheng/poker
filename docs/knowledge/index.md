---
layout: page
title: 知识中心
description: 德州扑克锦标赛基础知识：盲注结构、比赛安排、赛事设备与俱乐部运营。帮助赛事组织者和俱乐部运营者建立系统化的认知。
permalink: /knowledge/
---

# 知识中心

本专栏面向德州扑克赛事组织者和俱乐部运营者，提供实用、准确的基础知识文章。

我们不写扑克策略，也不追踪新闻。我们专注于帮助你在实际办赛过程中做出更清晰的判断。

每篇文章回答一个明确的问题，包含定义、术语解释、实际示例和常见误区。

---

{% assign knowledge_posts = site.posts | where_exp: "post", "post.url contains '/knowledge/'" | where_exp: "post", "post.lang != 'en'" | sort: "date" | reverse %}

<div class="knowledge-grid">

{% for post in knowledge_posts %}
<article class="knowledge-card">
  <h3>
    <a href="{{ post.url | relative_url }}">
      {{ post.title | escape }}
    </a>
  </h3>

  {% if post.description %}
  <p>{{ post.description | truncatewords: 40 }}</p>
  {% endif %}

  <div class="knowledge-card-meta">
    <time datetime="{{ post.date | date_to_xmlschema }}">
      {{ post.date | date: "%Y-%m-%d" }}
    </time>
    {% if post.tags.size > 0 %}
      {% for tag in post.tags %}
      <span class="tag">{{ tag | escape }}</span>
      {% endfor %}
    {% endif %}
  </div>
</article>
{% endfor %}

</div>

{% if knowledge_posts.size == 0 %}
目前还没有知识文章。请稍后再来查看。
{% endif %}

---

### 浏览更多

- [产品动态](/blog/) — 功能更新与案例分享
- [使用指南](/user-guide/) — 快速上手西瓜大屏
