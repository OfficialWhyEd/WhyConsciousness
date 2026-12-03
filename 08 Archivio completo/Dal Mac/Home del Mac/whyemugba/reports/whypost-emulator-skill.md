---
name: whypost-emulator
description: Design system skill for WhyEmuGba, a SuperRealTime GBA emulator bridge with AI sub-agents, chat, and voice I/O. Activate when building UI components, pages, or any visual elements for the emulator interface. Provides exact color tokens, typography scale, spacing grid, component patterns, and craft rules.
---

# WhyEmuGba Design System

You are building UI for **WhyEmuGba** — a SuperRealTime bridge between opencode (AI coding agent) and a GBA emulator. Dark, precision-native macOS aesthetic. Think Apple's Terminal + mGBA had a child. No fluff, no RGB, no Discord web client vibes.

## Design Philosophy

- **The UI is a control panel for the AI** — every pixel serves function. The emulator viewport is the hero; chat is the primary input method.
- **Dark mode is non-negotiable** (terminal user at night).
- **Native macOS feel** — SF fonts, subtle blur, squircle radii, minimal chrome.
- **Sub-agents are live tiles, not log lines** — show status at a glance.
- **Layer depth** — dark neutral backgrounds with cool blue tint (`oklch` hue 260). Shadows create physical layering without glow.
- **All transitions** are 150–200ms `cubic-bezier(0.16, 1, 0.3, 1)` — no bounce, no elastic. Transform + opacity only.
- **Single typeface** — SF Pro (`-apple-system` stack) carries all text. Mono for logs and timestamps.
- **Restrained accent** — `--accent: #5e9eff` (electric blue) is the only pop of color. Used exclusively for AI indicators, focus rings, borders-on-hover, and active states.
- **Colors use OKLCH** for perceptual uniformity across the cool-blue hue 260 family. No raw hex for core tokens.

## Color System

### Core Palette (from `:root` CSS custom properties)

Tokens are defined on `:root` as CSS custom properties. OKLCH values per DESIGN.md:

| Role | Token | Hex | OKLCH | Use |
|------|-------|-----|-------|-----|
| Background Primary | `--bg-primary` | `#0d0d0d` | `oklch(0.12 0.005 260)` | Page/app background |
| Background Secondary | `--bg-secondary` | `#161616` | `oklch(0.16 0.008 260)` | Sidebar, panels |
| Background Card | `--bg-card` | `#1e1e1e` | `oklch(0.20 0.01 260)` | Elevated surfaces, cards, headers |
| Background Hover | `--bg-hover` | `#282828` | `oklch(0.24 0.012 260)` | Hover state for cards, buttons, items |
| Text Primary | `--text-primary` | `#e8e8e8` | `oklch(0.92 0.005 260)` | Headings, body, chat text |
| Text Secondary | `--text-secondary` | `#888` | `oklch(0.55 0.015 260)` | Muted body, labels, metadata |
| Text Muted | `--text-muted` | `#555` | `oklch(0.35 0.01 260)` | Quiet labels, timestamps, placeholders |
| Accent | `--accent` | `#5e9eff` | `oklch(0.62 0.18 260)` | CTAs, AI badge, focus rings, hover borders |
| Accent Dim | `--accent-dim` | `#3a6fcf` | `oklch(0.48 0.14 260)` | User chat bubble bg, button active |
| Green | `--green` | `#34c759` | `oklch(0.62 0.18 145)` | Connection alive, success, toggle on |
| Orange | `--orange` | `#ff9f0a` | `oklch(0.65 0.18 70)` | Warnings, timers, manual AI control, rewind |
| Red | `--red` | `#ff453a` | `oklch(0.55 0.2 25)` | Errors, disconnect, badge count |
| Purple | `--purple` | `#bf5af2` | — | Reserved for future agent use |
| Border | `--border` | `#2a2a2a` | `oklch(0.22 0.008 260)` | Subtle separators, dividers, card borders |

### Border Radius

| Token | Value | Use |
|-------|-------|-----|
| `--radius` | `10px` | Cards, inputs, buttons, modals |
| `--radius-sm` | `6px` | Small buttons, agent cards, game canvas, decision buttons |
| `--radius-lg` | `14px` | Chat bubbles, modals, decision overlay |

### Shadows

```css
/* Card / surface */
--shadow: 0 4px 24px rgba(0,0,0,0.4);

/* Floating emulator */
box-shadow: 0 12px 48px rgba(0,0,0,0.6);

/* Modal */
box-shadow: 0 20px 60px rgba(0,0,0,0.5);

/* Decision overlay */
box-shadow: 0 8px 40px rgba(0,0,0,0.6);

/* Log panel (slides in from right) */
box-shadow: -4px 0 30px rgba(0,0,0,0.5);
```

**No outer glows, no colored shadows, no neon.**

### Motion & Easing

```css
--ease: cubic-bezier(0.16, 1, 0.3, 1);  /* Custom ease-out — crisp, no bounce */
```

| Context | Duration |
|---------|----------|
| Hover transitions (bg, border, color) | 150ms |
| Button press scale | 100ms |
| Collapse/expand | 200–300ms |
| Panel slide-in (log, floating emu) | 250ms |
| Fade-in entries | 200ms |
| Modal overlay | 200ms |
| Mesh blob drift (continuous) | 30–40s infinite alternate |

## Typography

### Font Stack

```css
--font: -apple-system, BlinkMacSystemFont, "SF Pro", "Helvetica Neue", sans-serif;
--mono: "SF Mono", "Menlo", monospace;
```

**No Inter. No custom fonts. System fonts only.** SF Pro is the only UI typeface. SF Mono for code/timestamps.

### Type Scale

| Role | Size | Weight | Family | Letter-spacing | Line Height |
|------|------|--------|--------|----------------|-------------|
| Chat brand | 15px | 700 | `--font` | -0.3px | 1.5 |
| Section header | 12px | 600 | `--font` | 0.5px (uppercase) | 1.5 |
| Chat message | 14px | 400 | `--font` | normal | 1.5 |
| Agent name | 12px | 600 | `--font` | normal | 1.5 |
| Agent status | 10px | 400 | `--font` | normal | 1.5 |
| Group label | 9px | 600 | `--font` | 1px (uppercase) | 1.5 |
| Button primary | 13px | 600 | `--font` | 0.2px | 1.5 |
| Icon button | 16px (svg 16-18px) | — | — | — | — |
| Control button | 11px | 400 | `--font` | normal | 1.5 |
| Timestamp | 9–10px | 400 | `--mono` | normal | 1.4 |
| Activity entry | 11px | 400 | `--mono` | normal | 1.4 |
| Modal heading | 16px | 600 | `--font` | normal | 1.5 |
| Input text | 14px | 400 | `--font` | normal | 1.5 |
| Empty state title | 15px | 600 | `--font` | normal | 1.5 |
| Empty state text | 12px | 400 | `--font` | normal | 1.5 |
| Toast | 13px | 400 | `--font` | normal | 1.5 |
| Decision title | 14px | 600 | `--font` | normal | 1.5 |
| Decision timer | 11px | 400 | `--font` | normal | 1.5 |
| Session card name | 14px | 600 | `--font` | normal | 1.5 |
| Game card title | 14px | 600 | `--font` | normal | 1.5 |
| Game card meta | 11px | 400 | `--font` | normal | 1.5 |

