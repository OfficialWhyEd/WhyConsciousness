# WhyEmuGba Design Reference

> Complete design token specification for WhyEmuGba — a real-time AI-to-GBA bridge. Premium dark UI, pixel-perfect canvas rendering, sub-agent control panel. Inspired by Vercel, Linear, and Apple design philosophies.

---

## 1. Brand Essence

### 1.1 Product Identity

WhyEmuGba is a **SuperRealTime bridge** between opencode (AI coding agent) and a GBA emulator. It is a control panel for the AI — every pixel serves function.

- **Register:** product (UI serves the tool)
- **Tone:** technical, dark, precise, premium
- **Vibe:** Apple's Terminal meets mGBA — minimal chrome, no fluff
- **Target user:** Edoardo — macOS developer, GBA/pokémon fan, expects native macOS quality

### 1.2 Personality

| Attribute | Manifestation |
|-----------|--------------|
| Technical | SF Mono for logs, minimal UI chrome, keyboard-first controls |
| Dark       | OKLCH-blue-tinted deep blacks, no pure `#000` or `#fff` |
| Precise    | 4px grid, consistent spacing, pixel-perfect canvas rendering |
| Premium    | Native macOS feel — SF fonts, subtle blur, squircle radii, no neon/glow |

### 1.3 Anti-References

- ❌ Discord web client
- ❌ Generic SaaS dashboards
- ❌ Neon glows, RGB lighting effects
- ❌ RetroArch default theme
- ❌ Gradient text (`background-clip: text`)
- ❌ Glassmorphism as default
- ❌ Inter font — SF Pro only
- ❌ Custom cursors
- ❌ Emoji in code/markup
- ❌ Bounce/elastic animations
- ❌ Outer glow shadows

### 1.4 Strategic Principles

1. The UI is a control panel for the AI — every pixel serves function
2. Dark mode is non-negotiable (terminal user at night)
3. Native macOS feel — SF fonts, subtle blur, squircle radii, minimal chrome
4. The emulator viewport is the hero — never crop, never overlap, always pixel-perfect
5. Chat is primary input method; game canvas is primary output
6. Sub-agents are live tiles, not log lines — show status at a glance

---

## 2. Color System

### 2.1 Primary Palette (OKLCH)

All colors use OKLCH for perceptual uniformity. Blue-tinted neutral base (260° hue).

```css
/* Surface colors — deep neutral with subtle blue tint */
--em-bg-primary:   #0d0d0d;   /* oklch(0.12 0.005 260) — page background, deepest */
--em-bg-secondary: #161616;   /* oklch(0.16 0.008 260) — panel/sidebar background */
--em-bg-card:      #1e1e1e;   /* oklch(0.20 0.010 260) — elevated surface, section headers */
--em-bg-hover:     #282828;   /* oklch(0.24 0.012 260) — hover state for cards/buttons */
--em-bg-canvas:    #111111;   /* oklch(0.14 0.006 260) — canvas container background */
--em-bg-canvas-inner: #0a0a0a; /* oklch(0.10 0.004 260) — canvas element background */
```

### 2.2 Text Colors

```css
--em-text-primary:   #e8e8e8;   /* oklch(0.92 0.005 260) — primary body text */
--em-text-secondary: #888888;   /* oklch(0.55 0.015 260) — secondary/meta text */
--em-text-muted:     #555555;   /* oklch(0.35 0.010 260) — labels, timestamps, quiet UI */
--em-text-on-accent: #ffffff;   /* oklch(1.00 0.000 260) — text on accent backgrounds */
```

### 2.3 Accent Colors

```css
--em-accent:     #5e9eff;   /* oklch(0.62 0.180 260) — electric blue, primary interactive */
--em-accent-dim: #3a6fcf;   /* oklch(0.48 0.140 260) — pressed/active state, chat bubbles */
```

### 2.4 Semantic Colors

```css
--em-green:  #34c759;   /* oklch(0.62 0.180 145) — connection alive, success states */
--em-orange: #ff9f0a;   /* oklch(0.65 0.180 070) — warnings, decision timers, manual mode */
--em-red:    #ff453a;   /* oklch(0.55 0.200 025) — errors, notification badges */
--em-purple: #bf5af2;   /* oklch(0.58 0.180 300) — reserved for AI-specific indicators */
```

### 2.5 Border Colors

```css
--em-border: #2a2a2a;   /* oklch(0.22 0.008 260) — subtle separators, card borders */
```

### 2.6 Semantic Token Mapping

| Token | Usage | Related Variable |
|-------|-------|-----------------|
| `--em-bg-primary` | Page background, chat panel | `--bg-primary` |
| `--em-bg-secondary` | Sidebar, chat header, input area, floating emulator | `--bg-secondary` |
| `--em-bg-card` | Section headers, log panel headers, game cards, modal tabs | `--bg-card` |
| `--em-bg-hover` | Button hover, card hover, session card hover | `--bg-hover` |
| `--em-bg-canvas` | Game container background | (inline `#111`) |
| `--em-bg-canvas-inner` | Canvas element background | (inline `#0a0a0a`) |
| `--em-text-primary` | Body text, headings, chat brand | `--text-primary` |
| `--em-text-secondary` | Secondary info, agent output, chat time | `--text-secondary` |
| `--em-text-muted` | Group labels, timestamps, empty states | `--text-muted` |
| `--em-accent` | Interactive elements, AI badge, links, toggle active | `--accent` |
| `--em-accent-dim` | User chat bubble, button active state | `--accent-dim` |
| `--em-green` | Connection status, toggle.on, entry-dot.state | `--green` |
| `--em-orange` | Manual mode, warnings, rewind, decision timer | `--orange` |
| `--em-red` | Errors, badges, high-priority improvements | `--red` |
| `--em-border` | All borders, section dividers, scrollbar thumb | `--border` |

