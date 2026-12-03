# WhyZen
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: codice presente e coerente (server, archivio SQLite, cervello, web), nessun test nella cartella, server non avviato da me. Fermo dal 28/08/2026.

1. Identita: scrivania personale locale per i soldi di Whyed: entrate, uscite, obiettivi a cascata, lavori attesi, salute del PC. Si apre nel browser su localhost:4174. [visto nel codice, dichiarato in README e PRODUCT]

2. Dove sta
- E:\Dev\WhyZen: 37 file fuori da .git (la richiesta ne indicava 74, forse contando .git), circa 13 MB (mascotte e icona pesano di piu). Git locale, 6 commit, tutti del 28/08/2026. Ultimo: "Rifatto l'aspetto: registro a inchiostro invece del cruscotto". Albero pulito [visto].
- GitHub: OfficialWhyEd/WhyZen, PRIVATA, nessuna licenza, ultimo push 24/09/2026 [visto con gh]. Il file PIANO-COMPLETO-20-10 dice "senza remote": e superato, il remote esiste.
- Backup vecchio E:\05 BACKUP\BACKUP WHYED da C\Dev\WhyZen: stessi file. diff -rq (escluso dati e .git) senza differenze [visto]. La cartella dati del backup non e stata confrontata.
- Mac: non cercato.
- dati/: whyzen.db (48 KB), whyzen.db-shm (32 KB), whyzen.db-wal (24 KB), whyzen.json.migrato (1,6 KB). NON letti. Esclusi da git (.gitignore) [visto]. Contengono quasi certamente i suoi movimenti personali.

3. Perche e nato: 28/08/2026 Whyed ha chiesto un "piccolo os su browser" per controllare entrate e uscite. Nome scelto: WhyZen (alternativa WhyFinance). Contesto: GTA 6 e PS5, soldi che arrivano a blocchi dai lavori musicali [dichiarato in memoria whyzen-finanze, aperta].

4. Problema: sapere quanto ha adesso, quanto gli devono, quanto manca agli obiettivi, senza stipendio fisso.

5. Funzioni reali [visto nel codice e nei file]
- Fatti nella forma {data, valore, etichetta, fonte}: un blocco qualsiasi funziona su una fonte qualsiasi.
- Blocchi componibili con vista salvata (saldo, andamento, ripartizione, elenco, obiettivi, lavori, scadenze, PC).
- Obiettivi a cascata: lo stesso saldo non copre due cose.
- Import CSV estratto conto con riconoscimento colonne e doppio formato numeri (codice in server.js, letto in parte).
- Misure PC (RAM, dischi C ed E) una all'ora.
- Cervello: scrivi una frase, la CLI di Claude Code in modalita headless la trasforma in movimento, obiettivo o lavoro (schema JSON, nessuna API key nel codice) [visto in cervello.js].
- Mascotte: moneta con occhi grandi, marchio dell'app.
- Non esiste: collegamento banca PSD2, terminale vero, connettori Gmail/Discord/GitHub, blocchi creati al volo [dichiarato nel README come mancanti].

6. Tecnologie: Node 22 o piu, nessuna libreria npm, SQLite (modulo integrato, ipotesi node:sqlite: non verificato), HTML/CSS/JS puri, canvas a mano per i grafici, Claude Code CLI come cervello. Font Shippori Mincho e Zen Kaku Gothic (dichiarati in DESIGN, probabile caricamento da Google Fonts: non verificato).

7. Test e risultati: nessun file di test. Nessuna prova di esecuzione trovata. Server non avviato (vietato).

8. Cosa funziona / no
- Dichiarato funzionante: fase 1 (README) e SQLite + cervello (commit).
- Non verificato: tutto a runtime.
- Il README e vecchio: dice "nessun database" e dati in whyzen.json, ma dal commit 87733f8 usa SQLite. Nel README non c e il cervello.
- Dipendenza nascosta: il cervello richiede la CLI Claude installata e l abbonamento. Per un cliente non e utilizzabile cosi.

9. Maturita: 2 su 5. Un solo giorno di lavoro, buona idea e codice ordinato, ma senza test, senza uso reale dimostrato e con README non allineato.

10. Competenze: modello dati unico a eventi, Node senza dipendenze, SQLite, import CSV robusto, LLM con output strutturato, design dichiarato (PRODUCT e DESIGN), progettazione per una persona con ADHD (numeri prima delle parole).

11. Personalizzabile per altri: in parte. La logica a eventi e generica. Serve togliere obiettivi e testi personali (RAM, GTA 6, PS5), e sostituire il cervello con un provider normale.

12. Settori: freelance e artisti con entrate irregolari, piccole attivita senza gestionale.

13. Problemi aziendali: capire la cassa quando i pagamenti arrivano a scatti, priorita tra spese, scadenze dei lavori.

14. Lavoro mancante prima di un cliente
- Test automatici e prova di avvio su PC pulito.
- README e licenza allineati.
- Cervello senza CLI personale (API del cliente o modello locale).
- Banca PSD2 (GoCardless) o almeno import CSV provato su estratti veri.
- Sicurezza: ascolto solo su localhost, backup e cifratura dell archivio.
- Aspetto nuovo ancora da rifinire (ultimo commit e un rifacimento).

15. Potenziale commerciale: basso come prodotto (mercato app di budget affollato) [ipotesi]. Medio come pezzo di portfolio: dimostra modello a eventi, LLM con output strutturato, design curato.

16. Assistenza: leggera, e locale. Aggiornare Node, backup dei dati, aggiunta fonti.

Segnalazioni
- Regola "mai scritte giapponesi": il titolo del README ha il kanji 禅. In piu DESIGN.md prescrive il carattere Shippori Mincho "con grazie giapponesi" e il lessico sumi/vermiglio/inchiostro, e la memoria dice che la scelta del nome combacia con lo stile giapponese minimale. La regola nacque per i video, qui e README e app, quindi non la viola in senso stretto. Da decidere se tenere il kanji. Segnalo solo.
- Dati personali: la cartella dati va tenuta fuori da qualsiasi vetrina, zip o copia per clienti. Il backup vecchio ha la sua copia dati.
- Chiavi: nessuna trovata (grep su cervello.js, solo il commento "nessuna API key").

Relazione con altri progetti Why: la lista E:\Lavori compare solo in documenti di piano (PIANO-COMPLETO-20-10, TUTTO-ULTIME-SETTIMANE-04-10), non ho cercato voci in segna.js. Rispetto a WhyOffice: NON e un antenato, e un progetto separato (soldi, non agenti). Idea simile ("scrivania") ma nessun codice condiviso visto. Il cervello via CLI Claude e imparentato con WhyMail e WhyAlexa (stesso trucco headless, ipotesi). Memoria: whyzen-finanze (vincolo: non aprire WhyZen finche il totale di Goya non e partito) [dichiarato].

Fonti lette: ISTRUZIONI-SCHEDA, scheda WhyJapan, elenco schede, README, PRODUCT, DESIGN, package.json, .gitignore, head di server.js e cervello.js, elenco metodi di archivio.js, git log, status, remote, gh repo view, diff -rq col backup, head di schede\WhyOffice.md, memoria whyzen-finanze (40 righe), riga dell indice archivio.
Fonti non accessibili o non aperte: contenuto di dati/ (volutamente), web/app.js e stile.css, prompt della mascotte, FruitFly.md (non letta), Mac, segna.js.
Licenze e dipendenze: package.json "UNLICENSED", private. Nessuna dipendenza npm. Mascotte generata da immagine (origine non verificata).
