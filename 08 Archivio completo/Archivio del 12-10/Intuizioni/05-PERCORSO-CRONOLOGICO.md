# WhyOffice: il percorso, tappa per tappa (02/10/2026, ore 17)

Scritto da Claude, in sola lettura sul lavoro di Codex. Orari: ora italiana (le sessioni Codex salvano in UTC, qui sono già +2).
Come leggere lo stato: **FATTO** = codice che gira e provato. **SOLO SCRITTO** = documento, nessun codice. **MANCANTE** = non esiste né come codice né come testo preciso.

---

## Cosa stiamo costruendo (in breve)

1. WhyOffice è un ufficio 3D dove entri nel tuo mondo: ogni sessione di Claude o Codex è una persona seduta a un tavolo, con badge e computer.
2. Non è un gioco e non è uno strumento per repo GitHub. È serio: serve a costruire cose vere nella vita reale.
3. I dipendenti (agenti) hanno identità che resta: SOUL, MEMORY, livello, in futuro sogni, voce, amicizie.
4. Il Claude della sessione ha il nome della sessione, coordina e fa partire gli agenti. Gli agenti lavorano 24 ore su 24, ma dentro i limiti reali dei piani.
5. I guardiani (modelli leggeri, Haiku o Gemini) contano i token, controllano gli altri e fanno risparmiare. Obiettivo vincolante: mai più restare senza limite giornaliero o settimanale.
6. WhyOcto diventa il telefono e la chat dei dipendenti: si scrivono, si vedono, parlano, e tu intervieni quando vuoi.
7. Le stanze portano alle cartelle del tuo PC. I quadri sono schermi veri e interagibili: terminale, Chrome, video, codice. Si dividono e si ricompongono con animazione.
8. Piani dedicati: API gratuite (squadra di agenti), Codex per le immagini con Gemini, MiroFish per le predizioni, un OS di controllo nel tuo ufficio.
9. Prima i dati veri (sessioni, token), poi la bellezza. Il lag va risolto su iPad e iPhone veri.
10. **Esiste già e funziona** (ramo `whyoffice-vero`, commit fa99989, cartella `E:\Dev\WhyOffice-lavoro`): ufficio 3D di agent-office; sessioni Claude e Codex lette in sola lettura con consumo proprio/figli/totale (10 test su 10 passano, typecheck pulito); Sala dei tavoli con un guardiano a regole fisse; agenti con SOUL.md e MEMORY.md che restano; tutte le stanze con teletrasporto; loft con regia a 9 schermi; app Messaggi sul telefono del gioco; joystick e tocco per iPad; fluidità migliorata (7 fps a 13-16 fps con CPU rallentata, non ancora provato sul telefono vero); logo ufficiale; ufficio vero sulla porta 4600.
11. **Esiste solo come documento**: tutto il resto (guardiano dei limiti, WhyOcto collegato, social, POV, API gratuite, MiroFish, WhyOerai, OS, schermi interagibili del PC, italiano, accesso Google).
12. Nota: i documenti di Codex stanno in `E:\Dev\WhyOffice\why` (ramo main, non tracciati). Il codice sta nel worktree `E:\Dev\WhyOffice-lavoro`. Sono due posti diversi.

---

## Fonti lette

- Sessioni Codex dal 29/09 al 02/10: **135 file**. Di questi **82 sono valutazioni del guardiano di Codex** (controlli automatici, non conversazioni con Whyed: riconosciute e scartate). Restano **53 sessioni vere**. Lette in ordine, con tutti i messaggi di Whyed: **14** (quelle su WhyOffice, WhyOcto, guardiani, agenti). Le altre sono video, voce, vetrina: viste solo dal primo messaggio.
- Sessioni che parlano di WhyOffice: 4 vere (raccolta idee 00:10, secondo reset 00:15, scansione due settimane 03:55, deep research 14:52) più copie e controlli.
- File: VISIONE, CHECKLIST (521 righe, 7 voci spuntate su 137), REGISTRO-GPT, DIREZIONI, PASSAGGIO, STANZE; in `why`: PIANO, 01-SPECIFICA, 02-IDEE, 04-RICERCA (31 sezioni), PRONTI, CONTRATTO, FLUIDITA, MATERIALE (originali dei prompt).
- Git: `E:\Dev\WhyOffice` (main, ultimo commit 99793e8) e worktree `WhyOffice-lavoro` (fa99989). Memorie: whyoffice-visione, whyocto-mai-abbandonare, agente-locale-why-hermes, octo-chat-agenti.