### 2.7 Accent Alpha Variants (RGBA)

```css
/* Used for subtle state backgrounds */
--em-accent-bg-subtle:  rgba(94, 158, 255, 0.08);  /* agent-card.active */
--em-accent-bg-light:   rgba(94, 158, 255, 0.10);  /* ai-toggle default */
--em-accent-bg-hover:   rgba(94, 158, 255, 0.20);  /* ai-toggle:hover */
--em-accent-border-subtle: rgba(94, 158, 255, 0.12); /* thought-entry border */
--em-accent-border-light:  rgba(94, 158, 255, 0.20); /* agent-card.active border */
--em-orange-bg-light:   rgba(255, 159, 10, 0.10);  /* ai-toggle.off */
--em-orange-bg-hover:   rgba(255, 159, 10, 0.20);  /* ai-toggle.off:hover */
```

---

## 3. Typography

### 3.1 Font Families

```css
--em-font-ui:   -apple-system, BlinkMacSystemFont, "SF Pro", "Helvetica Neue", sans-serif;
--em-font-mono: "SF Mono", "Menlo", monospace;
```

Rules:
- **No Inter.** SF Pro is the only sans — it's the macOS-native feel.
- SF Mono for all code, logs, timestamps, and monospaced data.
- System font stack ensures fallback on non-macOS platforms.

### 3.2 Type Scale

```css
--em-font-size-hero:         15px;   /* Chat brand heading */
--em-font-size-body:         14px;   /* Base body, chat messages, game titles */
--em-font-size-body-sm:      13px;   /* Settings labels, modal content, decision buttons */
--em-font-size-caption:      12px;   /* Agent names, session detail, game meta */
--em-font-size-caption-xs:   11px;   /* Agent status, floating title, timestamps, activity */
--em-font-size-micro:        10px;   /* Badge text, overline, agent output */
--em-font-size-micro-xs:      9px;   /* Group labels, entry time, ctrl-sm text */
```

### 3.3 Font Weights

```css
--em-font-weight-medium:  500;
--em-font-weight-semibold: 600;
--em-font-weight-bold:    700;
```

### 3.4 Line Heights

```css
--em-line-height-normal:  1.5;    /* Body, chat messages */
--em-line-height-tight:   1.4;    /* Thought entries, log entries */
```

### 3.5 Letter Spacing

```css
--em-letter-spacing-tight:  -0.3px;  /* Chat brand heading */
--em-letter-spacing-normal:  0px;
--em-letter-spacing-wide:    0.3px;  /* AI toggle label, floating title */
--em-letter-spacing-wider:   0.5px;  /* Section headers, group labels, loading label */
--em-letter-spacing-upper:   1px;    /* ctrl-group-label (uppercase micro) */
```

### 3.6 Typography Presets

```css
/* Display */
--em-type-brand: 700 var(--em-font-size-hero)/var(--em-line-height-normal) var(--em-font-ui);
--em-type-brand-ls: var(--em-letter-spacing-tight);

/* Body */
--em-type-body: 400 var(--em-font-size-body)/var(--em-line-height-normal) var(--em-font-ui);
--em-type-body-bold: 600 var(--em-font-size-body)/var(--em-line-height-normal) var(--em-font-ui);

/* Caption */
--em-type-caption: 500 var(--em-font-size-caption)/var(--em-line-height-normal) var(--em-font-ui);
--em-type-caption-xs: 500 var(--em-font-size-caption-xs)/var(--em-line-height-normal) var(--em-font-ui);

/* Overline / Label */
--em-type-overline: 600 var(--em-font-size-micro)/var(--em-line-height-normal) var(--em-font-ui);
--em-type-overline-ls: var(--em-letter-spacing-wider);
--em-type-overline-upper: var(--em-letter-spacing-upper);

/* Section Header */
--em-type-section: 600 var(--em-font-size-caption-xs)/var(--em-line-height-normal) var(--em-font-ui);
--em-type-section-ls: var(--em-letter-spacing-wider);
--em-type-section-transform: uppercase;

/* Mono */
--em-type-mono: 400 var(--em-font-size-caption-xs)/var(--em-line-height-tight) var(--em-font-mono);
--em-type-mono-sm: 400 var(--em-font-size-micro)/var(--em-line-height-tight) var(--em-font-mono);
--em-type-mono-xs: 400 var(--em-font-size-micro-xs)/var(--em-line-height-tight) var(--em-font-mono);

/* Button */
--em-type-btn: 600 var(--em-font-size-body-sm)/1 var(--em-font-ui);
--em-type-btn-icon: 600 var(--em-font-size-caption-xs)/1 var(--em-font-ui);
--em-type-btn-sm: 600 var(--em-font-size-micro)/1 var(--em-font-ui);
```

### 3.7 Usage Guide

