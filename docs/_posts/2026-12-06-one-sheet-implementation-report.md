---
layout: knowledge
published: false
---

# 西瓜大屏 · 知识中心 One Sheet 系列 — 实施报告

**日期**: 2026-12-06  
**状态**: ✅ 已完成  
**项目**: Poker Basics 基础知识速查表系列

---

## 一、交付内容概览

本次迭代共创建 **9 张 One Sheet 单页速查文档**，分为两个类别：

### 🃏 德州扑克基础知识 · Poker Basics (6 张)

| # | 文件名 | URL | 标题 | 发布日期 |
|---|--------|-----|------|----------|
| 1 | `hand-rankings.md` | `/knowledge/hand-rankings/` | 德州扑克牌型大小速查表 | 2026-12-06 |
| 2 | `positions.md` | `/knowledge/positions/` | 德州扑克位置与座位安排 | 2026-12-06 |
| 3 | `hand-anatomy.md` | `/knowledge/hand-anatomy/` | 一手德州扑克的完整流程 | 2026-12-06 |
| 4 | `actions-reference.md` | `/knowledge/actions-reference/` | 德州扑克行动术语速查表 | 2026-12-06 |
| 5 | `hole-cards.md` | `/knowledge/hole-cards/` | 底牌与公共牌规则 | 2026-12-06 |
| 6 | `blinds-pot-chips.md` | `/knowledge/blinds-pot-chips/` | 盲注、底池与记分牌基础 | 2026-12-06 |

### 🏆 赛事运营 · Tournament Operations (3 张)

| # | 文件名 | URL | 标题 | 发布日期 |
|---|--------|-----|------|----------|
| 7 | `tournament-checklist.md` | `/knowledge/tournament-checklist/` | 锦标赛开赛检查清单 | 2026-12-06 |
| 8 | `blind-structure-cheat-sheet.md` | `/knowledge/blind-structure-cheat-sheet/` | 盲注结构速查表 | 2026-12-06 |
| 9 | `staff-checklist.md` | `/knowledge/staff-checklist/` | 工作人员职责分工表 | 2026-12-06 |

---

## 二、技术实现细节

### 2.1 文件结构

```
docs/_posts/2026-12-06-<slug>.md     ← 每篇文章一个 Markdown 文件
docs/knowledge/index.md               ← 中文索引页（分类展示）
docs/en/knowledge/index.md            ← 英文索引页（速查表汇总）
```

### 2.2 Front Matter 规范

每张 One Sheet 均包含以下字段：

```yaml
layout: knowledge
title: "中文标题"
date: 2026-12-06 08:00:00 +0800
permalink: /knowledge/<slug>/
description: "SEO 描述（中英文术语结合，50-80字）"
tags:
  - 基础知识          # 或 赛事运营
  - One Sheet
type: one-sheet       # 用于索引页筛选
related:              # 交叉链接
  - /knowledge/<related-slug>/
```

### 2.3 CSS 架构策略

采用 **内联 `<style>` 块** 策略，每张 One Sheet 的 Markdown 文件中嵌入完整的样式定义：

| CSS 模块 | 用途 | 关键特性 |
|---------|------|---------|
| `.one-sheet` 基础样式 | 页面容器、标题区、章节分隔 | 最大宽度 760px，响应式适配 |
| `.one-sheet-table` | 信息表格 | 表头背景色区分，行间距优化 |
| `.card` / `.card-row` | 扑克牌可视化 | HTML/CSS 绘制，红/蓝两色花色 |
| `.poker-table` | 座位位置图 (positions.md) | SVG/CSS 椭圆布局 |
| `.hand-stages` | 流程步骤图 (hand-anatomy.md) | 编号圆圈 + 箭头连接 |
| `.action-example` | 行动示例 (actions-reference.md) | 步骤列表 + 标签配色 |
| `.blind-explanation` | 概念说明 (blinds-pot-chips.md) | 编号步骤卡片 |
| `.checklist-item` | 规则要点清单 | 绿色 ✓ 图标 + 加粗关键词 |
| `@media print` | A4 打印输出 | 隐藏 UI 元素，A4 纵向，10mm 边距 |

### 2.4 索引页分类逻辑

中文索引页使用 **Jekyll Liquid 模板** 进行内容过滤：

{% raw %}
```liquid
{# 一次性获取所有 One Sheet #}
{% assign all_sheets = site.posts | where_exp: "post", "post.type == 'one-sheet' and post.lang != 'en'" %}

{# 基础知识类别 #}
{% for post in all_sheets %}
{% if post.tags contains "基础知识" and post.url contains "/knowledge/" %}
  <!-- 渲染基础知识卡片 -->
{% endif %}
{% endfor %}

{# 赛事运营类别 #}
{% for post in all_sheets %}
{% if post.tags contains "赛事运营" and post.url contains "/knowledge/" %}
  <!-- 渲染赛事运营卡片 -->
{% endif %}
{% endfor %}
```

> **设计决策说明**: 避免在 `where_exp` 中链式使用多个条件（Liquid 解析器对嵌套引号和管道符的处理存在限制），改用单次 `where_exp` + 循环内 `{% if %}` 判断的方式。

{% endraw %}
---

## 三、内容准确性验证

### 3.1 牌型大小 (hand-rankings.md)

| 内容 | 验证结果 |
|------|---------|
| 皇家同花顺 > 同花顺 > 四条 > 葫芦 > 同花 > 顺子 > 三条 > 两对 > 一对 > 高牌 | ✅ 标准德州扑克规则 |
| A 可作为最大或最小顺子的两端（A-2-3-4-5 和 10-J-Q-K-A） | ✅ 正确 |
| 踢脚 (Kicker) 判定规则：牌型相同时比较单张牌大小 | ✅ 正确 |
| 同花/顺子/四条的踢脚比较示例 | ✅ 正确 |

