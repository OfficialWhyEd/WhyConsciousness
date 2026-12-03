# WhyEmuGba Design Token System

> Complete CSS custom property specification for the WhyEmuGba GBA emulator bridge — dark terminal UI, pixel-perfect canvas, macOS-native quality. Extracted from `style.css` live values. All radii, colors, and spacing reflect actual rendered CSS (not DESIGN.md design intent where they differ).

---

## 1. Color System

### 1.1 Surface & Background

```css
--wem-bg-primary:       #0d0d0d;   /* Page background — deepest surface */
--wem-bg-secondary:     #161616;   /* Sidebar, panels, chat header */
--wem-bg-card:          #1e1e1e;   /* Section headers, agent cards, chat bubbles */
--wem-bg-hover:         #282828;   /* Hover state for cards, buttons, list items */
--wem-bg-canvas:        #111;      /* Game canvas container background */
--wem-bg-canvas-inner:  #0a0a0a;   /* Canvas element itself (pixel-black) */
--wem-bg-loading:       rgba(0,0,0,0.85); /* Loading overlay behind skeleton */
--wem-bg-overlay:       rgba(0,0,0,0.7);  /* Modal backdrop */
```

### 1.2 Text Colors

```css
--wem-text-primary:     #e8e8e8;   /* Primary body text — near-white */
--wem-text-secondary:   #888;      /* Secondary body, button default, agent output */
--wem-text-muted:       #555;      /* Labels, timestamps, placeholder, badges */
--wem-text-accent:      #fff;      /* Text on accent backgrounds (badges, buttons) */
```

### 1.3 Accent & Semantic Colors

```css
--wem-accent:           #5e9eff;   /* Primary interactive — electric blue */
--wem-accent-dim:       #3a6fcf;   /* Pressed/hover state for accent elements */
--wem-accent-bg-subtle: rgba(94, 158, 255, 0.08);  /* Agent card active bg */
--wem-accent-border-subtle: rgba(94, 158, 255, 0.2); /* Agent card active border */
--wem-accent-bg-toggle: rgba(94, 158, 255, 0.1);    /* AI toggle default bg */
--wem-accent-bg-toggle-hover: rgba(94, 158, 255, 0.2); /* AI toggle hover bg */
```

### 1.4 Status Colors

```css
--wem-green:            #34c759;   /* Connection alive, success states, toggle on */
--wem-orange:           #ff9f0a;   /* Warnings, rewind accent, decision timers */
--wem-orange-bg-subtle: rgba(255, 159, 10, 0.1); /* AI toggle off bg */
--wem-orange-bg-hover:  rgba(255, 159, 10, 0.2); /* AI toggle off hover */
--wem-red:              #ff453a;   /* Errors, critical states, badge count */
--wem-purple:           #bf5af2;   /* Reserved for future use or agent role */
```

### 1.5 Border Colors

```css
--wem-border:           #2a2a2a;   /* Default border — sidebar, sections, cards, inputs */
--wem-border-focus:     #5e9eff;   /* Focus ring on inputs, textareas */
--wem-thought-border:   rgba(94, 158, 255, 0.12); /* Thought entry card border */
```

### 1.6 Mesh Gradient (Background Blobs)

```css
--wem-mesh-blob-a: oklch(0.25 0.06 260 / 0.5);  /* Large blob, top-left */
--wem-mesh-blob-b: oklch(0.22 0.05 240 / 0.4);  /* Medium blob, bottom-right */
--wem-mesh-blob-c: oklch(0.20 0.04 280 / 0.3);  /* Small blob, center */
--wem-mesh-blur:    80px;        /* Blur radius on all mesh blobs */
--wem-mesh-opacity: 0.08;        /* Base opacity for mesh blobs */
```

### 1.7 Misc Utilities