## Spacing

### Base Unit

**4px** — all padding, margin, gap, and layout dimensions snap to multiples of 4.

### Common Spacing Values

| Usage | Value |
|-------|-------|
| Section header padding | `10px 14px` |
| Section content padding | `8px` |
| Chat padding | `12px 16px` (messages), `10px 14px` (input area) |
| Agent card padding | `6px 8px` |
| Modal padding | `24px` |
| Chat bubble padding | `10px 14px` |
| Icon button padding | `5px` |
| Control button gap | `2px` (dpad), `4px` (rows), `8px` (AB) |
| Header actions gap | `4px` |
| Chat header gap | `12px` (left), `4px` (right) |
| Game controls margin-top | `10px` |
| Decision overlay padding | `16px 20px` |
| Log panel padding | `6px` (content), `8px 14px` (header) |
| Tab bar padding | `3px` (inner) |
| Card padding | `10px 12px` |
| Settings row padding | `8px 0` |

### Layout Dimensions

| Element | Size |
|---------|------|
| Sidebar default width | `380px` (resizable 200px to ~80vw) |
| Splitter track | `10px` (the grid column gap) |
| Chat bubble max-width | `78%` |
| Game canvas aspect-ratio | `3 / 2` (480×320 native) |
| Log panel width | `380px`, max `90vw` |
| Floating emulator min | 300×240px |
| Decision overlay max-width | `400px` |
| Modal max-width | `500px`, 90% width, max-height `80vh` |

## Component Patterns

### 1. Icon Button (`btn-icon`)

```html
<button class="btn-icon" title="Tooltip">
  <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5" width="18" height="18">
    <path d="M10 3v14M3 10h14"/>
  </svg>
</button>
```

```css
.btn-icon {
  background: none;
  border: none;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 5px;
  border-radius: var(--radius-sm);
  transition: all 0.15s var(--ease);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  -webkit-tap-highlight-color: transparent;
}
.btn-icon:hover { background: var(--bg-hover); color: var(--text-primary); }
.btn-icon:active { transform: scale(0.93); }
```

SVG convention: `viewBox="0 0 20 20"`, `fill="none"`, `stroke="currentColor"`, `stroke-width="1.5"`, dimensions 14–18px. No icon libraries — inline SVGs only.

### 2. Primary Button (`btn-primary`)

```html
<button class="btn-primary">Invia</button>
```

```css
.btn-primary {
  background: var(--accent);
  color: #fff;
  border: none;
  padding: 7px 18px;
  border-radius: var(--radius);
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s var(--ease);
  letter-spacing: 0.2px;
}
.btn-primary:hover { background: var(--accent-dim); }
.btn-primary:active { transform: scale(0.97); }
```

### 3. Control Button (`ctrl-btn`) — DPAD/AB/System

```html
<button class="ctrl-btn" data-btn="UP" title="Su (W)">▲</button>
<button class="ctrl-btn ctrl-ab" data-btn="A" title="A (J)">🅰 A</button>
<button class="ctrl-btn ctrl-sm" data-btn="SELECT" title="Select">◆ Sel</button>
<button class="ctrl-btn ctrl-trigger" data-btn="L" title="L (Q)">L</button>
<button class="ctrl-btn ctrl-blank" disabled></button>
```

```css
.ctrl-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid var(--border);
  background: var(--bg-card);
  color: var(--text-secondary);
  font-size: 11px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.1s var(--ease);
  -webkit-tap-highlight-color: transparent;
}
.ctrl-btn:hover { background: var(--bg-hover); color: var(--text-primary); border-color: var(--accent); }
.ctrl-btn:active { transform: scale(0.92); background: var(--accent-dim); color: #fff; border-color: var(--accent-dim); }

/* Variants */
.ctrl-blank { visibility: hidden; border-color: transparent; background: transparent; cursor: default; }
.ctrl-ab { width: 44px; height: 44px; font-size: 11px; font-weight: 600; }
.ctrl-sm { width: 48px; border-radius: 6px; font-size: 9px; }
.ctrl-trigger { width: 40px; border-radius: 6px; font-size: 10px; }

/* D-Pad layout */
.ctrl-dpad { display: flex; flex-direction: column; align-items: center; gap: 2px; }
.ctrl-row { display: flex; gap: 4px; align-items: center; }
.ctrl-ab-row { display: flex; gap: 8px; align-items: center; margin-top: 12px; }

/* Divider between control groups */
.ctrl-divider { width: 1px; align-self: stretch; background: var(--border); margin: 0 4px; }

/* Group label */
.ctrl-group-label { font-size: 9px; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; font-weight: 600; margin-bottom: 2px; }
```

### 4. Rewind Button

```html
<button class="ctrl-rewind" id="btn-rewind" title="Rewind (Shift+R)">
  <svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.5" width="12" height="12"><path d="M9 2.5L4 7l5 4.5"/></svg>
  Rewind
</button>
```

```css
.ctrl-rewind {
  background: none;
  border: 1px solid var(--border);
  color: var(--text-secondary);
  padding: 3px 10px;
  border-radius: 6px;
  font-size: 10px;
  cursor: pointer;
  transition: all 0.15s var(--ease);
  display: inline-flex;
  align-items: center;
  gap: 4px;
}
.ctrl-rewind:hover { background: var(--bg-hover); color: var(--orange); border-color: var(--orange); }
```

### 5. AI Toggle

```html
<button class="ai-toggle" id="btn-ai-toggle">
  <span class="ai-toggle-dot"></span>
  <span class="ai-toggle-label">AI</span>
</button>
<!-- Off state: -->
<button class="ai-toggle off">
  <span class="ai-toggle-dot"></span>
  <span class="ai-toggle-label">MAN</span>
</button>
```

