# Dossier 12: Whycode, linguaggio universale per AI

Verdetto provvisorio: INTERROTTA. F0 e' dichiarata finita con prove (npm test 194/194), ma F1 si ferma alle 04:56:22 del 18/10 con 4 difetti aperti e il collaudo F0 promesso non visto.

Fonti: 12-p01 (17/10 01:32:22 - 18/10 03:37:21), 12-p02 (18/10 03:41 - 18/10 04:56:22), 12-p03 (17/10 02:03-02:18:14 e 18/10 04:56-05:00:47). Il pezzo p03 non contiene parole di Whyed. Sessione attiva fino al 18/10 05:00:55.

## 1. Cosa voleva Whyed
- 17/10 01:32:22: "l'idea di whycode sostanzialmente e' una ligua che aprla tutte le lingue esistenti"
- 17/10 02:35:47: "non devi fermarti. non basta ti fermo io in caso ma non fermarti e non fare erroro"
- 18/10 03:11:03: "concludi"
- 18/10 03:32:50: "credi sia annastanza? non e0 facile e poi si chianma WhyCode fai il moielgio che puoi e concludi in bellezza"
- 18/10 03:45:48: "fgai dei test parlandomene e vedi errori profondi e gravi"
- 18/10 03:58:45: "fai test ancora piu profiqui fino a che whycode non e' comlleto e realistico credibile competitivo veramente utilizziblke tutti i girno in maniera intelligente non fermarti fino a che non e' perfetto"
- 18/10 04:14:19: "come ti sembra? riusciamo a fare un codice? questo sarebbe molkto utile per il reverse engegnerring e inventare nuovi sistemi d'approccio a filosofia whycode 'e olto interessatne facciamo una repo con un read me carino"
- 18/10 04:46:13: "approvo, parti con F1. Vai dritto, senza fermarti a chiedere. Dimmi solo cosa hai fatto quando hai un pezzo che funziona."
- Non sono richieste: messaggi UTENTE vuoti (17/10 02:22, 02:38, 02:48; 18/10 03:41, 04:01, 04:48) e "Continue if you have next steps..." (inglese).
- p03: i messaggi UTENTE sono ordini del modello padre, es. "Sei un progettista senior di linguaggi di programmazione." (FIGLIA 09, 17/10 02:18:11).

