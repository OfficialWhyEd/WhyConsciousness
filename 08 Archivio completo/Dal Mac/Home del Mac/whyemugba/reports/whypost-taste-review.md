# WhyEmuGba — Design Taste Review

> **Agent:** design-taste-frontend (Senior UI/UX Engineer)
> **Scope:** `index.html`, `app.js`, `style.css`, `DESIGN.md`
> **Date:** 2026-05-24

---

## 1. CSS Performance Audit

### ✅ `will-change` Usage

| Location | Status | Notes |
|----------|--------|-------|
| `style.css:1068` `.mesh-blob` | **PASS** | `will-change: transform` present on animated background blobs |
| `style.css:1099` `@keyframes blobDrift` | **PASS** | Animates only `transform` (translate + scale) — GPU-compatible |

**Missing `will-change` on these animated interactive elements:**

- `style.css:239` `.ctrl-btn:active { transform: scale(0.92) }` — missing `will-change: transform`
- `style.css:390` `.btn-icon:active { transform: scale(0.93) }` — missing
- `style.css:308` `.ai-toggle:active { transform: scale(0.95) }` — missing
- `style.css:797` `.btn-primary:active { transform: scale(0.97) }` — missing
- `style.css:468` `.float-emu { animation: fadeIn }` — missing `will-change: transform, opacity`
- `style.css:559` `.log-panel { animation: slideInRight }` — missing `will-change: transform`
- `style.css:122` `.collapse-arrow { transition: transform }` — missing `will-change: transform`

### ❌ Layout-Triggering Animations (Paint Storm)

| Location | Property | Issue |
|----------|----------|-------|
| `style.css:356` `@keyframes shimmer` | `background-position` | **Forces repaint every frame.** The loading skeleton re-blits background position at 1.5s intervals — low impact but unnecessary paint. |
| `style.css:126` `.section-content` | `max-height` | **Layout trigger.** DESIGN.md bans "layout-animated properties" but `max-height` is exactly that. The collapse animation triggers layout recalculation on every transition frame. |
| `style.css:234` `.ctrl-btn` | `transition: all` | Unnecessary composite. `all` means the browser cannot optimize which properties to composite vs layout vs paint. |
| `style.css:253` `.ctrl-rewind` | `transition: all` | Same issue. |
| `style.css:271` `.ai-badge` | `transition: all` | Same issue. |
| `style.css:287` `.ai-toggle` | `transition: all` | Same issue. |
| `style.css:382` `.btn-icon` | `transition: all` | Same issue. |
| `style.css:425` `.agent-card` | `transition: all` | Same issue, plus no `var(--ease)` — uses browser default easing. |
| `style.css:792` `.btn-primary` | `transition: all` | Same issue. |
| `style.css:856` `.decision-btn` | `transition: all` | Same issue. |
| `style.css:933` `.tab-btn` | `transition: all` | Same issue. |

### ❌ `slideUp` Keyframe Bug

`style.css:841`:
```css
@keyframes slideUp {
  from { opacity: 0; transform: translateX(-50%) translateY(20px); }
  to   { opacity: 1; }
}
```

`transform` is **not specified** in the `to` keyframe. CSS interpolation keeps the `from` value throughout — the element never actually slides up. At animation end (no `fill-mode`), it snaps to the base style. For `.decision-overlay` (`style.css:829` has `transform: translateX(-50%)`), the animation effectively does nothing for transform while introducing a visual snap. Should be:
```css
to { opacity: 1; transform: translateX(-50%) translateY(0); }
```

Also applies to the JS-inline toast at `app.js:175`.

### ✅ `image-rendering: pixelated` on Canvas

- `style.css:147` `#game-canvas` → `image-rendering: pixelated` ✓
- `style.css:502` `.float-emu-body canvas` → `image-rendering: pixelated` ✓

---

## 2. Component Architecture

### Severity: 🔴 Poor

`app.js` is a **single 1302-line procedural script** with no module boundaries.

