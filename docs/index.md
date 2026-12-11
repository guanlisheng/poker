---
layout: default
title: 西瓜大屏 — 线下扑克赛事的计时与显示系统
description: 西瓜大屏为线下扑克赛事提供盲注计时、赛事管理、终端配对和多屏同步。管理员在控制台管理赛事，电视终端实时显示比赛信息。
permalink: /
---

<section class="home-hero">
  <div class="home-hero-copy">
    <span class="home-eyebrow">POKER TOURNAMENT DISPLAY SYSTEM</span>

    <h1>西瓜大屏：线下扑克赛事的计时与显示系统</h1>

    <p class="home-hero-lead">
      管理员在控制台创建赛事、分配终端。电视大屏实时显示当前盲注、倒计时和级别进度。
      支持多屏同步、语音播报，从一台设备起步，按需扩展。
    </p>

    <div class="home-hero-actions">
      <a class="button button-primary"
         href="https://poker.nkucyd.cn/">
        进入管理端 <span aria-hidden="true">→</span>
      </a>
      <a class="button button-secondary"
         href="{{ '/pricing/' | relative_url }}">
        了解定价与试用
      </a>
    </div>

    <div class="home-hero-points">
      <span>盲注计时</span>
      <span>多屏同步</span>
      <span>三种终端接入</span>
      <span>语音播报</span>
    </div>
  </div>

  <div class="home-hero-visual">
    <div class="home-visual-top">
      <span class="home-live-dot"></span>
      <span>TOURNAMENT DISPLAY</span>
      <span class="home-visual-status">Live screen</span>
    </div>

    <video
      controls
      playsinline
      preload="metadata"
      poster="{{ '/media/poker-introduction-poster.jpg' | relative_url }}">
      <source
        src="{{ '/media/poker-introduction.mp4' | relative_url }}"
        type="video/mp4">
      您的浏览器不支持内嵌视频。
      <a href="{{ '/media/poker-introduction.mp4' | relative_url }}">
        直接观看演示视频
      </a>
    </video>

    <div class="home-visual-caption">
      <span>赛事管理</span>
      <span>·</span>
      <span>终端显示</span>
      <span>·</span>
      <span>实时同步</span>
    </div>
  </div>
</section>

<!-- Section 2: Core Features -->
<section class="wrapper home-features">
  <div class="home-section-heading">
    <span class="home-eyebrow">CORE FEATURES</span>
    <h2>核心功能</h2>
    <p>覆盖从开赛前配置到现场运行控制的完整流程。</p>
  </div>

  <div class="home-feature-grid">
    <a class="home-feature-card" href="{{ '/01-clock/' | relative_url }}">
      <span class="home-feature-number">01</span>
      <h3>盲注计时</h3>
      <p>服务器维护每级的目标结束时刻，所有终端据此计算剩余时间。显示当前级别、小盲/大盲和下一级预告。</p>
      <span class="home-feature-link">了解盲注计时 →</span>
    </a>

    <a class="home-feature-card" href="{{ '/02-tournament/' | relative_url }}">
      <span class="home-feature-number">02</span>
      <h3>赛事管理</h3>
      <p>复用盲注模板快速创建赛事。比赛进行中支持暂停、跳级、调整时长和人数变动。</p>
      <span class="home-feature-link">了解赛事管理 →</span>
    </a>

    <a class="home-feature-card" href="{{ '/03-terminal/' | relative_url }}">
      <span class="home-feature-number">03</span>
      <h3>终端接入</h3>
      <p>支持 Android TV 应用、AirPlay 投屏和浏览器终端三种方式。配对码绑定设备，分配给指定赛事。</p>
      <span class="home-feature-link">查看连接方式 →</span>
    </a>

    <a class="home-feature-card" href="{{ '/09-realtime/' | relative_url }}">
      <span class="home-feature-number">04</span>
      <h3>多屏同步</h3>
      <p>状态变更通过推送通知即时到达终端，周期轮询作为兜底。断网恢复后自动重新校准。</p>
      <span class="home-feature-link">了解多屏同步 →</span>
    </a>

    <a class="home-feature-card" href="{{ '/07-voice/' | relative_url }}">
      <span class="home-feature-number">05</span>
      <h3>语音播报</h3>
      <p>升盲前 30 秒提醒即将进入的级别及盲注，升盲后播报当前级别。俱乐部、赛事和设备三级独立配置。</p>
      <span class="home-feature-link">了解语音功能 →</span>
    </a>

    <a class="home-feature-card" href="{{ '/06-themes/' | relative_url }}">
      <span class="home-feature-number">06</span>
      <h3>主题与视觉</h3>
      <p>内置多款主题，支持自定义 HTML 模板。核心数字保持高对比度，确保远距离可读。</p>
      <span class="home-feature-link">查看主题选项 →</span>
    </a>
  </div>
</section>

