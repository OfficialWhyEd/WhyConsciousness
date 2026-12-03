# WhyPost Design Token System

> Complete token specification for the WhyPost (Ypost) developer tool — 8-bit jumping spider mascot, dark terminal UI, pixel-perfect rendering.

---

## 1. Color System

### 1.1 Primary Palette

```css
/* Core Brand — #FF6F20 Orange */
--wp-color-orange-50:  #FFF3ED;
--wp-color-orange-100: #FFE0CC;
--wp-color-orange-200: #FFC299;
--wp-color-orange-300: #FFA366;
--wp-color-orange-400: #FF884D;
--wp-color-orange-500: #FF6F20;   /* Core brand */
--wp-color-orange-600: #E85D14;
--wp-color-orange-700: #C44E11;   /* Dark variant */
--wp-color-orange-800: #A33E0E;
--wp-color-orange-900: #7A2E0A;
```

### 1.2 Neutral Palette (Dark Backgrounds)

```css
--wp-color-gray-50:   #F8FAFC;
--wp-color-gray-100:  #E2E8F0;
--wp-color-gray-200:  #CBD5E1;
--wp-color-gray-300:  #94A3B8;
--wp-color-gray-400:  #64748B;
--wp-color-gray-500:  #475569;
--wp-color-gray-600:  #334155;
--wp-color-gray-700:  #272F42;
--wp-color-gray-800:  #1B2336;
--wp-color-gray-850:  #151D2B;
--wp-color-gray-900:  #0F172A;   /* Deepest bg */
--wp-color-gray-950:  #0A0F1E;   /* Terminal bg */
--wp-color-black:     #05080F;   /* Absolute black */
```

### 1.3 Semantic Colors

```css
--wp-color-success:       #22C55E;   /* Green — task complete */
--wp-color-success-bg:    rgba(34, 197, 94, 0.12);
--wp-color-error:         #EF4444;   /* Red — failure state */
--wp-color-error-bg:      rgba(239, 68, 68, 0.12);
--wp-color-warning:       #F59E0B;   /* Amber — api limit / alert */
--wp-color-warning-bg:    rgba(245, 158, 11, 0.12);
--wp-color-info:          #3B82F6;   /* Blue — info */
--wp-color-info-bg:       rgba(59, 130, 246, 0.12);
```

### 1.4 Surface & Elevation Colors

```css
--wp-surface-base:        #0F172A;   /* Page background */
--wp-surface-elevated:    #1B2336;   /* Cards, panels */
--wp-surface-modal:       #1E293B;   /* Modals, overlays */
--wp-surface-terminal:    #0A0F1E;   /* Terminal window bg */
--wp-surface-input:       #151D2B;   /* Input fields */
--wp-surface-hover:       #272F42;   /* Hover state */
--wp-surface-active:      #334155;   /* Active / selected */
```

### 1.5 Border & Ring Colors

```css
--wp-border-default:      #334155;
--wp-border-subtle:       #272F42;
--wp-border-strong:       #475569;
--wp-border-focus:        #FF6F20;
--wp-border-error:        #EF4444;
--wp-border-success:      #22C55E;
--wp-ring-focus:          rgba(255, 111, 32, 0.4);
```

### 1.6 Text Colors

```css
--wp-text-primary:        #F8FAFC;
--wp-text-secondary:      #94A3B8;
--wp-text-tertiary:       #64748B;
--wp-text-disabled:       #475569;
--wp-text-accent:         #FF6F20;
--wp-text-on-accent:      #FFFFFF;
--wp-text-on-dark:        #FFFFFF;
--wp-text-success:        #22C55E;
--wp-text-error:          #EF4444;
--wp-text-warning:        #F59E0B;
--wp-text-link:           #FF884D;
```

### 1.7 Mascot Palette

```css
--wp-mascot-body:         #FF6F20;
--wp-mascot-body-dark:    #C44E11;
--wp-mascot-body-light:   #FF884D;
--wp-mascot-eye-white:    #FFFFFF;
--wp-mascot-eye-pupil:    #000000;
--wp-mascot-leg:          #C44E11;
--wp-mascot-shadow:       rgba(0, 0, 0, 0.35);
/* State overrides */
--wp-mascot-body-alert:   #EF4444;
--wp-mascot-body-failed:  #D32F2F;
```