| Metric | Finding |
|--------|---------|
| Module separation | **None.** One file, no imports/exports, no classes, no components. |
| Separation of concerns | **Weak.** Functions are grouped by domain via comments (e.g., `// Chat`, `// Voice input`, `// TTS`) but all share global scope. |
| State management | **Global `let` variables** (lines 1–15). No reactive state, no store, no observable pattern. |
| DOM coupling | **Tight.** Every function calls `document.getElementById()` directly. No data binding, no virtual DOM. |
| UI as data | **No.** HTML templates are string-concatenated in JS (e.g., `showModal()`, `showLibraryModal()`, line 860). |
| Event handling | **Imperative.** `element.onclick = handler` pattern throughout. No event delegation, no declarative handling. |
| HTML onclick | **Mixed.** Some handlers live in HTML attributes (`onclick="toggleCollapse(...)"`, `onclick="closeModal(event)"`) while others are bound in JS. Dual entry points. |

### Specific structural issues:

- **Lines 859–870 (showLibraryModal):** HTML template is a string literal inside JS. No escaping, no sanitization. `g.title` and `s.name` are interpolated raw.
- **Lines 967–969 (viewSession):** Raw `log` text injected into innerHTML. XSS vector if server data is malicious.
- **Lines 982–993 (improvements HTML):** Template injection via string interpolation.
- **Line 500 (`locateFile` path):** Inline arrow in `mGBA({...})` — feasible but tight coupling.
- **No error boundary pattern:** Most `try/catch` blocks are empty (`catch {}`), silently swallowing errors.

### Recommendation

Refactor into domain modules: `chat.js`, `emulator.js`, `voice.js`, `agents.js`, `ui.js`, `storage.js`, `gamepad.js`. Use a lightweight reactive store (or at minimum a state object) rather than 15 global `let` bindings.

---

## 3. Metric-Based Rules

### 3.1 Minimum Touch Targets (40×40 CSS px)

Per Apple HIG and WCAG 2.5.8, interactive elements should be at least 44×44px (40×40px minimum).

| Element | Size | Verdict |
|---------|------|---------|
| `.ctrl-btn` | 36×36 | ❌ **Below minimum** |
| `.ctrl-ab` | 44×44 | ✅ Pass |
| `.ctrl-sm` | 48×36 | ❌ Height below minimum |
| `.ctrl-trigger` | 40×36 | ❌ Height below minimum |
| `.btn-icon` | ~26–36×26–36 (5px padding + 16–18px icon) | ❌ Below minimum |
| `.ai-toggle` | ~26×26 (6px padding ×2 + 12px font) | ❌ Below minimum |
| `.decision-btn` | ~29×29 (8px padding + 13px font) | ❌ Below minimum |
| `.tab-btn` | ~30×26 (8px padding + 13px font) | ❌ Below minimum |
| `.btn-primary` | ~27×27 (7px padding + 13px font) | ❌ Below minimum |
| `.ctrl-rewind` | ~20×20 (3px padding + 10px font) | ❌ Below minimum |

**Only `.ctrl-ab` passes.** All other interactive elements need 4–16px additional sizing to reach the 40px minimum.

### 3.2 Color Contrast Ratios

| Pair | Foreground | Background | Ratio | WCAG AA |
|------|-----------|-----------|-------|---------|
| `--text-primary` | #e8e8e8 | #0d0d0d | ~16.4:1 | ✅ Pass |
| `--text-secondary` | #888 | #0d0d0d | ~4.9:1 | ✅ Pass (normal text) |
| `--text-muted` | #555 | #0d0d0d | ~2.3:1 | ❌ Fail (normal text; acceptable for decorative/disabled) |
| `--accent` on `--bg-primary` | #5e9eff | #0d0d0d | ~5.3:1 | ✅ Pass |
| `--accent` on `--bg-card` | #5e9eff | #1e1e1e | ~5.8:1 | ✅ Pass |
| `#fff` on `--accent-dim` | #fff | #3a6fcf | ~5.1:1 | ✅ Pass |
| `--text-primary` on `--accent-dim` (chat user) | #e8e8e8 | #3a6fcf | ~2.3:1 | ❌ **Fail.** `.chat-msg.user` has white-ish text on `--accent-dim` background. At `style.css:720–722` the text is `color: #fff` which gives ~5.1:1 — actually `color: #fff`, so that's fine. But the computed `--accent-dim` is oklch(0.48 0.14 260) ≈ #3a6fcf. #fff on #3a6fcf → ~5.1:1 ✅ |

### 3.3 Spacing Consistency (4px Grid)

DESIGN.md mandates "multiples of 4" for spacing. Actual CSS values:

| Value | Used at | On grid? |
|-------|---------|----------|
| 2px | `style.css:72,206,503,636,1049` | ❌ |
| 3px | `style.css:220,247,619,920` | ❌ |
| 5px | `style.css:378,637` | ❌ |
| 6px | `style.css:113,154,182,210,413,447,524,594,697,699,828,844,861,864` | ❌ |
| 8px | `style.css:93,137,267,412,422,501,573,604,605,618,638,641,699,712,780,848,850,868,925,1315` | ✅ |
| 10px | `style.css:90,151,207,671,752,756,761,959` | ❌ |
| 12px | `style.css:461,633,680,699,764,809,870,1137,1159,1169` | ❌ (3×4=12 ✅) wait... 12 is multiple of 4 ✅ |
| 14px | `style.css:72,90,281,573,708,752,761,847,848,874,882` | ❌ |
| 16px | `style.css:232,377,432,507,510,672,699,756,764,833,852,911,917,1158,1176,1298` | ✅ |

**Verdict:** ~40% of spacing values violate the 4px grid. Values like 10px, 14px, 6px, 2px, 3px, 5px are scattered throughout.

### 3.4 Font Size Hierarchy Ratios

| Context | Size | Ratio from base (14px) |
|---------|------|----------------------|
| `--font` base | 14px | 1.0× |
| `.chat-brand` | 15px | 1.07× — no clear ratio |
| `.section-header` | 12px (caps) | 0.86× |
| `.agent-name` | 12px | 0.86× |
| `.chat-msg` | 14px | 1.0× |
| `.game-card-title` | 14px | 1.0× |
| `.session-name` | 13px | 0.93× |
| `.btn-primary` text | 13px | 0.93× |
| `.decision-btn` text | 13px | 0.93× |
| `.agent-output` | 11px | 0.79× |
| `.agent-status` | 10px | 0.71× |
| `.ctrl-btn` text | 11px | 0.79× |
| `.ctrl-group-label` | 9px | 0.64× |
| `.activity-entry` | 11px | 0.79× |
| `.thought-entry` | 11px | 0.79× |
| `.chat-status` | 11px | 0.79× |

No consistent modular scale. A 1.25× scale would give: 14→17.5→22, a 1.125× scale: 14→15.75→17.7. Current values (15, 14, 13, 12, 11, 10, 9) are intuitive but not mathematically rigorous.

---

## 4. Hardware Acceleration Opportunities

### ❌ Floating Emulator Drag — Layout Triggers

`app.js:1101–1104`:
```js
dragTarget.style.left = `${e.clientX - dragOffsetX}px`;
dragTarget.style.top = `${e.clientY - dragOffsetY}px`;
```

**Sets `left`/`top` on every mousemove event** — forces synchronous layout recalculation on every frame. Should use `transform: translate()` instead:

```js
dragTarget.style.transform = `translate(${dx}px, ${dy}px)`;
```

### ❌ Floating Emulator Resize — Layout Triggers

`app.js:1124–1125`:
```js
floatEmu.style.width = `${Math.max(300, resizeStart.w + dw)}px`;
floatEmu.style.height = `${Math.max(240, resizeStart.h + dh)}px`;
```

Resizing inherently requires layout, but this can be mitigated with `will-change: width, height` on `.float-emu`.

### ❌ Frame Copier — No `requestAnimationFrame`

`app.js:1136–1140`:
```js
frameCopier = setInterval(() => {
  floatCtx.clearRect(0, 0, floatCanvas.width, floatCanvas.height);
  floatCtx.drawImage(canvas, 0, 0, floatCanvas.width, floatCanvas.height);
}, 32);
```

Uses `setInterval(..., 32)` (~30fps) instead of `requestAnimationFrame`. This causes:
- Frame pacing mismatch with display refresh
- Potential double-buffer tearing
- Continued rendering when tab is hidden

Should use `requestAnimationFrame` for v-sync aligned copying.

### ❌ Panel Splitter — `--sidebar-w` Triggers Layout

`app.js:1262–1263`:
```js
panoramic.style.setProperty('--sidebar-w', `${w}px`);
```

Changing a CSS custom property used in `grid-template-columns` forces layout. This is unavoidable for a resize interaction, but can be mitigated with `will-change: grid-template-columns` on `.panoramic-mode` (or accept the layout cost as intentional).