```css
.ai-toggle {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 14px;
  border: 1px solid var(--accent);
  border-radius: 20px;
  background: rgba(94, 158, 255, 0.1);
  color: var(--accent);
  cursor: pointer;
  transition: all 0.15s var(--ease);
  font-size: 12px;
  font-weight: 600;
}
.ai-toggle.off { border-color: var(--orange); background: rgba(255, 159, 10, 0.1); color: var(--orange); }
.ai-toggle:hover { background: rgba(94, 158, 255, 0.2); }
.ai-toggle.off:hover { background: rgba(255, 159, 10, 0.2); }
.ai-toggle:active { transform: scale(0.95); }
.ai-toggle-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--accent); transition: all 0.2s var(--ease); }
.ai-toggle.off .ai-toggle-dot { background: var(--orange); }
.ai-toggle-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.5px; }
```

### 6. AI Badge

```html
<span class="ai-badge" id="ai-badge">
  <svg class="badge-icon" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.5" width="12" height="12">
    <circle cx="7" cy="5" r="2.5"/><path d="M2 11.5a5 5 0 0 1 10 0"/>
  </svg>
  <span>AI</span>
</span>
<!-- Manual state: -->
<span class="ai-badge manual">MAN</span>
```

```css
.ai-badge {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  font-size: 10px;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 4px;
  background: var(--accent);
  color: #fff;
  letter-spacing: 0.3px;
  transition: all 0.2s var(--ease);
}
.ai-badge.manual { background: var(--orange); }
```

### 7. Agent Card

```html
<div class="agent-card" data-agent="vision">
  <span class="agent-icon">👁</span>
  <div class="agent-info">
    <div class="agent-name">Vision</div>
    <div class="agent-status">inattivo</div>
  </div>
  <div class="agent-output"></div>
</div>
<!-- Active state: -->
<div class="agent-card active" data-agent="vision">
  <span class="agent-icon">👁</span>
  <div class="agent-info">
    <div class="agent-name">Vision</div>
    <div class="agent-status">attivo</div>
  </div>
  <div class="agent-output">Rilevato nemico wild</div>
</div>
```

```css
.agent-card {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 8px;
  border-radius: var(--radius-sm);
  background: var(--bg-primary);
  transition: all 0.2s;
}
.agent-card.active { background: rgba(94, 158, 255, 0.08); border: 1px solid rgba(94, 158, 255, 0.2); }
.agent-card.idle { opacity: 0.5; }
.agent-icon { font-size: 16px; width: 24px; text-align: center; }
.agent-info { flex: 1; min-width: 0; }
.agent-name { font-size: 12px; font-weight: 600; color: var(--text-primary); }
.agent-status { font-size: 10px; color: var(--text-muted); }
.agent-output {
  font-size: 11px;
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 160px;
  text-align: right;
}
.agent-card.active .agent-status { color: var(--accent); }

/* Agent section container */
.agents-section { border-bottom: 1px solid var(--border); }
#agents-content { padding: 8px; display: flex; flex-direction: column; gap: 4px; }
```

### 8. Section Header

```html
<div class="section-header" onclick="toggleCollapse('agents-content')">
  <svg class="section-svg" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5">...</svg>
  <span>Sub-Agenti</span>
  <span class="collapse-arrow">▼</span>
</div>
```

```css
.section-header {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 14px;
  font-size: 12px;
  font-weight: 600;
  color: var(--text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  cursor: pointer;
  user-select: none;
  border-bottom: 1px solid var(--border);
  background: var(--bg-card);
  position: sticky;
  top: 0;
  z-index: 1;
}
.section-header .header-actions { margin-left: auto; display: flex; gap: 4px; }
.section-svg { width: 16px; height: 16px; color: var(--text-muted); flex-shrink: 0; }
.collapse-arrow { margin-left: auto; font-size: 10px; transition: transform 0.2s var(--ease); }
.collapse-arrow.collapsed { transform: rotate(-90deg); }
.section-content { overflow: hidden; transition: max-height 0.3s var(--ease); }
.section-content.collapsed { max-height: 0 !important; padding: 0 !important; }
```

### 9. Chat Bubble

```html
<div class="chat-msg user">
  Attacca il nemico con Fulmine!
  <div class="msg-time">14:32:05</div>
</div>
<div class="chat-msg ai">
  Ho attaccato il Pokémon selvatico con Fulmine. Ha perso 40 PS.
  <div class="msg-time">14:32:06</div>
</div>
<div class="chat-msg system">
  🎮 Controller collegato
</div>
```

```css
.chat-msg {
  max-width: 78%;
  padding: 10px 14px;
  border-radius: var(--radius-lg);
  font-size: 14px;
  line-height: 1.5;
  animation: fadeIn 0.2s var(--ease);
  word-wrap: break-word;
  white-space: pre-wrap;
}
.chat-msg.user {
  align-self: flex-end;
  background: var(--accent-dim);
  color: #fff;
  border-bottom-right-radius: 4px;
}
.chat-msg.ai {
  align-self: flex-start;
  background: var(--bg-card);
  color: var(--text-primary);
  border-bottom-left-radius: 4px;
}
.chat-msg.system {
  align-self: center;
  background: transparent;
  color: var(--text-muted);
  font-size: 11px;
  padding: 2px 8px;
  max-width: 100%;
  text-align: center;
}
.chat-msg .msg-time { font-size: 10px; color: var(--text-muted); margin-top: 4px; }
.chat-msg.user .msg-time { text-align: right; }
```

### 10. Chat Input Area

```html
<div class="chat-input-area">
  <div id="voice-indicator" class="voice-indicator hidden">Ascolto...</div>
  <textarea id="chat-input" rows="2" placeholder="Scrivi un messaggio o usa 🎤 per parlare..." enterkeyhint="send"></textarea>
  <div class="chat-input-actions">
    <button class="btn-icon" id="btn-mic">...</button>
    <button class="btn-icon" id="btn-copy">...</button>
    <button class="btn-primary" id="btn-send">Invia</button>
  </div>
</div>
```

```css
.chat-input-area {
  border-top: 1px solid var(--border);
  padding: 10px 14px;
  background: var(--bg-secondary);
  position: relative;
}
.chat-input-area textarea {
  width: 100%;
  background: var(--bg-primary);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  color: var(--text-primary);
  font-family: var(--font);
  font-size: 14px;
  padding: 9px 12px;
  resize: none;
  outline: none;
  transition: border-color 0.2s var(--ease), box-shadow 0.2s var(--ease);
}
.chat-input-area textarea:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 1px var(--accent);
}
.chat-input-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 8px;
}
```

### 11. Manual Indicator

```html
<div id="manual-indicator" class="manual-indicator hidden">
  <svg viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="1.5" width="12" height="12">
    <rect x="1.5" y="4" width="11" height="6" rx="1"/>
    <circle cx="4" cy="7" r="0.8" fill="currentColor"/>
    <circle cx="7" cy="7" r="0.8" fill="currentColor"/>
    <circle cx="10" cy="7" r="0.8" fill="currentColor"/>
  </svg>
  Manuale
</div>
```

