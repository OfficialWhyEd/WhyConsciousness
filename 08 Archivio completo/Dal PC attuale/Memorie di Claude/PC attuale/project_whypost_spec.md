---
name: WhyPost Direzione Operativa Completa
description: Specifica completa del sistema WhyPost — architettura, agenti, stack, flusso giornaliero, componenti UI mancanti
type: project
originSessionId: 2104e55b-30c8-4d1c-ae05-4256eee720ce
---
Sistema content automation a costo zero. Tutto gira su Mac locale con Claude Code Pro headless (niente API a pagamento).

**Why:** Produrre 5-7 video/giorno su IG, TikTok, YT Shorts a costo zero usando l'abbonamento Claude Pro esistente.

**How to apply:** Tutte le decisioni architetturali vanno in questa direzione — zero costi extra, massima automazione, buffer-first.

## Stack confermato
- **Orchestrazione:** Python + crontab
- **Script writing:** `claude -p "..." --model sonnet` subprocess (1 call/video)
- **TTS:** edge-tts (Microsoft Edge, gratuito)
- **B-roll:** Pexels API + Pixabay API
- **Captions:** whisper.cpp `base` model
- **Render:** Remotion locale
- **Publisher:** Meta Graph API (IG), TikTok Content Posting API, YouTube Data API
- **Weekly review:** Claude Opus, 1 call domenica
- **UI:** React + Vite a localhost:5173 — legge/scrive config.yaml + state.json + queue.json
- **Backend UI:** Flask ~30 righe

## Agenti (nomi definitivi)
- MAIN — orchestratore Python
- EXEL — idea engine (scrape Reddit, RSS, HN, YT trending → SQLite ideas.db)
- SCRIPT — Claude Sonnet headless (hook + body + CTA)
- ASSET — edge-tts + Pexels + whisper.cpp + music picker
- CLACK — Remotion compose + ffmpeg render (IL renderer, il più pesante)
- SAFETY — regole hardcoded + Claude Sonnet solo edge case
- PUBLISHER — IG → TikTok → YT Shorts cascade
- TELEMETRY — metriche post >24h via Graph API
- OPUS — weekly review con Claude Opus (domenica mattina)

## File di stato
- `config.yaml` — unica fonte di verità (topics, blacklist, schedule, buffer target, daily_topics override, platforms)
- `state.json` — stato agenti (aggiornato dagli agenti Python)
- `queue.json` — coda video con status
- `ideas.db` — SQLite idee scrape
- `metrics.db` — SQLite performance social

## config.yaml schema chiave
```yaml
content:
  topics: ["tech ai", "produttività dev", "automazione"]
  blacklist: ["politica", "religione"]
daily_topics:
  monday: "tool AI sottovalutati"
  tuesday: null  # auto → pesca da content.topics
  ...
buffer:
  target_days: 7
  min_days: 3
platforms:
  instagram: {enabled: true, order: 1}
  tiktok: {enabled: true, order: 2}
  youtube: {enabled: false, order: 3}
```

## Componenti UI mancanti (da implementare)
1. **BlacklistEditor** — lista argomenti vietati (politica, religione, NSFW), modificabile
2. **DailyTopicEditor** — override argomento per giorno settimana nel calendario (vuoto = auto)
3. **Drag & drop tipi video sul calendario** — TechNews, Tutorial, BestOf assegnabili ai giorni
4. **Config.yaml sync** — topics/blacklist in BottomBar devono scrivere config.yaml via POST /config (ora sono solo stato React locale)

## Buffer strategy
Buffer 7 giorni sempre pieno. Buffer < 7 → accelera produzione. Buffer ≥ 7 → idle.
Questo copre anche i periodi di rate limit Claude Pro.

## Claude call budget giornaliero
- 1 call Sonnet per video → 5-7/giorno = 5-7 call
- ~1 call Sonnet/10 video per safety edge case
- 1 call Opus domenica (weekly review)
Totale: meno di 10 call/giorno, ampiamente sotto i rate limit Pro.
