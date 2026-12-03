---
name: haiku-loop-pattern
description: "Pattern validato da Edo (2026-07-04): Haiku in loop con spec millimetrica + guardia usage = esecutore forte ed economico per contenuto ripetibile. Conferma della cascata di costo WhyMail."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: c66e4541-60c1-4bcc-bd4c-707692805732
  modified: 2026-07-19T22:48:39.311Z
---

Edo ha rivisto l'output dell'Ammo Pack fatto da Haiku in loop (2026-07-03, commit `ba7fa6e` di WhyMail) e l'ha promosso: "le idee erano buone, l'ho sottovalutato — è come un agente più forte se orchestrato".

**Why:** Haiku orchestrato rende quasi come un modello grande quando: (1) spec millimetrica scritta a monte dal modello grande, (2) lavoro a pezzi piccoli e committabili, (3) contenuto revisionabile (testo/pitch), non decisioni architetturali, (4) guardia integrata che controlla l'usage dopo ogni pezzo e si ferma da sola (ieri al 93%). L'orchestrazione non lo rende più intelligente: gli toglie le occasioni di sbagliare.

**How to apply:** usare Haiku-in-loop come strumento standard per contenuto ripetibile con spec chiusa (snippet, varianti, dati finti, docs); il modello grande decide la spec e revisiona a campione. NON usarlo per compiti con ambiguità/trade-off/gusto: lì produce slop plausibile e la guardia token non basta, serve review. È la conferma empirica della cascata di costo di [[project-whymail]] ([[passaggio-consegne-fable]], punto Token Guardian).

**Controesempio (2026-07-20, bikegreen):** l'agente designo su **Sonnet** NON è economico — ha bruciato ~38 punti di finestra 5h (48%→86%) in ~25 min (231k token, 143 tool call), perché designo carica 10 skill + verifiche pesanti (build, puppeteer, screenshot) a ogni passo, e i subagent consumano la STESSA quota del piano. "Modello economico" ≠ costo basso se l'agente è pesante di contesto. Sul piano Max il pattern regge solo con Haiku + spec ultra-chiusa e agente leggero, oppure esecuzione diretta a piccoli morsi. Prima di lanciare un agente: stimare (peso agente × modello), non solo il modello.
