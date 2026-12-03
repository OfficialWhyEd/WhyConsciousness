# WhyCremisi — Overview del Progetto

> Plugin VST3/AU che si mette sul **canale master** e diventa il cervello intelligente dell'intera sessione musicale.
> Controlla il DAW, parla con AI multi-provider, registra ogni singola azione con precisione al millisecondo.

---

## Cos'è Davvero

Non è un effetto audio. Non processa il suono in modo creativo.
È un **layer di controllo e intelligenza** sopra il DAW.

Il master channel è il punto strategico: tutto il segnale passa lì. Da lì il plugin ha:
- Visibilità sul transport (play/stop/bpm/posizione) via API VST3 nativa
- Accesso ai meter in tempo reale (RMS, peak)
- Bridge bidirezionale verso la UI React via WebSocket
- Controllo del DAW via OSC + MIDI (per chi lo supporta)
- Memoria completa di tutto quello che succede (flight recorder)

---

## Status Attuale — 09/05/2026

| Componente | Status | Note |
|---|---|---|
| Build macOS | ✅ OK | VST3 + AU + Standalone compilano |
| Build Windows | ⚠️ Da testare | CMakeLists pronto, MSVC non verificato |
| Build Linux | ⚠️ Da testare | GTK+WebKit in CMake, non verificato |
| WebSocket Bridge | ✅ Funzionante | 14/14 test passano sul plugin reale |
| getPlayHead() | ✅ Implementato | Transport universale da ogni DAW |
| OSC Bridge | ✅ Funzionante | AbletonOSC + REAPER dual-send |
| AI Engine | ✅ 6 provider | Ollama/OpenAI/Anthropic/Gemini/OpenRouter/Groq |
| AI Dispatch | ✅ Async | std::thread, non blocca WS handler |
| Session Memory | ✅ Flight recorder | JSONL append-only, ogni evento loggato |
| BotFace | ✅ Alive | 9 stati, pupil drift, glow, tears, glitch |
| Timer 30fps | ✅ Attivo | Meter + transport broadcast senza audio |

---

## Architettura Completa

```
┌─────────────────────────────────────────────────────────────────┐
│                    QUALSIASI DAW                                 │
│  Ableton · Logic · REAPER · FL · Cubase · Studio One · Bitwig  │
└─────────────────┬───────────────────────────┬───────────────────┘
                  │ getPlayHead() [VST3/AU]    │ OSC UDP (per DAW compatibili)
                  ▼                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              WhyCremisi Plugin (C++/JUCE 8)                     │
│                                                                 │
│  PluginProcessor (master bus)                                   │
│  ├── getPlayHead() → transport universale                       │
│  ├── processBlock → RMS meters → OscBridge.updateMeter()       │
│  ├── AiEngine → HTTP → Ollama/OpenAI/Anthropic/Gemini/...      │
│  ├── SessionManager → flight recorder JSONL                     │
│  └── OscBridge (juce::Timer @33ms)                              │
│        ├── OscHandler (UDP 9000/9001) ←→ AbletonOSC/REAPER    │
│        └── WebSocketServer (TCP 8080) ←→ React UI              │
└─────────────────────────────────────────────────────────────────┘
                           │ WebSocket JSON (protocol-json-v1)
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    React UI (browser)                           │
│  whycremisi-bridge.js → auto-reconnect, protocol handling      │
│  BotFace.jsx          → mascot animato SVG, 9 stati            │
│  App.jsx              → chat AI + rack controls + meters        │
└─────────────────────────────────────────────────────────────────┘
```

---

## Compatibilità DAW

### Livello 1 — getPlayHead() [OGNI DAW, ZERO CONFIG]
Transport (play/stop/bpm/posizione/timesig) via API VST3/AU nativa.
Funziona in tutti i DAW che rispettano lo standard — praticamente tutti.

### Livello 2 — OSC [DAW compatibili, funzioni avanzate]
Controllo tracce, parametri, automazione. Richiede configurazione DAW.

| DAW | Formato | OSC | Note |
|---|---|---|---|
| Ableton Live 10/11/12 | VST3 | ✓ via AbletonOSC | script Python, setup 5 min |
| REAPER | VST3 | ✓ built-in | nessun extra |
| Bitwig Studio | VST3 | ✓ built-in | nessun extra |
| Logic Pro | **AU** | ✗ | solo getPlayHead() |
| GarageBand | **AU** | ✗ | solo getPlayHead() |
| FL Studio | VST3 | ✗ | solo getPlayHead() |
| Cubase / Nuendo | VST3 | ✗ | solo getPlayHead() |
| Studio One | VST3 | ✗ | solo getPlayHead() |
| Pro Tools | AAX* | ✗ | *da implementare |

### Livello 3 — MIDI CC [futuro, universale per controllo]
Ogni DAW accetta MIDI. Permetterà controllo tracce anche senza OSC.

---

## Stack Tecnico

| Layer | Tech | Versione |
|---|---|---|
| Plugin | JUCE | 8.0.12 |
| Build | CMake | 4.3.2 |
| Compilatore macOS | AppleClang | 14 |
| JSON C++ | nlohmann/json | header-only |
| HTTP | libcurl | system |
| UI Framework | React | 19 |
| UI Build | Vite | 8 |
| Animazioni | framer-motion | 12 |
| Stile | Tailwind CSS | 4 |
| Font | Space Grotesk | Google Fonts |

---

## File Chiave

| File | Ruolo |
|---|---|
| `CMakeLists.txt` | build VST3+AU+Standalone, tutte le piattaforme |
| `src/core/PluginProcessor.cpp` | audio processor, getPlayHead(), meters |
| `src/core/SessionManager.cpp` | flight recorder JSONL |
| `src/bridge/OscBridge.cpp` | routing OSC↔WebSocket, timer 30fps |
| `src/bridge/WebSocketServer.cpp` | server WebSocket RFC 6455 |
| `src/ai/AiEngine.cpp` | 6 provider AI con HTTP curl |
| `webview-ui/src/App.jsx` | UI principale React |
| `webview-ui/src/whycremisi-bridge.js` | WS client con auto-reconnect |
| `webview-ui/src/components/BotFace.jsx` | mascot animato, 9 stati |
| `tests/mock_websocket_server.py` | mock protocollo completo |
| `tests/test_websocket_bridge.py` | 14 test automatizzati |
| `tests/mock_ableton_osc.py` | mock UDP OSC per test senza DAW |

---

## Sessione Memory (Flight Recorder)

```
~/Library/Application Support/WhyCremisi/   (macOS)
%APPDATA%/WhyCremisi/                        (Windows)
~/.config/WhyCremisi/                        (Linux)
  sessions/
    YYYYMMDD_HHMMSS/
      header.json    ← metadata sessione
      events.jsonl   ← ogni evento, una riga JSON, append-only
      summary.json   ← scritto alla chiusura
  current.json       ← snapshot live sempre aggiornato
  memory.json        ← indice storico (ultime 500 sessioni)
```

Ogni evento ha: `ms`, `elapsed_ms`, `time` (human), dati specifici.
Loggato: transport, OSC, DAW commands, AI prompt+response (completi), ws connect, errori.

---

## Branch & Workflow

- Branch attivo: `heartbroken-claude`
- Commit prefix: `HEARTBROKEN-CLAUDE:`
- Merge naming: `heartbroken - claude version: <descrizione>`
- Mai push diretto su master

---

*Ultimo aggiornamento: 09/05/2026 — Heartbroken-Claude*