---

## 2. Typography System

### 2.1 Font Families

```css
--wp-font-mono:    'JetBrains Mono', 'SF Mono', 'Fira Code', 'Consolas', monospace;
--wp-font-pixel:   'Press Start 2P', 'VT323', 'Pixelify Sans', monospace;
--wp-font-ui:      'Inter', -apple-system, 'Segoe UI', sans-serif;
--wp-font-terminal: 'JetBrains Mono', 'SF Mono', 'Courier New', monospace;
```

### 2.2 Type Scale

```css
--wp-font-size-hero:       48px;
--wp-font-size-h1:         32px;
--wp-font-size-h2:         24px;
--wp-font-size-h3:         20px;
--wp-font-size-h4:         18px;
--wp-font-size-h5:         16px;
--wp-font-size-h6:         14px;
--wp-font-size-body:       14px;
--wp-font-size-body-small: 13px;
--wp-font-size-caption:    12px;
--wp-font-size-caption-xs: 11px;
--wp-font-size-code:       13px;
--wp-font-size-terminal:   14px;
--wp-font-size-button:     13px;
--wp-font-size-label:      11px;
--wp-font-size-overline:   10px;
```

### 2.3 Font Weights

```css
--wp-font-weight-light:     300;
--wp-font-weight-regular:   400;
--wp-font-weight-medium:    500;
--wp-font-weight-semibold:  600;
--wp-font-weight-bold:      700;
--wp-font-weight-extrabold: 800;
--wp-font-weight-black:     900;
```

### 2.4 Line Heights

```css
--wp-line-height-tight:      1.2;
--wp-line-height-normal:     1.5;
--wp-line-height-relaxed:    1.6;
--wp-line-height-terminal:   1.4;
--wp-line-height-code:       1.5;
--wp-line-height-display:    1.1;   /* Hero, H1 */
```

### 2.5 Letter Spacing

```css
--wp-letter-spacing-tight:   -0.02em;
--wp-letter-spacing-normal:  0em;
--wp-letter-spacing-wide:    0.02em;
--wp-letter-spacing-wider:   0.04em;
--wp-letter-spacing-upper:   0.06em;   /* Uppercase labels */
--wp-letter-spacing-mono:    0em;      /* Monospace — no extra spacing */
```

### 2.6 Typography Presets

```css
/* Hero (pixel font, display use only) */
--wp-type-hero: 700 var(--wp-font-size-hero)/var(--wp-line-height-display) var(--wp-font-pixel);
--wp-letter-spacing-hero: var(--wp-letter-spacing-wider);

/* Headings (UI sans) */
--wp-type-h1: 700 var(--wp-font-size-h1)/var(--wp-line-height-display) var(--wp-font-ui);
--wp-type-h2: 600 var(--wp-font-size-h2)/var(--wp-line-height-tight) var(--wp-font-ui);
--wp-type-h3: 600 var(--wp-font-size-h3)/var(--wp-line-height-tight) var(--wp-font-ui);
--wp-type-h4: 600 var(--wp-font-size-h4)/var(--wp-line-height-normal) var(--wp-font-ui);
--wp-type-h5: 500 var(--wp-font-size-h5)/var(--wp-line-height-normal) var(--wp-font-ui);
--wp-type-h6: 500 var(--wp-font-size-h6)/var(--wp-line-height-normal) var(--wp-font-ui);

/* Body */
--wp-type-body: 400 var(--wp-font-size-body)/var(--wp-line-height-normal) var(--wp-font-ui);
--wp-type-body-small: 400 var(--wp-font-size-body-small)/var(--wp-line-height-normal) var(--wp-font-ui);

/* Caption / Label */
--wp-type-caption: 400 var(--wp-font-size-caption)/var(--wp-line-height-normal) var(--wp-font-ui);
--wp-type-overline: 500 var(--wp-font-size-overline)/var(--wp-line-height-normal) var(--wp-font-ui);
--wp-type-overline-letter-spacing: var(--wp-letter-spacing-upper);

/* Terminal */
--wp-type-terminal: 400 var(--wp-font-size-terminal)/var(--wp-line-height-terminal) var(--wp-font-terminal);

/* Code */
--wp-type-code: 400 var(--wp-font-size-code)/var(--wp-line-height-code) var(--wp-font-mono);

/* Button */
--wp-type-button: 500 var(--wp-font-size-button)/1 var(--wp-font-ui);
```