<!-- Section 3: Solutions by Scenario -->
<section class="home-solutions">
  <div class="wrapper">
    <div class="home-section-heading">
      <span class="home-eyebrow">SOLUTIONS BY SCENARIO</span>
      <h2>按现场选择方案</h2>
      <p>先看同时进行的赛事数，再看显示终端数。不同的现场组合，配置方式不同。</p>
    </div>

    <div class="home-solutions-grid">
      <a class="home-solution-card" href="{{ '/04-scale/' | relative_url }}">
        <div class="home-solution-icon">🖥️</div>
        <h3>一场赛事，一块大屏</h3>
        <p>创建赛事，选择盲注结构，配对一台终端，开始并控制比赛。适合家庭局、朋友局和第一次使用。</p>
        <span class="home-solution-link">查看方案 →</span>
      </a>

      <a class="home-solution-card" href="{{ '/04-scale/' | relative_url }}">
        <div class="home-solution-icon">📺</div>
        <h3>一场赛事，多个位置显示</h3>
        <p>多台终端绑定同一场赛事，读取服务器维护的同一份级别进度，各块屏幕显示相同的盲注和倒计时。</p>
        <span class="home-solution-link">查看方案 →</span>
      </a>

      <a class="home-solution-card" href="{{ '/04-scale/' | relative_url }}">
        <div class="home-solution-icon">🃏</div>
        <h3>多场赛事，分别显示</h3>
        <p>每台终端绑定不同赛事，各场赛事维护自己的盲注结构和计时状态。Fat Fish Club 现场为 5 台电视运行 5 场赛事。</p>
        <span class="home-solution-link">查看方案 →</span>
      </a>
    </div>
  </div>
</section>

<!-- Section 4: Customer Story -->
<section class="wrapper home-story">
  <div class="home-section-heading">
    <span class="home-eyebrow">CUSTOMER STORY</span>
    <h2>客户案例</h2>
  </div>

  <div class="home-story-card">
    <div>
      <p class="home-story-quote">
        Fat Fish Club 自 2026 年 10 月起使用西瓜大屏管理日常赛事。目前现场配置：
        <span class="home-story-highlight">5 台电视，每台绑定一场独立赛事，同时运行</span>。
      </p>
      <p class="home-story-desc">
        每场比赛拥有各自的盲注结构和计时状态。玩家在自己对应的电视前即可看到当前级别、倒计时和盲注信息，无需询问工作人员。
      </p>
      <a class="home-story-link" href="{{ '/blog/fat-fish-club-xigua-daping-case-study/' | relative_url }}">
        阅读完整案例 <span aria-hidden="true">→</span>
      </a>
      <a class="home-story-link" href="{{ '/clients/' | relative_url }}" style="margin-left: 1em; font-size: 0.9em; opacity: 0.8;">
        查看全部客户案例 →
      </a>
    </div>

    <div class="home-story-images">
      <img src="{{ '/assets/images/fat-fish-club-03.jpg' | relative_url }}" alt="Fat Fish Club 赛事现场" loading="lazy">
      <img src="{{ '/assets/images/fat-fish-club-01.jpg' | relative_url }}" alt="Fat Fish Club 冠军时刻" loading="lazy">
    </div>
  </div>
</section>

<!-- Section 5: Stats -->
<section class="wrapper home-stats">
  <div class="home-stat">
    <span class="home-stat-number">3 天</span>
    <span class="home-stat-label">免费试用</span>
  </div>
  <div class="home-stat">
    <span class="home-stat-number">3 种</span>
    <span class="home-stat-label">终端接入方式</span>
  </div>
  <div class="home-stat">
    <span class="home-stat-number">¥58/周</span>
    <span class="home-stat-label">授权起步价</span>
  </div>
  <div class="home-stat">
    <span class="home-stat-number">5 场</span>
    <span class="home-stat-label">已验证并行赛事数</span>
  </div>
</section>

<!-- Section 6: How It Works -->
<section class="wrapper">
  <div class="home-section-heading">
    <span class="home-eyebrow">HOW IT WORKS</span>
    <h2>四步开始第一场比赛</h2>
  </div>

  <div class="home-steps-grid">
    <div class="home-feature-card">
      <span class="home-feature-number">1</span>
      <h3>注册并创建俱乐部</h3>
      <p>登录控制台，创建俱乐部或通过邀请码加入。</p>
    </div>

    <div class="home-feature-card">
      <span class="home-feature-number">2</span>
      <h3>安装终端应用</h3>
      <p>在电视或电视盒子上打开终端页面，获取配对码。</p>
    </div>

    <div class="home-feature-card">
      <span class="home-feature-number">3</span>
      <h3>配对并分配</h3>
      <p>在管理端输入配对码完成绑定，将终端分配给赛事。</p>
    </div>

    <div class="home-feature-card">
      <span class="home-feature-number">4</span>
      <h3>创建赛事并开始</h3>
      <p>选择盲注模板和主题，检查大屏显示后启动计时。</p>
    </div>
  </div>

  <div style="text-align:center; margin-top: 28px;">
    <a class="button button-secondary" href="{{ '/user-guide/' | relative_url }}">查看完整用户指南 →</a>
  </div>
</section>

