# WhyEmuGba

SuperRealTime bridge between AI (opencode) and a GBA emulator. Real-time chat, voice I/O, sub-agents, self-improving memory, auto-improvements, and persistent saves — all local, all in the browser.

## Architecture

```
opencode AI  ←MCP/stdio→  Node.js Server (:9876)  ←WS/HTTP→  Browser (mGBA WASM)
                                  │
                          ┌───────┼───────┐
                    session-store  memory  sub-agents
```

## Quick Start

```bash
cd ~/.whyemugba/server
npm run build
npm start
# → http://localhost:9876
```

Or launch the .app bundle:

```bash
open ~/.whyemugba/WhyEmuGba.app
```

## Features

| Feature | Status |
|---------|--------|
| GBA emulator (mGBA WASM, browser-side) | Done |
| On-screen + keyboard + gamepad controls | Done |
| AI control via 20 MCP tools | Done |
| Real-time chat (user ↔ AI ↔ system) | Done |
| Voice input (SpeechRecognition IT) | Done |
| TTS (browser + macOS `say`) | Done |
| Auto-save (30s to IndexedDB + server) | Done |
| Rewind buffer (120 states) | Done |
| Floating emulator window (draggable) | Done |
| Sub-agents (6 prebuilt + dynamic) | Done |
| Self-improving game memory | Done |
| Auto-improvement detection | Done |
| Game library (per-game session grouping) | Done |
| Session management + history | Done |
| 7-state mascot status indicators | Planned |
| WhyPost spider mascot integration | Planned |

## Using with Opencode

Add to your opencode config:

```jsonc
// ~/.whyemugba/opencode.jsonc
{
  "mcpServers": {
    "whyemugba": {
      "command": "node",
      "args": ["dist/index.js"],
      "workdir": "/Users/[utente]/.whyemugba/server"
    }
  }
}
```

Available MCP tools: `get_screen`, `press_button`, `skip_frames`, `get_game_info`, `save_state`, `load_state`, `chat_message`, `think`, `ai_control`, `get_ai_control`, `activate_agent`, `deactivate_agent`, `create_agent`, `destroy_agent`, `get_agents_status`, `get_improvements`, `apply_improvement`, `get_session_info`, `get_memory`, `decision`, `tts`, `log_action`.

## Project Map

| Path | Purpose |
|------|---------|
| `server/src/index.ts` | HTTP + WebSocket + MCP server |
| `server/src/session-store.ts` | Session CRUD, game registry |
| `server/src/sub-agents.ts` | 6 predefined sub-agents |
| `server/src/memory.ts` | Self-improving game memory |
| `server/src/improvements.ts` | Auto-improvement lifecycle |
| `server/src/tts.ts` | macOS TTS (`say` command) |
| `web/index.html` | Main UI shell (3-column layout) |
| `web/app.js` | Client-side app (emulator, chat, controls, modals) |
| `web/style.css` | Full design system (~1390 lines) |
| `icon/` | App icon (SVG + .icns generator) |
| `WhyEmuGba.app/` | macOS app bundle |
| `sessions/` | Session logs, metadata, save states |
| `tasks/` | Auto-improvement task files |
| `memory.json` | Learned game data (routes, battles, patterns) |
| `games.json` | Game library registry |
| `DESIGN.md` | Design tokens (colors, typography, spacing) |
| `PRODUCT.md` | Product purpose, users, brand voice |
| `opencode.jsonc` | MCP server configuration |

## Directory Details

### Server (`server/src/`)
- **index.ts** (710 lines) — single-file server: HTTP static serving, REST API (13 endpoints), WebSocket real-time, MCP JSON-RPC handler (20 tools), auto-improvement detection, session logging.
- **session-store.ts** (97 lines) — filesystem-backed session CRUD, game registry, metadata management.
- **sub-agents.ts** (138 lines) — Vision (reads screen), Battle (counters opponent), Explorer (maps routes), Text (dialogues), Controller (precise input), Memory (records encounters).
- **memory.ts** (137 lines) — pattern recognition, battle analysis, route mapping, JSON persistence.
- **improvements.ts** (115 lines) — propose/approve/apply/reject cycle for automatic UX improvements.
- **tts.ts** (31 lines) — wraps `say -v Alice` for server-side TTS.

### Web (`web/`)
- **index.html** (268 lines) — semantic HTML shell: sidebar (ROM info, agents, status), game canvas with controls, chat panel, modals (settings, sessions, improvements), activity log.
- **app.js** (1302 lines) — single-file client: WebSocket connection, emulator lifecycle (init, load ROM, frame loop), button input (touch/keyboard/gamepad), chat (user/AI/system), voice (Italian), floating window, rewind buffer, save/load, sub-agent UI, decision overlay, modals, ROM drag-and-drop.
- **style.css** (1390 lines) — design system: CSS variables, 3-column layout, canvas + controls, chat bubbles, agent cards, modals, floating window, pixel-perfect emulator rendering.

### Mascot Design (WhyPost integration)
- `ypost/design/public/brand-guidelines.html` — full brand guidelines deck
- `ypost/design/public/spec.md` — 8-bit spider mascot technical spec
- `ypost/design/public/design-tokens.md` — ~155 design tokens
- `ypost/design/public/quality-checklist.md` — verification checklist (90 items)
- `ypost/design/logo/web/favicon.svg` — dark-mode aware SVG favicon
- `ypost/design/animations/remotion/components/Spider8Bit.tsx` — React mascot component (7 states)

## API Endpoints

| Endpoint | Method | Returns |
|----------|--------|---------|
| `/` | GET | Web UI (index.html) |
| `/api/status` | GET | Server + session + ROM status |
| `/api/sessions` | GET | Session list (20 most recent) |
| `/api/session/:id` | GET | Session log text |
| `/api/games` | GET | Game library (sorted by last played) |
| `/api/improvements` | GET | All improvement suggestions |

## Controls

| Input | Action |
|-------|--------|
| Click/tap on-screen | D-Pad: WASD-like arrows, A/B, Start/Select, L/R |
| Keyboard: WASD | D-Pad |
| Keyboard: J | A button |
| Keyboard: K | B button |
| Keyboard: Q/E | L / R |
| Keyboard: Shift+Enter | Start |
| Keyboard: Space | Select |
| Keyboard: Shift+R | Rewind 120 frames |
| Gamepad (Xbox/PS) | Standard mapping |
| Drag & drop | Load ROM file |

## Session Management

Sessions are named automatically: `{GameTitle} - Sessione {N}`. Each session records:
- Full log of all actions, chats, thoughts, and screenshots
- Metadata (ROM, duration, action/chat counts)
- Auto-saves every 30 seconds
- Game library groups sessions by game title

## Links

- Product Spec
- Design System
- [Brand Guidelines](http://localhost:3001/brand-guidelines.html)
- [Spider Mascot Demo](http://localhost:3000/whypost-demo.html)
- Design Tokens
- Quality Checklist
- Mascot Component
