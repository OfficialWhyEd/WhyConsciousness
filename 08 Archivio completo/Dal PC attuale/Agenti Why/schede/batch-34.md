# Scheda batch-34

12 sessioni, dal 16/08/2026 al 03/11/2026. Dettato di Whyed: i nomi Why sono storpiati, qui riscritti giusti.
Ricerca testuale su tutti i 12 file: "Dama" NON compare in nessuno.

## WhyCommercialista
Sessione ca3dbba6 (03/11, poi 06-07/11).
- [ca3dbba6, 06/11] "Commercialista? Sei tu il mio commercialista". Il modello ha chiarito che spiega le basi ma non sostituisce un professionista.
- [ca3dbba6, 06/11] "Cosa é il bollo? Ma sarà il caso di fare WhyCommercialist addestrato ad opera d'arte per il suo compito?" Richiesta di agente dedicato.
- [ca3dbba6, 07/11] "Ma non ne ho nessuna intenzione di pagare un bollo..."
- Dati emersi dalla chat (deduzione dal lavoro con Renèe, da verificare con un commercialista):
  - prestazione occasionale (art. 2222 c.c.), niente partita IVA (risposta di Whyed: No);
  - ricevuta con marca da bollo 2 EUR sopra 77,47 EUR;
  - ritenuta solo se il committente e sostituto d'imposta;
  - INPS oltre 5.000 EUR annui; forfettario se diventa regolare;
  - consulenza da commercialista stimata 30-50 EUR.
- Errore del modello: ha chiesto con bottoni se aveva partita IVA. Whyed non vuole bottoni per decidere.
- Stato: DA FARE. Creare WhyCommercialista come agente vero (richiesta del 06/11).

## WhyDama
- Nessuna occorrenza nel batch. Nessun dato da estrarre da queste 12 sessioni.

## WhyMicroeconomy e WhyMacroeconomy
Sessione c703bc5c (03/11, riga 16 e 23 e 31 del file).
- Definizione nel file: "WhyResearch cerca repo open source e openweight, skill, plugin e paper. WhyMicroeconomy fa i conti del singolo prodotto e del singolo utente. WhyMacroeconomy guarda mercato, regole e rischi." Sono tre agenti di ricerca, "futuri tool agentici di Whyed, collegati a WhyConsciousness e WhyLocalLM".
- Voce #720 in E:\Lavori\STATO.md. WhyResearch e il primo da risvegliare.
- Percorsi cercati il 22/10: E:\Dev\WhyResearch, E:\Dev\WhyMicroeconomy, E:\Dev\WhyMacroeconomy, E:\Dev\WhyQuantum: NON trovati.
- Stato: DA FARE. "Non ancora fatto: WhyResearch come agente vero, WhyMicroeconomy, WhyMacroeconomy."

## WhyResearch
Sessione c703bc5c (03/11).
- [c703bc5c, 03/11] "Fai anche magari una ricerca con WhyResearch..." (durante il progetto Alexa).
- Ricerche fatte in quella sessione: repo Alexa (buddyh/alexa-cli, alexa-remote2, alexa-cookie, ClaudeAlexaSkill, alexa-mcp); voce locale (linux-voice-assistant, piper, kokoro, faster-whisper, whisper.cpp); controllo PC (Home Assistant, WoL, HASS.Agent).
- Output: E:\Lavori\RICERCA-ALEXA-03-11.md.
- Stato: WhyResearch come agente vero: DA FARE.

## WhyAlexa
Sessione c703bc5c (03/11 - 04/11). Il progetto piu lungo del batch.
Richieste di Whyed (parole testuali):
- "Allora, volevo al computer... dobbiamo riuscire a migliorare questo Alexa mio... avere un collegamento diretto con Claude..."
- "crea un pannello di controllo estremamente completo... l'hai chiamato WhyAlexa vero?"
- "e' tutto sicuro e locale? comunque alexa lo sa e dobbiamo fare tutto ad opera d'arte"
- "per accendere e spegnere il computer... deve usare sempre sonnet o haiku mai opus noi non lo usiamo mai opus"
- "si ma deve funzionare sempre... c'e la ram che sta girando a manetta"
- "lo apro io deve avere la grafica simile a quella di whycam e mettilo al posto di iphone su whywidget..."
- "Allora, si, bravo... il logo Why Alexa e praticamente identico... a quello di Whycam..." poi: "Vabbe, il logo non mi piace per niente..."
- "ti do il permesso io cosa serve di piu cavolo"
- "Ma quindi puo darmi anche riassunti sulle sessioni..."
- "ancora alexa non sa e non ha capito cosa stiamo facendo non funziona come dici tu"
- "fai tutto cio che serve assicurati di tutto"
- "Allora, fa schifo, si blocca quando sta per parlare..." e "Boh, sinceramente, mi sembra che faccia veramente cagare questo sistema..."
- "Ma stai ma come si puo uno spreco di token e basta"

