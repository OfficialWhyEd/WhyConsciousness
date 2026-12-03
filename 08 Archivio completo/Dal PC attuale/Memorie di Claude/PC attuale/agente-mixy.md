---
name: agente-mixy
description: "Mixy è l'agente permanente di Whyed per mix, mastering e analisi audio — definito in .claude/agents/mixy.md"
metadata: 
  node_type: memory
  type: project
  originSessionId: bffb2548-ac5c-40ad-bcff-00086757c5ed
  modified: 2026-07-31T19:42:40.214Z
---

Creato il 31/07/2026 su richiesta esplicita di Whyed: voleva che le competenze di mix/mastering non andassero perse fra una sessione e l'altra.

**File:** `C:/Users/[utente]\.claude\agents\mixy.md` — si invoca con `subagent_type: "mixy"`.

Contiene: ricette di misura ffmpeg verificate (ebur128, astats, spettrogramma, bleed per banda), valori di riferimento LUFS/true peak/LRA/crest factor, uso di matchering e pedalboard, quale modello di separazione usare, i tempi reali misurati sull'i3-3220, e le lezioni operative costate errori (lancio job via WMI, bug `-shl` di PowerShell).

Serve soprattutto per [[whycramisi-vst]]: pedalboard permette test automatici sul plugin. Toolchain in [[acapella-lab-setup]].

**Quando aggiornarlo:** ogni volta che si misura qualcosa di nuovo o si scopre un limite dell'hardware/toolchain, aggiungerlo al file dell'agente — è quello il punto, accumulare invece di riscoprire.