| Token | Size | Weight | Font | Usage |
|-------|------|--------|------|-------|
| `.chat-brand` | 15px | 700 | UI | Main app title in header |
| `.chat-msg` | 14px | 400 | UI | Chat message body |
| `.chat-msg.system` | 11px | 400 | UI | System messages |
| `.section-header` | 12px | 600 | UI | Section titles (uppercase) |
| `.ctrl-group-label` | 9px | 600 | UI | Button group labels (uppercase) |
| `.agent-name` | 12px | 600 | UI | Agent card titles |
| `.agent-status` | 10px | 400 | UI | Agent state indicator |
| `.agent-output` | 11px | 400 | UI | Agent status text |
| `.activity-entry` | 11px | 400 | Mono | Activity log lines |
| `.thought-entry` | 11px | 400 | UI | AI thought entries |
| `.entry-time` | 9px | 400 | Mono | Timestamps in logs |
| `.session-card-date` | 10px | 400 | Mono | Session timestamps |
| `.game-card-title` | 14px | 600 | UI | Game title |
| `.game-card-meta` | 11px | 400 | UI | Game metadata |
| `.session-name` | 13px | 600 | UI | Session name |
| `.modal h2` | 16px | 600 | UI | Modal heading |
| `.modal-tab` | 13px | 500 | UI | Tab labels |
| `.decision-title` | 14px | 600 | UI | Decision heading |
| `.decision-btn` | 13px | 400 | UI | Decision option |
| `.imp-card .imp-title` | 13px | 600 | UI | Improvement title |
| `.imp-card .imp-desc` | 12px | 400 | UI | Improvement description |
| `.empty-state-title` | 15px | 600 | UI | Empty state heading |
| `.empty-state-text` | 12px | 400 | UI | Empty state description |
| `.chat-status` | 11px | 400 | UI | Connection status |
| `.float-emu-title` | 11px | 600 | UI | Floating emulator title |
| `.ai-toggle-label` | 11px | 600 | UI | AI toggle text (uppercase) |
| `.loading-skeleton-label` | 11px | 400 | UI | Loading indicator text (uppercase) |
| `.session-card-name` | 14px | 600 | UI | Session card name |
| `.session-card-game` | 11px | 400 | UI | Session card game name |
| `.session-detail-title` | 16px | 600 | UI | Session detail title |

---

## 4. Spacing System

### 4.1 Base Grid

```
Base unit: 4px (quartile grid)

All spacing, padding, margin, and layout gaps snap to the 4px grid.
Exception: canvas content uses native GBA pixel dimensions (240×160 logical).
```

### 4.2 Spacing Scale

```css
--em-space-1:   4px;    /* xx-small — inline icon gaps, tight spacing */
--em-space-2:   8px;    /* x-small  — canvas padding, agent card padding, game controls gap */
--em-space-3:   12px;   /* small    — chat message padding, chat-messages padding */
--em-space-4:   16px;   /* base     — chat padding (messages + input), modal padding */
--em-space-5:   20px;   /* medium   — decision overlay padding, empty state padding */
--em-space-6:   24px;   /* large    — modal padding */
--em-space-8:   32px;   /* x-large  — major section margins */
```

### 4.3 Usage Guide

| Token | Value | Usage |
|-------|-------|-------|
| `--em-space-1` | 4px | ctrl-group gap, ctrl-row gap, section-header gap, header-actions gap, agent-card gap |
| `--em-space-2` | 8px | game-container padding, agents-content padding, section-content padding, chat-input-actions gap, log-panel-header padding |
| `--em-space-3` | 12px | chat-header gap, game-controls margin-top, empty-state gap |
| `--em-space-4` | 16px | chat-panel padding, chat-input-area padding, modal padding, game-card padding |
| `--em-space-5` | 20px | decision-overlay padding, empty-state padding (vertical) |
| `--em-space-6` | 24px | modal padding |
| `--em-space-8` | 32px | — |

### 4.4 Specific Component Spacing

```css
/* Section headers */
--em-section-header-py: 10px;
--em-section-header-px: 14px;

/* Chat */
--em-chat-messages-px: 16px;
--em-chat-messages-py: 12px;
--em-chat-input-px: 14px;
--em-chat-input-py: 10px;

/* Game controls */
--em-controls-gap: 6px;
--em-controls-divider-mx: 4px;

/* Agent cards */
--em-agent-card-py: 6px;
--em-agent-card-px: 8px;

/* Log panel */
--em-log-header-py: 8px;
--em-log-header-px: 14px;
--em-log-content-p: 6px;

/* Floating emulator */
--em-float-header-py: 6px;
--em-float-header-px: 10px;
--em-float-controls-p: 6px;
```

---

## 5. Component Tokens

### 5.1 Border Radius

```css
--em-radius-sm:    6px;    /* Buttons, agent cards, canvas, toggle, game cards */
--em-radius:      10px;    /* Cards, inputs, modal container, decision overlay */
--em-radius-lg:   14px;    /* Chat bubbles, modal, decision overlay */
--em-radius-pill: 20px;    /* AI toggle */
--em-radius-full: 50%;     /* Control buttons (circular D-pad/AB buttons) */
--em-radius-round: 9999px; /* Badges, pills */
```

Usage:

| Token | Value | Components |
|-------|-------|------------|
| `--em-radius-sm` | 6px | `#game-canvas`, `.agent-card`, `.ctrl-sm`, `.ctrl-trigger`, `.btn-icon`, `.game-card`, `.session-card`, `.tab-bar`, `.decision-btn`, `.decision-custom input` |
| `--em-radius` | 10px | `.float-emu`, `.chat-input-area textarea`, `.modal`, `.btn-primary`, `.decision-overlay` |
| `--em-radius-lg` | 14px | `.chat-msg`, `.modal-overlay .modal`, `.decision-overlay` |
| `--em-radius-pill` | 20px | `.ai-toggle` |
| `--em-radius-full` | 50% | `.ctrl-btn` (D-pad, AB) |

### 5.2 Shadows / Elevation

