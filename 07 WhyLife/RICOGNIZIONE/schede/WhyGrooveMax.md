# WhyGrooveMax
Stato: IMPLEMENTATO MA NON VERIFICATO (parte motore verificata su audio, uso dal vivo mai provato) — prova: TESTS.md dichiara misure su wav in modalita non realtime (clock, kick/snare/hat, loop, shaper, melodia 525 Hz). Tap, PANIC, ingresso audio e MIDI reali, preset, tutorial in Max vero sono ancora "DA PROVARE". Non ho aperto Max ne rifatto i test.

1. Identita: patch Max 9 (Cycling '74) con motto "ONE STRING. ONE NOTE. ONE ENTIRE SONG." Chitarra, piano, MIDI o audio diventano il seme di un brano: batteria sintetizzata, cattura loop, effetti stile Beatmasher, melodie, curve tipo ShaperBox e un piccolo "cervello" che impara. [dichiarato README, letto]

2. Dove sta
- E:\Dev\WhyGrooveMax-Engine: 36 file circa (patch, 5 script js, tools, loghi, test). Cartella MODULES vuota [visto]. Dentro tools c'e wgm-out.wav da 17,6 MB (audio di collaudo generato dal motore).
- E:\Dev\WhyGrooveMax-Pacchetto: 18 file. Contiene la copia pulita da consegnare, un .bat di avvio, un collegamento .lnk, due zip da circa 3 MB (data 17/10) e LEGGIMI.txt [visto].
- Git: solo Engine ha .git. 1 commit, 1b8bf6a del 20/10/2026 "Primo salvataggio locale". Nessun remote, nessuna modifica in sospeso [visto]. Pacchetto non e un repo.
- GitHub: nessuna repo con "groove" nell'elenco dell'account [visto con gh]. Quindi solo locale.
- Mac e backup Windows: non cercati.
- Memoria: progetto citato in indice agenti (schede batch) e in progetto-whyscreen-video-registrati-01-11.md, che dice che un video del progetto e stato fatto con OpenScreen "venuto bene" [dichiarato].

3. Perche e nato: richiesta di Whyed il 15/10 per un amico, consegna prevista 16/10/2026. Voleva qualcosa di professionale, facile per chiunque, "certificato Why", con spazio anche a melodie e giochi tipo ShaperBox. [dichiarato nelle sessioni]

4. Problema che risolve: un musicista con uno strumento vero costruisce un brano a mano senza scrivere pattern. Tutto resta a tempo su un solo clock.

5. Funzioni reali
- [visto nei file] Generatore tools/build.js (62 KB) che crea la patch, circa 231 oggetti. Script gm_brain, gm_loop, gm_melody, gm_tempo, gm_keyboard.
- [dichiarato README, non provato in Max] Clock unico 16 step, tap tempo, batteria in gen~, sequencer, cattura 1/2/4 battute, slice, stutter, reverse, gate, arpeggiatore, shaper a 16 step, cervello SIMPLE o LEARN con LIKE/DISLIKE, preset, tutorial in 5 passi, tastiera del computer, meter, spettro.

6. Tecnologie: Max 9 con oggetti nativi (gen~, phasor~, groove~, buffer~), JavaScript dentro Max, Node per generare e simulare, MaxRT per i collaudi. Nessun pacchetto esterno.

7. Test e risultati [visto TESTS.md]
- Verificati su wav: battuta a 120 bpm = 2,000 s, kick/snare/hat allineati, loop periodico, slice, stutter, reverse, gate, melodia nota 60 a 525 Hz (atteso 523), shaper MELODY/LOOP/BOTH.
- Verificati con screenshot MaxRT: layout, menu, tutorial BACK/NEXT.
- Da provare: tap, PANIC, meter, ingresso e MIDI reali, kslider, preset, cervello dentro Max, suono con audio vero. Il testo stesso dice che il layout "non e mai stato visto" nel vero Max (poi corretto con screenshot di MaxRT).

8. Cosa funziona / cosa no
- Funziona sul motore audio, in prova offline.
- Non provato con chitarra, MIDI e audio live. Playhead e spettro in movimento mai visti.
- Grafica finale WhyMotion e designo: in attesa. Tutorial animato: da fare.
- La patch richiede Max 9 a pagamento (o Max for Live dentro Ableton, il .bat cerca MaxRT di Live).

9. Maturita: 3 su 5. Motore misurato e pacchetto pronto da dare, ma mai provato in uso reale e senza grafica finale.

10. Competenze: audio DSP con gen~, generazione automatica di patch, collaudo offline con misure, UX per musicisti, packaging con avvio automatico e README onesto.

11. Personalizzabile per altri: si. Il generatore build.js permette di cambiare moduli, nomi, loghi e layout. Ogni controllo ha nome gm_* stabile.

12. Settori: produzione musicale, performance dal vivo, didattica, chitarristi e pianisti che non usano la DAW.

13. Problemi aziendali: poco aziendale. Per studi e scuole: improvvisare con un seme e tenere i layer a tempo.

14. Lavoro mancante prima di un cliente
- Prova in Max vero con strumento, audio e MIDI reali (elenco DA PROVARE).
- Grafica finale e tutorial animato.
- Decidere che file vendere: la patch non fa girare nulla senza Max installato.
- Verificare le licenze del seme del cervello e di ogni idea esterna prima di venderlo (vedi sotto).
- Mettere una licenza per l'uso e un backup su GitHub privato. Oggi esiste una sola copia in locale.

15. Potenziale commerciale: basso come prodotto a se, medio come dimostrazione [ipotesi]. Il pubblico e di nicchia (utenti Max o Max for Live) e non e un VST. Utile come portfolio e come base di idee per WhyCremisi (clock unico, shaper, cervello che impara). Come pacchetto per Ableton Live Suite e plausibile, ma serve il suo test in Live.

16. Assistenza: correzioni dopo i primi test, aggiornamenti per nuove versioni Max, supporto d'uso al cliente. Lavoro contenuto.

Rischi
- Diritti: nessun sample di terzi nel pacchetto. La batteria e sintetizzata e il suono e generato (visto: nessun file audio nel pacchetto zip, solo wav di collaudo in Engine/tools) [visto elenco].
- Licenze: il README cita dataset e modelli solo come idee, "nessun codice copiato". Groove MIDI Dataset e E-GMD sono CC BY 4.0 (da citare). MIDI-GPT e GigaMIDI sono NC e sono esclusi. Stutter, bonk~ e vb.aubio~ non usati per licenza non verificata [dichiarato README].
- Chiavi: cercato pattern chiave, token e segreto nei file di testo, nessuna trovata [visto].
- Marchi: nel progetto compaiono nomi di plugin di terzi (Gross Beat, MRhythmizer, ShaperBox, Kickstart) come riferimenti. Va bene come ispirazione, non nel testo di vendita.
- Un wav da 17,6 MB e due zip da 3 MB sono duplicati: spazio, non rischio.

Fonti lette: ISTRUZIONI-SCHEDA, scheda wavescheck, README, SPEC, STATO-CLAUDE, TESTS, AVVIO, CLAUDE_BUILD_SPEC, LEGGIMI.txt, .bat, elenco file, git log, indice agenti (batch-03), memoria progetto-whyscreen.
Fonti non accessibili o non aperte: patch .maxpat (solo dimensione), codice dei js, build.js, zip (solo elenco), audio, backup Mac e vecchio Windows, piano in .claude/plans.
Licenze e dipendenze: nessuna licenza propria nella repo. Serve Max 9 (Cycling '74) o Max for Live.
Relazioni con altri progetti Why: WhyCremisi (idee di shaper e cervello), WhyMotion e designo (grafica e tutorial in attesa), OpenScreen (video fatto), WhyMixy (mix e collaudi audio).