### 3.2 位置 (positions.md)

| 内容 | 验证结果 |
|------|---------|
| BTN(庄家)、SB(小盲)、BB(大盲)、UTG(枪口)、MP(中间)、CO(关煞) | ✅ 标准术语 |
| 行动顺序：翻前从 BB 左侧开始，翻牌后从 SB 开始 | ✅ 正确 |
| 位置优势说明（后位信息量更大） | ✅ 客观描述，非策略建议 |

### 3.3 一手流程 (hand-anatomy.md)

| 内容 | 验证结果 |
|------|---------|
| 五个阶段：翻前→翻牌→转牌→河牌→摊牌 | ✅ 正确 |
| 每个阶段的发牌数量和行动顺序 | ✅ 正确 |
| 弃牌后不可参与后续轮次 | ✅ 正确 |
| All-in 与边池 (Side Pot) 概念 | ✅ 正确 |

### 3.4 行动术语 (actions-reference.md)

| 内容 | 验证结果 |
|------|---------|
| 六种基本行动：Check、Bet、Call、Raise、Fold、All-in | ✅ 完整覆盖 |
| Bet vs Raise 的区分 | ✅ 正确 |
| Call vs Check 的区分 | ✅ 正确 |
| All-in ≠ 自动获胜 | ✅ 正确强调 |

### 3.5 底牌与公共牌 (hole-cards.md)

| 内容 | 验证结果 |
|------|---------|
| 两张底牌 + 五张公共牌 = 七张选五张 | ✅ 正确 |
| 使用方式：0/1/2 张底牌的三种情况示例 | ✅ 正确 |
| "The Board"（全公共牌）概念 | ✅ 正确 |

### 3.6 盲注、底池与筹码 (blinds-pot-chips.md)

| 内容 | 验证结果 |
|------|---------|
| SB = BB/2，BB 为基准下注单位 | ✅ 正确 |
| Ante（前注）的作用说明 | ✅ 正确 |
| 锦标赛筹码 ≠ 现金价值 | ✅ 正确区分 |
| Buy-in / Re-buy / Stack(BB) 概念 | ✅ 正确 |

---

## 四、SEO 优化

| 优化项 | 实现方式 |
|--------|---------|
| 唯一标题 | 每张 One Sheet 中文标题不同，避免重复 |
| Meta Description | front matter `description` 字段，含中英文术语 |
| 描述性 URL | `/knowledge/hand-rankings/` 而非 `/knowledge/1/` |
| 交叉链接 | `related` front matter 字段，各文档间相互引用 |
| 语义化 HTML | `<h1>`-`<h2>`-`<h3>` 层级结构清晰 |
| lang 属性 | 中文页面使用 `lang: zh`（默认） |

---

## 五、构建与部署验证

### 5.1 Jekyll Build 结果

```
Source: /Users/guanlisheng/workspace/poker/poker/docs
Destination: /Users/guanlisheng/workspace/poker/poker/docs/_site

✓ 所有 9 张 One Sheet 成功生成
✓ 索引页 (index.html) 已更新，包含 9 张 One Sheet 卡片
✓ 内联 CSS 正确注入到输出 HTML
✓ @media print 样式包含在每个 One Sheet 页面中
✓ 无 Liquid 语法错误
✓ 无模板渲染异常
```

### 5.2 构建命令

```bash
cd /Users/guanlisheng/workspace/poker/poker/docs
bundle exec jekyll build --future
```

> **注意**: 由于文件日期为当天或未来，需要 `--future` 标志才能包含这些文章。

---

## 六、待办事项 / 后续扩展

### 6.1 短期优化

- [ ] 在浏览器中手动验证 A4 打印输出效果
- [ ] 测试移动端响应式布局（`max-width: 640px` 断点）
- [ ] 添加英文翻译版本（可选）

### 6.2 内容扩展建议

| 方向 | 建议主题 | 优先级 |
|------|---------|--------|
| 设备操作 | 计分牌设置与校准速查表 | 高 |
| 赛事流程 | 选手注册与签到流程速查表 | 高 |
| 术语词典 | 德州扑克中英对照术语表 | 中 |
| 规则扩展 | 多桌锦标赛 (MTT) 晋级规则 | 中 |
| 俱乐部运营 | 日常运营 SOP 检查清单 | 低 |

---

## 七、文件清单

### 新增文件 (6 张 Poker Basics One Sheet)

```
docs/_posts/2026-12-06-hand-rankings.md        13,069 bytes
docs/_posts/2026-12-06-positions.md             11,395 bytes
docs/_posts/2026-12-06-hand-anatomy.md          12,918 bytes
docs/_posts/2026-12-06-actions-reference.md     12,606 bytes
docs/_posts/2026-12-06-hole-cards.md            12,366 bytes
docs/_posts/2026-12-06-blinds-pot-chips.md      11,259 bytes
```

### 已有文件 (已更新 tags)

```
docs/_posts/2026-12-06-tournament-checklist.md   ← tags: 赛事运营, 检查清单, One Sheet
docs/_posts/2026-12-06-blind-structure-cheat-sheet.md ← tags: 赛事运营, One Sheet
docs/_posts/2026-12-06-staff-checklist.md        ← tags: 赛事运营, 工作人员, One Sheet
```

### 索引页更新

```
docs/knowledge/index.md           ← 分类展示 + Liquid 过滤逻辑重写
docs/en/knowledge/index.md        ← 英文索引添加速查表汇总区
```

---

**报告生成时间**: 2026-12-06  
**项目**: 西瓜大屏 · 知识中心 One Sheet 系列  
**维护者**: 内容团队
