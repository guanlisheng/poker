# Homepage Editorial Proposal — Xigua Daping (西瓜大屏)

This document contains the complete proposed homepage content in Chinese and English, section by section. It also includes required writing samples and an analysis of the current content.

---

## Part 1: Section-by-Section Analysis

---

### Section 1: Hero

#### Current Content (CN)

- **Title:** 一块屏幕，跑完整场比赛
- **Subtitle:** 西瓜大屏是一款面向线下扑克赛事的盲注计时与多屏显示管理系统。从创建赛事、配对电视终端到多屏同步和语音播报，让盲注信息清晰可见，让赛事现场井然有序。
- **Primary CTA:** 进入管理端 →
- **Secondary CTA:** 了解 3 天免费试用
- **Points:** 盲注计时 · 多屏同步 · 电视与浏览器终端 · 语音播报

#### Current Content (EN)

- **Title:** One screen, one complete tournament.
- **Subtitle:** Xigua Daping is a blind clock and multi-screen management tool for live poker events. From creating tournaments and pairing TV terminals to multi-screen sync and voice prompts, it keeps the clock visible and the floor calm.
- **Primary CTA:** Open Console →
- **Secondary CTA:** Try Free for 3 Days

#### Problems

1. The subtitle lists features in a "from X to Y" pattern that reads like a feature dump rather than explaining what the user does.
2. "让盲注信息清晰可见，让赛事现场井然有序" — vague benefit clause without concrete mechanism.
3. The title is punchy but doesn't communicate what the product is; a first-time visitor needs both identity and value.
4. English subtitle uses "keeps the clock visible and the floor calm" — too colloquial, not technically precise.

#### Proposed Replacement (CN)

**Title:** 西瓜大屏：线下扑克赛事的计时与显示系统

**Subtitle:** 管理员在控制台创建赛事、分配终端。电视大屏实时显示当前盲注、倒计时和级别进度。支持多屏同步、语音播报，从一台设备起步，按需扩展。

**Primary CTA:** 进入管理端 → (unchanged)
**Secondary CTA:** 了解定价与试用 (slightly more informative)

#### Proposed Replacement (EN)

**Title:** Blind clock and multi-screen display for live poker tournaments

**Subtitle:** Create tournaments and assign terminals from the console. TV displays show current blinds, countdown and level progress in real time. Supports multi-screen sync and voice announcements — start with one screen, scale as needed.

**Primary CTA:** Open Console → (unchanged)
**Secondary CTA:** See pricing & trial

#### Reason for Change

- Title now identifies the product category immediately (not just a slogan).
- Subtitle describes the actual workflow (console → terminal → display) rather than listing features.
- Removes vague benefit language ("井然有序", "floor calm").
- Adds "start with one screen, scale as needed" which communicates the low barrier to entry concretely.

#### Facts Requiring Verification

- None. All claims match existing documentation.

---

### Section 2: Core Features

#### Current Content (CN)

Section heading: "为现场赛事而设计" / "把该显示的信息，放在该出现的地方。"

Feature cards:
1. 盲注计时器 — 清晰展示当前级别、剩余时间、小盲大盲和下一级别信息。
2. 赛事管理 — 复用盲注模板、创建赛事，以及现场需要的各项调整操作。
3. 灵活的大屏方案 — 使用安卓电视、AirPlay 投屏或浏览器终端，适配不同硬件条件。
4. 多屏同步显示 — 主屏和其他显示设备保持同一赛事状态，信息一致。
5. 语音播报 — 级前提醒和级后播报，减少人工喊话的干扰。
6. 自定义主题 — 匹配场地风格，同时保证远距离可读性。

#### Problems

1. Section heading "把该显示的信息，放在该出现的地方" is decorative, not informative.
2. Feature 2 uses vague "各项调整操作" — should specify what adjustments exist.
3. Feature 4 doesn't explain the sync mechanism or what makes it reliable.
4. Feature 6 is fine but could be more specific about what "远距离可读性" means in practice.

#### Proposed Replacement (CN)

**Section heading:** 核心功能

