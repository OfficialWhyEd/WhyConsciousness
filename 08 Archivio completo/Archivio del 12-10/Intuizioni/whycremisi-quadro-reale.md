---
name: whycremisi-quadro-reale
description: "WhyCremisi: divario fra la specifica e il codice. Cosa è dichiarato funzionante ma non lo è. Da leggere PRIMA di toccare il progetto."
metadata: 
  node_type: memory
  type: project
  originSessionId: 196fe275-b124-4581-a2cb-e498cd42016d
  modified: 2026-08-04T15:03:32.694Z
---

Audit completo del 04/08/2026, documento nel repo: `Documentazione/AUDIT.md`. Per la visione vedi [[whycremisi-obiettivi]], per lo stato tecnico [[whycremisi-vst]].

**Perché esiste questa nota:** WhyCremisi ha una specifica completa — 16 paper in `Research/inglese/markdown/`, più `Documentazione/` (ARCHITECTURE, ROADMAP con 100 step, STATUS, TODO). **Vanno letti prima di lavorare, non riassunti a memoria.** Whyed si è arrabbiato, con ragione, perché avevo proposto lavoro senza avere il quadro.

**Il difetto strutturale — 12 strumenti AI su 17 non fanno nulla.** In `OscBridge.cpp` l'esecutore dei tool usa una lambda `sendDawCmd` che fa `wsServer->broadcast({type:"daw.command"})`. La UI quel tipo lo *invia* soltanto, non lo ascolta: il messaggio non arriva a nessuno. Il gestore vero è `dispatchDawCommand()`, che l'esecutore non chiama mai. Tutti i tool `daw.*` (transport, track, plugin, marker) rispondono comunque `success = true` con una frase di conferma, **quindi il modello ragiona su premesse false e dice all'utente di aver fatto cose mai avvenute**. Vivi solo i 5 tool `dsp.*` e `mix.analyze`, che toccano il DSP interno. Riparazione: far chiamare a `sendDawCmd` direttamente `dispatchDawCommand`.

**Controllo plugin di terze parti: 0%.** È la promessa centrale (Paper 03, ★★★★★) e non c'è nulla: zero `AudioPluginFormatManager`/`KnownPluginList` in tutto `src/`, nessun `plugin-database.json`, `ParameterMapper` sono 96 righe che mappano i widget della propria UI. **I due piani non concordano:** il Paper 06 lo mette in Fase Beta (subito), la ROADMAP allo step 97/100 (in fondo). Va deciso quale vale.

**Memoria: 2 livelli su 5, e nel posto sbagliato.** `AgentUser` ha 4 campi (nome, pronomi, fuso, note) invece del profilo della specifica (generi, plugin preferiti per ruolo, target LUFS, tassi di accettazione). Nessun ciclo di apprendimento. E `AgentWorkspace` è salvato in `getStateInformation()`, cioè **dentro il file di progetto della DAW**: memoria per-progetto, non per-utente — l'opposto di "ricorda ogni sessione".

**Altri comandi nel vuoto:** `setParameter` (le manopole e i cursori mandano `daw.command/setParameter`, il plugin ascolta `widget.valueChange` — sistema widget scollegato da entrambi i lati), `softClip`, `hardClip`.

**La regola da applicare sempre, che Whyed ha imposto di fatto:** se un numero non viene da una misura, o un pulsante da un'azione reale, non deve esistere. Un pannello vuoto è informazione, uno che inventa è un danno. Resta da togliere il finto spettro in `App.jsx:1939` (`Math.sin(Date.now())` come fallback).

**macOS:** nulla è andato perso. `heartbroken-claude`, `heartbroken` e `aura` hanno zero commit fuori da `master` (verificato). La sensazione che "su Mac ci fosse di più" è fondata ma diversa: **lì la Fase Alpha era completa e collaudata**, mentre su Windows fino al 01/08/2026 il plugin non compilava, e dentro un DAW su Windows non è ancora mai stato provato. 215 commit dal 09/04/2026.

**Priorità che ne discende:** 1) far arrivare i comandi AI alla DAW; 2) nessun `success` senza conferma reale; 3) collegare i widget; 4) memoria fuori dal file di progetto; 5) decidere quando fare il controllo dei plugin esterni; 6) provare in un DAW su Windows.
