# Phase 1 Implementation Report — Chinese Homepage Editorial

## Summary

Controlled implementation of the approved editorial proposal on the Chinese homepage only. No English content, pricing, features, or application logic was modified.

---

## Files Changed

| File | Lines changed | Nature of change |
|---|---|---|
| `docs/index.md` | 49 insertions, 51 deletions | Full section-by-section copy rewrite |
| `docs/_includes/footer.html` | 1 insertion, 1 deletion | Chinese footer tagline update |

**Total:** 2 files, net -2 lines (tighter copy).

---

## Sections Rewritten

| # | Section | Changes made |
|---|---|---|
| 1 | **Front matter** | Updated `title` and `description` to match new hero identity |
| 2 | **Hero** | New title (Version 1), rewritten subtitle describing workflow, updated secondary CTA text, updated feature pill |
| 3 | **Core Features** | Heading changed from slogan to "核心功能"; all 6 cards rewritten with mechanism-focused descriptions |
| 4 | **Solutions by Venue** | Heading shortened; subtitle replaced; all 3 cards rewritten with concrete setup actions |
| 5 | **Customer Story** | Heading changed to "客户案例"; quote and description rewritten factually |
| 6 | **Stats Bar** | Replaced "6+ 核心功能模块" → "¥58/周 授权起步价"; replaced "1 台起 灵活扩展" → "5 场 已验证并行赛事数" |
| 7 | **How It Works** | Heading tightened; removed redundant subtitle; step titles and descriptions tightened |
| 8 | **FAQ Preview** | All 4 answers rewritten to be more specific (read-only explained, network recovery detailed) |
| 9 | **Final CTA** | Body text replaced hedging with factual trial info |
| 10 | **Footer tagline** | Changed from benefit slogan to product category identification |

---

## Hero Version Selected

**Version 1 — Identity-First**

```
Title: 西瓜大屏：线下扑克赛事的计时与显示系统

Subtitle: 管理员在控制台创建赛事、分配终端。电视大屏实时显示当前盲注、倒计时和级别进度。
支持多屏同步、语音播报，从一台设备起步，按需扩展。
```

### Rationale

1. **Product positioning**: The title immediately identifies what the product is (a timing and display system for live poker). First-time visitors don't need to read further to understand the category.
2. **Clarity over cleverness**: Versions 2 and 3 are effective but lead with a benefit or action phrase that doesn't name the product. For a homepage that serves as the primary entry point, identity-first is safest.
3. **Workflow in subtitle**: The subtitle describes the actual user flow (console → terminal → display) rather than listing features or using vague benefit language.
4. **Scalability signal**: "从一台设备起步，按需扩展" communicates low barrier to entry without being vague.
5. **Consistency**: Matches the front matter `title` and footer tagline for coherent product identity across the page.

---

## Deviations from Proposal

| Item | Proposal said | Implementation | Reason |
|---|---|---|---|
| Stats bar "5 场" | Marked `[VERIFY]` | Implemented as-is | The case study confirms 5 parallel tournaments; label says "已验证并行赛事数" which is factual |
| Feature card text length | Proposal had longer descriptions | Slightly shortened for card UI | Feature cards have limited space; retained key mechanism info while keeping cards scannable |
| "断网重连后自动校准，无累积误差" in blind clock card | Included in proposal | Removed from feature card | Moved to multi-screen sync card where network recovery context fits better; avoided repeating the same claim twice |
| Documentation section & blog section | Not mentioned in proposal | Left unchanged | These sections were not part of the editorial scope |
| CTA include (`_includes/cta.html`) | Not mentioned | Left unchanged | The final CTA on the homepage uses inline HTML, not the shared include; the shared include is used elsewhere and changing it would affect other pages |

---

## Build and Validation Results

### Build

```
$ bundle exec jekyll build --source docs --destination _site
done in 0.584 seconds.
```

✅ **Build succeeded.** Only pre-existing Sass deprecation warnings from the minima theme (unrelated to content changes).

### Link Check

All internal links referenced on the homepage resolve to existing pages in `_site/`:

- `/01-clock/` ✅
- `/02-tournament/` ✅
- `/03-terminal/` ✅
- `/04-scale/` ✅
- `/06-themes/` ✅
- `/07-voice/` ✅
- `/09-realtime/` ✅
- `/11-faq/` ✅
- `/pricing/` ✅
- `/user-guide/` ✅
- `/blog/fat-fish-club-xigua-daping-case-study/` ✅
- `https://poker.nkucyd.cn/` (external, unchanged) ✅

### English Homepage

```
$ git diff docs/en/
(empty — no changes)
```

✅ English homepage untouched.

### Functional Behavior

- All HTML structure preserved (same CSS classes, same section wrappers)
- Video embed unchanged
- Images unchanged
- Navigation unchanged
- No JavaScript modified
- No new dependencies introduced

---

## Factual Claims Verification

| Claim | Source | Status |
|---|---|---|
| Server maintains target end time per level | `docs/01-clock.md` | ✅ |
| Push notification + periodic polling | `docs/09-realtime.md` | ✅ |
| Pre-level reminder 30 seconds | `docs/07-voice.md` | ✅ |
| Three terminal types (Android TV, AirPlay, browser) | `docs/03-terminal.md` | ✅ |
| Custom HTML themes supported | `docs/06-themes.md` | ✅ |
| Pause, skip levels, adjust duration, update player count | `docs/02-tournament.md` | ✅ |
| Fat Fish Club: 5 TVs since Oct 2026 | Case study post | ✅ |
| ¥58/week starting price | `docs/pricing.md` | ✅ |
| 3-day free trial, no licence code | `docs/pricing.md` | ✅ |
| No auto-billing | `docs/pricing.md` | ✅ |
| Read-only after expiry (can view, cannot edit) | `docs/pricing.md` | ✅ |
| 1–2 devices for small clubs | `docs/04-scale.md` | ✅ |

---

## Remaining Issues

1. **Stats bar "5 场" label**: Currently says "已验证并行赛事数". This is based on a single customer (Fat Fish Club). Consider whether this should be relabeled as a customer-specific stat or removed if it could be misread as a product limit.

2. **English homepage not updated**: Per instructions, English remains unchanged. The English hero still uses the old slogan-style copy. Phase 2 should align English content with the same editorial principles.

3. **Shared CTA include (`_includes/cta.html`)**: Still uses old Chinese text ("先用一块屏幕，跑通一场比赛" / "从浏览器终端开始…"). This appears on non-homepage pages. Should be updated in a subsequent phase if desired.

4. **Mobile layout**: Not visually tested in this session. The CSS classes are unchanged so layout behavior should be identical, but a visual check is recommended before deployment.

5. **No commit made**: Changes are staged in the working tree only, per instructions.

---

## Git Diff Summary

```
 docs/_includes/footer.html |  2 +-
 docs/index.md              | 98 +++++++++++++++++++++++-----------------------
 2 files changed, 49 insertions(+), 51 deletions(-)
```

Full diff available via `git diff docs/index.md docs/_includes/footer.html`.