**Subtitle (optional):** 以下功能覆盖从开赛前配置到现场运行控制的完整流程。

Feature cards:
1. **盲注计时** — 服务器维护每级的目标结束时刻，所有终端据此计算倒计时。显示当前级别、剩余时间、小盲/大盲和下一级预告。
2. **赛事管理** — 复用盲注模板快速创建赛事；比赛进行中支持暂停、跳级、调整时长和人数变动。
3. **终端接入** — 支持 Android TV 应用、AirPlay 投屏和浏览器终端三种方式。配对码绑定设备，分配给指定赛事。
4. **多屏同步** — 状态变更通过推送通知到达终端，周期轮询作为兜底。断网恢复后自动重新校准。
5. **语音播报** — 升盲前 30 秒提醒即将进入的级别，升盲后播报当前级别。俱乐部、赛事和设备三级独立配置。
6. **主题与视觉** — 内置多款主题，支持自定义 HTML 模板。核心数字保持高对比度，确保远距离可读。

#### Proposed Replacement (EN)

**Section heading:** Core Features

Feature cards:
1. **Blind Clock** — The server maintains a target end time for each level; all terminals calculate remaining time from that fixed point. Displays current level, countdown, small/big blind and next-level preview.
2. **Tournament Management** — Reuse blind templates to create tournaments quickly. During play: pause, skip levels, adjust duration, update player count.
3. **Terminal Access** — Three connection methods: Android TV app, AirPlay, or browser terminal. Pair devices with a one-time code, then assign each terminal to a tournament.
4. **Multi-Screen Sync** — State changes reach terminals via push notification, with periodic polling as fallback. Terminals recalibrate automatically after network recovery.
5. **Voice Announcements** — Pre-level reminder 30 seconds before the change; post-level confirmation after it starts. Configurable at club, tournament and device level independently.
6. **Themes & Visuals** — Built-in themes plus custom HTML templates. Core numbers maintain high contrast for readability from a distance.

#### Reason for Change

- Each card now describes a concrete mechanism, not just a benefit.
- "服务器维护目标结束时刻" is a genuine technical differentiator vs. simple timers.
- Voice announcement card specifies the actual timing (30s) and configuration hierarchy.
- Multi-screen sync card explains the dual mechanism (push + poll) which builds technical credibility.

#### Facts Requiring Verification

- [VERIFY] Is the pre-level reminder default exactly 30 seconds? (Documentation says "当前默认值为 30 秒" — confirmed.)
- [VERIFY] Does the product currently support custom HTML themes? (Documentation confirms yes.)

---

### Section 3: Solutions by Venue

#### Current Content (CN)

Section heading: "根据你的场地，选择合适的方案" / "无论是一场比赛还是多场并行，西瓜大屏都能适配你的实际场景。"

Cards:
1. 家庭局 / 小型聚会 — 一台电视或投影仪，标准盲注模板，基础语音设置即可开打。
2. 小型俱乐部 — 常用赛事模板、终端分配、筹码图例和日常运营配置。
3. 多屏赛事场地 — 设备与赛事规划、角色分工、统一主题和多屏同步。

#### Problems

1. Subtitle uses "无论…都能" pattern — generic SaaS language.
2. Cards are reasonable but could be more specific about what the user actually does in each scenario.

#### Proposed Replacement (CN)

**Section heading:** 按场地选择方案

**Subtitle:** 从一台电视到多块屏幕并行，配置方式随规模调整。

Cards:
1. **家庭局 / 朋友聚会** — 一台电视或投影，选一个标准盲注模板，打开终端即可开始。适合偶尔办赛的场景。
2. **小型俱乐部** — 保存常用盲注结构为模板，统一筹码图例和默认主题，为主屏和吧台屏分配终端。1–2 台设备覆盖日常运营。
3. **多屏赛事场地** — 每场赛事绑定独立终端，多台电视同时显示不同比赛进度。配合角色权限区分操作和查看人员。

#### Proposed Replacement (EN)

**Section heading:** Solutions by Venue

**Subtitle:** From a single TV to multiple screens running in parallel — configuration scales with your setup.

