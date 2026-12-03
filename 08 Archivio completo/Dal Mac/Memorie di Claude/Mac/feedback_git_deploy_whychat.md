---
name: feedback-git-deploy-whychat
description: "Igiene git e verifica deploy su WhyChat (GitHub Pages) — niente git add -A, build completa, controlla che il deploy sia verde"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: ba71033c-9ff6-4926-8c5c-b4d23f95ca04
---

Su **WhyChat** (e progetti con deploy CI tipo GitHub Pages):

- **MAI `git add -A`.** Ha causato due danni reali: (1) ha trascinato dentro i file di test di Antigravity (`*.test.ts`) con errori TS che rompevano `tsc -b` → 4 deploy Pages falliti in silenzio, sito fermo 4 commit indietro; (2) ha quasi pushato `SESSIONE_PRECEDENTE_MESSAGGI.md` con le API key di Edoardo in chiaro (bloccato da secret-scanning). Committare SOLO i file toccati, per nome.
- **Verifica build come la CI**, non con scorciatoie: il build CI è `npm run build` (= `tsc -b && vite build`). Usare `vite build` da solo SALTA il typecheck e nasconde i fallimenti. Sempre `npm run build`.
- **Dopo ogni push, controlla che il deploy sia VERDE** prima di dire "fatto": `gh run list --limit 1` / `gh run watch <id> --exit-status`. Un push andato a buon fine NON significa sito aggiornato.
- **Verificare il sito live davvero**: `curl` dell'index → hash del bundle JS → `grep` di una stringa nuova nel bundle, per confermare che le modifiche sono online.

**Why:** Edoardo non vedeva alcuna differenza sul sito ed era convinto (giustamente) che non funzionasse nulla — perché i deploy fallivano e io dicevo "fatto" senza controllare. Erodeva fiducia.

**How to apply:** add per file specifici → `npm run build` completo → push → `gh run watch` verde → (se serve) curl+grep del bundle live → solo allora "fatto". Vedi [[project-whychat]].
