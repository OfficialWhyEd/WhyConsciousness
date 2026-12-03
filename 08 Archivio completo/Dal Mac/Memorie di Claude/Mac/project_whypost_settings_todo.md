---
name: WhyPost Settings — lavoro in sospeso
description: Cosa fare nella prossima sessione su SettingsPage e OAuth
type: project
originSessionId: 2104e55b-30c8-4d1c-ae05-4256eee720ce
---
Decisione presa: **token paste semplice** con guida step-by-step, NO App ID/Secret, NO OAuth popup per IG/TikTok.

**Why:** Meta/TikTok richiedono comunque credenziali developer, ma per uso personale è più semplice incollare il token direttamente (da Meta Business Suite → System User, o da Graph API Explorer). Non serve configurare redirect URI o OAuth flow.

## Cosa va ancora fatto in SettingsPage.tsx

Riscrivere `SettingsPage.tsx` con approccio semplice:

1. **PlatformCfg** — interfaccia semplificata:
   - `type: 'token' | 'google_oauth'`
   - `fields` per token paste
   - `steps: {text, link?}[]` per guida numerata con link cliccabili
   - NO `authMethod`, `oauthAppFields`, OAuth state, polling

2. **Instagram** — guide steps:
   - Step 1: Meta Business Suite → System Users → [link: business.facebook.com/settings/system-users]
   - Step 2: Genera token con permesso `instagram_content_publish`
   - Step 3: Copia Access Token e Account ID (numerico)
   - PLUS: bottone "Rileva Account ID automaticamente" dato il token

3. **TikTok** — guide steps:
   - Step 1: TikTok Developer Portal → App → [link: developers.tiktok.com]
   - Step 2: Products → Login Kit → Test User → ottieni Access Token
   - Step 3: Incolla token

4. **YouTube / GCal** — rimangono `google_oauth`:
   - Step 1: Google Cloud Console → APIs → [link] → Abilita API
   - Step 2: Credenziali → OAuth 2.0 Client ID → App desktop → Scarica JSON
   - Step 3: Salva come `data/yt_credentials.json`
   - Bottone "Apri cartella data/" + Bottone "Avvia autenticazione Google →" (solo se file esiste)

5. **Stile guida**: numbered steps con cerchietto colorato (colore platform), link inline `Apri →`

## Cosa va fatto in app.py

Cleanup + aggiunte:
- **RIMUOVERE**: `_oauth_state`, `import urllib.parse as _uparse`, routes IG/TikTok OAuth (`/api/oauth/instagram/start`, `/oauth/instagram/callback`, `/api/oauth/tiktok/start`, `/oauth/tiktok/callback`), `_oauth_html_ok`, `_oauth_html_fail`
- **TENERE**: `/api/oauth/youtube/start` e `/api/oauth/gcal/start` (Google usa InstalledAppFlow, sono necessari)
- **AGGIUNGERE**: `GET /api/credentials/ig-account-id?token=[RIMOSSO]
  - Chiama `graph.facebook.com/v20.0/me/accounts` per trovare le FB pages
  - Per ogni page cerca `instagram_business_account`
  - Fallback: `graph.instagram.com/me?fields=id,username`
  - Ritorna `{ok, account_id, username?}`

## Stato attuale dei file
- `SettingsPage.tsx` è già stato riscritto con OAuth flow (il rewrite va RIFATTO con l'approccio semplice)
- `app.py` ha i route OAuth IG/TikTok aggiunti (vanno rimossi)
- Tutto il resto del progetto è solido: publisher.py, clack_director.py, WeekPlanner con navigazione, ClackDirectorPage, tutti gli agenti

**How to apply:** All'inizio della prossima sessione su WhyPost Settings, leggere questo file per capire esattamente cosa fare.