Cards:
1. **Home Games** — One TV or projector, pick a standard blind template, open the terminal and start. Suited for occasional events.
2. **Small Clubs** — Save common blind structures as templates, unify chip legends and default themes, assign terminals to main and bar screens. 1–2 devices cover daily operations.
3. **Multi-Screen Venues** — Each tournament binds to its own terminal; multiple TVs display different events simultaneously. Role permissions separate operators from viewers.

#### Reason for Change

- Removes generic "无论…都能" language.
- Cards now describe what the user actually configures, not just what features are available.
- Adds concrete numbers (1–2 devices) where documentation supports them.

#### Facts Requiring Verification

- [VERIFY] Is "1–2 台设备" accurate for small clubs? (Documentation says "1~2 台终端 · 1~3 场并行" — confirmed.)

---

### Section 4: Customer Story (Fat Fish Club)

#### Current Content (CN)

> Fat Fish Club 自 2026 年 10 月起正式使用西瓜大屏，现场已实现 5 台电视同时运行 5 场赛事。
>
> 从一块赛事大屏，到五块电视并行，Fat Fish Club 用实际场景验证了西瓜大屏在多赛事、多终端环境下的能力。每场赛事独立运行，每台电视对应一场赛事，玩家抬头就能看到自己的比赛进度。

#### Problems

1. "用实际场景验证了…的能力" — still slightly marketing-toned ("验证能力").
2. The second paragraph repeats information already in the first (multi-screen, independent events).
3. Could be tighter and more factual.

#### Proposed Replacement (CN)

> **Fat Fish Club** 自 2026 年 10 月起使用西瓜大屏管理日常赛事。目前现场配置为 5 台电视，每台绑定一场独立赛事，同时运行。
>
> 每场比赛拥有各自的盲注结构和计时状态。玩家在自己对应的电视前即可看到当前级别、倒计时和盲注信息。

#### Proposed Replacement (EN)

> **Fat Fish Club** has used Xigua Daping for daily tournament management since October 2026. Current setup: 5 TVs, each bound to an independent tournament running simultaneously.
>
> Each event maintains its own blind structure and clock state. Players check their assigned screen for current level, countdown and blind information.

#### Reason for Change

- Removes "验证能力" framing — states facts instead.
- Eliminates repetition between paragraphs.
- Second paragraph now describes what players actually see rather than restating "independent".

#### Facts Requiring Verification

- None beyond what's already stated in the case study post.

---

### Section 5: Stats Bar

#### Current Content

| Number | Label |
|---|---|
| 3 天 | 免费试用 |
| 6+ | 核心功能模块 |
| 3 种 | 终端接入方式 |
| 1 台起 | 灵活扩展 |

#### Problems

1. "6+ 核心功能模块" — counting features is not meaningful to users; it's an internal metric.
2. "1 台起 / 灵活扩展" — vague.

#### Proposed Replacement

| Number | Label |
|---|---|
| 3 天 | 免费试用 |
| 3 种 | 终端接入方式 |
| 5 场 | 单场地并行赛事（已验证）[VERIFY] |
| ¥58/周 | 授权起步价 |

Or alternatively, remove this section entirely if it doesn't add value beyond what the hero and pricing page already communicate.

#### Reason for Change

- Replaces the meaningless "6+" count with a verified real-world number.
- Adds pricing entry point which is actionable information.
- [VERIFY] Whether showing "5 场并行" as a stat is appropriate or whether it belongs only in the case study.

---

### Section 6: How It Works

#### Current Content (CN)

Four steps: 进入俱乐部 → 准备大屏终端 → 绑定设备 → 创建赛事并开始

#### Problems

1. Overall structure is fine — clear and sequential.
2. Step 1 says "使用邀请码加入已有俱乐部" — slightly wordy.
3. No major issues; minor tightening possible.

#### Proposed Replacement (CN)

**Section heading:** 四步开始第一场比赛

