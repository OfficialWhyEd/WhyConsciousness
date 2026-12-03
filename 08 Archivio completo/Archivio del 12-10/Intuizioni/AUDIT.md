# Impeccable Audit — WhyPost Components

> Design audit eseguito sui 3 componenti core del Mission Control.

---

## 1. Dashboard

### Strengths
- Clean header with clear hierarchy (WhyPost / Mission Control)
- Proper use of CSS vars for theming
- Good AnimatePresence for modal transitions
- Responsive layout (flex-based with auto overflow)

### Issues Found

| Issue | Severity | Location |
|---|---|---|
| No empty state for queue/statistics | Medium | When queue is empty, Calendar and Statistics render with zero data |
| Inline `border: '1px solid rgba(...)'` instead of var | Low | Lines 136, 142 (pipeline button) |
| Color-only status via StatusBadge | Low | Badge has dot + text, but could be more explicit |
| No loading state on initial data fetch | Medium | Dashboard renders immediately with empty data (useStore defaults) |
| No focus-visible on header buttons | High | All header buttons (refresh, theme, options, pipeline) missing keyboard focus |

### Recommendations
1. Add `:focus-visible` ring to all header interactive elements
2. Add skeleton loading state for initial data fetch
3. Replace inline rgba borders with `var(--border-accent)`

---

## 2. BottomBar

### Strengths
- Clean grid layout (1fr | 1px | 280px | 1px | 196px)
- Excellent micro-interactions (spring hover lift, tap scale)
- Debounced config sync via POST (performance conscious)
- Good use of AnimatePresence for topic add/remove
- Inline forms for topic/blacklist addition (UX pattern)
- Suggested topics with live score indicator
- Proper color coding for rhythm status

### Issues Found

| Issue | Severity | Location |
|---|---|---|
| No responsive behavior | High | 5-column grid breaks below 1100px |
| No focus-visible on any interactive element | High | All buttons/inputs missing keyboard focus |
| Disabled state not visually distinct | Medium | Toggle platform buttons lack disabled visual |
| No loading state | Medium | Config POST has no feedback |
| Heavy state management | Low | 8+ useState hooks in single component |
| Hardcoded SVG icons inline | Low | IgIcon, TkIcon, YtIcon redefined in multiple components |

### Recommendations
1. Add responsive collapse: stack grid sections vertically on narrow viewports
2. Add focus-visible to all buttons, inputs, and toggleables
3. Consolidate SVG platform icons into a shared component
4. Add loading spinner during config POST
5. Show feedback (brief checkmark animation) on successful sync

---

## 3. ChatSidebar

### Strengths
- Full chat interaction model with user ↔ assistant
- Magnetic send button with motion spring tracking
- Auto-scroll to latest message
- Loading indicator (animated dots)
- Empty state with icon and message
- Tab switcher with proper active state
- Focus highlight on textarea (glow animation)
- Keyboard support (Enter to send, Shift+Enter for newline)
- Prompt library with toggle switches

### Issues Found

| Issue | Severity | Location |
|---|---|---|
| No error state for failed send | High | If send fails, message is added optimistically but error is silent |
| No visual feedback on send | Low | Message appears instantly, no sending indicator on the message bubble itself |
| Inline style duplication for icons | Medium | Mic and Image buttons have identical style blocks |
| No focus-visible on tab switcher | High | Tab buttons have no keyboard focus indicator |
| Toolbar icons (Mic, Image) have no state | Low | They appear clickable but have no visual feedback |
| Collapsed state button style mismatch | Low | Uses different radius (8px vs 12px of main panel) |
| No disabled style for send button via CSS var | Low | Uses `rgba(255,255,255,0.06)` inline |

### Recommendations
1. Add error state with retry option when send fails
2. Add sending indicator on message bubble (faint pulse on outgoing)
3. Create shared `PlatformIcon` component for SVGs
4. Add focus-visible to all interactive elements
5. Show Mic/Image disabled state transparency
6. Use `var(--radius-sm)` instead of hardcoded `8`

---

## Summary

| Component | Score | Status |
|---|---|---|
| Dashboard | 7/10 | Good structure, needs loading + focus |
| BottomBar | 8/10 | Strong UX, needs responsive + focus |
| ChatSidebar | 8/10 | Rich interaction, needs error handling |

**System-level issues found across all components:**
1. Missing `:focus-visible` — EVERY component affected
2. Inline rgba borders instead of CSS vars — inconsistent
3. No loading state on initial data — affects user perception
4. SVG icon duplication — 3 separate Instagram SVG definitions found