```css
--wem-selection-bg:  #5e9eff;    /* Text selection background */
--wem-selection-text: #fff;      /* Text selection foreground */
--wem-scrollbar-width: 6px;      /* Webkit scrollbar width */
--wem-scrollbar-thumb: #2a2a2a;  /* Scrollbar thumb color */
--wem-scrollbar-radius: 3px;     /* Scrollbar thumb border radius */
```

---

## 2. Typography System

### 2.1 Font Families

```css
--wem-font-ui:   -apple-system, BlinkMacSystemFont, "SF Pro", "Helvetica Neue", sans-serif;
--wem-font-mono: "SF Mono", "Menlo", monospace;
```

### 2.2 Type Scale

```css
--wem-font-size-hero:       15px;   /* Chat brand heading */
--wem-font-size-body:       14px;   /* Base body, chat messages */
--wem-font-size-caption:    13px;   /* Decision buttons, modal tabs, settings labels */
--wem-font-size-small:      12px;   /* Agent names, section headers input placeholder */
--wem-font-size-xs:         11px;   /* Control labels, timestamps, status text, mono log */
--wem-font-size-xxs:        10px;   /* Badges, collapse arrow, overline, manual indicator */
--wem-font-size-xxx:         9px;   /* Control group labels, activity time */
```

### 2.3 Font Weights

```css
--wem-font-weight-medium:   500;    /* Modal tabs */
--wem-font-weight-semibold: 600;    /* Section headers, AI toggle, button labels, agent names */
--wem-font-weight-bold:     700;    /* Chat brand, badges */
```

### 2.4 Line Heights

```css
--wem-line-height-base:     1.5;    /* Body text, chat messages */
--wem-line-height-tight:    1.4;    /* Thought entries */
```

### 2.5 Letter Spacing

```css
--wem-letter-spacing-tight:   -0.3px;  /* Chat brand */
--wem-letter-spacing-normal:  0px;     /* Default */
--wem-letter-spacing-wide:    0.2px;   /* Primary buttons */
--wem-letter-spacing-wider:   0.3px;   /* AI badge */
--wem-letter-spacing-upper:   0.5px;   /* Section headers, uppercase labels, loading skeleton */
--wem-letter-spacing-ctrl:    1px;     /* Control group labels */
```

### 2.6 Typography Presets

```css
--wem-type-hero:        700 var(--wem-font-size-hero)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-body:        400 var(--wem-font-size-body)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-caption:     400 var(--wem-font-size-caption)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-small:       400 var(--wem-font-size-small)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-xs:          400 var(--wem-font-size-xs)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-xxs:         400 var(--wem-font-size-xxs)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-label:       600 var(--wem-font-size-xxs)/1 var(--wem-font-ui);   /* Section header */
--wem-type-badge:       700 var(--wem-font-size-xxs)/1 var(--wem-font-ui);   /* Count badges */
--wem-type-mono:        400 var(--wem-font-size-xs)/var(--wem-line-height-tight) var(--wem-font-mono);
--wem-type-button:      600 var(--wem-font-size-caption)/1 var(--wem-font-ui);
--wem-type-ctrl-label:  600 var(--wem-font-size-xxx)/1 var(--wem-font-ui);   /* D-Pad, AB labels */
--wem-type-msg-user:    400 var(--wem-font-size-body)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-msg-ai:      400 var(--wem-font-size-body)/var(--wem-line-height-base) var(--wem-font-ui);
--wem-type-msg-system:  400 var(--wem-font-size-xs)/var(--wem-line-height-base) var(--wem-font-ui);
```

---

## 3. Spacing System

### 3.1 Base Grid

```css
/* Base unit: 4px — all spacing snaps to 4px grid */
--wem-space-1:   4px;    /* Control group gaps, inline icon gaps */
--wem-space-2:   8px;    /* Canvas padding, agent list gap, section content padding */
--wem-space-3:   12px;   /* Chat message padding (vertical), modal gap */
--wem-space-4:   16px;   /* Chat padding (lateral), modal padding, decision padding */
--wem-space-5:   20px;   /* Decision overlay padding, section header gap */
--wem-space-6:   24px;   /* Modal padding (large), major card gaps */
--wem-space-8:   32px;   /* Not currently used — reserved for section splits */
--wem-space-10:  40px;   /* Empty state padding */
--wem-space-12:  48px;   /* Not currently used — reserved */
```