Steps:
1. **注册并创建俱乐部** — 登录控制台，创建俱乐部或通过邀请码加入。
2. **安装终端应用** — 在电视或电视盒子上打开终端页面，获取配对码。
3. **配对并分配** — 在管理端输入配对码完成绑定，将终端分配给赛事。
4. **创建赛事并开始** — 选择盲注模板和主题，检查大屏显示后启动计时。

#### Proposed Replacement (EN)

**Section heading:** Start your first tournament in four steps

Steps:
1. **Register & create a club** — Sign in to the console, create a club or join with an invitation code.
2. **Install the terminal app** — Open the terminal page on a TV or streaming box to get the pairing code.
3. **Pair & assign** — Enter the pairing code in the console to bind the device, then assign it to a tournament.
4. **Create & start** — Choose a blind template and theme, verify the display, and start the clock.

#### Reason for Change

- Minor tightening; merges "进入俱乐部" into a clearer action phrase.
- Removes redundant "从注册到计时，完整的配置流程" subtitle (the steps already show this).

---

### Section 7: FAQ Preview

#### Current Content (CN)

Four Q&A items covering: trial data loss, multi-tournament per TV, network disconnection, auto-billing.

#### Problems

1. Content is factual and good. No major issues.
2. Minor: "只读状态" could be more specific about what read-only means.

#### Proposed Replacement (CN)

Same structure, minor wording adjustments:

1. **试用到期后数据会丢失吗？** — 不会。到期后俱乐部进入只读模式：数据仍可登录查看，但不能新建或修改赛事。兑换授权码后立即恢复全部操作。
2. **一台电视可以显示多场赛事吗？** — 不可以。一台终端同一时间绑定一场赛事。需要同时展示多场比赛时，使用多台终端。
3. **网络断开后会怎样？** — 断网期间终端保持最后显示的画面。网络恢复后自动重连并从服务器获取最新状态、校准倒计时。
4. **授权会自动扣费吗？** — 不会。续期需要手动输入授权码，没有自动扣款机制。

#### Reason for Change

- Makes "只读" concrete (can view, cannot create/edit).
- Adds "从服务器获取最新状态" to the network answer — explains the recovery mechanism briefly.

---

### Section 8: Final CTA

#### Current Content (CN)

> 先用一块屏幕，跑通一场比赛
> 从浏览器终端开始，完成设备配对、赛事分配和倒计时测试。是否升级使用，取决于你的实际需求。

#### Problems

1. "是否升级使用，取决于你的实际需求" — slightly passive/hedging. Could be more direct.
2. Otherwise reasonable.

#### Proposed Replacement (CN)

> **先用一块屏幕，跑通一场比赛**
>
> 打开浏览器终端，完成配对、赛事分配和倒计时测试。3 天免费试用，无需授权码。

#### Proposed Replacement (EN)

> **Start with one screen and run a tournament**
>
> Open the browser terminal, pair a device, assign a tournament and test the countdown. 3-day free trial, no licence code required.

#### Reason for Change

- Replaces hedging with a factual statement about the trial (no code needed).
- Shorter and more actionable.

---

### Section 9: Footer Product Description

#### Current Content

- CN: `让比赛计时更清晰，让现场管理更简单。`
- EN: `Clearer blind timing, calmer live events.`

#### Problems

1. "让…更…" pattern is generic benefit language.
2. Doesn't identify what the product actually is.

#### Proposed Replacement

- CN: `线下扑克赛事的盲注计时与多屏显示系统。`
- EN: `Blind clock and multi-screen display for live poker tournaments.`

#### Reason for Change

- Identifies the product category directly rather than using a benefit slogan.
- Consistent with the proposed hero title.

---

## Part 2: Required Writing Samples

---

### Sample A: Three Alternative Chinese Hero Versions

#### Version 1 — Identity-First

**Title:** 西瓜大屏：线下扑克赛事的计时与显示系统

**Subtitle:** 管理员在控制台创建赛事、分配终端。电视大屏实时显示当前盲注、倒计时和级别进度。支持多屏同步、语音播报，从一台设备起步，按需扩展。

**Why better:** Immediately tells the visitor what the product is (a timing and display system for live poker). The subtitle describes the actual workflow in three sentences without feature-listing or benefit slogans.

