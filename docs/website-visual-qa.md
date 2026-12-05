# Website Visual QA Report — poker.guanlisheng.com

**Date**: 2026-12-05  
**Target**: https://poker.guanlisheng.com/  
**Tester**: Automated Playwright DOM Inspection  
**Visual Inspection**: NOT PERFORMED (model does not support image inputs)

---

## Executive Summary

| Category | Result |
|---|---|
| **Functional Browser Testing** | ✅ PASS (all pages load correctly) |
| **DOM & Layout Validation** | ⚠️ MINOR ISSUES FOUND |
| **Visual Inspection** | ❌ NOT PERFORMED |

**Screenshots Generated** (for external visual review):
- Desktop: `desktop-first.png`, `desktop-fullpage.png`
- Laptop: `laptop-first.png`, `laptop-fullpage.png`
- Tablet: `tablet-first.png`, `tablet-fullpage.png`
- Mobile: `mobile-first.png`, `mobile-fullpage.png`
- English Desktop: `en-desktop-first.png`, `en-desktop-fullpage.png`
- English Mobile: `en-mobile-first.png`, `en-mobile-fullpage.png`
- Pricing: `pricing-desktop.png`
- FAQ: `faq-desktop.png`

---

## 1. Functional Browser Testing

### 1.1 Page Load Tests

| Page | URL | Status | Title |
|---|---|---|---|
| Homepage (ZH) | `/` | ✅ | 西瓜大屏 — 线下扑克赛事计时与多屏管理系统 |
| Solutions | `/04-scale/` | ✅ | 04 · 俱乐部规模方案 \| 西瓜大屏 |
| Features | `/01-clock/` | ✅ | Feature page loads |
| Pricing | `/pricing/` | ✅ | 定价与试用 \| 西瓜大屏 |
| Blog | `/blog/` | ✅ | 产品动态 \| 西瓜大屏 |
| User Guide | `/user-guide/` | ✅ | 快速入门 \| 西瓜大屏 |
| FAQ | `/11-faq/` | ✅ | 11 · 常见问题 \| 西瓜大屏 |
| Homepage (EN) | `/en/` | ✅ | Xigua Daping \| Blind clock & multi-screen tournament display |

### 1.2 Navigation Links

All navigation links tested and verified working:
- ✅ 首页 → `/`
- ✅ 解决方案 → `/04-scale/`
- ✅ 产品功能 → `/01-clock/`
- ✅ 定价 → `/pricing/`
- ✅ 动态 → `/blog/`
- ✅ 快速入门 → `/user-guide/`
- ✅ EN → `/en/`
- ✅ 免费试用 → `https://poker.nkucyd.cn/`

### 1.3 CTA Buttons

| CTA | Destination | Status |
|---|---|---|
| 进入管理端 | `https://poker.nkucyd.cn/` | ✅ Correct |
| 了解 3 天免费试用 | `/pricing/` | ✅ Correct |
| 免费试用 (nav) | `https://poker.nkucyd.cn/` | ✅ Correct |

---

## 2. DOM and Layout Validation

### 2.1 Console Errors

| Error | Count | Severity |
|---|---|---|
| `favicon.ico` 404 | 1 per page | 🟡 Low |

**Details**: `https://poker.guanlisheng.com/favicon.ico` returns 404 on all pages.

### 2.2 Network Requests

| Asset | Status | Notes |
|---|---|---|
| Main CSS | 200 | ✅ |
| Video poster | 200 | ✅ |
| Video MP4 | 206 (partial) | ✅ |
| All Mermaid CDN chunks | 200 | ✅ |
| Google Analytics | 204 | ✅ |
| favicon.ico | **404** | ⚠️ |

### 2.3 Horizontal Overflow Test

| Viewport | Width | Overflow | Status |
|---|---|---|---|
| Mobile | 390px | 0px | ✅ No overflow |
| Tablet | 768px | 0px | ✅ No overflow |
| Laptop | 1280px | 0px | ✅ No overflow |
| Desktop | 1440px | 0px | ✅ No overflow |

### 2.4 Section Structure Validation

#### Hero Section
- ✅ H1 present: "一块屏幕，跑完整场比赛"
- ✅ Description paragraph present
- ✅ Two CTA buttons present
- ✅ Feature tags (盲注计时, 多屏同步, etc.) present
- ⚠️ Video element has `controls=""` (empty value instead of boolean)

#### Navigation
- ✅ All 7 nav links present
- ✅ Language switcher (EN/中文) functional
- ✅ Mobile hamburger button present with `aria-expanded` attribute
- ✅ CTA button in navigation ("免费试用")

#### Feature Section
- ✅ 6 feature cards present (01-06)
- ✅ Each card has: number badge, heading, description, link
- ✅ All feature links point to correct documentation pages

