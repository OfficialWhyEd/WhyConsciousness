---
name: mascotte-pose-e-animazione
description: Progetto personale parcheggiato il 25/08/2026 - generare altre pose della stessa mascotte e animarle come ha fatto Ollama
metadata: 
  node_type: memory
  type: project
  originSessionId: 29d624db-0632-4ac2-8a3f-4225ef7f1e4c
  modified: 2026-08-25T18:16:35.553Z
---

Progetto **personale di Whyed**, non per Tony, parcheggiato da lui stesso il 25/08/2026: "per Tony serve il programmino, per me personale proviamo a fare animazioni".

**L'obiettivo:** prendere una mascotte gia' approvata, generarne **altre pose identiche al personaggio**, e poi animarla.

**Il riferimento e' Ollama.** Hanno pubblicato su Instagram tutto il processo di come hanno creato e animato il loro logo. Da guardare prima di partire: e' esattamente il risultato che vuole.

**Il pezzo gia' fatto:** la mascotte di TonyHelper, generata con Gemini il 25/08/2026.
- `E:\Dev\TonyHelper\mascotte.jpg` - originale 1024x1024, fondo verde
- `E:\Dev\TonyHelper\mascotte_trasparente.png` - senza sfondo, ritagliata per soglia sul colore di fondo
- `E:\Dev\TonyHelper\TonyHelper.ico` e `.png` - versione squircle

**Cose gia' decise:**
- serve anche la **versione senza sfondo**, non solo quella sul pieno
- le pose vanno generate **identiche come personaggio**, cambia solo la posa
- il metodo di generazione e' quello di [[generare-immagini-gemini-browser]]
- lo stile e' [[stile-visivo-giapponese-minimale]] e il riferimento per le icone e' [[riferimento-katya-ktnr23]]

**Nota tecnica:** con pose in PNG separate l'animazione si fa in SVG o CSS a sprite, gira ovunque e pesa pochissimo. Da valutare quando si riprende.