---

#### Version 2 — Problem-Solution

**Title:** 让每场比赛的进度，在大屏上一目了然

**Subtitle:** 西瓜大屏为线下扑克赛事提供盲注计时、终端配对和多屏同步。服务器维护级别目标时刻，所有终端据此计算倒计时——断网重连后自动校准，不会出现累积误差。

**Why better:** Leads with user value (clear visibility) before explaining mechanism. The technical detail about server-maintained target time differentiates from simple timers and builds credibility.

---

#### Version 3 — Action-Oriented

**Title:** 创建赛事，分配终端，开始计时

**Subtitle:** 西瓜大屏是面向线下扑克赛事的计时与多屏管理系统。三个动作完成部署：控制台管理赛事状态，电视终端显示比赛信息，多块屏幕保持同步。

**Why better:** The title itself is the product workflow — the reader understands what they'll do within seconds. Removes any ambiguity about what kind of product this is.

---

### Sample B: Revised Product Introduction

**Current:**
> 西瓜大屏是一款面向线下扑克赛事的盲注计时与多屏显示管理系统。从创建赛事、配对电视终端到多屏同步和语音播报，让盲注信息清晰可见，让赛事现场井然有序。

**Revised:**
> 西瓜大屏为线下扑克赛事提供赛事管理和大屏显示服务。管理员通过控制台创建赛事、设置盲注结构、分配终端设备。电视终端接收服务器推送的状态更新，实时显示当前级别、倒计时和盲注信息。支持 Android TV、AirPlay 和浏览器三种接入方式，以及多屏同步和语音播报。

**Why better:**
- Describes what the admin does (create, set, assign) rather than listing features in a "from X to Y" pattern.
- Explains the data flow (server → terminal) which is a real technical mechanism.
- Specifies connection methods concretely.
- Removes "让…井然有序" which is a slogan, not information.

---

### Sample C: Three Revised Feature Descriptions

#### Feature 1: Blind Clock

**Current:** 清晰展示当前级别、剩余时间、小盲大盲和下一级别信息。

**Revised:** 服务器维护每级的目标结束时刻，所有终端据此计算剩余时间。显示当前级别、小盲/大盲、前注和下一级预告。断网重连后自动校准，无累积误差。

**Why better:** Explains the mechanism (target end time) that differentiates this from a simple countdown. Adds the calibration behavior which is a real reliability feature.

---

#### Feature 2: Multi-Screen Sync

**Current:** 主屏和其他显示设备保持同一赛事状态，信息一致。

**Revised:** 管理端修改赛事状态后，通过推送通知即时到达终端，周期轮询作为兜底保障。多台设备可分别绑定不同赛事，各自独立运行。

**Why better:** Explains the actual sync architecture (push + poll) and clarifies the multi-tournament model (each terminal binds to one tournament). The current version only says "information is consistent" without explaining how.

---

#### Feature 3: Voice Announcements

**Current:** 级前提醒和级后播报，减少人工喊话的干扰。

**Revised:** 升盲前 30 秒提醒即将进入的级别及盲注，升盲后播报当前级别确认切换。俱乐部、单场赛事和单台设备三级可独立配置开关和音量。

**Why better:** Specifies the actual timing (30 seconds), what is announced (level + blinds), and the configuration hierarchy — all concrete facts the user can act on.

---

### Sample D: Revised Solution Description

**Current section subtitle:**
> 无论是一场比赛还是多场并行，西瓜大屏都能适配你的实际场景。

**Revised:**
> 从一台电视到多块屏幕并行，配置方式随场地规模调整。

**Revised card — Small Clubs:**

**Current:** 常用赛事模板、终端分配、筹码图例和日常运营配置。

**Revised:** 保存常用盲注结构为模板，统一筹码图例和默认主题，为主屏和吧台屏分配终端。1–2 台设备覆盖日常运营。

**Why better:** Removes "无论…都能" generic pattern. Card now describes specific actions (save templates, unify legends, assign terminals) and gives a concrete scale indicator (1–2 devices).

---