```css
/* Card / surface — subtle depth */
--em-shadow-card: 0 4px 24px rgba(0, 0, 0, 0.4);

/* Canvas inset — deep internal shadow */
--em-shadow-canvas-inset: inset 0 0 30px rgba(0, 0, 0, 0.5);

/* Floating emulator — elevated surface */
--em-shadow-float: 0 12px 48px rgba(0, 0, 0, 0.6);

/* Decision overlay — focused attention */
--em-shadow-decision: 0 8px 40px rgba(0, 0, 0, 0.6);

/* Modal — highest elevation */
--em-shadow-modal: 0 20px 60px rgba(0, 0, 0, 0.5);

/* Log panel — slide-in shadow */
--em-shadow-log: -4px 0 30px rgba(0, 0, 0, 0.5);

/* Overlay backdrop */
--em-shadow-overlay: rgba(0, 0, 0, 0.7);
```

### 5.3 Animation Duration

```css
--em-duration-instant:  50ms;     /* Micro-interactions */
--em-duration-fast:    100ms;     /* Button press (ctrl-btn:active scale) */
--em-duration-normal:  150ms;     /* Default transitions, hover effects */
--em-duration-slow:    200ms;     /* Panel slides, fade-ins, toggle switches */
--em-duration-glacial: 250ms;     /* Log panel slide-in, modal */
--em-duration-xslow:   300ms;     /* Section collapse/expand */
```

### 5.4 Easing Curves

```css
--em-ease-out: cubic-bezier(0.16, 1, 0.3, 1);    /* Default — spring-like, no bounce */
--em-ease-smooth: cubic-bezier(0.25, 0.1, 0.25, 1); /* Standard smooth */
--em-ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);   /* Modal/panel transitions */
```

Rules:
- No bounce, no elastic curves
- `cubic-bezier(0.16, 1, 0.3, 1)` is the signature ease — fast start, smooth settle
- Animate `transform` and `opacity` only — never layout properties

### 5.5 Animation Keyframes

```css
@keyframes em-fadeIn {
  from { opacity: 0; transform: translateY(4px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes em-slideInRight {
  from { transform: translateX(100%); opacity: 0; }
  to   { transform: translateX(0); opacity: 1; }
}

@keyframes em-slideUp {
  from { opacity: 0; transform: translateX(-50%) translateY(20px); }
  to   { opacity: 1; transform: translateX(-50%) translateY(0); }
}

@keyframes em-shimmer {
  0%   { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

@keyframes em-pulse {
  0%, 100% { opacity: 1; }
  50%      { opacity: 0.6; }
}

@keyframes em-blobDrift {
  0%   { transform: translate(0, 0) scale(1); }
  100% { transform: translate(6vw, 5vh) scale(1.08); }
}
```

### 5.6 Transition Map

| Component | Property | Duration | Easing |
|-----------|----------|----------|--------|
| `.ctrl-btn` | all | 100ms | `var(--em-ease-out)` |
| `.btn-icon` | all | 150ms | `var(--em-ease-out)` |
| `.btn-primary` | all | 150ms | `var(--em-ease-out)` |
| `.ctrl-rewind` | all | 150ms | `var(--em-ease-out)` |
| `.ai-toggle` | all | 150ms | `var(--em-ease-out)` |
| `.chat-input-area textarea` | border-color, box-shadow | 200ms | `var(--em-ease-out)` |
| `.section-content` | max-height | 300ms | `var(--em-ease-out)` |
| `.collapse-arrow` | transform | 200ms | `var(--em-ease-out)` |
| `#panel-splitter` | background | 150ms | `var(--em-ease-out)` |
| `#panel-splitter::before` | background | 150ms | `var(--em-ease-out)` |
| `.decision-btn` | all | 150ms | `var(--em-ease-out)` |
| `.modal-tab` | color, border-color | 200ms | `var(--em-ease-out)` |
| `.game-card` | border-color, background | 200ms | `var(--em-ease-out)` |
| `.session-card` | border-color, background | 200ms | `var(--em-ease-out)` |
| `.toggle` | background | 200ms | `var(--em-ease-smooth)` |
| `.toggle::after` | transform | 200ms | `var(--em-ease-out)` |
| `.chat-msg` | (fadeIn) | 200ms | `var(--em-ease-out)` |
| `.activity-entry` | (fadeIn) | 200ms | — |
| `.thought-entry` | (fadeIn) | 200ms | — |
| `.log-panel` | (slideInRight) | 250ms | `var(--em-ease-out)` |
| `.float-emu` | (fadeIn) | 200ms | `var(--em-ease-out)` |
| `.decision-overlay` | (slideUp) | 300ms | — |
| `.manual-indicator` | (pulse) | 1500ms | `var(--em-ease-smooth)` |

### 5.7 Z-Index Scale

```css
--em-z-mesh-bg:     -1;     /* Animated gradient background blobs */
--em-z-default:      0;     /* Base content */
--em-z-splitter:    10;     /* Panel splitter (hover hit area) */
--em-z-decision:    10;     /* Decision overlay */
--em-z-section-header: 1;   /* Sticky section headers */
--em-z-float:       60;     /* Floating emulator window */
--em-z-log-panel:   50;     /* Activity log side panel */
--em-z-modal-bg:   100;     /* Modal overlay backdrop */
--em-z-modal:       100;     /* Modal content (inherits from overlay) */
```

---

## 6. Emulator-Specific Design

### 6.1 Canvas Rendering

```css
#game-canvas {
  width: 100%;
  max-width: 100%;
  aspect-ratio: 3 / 2;         /* GBA native ratio: 240×160 → 3:2 */
  background: #0a0a0a;
  border-radius: var(--em-radius-sm);
  image-rendering: pixelated;  /* CRITICAL: nearest-neighbor interpolation */
  box-shadow: inset 0 0 30px rgba(0,0,0,0.5);  /* Deep internal vignette */
}
```

