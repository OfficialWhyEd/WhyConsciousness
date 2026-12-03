---
name: deploy-entro-90
description: "Regola di Edo (2026-07-20): ogni modifica va deployata su Vercel PRIMA che la finestra usage arrivi al 90%, così vede sempre il lavoro svolto."
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9cac870b-5194-4b90-8ac5-11af01ec75db
  modified: 2026-07-19T22:51:56.655Z
---

Edo (2026-07-20, bikegreen): «quello che è stato modificato ogni volta alla fine entro il 90% deve essere pushato anche su vercel così vedo il lavoro svolto».

**Why:** il lavoro solo-locale per lui è invisibile ([[regole-neurodivergenza]]: mostra, non dire "fatto"). Se la finestra si esaurisce prima del deploy, resta col dubbio che non sia successo niente.

**How to apply:** trattare il 90% della finestra 5h come deadline di deploy, non di lavoro: fermare le modifiche abbastanza presto da avere il margine per build + `vercel --prod` + riaggancio alias ([[bikegreen-url]]: dopo OGNI deploy riagganciare bikegreen-reimagined.vercel.app a mano e rimuovere doppioni — app-five-gold-58 tende a riapparire da solo). Il deploy costa pochi token: mai rimandarlo "a dopo il reset".