### Sample E: Revised Fat Fish Club Case-Study Introduction

**Current:**
> Fat Fish Club 自 2026 年 10 月起正式使用西瓜大屏，现场已实现 5 台电视同时运行 5 场赛事。
>
> 从一块赛事大屏，到五块电视并行，Fat Fish Club 用实际场景验证了西瓜大屏在多赛事、多终端环境下的能力。每场赛事独立运行，每台电视对应一场赛事，玩家抬头就能看到自己的比赛进度。

**Revised:**
> **Fat Fish Club** 自 2026 年 10 月起使用西瓜大屏管理日常赛事。目前现场配置：5 台电视，每台绑定一场独立赛事，同时运行。
>
> 每场比赛拥有各自的盲注结构和计时状态。玩家在自己对应的电视前即可看到当前级别、倒计时和盲注信息，无需询问工作人员。

**Why better:**
- First paragraph states facts (who, when, what setup) without editorializing ("验证能力").
- Second paragraph adds a concrete user scenario (no need to ask staff) which is more vivid than "抬头就能看到".
- Removes repetition between paragraphs.

---

## Part 3: Complete Proposed Homepage Content

Below is the full proposed homepage copy, ready for implementation after approval.

---

### Chinese Homepage

---

**Hero**

Title: 西瓜大屏：线下扑克赛事的计时与显示系统

Subtitle: 管理员在控制台创建赛事、分配终端。电视大屏实时显示当前盲注、倒计时和级别进度。支持多屏同步、语音播报，从一台设备起步，按需扩展。

Primary CTA: 进入管理端 →
Secondary CTA: 了解定价与试用

Points: 盲注计时 · 多屏同步 · 三种终端接入 · 语音播报

---

**Core Features**

Section heading: 核心功能

1. **盲注计时**
   服务器维护每级的目标结束时刻，所有终端据此计算剩余时间。显示当前级别、小盲/大盲、前注和下一级预告。断网重连后自动校准，无累积误差。

2. **赛事管理**
   复用盲注模板快速创建赛事。比赛进行中支持暂停、跳级、调整时长和人数变动。模板与赛事独立，修改模板不影响已创建的赛事。

3. **终端接入**
   支持 Android TV 应用、AirPlay 投屏和浏览器终端三种方式。配对码绑定设备，分配给指定赛事。已配对终端可重新分配，无需重新配对。

4. **多屏同步**
   状态变更通过推送通知即时到达终端，周期轮询作为兜底。多台设备可分别绑定不同赛事，各自独立运行。断网恢复后自动重新校准。

5. **语音播报**
   升盲前 30 秒提醒即将进入的级别及盲注，升盲后播报当前级别确认切换。俱乐部、单场赛事和单台设备三级可独立配置。

6. **主题与视觉**
   内置多款主题，支持自定义 HTML 模板。核心数字保持高对比度，确保远距离可读。

---

**Solutions by Venue**

Section heading: 按场地选择方案

Subtitle: 从一台电视到多块屏幕并行，配置方式随场地规模调整。

1. **家庭局 / 朋友聚会**
   一台电视或投影，选一个标准盲注模板，打开终端即可开始。适合偶尔办赛的场景。

2. **小型俱乐部**
   保存常用盲注结构为模板，统一筹码图例和默认主题，为主屏和吧台屏分配终端。1–2 台设备覆盖日常运营。

3. **多屏赛事场地**
   每场赛事绑定独立终端，多台电视同时显示不同比赛进度。配合角色权限区分操作和查看人员。

---

**Customer Story**

Section heading: 客户案例

> **Fat Fish Club** 自 2026 年 10 月起使用西瓜大屏管理日常赛事。目前现场配置：5 台电视，每台绑定一场独立赛事，同时运行。
>
> 每场比赛拥有各自的盲注结构和计时状态。玩家在自己对应的电视前即可看到当前级别、倒计时和盲注信息，无需询问工作人员。

CTA: 阅读完整案例 →

---

**Stats Bar**