- Canvas logical resolution: **480 × 320** (2× GBA native 240×160 for headroom)
- Aspect ratio is locked at **3:2** — never stretch, never crop
- `image-rendering: pixelated` is **mandatory** — prevents bilinear filtering on pixel art
- Inner shadow creates a dark vignette effect, simulating a physical screen bezel
- Canvas fills container width (fluid), height follows via aspect-ratio

### 6.2 Control Buttons

```css
/* Standard button — D-pad directional */
--em-ctrl-btn-size: 36px;
--em-ctrl-btn-radius: 50%;
--em-ctrl-btn-border: 1px solid var(--em-border);
--em-ctrl-btn-bg: var(--em-bg-card);
--em-ctrl-btn-color: var(--em-text-secondary);
--em-ctrl-btn-size-sm: 11px;

/* AB buttons — larger, more prominent */
--em-ctrl-ab-size: 44px;
--em-ctrl-ab-font: 11px;

/* System buttons — Select/Start, pill shape */
--em-ctrl-sm-width: 48px;
--em-ctrl-sm-radius: 6px;
--em-ctrl-sm-font: 9px;

/* Trigger buttons — L/R */
--em-ctrl-trigger-width: 40px;
--em-ctrl-trigger-radius: 6px;
--em-ctrl-trigger-font: 10px;
```

State transitions:
- **Default:** `var(--em-bg-card)` background, `var(--em-border)` border
- **Hover:** `var(--em-bg-hover)` background, `var(--em-accent)` border, text → white
- **Active (pressed):** `scale(0.92)` transform, `var(--em-accent-dim)` background + border, text → `#fff`
- **Disabled (blank):** `visibility: hidden`, transparent background + border

### 6.3 Control Layout

```css
/* D-pad: 3×3 grid with blank center */
.ctrl-dpad {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
}

/* Groups: horizontal 3-column (D-Pad | AB | System) */
.ctrl-groups-row {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  justify-content: center;
  gap: 0;
}

/* Dividers: 1px vertical lines between groups */
.ctrl-divider {
  width: 1px;
  align-self: stretch;
  background: var(--em-border);
  margin: 0 4px;
}
```

### 6.4 Special Controls

```css
/* Rewind button */
.ctrl-rewind {
  background: none;
  border: 1px solid var(--em-border);
  color: var(--em-text-secondary);
  padding: 3px 10px;
  border-radius: 6px;
  font-size: 10px;
  gap: 4px;
}
/* Hover: color shifts to orange */
.ctrl-rewind:hover { color: var(--em-orange); border-color: var(--em-orange); }

/* AI Toggle — pill-shaped */
.ai-toggle {
  gap: 6px;
  padding: 6px 14px;
  border: 1px solid var(--em-accent);
  border-radius: 20px;
  background: rgba(94, 158, 255, 0.1);
  color: var(--em-accent);
  font-size: 12px;
  font-weight: 600;
}
.ai-toggle.off {
  border-color: var(--em-orange);
  background: rgba(255, 159, 10, 0.1);
  color: var(--em-orange);
}

/* AI Badge — squircle chip */
.ai-badge {
  gap: 3px;
  font-size: 10px;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 4px;
  background: var(--em-accent);
  color: #fff;
  letter-spacing: 0.3px;
}
.ai-badge.manual { background: var(--em-orange); }

/* Manual Indicator — pulsing orange text */
.manual-indicator {
  font-size: 10px;
  color: var(--em-orange);
  animation: em-pulse 1.5s ease infinite;
}

/* AI Toggle Dot — colored circle */
.ai-toggle-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--em-accent);
}
.ai-toggle.off .ai-toggle-dot { background: var(--em-orange); }
```

### 6.5 Chat Bubble Design

```css
/* Base message */
.chat-msg {
  max-width: 78%;
  padding: 10px 14px;
  border-radius: var(--em-radius-lg);
  font-size: 14px;
  line-height: 1.5;
  word-wrap: break-word;
  white-space: pre-wrap;
}

/* User message — accent background, right-aligned */
.chat-msg.user {
  align-self: flex-end;
  background: var(--em-accent-dim);    /* #3a6fcf — dimmed blue */
  color: #fff;
  border-bottom-right-radius: 4px;     /* Speech bubble tail effect */
}

/* AI message — card background, left-aligned */
.chat-msg.ai {
  align-self: flex-start;
  background: var(--em-bg-card);       /* #1e1e1e — elevated surface */
  color: var(--em-text-primary);       /* #e8e8e8 */
  border-bottom-left-radius: 4px;      /* Speech bubble tail effect */
}

/* System message — centered, muted */
.chat-msg.system {
  align-self: center;
  background: transparent;
  color: var(--em-text-muted);
  font-size: 11px;
  padding: 2px 8px;
  max-width: 100%;
  text-align: center;
}

/* Timestamp within messages */
.chat-msg .msg-time {
  font-size: 10px;
  color: var(--em-text-muted);
  margin-top: 4px;
}
```

### 6.6 Agent Card Design

