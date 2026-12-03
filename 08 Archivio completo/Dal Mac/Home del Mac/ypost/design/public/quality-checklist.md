# WhyPost Design System — Quality Checklist

## Visual Consistency

- [ ] **SVG favicon renders identically in Chrome, Firefox, Safari, Edge** — test 32×32 in-browser
- [ ] **macOS app icon** uses proper squircle (22.37% corner radius, 60% Figma smoothing) with 10–15% safe margin
- [ ] **logo/web/favicon.ico** contains both 16×16 and 32×32 frames
- [ ] **All platform icons share the same 8-bit pixel grid** — no resampling or anti-aliasing
- [ ] **`image-rendering: pixelated`** applied to all `<img>` and `<canvas>` elements rendering the mascot
- [ ] **Double-stroke masking** applied for crisp SVG borders at all sizes
- [ ] **10px Gaussian blur drop shadow** present on mascot in macOS icon renders

## Animation Performance

- [ ] **60 FPS confirmed** in Chrome DevTools Performance panel for all Remotion compositions
- [ ] **No CSS layout properties animated** — only `transform` and `opacity`
- [ ] **Spring interpolation** uses `spring({ stiffness: 140, damping: 11, mass: 1.2 })` — verify no oscillation
- [ ] **Ease-out curves only** (quart/quint/expo) — no bounce, no elastic
- [ ] **Idle breathing cycle** completes at exactly 2000ms period — verify no frame skip
- [ ] **Pedipalp twitch** alternates every 4 frames in `Thinking` state
- [ ] **Celebrating parabola** keyframes: squash (0–15%), flight (15–80%), splat/settle (80–100%)
- [ ] **Confetti** in Celebrating state does not exceed 30 particles for performance
- [ ] **`will-change: transform`** set on animated elements
- [ ] **GPU compositing** confirmed — no repaint triggers in Layers panel
- [ ] **Alert micro-shake** amplitude ≤2px to avoid triggering vestibular disorders

## Accessibility

- [ ] **`prefers-reduced-motion`** media query disables all Remotion-driven animations
- [ ] **Icon alt text** describes the mascot: "WhyPost 8-bit jumping spider mascot"
- [ ] **ANSI terminal animations** have a non-animated fallback CLI text (e.g., `[OO]`, `[^^]`)
- [ ] **Color is not the sole differentiator** for state — each mascot state has distinct shape/pose
- [ ] **Alert state** does not use rapid flashing (>3Hz) — verify ≤2 flashes per second
- [ ] **Sleeping state** does not contain any animation when `prefers-reduced-motion` is set

## Color & Contrast

- [ ] **Core orange #FF6F20** meets WCAG AA (4.5:1) against white backgrounds
- [ ] **Core orange #FF6F20** meets WCAG AA against dark-mode backgrounds
- [ ] **Dark variant #C44E11** meets WCAG AA against light backgrounds
- [ ] **Dark-mode SVG fill #FF884D** verified against expected dark background
- [ ] **Failed-state red #D32F2F** meets WCAG AA for error indicators
- [ ] **Eye white (#FFFFFF) and black (#000000)** provide maximum contrast for the focal point
- [ ] **No `#000` or `#fff` neutrals in body** — body uses branded orange tones only
- [ ] **Color strategy identified**: Committed (single saturated orange carries 30–60% of surface)
- [ ] **OKLCH values** verified for all colors — chroma is reasonable at given lightness

## Scalability (16px to 1024px)

- [ ] **At 16×16**: mascot is recognizable as a spider (legs + eye pattern visible)
- [ ] **At 32×32**: full detail legible (favicon.ico primary size)
- [ ] **At 180×180**: apple-touch-icon renders with no anti-aliasing artifacts
- [ ] **At 512×512 +**: pixel grid remains crisp — no rounding or blurring
- [ ] **Logical pixel grid** ratio verified across all sizes (2× or 3× upscale = clean)
- [ ] **Pixel doubling** at non-integer scale factors — test at 150%, 175% DPI

## Cross-Platform Rendering

- [ ] **SVG dark mode** `@media (prefers-color-scheme: dark)` works in:
  - [ ] Chrome (macOS, Windows, Linux)
  - [ ] Safari (macOS, iOS)
  - [ ] Firefox (macOS, Windows)
  - [ ] Edge (Windows)
- [ ] **favicon.ico** renders in IE 11+ (legacy format fallback)
- [ ] **apple-touch-icon.png** opaque — no transparency issues on iOS Safari
- [ ] **Terminal ANSI** renders correctly in: iTerm2, Terminal.app, tmux, VS Code terminal
- [ ] **Terminal compact mode** activates below 50 columns — verify no wrapping artifacts
- [ ] **ANSI color state tracking** minimizes escape sequences — verify no more than 1 change per 2 rows
- [ ] **Half-block character `▄` (U+2584)** renders as 2:1 pixel ratio — test on macOS + Linux
- [ ] **SVG `<view>`** element not required — `viewBox="0 0 32 32"` is sufficient

## Code Quality

- [ ] **No `<path>` or `<circle>` elements** in mascot SVGs — only `<rect>`
- [ ] **Remotion compositions** use `useCurrentFrame()` for deterministic rendering
- [ ] **Spring physics config** matches spec exactly (stiffness: 140, damping: 11, mass: 1.2)
- [ ] **Torso clip mask** (`<clipPath>`) prevents leg-root overlap in all animation states
- [ ] **Terminal renderer** uses `stty size` with 5s TTL cache — no redundant syscalls
- [ ] **No magic numbers** in animation code without named constants

## Anti-Patterns (Impeccable Bans)

- [ ] **No side-stripe borders** on any UI element
- [ ] **No gradient text** (`background-clip: text`)
- [ ] **No glassmorphism** as a default decorative effect
- [ ] **No hero-metric template** (big number + small label + stats)
- [ ] **No identical card grids** (same-sized cards with icon + heading + text)
- [ ] **No em dashes** in any copy
- [ ] **Nested cards** are absent
- [ ] **Modals** are not the first affordance for any interaction