```css
.manual-indicator {
  font-size: 10px;
  color: var(--orange);
  text-align: center;
  margin-top: 2px;
  animation: pulse 1.5s var(--ease) infinite;
}
```

### 12. Decision Overlay

```html
<div class="decision-overlay" data-id="abc123">
  <div class="decision-title">❓ Quale mossa usare?</div>
  <div class="decision-options">
    <button class="decision-btn">Fulmine</button>
    <button class="decision-btn">Foglielama</button>
    <button class="decision-btn">Ruggito</button>
  </div>
  <div class="decision-custom">
    <input placeholder="✍️ Scrivi la tua scelta...">
    <button class="btn-primary">OK</button>
  </div>
  <div class="decision-timer">⏳ Scelta automatica tra 30s</div>
</div>
```

```css
.decision-overlay {
  position: absolute;
  bottom: 80px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bg-card);
  border: 1px solid var(--accent);
  border-radius: var(--radius-lg);
  padding: 16px 20px;
  max-width: 400px;
  width: 90%;
  box-shadow: 0 8px 40px rgba(0,0,0,0.6);
  z-index: 10;
  animation: slideUp 0.3s;
}
.decision-title { font-size: 14px; font-weight: 600; margin-bottom: 10px; }
.decision-options { display: flex; flex-direction: column; gap: 6px; }
.decision-btn {
  padding: 8px 14px;
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  background: var(--bg-primary);
  color: var(--text-primary);
  font-size: 13px;
  cursor: pointer;
  text-align: left;
  transition: all 0.15s var(--ease);
}
.decision-btn:hover { border-color: var(--accent); background: var(--bg-hover); }
.decision-custom { display: flex; gap: 6px; margin-top: 6px; }
.decision-custom input {
  flex: 1;
  background: var(--bg-primary);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  color: var(--text-primary);
  padding: 6px 10px;
  font-size: 13px;
  outline: none;
}
.decision-custom input:focus { border-color: var(--accent); }
.decision-timer { font-size: 11px; color: var(--orange); text-align: center; margin-top: 8px; }
```

### 13. Modal

```html
<div class="modal-overlay" onclick="closeModal(event)">
  <div class="modal" id="modal-content">
    <button class="btn-icon modal-close" onclick="closeModal()">✕</button>
    <h2>⚙️ Impostazioni</h2>
    ...
  </div>
</div>
```

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(4px);
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 24px;
  max-width: 500px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 20px 60px rgba(0,0,0,0.5);
}
.modal h2 { font-size: 16px; margin-bottom: 16px; }
.modal-close { float: right; }
```

### 14. Tab Bar (inside modals)

```html
<div class="tab-bar">
  <button class="tab-btn active" data-tab="games">📚 Giochi</button>
  <button class="tab-btn" data-tab="sessions">📁 Sessioni</button>
</div>
```

```css
.tab-bar {
  display: flex;
  gap: 4px;
  margin-bottom: 16px;
  background: var(--bg-primary);
  border-radius: var(--radius-sm);
  padding: 3px;
}
.tab-btn {
  flex: 1;
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  background: transparent;
  color: var(--text-secondary);
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s var(--ease);
}
.tab-btn:hover { color: var(--text-primary); background: var(--bg-hover); }
.tab-btn.active { background: var(--bg-card); color: var(--text-primary); }
```

### 15. Modal Tabbed Interface (enhanced)

```html
<div class="modal-tabs">
  <button class="modal-tab active">Generale</button>
  <button class="modal-tab">Audio</button>
  <button class="modal-tab">Controlli</button>
</div>
<div class="tab-panel active">...</div>
<div class="tab-panel">...</div>
```

```css
.modal-tabs {
  display: flex;
  flex-direction: row;
  gap: 0;
  border-bottom: 1px solid var(--border);
  margin: -24px -24px 20px -24px;
  padding: 0 20px;
  background: var(--bg-card);
  border-radius: var(--radius-lg) var(--radius-lg) 0 0;
  overflow-x: auto;
}
.modal-tab {
  padding: 12px 20px;
  font-size: 13px;
  font-weight: 500;
  color: var(--text-secondary);
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  cursor: pointer;
  transition: color 0.2s var(--ease), border-color 0.2s var(--ease);
  font-family: var(--font);
  white-space: nowrap;
  flex-shrink: 0;
}
.modal-tab:hover { color: var(--text-primary); }
.modal-tab.active { color: var(--accent); border-bottom-color: var(--accent); }
.tab-panel { display: none; animation: fadeIn 0.2s var(--ease); }
.tab-panel.active { display: block; }
```

### 16. Game Card

```html
<div class="game-card" onclick="loadSessionsForGame('Pokémon Smeraldo')">
  <div class="game-card-icon">🎮</div>
  <div class="game-card-info">
    <div class="game-card-title">Pokémon Smeraldo</div>
    <div class="game-card-lastplayed">3 giorni fa</div>
    <div class="game-card-footer">
      <span class="game-card-sessions">12 sessioni</span>
    </div>
  </div>
</div>
```

```css
.game-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  border-radius: var(--radius-sm);
  background: var(--bg-card);
  margin-bottom: 6px;
  cursor: pointer;
  transition: border-color 0.2s var(--ease), background 0.2s var(--ease);
  border: 1px solid transparent;
}
.game-card:hover { border-color: var(--accent); background: var(--bg-hover); }
.game-card-icon { font-size: 28px; width: 40px; text-align: center; flex-shrink: 0; }
.game-card-info { flex: 1; min-width: 0; }
.game-card-title { font-size: 14px; font-weight: 600; color: var(--text-primary); margin-bottom: 2px; }
.game-card-lastplayed { font-size: 10px; color: var(--text-muted); font-family: var(--mono); }
.game-card-footer { display: flex; align-items: center; gap: 8px; margin-top: 4px; }
.game-card-sessions {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 1px 7px;
  border-radius: 8px;
  background: var(--bg-primary);
  font-size: 10px;
  font-weight: 600;
  color: var(--accent);
}
```

### 17. Session Card

```html
<div class="session-card" onclick="viewSession('...')">
  <div class="session-card-name">Pokémon Smeraldo - 14 mag</div>
  <div class="session-card-game">Pokémon Smeraldo</div>
  <div class="session-card-date">2026-05-24 14:32</div>
  <div class="session-card-footer">
    <span class="session-card-entries">142 entry</span>
  </div>
