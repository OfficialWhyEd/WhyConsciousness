# WhyCremisi — Architettura Sessione e Memoria

> Il plugin è un flight recorder della sessione musicale.
> Ogni azione, ogni millisecondo, tutto scritto su disco.

---

## Filosofia

Mentre il plugin è aperto, **non si perde niente**.

Ogni play, ogni stop, ogni prompt AI, ogni comando DAW, ogni connessione UI, ogni errore — tutto viene scritto immediatamente su disco con timestamp preciso al millisecondo. Puoi riaprire una sessione di mesi fa e sapere esattamente cosa è successo, a che ora, in che ordine.

---

## Struttura File

```
macOS:   ~/Library/Application Support/WhyCremisi/
Windows: %APPDATA%/WhyCremisi/
Linux:   ~/.config/WhyCremisi/

├── current.json              ← snapshot LIVE della sessione attiva
│                               aggiornato ad ogni evento
├── memory.json               ← indice storico (ultime 500 sessioni)
│                               statistiche aggregate totali
└── sessions/
    └── YYYYMMDD_HHMMSS/      ← una cartella per sessione
        ├── header.json        ← metadata (daw, version, started_at, ended_at)
        ├── events.jsonl       ← flight recorder: una riga JSON per evento
        └── summary.json       ← contatori aggregati, scritto alla chiusura
```

---

## Formato events.jsonl

Ogni riga è un oggetto JSON indipendente (JSONL / JSON Lines).
Append-only: ogni evento viene aggiunto in coda senza rileggere il file. O(1) per evento.

### Campi base (tutti gli eventi)
```json
{
  "ms": 1778342859534,
  "elapsed_ms": 12493,
  "time": "9 May 2026 18:07:52",
  "type": "..."
}
```

- `ms` — timestamp Unix in millisecondi
- `elapsed_ms` — millisecondi dall'apertura del plugin
- `time` — leggibile da umano
- `type` — tipo evento (vedi sotto)

### Tipi di evento

#### `session_open` / `session_close`
```json
{"ms":..., "elapsed_ms":0, "time":"...", "type":"session_open", "daw":"Ableton 12"}
{"ms":..., "elapsed_ms":3600000, "time":"...", "type":"session_close", "total_events":847}
```

#### `transport`
```json
{
  "type": "transport",
  "isPlaying": true,
  "isRecording": false,
  "bpm": 128.0,
  "position_seconds": 42.5,
  "state": "PLAY"
}
```

#### `daw_command`
```json
{
  "type": "daw_command",
  "command": "setVolume",
  "params": "{\"trackId\":1,\"valueDb\":-6.0}"
}
```

#### `ai_prompt`
```json
{
  "type": "ai_prompt",
  "provider": "ollama",
  "model": "llama3.2",
  "prompt": "Come migliorare il mix del kick drum?",
  "prompt_chars": 38
}
```

#### `ai_response`
```json
{
  "type": "ai_response",
  "success": true,
  "duration_ms": 1847,
  "chars": 342,
  "response": "Suggerisco di aumentare le frequenze..."
}
```

#### `osc`
```json
{
  "type": "osc",
  "address": "/live/song/get/tempo",
  "value": 128.0
}
```

#### `ws_connect` / `ws_disconnect`
```json
{"type": "ws_connect", "client_id": 1}
```

#### `parameter`
```json
{"type": "parameter", "name": "gain", "value": -3.0}
```

#### `error`
```json
{"type": "error", "code": "AI_TIMEOUT", "message": "Connection refused"}
```

#### `note` (libero)
```json
{"type": "note", "text": "Ho trovato il groove perfetto a 128 BPM"}
```

---

## current.json — Snapshot Live

Aggiornato ad ogni evento. Aprendolo vedi la situazione attuale:

```json
{
  "session_id": "20260509_180739",
  "status": "active",
  "started_at": "9 May 2026 18:07:39",
  "elapsed_sec": 847,
  "total_events": 124,
  "last_event": { ... },
  "transport": {
    "isPlaying": true,
    "isRecording": false,
    "bpm": 128.0,
    "position": 42.5
  },
  "counts": {
    "transport": 12,
    "osc": 89,
    "daw_cmd": 8,
    "ai_prompts": 3,
    "errors": 0
  }
}
```

---

## memory.json — Memoria a Lungo Termine

```json
{
  "version": "2.0",
  "total_sessions": 47,
  "total_events": 18423,
  "total_active_sec": 86400,
  "total_ai_prompts": 89,
  "last_session": "20260509_180739",
  "last_updated": "9 May 2026 18:07:39",
  "sessions": [
    {
      "id": "[ID]_175749",
      "started_at": "9 May 2026 17:57:49",
      "duration_seconds": 600,
      "total_events": 234,
      "transport_changes": 18,
      "ai_prompts": 4,
      "daw_commands": 23,
      "errors": 0
    },
    ...
  ]
}
```

---

## Rate Limiting

Solo due categorie vengono rate-limited per non riempire il disco:

| Tipo evento | Intervallo minimo | Motivo |
|---|---|---|
| OSC meter/level | 500ms | I meter arrivano a 30fps — migliaia di eventi/minuto |
| OSC position | 1000ms | La posizione avanza ogni 33ms dal timer |

**Tutto il resto** (transport, AI, DAW commands, errori) viene loggato immediatamente senza filtri.

---

## Implementazione C++

```
SessionManager
├── startSession(dawHint)  → crea directory + header.json + events.jsonl vuoto
├── appendEvent(json)      → append riga in events.jsonl + aggiorna current.json
├── endSession()           → log session_close + writesSummary + updateMemory
└── log*() methods         → chiamati da OscBridge e PluginProcessor
     ├── logTransport(playing, recording, bpm, position)
     ├── logDawCommand(command, params_json)
     ├── logAiPrompt(prompt, provider, model)      ← prompt COMPLETO
     ├── logAiResponse(response, durationMs)       ← response COMPLETA
     ├── logOscEvent(address, value)               ← rate-limited se meter
     ├── logWsConnect(clientId, connected)
     ├── logParameter(name, value)
     ├── logError(code, msg)
     └── logNote(text)
```

**Thread safety:** `juce::CriticalSection lock` protegge tutte le operazioni su file. L'append è il bottleneck — un write sequenziale su SSD moderno è ~microseconds.

---

## Leggere una Sessione

```bash
# Tutti gli eventi di una sessione, pretty-printed
cat sessions/20260509_180739/events.jsonl | python3 -c "
import sys, json
for line in sys.stdin:
    e = json.loads(line.strip())
    print(f\"{e['time']}  +{e['elapsed_ms']:>6}ms  [{e['type']:<15}]  ...\")
"

# Solo AI interactions
grep 'ai_prompt\|ai_response' sessions/20260509_180739/events.jsonl | python3 -m json.tool
```

---

## Roadmap Memoria

- [ ] **SessionPanel.jsx** — componente React che mostra la sessione corrente live
- [ ] **SessionBrowser** — sfoglia sessioni passate dalla UI
- [ ] **AI context injection** — i last N eventi vengono passati come contesto all'AI
- [ ] **Pattern detection** — la memoria impara le tue abitudini (BPM tipici, comandi frequenti)
- [ ] **Export** — esporta sessione come timeline leggibile / markdown

---

*Ultimo aggiornamento: 09/05/2026 — Heartbroken-Claude*
