---
layout: page
title: "现场应用方案"
description: 从单场比赛到多赛事并行，了解西瓜大屏如何适应不同的扑克赛事现场。
permalink: /04-scale/
---

## 现场怎么用，取决于两件事

**同时运行的赛事数量**，和**显示终端的数量**。

这是两个不同的维度，不要混在一起看：

- **显示终端数**：现场有多少块屏幕，需要显示几个位置。
- **同时进行的赛事数**：现场同时有几场比赛在未结束状态。

多数现场只需要一场赛事加一块屏幕。也有现场需要一场赛事在多个位置显示，或者多场赛事分别显示在不同屏幕。

配置方式取决于这四项：

| 决定因素 | 需要确认的问题 |
| --- | --- |
| 同时进行的赛事数 | 同一时间有几场比赛在跑？ |
| 显示终端数 | 现场需要几块屏幕？ |
| 屏幕是否共用赛事 | 多块屏幕显示同一场，还是各自不同？ |
| 谁来操作 | 一个人管理，还是多人分工？ |

一台终端同一时间只绑定一场赛事。需要在多个位置显示同一场比赛时，使用多台终端。

下面四种现场，覆盖了大多数使用方式。

## 一场比赛，一块大屏

**场景**：一场赛事、一台显示终端、一位操作者。

{% raw %}
<div class="scene-diagram">
  <div class="scene-node scene-node-op">管理端<br><span>创建赛事 · 控制进度</span></div>
  <div class="scene-arrow" aria-hidden="true">↓</div>
  <div class="scene-node scene-node-t">终端 1 · 电视或投影<br><span>当前盲注 · 倒计时 · 级别进度</span></div>
</div>
{% endraw %}

操作流程只有四步：创建赛事，选择盲注结构，配对一台显示终端，开始并控制比赛。

**适合的现场**：家庭局、朋友局、偶尔办一次的小型活动，以及第一次使用的用户。

第一次使用建议先用系统自带的盲注模板，把一场完整比赛跑通，再考虑保存自己的模板。

## 一场比赛，多个位置同步显示

**场景**：一场赛事、多台显示终端、选手和工作人员分布在不同位置。

{% raw %}
<div class="scene-diagram">
  <div class="scene-node scene-node-op">管理端<br><span>同一场赛事</span></div>
  <div class="scene-arrow" aria-hidden="true">↓</div>
  <div class="scene-row">
    <div class="scene-node scene-node-t">终端 1<br><span>主比赛区</span></div>
    <div class="scene-node scene-node-t">终端 2<br><span>场地另一侧</span></div>
    <div class="scene-node scene-node-t">终端 3<br><span>休息区</span></div>
  </div>
</div>
{% endraw %}

多台终端可以分配到同一场赛事。赛事状态由服务器维护，各终端读取的是同一份级别进度，因此显示的是同一个盲注级别和同一个倒计时。

这类现场常见于场地较长、牌桌分散，或选手会到休息区停留的情况。选手不需要挤到唯一一块屏幕前，也不需要反复询问工作人员。

> **区分两种情况**：这里是**一场赛事显示在多块屏幕上**。如果是多场赛事各自显示，请看下一节。多屏同步的机制见[多屏同步]({{ '/09-realtime/' | relative_url }})。

## 多场比赛，独立运行与统一管理

**场景**：多场赛事、多台显示终端、每场赛事各自的盲注结构和进度。

{% raw %}
<div class="scene-diagram">
  <div class="scene-node scene-node-op">管理端<br><span>统一创建与控制</span></div>
  <div class="scene-arrow" aria-hidden="true">↓</div>
  <div class="scene-row">
    <div class="scene-node scene-node-t">终端 1<br><span>赛事 A</span></div>
    <div class="scene-node scene-node-t">终端 2<br><span>赛事 B</span></div>
    <div class="scene-node scene-node-t">终端 3<br><span>赛事 C</span></div>
  </div>
</div>
{% endraw %}

每台终端在管理端绑定到指定赛事。每场赛事维护自己的盲注结构、级别和计时状态，互不影响。

工作人员在管理端统一创建赛事、分配终端和控制进度，不需要为每场比赛单独准备一块人工计时的屏幕。

**真实部署**：Fat Fish Club 自 2026 年 10 月起使用西瓜大屏，现场为 **5 台电视绑定 5 场独立赛事**，每场比赛看自己对应的电视。