</div>
```

```css
.session-card {
  position: relative;
  padding: 12px 14px;
  border-left: 3px solid transparent;
  border-radius: var(--radius-sm);
  background: var(--bg-card);
  margin-bottom: 4px;
  cursor: pointer;
  font-size: 13px;
  transition: border-color 0.2s var(--ease), background 0.2s var(--ease);
}
.session-card:hover { border-left-color: var(--accent); background: var(--bg-hover); }
.session-card-name { font-size: 14px; font-weight: 600; color: var(--text-primary); margin-bottom: 2px; }
.session-card-game { font-size: 11px; color: var(--text-secondary); margin-bottom: 2px; }
.session-card-date { font-size: 10px; color: var(--text-muted); font-family: var(--mono); }
.session-card-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 6px; }
.session-card-entries {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 2px 8px;
  border-radius: 10px;
  background: var(--bg-primary);
  font-size: 10px;
  font-weight: 600;
  color: var(--text-secondary);
}
```

### 18. Improvement Card

```html
<div class="imp-card imp-high">
  <div class="imp-title">Aggiungi autosalvataggio ogni 30s</div>
  <div class="imp-desc">La sessione attuale non ha un autosalvataggio periodico</div>
  <div style="font-size: 11px; color: var(--text-muted); margin: 4px 0;">5 occorrenze</div>
  <div class="imp-actions">
    <button class="btn-primary">✅ Approva</button>
    <button class="btn-icon">❌ Rifiuta</button>
    <button class="btn-icon">⚡ Approva e avvia</button>
  </div>
</div>
```

```css
.imp-card {
  padding: 10px 12px;
  border-radius: var(--radius-sm);
  background: var(--bg-card);
  margin-bottom: 6px;
  border: 1px solid var(--border);
  border-top: 2px solid var(--orange);
}
.imp-card .imp-title { font-size: 13px; font-weight: 600; }
.imp-card .imp-desc { font-size: 12px; color: var(--text-secondary); margin: 4px 0; }
.imp-card .imp-actions { display: flex; gap: 6px; margin-top: 8px; }
.imp-card.imp-high { border-top-color: var(--red); }
.imp-card.imp-low { border-top-color: var(--green); }
```

### 19. Toggle Switch

```html
<div class="toggle on" onclick="toggleTTSSetting(this)"></div>
<div class="toggle"></div>  <!-- Off state -->
```

```css
.toggle {
  position: relative;
  width: 40px;
  height: 22px;
  background: var(--border);
  border-radius: 11px;
  cursor: pointer;
  transition: background 0.2s;
}
.toggle.on { background: var(--green); }
.toggle::after {
  content: '';
  position: absolute;
  top: 2px;
  left: 2px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #fff;
  transition: transform 0.2s var(--ease);
}
.toggle.on::after { transform: translateX(18px); }
```

### 20. Log Panel Entry

```html
<div class="activity-entry">
  <span class="act-time">14:32:05</span>
  <span class="act-text">Caricata ROM Pokémon Smeraldo</span>
</div>
```

```css
.activity-entry {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 3px 8px;
  border-radius: 4px;
  font-size: 11px;
  color: var(--text-secondary);
  font-family: var(--mono);
  animation: fadeIn 0.2s;
}
.activity-entry .act-time { color: var(--text-muted); font-size: 9px; min-width: 40px; flex-shrink: 0; }
.activity-entry .act-text { flex: 1; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
```

### 21. Thought Entry

```html
<div class="thought-entry">
  <span class="thought-time">14:32:05</span>
  Il giocatore è in una palestra di tipo Elettro. Dovrei consigliare Pokémon di tipo Terra.
  <div class="thought-detail">Livello fiducia: 0.85</div>
</div>
```

```css
.thought-entry {
  padding: 5px 8px;
  border-radius: 4px;
  background: var(--bg-primary);
  border: 1px solid rgba(94, 158, 255, 0.12);
  font-size: 11px;
  color: var(--text-secondary);
  line-height: 1.4;
  animation: fadeIn 0.2s;
}
.thought-entry .thought-time { font-size: 9px; color: var(--text-muted); font-family: var(--mono); }
.thought-entry .thought-detail { color: var(--text-muted); font-size: 10px; margin-top: 2px; }
```

### 22. Settings Row

```html
<div class="settings-row">
  <label>🔊 TTS AI</label>
  <div class="toggle on"></div>
</div>
```

```css
.settings-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 0;
  border-bottom: 1px solid var(--border);
}
.settings-row label { font-size: 13px; }
```

### 23. Session Detail Entry (with colored dot)

```html
<div class="session-detail-entry">
  <span class="entry-dot action"></span>
  <span class="entry-time">14:32</span>
  <span class="entry-text">Premuto tasto A per selezionare</span>
</div>
```

```css
.session-detail-entry {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 11px;
  font-family: var(--mono);
  color: var(--text-secondary);
  line-height: 1.4;
}
.session-detail-entry:hover { background: var(--bg-card); }
.entry-dot { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; }
.entry-dot.action { background: var(--accent); }
.entry-dot.state { background: var(--green); }
.entry-dot.error { background: var(--red); }
.entry-dot.info { background: var(--text-muted); }
.entry-time { font-size: 9px; color: var(--text-muted); flex-shrink: 0; min-width: 44px; }
.entry-text { flex: 1; word-break: break-word; }
```

### 24. Game Canvas

```html
<div id="game-container">
  <canvas id="game-canvas" width="480" height="320"></canvas>
  <div id="game-loading" class="hidden">
    <div class="loading-skeleton"></div>
    <span class="loading-skeleton-label">Caricamento emulatore</span>
  </div>