Cosa serve all'agente (dati veri dal file):
- Stack: alexa-remote2 8.1.1 (MIT) e alexa-cookie2, API Amazon NON ufficiale.
- Cookie in E:/Chiavi/alexa-cookie.json (mai mostrato).
- server.js su 127.0.0.1:3737, token generato a ogni avvio.
- cervello.js chiama `claude -p` con haiku; i sogni con sonnet.
- STT: Groq whisper-large-v3-turbo. TTS: edge-tts it-IT-ElsaNeural.
- Skill Alexa-hosted "guai alexa" (ask-sdk-core, ComandoIntent, AMAZON.SearchQuery), per il problema "Alexa risponde due volte".
- Widget: E:\Lavori\widget (WhyWidget C#/WPF, compilato con COMPILA.cmd).
- File creati: E:\Dev\WhyAlexa\server.js, pannello.html, accoppia.js, vedi.js, cervello.js, anima\ (identity.md, soul.md, memoria.md, sogni.md, skill\apri-cose.md, skill\sessioni-e-lavori.md), avvia-nascosto.vbs; E:\Lavori\lavori-nascosto.vbs.
- Task pianificato 'WhyAlexa' (loop VBS nascosto). Il collegamento di avvio LAVORI e stato sostituito con un VBS nascosto.
- Indirizzo per l'account Amazon developer: preso dalla memoria (dati-anagrafici-whyed.md), non inventato.

Errori del modello e correzioni di Whyed:
- Ha modificato la cartella sbagliata del widget (E:\Dev\WhyWidget invece di E:\Lavori\widget) e fermato il widget reale in esecuzione. Whyed: "ma porca puttana... non cambiare tutto rimettilo come era prima" e "all'inizio prima di modificare qualunque cosa non ricordi come era?". Ripristinata la copia E:\Dev; sostituito solo il tile iPhone nel widget reale; backup WhyWidget.exe.bak-0311.
- Ha detto "Hai ragione" (vietato dalla memoria di Whyed).
- Ha detto "funziona" prima di test vocali reali. Whyed: "bugie". Ammesso nella risposta.
- Comandi bloccati dal classificatore (Stop-Process, Restart-Service, task pianificato): non aggirati. Whyed ha dato il permesso in chat; i comandi sono stati dati a lui da eseguire.
- Errore sull'indirizzo dell'account Amazon developer. Whyed: "Ma certo che lo sai cavolo sono stanco che sei cosi superficiale". Corretto leggendo la memoria.

Stato: NON FUNZIONA in modo affidabile (dato di Whyed del 04/11). Problemi aperti: doppia risposta di Alexa, blocco quando sta per parlare, token sprecati. Da fare: far parlare Alexa senza doppie risposte; capire perche Alexa non capisce cosa sta succedendo.

## WhyMotion
- [ca92ffcd, 30/09] Il file contiene il dossier operativo "05 WHYMOTION/DOSSIER-OPERATIVO.md": stile giapponese minimale, vettoriale piatto, masse nere, linea finissima, dettagli in negativo; "una forma persiste e cambia funzione".
  - ATTENZIONE: questo stile entra in conflitto con la regola di memoria "MAI SCRITTE GIAPPONESI" (niente kanji, timbri, sole rosso, torii, onde). Da segnalare a Whyed.
- [ca92ffcd, 30/09] Fase Sonnet: un agente (whymotion o general-purpose con sonnet) costruisce le scene da 10,5 a 60,1 s seguendo DESIGN.md, BEATS.md e i sistemi pronti in src/film.html (rullo, sottotitoli, parole stirate, pillole). Deve anche fare: nodi ingranditi, sole spinoso a mezzitoni in SVG, silhouette dell'uomo, ribaltamento in negativo, forma liquida del sogno, finale che torna al frame 0. Piu 3 varianti del colpo centrale e del finale.
- [ca92ffcd, 30/09] Whyed: "allora vedo un leggero miglioramento... e' autoconclusivo"; "possiamo clonare la mia voce".
- Stato: non chiuso nel batch (la sessione finisce con "avevo segn...", riga troncata nella fonte).

## WhyCremisi
- [c93ae6f5, 10/10] Audit di SOLA LETTURA di WhyCremisi (E:\Dev\WhyCremisi, branch master, working tree pulito).
  - "Non assumere che VST3 di terzi debbano obbligatoriamente essere ospitati dentro WhyCremisi: verificare possibilita di controllo attraverso API della DAW."
  - Non offrire di continuare; non avviare il plugin o la DAW.
- Dati da verificare nel codice (dal file): ParameterMapper, AgentSoul, PersonalityCore, AgentWorkspace, oscpack, nlohmann/json, porta 8080, plugin.control/plugin.query, ~/.whycremisi (memoria a livelli 0-4, user_profile.json), LUFS gating, true peak; controllo DAW via AbletonOSC porte 11000/11001 (Documentazione/ABLETON.md).
- Stato: audit da completare (il file si chiude con piano di letture, nessun risultato finale).

## WhyOffice
- [cad53691, 02/10] Titolo sessione: "WhyOffice preparazione e processo creazione". Whyed: "Per lo stile e il design faremo roba pazzesca"; "tieniti pronto".
- Dettagli non estratti in questa passata (nessun contenuto operativo leggibile oltre il titolo).

## WhyWidget (app, non agente)
- [c703bc5c, 03/11] Il widget WhyWidget (C#/WPF) e in E:\Lavori\widget. Il tile iPhone e stato sostituito dal tile WhyAlexa (vedi WhyAlexa). Non e un agente.

## WhyCam (app, non agente)
- [c703bc5c, 03/11] Whyed chiede che WhyAlexa abbia "grafica simile a quella di whycam". Non e un agente. Non ci sono altri dettagli nel batch.

## WhyLocalLM e WhyConsciousness (solo citati)
- [c703bc5c, 03/11] Citati come collegati a WhyMicroeconomy/WhyMacroeconomy/WhyResearch ("futuri tool agentici... collegati a WhyConsciousness e WhyLocalLM"). Nessun compito assegnato nel batch.

## Non agenti, ma presenti nel batch
- [c703bc5c, sera 03/11] Messaggi personali su TFT e biscotti della fortuna. Non riguardano un agente.

## ALTRI AGENTI CHE NON ESISTONO
- WhyCommercialista: agente per fisco, fatture, contratti, bollo (richiesto 06/11).
- WhyMicroeconomy: conti del singolo prodotto e utente (c703bc5c).
- WhyMacroeconomy: mercato, regole, rischi (c703bc5c).
- WhyResearch: ricerca repo, skill, plugin, paper; primo da risvegliare (c703bc5c, voce #720).
- WhyAlexa: ponte Echo-PC con Claude (c703bc5c); esiste solo come codice in lavorazione, non funziona in modo affidabile.
- WhyConsciousness: citato come collegato ai tre agenti di ricerca (c703bc5c). Nessun dettaglio nel batch.
- WhyLocalLM: citato come collegato (c703bc5c). Nessun dettaglio nel batch.

## COPERTURA
Letto intero: sia nel contesto precedente sia in questa passata. Per i due file grandi la lettura e completa (1-1370 e 1-699).

| File | Righe totali | Ultima riga letta (prime 8 parole) |
|---|---|---|
| c703bc5c_2026-11-03.md | 1370 | "Quando vuoi riprovare, dimmelo. Faccio solo screen piccoli" |
| c7bb91a2_2026-08-16.md | 131 | "Le ho tolte. Valevano poco davvero:" (fonte troncata) |
| c8840881_2026-10-01.md | 25 | non riportata nel riassunto di compattazione; letto a fine |
| c93ae6f5_2026-10-10.md | 199 | non riportata nel riassunto di compattazione; letto a fine |
| c9a71b50_2026-10-01.md | 21 | non riportata nel riassunto di compattazione; letto a fine |
| ca3dbba6_2026-11-03.md | 699 | "Non lo dico io per fare il serio" |
| ca92ffcd_2026-09-30.md | 374 | "...avevo segn" (riga troncata nella fonte) |
| cad53691_2026-10-02.md | 25 | non riportata nel riassunto di compattazione; letto a fine |
| cb7d72e0_2026-10-01.md | 10 | non riportata nel riassunto di compattazione; letto a fine |
| cb86002d_2026-10-01.md | 30 | non riportata nel riassunto di compattazione; letto a fine |
| cc050b87_2026-09-24.md | 83 | non riportata nel riassunto di compattazione; letto a fine |
| cc2f4fa6_2026-10-01.md | 10 | non riportata nel riassunto di compattazione; letto a fine |

Nota: le righe "non riportata" sono file letti nel contesto precedente. L'ultima riga esatta non e stata conservata nel riassunto; il loro contenuto e gia estratto qui sopra (WhyCremisi, WhyMotion, WhyOffice, Alexa, Dama assente).