[阅读 Fat Fish Club 完整案例]({{ '/blog/fat-fish-club-xigua-daping-case-study/' | relative_url }})

> 同时进行的赛事数受授权额度限制。试用为 1 场未结束赛事 + 1 台终端；正式授权的赛事和设备额度以开通时确认为准。

## 固定场地，形成日常赛事流程

**场景**：每周或每月固定开赛的场馆，需要的是每次都能重复同一套流程。

固定场地关注的不是设备数量，而是流程能否稳定重复。常见的做法有四项：

- **复用盲注模板**：把常用的盲注结构保存为模板，创建赛事时直接选择，不必每次重新填写。模板只影响新建的赛事，不影响已创建的赛事。
- **统一显示配置**：场馆的默认主题、计分图例和品牌标识保持一致，每块屏幕看起来是同一套系统。
- **固定终端绑定**：给每块屏幕起清晰的名称（例如「主屏」「休息区屏」），赛前确认绑定的是哪场赛事，避免现场操作时选错对象。
- **明确操作分工**：谁创建赛事、谁控制进度、谁只看信息，按角色提前分配。

**开赛前检查**

1. 终端可以正常打开并保持联网。
2. 终端绑定的是正确的赛事。
3. 站在最远的牌桌位置仍能读清盲注和倒计时。
4. 语音音量符合现场环境，只负责显示的屏幕可以静音。
5. 先跑一次开始、暂停、跳级，确认各块屏幕同步变化。

**适合的现场**：扑克俱乐部、扑克酒吧，以及定期举办赛事的场馆。

完整的现场流程清单见[赛事现场工作人员检查清单]({{ '/knowledge/staff-checklist/' | relative_url }})。

## 怎么选

| 使用场景 | 同时进行的赛事 | 显示终端 | 主要需求 |
| --- | --- | --- | --- |
| 一场比赛，一块大屏 | 1 场 | 1 台 | 盲注计时清楚，操作简单 |
| 一场比赛，多屏同步 | 1 场 | 2 台以上 | 不同位置看到同一场进度 |
| 多场比赛并行 | 2 场以上 | 与赛事数相当 | 每场独立计时，统一管理 |
| 固定场地日常赛事 | 1 场以上 | 视场馆而定 | 模板复用，流程可重复 |

选场景时先看赛事数，再看终端数，两者不要混算。正式授权包含的赛事和设备额度，在开通前确认。

[查看定价与试用说明]({{ '/pricing/' | relative_url }})

## 真实部署案例

### Fat Fish Club：5 台电视，同时运行 5 场赛事

Fat Fish Club 自 2026 年 10 月起正式使用西瓜大屏。现场同时运行 5 场比赛，5 台电视分别绑定其中一场，每场比赛显示自己的盲注结构和比赛进度。

这是目前可以公开引用的多赛事并行现场。

![Fat Fish Club 赛事现场](/assets/images/fat-fish-club-03.jpg)

*Fat Fish Club 赛事现场：多张牌桌同时进行比赛，现场电视显示赛事计时信息。*

![Fat Fish Club 赛事大屏](/assets/images/fat-fish-club-02.jpg)

*Fat Fish Club 现场赛事大屏，显示当前级别、盲注和剩余时间。*

[阅读完整案例 →]({{ '/blog/fat-fish-club-xigua-daping-case-study/' | relative_url }})

### MC BAR 德州酒馆：场馆内的赛事显示

北京朝阳的 MC BAR 德州酒馆于 2026 年 11 月部署西瓜大屏，用于场馆内的赛事信息展示，场馆内设置了多块电视。

![MC BAR 德州酒馆场馆电视显示环境](/assets/images/mc-allin-bar-03.jpg)

*MC BAR 场馆电视显示环境。*

[阅读完整案例 →]({{ '/blog/mc-bar-xigua-daping-case-study/' | relative_url }})

查看全部案例：[客户案例]({{ '/clients/' | relative_url }})

## 下一步

| 你想做的事 | 去哪里 |
| --- | --- |
| 了解具体功能怎么工作 | [产品功能]({{ '/01-clock/' | relative_url }}) |
| 用自己的设备跑第一场 | [快速入门]({{ '/user-guide/' | relative_url }}) · [免费试用]({{ '/05-trial/' | relative_url }}) |
| 确认试用额度与授权额度 | [定价与试用]({{ '/pricing/' | relative_url }}) |
| 看真实场馆的部署情况 | [客户案例]({{ '/clients/' | relative_url }}) |

{% include cta.html %}