</div>
```

```css
#game-container {
  position: relative;
  background: #111;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 8px;
  min-width: 0;
}
#game-canvas {
  width: 100%;
  max-width: 100%;
  aspect-ratio: 3/2;
  background: #0a0a0a;
  border-radius: var(--radius-sm);
  image-rendering: pixelated;
  box-shadow: inset 0 0 30px rgba(0,0,0,0.5);
}
```

### 25. Loading Skeleton

```css
.loading-skeleton {
  width: 60%;
  height: 60%;
  border-radius: var(--radius-sm);
  background: linear-gradient(135deg, var(--bg-card) 30%, var(--bg-hover) 50%, var(--bg-card) 70%);
  background-size: 200% 200%;
  animation: shimmer 1.5s var(--ease) infinite;
}
.loading-skeleton-label {
  font-size: 11px;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  color: var(--text-muted);
}
@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
```

### 26. Floating Emulator

```css
.float-emu {
  position: fixed;
  top: 60px;
  left: 60px;
  width: 520px;
  height: 420px;
  min-width: 300px;
  min-height: 240px;
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: 0 12px 48px rgba(0,0,0,0.6);
  z-index: 60;
  display: flex;
  flex-direction: column;
  resize: both;
  overflow: hidden;
  animation: fadeIn 0.2s var(--ease);
}
.float-emu-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 6px 10px;
  background: var(--bg-card);
  border-bottom: 1px solid var(--border);
  cursor: grab;
  font-size: 12px;
  font-weight: 600;
  user-select: none;
  flex-shrink: 0;
}
.float-emu-header:active { cursor: grabbing; }
.float-emu-title { font-size: 11px; letter-spacing: 0.3px; color: var(--text-secondary); }
.float-emu-actions { display: flex; align-items: center; gap: 4px; }
.float-emu-body { flex: 1; position: relative; overflow: hidden; background: #111; min-height: 0; }
.float-emu-body canvas { width: 100%; height: 100%; image-rendering: pixelated; display: block; }
.float-resize-handle {
  position: absolute; bottom: 0; right: 0;
  width: 16px; height: 16px;
  cursor: nwse-resize;
  background: linear-gradient(135deg, transparent 50%, var(--text-muted) 50%);
  opacity: 0.3; transition: opacity 0.15s var(--ease);
}
.float-resize-handle:hover { opacity: 0.8; }
.float-emu-controls {
  display: flex; align-items: center; justify-content: center;
  gap: 6px; padding: 6px;
  border-top: 1px solid var(--border);
  background: var(--bg-card); flex-shrink: 0;
}
/* Smaller ctrl buttons inside floating emulator */
.float-emu-controls .ctrl-btn { width: 30px; height: 30px; font-size: 10px; }
.float-emu-controls .ctrl-ab { width: 34px; height: 34px; }

/* When floating, dim docked controls */
body:has(#float-emu[style*="display: flex"]) #game-controls { opacity: 0.3; pointer-events: none; }
body:has(#float-emu[style*="display: flex"]) #btn-popout svg { stroke: var(--accent); }
```

### 27. Empty State

```html
<div class="empty-state">
  <div class="empty-state-icon">📂</div>
  <div class="empty-state-title">Nessun gioco trovato</div>
  <div class="empty-state-text">Carica un ROM GBA per iniziare a giocare.</div>
</div>
```

```css
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
  gap: 12px;
}
.empty-state-icon { font-size: 36px; opacity: 0.3; }
.empty-state-title { font-size: 15px; font-weight: 600; color: var(--text-secondary); }
.empty-state-text { font-size: 12px; color: var(--text-muted); max-width: 280px; line-height: 1.5; }
```

### 28. Badge / Badge-sm

```css
.badge-sm {
  position: absolute;
  top: -2px;
  right: -4px;
  background: var(--red);
  color: #fff;
  font-size: 9px;
  font-weight: 700;
  padding: 1px 5px;
  border-radius: 8px;
  min-width: 16px;
  text-align: center;
}

.badge {
  background: var(--accent);
  color: #fff;
  font-size: 10px;
  font-weight: 700;
  padding: 1px 7px;
  border-radius: 8px;
  margin-left: auto;
}
```

### 29. Toast Notification (JS-created)

```css
/* Created via JS with inline styles — not a static component:
   position: fixed, bottom: 100px, left: 50%, transform: translateX(-50%)
   background: var(--bg-card), border: 1px solid var(--accent)
   color: var(--text-primary), padding: 10px 20px
   borderRadius: var(--radius), fontSize: 13px
   zIndex: 200, boxShadow: 0 8px 30px rgba(0,0,0,0.5)
   animation: slideUp 0.3s, fades out after 2500ms
*/
```

### 30. Voice Indicator

```css
.voice-indicator {
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: var(--bg-card);
  color: var(--red);
  padding: 4px 16px;
  border-radius: var(--radius) var(--radius) 0 0;
  font-size: 12px;
  animation: pulse 1.5s ease infinite;
}
```

### 31. Log Panel (floating, slides in from right)

```css
.log-panel {
  position: fixed;
  top: 0; right: 0; bottom: 0;
  width: 380px;
  max-width: 90vw;
  background: var(--bg-secondary);
  border-left: 1px solid var(--border);
  z-index: 50;
  display: grid;
  grid-template-rows: auto 1fr auto 1fr;
  box-shadow: -4px 0 30px rgba(0,0,0,0.5);
  animation: slideInRight 0.25s var(--ease);
}
@keyframes slideInRight {
  from { transform: translateX(100%); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}
.log-panel-header {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 14px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--text-muted);
  border-bottom: 1px solid var(--border);
  background: var(--bg-card);
  position: sticky; top: 0; z-index: 1;
}
.log-panel-actions { margin-left: auto; display: flex; align-items: center; gap: 6px; }
.log-panel-divider { height: 1px; background: var(--border); margin: 0; }
.log-panel-content {
  overflow-y: auto;
  padding: 6px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.thoughts-panel-content { border-top: none; }
```

## Layout Rules

### Panoramic Mode (Three-Column Grid)

```css
.panoramic-mode {
  display: grid;
  grid-template-columns: var(--sidebar-w, 380px) 10px 1fr;
  height: 100vh;
  width: 100vw;
}
```

Three columns: **sidebar** (default 380px, CSS variable `--sidebar-w`, resizable via JS 200–~80vw) | **splitter** (10px) | **chat panel** (1fr).

### Sidebar

```css
#sidebar-left {
  background: var(--bg-secondary);
  border-right: 1px solid var(--border);
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 0;
  scrollbar-width: thin;
  scrollbar-color: var(--border) transparent;
  user-select: none;
  min-width: 0;
}
```

Flex column layout. Contains two sections stacked vertically: game section (canvas + controls) and agents section.

### Panel Splitter

```css
#panel-splitter {
  cursor: col-resize;
  background: transparent;
  position: relative;
  z-index: 10;
  transition: background 0.15s var(--ease);
  display: flex;
  align-items: center;
  justify-content: center;
}
#panel-splitter::before {
  content: '';
  width: 2px;
  height: 32px;
  border-radius: 2px;
  background: var(--border);
  transition: background 0.15s var(--ease);
  pointer-events: none;
}
#panel-splitter:hover::before,
#panel-splitter.active::before {
  background: var(--accent);
}
#panel-splitter::after {
  content: '';
  position: absolute;
  inset: 0 -6px;  /* Extended hit area */
}
```

### Chat Panel

```css
#chat-panel {
  display: flex;
  flex-direction: column;
  background: var(--bg-primary);
  min-width: 200px;
  overflow: hidden;
}
```

Three vertical zones: chat-header (fixed top), chat-messages (flex: 1, scrollable), chat-input-area (fixed bottom).

### Game Controls Layout

Controls row: `ctrl-groups-row` (flex row, centered, 3 groups with `ctrl-divider` separators) + `ctrl-bottom-row` (flex row, centered, divider-gated).

```css
.ctrl-groups-row {
  display: flex;
  flex-direction: row;
  align-items: flex-start;
  justify-content: center;
  gap: 0;
}
.ctrl-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  flex: 1;
}
.ctrl-bottom-row {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  gap: 0;
  padding-top: 4px;
  border-top: 1px solid var(--border);
}
```

### Scrollbar (WebKit)

```css
::-webkit-scrollbar { width: 6px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }

/* For sidebar */
#sidebar-left { scrollbar-width: thin; scrollbar-color: var(--border) transparent; }
```

### System

```css
html, body {
  height: 100%;
  background: var(--bg-primary);
  color: var(--text-primary);
  font-family: var(--font);
  font-size: 14px;
  line-height: 1.5;
  overflow: hidden;
  -webkit-font-smoothing: antialiased;
}

* { margin: 0; padding: 0; box-sizing: border-box; }
.hidden { display: none !important; }

:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
::selection { background: var(--accent); color: #fff; }
```

### Mesh Gradient Background

```css
#mesh-bg {
  position: fixed; inset: 0; z-index: -1;
  overflow: hidden; background: var(--bg-primary);
}
.mesh-blob {
  position: absolute; border-radius: 50%;
  filter: blur(80px);
  opacity: 0.08;
  will-change: transform;
  pointer-events: none;
}
.blob-a {
  width: 50vw; height: 50vw; top: -20%; left: -15%;
  background: oklch(0.25 0.06 260 / 0.5);
  animation: blobDrift 35s ease-in-out infinite alternate;
}
.blob-b {
  width: 45vw; height: 45vw; bottom: -15%; right: -10%;
  background: oklch(0.22 0.05 240 / 0.4);
  animation: blobDrift 40s ease-in-out infinite alternate-reverse;
}
.blob-c {
  width: 35vw; height: 35vw; top: 35%; left: 30%;
  background: oklch(0.20 0.04 280 / 0.3);
  animation: blobDrift 30s ease-in-out infinite alternate;
}
@keyframes blobDrift {
  0% { transform: translate(0, 0) scale(1); }
  100% { transform: translate(6vw, 5vh) scale(1.08); }
}
```

## Interaction Patterns

### Hover States

| Element | Change |
|---------|--------|
| `btn-icon` | `background: var(--bg-hover); color: var(--text-primary)` |
| `ctrl-btn` | `background: var(--bg-hover); color: var(--text-primary); border-color: var(--accent)` |
| `ctrl-rewind` | `background: var(--bg-hover); color: var(--orange); border-color: var(--orange)` |
| `btn-primary` | `background: var(--accent-dim)` |
| `ai-toggle` | `background: rgba(94, 158, 255, 0.2)` (off: `rgba(255, 159, 10, 0.2)`) |
| `game-card` | `border-color: var(--accent); background: var(--bg-hover)` |
| `session-card` | `border-left-color: var(--accent); background: var(--bg-hover)` |
| `decision-btn` | `border-color: var(--accent); background: var(--bg-hover)` |
| `tab-btn` | `color: var(--text-primary); background: var(--bg-hover)` |
| `modal-tab` | `color: var(--text-primary)` |
| `float-resize-handle` | `opacity: 0.8` |
| `session-detail-entry` | `background: var(--bg-card)` |

### Active/Pressed States

| Element | Change |
|---------|--------|
| `ctrl-btn:active` | `transform: scale(0.92); background: var(--accent-dim); color: #fff; border-color: var(--accent-dim)` |
| `btn-icon:active` | `transform: scale(0.93)` |
| `btn-primary:active` | `transform: scale(0.97)` |
| `ai-toggle:active` | `transform: scale(0.95)` |
| `float-emu-header:active` | `cursor: grabbing` |

### Focus States

```css
/* Input focus */
.chat-input-area textarea:focus {
  border-color: var(--accent);
  box-shadow: 0 0 0 1px var(--accent);
}
.decision-custom input:focus { border-color: var(--accent); }

/* Keyboard focus-visible (global) */
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
```

### Disabled / Blank States

| Element | Change |
|---------|--------|
| `ctrl-blank` | `visibility: hidden; border-color: transparent; background: transparent; cursor: default` (invisible placeholder) |
| `agent-card.idle` | `opacity: 0.5` |
| Game controls (when floating) | `opacity: 0.3; pointer-events: none` |

### AI Control Toggle States

| State | Badge bg | Toggle border | Toggle bg | Toggle dot | Label |
|-------|----------|--------------|-----------|------------|-------|
| AI enabled (default) | `var(--accent)` blue | `var(--accent)` | `rgba(94, 158, 255, 0.1)` | `var(--accent)` blue | "AI" |
| Manual/disabled | `var(--orange)` | `var(--orange)` | `rgba(255, 159, 10, 0.1)` | `var(--orange)` | "MAN" |

## Animations & Keyframes

```css
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(4px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes slideUp {
  from { opacity: 0; transform: translateX(-50%) translateY(20px); }
  to { opacity: 1; transform: translateX(-50%) translateY(0); }
}

@keyframes slideInRight {
  from { transform: translateX(100%); opacity: 0; }
  to { transform: translateX(0); opacity: 1; }
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

@keyframes shimmer {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

@keyframes blobDrift {
  0% { transform: translate(0, 0) scale(1); }
  100% { transform: translate(6vw, 5vh) scale(1.08); }
}
```

**Rules:**
- All transitions: 150–200ms `var(--ease)`, no bounce or elastic
- Slide-in panel: 250ms
- Fade-in entries: 200–300ms
- No layout-animated properties — only `transform` and `opacity`
- Blob drift (continuous background): 30–40s, no easing function (linear-ish via ease-in-out infinite alternate)

## Craft Rules