```css
.agent-card {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  border-radius: var(--em-radius-sm);    /* 6px */
  background: var(--em-bg-primary);       /* #0d0d0d */
  transition: all 0.2s;
}

.agent-card.active {
  background: rgba(94, 158, 255, 0.08);   /* Subtle blue tint */
  border: 1px solid rgba(94, 158, 255, 0.2);
}

.agent-card.idle {
  opacity: 0.5;                           /* Dimmed when idle */
}

.agent-icon {
  font-size: 16px;
  width: 24px;
  text-align: center;
}

.agent-info { flex: 1; min-width: 0; }

.agent-name {
  font-size: 12px;
  font-weight: 600;
  color: var(--em-text-primary);
}

.agent-status {
  font-size: 10px;
  color: var(--em-text-muted);
}

.agent-output {
  font-size: 11px;
  color: var(--em-text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 160px;
  text-align: right;
}
```

### 6.7 Floating Emulator

```css
.float-emu {
  position: fixed;
  top: 60px;
  left: 60px;
  width: 520px;
  height: 420px;
  min-width: 300px;
  min-height: 240px;
  background: var(--em-bg-secondary);
  border: 1px solid var(--em-border);
  border-radius: var(--em-radius);       /* 10px */
  box-shadow: var(--em-shadow-float);    /* 0 12px 48px rgba(0,0,0,0.6) */
  z-index: var(--em-z-float);            /* 60 */
  resize: both;
  overflow: hidden;
}

.float-emu-header {
  padding: 6px 10px;
  background: var(--em-bg-card);
  border-bottom: 1px solid var(--em-border);
  cursor: grab;
  font-size: 12px;
  font-weight: 600;
  user-select: none;
}

.float-emu-body canvas {
  width: 100%;
  height: 100%;
  image-rendering: pixelated;
  display: block;
}

.float-resize-handle {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 16px;
  height: 16px;
  cursor: nwse-resize;
  background: linear-gradient(135deg, transparent 50%, var(--em-text-muted) 50%);
  opacity: 0.3;
}

.float-emu-controls {
  padding: 6px;
  border-top: 1px solid var(--em-border);
  background: var(--em-bg-card);
  gap: 6px;
}
```

### 6.8 Modal Specifications

```css
/* Overlay */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(4px);           /* Subtle macOS-style blur */
  z-index: var(--em-z-modal-bg);        /* 100 */
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Modal container */
.modal {
  background: var(--em-bg-secondary);
  border: 1px solid var(--em-border);
  border-radius: var(--em-radius-lg);   /* 14px */
  padding: 24px;
  max-width: 500px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: var(--em-shadow-modal);   /* 0 20px 60px rgba(0,0,0,0.5) */
}

.modal h2 {
  font-size: 16px;
  font-weight: 600;
  margin-bottom: 16px;
}

/* Tab bar inside modal */
.tab-bar {
  display: flex;
  gap: 4px;
  margin-bottom: 16px;
  background: var(--em-bg-primary);
  border-radius: var(--em-radius-sm);
  padding: 3px;
}

/* Modal tabs (extended tab style) */
.modal-tabs {
  display: flex;
  flex-direction: row;
  border-bottom: 1px solid var(--em-border);
  margin: -24px -24px 20px -24px;
  padding: 0 20px;
  background: var(--em-bg-card);
  border-radius: var(--em-radius-lg) var(--em-radius-lg) 0 0;
  overflow-x: auto;
}

.modal-tab {
  padding: 12px 20px;
  font-size: 13px;
  font-weight: 500;
  color: var(--em-text-secondary);
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  cursor: pointer;
  white-space: nowrap;
}

.modal-tab.active {
  color: var(--em-accent);
  border-bottom-color: var(--em-accent);
}
```

### 6.9 Decision Overlay

```css
.decision-overlay {
  position: absolute;
  bottom: 80px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--em-bg-card);
  border: 1px solid var(--em-accent);
  border-radius: var(--em-radius-lg);   /* 14px */
  padding: 16px 20px;
  max-width: 400px;
  width: 90%;
  box-shadow: var(--em-shadow-decision); /* 0 8px 40px rgba(0,0,0,0.6) */
  z-index: var(--em-z-decision);        /* 10 */
}

.decision-timer {
  font-size: 11px;
  color: var(--em-orange);
  text-align: center;
  margin-top: 8px;
}
```

### 6.10 Log Panel

```css
.log-panel {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  width: 380px;
  max-width: 90vw;
  background: var(--em-bg-secondary);
  border-left: 1px solid var(--em-border);
  z-index: var(--em-z-log-panel);       /* 50 */
  display: grid;
  grid-template-rows: auto 1fr auto 1fr;
  box-shadow: var(--em-shadow-log);     /* -4px 0 30px rgba(0,0,0,0.5) */
}

.log-panel-header {
  padding: 8px 14px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--em-text-muted);
  border-bottom: 1px solid var(--em-border);
  background: var(--em-bg-card);
}

.activity-entry {
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 11px;
  color: var(--em-text-secondary);
  font-family: var(--em-font-mono);
}

.thought-entry {
  padding: 5px 8px;
  border-radius: 4px;
  background: var(--em-bg-primary);
  border: 1px solid rgba(94, 158, 255, 0.12);
  font-size: 11px;
  color: var(--em-text-secondary);
  line-height: 1.4;
}
```

### 6.11 Session Detail Log Entries

```css
.session-detail-entry {
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 11px;
  font-family: var(--em-font-mono);
  color: var(--em-text-secondary);
}

/* Entry status dots */
.entry-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
}
.entry-dot.action { background: var(--em-accent); }
.entry-dot.state  { background: var(--em-green); }
.entry-dot.error  { background: var(--em-red); }
.entry-dot.info   { background: var(--em-text-muted); }
```

### 6.12 Toggle Switch

