---
name: Progetto WhyPost
description: Sistema open source di content automation video — IG/TikTok/YT Shorts a costo zero con Claude Code headless
type: project
originSessionId: 69599de2-73e2-4c9e-a883-14bb3e34f80e
---
WhyPost è un sistema completo di content automation per video social, open source, costruito in ~/Documents/WhyPost/.

**Why:** Automatizzare produzione e pubblicazione di video short-form (IG Reels, TikTok, YT Shorts) a €0/mese extra — solo abbonamento Claude Pro già pagato.

**How to apply:** Quando si lavora su questo progetto, ricordare l'architettura multi-agent e la centralità della CHAT-AI in Mission Control.

## Stack
- Python 3.12 + SQLite + crontab (agenti)
- Claude Code Pro headless (`claude -p`) per script writing e review
- edge-tts (TTS gratuito, voci Microsoft)
- Pexels API + Pixabay (B-roll gratuito)
- whisper.cpp locale (captions)
- Remotion (render video) — 3 template: WhyMultiTemplate, WhyTutorialTemplate, WhyBestOfTemplate
- React + Vite su localhost:5173 (Mission Control web)
- Flask :5174 (bridge file-system per la UI)

## Agenti (tutti implementati con run())
MAIN · EXEL · SCRIPT · ASSET · CLACK · SAFETY · PUBLISHER · TELEMETRY · OPUS · MEMORY · CLACK_DIRECTOR · CLACK_RESEARCH · CALENDAR_AGENT · VIDEO_ANALYST · WEB_SEARCH

## Frontend — 7 pagine complete
Dashboard · QueuePage · CalendarPage · AgentsPage · MemoryPage · SettingsPage · ClackDirectorPage

## Roadmap — COMPLETATA AL 100%
- Sett 1: Infrastruttura base ✅
- Sett 1.5: Mission Control UI React ✅
- Sett 2: EXEL + SCRIPT ✅
- Sett 3: ASSET + Google Calendar ✅
- Sett 4: Remotion templates (3 template) ✅
- Sett 5: SAFETY + PUBLISHER IG ✅
- Sett 6: TikTok + YouTube Shorts + TELEMETRY ✅
- Sett 7: OPUS weekly review + MEMORY ✅

## Crontab — 10 job attivi
06:00→EXEL · 07:00→SCRIPT · 07:30→ASSET · 08:00→CLACK · 08:30→SAFETY · ogni15min→PUBLISHER · 22:00→TELEMETRY · Dom09:00→OPUS · Dom09:30→CLACK_RESEARCH · 10:00→CLACK_DIRECTOR

## Ultime modifiche (2026-05-23)
- BottomBar carica topics/blacklist da GET /api/config al mount (non più hardcoded)
- CalendarPage: dayTopics persiste a config.yaml via POST /api/config
- CalendarPage: dayTypes persiste a data/calendar_types.json via nuovo endpoint
- CalendarPage: drag & drop tipi video dalla legenda ai giorni
- app.py: aggiunti endpoint GET/POST /api/calendar-types
- config.yaml: aggiunto campo daily_topics (tutti i 7 giorni)
- Fix TypeScript: ClackDirectorPage, QueuePage, SettingsPage — build pulita

## PROSSIMO STEP — Design con le 5 skill
Il codice è completo e il build è pulito. La prossima sessione si inizia con le 5 skill UI in parallelo (Impeccable, Taste Skill, Awesome DESIGN.md, SkillUI, UI UX Pro Max) per il design audit e il polish visivo dell'intera app.

## Credenziali da collegare (unica cosa rimasta non-codice)
- IG_ACCESS_TOKEN + IG_ACCOUNT_ID → Meta Business Suite → System Users
- TT_ACCESS_TOKEN → TikTok Developer Portal → Sandbox
- PEXELS_API_KEY → pexels.com/api (gratuito)
- data/yt_credentials.json → Google Cloud Console (opzionale)

## File chiave
- Config: ~/Documents/WhyPost/config.yaml
- Server: ~/Documents/WhyPost/server/app.py (Flask :5174)
- Web: ~/Documents/WhyPost/web/src/
- Agenti: ~/Documents/WhyPost/agents/
