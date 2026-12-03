---
name: WhyCavalry MCP Server
description: MCP connector per Cavalry motion graphics app - file bridge architecture, progetto in ~/Documents/WhyCavalry/
type: project
originSessionId: 95ac99d4-baea-4ede-9fba-a3397e7792f9
---
Progetto creato in ~/Documents/WhyCavalry/ — MCP server TypeScript per controllare Cavalry da Claude Code.

**Why:** Cavalry non ha HTTP API né AppleScript avanzato. Il bridge usa file I/O: l'MCP scrive comandi JSON in ~/.whycavalry/cmd/, Cavalry esegue tramite lo script bridge e scrive risultati in ~/.whycavalry/res/.

**How to apply:** Per usare il server, Cavalry deve avere il bridge attivo. Dopo ogni modifica al codice: `cd ~/Documents/WhyCavalry && npm run build`.

**Struttura:**
- `src/index.ts` — MCP server principale, 17 tools
- `src/bridge.ts` — file bridge (queueCommand, waitForResult, runInCavalry)
- `src/tools/` — scene.ts, layers.ts, animation.ts
- `src/templates/motionTemplates.ts` — 7 template (kinetic_text, logo_animation, lower_third, particles, text_reveal, shape_morph, data_viz_bars)
- `cavalry-scripts/WhyCavalry-Bridge.js` — script da incollare nel Script Editor di Cavalry

**Configurazione MCP:** ~/.claude/mcp.json — comando `node /Users/[utente]/Documents/WhyCavalry/dist/index.js`

**Setup per l'utente:**
1. Aprire Cavalry
2. Scripting > New Script
3. Incollare il contenuto di ~/Documents/WhyCavalry/cavalry-scripts/WhyCavalry-Bridge.js
4. Premere Run ogni volta che Claude invia comandi

**App Electron:** Esiste anche /Applications/WhyCavalry.app (Electron) — chatbot standalone che invia comandi a Cavalry senza passare da Claude. Icona personalizzata usata: IMG_9273.jpg (logo scontornato).

**Scenery.io:** Riferimento di ispirazione per funzionalità avanzate: https://scenery.io/scenes