## 2. Cosa e' stato fatto, in ordine
- 17/10 01:32-02:31: progetto WhyCode e documenti SPEC-01..09 (p01).
- 17/10 02:03-02:17: FIGLIE 01-07 scrivono SPEC-01..07. Write falliti per JSON non valido (SPEC-04, SPEC-07 a circa 54 KB), riscritti a pezzi. SPEC-03 riscritto alle 02:13:30 (p03).
- 17/10 02:04:30-02:07:26: MODELLO scrive PIANO-IMPLEMENTAZIONE.md (648 righe) e controlla i trattini lunghi (p03).
- 17/10 02:18:11-02:18:14: FIGLIA 09 (SPEC-01, nuovo tentativo) legge PROGETTO.md. Il pezzo p03 finisce qui senza esito (p03).
- 17/10 02:37-02:49: scheletro F0, kernel, memoria, motore, fixture; build pulito (p01).
- 18/10 03:11-03:14: correzioni test; npm test 194/194 verdi alle 03:14:49; golden .atteso scritti (p01).
- 18/10 03:18-03:21: FORMATI.md, README, stato.ps1, prova.ps1 "PROVA OK"; voce 631 in DA FARE ORA (p01).
- 18/10 03:35-03:37: scritti valuta.ts, import.ts, import.test.ts per errori K-102..K-119. Ultima azione di p01 alle 03:37:21 (p01).
- 18/10 03:41-04:14: test profondi sul kernel; fix su stack, nomi accentati, percorso scheda, cicli import, BOM (p02).
- 18/10 04:15:52 commit 55a632e (F0); 04:16:39 commit 9d7212b (conteggi righe); 04:17:01 voce #631 aggiornata (p02).
- 18/10 04:28:01 repo GitHub privata creata, push su main (p02).
- 18/10 04:46 F1 avviata; 04:47 npm install web-tree-sitter (p02).
- 18/10 04:49-04:50: grammatiche tree-sitter-wasms vecchie non caricano, disinstallate. Build WASM con tree-sitter-cli fallita (serve emcc o docker). 04:50:51 scaricati WASM ufficiali v0.25.0 (p02).
- 18/10 04:52-04:54: scritto modulo src\comprensione; capisci collegato in tools\whycode.ts (p02).
- 18/10 04:55:10 npm run build pulito; 04:55:32 capisci su prova.py e prova.js: nodi UAST 57 e 82, uscita -1073740791 (p02).
- 18/10 04:56:00-04:56:17: trovati 4 difetti (nome import sporco, conteggio passi e ritorno, crash all'uscita), fix applicati. 04:56:22 scritto temp\ignoto.mjs, ultima azione di p02 (p02).
- 18/10 04:56-05:00: MODELLO modifica uast.ts e tree-sitter.ts; copertura "ignoto" da 92% a 99% (77 su 977 nodi, poi 8 su 908) (p03).
- 18/10 05:00:01-05:00:47: scritti test unit, integrazione e golden; un edit via node -e fallisce per escaping PowerShell (p03).

## 3. File e cartelle prodotti
- E:\Dev\WhyCode\docs\FORMATI.md: schemi di scheda e registri, scritto
- E:\Dev\WhyCode\src\kernel\valuta.ts (riscritto), src\kernel\import.ts (nuovo)
- E:\Dev\WhyCode\src\kernel\index.ts: modificato
- E:\Dev\WhyCode\tests\unit\kernel\valuta.test.ts: modificato
- E:\Dev\WhyCode\tests\unit\kernel\import.test.ts: nuovo
- E:\Dev\WhyCode\tests\golden\kernel\*.atteso (20): scritti dal tool golden
- E:\Dev\WhyCode\registro\prove\prove.jsonl: scritto da report test
- E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md: modificato, poi rifatto da FIGLIA 09
- E:\Dev\WhyCode\docs\SPEC-03-QUANTICO.md: modificato, 1132 righe, hash chain
- E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md: modificato, 1701 righe
- E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md: creato 17/10, 959 righe
- E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md: creato 17/10, 921 righe
- E:\Dev\WhyCode\docs\SPEC-06-MEMORIA.md: creato 17/10, 1168 righe
- E:\Dev\WhyCode\docs\SPEC-07-MOTORE-WHYLOCALLM.md: creato 17/10, 989 righe
- E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md: creato 17/10, 648 righe
- E:\Dev\WhyCode\README.md, scripts\stato.ps1: modificati
- E:\Dev\WhyCode\tools\whycode.ts: comando capisci, 5 edit
- E:\Dev\WhyCode\tools\golden.ts: percorso corretto
- E:\Dev\WhyCode\src\condivisi\tipi.ts: modificato
- E:\Dev\WhyCode\src\comprensione\tipi.ts, tree-sitter.ts, index.ts: creati
- E:\Dev\WhyCode\src\comprensione\uast.ts: creato, 2 edit, poi modificato da MODELLO
- E:\Dev\WhyCode\src\comprensione\modello.ts: creato, 1 edit
- E:\Dev\WhyCode\vendor\tree-sitter\tree-sitter-python.wasm, tree-sitter-javascript.wasm: grammatiche scaricate
- E:\Dev\WhyCode\temp\probe.mjs, prova.py, prova.js, ignoto.mjs: prove scratch
- E:\Dev\WhyCode\temp\ts-python, temp\ts-javascript: clone git di sorgenti
- E:\Dev\WhyCode\temp\gen-fixture.mjs: generatore corpus, 18/10
- E:\Dev\WhyCode\tests\unit\comprensione\tree-sitter.test.ts, uast.test.ts, modello.test.ts, aiuto-comprensione.ts: scritti 18/10
- E:\Dev\WhyCode\tests\integrazione\comprensione.test.ts, tests\golden\comprensione-serializza.ts: scritti 18/10
- C:/Users/[utente]\AppData\Local\Temp\opencode\gen-corpus.mjs (modificato), check-spec06.js (script di controllo): file temp
- E:\Lavori\segna.js: voce 631 aggiornata

## 4. Cosa il modello dichiara finito
- 17/10 02:07:26 "Fatto" per PIANO: prova nel testo (Measure-Object 648 righe; "nessun trattino lungo"). Il primo controllo rg non esisteva ma ha stampato "pulito" lo stesso.
- 17/10 SPEC-03 hash chain (CHECK1-3 = True con SHA-256) e SPEC-06 (12 blocchi JSON validi con check-spec06.js): prova nel testo.
- 18/10 03:19:02 "Tutto verde" e 03:21:32 "F0 ... completa e verificata": prova nel testo (npm test 194/194, report test, PROVA OK).
- 18/10 04:17:11 "Fatto tutto quello che serviva": prova = git log con 2 commit, 0 trattini. Test 240 verdi citati, non rivisti nel pezzo.
- 18/10 04:28:46 "Repo online": prova = output gh e git status.
- 18/10 04:55:25 "Build pulita": prova = npm run build senza errori.
- 18/10 04:55:32 "Funziona, ma...": prova = exit -1073740791. Subito dopo 4 difetti: non chiuso.
- 18/10 MODELLO, copertura 99%: prova = conteggi nodi. Nel pezzo non si vede l'esecuzione dei test scritti.
- Altre specifiche "completate": solo frase della figlia, senza test.
- Dopo 03:35 (p01): solo scritture di file, nessuna frase di finito.

## 5. Dove si e' fermata e perche'
- p01: ultima azione scrittura di import.test.ts alle 03:37:21. Nessun errore visto.
- p02: ultima azione scrittura di temp\ignoto.mjs alle 04:56:22. Nessun limite, nessun errore bloccante. I 4 difetti sono aperti.
- p03: fine a 17/10 02:18:14 su FIGLIA 09, senza esito del nuovo SPEC-01. Errori nel pezzo: edit node -e fallito (18/10 05:00:40), write falliti per JSON (SPEC-04, SPEC-07), primo write SPEC-01 fallito (file assente).
- Nei pezzi non compaiono 429, timeout o interruzioni di Whyed.

## 6. Reazioni di Whyed
- 17/10 01:58:06: "ok continuia con la progeattazione di whycode..." (ok).
- 18/10 03:32:50: dubbio sulla F0, poi "concludi in bellezza".
- 18/10 04:46:13: "approvo, parti con F1..." (approvazione esplicita).
- Nessun voto o critica nei pezzi. La domanda di pubblicare la repo e' stata risposta con uno strumento: "Privata per ora (Consigliata)", non da Whyed.

## 7. Promesse non mantenute o cose lasciate a meta'
- Approvazione di Whyed su SPEC-01 e FORMATI: chiesta ("Dimmi vai"), non data nel pezzo (p01).
- Test di valuta.ts e import.ts non eseguiti. Collaudo unico F0 promesso (03:32): non visto (p01).
- "Dimmi solo cosa hai fatto quando hai un pezzo che funziona": il pezzo non e' verde (p02).
- "non fermarti fino a che non e' perfetto" (03:58:45): 4 difetti aperti alle 04:56 (p02).
- Conflitto UAST 30 vs 15 etichette: risolto a 15 (04:48:59), allineamento FORMATI.md rimandato (p02).
- Drift id prova (UUID vs PR-AAAA): aperto (p02).
- Mini-linguaggi L1-L3 ed esempi: non iniziati (p02).
- Test scritti il 18/10 (MODELLO): esecuzione non trovata nel pezzo (p03). SPEC-01 rifatto: esito non nel pezzo (p03).
- Decisioni aperte nel PIANO (p03): sintassi kernel, 15 etichette UAST, formato comprensione (F0), terza lingua umana (F1), coppia interop (F4), task benchmark (F5), SQLite e binding nativo tree-sitter (su misura).

## 8. Cose nominate da segnare in lista
- Voce 631 WhyCode (DA FARE ORA): F0 completa, repo privata online, F1 in corso. Gia' aggiornata alle 04:17:01 e 04:28:14 (p02).
- Nomi dal 17/10 02:32:34: "l'0approcicio si chiamera whystocastic e whyquantum", con WhyConsciousness (E:\Dev\WhyConsciousness) (p01).
- Da decidere: rendere la repo pubblica (lo chiede il modello, non Whyed) (p02).
- WhyCode, 6 livelli: Kernel, Comprensione, Quantico, Sintesi, Ottimizzazione, Memoria. Specifiche in E:\Dev\WhyCode\docs\ (p03).

## 9. Rischi
- Repo GitHub privata creata e push su main alle 04:28 (account OfficialWhyEd, gh auth status controllato, nessun token letto). Azione verso l'esterno, autorizzata solo dalla risposta dello strumento (p02).
- Commit 55a632e alle 04:15:52, dopo la domanda delle 04:10:51 senza risposta esplicita di Whyed (p02).
- Identita' git locale impostata: name WhyEd, email noreply GitHub (p02).
- Download da internet: npm, release WASM da GitHub, due clone git in temp\ (p01, p02).
- Cartella "registri" cancellata con Remove-Item -Recurse -Force alle 03:19:02. Residuo E:\Dev\WhyCode\registri\ rimosso (p01, p02).
- SPEC-07 ha letto 4 file di memoria personale di Whyed in C:/Users/[utente]\.claude\projects\C--Users-Whyed\memory\ (p03).
- Motore solo locale su 127.0.0.1. Ricerche web per SPEC-02 e PIANO. Nessun upload o invio verso l'esterno. Nessuna chiave o password nel testo (p01, p03).
