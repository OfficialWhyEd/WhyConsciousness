# WhyEmuGba — Impeccable Design Audit

---

## 1. Register Identification

**Register:** Product (UI serves the tool).

Per `PRODUCT.md:12`: *"The UI is a control panel for the AI — every pixel serves function."* The interface wraps an mGBA emulator + AI chat panel. Primary user is a technical macOS developer (Edoardo). Secondary "user" is the AI agent itself (DeepSeek v4). Tone is "technical, dark, precise, premium" with explicit anti-references (Discord web client, generic SaaS dashboards, RetroArch default theme).

**Strategic implications for the audit:** This is *not* a marketing/landing page. There is no need for hero sections, conversion elements, brand storytelling, or visual spectacle. The UI must prioritize density, readability, status-at-a-glance, and zero chrome. Any decorative elements that don't serve the AI-control-panel function are waste.

---

## 2. Color Audit

### 2.1 OKLCH Spec vs. Actual CSS — MISMATCH

`DESIGN.md:4-16` defines all color tokens in OKLCH. The actual `style.css:4-17` uses **hex values only** (except the mesh-blob backgrounds). Every single token diverges:

| Token | DESIGN.md (OKLCH) | style.css (hex) | Notes |
|---|---|---|---|
| `--bg-primary` | `oklch(0.12 0.005 260)` | `#0d0d0d` | Hex is `oklch(0.11 0 0)` — **no blue tint, darker** |
| `--bg-secondary` | `oklch(0.16 0.008 260)` | `#161616` | Hex is `oklch(0.125 0 0)` — **no blue tint, darker** |
| `--bg-card` | `oklch(0.20 0.01 260)` | `#1e1e1e` | Hex is `oklch(0.17 0 0)` — **no blue tint, darker** |
| `--bg-hover` | `oklch(0.24 0.012 260)` | `#282828` | Hex is `oklch(0.22 0 0)` — **no blue tint, darker** |
| `--text-primary` | `oklch(0.92 0.005 260)` | `#e8e8e8` | Roughly matches lightness, but **loses blue tint** |
| `--text-secondary` | `oklch(0.55 0.015 260)` | `#888` | Hex is `oklch(0.58 0 0)` — **too light, no blue tint** |
| `--text-muted` | `oklch(0.35 0.01 260)` | `#555` | Hex is `oklch(0.40 0 0)` — **too light, no blue tint** |
| `--accent` | `oklch(0.62 0.18 260)` | `#5e9eff` | Close match — acceptable |
| `--accent-dim` | `oklch(0.48 0.14 260)` | `#3a6fcf` | Close match — acceptable |
| `--green` | `oklch(0.62 0.18 145)` | `#34c759` | Approximate |
| `--orange` | `oklch(0.65 0.18 70)` | `#ff9f0a` | Approximate |
| `--red` | `oklch(0.55 0.2 25)` | `#ff453a` | Approximate |
| `--border` | `oklch(0.22 0.008 260)` | `#2a2a2a` | Hex is `oklch(0.22 0 0)` — **no blue tint** |

**Verdict:** The entire color system is implemented as neutral grays in hex rather than blue-tinted OKLCH. The DESIGN.md deliberately specifies `hue = 260` (blue) and `chroma > 0` for every neutral, giving the interface its intended "cool blue" atmosphere. The actual CSS produces flat, warm-ish gray surfaces. This is a fundamental spec compliance failure.

### 2.2 `#fff` Usage — Rule Violation

`DESIGN.md:58`: *"No `#000` or `#fff` — always tinted neutrals."* Found violations:

- `style.css:269`: `.ai-badge { color: #fff; }`
- `style.css:399`: `.badge-sm { color: #fff; }`
- `style.css:720`: `.chat-msg.user { color: #fff; }`
- `style.css:785`: `.btn-primary { color: #fff; }`
- `style.css:817`: `.badge { color: #fff; }`
- `style.css:1048`: `.toggle::after { background: #fff; }`

These should be `oklch(0.98 0.005 260)` or similar near-white with blue tint.

### 2.3 `#111` and `#0a0a0a` Usage

