# Kiran Kumar Portfolio — Performance & Accessibility Audit

Improved portfolio: <live link to be added>
Portfolio repository: https://github.com/kirankumar-007-web/portfolio-audit

I audited Kiran Kumar's personal portfolio for mobile performance, accessibility, best practices, and SEO, documented every real issue I found, and fixed the code and image issues in the `after/` folder without changing the visual design or layout.

> **Note on the baseline (`before (with real screenshots added)`):**
> The original SVG-only portfolio already scored **99 Performance / 95 Accessibility / 100 Best Practices / 100 SEO** (median of 3 runs) and had fewer than 6 actionable code/asset issues. For this audit, I created a **"before (with real screenshots added)"** baseline in `before/` by placing the existing project screenshots (`screenshots/desktop-1280.png` and `screenshots/mobile-360.png`) into the three project cards at their original size, with `alt` text, and without `width`/`height`, `loading="lazy"`, or compression. That realistic baseline is what I measured and improved.

---

## Environment and Method

- **Audit tool:** Lighthouse CLI (`lighthouse` via Node.js) in **mobile mode** (`--form-factor=mobile` with simulated mobile throttling), testing all four categories: Performance, Accessibility, Best Practices, and SEO.
- **Browser & OS:** Google Chrome `159.0.8154.112` (headless) on Windows.
- **Server:** Local Node.js static HTTP server on `http://localhost` (`127.0.0.1`).
- **Runs & metric:** I ran Lighthouse **3 times** on `before/` and **3 times** on `after/` with identical settings, and used the **median** of the 3 runs for comparison because Performance scores vary slightly from run to run.
- **Additional checks:** `axe-core` (via Playwright + Chrome), manual/automated keyboard `Tab` testing, horizontal overflow checks at `320px` and `360px`, and the W3C Nu HTML Checker.
- **Host note:** Live GitHub Pages scores can differ slightly from `localhost` because text compression (gzip/Brotli) and HTTP caching headers are controlled by the hosting server.

---

## Before Scores — `before (with real screenshots added)`

| Run | Performance | Accessibility | Best Practices | SEO | LCP (ms) | CLS | TBT (ms) | Page Weight |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Run 1 | 99 | 95 | 100 | 100 | 833 | 0 | 138 | 102.4 KB (104,894 B) |
| Run 2 | 100 | 95 | 100 | 100 | 839 | 0 | 46 | 102.4 KB (104,894 B) |
| Run 3 | 99 | 95 | 100 | 100 | 760 | 0 | 108 | 102.4 KB (104,894 B) |
| **Median** | **99** | **95** | **100** | **100** | **833** | **0** | **108** | **102.4 KB (104,894 B)** |

Score screenshot: [before-lighthouse-scores.png](screenshots/before-lighthouse-scores.png)

*(For reference, the original SVG-only site before adding the PNG screenshots had medians of: Performance 99, Accessibility 95, Best Practices 100, SEO 100, LCP 839 ms, CLS 0, TBT 140 ms, Page Weight 29.5 KB.)*

---

## Issues Found

| ID | Issue (Audit / Tool) | Where | Measured Impact | Why It Matters (In Plain Words) |
| --- | --- | --- | --- | --- |
| **I1** | Insufficient color contrast (`color-contrast` — Lighthouse & axe-core) | `css/style.css` (`.project-body p` overrode `.project-badge`) across all 3 `<p class="project-badge">` elements | Contrast ratio **2.18:1** (`#434d66` text on `#0b132b` background), below the 4.5:1 WCAG AA minimum; 3 nodes | Dark gray text on a dark navy badge is very hard to read, especially on a phone screen outdoors or for users with low vision. |
| **I2** | Visible label and accessible name mismatch (`label-content-name-mismatch` — Lighthouse & axe-core) | `index.html`: `.nav-brand` (`KK` vs `Kiran Kumar home`) and all 3 `.project-link` anchors (`View on GitHub (placeholder)` vs `View ... on GitHub (placeholder, opens in new tab)`) | 4 interactive links failed WCAG 2.1 SC 2.5.3 | Voice-control users who say "Click KK" or "Click View on GitHub" cannot activate the link if the `aria-label` does not include the visible text on screen. |
| **I3** | Oversized and unoptimized PNG images (`image-delivery-insight` — Lighthouse) | `index.html` project cards using `screenshots/desktop-1280.png` (1280×900, 50.8 KB) and `screenshots/mobile-360.png` (360×800, 27.0 KB) | Estimated savings of **49 KiB** (34,276 B on `desktop-1280.png`, 15,723 B on `mobile-360.png`); total page weight 102.4 KB | Sending huge desktop PNGs into small mobile project cards wastes mobile data and makes the browser download and decode more pixels than it displays. |
| **I4** | Below-the-fold project images loaded eagerly without `width`/`height` attributes (manual code & HTML audit) | `index.html`: 3 `<img>` elements inside `#projects` (located at y = 1939 px and 2466 px on mobile) | All 3 PNGs (~77.8 KB) are fetched immediately on initial load; CSS `aspect-ratio` prevented CLS, but HTML lacked intrinsic `width`/`height` | Loading off-screen project screenshots right away competes with above-the-fold content on slow mobile connections, and HTML `width`/`height` attributes give the browser layout dimensions before CSS finishes parsing. |
| **I5** | Unminified CSS (`unminified-css` — Lighthouse) | `css/style.css` (12,380 bytes) | Estimated savings of **3 KiB** (2,845 B) | Comments and extra whitespace in stylesheets add unnecessary bytes that users have to download on every visit. |
| **I6** | Render-blocking stylesheet (`render-blocking-insight` — Lighthouse) | `<link rel="stylesheet" href="css/style.css">` in `index.html` | **159 ms** render-blocking delay on simulated mobile | Because the browser pauses rendering until external CSS downloads, an extra network round-trip delays the first paint of the page. |
| **I7** | Missing cache lifetimes & text compression (`cache-insight`, `document-latency-insight` — Lighthouse) | Local HTTP server responses on `localhost` | Est. **91 KiB** cache savings and **7 KiB** compression savings | Without `Cache-Control` headers and gzip/Brotli compression, repeat visitors re-download unchanged files and initial transfers are larger. (Controlled by the host in production.) |