### 3.2 Usage Guide

| Token | Value | Usage |
|-------|-------|-------|
| `--wem-space-1` | 4px | D-Pad inner gaps, ctrl-row gaps, header actions, AI toggle dot margins |
| `--wem-space-2` | 8px | Section header icon gap, canvas padding, agent card padding, agent list gap (4px), log panel header gap |
| `--wem-space-3` | 12px | Chat header gap (left), game card gap, session detail gap, empty state gap |
| `--wem-space-4` | 16px | Chat padding (lateral), modal padding, decision bottom, msg padding |
| `--wem-space-5` | 20px | Decision overlay padding, dock placeholder padding |
| `--wem-space-6` | 24px | Modal padding (balanced), game loading skeleton gap |
| `--wem-space-10` | 40px | Empty state vertical padding |

### 3.3 Specific Gap Tokens

```css
--wem-gap-section-header:   8px;    /* Icon + label in section headers */
--wem-gap-header-actions:   4px;    /* Between header action buttons */
--wem-gap-ctrl-group:       6px;    /* Between main control groups vertically */
--wem-gap-ctrl-row:         4px;    /* Between buttons in a row */
--wem-gap-dpad:             2px;    /* Between D-Pad buttons */
--wem-gap-ab:               8px;    /* Gap between A and B buttons */
--wem-gap-agent-list:       4px;    /* Between agent cards */
--wem-gap-chat-msg:         6px;    /* Between chat messages */
--wem-gap-chat-input:       8px;    /* Between input actions and textarea */
--wem-gap-log-entries:      2px;    /* Between activity/thought entries */
--wem-gap-modal-tabs:       4px;    /* Between tab buttons */
--wem-gap-game-cards:       6px;    /* Between game cards */
--wem-gap-decision-options: 6px;    /* Between decision buttons */
```

---

## 4. Layout Tokens

### 4.1 Sidebar

```css
--wem-sidebar-width:     380px;   /* Default sidebar width */
--wem-sidebar-min:       200px;   /* Minimum sidebar width (min-width: 0 on element) */
--wem-sidebar-basis:     var(--sidebar-w, 380px); /* Dynamic via JS variable */
```

### 4.2 Splitter

```css
--wem-splitter-width:    10px;    /* Panel splitter column width */
--wem-splitter-grip:     2px;    /* Splitter visible line width */
--wem-splitter-grip-height: 32px; /* Splitter grip notch height */
--wem-splitter-hit-area: 12px;   /* ::after inset on each side for drag hit target */
```

### 4.3 Chat Panel

```css
--wem-chat-min-width:    200px;   /* Minimum chat panel width */
--wem-chat-header-padding: 10px 16px; /* Chat header vertical + horizontal padding */
--wem-chat-msg-max-width: 78%;    /* Max width of individual chat bubbles */
--wem-chat-msg-padding:  10px 14px; /* Chat bubble inner padding */
--wem-chat-input-padding: 10px 14px; /* Chat input area padding */
```

### 4.4 Floating Emulator

```css
--wem-float-width:      520px;   /* Default floating emulator width */
--wem-float-height:     420px;   /* Default floating emulator height */
--wem-float-min-width:  300px;   /* Minimum floating emulator width */
--wem-float-min-height: 240px;   /* Minimum floating emulator height */
--wem-float-top:        60px;    /* Floating emulator initial top offset */
--wem-float-left:       60px;    /* Floating emulator initial left offset */
```

### 4.5 Log Panel

```css
--wem-log-width:        380px;    /* Activity log panel default width */
--wem-log-max-width:    90vw;     /* Activity log panel max width on small viewports */
```

### 4.6 Modal