---

## Prima di WhyOffice: WhyOcto e i guardiani (29/09 - 01/10)

### 29/09, mattina e pomeriggio. WhyOcto nasce come canale unico
- **Whyed (circa 18:19)**: "la chat che abbiamo creato per parlare con te, WhyOcto è progettata in modo che possiate parlare e avere un raffronto da un unico canale".
- **Fatto**: Octo in `E:\Dev\Octo` (server.js 434 righe, octo.js 101, consulenti.js 113). Chat persistenti, notifiche live (SSE), `/api/send`, `/api/nuovi` (solo non letti), `/api/lavori`. Claude e Codex scrivono con `octo.js scrivi`. Avatar dei 12 membri, ruoli: Codex per le immagini, Gemini e Groq per pareri veloci.
- **Codex**: il 29/09 20:04 fa l'art director del brief WhyOcto (`E:\Dev\Octo\ricerca\09-whyocto-parere-codex.md`, verdetto "A Occhio con la grammatica di B Griglia").
- **Stato**: FATTO (codice che gira, sempre acceso dal 30/09, porta 80).

### 29/09 sera. Il guardiano sbaglia
- Il guardiano di Codex (Gemini flash, `E:\Lavori\protesi`) aggiunge da solo la voce #329 "Abbandonare WhyOcto". Whyed il 01/10: "non ha senso, è gravissimo". Voce tolta, blocco messo in `protesi/lista.js`.
- **Regola nata qui**: WhyOcto non si abbandona mai. Un guardiano non decide da solo cosa tagliare. Vale per i guardiani di WhyOffice.
- **Stato**: FATTO (blocco in lista.js). Nota: questo è il guardiano delle voci della lista, non il guardiano dei token di WhyOffice.

### 29/09 e 30/09. Primi passi sul risparmio di token
- Whyed: "d'ora in poi potremmo lavorare definitivamente senza che il limite ci blocchi"; Claude cervello, Sonnet e Haiku tentacoli per il meccanico (memoria octopus-un-cervello-tanti-tentacoli). Il 30/09 Codex indaga perché Claude ha finito il credito giornaliero in meno di 15 minuti.
- **Stato**: SOLO SCRITTO come regola di lavoro. Il seme di tutto il discorso guardiani.

### 30/09 - 01/10. Fonti recuperate
- Codex raccoglie chat, ZIP di ChatGPT, sessioni Claude, paper. Nasce il sistema "Why locale" (JEV, Hermes, CLM-8B) in `C:/Users/[utente]\AI-LOCALE` (documenti 00, 01, 02).
- **Stato**: SOLO SCRITTO (specifica). Non entra nella GTX 1050 ora: resta fase lontana.

---

## WhyOffice

### 01/10, giorno. La base: agent-office
- **Claude**: clona agent-office (MIT) in `E:\Dev\WhyOffice`, repo privata `OfficialWhyEd/WhyOffice`. Commit 539bc1f skin Why (18:47), 0f1dc15 stanza Vetrina con i video sui muri (22:02), c7e3fcc piano in 10 fasi e `AVVIA-WHYOFFICE.cmd` (23:55).
- **Cosa c'era già in agent-office**: piani con ascensore, lavoratori con terminale, costo per lavoratore (`usage.ts`), limiti Claude 5 ore e settimana (`limits.ts`), agenti che gestiscono agenti (MCP `office-workers`), sala riunioni, quadri, telecamere, voce, vista 2D `/lite`.
- **Stato**: FATTO (codice che gira).

