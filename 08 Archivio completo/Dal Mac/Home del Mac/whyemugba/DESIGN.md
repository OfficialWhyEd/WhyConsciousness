# WhyEmuGba Design System

Basato su Linear design system — surface ladder + lavender accent + hairline borders.

## Colors

### Surface
| Token | Hex | Use |
|-------|-----|-----|
| `--canvas` | #010102 | Page BG (near-black + blue tint) |
| `--surface-1` | #0f1011 | Default cards, sidebar, panels |
| `--surface-2` | #141516 | Hovered cards, headers, modals |
| `--surface-3` | #18191a | Sub-nav (future use) |
| `--surface-4` | #191a1b | Deepest lifted surface (future use) |
| `--hairline` | #23252a | 1px borders, dividers |
| `--hairline-strong` | #34343a | Focus rings, stronger borders |

### Accent
| Token | Hex | Use |
|-------|-----|-----|
| `--accent` | #5e6ad2 | Primary CTA, brand mark, link emphasis |
| `--accent-hover` | #828fff | Hovered primary CTA |
| `--accent-focus` | #5e69d1 | Focus ring tint |

### Text
| Token | Hex | Use |
|-------|-----|-----|
| `--ink` | #f7f8f8 | Primary text |
| `--ink-muted` | #d0d6e0 | Secondary type |
| `--ink-subtle` | #8a8f98 | Tertiary type — labels, meta |
| `--ink-tertiary` | #62666d | Disabled, footnotes |

### Semantic
| Token | Hex | Use |
|-------|-----|-----|
| `--green` | #27a644 | Success, connection alive |
| `--orange` | #e57a2a | Warnings, timers |
| `--red` | #d32f2f | Errors |

## Typography
- **Display:** `NeuePower` → `/fonts/NeuePower-Ultra.ttf` — brand, section headers, modal titles (`--font-display`)
- **Accent:** `DASH` → `/fonts/DASH-Early.ttf` — badges, meta labels, small UI chrome (`--font-accent`, 11–12px)
- **Body:** `-apple-system, BlinkMacSystemFont, "SF Pro", "Helvetica Neue", sans-serif` — chat, inputs, body (`--font`)
- **Mono:** `"SF Mono", "SFMono-Regular", "Menlo", monospace` — log, code
- Base: 14px, line-height 1.5
- Weight: 600 for UI emphasis, 500 for titles, 400 for body
- Letter-spacing: 0.4px uppercase headers, -0.2px/-0.3px display
- Chat input: always `user-select: text` (never blocked by panel drag)

## Spacing (4px base)
- 4 / 8 / 12 / 16 / 24 / 32 / 48
- Card padding: 12px (24px in modals)
- Button padding: 8px 14px
- Section gaps: 6-8px
- Tab bar: 3px internal padding, pill radius

## Border Radius
| Token | Value | Use |
|-------|-------|-----|
| `--radius-xs` | 4px | Small chips, activity entries |
| `--radius-sm` | 6px | Inline tags, canvas corner |
| `--radius-md` | 8px | All buttons, inputs |
| `--radius-lg` | 12px | Cards, modals, panels |
| `--radius-xl` | 16px | Future use |
| `--radius-pill` | 9999px | Tabs, toggles, badges |

## Depth
- No drop shadows — hierarchy via surface ladder + hairline borders
- Float emu + log panel use `will-change` for GPU compositing
- Modal overlay: `backdrop-filter: blur(12px)` + canvas scrim

## Component Spec

### Cards (game-card, session-card, imp-card)
- BG: `--surface-1`, border: 1px `--hairline`, radius: `--radius-lg`
- Hover: `--surface-2` (session) or `+ accent border` (game)
- Active: `scale(0.98)` spring transition

### Buttons (btn-primary)
- BG: `--accent`, padding: 8px 14px, radius: `--radius-md`, weight: 500
- Hover: `--accent-hover`, Active: `scale(0.95)` spring

### Tab Bar
- BG: `--surface-1`, pill radius, 3px padding
- Active tab: `--surface-2` bg

### Inputs
- BG: `--surface-1`, border: 1px `--hairline`, radius: `--radius-md`
- Focus: `--accent` border + `box-shadow 0 0 0 1px`

### Chat Messages
- User: `--accent` bg, no border
- AI: `--surface-1` bg, `--hairline` border, radius: `--radius-lg`

### Avatar/SVG icons
- 16x16 standard, `--ink-tertiary` color, `aria-hidden` on decorative