```css
--wem-modal-max-width:  500px;    /* Modal content container max width */
--wem-modal-width:      90%;      /* Modal responsive width */
--wem-modal-padding:    24px;     /* Modal inner padding */
--wem-modal-max-height: 80vh;     /* Modal max height before scroll */
--wem-modal-negative-margin: -24px; /* Modal tab bar negative margin to extend outside */
```

### 4.7 Decision Overlay

```css
--wem-decision-max-width: 400px;  /* Decision overlay max width */
--wem-decision-width:     90%;    /* Decision responsive width */
--wem-decision-bottom:    80px;   /* Distance from canvas bottom */
```

### 4.8 Empty State

```css
--wem-empty-max-width:  280px;   /* Empty state text max width for readability */
```

### 4.9 Breakpoints

```css
--wem-bp-sm:  640px;    /* Compact layout threshold */
--wem-bp-md:  768px;    /* Tablet threshold */
--wem-bp-lg:  1024px;   /* Desktop threshold */
--wem-bp-xl:  1280px;   /* Wide desktop */
```

### 4.10 Grid

```css
--wem-layout-panoramic:  var(--sidebar-w, 380px) var(--wem-splitter-width) 1fr;
/* Panoramic layout: sidebar | splitter | chat-fill */
```

---

## 5. Component Tokens

### 5.1 Border Radius

```css
--wem-radius:       10px;    /* Default — inputs, textareas, primary buttons, game container */
--wem-radius-sm:     6px;    /* Small — icon buttons, agent cards, control small buttons, tabs */
--wem-radius-lg:    14px;    /* Large — chat bubbles, modal, decision overlay */
--wem-radius-pill:  20px;    /* Pill shape — AI toggle button */
--wem-radius-badge:  8px;    /* Badge number count */
--wem-radius-full:  50%;     /* Circle — control buttons, toggle dot, avatars */
--wem-radius-entry:  4px;    /* Micro — activity entries, thought entries */
--wem-radius-scrollbar: 3px; /* Scrollbar thumb rounding */
```

### 5.2 Shadows / Elevation

```css
--wem-shadow-card:       0 4px 24px rgba(0,0,0,0.4);       /* Default card shadow */
--wem-shadow-modal:      0 20px 60px rgba(0,0,0,0.5);      /* Modal elevation */
--wem-shadow-decision:   0 8px 40px rgba(0,0,0,0.6);       /* Decision overlay */
--wem-shadow-float:      0 12px 48px rgba(0,0,0,0.6);      /* Floating emulator */
--wem-shadow-log:        -4px 0 30px rgba(0,0,0,0.5);      /* Log panel (right side) */
--wem-shadow-canvas-inner: inset 0 0 30px rgba(0,0,0,0.5); /* Canvas inner shadow */
```

### 5.3 Animation Durations

```css
--wem-duration-instant:    50ms;     /* Not used — reserved */
--wem-duration-fast:      100ms;     /* Control button press, scale transforms */
--wem-duration-normal:    150ms;     /* Button hover, panel splitter, icon hover, card hover */
--wem-duration-slow:      200ms;     /* Toggle transitions, badge state, collapse arrow, input focus, modal tab */
--wem-duration-panel:     250ms;     /* Log panel slide-in, slide-in animations */
--wem-duration-glacial:   300ms;     /* Section collapse, fade-in, decision overlay, modal content */
```

### 5.4 Easing Curves

```css
--wem-ease-default: cubic-bezier(0.16, 1, 0.3, 1);  /* All transitions — custom ease-out */
--wem-ease-pulse:   ease;                              /* Pulse animation keyframes */
```

### 5.5 Z-Index Scale

```css
--wem-z-section-header:   1;      /* Sticky section headers */
--wem-z-splitter:        10;      /* Panel splitter */
--wem-z-canvas-overlay:  10;      /* Decision overlay over canvas */
--wem-z-log-panel:       50;      /* Floating log panel (always above sidebar) */
--wem-z-float-emu:       60;      /* Floating emulator window */
--wem-z-modal-overlay:   100;     /* Modal backdrop */
--wem-z-mesh-bg:         -1;      /* Background mesh behind everything */
```