- `style.css:133`: `#game-container { background: #111; }` — should be `var(--bg-primary)` or dark blue-tinted
- `style.css:145`: `#game-canvas { background: #0a0a0a; }` — close enough but `oklch(0.09 0.003 260)` would be spec-compliant
- `app.js:523`: `drawFallbackScreen` uses `#0a0a0a` and `#333` — hardcoded colors

### 2.4 Blob Colors — Partial OKLCH Usage

The mesh-blob backgrounds (`style.css:1077-1097`) correctly use OKLCH:
```
oklch(0.25 0.06 260 / 0.5)
oklch(0.22 0.05 240 / 0.4)
oklch(0.20 0.04 280 / 0.3)
```

These are the **only** OKLCH values in the entire CSS. They match the intended hue family (240-280 range). Good implementation, but the rest of the system should follow this pattern.

### 2.5 Contrast Assessment

- Chat messages (user): `#3a6fcf` background with `#fff` text — foreground is `#fff` which is too bright; should use an off-white. Also `oklch(0.14 0.04 260)` on `oklch(0.38 0.11 260)` — borderline contrast at ~4.5:1
- Chat messages (AI): `--bg-card (#1e1e1e)` on `--bg-primary (#0d0d0d)` — very low contrast, relies on border. Acceptable for chat bubbles.
- Section headers: `--text-secondary (#888)` on `--bg-card (#1e1e1e)` — ~4.2:1 ratio, acceptable for metadata
- System messages: `--text-muted (#555)` on `--bg-primary (#0d0d0d)` — ~2.8:1, too low for readability

---

## 3. Typography Audit

### 3.1 Font Stack

`style.css:23`: `--font: -apple-system, BlinkMacSystemFont, "SF Pro", "Helvetica Neue", sans-serif`
- Matches spec. Good.
- Missing: `DESIGN.md:19` specifies `"SF Pro Display"` for display sizes — this is not included

### 3.2 Mono Stack

`style.css:24`: `--mono: "SF Mono", "Menlo", monospace`
- Matches spec. Good.

### 3.3 Scale Ratio

The type scale in use jumps by **1px steps**: 9, 10, 11, 12, 13, 14, 15, 16px. A proper typographic system uses a ratio (e.g., 1.25 or 1.2). This is an ad-hoc accumulation rather than a planned scale.

| Usage | Size | Ratio step from base (14px) |
|---|---|---|
| `.ctrl-group-label` | 9px | ×0.64 |
| `.badge-sm`, `.act-time`, `.thought-time` | 9px | ×0.64 |
| `.ai-badge`, `.agent-status`, `.ctrl-sm` | 10px | ×0.71 |
| `.ctrl-btn`, `.agent-output`, `.thought-entry` | 11px | ×0.79 |
| `.section-header`, `.agent-name`, `.chat-status` | 12px | ×0.86 |
| `.btn-primary` | 13px | ×0.93 |
| **Base** | **14px** | **×1.0** |
| `.chat-brand` | 15px | ×1.07 |
| `h2` in modals | 16px | ×1.14 |

The scale lacks a proper display size (no 20px+, nothing for section emphasis). The brand name at 15px should ideally be larger or use a weight + size differential.

### 3.4 Line Length

Chat messages: `max-width: 78%` (`style.css:707`). Acceptable.
General text: No max-width constraints. In the sidebar (380px default), a line of text at 14px would be ~27 words wide — on the high end of readability (ideal is ~12-18 words / 45-75 characters).

### 3.5 Font-Size Duplication

Multiple size tokens are repeated across classes rather than using CSS custom properties for a type scale:
- `font-size: 11px` appears 11+ times
- `font-size: 10px` appears 8+ times
- `font-size: 12px` appears 8+ times
- `font-size: 9px` appears 4+ times

Recommendation: define `--text-xs: 10px`, `--text-sm: 11px`, `--text-base: 14px`, `--text-lg: 16px` etc.

---

## 4. Layout Audit

### 4.1 Radius Mismatch — Spec vs. CSS

Every radius value in `DESIGN.md` is **2px larger** than the CSS:

| Variable | DESIGN.md | style.css | Delta |
|---|---|---|---|
| `--radius` | 12px | 10px | -2px |
| `--radius-sm` | 8px | 6px | -2px |
| `--radius-lg` | 16px | 14px | -2px |