---

## 3. Spacing System

### 3.1 Base Grid

```
Base unit: 4px (quartile grid)

All spacing, padding, margin, and layout gaps snap to the 4px grid.
Exception: pixel-art mascot elements use 1px logical pixel units.
```

### 3.2 Spacing Scale

```css
--wp-space-1:   4px;    /* xx-small — icon padding, inline gaps */
--wp-space-2:   8px;    /* x-small  — button padding, input padding */
--wp-space-3:   12px;   /* small    — card padding, section inner */
--wp-space-4:   16px;   /* base     — default padding, grid gaps */
--wp-space-5:   20px;   /* medium   — modal padding, panel gaps */
--wp-space-6:   24px;   /* large    — section spacing */
--wp-space-8:   32px;   /* x-large  — hero padding, major gaps */
--wp-space-10:  40px;   /* xx-large — section margins */
--wp-space-12:  48px;   /* xxx-large — page section gaps */
--wp-space-16:  64px;   /* huge     — major layout breaks */
--wp-space-20:  80px;   /* massive  — hero section, full-page */
--wp-space-24:  96px;   /* extreme  — page padding */
```

### 3.3 Usage Guide

| Token | Usage |
|-------|-------|
| `--wp-space-1` (4px) | Inline icon gaps, pixel borders, tight spacing |
| `--wp-space-2` (8px) | Button padding (`8px 16px`), input padding, list items |
| `--wp-space-3` (12px) | Card inner padding (compact), modal header |
| `--wp-space-4` (16px) | Card default padding, section lateral padding, form fields |
| `--wp-space-5` (20px) | Modal body padding, panel padding |
| `--wp-space-6` (24px) | Section `gap`, card groups, stacked items |
| `--wp-space-8` (32px) | Major section padding, hero area |
| `--wp-space-10` (40px) | Between feature blocks, page sections |
| `--wp-space-12` (48px) | Section separators, page-level gaps |
| `--wp-space-16` (64px) | Large layout break, terminal output area |
| `--wp-space-20` (80px) | Hero bottom margin, splash screens |
| `--wp-space-24` (96px) | Full page section isolation |

### 3.4 Layout Grid

```css
/* Content widths */
--wp-content-narrow:   640px;    /* Reading / article */
--wp-content-default:  1024px;   /* Standard page */
--wp-content-wide:     1280px;   /* Dashboard / tool */
--wp-content-full:     100%;     /* Terminal overlay */

/* Breakpoints (mobile-first) */
--wp-bp-sm:  640px;
--wp-bp-md:  768px;
--wp-bp-lg:  1024px;
--wp-bp-xl:  1280px;
--wp-bp-2xl: 1536px;
```

---

## 4. Component Tokens

### 4.1 Border Radius

```css
--wp-radius-none:   0px;       /* Pixel-perfect corners */
--wp-radius-sm:     2px;       /* Inputs, small UI */
--wp-radius-md:     4px;       /* Cards, buttons, panels */
--wp-radius-lg:     6px;       /* Dropdowns, tooltips */
--wp-radius-xl:     8px;       /* Modals, toasts */
--wp-radius-2xl:    12px;      /* Large containers */
--wp-radius-full:   9999px;    /* Pills, badges */
/* macOS app icon */
--wp-radius-squircle: 22.37%;  /* Figma-smooth squircle */
```

### 4.2 Shadow / Elevation