### 5.6 Scrollbar

```css
--wem-scrollbar-size:      6px;     /* Webkit scrollbar width */
--wem-scrollbar-radius:    3px;     /* Scrollbar thumb corner radius */
--wem-scrollbar-track:     transparent; /* Scrollbar track color */
--wem-scrollbar-thumb:     var(--wem-border); /* Scrollbar thumb color */
--wem-scrollbar-sidebar:  thin;    /* Firefox: thin scrollbar on sidebar */
```

---

## 6. Emulator-Specific Tokens

### 6.1 Canvas

```css
--wem-canvas-native-width:  480px;     /* GBA native resolution width */
--wem-canvas-native-height: 320px;     /* GBA native resolution height */
--wem-canvas-aspect-ratio:  3/2;       /* GBA aspect ratio (3:2) */
--wem-canvas-rendering:     pixelated; /* Nearest-neighbor pixel rendering */
```

### 6.2 Control Buttons

```css
--wem-ctrl-btn-size:       36px;    /* Standard control button diameter */
--wem-ctrl-btn-ab-size:    44px;    /* A/B action button diameter */
--wem-ctrl-btn-sm-width:   48px;    /* Select/Start button width */
--wem-ctrl-btn-sm-radius:   6px;    /* Select/Start border radius (squircle) */
--wem-ctrl-trigger-size:   40px;    /* L/R shoulder button width */
--wem-ctrl-trigger-radius:  6px;    /* L/R shoulder border radius */
--wem-ctrl-btn-scale-press: 0.92;   /* Scale transform on button press */

--wem-ctrl-float-btn-size:     30px; /* Floating emulator control buttons */
--wem-ctrl-float-ab-size:      34px; /* Floating emulator A/B buttons */
--wem-ctrl-float-font-size:    10px; /* Floating emulator button font */

--wem-ctrl-divider-width:  1px;    /* Vertical divider between control groups */
```

### 6.3 Game Loading Skeleton

```css
--wem-skeleton-width:  60%;     /* Loading skeleton relative to container */
--wem-skeleton-height: 60%;     /* Loading skeleton relative to container */
```

### 6.4 Agent Cards

```css
--wem-agent-card-padding:     6px 8px;   /* Agent card inner padding */
--wem-agent-icon-size:        24px;      /* Agent icon container width */
--wem-agent-icon-font:        16px;      /* Agent emoji font size */
--wem-agent-output-max-width: 160px;     /* Agent output text truncation width */
--wem-agent-idle-opacity:     0.5;       /* Idle agent card opacity */
```

### 6.5 AI Toggle

```css
--wem-toggle-dot-size:  8px;    /* AI toggle status dot diameter */
--wem-toggle-scale:     0.95;   /* AI toggle press scale transform */
```

### 6.6 Badge (Count)

```css
--wem-badge-min-width:  16px;    /* Minimum width for count badges */
--wem-badge-offset-top:  -2px;   /* Top offset for notification position */
--wem-badge-offset-right: -4px;  /* Right offset for notification position */
```

### 6.7 Resize Handle

```css
--wem-resize-handle-size: 16px;   /* Floating emulator bottom-right resize corner */
```

### 6.8 Rewind Button

```css
--wem-rewind-padding:  3px 10px;  /* Rewind button inner padding */
```

### 6.9 Entry Dots (Session Detail)

```css
--wem-entry-dot-size:   6px;     /* Activity entry status dot */
--wem-entry-time-width: 44px;    /* Minimum width for timestamp in entries */
```

### 6.10 Log Panel Entries

```css
--wem-act-time-min-width: 40px;  /* Minimum width for activity entry timestamp */
```

---

## 7. State Tokens

### 7.1 Hover States