This is a systematic error — the radii are consistently undershooting the spec.

### 4.2 Spacing Rhythm

The spec calls for a 4px base unit. The code predominantly uses multiples of 4px:
- `padding: 8px` (2×4), `12px` (3×4), `16px` (4×4), `20px` (5×4)
- `gap: 4px`, `margin-top: 8px`

**Offenders (non-4px values):**
- `style.css:415`: `#agents-content { padding: 8px; gap: 4px; }` — OK
- `style.css:422`: `.agent-card { gap: 8px; padding: 6px 8px; }` — vertical padding 6px (1.5× base)
- `style.css:526`: `.float-emu-controls { gap: 6px; padding: 6px; }` — 6px breaks rhythm
- `style.css:618`: `.activity-entry { gap: 8px; padding: 3px 8px; }` — 3px (0.75× base)
- `style.css:637`: `.thought-entry { padding: 5px 8px; }` — 5px
- `style.css:699`: `.chat-messages { gap: 6px; }` — 6px
- `style.css:750-751`: `.chat-input-area { gap: 8px; padding: 10px 14px; }` — 10px and 14px are 2.5× and 3.5× base

### 4.3 Container Overuse

The DOM is relatively flat:
```
#panoramic
  ├── #sidebar-left (game-section, agents-section)
  ├── #panel-splitter
  └── #chat-panel
```

Acceptable depth. No excessive wrapping.

### 4.4 Nested Cards

**No nested card anti-pattern found.** Cards are:
- `.agent-card` — list items in agents panel
- `.game-card` — list items in game library modal
- `.session-card` — list items in sessions modal
- `.imp-card` — list items in improvements modal

Each is a single-level card in a flat list. No card-inside-card pattern.

### 4.5 Sidebar Minimum Width

`style.css:55`: `#sidebar-left { min-width: 0; }` — allows sidebar to collapse to zero width. Combined with `style.css:1248` clamping `Math.max(200, ...)`, the effective minimum is 200px, but CSS `min-width: 0` means the splitter could be dragged to near-zero before JS clamps. This creates a UX gap (brief flash of collapsed sidebar before JS correction).

---

## 5. Motion Audit

### 5.1 Easing Curve

`style.css:22`: `--ease: cubic-bezier(0.16, 1, 0.3, 1)` — this is a standard ease-out curve with a slight overshoot at the end (the `y2 = 1` at `x2 = 0.3` means it hits the end value early and settles). Good choice. Matches the spec's "ease-out" intent.

### 5.2 Transition Durations

All transitions use 150-200ms, matching spec. Exceptions:
- `.section-content` uses `max-height 0.3s` — 300ms, within acceptable range
- `.log-panel` uses `animation: slideInRight 0.25s` — 250ms, matches spec
- `@keyframes fadeIn` uses 200ms — within range

### 5.3 Layout Property Animations — VIOLATION

`DESIGN.md:47`: *"No layout-animated properties (transform + opacity only)"*

**Found violations:**
1. `style.css:121`: `.collapse-arrow { transition: transform 0.2s var(--ease); }` — OK, transform
2. **`style.css:126-127`: `.section-content { transition: max-height 0.3s var(--ease); }`** — `max-height` IS a layout property. This triggers layout recalculations on every frame of the animation. VIOLATION.
3. `style.css:234`: `.ctrl-btn { transition: all 0.1s var(--ease); }` — `all` includes layout properties
4. `style.css:382`: `.btn-icon { transition: all 0.15s var(--ease); }` — `all` includes layout properties
5. `style.css:767-768`: `.chat-input-area textarea { transition: border-color ..., box-shadow ... }` — OK, no layout
6. `style.css:934`: `.tab-btn { transition: all 0.2s var(--ease); }` — `all` includes layout properties
7. `style.css:792`: `.btn-primary { transition: all 0.15s var(--ease); }` — `all` includes layout properties
8. `style.css:1161`: `.session-card { transition: border-color ..., background ... }` — OK
9. `style.css:1214`: `.game-card { transition: border-color ..., background ... }` — OK

The `transition: all` pattern on lines 234, 382, 934, 792 is lazy and can trigger non-opacity/non-transform transitions.

---

