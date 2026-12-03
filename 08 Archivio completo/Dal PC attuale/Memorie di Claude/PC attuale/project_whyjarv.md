---
name: project-whyjarv
description: "WhyJarv — assistente vocale personale di Edoardo, stato sessione 2026-06-03, pipeline nativa Python attiva"
metadata: 
  node_type: memory
  type: project
  originSessionId: 07de518a-d2d4-49fd-b140-823e5904f9dd
---

WhyJarv è il Jarvis personale di Edoardo. Cartella: `~/Documents/WhyJarv/`. App bundle: `/Applications/WhyJarv.app`. GitHub: `OfficialWhyEd/whyjarv`.

**Why:** Assistente vocale sempre attivo sul Mac, no browser richiesto, risposta <300ms, wake con clap×2 o wake word.

**How to apply:** Alla prossima sessione leggere questo file prima di tutto.

## Stack definitivo

- **Backend:** FastAPI Python, porta 8340, `~/Documents/WhyJarv/server.py`
- **AI:** Groq llama-3.3-70b (race) + Gemini flash (race) → primo che risponde vince. Claude CLI per azioni reali.
- **Voice nativa:** `voice_native.py` — PyAudio + Groq Whisper + `say -v Alice`
- **Frontend:** Three.js orb signal-orange + chat panel sinistra + 4 HUD panels, `~/Documents/WhyJarv/frontend/dist/`
- **Menu bar:** rumps, `menu_bar.py` dentro il bundle `/Applications/WhyJarv.app/Contents/Resources/menu_bar.py`
- **Venv:** `~/.whyjarv-venv/` (NON dentro ~/Documents — TCC macOS blocca l'accesso)
- **Env:** `~/Documents/WhyJarv/.env` — contiene GEMINI_API_KEY, GROQ_API_KEY, USER_NAME=Edoardo

## Cosa funziona ✓

- Server backend online su porta 8340
- Frontend servito (Three.js orb + HUD panels + chat panel sinistra)
- Groq + Gemini race funzionante (<300ms)
- **Voice pipeline nativa** (voice_native.py): clap×2 o wake word → Groq Whisper STT → AI → `say -v Alice`
- **Chat panel SSE**: frontend si abbona a `/api/voice/events` e mostra il log live
- Note e Calendar NON si aprono automaticamente (fix 2026-06-03)
- Browser NON si apre automaticamente all'avvio app
- `say -v Alice` (it_IT) — Federica non installata su questo Mac
- Personalità execution-first in SOUL.md e PROTOCOL.md

## Wake word

Parole che attivano: "whyjarv", "why jarv", "iniziamo", "hey jarvis", "ehi jarvis", "jarvis"
Due clap (RMS > 2500 entro 900ms) attivano anche via PyAudio.

## Problema aperto — ICONA DOCK

Quando si apre l'app da Finder, appare ancora il logo Python invece dell'icona WJ nel Dock.
Soluzione probabile: compilare con `py2app`.

## Come avviare

```bash
# Server backend (voice pipeline inclusa automaticamente)
~/.whyjarv-venv/bin/python3 ~/Documents/WhyJarv/server.py &

# App completa (menu bar, no browser auto)
open /Applications/WhyJarv.app
```

## Fix TCC (IMPORTANTE)

macOS blocca l'accesso a `~/Documents/` per le app in `/Applications/` senza permessi espliciti.
Soluzioni adottate:
1. Venv spostato in `~/.whyjarv-venv/`
2. `menu_bar.py` copiato dentro `Contents/Resources/`
3. Avvio backend via `osascript` (ha accesso completo)

## Dipendenze aggiuntive installate 2026-06-03

```bash
brew install portaudio
~/.whyjarv-venv/bin/pip install pyaudio SpeechRecognition
```

## Personalità WhyJarv

Execution-first: agisce prima di parlare, risposta max 1 frase, log-style "Fatto." / "On it."
File: `~/Documents/WhyJarv/workspace/SOUL.md` e `PROTOCOL.md`