```css
--wem-hover-bg:            var(--wem-bg-hover);           /* Card hover background */
--wem-hover-color:         var(--wem-text-primary);       /* Text color on hover */
--wem-hover-border:        var(--wem-accent);             /* Control button border on hover */
--wem-hover-splitter:      var(--wem-accent);             /* Panel splitter grip on hover */
--wem-hover-rewind-border: var(--wem-orange);             /* Rewind border on hover */
--wem-hover-rewind-color:  var(--wem-orange);             /* Rewind text on hover */
```

### 7.2 Active / Pressed States

```css
--wem-active-scale:        0.92;    /* Control button press scale */
--wem-active-scale-toggle: 0.95;    /* AI toggle press scale */
--wem-active-scale-btn:    0.93;    /* Icon button press scale */
--wem-active-scale-primary: 0.97;   /* Primary button press scale */
--wem-active-bg:           var(--wem-accent-dim);         /* Control button pressed bg */
--wem-active-color:        #fff;                          /* Control button pressed text */
--wem-active-border:       var(--wem-accent-dim);         /* Control button pressed border */
```

### 7.3 Focus States

```css
--wem-focus-ring:       0 0 0 1px var(--wem-accent);      /* Input/textarea focus ring */
--wem-focus-outline:    2px solid var(--wem-accent);      /* :focus-visible outline */
--wem-focus-offset:     2px;                              /* :focus-visible outline offset */
--wem-focus-input-border: var(--wem-accent);               /* Textarea focus border color */
```

### 7.4 Disabled / Hidden States

```css
--wem-display-hidden:   none !important;  /* .hidden utility */
--wem-agent-idle-opacity: 0.5;            /* Idle agent cards */
--wem-controls-opacity-float: 0.3;       /* Docked controls opacity when floating */
--wem-ctrl-blank-visibility: hidden;      /* Blank D-Pad center button */
```

### 7.5 Selection

```css
--wem-selection-bg:  var(--wem-accent);   /* ::selection background */
--wem-selection-text: #fff;               /* ::selection text color */
```

### 7.6 Tab State

```css
--wem-tab-active-bg:  var(--wem-bg-card);  /* Active tab background */
--wem-tab-active-color: var(--wem-text-primary); /* Active tab text */
--wem-tab-hover-bg:   var(--wem-bg-hover); /* Tab hover background */
--wem-tab-accent:     var(--wem-accent);    /* Active tab underline + text */
```

### 7.7 Toggle Switch

```css
--wem-toggle-width:       40px;    /* Toggle track width */
--wem-toggle-height:      22px;    /* Toggle track height */
--wem-toggle-radius:      11px;    /* Toggle track radius (height/2) */
--wem-toggle-knob-size:   18px;    /* Toggle knob diameter */
--wem-toggle-knob-offset: 2px;     /* Toggle knob initial inset */
--wem-toggle-knob-translate: 18px; /* Toggle knob slide distance (on.n - 2*offset) */
--wem-toggle-bg-off:     var(--wem-border);  /* Toggle off background */
--wem-toggle-bg-on:      var(--wem-green);   /* Toggle on background */
```

---

## 8. Icon System

### 8.1 Icon Sizes

```css
--wem-icon-xxs:  12px;   /* Badge icons, rewind icon, control button arrow icons */
--wem-icon-xs:   14px;   /* Floating emulator dock button, log close */
--wem-icon-sm:   16px;   /* Standard icon button SVG, section header SVG */
--wem-icon-md:   18px;   /* Chat header action buttons (voice, log, games, etc.) */
--wem-icon-lg:   24px;   /* Game card icon, feature icons */
--wem-icon-xl:   36px;   /* Empty state icon */
```

### 8.2 Icon SVG Properties

```css
--wem-icon-svg-viewbox:   0 0 20 20;   /* Standard viewBox for 18px icons */
--wem-icon-svg-stroke:    currentColor; /* Icons inherit color */
--wem-icon-svg-stroke-width: 1.5;       /* Consistent stroke weight */
--wem-icon-svg-fill:      none;         /* Default fill (exceptions use fill="currentColor") */
```

