---
layout: default
title: Knowledge Center | Xigua Daping
description: Fundamentals of poker tournament play — blind structures, timing, break schedules, and tournament display systems. For organizers and club operators.
lang: en
permalink: /en/knowledge/
---

<section class="home-hero">
  <div class="home-hero-copy">
    <span class="home-eyebrow">KNOWLEDGE CENTER</span>

    <h1>Poker tournament fundamentals</h1>

    <p class="home-hero-lead">
      Practical guides for tournament organizers and club operators.
      We cover blind structures, timing, break schedules, and display technology — nothing more, nothing less.
    </p>

    <div class="home-hero-points">
      <span>Blind Structures</span>
      <span>Tournament Timing</span>
      <span>Club Operations</span>
      <span>Display Systems</span>
    </div>
  </div>
</section>

<div class="prose" style="max-width:760px;margin-top:48px;">
  <p>This section covers the basics every tournament organizer should know. Each article answers one clear question, with definitions, examples, and common misconceptions addressed.</p>

  <p>We don't write poker strategy or general news. We focus on what you need to run a clean, professional event.</p>

  <p>Currently available in Chinese. English translations are coming soon.</p>
</div>

<div style="max-width:760px;margin-top:32px;padding-top:24px;border-top:1px solid var(--color-border);">
  <h2 style="font-size:1.15rem;font-weight:700;margin-bottom:16px;">Quick Reference Sheets · 速查表</h2>
  <p style="color:var(--color-text-soft);margin-bottom:16px;font-size:0.9rem;">Single-page reference guides designed for printing. Available in Chinese.</p>

  <div class="knowledge-grid knowledge-onesheet-grid">
    {% assign all_sheets = site.posts | where_exp: "post", "post.type == 'one-sheet' and post.lang != 'en'" %}
    {% for post in all_sheets %}
    {% if post.url contains "/knowledge/" %}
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
  </div>
</div>
