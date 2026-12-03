# WhyPost 8-Bit Little Jumping Spider Mascot - Technical Specifications and Design System

## Brand Overview
- **Product:** WhyPost (Ypost)
- **Mascot:** 8-Bit Little Jumping Spider (Salticidae)
- **Style:** 8-bit pixel art, hard-edged rectangular geometry
- **Grid:** 16×16 or 24×24 logical pixel matrix
- **Platforms:** Web (SVG/Remotion), Terminal (ANSI/ASCII), macOS App Icon, Favicon

## Visual Geometry
- Built entirely from `<rect>` elements (no curves, no paths)
- Grid-aligned block structures
- Pixel-perfect rendering with `image-rendering: pixelated`
- Leg-root clip mask solution: SVG `<clipPath>` matching lower torso boundary

## Animation System
- **Framework:** Remotion (declarative, frame-driven)
- **Physics:** Spring interpolation `spring({ stiffness: 140, damping: 11, mass: 1.2 })`
- **Frame rate:** 60 FPS
- **States:**
  - Idle: Gentle squat-and-stand breathing cycle (2000ms period)
  - Thinking: Alternating pedipalp twitching, panning eye catchlights
  - Working: Forward-tilted body, rapid leg movements
  - Celebrating: Parabolic leap + squash landing + pixel confetti
  - Alert: Red palette shift, micro-shaking on X axis
  - Failed: Flat body compression, dizzy crossed-eye pixels
  - Sleeping: Folded limbs, closed eyes, sleep bubbles

## Terminal Rendering
- Half-block character `▄` (U+2584) for 2:1 pixel ratio
- 24-bit ANSI color escapes (foreground + background)
- Color state tracking to minimize escape sequence changes
- Adaptive width: checks TTY width, switches to compact mode below 50 columns
- Safety: stty size polling with 5s TTL cache

## Brand Assets
- macOS app icon: squircle (22.37% corner radius, 60% Figma smoothing)
- 10-15% safe margin for the mascot
- 10px Gaussian blur drop shadow
- Double-stroke masking for crisp SVG borders
- Standard favicon suite:
  - favicon.ico (16×16 + 32×32)
  - favicon-32x32.png
  - apple-touch-icon.png (180×180, opaque)
  - favicon.svg (with dark-mode media query CSS)

## Design Directory Structure
```
ypost/
└── design/
    ├── public/
    │   ├── ideas/
    │   └── moodboard/
    ├── logo/
    │   ├── macos/
    │   │   ├── appicon.png
    │   │   └── appicon.svg
    │   └── web/
    │       ├── favicon.ico
    │       ├── favicon-16x16.png
    │       ├── favicon-32x32.png
    │       ├── favicon.svg
    │       └── apple-touch-icon.png
    ├── mascot/
    │   ├── reference/
    │   │   ├── front.svg
    │   │   ├── top.svg
    │   │   ├── right.svg
    │   │   ├── typing.svg
    │   │   └── celebrating.svg
    │   └── grid_sheets/
    │       ├── index.json
    │       └── sheet.png
    └── animations/
        ├── remotion/
        │   ├── components/
        │   │   ├── BreathingSpider.tsx
        │   │   ├── LeapingSpider.tsx
        │   │   └── WorkingSpider.tsx
        │   └── compositions.ts
        └── terminal/
            ├── render.ts
            └── anims.sh
```

## State to Visual Mapping
| System Event | Mascot State | Visual Behavior | CLI Text |
|---|---|---|---|
| System Idle | Idle | Gentle squat-stand breathing (2000ms) | [OO] |
| Agent Executing | Thinking | Pedipalp twitching, eye catchlight pan | [**] |
| Publishing Post | Working | Forward tilt, running legs | [^^] |
| Task Successful | Celebrating | Leap + squash + confetti | [ \─/ ] |
| API Limit | Alert | Red palette, micro-shake X | [!!] |
| System Exception | Failed | Flat body, crossed eyes | [XX] |
| Inactivity | Sleeping | Folded limbs, sleep bubbles | [ - - ] zZ |

## Color Palette
- Core: #FF6F20 (orange)
- Dark variant: #C44E11
- Failed state: #D32F2F (red)
- Eyes: #000000, #FFFFFF
- SVG dark mode: #FF884D

## Key Technical Details
- Remotion `spring()` for natural squash-and-stretch
- Parabolic jump: squash (0-15%), flight (15-80%), splat/settle (80-100%)
- Pedipalp twitch: alternates every 4 frames in think state
- Torso clip mask prevents leg root overlap
- ANSI compiler maps 2 vertical pixels to 1 character cell using ▄