### 8.3 Icon-Specific Dimensions

```css
--wem-icon-badge:        12px;    /* AI badge icon (user icon) — smaller for inline */
--wem-icon-btn-popout:   16px;    /* Popout/float icon */
--wem-icon-btn-fullscreen: 16px;  /* Fullscreen toggle icon */
--wem-icon-btn-rom:      16px;    /* Load ROM button icon */
--wem-icon-section:      16px;    /* Section header SVG dimensions (16x16) */
--wem-icon-settings:     18px;    /* Settings gear icon */
--wem-icon-log:          16px;    /* Log panel header SVG */
--wem-icon-modal-close:  14px;    /* Modal close button SVG */
--wem-icon-agent:        24px;    /* Agent card icon container */
--wem-icon-game-card:    28px;    /* Game card leading icon (emoji) */
--wem-icon-empty-state:  36px;    /* Empty state icon (emoji size) */
```

### 8.4 Icon Rendering Rules

```css
/* All SVG icons in WhyEmuGba use:
 * - viewBox="0 0 20 20" (standard)
 * - fill="none" / stroke="currentColor"
 * - stroke-width="1.5"
 * - Consistent 1.5px stroke weight across all icons
 * - No filled icons (exception: status dots, toggle dots)
 * - No pixel art — clean vector strokes matching SF Pro aesthetic
 * - Icons are inline SVG, not external files
 * - Container: .btn-icon (padding: 5px, radius: var(--wem-radius-sm))
 */
```

### 8.5 Icon Usage Guide

| Token                | Size | Use Case                                   |
|----------------------|------|--------------------------------------------|
| `--wem-icon-xxs`     | 12px | Rewind arrow, collapse arrow, inline status |
| `--wem-icon-xs`      | 14px | Float dock button, close button, resize     |
| `--wem-icon-sm`      | 16px | All section header SVGs, icon buttons, D-Pad arrows, badge icon |
| `--wem-icon-md`      | 18px | Chat header toolbar (voice, log, settings)  |
| `--wem-icon-lg`      | 24px | Not currently used — reserved for future     |
| `--wem-icon-xl`      | 36px | Empty state visual icon                      |

---

## Token Reference Card

| Category | Count | Prefix |
|----------|-------|--------|
| Colors | 32 | `--wem-bg-*`, `--wem-text-*`, `--wem-accent-*`, `--wem-{green,orange,red,purple}-*`, `--wem-border-*`, `--wem-mesh-*`, `--wem-selection-*`, `--wem-scrollbar-*` |
| Typography | 25 | `--wem-font-*`, `--wem-font-size-*`, `--wem-font-weight-*`, `--wem-line-height-*`, `--wem-letter-spacing-*`, `--wem-type-*` |
| Spacing | 28 | `--wem-space-*`, `--wem-gap-*` |
| Layout | 24 | `--wem-sidebar-*`, `--wem-splitter-*`, `--wem-chat-*`, `--wem-float-*`, `--wem-log-*`, `--wem-modal-*`, `--wem-decision-*`, `--wem-empty-*`, `--wem-bp-*`, `--wem-layout-*` |
| Component | 20 | `--wem-radius-*`, `--wem-shadow-*`, `--wem-duration-*`, `--wem-ease-*`, `--wem-z-*`, `--wem-scrollbar-*` |
| Emulator-Specific | 25 | `--wem-canvas-*`, `--wem-ctrl-*`, `--wem-skeleton-*`, `--wem-agent-*`, `--wem-toggle-*`, `--wem-badge-*`, `--wem-resize-*`, `--wem-rewind-*`, `--wem-entry-*`, `--wem-act-*` |
| State | 24 | `--wem-hover-*`, `--wem-active-*`, `--wem-focus-*`, `--wem-tab-*`, `--wem-toggle-*`, `--wem-selection-*` |
| Icon System | 15 | `--wem-icon-*`, `--wem-icon-svg-*` |
| **Total** | **~193 tokens** | `--wem-*` prefix |
