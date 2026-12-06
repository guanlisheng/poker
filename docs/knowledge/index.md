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

## 速查表

以下 One Sheet 是单页速查文档，适合打印后带到现场使用。

### 德州扑克基础知识 · Poker Basics

<div class="knowledge-grid knowledge-onesheet-grid">

{% assign all_sheets = site.posts %}
{% for post in all_sheets %}
{% if post.lang != 'en' and post.tags contains "基础知识" and post.url contains "/knowledge/" %}
<article class="knowledge-card knowledge-onesheet-card">
  <span class="knowledge-onesheet-badge">ONE SHEET</span>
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
{% endif %}
{% endfor %}

{% assign basics_count = 0 %}
{% for post in all_sheets %}{% if post.lang != 'en' and post.tags contains "基础知识" and post.url contains "/knowledge/" %}{% assign basics_count = basics_count | plus: 1 %}{% endif %}{% endfor %}
{% if basics_count == 0 %}
<p>暂无内容。</p>
{% endif %}

</div>

### 赛事运营 · Tournament Operations

<div class="knowledge-grid knowledge-onesheet-grid">

{% for post in all_sheets %}
{% if post.lang != 'en' and post.tags contains "赛事运营" and post.url contains "/knowledge/" %}
<article class="knowledge-card knowledge-onesheet-card">
  <span class="knowledge-onesheet-badge">ONE SHEET</span>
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
{% endif %}
{% endfor %}

{% assign ops_count = 0 %}
{% for post in all_sheets %}{% if post.lang != 'en' and post.tags contains "赛事运营" and post.url contains "/knowledge/" %}{% assign ops_count = ops_count | plus: 1 %}{% endif %}{% endfor %}
{% if ops_count == 0 %}
<p>暂无内容。</p>
{% endif %}

</div>

---

## 知识文章

{% assign articles_all = site.posts | sort: "date" | reverse %}

<div class="knowledge-grid">

{% for post in articles_all %}
{% if post.lang != 'en' and post.type != 'one-sheet' and post.url contains '/knowledge/' %}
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
{% endif %}
{% endfor %}

</div>

{% assign articles_count = 0 %}
{% for post in articles_all %}{% if post.lang != 'en' and post.type != 'one-sheet' and post.url contains '/knowledge/' %}{% assign articles_count = articles_count | plus: 1 %}{% endif %}{% endfor %}
{% if articles_count == 0 %}
目前还没有知识文章。请稍后再来查看。
{% endif %}

---

### 浏览更多

- [产品动态](/blog/) — 功能更新与案例分享
- [使用指南](/user-guide/) — 快速上手西瓜大屏
