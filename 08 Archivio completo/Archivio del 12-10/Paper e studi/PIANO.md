# Piano di lavoro: la storia di WhyEd

Chiesto da Whyed il 15/09/2026: *"un grandissimo paper biografico di chi sono, cosa faccio, tutto
quello che abbiamo fatto e costruito: leggere ogni singola sessione in ordine cronologico e creare
una history di tutto, ogni singolo passaggio dall'inizio"*. Google AI Studio (inizio 2025) escluso
per sua scelta. L'inizio e' OpenClaw, 18 marzo 2026.

## Fonti
- `1 FONTI/prompt-YYYY-MM.md`: tutto quello che ha scritto lui, mese per mese, per sessione.
  Estratti con `4 MATERIALE/estrai-prompt.py` dal corpus di Codex
  (`C:/Users/[utente]\Documents\Codex\analisi-claude-2026-09-14\corpus.sqlite`, 39.824 testi).
  Prefisso `OC` = OpenClaw, `H` = solo history (la risposta e' andata persa).
- Il rapporto di Codex (13 pagine): `...\analisi-claude-2026-09-14\RAPPORTO-CRONOLOGICO.md`.
- Le memorie di Claude: `C:/Users/[utente]\.claude\projects\C--Users-Whyed\memory\` (190 file).
- Copertura verificata il 15/09: Windows 124/124, Mac 635/635, OpenClaw 92/92. Buchi non
  recuperabili: Mac 10/05-27/07 (120 sessioni, solo i prompt), Windows 29/07-25/08 (65 sessioni,
  solo i prompt), per la cancellazione automatica a 30 giorni di Claude Code (ora spenta).

## Metodo
1. Leggere un mese per volta, per intero.
2. Scrivere il capitolo in `2 CAPITOLI/NN-YYYY-MM.md`: cosa e' successo, cosa e' stato costruito,
   cosa ha detto lui (citazioni brevi), cosa si e' perso o rotto, cosa cambia nel modo di lavorare.
3. Alla fine: `3 PAPER/STORIA-DI-WHYED.md` (+ html + pdf), con l'indice dei progetti e delle regole.

## Stato
- [x] 2026-03 OpenClaw, l'inizio: capitolo scritto (01-2026-03.md), dossier letto tutto
- [x] 2026-04 OpenClaw multi-agente, WhyCremisi, 11/04 primo Claude: capitolo scritto (02-2026-04.md)
- [x] 2026-05 Mac, Claude Code: capitolo scritto (03-2026-05.md); 184 sessioni WhyEmuGBA automatiche caratterizzate in blocco
- [x] 2026-06 Mac: capitolo scritto (04-2026-06.md); WhyJarv, paper WhyAnalysis, repo pubbliche, Stanza Zero, WavesCheck, WhyChat
- [x] 2026-07: capitolo scritto (05-2026-07.md); 151 sessioni WhyMail automatiche e 23 observer claude-mem caratterizzate in blocco
- [x] 2026-08: capitolo scritto (06-2026-08.md); 82 sessioni, tutte lette
- [x] 2026-09: capitolo scritto (07-2026-09.md); 38 sessioni, tutte lette, fino al 15/09
- [x] Assemblaggio e PDF: 3 PAPER/WHYED-ECOSYSTEM-2026 .md .html .pdf (76 pagine), mandati a lui il 15/09 alle 18:10. Per rifare: python "4 MATERIALE/fai-html.py" poi Chrome headless --print-to-pdf
- [x] FATTO 15/09 18:20: ascoltato (trascrizione in 4 MATERIALE/podcast-notebooklm-trascrizione.txt, 9 min). Non parla di lui: e' una recensione del rapporto di Codex. ALLA FINE: ascoltare C:/Users/[utente]\Downloads\Memoria_narrativa_e_stato_operativo_dell_IA.m4a (podcast NotebookLM sul materiale vecchio, lui dice che non hanno capito niente) e dirgli cosa manca rispetto al paper
- TITOLO DECISO DA LUI IL 15/09: il paper si chiama **WhyEd Ecosystem 2026**, non "La storia di WhyEd" ("io sono molto di piu"). File finale: 3 PAPER/WHYED-ECOSYSTEM-2026.md (+ html + pdf)
