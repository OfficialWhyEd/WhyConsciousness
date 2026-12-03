---
name: project-openclaw-gateway
description: Gateway OpenClaw su :18789 — modelli Claude passano da un proxy locale claude-max-api-proxy con id validi limitati e fallback silenzioso su Opus
metadata: 
  node_type: memory
  type: project
  originSessionId: 20f6a0b8-b9a1-40fd-a753-dcfe08e50075
  modified: 2026-07-27T16:16:32.062Z
---

Il gateway OpenClaw (LaunchAgent `ai.openclaw.gateway`, porta 18789, 3 bot Telegram: area/grommit/heartbroken) usa il provider `anthropic-messages` che NON è l'API Anthropic: punta a `http://localhost:8000/v1`, servito da `claude-max-api-proxy` (node, gira sull'abbonamento Claude Max, apiKey fittizia `local-claude-max`).

**Id modello validi sul proxy: SOLO `claude-sonnet-4`, `claude-haiku-4`, `claude-opus-4`.** Qualsiasi altro id (es. `claude-sonnet-4-6`, `claude-sonnet-5`) non dà errore: il proxy ripiega **silenziosamente su Opus**, il più costoso. Gli alias sono vecchi ma dietro girano i modelli nuovi (`claude-sonnet-4` risponde "sono Sonnet 5").

Il proxy è lento: 50–90 s per una risposta banale, anche a caldo.

Dal 2026-07-27 grommit è su `anthropic-messages/claude-sonnet-4` con fallback `claude-haiku-4` (prima era sull'id fantasma `claude-sonnet-4-6` = Opus a sua insaputa). main e heartbroken restano su gemini-flash.

`~/.openclaw/openclaw.json` contiene trailing commas: `json.load` di Python fallisce, va ripulito con regex prima di parsarlo.

**Why:** senza sapere degli id validi si finisce a bruciare quota Opus credendo di usare Sonnet.
**How to apply:** prima di cambiare modello a un agente OpenClaw, verificare con `curl localhost:8000/v1/models` e controllare il campo `model` nella risposta, non solo l'HTTP 200. Vedi [[project-mac-batteria-morta]] per il motivo per cui i LaunchAgent erano stati disattivati il 2026-07-25.
