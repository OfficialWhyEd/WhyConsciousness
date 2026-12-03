# WhyPost (Ypost) — Official Design System

## 1. Visual Theme & Atmosphere

**Core personality:** 8-bit pixel art meets modern developer tool. Retro-gaming warmth fused with premium SaaS precision.

**Vibe keywords:**
- Pixel-perfect, hard-edged, rectangular geometry
- Dark terminal roots with warm orange soul
- Playful but not childish — the spider is a companion, not a toy
- Chunky, chibi proportions (low center of gravity, friendly presence)
- Every pixel is intentional — no anti-aliasing, no bezier curves, no gradients on mascot

**The paradox the design lives in:**
- The *mascot* is strict 8-bit pixel art (pure `<rect>`, no curves, no paths)
- The *UI chrome* around it is modern, clean, premium developer tool
- The *bridge* is the orange accent system — the pixel spider glows orange on a modern dark canvas
- This hybrid says: *"We're fun but we're serious. We're nostalgic but we ship."*

**Atmosphere rules:**
- Dark background always (#0d0d0d main, #161616 elevated surfaces)
- Orange (#FF6F20) is the single source of warmth — never use secondary accent colors to compete
- White text on dark backgrounds, never dark text on light backgrounds (inverted terminal aesthetic)
- Slight CRT/scanline feeling allowed in hero/terminal sections via `repeating-linear-gradient` overlay at 10% opacity
- Never use box-shadows on the pixel mascot itself (pixel art lives in flat color space)

---

## 2. Color Palette & Roles

### Brand Core

| Token | Value | Usage |
|-------|-------|-------|
| `--brand-orange` | `#FF6F20` | Primary accent, idle body/badge, CTA buttons, active state |
| `--brand-orange-dark` | `#C44E11` | Hover state, pressed state, alert body replacement |
| `--brand-orange-dim` | `#FF884D` | SVG dark-mode fallback (for light-themed contexts) |
| `--brand-orange-glow` | `rgba(255, 111, 32, 0.3)` | Ambient glow behind mascot in hero sections |

### Surface & Background

| Token | Value | Usage |
|-------|-------|-------|
| `--surface-base` | `#0d0d0d` | Page background, deepest layer |
| `--surface-raised` | `#161616` | Cards, panels, elevated containers |
| `--surface-overlay` | `#1a1a1a` | Modals, dropdowns, tooltips |
| `--surface-hover` | `#222222` | Hover state for interactive surfaces |
| `--surface-terminal` | `#0a0a0a` | Terminal output frame background |
| `--surface-inset` | `#111111` | Input fields, code blocks, inset areas |

### Border & Divider

| Token | Value | Usage |
|-------|-------|-------|
| `--border-subtle` | `#1e1e1e` | Default dividers, card borders |
| `--border-default` | `#2a2a2a` | Interactive element borders, frames |
| `--border-strong` | `#333333` | Focus rings, active borders |
| `--brand-border` | `#FF6F20` | Accent borders, selected state, pixel frames |

### Text

| Token | Value | Usage |
|-------|-------|-------|
| `--text-primary` | `#e8e8e8` | Body text, primary labels |
| `--text-secondary` | `#a0a0a0` | Secondary labels, description text |
| `--text-tertiary` | `#666666` | Placeholder, disabled, muted |
| `--text-inverse` | `#0d0d0d` | Text on orange/brand backgrounds |
| `--text-link` | `#FF6F20` | Links, inline code accents |

### Semantic States

| Token | Value | Usage |
|-------|-------|-------|
| `--state-success` | `#22c55e` | Celebrating state, published, success badge |
| `--state-error` | `#D32F2F` | Failed state, error badge, destructive actions |
| `--state-warning` | `#f59e0b` | Alert state, rate-limit warning |
| `--state-info` | `#3b82f6` | Thinking state, processing, info badge |
| `--state-sleep` | `#8b5cf6` | Sleeping state, inactive indicator |

### Mascot Palette (Pixel Grid Colors)

| Name | Hex | Role |
|------|-----|------|
| Body core | `#FF6F20` | Main body segments (idle, thinking, working) |
| Body dark | `#C44E11` | Body shadows, leg roots, under-segment |
| Body highlight | `#FF884D` | Top-edge pixel highlights on body |
| Body error | `#D32F2F` | Full body in failed/alert states |
| Eye white | `#FFFFFF` | Eye background, catchlight |
| Eye pupil | `#000000` | Pupil, catchlight core |
| Eye closed | `#FF6F20` | Closed eye line (sleeping state uses body color) |
| Sleep bubble | `#a0a0a0` | Zzz bubbles in sleeping state |
| Confetti | `#FF6F20`, `#22c55e`, `#3b82f6`, `#f59e0b` | Celebrating confetti pixels |

---

## 3. Typography Rules

### Primary Stack (UI)

```
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### Monospace Stack (Terminal, Code, Mascot Coordinates)

```
font-family: 'JetBrains Mono', 'Fira Code', 'Cascadia Code', 'SF Mono', 'Consolas', monospace;
```

### Size Scale

| Name | Size | Line Height | Weight | Usage |
|------|------|-------------|--------|-------|
| `--fs-micro` | 11px | 14px | 400 | Badge text, pixel coordinate labels |
| `--fs-caption` | 12px | 16px | 400 | Terminal timestamps, helper text |
| `--fs-small` | 13px | 18px | 400 | Secondary body text, metadata |
| `--fs-body` | 14px | 20px | 400 | Primary body, terminal output |
| `--fs-body-large` | 15px | 22px | 450 | Lead body text |
| `--fs-subhead` | 16px | 24px | 500 | Section headings, card titles |
| `--fs-h4` | 18px | 26px | 600 | Small page headings |
| `--fs-h3` | 22px | 30px | 600 | Medium headings |
| `--fs-h2` | 28px | 36px | 650 | Large section headings |
| `--fs-h1` | 36px | 44px | 700 | Page hero title |
| `--fs-display` | 48px | 54px | 750 | Marketing hero, splash |

### Terminal-Specific (CLI Output)

```
font-family: 'JetBrains Mono', monospace;
font-size: 14px;
line-height: 1.4;
font-weight: 450;
letter-spacing: 0;
-webkit-font-smoothing: none;  /* Keep terminal text crisp */
font-smooth: never;
```

### Rules

- UI text is **always** left-aligned. Never center-align body text.
- Terminal output uses the monospace stack at 14px minimum.
- Code snippets inline use monospace at 13px.
- Headings in the orange accent color are reserved for hero/mascot sections only.
- Never use font weights below 400 for body text — readability on dark backgrounds demands weight.
- Pixel art labels (grid coordinates, state names) use `--fs-micro` in `--text-tertiary`.

---

## 4. Component Stylings

### 4A. Spider Mascot SVG Component

**File location:** `design/mascot/reference/`

**Base attributes:**
```svg
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 24 24"
     shape-rendering="crispEdges"
     style="image-rendering: pixelated;">
```

**Construction rules:**
- **Zero `<path>` or `<circle>` elements** — pure `<rect>` geometry only
- Grid: 24×24 logical pixel matrix (each rect = 1×1 unit)
- Leg-root clip mask via `<clipPath>` matching lower torso boundary
- `shape-rendering: crispEdges` on the SVG
- `image-rendering: pixelated` on the CSS container

**Seven states and their visual deltas:**

| State | Body | Legs | Eyes | Effect |
|-------|------|------|------|--------|
| **Idle** | Full `#FF6F20` | Relaxed downward, 4 pairs symmetrical | Open, catchlight centered | Gentle Y oscillation ±1px (2000ms period) |
| **Thinking** | `#FF6F20` | Still, relaxed | Catchlight panning left→right | Pedipalps (front appendages) alternate every 4 frames |
| **Working** | Tilt forward 20° (`transform: rotate(5deg)`) | Angled forward, "running" | Focused, catchlight forward | Faster breathing (800ms period) |
| **Celebrating** | `#FF6F20` | Spread wide, raised | Wide open, big catchlight | Parabolic Y arc (-50% peak), squash on landing |
| **Alert** | `#D32F2F` | Tense, pulled in | Narrowed | Micro-shake X axis ±2px at 10Hz |
| **Failed** | `#D32F2F` flat | Drooped | Crossed pupils (both pupils shift inward 2px) | Body squashed flat (scaleY 0.4) |
| **Sleeping** | `#FF6F20` dimmed (opacity 0.6) | Folded under body | Closed (horizontal 1px rect, `#FF6F20`) | Zzz bubble drifts up at 1px/4 frames |

**Celebration confetti spec:**
```json
{
  "count": 12,
  "colors": ["#FF6F20", "#22c55e", "#3b82f6", "#f59e0b"],
  "particles": "4×4px rect elements",
  "trajectory": "parabolic arc, random X spread ±50% from center",
  "duration": "60 frames"
}
```

### 4B. Status Badge (State Indicator)

A compact 3×16px badge that pairs with the mascot state.

```css
.why-badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 2px; /* subtle, not rounded — pixel-friendly square corners */
  font-family: 'JetBrains Mono', monospace;
  font-size: 11px;
  font-weight: 500;
  line-height: 16px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}
```

| State | Background | Text Color | Label |
|-------|-----------|------------|-------|
| Idle | `#1a1a1a` border `#333` | `#a0a0a0` | IDLE |
| Thinking | `rgba(59, 130, 246, 0.15)` | `#3b82f6` | THINK |
| Working | `rgba(255, 111, 32, 0.15)` | `#FF6F20` | WORK |
| Celebrating | `rgba(34, 197, 94, 0.15)` | `#22c55e` | DONE |
| Alert | `rgba(245, 158, 11, 0.15)` | `#f59e0b` | ALERT |
| Failed | `rgba(211, 47, 47, 0.15)` | `#D32F2F` | FAIL |
| Sleeping | `rgba(139, 92, 246, 0.15)` | `#8b5cf6` | SLEEP |

### 4C. Terminal Output Frame

The container that renders the ANSI/text version of the mascot.

```css
.why-terminal {
  background: #0a0a0a;
  border: 1px solid #1e1e1e;
  border-radius: 4px;
  padding: 16px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 14px;
  line-height: 1.4;
  color: #e8e8e8;
  overflow: auto;
  min-height: 120px;
  width: 100%;
}
```

**ANSI rendering rules:**
- 24-bit color escapes: `\e[38;2;R;G;Bm` for foreground, `\e[48;2;R;G;Bm` for background
- Half-block character `▄` (U+2584) for 2:1 vertical pixel ratio
- Each character cell = 2 vertical pixels (upper half = background, lower half = foreground)
- Color state tracking to minimize escape sequence changes (performance optimization)
- Adaptive width: check TTY width, switch to compact mode below 50 columns
- `stty size` polling with 5s TTL cache for terminal height detection

**State text indicators (when mascot not rendered):**
| State | Text |
|-------|------|
| Idle | `[OO]` |
| Thinking | `[**]` |
| Working | `[^^]` |
| Celebrating | `[ \─/ ]` |
| Alert | `[!!]` |
| Failed | `[XX]` |
| Sleeping | `[ - - ] zZ` |

### 4D. App Icon (macOS Squircle)

```css
.why-app-icon {
  /* macOS squircle: 22.37% corner radius with 60% Figma smoothing */
  border-radius: 22.37%;
  /* The smoothing is achieved via SVG clipPath, not CSS */
  overflow: hidden;
  background: #0d0d0d;
}
```

**Squircle SVG clip path:**
```svg
<clipPath id="squircle" clipPathUnits="objectBoundingBox">
  <path d="M0.5,0 C0.724,0 0.895,0.012 1,0.035 C1.013,0.044 1.022,0.056 1.03,0.068 C1.047,0.089 1.064,0.113 1.076,0.14 ..." />
</clipPath>
```
*Note: Use a 60% Figma-smoothing squircle path extracted from design tools.*

**Safe margin:** 10-15% from each edge — the mascot must never touch the squircle boundary.

**Drop shadow:** 10px Gaussian blur drop shadow (`filter: drop-shadow(0 0 10px rgba(255, 111, 32, 0.4))`)

**Double-stroke masking:** SVG `outline` or nested `<rect>` strokes for crisp borders at small sizes.

### 4E. Favicon Suite

| File | Size | Format | Notes |
|------|------|--------|-------|
| `favicon.ico` | 16×16 + 32×32 | ICO | Contains both sizes in one file |
| `favicon-16x16.png` | 16×16 | PNG | Fallback for modern browsers that prefer PNG |
| `favicon-32x32.png` | 32×32 | PNG | Standard tab favicon |
| `apple-touch-icon.png` | 180×180 | PNG | Opaque background (#0d0d0d), apple touch icon |
| `favicon.svg` | Vector | SVG | Inline `<svg>` with `viewBox="0 0 24 24"`, must include dark-mode `@media (prefers-color-scheme: dark)` CSS |

**Favicon SVG template:**
```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
  <style>
    @media (prefers-color-scheme: dark) {
      .body { fill: #FF884D; }
    }
  </style>
  <!-- Pixel spider at 24×24, centered, with 2px padding -->
  <rect class="body" x="8" y="10" width="8" height="6" fill="#FF6F20" />
  ...
</svg>
```

### 4F. Pixel Art Frame/Border

A decorative pixel-border motif used around hero sections, cards, and the mascot container.

```css
.why-pixel-frame {
  border: 2px solid #FF6F20;
  box-shadow:
    inset -2px -2px 0 0 #C44E11,
    inset 2px 2px 0 0 #FF884D;
  /* Creates a raised pixel-art bevel effect */
}
```

Alternative for inline use (pixel-corner brackets):
```css
.why-pixel-corner {
  position: relative;
}
.why-pixel-corner::before,
.why-pixel-corner::after {
  content: '';
  position: absolute;
  width: 8px;
  height: 8px;
  border: 2px solid #FF6F20;
}
.why-pixel-corner::before {
  top: -4px;
  left: -4px;
  border-right: none;
  border-bottom: none;
}
.why-pixel-corner::after {
  bottom: -4px;
  right: -4px;
  border-left: none;
  border-top: none;
}
```

---

## 5. Layout Principles

### Grid System

```
--grid-columns: 12;
--grid-gap: 16px;
--grid-gap-lg: 24px;
--grid-gap-xl: 32px;
```

- Standard page max-width: `1200px`
- Terminal/hero width: `100%` with `max-width: 960px`
- Mascot container width: `auto` with `min-width: 120px` (never smaller, legs will clip)

### Spacing Scale

Based on 4px increments (pixel-grid aligned):

| Token | PX | REM | Usage |
|-------|----|-----|-------|
| `--space-1` | 4px | 0.25rem | Micro gaps, icon padding |
| `--space-2` | 8px | 0.5rem | Tight element spacing, badge padding |
| `--space-3` | 12px | 0.75rem | Label-to-input gap |
| `--space-4` | 16px | 1rem | Standard gap, card padding |
| `--space-5` | 20px | 1.25rem | Section padding |
| `--space-6` | 24px | 1.5rem | Card group gap |
| `--space-8` | 32px | 2rem | Section margin |
| `--space-10` | 40px | 2.5rem | Hero padding |
| `--space-12` | 48px | 3rem | Page section separation |
| `--space-16` | 64px | 4rem | Major layout gaps |
| `--space-20` | 80px | 5rem | Hero section vertical spacing |

**Rule:** Use multiples of 4px exclusively. The mascot's 24×24 grid is built on 1px = 1px at native size. When scaling up, use integer multipliers (2×, 3×, 4×) to maintain crisp edges.

### Mascot Layout Placement

```
┌──────────────────────────────────────────┐
│                                          │
│   ┌──────────────┐                       │
│   │   Spider     │   Title / Content     │
│   │   Mascot     │   Area               │
│   │   (120px)    │                      │
│   └──────────────┘                       │
│                                          │
│   Status Badge                           │
│   Terminal Output                        │
│                                          │
└──────────────────────────────────────────┘
```

- Mascot is always left-anchored, content flows right
- In terminal-only mode, mascot text occupies the full width
- On app icon, mascot is centered in the squircle with 10-15% safe margin

---

## 6. Depth & Elevation

### Shadow Tokens

```css
--shadow-none: none;
--shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
--shadow-md: 0 2px 8px rgba(0, 0, 0, 0.4);
--shadow-lg: 0 4px 16px rgba(0, 0, 0, 0.5);
--shadow-xl: 0 8px 32px rgba(0, 0, 0, 0.6);
--shadow-glow-orange: 0 0 20px rgba(255, 111, 32, 0.25);
--shadow-glow-red: 0 0 20px rgba(211, 47, 47, 0.25);
```

**App icon shadow:**
```
filter: drop-shadow(0 0 10px rgba(255, 111, 32, 0.4));
```

**Rule box-shadow on mascot:** Never. The pixel spider lives in flat color space. Glows are applied to the *container*, not the spider.

### Z-Index Scale

| Level | Value | Usage |
|-------|-------|-------|
| Base | 0 | Page content |
| Raised | 10 | Cards, panels |
| Mascot | 20 | Mascot container (above content, below overlays) |
| Overlay | 30 | Dropdowns, tooltips |
| Modal | 40 | Modals, dialogs |
| Notification | 50 | Toast notifications |
| Confetti | 60 | Celebration confetti (highest) |

---

## 7. Animation & Motion

### Global Spring Physics

All mascot motion uses Remotion's `spring()` with the core preset:

```ts
spring({
  stiffness: 140,
  damping: 11,
  mass: 1.2,
})
```

This produces a natural squash-and-stretch feel — bouncy but not cartoonish. The higher mass (1.2 vs default 1) gives the spider weight appropriate for a chunky pixel character.

### State Transition Parameters

| Transition | Duration | Easing | Property |
|-----------|----------|--------|----------|
| Idle → Thinking | 300ms | `ease-in-out` | Eye catchlight position |
| Idle → Working | 200ms | `ease-out` | Body rotation, leg positions |
| Working → Celebrating | 100ms | `ease-in` | Squash compression (pre-jump) |
| Celebrating flight | 600ms | Spring (above) | Y translation |
| Celebrating landing | 200ms | Spring (above) | Scale Y squish + recovery |
| Idle → Alert | 80ms | `steps(2)` | Color swap (instant, no fade) |
| Alert → Failed | 150ms | `ease-in` | Body compression, eye cross |
| Idle → Sleeping | 800ms | `ease-in-out` | Opacity fade + limb fold |
| Sleeping → Idle | 200ms | `ease-out` | Instant pop awake |

### State Timing

| State | Duration | Notes |
|-------|----------|-------|
| Idle breathing | 2000ms period | Squat→stand→squat cycle |
| Thinking twitch | 4 frames per alternation | 66ms at 60fps |
| Working breathing | 800ms period | Faster, more alert |
| Celebrating leap | 60 frames total | 0-15% squash, 15-80% flight, 80-100% splat |
| Alert shake | 10Hz oscillation | ±2px on X axis |
| Sleep bubble | Drift up 1px per 4 frames | Fade out at top |

### CSS Transition Defaults

```css
--ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-out-expo: cubic-bezier(0.87, 0, 0.13, 1);
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
--duration-fast: 150ms;
--duration-normal: 250ms;
--duration-slow: 400ms;

/* Apply to UI elements */
transition: all var(--duration-normal) var(--ease-out-expo);
```

### Confetti Particle Spec

```ts
const CONFETTI = {
  count: 12,
  colors: ['#FF6F20', '#22c55e', '#3b82f6', '#f59e0b'],
  shape: 'rect' as const,
  size: { width: 4, height: 4 },
  trajectory: {
    type: 'parabolic' as const,
    peak: '50% of container',
    spreadX: '±50% from center',
  },
  duration: 60, // frames at 60fps
  stagger: 2,   // frames between each particle launch
  fadeOut: true,
};
```

---

## 8. Do's and Don'ts

### Do

- Do build the mascot from **pure `<rect>` elements** only — no `<path>`, no `<circle>`, no `<ellipse>`
- Do use `shape-rendering: crispEdges` on SVG and `image-rendering: pixelated` on containers
- Do keep the mascot in a **24×24 logical viewBox** at all scales
- Do scale the mascot by **integer multipliers only** (1×, 2×, 3×, 4×) to preserve pixel edges
- Do use the orange accent (#FF6F20) as the **single source of warmth** on the dark canvas
- Do use `spring()` with the core preset for all mascot motion
- Do apply the squircle clip path to the macOS app icon
- Do keep 10-15% safe margin around the mascot in the app icon
- Do use 24-bit ANSI color escapes for terminal rendering with color-state tracking
- Do switch to compact mode below 50 terminal columns
- Do use the half-block character `▄` for 2:1 pixel ratio in terminal output
- Do apply double-stroke masking for crisp SVG borders at small sizes

### Don't

- Don't use curves, rounded corners, or anti-aliasing on the mascot SVG
- Don't apply `box-shadow` directly on the mascot — use container glow only
- Don't use the green accent (#22c55e) for anything except success/confirm states
- Don't mix multiple accent colors — the orange is the hero
- Don't let the mascot touch the safe margin boundary of the app icon
- Don't use CSS animations for terminal-rendered mascot — use frame-by-frame ANSI output
- Don't center-align body text (headings are the exception)
- Don't use font weights below 400 on dark backgrounds
- Don't fade the mascot between alert/normal states — alert swaps colors instantly with `steps(2)`
- Don't render more than 12 confetti particles — pixel art needs restraint
- Don't forget the dark-mode media query in the favicon SVG

---

## 9. Responsive Behavior

### Mascot Scaling Across Platforms

| Platform | Size | Format | Details |
|----------|------|--------|---------|
| Web hero | 120×120px | SVG | `viewBox="0 0 24 24"`, scaled 5× |
| Web inline | 48×48px | SVG | 2× scale, used in status badges |
| Web small | 24×24px | SVG | 1× scale, used in nav/footer |
| Terminal (wide) | ~60×30 chars | ANSI/ASCII | Full mascot, 24×24 virt px using ▄ chars |
| Terminal (compact) | ~24×24 chars | ANSI/ASCII | Simplified 12×12 virt px version |
| Terminal (minimal) | 5×3 chars | Text | State indicator only (`[OO]`, `[**]`, etc) |
| macOS app icon | 1024×1024px | PNG (exported from SVG) | Squircle clipped |
| macOS app icon (dock) | 64×64px | PNG | Downscaled with crisp rendering |
| Favicon 32×32 | 32×32px | PNG | 1.33× scale, simplified details |
| Favicon 16×16 | 16×16px | ICO/PNG | Minimal — body+eyes only, no legs |
| Apple touch icon | 180×180px | PNG | 7.5× scale with #0d0d0d background |

### Breakpoint Rules

```css
/* Terminal responsive */
@media (max-width: 768px) {
  .why-mascot-container { width: 80px; }
  .why-terminal { font-size: 12px; }
}

@media (max-width: 480px) {
  .why-mascot-container { width: 48px; }
  .why-terminal { font-size: 11px; }
}

/* Hide full mascot, show text indicator only in very cramped spaces */
@media (max-width: 360px) {
  .why-mascot-svg { display: none; }
  .why-mascot-text-indicator { display: inline-block; }
}
```

### Favicon Fallback Chain

```html
<link rel="icon" type="image/svg+xml" href="/favicon.svg">
<link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
<link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
<link rel="shortcut icon" href="/favicon.ico">
```

---

## 10. Agent Prompt Guide

Reusable prompts for generating WhyPost components with AI agents.

### 10A. Generate Mascot SVG (Any State)

```
Generate an SVG of an 8-bit pixel-art jumping spider mascot for WhyPost.
ViewBox: 0 0 24 24.
Grid: 24x24 logical pixels.
Build entirely from <rect> elements — NO <path>, <circle>, or <ellipse>.
Colors: body #FF6F20, body shadow #C44E11, eye white #FFFFFF, pupil #000000.
State: {{STATE}} ({{STATE_DESCRIPTION}}).
Use shape-rendering="crispEdges".
Legs must be clipped by a <clipPath> matching the lower torso boundary.
Mascot should be centered, chunky, chibi proportions, low center of gravity.
Include 4 pairs of legs (8 total), symmetrical.
```

With state descriptions:
- **Idle:** Standing upright, legs relaxed downward, eyes open with centered catchlight
- **Thinking:** Standing upright, eyes with catchlight panning left, pedipalps (front small appendages) alternating
- **Working:** Tilted forward ~20°, legs angled forward in running pose, focused eyes
- **Celebrating:** Mid-leap, legs spread wide and raised, eyes wide open
- **Alert:** Body color #D32F2F, legs tense and pulled in, narrowed eyes
- **Failed:** Body color #D32F2F, body squashed flat, eyes crossed (pupils shifted inward 2px), legs drooped
- **Sleeping:** Body opacity 0.6, legs folded under body, eyes closed (horizontal 1px rect in #FF6F20), small Zzz bubble drifting up

### 10B. Generate Terminal ANSI Renderer

```
Generate a TypeScript function that renders the WhyPost spider mascot as ANSI art
in the terminal. Use the half-block character ▄ (U+2584) for 2:1 vertical pixel ratio.
Output 24-bit color escapes: \e[38;2;R;G;Bm for foreground (upper half),
\e[48;2;R;G;Bm for background (lower half).

Implement:
- Color state tracking to minimize escape sequence changes (performance)
- Adaptive width: check TTY columns, switch to compact mode below 50 cols
- stty size polling with 5s TTL cache
- Compact mode: 12x12 simplified version
- Minimal mode: state text indicator only [OO], [**], etc.
- Pixel mapping from the 24x24 grid to character cells
```

### 10C. Generate macOS App Icon

```
Generate a macOS app icon for WhyPost.
Format: 1024x1024 PNG.
Background: #0d0d0d (opaque).
Shape: Squircle with 22.37% corner radius and 60% Figma smoothing.
The squircle must be implemented as an SVG <clipPath> on the <image>.
Mascot: the 24x24 pixel spider, centered, scaled up by 42x to ~1000px.
Safe margin: 10-15% from each squircle edge.
Drop shadow: 10px Gaussian blur, rgba(255, 111, 32, 0.4).
Use double-stroke masking for crisp borders at small sizes.

Output: macOS .icns compatible PNG and SVG source.
```

### 10D. Generate Remotion Animation Component

```
Create a React + Remotion component for the WhyPost spider mascot animation.
State: {{STATE}} ({{STATE_DESCRIPTION}}).
Duration: {{DURATION_FRAMES}} frames at 60fps.

Use `spring({ stiffness: 140, damping: 11, mass: 1.2 })` for all motion.
Build the spider as SVG <rect> elements in a 24x24 viewBox.

For Celebrating state:
- Frame 0-15: Squash (scaleY 0.7, scaleX 1.15)
- Frame 15-80: Flight (Y translation parabolic arc, peak at -50% of container)
- Frame 80-100: Splat landing (scaleY 0.6, scaleX 1.2, then spring recovery)

Use <AbsoluteFill> and <Sequence> for multi-phase animation.
```

### 10E. Generate Status Badge Component

```
Generate a React component for WhyPost's mascot state badge.
Props: { state: 'idle' | 'thinking' | 'working' | 'celebrating' | 'alert' | 'failed' | 'sleeping' }

Style:
- Inline-flex, gap 4px, padding 2px 8px
- Border-radius: 2px
- Font: JetBrains Mono, 11px, 500 weight, uppercase, letter-spacing 0.5px
- Background: state-specific rgba at 15% opacity
- Text color: state-specific solid color

State colors:
- idle: bg rgba(160,160,160,0.15), text #a0a0a0, label IDLE
- thinking: bg rgba(59,130,246,0.15), text #3b82f6, label THINK
- working: bg rgba(255,111,32,0.15), text #FF6F20, label WORK
- celebrating: bg rgba(34,197,94,0.15), text #22c55e, label DONE
- alert: bg rgba(245,158,11,0.15), text #f59e0b, label ALERT
- failed: bg rgba(211,47,47,0.15), text #D32F2F, label FAIL
- sleeping: bg rgba(139,92,246,0.15), text #8b5cf6, label SLEEP
```

### 10F. Generate Favicon Suite

```
Generate a favicon suite for WhyPost.

1. favicon.svg — SVG with viewBox 0 0 24 24, inline <style> with @media (prefers-color-scheme: dark) { .body { fill: #FF884D; } }, pixel spider built from <rect> elements
2. favicon-32x32.png — 32px PNG, simplified spider (body + eyes, minimal detail), #0d0d0d bg
3. favicon-16x16.png — 16px PNG, minimal spider (just body core + eyes, no legs)
4. apple-touch-icon.png — 180x180 PNG, #0d0d0d opaque bg, spider centered with 10% safe margin
5. favicon.ico — ICO file containing both 16x16 and 32x32

All spider art uses 8-bit pixel aesthetic: pure rects, no curves, crisp edges.
```

### 10G. Generate Celebration Confetti Component

```
Generate a Remotion component for WhyPost celebration confetti.
Particles: 12 rect elements (4x4px each).
Colors: #FF6F20, #22c55e, #3b82f6, #f59e0b (3 particles per color).
Duration: 60 frames at 60fps.
Trajectory: Parabolic arc, each particle has random X spread ±50% from center.
Stagger: Launch every 2 frames.
Fade: Particles fade out over last 20 frames.
Container: position relative, confetti is absolute positioned.
Use spring() for landing bounce.
```
