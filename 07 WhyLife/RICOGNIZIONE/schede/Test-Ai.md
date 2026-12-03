# Test Ai (simulazione corse con ADAS)
Stato: PROTOTIPO — prova: codice completo in 6 file Python (1439 righe) e una versione HTML da 88 KB [visto]. Nessun test lanciato, nessuna installazione (pygame e numpy non verificati). I log mostrano solo avvisi pygame, nessun crash fatale [visto].

1. Identita: cartella di esperimenti con l'AI. Dentro c'e un solo esperimento: "Racing ADAS", simulazione 2D di una gara di auto in cui ogni auto e guidata da un sistema ADAS (aiuti alla guida) con una personalita diversa [visto].

2. Dove sta: copia dal Mac in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\Test Ai [visto]. 15 file in elenco (compresi .DS_Store e 5 .pyc), circa 0,2 MB. File modificati il 18/10 e il 19/10 (README, log). Nessun .git. Nessun repo GitHub verificato. Copia anche in E:\Dev\_github\_mac [dichiarato da una sessione del 23/09, non aperta la cartella]. Backup Windows: non cercato. Percorso originale sul Mac: /Users/[utente]/Documents/Test Ai [visto negli errori].

3. Perche e nato: non scritto. Il nome "Test Ai" e una cartella contenitore per prove fatte da un agente AI. Il README e solo una regola di organizzazione (una cartella per progetto, README, commit frequenti), non descrive la simulazione [visto]. Il contenuto fa pensare a una prova "fai una simulazione di corsa" data a un modello [ipotesi].

4. Problema che risolve: nessuno di business. E una demo tecnica per vedere cosa produce un modello AI da una richiesta.

5. Funzioni reali [visto nel codice]
- adas.py (374 righe): classe ADASSystem con ACC (distanza dall'auto davanti), AEB (frenata d'emergenza), decisione di sorpasso e sterzata di sorpasso. 3 personalita: aggressive, balanced, conservative, con parametri (velocita max, anticipo curve, aggressivita sorpassi).
- car.py: modello fisico dell'auto. track.py: pista. simulation.py: gara a 3 giri con auto nominate (es. Furia Rossa, Tempesta Blu), classifica. visualization.py: render pygame con comandi. main.py: ciclo a 60 fps, titolo con il leader.
- racing_adas_simulation.html (88 KB): versione per browser, titolo "ULTIMATE F1 ADAS RACING SIMULATION", pannello laterale [visto solo l'inizio].
- main.py.bak: versione precedente, e un file di tentativi.

6. Componenti: Python, pygame, numpy; HTML con canvas e JavaScript. Nessuna API di modelli dentro il codice [visto con grep di chiavi: nessuna trovata nei .py e nell'HTML].

7. Test e risultati: nessun report. error.txt e output.log contengono avvisi pygame (avx2 e modulo pygame.mixer mancante), gestito in main.py con try/except [visto]. simulation.log e sim.pid indicano che la simulazione e stata avviata sul Mac [ipotesi]. Non l'ho lanciata.

8. Cosa funziona / cosa no: probabilmente gira (log senza traceback, versione HTML separata fatta per vederla senza pygame) [ipotesi]. Non verificato. Mancano test, grafici di risultati, spiegazione. Il README non parla del progetto.

9. Maturita: 1 su 5. Esperimento ben fatto come demo, senza documentazione, senza test, senza uso reale.

10. Competenze che dimostra: saper guidare un agente AI a produrre una simulazione completa (fisica, controllo, render), interesse per sistemi di assistenza alla guida e comportamento di agenti. E solo prova del modello, non di competenza propria verificabile [ipotesi].

11. Personalizzabile per altri: poco. Come esempio didattico si, vedi punto 15.

12. Settori: formazione, scuole, divulgazione su AI, auto e sistemi di controllo.

13. Problemi aziendali: nessuno diretto.

14. Lavoro mancante prima di un cliente
- Scrivere un README vero (cosa fa, come si avvia, dipendenze).
- Lanciarla e registrare un video breve della gara.
- Pulire .DS_Store, .pyc, log, .bak e rinominare la cartella con nome chiaro (regola scritta nel README stesso: niente "test" nei nomi).
- Spiegare il passo "richiesta, risultato, correzione" se serve alla lezione.

15. Potenziale commerciale: basso come prodotto [ipotesi]. Medio-basso come materiale per le lezioni AI di Whyed: e un esempio visivo che si capisce in 30 secondi ("ho chiesto una gara con auto intelligenti, ecco cosa ha fatto l'AI"), buono per mostrare a un principiante cosa si ottiene da un prompt. Non c'e nessun segno nei file che sia gia stato usato in una lezione. Niente prezzi.

16. Assistenza e manutenzione: minima. Compatibilita pygame e Python (i .pyc sono 3.14). Se usato in lezione: tenere la versione HTML, che non richiede installazioni.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda newover, elenco file, README.md, error.txt, main.py, inizio di adas.py, simulation.py, racing_adas_simulation.html, simulation.log, output.log, grep di chiavi, grep in memorie e E:\Lavori (righe in project_documents_riorganizzazione.md e sessione 6401dff1_2026-09-23.md, che citano solo il nome).
Fonti non accessibili o non aperte: car.py, track.py, visualization.py (solo conteggio righe), resto dell'HTML, E:\Dev\_github\_mac, E:\05 BACKUP, Mac originale.
Licenze e dipendenze: nessuna licenza. Dipendenze pygame e numpy, non verificate come installate.
Relazioni: nessuna con altri progetti Why. Stessa famiglia di esperimenti AI della cartella Progetti del Mac (con newover, WhyEmuGba).
