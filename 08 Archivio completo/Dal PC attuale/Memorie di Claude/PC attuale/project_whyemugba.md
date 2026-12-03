---
name: Progetto WhyemuGBA
description: Emulatore GBA con AI control via MCP/WebSocket — bridge tra opencode e mGBA WASM. Claude ora controlla il progetto invece di opencode.
type: project
originSessionId: f84a4095-8c5a-4335-a4c9-1d8aaa26fcf8
---
Bridge real-time tra AI e emulatore GBA (mGBA WASM in browser). Server Node.js su porta 9876. Claude Code controlla il progetto al posto di opencode (che ha fallito per context overflow e path errors).

**Posizione:** `/Users/[utente]/whyemugba/`

**Fix già fatto:** path era `.whyemugba` (con punto) invece di `whyemugba` → corretto in `server/src/index.ts` riga 11.

**Anche:** `opencode.jsonc` punta ancora a `~/.whyemugba/` — da aggiornare se si usa con opencode.

**Why:** Edoardo vuole controllare WhyemuGBA con Claude Code invece di opencode, che ha avuto problemi con context overflow e path errors.

**How to apply:** Priorità ai fix funzionali prima, poi design. Avviare sempre il server prima di modifiche alla UI.

## Problemi aperti (da audit in reports/)

### 🔴 Critici
1. **Colori OKLCH non implementati** — `DESIGN.md` specifica OKLCH con hue 260 (blue-tinted) ma `style.css` usa hex gray neutro ovunque. Fondamentale per l'atmosfera "cool blue".
2. **`#fff` in 6 punti** — viola regola DESIGN.md "no #000 o #fff, sempre neutrali tinted"
3. **`slideUp` keyframe bug** — `to` keyframe manca `transform`, la slide-up non funziona
4. **`transition: all`** in 9+ elementi — forza compositing non ottimale

### 🟡 Architettura
5. **`app.js` è un monolite 1504 righe** — zero moduli, stato globale con `let`, DOM coupling forte
6. **Nessun git repo** — zero version control

### 🟢 Planned (non ancora fatto)
7. **Mascotte WhyPost spider** — 7 stati, integrazione con WhyPost design
8. **Lettura RAM GBA** — per dare all'AI contesto di gioco reale (posizione player, HP, stato battaglia)

## Stack
- Server: Node.js + TypeScript + WebSocket + MCP JSON-RPC
- Client: vanilla JS (no framework), mGBA WASM
- MCP tools: 20 tools (get_screen, press_button, skip_frames, ecc.)
- Sub-agents: Vision, Battle, Explorer, Text, Controller, Memory

## Come avviare
```bash
cd /Users/[utente]/whyemugba/server
npm run build && npm start
# → http://localhost:9876
```
