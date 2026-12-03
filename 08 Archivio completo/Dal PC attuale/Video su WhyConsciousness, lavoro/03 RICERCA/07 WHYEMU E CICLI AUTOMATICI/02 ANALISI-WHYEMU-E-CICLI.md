# WhyEmuGBA: dal dialogo a un sistema che agisce

Analisi statica del 30 settembre 2026. Questo capitolo continua il recupero: non modifica né avvia il programma. Le sessioni automatiche del 30 maggio sono analizzate nel capitolo 03, documento 03.

## 1. La scoperta e il suo valore

Il progetto non è rimasto soltanto una conversazione. Il repository OfficialWhyEd/WhyEmuGBA contiene un server TypeScript, un'interfaccia browser, integrazione mGBA WebAssembly, controllo dei pulsanti, scambio screenshot, log di sessione, salvataggi, voce e selezione dei fornitori AI. Il codice mostra un'architettura concepita per rendere visibile e azionabile un agente dentro un gioco.

È una storia concreta della direzione di Edoardo: passare dal chiedere risposte al progettare un ambiente in cui la risposta produce un'azione, lascia una traccia e può essere osservata. La paternità del progetto diretto non equivale alla paternità di mGBA, dei modelli o del codice scritto dagli assistenti. Il materiale recuperato documenta il progetto e l'implementazione, non prova tutte le prestazioni promesse dal README.

Fonte: https://github.com/OfficialWhyEd/WhyEmuGBA

## 2. Campione, integrità e limiti

Sono stati recuperati 9 file attraverso i blob GitHub. Per ciascuno il registro conserva repository, albero, percorso, SHA del blob, SHA-256 originale e risultato del controllo Git. Tutti i 9 controlli di corrispondenza blob sono positivi. Il testo locale è una copia redatta, non il file originale byte per byte.

Albero esaminato: [CHIAVE RIMOSSA]. Il server index.ts, 52.174 caratteri, è stato letto integralmente. Sono stati letti integralmente memory.ts, sub-agents.ts, session-store.ts, improvements.ts, tts.ts, server/package.json e PRODUCT.md. web/app.js, 67.143 caratteri, è stato letto soltanto negli intervalli indicati nel registro, compresi gestione dei messaggi e cattura screenshot.

Il repository remoto estende la ricerca locale precedente: il codice non era stato trovato nei percorsi locali allora esaminati. Una richiesta di commit per server/src/index.ts con data limite 31 maggio 2026 ha restituito un elenco vuoto. Questo risultato non identifica la versione esatta eseguita il 30 maggio e non dimostra che il progetto allora non esistesse. Il confronto storico resta quindi a livello di compatibilità architetturale, non di causalità accertata.

## 3. Cosa riceve davvero ciascun modello

Il server cattura un frame prima di scegliere il fornitore, righe 706 e seguenti. Il percorso Claude chiama loopClaude() senza passargli il frame. Il suo prompt contiene il gioco, la strategia, gli ultimi output degli agenti e il numero di ciclo. In questo percorso non è allegato lo screenshot corrente.

Il percorso Groq riceve frame come parametro, ma non lo inserisce nei messaggi della richiesta HTTP, righe 764-795. Il percorso Gemini invece aggiunge l'immagine PNG tramite inlineData, righe 799-811. Acquisire un'immagine nel sistema non implica che ogni modello la riceva.

Questo è un buon nucleo per un video: una console con tre destinatari, la stessa immagine catturata e tre percorsi diversi. La rivelazione deve essere precisa: nel codice esaminato due percorsi lavorano senza il frame corrente. Non: Claude non può vedere immagini, o tutta la sessione storica era cieca.

## 4. I 184 cicli non sono 184 conversazioni personali

Il precedente audit dei transcript ha identificato 184 cicli automatici e 3 richieste di portfolio nel gruppo di 187 messaggi. Sono state rilevate 113 uscite con indicazioni BUTTONS: 110 A, 2 START, 1 RIGHT. Sono stati individuati 71 output di limite d'uso, di cui 70 con limite di sessione e 1 con altro limite. Le categorie non vanno trattate come conversazioni autobiografiche o contate come idee distinte.

Nel server recuperato, loopClaude legge stdout, ignora stderr e non usa il codice di uscita nel gestore close. Un output non vuoto può aggiornare la strategia ogni quinto ciclo, righe 741-744. Un messaggio di errore o quota presente in stdout può quindi essere registrato come pensiero e, nei cicli previsti, come strategia. È un rischio osservabile nel codice, non la dimostrazione che ciascuno dei 71 errori storici sia stato trattato così.

La ripetizione di A potrebbe essere compatibile con contesto visivo insufficiente, prompt restrittivo, stato del gioco o altri problemi. Non abbiamo screenshot sincronizzati e versione storica per isolare la causa. La frequenza non prova apprendimento né progresso nel gioco.

