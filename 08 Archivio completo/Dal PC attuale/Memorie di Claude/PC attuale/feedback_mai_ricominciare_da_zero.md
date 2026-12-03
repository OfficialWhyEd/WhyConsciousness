---
name: feedback-mai-ricominciare-da-zero
description: "Regola assoluta di Edo — mai ricominciare da zero, costruire sempre in modo incrementale sopra il lavoro esistente"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: ad486fc6-1181-47c8-879c-dbff43cbfa27
  modified: 2026-07-19T03:33:47.445Z
---

Il "più grande errore" da non fare MAI, secondo Edo: **ricominciare da zero**. Bisogna sempre **costruire in avanti** sopra ciò che è già stato fatto e funziona, deployare sul lavoro esistente, mai smontare "interi castelli e ore di lavoro" tornando troppo indietro.

**Why:** Edo investe tempo e valore in ogni stato raggiunto (codice, design, deploy). Un reset distrugge quel valore, spreca ore e lo fa arrabbiare. Il progresso deve essere cumulativo.

**How to apply:** Lavora sempre incrementale su git (commit sopra commit, mai reset/rewrite distruttivi). Quando migliori qualcosa (es. redesign), parti dallo stato attuale del repo ed ELEVALO, non riscrivere da zero. Istruisci anche i subagent con "non ripartire da zero, leggi lo stato attuale e miglioralo". Il deploy va sempre sopra l'ultima versione buona e funzionante. Vale in particolare per [[project-whycasino]]. Collega a [[feedback-riusa-codice-esistente]].

**Estensione (Edo, 2026-07-19): NON ELIMINARE NIENTE, può servire in futuro.** Vale anche per il piccolo: script di verifica/screenshot, tentativi abbandonati (es. BikeModel.tsx col GLB low-poly), asset scartati, tooling temporaneo. Invece di cancellare → versiona nel repo (es. in `scripts/`) o sposta in una cartella di archivio. Il lavoro WIP di un agente morto si salva con un commit `wip:`, mai si scarta (fatto con la TourMap di designo su bikegreen: recuperata e poi integrata live).