## 6. Anti-Pattern Audit (7 Absolute Bans)

### Ban 1: No gradient text (`background-clip: text`)
**PASS.** No gradient text found anywhere.

### Ban 2: No glassmorphism as default
**FAIL.**

`style.css:892`:
```css
.modal-overlay {
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(4px);
}
```
The modal overlay uses `backdrop-filter: blur()`, which is the defining characteristic of glassmorphism. While the overlay is a common use case for backdrop blur, the design spec explicitly bans this. Should use a solid `oklch(0 0 0 / 0.7)` overlay instead.

### Ban 3: No side-stripe borders on cards
**FAIL.**

1. `style.css:978-979`: `.imp-card` uses `border-top: 2px solid var(--orange)` — top-stripe border
2. `style.css:1159-1166`: `.session-card` (second definition) uses `border-left: 3px solid transparent` with `:hover { border-left-color: var(--accent) }` — left-stripe border
3. `style.css:986`: `.imp-card.imp-high { border-top-color: var(--red); }` — more top-stripe variants
4. `style.css:987`: `.imp-card.imp-low { border-top-color: var(--green); }` — more top-stripe variants

Note: The `session-card` and `game-card` each have **two conflicting CSS definitions** (lines 989-998 / 957-967 are the originals, lines 1157-1167 / 1209-1220 are enhanced overrides). The second definitions add the stripe borders. This suggests an incomplete refactor where enhanced styles were appended but the originals were never removed.

### Ban 4: No #000 or #fff — always tinted neutrals
**FAIL.** (See section 2.2 above.)

`#fff` found on 6 properties. `#000` is used in `data:image/svg+xml` favicon (minor) and `style.css:174` inline JS styles (`boxShadow: '0 8px 30px rgba(0,0,0,0.5)'` — acceptable for shadow opacity).

### Ban 5: No Inter font — SF Pro only
**PASS.** Using `-apple-system` / `SF Pro` / `Helvetica Neue`. No Inter import.

### Ban 6: No emoji in code or markup (user content exempt)
**FAIL** (moderate severity).

Emojis are used extensively in JS template strings that are injected as innerHTML:
- `app.js:94`: `addChatMessage('system', '🟢 Emulatore mGBA pronto')`
- `app.js:152`: `showToast('📋 Copiato!...)` 
- `app.js:263`: `addChatMessage('system', '⏪ Rewind...)`
- `app.js:506`: `addChatMessage('system', '🟢 Emulatore mGBA pronto')`
- `app.js:511`: `addChatMessage('system', '❌ Errore emulatore: ${err.message}')`
- `app.js:554`: `addChatMessage('system', '📀 Caricamento: ${title}...')`
- `app.js:561`: `addChatMessage('system', '✅ ${title} caricato!')`
- `app.js:574`: `addChatMessage('system', '💾 Savestate automatico caricato')`
- `app.js:633`: `addChatMessage('system', '💾 Savestate caricato')`
- `app.js:738`: `addChatMessage('system', next ? '🤖 Controllo AI attivato' : '✋ Controllo AI disattivato — puoi giocare manualmente')`
- `app.js:862-864`: Modal tab HTML with `📚 Giochi`, `📁 Sessioni`
- `app.js:966-968`: Session modal header with `📁 Dettaglio sessione`
- `app.js:978-979`: Improvements modal with `💡 Auto-Improvements`
- `app.js:1043-1064`: Settings modal with `⚙️ Impostazioni`, `🔊`, `🎤`, `🎮`, `🐧`, `⬡`
- `index.html:21`: Game section header SVG (acceptable — SVG, not emoji)
- `index.html:106`: `👁` through `🎮` in agent cards (visible UI — user content vs. markup)

These system messages and modal headers are arguably "content" rather than "code," but many are hardcoded in the JS layer and not user-generated. Using emoji as UI icons (like in modal headers) creates accessibility issues for screen readers and fails when the OS renders emoji differently.

### Ban 7: No neon/outer glow shadows
**PASS.** All shadows use standard `rgba(0,0,0,opacity)` — no colored glows.

### Additional Anti-Patterns

#### Hero-Metric Anti-Pattern
**PASS.** No hero section with large numbers/statistics.