| 3 天 | 免费试用 |
| 3 种 | 终端接入方式 |
| ¥58/周 | 授权起步价 |
| 5 场 | 已验证并行赛事数 [VERIFY] |

---

**How It Works**

Section heading: 四步开始第一场比赛

1. **注册并创建俱乐部** — 登录控制台，创建俱乐部或通过邀请码加入。
2. **安装终端应用** — 在电视或电视盒子上打开终端页面，获取配对码。
3. **配对并分配** — 在管理端输入配对码完成绑定，将终端分配给赛事。
4. **创建赛事并开始** — 选择盲注模板和主题，检查大屏显示后启动计时。

CTA: 查看完整用户指南 →

---

**FAQ Preview**

Section heading: 常见问题

1. **试用到期后数据会丢失吗？**
   不会。到期后俱乐部进入只读模式：数据仍可登录查看，但不能新建或修改赛事。兑换授权码后立即恢复全部操作。

2. **一台电视可以显示多场赛事吗？**
   不可以。一台终端同一时间绑定一场赛事。需要同时展示多场比赛时，使用多台终端。

3. **网络断开后会怎样？**
   断网期间终端保持最后显示的画面。网络恢复后自动重连并从服务器获取最新状态、校准倒计时。

4. **授权会自动扣费吗？**
   不会。续期需要手动输入授权码，没有自动扣款机制。

CTA: 查看全部常见问题 →

---

**Final CTA**

Title: 先用一块屏幕，跑通一场比赛

Body: 打开浏览器终端，完成配对、赛事分配和倒计时测试。3 天免费试用，无需授权码。

Button: 进入管理端，开始试用 →

---

**Footer Product Description**

西瓜大屏 — 线下扑克赛事的盲注计时与多屏显示系统。

---

### English Homepage

---

**Hero**

Title: Blind clock and multi-screen display for live poker tournaments

Subtitle: Create tournaments and assign terminals from the console. TV displays show current blinds, countdown and level progress in real time. Supports multi-screen sync and voice announcements — start with one screen, scale as needed.

Primary CTA: Open Console →
Secondary CTA: See pricing & trial

Points: Blind clock · Multi-screen sync · Three terminal types · Voice announcements

---

**Core Features**

Section heading: Core Features

1. **Blind Clock**
   The server maintains a target end time for each level; all terminals calculate remaining time from that fixed point. Displays current level, small/big blind, ante and next-level preview. Auto-recalibrates after network recovery — no cumulative drift.

2. **Tournament Management**
   Reuse blind templates to create tournaments quickly. During play: pause, skip levels, adjust duration, update player count. Templates and tournaments are independent — editing a template does not affect existing tournaments.

3. **Terminal Access**
   Three connection methods: Android TV app, AirPlay, or browser terminal. Pair devices with a one-time code, then assign each terminal to a tournament. Paired terminals can be reassigned without re-pairing.

4. **Multi-Screen Sync**
   State changes reach terminals via push notification, with periodic polling as fallback. Multiple devices can bind to different tournaments and run independently. Terminals recalibrate automatically after network recovery.

5. **Voice Announcements**
   Pre-level reminder 30 seconds before the change announces the upcoming level and blinds. Post-level confirmation announces the new level after it starts. Configurable independently at club, tournament and device level.

6. **Themes & Visuals**
   Built-in themes plus custom HTML templates. Core numbers maintain high contrast for readability from a distance.

---

**Solutions by Venue**

Section heading: Solutions by Venue

Subtitle: From a single TV to multiple screens running in parallel — configuration scales with your setup.

1. **Home Games**
   One TV or projector, pick a standard blind template, open the terminal and start. Suited for occasional events.

2. **Small Clubs**
   Save common blind structures as templates, unify chip legends and default themes, assign terminals to main and bar screens. 1–2 devices cover daily operations.

3. **Multi-Screen Venues**
   Each tournament binds to its own terminal; multiple TVs display different events simultaneously. Role permissions separate operators from viewers.

---

**Customer Story**

Section heading: Customer Story