```css
/* Terminal window — inset shadow for depth */
--wp-shadow-terminal: inset 0 0 0 1px rgba(255, 255, 255, 0.06),
                      0 8px 24px rgba(0, 0, 0, 0.4);

/* Card / surface */
--wp-shadow-card: 0 1px 3px rgba(0, 0, 0, 0.3),
                  0 1px 2px rgba(0, 0, 0, 0.2);

/* Card hover */
--wp-shadow-card-hover: 0 4px 12px rgba(0, 0, 0, 0.3),
                        0 2px 4px rgba(0, 0, 0, 0.2);

/* Dropdown / popover */
--wp-shadow-dropdown: 0 8px 24px rgba(0, 0, 0, 0.4),
                      0 2px 8px rgba(0, 0, 0, 0.3);

/* Modal backdrop */
--wp-shadow-modal: 0 16px 48px rgba(0, 0, 0, 0.5),
                   0 4px 16px rgba(0, 0, 0, 0.3);

/* Toast / notification */
--wp-shadow-toast: 0 4px 16px rgba(0, 0, 0, 0.5),
                   0 0 0 1px rgba(255, 255, 255, 0.08);

/* Mascot drop shadow (macOS app icon) */
--wp-shadow-mascot: 0 4px 16px rgba(0, 0, 0, 0.3),
                    0 0 0 1px rgba(255, 255, 255, 0.05);

/* Pixel border (imitation of 1px pixel stroke) */
--wp-shadow-pixel-border: 1px 0 0 0 var(--wp-border-default),
                          0 1px 0 0 var(--wp-border-default),
                          -1px 0 0 0 var(--wp-border-default),
                          0 -1px 0 0 var(--wp-border-default);

/* Glow effect for pixel elements (neon) */
--wp-shadow-glow-orange: 0 0 8px rgba(255, 111, 32, 0.4),
                         0 0 20px rgba(255, 111, 32, 0.15);
--wp-shadow-glow-green:  0 0 8px rgba(34, 197, 94, 0.4),
                         0 0 20px rgba(34, 197, 94, 0.15);
--wp-shadow-glow-red:    0 0 8px rgba(239, 68, 68, 0.4),
                         0 0 20px rgba(239, 68, 68, 0.15);
```

### 4.3 Animation Timing

```css
--wp-duration-instant:   50ms;     /* Micro-interactions, hover flash */
--wp-duration-fast:      100ms;    /* Button press, toggle switch */
--wp-duration-normal:    200ms;    /* Hover, focus, transitions */
--wp-duration-slow:      300ms;    /* Panel slide, modal fade */
--wp-duration-glacial:   500ms;    /* Page transitions, state morphs */

/* Mascot-specific */
--wp-duration-idle:      2000ms;   /* Breathing cycle */
--wp-duration-twitch:    66ms;     /* Pedipalp twitch (4fr @ 60fps) */
--wp-duration-jump:      800ms;    /* Celebratory leap */

/* Terminal blink */
--wp-duration-cursor-blink: 530ms;
```

### 4.4 Easing Curves

```css
--wp-ease-default:     cubic-bezier(0.25, 0.1, 0.25, 1);
--wp-ease-in:          cubic-bezier(0.4, 0, 1, 1);
--wp-ease-out:         cubic-bezier(0, 0, 0.2, 1);
--wp-ease-in-out:      cubic-bezier(0.4, 0, 0.2, 1);
--wp-ease-bounce:      cubic-bezier(0.34, 1.56, 0.64, 1);
--wp-ease-spring:      cubic-bezier(0.175, 0.885, 0.32, 1.275);

/* Mascot spring (Remotion spring equivalent) */
--wp-spring-stiffness: 140;
--wp-spring-damping:   11;
--wp-spring-mass:      1.2;
```

### 4.5 Z-Index Scale

```css
--wp-z-base:        0;
--wp-z-dropdown:    100;
--wp-z-sticky:      200;
--wp-z-modal-backdrop: 300;
--wp-z-modal:       400;
--wp-z-toast:       500;
--wp-z-tooltip:     600;
--wp-z-mascot:      1000;     /* Mascot overlay on terminal */
```

---

## 5. Pixel-Perfect Rendering Rules

### 5.1 Global CSS