```css
.toggle {
  width: 40px;
  height: 22px;
  background: var(--em-border);
  border-radius: 11px;
  cursor: pointer;
  transition: background 0.2s;
}
.toggle.on { background: var(--em-green); }

.toggle::after {
  content: '';
  position: absolute;
  top: 2px;
  left: 2px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #fff;
  transition: transform 0.2s var(--em-ease-out);
}
.toggle.on::after { transform: translateX(18px); }
```

### 6.13 Improvement Cards

```css
.imp-card {
  padding: 10px 12px;
  border-radius: var(--em-radius-sm);
  background: var(--em-bg-card);
  margin-bottom: 6px;
  border: 1px solid var(--em-border);
  border-top: 2px solid var(--em-orange);  /* Colored top border = priority */
}
.imp-card.imp-high { border-top-color: var(--em-red); }
.imp-card.imp-low  { border-top-color: var(--em-green); }
```

### 6.14 Badge

```css
.badge {
  background: var(--em-accent);
  color: #fff;
  font-size: 10px;
  font-weight: 700;
  padding: 1px 7px;
  border-radius: 8px;
}

.badge-sm {
  position: absolute;
  top: -2px;
  right: -4px;
  background: var(--em-red);
  color: #fff;
  font-size: 9px;
  font-weight: 700;
  padding: 1px 5px;
  border-radius: 8px;
  min-width: 16px;
  text-align: center;
}
```

### 6.15 Decision Buttons

```css
.decision-btn {
  padding: 8px 14px;
  border: 1px solid var(--em-border);
  border-radius: var(--em-radius-sm);
  background: var(--em-bg-primary);
  color: var(--em-text-primary);
  font-size: 13px;
  cursor: pointer;
  text-align: left;
}
.decision-btn:hover {
  border-color: var(--em-accent);
  background: var(--em-bg-hover);
}
```

### 6.16 Game & Session Cards

```css
.game-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: var(--em-radius-sm);
  background: var(--em-bg-card);
  margin-bottom: 6px;
  border: 1px solid transparent;
}
.game-card:hover {
  border-color: var(--em-accent);
  background: var(--em-bg-hover);
}

.session-card {
  padding: 12px 14px;
  border-radius: var(--em-radius-sm);
  background: var(--em-bg-card);
  margin-bottom: 4px;
  border-left: 3px solid transparent;
}
.session-card:hover {
  border-left-color: var(--em-accent);
  background: var(--em-bg-hover);
}
```

---

## 7. Layout Grid

### 7.1 Main Layout

```css
.panoramic-mode {
  display: grid;
  grid-template-columns: var(--sidebar-w, 380px) 10px 1fr;
  height: 100vh;
  width: 100vw;
}
```

Three-column grid:
| Column | Token | Default | Min | Max | Description |
|--------|-------|---------|-----|-----|-------------|
| 1 | `--em-sidebar-w` | 380px | 200px | ~80vw | Left sidebar (game + agents) |
| 2 | `--em-splitter-w` | 10px | 10px | 10px | Resizable splitter handle |
| 3 | `--em-chat-w` | 1fr | 200px | — | Chat panel (fills remaining) |

### 7.2 Sidebar

```css
#sidebar-left {
  background: var(--em-bg-secondary);
  border-right: 1px solid var(--em-border);
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  scrollbar-width: thin;
  scrollbar-color: var(--em-border) transparent;
  user-select: none;
  min-width: 0;
}
```

Sidebar layout (top to bottom):
1. **Game section** — `#game-container` with canvas + controls (no fixed height, content-driven)
2. **Agents section** — collapsible panel with agent cards

### 7.3 Splitter

```css
#panel-splitter {
  cursor: col-resize;
  background: transparent;
  position: relative;
  z-index: var(--em-z-splitter);      /* 10 */
  transition: background 0.15s var(--em-ease-out);
  display: flex;
  align-items: center;
  justify-content: center;
}

#panel-splitter::before {
  content: '';
  width: 2px;
  height: 32px;
  border-radius: 2px;
  background: var(--em-border);
  transition: background 0.15s var(--em-ease-out);
  pointer-events: none;
}

#panel-splitter:hover::before,
#panel-splitter.active::before {
  background: var(--em-accent);        /* Blue glow on hover/drag */
}

/* Extended hit area: 6px on each side of the 10px column */
#panel-splitter::after {
  content: '';
  position: absolute;
  inset: 0 -6px;
}
```

### 7.4 Chat Panel

```css
#chat-panel {
  display: flex;
  flex-direction: column;
  background: var(--em-bg-primary);
  min-width: 200px;
  overflow: hidden;
}

/* Header row */
.chat-header {
  padding: 10px 16px;
  border-bottom: 1px solid var(--em-border);
  background: var(--em-bg-secondary);
}

/* Messages area — fills remaining height */
.chat-messages {
  flex: 1;
  overflow-y: auto;
  padding: 12px 16px;
  gap: 6px;
  scroll-behavior: smooth;
}

/* Input area — fixed at bottom */
.chat-input-area {
  border-top: 1px solid var(--em-border);
  padding: 10px 14px;
  background: var(--em-bg-secondary);
}
```

---

## 8. Pixel-Perfect Rules

### 8.1 Canvas Rendering Constraints

```css
/* ALL canvas elements must use pixelated rendering */
canvas, .game-canvas, .float-emu-body canvas {
  image-rendering: pixelated;           /* nearest-neighbor interpolation */
  image-rendering: -moz-crisp-edges;    /* Firefox fallback */
  image-rendering: crisp-edges;         /* General fallback */
  -ms-interpolation-mode: nearest-neighbor; /* Legacy IE */
}
```