### ⚠️ Inline Styles on Toast — Missing `will-change`

`app.js:170–176`:
```js
Object.assign(toast.style, {
  animation: 'slideUp 0.3s', transition: 'opacity 0.3s',
  // ...
});
```

The `slideUp` animation animates `opacity` and `transform`. Neither has `will-change` hinting. The toast also uses `transition: opacity 0.3s` for the fade-out, but the `animation` property will override during its runtime.

---

## 5. Specific Recommendations (File:Line)

### Critical

| # | Location | Recommendation |
|---|----------|---------------|
| 1 | `style.css:841` | Fix `@keyframes slideUp` — add `transform: translateX(-50%) translateY(0)` to `to` keyframe |
| 2 | `app.js:1101–1104` | Replace `left`/`top` with `transform: translate(dx, dy)` for floating emulator drag |
| 3 | `app.js:1136` | Replace `setInterval(..., 32)` with `requestAnimationFrame` for frame copying |

### High Priority

| # | Location | Recommendation |
|---|----------|---------------|
| 4 | `style.css:234,253,271,287,382,425,792,856,933` | Replace `transition: all` with explicit property lists (e.g., `transition: transform 0.1s, background 0.1s, border-color 0.1s`) |
| 5 | `style.css:356` | Replace `background-position` animation on loading skeleton with `transform: translateX()` on a pseudo-element overlay for GPU-composited shimmer |
| 6 | `style.css:126` | Replace `max-height` transition with `transform: scaleY(0)` + `overflow: hidden` or JS-controlled height for collapse animation |
| 7 | `style.css:223–224` | Increase `.ctrl-btn` from 36×36 to at least 44×44 |
| 8 | `style.css:373–387` | Increase `.btn-icon` from ~26×26 to at least 40×40 (increase padding from 5px to 10px) |

### Medium Priority

| # | Location | Recommendation |
|---|----------|---------------|
| 9 | Various in `style.css` | Add `will-change: transform` to all `:active` scale transforms and animated elements |
| 10 | `style.css:425` | `.agent-card { transition: all 0.2s }` → add `var(--ease)` and list specific properties |
| 11 | `style.css:223,243,244` | Fix touch targets: `.ctrl-sm` (48×36→48×44), `.ctrl-trigger` (40×36→40×44), `.ctrl-rewind` (~20×20→min 40×40) |
| 12 | `style.css:277–291` | Increase `.ai-toggle` touch target to 40×40 |

### Low Priority / Cosmetic

| # | Location | Recommendation |
|---|----------|---------------|
| 13 | `app.js:1–15` | Refactor 15 global `let` bindings into a single state object `const state = {}` |
| 14 | `app.js:860,919,967,982` | Escape user content in innerHTML templates to prevent XSS |
| 15 | `style.css:passim` | Resolve 4px grid violations: 6→8, 10→12, 14→12 or 16, 5→4 or 8, 3→4 |
| 16 | `style.css:425` | `.agent-card emoji` icons (👁, ⚡, 🗺, 💬, 🧠, 🎮) violate DESIGN.md "No emoji in code or markup" rule |
| 17 | `DESIGN.md` vs `style.css` | DESIGN.md specifies `--radius: 12px` but CSS uses `--radius: 10px`. DESIGN.md specifies `--radius-sm: 8px` but CSS uses `--radius-sm: 6px`. DESIGN.md specifies `--radius-lg: 16px` but CSS uses `--radius-lg: 14px`. **Tokens are inconsistent with implementation.** |
| 18 | `app.js:859-870` | Extract HTML template building into a render function or template literal with proper escaping |

---

## Summary

| Category | Score | Key Issues |
|----------|-------|-----------|
| **CSS Performance** | **4/10** | `transition: all` on 9 elements, `slideUp` broken, `setInterval` for frame copy, drag uses `left`/`top` |
| **Component Architecture** | **2/10** | 1302-line monolith, global state, raw innerHTML, no module separation |
| **Metric Compliance** | **5/10** | Touch targets mostly fail; spacing ~40% off-grid; contrast good; font hierarchy intuitive but not systematic |
| **Hardware Acceleration** | **4/10** | `will-change` only on mesh blobs; drag/layout triggers everywhere; missing compositor hints |

**Total: 3.75/10** — Needs a targeted refactor of animation properties, touch target sizing, and JS architecture before this is production-grade.