```css
/* Prevent anti-aliasing on pixel art and sprite elements */
.wp-pixel-art,
.wp-mascot,
[class*="pixel-"] {
  image-rendering: pixelated;
  image-rendering: -moz-crisp-edges;
  image-rendering: crisp-edges;
  -ms-interpolation-mode: nearest-neighbor;
}

/* Pixel grid alignment — snap all layout to 4px grid */
.wp-grid {
  --wp-grid-base: 4px;
}

/* No border-radius on pixel elements (sharp corners) */
.wp-pixel {
  border-radius: 0;
}

/* Pixel border via box-shadow (no anti-aliased edges) */
.wp-pixel-border {
  box-shadow:
    1px 0 0 0 var(--wp-border-default),
    0 1px 0 0 var(--wp-border-default),
    -1px 0 0 0 var(--wp-border-default),
    0 -1px 0 0 var(--wp-border-default);
}
```

### 5.2 Grid Alignment Rules

```
- All UI elements snap to the 4px base grid
- Mascot sprites use a 16×16 or 24×24 logical pixel matrix
- Minimum interactive target: 40px × 40px (10 grid units × 10 grid units)
- Pixel art elements: minimum 16px × 16px logical size
- Terminal character grid: each cell = 1 character width × 1 line height
  - Half-block character (▄ U+2584) creates a 2:1 pixel ratio per cell
- SVG <rect> elements for mascot: integer pixel coordinates only
```

### 5.3 SVG Mascot Rendering

```css
/* SVG container must disable all smoothing */
.wp-mascot-svg {
  shape-rendering: crispEdges;
  image-rendering: pixelated;
  -ms-interpolation-mode: nearest-neighbor;
}

/* All mascot elements use <rect> — no <path>, no <circle>, no curves */
.wp-mascot-rect {
  fill: var(--wp-mascot-body);
}
```

### 5.4 Terminal Rendering

```css
/* Terminal container */
.wp-terminal {
  background: var(--wp-surface-terminal);
  font-family: var(--wp-font-terminal);
  font-size: var(--wp-font-size-terminal);
  line-height: var(--wp-line-height-terminal);
  color: var(--wp-text-primary);
}

/* Half-block character rendering */
.wp-terminal-half-block {
  /* ▄ U+2584 — bottom half of cell is filled */
  line-height: 1;
  font-size: inherit;
}

/* ANSI escape support */
.wp-terminal-24bit {
  /* Supports full 24-bit ANSI color escapes */
}
```

---

## 6. Icon System

### 6.1 8-Bit Pixel Art Icon Style

```css
/* Icon container */
.wp-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  image-rendering: pixelated;
  flex-shrink: 0;
}
```

### 6.2 Icon Sizes

```css
--wp-icon-xxs:  12px;   /* Inline, status dots */
--wp-icon-xs:   14px;   /* Label icons */
--wp-icon-sm:   16px;   /* Button icons, menu items */
--wp-icon-md:   20px;   /* Standard UI icons */
--wp-icon-lg:   24px;   /* Section headers, tabs */
--wp-icon-xl:   32px;   /* Empty states, features */
--wp-icon-2xl:  48px;   /* Hero, mascot display */
--wp-icon-3xl:  64px;   /* Large mascot, splash */

/* Mascot pixel matrix (logical pixels, not CSS px) */
--wp-mascot-matrix: 16px;    /* 16×16 logical grid */
--wp-mascot-matrix-lg: 24px; /* 24×24 logical grid */

/* Each logical pixel = (container size / matrix size) */
```

### 6.3 Icon Rendering

```css
/* All custom icons built as SVG <rect> grids */
.wp-icon-grid {
  /* Icon defined as grid of <rect> elements, each rect = 1 logical pixel */
  shape-rendering: crispEdges;
}

/* For CSS-based icons (no SVG), use box-shadow pixel stacks */
.wp-icon-pixel {
  background: transparent;
  box-shadow:
    /* Each pixel is a box-shadow entry */
    /* e.g., two orange pixels at positions (1,1) and (2,1) */
    calc(1 * var(--wp-pixel-unit)) calc(1 * var(--wp-pixel-unit)) 0 0 var(--wp-color-orange-500),
    calc(2 * var(--wp-pixel-unit)) calc(1 * var(--wp-pixel-unit)) 0 0 var(--wp-color-orange-500);
}
```

### 6.4 Icon Usage Guide