## 5. Schermata, agenti e memoria: distinguere i livelli

### Screenshot

Il browser cattura il canvas come PNG e invia screenshot tramite WebSocket. Il server salva l'ultima immagine e chiama resolveFrame, riga 891, che serve il game loop. Il gestore get_screen ha una coda separata pendingScreenshots e un timeout di 5 secondi. Nel server letto le sole occorrenze della coda sono dichiarazione, inserimento e timeout: non ho trovato il collegamento che risolve quella coda quando arriva screenshot. L'inferenza statica è che quel percorso possa scadere; manca una prova di esecuzione.

### Agenti

sub-agents.ts descrive sei ruoli e i loro stati. Non contiene invocazioni indipendenti dei modelli. Il server non importa quel modulo e gestisce anche propri stati dinamici. La creazione di una scheda agente nell'interfaccia non dimostra l'avvio di un processo AI autonomo. Le chiamate ai fornitori esistono in altre funzioni e devono essere attribuite a quei percorsi concreti.

### Memoria

memory.ts implementa registrazione di battaglie, percorsi e pattern in JSON. Il server non importa il modulo. Nel server sono presenti caricamento e salvataggio della propria memoria, ma non chiamate recordBattle. Perciò è documentata una struttura di memoria persistente; l'apprendimento delle battaglie durante i cicli esaminati non è dimostrato.

I percorsi differiscono: il server usa HOME/whyemugba, il modulo session-store usa HOME/.whyemugba. La differenza del punto iniziale può separare log e metadati. Il codice suggerisce entrambi come luoghi da cercare in un futuro recupero del Mac, non prova dove siano ora i dati originali.

### Miglioramenti

apply_improvement approva e scrive un file di task. Non applica automaticamente una modifica al codice. Il nome del comando non deve diventare la prova di un agente che si riscrive da solo. Anche improvements.ts aggiorna lo stato della proposta: proposta, approvazione e implementazione restano eventi distinti.

## 6. Altri controlli rilevanti

Il blocco tools dichiara 22 strumenti, righe 1050-1071. Il README parla di 20: è una discrepanza documentale, non una misura dell'efficacia. Le modalità che chiamano API Groq e Gemini usano servizi esterni: l'emulatore locale non rende l'intero sistema AI offline.

Nel percorso trio, Gemini e Groq possono eseguire azioni in parallelo. Questo non è automaticamente un passaggio ordinato da visione a pianificazione a controllo. Per attribuire un risultato a un modello occorrerebbero log con eventi, stato del gioco, input inviato e pulsanti eseguiti, nella stessa sequenza temporale.

Non ho installato dipendenze, scaricato ROM, eseguito il server, verificato compatibilità MCP attuale o corretto i problemi emersi. L'obiettivo di questa fase è ricostruire ciò che è stato progettato e ciò che le fonti permettono di dire.

## 7. Cinque idee video fondate sulle fonti

1. **Ho costruito un posto dove l'AI può agire.** Aprire con un pulsante del gioco, mostrare la catena interfaccia, server, modello, azione e log. Prova: architettura recuperata. Per mostrare gameplay realmente controllato serve registrazione autentica della sessione.
2. **Lo screenshot c'era, ma non arrivava a tutti.** Visualizzare i tre percorsi e l'allegato che raggiunge Gemini. Il momento forte è una scoperta verificabile nel codice. Evitare una diagnosi definitiva del 30 maggio.
3. **184 cicli, non 184 dialoghi.** Mostrare il flusso dei comandi ripetuti e separarlo dalle tre vere richieste di portfolio. È anche una storia su come ricostruire correttamente la propria memoria digitale.
4. **Quando un errore diventa una strategia.** Animare stdout che entra nel pannello dei pensieri e nel campo strategia. Dichiarare che è un rischio del codice recuperato, senza inventare una scena storica già provata.
5. **Un agente sullo schermo non è ancora un agente in azione.** Usare le sei schede come promesse operative e aprire ciascuna catena reale. Il payoff è mostrare come Edoardo voleva rendere osservabile il lavoro delle AI, senza attribuire coscienza o autonomia solo alle etichette.

Montaggio proposto: immagini vere del progetto e dei documenti, testi brevi, diagrammi piatti leggibili da telefono, progressiva rivelazione del percorso. Non sono stati prodotti video in questo passaggio. Le idee sono candidature editoriali; non sono prove di viralità e non sostituiscono una verifica della cronologia.

## 8. Prossime prove da recuperare

Versione del codice contemporanea ai cicli del 30 maggio; log runtime e screenshot con tempi; cartelle whyemugba e .whyemugba del Mac; salvataggi delle sessioni; registrazioni autentiche del gioco. Il recupero globale della storia rimane incompleto: questo capitolo non conta come una rilettura integrale di tutte le fonti.
