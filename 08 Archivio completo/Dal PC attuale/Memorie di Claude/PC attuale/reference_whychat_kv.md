---
name: reference-whychat-kv
description: Come entrare e leggere il KV di WhyChat (memoria utenti) da dashboard e CLI
metadata: 
  node_type: memory
  type: reference
  originSessionId: 8a82b838-78c6-4501-a417-53807ea8be1f
---

Il KV di WhyChat (memoria/identità utenti, log conversazioni, sogni) è il namespace Cloudflare **MEMORY**.
- **Account Cloudflare:** [EMAIL-OSCURATA] · Account ID `[CHIAVE RIMOSSA]`
- **Namespace ID:** `[CHIAVE RIMOSSA]`

## Aprirlo dalla DASHBOARD (PC o telefono, da browser)
1. Vai su **dash.cloudflare.com** e fai login ([EMAIL-OSCURATA]).
2. Menu a sinistra → **Storage & Databases** → **KV** (NON dentro il Worker — è una sezione a parte; è questo il motivo per cui non lo trovavi).
3. Clicca il namespace **MEMORY** → vedi tutte le chiavi → clicca una chiave per leggere il valore.
- Link diretto: `https://dash.cloudflare.com/[CHIAVE RIMOSSA]/workers/kv/namespaces`

## Da CLI (dal Mac, nella cartella WhyChat)
- Lista chiavi: `npx wrangler kv key list --namespace-id [CHIAVE RIMOSSA]`
- Leggi un valore: `npx wrangler kv key get "mem:n:edotest" --namespace-id [CHIAVE RIMOSSA]`
- (in questa versione di wrangler NON usare `--remote`: lista già il KV reale)

## Struttura delle chiavi
- `mem:n:<nome>` — memoria di un utente che ha dato il nome (condivisa cross-device). Es. `{"name","notes":[...],"count","lastSeen"}`
- `mem:v:<visitorId>` — memoria di un utente anonimo (per dispositivo)
- `log:<timestamp>:<id>` — log dei turni di conversazione

Collegato a [[project-whychat]].