| Token | Size | Use Case |
|-------|------|----------|
| `--wp-icon-xxs` | 12px | Status indicators, badge dots |
| `--wp-icon-xs` | 14px | Inline with caption/label text |
| `--wp-icon-sm` | 16px | Menu items, button left-icon, tab icons |
| `--wp-icon-md` | 20px | Toolbar commands, nav items, list leading icon |
| `--wp-icon-lg` | 24px | Section headers, feature cards |
| `--wp-icon-xl` | 32px | Empty states, settings categories |
| `--wp-icon-2xl` | 48px | Hero displays, mascot avatar |
| `--wp-icon-3xl` | 64px | Splash screens, large mascot display |

---

## 7. State Tokens

### 7.1 Mascot State Visual Mapping

```css
/* Each state maps to a CSS class on the mascot container */

.wp-mascot--idle {}
  /* Gentle squat-stand breathing, 2000ms cycle */
  /* CLI: [OO] */

.wp-mascot--thinking {}
  /* Alternating pedipalp twitch (every 4fr @ 60fps), eye catchlight pan */
  /* CLI: [**] */

.wp-mascot--working {}
  /* Forward-tilted body, rapid leg movement */
  /* CLI: [^^] */

.wp-mascot--celebrating {}
  /* Parabolic leap + squash landing + pixel confetti */
  /* CLI: [ \-/ ] */

.wp-mascot--alert {
  /* Red palette shift */
  --wp-mascot-body: var(--wp-mascot-body-alert);
}
  /* Micro-shaking on X axis */
  /* CLI: [!!] */

.wp-mascot--failed {
  /* Flat body compression */
  --wp-mascot-body: var(--wp-mascot-body-failed);
}
  /* Crossed eyes (dizzy pupils) */
  /* CLI: [XX] */

.wp-mascot--sleeping {}
  /* Folded limbs, closed eyes, sleep bubbles */
  /* CLI: [ - - ] zZ */
```

### 7.2 UI State Tokens

```css
--wp-state-hover-bg:          var(--wp-surface-hover);
--wp-state-hover-border:      var(--wp-border-default);
--wp-state-active-bg:         var(--wp-surface-active);
--wp-state-active-border:     var(--wp-border-strong);
--wp-state-disabled-opacity:  0.4;
--wp-state-focus-ring:        0 0 0 2px var(--wp-ring-focus);
--wp-state-focus-ring-error:  0 0 0 2px rgba(239, 68, 68, 0.4);
--wp-state-error-bg:          var(--wp-color-error-bg);
```

---

## 8. macOS App Icon Tokens

```css
/* Apple-style squircle with 22.37% corner radius + 60% Figma smoothing */
.wp-app-icon {
  border-radius: var(--wp-radius-squircle);
  overflow: hidden;
}

/* 10-15% safe margin for mascot inside app icon */
--wp-app-icon-safe-margin: 12.5%;

/* Drop shadow */
.wp-app-icon-shadow {
  filter: blur(10px);
  opacity: 0.35;
}

/* Double-stroke masking for crisp SVG borders */
.wp-app-icon-stroke {
  outline: 1px solid rgba(255, 255, 255, 0.08);
  outline-offset: -1px;
}
```

---

## 9. Token Reference Card

| Category | Count | Prefix |
|----------|-------|--------|
| Colors | 55+ | `--wp-color-*`, `--wp-surface-*`, `--wp-border-*`, `--wp-text-*`, `--wp-mascot-*` |
| Typography | 25+ | `--wp-font-*`, `--wp-font-size-*`, `--wp-line-height-*`, `--wp-letter-spacing-*`, `--wp-type-*` |
| Spacing | 15 | `--wp-space-*` |
| Layout | 7 | `--wp-content-*`, `--wp-bp-*` |
| Border Radius | 7 | `--wp-radius-*` |
| Shadows | 10 | `--wp-shadow-*` |
| Animation | 10+ | `--wp-duration-*`, `--wp-ease-*` |
| Z-Index | 7 | `--wp-z-*` |
| Icons | 8 | `--wp-icon-*` |
| State | 7 | `--wp-state-*` |
| App Icon | 3 | `--wp-app-icon-*` |
| **Total** | **~155 tokens** | |