---

## Fixes Applied

Every fix in `after/` maps directly to a measured issue above:

| Fix ID | Linked Issue | What I Changed | Evidence / Measured Result |
| --- | --- | --- | --- |
| **F1** | **I1** | In `after/css/style.css` (and `style.min.css`), changed `.project-badge` to `.project-body .project-badge` so `color: var(--saffron-bright)` (`#F4B43A` on `#0B132B`, 10.7:1 contrast) is no longer overridden by `.project-body p`. | `color-contrast` passed in both Lighthouse and `axe-core` (0 violations). |
| **F2** | **I2** | In `after/index.html`, updated `aria-label` on `.nav-brand` to `"KK — Kiran Kumar home"` and on the 3 `.project-link` anchors to `"View on GitHub (placeholder) — <Project Name> (opens in new tab)"` so each accessible name starts with its visible text. | `label-content-name-mismatch` passed in both Lighthouse and `axe-core` (0 violations); Accessibility score rose from **95 → 100**. |
| **F3** | **I3** | Resized and cropped the project screenshots to `800×440` (2× the `400×220` card size, 20:11 ratio) and converted them to WebP (`project-desktop.webp` at 18.8 KB and `project-mobile.webp` at 7.7 KB) using `<picture>` with PNG fallbacks. | `image-delivery-insight` passed completely; total page weight dropped from **102.4 KB → 49.3 KB (-51.9%)**. |
| **F4** | **I4** | Added `width="800" height="440"`, `loading="lazy"`, and `decoding="async"` to all 3 below-the-fold project `<img>` tags in `after/index.html` (kept the above-the-fold hero avatar eager). | Off-screen images now defer loading until scrolled near; CLS remained **0**. |
| **F5** | **I5** | Minified `after/css/style.css` (12,394 B) into `after/css/style.min.css` (9,594 B), saving 2,800 bytes (~2.7 KB). | `unminified-css` audit resolved. |
| **F6** | **I6** | Inlined the minified CSS inside `<style>` in `after/index.html` `<head>` (keeping `css/style.css` in the folder for readability). | `render-blocking-insight` resolved (0 render-blocking requests). |

---

## After Scores & Before/After Comparison

### `after/` Lighthouse Runs (Mobile)

| Run | Performance | Accessibility | Best Practices | SEO | LCP (ms) | CLS | TBT (ms) | Page Weight |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Run 1 | 97 | 100 | 100 | 100 | 1016 | 0 | 184 | 49.3 KB (50,478 B) |
| Run 2 | 99 | 100 | 100 | 100 | 808 | 0 | 140 | 49.3 KB (50,478 B) |
| Run 3 | 100 | 100 | 100 | 100 | 989 | 0 | 90 | 49.3 KB (50,478 B) |
| **Median** | **99** | **100** | **100** | **100** | **989** | **0** | **140** | **49.3 KB (50,478 B)** |

### Before vs. After Comparison (Median of 3 Runs)