#### Identical Card Grids
**MODERATE WARNING.** The agent cards (Vision, Battle, Explorer, Text, Memory, Controller) are all identical templates with only icon/name/status varying. For a status-monitoring panel this is acceptable, but the cards lack any visual distinction for active states — the `.agent-card.active` style only adds a subtle blue border (1px at `rgba(94,158,255,0.2)`) which is easy to miss, especially when monitoring multiple agents.

#### Modal-First Anti-Pattern
**PASS with note.** Settings, library, sessions, and improvements all use modals. For a tool of this scope (single-window developer tool), modals for secondary functions are appropriate. However, this means the user can access settings, library, sessions, and improvements only via modal — which is acceptable.

---

## 7. AI Slop Test

### 7.1 First-Order Reflexes

| Pattern | Found? | Details |
|---|---|---|
| Generic mesh-gradient blobs | **YES** | `#mesh-bg` with `.blob-a/b/c` — animated blur blobs, the classic AI slop signature. These are at least using OKLCH colors from the spec, but the pattern itself is an LLM default. |
| Loading shimmer skeleton | **YES** | `style.css:350-357` — linear-gradient shimmer animation. AI default pattern. |
| Generic fade-in on every entry | **YES** | All chat messages, activity entries, thoughts have `animation: fadeIn`. Creates a busy, "everything glows" feel. |
| `transition: all` | **YES** | 4 instances — lazy animation shorthand. |
| Gradient background loading state | **YES** | `.loading-skeleton` uses `background: linear-gradient(135deg, ...)` — the default shimmer pattern. |

### 7.2 Second-Order Reflexes