<!-- Section 7: FAQ Preview -->
<section class="wrapper home-faq-preview">
  <div class="home-section-heading">
    <span class="home-eyebrow">FAQ</span>
    <h2>常见问题</h2>
  </div>

  <div class="home-faq-list">
    <div class="home-faq-item">
      <h3>试用到期后数据会丢失吗？</h3>
      <p>不会。到期后俱乐部进入只读模式：数据仍可登录查看，但不能新建或修改赛事。兑换授权码后立即恢复全部操作。</p>
    </div>
    <div class="home-faq-item">
      <h3>一台电视可以显示多场赛事吗？</h3>
      <p>不可以。一台终端同一时间绑定一场赛事。需要同时展示多场比赛时，使用多台终端。</p>
    </div>
    <div class="home-faq-item">
      <h3>网络断开后会怎样？</h3>
      <p>断网期间终端保持最后显示的画面。网络恢复后自动重连并从服务器获取最新状态、校准倒计时。</p>
    </div>
    <div class="home-faq-item">
      <h3>授权会自动扣费吗？</h3>
      <p>不会。续期需要手动输入授权码，没有自动扣款机制。</p>
    </div>
  </div>

  <div class="home-faq-more">
    <a class="button button-secondary" href="{{ '/11-faq/' | relative_url }}">查看全部常见问题 →</a>
  </div>
</section>

<!-- Section 8: Final CTA -->
<section class="wrapper">
  <div class="home-final-cta">
    <h2>先用一块屏幕，跑通一场比赛</h2>
    <p>打开浏览器终端，完成配对、赛事分配和倒计时测试。3 天免费试用，无需授权码。</p>
    <a class="button button-accent" href="https://poker.nkucyd.cn/">
      进入管理端，开始试用 <span aria-hidden="true">→</span>
    </a>
  </div>
</section>

<!-- Section 9: Documentation Overview -->
<section class="wrapper" style="margin-bottom: 40px;">
  <div class="home-section-heading">
    <span class="home-eyebrow">DOCUMENTATION</span>
    <h2>完整产品文档</h2>
  </div>

  <div style="max-width:760px; margin:0 auto; display:grid; gap:8px;">
    <a href="{{ '/01-clock/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">盲注计时</span><span style="color:var(--color-muted); font-size:.85rem;">倒计时、暂停/恢复、时间校准 →</span>
    </a>
    <a href="{{ '/02-tournament/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">赛事管理</span><span style="color:var(--color-muted); font-size:.85rem;">模板、创建和现场操作 →</span>
    </a>
    <a href="{{ '/03-terminal/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">终端设置</span><span style="color:var(--color-muted); font-size:.85rem;">电视、项目投影仪和配对指南 →</span>
    </a>
    <a href="{{ '/04-scale/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">现场应用方案</span><span style="color:var(--color-muted); font-size:.85rem;">单场、多屏同步和多场并行 →</span>
    </a>
    <a href="{{ '/05-trial/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">新用户试用</span><span style="color:var(--color-muted); font-size:.85rem;">额度、到期和续期说明 →</span>
    </a>
    <a href="{{ '/06-themes/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">主题与视觉</span><span style="color:var(--color-muted); font-size:.85rem;">屏幕布局和自定义主题 →</span>
    </a>
    <a href="{{ '/07-voice/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">语音播报</span><span style="color:var(--color-muted); font-size:.85rem;">级别提醒、语音选项和静音 →</span>
    </a>
    <a href="{{ '/08-chips/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">筹码与图例</span><span style="color:var(--color-muted); font-size:.85rem;">筹码颜色、数值和显示规则 →</span>
    </a>
    <a href="{{ '/09-realtime/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">多屏同步</span><span style="color:var(--color-muted); font-size:.85rem;">状态更新、恢复和设备协调 →</span>
    </a>
    <a href="{{ '/10-permissions/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">团队协作</span><span style="color:var(--color-muted); font-size:.85rem;">角色权限和俱乐部隔离 →</span>
    </a>
    <a href="{{ '/11-faq/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">常见问题</span><span style="color:var(--color-muted); font-size:.85rem;">配对、断网、授权等 →</span>
    </a>
    <a href="{{ '/pricing/' | relative_url }}" style="padding:14px 18px; border:1px solid var(--color-border-light); border-radius:var(--radius-sm); display:flex; justify-content:space-between; align-items:center; color:var(--color-text); transition:background .15s ease;">
      <span style="font-weight:600;">定价与试用</span><span style="color:var(--color-muted); font-size:.85rem;">试用额度、方案和续期 →</span>
    </a>
  </div>
</section>

<!-- Recent Blog Posts -->
<section class="wrapper" style="margin-bottom: 40px;">
  <div class="home-section-heading">
    <span class="home-eyebrow">LATEST UPDATES</span>
    <h2>产品动态</h2>
  </div>

  <ul class="post-list" style="max-width:760px; margin:0 auto;">
    {% for post in site.posts limit:3 %}
    <li>
      <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      <span class="post-date" style="float:right;">{{ post.date | date: "%Y-%m-%d" }}</span>
    </li>
    {% endfor %}
  </ul>

  <div style="text-align:center; margin-top: 24px;">
    <a class="button button-secondary" href="{{ '/blog/' | relative_url }}">查看全部动态 →</a>
  </div>
</section>

{% include cta.html %}
