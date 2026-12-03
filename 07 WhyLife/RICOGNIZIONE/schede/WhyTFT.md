# WhyTFT
Stato: PROTOTIPO (funziona come archivio e come analisi fatte a mano; l'archivio automatico oggi contiene quasi solo file inutili) — prova: storico.js letto, 39 file in storico\ aperti e contati da me, solo 6 hanno una classifica vera [visto]. Niente test, non ho lanciato nulla.

1. Identita: strumento personale per Teamfight Tactics di Whyed. Un piccolo script salva i dati di fine partita, poi analisi e report PDF dopo la partita per imparare. Non gioca al posto suo.

2. Dove sta: E:\Dev\WhyTFT. 780 KB, circa 58 elementi, nessun repo git [visto]. Ultima modifica cartella 17/11/2026 (storico\ aggiornato alle 15:50), report e script del 13-16/11. Mac, backup E:\05 e GitHub: non cercati.

3. Perche e nato: Whyed gioca Ranked Double Up con l'amico Hybrid e vuole IMPARARE, non delegare; teme il ban [dichiarato, memoria progetto-whytft-standalone-05-11, 4 giorni fa, non riverificata tutta].

4. Problema che risolve: capire dove si perde (stage 4) con dati veri invece che a sensazione.

5. Funzioni reali [visto]
- storico.js (circa 45 righe): legge solo il file che il gioco scrive da solo a fine partita, %LOCALAPPDATA%\TFT\Saved\Logs\TFTEoGStats.json, lo copia per gameId in storico\. Modo "guarda" resta aperto e controlla ogni 5 s. Stampa posto di squadra e amico.
- Dal 13/11 salva solo file con classifica vera (ffaStanding > 0).
- report\: due report con grafici e PDF (13/11 "Double Up con Hybrid", 16/11 "TFT oggi"). Sono analisi scritte da Claude, non prodotte da codice [visto solo l'inizio di body-16-11.html].
- RICERCA-30-10 (5 file) e RICERCA-05-11.md: ricerca su overlay permessi, set, double up, repo (TFT_GOAT, teamfight-simulator).

6. Componenti: Node (solo fs e path, zero dipendenze), file JSON del gioco, HTML e PDF. L'analisi "come sempre" usa tactics.tools e l'API pubblica di MetaTFT [dichiarato, non visto nel codice].

7. Test e risultati: nessun test. Numeri miei sui 39 file in storico\ [visto]:
- 39 file, dal 05/11 al 17/11.
- Solo 6 sono partite complete (hanno posizioni 1-8 vere e durata 27-35 minuti): 2 del 05/11 e 4 del 13/11, tutte Double Up.
- 24 file (dal 06 al 13/11) hanno tutti i posti a -1 e durata di pochi secondi: sono i file "vuoti" di inizio partita che la correzione del 13/11 non ha ripulito. Includono anche una normale, una Choncc, un puzzle PvE e 4 ranked singole.
- 9 file (16-17/11) hanno posti 1-8 in ordine perfetto ma durata 30-104 secondi: sembrano snapshot di inizio partita con segnaposto, non risultati veri [ipotesi mia, da verificare contro MetaTFT]. Il report del 16/11 dice invece squadra 4a, 4a, 4a con Nonnina 7a e 8a: quel dato non viene da questi file.
- Quindi "quante partite registrate": 6 vere dal 05/11. Le altre (circa 18-20 giocate dal 06 al 17/11) sono perse o non affidabili in locale; la memoria dice che stanno su MetaTFT. Il mio conto contro le promesse: il 13/11 si parla di 18 partite analizzate, probabilmente prese da MetaTFT [dichiarato].
- Le classifiche di squadra calcolate dai file vuoti sono senza senso (tutto pari): non usarle.

8. Cosa funziona / cosa no
Funziona [visto]: la lettura e la copia, le 6 partite complete con tutta la plancia di 8 giocatori; i report sono belli e con conclusioni concrete (stage 2 vinto 69-80%, stage 4 quasi 0%) [dichiarato nei report, non ricalcolato].
No: archivio pieno di file vuoti; dopo il 13/11 il gioco sembra scrivere il file di fine partita in modo diverso (durate brevi) e il filtro lo lascia passare; nessun avvio automatico visto; nessun riassunto automatico, le analisi sono manuali.
Gira durante il gioco? Solo il modo "guarda", se lasciato acceso: legge un file del disco, non tocca il gioco. Non so se oggi e acceso (ci sono 4 processi node, non identificati). Nessun overlay, nessuna lettura dello schermo: l'aiuto live provato il 05/11 e stato chiuso [dichiarato].
Regole Riot: usa solo un file scritto dal gioco e (per analisi) API pubbliche MetaTFT, niente memoria, niente automazione, niente input [visto nel codice]. Coerente con la linea Riot letta nella ricerca del 30/10 (Vanguard: strumenti su API e client ok, lettura memoria e bot no) [dichiarato nel file di ricerca, link Riot non riaperti].

9. Maturita: 2 su 5. Idea sana e sicura, script minuscolo che oggi raccoglie dati poco affidabili; il valore sta nei report manuali.

10. Competenze: analisi dati di gioco, lettura log, rispetto delle policy di un editore, reportistica per un giocatore, ricerca prima di costruire.

11. Personalizzabile per altri: lo script si, cambiando MIO (primo pezzo del PUUID) e senza altro. Il resto no: percorsi E:\, analisi a mano.

12. Settori: giocatori competitivi di TFT, coaching, creator di contenuti di gioco.

13. Problemi aziendali: nessuno diretto. Per un coach: storico personale e report di errori ricorrenti (per esempio mancato roll-down a 4-1/4-2) [ipotesi].

14. Lavoro mancante prima di un cliente
- Pulire storico\ dai file vuoti e capire il nuovo formato dal 16/11.
- Passare i dati dall'API MetaTFT/Riot (serve chiave Riot, non cercata) invece del solo file locale.
- Rendere automatica l'analisi (oggi la fa Claude a mano) e il report.
- Avvio al login, README, git, test.
- Concorrenza matura (MetaTFT, Mobalytics, TFTAcademy, Blitz [dichiarato nella ricerca]) quindi serve un angolo diverso.

15. Potenziale commerciale: basso [ipotesi]. Come strumento di coaching per Whyed e amici ha valore reale; come prodotto confligge con servizi gratuiti molto forti.

16. Assistenza e manutenzione: a ogni nuovo set il formato dati e i nomi dei campioni cambiano; il file del gioco puo cambiare formato, come e gia successo il 06/11 e di nuovo dal 16/11.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyCam, memoria progetto-whytft-standalone-05-11.md, grep tft in E:\Lavori\STATO.md (nessun risultato utile, solo il titolo della live), storico.js, tutti i 39 file di storico\ (solo campi ffaStanding, durata, modalita), RICERCA-05-11.md (inizio), RICERCA-30-10\01-strumenti-permessi.md, body-16-11.html (inizio), elenco dei file in report e nei log di gioco. Non aperti: i due PDF, report-13-11.html, gli altri file di RICERCA-30-10, TFT.log, il file TFTEoGStats.json attuale. Non ho verificato se storico.js e in esecuzione.
Licenze e dipendenze: nessuna dipendenza, nessuna licenza scritta. Contiene un PUUID di Whyed (prefisso nel codice e completo nei file di storico), da non pubblicare.
Relazioni: vicino a Vally e Valorant (stessa idea: archivio partite e paper); nessun codice condiviso visto. Con WhyLocalLM/Why solo come possibile analista.
