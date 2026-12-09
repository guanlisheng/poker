# Editorial Style Guide — Xigua Daping (西瓜大屏)

## Tone and Voice

The website should read like documentation from a mature software product, not an advertising campaign.

- **Professional**: Write as someone who understands poker tournament operations.
- **Concise**: Every sentence earns its place. Cut filler.
- **Fact-based**: Describe what the product does, not how impressive it is.
- **Technically credible**: Include real mechanisms when they differentiate the product.
- **Calm authority**: The product speaks quietly because the features speak for themselves.

The reader is a club operator, tournament director, or technically literate poker player. They are evaluating whether this tool fits their workflow. Do not talk down to them. Do not oversell.

---

## Sentence Length

- Preferred: 15–25 words per sentence (Chinese: 15–30 characters).
- Maximum: 40 words / 50 characters for complex technical sentences.
- Break long sentences into two rather than using semicolons or dashes repeatedly.

---

## Paragraph Structure

- One paragraph = one idea.
- Maximum 3 sentences per paragraph on the homepage.
- Use short paragraphs (2–3 lines) rather than dense blocks.
- If two ideas are related but distinct, separate them into two paragraphs or use a sub-heading.

---

## Heading Conventions

### Chinese

- Use plain descriptive phrases, not slogans.
- Good: `盲注计时` / `赛事管理` / `终端配对`
- Bad: `强大的盲注系统` / `一站式赛事解决方案`

### English

- Use title case for section headings.
- Keep headings under 6 words where possible.
- Good: `Blind Clock` / `Multi-Screen Sync` / `Terminal Setup`
- Bad: `Powerful Blind Management` / `Complete Tournament Solution`

### General

- Headings should tell the reader what the section is about, not how they should feel.
- Avoid question-mark headings unless the section genuinely answers a question.

---

## Terminology

| Preferred term | Avoid |
|---|---|
| 盲注计时 / blind clock | 智能计时系统 |
| 赛事管理 / tournament management | 全方位赛事解决方案 |
| 终端 / terminal | 显示节点、信息屏终端 |
| 多屏同步 / multi-screen sync | 强大同步能力 |
| 语音播报 / voice announcement | 智能化语音提醒 |
| 授权码 / licence code | 激活密钥 |
| 管理端 / console | 控制中心、后台 |
| 配对 / pair | 绑定连接、设备接入 |

---

## Preferred Expressions

### Chinese

- 服务器维护级别目标结束时刻，终端据此计算剩余时间。
- 每台终端对应一场赛事，玩家抬头即可看到进度。
- 断网期间终端保持最后画面，恢复后自动校准。
- 支持 Android TV、AirPlay 和浏览器三种接入方式。

### English

- The server maintains the target end time for each level; terminals calculate remaining time from that fixed point.
- Each terminal is bound to one tournament — players simply look up.
- During network loss the terminal holds its last display and recalibrates on reconnect.
- Three connection methods: Android TV app, AirPlay, or browser terminal.

---

## Expressions to Avoid

### Never use (Chinese)

- 强大、极致、卓越、非凡
- 智能化体验、全方位解决方案
- 行业领先、遥遥领先
- 让…更加高效/便捷/轻松 (without specifying how)
- 一站式、赋能、助力
- 无论…还是…都能 (unless listing actual variants)

### Never use (English)

- Powerful, cutting-edge, state-of-the-art
- Seamless experience, all-in-one solution
- Industry-leading, best-in-class
- Empower, leverage, unlock
- Whether X or Y, we've got you covered

### Use sparingly

- "实时" — qualify with actual mechanism when possible (e.g., "推送通知 + 周期轮询")
- "灵活" — specify what is flexible and how

---

## Chinese Writing Conventions

1. **No unnecessary 的**: Remove filler 的 where the sentence reads cleaner without it.
2. **Active voice**: "管理员创建赛事" not "赛事被管理员创建".
3. **Concrete verbs**: 展示、显示、播报、配对、校准 — not 实现、提供、支持 (unless describing a feature list).
4. **Numbers as digits**: "5 台电视" not "五台电视".
5. **Punctuation**: Use Chinese punctuation (，。：；) consistently. No mixing with English punctuation in Chinese text.
6. **Product name**: 西瓜大屏 (first mention), then 产品 or omit if context is clear.

---

## English Writing Conventions

1. **Active voice**: "The server maintains…" not "State is maintained by…".
2. **Present tense**: Describe current behavior, not future promises.
3. **Avoid gerund headings**: "Pair a terminal" not "Pairing terminals".
4. **Contractions**: Acceptable in FAQ and conversational sections. Avoid in feature descriptions.
5. **Currency**: CNY for formal pricing; ¥ acceptable in informal contexts.
6. **Product name**: Xigua Daping on first mention, then "the product" or omit if clear from context.

---

## Before / After Examples

### Hero subtitle

**Before (CN):**
> 西瓜大屏是一款面向线下扑克赛事的盲注计时与多屏显示管理系统。从创建赛事、配对电视终端到多屏同步和语音播报，让盲注信息清晰可见，让赛事现场井然有序。

**After (CN):**
> 西瓜大屏为线下扑克赛事提供盲注计时、终端配对和多屏同步。管理员在控制台管理赛事，电视终端实时显示当前级别、倒计时和盲注信息。

**Why better:** Removes the vague benefit clause ("让…井然有序"), replaces it with a concrete description of what happens.

---

### Feature card

**Before (EN):**
> Pre-level reminders and post-level announcements cut repeated calls from the floor.

**After (EN):**
> Announces upcoming blind levels before they change, and confirms each new level after it starts. Reduces the need for manual calls from the floor.

**Why better:** Explains what actually happens (two announcement events) rather than summarizing the benefit abstractly.

---

### FAQ answer

**Before (CN):**
> 不会。试用结束后进入只读状态，已有数据保留。续期后立即恢复全部操作权限。

**After (CN):**
> 不会。试用到期后俱乐部进入只读模式：数据仍可登录查看，但不能新建或修改赛事。兑换授权码后立即恢复全部写入权限。

**Why better:** Specifies exactly what read-only means (can view, cannot create/edit) instead of using the abstract term "只读状态".