1. **System fonts only** — Never add Inter, Geist, or any non-system fonts. SF Pro for UI, SF Mono for code/timestamps.
2. **Colors from `:root` variables only** — Never use raw hex colors outside the palette. Never use `#000` or `#fff` — always tint with `oklch`.
3. **Inline SVG icons** — No icon libraries (Lucide, Phosphor, etc.). Always inline `<svg>` with `viewBox="0 0 20 20"`, `fill="none"`, `stroke="currentColor"`, `stroke-width="1.5"`.
4. **4px base grid** — All padding, margin, gap, and layout dimensions are multiples of 4.
5. **CSS custom properties** for all tokens. Never hardcode values.
6. **Transform + opacity only** for animations — never animate `width`, `height`, `top`, `left`, `margin`, `padding`.
7. **Use `var(--ease)`** for all transitions — `cubic-bezier(0.16, 1, 0.3, 1)`.
8. **No emoji in code** — user content is exempt, but markup and labels should not contain emoji. Use inline SVGs for UI icons.
9. **Section headers are uppercase** — 12px, 600 weight, 0.5px letter-spacing, `var(--text-secondary)` color.
10. **Chat bubble max-width: 78%** — user right-aligned with `var(--accent-dim)` bg and `border-bottom-right-radius: 4px`, AI left-aligned with `var(--bg-card)` bg and `border-bottom-left-radius: 4px`.
11. **Modals use `backdrop-filter: blur(4px)`** on the overlay and have a max-width of 500px.
12. **Agent cards are compact** — 6px 8px padding, `var(--bg-primary)` bg, 12px name, 10px status.
13. **SVG dimensions** — icon buttons use 14–18px SVGs, section headers use 16px, AI badge uses 12px.
14. **Always add `-webkit-tap-highlight-color: transparent`** to interactive elements (buttons, toggles).
15. **Textarea placeholder color** — use `var(--text-muted)` with the browser default (no custom `::placeholder` needed unless overriding).
16. **Game canvas respects `image-rendering: pixelated`** — never smooth or blur the pixel output.
17. **Scrollbar** — thin (6px), `var(--border)` thumb, transparent track. Sidebar uses `scrollbar-width: thin`.
18. **Use `oklch()` for background colors** where possible, especially for the mesh gradient blobs.

## Anti-Patterns (Banned)

1. **No gradient text** (`background-clip: text`) — never.
2. **No glassmorphism** as default surface treatment. Modals use `backdrop-filter: blur(4px)` on overlay only. Panels/cards are solid.
3. **No side-stripe borders on cards** — session cards have left border as hover indicator, but static cards should not.
4. **No `#000` or `#fff`** — always tint neutrals with OKLCH.
5. **No Inter font** — SF Pro is the only typeface. System stack: `-apple-system, BlinkMacSystemFont, "SF Pro", "Helvetica Neue", sans-serif`.
6. **No emoji in code or markup** — user messages are exempt, but all UI labels, buttons, and icons must use inline SVGs, not emoji.
7. **No neon/outer glow shadows** — all shadows are dark and subtle (`rgba(0,0,0,N)`). No colored glows, no `box-shadow` with colored values.
8. **No custom cursors** — use browser defaults. `col-resize` on splitter and `nwse-resize` on float handle are the only exceptions.
9. **No font libraries** — no Google Fonts, no `@font-face`, no woff2 imports. SF Pro and SF Mono are system-native.
10. **No Discord web client aesthetic** — avoid server list UI, channel sidebars, rounded user profiles, status dot patterns, chat dividers.
11. **No generic SaaS dashboard look** — this is a precision control panel, not a business admin.
12. **No RetroArch default theme** — no neon-colored frames, no chunky retro borders, no bright saturated backgrounds.
13. **No bounce or elastic easing** — `var(--ease)` is crisp and professional. No spring physics, no overshoot.
14. **No layout-animated properties** — never animate width/height/top/left/margin/padding. Only transform and opacity.

## Agent Prompt Guide

### Build a Button
```
Primary: bg var(--accent), text #fff, border none
Icon: bg none, border none, color var(--text-secondary), padding 5px
Hover: bg var(--bg-hover), color var(--text-primary)
Active: transform scale(0.93–0.97)
Font: SF Pro, 13px, 600 weight (primary) or inherit (icon)
Radius: var(--radius) (primary) or var(--radius-sm) (icon)
```

### Build a Chat Bubble
```
User: bg var(--accent-dim), color #fff, align-self flex-end
AI: bg var(--bg-card), color var(--text-primary), align-self flex-start
System: transparent, color var(--text-muted), centered
Max-width: 78%
Radius: var(--radius-lg), with 4px flat corner on the side (bottom-right for user, bottom-left for AI)
Padding: 10px 14px
Animation: fadeIn 0.2s var(--ease)
Timestamp: 10px, var(--text-muted), SF Mono
```

### Build a Section Header
```
Flex row, align center, gap 8px
Padding: 10px 14px
Border-bottom: 1px solid var(--border)
Background: var(--bg-card)
Font: 12px, 600, uppercase, 0.5px letter-spacing, var(--text-secondary)
SVG icon: 16px, var(--text-muted), flex-shrink 0
Header actions: margin-left auto, inline-flex, gap 4px
```

### Build a Card (Game/Session/Agent)
```
Background: var(--bg-card)
Radius: var(--radius-sm)
Hover: bg var(--bg-hover)
Game card hover: border 1px solid var(--accent)
Session card hover: border-left-color var(--accent)
Padding: 10–12px
Flex row with icon + info section (flex: 1, min-width: 0)
```

### Build a Page Layout
```
Panoramic grid: sidebar (var(--sidebar-w, 380px)) | splitter (10px) | chat (1fr)
Sidebar: flex column, var(--bg-secondary), border-right, scrollable
Chat: flex column, bg var(--bg-primary)
Splitter: col-resize cursor, transparent, extended hit area via ::after
Height: 100vh, overflow: hidden on html/body
```

### Build a Form/Input
```
Textarea bg: var(--bg-primary)
Border: 1px solid var(--border)
Focus: border-color var(--accent), box-shadow 0 0 0 1px var(--accent)
Font: SF Pro 14px
Padding: 9px 12px
Radius: var(--radius)
No outline (use border-color + box-shadow for focus)
```

### Build an AI Toggle
```
Pill shape: border-radius 20px
Padding: 6px 14px
On state: border var(--accent), bg rgba(94,158,255,0.1), text var(--accent), dot var(--accent)
Off state: border var(--orange), bg rgba(255,159,10,0.1), text var(--orange), dot var(--orange)
Hover: increase bg opacity (0.2)
Active: scale(0.95)
Label: 11px uppercase, 0.5px letter-spacing
```

### Build a Modal
```
Overlay: position fixed, inset 0, bg rgba(0,0,0,0.7), backdrop-filter blur(4px), z-index 100
Content: bg var(--bg-secondary), border 1px solid var(--border), radius var(--radius-lg)
Padding: 24px, max-width 500px, max-height 80vh
Shadow: 0 20px 60px rgba(0,0,0,0.5)
Tab bar: flex row, bg var(--bg-primary), radius var(--radius-sm), padding 3px, gap 4px
Modal tabs: bg var(--bg-card), negative margin to connect to top, active tab has accent underline
```

### Build a Decision Overlay
```
Position: absolute (inside chat panel), bottom 80px, centered with translateX(-50%)
Bg: var(--bg-card), border 1px solid var(--accent)
Radius: var(--radius-lg), padding: 16px 20px, max-width 400px
Shadow: 0 8px 40px rgba(0,0,0,0.6)
Options: stacked column, decision-btn with hover border-color accent
Custom input: flex row with text input + primary button
Timer: orange, 11px, centered
```
