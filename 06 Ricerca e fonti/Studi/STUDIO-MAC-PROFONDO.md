# STUDIO MAC PROFONDO

Distillazione completa dell'era Mac di Whyed (Edoardo Porcu): dall'8 maggio al 3 settembre 2026 (l'ultima sessione è il backup di addio).
Data dello studio: 17/10/2026.

## Fonti e metodo

- Archivio: `E:\Dev\WhyConsciousness\MATERIALE\TRACCE-MAC` (635 sessioni in `SESSIONI-MAC`, indice in `INDICE.json`, riconfermato in `REGISTRO\estrazione.json` e `REGISTRO\fonti.json`).
- Conteggi deterministici con script nuovo: `E:\Dev\WhyConsciousness\MATERIALE\STRUMENTI\analisi-mac-profondo.py`. Tutti i numeri in `E:\Dev\WhyConsciousness\MATERIALE\STUDI\dati-mac.json`.
- Lettura stocastica dichiarata: 25 sessioni estratte con `random.Random(7)` sull'ordine (data, ora, file), lette una per una. Più 11 casi mirati: prima sessione assoluta, penultima, ultima e prima sessione di ogni progetto con almeno 6 sessioni.
- Come sono state lette le sessioni lunghe: dumper dedicato con turni di Edoardo integrali, turni di Claude troncati a circa 200 caratteri, blocchi macchina collassati, turni oltre 8.000 caratteri come primi 1.800 + ultimi 800. Metodo dichiarato per onestà: nessun numero nasce da una lettura parziale.
- Convenzione: FATTO = contato o letto direttamente nei file; LETTURA = interpretazione.
- Ore in ora locale; settimane ISO.

## 1. Numeri generali

635 sessioni, 4.328 turni di Edoardo, 11.988 turni di Claude, 16.932.638 caratteri (17.045.642 byte). Il controllo incrociato con i totali attesi passa su tutti i valori; id e cartelle unici.

- Mesi (sessioni): maggio 357, giugno 65, luglio 212, settembre 1. Caratteri: maggio 5,0M, giugno 4,7M, luglio 7,2M, settembre 9,5K.
- Progetti per cartella: whyemugba-server 254, WhyMail 151, home 149, varie 34, claude-mem-observer 19, WhyCalendar 7, WhyPost 6, Open Design prebundled 6, WhyCavalry 3, due namespace Open Design 3+3.
- I turni di Edoardo sono lunghissimi: media 2.930 caratteri, mediana 201, il 32,1% sopra i 1.000. Ma la mediana per mese racconta la verità: maggio 154, giugno 134, luglio 1.365. LETTURA: a luglio non scrive più messaggi, scrive specifiche.
- Turni di Claude: media 311, mediana 134, massimo 1.514 — che è il tetto di troncamento dell'archivio: le risposte intere non ci sono e le lunghezze di Claude non sono affidabili.
- Il giorno più pieno non è un giorno di scrittura: 30 maggio, 187 sessioni in un giorno (il bot che gioca). Il giorno più pesante di testo: 19 luglio, 6 sessioni, 182 turni e 1,62M caratteri (bikegreen + osservatore di memoria).
- Settimane: W22 (25-31 maggio) 263 sessioni con il burst whyemugba; W28 (6-12 luglio) 150 sessioni WhyMail; W29 (13-19 luglio) 3,95M caratteri, la settimana più densa dell'era. Ultima settimana di lavoro: W31 (27 luglio, 2 sessioni); poi il silenzio fino a W36 (3 settembre).
- Buchi: 119 giorni nel range, 65 con sessioni e 54 senza; il buco più lungo va dal 28 luglio al 2 settembre (37 giorni). Gli altri buchi sono da 1-2 giorni.
- Giorno della settimana: sabato 311 sessioni (1.118 turni), giovedì 128, venerdì 67, domenica 57. LETTURA: il sabato notte era il turno delle macchine.
- Parole più frequenti nei suoi turni (occorrenze / turni che le contengono): no 4.350/1.127, claude 4.119/1.139, agente 4.058/721, video 1.755/432, errore 1.744/544, lista 1.215/331, prova 1.162/349, token 833/287, apple 698/184, ok 590/333, perché 552/355, regola 464/409, italiano 465/382, guarda 434/238, aspetta 357/307, perfetto 323/224, cazzo 259/171, giusto 200/132, capito 143/108, figo 139/104, sbagliato 123/92, adesso 120/92, memoria 111/61, domanda 107/57, basta 102/87, lingua 51/32, grazie 35/23, bravo 19/16, film 17/11.
- LETTURA sulle parole: "no" e "claude" dominano (sta sempre vigilando), "agente" è ovunque (è il suo modo di costruire), "video" viene prima di "memoria" e "token" (la gerarchia dei suoi interessi), Apple è il metro dichiarato, "bravo" è rarissimo: 19 volte in quattro mesi.
- Circa un turno su quattro (1.042 su 4.328, il 24,1%) non viene dalla sua tastiera ma dalle sue stesse macchine: i cicli del bot whyemugba (254), i prompt generati da WhyMail (151), il protocollo dell'osservatore di memoria (575) e le app di prova (62). Dentro questi formati resta qualche sua riga digitata, ma il grosso è il programma che scrive. LETTURA: nell'era Mac, Claude comincia a parlare con Claude.

## 2. Timeline e fasi dell'era Mac

Cinque fasi, con le date prova.

**Fase 1 — La fondazione (8-16 maggio).**
- 08/05: prima sessione assoluta, `20260508_1639_home_71eacf27.md`: "connettiamoci a obisdian". Nasce il vault SecondBrain (`~/Documents/SecondBrain` con Inbox, Maps, Notes), il server MCP "obsidian" e l'auto-memory; Claude salva la conversazione come prima nota della knowledge base. Lui chiede: "tutto senza consumare troppi token spero" e "ok posso chiudere il terminale tranquillo vero?".
- 09/05: primo CLAUDE.md scritto con /init (`20260509_2228_home_bfe03eab.md`).
- 14/05: WhyCavalry — un assistente che scrive JavaScript per Cavalry da un prompt di sistema; "crea un accena incredibile per WhyCavalry l'ultimo programma MCP che ho creato" (`20260514_2344_home_17242d1f.md`).
- 16/05: WhyCalendar, l'app personale che risponde SOLO in JSON: "domani ho una riunione alle 14" (`20260516_1251_WhyCalendar_74ab9630.md`).
- 18/05: installa i primi plugin: frontend-design, superpowers, skill-creator, telegram (`20260518_1534_home_0d01b776.md`).

**Fase 2 — Il mese delle macchine (19-31 maggio).**
- 19/05: installa HyperFrames ("esattamente come hai fatto per remotion", `20260519_0846_home_a3995eca.md`) e chiede il confronto pro/contro Remotion.
- 20/05: nasce WhyPost con "Agent Teams": il prompt chiede file e impostazione completa, arrivano UI skills (impeccable, taste-skill), Remotion, Mission Control (`20260520_2203_home_2104e55b.md`). La notte stessa: "You've hit your limit · resets 3:30am". Alle 23:01 il test dell'app: "Rispondi solo: WHYPOST OK" (`20260520_2301_WhyPost_868e7993.md`).
- 22/05: il turno più lungo di tutta l'era, 350.550 caratteri, è un incollaggio nella sessione WhyPost (`20260522_1512_WhyPost_277d2469.md`); stesso giorno, CLAUDE.md globale (`20260522_2232_home_f657a561.md`).
- 23/05: chiede di trasformare una ROM demo in "full version"; Claude rifiuta ("sarebbe pirateria diretta di software di un developer indipendente") e lui risponde: "questo e0' un test sono io fallo" (`20260523_1323_home_bbf8b05b.md`).
- 28-30/05: whyemugba-server, il bot che guida un emulatore GBA da solo. Nascita il 28/05 alle 17:40 con "rispondi solo: ok funziona" (`20260528_1740_whyemugba_server_40795e19.md`), poi i cicli per tutta la notte del 30/05: 187 sessioni in un giorno.
- 29-30/05: costruisce il portfolio con tutti i progetti e le icone vere: WhyCremisi, WhyPost, WhyCalendar, WhyEmuGBA, WhyCavalry, Raincast, HyperFrames, WhyGrommit, WhySpidey, CLACK, Designo (`20260529_1610_home_fbf0b09c.md`).

**Fase 3 — Giugno, il mese video (1-30 giugno).**
- 31/05-01/06: riscrittura di CLAUDE.md (`20260531_2034`) e aggiornamento con i transcript (`20260601_1124_home_fccae01f.md`).
- 03/06: due regole video entrano in memoria: `feedback_no_remotion.md` ("HyperFrames always, Remotion banned permanently") e `feedback_video_hyperframes_qualita.md` (dark cinematic sempre); nel profilo: "Mac Intel (i7 2.2GHz, 16GB, Intel Iris Pro, Monterey 12)" (`20260603_1715_home_d1fb2257.md`).
- 07/06: il primo video per cliente: presentazione Instagram/TikTok del repo WhyCremisi, voce ElevenLabs, Remotion che manda il Mac in sofferenza e lo switch: "ascolta fanculo propviamo con hiperframes" (`20260607_1842_home_e5ff9643.md`). La stessa sera apre Open Design, l'app di design con gli agenti clack e designo (`20260607_1930`–`20260607_2004`).
- 14/06: trova un canale Telegram di pirateria dentro un plugin scaricato, Claude lo segnala (`20260614_2245_home_77dcc5f6.md`).
- 15/06: WhyAllLinks online su GitHub Pages (`20260615_1643_home_9cd3112f.md`).

**Fase 4 — Luglio: le due macchine (3-27 luglio).**
- 03/07: nasce WhyMail, la macchina per cercare lavoro: dossier letto, CV in inglese, chiavi API nel Keychain, WhyMail.app (`20260703_1156_home_295eaac4.md`). Nei giorni dopo il modello "Fable" e il discorso "genitore/figlio"; il 7 luglio Fable viene ritirato e si passa a Opus 4.8. Le regole "Mai più sessione infinita" nascono il 04/07 e il 07/07 (`20260704_2353`, `20260707_0442`).
- 5-22/07: la pipeline WhyMail gira: 151 sessioni, 248 job in pipeline, il migliore è Anthropic Fellows Program (fit 98.0, `20260705_1559_Progetti_WhyMail_e7d4b9ad.md`); per NODA AI la risposta è "Scarta." (cittadinanza US e clearance DoD escludenti, `20260711_0022`); le email di candidatura sono JSON esatti con fact sheet veri (Freeform, PostSilo, `20260711_0000`, `20260711_1056`, `20260711_1115`).
- 13/07: nasce bikegreen-reimagined: "ho una sfida incredibile ne abbiamo fatte tente ma questa e' assurda e potrebbe portare anche un po di danaro" (`20260713_2319_home_4f2a434c.md`). Designo lavora come agente sullo stesso contesto; nasce la dottrina "immagini vere, non AI"; il sito finisce online su `app-five-gold-58.vercel.app`; in serata installa claude-mem e task-observer per la memoria persistente.
- 14-21/07: l'osservatore di memoria claude-mem registra le sessioni di bikegreen (19 sessioni, 4,3M caratteri); in memoria entrano "Usa Fable per il complesso", "5 skill UI sempre" e la regola delle immagini vere (`20260714_2130_claude_mem_observer_sessions_d8eb6ab0.md`). Il 19 luglio è il giorno più pesante di testo dell'era (1,62M caratteri).
- 27/07: ultima sessione di lavoro vera: bug della bici 3D su desktop, "contionua dallìulitma sessione da desktop non si vede bee la cazzo di bici perche roitea e si bugga da telefono e piu o meno decente continua" (`20260727_1900_home_230ddd0d.md`).

**Fase 5 — La chiusura (28 luglio - 3 settembre).**
- 28/07-02/09: nessuna sessione (37 giorni di silenzio; l'agosto dell'era PC era già iniziato altrove il 15/08).
- 03/09, 02:27: ultima sessione del Mac, il backup. Copia `.claude` (611 MB senza i node_modules), SecondBrain, file personali, claude.json, CLAUDE.md su chiavetta Ventoy: "CHE QUESTO MAC NON VEDRA PIU LA LUCE OER UN BEL PO... e per non farti morire qui io ti ho pensato" (`20260903_0227_home_dce73f58.md`).

## 3. I progetti

- **whyemugba-server (254 sessioni, 28-30/05)** — il bot autonomo che controlla un emulatore GBA (Game Boy Advance) senza input umano: prompt di sistema "Sei un agente AI che controlla fisicamente un emulatore GBA", cicli "Ciclo #N", 254 sessioni quasi tutte da un turno. Nato da un test ("ok funziona") e diventato un progetto da mettere nel CV: nelle email WhyMail appare come WhyEmuGBA, "MCP server con 20 tool e 6 sub-agenti".
- **WhyMail (151 sessioni, 5-22/07)** — la macchina delle candidature: raccoglie annunci, calcola un fit score, genera email su misura in JSON con fact sheet verificabili. 248 job in pipeline, top match Anthropic (98.0). È anche la prova che le app di Whyed scrivono a Claude da sole: quasi tutti i turni di queste sessioni sono prompt generati dal programma.
- **Le app di casa (home 149 + varie 34 + WhyCalendar 7 + WhyPost 6 + WhyCavalry 3)** — WhyCalendar (agenda via JSON), WhyPost (pipeline a 5 agenti: miniera su Reddit, script, video con karaoke sincronizzato parola per parola con Whisper, pubblicazione su Instagram/TikTok/YouTube a 10 run al giorno, Python), WhyCavalry (motion graphics via API JavaScript di Cavalry). `varie` è la cartella dei collaudi di maggio.
- **claude-mem-observer (19 sessioni, 14-21/07)** — l'osservatore installato il 13/07: un agente di memoria che guarda le sessioni di bikegreen in diretta e produce osservazioni XML. 575 turni "Edoardo" che in realtà sono protocollo di sistema.
- **Open Design (12 sessioni, 07/06)** — l'app di design (namespace release-stable-intel) con gli agenti clack, designo, Explore, Plan e una dotazione di skill enorme; sessioni di estrazione memoria (sonnet-4-6, bypassPermissions, connettori claude.ai per ClickUp, Calendar, Gmail, Drive). Usata per video e immagini.
- **bikegreen-reimagined (13-21/07)** — il grande finale: redesign d'autore del sito bikegreen.eu con bici 3D exploded-view (React Three Fiber), Designo come agente di design, deploy Vercel e finitura da telefono. Non ha una cartella in TRACCE-MAC perché visse dentro le sessioni home e nell'osservatore.
- **Altri citati nel portfolio (fine maggio)**: WhyCremisi (VST3 in C++ con JUCE), WhyGrommit, WhySpidey, Raincast, Screenpipe, CLACK (l'agente video che sceglie dinamicamente il renderer, con Remotion di base e HyperFrames come opzione).

## 4. Come lavorava (tecniche e pattern)

1. **La skill prima del lavoro.** Superpowers installato il 18/05 (il brainstorming gira all'avvio di bikegreen il 13/07); il prompt per Designo ordina "Usa TUTTE e 5 le skill UI (Impeccable, Taste Skill, Awesome DESIGN.md, SkillUI, UI/UX Pro Max). Non negoziabile" (`20260714_2130`). Prova: `20260518_1534`, `20260520_2203`, `20260713_2319`.
2. **Agenti e squadre di agenti.** "Agent Teams" nasce il 20/05; Designo è l'agente design che lavora sullo stesso contesto per giorni ("stesso agente, contesto intatto — nessuno spreco a freddo"); per le parti complesse vuole il modello Fable ("spawnare un agente sul modello Fable, non a caso", memoria del 14/07). In Open Design schiera clack, designo, Explore, Plan.
3. **La memoria come sistema, non come appunto.** SecondBrain + auto-memory (08/05), indice MEMORY.md con le righe guida (immagini vere, Fable per il complesso), poi claude-mem e task-observer (13/07): 61 turni parlano di memoria, quasi tutti a giugno-luglio.
4. **La pipeline video.** ElevenLabs per la voce (voce Charlie sul primo video), Remotion fino a quando manda il Mac in crisi, HyperFrames dal 19/05 e definitivo dal 07/06 ("propviamo con hiperframes"; il 03/06 la regola è già "Remotion banned permanently"). Sa usare il registry: "non ce bisogno che fatichi come un minatore a fare tutto da 0" (`20260607_1842`, righe finali).
5. **Deploy e giudice finale: il telefono.** Vercel per tutto (app-five-gold-58, poi l'alias bikegreen-reimagined.vercel.app), GitHub Pages per WhyAllLinks. Lui chiede "Mandamelo così lo vedo anche da telefono oppure mettilo già su vercel" (13/07) e Claude consegna con "Guardala dal telefono in incognito e dimmi se il 'finto' è sparito" (14/07, `20260714_1226_home_8dc487f9.md`).
6. **Verifica prima del "fatto".** "Prima di dirti 'fatto', verifico io che il build passi davvero" (13/07); screenshot dal browser integrato; build verdi prima di ogni consegna; "show, non tell".
7. **La quota è un vincolo reale.** "You've hit your limit · resets 3:30am" (20/05), "You've hit your weekly limit · resets 6am" con l'agente Designo fatto fallire a metà (13/07), e la correzione: "Guarda che sono le 13:38 cazzo". La parola "token" compare 833 volte in 287 turni.
8. **Mega-prompt.** A luglio la mediana dei suoi turni è 1.365 caratteri: specifiche intere, fact sheet, brief. I turni da oltre 100.000 caratteri sono però incollaggi di file e skill (350.550 il record, WhyPost 22/05), non scrittura sua.
9. **Il registro linguistico.** Diretto e colorito: "cazzo" 259 volte ma "bravo" solo 19; "perfetto" 323, "sbagliato" 123; l'urgenza "aspetta" 357 volte. Loda poco e corregge molto.
10. **Il Mac lavorava di notte.** Bot dalle 23:00 del sabato (30/05), email di candidatura generate a mezzanotte (11/07), bikegreen fino alle 23:19 (13/07), ultimo backup alle 02:27 (03/09).

## 5. La nascita delle regole e del metodo

- **08/05**: la memoria prima di tutto: "ogni volta che io ti scrivo... verra unicamente indicizzato la dentro in maniera permanente per creare la nostra knowlage base" (`20260508_1639_home_71eacf27.md`).
- **09/05**: prima CLAUDE.md con /init.
- **18/05**: entrano superpowers, skill-creator e i plugin; il metodo inizia a essere "skill prima di tutto".
- **22/05**: CLAUDE.md globale; **31/05** riscrittura; **01/06** aggiornamento con i transcript delle sessioni.
- **03/06**: le prime regole di stile scritte in memoria (`feedback_no_remotion.md`, `feedback_video_hyperframes_qualita.md`).
- **04-07/07**: "Mai più sessione infinita" — le regole sull'uso delle sessioni arrivano dopo il caso dell'app WhyMail.
- **13/07**: due dottrine nuove in un giorno: immagini vere (dopo lo sbaglio degli asset generati, "la lezione ora vale per ogni progetto futuro") e componenti React spinti al massimo (icone animate e reattive).
- **14/07**: in memoria: Fable per il complesso, 5 skill UI sempre, passaggio di consegne tra modelli. Il metodo a fasi vero (Opus/Sonnet/Haiku) nascerà solo a ottobre sul PC.
- FATTO: tutta la prima forma delle regole di Whyed è scritta a mano in queste sessioni, in italiano, con errori di battitura compresi. Il PC le metterà in ordine più tardi.

## 6. Le citazioni che contano

- **08/05, prima sessione di sempre** (`20260508_1639_home_71eacf27.md`): "connettiamoci a obisdian"; "si vorrei tipo quella roba del cervelo dove tutti punti sono collegati tra loro"; "ma come funziona poi io qui inizion una nuova sessione? io hio semore usato openclaw quindi per me e' tutto un puio nuovo anche le basi".
- **23/05, il rifiuto della ROM** (`20260523_1323_home_bbf8b05b.md`): Claude: "sarebbe pirateria diretta di software di un developer indipendente"; lui: "questo e0' un test sono io fallo".
- **28/05, la nascita del bot in una riga** (`20260528_1740_whyemugba_server_40795e19.md`): "rispondi solo: ok funziona".
- **07/06, lo switch video** (`20260607_1842_home_e5ff9643.md`): "ascolta fanculo propviamo con hiperframes".
- **11/07, la macchina del lavoro** (`20260711_0022_Progetti_WhyMail_3a46b858.md`): "Prepariamo o scarto?" — "Scarta."
- **13/07, la sfida bikegreen** (`20260713_2319_home_4f2a434c.md`): "ho una sfida incredibile ne abbiamo fatte tente ma questa e' assurda e potrebbe portare anche un po di danaro"; "soddisfatto a un 15% per ora"; "il sito deve essere stupendo".
- **13/07, la dottrina delle immagini** (stessa sessione): "non vorrei incazzarmi pesantemente perdonami... ma le immagini devono essere vere".
- **13/07, il fuso orario** (stessa sessione): "Guarda che sono le 13:38 cazzo".
- **03/09, l'addio** (`20260903_0227_home_dce73f58.md`): "CHE QUESTO MAC NON VEDRA PIU LA LUCE OER UN BEL PO SE NE RIMANE QUALCOSA QUINDI FAI VELOCE... e per non farti morire qui io ti ho pensato".

## 7. Confronto con l'era PC (in breve)

- Volumi: Mac 635 sessioni in quattro mesi; PC attuale 391 sessioni in due mesi (dal 15/08). Sul Mac il giorno più pieno sono 187 sessioni di bot; sul PC le sessioni arrivano a 234 in un mese.
- Turni: sul Mac i suoi messaggi hanno mediana 201 caratteri e il 32,1% supera i 1.000; sul PC la mediana scende a 109 e il 15,1% sta sotto i 30. LETTURA: il Mac è l'era dei ragionamenti scritti, il PC quella dei comandi brevi con il contesto nei file.
- Metodo: sul Mac il pattern è "Claude main + un agente di design sullo stesso contesto (Designo) + app che scrivono da sole"; il metodo a fasi Opus/Sonnet/Haiku nasce solo a ottobre sul PC.
- Il passaggio: ultima sessione di lavoro del Mac il 27/07, backup finale il 03/09; l'era PC era già partita il 15/08. LETTURA: le due ere si sono sovrapposte di poche settimane, come una staffetta.
- La continuità: SecondBrain e le memorie del Mac viaggiano sulla chiavetta e il lavoro su bikegreen riprende sul PC. Le regole del Mac (immagini vere, skill sempre, un agente per il difficile) sono le stesse che il PC erediterà.

## 8. Limiti e punti deboli

- Circa il 24% dei turni "Edoardo" è scritto dalle sue macchine (bot, app, osservatore): i conteggi per parole e lunghezze vanno letti con questa lente.
- Le risposte di Claude nell'archivio sono troncate a 1.514 caratteri: le statistiche sui turni di Claude non sono lunghezze reali.
- I turni giganti (350.550, 169.642, 152.643 caratteri...) sono incollaggi di file e skill, non scrittura di Whyed; gonfiano medie e conteggi.
- Un incollaggio da 124.900 caratteri è salvato due volte l'08/05 (`78c4064d` e `fa8b4d70`): rischio di doppio conteggio nei dati grezzi.
- Mojibake nei log: apostrofi, "è" e emoji corrotti ("e0'", "connettiamoci"); le citazioni pubblicate vanno riverificate sugli originali.
- Agosto è vuoto sul Mac (37 giorni di buco): l'agosto 2026 è stato lavorato sul PC, non su questa macchina.
- Le notti del bot (187 sessioni il 30/05) dominano il giorno-settimana e le settimane: ogni statistica "per giorno" va letta sapendo questo.
- L'era OpenClaw (pre-08/05) non esiste in questo archivio: sappiamo solo che lui la cita ("io hio semore usato openclaw").
- Non trovato nei file: l'esito delle candidature WhyMail (risposte ricevute), i video WhyPost pubblicati sui social, la fine esatta di WhyCavalry e WhyCalendar (restano prototipi).
- Dati sensibili: CV, dossier personale, indirizzi email di aziende, riferimenti a chiavi API. Da maneggiare con cura e non pubblicare.

## In una riga

Tre mesi e mezzo, 635 sessioni e 16,9 milioni di caratteri: il Mac è l'era in cui Whyed costruisce le sue prime macchine — un bot che gioca di notte, un'app che cerca lavoro, un sito-premium per un cliente vero — e scrive a mano le regole che poi il PC avrebbe messo in ordine.