The interface is structurally coherent and follows its DESIGN.md (even if it doesn't implement OKLCH correctly). The slot-filler nature (emojis in every system message, identical agent cards) suggests some template-level generation.

The `/* ======================================== TABBED MODAL INTERFACE ======================================== */` comment block (`style.css:1104-1106`) and similar section headers are boilerplate that doesn't serve the end user.

---

## 8. Specific Improvement Recommendations

### CRITICAL — Color System

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| C1 | `style.css` | 4-17 | All colors use hex instead of OKLCH | Replace every hex value with the exact OKLCH from `DESIGN.md:4-16`. Example: `--bg-primary: oklch(0.12 0.005 260);` |
| C2 | `style.css` | 269, 399, 720, 785, 817 | `#fff` used on foreground elements | Replace with `oklch(0.98 0.005 260)` or `var(--text-primary)` |
| C3 | `style.css` | 133, 145 | `#111` and `#0a0a0a` hardcoded | Replace with `var(--bg-primary)` or `oklch(0.09 0.003 260)` |
| C4 | `app.js` | 523-531 | Hardcoded hex in fallback canvas | Use CSS custom properties via `getComputedStyle` or import as constants |

### CRITICAL — Radius Spec Compliance

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| C5 | `style.css` | 18-20 | Radii off by 2px from spec | Change to match DESIGN.md: `--radius: 12px`, `--radius-sm: 8px`, `--radius-lg: 16px` |

### HIGH — Anti-Pattern Violations

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| H1 | `style.css` | 892 | Glassmorphism overlay | Remove `backdrop-filter: blur(4px)`. Replace with solid `oklch(0 0 0 / 0.7)` |
| H2 | `style.css` | 979, 986-987, 1159-1165 | Side-stripe borders on .imp-card and .session-card | Remove border-top/border-left stripe patterns. Use background color or opacity for priority/active indicators |
| H3 | `style.css` | 126-127 | `max-height` animation on collapse | Replace with `grid-template-rows` transition or use `transform: scaleY()` + `overflow: hidden` |
| H4 | `style.css` | 234, 382, 934, 792 | `transition: all` | Replace with explicit property lists: `transition: background 0.15s var(--ease), color 0.15s var(--ease)` |

### HIGH — Dead Code

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| H5 | `style.css` | 989-998 | `.session-card` first definition (overridden by lines 1157-1167) | Remove duplicate — keep only the enhanced version (lines 1157+) |
| H6 | `style.css` | 955-967 | `.game-card` first definition (overridden by lines 1209-1220) | Remove duplicate — keep only the enhanced version (lines 1209+) |
| H7 | `style.css` | 1108-1186, 1207-1264 | Enhanced modal/session/game card classes: `.modal-tabs`, `.modal-tab`, `.tab-panel`, `.session-card-name/footer/entries`, `.game-card-icon/info/title/footer/sessions`, `.session-detail-*` | Remove — defined but never referenced in current HTML/JS |
| H8 | `style.css` | 1364-1390 | `.empty-state`, `.empty-state-icon`, `.empty-state-title`, `.empty-state-text` | Remove — not used; inline styles used instead in JS |
| H9 | `style.css` | 538-543 | `.dock-placeholder` | Remove — never used |

### MEDIUM — Typography & Spacing

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| M1 | `style.css` | 23 | Missing "SF Pro Display" | Update: `--font: -apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro", "Helvetica Neue", sans-serif` |
| M2 | `style.css` | Various | 1px-step type scale | Define custom properties: `--text-xs: 10px; --text-sm: 12px; --text-base: 14px; --text-lg: 16px; --text-xl: 20px`. Replace all hardcoded font-size values |
| M3 | `style.css` | 422, 526, 618, 637 | Non-4px spacing values | Round to nearest 4px: `6px`→`8px` or `4px`; `3px`→`4px`; `5px`→`4px`; `10px`→`8px` or `12px`; `14px`→`12px` or `16px` |
| M4 | `style.css` | 55 | `min-width: 0` on sidebar | Set `min-width: 200px` to match JS logic and prevent collapse flash |

### MEDIUM — Motion

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| M5 | `style.css` | 121 | `.collapse-arrow` uses 200ms for downward, no upward variant | Ensure all motion is 150-200ms consistently. 200ms is fine |
| M6 | `style.css` | 1000 | `@keyframes fadeIn` uses 200ms with 4px translateY | Good — uses transform+opacity. Acceptable |

### MEDIUM — Code Quality

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| M7 | `app.js` | 862-864, 966-968, 978-979, 1043-1064 | Emoji in innerHTML for modal headers | Replace emoji icons with inline SVGs (matching the pattern in `index.html`) or remove |
| M8 | `app.js` | 94, 506, 511, 554, 561, 574, 633, 738 | Emoji in system messages | Acceptable as user-facing content — but consider replacing with subtle SVG indicators for accessibility |
| M9 | `app.js` | 379 | `agent.status` class applied but `thinking` status has no CSS | Add `.agent-card.thinking` styles or use only `active`/`idle` statuses |
| M10 | `style.css` | 1077-1097 | Mesh-blob backgrounds | Consider removing entirely for a cleaner interface, or reduce opacity further (currently 0.3-0.5 at source, then 0.08 on the blob) |

### LOW — Polish

| # | File | Line(s) | Issue | Recommendation |
|---|---|---|---|---|
| L1 | `style.css` | 1 | Universal selector reset | Acceptable, but consider `box-sizing: border-box` inheritance pattern instead |
| L2 | `app.js` | 1302 | `console.log` with emoji | Remove or make debug-only |
| L3 | `style.css` | 1104-1106 | Boilerplate comment blocks | Remove — adds noise, serves no purpose |

---

## Summary

| Category | Count | Critical |
|---|---|---|
| Spec compliance failures | 2 (OKLCH, Radii) | C1-C5 |
| Absolute ban violations | 3 (glassmorphism, side-stripe, #fff) | H1-H2 |
| AI slop patterns | 4 (blobs, shimmer, fadeIn, `all`) | H4 |
| Dead CSS code | ~150 lines | H5-H9 |
| Spacing rhythm breaks | 7+ instances | M3 |
| Emoji in code | 15+ occurrences | M7-M8 |
| Motion layout violations | 1 (`max-height`), 4 (`all`) | H3-H4 |
| Missing CSS for JS states | 1 (`thinking`) | M9 |

The interface is structurally sound and conceptually well-organized, but its **execution diverges from the DESIGN.md spec** at the token level (colors, radii) and includes several preventable anti-patterns (dead code from incomplete refactors, glassmorphism, side-stripe borders, `transition: all`).

**Priority 0 fix:** Convert all hex colors to OKLCH. This touches every visual and is the single biggest gap between spec and implementation.
