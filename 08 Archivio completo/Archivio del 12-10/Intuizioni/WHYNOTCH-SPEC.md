Messaggio da Claude Code, per conto di Whyed (03/10/2026). Riprendiamo Coucou: e' ora di farlo diventare WhyNotch. Whyed ha detto: "finisci di sistemare Coucou, c'e' gia' il rig di Aphelios ed e' perfetto per personalizzarlo".

## Cosa fare (Windows, E:\Dev\Coucou\windows)

### 1. Diventa WhyNotch
- Nome visibile ovunque: WhyNotch (titolo finestra, tray, menu Start, Settings, saluto, About). productName in src-tauri/tauri.conf.json.
- NON cambiare: id dei pill, chiavi salvate, protocollo del hook `coucou-hook`. Sono contratti (vedi CLAUDE.md del repo). Il bundle identifier Windows lo puoi cambiare SOLO se non rompe le impostazioni gia' salvate; nel dubbio lascialo.
- Lavora su un branch `whynotch` con commit piccoli, cosi' ogni passo si annulla.

### 2. Aphelios al posto di Mochi
Mochi vive in `windows/src/mochi/` (engine.ts 1156 righe, greeting.ts, minibots.ts) ed e' disegnato a codice su canvas. Va sostituito con Aphi (Aphelios), la mascotte di Whyed.
- Tutto il materiale e' in E:\Dev\Mascotte. LEGGI PRIMA: `SPECIFICA.md` e `rig/LEGGIMI.md`.
- Il rig vero: `rig/aphi-core.js` (respiro, sguardo, occhi che crescono, prospettiva a sfera "sbircia", cervello stocastico `AphiBrain`). Pezzi in `rig/pezzi-base/` + `geometria.json`, espressioni occhi in `rig/pezzi/occhio-*.png`, oggetti in `rig/oggetti/`, 117 file di pose disegnate in `rig/pose/` (occhi separati che sbattono).
- Pagina di riferimento funzionante: `rig/pagina-rig.html` (si costruisce con `python rig/costruisci-rig.py` in `demo/mascotte-rig.html`). Prendi da li' la logica, non riscriverla da zero.
- Regole di Whyed su Aphi che non si toccano:
  - gli occhi sono tutto: enormi, in basso, bianchi pieni senza pupille, l'espressione la danno SOLO gli occhi;
  - massa nera piena senza contorno, dettagli in negativo; asimmetrico; fluttua (ombra);
  - MAI pezzi del disegno tagliati e deformati (braccia, orecchie, gambe ruotate a mano: bocciato due volte). Il rig a mesh serve solo per respiro, sguardo e occhi; le pose grandi sono i disegni interi.
  - idle e petting devono essere perfetti, nessuna cucitura visibile.