### 01/10, 22:12. Whyed apre la sessione "raccolta idee"
- **Whyed**: "questa sessione servirà a raggruppare le idee per whyoffice da shiftare in maniera giusta a claude".
- **Codex**: crea la checklist `E:\Lavori\WHYOFFICE-CHECKLIST-01-10.md`. Segna WhyOffice in DA FARE ORA (#405, #410).
- **Stato**: SOLO SCRITTO (lista).

### 01/10, 22:37. Il messaggio fondativo (quasi per intero)
- **Whyed**: "Whyoffice è diventata priorità perché da lì è un sistema per entrare nel mio mondo e incominciare ad avere le sessioni correnti [...] metteremo dei dipendenti a fare delle ricerche e anche codex e letteralmente si muovono [...] stocastiche non deterministiche ma quando lavorano deterministiche come esseri umani ma coscienti di essere delle AI [...] quel clone che ora è in un ramo starà nella sua repo WhyOffice [...] ogni dipendente deve avere il badge della sessione e magari dividerli per tavoli ma comunque possono comunicare tutti come un ufficio [...] un ambiente virtuale uguale al mio pc con vari piani con stanze che portano a cartelle [...] anche teletrasportarsi [...] api di gemini che lavorano tutte in altri piani [...] sessione principale e subagenti come sonnet e haiku [...] una stanza segreta con tutti i file [...] quadri interagibili html [...] il mio ufficio personale con le telecamere in ogni stanza [...] estremamente realistico [...] agenti che costruiscono le stanze".
- **Codex**: 51 punti in checklist.
- **Stato**: SOLO SCRITTO. Qui nascono quasi tutti i requisiti.

### 01/10, 22:39. Quadri, pause, editing
- **Whyed**: gli agenti in pausa possono "guardare i quadri, che sono praticamente lavori di altri agenti"; classifica "top tier di consumo, efficienza"; "sistema di editing interno per magari un giorno mettere in live tutto".
- **Codex**: 7 punti aggiunti.
- **Stato**: SOLO SCRITTO.

### 01/10, 22:57. Le critiche dopo la prova
- **Whyed**: "ora come ora Whyoffice non c'entra niente [...] più onesto per le repo più tosto che il sistema locale mio. A parte il fatto che sia molto molto lento e laggoso [...] molto laggoso".
- **Codex**: critiche in checklist e DA FARE ORA. Alle 23:01 Whyed chiede di sbirciare cosa ha fatto Claude: Codex trova rete di casa via WhyOcto (commit 998af40), prova solo con iPad/iPhone emulati in Chrome, nessuna correzione del lag, nessun collegamento col sistema locale.
- **Stato**: critica registrata. Problema APERTO a quell'ora.

### 01/10, 23:05 - 23:14. Chat condivisa con ChatGPT
- **Whyed**: "rimani in ascolto, segnati quello che dico [...] metti da parte anche le idee di gpt".
- **Codex**: legge 7 messaggi della chat condivisa. Checklist a 10 categorie e 27 proposte GPT, divise da quelle di Whyed. Logo con Aphelios (5 varianti chieste, nessuna scelta).
- **Stato**: SOLO SCRITTO.

### 02/10, 00:15 - 00:43. Logo e iPad (lavoro di Claude)
- Commit e0fa42e logo ufficiale (`why/logo/whyoffice-logo-ufficiale.png`), 998af40 apertura in rete di casa, `why/prova-ipad.mjs`. Tasto WhyOffice dentro WhyOcto: è solo un redirect che apre l'ufficio.
- **Stato**: FATTO (provato con emulazione, non su dispositivo vero). Il secondo logo con Aphelios è MANCANTE.

### 02/10, 00:26 - 00:40. Specifica per Claude
- **Whyed**: "continua con lo sviluppo e cerca come indirizzare nel modo migliore Claude con le mie richieste perché la repo è una base almeno per l'ambiente 3D [...] in maniera molto molto approfondita capendo esattamente cosa voglio".
- **Codex**: `why/01-SPECIFICA-WHYOFFICE.md` (19 sezioni), passaggio breve in `PIANO.md`. Propone il primo blocco: sessioni già aperte, badge, subagenti, cartella non Git, quadro vero, riavvio senza doppio conteggio, lag. Ordine tecnico A-F (sezione 15). Lavoro #425 FATTO come preparazione.
- **Stato**: SOLO SCRITTO.

### 02/10, 00:55 - 01:11, poi 02:39 - 02:56. Le 100 idee e il telefono
- **Whyed**: "proponi altre 100 idee selezionate e ripensate 30 loop". Poi: "se qualcuno viene nel mio ufficio a dirmi qualcosa lo faccio sedere davanti a me [...] possono mandarmi messaggi sul telefono del gioco o chiamarmi [...] risultati o screen". Poi: "ma lo avevo scritto..." e "mi sembrano un po' blande".
- **Codex**: `why/02-IDEE-COMPLEMENTARI.md`, 100 voci approfondite e 30 trasversali. Ammette di aver trattato come nuovo un requisito già detto. Lavoro #428 (colloquio e telefono).
- **Stato**: SOLO SCRITTO.

### 02/10, 03:55 - 04:31. Scansione di due settimane
- **Whyed**: "fai una scansione di tutto quello che è stato fatto da 2 settimane [...] in ordine cronologico [...] un file html che salva le cose che faccio [...] molte cose si sono perse".
- **Codex**: `E:\Lavori\recupero\01-MEMORIA.html`: 4.378 messaggi, 303 documenti, 36 idee ritrovate, 10 dubbi. Lavoro #427 FATTO. Chat non esportate e materiale sul Mac: MANCANTI.
- **Stato**: FATTO come documento.

### 02/10, 06:25 - 06:30. Il piano API e la correzione
- **Whyed**: "spero abbia considerato [...] fall back dei modelli e [...] quella famosa repo che dà accesso a tantissime api gratuite e c'è anche opencode". Poi: "non un agente va in fall back ma vari insieme che collaborano [...] composizione identitaria [...] simile a openclaw".
- **Codex**: sezione "Piano API gratuite" e "Correzione prioritaria": il piano è una squadra organizzata, API e fallback sono solo la parte tecnica. Candidati: FreeLLMAPI, LiteLLM, OmniRoute.
- **Stato**: SOLO SCRITTO. Nessuna chiave creata, nessun router installato.

### 02/10, 08:30 circa. Claude prepara PRONTI.md
- Commit 03207de, 2a1fc43, 21cbe59: `why/PRONTI.md` (foglio di battaglia), stato verificato dei test (457 ok, 56 falliti già sul codice originale, problemi Windows), commit 99793e8 "lag solo su iPad, movimento iPad, strumento serio".
- **Whyed**: il lag è SOLO su iPad, sul PC gira perfetto; "non è un gioco, è serio".
- **Stato**: FATTO come documento.

### 02/10, 13:00 - 14:50. Claude costruisce (worktree `WhyOffice-lavoro`, ramo `whyoffice-vero`)
Questa è la parte di codice vero. Ogni riga è nel git del worktree.
- 144184b (13:06): modulo `src/server/sessioni` (492 righe) che legge `~/.claude/projects` e `~/.codex/sessions` in sola lettura, con cursori su disco; `src/server/agenti` (163 righe: SOUL.md, MEMORY.md, livello); client `features/sessioni`, `tavoli`, `stanze`, `teletrasporto`, `telecamere`; `tests/sessioni.test.ts` (10 test, passano, riverificato ora); `why/03-CONTRATTO.md`.
- 68a77dc (13:14): iPhone come iPad, joystick (`features/tocco`).
- f45ea59 (13:20): loft più grande, regia con 9 schermi.
- 9c924a3 (13:33): `features/telefono`: app Messaggi con le sessioni in attesa.
- a7ca2c6 (13:37): pixel ratio che si adatta ai frame.
- 5bff4d6 (13:44): logo ufficiale ovunque, si apre come app dalla Home.
- 5b6ec01 (13:56) e fa99989 (14:47): logo fermo, shader pronti prima della porta.
- a559552 e 8931b0d (14:18): Sala dei tavoli, un tavolo per sessione, agenti con anima, guardiano a regole fisse (più di due figli recenti, attesa lunga, turno fermo); feste spente.
- 10eaaa2, 0ba585e, 7541d7a, f1f2ee2, 791068e (14:10 - 14:26): fluidità (mirino limitato, three-mesh-bvh, contorno senza doppio giro, ombre un frame su tre su touch, brotli e ETag). Misure con CPU 6x: da circa 140 ms (7 fps) a 60-77 ms (13-16 fps). Documento `why/FLUIDITA.md`; misure vere in `why/misure/2026-10-02.jsonl` (144 righe, quasi tutte emulate).
- Ufficio vero sulla porta 4600 con la versione nuova (`E:\Dev\WhyOffice-prova\avvia-4600-nuovo.ps1`); 4601 per le prove.
- **Stato**: FATTO per sessioni, tavoli, agenti persistenti, stanze, loft, telefono, tocco, logo. **FATTO ma non provato su dispositivo vero**: fluidità iPad e iPhone (obiettivo 30 fps non dimostrato), joystick. Tutto sul ramo, **non unito a main**.

### 02/10, 14:52. Whyed: deep research
- **Whyed**: "fai una deepreserch di tutto quello che voglio specificatamente per WhyOffice senza sbagliare". Poi 15:10: "sono stato chiarissimo su tutto, non sbagliare e non fraintendermi". 15:11: "soprattutto le mie richieste, i miei prompt scritti d'appertutto".
- **Codex** (sessione attiva `[CHIAVE RIMOSSA]`): `why/04-RICERCA-APPROFONDITA-WHYOFFICE.md`: 58 requisiti, 51 fonti, 20 sezioni. Poi sezione 21: ritrova i prompt originali in Claude, Codex, ChatGPT, OpenClaw e Mac (originali in `why/MATERIALE/05-PROMPT-ORIGINALI-WHYOFFICE-20261002.json`). Lavori #452 e #453.
- **Stato**: SOLO SCRITTO. Dichiarato esplicitamente: "programma invariato".

### 02/10, 15:35 (sez. 22, #454, #455). L'ecosistema completo
- **Whyed**: "Claude Pro che è il principale poi codex un sacco di api di gemini e groq [...] devono avere tutti il loro account il loro profilo i file come quelli di open claw non solo soul identity e memory e che facciano sogni se riposano ma nel tempo [...] token e gestione e guardiani [...] ottimizzazione continua e design sempre meglio [...] una stanza per ogni cosa con tutti quadri con schermi [...] gli accessi vanno sistemati: dallo stesso tablet risultano due persone dentro sono sempre io [...] è rimasto tutto in inglese [...] la fase di personalizzazione è ancora blanda [...] cose che riferiscono a PR perché sono nate le GitHub".
- **Codex**: sezione 22. Il doppione sul tablet diventa #455 (pista nel percorso WebSocket, non riprodotto né corretto).
- **Stato**: SOLO SCRITTO. #455 MANCANTE come correzione.

### 02/10, 15:49 (sez. 23, #456). Schermi interagibili
- **Whyed**: "tutto non deve essere solo uno streaming [...] sulla tv ho messo il terminale ma devo poterlo anche usare [...] tutto ciò che è aperto sul PC e vederlo lì e anche da telefono o iPad [...] una stanza dedicata a Google Chrome ricerche e tutte le pagine aperte [...] se c'è solo una finestra aperta lo schermo sarà grande, se ce ne sono 2 ci saranno 2 schermi e si dividono, non è mai istantaneo, con animazioni [...] più ce ne sono più si rimpiccioliscono".
- **Codex**: sezione 23. Nota: il canale input (`term.input`) c'è solo per i worker collegati; finestre del PC e Chrome non coperti.
- **Stato**: SOLO SCRITTO. MANCANTE come codice (esiste solo la TV col terminale della base).

### 02/10, 15:55 - 16:09 (sez. 24, #458-#460). La priorità: token, sessioni, contesto
- **Whyed**: "migliorare confusione su cosa più importante gestione token da WhyOffice e sessioni e worker [...] collegare GitHub e Claude Code e fare l'accesso con Gmail e rendere WhyOffice ufficialmente brevettato e coperto da copyright [...] tutto in italiano [...] una stanza gigante solo per GitHub [...] nella sessione c'è un Claude generico che gestisce la sessione [...] gli agenti li fa partire la sessione stessa [...] 24/7 con gestione di token estremamente avanzata, ricompensa, tierlist, leaderboard [...] il contesto [...] diviso tutto per lavoro, se quel tavolo lavora a WhyMotion lì ci sono anche le informazioni nei cassetti, nei PC". Risposta al bottone: "Sì, accesso con Google".
- **Codex**: sezione 24. Guardiani #445 e italiano #446 rimessi in DA FARE ORA. #458 GitHub e Claude Code, #459 accesso Google, #460 tutela (valutazione brevetto, senza dichiarare brevetto ottenuto).
- **Stato**: SOLO SCRITTO.

### 02/10, 16:09 (sez. 25, #461, #462). Occhi, POV, Widget, supervisori
- **Whyed**: "stanze per designo e per WhyMotion dove potranno lavorare assieme, appuntare e guardare fisicamente con i loro occhietti [...] io dal mio ufficio posso vedere il POV di ognuno degli agenti e vedere come stanno e la loro efficienza [...] una stanza per il widget con le cose da fare dove io posso spostarle [...] agenti che controlleranno altri agenti, i guardiani [...] modelli leggerissimi come Haiku o Gemini [...] dovranno controllare e allineare costantemente gli agenti fino a che non impareranno".
- **Codex**: sezione 25. Nota onesta: nel codice ci sono le telecamere di stanza (e ora la regia a 9 schermi di Claude), ma non c'è prova che un agente "veda" il proprio POV.
- **Stato**: SOLO SCRITTO. Telecamere fisse FATTE (base); POV agente MANCANTE.

### 02/10, 16:17 (sez. 26, #463). Piano Codex per le immagini
- **Whyed**: "un piano dedicato solo a codex dedicato alla ricerca e creazione immagini. Codex le crea sul browser con gemini con direzione precisa e referenza della vetrina [...] poi fa lo sfondo trasparente se serve e aumenta al massimo la qualità".
- **Stato**: SOLO SCRITTO.

### 02/10, 16:22 - 16:34 (sez. 27, #464-#469). API gratuite, OS, Chrome fisico, WhyDoomScroll
- **Whyed**: "un piano dedicato solo ed esclusivamente a tutte le api gratuite e proprio lì dentro [...] una stanza che lavora solo alla ricerca di api e creazione di agenti [...] controllata magari da uno o 2 agenti haiku [...] nel mio ufficio un grande schermo [...] un OS da sviluppare costruito con le mie referenze, fatto con WhyMotion e Designo [...] ogni piano gestito da un modello leggerissimo [...] Codex gestirà nel suo reparto la creazione e brand identity di ogni stanza [...] creazione su gemini in chrome (fatto direttamente da un agente che vedo sul browser) [...] l'estensione in chrome [...] per codex che per Claude deve essere legge [...] WhyDoomScroll che li fa rilassare [...] li vedo in pausa guardare o da telefono o dal loro portatile".
- **Codex**: sezione 27. Verifica sul PC: estensioni Claude e ChatGPT presenti. Avvisa: Gemini e Groq hanno quote per progetto o organizzazione, più chiavi non moltiplicano la capacità.
- **Stato**: SOLO SCRITTO. Estensione Chrome: presenza verificata, nessun collegamento.

### 02/10, 16:34 - 16:46 (sez. 28, #470). WhyOcto e WhyOffice
- **Whyed**: "QUI ENTRA IN GIOCO UNA CONNESSIONE FONDAMENTALE DA FARE: WHYOCTO E WHYOFFICE. Il sistema di messaggistica è perfetto per essere integrato. Loro che si mandano messaggi, io che posso interagire con loro [...] se sono vicini parlano tra di loro [...] si crea automaticamente una chat tra quei due agenti [...] facendo attenzione ai token [...] il sistema meno costoso e più real time per tenere conto dello usage limit [...] ci sarà un guardian che farà solo quello: bilancerà token di ogni agente, equivalenti di consumo ed efficienza".
- **Codex**: legge Octo. Trova: chat persistenti, SSE e invio già pronti; il pulsante WhyOffice in WhyOcto è solo un redirect; **la lettura compatta (`/api/nuovi`) azzera i non letti anche se mostra solo una parte dei messaggi**: serve distinguere salvato, consegnato, letto davvero. Quote misurate alle 16:38: Claude 95% sulle 5 ore (settimana 65%), Codex 74% (settimana 21%).
- **Stato**: SOLO SCRITTO. Collegamento MANCANTE.

### 02/10, 16:46 - 16:52 (sez. 29, #471). Social e prevenzione dei limiti
- **Whyed**: "WhyOffice introdotto intelligentemente su whyocto avrà un sistema di social media assurdo [...] foto, scrivere quello che pensano [...] le immagini postate debbono essere reali di momenti reali della giornata fatte da loro [...] amicizie, affetti, scontenti e contenti [...] gli agenti devono poter decidere di prendere pause quando vogliono [...] mai dover riscattare il limite giornaliero o settimanale, mai più [...] se succede tutto va in allarme e vengono in soccorso altri modelli".
- **Stato**: SOLO SCRITTO. Obiettivo vincolante, non ancora raggiunto.

### 02/10, 16:52 - 16:58 (sez. 30, #472). WhyOerai
- **Whyed**: "ci dovranno essere i WhyOerai che fisicamente li vedo costruire la stanza, ogni istanza, ogni cosa può essere visionata [...] di solito sono in due, si vedono, si incontrano, si scambiano idee e si influenzano".
- **Codex**: nota che la base crea le stanze da definizioni salvate (`stanze.json`); non prova il cantiere visibile.
- **Stato**: SOLO SCRITTO.

### 02/10, 16:58 - 17:02 (sez. 31, #473). MiroFish
- **Whyed**: "per le predizioni ci sarà una stanza dedicata esclusivamente a mirofish, sistema di predizione molto potente e utilizzabile dagli agenti se richiamato in consiglio quell'agente specifico".
- **Codex**: individua 666ghj/MiroFish; consumi alti dichiarati, serve Zep e un endpoint; budget del guardiano prima di ogni run. Nulla installato.
- **Stato**: SOLO SCRITTO. È l'ultima cosa fatta da Codex (file modificati alle 17:02).

---

## Tabella finale: cosa è vero oggi

| Cosa | Stato | Dove |
| --- | --- | --- |
| Ufficio 3D (agent-office), piani, terminali, costo per lavoratore, limiti Claude 5 ore e settimana | FATTO (base) | main e worktree |
| Sessioni Claude/Codex in sola lettura, consumo proprio/figli/totale | FATTO, 10 test | worktree `src/server/sessioni` |
| Sala dei tavoli, guardiano a regole fisse | FATTO | worktree `features/tavoli` |
| Agenti persistenti SOUL/MEMORY/livello | FATTO (versione base) | worktree `src/server/agenti` |
| Stanze, teletrasporto, loft con regia 9 schermi, Vetrina | FATTO | worktree |
| Telefono con app Messaggi (sessioni in attesa) | FATTO (solo sessioni, non chat tra agenti) | worktree `features/telefono` |
| Joystick e tocco iPad | FATTO, non provato su iPad vero | worktree `features/tocco` |
| Fluidità | PARZIALE: 13-16 fps con CPU 6x, obiettivo 30 | worktree, `why/FLUIDITA.md` |
| WhyOcto come chat | FATTO (Claude, Codex, Whyed) | `E:\Dev\Octo` |
| WhyOcto come canale tra i dipendenti di WhyOffice | SOLO SCRITTO (sez. 28) | |
| Guardiano dei token reale, limiti reali contro stime | SOLO SCRITTO (#445) | |
| Piano API gratuite, squadra di agenti | SOLO SCRITTO | |
| Italiano completo | MANCANTE (#446) | |
| Doppione tablet (#455) | MANCANTE | |
| Schermi interagibili del PC, stanza Chrome | SOLO SCRITTO | |
| POV degli agenti, occhi | SOLO SCRITTO | |
| Social, foto reali, pause, soccorso quote | SOLO SCRITTO | |
| WhyOerai, MiroFish, OS, WhyDoomScroll | SOLO SCRITTO | |
| Accesso Google, GitHub e Claude Code collegati, tutela | SOLO SCRITTO | |
| Unione ramo `whyoffice-vero` in main | MANCANTE | |
| Programma vero (WhyOffice.exe) | MANCANTE | |
| Secondo logo con Aphelios | MANCANTE | |