**Critical rules:**
- `image-rendering: pixelated` is **mandatory** on all canvas elements
- Never use `image-rendering: auto` or `smooth` on game canvas
- Canvas `width`/`height` attributes define logical resolution (480×320)
- CSS `width`/`aspect-ratio` control display size (fluid, never exceeding 100%)
- No `border-radius` on the canvas element itself — only the container gets radius
- Inner shadow on canvas container, not the canvas element

### 8.2 Anti-Aliasing Prevention

```css
/* Global text rendering */
html, body {
  -webkit-font-smoothing: antialiased;   /* macOS subpixel → grayscale */
  -moz-osx-font-smoothing: grayscale;
}
```

- `-webkit-font-smoothing: antialiased` — thin, precise text rendering (not subpixel)
- No `font-smoothing: subpixel-antialiased` — would blur light text on dark
- SVG icons use `stroke: currentColor` and `stroke-width: 1.5` for crisp rendering

### 8.3 Focus & Selection

```css
:focus-visible {
  outline: 2px solid var(--em-accent);
  outline-offset: 2px;
}

::selection {
  background: var(--em-accent);
  color: #fff;
}
```

### 8.4 Scrollbar

```css
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb {
  background: var(--em-border);
  border-radius: 3px;
}

/* Firefox */
#sidebar-left {
  scrollbar-width: thin;
  scrollbar-color: var(--em-border) transparent;
}
```

---

## 9. Mesh Gradient Background

The animated mesh gradient creates atmospheric depth behind the UI. Three OKLCH blue-violet blobs drift slowly.

```css
#mesh-bg {
  position: fixed;
  inset: 0;
  z-index: -1;
  overflow: hidden;
  background: var(--em-bg-primary);
}

.mesh-blob {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.08;
  will-change: transform;
  pointer-events: none;
}

.blob-a {
  width: 50vw; height: 50vw;
  top: -20%; left: -15%;
  background: oklch(0.25 0.06 260 / 0.5);
  animation: em-blobDrift 35s ease-in-out infinite alternate;
}

.blob-b {
  width: 45vw; height: 45vw;
  bottom: -15%; right: -10%;
  background: oklch(0.22 0.05 240 / 0.4);
  animation: em-blobDrift 40s ease-in-out infinite alternate-reverse;
}

.blob-c {
  width: 35vw; height: 35vw;
  top: 35%; left: 30%;
  background: oklch(0.20 0.04 280 / 0.3);
  animation: em-blobDrift 30s ease-in-out infinite alternate;
}
```

**Constraints:**
- Opacity is always ≤ 0.08 — never visible as distinct shapes, only as ambient atmosphere
- Blur is always ≥ 80px — smooth, cloud-like falloff
- Animation is extremely slow (30–40s cycles) — imperceptible drift, no distraction
- `will-change: transform` enables GPU acceleration
- `pointer-events: none` ensures no interaction interference

---

## 10. Design Bans & Rules

### 10.1 Hard Bans

- ❌ No gradient text (`background-clip: text`)
- ❌ No glassmorphism as default UI treatment
- ❌ No side-stripe borders on cards (except session-cards with left accent border)
- ❌ No pure `#000` or `#fff` — always use tinted neutrals (blacks have blue hint)
- ❌ No Inter font — SF Pro/System UI only
- ❌ No emoji in code or markup (user content in chat is exempt)
- ❌ No neon/outer glow shadows
- ❌ No custom cursors
- ❌ No bounce or elastic animation curves
- ❌ No layout-animated properties — animate `transform` + `opacity` only

### 10.2 Design Rules

- ✅ All spacing snaps to 4px grid
- ✅ Dark mode is non-negotiable (terminal-first)
- ✅ Every pixel serves function — no decorative-only elements
- ✅ Canvas is the hero — never overlap, never crop, always pixel-perfect
- ✅ Chat is primary input method
- ✅ Sub-agents are live tiles (status at a glance), not log lines
- ✅ Native macOS feel — SF fonts, subtle blur, squircle radii, minimal chrome
- ✅ OKLCH color system for perceptual uniformity
- ✅ Consistent `cubic-bezier(0.16, 1, 0.3, 1)` easing throughout

---

## 11. Token Reference Card

| Category | Count | Prefix |
|----------|-------|--------|
| Colors (surface) | 6 | `--em-bg-*` |
| Colors (text) | 4 | `--em-text-*` |
| Colors (accent) | 2 | `--em-accent-*` |
| Colors (semantic) | 4 | `--em-{green,orange,red,purple}` |
| Colors (accent alpha) | 7 | `--em-accent-bg-*`, `--em-orange-bg-*` |
| Colors (border) | 1 | `--em-border` |
| Typography (font) | 2 | `--em-font-*` |
| Typography (size) | 7 | `--em-font-size-*` |
| Typography (weight) | 3 | `--em-font-weight-*` |
| Typography (line-height) | 2 | `--em-line-height-*` |
| Typography (letter-spacing) | 5 | `--em-letter-spacing-*` |
| Typography (presets) | 11 | `--em-type-*` |
| Spacing (scale) | 7 | `--em-space-*` |
| Spacing (component) | 12 | `--em-{section,chat,controls,agent,log,float}-*` |
| Border radius | 6 | `--em-radius-*` |
| Shadows | 8 | `--em-shadow-*` |
| Animation (duration) | 6 | `--em-duration-*` |
| Animation (easing) | 3 | `--em-ease-*` |
| Z-index | 7 | `--em-z-*` |
| Emulator (controls) | 10 | `--em-ctrl-*` |
| **Total** | **~125 tokens** | |