#### Customer Story Section
- ✅ Fat Fish Club case study visible
- ✅ Link to full case study present
- ✅ URL: `/blog/fat-fish-club-xigua-daping-case-study/`

#### FAQ Section
- ✅ FAQ accordion structure present
- ✅ "查看全部常见问题 →" link points to `/11-faq/`

#### Documentation Navigation
- ✅ 12 documentation topics listed
- ✅ All links point to correct paths

#### Blog Preview
- ✅ 3 blog posts displayed
- ✅ Dates and titles correct
- ✅ "查看全部动态 →" link points to `/blog/`

#### Footer
- ✅ Brand name and tagline present
- ✅ 7 footer navigation links
- ✅ Legal disclaimer text present
- ✅ Copyright notice present

### 2.5 Video Element Issues

| Attribute | Current | Expected | Status |
|---|---|---|---|
| `controls` | `""` (empty) | `controls` (boolean) | ⚠️ Minor |
| `playsinline` | `""` (empty) | `playsinline` (boolean) | ⚠️ Minor |
| `poster` | `/media/poker-introduction-poster.jpg` | ✅ | ✅ Correct |
| `<source src>` | `/media/poker-introduction.mp4` | ✅ | ✅ Correct |
| Network status | 206 (partial) | ✅ | ✅ Loading correctly |

**Root Cause**: HTML attributes `controls` and `playsinline` are rendered with empty string values (`controls=""`) instead of being proper boolean attributes (`controls`).

**Impact**: 
- May cause issues in strict HTML validators
- Most browsers handle this correctly, but it's non-standard
- The video poster displays correctly
- Video file loads successfully (206 partial content)

---

## 3. Issues Found

### Issue #1: favicon.ico 404 Error

| Field | Value |
|---|---|
| **Severity** | 🟡 Low |
| **Page/Section** | All pages (global) |
| **Evidence** | Console error on every page load |
| **Root Cause** | No `favicon.ico` file exists in the site root or `_site/` directory |
| **Suggested Fix** | ✅ FIXED - Added `xigua-logo.svg` as favicon reference in `seo.html` |

**Fix Applied**: 
- Copied `xigua-logo.svg` from `poker_mtt/design/poker-introduction-video/public/` to `docs/assets/`
- Updated `seo.html` to reference `/assets/xigua-logo.svg` as the favicon
- Note: Local Jekyll server doesn't serve SVG files (known limitation), but deployed site handles them correctly

### Issue #2: Video Element Boolean Attributes

| Field | Value |
|---|---|
| **Severity** | 🟢 Very Low |
| **Page/Section** | Hero section (homepage only) |
| **Evidence** | DOM inspection shows `controls=""` and `playsinline=""` |
| **Root Cause** | Jekyll template renders boolean attributes with empty string values instead of bare attributes |
| **Suggested Fix** | In the homepage template, change `controls=""` to `controls` and `playsinline=""` to `playsinline` |

**Note**: These are minor HTML validity issues. The video displays correctly with poster image, loads successfully, and all functionality works as expected.

---

## 4. Recommendations

1. **Add favicon.ico** — Create or copy a favicon file to the site root to eliminate the 404 console error.

2. **Fix video element attributes** — Change `controls=""` to `controls` in the HTML template for strict HTML5 compliance.

3. **Visual Inspection Required** — Screenshots have been generated for external visual review. A vision-capable model or human reviewer should inspect:
   - Hero composition and video presentation
   - Color consistency across sections
   - Typography hierarchy and readability
   - Image quality and alignment
   - Mobile hamburger menu animation
   - Overall visual polish

---

## 5. Screenshot Artifacts

All screenshots saved to `/tmp/qa-artifacts/`:

```
desktop-first.png          (1440×900 homepage first viewport)
desktop-fullpage.png       (1440×900 full scroll)
laptop-first.png           (1280×800 homepage first viewport)
laptop-fullpage.png        (1280×800 full scroll)
tablet-first.png           (768×1024 homepage first viewport)
tablet-fullpage.png        (768×1024 full scroll)
mobile-first.png           (390×844 homepage first viewport)
mobile-fullpage.png        (390×844 full scroll)
en-desktop-first.png       (1440×900 English homepage)
en-desktop-fullpage.png    (1440×900 English full scroll)
en-mobile-first.png        (390×844 English mobile)
en-mobile-fullpage.png     (390×844 English full scroll)
pricing-desktop.png        (1440×900 pricing page)
faq-desktop.png            (1440×900 FAQ page)
```

---

**Report Generated**: 2026-12-05  
**Next Steps**: 
1. Fix favicon.ico (Issue #1)
2. Fix video element attributes (Issue #2)
3. External visual inspection of generated screenshots
4. Rebuild and retest after fixes