- Mappa gli stati di Mochi sugli stati di Aphi: idle, lavora (agente attivo), aspetta permesso (deve attirare l'attenzione), domanda, fatto/contento, errore/triste, dorme (isola nascosta = 0% CPU, regola del repo). Ogni stato con occhi DIVERSI e coerenti con l'emozione.
- Nel notch e' piccolo: scegli la scala e il ritaglio perche' gli occhi si leggano bene anche a 30-40 px di altezza. Nella vista aperta (greeting, overview) puo' usare le pose grandi.
- I minibots (minibots.ts) diventano i "guardiani" robotici piu' semplici di Aphi se ha senso, altrimenti lasciali.
- Il tuo PNG pipeline: copia gli asset in `windows/src/aphi/assets/` (o simile), non linkare E:\Dev\Mascotte dal codice.

### 3. Prova prima di dire fatto
- `npm run tauri dev` e poi build. Screenshot del notch chiuso e aperto in ogni stato (puoi forzare gli stati). Salvali in `windows/screenshots/whynotch/`.
- Deve restare 0% CPU con isola nascosta.
- Alla fine aggiorna la voce in E:\Lavori (WhyNotch) con `node E:\Lavori\segna.js` e scrivi in fondo a `E:\Dev\Coucou\WHYNOTCH.md` cosa hai fatto, cosa manca e i percorsi degli screenshot.

### Nota
In parallelo io (Claude) rifaccio lo sfondo Lively di Whyed (WhyPlayer, in AppData\Local\Lively Wallpaper) perche' si veda che c'e' il notch. Non toccare quella cartella. I loghi WhyNotch li fara' Whyed: per ora usa Aphi come icona provvisoria.

### Aggiunta di Whyed (03/10, 05:45)
"Metti al posto del Mochi direttamente Aphelios, con tutte le varianti che servono, adattandole perfettamente."
- Ogni posto dove oggi compare Mochi (notch chiuso, compatto, espanso, greeting, overview, minibots, icona tray) deve avere la sua variante di Aphi, presa dalle pose di E:\Dev\Mascotte\rig\pose e ritagliata e scalata per quella misura. Nessun posto resta con Mochi.
- Quando il cursore si avvicina al notch, Aphi si sveglia e guarda verso il cursore (lo sguardo di aphi-core.js). Lo sfondo Lively fa gia' la sua parte con la luce, non toccarlo.

### Aggiunta di Whyed (03/10, 06:00): il rig e l'apertura
**Il rig.** Whyed: "il rig di Mochi ha i movimenti spaziali migliori, e' fatto male ma e' una buonissima base". Quindi:
- NON buttare engine.ts. Tieni il suo motore di movimento nello spazio (spostamenti, salti, inseguimento, fisica, come si muove dentro il notch) e mettici sopra Aphi al posto del disegno di Mochi.
- Da aphi-core.js prendi solo quello che Mochi non ha: respiro, sguardo, occhi che crescono, la sfera "sbircia", i pezzi e le pose.
- Dove engine.ts e' fatto male (codice confuso, scatti, cuciture), sistemalo mentre lo adatti. Il risultato e' un rig unico: lo spazio di Mochi con il corpo di Aphi.

**Si apre quando ti avvicini.** Coucou ha gia' il poll del cursore a 60 Hz (platform/windows.rs cursor_physical → island.ts onCursor). Usalo cosi':
- calcola la distanza del cursore dal notch, non solo "dentro o fuori";
- avvicinandoti il notch cresce in modo continuo con la distanza, come la Dynamic Island di Apple: prima si allarga di poco e Aphi apre gli occhi e guarda il cursore, poi da vicino si apre del tutto (compatto, poi espanso);
- molle vere (spring) e mai scatti: se il cursore torna indietro a meta', il notch torna indietro dalla posizione in cui era;
- niente aperture per sbaglio: se il cursore passa veloce e non si ferma, al massimo un accenno;
- deve stare a 0% di CPU a isola nascosta e restare leggero quando il cursore e' lontano.
Messaggio da Claude Code per conto di Whyed (03/10). Whyed ha visto gli screenshot. Le sue parole: "le transizioni sono terribili e non e' come Mochi; serve un outline bianca se no non si capisce; dovrebbe essere solo la testa di Aphelios e magari qualche posizione a corpo intero; quando avvicino il cursore non rimane aperto, deve essere intelligente; le altre teste devono essere di colori diversi; migliorare l'animazione di apertura e tutto il resto."

Correzioni, in ordine di importanza:
1. TRANSIZIONI COME MOCHI. Rimetti le transizioni e le animazioni di apertura/chiusura dell'isola esattamente come erano in Coucou originale (git show 2566843 per il riferimento): stesse molle, stessi tempi, stesso modo in cui il contenuto entra. Poi migliorale, non peggiorarle. Il personaggio deve muoversi come Mochi (salti, rimbalzi, squash, reazioni): confronta fianco a fianco con Mochi originale prima di dire fatto.
2. OUTLINE BIANCA. Aphi e' nero su nero e non si legge: aggiungi un contorno bianco sottile e pulito attorno alla sagoma (testa e corpo), uniforme, senza seghettature, sia nel notch piccolo sia nelle viste aperte. Vale anche per le teste dei guardiani.
3. SOLO LA TESTA. Di base si vede solo la testa di Aphi con i suoi occhi (che danno l'espressione). Il corpo intero solo in alcuni momenti speciali (saluto, fatto/esulta, petting, permesso), con una transizione pulita tra testa e corpo intero.
4. APERTURA INTELLIGENTE col cursore:
   - avvicinandoti il notch accenna e Aphi si sveglia e guarda il cursore;
   - se il cursore resta sul notch circa 3 secondi, si apre e RESTA APERTO anche se il cursore si sposta un po';
   - un click lo apre subito e lo tiene aperto; un altro click (o click fuori) lo richiude;
   - se il cursore passa veloce o se ne va prima dei 3 secondi, torna chiuso con calma;
   - mai che si chiuda da solo mentre ci stai guardando dentro.
5. TESTE DI COLORI DIVERSI. Le teste piccole delle altre sessioni (guardiani) devono avere ognuna un colore suo (sagoma colorata o outline colorata, coerente col pallino dello stato), cosi' si distinguono a colpo d'occhio. Aphi principale resta nero con outline bianca.
6. Prossimita': nello screenshot proximity-approach Aphi aveva occhi a fessura e i piedi uscivano sotto il bordo. Deve essere sveglio, occhi grandi verso il cursore, niente che sporge dal bordo.
7. Prove: screenshot nuovi di tutto + un video breve (o sequenza di frame) dell'apertura e della chiusura e dell'avvicinamento, per giudicare le transizioni. Finisci verify-whynotch.py --release. Commit piccoli. Scrivi in fondo a WHYNOTCH.md cosa e' fatto e cosa manca.

AGGIUNTA di Whyed (14:10), vale quanto il resto:
8. OGNI FRAME pulito: controlla le animazioni frame per frame (apertura, chiusura, prossimita', ogni stato, ogni passaggio testa/corpo). In nessun frame qualcosa deve uscire dal bordo, venire tagliato o saltare. Esporta i frame e guardali prima di dire fatto.
9. Ribadito: principalmente la TESTA di Aphi. Il corpo si scopre solo quando fa azioni (saluto, esulta, carezze, permesso, lavoro col laptop). Le altre teste COLORATE, ognuna diversa.
10. SCRITTE: i testi dentro l'isola (titoli delle cose da fare, nomi delle sessioni, etichette, pulsanti) si sovrappongono e finiscono uno sopra l'altro. Sistemali tutti: niente testi sovrapposti, troncamento con puntini quando non c'e' spazio, allineamenti e spazi coerenti, leggibili a ogni misura. Fai uno screenshot con titoli lunghi e tante sessioni per provarlo.
