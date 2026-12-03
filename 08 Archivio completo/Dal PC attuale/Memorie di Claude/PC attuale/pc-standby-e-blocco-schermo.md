---
name: pc-standby-e-blocco-schermo
description: Il PC non deve mai andare in standby (Whyed lavora in controllo remoto); il blocco schermo invece lo configura lui
metadata: 
  node_type: memory
  type: feedback
  originSessionId: b2f6364c-1e10-4919-8360-3a2fb5b3d540
  modified: 2026-08-15T18:39:33.377Z
---

Whyed lavora spesso sul PC in **controllo remoto**: se il PC entra in sospensione la sessione cade. Il 15/08/2026 ho disattivato lo standby su tutti e tre gli schemi energetici (STANDBYIDLE, HIBERNATEIDLE e unattended sleep a 0, AC e DC). Prima era 30 minuti su AC.

Le impostazioni di **blocco schermo / screensaver / spegnimento monitor** le vuole personalizzare lui: non modificarle, al massimo aprigli le finestre (`ms-settings:powersleep` e `rundll32.exe shell32.dll,Control_RunDLL desk.cpl,,1`).

**Why:** il timeout di sospensione gli interrompe il lavoro da remoto, mentre lo screensaver è una preferenza estetica sua.

**How to apply:** se in futuro il PC torna a sospendersi (aggiornamenti Windows o cambio schema resettano i valori), ricontrolla con `powercfg /query SCHEME_CURRENT SUB_SLEEP` e rimetti 0 senza chiedere. Vedi anche [[preferenze-lavoro-whyed]].