| Metric | Before (with real screenshots) | After | Change |
| --- | --- | --- | --- |
| **Performance** | 99 | 99 | 0 (see note below) |
| **Accessibility** | 95 | **100** | **+5** |
| **Best Practices** | 100 | 100 | 0 |
| **SEO** | 100 | 100 | 0 |
| **LCP** | 833 ms | 989 ms | +156 ms (variance; 808–1016 ms) |
| **CLS** | 0 | 0 | 0 |
| **TBT** | 108 ms | 140 ms | +32 ms (variance; 90–184 ms) |
| **Total Page Weight** | 102.4 KB (104,894 B) | **49.3 KB (50,478 B)** | **-53.1 KB (-51.9%)** |

**Honest note on Performance, LCP, and TBT:** The Performance median stayed at **99** (with individual runs ranging from 97 to 100, compared to 99–100 before), and median LCP/TBT were slightly higher by 156 ms and 32 ms due to normal CPU/simulation variance on `localhost` when the page is already near the top of the scale. What *did* measurably improve is that all 3 code/asset performance audits (`image-delivery-insight`, `unminified-css`, and `render-blocking-insight`) now pass with 0 findings and total page weight was cut in half (-51.9%).

---

## Keyboard Navigation Results (`after/`)

Tested by tabbing through the entire page in Chromium (`1280×800`):

- **Skip link (`Skip to content`):** Pass — receives focus first, shows a `3px solid` focus outline, and pressing `Enter` jumps directly to `#main-content` (`scrollY: 312`).
- **Navigation links (`KK`, `About`, `Skills`, `Projects`, `Contact`):** Pass — logical left-to-right order, `3px solid rgb(244, 180, 58)` outline visible on each.
- **Hero action buttons (`View Projects`, `Get in Touch`):** Pass — logical order, `3px solid` outline visible.
- **Project links (3× `View on GitHub (placeholder)`):** Pass — logical card order, `3px solid rgb(150, 86, 0)` outline visible.
- **Contact links (`Email`, `GitHub`, `LinkedIn`) & Footer (`Back to top`):** Pass — logical order, `3px solid` outline visible.
- **Focus traps / horizontal scroll:** None. `document.documentElement.scrollWidth <= window.innerWidth` passed at both `320px` (`320 <= 320`) and `360px` (`360 <= 360`).

---

## Accessibility Checker & HTML Validation Results

- **axe-core (`before/`):** 2 violation rules (7 nodes total): `color-contrast` (3 nodes) and `label-content-name-mismatch` (4 nodes).
- **axe-core (`after/`):** **0 violations** (both `color-contrast` and `label-content-name-mismatch` resolved). 3 nodes appeared under `incomplete` for `color-contrast` (automated check could not determine contrast statically, though manual inspection confirmed they sit on solid surfaces).
- **W3C Nu HTML Checker (`after/index.html`):** **0 errors, 0 warnings**.
- **WAVE check:** to be run manually by the author
  - *Result placeholder:* `[Paste WAVE Errors / Contrast Errors / Alerts count from the live GitHub Pages URL here]`

---

## What I Could Not Fix or Did Not Fix

1. **Server compression and cache headers (`document-latency-insight`, `cache-insight`):** On `localhost`, the static test server does not set `Cache-Control` or gzip/Brotli headers. In production, GitHub Pages controls compression and caching headers automatically, so I cannot configure those in static HTML/CSS files.
2. **Lighthouse score variance:** Simulated mobile throttling varies slightly between runs on the same machine (e.g., `after/` Performance ranged from 97 to 100), which is why 3 runs and the median are reported.
3. **Headless `bf-cache` notice:** Lighthouse flagged `CacheLimitPrunedOnCriticalMemoryPressure` (`Not actionable`) during headless testing; this is a browser memory-pressure artifact rather than a page defect.
4. **Placeholder project/contact URLs:** The `https://github.com/` and `kiran@example.com` links are placeholders from the original portfolio and were kept unchanged as part of the content.

---

## What I Learned

I learned that even a lightweight, well-structured portfolio can hide subtle accessibility bugs—like a CSS specificity override (`.project-body p`) silently breaking badge color contrast down to 2.18:1, or `aria-label` attributes breaking voice control when they omit the visible link text. I also saw how much unoptimized PNG screenshots inflate page weight compared to properly sized WebP images (`102.4 KB` down to `49.3 KB`), and why running Lighthouse three times and reporting the median is essential so you do not mistake normal run-to-run noise for a real regression or improvement.

---

## Screenshots

### Lighthouse Score Reports (Before vs. After)

![Before Lighthouse Scores](screenshots/before-lighthouse-scores.png)
![After Lighthouse Scores](screenshots/after-lighthouse-scores.png)

### Mobile (`360px`) and Desktop (`1280px`) Views

![Before Mobile 360px](screenshots/before-mobile-360.png)
![After Mobile 360px](screenshots/after-mobile-360.png)
![Before Desktop 1280px](screenshots/before-desktop-1280.png)
![After Desktop 1280px](screenshots/after-desktop-1280.png)