> **Fat Fish Club** has used Xigua Daping for daily tournament management since October 2026. Current setup: 5 TVs, each bound to an independent tournament running simultaneously.
>
> Each event maintains its own blind structure and clock state. Players check their assigned screen for current level, countdown and blind information — no need to ask staff.

CTA: Read the full case study →

---

**Stats Bar**

| 3 Days | Free Trial |
| 3 Types | Terminal Access |
| ¥58/week | Starting Price |
| 5 Events | Verified Parallel Tournaments [VERIFY] |

---

**How It Works**

Section heading: Start your first tournament in four steps

1. **Register & create a club** — Sign in to the console, create a club or join with an invitation code.
2. **Install the terminal app** — Open the terminal page on a TV or streaming box to get the pairing code.
3. **Pair & assign** — Enter the pairing code in the console to bind the device, then assign it to a tournament.
4. **Create & start** — Choose a blind template and theme, verify the display, and start the clock.

CTA: View full user guide →

---

**FAQ Preview**

Section heading: Frequently Asked Questions

1. **Will my data be lost when the trial expires?**
   No. After expiry the club enters read-only mode: you can still view all data but cannot create or edit tournaments. Redeeming a licence code restores full access immediately.

2. **Can one TV show multiple tournaments?**
   No. A single terminal is bound to one tournament at a time. For multiple concurrent events, use multiple terminals.

3. **What happens if the network goes down?**
   The terminal keeps displaying its last known state. When the network returns, it reconnects automatically and fetches the latest state from the server, recalibrating the countdown.

4. **Does licensing auto-renew or auto-charge?**
   No. Renewal requires manually entering a licence code — there is no automatic billing.

CTA: View all FAQs →

---

**Final CTA**

Title: Start with one screen and run a tournament

Body: Open the browser terminal, pair a device, assign a tournament and test the countdown. 3-day free trial, no licence code required.

Button: Open Console & Try Free →

---

**Footer Product Description**

Xigua Daping — Blind clock and multi-screen display for live poker tournaments.

---

## Part 4: Verification Checklist

| # | Claim | Source | Status |
|---|---|---|---|
| 1 | Server maintains target end time per level | docs/01-clock.md | ✅ Confirmed |
| 2 | Push notification + periodic polling for sync | docs/09-realtime.md | ✅ Confirmed |
| 3 | Pre-level reminder default is 30 seconds | docs/07-voice.md | ✅ Confirmed |
| 4 | Three terminal types (Android TV, AirPlay, browser) | docs/03-terminal.md | ✅ Confirmed |
| 5 | Custom HTML themes supported | docs/06-themes.md | ✅ Confirmed |
| 6 | Paired terminals can be reassigned without re-pairing | docs/03-terminal.md | ✅ Confirmed |
| 7 | Templates independent from tournaments after creation | docs/02-tournament.md | ✅ Confirmed |
| 8 | Fat Fish Club: 5 TVs, 5 tournaments since Oct 2026 | Case study post | ✅ Confirmed |
| 9 | Trial: 3 days, 1 tournament, 1 device | docs/pricing.md | ✅ Confirmed |
| 10 | Pricing: ¥58/week starting | docs/pricing.md | ✅ Confirmed |
| 11 | No auto-billing; manual licence code redemption | docs/pricing.md | ✅ Confirmed |
| 12 | "5 events parallel" as a product stat vs. single-customer fact | — | [VERIFY] whether to present as general capability or customer-specific |

---

## Part 5: Summary of Changes

| Section | Key Change |
|---|---|
| Hero | Title identifies product category; subtitle describes workflow not features |
| Core Features | Each card explains mechanism, not just benefit |
| Solutions | Removes "无论…都能"; cards describe specific setup actions |
| Customer Story | States facts without "验证能力" framing; adds concrete user scenario |
| Stats Bar | Replaces meaningless "6+" with actionable numbers |
| How It Works | Minor tightening; removes redundant subtitle |
| FAQ | Makes "read-only" concrete; adds recovery mechanism detail |
| Final CTA | Replaces hedging with factual trial info |
| Footer | Identifies product category instead of using benefit slogan |

---

*This proposal does not modify any production content. Implementation requires approval.*