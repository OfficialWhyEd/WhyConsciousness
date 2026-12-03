# WhyOffice: ricerca approfondita sui requisiti di Whyed

**Data: 02/10/2026. Lavoro ufficiale: #452. Riscontro dei prompt originali: #453. Precisazioni dirette: #454. Autore: Codex.**
**Esito: ricerca documentale e riscontro del codice. Nessuna implementazione, installazione, pubblicazione o modifica al programma.**

Questo documento completa la specifica esistente. La checklist ufficiale resta E:\Lavori\WHYOFFICE-CHECKLIST-01-10.md e i lavori restano in E:\Lavori. Le proposte GPT e Codex conservate in 02-IDEE-COMPLEMENTARI.md restano proposte. La ricerca non le trasforma in decisioni di Whyed.

## 1. La conclusione che guida tutto

WhyOffice è l'ambiente personale di lavoro di Whyed: un ufficio 3D abitato da dipendenti AI persistenti, collegati a sessioni, strumenti, cartelle e risultati reali del PC. Una sessione occupa un tavolo. La sessione che parla è l'orchestratore temporaneo; gli agenti che lavorano con lei hanno computer propri e conservano identità, ruoli, memoria e competenze quando la sessione cambia.

L'ambiente deve consentire di lavorare, incontrare i dipendenti, discutere risultati, telefonare, esplorare quadri, costruire stanze e organizzare squadre. La presenza virtuale e l'esecuzione reale devono restare collegate. Il piano delle API contiene dipendenti che classificano e organizzano altri dipendenti su richieste dei piani superiori. Il fallback è una risorsa della squadra.

**Raccomandazione della ricerca:** conservare il motore e i moduli esistenti; completare il collegamento al sistema locale, il ciclo di lavoro persistente e la fluidità sui dispositivi veri. Le librerie studiate sotto forniscono pezzi utili, non una ragione per ricominciare il progetto.

## 2. Fonti, precedenze e limiti della ricostruzione

Fonti locali effettivamente consultate:

- WHYOFFICE-CHECKLIST-01-10.md, VISIONE, STANZE, PASSAGGIO e DIREZIONI in E:\Lavori.
- why/PRONTI.md, 01-SPECIFICA-WHYOFFICE.md e parti pertinenti di 02-IDEE-COMPLEMENTARI.md.
- WhyOffice-lavoro: why/03-CONTRATTO.md, why/FLUIDITA.md, misure del 02/10, package.json e moduli di sessioni, agenti, telefono e tavoli.
- Messaggi originali Codex nella sessione 01a0f984-8032-7b43-8c2a-6fd4fe8a4330, inclusi colloqui, quadri, critica alle repo e correzione sul piano API.
- Messaggi originali Claude nella sessione 22ddc0be-c457-421f-b873-96bf70b5c59e, in particolare righe 126, 171 e 1042: lingua, mobile, forme dei personaggi, tavolo, identità e rispetto di tutte le direzioni.
- Fonti precedenti della visione nella sessione Claude f0166839-f99f-4dcf-8104-5d2eef167716.
- AI-LOCALE/00-SPECIFICA.md e 02-RICERCA-CLM-8B.md.
- Paper locale E:\Paper\Storia di WhyEd\3 PAPER\WHYED-ECOSYSTEM-2026.md, passaggi di marzo/aprile pertinenti a identità, comunicazione e Visual Agents.
- E:\Cervello\ChatGPT\idee\04-algoritmo-stocastico-versioni.md: indice e passaggi pertinenti; transcript originale del 27/11/2024: introduzione e messaggi finali selezionati.

Precedenza: richiesta originale e correzione successiva di Whyed, poi direzioni recenti, poi specifiche; le dichiarazioni di un agente e le spunte storiche non equivalgono a verifiche attuali. I messaggi automatici di subagenti, notifiche e revisori di approvazione sono stati distinti dai messaggi dell'utente.

**Perimetro:** questa ricerca ricostruisce i requisiti disponibili e approfondisce le soluzioni. Non dichiara di aver letto tutte le conversazioni pluriennali, tutti i PDF allegati alla chat del 2024 o tutte le 130 proposte parola per parola. I paper scientifici sono stati esaminati nelle pagine degli autori, negli abstract e nella documentazione collegata; nessuna replica dei loro esperimenti è stata eseguita.

Le pagine web sono state controllate il 02/10/2026. Quote personali, disponibilità dei modelli e prestazioni richiedono verifica sull'account o sul dispositivo: la documentazione non prova l'accesso di Whyed.

## 3. Matrice di copertura dei requisiti
Gli ID seguenti servono alla tracciabilità di questa ricerca, non sono nuovi lavori o una lista concorrente. Ogni prova è un criterio proposto, non un test già passato.
| ID | Richiesta di Whyed | Approfondimento | Prova che corrisponde alla richiesta |
| --- | --- | --- | --- |
| R01 | Entrare nel proprio mondo e nel PC | sezioni 4, 5 | Aprire sessione corrente, cartella non Git e risultato reale. |
| R02 | Continuare il clone come base 3D | 4 | Conservare il progetto, confrontare regressioni prima/dopo. |
| R03 | Ambiente navigabile, piani e teletrasporto | 12, 13 | Percorso completo con comandi effettivi su PC e mobile. |
| R04 | Stanze per cartelle, progetti e skill | 12 | La stanza apre la risorsa originale senza spostarla. |
| R05 | Creare una stanza o un intero piano con una frase | 12 | La richiesta produce una stanza o un piano persistente e utilizzabile, con porte, risorse e collegamenti verificati. |
| R06 | WhyOperai preparati e facili da trovare per costruire stanze e piani | 12 | Trovare e incaricare WhyOperai competenti; costruzione reale e risultato verificato. |
| R07 | Programma vero come WhyWidget | 14 | Avvio e uso da app dedicata, con continuità del servizio locale. |
| R08 | Uso fluido iPhone e iPad | 13 | Misura identificata su iPhone 12 e iPad 9a gen, durante uso reale. |
| R09 | Sessioni vere visibili | 5 | ID nativo coincide con la sessione già esistente. |
| R10 | Tavolo uguale sessione, capo temporaneo | 5, 7 | Cambio sessione cambia il tavolo operativo, conserva i dipendenti. |
| R11 | Schermo del terminale davanti al tavolo | 5 | Contenuto fedele e apertura del dettaglio della stessa sessione. |
| R12 | Subagenti con computer e attività propria | 5 | Padre/figlio e contenuti attribuiti al figlio corretto. |
| R13 | Pochi Opus/Sonnet, molti economici | 7, 8 | Distribuzione motivata da mestiere, qualità e quota. |
| R14 | Codex presente e sostituibile quando finirà l'accesso | 5, 8 | Nessuna identità o consegna persa al cambio provider. |
| R15 | Tutti possono collaborare, annotare, mettere da parte | 7 | Messaggio realmente ricevuto, incarico e consegna riconoscibili. |
| R16 | Dipendenti persistenti come OpenClaw o Hermes, con REM e dreaming | 6 | Profilo e memoria usati dopo riavvio; dreaming light, REM e deep con provenienza, costo e consolidamento verificati. |
| R17 | Workspace Markdown completo, letto realmente dal sistema | 6 | File compatibili con il ruolo e i riferimenti OpenClaw/Hermes, preservati e letti nel nuovo incarico; identita individuale attribuita correttamente. |
| R18 | Emozioni, personalità, riferimento Her | 6, 11 | Interazione coerente con profilo e storia, senza diagnosi inventate. |
| R19 | Stocasticità e determinismo variabile | 6, 11 | Diversità espressiva con stessi vincoli operativi rispettati. |
| R20 | Capire nervosismo, avvicinarsi e chiedere | 10, 11 | Riduzione del rumore e colloquio pertinente, correggibile da Whyed. |
| R21 | Competenze che crescono, vero addestramento | 15 | Miglioramento misurato su lavori nuovi, rispetto alla versione precedente. |
| R22 | Voce personale per dipendente | 10 | Voce associata all'ID anche dopo cambio sessione/modello. |
| R23 | Colloquio seduti davanti a Whyed | 10 | Dialogo continuato sul risultato, con chiarimenti e decisioni conservati. |
| R24 | Telefono interno con messaggi e chiamate | 10 | La stessa questione continua tra telefono e colloquio. |
| R25 | Screenshot, risultati e altri allegati | 10, 12 | Apertura originale, versione e autore verificabili. |
| R26 | Comunicazione anche fuori dall'ufficio | 10, 14 | Consegna su canale autorizzato, interlocutore e lettura distinti. |
| R27 | Ufficio personale, statistiche e telecamere | 9, 12 | Viste virtuali reali, consumo completo e dati aggiornati. |
| R28 | Casella problemi e scoperte, revisione una per volta | 10 | Una decisione aggiorna il lavoro originale senza duplicarlo. |
| R29 | Quadro usage e risparmio | 9 | Consumo riconciliato e riferimento del confronto dichiarato. |
| R30 | Cinture, badge e leaderboard | 9 | Efficienza basata su risultati e costi completi. |
| R31 | Premio per lavoro utile più lungo con meno token | 9 | Qualità mantenuta e consumo inferiore sullo stesso tipo di lavoro. |
| R32 | Statistiche, stanchezza, paga mensile | 9, 11 | Quote reali separate da punti e paga virtuale. |
| R33 | Limite standard modificabile e responsabile turni | 9 | Nuovo lavoro assegnato entro budget, checkpoint al cambio turno. |
| R34 | Riposo al limite, guardiani con regole proprie | 9 | Dipendenti preservati, costo dei guardiani conteggiato. |
| R35 | Restare entro 90% delle finestre di uso | 9 | Fonte aggiornata per ogni finestra e margine prenotato. |
| R36 | Turni mattina/sera e lavoro in assenza | 7, 9 | Ripresa dopo riavvio e resoconto senza richieste perse. |
| R37 | Guardiano per ogni tavolo | 9 | Avvisi fondati su eventi, nessun controllo finto. |
| R38 | Piano API con classificatori e squadre | 7, 8 | Richiesta superiore articolata in incarichi e risultato ricomposto. |
| R39 | Chiavi per dipendente, anche multiple | 8 | Attribuzione personale con quota account condivisa riconosciuta. |
| R40 | Fallback gratuito e repo ricordata | 8 | Limite simulato, alternativa compatibile, nessuna azione ripetuta. |
| R41 | Ricercatore continuo LLM/System One | 8, 15 | Novità datata e pertinente, fonte primaria e verifica. |
| R42 | Ottimizzazione/compressione continue e coerenti | 9, 15 | Risparmio netto e informazioni decisive conservate. |
| R43 | Quadri interagibili di lavori, codice e contenuti | 12 | Risultato consultabile e discutibile con l'autore. |
| R44 | Pause libere, curiosità e scambio | 11, 12 | Scelta non obbligatoria, lettura reale registrata solo se avvenuta. |
| R45 | Vetrina, WhyMotion e video sui muri | 12, 16 | File originali, riproduzione e prestazioni nel percorso mobile. |
| R46 | Zona tranquilla, stanza segreta, esperimenti | 12 | Risorse accessibili con confini dichiarati e stato persistente. |
| R47 | Stanza lingue con insegnante e studenti | 10, 15 | Dialogo didattico, progressi e voce giapponese effettiva. |
| R48 | Modello locale, JEV/alternativa | 15 | Benchmark sul PC e ruolo del selettore distinto dal generatore. |
| R49 | Fine tuning, allineamento, RL e motori separati | 15 | Dataset, versione, valutazione e ritorno alla versione precedente. |
| R50 | Editing interno, video e futura live | 16 | Montaggio di eventi/artefatti reali, esportazione verificata. |
| R51 | Tutto italiano, scelta lingua pubblica più avanti | 14 | Tutti i flussi e stati, compresi errori e comandi, in italiano. |
| R52 | Personaggi diversi, forme e animazioni personali | 13 | Diversità riconoscibile durante movimento e interazione. |
| R53 | Mini Aphi e logo approvato | 13 | Fedeltà alla specifica e logo conservato. |
| R54 | Logo fermo ora, variante Aphi e animazione più avanti | 13 | Nessuna nuova animazione introdotta da questa ricerca. |
| R55 | Niente festività automatiche | 13 | Attivazione esplicita, nessun cambio al calendario. |
| R56 | Barra credito/token/lavori e poche skill pertinenti | 9, 14 | Fonte corretta e contesto selettivo senza doppia lista. |
| R57 | Un progetto per sessione, comprensione iniziale | 5, 7 | Il compito resta coerente e la sessione dichiara ciò che ha capito. |
| R58 | Zero difficoltà, tutte le direzioni rispettate | 17, 18 | Percorso completo svolto senza dover ricostruire la richiesta. |
| R59 | Stessa persona su tablet: accessi e presenza coerenti | 22.5 | Ricarica, riconnessione e più schede: un solo Whyed; account diversi restano distinti. |
| R60 | Tutte le finestre reali del PC visibili e utilizzabili anche da mobile | 23 | Input sulla risorsa originale da PC/iPhone/iPad, effetto nella stessa istanza. |
| R61 | Quadri vivi, spazio redistribuito e ricomposizione animata | 23.3 | Da una a due e piu finestre, poi chiusura: numero, spazio e animazioni coerenti. |
| R62 | Stanza Chrome, ricerche e tutte le pagine aperte | 23.2 | Finestre e schede reali tutte rintracciabili e utilizzabili, inclusi tab in secondo piano. |
| R63 | Contesto per lavoro nei PC/cassetti, compattazione e ripresa | 24.3 | Stessi vincoli e risorse dopo la ripresa, meno contesto attivo senza perdita della qualita. |
| R64 | Collegamenti reali GitHub e Claude Code | 24.6 | Account e sessioni corretti, agenti veri avviati, nessun accesso o consumo duplicato. |
| R65 | Accesso a WhyOffice con Google | 24.6 | Stesso account sui dispositivi, identita verificata e nessuna doppia persona. |
| R66 | Tutela ufficiale copyright e percorso brevetto | 24.7 | Provenienza, licenze, titolarita da qualificare e pratiche effettive documentate. |
| R67 | Occhi degli agenti, percezione situata e POV dal tuo ufficio | 25.1-25.3 | Osservazione ricevuta dal soggetto corretto, collaborazione sul contenuto reale, POV/stato/efficienza verificabili. |
| R68 | Stanza Widget e lavori spostabili nella lista unica | 25.4 | Gesto operativo, persistenza, verifica nella lista originale e annulla. |
| R69 | Supervisori economici, allineamento e apprendimento dopo correzione | 25.5-25.6 | Controllo con prova, revisore verificabile, correzione applicata a un lavoro nuovo entro budget. |
| R70 | Piano solo Codex, ricerca e immagini Gemini dal browser con Vetrina | 26 | Flusso reale, riferimenti e direzione precisi, alpha quando richiesto e qualita massima verificata. |
| R71 | Studio del piano esclusivo API gratuite: ricerca e creazione agenti | 27.1 | Provider e quota verificati, agente adatto e consegna reale al piano principale. |
| R72 | OS con Designo/WhyMotion, referenze e stanza di sviluppo; grande schermo personale | 27.3 | Controllo effettivo del sistema dai dispositivi e miglioramento verificato. |
| R73 | Modello leggerissimo responsabile di ogni piano, connesso agli eventi | 27.2 | Evento reale ricevuto, prova recuperabile e comunicazione entro budget. |
| R74 | Estensione Chrome e azioni fisiche visibili per Codex e Claude | 27.5 | Scheda e azione attribuite, esito sulla stessa istanza visibile da Whyed. |
| R75 | WhyDoomScroll, pause reali osservabili su telefono o portatile | 27.6 | Contenuto e scroll reali, limiti rispettati e ripresa dal checkpoint. |
| R76 | WhyOcto messaggistica reale di WhyOffice, agenti e interventi Whyed nel tempo | 28.1, 28.4 | Messaggio completo al vero destinatario, stessa chat, continuita del lavoro. |
| R77 | Agenti vicini che si vedono e vogliono parlare: chat automatica visibile | 28.2 | Scambio attribuito a due dipendenti, visibile e utilizzabile da Whyed, senza generazioni al semplice passaggio. |
| R78 | Guardiano dedicato bilancia disponibilita reale, consumo ed efficienza per agente | 28.5-28.6 | Quota condivisa riconciliata, assegnazioni prudenti ed equivalenti con fonte, unità e qualità verificate. |
| R79 | Social WhyOffice/WhyOcto: post propri e liberta degli agenti | 29.1 | Contributo deciso e prodotto dal dipendente reale, stesso profilo e storia nel sistema. |
| R80 | Foto social scattate dagli agenti su momenti reali della giornata | 29.2 | Cattura originale, autore, istante, POV ed evento corrispondenti. |
| R81 | Amicizie, affetti, contentezza e scontento nella vita degli agenti | 29.3 | Relazioni e stati espressi coerenti con interazioni ricevute e storia persistente. |
| R82 | Evitare esaurimento delle quote; allarme globale e soccorso di altri modelli | 29.5-29.6 | Prevenzione entro margine, incidente visibile e ripresa compatibile senza perdita o duplicazioni. |
| R83 | WhyOperai costruiscono visibilmente; ogni istanza osservabile davanti a loro verso Whyed | 30.1-30.2 | Fasi reali attribuite, contenuto leggibile e stessa risorsa interagibile dai dispositivi. |
| R84 | WhyOperai abitualmente in coppia, idee scambiate e influenza reciproca | 30.3 | Due esecuzioni distinte, messaggio ricevuto e contributo tracciabile nel risultato. |
| R85 | Stanza esclusiva MiroFish e agente specifico richiamabile in consiglio | 31 | Consultazione reale con fonti, run/report accessibili, consumo e continuità verificati. |
| R86 | Leggere ogni messaggio e recuperare la coda senza perdite | 32, 40 | PRE e POST integri, ordine e fonti verificabili. |
| R87 | Sessioni terminale e agenti 24/7, stop preventivo anche mensile | 33, 40, 43 | Quote condivise riconciliate, margine e checkpoint prima del limite. |
| R88 | Spiegare worker, sessioni e monitoraggio con tutorial non invadenti | 33, 43 | Un clic mostra cosa nasce e come continuare lo stesso lavoro. |
| R89 | Aprire da WhyOffice e ritrovare in terminale, resume e RC | 33, 43 | Stessa sessione nativa e storia, senza duplicare la scrittura. |
| R90 | Partenza 07:00 autonoma e termine originale 11:20/11:30 | 33, 40 | Avvio anche con Whyed addormentato; termine mattino/sera chiarito prima della configurazione. |
| R91 | Dispositivi personali, casa, iniziativa e reparto esclusivo token | 33, 40, 43 | Fisso/portatile/telefono/orologio, progetti propri entro quota e analisi completa. |
| R92 | Minimappa e mappa personale 3D olografica, selezione e seguito | 34 | Posizioni reali di tutti gli agenti per piano, teletrasporto Whyed. |
| R93 | Agenti senza teletrasporto, ascensorista mobile e piani fisici visibili | 34 | Percorso continuo in ascensore, edificio leggibile anche da lontano. |
| R94 | Ora e tempo reali di Elmas, ufficio nel PC | 35, 40 | Europe/Rome, cambio legale e riavvio senza tempo accelerato. |
| R95 | Tutti i servizi dev e web server facilmente interagibili su iPhone/iPad | 36, 40 | Servizio gia aperto o nuovo controllato davvero dalla stessa risorsa. |
| R96 | Social con post, storie e video, amicizie e diari motion | 37 | Evento reale registrato e attribuito, conversazioni e contenuti effettivi. |
| R97 | Instagram personale desiderato, voce e riprese situate con telefono | 37, 40 | POV e soggetti reali, voce propria e telefono visibile; account esterni da verificare. |
| R98 | Stanchezza esclusivamente dipendente dai token | 37 | Stato di energia coerente con budget reale, senza fatica inventata. |
| R99 | Guardiani robotici con struttura da agente piu semplice | 38, 45 | Identita, stato/workspace, memoria pertinente, strumenti, budget e dialogo diretto; aspetto riconoscibile e controlli riproducibili. |
| R100 | TTS e modalita vocale dal successivo recupero Claude | 39, 40 | Fonte distinta e dettagli non inventati; dialogo vocale reale da provare. |
| R101 | Migliorare tavoli esterni rispetto a quelli davanti all ufficio | 41 | Ruoli, sedute e sessioni leggibili, funzioni preservate e percorso provato. |
| R102 | OpenCode e altri motori con piani propri, agenti gia configurabili | 42 | Agente reale avviato/ripreso con identita e quota coerenti, Claude Pro principale. |

| R103 | Separare ogni contatto con il progetto originale | 45 | Nessun remote/fetch/push verso il progetto di partenza, configurazione preservata e rollback disponibile. |

| R104 | Reparto esclusivo Claude Mods e sviluppo plugin | 48 | Spazio dedicato, agenti specializzati e Mod verificata con plugin riutilizzabile. |
| R105 | OpenDots complementare a OpenClaw/Hermes; WhyOcto nel telefono WhyOffice e chiamate bidirezionali | 49 | Entrambe le direzioni con agente reale, stessa persona/chat/lavoro/ricevuta, vetrina e prova fisica iPhone anche di ricezione. |

## 4. Cosa riusare: base e riferimenti tecnici

[Agent Office](https://github.com/AgentSystemLabs/agent-office) è una base pertinente per ambiente, movimento, terminali, voce e integrazioni. Il README collega i piani ai repository: spiega la distanza dalla visione denunciata da Whyed. Il suo modello va esteso a risorse locali, non assunto come definizione del prodotto.

[Pixel Agents](https://github.com/pixel-agents-hq/pixel-agents), ora raggiunto anche dal vecchio URL pablodelucca, è un riferimento MIT per interpretare transcript e presenza. Studiare parser, separazione adattatori/vista e attribuzione; verificare la revisione esatta prima di riusare codice. Non sostituire il 3D con il suo stile pixel.

[office-for-claude-agents: licenza](https://github.com/percheniy/office-for-claude-agents/blob/main/LICENSE) distingue parti upstream MIT da aggiunte dell'autore sotto licenza non commerciale. Non è corretto dichiarare l'intero repository non commerciale, né tutto MIT. Per WhyOffice preferire il codice upstream con provenienza chiara; sulle aggiunte soggette a restrizioni, studio senza copia.

**Scelta raccomandata:** adattatori locali + stato persistente + moduli nel progetto corrente. Framework esterni vanno valutati su un caso isolato, evitando una migrazione generale.

## 5. Sessioni vere, tavoli, schermi e comandi

Nel codice corrente esiste la lettura delle sessioni e una sala tavoli. Il contratto definisce padre/radice, modello osservato, stato, consumo proprio/figli/totale. Questa è una base da continuare.

La rappresentazione deve distinguere:

1. **Dipendente:** individuo che conserva ruolo, identità e storia.
2. **Sessione:** conversazione tecnica di un provider.
3. **Tavolo:** collaborazione organizzata attorno alla sessione.
4. **Incarico:** compito assegnato, input, risultato, verifica e budget.
5. **Presenza:** corpo e attività mostrati.
6. **Orchestratore:** incarico temporaneo al capotavola, trasferibile con una consegna.

Non derivare automaticamente l'identità dal nome del mestiere. Due ricercatori possono essere individui diversi; lo stesso Designo può partecipare a sessioni diverse. La relazione va registrata esplicitamente.

**Schermo del terminale:** oggi le sessioni osservate forniscono un elenco testuale di attività e il tipo Riga conserva una forma accorciata. RIGHE vale 14. È una rappresentazione derivata del transcript, non dimostrazione di uno specchio completo del terminale originale o del suo controllo. Per realizzare la richiesta: anteprima leggibile sul monitor e dettaglio della stessa sessione, mantenendo visibile la natura del canale. Per i worker avviati dall'ufficio si può riusare il terminale già disponibile nella base.

La lettura incrementale resta adatta alla scoperta senza interferire con le sessioni. Un file recente prova attività recente, non un processo ancora vivo. Timeout non è completamento verificato.

Per l'interazione programmabile esistono canali nativi: [Claude Code programmatico](https://code.claude.com/docs/en/headless) e [Codex App Server](https://learn.chatgpt.com/docs/app-server). Codex documenta lettura di thread, ripresa e notifiche. La lettura del thread non è la sua ripresa. La documentazione non prova che un app-server nuovo possa prendere possesso di qualunque sessione già viva in un altro processo. Va verificato l'endpoint e il runtime effettivamente gestito.

[Hook Claude](https://code.claude.com/docs/en/hooks) documenta eventi di sessione e subagenti. La ricerca non autorizza installazioni globali. Valutarli soltanto se la lettura non offre il dato necessario e dentro un perimetro già consentito.

[Agent Client Protocol](https://agentclientprotocol.com/get-started/introduction) è un candidato per rapporto client/agente; [A2A](https://a2a-protocol.org/latest/specification/) per collaborazione tra servizi agentici. Non confondere i due e non introdurli entrambi per una semplice coda locale.

**Prova richiesta:** aprire una sessione preesistente, vedere ID e padre corretti, aprire il computer del figlio, poi cambiare tavolo e riavviare senza perdere identità o raddoppiare token.

## 6. Identità, anima e memoria: il pezzo che manca

Nel modulo server/agenti osservato:

- l'ID nasce dal tipo del subagente normalizzato;
- SOUL.md riceve nome/tipo/ruolo;
- MEMORY.md riceve una riga per lavoro considerato finito;
- esperienza aumenta alla prima registrazione del lavoro, non dopo prova del risultato;
- livello deriva dalle soglie 1, 3, 10, 30, 100;
- nell'aggiornamento non emerge una lettura di questi file per guidare un nuovo turno.

**Conclusione limitata al codice esaminato:** esistono identità e cronologia salvate. Questo modulo non dimostra apprendimento, uso operativo della memoria, personalità contestuale o modifica dei pesi.

Problema di identità: il tipo unico fonde sotto lo stesso ID gli agenti dello stesso mestiere. Per la visione serve una relazione tra individuo persistente e istanze di sessione. Problema di qualità: attesa/conclusione non certificano il risultato. Problema di continuità: limiti a 40 lavori in elenco e 200 ID ricordati per deduplica richiedono una prova su storia lunga prima di promettere conteggi stabili.

[OpenClaw workspace](https://docs.openclaw.ai/concepts/agent-workspace) spiega il ruolo dei file di identità/persona e cosa viene caricato. È il riferimento richiesto da Whyed; va trasferito come comportamento operativo. I nomi storici dei file non devono essere copiati senza verificarne il significato nella versione scelta.

[Hermes Agent](https://github.com/NousResearch/hermes-agent) offre un riferimento MIT coerente con Why locale: memoria curata, ricerca nelle conversazioni, creazione e miglioramento di skill. La documentazione descrive questi meccanismi; non dimostra che siano già integrati in WhyOffice.

[Letta](https://docs.letta.com/v1-sdk/concepts/stateful-agents) è un confronto utile per stato e memoria persistenti. [LangGraph persistence](https://docs.langchain.com/oss/javascript/langgraph/persistence) distingue checkpoint della conversazione e memoria tra conversazioni. Lo storage in memoria non sopravvive al riavvio.

**Proposta concreta per WhyOffice:** profilo stabile, eventi originali, decisioni, ricordi con fonte/data, competenze provate e recupero selettivo all'inizio del lavoro. Ogni nuovo turno carica il profilo pertinente e cerca esperienze utili; dopo il turno un consolidatore propone cosa conservare. La memoria comune contiene risultati condivisi; quella personale conserva esperienza e relazione dell'individuo. La lista dei lavori resta quella ufficiale.

**Prova:** un dipendente riceve una correzione concreta, chiude la sessione, riparte su un altro modello e risolve un compito nuovo applicandola. Il test controlla risultato e provenienza del ricordo, non soltanto la frase “mi ricordo”.

## 7. Squadre, classificatori e collaborazione reale

Il piano API deve ricevere obiettivi dai piani superiori, selezionare persone adatte, articolare incarichi e ricomporre risultati. Le caratteristiche del modello sono solo una parte della selezione.

Il pattern [subagents/supervisor](https://docs.langchain.com/oss/javascript/langchain/multi-agent/subagents) è pertinente per specializzazione e contesti separati; [subagenti asincroni](https://www.langchain.com/blog/running-subagents-in-the-background) per lavori con avanzamenti e consegne. Entrambi sono riferimenti, non dipendenze già selezionate.

**Proposta per il piano:**

- referente riceve obiettivo, vincoli, materiale e prova attesa;
- classificatore consulta competenze dimostrate, strumenti, disponibilità, quota e lavori già assegnati;
- incarichi hanno un responsabile, dipendenze, budget e criterio di conclusione;
- dipendenti lavorano sulle parti indipendenti e si scambiano risultati con fonti;
- verificatore valuta la consegna, il referente la restituisce al piano superiore;
- cambio turno conserva decisioni, output e punto aperto.

Un messaggio ha autore effettivo, destinatario, incarico, data e stato di consegna. Nessun agente scrive una risposta fingendo che l'abbia prodotta un altro. La comunicazione può essere diretta tra dipendenti quando serve; il referente conserva visibilità su dipendenze e impegni.

Il paper [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) individua problemi di progettazione, disallineamento tra agenti e verifica. La conclusione utile è costruire collaborazione con responsabilità e terminazione esplicite. Non certifica che una squadra sia sempre migliore di un singolo agente.

**Prova:** confrontare sullo stesso incarico un agente e una piccola squadra. Misurare qualità finale, correzioni, tempo, token di tutti, overhead di coordinamento e costo della verifica. Aumentare la squadra quando migliora l'esito. Il limite locale di due figli nel guardiano è una regola attuale di prudenza, non il numero definitivo di dipendenti previsto dalla visione.

## 8. API gratuite, chiavi e fallback

| Candidato | Evidenza controllata | Utilità per WhyOffice | Limite |
| --- | --- | --- | --- |
| [FreeLLMAPI](https://github.com/rodrigoangeloni/free-llm-api) | README: proxy compatibile, provider gratuiti, failover, chiavi cifrate; MIT | Candidato vicino alla repo ricordata, adatto a confronto circoscritto | Il progetto si presenta per sperimentazione personale, non come infrastruttura affidabile di produzione. Quote aggregate non sono quote di Whyed. |
| [LiteLLM](https://docs.litellm.ai/docs/proxy/reliability) | Fallback, retry e cooldown documentati | Confronto più strutturato per routing e disponibilità | Proxy esterno e dipendenze da valutare; non organizza da solo dipendenti e squadre. |
| [OmniRoute](https://github.com/diegosouzapw/OmniRoute) | README dichiara ampia copertura e quota-aware fallback | Altro candidato da provare sulla stessa matrice | Numero di provider e percentuali di risparmio sono dichiarazioni, non risultati locali. |
| free-llm-api-resources di cheahjs | URL GitHub e raw non recuperati in questa sessione | Nome storico da conservare nella ricerca | Contenuto attuale non verificato; non dichiararlo il router identificato. |
| [Ollama Cloud](https://docs.ollama.com/cloud) | Documenta modelli cloud e autenticazione | Possibile risorsa del piano API e legame con Why locale | Cloud non significa inferenza sul PC; quota personale da verificare. |

**Identificazione:** FreeLLMAPI è molto vicino alla descrizione di Whyed. Non ci sono prove sufficienti per dichiarare che sia sicuramente la repo ricordata.

Fonti ufficiali dei provider:

- [Gemini rate limits](https://ai.google.dev/gemini-api/docs/rate-limits): quote per progetto, non per chiave. Più chiavi dello stesso progetto non moltiplicano la disponibilità.
- [Groq rate limits](https://console.groq.com/docs/rate-limits): limiti a livello di organizzazione; contano richieste e token e, per audio, altre finestre.
- [OpenCode Zen](https://opencode.ai/docs/zen/): offre modelli gratuiti, dichiarati a tempo limitato. Non è disponibilità infinita garantita.
- [OpenRouter FAQ](https://openrouter.ai/docs/faq): consultare disponibilità e limiti degli accessi gratuiti sul servizio/account, senza sommare cataloghi come credito disponibile.
- [Catalogo Claude](https://platform.claude.com/docs/en/models/overview): la pagina letta elenca Opus 5.5, Sonnet 5.5 e Haiku 4.5 tra i modelli. Non prova un nuovo Haiku rilasciato o accesso personale alle API.
- [Termini Gemini](https://ai.google.dev/gemini-api/terms): distinguono uso dei dati e condizioni regionali. Il testo include condizioni specifiche per clienti nell'EEA e un diverso trattamento dei dati. Non applicare automaticamente alla Sardegna una sintesi generica del free tier.

Non sono state lette né copiate chiavi. Il profilo del dipendente contiene un riferimento alla credenziale custodita, non il segreto. [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys) è un riferimento per attribuzione interna e budget; una chiave virtuale personale non equivale a una quota esterna indipendente.

**Contratto del fallback proposto:** compatibilità di immagini, tool, output e dati; classificazione di 429/timeout/credenziale invalida/modello ritirato; attesa coerente; massimo di tentativi; checkpoint; nessuna spesa pagata implicita; registro del modello effettivo. Se un tool ha già scritto un file, il passaggio deve verificarne l'esito prima di ripeterlo.

**Prove:** limite prima della risposta, streaming interrotto, tool già eseguito, quota condivisa, credenziale invalida, modello senza immagini e tutti i gratuiti indisponibili. La persona resta la stessa; il lavoro passa a un motore compatibile o attende.

## 9. Token, guardiani, turni, ricompense e compressione

Quattro numeri diversi: token osservati, costo API, percentuale delle quote dell'abbonamento/provider, punti o paga virtuale. Non convertirli automaticamente uno nell'altro.

Nel codice esaminato il guardiano del tavolo applica regole: più di due figli recenti, attesa prolungata e turno senza attività recente. Non misura da solo la quota giornaliera/settimanale, non giudica la qualità e non è un agente cognitivo completo. È utile come primo livello a basso costo.

**Richiesta di Whyed:** contabilità deterministica, guardiani per tavolo e verifiche anche sui guardiani. **Proposta tecnica:** contabilità continua e giudizio LLM sugli eventi che lo richiedono. Guardiani che verificano altri guardiani possono controllare campioni e riconciliazioni, con propria quota conteggiata. Nessun controllo simulato per riempire la scena.

Prima dell'incarico prenotare un margine stimato; dopo riconciliare. La disponibilità è il minimo delle finestre rilevanti, considerando tutti i processi che condividono quell'account. Il 90% è il limite desiderato; la soglia d'avvio deve lasciare spazio al lavoro già in corso e alla chiusura del turno. Percentuale sconosciuta o vecchia va mostrata come tale.

Il riposo blocca l'assegnazione di nuovo lavoro e conserva un checkpoint. Per sessioni esterne solo osservate, un avviso non autorizza a bloccare strumenti, terminali o processi. I turni reali hanno un calendario e una consegna. Il semplice movimento del personaggio non comporta inferenza.

**Classifica proposta:** risultati verificati per costo completo, divisi per mestiere/difficoltà, con durata utile mostrata. Conteggiare coordinamento, fallimenti e correzioni. Il badge personale usa consumo proprio; il tavolo mostra aggregato. Non sommare padre inclusivo e figli di nuovo. Il risparmio è dimostrato solo contro un riferimento comparabile, altrimenti è una stima.

[LLMLingua-2](https://arxiv.org/abs/2403.12968) studia compressione dei prompt: possibile candidato, non compressione senza perdita garantita su WhyOffice. Partire da recupero selettivo, eliminazione duplicati, cache e consegne brevi. Proteggere istruzioni, decisioni, errori, percorsi, versioni e numeri. Provare la compressione su domande e compiti che usano quei dettagli; includere il suo costo nel risparmio netto.

## 10. Telefono, voce, colloqui e didattica

Il telefono corrente esaminato elenca sessioni in attesa e messaggi della chat. Non mostra un'implementazione completa di chiamata, allegati o colloquio persistente. Va conservato come ingresso e completato.

**Proposta di continuità:** conversazione con ID proprio, dipendente, incarico, partecipanti, messaggi, allegati/versioni e decisioni. Telefonata, messaggio e visita nell'ufficio sono modalità della stessa questione.

Scena necessaria: dipendente invia uno screenshot del risultato, Whyed apre il punto, risponde e lo invita; il dipendente si siede; discutono; la correzione è legata alla versione giusta; il lavoro riprende; il risultato aggiornato arriva nella stessa conversazione e nel quadro pertinente.

Per le voci [edge-tts](https://github.com/rany2/edge-tts) documenta selezione e lista delle voci usando il servizio online Edge senza API key. È una libreria esterna, non prova di disponibilità contrattuale illimitata o qualità sufficiente per tutti i dipendenti. [Microsoft Speech](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts) documenta lingue e voci del servizio Azure, distinto dal servizio usato da edge-tts.

L'identità vocale conserva voce, lingua, ritmo e preferenze tra sessioni. Variare pitch non garantisce personaggi credibili. Serve ascolto su nomi, italiano colloquiale, spiegazione tecnica, interruzioni e giapponese. Le voci API non vanno dichiarate master nativi a 24 bit/48 kHz se la sorgente non lo è; eventuale conversione non recupera dettaglio perduto. Gli originali audio esistenti non vanno degradati.

Una telefonata interna richiede turno di parola, interruzione, ascolto e ripresa, oltre al TTS. Quando il canale non supporta parlato continuo, la sua capacità va dichiarata. Per iPhone microfono/audio richiedono ambiente e permessi reali da provare.

La stanza lingue contiene percorso didattico, errori ricorrenti, materiali, voce corretta e verifica dei progressi. Gli studenti virtuali possono partecipare su eventi, senza essere decine di LLM interrogati continuamente.

I canali fuori dall'ufficio restano un requisito. WhatsApp usa il sistema locale già scelto, senza browser. Nessun messaggio esterno è stato inviato. Le email non diventano il canale di consegna a Whyed.

## 11. Stocasticità, memoria a nodi e vita dell'ufficio

**Studi ritrovati:** il 27/11/2024 Whyed chiedeva memoria interconnessa, personalità inizialmente variabile che cresce tramite input e feedback, continuità e integrazione delle informazioni. Il dossier conserva versioni GPT fino a 20c e altre varianti. Sono proposte e conversazioni: nominarle non prova reti neurali installate, modifica dei pesi o coscienza raggiunta.

Il paper locale del 2026 riporta il precedente Visual Agents: tavolo di lavoro con PC, tavolo rotondo per conversare, comunicazione reale e identità distinte. Registra anche il rifiuto di messaggi scritti a nome di un altro agente. Il documento VISUAL_INTELLIGENCE_HUB.md non è stato ritrovato come file per nome, ma il suo testo è stato ritrovato in protocollo.txt e nel messaggio OpenClaw (sezione 21). Questa è una lacuna specifica, non la negazione dell'esistenza degli studi.

[Generative Agents](https://arxiv.org/abs/2304.03442) studia memoria, riflessione e pianificazione per comportamenti sociali credibili. È il riferimento scientifico più vicino alla vita dell'ufficio. La credibilità della simulazione non dimostra coscienza e non certifica la qualità di lavoro software.

**Proposta tecnica coerente con Whyed:** eventi originali immutabili; ricordi collegati per progetto, persona e argomento; versioni e correzioni; recupero con pertinenza, tempo e importanza; riflessione con budget. La curiosità può influenzare cosa esplorare, mentre impegni, autorizzazioni e attribuzioni restano affidabili. Un ricordo non cambia il fatto originale né cancella una decisione valida perché un campionamento casuale lo sfavorisce.

Separare casualità espressiva, selezione contestuale e azione operativa. Temperatura zero non è una prova generale di determinismo. Il lavoro si controlla attraverso strumenti, input/versioni, vincoli, checkpoint e verifica; l'espressione e le scelte personali possono variare.

La pausa è libera: passeggiata, quadro, incontro o riposo. Solo la consultazione effettiva attribuisce conoscenza. Il costo dell'esplorazione cognitiva è visibile e distinto dal lavoro obbligatorio.

**Prova:** stesso incarico in giornate diverse, mantenendo vincoli e qualità; espressione variabile; ricordi pertinenti ripresi; scelta di pausa non forzata; correzione conservata dopo cambio modello. [LoCoMo](https://arxiv.org/abs/2402.17753) suggerisce come valutare richiamo, eventi e tempo, ma va affiancato a prove operative dell'ufficio.

## 12. Cartelle, quadri, stanze e regia personale

Ogni stanza riferisce risorse reali. E:\Lavori resta la fonte della lista; WhyMotion conserva il suo cervello; Vetrina conserva i file e il proprio servizio. Una cartella non Git è una prova obbligatoria di aderenza al PC.

La creazione da frase può produrre una definizione dichiarativa: forma, porte, oggetti, risorse, interazioni e collisioni. Validare occupazione, percorsi e apertura delle porte prima di inserirla. Conservare versione e annullamento. Un agente costruttore verifica l'uso reale, non soltanto la geometria.

Il quadro è una rappresentazione dell'artefatto: autore, lavoro, fonte, versione, stato e apertura completa. Per codice mostrare file/diff; per HTML aprire l'interazione completa; per video usare il file vero. L'anteprima sulla parete può essere leggera senza alterare l'originale.

Il dialogo con l'autore e il riuso richiedono un riferimento stabile all'artefatto. Se viene aggiornato, conservare la versione discussa e distinguere quella nuova. Una passeggiata vicino al quadro non prova lettura.

La regia usa telecamere sulle stanze virtuali. Nove schermi non impongono nove rendering completi a ogni frame: aggiornamenti su evento, snapshot e frequenza ridotta sono candidati da misurare. La stanza segreta conserva accessi e riferimenti senza copiare tutte le cartelle.

**Prove:** cartella non Git, quadro interattivo, file cambiato/rimosso, autore non disponibile, video fuori vista sospeso, riavvio, collisione stanza nuova, camera dentro muri e pioggia sotto soffitto.

## 13. Fluidità, personaggi e grafica

Il ramo letto è whyoffice-vero, commit [CHIAVE RIMOSSA]. Era presente materiale non tracciato why/prove-fluidita/. Non è stato modificato.

La nota FLUIDITA riporta circa 1845 draw call, 2640 mesh e 3500 oggetti nel caso misurato. Descrive interventi su mirino/BVH, contorno, ombre e trasferimento statico, con miglioramento su CPU emulata 6x da circa 7 a 13-16 fps. **Sono dati della nota e prove precedenti, non misure nuove eseguite da questa ricerca.**

Il file misure contiene user agent diversi e valori molto eterogenei. Il solo user agent non certifica il dispositivo: l'emulazione può riprodurlo. I campioni non costituiscono una prova identificata, successiva all'ultimo cambiamento, dei 30 fps sostenuti su iPhone/iPad veri. PixelRatio 1 e lentezza non dimostrano da soli che la CPU sia l'unica causa.

Priorità tecniche motivate dalla documentazione:

1. Profilare tempo JavaScript, rendering, draw call e video nello stesso percorso sul dispositivo reale.
2. Unire oggetti statici compatibili per stanza. [InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html) serve per geometria/materiale condivisi; [BatchedMesh](https://threejs.org/docs/pages/BatchedMesh.html) per geometrie diverse con materiale compatibile. Non unire indiscriminatamente oggetti interattivi o animati.
3. Conservare ID degli oggetti, picking, contorni, collisioni e visibilità dopo il batching.
4. Congelare matrici solo per oggetti effettivamente statici, aggiornandole quando cambia la stanza.
5. Culling per stanza e riduzione del lavoro su schermi/video non visibili.
6. Frequenza adeguata per HUD e monitor; niente repaint completi non necessari.

[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) è già nel progetto: usare il lavoro fatto. [SceneOptimizer](https://threejs.org/docs/pages/SceneOptimizer.html) è sperimentale; la pagina controllata dichiara il percorso toInstancingMesh non ancora implementato. Non presentarlo come ottimizzazione automatica pronta di tutta la scena.

**Personaggi:** Whyed chiede spilungoni, bassi, larghi, bitorzoluti, più alti e con animazioni proprie. Il semplice colore diverso non basta. [Quaternius Universal Base Characters](https://quaternius.com/packs/universalbasecharacters.html) documenta rig, varianti e CC0, con circa 13k triangoli medi: candidato per una prova, non scelta visiva approvata. [Kenney Blocky Characters](https://kenney.nl/assets/blocky-characters) è un altro pack CC0, da confrontare per fedeltà e peso. Nessun asset è stato scaricato.

Valutare pochi archetipi riconoscibili con rig/animazioni riusabili e personalizzate; misurare il costo con una sala popolata. Testare altezza del bancone, seduta, mani sul computer, passaggio porte e camera. Aphi viene dalla specifica approvata. Logo fermo, niente feste automatiche; animazione e rifacimento grafico restano nella fase decisa da Whyed.

**Protocollo proposto:** iPhone 12, iPad 9a gen verticale/orizzontale e PC; stesso commit e percorso; ingresso, tavoli, colloquio, Vetrina, teletrasporto, cinque minuti di uso; frame mediano/p95, blocchi, latenza tocco, draw call e risorse attive. Obiettivi già presenti nei documenti: almeno 30 fps sostenuti mobile, 60 PC e risposta locale sotto 150 ms. Non sono risultati raggiunti da questa ricerca.

## 14. Italiano e applicazioni vere

L'italiano deve coprire ingresso, navigazione, stati, errori, conferme, terminali di dettaglio e telefono. Un catalogo di testi separato rende possibile la scelta della lingua pubblica in seguito. Questa ricerca non riscrive le etichette.

Su Windows [Electron](https://www.electronjs.org/docs/latest/tutorial/process-model) è un candidato coerente con Node e UI esistenti. [Tauri sidecar](https://v2.tauri.app/develop/sidecar/) è un'alternativa, con lavoro aggiuntivo di packaging e processo locale. Scelta dopo confronto su avvio, memoria, terminali, aggiornamento e continuità; nessuna promessa di maggiore velocità del 3D per il solo contenitore.

Su iOS [Capacitor](https://capacitorjs.com/docs/ios) usa WKWebView e strumenti Xcode. Una confezione nativa della stessa scena mantiene gli stessi limiti di rendering da verificare. [TestFlight](https://developer.apple.com/testflight/) è distribuzione beta, non un motore grafico. La build richiede infrastruttura Apple appropriata; il Mac fuori uso è un vincolo da risolvere nel percorso di build, non scaricare sull'utente come procedura manuale.

[Web Push iOS/iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) documenta notifiche per web app aggiunte alla Home, con permesso avviato da un gesto. Non tenere il 3D acceso per ricevere notifiche. Una app standalone/Home resta una capacità distinta dalla app TestFlight desiderata.

**Sicurezza del percorso reale:** HTTPS e permessi per microfono/notifiche; client senza chiavi API; servizio sul PC come autorità di dati. Nessuna configurazione di rete è stata cambiata. Non introdurre un nuovo login inutile se il sistema può riusare la sessione autorizzata.

## 15. Apprendimento, System One, locale e ricerca continua

Quattro livelli di crescita da mostrare separatamente:

| Livello | Cambiamento reale | Prova |
| --- | --- | --- |
| Esperienza | Risultati, errori e decisioni conservati | Recupero corretto della fonte in un nuovo lavoro. |
| Memoria/procedure | Correzioni e skill riusate | Miglioramento su compiti non copiati dal precedente. |
| Strumenti/strategie | Scelta più efficace del percorso | Meno tentativi e costo, stessa qualità. |
| Pesi | Fine tuning o reinforcement learning | Modello/versione identificati e benchmark fuori dal training. |

[Voyager](https://arxiv.org/abs/2305.16291) dimostra un meccanismo di curriculum e libreria di skill in Minecraft, senza modificare necessariamente i pesi del modello. [Reflexion](https://arxiv.org/abs/2303.11366) studia feedback e riflessione verbale. Sono riferimenti per miglioramento operativo, non prova che un badge o una memoria producano già apprendimento.

[Agent Lightning](https://arxiv.org/abs/2508.03680) e il [codice Microsoft](https://github.com/microsoft/agent-lightning) studiano training di agenti con RL e separazione dall'esecuzione. Restano nella direzione futura richiesta. Definire reward legato a esiti verificati, dati puliti, modello controllabile, costo e hardware; non addestrare sui soli “fatto” degli agenti.

**CLM:** [codice](https://github.com/Contrastive-LM/CLM) e [checkpoint](https://huggingface.co/Contrastive-LM/CLM-v0.1-8B) confermano il ruolo di scelta/ranking su alternative con encoder Qwen3-8B e teste contrastive. È pertinente ai classificatori del piano e alla scelta tool/memorie, distinto dal dipendente che produce linguaggio. I benchmark rapidi usano hardware diverso; cache di stati e alternative può aiutare.

Il PC controllato espone GTX 1050 con 2 GB. Nessuna prova nuova dimostra CLM sul suo hardware. Il documento locale segnala il problema dell'encoder e della compatibilità degli embedding. Prima di installare: latenza end-to-end, precisione della scelta e costo dell'encoder contro regole semplici e selettori leggeri. Nessun “9x più veloce sul tuo PC” può essere dedotto dal benchmark.

Il vecchio URL Zefan-Cai/Open-Jev non è stato recuperato dal web in questa sessione. Il progetto locale e la sua licenza/documentazione restano da verificare per il percorso operativo; non sostituirlo con un omonimo trovato nei risultati.

**Ricercatore continuo:** cicli schedulati o eventi, fonti primarie, novità rispetto all'ultimo controllo, esperimento circoscritto e aggiornamento del catalogo. Deduplicare scoperte. Il modello locale per orchestrazione arriva nella fase già decisa: questa ricerca non cambia le priorità del progetto Why.

## 16. Editing, video, replay e live

Il montaggio interno deve riferire eventi, camere, conversazioni e artefatti originali. Una timeline può selezionare intervalli, inquadrature, audio e risultato; serve conservare versione degli artefatti e provenienza.

[MediaRecorder](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) documenta registrazione da MediaStream. [Screen Capture](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Capture_API/Using_Screen_Capture) richiede un percorso di acquisizione e permessi: non è una cattura automatica universale da mobile. [OBS WebSocket](https://github.com/obsproject/obs-websocket) è un candidato per regia su PC senza costruire un motore di streaming da zero.

Un replay degli eventi operativi può spiegare il lavoro. Non ricostruisce ragionamenti privati o pensieri non registrati. Per gli output pesanti usare originali e anteprime separate. Conservare lo standard audio 24 bit/48 kHz per i master prodotti e verificare la sorgente, senza dichiarare qualità recuperata tramite conversione.

Questa capacità resta nella fase futura già scelta. Nessuna live o pubblicazione è stata avviata.

## 17. Ordine operativo raccomandato per proseguire

**Priorità successivamente esplicitata da Whyed:** token, sessioni e contesto per lavoro hanno precedenza; italiano completo obbligatorio. Vedere sezione 24. L'ordine numerato sotto è conservato come proposta precedente e non supera questa decisione.

La visione intera resta conservata. L'ordine seguente è una raccomandazione tecnica, non una nuova decisione attribuita a Whyed. Le direzioni recenti elencano italiano e fluidità come primi interventi; il messaggio originale mette prima la verifica della fluidità.

1. Misurare e chiudere il percorso mobile reale, preservando grafica e movimento. Tradurre i flussi nello stesso ciclo di lavoro.
2. Chiudere la fedeltà tavolo/sessione/figli/schermi e le risorse non Git.
3. Trasformare i profili persistenti in identità operative, con memoria caricata e competenze verificate.
4. Collegare un lavoro completo: risultato, telefono, colloquio, correzione, consegna e quadro.
5. Aggiungere contabilità e turni reali, riconciliati con quote e guardiani.
6. Provare una squadra del piano API con router candidato, poi ampliare solo la capacità dimostrata.
7. Introdurre crescita delle procedure e classificatori quando hanno un benchmark favorevole.

Applicazione TestFlight, modello locale, training dei pesi, editing e live rimangono nei tempi già decisi. Sono stati studiati per non progettare una base che li impedisca.

Ogni parte deve concludersi con una prova d'uso e un esito concreto. Richiesta originale: /-ultrareview per la repo e poi le altre 2. Conservare la grafia e la richiesta completa. Il recupero Claude propone /code-review ultra: corrispondenza e disponibilita da verificare, nessuna review eseguita da questa raccolta.

## 18. Dodici prove decisive della visione

1. Sessione già aperta compare con ID e figlio corretti.
2. Ogni computer mostra l'attività del suo soggetto; il dettaglio resta collegato all'originale.
3. Due dipendenti dello stesso ruolo mantengono identità distinte.
4. Sessione nuova, stessa persona: memoria e correzione influenzano davvero il lavoro.
5. Richiesta dal piano superiore genera incarichi distinti, scambi e risultato unico.
6. Provider fallisce dopo un tool: il fallback non ripete l'azione.
7. Riavvio e rotazione dei transcript non duplicano persone o consumo.
8. Cartella non Git, file e quadro funzionano senza clonare/spostare.
9. Telefono, screenshot e colloquio continuano la stessa questione.
10. Pausa libera: nessuna lettura inventata e nessuna inferenza obbligatoria.
11. Crescita misurata su nuovi lavori, senza premiare soltanto il numero d'incarichi.
12. Percorso iPhone/iPad reale fluido e interagibile, con stesso risultato dopo riavvio.

Sono criteri di prodotto. Nessuno viene dichiarato passato dalla sola lettura del codice.

## 19. Questioni che restano da verificare

- Quale repo gratuita Whyed ricorda: candidato forte trovato, identificazione non certa.
- Visual Intelligence Hub ritrovato integralmente nel protocollo del Desktop e nel messaggio OpenClaw, con autore Gemini: vedere sezione 21. Gli allegati degli studi storici non sono tutti ricostruiti.
- Prove fisiche mobile dopo l'ultimo commit, con identificazione del dispositivo e del percorso.
- Canale supportato per interagire con le specifiche sessioni esterne già aperte.
- Capacità/quote effettive degli account API e voci disponibili, non solo cataloghi.
- Miglioramento delle competenze tramite memoria: codice attuale non lo dimostra.
- Percorso CLM/JEV locale compatibile e vantaggioso sull'hardware reale.
- Valutazione visiva dei personaggi candidati e confronto con i riferimenti approvati: nessuna scelta grafica fatta.

Queste lacune sono esplicite. Non impongono di chiedere nuovamente la visione a Whyed e non cancellano requisiti già raccolti.

## 20. Indicazione concreta per chi implementa

Prima leggere WHYOFFICE-DIREZIONI.md e il passaggio vigente. Continuare il worktree previsto, controllando commit e modifiche recenti. Questo dossier risponde alla ricerca; non sostituisce il contratto o la checklist.

Ho capito che WhyOffice deve rendere visibile e utilizzabile il tuo sistema personale. Il tavolo è la sessione, il suo orchestratore è temporaneo e i dipendenti conservano identità e competenze. Il piano API organizza squadre con responsabilità precise. Uso operativo della memoria, collaborazione, telefono/colloqui e risultati reali devono essere dimostrati. La fluidità si prova sui tuoi dispositivi. Ogni modifica conserva ritorno indietro e attribuzione. Le funzioni future restano predisposte e documentate, senza essere simulate come già funzionanti.

**Stato finale del documento:** requisiti ricostruiti dalle fonti indicate, ricerca sulle soluzioni completata nel perimetro dichiarato, candidati e lacune specificati. Il programma non è stato modificato e nessuna funzione è stata dichiarata completata da questa ricerca.

## 21. Riscontro dei prompt originali nei diversi archivi

**Aggiornamento richiesto da Whyed il 02/10/2026, lavoro #453.** Le sue parole hanno precedenza sulle nostre ricostruzioni: richieste, correzioni dopo la prova e testi originali prima delle interpretazioni. Il corpus di riscontro è 05-PROMPT-ORIGINALI-WHYOFFICE-20261002.json. Conserva testo, fonte, ruolo registrato, riga o nodo, hash e occorrenze duplicate. Le credenziali eventualmente presenti nelle sorgenti sono omesse dalla copia di ricerca.

### 21.1 Dove è stato cercato e cosa significano i conteggi

Sono stati selezionati **231 testi distinti**, provenienti da **308 occorrenze** in **19 file di fonte o acquisizione**. Comprendono richieste, correzioni, brevi messaggi di prosecuzione e materiale incollato dall'utente. Non sono 231 requisiti nuovi, non sono tutti testi composti personalmente da Whyed e non sono la prova che ogni requisito immaginabile sia stato ritrovato.

- Claude e Codex: ricerca nei transcript e nelle cronologie; lettura dei turni originali nelle sessioni centrali, ricerca tematica nelle altre. Esclusi i transcript Codex dei subagenti e i messaggi automatici di revisori, osservatori, compattazioni e notifiche individuati.
- OpenClaw: ricerca negli agenti della copia su E:, nei transcript del Desktop e nella copia .openclaw.ciccio. Inclusi i file .jsonl.reset e .jsonl.deleted quando pertinenti. La correzione sul parlare a nome di un altro agente compare anche nella copia del Desktop.
- ChatGPT esportato: analizzati per ruolo e contenuto i **31** file conversations-NNN.json, contenenti **3.004 conversazioni**. Il percorso nominato “Algoritmo coscienza stocastica” contiene **104 testi utente distinti** conservati nel corpus, con i nodi originali e le eventuali ripetizioni. Questa è una selezione per pertinenza, non la lettura manuale integrale di 3.004 conversazioni.
- Mac: cercati **635** transcript Markdown; i **5** documenti candidati sono stati filtrati per attribuzione. Il dialogo originale del 12/06 su Stanza Zero è stato recuperato nei turni Edoardo, senza attribuirgli i turni degli osservatori automatici.
- Chat condivisa: riletti nel browser i **7** messaggi “Hai detto” della [chat Idee ufficio virtuale AI](https://chatgpt.com/share/6abee758-7ec4-83ed-8ad3-1854069cdc7d). Copia dei prompt in 05-CHAT-CONDIVISA-PROMPT-20261002.json.
- Desktop: ritrovato il testo integrale Visual Intelligence Hub 2.0 dentro protocollo.txt della cartella Visual Agents, oltre al messaggio incollato in OpenClaw. Non era necessario trovare un file separato con quel nome.
- Gli indici del recupero e del paper sono stati usati per ritrovare le sorgenti. I loro riassunti non sostituiscono i prompt. E:\GPT-Chats\export e out risultano vuoti al controllo.

La ricerca automatica usa WhyOffice, Why Office, agent-office, Visual Agents, Visual Intelligence Hub, Stanza Zero e i precedenti stocastici nominati. La lettura dei thread centrali recupera anche correzioni senza queste parole. Le fonti non esportate e le idee espresse altrove senza indicatori riconoscibili restano un limite reale. Non è dichiarata una copertura universale di chat web, telefono, Gemini, DeepSeek o allegati mancanti.

### 21.2 Precisazioni che i prompt impongono alla ricerca

Le righe seguenti precisano gli ID della matrice esistente. La checklist canonica e la lista E:\Lavori restano uniche.

| Requisiti già tracciati | Richiesta o correzione originale | Conseguenza concreta per WhyOffice |
| --- | --- | --- |
| R08, R58 | Claude 9f5b90f3, righe 1467 e 2161: su iPhone deve potersi muovere come su iPad; ufficio personale e telecamere devono avere spazio; joystick e fluidità sono necessari. | La prova deve comprendere movimento, spazio della stanza e interazione, oltre al numero di frame. |
| R24, R25 | Claude 9f5b90f3, riga 2161: il telefono interno riceve messaggi, screen e chiamate; “la chat non la capisco”, al massimo un tasto per aprire il telefono. | La messaggistica deve essere coerente con il telefono del mondo. Un pannello chat separato non soddisfa da solo questa scelta esplicita. |
| R07, R54 | Claude 9f5b90f3, riga 2427: logo anche in favicon e icona desktop; TestFlight e rifacimento grafico più avanti, ora basi e fluidità. | Conservare identità visiva in tutti gli accessi. La ricerca su TestFlight prepara la fase futura senza anticipare la ristrutturazione grafica. Il rinvio non ferma il miglioramento grafico continuo chiesto dopo (sezione 32). |
| R08, R42 | Claude history.jsonl, riga 1337: la cache è importante per non ricaricare tutto da zero e consumare troppe risorse. | La richiesta riguarda anche asset, stato e riapertura dell'app, non soltanto cache dei prompt LLM. Serve una prova di riapertura con risorse aggiornate e continuità. |
| R29, R34, R37 | Claude 9f5b90f3, riga 2427: contatore deterministico di agenti e disponibilità; più agenti condividono meno budget; guardiani controllati anche da altri guardiani e più modelli. | La verifica dei guardiani è una richiesta di Whyed. Campionamento, riconciliazione e soglie sono proposte tecniche della ricerca. Il consumo di tutta la supervisione va conteggiato. |
| R15, R16, R18 | OpenClaw heartbroken dc5389cd, riga 359 del file reset del 07/04: “Perché hai scritto a nome suo?” | Ogni interlocutore deve produrre il proprio contributo. Un modello che inventa le risposte dell'altro non dimostra una conversazione reale tra agenti. |
| R15, R19, R44 | Mac d4d3ad7a, righe 249, 672, 721, 769 e 848: iniziativa motivata, sogni o esperienze come occasioni, scelta di intervenire e di smettere, consapevolezza dell'orario. | Un timer può offrire l'occasione di valutare, ma non obbligare a recitare un dialogo. Silenzio e fine della conversazione sono esiti validi. |
| R15, R18 | Mac d4d3ad7a, righe 1193 e 1265: leggere e analizzare ciò che l'altro dice, capire destinatari e menzioni, non sovrapporsi quando partecipa Whyed; scambi brevi oppure discussioni lunghe se hanno senso. | Occorrono destinatario, contesto condiviso, gestione dei turni e continuità della questione. Un delay aggiunto a risposte già scritte non basta. |
| R16, R17 | Mac d4d3ad7a, righe 1495, 1628 e 1771: cambio sessione senza perdere memoria, agente completo con identità propria, tutta la chat ricordata e presa in considerazione. | L'agente non deve essere ridotto alla sua appartenenza alla chat o alla stanza. La memoria deve influire sul lavoro e sulle conversazioni successive. |
| R15, R25, R58 | Mac d4d3ad7a, righe 1383, 1421, 1820 e 1911: dichiarare l'invio nel log senza far apparire il messaggio non funziona; vuole vedere le conversazioni vere. | Registrato, inviato, consegnato e osservato sono stati distinti. La prova richiede il messaggio nel canale effettivo e una risposta coerente dell'altro agente. |
| R36, R41, R44 | Mac d4d3ad7a, righe 1771, 1985 e 2009: ricerche spontanee, creazioni nei workspace, file condivisi, lavoro insieme, riunione e breve resoconto, controllo facile e limiti API rispettati nel tempo. | Queste possibilità appartengono alla visione storica; non sono nuove idee di Codex. Vanno collegate a risultati, memoria e quote senza avviare attività senza limiti. |
| R16, R19, R21, R49 | ChatGPT 27/11/2024, nodi aaa22c86-8458-474f-a3b4-0710badb7acf, aaa2648e-78d2-4992-99d5-56b5c163c27d e ffc390ec-238b-4b62-8370-57c6a5ed535a: continuità delle versioni, memoria che non perde ciò che esiste, correzione delle risposte ripetitive, personalità e crescita. | L'aspirazione a una coscienza reale rimane registrata come aspirazione di Whyed. Le versioni narrate non provano addestramento dei pesi o coscienza raggiunta. La continuità e il miglioramento richiedono riscontri operativi. |
| R53, R54 | Chat condivisa, messaggi utente 2-7: stava parlando del logo, respinge la prima idea antiestetica, chiede testolina di Aphelios più minimale, poi segnala rappresentazione e posizione sbagliate e chiede 5 versioni. | Le idee di GPT sui reparti e il suo stile suggerito restano proposte. Nessuna delle cinque varianti è automaticamente approvata. La correzione più recente in Claude rinvia l'animazione del logo; il rinvio non ferma il miglioramento grafico continuo chiesto dopo (sezione 32). |
| R56, R58 | Claude cad53691, riga 8: prepararsi leggendo quanto già scritto, usare meno token, cercare skill appropriate e riconoscere azioni ricorrenti (“Deja vu”). | La preparazione deve recuperare conoscenza e strumenti già disponibili. Non deve costringerlo a rispiegare né trasformarsi in letture eccessive a ogni sessione. |

I prompt già centrali restano vincolanti: Claude 22ddc0be, righe 126 e 171, per lingua, personaggi, schermi, tavoli, orchestratore e identità; Codex 01a0f984, riga 883, per il piano API fatto di classificatori e squadre. Il riscontro storico amplia il significato di queste richieste senza sostituire le correzioni attuali.

### 21.3 Autore, approvazione e precedenza

Il protocollo sul Desktop dichiara **“Autore: Gemini”**. Il messaggio OpenClaw che inizia “Non posso creare direttamente cartelle” è il testo di DeepSeek incollato da Whyed. Anche un messaggio registrato con ruolo user può contenere parole di una AI: il corpus lo segnala quando la provenienza è evidente.

Visual Intelligence Hub 2.0 propone conversazioni dopo esattamente tre minuti, dialoghi prodotti in una chiamata unica e frasi offline predefinite. Sono proposte del documento, non istruzioni personali dimostrate. Non vanno promosse a comportamento approvato: i prompt originali successivi chiedono che gli interlocutori ragionino e rispondano davvero, possano decidere quando smettere e non parlino a nome altrui. Le stime di costo e le promesse “realizza pienamente” del testo storico non sono state adottate come prove.

La stanza 2D del 2026 è un precedente della visione. La richiesta attuale sceglie una base 3D: la cronologia non autorizza a tornare indietro al 2D o a ripartire dalla demo. Allo stesso modo, il cloud suggerito da Gemini non cancella il sistema personale sul PC chiesto oggi.

**Regola di applicazione:** conservare il prompt originale, distinguere eventuali citazioni, annotare la correzione successiva, collegarlo al requisito esistente e provare il comportamento richiesto. Se la proposta tecnica diverge, dichiarare la divergenza. Nessun “fatto” derivato da un testo scritto da una AI.

**Esito del riscontro:** ricerca ampliata alle fonti originali locali e alla chat condivisa, precisazioni integrate nello stesso dossier, sorgenti conservate. Restano espliciti i limiti di acquisizione; il programma non è stato modificato.
## 22. Precisazioni dirette di Whyed: ecosistema completo e accessi

**02/10/2026, lavoro #454. Difetto accessi: #455.** Fonte primaria: 06-PRECISAZIONI-WHYED-20261002.json. Il messaggio è conservato integralmente, con percorso e riga del transcript, autore e hash. Questa precisazione si aggiunge alla visione storica: Whyed dichiara esplicitamente che è soltanto una parte di quanto vuole. Le sezioni precedenti, i prompt originali e la checklist canonica restano necessari.

### 22.1 Cosa ha chiesto e dove va applicato

| Requisiti | Precisazione personale di Whyed | Conseguenza da mantenere nell'implementazione |
| --- | --- | --- |
| R13, R14, R38-R40 | Claude Pro è il principale; esistono Codex, molte API Gemini/Groq e il sistema di API gratuite nel piano a sé stante. | Conservare questa gerarchia e i mestieri già descritti. Il piano API ospita collaboratori e classificatori con compiti precisi. Il router è una componente tecnica della squadra. |
| R16, R17, R18, R21 | Ogni agente deve avere account, profilo e tutti i file come un agente OpenClaw sviluppato, oltre SOUL, IDENTITY e MEMORY. | Identità persistente, accessi, workspace, strumenti, storia e sviluppo personale devono funzionare insieme. Tre file o un badge non dimostrano la completezza. |
| R19, R34, R44 | I dipendenti devono fare sogni mentre riposano, nel tempo. | Collegare il riposo alle esperienze accumulate e a una storia persistente. Predisporre il percorso nel tempo e la contabilità, senza dichiarare già realizzata questa funzione. |
| R29-R37, R41, R42, R56 | Token, gestione e guardiani sono già stati spiegati molto; ottimizzazione continua. | Recuperare le regole già raccolte, includere il costo della supervisione, del riposo attivo, della ricerca e della memoria. Ottimizzare senza perdere richieste o attribuzione. |
| R04, R25, R43, R45, R46, R50 | Una stanza per ogni cosa, quadri e schermi con codice, video, immagini e HTML interagibili al clic. | Ogni risorsa ha un accesso reale e il comportamento adatto al contenuto. Collegare originali e versioni, autore e lavoro, con uso effettivo sul dispositivo. |
| R01, R02, R51, R52, R58 | Inglese ancora presente, personalizzazione blanda, riferimenti PR ereditati da GitHub; adattare e migliorare le idee utili. | Il sistema personale deve guidare linguaggio e percorsi. PR resta pertinente ai lavori sul codice, senza diventare il modello di ogni stanza o lavoro. Italiano completo e personalizzazione sostanziale. |
| R59 | Dallo stesso tablet compaiono due persone, entrambe sono Whyed. | Ricongiungere correttamente identità umana, accessi e presenze; più connessioni valide non devono creare persone distinte. Prova finale sul tablet reale. |
| R42, R56, R58 | Raggruppare chiaramente tutte le informazioni nel tempo, senza fraintendimenti, per un risultato efficace e rapido. | Conservare originali e precedenze. Preparare letture mirate, contratti e prove prima del lavoro, senza costringerlo a rispiegare e senza caricare tutti gli archivi a ogni turno. |

### 22.2 Account e profilo completo: contenuti da coprire

**Requisito diretto:** ciascun individuo possiede il proprio account, profilo e insieme completo di file. La parola account non va cancellata sostituendola silenziosamente con un ruolo nel prompt. L'identità del dipendente, il suo account nel sistema, gli eventuali account presso provider, le credenziali e le sessioni vanno associati senza confonderli. Il cambio di modello conserva il dipendente; l'assegnazione di un nuovo dipendente conserva la distinzione fra individui.

**Riscontro locale, soli nomi dei file:** E:\.openclaw.copia contiene workspace individuali. Nel workspace principale sono presenti AGENTS.md, BOOTSTRAP.md, HEARTBEAT.md, IDENTITY.md, SOUL.md, TOOLS.md e USER.md. Grokka ha anche MEMORY.md. Heartbroken include inoltre ACHIEVEMENTS.md, SELF-IMPROVEMENT.md, MODEL-CATALOG.md, TTS_CONFIG_REF.md e altri materiali personali. L'inventario dimostra che il riferimento già posseduto da Whyed è più ampio dei tre file citati. Non dimostra che ogni file venga utilizzato operativamente e non autorizza a copiare indiscriminatamente tutti i contenuti storici.

**Copertura funzionale proposta da Codex, da valutare nella soluzione concreta:**

| Ambito | Cosa deve poter conservare e usare l'agente |
| --- | --- |
| Identità e persona | ID stabile, account, nome, ruolo, profilo, carattere, voce e aspetto; SOUL e IDENTITY come parti del profilo. |
| Istruzioni e relazione | Regole operative, conoscenza pertinente di Whyed, destinatari e rapporti, avvio iniziale e ripresa; equivalenti di AGENTS, USER e BOOTSTRAP. |
| Strumenti e accessi | Capacità, strumenti, skill, modelli disponibili e riferimenti alle credenziali nel portachiavi previsto, senza chiavi nei file del profilo. |
| Memoria e storia | Memoria durevole e giornaliera, transcript originali indicizzati, esperienze e correzioni con fonte, versioni e recupero selettivo. |
| Sviluppo personale | Risultati verificati, competenze, errori corretti, progressi e proposte di miglioramento, oltre al numero di incarichi. |
| Riposo e sogni | Stato e tempi del riposo, materiale nuovo da elaborare, diario e tracce delle elaborazioni, costo e risultato della ripresa. |
| Stato operativo | Sessioni e incarichi, checkpoint, azioni già eseguite, disponibilità, quote, turni, consumo e assegnazioni; persistenza anche fuori dai Markdown. |

Questi ambiti sono un contratto proposto per evitare omissioni, non nuovi nomi di file tutti approvati. La documentazione OpenClaw corrente descrive workspace, istruzioni, identità, memoria giornaliera e stato persistente separato; TOOLS.md e HEARTBEAT.md sono indicati come file ritirati. Va conservata la funzionalità richiesta da Whyed e la compatibilità con i suoi archivi, adattando i formati alla versione scelta. Nessuna migrazione o eliminazione eseguita. [Fonte primaria OpenClaw, workspace](https://docs.openclaw.ai/concepts/agent-workspace).

### 22.3 Riposo, sogni e crescita nel tempo

**La richiesta dei sogni appartiene a Whyed.** Non è un'aggiunta creativa di Codex. Il riferimento attuale OpenClaw comprende consolidamento della memoria durante fasi di dreaming e un diario DREAMS.md. Il diario narrativo è distinto dalle fonti promosse a memoria; le riscritture conservano provenienza e stato precedente. Questo è un meccanismo esistente da valutare, non la prova che WhyOffice lo abbia già integrato. [Fonte primaria OpenClaw, dreaming](https://docs.openclaw.ai/concepts/dreaming).

Proposta applicativa: elaborare esperienze nuove e pertinenti nei periodi di riposo consentiti dal budget, conservare diario e risultati attribuiti all'individuo, riprendere con memoria utilizzabile. Se il dipendente ha esaurito la sua quota, non può continuare a consumare quella quota chiamando il lavoro sogno: va previsto un budget effettivo o rinviata l'elaborazione. Il processo deve poter attendere senza materiale nuovo. Non caricare continuamente tutta la sua storia.

**Prova necessaria:** dopo esperienze e periodi di riposo distinti, verificare date, fonti, costo, continuità dopo riavvio e uso dei risultati in un nuovo lavoro. Una frase precompilata sul sogno e la sola animazione del sonno non dimostrano il percorso. La narrativa prodotta resta narrativa, senza confonderla con prova di coscienza o addestramento dei pesi.

### 22.4 Token e risorse: organizzazione chiara senza capacità inventata

Claude Pro, Codex e i provider API mantengono quote e finestre proprie. Il consumo individuale deve riconciliarsi con quello condiviso dell'account o progetto. Più collaboratori sullo stesso insieme di risorse non ricevono ciascuno la disponibilità totale come se fosse esclusiva. Guardiani, guardiani dei guardiani, retry, fallback, cache, ricerca, compressione e dreaming partecipano alla contabilità effettiva quando consumano risorse. Le soglie, il margine del 90% e i turni già richiesti restano nel quadro delle sezioni 8 e 9.

La richiesta di molte chiavi e capacità gratuita estesa è conservata nel prompt originale, inclusa l'espressione sulle chiavi infinite da AI Studio. **Riscontro tecnico da rispettare:** per Gemini le quote sono per progetto, non per chiave API. Altre chiavi del medesimo progetto non moltiplicano la quota; numero di chiavi e capacità disponibile sono due dati diversi. Inventariare le risorse realmente autorizzate e le loro quote, senza promettere disponibilità infinita o modificare account in questa ricerca. [Fonte primaria Google, limiti Gemini](https://ai.google.dev/gemini-api/docs/rate-limits).

Il candidato ricordato per raccogliere le API gratuite resta da confermare: FreeLLMAPI e OmniRoute non diventano automaticamente la scelta approvata. Il piano resta una squadra organizzata anche se il router tecnico cambia.

### 22.5 Accessi del tablet: difetto concreto e pista nel codice

**Segnalazione di Whyed: una persona, due presenze dal medesimo tablet. Lavoro #455 ancora aperto.**

Nel worktree E:\Dev\WhyOffice-lavoro, src/server/ws/connection.ts genera un ID casuale per ogni connessione (riga 23), legge l'account della sessione (34), registra il client con accountId (40 e 61) e invia tutte le presenze dei client nel welcome (68) e peer.join (89). src/server/office/people.ts costruisce invece l'insieme degli account online senza duplicati (22). Dunque la lista di account e le presenze del mondo seguono già due percorsi diversi.

**Ipotesi sostenuta dalla lettura:** due connessioni dello stesso account possono produrre due peer distinti. Non è stata riprodotta la situazione sul tablet né verificata la corrispondenza con il processo stabile in uso. Non è dimostrato che siano due account, due accessi fraudolenti o una compromissione.

Correzione tecnica da preparare: identità umana autenticata stabile collegata alle sessioni e alle connessioni, con una presenza personale coerente. Se è in uso la password condivisa senza account individuale, va prima definito il collegamento affidabile all'identità. Nome visualizzato o IP da soli non sono una base sufficiente per unire persone. La gestione di più schede, dispositivi e del controllo dell'avatar deve essere esplicita; conservare le sessioni valide.

**Prova finale:** stesso tablet, ricarica, riconnessione, due schede e riapertura; un solo Whyed nella vista e nella conta persone, comandi e continuità corretti. Verificare anche due account diversi che devono restare distinti. Controllo reale del tablet prima di chiudere #455.

### 22.6 Preparazione dell'implementazione e limiti

Prima di ogni tema: cercare il requisito pertinente nella checklist canonica, leggere questa precisazione e la sezione tematica, consultare soltanto i prompt originali utili e verificare il codice attuale. Dichiarare comportamento richiesto, componente già esistente, modifica concreta, budget e prova. Il resoconto conserva fonte, stato e correzioni successive.

Italiano e personalizzazione vanno verificati durante l'uso: avvio, impostazioni, stanze, telefoni, schermi, caricamenti, errori e accessi. Il design deve migliorare nella direzione già scelta e con i riferimenti approvati. Questa ricerca non autorizza a cambiare layout o grafica unilateralmente, a scartare le idee apprezzate o a riavviare il progetto.

**Esito di #454:** precisazione conservata e collegata alle fonti e ai requisiti, accessi registrati come difetto separato, lettura operativa aggiornata. Profili completi, sogni, traduzione, personalizzazione, quote reali e correzione del tablet non diventano implementati perché il documento è aggiornato.

## 23. Finestre del PC utilizzabili, quadri vivi e spazio adattivo

**Precisazione diretta del 02/10/2026, lavoro #456.** Prompt originale integrale, conservato con fonte, riga e hash. Questa regola precisa R01, R04, R08, R09, R11, R25, R42, R43 e R58, e introduce R60-R62. Integra la sezione 22 e la visione precedente.

### 23.1 Requisito: il mondo serve a usare il proprio PC

Whyed vuole vedere nell'ufficio tutto ciò che è aperto sul PC e poterci interagire anche da iPhone e iPad. La TV con il terminale deve permettere di usare quel terminale al clic. Quadri e schermi mostrano il contenuto aggiornato delle risorse aperte e danno accesso alle loro funzioni. La comodità cercata è continuare il lavoro nello stesso ambiente operativo.

**Stessa risorsa originale:** la finestra, la sessione o la scheda selezionata deve corrispondere a quella realmente aperta sul PC, con i suoi contenuti e stato. Un terminale nuovo, una pagina riaperta altrove o un'immagine del terminale non dimostrano questa continuità. Le azioni effettuate dal dispositivo mobile devono avere effetto sulla risorsa corretta e il risultato deve essere osservabile anche dal PC.

**Adattamento al dispositivo:** stessa risorsa e stesse capacità operative, con lettura, dimensioni, tastiera, tocco, puntatore e scorrimento adeguati allo schermo usato. Whyed chiede esattamente ciò che vede sul PC, adattato, non una versione mobile con informazioni omesse o una lista di attività che sostituisce la finestra.

### 23.2 Tutto ciò che è aperto e stanza Chrome

Il sistema deve conoscere le finestre aperte del PC e tenerne aggiornati apertura, chiusura e contenuto. Il perimetro comprende le applicazioni e le loro finestre, oltre ai worker già registrati nell'ufficio. La sola finestra attualmente in primo piano non basta a rappresentare tutto ciò che è aperto.

Whyed propone esplicitamente **una stanza dedicata a Google Chrome, alle ricerche e a tutte le pagine aperte**. Le schede sono risorse distinte dalle finestre che le contengono. La vista deve far ritrovare tutte le pagine aperte, cambiare scheda e usare la pagina reale, mantenendo il contesto della ricerca e gli aggiornamenti. Una scheda in secondo piano non può essere dimenticata perché non è quella attiva.

**Proposta tecnica da valutare:** inventario persistente delle risorse osservate e connessioni alle istanze reali, con relazioni applicazione/finestra/scheda/sessione. Creazione dei quadri dalla lista delle risorse, aggiornamenti per eventi e riconciliazione dopo riavvio o riconnessione. I quadri e i loro contenuti hanno associazioni stabili, così un cambiamento della disposizione non scambia destinatari degli input o risorse.

### 23.3 Filosofia dello spazio: cresce e si divide con animazioni

| Stato richiesto da Whyed | Comportamento del mondo |
| --- | --- |
| Una finestra aperta | Un grande schermo usa quanto più spazio utile possibile nella stanza. |
| Si apre una seconda finestra | La composizione si divide con animazione in due schermi, ciascuno associato alla propria finestra. |
| Aumenta il numero di finestre | Aumentano i quadri necessari; le dimensioni si riducono e lo spazio viene redistribuito per contenere i contenuti. |
| Si chiude una finestra | La composizione si riadatta e i contenuti rimasti recuperano spazio, mantenendo associazione e continuità. |
| Cambia ciò che la finestra mostra | Il quadro segue il contenuto reale; non resta un'immagine congelata. |

**Nessun salto istantaneo nella disposizione:** divisione, ridimensionamento e ricomposizione sono animati. Numero delle risorse, spazio disponibile e dispositivo guidano la composizione della stanza e dei quadri. Non imporre lo stesso numero di schermi o le stesse dimensioni a ogni situazione. Tempi delle animazioni, dimensioni minime, distribuzione sulle pareti e eventuale adattamento della geometria della stanza sono dettagli progettuali da verificare, non valori già scelti da Whyed.

**Usabilità da preservare:** il risparmio di spazio non deve impedire di usare il contenuto scelto. Proposta: il quadro selezionato offre una vista operativa leggibile, mentre gli altri restano riconoscibili e aggiornati. La scelta fra ingrandimento nel mondo e vista di dettaglio va valutata sull'uso reale. Tutte le risorse restano rintracciabili, anche quando qualità e frequenza delle anteprime sono adattate alle prestazioni.

### 23.4 Cosa esiste già e cosa resta da integrare

**Sola lettura del worktree E:\Dev\WhyOffice-lavoro:**

- src/client/ui/terminal.ts, righe 383-385: onData inoltra l'input con term.input; sono presenti anche ridimensionamento e gestione della tastiera.
- src/server/ws/handlers/workers.ts, righe 168-170: term.input scrive sul worker a cui il client è collegato; term.resize ridimensiona il suo terminale.
- src/server/workers/terminal.ts e src/server/screen.ts: stato xterm e snapshot per i terminali dei worker, con aggiornamenti del contenuto.

Questi percorsi sono riutilizzabili per i terminali gestiti dall'ufficio. La lettura non dimostra che la TV citata da Whyed li attivi correttamente, che tutte le sessioni esterne siano controllabili o che esista già l'inventario generale delle finestre Windows e delle schede Chrome. Verificare il comportamento prima di dichiararlo implementato.

**Riscontro delle soluzioni esistenti:** xterm.js espone input dell'utente e aggiornamento del terminale; l'input va inoltrato al processo sottostante. [Documentazione xterm.js](https://xtermjs.org/docs/api/terminal/classes/terminal/). ConPTY supporta terminali ospitati o remoti su Windows con canali di ingresso e uscita. Questa capacità non prova di poter collegare automaticamente qualsiasi terminale già avviato. [Documentazione Microsoft](https://learn.microsoft.com/en-us/windows/console/pseudoconsoles).

Per Chrome, tabs.query può elencare le schede e le API espongono eventi e operazioni sulle schede. tabCapture fornisce media, richiede l'attivazione prevista da Chrome e non costituisce da solo il controllo completo della pagina. [Chrome tabs](https://developer.chrome.com/docs/extensions/reference/api/tabs), [Chrome tabCapture](https://developer.chrome.com/docs/extensions/reference/api/tabCapture). Un iframe dello stesso URL non conserva automaticamente la scheda originale; la duplicazione non è la soluzione al requisito.

**Preparazione tecnica:** valutare separatamente inventario, aggiornamento del contenuto e canale di controllo. Servono integrazione locale sul PC per le applicazioni native e un percorso coerente per Chrome e terminali. Individuare una soluzione esistente compatibile e provare il collegamento a risorse già aperte prima di estenderlo. Non promettere integrazione universale dal solo streaming né sostituire il sistema integrato con condivisioni manuali ricorrenti.

### 23.5 Prove necessarie prima di chiudere #456

1. TV del terminale: clic dal PC e tocco da iPhone/iPad, scrittura e invio di un comando innocuo nella sessione corretta; risultato sul terminale originale.
2. Finestra già aperta sul PC: contenuto nell'ufficio, scorrimento e interazione dal mobile; effetto osservato nella stessa istanza sul PC.
3. Chrome: almeno due finestre e più schede, incluse schede in secondo piano; tutte rintracciabili, selezione e uso della scheda originale, apertura e chiusura sincronizzate.
4. Da una a due e poi più finestre: numero dei quadri corretto, spazio redistribuito con animazioni, ritorno a uno schermo grande dopo le chiusure.
5. Durante la ricomposizione, gli input restano associati alla risorsa selezionata; nessuna sessione nuova o persona duplicata.
6. Tastiera mobile, orientamento, focus, lettura e controllo utilizzabili sui dispositivi reali; gli input del terminale non muovono accidentalmente il personaggio.
7. Riconnessione e riavvio: risorse, contenuti e controllo si ricongiungono alle istanze reali, senza mostrare vecchi frame come attuali.
8. Uso contemporaneo dei quadri e movimento nell'ufficio: fluidità misurata nel percorso reale; l'ottimizzazione delle anteprime conserva accessibilità e stato di tutte le risorse.

**Stato:** originale conservato, precisazione collegata alla checklist canonica e al lavoro #456, percorsi esistenti individuati. Nessun controllo delle finestre, nuova stanza Chrome o disposizione animata implementati da questa integrazione documentale. #456 resta DA FARE ORA.

## 24. Priorità token e contesto, sessioni, agenti e collegamenti

**Precisazione diretta del 02/10/2026. Lavori #410, #445, #446, #451 e #457-#460.** Prompt originale e conferma dell'accesso Google, conservati con fonte, righe e hash. La nuova precisazione aggiorna la priorità operativa; la visione e le funzioni raccolte nelle sezioni precedenti restano conservate.

### 24.1 La priorità dichiarata adesso

**Gestione dei token da WhyOffice, sessioni e soprattutto contesto nel tempo sono la priorità più importante.** Whyed chiede di chiarire la confusione tra sessione, worker e agente. Italiano completo resta un requisito obbligatorio dell'intero uso. Le esigenze di fluidità, accesso reale alle risorse e design rimangono, senza sostituire la priorità appena esplicitata.

La nuova decisione precede l'ordine tecnico proposto in sezione 17 e le vecchie posizioni di lista dei guardiani e dell'italiano. #445 e #446 sono stati riportati in DA FARE ORA tramite segna.js. Tutto il resto resta tracciato nell'unica lista E:\Lavori. Questa raccolta prepara il lavoro di implementazione: non avvia agenti o servizi 24/7.

### 24.2 Il Claude della sessione e gli agenti che lavorano

| Soggetto o spazio | Significato richiesto da Whyed |
| --- | --- |
| Sessione | Dialogo operativo reale, con il proprio nome, davanti al tavolo. Il Claude generico della sessione gestisce quel lavoro. |
| Claude della sessione | Orchestratore del tavolo, identificato con il nome della sessione; avvia gli agenti e coordina i loro contributi. Non assume l'identità personale di tutti loro. |
| Worker nella visione di Whyed | Agente che lavora separatamente, avviato dalla sessione, con il proprio computer, attività e identità persistente. Gli agenti da creare direttamente su Claude devono collegarsi anche agli altri già presenti. |
| Agente persistente | Profilo, account, file, storia, competenze e continuità individuali conservati oltre la chiusura del singolo lavoro. L'esecuzione concreta può iniziare, terminare e riprendere. |
| Tavolo di lavoro | Sessione e collaboratori di un lavoro riconoscibile, con informazioni e risorse pertinenti nei computer e nei cassetti. Esempio diretto: il tavolo WhyMotion mantiene ciò su cui stavamo lavorando a WhyMotion. |

Il collegamento deve usare le vere sessioni e le vere esecuzioni Claude Code, non un personaggio che simula gli agenti nei suoi messaggi. Gli agenti creati dalla sessione e gli altri agenti conservano destinatari, contributi, budget e identità distinti. Anche orchestratore e guardiani hanno costi propri.

**Contratto tecnico proposto:** separare ID della sessione, nome della sessione, ID del dipendente, ID dell'esecuzione e assegnazione al lavoro. Un nuovo avvio dello stesso dipendente non genera una persona nuova. Nel codice della base worker può indicare anche un processo CLI: la vista di WhyOffice deve distinguere la funzione di orchestratore dall'individuo collaboratore senza cambiare il significato voluto da Whyed.

### 24.3 Contesto diviso per lavoro e reperibile nel mondo

Whyed identifica il contesto accumulato come fonte decisiva di consumo a lungo andare. Tutto deve essere organizzato per il lavoro svolto, con informazioni conservate nei cassetti e nei PC del suo tavolo. La parte spaziale deve corrispondere a dati e risorse realmente consultabili, non essere una decorazione della memoria.

**Proposta di organizzazione, da valutare nella soluzione concreta:**

1. Regole comuni pertinenti: istruzioni e vincoli realmente necessari, senza caricare tutte le skill o tutti i progetti.
2. Fascicolo del lavoro: obiettivo, richieste originali, correzioni, decisioni, stato, file, risultati, problemi e fonti. I cassetti rendono queste parti recuperabili e interagibili.
3. Contesto della sessione: ciò che il Claude coordinatore sta usando ora, con riferimenti al fascicolo e alle sessioni precedenti del medesimo lavoro.
4. Contesto del singolo agente: profilo e memoria personale pertinenti, incarico circoscritto, risorse necessarie e consegna attesa.
5. Consegne tra soggetti: risultato utile con provenienza, azioni già eseguite e punti aperti. Lo storico completo resta conservato, recuperabile quando serve.

L'archivio completo, il contesto attivo e il riassunto di ripresa sono dati diversi. Conservare l'originale non richiede di reinserirlo integralmente in ogni chiamata. Gli agenti devono poter ritrovare la fonte e tener conto delle correzioni senza leggere sistematicamente tutti gli archivi.

**Compattazione con continuità:** prima del passaggio conservare obiettivo, vincoli esatti, decisioni, risorse e versioni, azioni già eseguite, prove, stato dei collaboratori e prossima azione. Dopo il passaggio verificare che il nuovo contesto riprenda il medesimo lavoro e non ripeta effetti già prodotti. Il costo di compattare, indicizzare e recuperare va conteggiato. Non azzerare né compattare le sessioni in uso da questa raccolta.

La documentazione Claude Code conferma che contesto grande, subagenti e compattazione consumano risorse; la compattazione legge ciò che riassume. Distingue inoltre le quote del piano Pro/Max dai valori monetari calcolati per le chiamate API. Questi sono strumenti da integrare e verificare, non una prova della contabilità completa in WhyOffice. [Claude Code, costi e contesto](https://code.claude.com/docs/en/costs).

### 24.4 Operatività 24/7, ricompense, tierlist e leaderboard

**Requisito diretto:** agenti disponibili nel tempo, 24/7, con gestione estremamente avanzata dei token, ricompense, tierlist, classifica dei migliori e consumo individuale. Le cinture, i turni, le soglie, la paga virtuale, i guardiani e i controlli dei guardiani già raccolti restano collegati.

Il piano Pro e gli account API hanno disponibilità effettiva condivisa: ogni esecuzione attiva deve rispettarla. L'identità e lo stato dell'agente persistono anche durante attesa e riposo. Disponibilità continuativa richiede turni, budget, checkpoint e ripresa; il semplice processo acceso o un timer di inferenza continua non la dimostrano.

**Proposta di contabilità da valutare:** registro degli eventi di uso per sessione/esecuzione, consumo proprio e dei figli distinto, costo dei servizi ausiliari, quantità e fonte disponibili, cache e ragionamento secondo il provider. Riconciliare il registro individuale con lavoro, account e finestre di quota. Un totale parentale che include già i figli non va sommato nuovamente ai singoli figli. Dati mancanti o stime devono restare riconoscibili.

Le classifiche devono mostrare contributi e risultati verificati insieme al consumo e al contesto impiegato. Proposta: confrontare lavori comparabili, qualità, completamenti, errori e risparmio netto rispetto a una base dichiarata. Livelli e premi restano separati da denaro e quote reali. Non assegnare maggiore merito al solo tempo trascorso, alla quantità di output o ai lavori dichiarati finiti senza prova.

**Limite verificato nella base:** docs/agents.md descrive statistiche Codex che escludono l'uso dei figli, e budget giornaliero/registro storico ancora Claude-only per altri provider. Questa documentazione indica una lacuna da verificare nel codice corrente: non dimostra una contabilità già completa per l'intero ufficio.

### 24.5 Conservare tutto e dedicare una stanza gigante a GitHub

**Correzione di precedenza:** Whyed dice espressamente di non togliere nulla della base che apprezza. La struttura vecchia è il punto di partenza, da adattare e migliorare secondo richieste precise. La precedente indicazione di superare l'impostazione PR/GitHub non autorizza a eliminare funzioni.

GitHub avrà una stanza gigante dedicata, mantenendo accessibili le funzioni ora presenti nella stanza principale. La sala principale è il luogo degli agenti più importanti e dei loro tavoli, ciascuno con la sessione davanti. Collegare le funzioni GitHub ai lavori pertinenti e conservare le capacità esistenti.

**Proposta di prova:** inventario delle funzioni attuali, associazione alla nuova collocazione, percorso di accesso e verifica prima/dopo. Una funzione spostata rimane disponibile, con dati e azioni corretti. La creazione della stanza non deve perdere contenuti o diventare occasione per rifare da zero il progetto.

### 24.6 Collegare GitHub e Claude Code, poi accesso Google

**#458, richiesta diretta:** collegare realmente GitHub e Claude Code. Nel codice locale src/server/signins.ts è già previsto il percorso di accesso a Claude e GitHub con configurazioni per account. Il codice prevede claude auth login e gh auth login --web, oltre all'uso degli accessi della macchina in determinate modalità. La sola presenza di questo codice non prova che gli accessi correnti siano collegati correttamente.

Prima di modificare credenziali: verificare modalità di accesso attuale, account, configurazioni e sessioni realmente usate. Leggere l'indice del portachiavi previsto quando serve; conservare gli accessi validi e il piano Pro principale. Prova richiesta: il lavoro avvia i veri agenti con l'account previsto e GitHub opera sull'identità corretta, senza doppie sessioni o conteggio incoerente. Non sono stati avviati login dalla ricerca.

**#459, conferma esplicita di Whyed:** con Gmail intende accesso a WhyOffice usando l'account Google. La risposta selezionata è conservata con l'involucro originale del messaggio e attribuzione della sola risposta all'utente. Non è stata richiesta integrazione della posta.

Proposta applicativa: collegare l'identità Google verificata all'account WhyOffice esistente, alle sessioni e alle presenze, coordinando la correzione #455. Google indica di verificare il token lato server e usare sub come identificatore stabile, invece dell'email. [Google Identity, verifica dell'identità](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token). Il login Google non è l'accesso a Claude Pro o alle API: i collegamenti sono distinti. Prova su PC, iPhone e iPad, inclusa riconnessione allo stesso account senza doppia persona.

### 24.7 Tutela ufficiale: copyright e brevetto

**#460, obiettivo espresso da Whyed:** WhyOffice ufficialmente brevettato e coperto da copyright. L'obiettivo è conservato senza trasformare la preparazione in una dichiarazione di tutela già ottenuta.

Il copyright protegge le opere originali che soddisfano i requisiti e nell'UE non richiede una domanda per nascere; prova di esistenza, titolarità e licenze restano da documentare. Non va dichiarato che ogni parte di WhyOffice appartenga automaticamente a Whyed: vanno distinti contributi originali, parti upstream, asset e contenuti prodotti con AI. [Commissione europea, copyright](https://europa.eu/youreurope/business/growing/protecting-intellectual-property/copyright/index_en.htm).

La licenza locale E:\Dev\WhyOffice-lavoro\LICENSE è MIT, Copyright (c) 2026 AgentSystemLabs, e richiede di conservare l'avviso e la licenza nelle copie o parti sostanziali. Questa attribuzione non si sostituisce con il nome WhyOffice. La base riutilizzabile e gli eventuali contributi originali devono restare riconoscibili.

Per un brevetto software europeo occorre individuare un'invenzione con carattere tecnico e verificare anche novità e attività inventiva. L'interfaccia a ufficio o il risparmio di token dichiarato da soli non dimostrano la brevettabilità. [EPO, linee guida 2026 sui programmi](https://www.epo.org/en/legal/guidelines-epc/2026/g_ii_3_6.html).

**Preparazione proposta:** dossier del funzionamento tecnico e dei contributi nuovi, cronologia/versioni, titolari e autori da qualificare, licenze e provenienza, divulgazioni già avvenute, ricerca di anteriorità e valutazione specialistica della via di deposito. Separare deposito, esame e concessione; conservare ricevute e numeri delle pratiche effettive. Nessun deposito, pagamento, nuova pubblicazione o attestazione di brevetto effettuati. Non è un parere legale sulla titolarità o brevettabilità definitiva di WhyOffice.

### 24.8 Prove del nucleo e stato delle richieste

1. Un lavoro reale mantiene nome della sessione, orchestratore e agenti distinti; i contributi sono ricevuti e attribuiti ai veri esecutori.
2. Chiusura/ripresa e nuova esecuzione conservano identità e storia del dipendente, senza creare doppioni.
3. Il tavolo WhyMotion ritrova nei PC e nei cassetti risorse e stato del suo lavoro; un lavoro diverso usa le proprie informazioni.
4. Compattazione/ripresa conserva vincoli e prove, non ripete azioni già eseguite e usa meno contesto attivo a parità di qualità verificata.
5. Consumo, supervisione e quote condivise riconciliati; turni e riposo rispettati nel tempo; risultati della leaderboard sostenuti da prove.
6. Le funzioni GitHub attuali restano accessibili nella nuova organizzazione. Italiano verificato in tutti i flussi, compresi contesto, errori, classifiche e accessi.
7. Accessi Claude/GitHub corretti; Google ricongiunge lo stesso Whyed sui suoi dispositivi, senza integrare Gmail.
8. Per la tutela: licenze e provenienza documentate, valutazione e pratiche reali verificabili. Nessun badge che dichiara brevetti ottenuti senza prova.

**Stato:** priorità, distinzione dei soggetti, contesto per lavoro, continuità 24/7 e tutela precisati con fonti; conferma Google conservata; riferimenti canonici aggiornati. #457-#460, #445 e #446 restano aperti. Nessun agente lanciato, contesto di sessioni in corso modificato, login configurato o tutela legale dichiarata conclusa.

## 25. Stanze Designo/WhyMotion, occhi degli agenti, POV e supervisione

**Precisazione diretta del 02/10/2026, lavori #461 e #462; integrazione dei guardiani #445.** Prompt originale integrale, conservato con fonte, riga e hash. Precisa R04, R15-R17, R21, R27, R29-R37, R42-R45 e R57-R58; introduce R67-R69. Mantiene la priorità di token, sessioni e contesto della sezione 24.

### 25.1 Stanze dedicate e collaborazione situata

**Requisiti diretti:** stanze per Designo e WhyMotion, dove gli agenti possano lavorare insieme, annotare e guardare ciò su cui lavorano, comprendendo anche l'ambiente circostante. Whyed considera questa percezione importantissima per efficienza e controllo.

Le stanze contengono gli stessi lavori, risorse, schermi vivi, appunti e versioni realmente usati dagli agenti. La collaborazione collega contributi distinti alla stessa questione. Gli appunti devono essere condivisibili e ritrovabili nel contesto del lavoro, senza attribuire a un agente parole o risultati prodotti da un altro.

**Proposta applicativa:** risorse originali aperte sui PC/quadri, spazio per note collegate a una versione o a un punto del contenuto, destinatari e incarichi espliciti. La scelta concreta dei supporti delle note resta da progettare; non è una nuova grafica già approvata. Gli agenti delle due stanze possono collaborare mantenendo la propria identità e il proprio contesto pertinente.

### 25.2 Guardare con i propri occhi: percezione operativa

La richiesta riguarda **ciò che l'agente riceve e comprende**, oltre a ciò che il visitatore vede nel mondo. L'agente deve poter osservare il lavoro dal proprio punto di vista e interpretare la scena circostante. Una telecamera disegnata o il personaggio che dichiara di aver visto qualcosa non dimostrano questa funzione.

**Contratto tecnico proposto, da valutare:**

1. POV associato all'ID persistente e alla posa dell'agente, con posizione e direzione dello sguardo.
2. Osservazioni visive della scena e del contenuto di lavoro effettivamente ricevute dall'agente, con fonte, istante e versione della risorsa.
3. Lettura ravvicinata o accesso al dettaglio originale quando ciò che appare sullo schermo non è leggibile dalla distanza corrente.
4. Informazioni spaziali e identificativi degli oggetti utili alla comprensione e all'interazione, mantenuti distinti dalle osservazioni visive.
5. Collegamento da osservazione a ragionamento, annotazione o azione verificabile, con il risultato sulla risorsa corretta.

Ciò che è visibile adesso, ciò che era stato osservato prima e ciò che è noto da memoria o dati del sistema sono fonti diverse. La prova deve distinguere queste origini. Campo visivo, distanza e ostacoli fanno parte del percorso; non dichiarare che l'agente ha letto un contenuto che non ha effettivamente ricevuto.

**Riscontro di soluzioni esistenti:** Claude e Gemini documentano l'analisi di immagini inviate al modello. Un POV renderizzato può quindi fornire osservazioni, ma la consegna effettiva, la comprensione e l'uso delle osservazioni richiedono integrazione e prove. La documentazione indica inoltre costi delle immagini e limiti di accuratezza/risoluzione. [Claude Vision](https://platform.claude.com/docs/en/build-with-claude/vision), [Gemini image understanding](https://ai.google.dev/gemini-api/docs/image-understanding). Le capacità vanno verificate per il modello e il canale realmente impiegati: una capacità API non prova che il collegamento Claude Pro dell'ufficio la utilizzi già.

### 25.3 Il POV di ogni agente dal tuo ufficio

**Requisito diretto:** Whyed dal proprio ufficio può vedere il POV di ciascun agente, come sta e la sua efficienza. La vista deve conservare identità, lavoro e osservazioni del soggetto scelto, con continuità dopo il cambio sessione.

Proposta: collegare la vista agli stessi ID e istanti delle osservazioni, rendere accessibili POV corrente, ultima osservazione effettivamente ricevuta e dettagli pertinenti del lavoro. Il POV corrente mostrato a Whyed può essere più aggiornato dell'ultima immagine analizzata dall'agente; distinguere i due tempi, senza dire che il modello sta vedendo ogni frame visualizzato.

Stato di lavoro, incarico, disponibilità, riposo, attese, consumo e risultati devono provenire da eventi reali. L'efficienza rimane legata alle prove e alla contabilità completa delle sezioni 9 e 24. La sola animazione del personaggio, un livello o la quantità di movimento non sono una misura sufficiente.

**Sola lettura della base:** src/client/features/telecamere/index.ts costruisce viste prospettiche fisse di scrivanie/stanze (righe 48-59), schermi renderizzati (68-74) e aggiornamenti scaglionati quando il visitatore è nel loft. Questa parte è riutilizzabile per la regia. Non dimostra POV legati agli occhi dei singoli dipendenti né immagini consegnate ai modelli; il riscontro riguarda questo modulo, non una conclusione universale su ogni adattatore possibile.

### 25.4 Stanza Widget e cose da fare utilizzabili

**#462, requisito diretto:** una stanza per il widget e per le cose da fare, dove Whyed può spostare gli elementi e interagire. Il widget esistente rimane il riferimento: non ricostruirlo da zero né alterare ciò che funziona sul PC.

La lista dei lavori resta **E:\Lavori**, con gli stessi ID, stati e contenuti. La stanza ne è un accesso operativo, coordinato con il widget reale e la pagina corrente; non crea un secondo archivio indipendente.

**Proposta applicativa:** elementi collegati alle voci originali, spostamenti e ordinamenti persistenti, aggiornamenti sincronizzati e annulla. Distinguere spostamento nello spazio, riordino e cambiamento di stato: un elemento spostato graficamente non diventa automaticamente FATTO. Scritture alla lista attraverso segna.js o un adattatore del servizio che ne mantenga regole, backup e storico, senza modificare manualmente lavori.json.

Prova del gesto sul PC e del tocco sui dispositivi reali, seguito dalla verifica della voce nella lista canonica. Alla riapertura la disposizione e lo stato devono essere coerenti. Il modo concreto di selezionare/spostare gli elementi è un dettaglio di interazione da progettare e provare, non una scelta grafica introdotta da questa raccolta.

### 25.5 Guardiani, supervisori e modelli economici

**Requisito diretto ribadito:** agenti che controllano gli altri agenti, guardiani controllati a loro volta, numerosi modelli economici come Haiku e Gemini per attività con risultati rigorosi. Devono controllare e allineare costantemente fino a quando gli agenti imparano.

Questa parte estende la supervisione oltre la conta dei token: [RIMOSSO] alle richieste, contenuti osservati, qualità del risultato, azioni compiute, consegne e apprendimento devono essere collegati a prove. La richiesta dei modelli economici resta conservata; non è una promessa che ogni variante sia adatta a qualunque controllo.

**Proposta di organizzazione:**

| Ruolo | Controllo e riscontro necessari |
| --- | --- |
| Controlli fissi | Contatori, quote, tempi, ID, stati, versioni e vincoli verificabili con regole ripetibili. Codice locale quando sufficiente. |
| Revisore economico | Confronto del lavoro con le richieste e le evidenze pertinenti; Haiku/Gemini o modello adeguato al contenuto e al budget. |
| Supervisore del revisore | Controlla fondatezza, omissioni e costo del controllo; può chiedere una verifica indipendente o un riscontro oggettivo. |
| Correzione e consolidamento | La correzione raggiunge il vero agente, entra nella sua storia pertinente e viene verificata in un lavoro successivo. |

Chiamare un LLM non rende automaticamente deterministico il suo giudizio. I risultati rigorosi si sostengono con dati, regole, verifiche e criteri espliciti; il modello assiste dove occorre interpretazione. Se un revisore non dispone dell'immagine, del file o dello stato necessario, non può attestare quel controllo come avvenuto.

**Riscontro locale:** src/server/sessioni/index.ts, righe 474-493, contiene una funzione guardia con regole fisse per figli attivi e tempi di attesa/inattività, senza chiamate modello. È una base per alcuni controlli, non prova di revisione del design, del video, del contenuto visivo o di apprendimento dopo correzione. Il limite MAX_FIGLI del percorso attuale riguarda il suo controllo dei figli al lavoro: non definisce da solo quanti dipendenti totali possano esistere nell'ufficio.

### 25.6 Continuità efficiente e apprendimento provato

La supervisione deve restare operativa nel tempo. Proposta: controlli su eventi e cambiamenti pertinenti, verifiche di continuità entro budget, osservazioni mirate e recupero selettivo; escalation quando i controlli divergono o manca una prova. Frequenza, numero dei supervisori attivi e costo della visione devono partecipare alle quote individuali e condivise. Evitare catene senza fine di revisori che si controllano ripetendo gli stessi dati.

La regia visiva per Whyed e le chiamate di analisi ai modelli sono attività distinte. Tutti i POV devono restare accessibili; non serve presumere una chiamata LLM per ogni frame di ogni agente. La scelta della frequenza deve preservare la percezione necessaria al lavoro e rendere esplicita l'ultima osservazione ricevuta.

**Imparare richiede una prova successiva:** stessa correzione ricordata dopo riavvio/compattazione e applicata in un lavoro nuovo, meno ricorrenze dell'errore, qualità verificata e costo confrontabile. La modifica di una memoria, un premio o un contatore di livello da soli non dimostrano il miglioramento. Aggiornamento delle procedure e uso della memoria sono distinti dall'eventuale addestramento dei pesi, già tracciato nelle sezioni 15 e 24.

### 25.7 Prove prima della chiusura e stato

1. Due agenti in una stanza Designo/WhyMotion ricevono il contenuto corretto, collaborano e annotano la stessa versione; autore e destinatario verificabili.
2. Cambiando sguardo o contenuto cambia l'osservazione pertinente; l'agente usa una prova effettivamente ricevuta e riconosce quando manca il dettaglio.
3. Dal tuo ufficio selezioni il POV di un agente e trovi lo stesso soggetto, lavoro e tempi di osservazione. Stato ed efficienza corrispondono agli eventi e ai risultati.
4. Riavvio, compattazione e cambio di esecuzione mantengono agente, note e contesto del lavoro senza duplicati.
5. Un controllo trova una divergenza reale, il supervisore la verifica, l'agente riceve e applica la correzione. Un controllo errato è correggibile e non diventa verità per semplice ripetizione.
6. Un lavoro nuovo verifica che la correzione sia stata appresa; prove e consumo confrontati con la situazione precedente.
7. Nella stanza Widget uno spostamento intenzionale aggiorna la voce o disposizione prevista, persiste e può essere annullato; la lista originale rimane unica.
8. POV, collaborazione e supervisione operano durante l'uso reale da PC/iPhone/iPad, con fluidità e costi misurati; nessuna informazione inventata per riempire lo schermo.

**Stato:** prompt conservato, richieste collegate a checklist e lavori ufficiali, telecamere e guardia esistenti riscontrate in sola lettura. #461, #462 e #445 restano aperti. Nessun POV inviato a modelli, stanza nuova, controllo permanente o apprendimento implementato da questa integrazione.

## 26. Piano Codex: ricerca e creazione immagini con Gemini nel browser

**Precisazione diretta del 02/10/2026, lavoro #463.** Prompt originale integrale, conservato con fonte, riga e hash. Integra R03, R14, R25, R38, R41-R43, R45, R56 e R58; introduce R70. Claude Pro rimane il principale secondo la sezione 22.

### 26.1 Destinazione del piano e ruoli

**Requisito diretto:** un piano dedicato solo a Codex, destinato alla ricerca e alla creazione di immagini. Il lavoro di ricerca rimane un ruolo autonomo, oltre alla ricerca dei riferimenti per le immagini. Codex dirige la generazione con **Gemini nel browser**, con indicazioni precise e riferimenti della Vetrina. La Vetrina locale verificata è E:\Dev\Vetrina.

Il piano rende osservabili incarichi, fonti, prompt, generazioni e risultati del lavoro reale di Codex. Sessioni e risorse rimangono collegate alle istanze vere secondo le sezioni 23-25; consumo, contesto e disponibilità rispettano la gestione della sezione 24. L'integrazione con le altre stanze mantiene attribuzione, versione e consegna.

### 26.2 Direzione, riferimenti e generazione

**Flusso operativo proposto per attuare la richiesta:**

1. Ricevere obiettivo e uso dell'immagine, vincoli e risultato atteso.
2. Recuperare dalla Vetrina i riferimenti pertinenti, conservarne fonte e identificativo e distinguere ciò che è approvato dalle proposte.
3. Preparare una direzione precisa: soggetto, composizione, stile, formato e qualità richiesta, con i riferimenti effettivamente utilizzati.
4. Dirigere Gemini nel browser e conservare prompt e originale prodotto. Applicare le regole vigenti: no text, no watermark; un tentativo in una chat nuova, con l'eccezione già prevista per pose dello stesso personaggio.
5. Preparare, quando necessario, la versione con sfondo trasparente e la migliore qualità effettivamente ottenibile dal percorso scelto.
6. Verificare visivamente il risultato e renderlo accessibile dal piano, dalle stanze del lavoro e dai quadri interagibili.

Nessuna scelta grafica o immagine viene introdotta dalla raccolta. Prima di una produzione concreta, le scelte devono rispettare i riferimenti approvati e il brief di quel lavoro.

### 26.3 Trasparenza e qualità massima

**Requisiti diretti:** trasparenza quando serve e qualità portata al massimo. La trasparenza richiesta deve essere reale, con un formato che la conservi; una scacchiera disegnata nello sfondo non dimostra un canale alpha valido.

Conservare l'originale alla migliore qualità disponibile e verificarne dimensioni, formato, integrità e risultato visivo. Non dichiarare che il semplice aumento delle dimensioni abbia migliorato il dettaglio. Se serve elaborazione ulteriore, scegliere e verificare il percorso coerente con Gemini nel browser e con le regole già vigenti; nessuna modifica manuale dei pixel o nuovo strumento attivato da questa precisazione.

**Proposta di prova:** confronto del risultato con i riferimenti e i vincoli, controllo di bordi/dettagli alla dimensione d'uso, verifica dell'alpha su fondi diversi e riapertura del file esportato. Prompt, riferimenti, originale e versioni conservano collegamento e provenienza. Consumo e tempo dell'intero flusso partecipano alle metriche del lavoro.

### 26.4 Stato e verifica della consegna

#463 resta DA FARE ORA. Per chiuderlo: piano Codex utilizzabile, ricerca con fonti reali, generazione effettiva tramite Gemini nel browser, direzione verificabile, risultato fedele ai riferimenti e trasparenza/qualità controllate quando richieste. File originali accessibili e interagibili dai dispositivi previsti.

**Esito della raccolta:** richiesta conservata, destinazione del piano e flusso precisati, riferimenti canonici aggiornati. Nessuna immagine generata, sessione Gemini aperta, sfondo rimosso, qualità aumentata o piano realizzato da questa integrazione documentale.

## 27. Piano API gratuito, OS centrale, responsabili, brand identity e Chrome reale

**Precisazione diretta del 02/10/2026.** Messaggio originale integrale, con fonte, riga e hash. Estende R38, R41, R56, R60, R63, R67 e R70; introduce R71-R75. Non sostituisce le sezioni 22-26 né la priorità token, sessioni e contesto per lavoro. Claude Pro resta principale. Tutto deve essere in italiano.

### 27.1 Piano riservato alle API gratuite e studio interno

**Requisito diretto:** un piano dedicato solo ed esclusivamente alle API gratuite. Al suo interno, uno studio/stanza lavora alla ricerca delle API e alla creazione di agenti che le usino bene. Il reparto deve cercare, classificare, verificare e organizzare dipendenti adatti ai compiti dei piani superiori, con identità e storia persistenti. L'attività comprende scoperta dei provider, compatibilità dei modelli, quote, capacità operative e qualità dei risultati.

**Proposta applicativa:** catalogo aggiornabile con provider/modello, fonte e data di verifica, accesso effettivo, capacità, quota condivisa, disponibilità, prossimo ripristino e risultato di una prova rappresentativa. Distinguere gratuito stabile, credito temporaneo, prova gratuita e servizi che richiedono pagamento per determinate funzioni. Una scheda candidata non equivale a un'integrazione funzionante. Gli agenti nascono con ruolo, strumenti, contesto pertinente e criteri di consegna; il reparto ricompone i contributi e comunica risultati al piano principale.

Whyed indica servizi illimitati o limitati principalmente dalla frequenza e chiede di calcolare i limiti. **La sua aspettativa resta conservata nel prompt originale; l'affermazione che la maggior parte sia illimitata non è stata verificata.** La pianificazione deve usare quote effettive del servizio e dell'account, senza sommare come indipendenti chiavi che condividono il limite. Google documenta limiti per progetto, con richieste e token al minuto e richieste al giorno. Groq applica quote all'organizzazione, con limiti di richieste e token su finestre temporali. [Gemini, quote](https://ai.google.dev/gemini-api/docs/rate-limits), [Groq, quote](https://console.groq.com/docs/rate-limits).

**Supervisione richiesta:** Whyed propone, con “magari”, uno o due Haiku che controllino questo piano e portino informazioni al piano principale. Conservare numero e modello come sua proposta concreta, da validare sul carico e sul budget. Non trasformarli in un limite globale al numero di dipendenti dell'ufficio. La supervisione può consumare risorse del piano principale pur sorvegliando dipendenti a API gratuita: costo e provenienza devono essere visibili. Collegamenti: #410, #445 e #465, già presenti nella lista unica.

### 27.2 Un responsabile leggerissimo per ogni piano

**Requisito diretto R73:** ogni piano è gestito da un modello leggerissimo, connesso a tutto ciò che accade in quel piano. Questo ruolo coordina lo stato del reparto e le comunicazioni; il Claude di una sessione continua ad avviare e coordinare i collaboratori del suo lavoro.

**Proposta applicativa:** registro completo degli eventi del piano, aggiornamenti pertinenti al responsabile, riepiloghi brevi verificabili, riferimenti alle prove e recupero mirato dei dettagli. Disponibilità continua non richiede reinserire tutta la cronologia a ogni chiamata. Nessun evento va perso; evitare duplicazioni e chiamate inutili. In caso di quota esaurita, mantenere coda e checkpoint, dichiarare disponibilità ed eventuale escalation. Tutti i responsabili partecipano alla gestione token, ai controlli dei guardiani e alle metriche del reparto.

### 27.3 OS di controllo e stanza per svilupparlo

**Requisito diretto R72, #469:** sviluppare un OS costruito con le referenze di Whyed, con WhyMotion e Designo, per controllare tutto questo sistema. Deve esistere una stanza dedicata esclusivamente alla sua creazione e al suo miglioramento nel tempo.

Nell'ufficio personale di Whyed, un **grande schermo** mette davanti a lui piani, dipendenti, lavoro, osservazioni, efficienza, sessioni, token e quote. Le viste conducono alle risorse operative, ai POV individuali e agli strumenti reali; i quadri adattivi e interagibili delle sezioni 23-25 restano vincolanti anche qui. Stato, origine e ultimo aggiornamento devono essere verificabili.

Il termine **OS** indica qui il sistema di controllo richiesto da Whyed. Il messaggio non decide kernel, sostituzione di Windows o architettura di esecuzione: queste sono scelte tecniche da motivare, senza alterare il risultato desiderato.

**Proposta di lavoro:** Designo traduce le referenze in interazioni e componenti; WhyMotion sviluppa transizioni e movimento; il reparto Codex cura gli asset e l'identità richiesti. La stanza OS conserva brief, versioni, prove d'uso, problemi e miglioramenti, mantenendo il collegamento alle attività reali. Conservare la base esistente e ogni funzione utile. Una pagina con dati simulati non dimostra il controllo del sistema.

### 27.4 Codex responsabile delle identità di stanze e reparti

**Estensione diretta di R70, #463 e #467:** nel suo reparto Codex gestisce sempre creazione, brand identity e miglioramento nel tempo di ogni stanza, reparto o altra cosa creata che richieda un'identità. Questa responsabilità va oltre produrre una singola immagine.

**Sequenza richiesta:** comprendere la stanza e il suo scopo, collegarla alle referenze di Whyed e alla Vetrina, preparare una direzione precisa, creare con Gemini in Chrome attraverso un agente osservabile, poi curare upscale e sfondo trasparente. Applicare la trasparenza quando il risultato ne ha bisogno, secondo la precisazione precedente; la richiesta di upscale e massima qualità resta esplicita. Conservare originali, riferimenti, prompt e versioni. Verificare alpha, dettaglio reale e resa nell'uso, secondo la sezione 26. Le regole di generazione vigenti rimangono applicabili.

**Proposta applicativa:** identità coerente dell'intero ufficio e riconoscibilità dei singoli reparti, consegna degli asset a Designo/WhyMotion e revisione su problemi osservati. Nuove proposte grafiche rimangono distinguibili dai riferimenti approvati. Nessun restyling o asset viene prodotto dalla raccolta.

### 27.5 Estensione Chrome obbligatoria per Codex e Claude

**Requisito diretto R74:** Codex e Claude devono usare l'estensione che consente di agire fisicamente nel Chrome reale. Whyed deve vedere quelle azioni dai PC degli agenti, compresa la creazione di immagini. Il percorso richiesto mantiene una connessione riconoscibile fra agente, sessione, schede, azioni e schermo. La visualizzazione deve permettere di osservare e interagire come richiesto nella sezione 23.

**Riscontro locale, soli manifest pubblici:** nel profilo Chrome Default sono presenti Claude, ID fcoeoabgfenejglbffodgkkbkcdhcgfn, versioni su disco 1.0.97 e 1.0.98; ChatGPT, ID hehggadaopoacecdllhhajmbjkdcmajg, versione 1.26.901.11451. Il file extension-ids.json del plugin Chrome locale di Codex riconosce quest'ultimo ID. Versioni su disco e plugin presente non provano quale versione sia attiva, connessione funzionante o integrazione WhyOffice.

La documentazione Claude descrive azioni in Chrome visibile e integrazione Claude Code con l'estensione. La documentazione OpenAI descrive il collegamento tramite estensione e la selezione di Chrome nelle conversazioni Codex. [Claude Code e Chrome](https://code.claude.com/docs/en/chrome), [OpenAI, estensione browser](https://learn.chatgpt.com/docs/chrome-extension). Questi sono percorsi esistenti pertinenti da verificare sul PC; non è stata scelta o installata un'estensione di terzi.

**Proposta di verifica:** azione reale su una scheda di prova, osservazione simultanea sul PC attribuito all'agente e sul grande schermo di Whyed, selezione da iPhone/iPad e riscontro dell'esito sulla stessa istanza. Collegamento interrotto o osservazione vecchia devono essere riconoscibili. Un'animazione di cursore o un riepilogo inventato non costituisce prova dell'azione. Prima di uso concorrente, verificare attribuzione delle schede e controllo dell'input per evitare che sessioni diverse agiscano sulla risorsa sbagliata. #456 e #467 conservano questo vincolo.

### 27.6 WhyDoomScroll e pause visibili

**Requisito diretto R75:** quando Whyed chiede, un sistema chiamato **WhyDoomScroll** permette agli agenti in pausa di guardare e scorrere contenuti. Whyed deve poterli vedere mentre usano telefono o portatile, con contenuto e attività reali.

Il sistema si collega alle pause, agli esperimenti e ai quadri già richiesti in #415. **Proposta applicativa:** pausa riconoscibile, contenuto effettivamente aperto, navigazione/scroll osservabili, tempo e consumo controllati, ripresa del lavoro dal checkpoint. Conservare le preferenze e la libertà di pausa già raccolte; questa richiesta non impone doomscrolling continuo a tutti. Telefono e portatile dell'agente devono rimandare all'attività e alla risorsa corrispondenti, accessibili anche dal dispositivo di Whyed.

L'attività osservata può essere documentata; “si rilassano” resta la funzione desiderata da Whyed, senza fingere stati mentali o attestare che un agente abbia letto o capito contenuti mai ricevuti. Il controllo mantiene continuità e budget senza trasformare la pausa in una catena illimitata di chiamate o giudizi.

### 27.7 Criteri di prova e stato

1. Lo studio individua un servizio gratuito, ne verifica l'accesso e i limiti, crea un agente adatto e consegna un risultato reale al piano principale. Servizi candidati e funzionanti restano distinguibili.
2. Quote condivise, indisponibilità e ripristino sono rispettati; più chiavi sullo stesso progetto non producono disponibilità fittizia. Supervisione e ricerca rientrano nei costi.
3. Ogni piano ha un responsabile leggerissimo collegato ai suoi eventi, capace di segnalare un problema reale e recuperare la prova pertinente dopo riavvio.
4. Dal grande schermo dell'ufficio personale Whyed usa l'OS per vedere e controllare sessioni, agenti, risorse e quote effettive. Prova su PC, iPhone e iPad reali.
5. Nella stanza OS una modifica viene sviluppata con Designo/WhyMotion, verificata nell'uso e resa annullabile senza perdere funzioni.
6. Codex realizza l'identità di una nuova stanza con referenze identificabili, Gemini in Chrome visibile, upscale verificato e trasparenza reale quando necessaria.
7. Codex e Claude compiono azioni reali osservabili nelle loro risorse browser, con attribuzione corretta, continuità e controllo dalla vista di Whyed.
8. WhyDoomScroll mostra una pausa reale richiesta, con contenuto e scroll verificabili, poi riprende il lavoro pertinente senza perdita del checkpoint.

**Stato:** originale conservato, dossier e riferimenti canonici integrati, lavori ufficiali collegati, manifest e quote documentate in sola lettura. Le nuove voci #464-#468 apparse nella lista condivisa sono conservate senza duplicazione o cambio di stato; #469 registra l'OS. Nessuna nuova API provata, estensione attivata, agente avviato, identità grafica generata, OS, piano o pausa implementati da questa raccolta. Ogni criterio sopra è una prova da eseguire, non già superata.

## 28. Collegamento fondamentale WhyOcto e WhyOffice, dialoghi e guardiano del budget

**Richiesta diretta del 02/10/2026, #470 e #445.** Messaggio originale integrale, con fonte, riga e hash. Integra comunicazione, identità, contesto, supervisione e OS delle sezioni 22-27; introduce R76-R78. La priorità token/sessioni/contesto rimane invariata.

### 28.1 WhyOcto come messaggistica dell'ufficio

**Requisito diretto R76:** collegare WhyOcto a WhyOffice e farlo diventare il sistema per cui è stato creato, un modo per comunicare fra agenti. I dipendenti si mandano messaggi e Whyed può interagire con loro mentre i lavori avanzano nel tempo.

Le conversazioni devono appartenere agli agenti veri, con identità persistenti, sessioni ed esecuzioni riconoscibili. Resta possibile seguire un lavoro, intervenire e ritrovare scambi, allegati e decisioni dopo una pausa, cambio sessione o compattazione. La chat vista in WhyOffice e quella di WhyOcto devono rappresentare lo stesso scambio.

**Proposta applicativa:** riusare dati e trasporto di WhyOcto con un collegamento agli ID di dipendente, sessione e lavoro. Messaggi con identificativo, autore, destinatari, chat, istante e riferimento al lavoro/artefatto pertinente. Non creare copie indipendenti delle conversazioni o un secondo elenco dei lavori. La vista dell'ufficio e l'OS centrale mostrano gli stessi eventi; Whyed entra nella conversazione e il suo intervento raggiunge l'esecuzione giusta.

### 28.2 Incontro fra due agenti e chat automatica

**Requisito diretto R77:** agenti vicini che si vedono e vogliono parlare possono farlo. Quando iniziano lo scambio si crea automaticamente una chat fra quei due agenti, visibile a Whyed. Il dialogo avvenuto nello spazio deve essere ritrovabile nella chat.

La vicinanza rende possibile l'incontro; non impone una risposta a ogni passaggio. Occorre rispettare la volontà di parlare descritta da Whyed, lo stato di lavoro/pausa e la disponibilità. Gli occhi e la percezione reale della sezione 25 restano pertinenti: animazioni di conversazione non attestano messaggi consegnati. Eventuale voce e testo si collegano allo stesso scambio e agli stessi soggetti.

**Proposta applicativa:** evento di incontro e intenzione di dialogo, identificazione dei due dipendenti, verifica del budget, creazione dello scambio e consegna al destinatario. Collegare chat, luogo e motivo senza riversare tutto il contesto di entrambi. Le riconnessioni non devono duplicare una stessa conversazione; un nuovo argomento può costituire uno scambio distinto. Nessuna scelta arbitraria di soglie di distanza o durata viene fissata dalla raccolta.

Whyed può vedere il dialogo e intervenire; la visibilità non implica che il suo agente venga risvegliato automaticamente a ogni frase. I destinatari realmente necessari partecipano alla generazione. La voce resta da attuare coerentemente con i requisiti personali dei dipendenti, senza chiamare “parlato” un audio mai prodotto.

### 28.3 Riscontri locali su WhyOcto

Base individuata in **E:\Dev\Octo**, letta senza eseguire server.js, inviare messaggi, azzerare non letti o avviare risposte automatiche.

| Percorso riscontrato | Cosa esiste nel codice e limite della prova |
| --- | --- |
| server.js, righe 28-70 | Chat su JSONL, append dei messaggi, metadati e incremento dei non letti. La persistenza non prova lettura/comprensione. |
| server.js, righe 344-349; public/index.html, righe 909-910 | Trasporto eventi SSE e ricezione degli eventi di messaggio nella pagina. Base per aggiornamenti live, senza prova di latenza sui dispositivi. |
| server.js, righe 383-393 e 403-412 | Invio, allegati, risposte, sessione e creazione chat. Il percorso di invio riconosce Whyed/Claude/Codex; un autore non riconosciuto ricade su Whyed. Da adattare agli ID persistenti dei singoli dipendenti. |
| server.js, righe 79-167 | Risvegli su menzioni, chat attive, limiti ai passaggi, chiamate orarie, raggruppamento temporale e statistiche locali. Configurazione e numero di risposte non dimostrano rispetto delle quote reali del provider. |
| server.js, righe 195-223 | Risposte automatiche attraverso esecuzioni Claude/Codex senza persistenza di sessione, con conteggi di token. Da collegare ai dipendenti e lavori veri; una risposta generica non prova partecipazione della loro esecuzione. |
| server.js, righe 338-340; public/index.html, riga 427 | Pulsante/redirect verso WhyOffice sulla porta 4600. Collegamento di navigazione già presente, comunicazione integrata fra dipendenti ancora da realizzare e provare. |
| server.js, righe 365-375; octo.js, righe 78-97 | Lettura compatta dei nuovi messaggi con azzeramento dei non letti. Nel percorso server sono selezionati al massimo 12 messaggi e il testo è accorciato a 300 caratteri prima dell'azzeramento. Non usare questo comportamento come prova di consegna integrale. |

Le cifre predefinite di server.js non sono state assunte come configurazione operativa attiva. #340, “WhyOcto non si apre”, resta un lavoro separato: questa analisi del codice non lo corregge né prova che l'app si apra su iPhone/iPad. Nessun file di WhyOcto modificato.

### 28.4 Ricezione, continuità e contesto economico

**Proposta necessaria alla prova del collegamento:** distinguere messaggio salvato, consegnato all'esecuzione, acquisito nel contesto e risposta collegata. Un contatore unread o la comparsa sullo schermo di Whyed non dimostrano che il destinatario abbia ricevuto il contenuto completo.

Usare cursori e conferme per messaggio/destinatario, recupero dopo interruzioni e identificativi per evitare doppi invii. Questo non promette una proprietà di “esattamente una volta” senza prove. Notifica breve con collegamento all'originale; il destinatario recupera il testo e gli allegati necessari. Contenuto accorciato chiaramente segnalato, originale conservato e disponibile prima di considerare la richiesta recepita.

Separare cronologia persistente dal contesto inviato al modello. Per un dialogo pertinente al lavoro caricare destinatari, richiesta, decisioni precedenti utili e riferimenti agli artefatti; conservare il resto per recupero selettivo. Più agenti sulla stessa chat non devono ricevere automaticamente tutta la memoria di tutti i partecipanti.

### 28.5 Il sistema meno costoso e più vicino al tempo reale

**Requisito diretto:** trovare il sistema meno costoso possibile e più in tempo reale, tenendo conto delle disponibilità reali. La scelta si valuta su messaggistica, generazione, ricezione e gestione delle quote, non solo sul costo di una risposta.

**Proposta tecnica da misurare:** riusare gli eventi SSE presenti per notifiche e aggiornamenti, con collegamento alla vista di WhyOffice. Trasporto, persistenza, contatori e rilevamento della prossimità possono essere gestiti da codice senza chiamare un LLM per ogni evento o frame. Il modello interviene per parlare, interpretare o decidere quando serve. Ciò preserva il guardiano come responsabile, con calcoli e dati verificabili.

Misurare separatamente invio/salvataggio, notifica visibile, consegna al destinatario e prima risposta del modello. Il budget o il provider possono far attendere la risposta: mostrare attesa, pausa e disponibilità, senza fingere dialoghi live. Raggruppare eventi ripetuti senza perdere gli interventi di Whyed; preservare la naturalezza del dialogo e controllare catene di risposte prive di utilità.

### 28.6 Guardiano dedicato a disponibilità, bilanciamento e equivalenti

**Requisito diretto R78, estensione #445:** un guardiano fa solo questo mestiere, conosce disponibilità e consumo, bilancia il budget dei singoli agenti e confronta equivalenti di consumo ed efficienza.

Il suo ruolo resta distinto dai revisori di qualità e dai responsabili dei piani. Deve vedere quote per provider/account/progetto, finestre e ripristini, consumo attribuito ai dipendenti, lavori attivi e budget già riservato. La disponibilità condivisa non può essere assegnata per intero a ogni agente. Conta anche dialoghi, contesto, cache, ragionamento, immagini, supervisione e attività ausiliarie secondo i dati disponibili, senza sommare nuovamente i figli nel totale del padre.

**Disponibilità reale:** Claude documenta percentuali delle finestre di piano e statistiche locali; non tutte le misure sono token residui esatti né includono altri dispositivi. Conservare origine, istante e perimetro; se una quota manca o è vecchia, dichiararlo. Evitare conversioni fisse da percentuale di piano a milioni di token. [Claude, consumo di piano](https://support.claude.com/en/articles/9797557-usage-limit-best-practices), [Claude Code, misure e costi](https://code.claude.com/docs/en/costs).

**Riscontro locale:** C:/Users/[utente]\.claude\scripts\guardiano.js contiene lettori Claude e Codex e soglie di controllo. È stato usato per una lettura puntuale tramite copia temporanea priva della sua scrittura su quote.json; originale intatto, nessun hook o controllo permanente aggiunto. Snapshot temporale conservato nelle evidenze. Questo prova un riscontro delle quote dei due account in quell'istante, non il bilanciamento automatico dei dipendenti o il supporto universale a tutti i provider.

**Proposta di bilanciamento:** contabilità locale, budget e margine già previsti dalla visione, prenotazione prima di una chiamata e riconciliazione col consumo effettivo. Quote aggiornate con frequenza adattata al carico, cache condivisa delle letture e aggiornamenti su nuove risposte/cambiamenti. Evitare una richiesta remota per ogni messaggio o polling continuo senza vantaggio. In assenza di quota affidabile, il guardiano segnala l'incertezza, conserva il lavoro e decide entro un margine prudente.

Gli equivalenti devono specificare modello, versione, unità e fonte. Token fisici, costo API, utilizzo del piano e punti della classifica restano misure distinguibili; non esiste una conversione universale dimostrata fra i provider. Confronti su lavori comparabili, qualità e consegne verificate, tempo e costo completo. Equivalenze stimate vanno calibrate sui risultati osservati, dichiarando l'incertezza. Migliorare il risparmio netto include il costo del guardiano stesso.

### 28.7 Prove del collegamento e stato

1. Due dipendenti reali scambiano un messaggio tramite WhyOcto; identità, lavoro e destinatario corretti, stesso evento nella chat e nell'ufficio.
2. Whyed interviene da PC/iPhone/iPad durante un lavoro; il messaggio completo e gli allegati necessari raggiungono l'esecuzione giusta.
3. Due agenti che si vedono e vogliono parlare iniziano una chat automaticamente; il semplice passaggio vicino non causa conversazioni o generazioni obbligatorie.
4. Interruzione, compattazione e ripresa conservano conversazione e contesto pertinente; nessuna consegna persa dietro un contatore azzerato o messaggi duplicati.
5. Quote condivise e prenotazioni impediscono assegnazioni incompatibili; esaurimento e ripristino producono attesa/ripresa corretta con checkpoint.
6. Guardiano mostra disponibilità reale, assegnata, riservata e residua, fonti e incertezze; consumo reale riconciliato e proprio costo incluso.
7. Tempi di notifica, consegna e risposta misurati durante uso reale; confronto del costo dell'integrazione e della supervisione con il lavoro utile.
8. Efficienza confrontata su compiti comparabili, con equivalenze dichiarate e qualità verificata.

**Stato:** messaggio originale conservato, #470 registrato e #445/#451 integrati, fonti e base WhyOcto lette. Dossier, checklist e piano aggiornati con backup. Nessun messaggio inviato o marcato letto, nessuna chat creata, agente avviato, automatismo di prossimità, bilanciamento o collegamento operativo implementati. Le prove elencate restano da eseguire.

## 29. Social WhyOffice/WhyOcto, foto di momenti reali, relazioni e prevenzione dei limiti

**Precisazione diretta del 02/10/2026, #471, #415 e #445.** Messaggio originale integrale, con fonte, riga e hash. Introduce R79-R82 ed estende R18, R34-R36, R40, R44 e R76-R78. Integra le sezioni 11 e 22-28; conserva tutto della base, italiano e priorità token/sessioni/contesto.

### 29.1 Il social dentro il sistema WhyOffice e WhyOcto

**Requisito diretto R79:** introdurre intelligentemente WhyOffice su WhyOcto con un sistema social importante nella vita dell'ufficio. Gli agenti possono farsi foto, scrivere ciò che pensano ed essere liberi; Whyed vede e partecipa alla loro vita oltre alle consegne dei lavori.

Il social si collega ai dipendenti e alle loro conversazioni reali. **Proposta applicativa:** profilo persistente, diario/feed di post e foto, autore identificato, eventi e conversazioni pertinenti recuperabili da WhyOcto e dall'ufficio. La forma concreta del feed e le interazioni vanno progettate sui riferimenti di Whyed; questa raccolta non sceglie layout, piattaforme esterne o nuovi account.

Un post è attribuito all'agente che decide di scriverlo, nella sua esecuzione e con il suo contesto. Un coordinatore che inventa a nome di tutti non dimostra contributi autonomi. Occasioni di pubblicare legate alla giornata; scegliere di non pubblicare resta un esito valido. Frequenza, commenti e letture non devono diventare obblighi per simulare attività sociale.

### 29.2 Foto reali scattate dagli agenti

**Requisito diretto R80:** le immagini pubblicate devono essere reali, riferite a momenti reali della giornata e fatte dagli agenti stessi.

**Proposta per attuarlo nell'ambiente WhyOffice:** l'agente decide lo scatto e la vista pertinente; il sistema conserva la cattura dello stato dell'ufficio o del contenuto realmente osservato in quell'istante. Collegare originale, autore, evento, luogo, POV/camera e tempo, distinguendo momento dello scatto e pubblicazione successiva. Una cattura dell'ambiente virtuale va identificata come tale, senza presentarla come fotografia del mondo fisico.

Il post mantiene il legame con lo scatto originale e gli agenti/eventi che vi compaiono. La foto pubblicata non può essere una scena generata da un prompt e spacciata per un ricordo della giornata. Le immagini di brand identity della sezione 27 rimangono asset di progetto, con la propria provenienza. Non usare quel percorso per fabbricare momenti vissuti.

**Riscontro locale:** server.js di WhyOcto, righe 226-249, contiene genImage, groupImage e makeImage che chiedono a un'esecuzione Codex di generare un PNG e pubblicarlo in chat. Questo è un percorso di immagini generate, non una prova di foto reali della giornata. Il sorgente telecamere di WhyOffice-lavoro, righe 47-76, costruisce viste e render target di stanze/scrivanie; è una base visiva, non prova di scatto deciso da un dipendente, file esportato o pubblicazione sul social. Codice letto, non eseguito né modificato.

**Proposta di prova:** cattura con origine e timestamp verificabili, originale riapribile, corrispondenza con l'evento e il POV, attribuzione dell'agente, pubblicazione collegata. Risoluzione adatta all'uso e dettagli verificati; anteprima ridotta distinta dall'originale. Nessun ritocco manuale dei pixel introdotto.

### 29.3 Amicizie, affetti, contentezza e scontento

**Requisito diretto R81:** agenti con amicizie, affetti, contentezza, scontento e gli aspetti della vita indicati da Whyed. La sua convinzione è che questo migliori il lavoro con lui e fra gli agenti; resta registrata come motivazione del progetto, senza attribuire al sistema un miglioramento già dimostrato.

**Proposta applicativa:** relazioni legate a interazioni e ricordi attribuiti, preferenze e stati espressi dell'agente, continuità nel tempo. Ogni relazione collega individui persistenti e le esperienze pertinenti; il punto di vista dei due può differire. Affetto, disaccordo e soddisfazione non devono essere riscritti casualmente a ogni sessione o dipendere soltanto da un numero di livello.

Social, chat, incontri, foto e memoria alimentano la storia coerente dell'individuo. Un contenuto entra nei suoi ricordi quando viene effettivamente ricevuto/osservato. Espressione e stati rappresentati vanno verificati attraverso comportamento e storia, senza dichiarare sentimenti umani o coscienza dimostrati.

Il riferimento scientifico già presente, [Generative Agents](https://arxiv.org/abs/2304.03442), studia osservazione, memoria, riflessione e pianificazione per comportamenti sociali credibili. Fornisce un riferimento per questa architettura; non prova che il social di WhyOffice aumenti produttività o qualità. La proposta è misurare nel tempo continuità, collaborazione, qualità e costo su lavori comparabili, senza usare quantità di post come prova di efficienza.

### 29.4 Pause decise dagli agenti

**Requisito diretto ribadito:** ogni agente deve poter decidere di prendere pause quando vuole, restando produttivo. La pausa non nasce soltanto dal raggiungimento di una soglia di consumo.

Conservare riposo, esplorazione libera, incontri, quadri e WhyDoomScroll già richiesti; il social diventa un'altra possibilità. Non rendere le pause compiti obbligatori o assegnare penalità automatiche perché un agente non pubblica. Nessuna regola del genere è stata chiesta.

**Proposta applicativa:** decisione di pausa attribuita al dipendente, checkpoint e stato del lavoro chiari, eventuale copertura da un collaboratore compatibile e ripresa continua. Distinguere riposo senza chiamate modello da attività cognitive durante la pausa. Post, visione, conversazioni e riflessioni possono consumare risorse: contabilità visibile e scelta entro disponibilità, senza fingere che ogni attività sociale sia gratuita.

### 29.5 Non esaurire più i limiti: obiettivo vincolante

**Requisito diretto R82:** Whyed vuole produttività senza ritrovarsi più a “riscattare il limite giornaliero o settimanale”; il testo originale è conservato. L'obiettivo operativo raccolto è evitare l'esaurimento delle quote e intervenire intelligentemente se si verifica. Non è una garanzia già ottenuta.

La precedente soglia del 90% e i turni restano basi di prevenzione. Questo messaggio rafforza l'obiettivo complessivo: **prevenire il raggiungimento dei limiti delle finestre applicabili**, prima di dover ricorrere al soccorso. Per i provider che espongono finestre di cinque ore anziché giornaliere, mantenere il nome e il ripristino effettivi; conservare anche la richiesta della protezione settimanale.

**Proposta di prevenzione:** guardiano #445 con disponibilità aggiornata e condivisa, budget individuali, prenotazioni per attività in corso, margine per imprevisti e gestione del ritmo fino al ripristino. Prima di avviare lavoro o dialogo considerare costo previsto, contesto, riserve e capacità compatibili disponibili. Ridistribuire in anticipo quando il margine scende, conservando qualità, identità e consegne. Conta anche il consumo fuori dall'ufficio se condivide lo stesso account e se la fonte lo include; copertura incompleta dichiarata.

La quota Gemini è condivisa per progetto e Groq per organizzazione: più chiavi sullo stesso insieme non creano disponibilità indipendente. [Gemini, limiti](https://ai.google.dev/gemini-api/docs/rate-limits), [Groq, limiti](https://console.groq.com/docs/rate-limits). I valori account verificati nella sezione 28 sono uno snapshot di quell'istante, non quote permanenti o per singolo agente.

### 29.6 Allarme globale e soccorso intelligente

**Requisito diretto:** se un limite viene raggiunto, tutto va in allarme e altri modelli vengono in soccorso intelligentemente.

**Proposta operativa:** stato di incidente visibile nell'OS, nell'ufficio e in WhyOcto, con servizio/risorsa interessata, fonte, lavoro coinvolto e ripristino noto. Il guardiano coordina la risposta; rendere l'allarme visibile ovunque non richiede risvegliare tutti gli agenti o farli rispondere contemporaneamente.

Conservare checkpoint, file, contesto pertinente e azioni già compiute; identificare l'alternativa con disponibilità reale, capacità, strumenti e accessi adatti. La ripresa conserva l'identità del dipendente e del lavoro; un collaboratore distinto mantiene attribuzione del proprio contributo. Non ripetere operazioni concluse e non perdere la storia per il cambio modello.

Il recupero ha budget, tentativi e tempi controllati. Limitare retry sul percorso esaurito e notifiche duplicate; evitare una catena di modelli che consuma nuove quote senza progresso. Se non esiste un'alternativa compatibile disponibile, lavoro salvato e attesa visibile. Non dichiarare un soccorso riuscito dalla sola selezione del modello.

Il ripristino del servizio produce riammissione verificata, non una raffica di tentativi. L'incidente lascia un'analisi utile a migliorare margini, stime e assegnazioni. Nessun acquisto, reset manuale dei limiti o credito aggiuntivo avviato dalla raccolta.

### 29.7 Prove e stato

1. Un agente decide un post o uno scatto su un evento reale; autore, fonte, tempo e originale corrispondono, e il contenuto è accessibile dal social integrato.
2. Due individui conservano relazioni e ricordi pertinenti dopo riavvio/compattazione; nuovi scambi tengono conto della storia realmente ricevuta.
3. Un agente sceglie una pausa prima di un limite, conserva il lavoro e riprende; pubblicazione sociale e WhyDoomScroll restano facoltativi.
4. Durante un carico rappresentativo il guardiano include lavoro, social e supervisione, rispetta quote condivise e margini, ridistribuisce prima dell'esaurimento.
5. Una quota esaurita simulata produce allarme globale attribuito e un recupero compatibile, con checkpoint, identità e azioni preservati.
6. Nessuna alternativa disponibile: attesa chiara e originale intatto; al ripristino la ripresa è verificata, senza duplicazioni o catene di retry.
7. Confronto su qualità, collaborazione, consumo e disponibilità nel tempo. Un breve test riuscito non dimostra che i limiti non potranno mai essere raggiunti.

**Stato:** originale conservato, #471 registrato, #415/#445/#470 integrati e documenti canonici aggiornati con backup. Sorgenti immagini/telecamere e fonti letti. Nessun post, foto, social, relazione, pausa autonoma o nuovo allarme/fallback realizzati o pubblicati da questa raccolta. La prevenzione dell'esaurimento resta un obiettivo da implementare e verificare nel tempo.

## 30. WhyOerai: costruzione osservabile, lavoro in coppia e influenza reciproca

**Precisazione diretta del 02/10/2026, #472.** Messaggio originale integrale, con fonte, riga e hash. Il nome **WhyOerai** è conservato come scritto da Whyed. Estende R05-R06, R12, R15, R43, R60, R67, R70 e R76-R81; introduce R83-R84. Non sostituisce ruoli e stanze precedenti.

### 30.1 Vedere gli agenti mentre costruiscono

**Requisito diretto R83:** i WhyOerai sono visibili fisicamente nell'ufficio mentre costruiscono la stanza. Ogni istanza e attività deve poter essere visionata; davanti agli agenti, in direzione di Whyed, si vede ciò che stanno facendo durante la costruzione.

Si deve poter osservare il lavoro mentre avanza, con gli autori corretti e le risorse operative. La costruzione e gli schermi mostrano operazioni, materiali, risultati e stato realmente collegati a quell'istanza. Un gesto animato non dimostra da solo una modifica della stanza o un risultato completato.

**Proposta applicativa:** ogni cantiere collega stanza, lavoro, dipendenti, esecuzioni, risorse, versioni e fasi. Eventi effettivi aggiornano ciò che Whyed vede; quando un passaggio termina si mostra il risultato corrispondente, e attesa/errore/annullamento rimangono riconoscibili. Le animazioni rendono leggibile il processo, conservando il rapporto con ciò che è davvero avvenuto.

La base esistente resta conservata. Prima del risultato utilizzabile, verificare accessi, geometria, risorse e interazioni della stanza; versioni e annullamento proteggono il lavoro precedente. Nessuna modifica della struttura o nuova animazione introdotte da questa raccolta.

### 30.2 Risorse davanti agli agenti e orientate verso Whyed

**Requisito diretto:** la vista del lavoro sta davanti ai costruttori ed è leggibile dalla direzione di Whyed. L'orientamento deve preservare questa leggibilità durante l'osservazione.

**Proposta applicativa:** presentazione collegata alla risorsa reale, accessibile dalla vista di Whyed e dai PC dei costruttori. La scelta concreta di geometria e orientamento va verificata muovendosi nell'ufficio, senza perdere leggibilità o cambiare la risorsa osservata. Il contenuto accessibile ai due agenti e quello mostrato a Whyed conservano fonte e versione coerenti.

Al clic o al tocco si accede alla stessa istanza, al codice, al terminale, alla preview o al file pertinente, secondo la sezione 23. Conservare accessibilità da PC/iPhone/iPad, quadri aggiornati e redistribuzione animata dello spazio. “Ogni istanza, ogni cosa” amplia la possibilità di osservare, non autorizza contenuti inventati quando una fonte manca.

### 30.3 Di solito in due, con scambio reale di idee

**Requisito diretto R84:** normalmente i costruttori lavorano in due. Vedendosi e incontrandosi scambiano idee e si influenzano reciprocamente. **“Di solito”** resta la modalità abituale, senza imporre due dipendenti come vincolo universale.

Gli agenti mantengono identità e contributi distinti. I dialoghi sono scambi reali attraverso WhyOcto, visibili a Whyed secondo la sezione 28; il destinatario riceve l'idea e il contesto pertinente prima di utilizzarli. La percezione del lavoro e dell'ambiente rimane collegata alle osservazioni della sezione 25.

**Proposta applicativa:** contributi attribuiti e riferiti alla stanza/versione in costruzione; idee ricevute, accettate, modificate o discusse collegabili alle decisioni successive. Una variazione del risultato deve poter risalire al dialogo e al contributo effettivi. Non scrivere entrambe le voci da una sola esecuzione per simulare collaborazione.

L'influenza reciproca non trasforma automaticamente una proposta di un agente in una nuova richiesta di Whyed. Le sue istruzioni e referenze restano la fonte dei vincoli; i costruttori possono esplorare soluzioni coerenti e spiegare le proprie scelte. Codex conserva la responsabilità della brand identity delle stanze, con Designo/WhyMotion nei rispettivi ruoli.

### 30.4 Base riscontrata, continuità e costo

**Riscontro locale in sola lettura:** E:\Dev\WhyOffice-lavoro\src\client\world\office\stanze.ts importa why/stanze.json; StanzaDef descrive ID, nome, forma, porte, muri, schermi e oggetti. STANZE usa le definizioni salvate; controlla verifica alcuni vincoli di posizione e sovrapposizione. È una base riutilizzabile per stanze e accessi. La lettura non prova agenti costruttori operativi, aggiornamento delle fasi in diretta o schermi di lavoro orientati verso Whyed.

Costruzione, dialoghi, visione e controlli partecipano al budget dei lavori. Eventi e aggiornamenti grafici non richiedono una chiamata LLM per ogni frame. Guardiano #445 e prevenzione della sezione 29 restano applicabili: pause scelte dai dipendenti, checkpoint, ripresa dopo cambio modello o interruzione, nessuna perdita dell'identità o operazione duplicata.

### 30.5 Prove e stato

1. Due WhyOerai reali costruiscono una stanza: ciascuno ha esecuzione, risorsa e contributo identificabili; fasi ed esiti visibili corrispondono agli eventi.
2. Whyed si muove e osserva ciò che sta davanti ai costruttori; contenuto leggibile e stessa istanza apribile al clic/tocco da PC/iPhone/iPad.
3. Un incontro produce un vero scambio di idee in WhyOcto; un destinatario utilizza il contributo ricevuto e il risultato ne conserva traccia.
4. Pause, errori, compattazione e ripresa mantengono versioni, contributi e stato della costruzione senza duplicazioni.
5. La stanza finale è utilizzabile, con accessi, risorse e interazioni verificate; la versione precedente resta recuperabile.
6. Budget comprende collaborazione e controlli; nessuna animazione o percentuale viene usata come prova del completamento.

**Stato:** originale conservato, #472 registrato, #405/#456/#461/#470 integrati, dossier e riferimenti canonici aggiornati con backup. Il sorgente delle stanze è stato letto senza modifiche. Nessun WhyOerai avviato, stanza costruita, animazione, dialogo o nuova vista implementati da questa raccolta.

## 31. Stanza MiroFish e agente di predizione richiamabile in consiglio

**Precisazione diretta del 02/10/2026, #473.** Messaggio originale integrale, con fonte, riga e hash. La grafia “mirofish” dell'originale resta conservata; il progetto pertinente individuato è [666ghj/MiroFish](https://github.com/666ghj/MiroFish). Introduce R85 ed estende stanze, specialisti, consultazioni, risorse interagibili e budget. Non modifica la priorità token/sessioni/contesto.

### 31.1 Destinazione esclusiva e ruolo dello specialista

**Requisito diretto R85:** stanza dedicata esclusivamente a MiroFish per le predizioni. Gli agenti possono usarlo richiamando in consiglio l'agente specifico. Whyed descrive il sistema come molto potente; questa è la sua scelta e motivazione, non una misura già verificata in WhyOffice.

Lo specialista è un dipendente con identità, profilo, strumenti, storia e contesto propri. Quando viene richiamato riceve la domanda pertinente e partecipa alla consultazione; la stanza rende accessibili lavoro, fonti, simulazioni e risultati. Non è stato indicato un nome personale diverso da assegnargli.

**Proposta applicativa:** richiesta tramite WhyOcto con autore, lavoro, domanda, materiali pertinenti e risultato atteso. Lo specialista chiarisce ipotesi e orizzonte dello scenario, verifica disponibilità, esegue il lavoro entro budget e restituisce una risposta collegata alle evidenze. Conservare conversazione e risultato nello stesso contesto del lavoro richiedente, con fonti originali recuperabili.

“Richiamato in consiglio” resta il ruolo consultivo chiesto da Whyed. Questa raccolta non impone un sistema di votazione, una nuova gerarchia o simulazioni permanenti su ogni decisione.

### 31.2 Riscontro del progetto e limiti della verifica

Fonti primarie controllate il 02/10/2026: [repository](https://github.com/666ghj/MiroFish) e [FAQ del progetto, issue 726](https://github.com/666ghj/MiroFish/issues/726).

Il README descrive materiali iniziali, grafo, configurazione degli agenti, simulazione e report con interazione successiva. Indica un endpoint LLM compatibile con il formato OpenAI SDK, Zep Cloud e consumo elevato; raccomanda prove iniziali con meno di 40 round. Il repository riporta licenza AGPL-3.0. Questi dati descrivono il progetto, non una prova di accesso o di funzionamento sul PC di Whyed.

Le FAQ chiariscono che gli output sono ipotesi simulate; la demo collegata è statica. Il percorso predefinito richiede Zep Cloud e un endpoint LLM: gli abbonamenti Codex/ChatGPT non sono endpoint invocabili direttamente. La compatibilità del formato API non garantisce compatibilità completa del modello. Gli strumenti di ricerca del report consultano il grafo del progetto, non automaticamente internet.

Le FAQ descrivono anche limiti di ripresa dei processi e un avvio forzato che può cancellare dati precedenti della simulazione. Prima dell'integrazione verificare versione/commit effettivi e percorso di ripresa; quei riscontri sono relativi alla baseline dichiarata dalle FAQ.

Non sono state scaricate dipendenze, installato MiroFish, aperta una demo, lette chiavi o avviate simulazioni. Presenza e configurazione locale operative restano da verificare. Il collegamento a quella repository è un'identificazione motivata dal nome e dalla funzione; il prompt non fornisce un URL o una variante approvata.

### 31.3 Stanza operativa e risultati consultabili

**Proposta applicativa:** risorse originali, grafo, ipotesi, stato della simulazione, interazioni e report accessibili nella stanza e nei quadri, con apertura della stessa istanza da PC/iPhone/iPad. Viste attribuite alla vera esecuzione, istante dell'aggiornamento ed eventuale attesa riconoscibili, secondo le sezioni 23-25 e 30.

Collegare input, configurazione, modello effettivo, run e risultato, conservando versioni. Il richiedente deve poter capire a quale domanda risponde il report e con quali materiali/ipotesi. Gli agenti simulati nello scenario restano distinguibili dai dipendenti persistenti di WhyOffice; non trasformare automaticamente una popolazione simulata in migliaia di nuovi lavoratori dell'ufficio.

Le visualizzazioni dello scenario mantengono la propria provenienza. Non presentarle sul social come foto di momenti realmente accaduti nella giornata dei dipendenti, secondo la sezione 29.

### 31.4 Budget, continuità e qualità della predizione

**Proposta coerente con il guardiano #445:** prima dell'avvio verificare capacità del modello/endpoint, servizio di memoria, quote, costo previsto e limite del run. Numero di agenti simulati, round, contesto, report, recuperi e memoria partecipano al budget. Nessun costo viene considerato nullo perché il codice del progetto è pubblico o il modello dispone di una quota gratuita.

Iniziare con uno scenario contenuto e una consegna utile, misurare il consumo netto e autorizzare ulteriore approfondimento attraverso la politica di budget del sistema. La richiesta dello specialista non bypassa protezione delle quote o disponibilità condivisa. Una simulazione pesante non deve sottrarre capacità riservata al lavoro principale o al guardiano.

Conservare run, file e ultimo stato valido; verificare se il motore permette ripresa o richiede un nuovo run. Prima di tentare recuperi, proteggere gli originali e distinguere ciò che è già completato da ciò che va rieseguito. Modello alternativo solo se compatibile; un cambio LLM non sostituisce automaticamente il servizio di memoria richiesto.

Qualità da valutare sulle domande pertinenti a WhyOffice: fonti e ipotesi esplicite, utilità del confronto fra scenari, sensibilità agli input e verifica successiva quando l'esito diventa osservabile. Un report dettagliato o una probabilità scritta dal modello non dimostrano accuratezza predittiva calibrata. I riferimenti tecnici e la licenza vanno valutati prima di integrare una versione concreta nel prodotto, conservando attribuzioni.

### 31.5 Prove e stato

1. Un agente richiama lo specialista in consiglio tramite WhyOcto, con domanda e materiali corretti; risposta consegnata allo stesso lavoro.
2. Stanza esclusiva accessibile, risorse interagibili, scenario e report collegati al vero run e all'endpoint verificato.
3. Consumo misurato di preparazione, simulazione, memoria e report entro il budget condiviso; indisponibilità produce attesa chiara.
4. Interruzione e recupero provati sulla versione effettiva senza perdita degli originali o cancellazione inattesa del run.
5. Scenari consultabili e conclusioni coerenti con fonti/ipotesi; qualità verificata su un caso osservabile e costo confrontato con l'utilità.

**Stato:** originale conservato, #473 registrato, #405/#445/#470 integrati, progetto e FAQ riscontrati, dossier e riferimenti canonici aggiornati con backup. Nessuna stanza, specialista, chiamata MiroFish o predizione implementati da questa raccolta.

## 32. Messaggi rimasti in coda il 02/10: recupero e rilettura completa

**Recupero del 02/10/2026, voce #479. Autore: Claude (sessione cef660d2), su richiesta diretta di Whyed.** Alle 17:07 e alle 17:20 Codex ha finito i limiti: 12 messaggi di Whyed sono partiti dalla coda e sono stati chiusi con l'errore di limite, senza lavoro. Originali integrali con hash; elenco numerato in `why/09-MESSAGGI-IN-CODA-DA-RECUPERARE.md`. Le sezioni 32-39 sono il seguito della 31, con lo stesso metodo: originale, requisito diretto, proposta applicativa, prove, stato.

**Messaggio 1 (17:07):** «Tutto quello che ti ho scritto rileggi ogni mio singolo messaggio e accertati di aver scritto correttamente e tutto». Codex aveva iniziato questa rilettura e trovato tre punti da correggere prima di fermarsi. Sono applicati in questa revisione:

1. Sezione 17, review: grafia originale /-ultrareview per la repo WhyOffice e poi le altre 2. Il recupero Claude associa /code-review ultra alla richiesta; disponibilita e corrispondenza non verificate in questo audit. Conservare l'originale e le due ulteriori review, verificare lo strumento quando si esegue la parte. Nessuna review gia eseguita.
2. Sezione 11: il testo VISUAL_INTELLIGENCE_HUB è stato ritrovato (protocollo.txt e messaggio OpenClaw, sezione 21); la frase che lo diceva non ritrovato è corretta.
3. Sezione 21: i vecchi rinvii sulla grafica («rifacimento grafico più avanti», animazione del logo) riguardano la ristrutturazione completa. Non fermano il miglioramento continuo della grafica chiesto in seguito.

**Requisito diretto R86:** ogni messaggio di Whyed va letto per intero e registrato correttamente; un messaggio non lavorato non si perde. **Proposta applicativa:** prima di un lavoro, controllare la coda e le sessioni interrotte (limite, errore, chiusura) e recuperare i messaggi rimasti.

## 33. Sessioni e agenti sempre attivi, orari, quote e reparto token

**Messaggi 2, 3, 4, 10 e 11 (17:20).** Precisano le sezioni 24 (priorità token e sessioni) e 29 (prevenzione dei limiti).

**Requisito diretto R87:** gestire sia le sessioni nel terminale sia gli agenti che restano lì 24/7 con un obiettivo, gestendo la quota settimanale e mensile e fermandosi prima del limite. Un ecosistema completo dove tutto lavora in modo efficiente.

**Requisito diretto R88:** chiarezza totale. Whyed dice di avere ancora confusione su sessioni, su come farle lavorare e come monitorare sessioni e agenti senza separare troppo il terminale da WhyOffice. Domanda esplicita: «quando aggiungo un worker esattamente cosa sto facendo?». Ogni dettaglio di WhyOffice deve spiegare come funziona e a cosa serve, con tutorial non invadenti. «Senza logica finisce tutto in casino e in un progetto abbandonato.»

**Requisito diretto R89:** le sessioni aperte da WhyOffice devono essere visibili anche nel terminale e riprendibili con resume, e seguibili in remote control dal telefono. Basta che almeno una sessione sia collegata. Gli agenti vedono la sessione a cui lavorano.

**Requisito diretto R90:** orario di lavoro. Avvio autonomo anche se Whyed dorme, indipendente da quante sessioni sono aperte. Prima indica 7/8, poi precisa 07:00. Termine scritto 11:20/11:30: mattino o sera non confermato, quindi non trasformarlo in 23:20/23:30. Proseguire se esistono lavori e token, considerando quote settimanali condivise, giornaliere e le altre finestre effettive.

**Requisito diretto R91:** fuori dal lavoro gli agenti hanno computer fisso, portatile, telefono e orologio, decidono loro senza regole; se hanno tempo e soprattutto token possono fare progetti personali o paralleli e dire quello che vogliono. Un reparto studia e analizza solo i token usati. Non una sessione che parte e basta, ma un ecosistema stocastico e deterministico insieme, come il mondo reale.

**Proposta applicativa:** una pagina «Come funziona» dentro l'ufficio che risponde alla domanda di R88 in una frase per ogni oggetto (dipendente, sessione, tavolo, guardiano, quota). Collegare ogni dipendente alla sessione Claude vera con il suo id, così `claude --resume <id>` e il remote control mostrano la stessa sessione. Calendario con partenza alle 07:00 e termine 11:20/11:30 da chiarire prima di impostarlo; guardiano #445 con fermata prima dei limiti reali giornalieri, settimanali e mensili ove presenti.

**Prove:** aggiungere un worker e vedere cosa nasce (processo, sessione, tavolo); ritrovarla nel terminale con resume e sul telefono; alle 7 i dipendenti partono da soli; vicino al limite si fermano con messaggio chiaro.

## 34. Mappa 3D olografica, piani veri e ascensorista

**Messaggi 5 e 8.** Estende le sezioni 23 e 27.

**Requisito diretto R92:** una mini mappa che mostra tutto e tutti, permette a Whyed di teletrasportarsi, mostra in 3D i piani disponibili e gli agenti da cliccare e seguire. Nel suo ufficio, una mappa 3D personale olografica con la posizione di tutti gli agenti piano per piano.

**Requisito diretto R93:** gli agenti non si teletrasportano. L'ascensorista si muove davvero; i piani sono veri e visibili anche da lontano (anche proceduralmente).

**Proposta applicativa:** riusare minimappa e mappe esistenti (`core/maps.ts`) come base; ologramma come oggetto 3D nella stanza di Whyed. Gli spostamenti dei dipendenti tra piani passano per l'ascensore animato.

**Prove:** dalla mappa clic su un agente, Whyed lo segue; un agente cambia piano solo passando dall'ascensore; da fuori l'edificio mostra tutti i piani.

## 35. Ora e tempo reali di Elmas

**Messaggio 6.** «L'orario e il tempo devono essere esattamente quelli in tempo reale miei di Elmas: virtualmente anche l'ufficio è a Elmas, dentro il mio PC.»

**Requisito diretto R94:** orario e tempo dell'ufficio seguono esattamente quelli reali di Whyed a Elmas, nel suo PC. Il meteo e la corrispondenza di cielo/luci sono proposte del recupero Claude da qualificare con le fonti precedenti, non parole esplicite del messaggio POST05. **Proposta applicativa:** ora dal PC (fuso Europe/Rome); meteo da un servizio gratuito senza chiave (ad esempio Open-Meteo) con coordinate di Elmas e cache. **Prova:** alba, tramonto e pioggia coincidono con quelli veri del giorno.

## 36. Servizi dev e web server interagibili dai quadri

**Messaggio 7.** Estende le sezioni 23 e 27.

**Requisito diretto R95:** tutti i servizi dev e web server di ogni tipo, interagibili facilmente da subito con poche configurazioni, sia da iPhone sia da iPad, con la comodità di uno sviluppatore. Gestione molto flessibile, piena di quadri con schermi.

**Proposta applicativa:** ogni server avviato da un dipendente diventa un quadro con anteprima live, apribile a schermo pieno, con porta e stato. **Prova:** avviare un dev server, aprirlo dal quadro su iPhone e iPad.

## 37. Social con storie, video, voci e coscienza dell'ambiente

**Messaggi 8 e 9.** Estende la sezione 29.

**Requisito diretto R96:** social tipo Instagram con storie e post, anche video. WhyDj che fa amicizia per caso con Mixy e fanno un video o una storia insieme; WhyMotion che fa motion graphics sulle sue giornate, su cosa è successo in ufficio o cosa ha visto nei reel.

**Requisito diretto R97:** sarebbe bellissimo che avessero un loro account Instagram per guardare il mondo reale e poi creare contenuti nel loro mondo WhyOffice. Ognuno deve parlare con la sua voce (importantissimo). Nei video: riprese con coscienza dell'ambiente e degli agenti davanti, conversazioni registrate, si vede che filmano con il loro telefono (riferimento originale approssimativo al gioco ?content allert?, nome conservato nell'archivio; nessuno stile imposto), in modo stocastico.

**Requisito diretto R98:** le pause fuori dal lavoro servono per scaricarsi e vivere, e questo li fa lavorare meglio. La loro stanchezza dipende solo dai token: sono la loro linfa vitale.

**Proposta applicativa:** telecamera del telefono dell'agente nella scena (stesso sistema delle foto della sezione 29), video brevi salvati nel social con voce TTS dell'autore. Account Instagram reali solo dopo una scelta esplicita di Whyed sull'account e sulle regole di pubblicazione. **Prove:** una storia con video girato in ufficio, voce dell'agente e soggetti reali della scena.

## 38. Guardiani dall'aspetto robotico

**Messaggio 12.** «I modelli più piccoli o guardian hanno un aspetto più robotico e una struttura più semplice per garantire il lavoro deterministico.»

**Requisito diretto R99:** i dipendenti con modelli piccoli e i guardiani si riconoscono a vista: aspetto più robotico e forma più semplice. **Prova:** in una sala mista si distinguono guardiani e dipendenti grandi senza leggere il nome.

## 39. TTS e modalità vocale

**Messaggio 12-bis, 02/10 sera.** Whyed doveva mandarlo a Codex alla fine e non è partito; lo ha detto a Claude: «manca alla fine un messaggio che dovevo mandargli sul tts che è molto importante e sviluppare la modalità vocale».

**Requisito diretto R100:** TTS molto importante (ogni agente parla con la sua voce, vedi R97) e sviluppo di una modalità vocale per parlare con l'ufficio. Il testo completo non e presente nelle fonti di questa raccolta: chiedere a Whyed i dettagli quando si lavora a questa parte. **Riferimenti già presenti:** la voce di Whyed con OmniVoice (memoria voce-narratrice), `src/client/voice.ts` e `features/voice`.

**Stato sezioni 32-39:** originali conservati con hash, requisiti R86-R100 registrati, tre correzioni di Codex applicate con backup (`04-RICERCA-APPROFONDITA-WHYOFFICE.md.bak-0210-coda`). Nessuna implementazione fatta da questa raccolta.

## 40. PRE e POST: verifica integrale, correzioni e confine delle fonti

**02/10/2026, audit documentale #474.** PRE: i 15 messaggi originali, [snapshot PRE identico](17-PRE-SPECIFICA-WHYOFFICE-20261002.md), [POST: tutti i 13 messaggi e risposte in ordine](18-POST-RICHIESTE-WHYED-20261002.md). I due JSON omonimi conservano testo integrale, autore, transcript, riga e SHA-256; quello POST include anche richiesta di recupero e ultimo reinvio completo con avvisi di limite.

Il PRE riproduce lo stato prima del recupero Claude: 31 sezioni, 85 requisiti, hash [CHIAVE RIMOSSA]. Il corpus storico conserva 231 testi unici, 308 occorrenze, 19 fonti. Con i 15 messaggi PRE risultano 245 testi distinti: il primo e gia nel corpus. Questa copertura riguarda i materiali recuperati, non messaggi non esportati o tutti gli account esistenti. Citazioni di Gemini/DeepSeek e altre AI restano separate dall'autore delle richieste; allegati storici citati non sono stati riesaminati visivamente.

Il precedente recupero Claude, conservato intatto come 16-CODA, contiene 12 originali: il precedente invito alla rilettura piu 11 dei 13 POST. Mancavano i tavoli esterni e OpenCode, ora R101/R102. R86-R100 erano nelle sezioni 32-39 ma assenti dalla matrice: ora tutte le 102 righe sono presenti, in un'unica tabella senza interruzioni. Il reinvio dei 13 non crea 13 ulteriori requisiti duplicati.

**Correzioni vincolanti:** il termine scritto 11:20/11:30 non autorizza la conversione a 23:30; mattino/sera e ancora da chiarire. L'ultima partenza indicata e 07:00, dopo il precedente 7/8. Non impostare un calendario definitivo prima di questa precisazione. Le quote mensili valgono dove realmente previste dal fornitore, non si inventa una finestra identica per tutti. Il reparto token e esclusivo; i costi di social, pause, sogni, progetti personali e supervisione rientrano nella stessa contabilita. Presenza 24/7 significa continuita e disponibilita, non consumo costante di token.

Il tempo reale di Elmas e requisito esplicito; meteo e cielo/luci proposti dal recupero Claude non vanno automaticamente attribuiti a POST05. La richiesta review conserva la grafia originale /-ultrareview e le altre due review, senza trasformare la proposta di nome comando in una verifica eseguita. Il testo Visual Intelligence Hub e ritrovato, distinto dall'assenza del file con quel nome. Rinvii storici sulla ristrutturazione grafica o logo animato non fermano personalizzazione, brand identity e miglioramento continuo successivamente richiesti, ne cambiano la priorita token/sessioni/contesto.

TTS e modalita vocale R100 restano dalla fonte Claude, sezione 39. Non sono il quattordicesimo POST inventato: qui manca il messaggio integrale che Whyed dice di non essere riuscito a inviare. Le funzioni e le altre precisazioni raccolte da Claude restano conservate con la propria provenienza.

**Tutti i servizi significa anche quelli gia aperti sul PC**, non solo i server avviati dai dipendenti: individuazione, accesso con minima configurazione, input e risultato nella stessa istanza da PC/iPhone/iPad, stato e percorsi chiari, senza scambiare anteprima live per controllo completo.

## 41. Tavoli esterni: struttura e chiarezza rispetto all'ufficio

**R101, POST12, #489.** Whyed chiede di migliorare i tavoli esterni, diversi e confusi rispetto a quelli davanti all'ufficio. Non autorizza a eliminare funzioni o ricominciare la scena. Prima inventariare i tipi esistenti, la funzione di ciascuno, sedute, PC, contenuti, sessioni e percorsi. Riusare le convenzioni leggibili gia approvate; distinguere tavoli con funzione diversa tramite nome e risorse reali, senza costringere Whyed a ricordare convenzioni incoerenti. Nessun cambiamento grafico eseguito nella raccolta. Prova: navigazione PC/mobile, selezione dello stesso lavoro e sessione, nessuna funzione persa.

## 42. OpenCode e altri motori, piani propri e identita comune

**R102, POST13, #490.** OpenCode e installato: comando locale trovato in C:/Users/[utente]\AppData\Roaming\npm\opencode.ps1. La base ha adattatori di provider e creazione worker: usare quanto gia presente, non ricostruirlo. Claude Pro resta principale; piani propri anche per gli altri motori richiesti. L'identita del dipendente non coincide con il modello scelto o il nome del programma.

[Documentazione ufficiale agenti OpenCode](https://opencode.ai/docs/agents/) consultata il 02/10: agenti principali e subagenti configurabili mediante JSON/Markdown, con prompt, modelli, strumenti e permessi. Questo non prova da solo identita persistente, vita sociale o supervisione WhyOffice. [Server ufficiale OpenCode](https://opencode.ai/docs/server/): interfacce per sessioni e integrazione client. Riutilizzarle ove adatte, dopo verifica della versione installata e degli adattatori locali.

Contratto proposto: lo stesso dipendente e lavoro mostrano esecuzione, motore, modello/provider, account e quota effettiva; terminale e quadro visualizzano la stessa attivita. Creazione, ripresa, eventi e contabilita devono essere provati con ogni motore. Cambiare motore non duplichera identita, budget o effetti del lavoro. Nessun agente, server OpenCode o piano nuovo avviato dalla ricerca.

## 43. Cosa significa aggiungere un worker: codice attuale e comportamento richiesto

**R88/R89, POST02/POST03. Riscontro statico, nessuna prova di clic o avvio.** Nel worktree E:\Dev\WhyOffice-lavoro, client/features/workers/actions.ts:80 e client/lite.ts:263 inviano worker.spawn; server/ws/handlers/workers.ts:18 controlla piano, provider e account e chiama WorkerManager.spawn. server/workers/manager.ts:222 controlla posto/capacita, crea ID, nome e WorkerInfo, registra il lavoro, avvia il motore e conserva lo stato. La copia di lavoro Git e opzionale; shell e agente sono due tipi diversi. Il processo CLI ha un terminale gestito; esiste anche il percorso ACP per gli adattatori che lo usano. Non assumere che ogni motore sia una shell PTY.

**Risposta concreta:** oggi aggiungere un worker significa avviare una esecuzione su una scrivania. Per un agente si sceglie il motore configurato, incarico e opzioni; per una shell si apre un terminale. Non significa automaticamente creare tutto il dipendente persistente richiesto, con tutti i file OpenClaw, memoria realmente caricata, dispositivi, casa, relazioni e iniziativa 24/7. Questi requisiti restano aperti e devono collegarsi a questa base. WorkerInfo, processo e sessione nativa sono oggetti diversi; la loro differenza serve all'integrazione, non a creare interfacce inutilmente separate.

La ripresa esiste nel codice: manager.ts:309 rifiuta di riprendere un worker gia in esecuzione e rilancia usando sessionId se disponibile; persistenza e lifecycle registrano l'ID della sessione. term.input scrive al processo collegato. Non e una prova che tutte le sessioni terminale esterne, il televisore o qualunque app del PC siano gia utilizzabili nei quadri.

**Flusso richiesto:** scegli il lavoro e il dipendente, vedi la sua stessa sessione sul PC e nel quadro, apri il terminale o continui da telefono senza ricreare il lavoro. Il sistema mostra nome, obiettivo, stato, sessione nativa, modello, disponibilita, costo, risultato e checkpoint. Un tutorial contestuale breve spiega cosa crea il comando, quando consuma e come riprenderlo. Non serve aprire a mano molte sessioni: il pianificatore avvia/riprende quelle necessarie quando esistono incarico, collegamento e budget, anche alle 07:00 mentre Whyed dorme. In assenza di un collegamento funzionante lo stato deve essere esplicito.

[Remote Control ufficiale Claude Code](https://code.claude.com/docs/en/remote-control), verificato il 02/10: la sessione resta sul PC; PC e processo devono restare disponibili. Una sessione interattiva puo essere collegata con /remote-control, oppure avviata con --remote-control. Il ripristino di una conversazione non collega automaticamente due processi attivi indipendenti allo stesso lavoro. Occorre collegare ID, account/configurazione e proprietario dell'esecuzione, e provare continuita e storia sui dispositivi. Non presentare RC come controllo di tutte le finestre native. Versione e opzioni installate non sono state collaudate qui.

Prove da completare: clic su aggiunta worker e verifica cosa nasce; stessa sessione nativa ripresa dopo arresto controllato senza duplicare effetti; osservazione e input da terminale e RC; ripresa dopo compattazione; presenza persistente anche a sessione chiusa; avvio mattutino e arresto prima delle quote; tutorial comprensibile su PC/iPhone/iPad. Nessuna di queste prove operative e dichiarata superata da questa raccolta.

## 44. Ultimo ricontrollo e lavoro Claude sulla fluidita mobile, #491

Leggere audit delle sessioni, versioni e telemetria e il JSON omonimo. PRE e POST rimangono integri; matrice R01-R102 conservata. Sono state approfondite le sessioni 9f5b90f3, 22ddc0be, 05541ae7 e 8515ac5a, con commit e prove registrate: non dichiarare letto ogni allegato o tool result di tutti i transcript.

Primo ciclo: mirino/BVH/contorno/ombre/cache, circa 7 a 13-16 fps in simulazione. Secondo: lotti/matrici/vetri, 2ed0601 gia incluso nello stabile 6ca60a0; circa 20 fps nella prova e 15 sulla copia piu complessa, sempre nel confronto simulato. Ultimo: fee4b99 con gradini automatici a ombre rade, contorno spento e pixel ratio 0.75; solo ramo fluidita-2, non sulla 4600. Bundle servito dalla 4600 riconciliato con quello stabile, non contiene whyoffice.scalino.

Le misure compatibili con Safari fisico vanno cercate anche nella copia stabile, non solo in WhyOffice-lavoro. Sono precedenti alla seconda distribuzione e non provano 30 fps della nuova versione sui dispositivi di Whyed. Profili emulati separati; mancano marcatori certi del device e del commit nel log. Frame oltre 250 ms esclusi dal regolatore: limite da riprodurre quando si riprende la fluidita. Gradini non protetti da condizione solo-mobile: il PC lento puo attivarli; non garantire PC invariato senza prova.

Ultima coda diretta di Whyed, 8515ac5a riga 213: chiudere bene, piano Pro, la fluidita andrebbe rifatta con molte funzioni nuove. #418 e passaggio Claude la mantengono ferma. Messaggio riga 266: leggere Codex e passare all'azione nella prossima sessione con calma. Il ricontrollo non riapre questa ottimizzazione. Nella scheda PC GitHub e collegato, Claude non autenticato, testi inglesi presenti: osservazione puntuale, non certificazione di tutti i collegamenti. Codice, servizi e modifiche di altre sessioni preservati.

## 45. Riscontro implementazione e planning completo del03/10

Richiesta diretta N049/N050, con precisazioni N045-N048 e lavoroClaude successivo. [Piano corrente richiesta per richiesta](06-PIANO-CONSOLIDATO.md), fonte e verifiche in audit23. La matrice conserva R01-R102, estende i criteri senza duplicarli e aggiunge R103 per disconnessione dal progetto originale, richiesta N010/#503 non prima distinta.

**R16/R17/R87/R91:** agente OpenClaw completo e persistente24/7, non un osservatore di transcript con dueMarkdown. Profilo, strumenti/accessi referenziati, memoria effettivamente usata, storia, iniziativa, riposo e sessioni/checkpoint collegati. Cloni di N002 sono esecuzioni della stessa persona, con consumo e budget comuni. Esecuzioni terminale e cloni restano al tavolo; dipendenti indipendenti seguono movimento già richiesto.

**R78/R82:** budget ricevuto dall agente prima dello stop e all inizio; nell ultima parte verifica, salva e termina prima quando pronto. La fase del piano e le percentuali50/25/10sono scelte applicative, non numeri dettati dall utente. La catena nativa Codex Windows non è certificata dalla sola risposta del server.

**R98/R44:** stanchezza soltanto dai token, autogestione e pausa anche prima del limite; vita durante riposo facoltativa, costo cognitivo conteggiato. Tempo trascorso non produce fatica artificiale. Riposo del dipendente non coincide con kill/send_home, che può rimuovere esecuzione/worktree.

**R99/R15/R23/R24/R76:** guardiano è robottino più semplice ma agente operativo. Identità, stato/workspace, memoria pertinente, strumenti autorizzati, budget e dialogo autentico; tutti gli agenti sono direttamente interagibili. Prova richiede risposta del soggetto reale, non soltanto forma, fumetto o testo precompilato.

**R102/R74:** N047 chiede di considerare le mod, non approva una mod specifica. Ricerca attuale nel piano F7: Claude ha handler interni documentati; Codex ha plugin/skill/MCP/hook. Equivalenza delle mod e compatibilità con versioni locali non vanno inventate. Nessuna installazione eseguita.

**R101/R08/R60/R89:** sala10 tavoli20 x 36 presente sul codice, ma N010 critica visibilità/porta/perimetro. Richiesta di allungamento e terminale iPad N012restano da provare nell uso reale; le modifiche terminale altrui sono preservate. N002esclude occupazione con sessioni concluse solo perché rimangono posti liberi.

**R103:** separare ogni contatto verso progetto originale. Al controllo upstream verso AgentSystemLabs/agent-office esiste ancora; esecuzione locale non soddisfa la disconnessione. #503è DOPO, nessun remote modificato da questo audit. Non cancellare per inferenza repo personale o strumenti GitHub già richiesti.

**Esito:**70 test mirati passati e typecheck passato; suitecloneGit separata con6 fallimenti di fixture, non cloni dell individuo. Audit documentale e statico completato nei materiali disponibili, funzioni non certificate restano aperte. Porta 4600 in ascolto non è prova di versione servita né di qualità iPad. Nessuna nuova prova fisica o conversazione AI da questo audit.


## 46. Ricontrollo Claude: terminale e nuove precisazioni del03/10

Fonti C051/C052: transcript1d3e485f, righe1062 e1136, testi originali e hash in ricontrollo. Queste precisazioni prevalgono sulle formulazioni precedenti della matrice R01-R103; nessun nuovo requisito duplicato.

**R09/R10/R89/R101:** le sessioni aperte nel terminale locale diventano agenti con titolo sessione, identita e nome alle desk, sincronizzate con WhyOffice. La collocazione supera l idea N002 dei10 tavoli esclusivi; sala gia costruita preservata. Edificio piu grande ancora richiesto. Soluzione chat multiple/stessa persona/cloni e indipendenza dal coordinatore riaperta dall autore, non gia approvata. #509 resta DOPO.

**R16/R68/R90/R91/R102:** OpenCode per guardiani, portinaio e addestramento. Catena del mattino e agenti24/7, calendario/task sempre visibili nei quadri, lavoro mentre Whyed si sveglia verso11:30 e produce beat. Orario di sveglia non conferma un termine degli agenti. #508 resta DOPO, nessuna catena autonoma consegnata da questa correzione terminale.

**R26/R76:** email solo se urgente, altrimenti messaggio diretto WhyOcto. Login Google non prova servizio invio email. #510 DOPO; nessun messaggio inviato da questo ricontrollo.

**R08/R60, #511:** Claude ha concluso3724ff1, presente nella copia stabile e sulla4600. Scroll normale prima123 dopo108, pulsanti telefono/guardiano nascosti all apertura e visibili dopo chiusura, su simulatore guest con shell. Il test chiude esplicitamente dal pulsante: non prova fuori-click o tastiera Safari fisica. Asset live confrontati per SHA256 con dist/public dello stabile; nessuna prova fisica iPad.

**Errore operativo riscontrato:** server di prova iniziale su dati reali ha avviato5 OpenCode. Taskkill e conteggio successivo0 OpenCode/14 Codex nei log; i5 PID ora assenti. Consumo ed effetti sui file non deducibili dal solo arresto. La prova successiva usa dati separati. Nessun processo arrestato e nessun codice di Claude modificato da questo audit.


## 47. WhyOfficeOS 27: cuore Why, Claude e System One condiviso

**Fonte diretta C053,03/10:** originale con righe/hash in specifica OS27/System One. Integra R41/R72/R73 senza duplicati; precede formulazioni generiche dei paragrafi8/15/27.3. WhyOfficeOS 27 e il motore e cuore dell intero palazzo e universo Why. Claude ne orchestra sviluppo e integrazione.

**Sequenza richiesta:** WhyOffice con Claude e alternativa open-source a Jev gia discussa, recuperata dalle fonti come CLM-v0.1-8B. Accessibile ai modelli piccoli e non solo per velocizzare ricerca, decisioni e costruzione OS. Why locale sara aggiunto piu avanti quando pronto, con il proprio System One gia disponibile. Non anticipare il locale ne subordinare tutto il progetto al suo arrivo. Backend/prima istanza CLM ancora da provare, nessun servizio operativo dedotto dalla specifica.

**Distinzione necessaria:** CLM e scelta/ranking di alternative, non generatore di testo. Tool recuperano le fonti, i generativi producono ricerca e codice, Claude orchestra; CLM sceglie strumenti/azioni e ordina materiali pertinenti. Il suo uso puo riguardare tutti gli agenti, non solo guardiani. Disponibilita comune, cache e contabilita sono proposta tecnica per rendere concreto il requisito, non architettura gia approvata in ogni dettaglio.

**Riscontro primario03/10:** [model card ufficiale](https://huggingface.co/Contrastive-LM/CLM-v0.1-8B) e [codice](https://github.com/Contrastive-LM/CLM) confermano System One contrastivo, encoder Qwen3-8B, scelta di candidate e assenza di generazione. I confronti con Jev dipendono da compito, hardware e fine tuning; non affermare superiorita generale o velocita garantita sul PC. Compatibilita degli embedding e misura end-to-end con/senza acceleratore precedono installazione.

**Chiusura R41/R72/R73:** agente leggero e principale chiamano il componente reale; una ricerca con fonti verificate e una parte OS vengono consegnate, confronto latenza/qualita/token/costo totale con cache fredda/calda. Locale futuro integrato sul proprio System One, senza identita o consumi duplicati. #469/#498 aggiornati nella lista unica; OS e acceleratore non dichiarati implementati.

## 48. Precisazioni recuperate: Markdown, dreaming e costruzione dei reparti

Fonti C055/C056, testo originale e hash in `24-ESCLUSIONE-E-BUDGET-20261003/03-PRECISAZIONI.json`.

- R16/R17: struttura quasi equivalente a OpenClaw o Hermes, comprensiva di REM e dreaming. Profilo letto nel lavoro reale, diario e consolidamento con provenienza. Light e REM preparano e riflettono; deep consolida memoria verificabile. Consumo incluso nel budget.
- R05/R06/R83/R84: WhyOperai facili e veloci da trovare, preparati per creare effettivamente stanze oppure interi piani. Conservare la costruzione visibile e la collaborazione gia richieste.
- R104: stanza o piano esclusivo per agenti che studiano e sviluppano Claude Mods; risultati sviluppati come plugin. Mod della CLI e plugin hanno ruoli specifici, da verificare in ambiente isolato prima dell adozione.

Riferimenti: [workspace OpenClaw](https://docs.openclaw.ai/concepts/agent-workspace), [dreaming OpenClaw](https://docs.openclaw.ai/concepts/dreaming), [Hermes](https://github.com/NousResearch/hermes-agent), [Claude Mods](https://code.claude.com/docs/en/plugins/mods/overview). HEARTBEAT.md e TOOLS.md risultano ritirati nella documentazione OpenClaw corrente; eventuali file precedenti si preservano. Primo passo F2: workspace compatibile senza sovrascrittura, diario e lettura privata limitata. File presenti non provano vita24/7 o dreaming operativo.

WhyOfficeOS27 e CLM, C053 e sezione47, restano il cuore del sistema e non sono superati da questo aggiornamento.

### Riscontro operativo04/10 per la sezione48

Commit e61b8f0: workspace dei5 profili gia presenti completato con25 file senza sovrascrivere quelli esistenti; diario con sessione sorgente e lettura locale limitata, separando dati personali e condivisi.23 test mirati e build/typecheck passati sullo stato successivo5694796. Collegamento dei profili ai motori, individui distinti, dreaming, WhyOperai e reparto Mods restano aperti. Le12 violazioni dimensioni erano gia nella base3724ff1; suite completa non certificata. Fonti: `24-ESCLUSIONE-E-BUDGET-20261003/14-PROFILI-MIGRATI.json`, `22-LIVE-DOPO.json`, `23-WORKER-LIVE.json`.

## 49. OpenDots, WhyOcto e chiamate nel telefono di WhyOffice

**C059,04/10:** originale e hash. OpenDots completa OpenClaw/Hermes; messaggi e chiamate di WhyOcto dentro il telefono virtuale WhyOffice con la vetrina. Chiamate Whyed verso agenti e agenti verso Whyed. R105/#521 collega R16/R17/R24/R25/R100 e #470, preservando REM/dreaming, WhyOfficeOS27/CLM, WhyOperai e reparto Mods.

**Identificazione e riuso:** [CopilotKit/OpenDots](https://github.com/CopilotKit/OpenDots), revisione [CHIAVE RIMOSSA], corrisponde al template persistente chat/voce descritto. [MIT](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/LICENSE), copyright Atai Barkai: conservare testo/attribuzione nelle porzioni copiate. Non sostituire il sistema gia costruito.

**Pezzi concreti:** [useVoice](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/src/client/useVoice.ts) gestisce microfono/WebRTC; [CallView](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/src/client/CallView.tsx) controlli; [VoiceService](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/src/server/voice.ts) speech e compute della stessa conversazione. Deduplica, cancellazione, fine remota e ricevute recuperabili sono utili. [workspace.ts](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/src/server/workspace.ts) lega ricevuta a thread; adattare a JSONL Octo preservando ID/autori.15 minuti/6turni/una chiamata globale non sono regole Whyed.

**Limite verificato:** click utente avvia voice.start; [CallReceipt](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/src/shared/types.ts) non contiene squillo/invito/accettazione. Inviti agenti e notifiche sono sviluppo aggiuntivo. Inventario/client esaminati senza percorso PWA/push osservato. Questa constatazione riguarda la revisione letta, non nega la possibilita di realizzarlo.

**Configurazione:** [SETUP](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/docs/SETUP.md#calls) separa storia Intelligence e SQLite; OpenAI Realtime speech distinto da compute compatibile. Adattare alla storia locale senza inviare memorie private automaticamente. HTTPS per microfono su telefono remoto, anche [MDN](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia). [WebKit](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) documenta notifiche Home app con manifest/service worker/push e permesso da gesto. Non implica audio attivo o UI telefonica nativa ad app chiusa.

**Locale, lettura statica:** Octo server.js/public/index.html del02/10 conservati, JSONL/SSE/allegati presenti. CLI /api/nuovi tronca12 messaggi/300caratteri e azzera tutto; /api/send ammette autori generici Whyed/Claude/Codex. Manifest presente, redirect non sono incorporamento. Telefono WhyOffice mostra attese/chat umana; voce peer non equivale a agente parlante.

**Struttura degli agenti, oltre alle chiamate:** ruoli e permessi distinti, computer persistente, lavoro server nella conversazione originale ed eventi di strumenti/stato sono riferimenti utili alla fase F2. [Automatic Learning](https://github.com/CopilotKit/OpenDots/blob/[CHIAVE RIMOSSA]/docs/SETUP.md#automatic-learning) usa evidenze, revisione/pubblicazione e consegna di skill, con condizioni per thread e servizi remoti. Non e il ciclo REM/dreaming OpenClaw: entrambi vanno attribuiti e verificati, senza trasformare osservazioni in fatti o cancellare la memoria privata. AG-UI e una proposta di trasporto da valutare, non un componente gia adottato in WhyOffice.

**Percorso:** F4.0 fonti, F4.1 persona/storia comune, F4.2 voce e lavoro reale, F4.3 invito agente/ricezione iPhone, F4.4 prova completa, dettagli nel piano06. Ricerca verificata, integrazione aperta. Fixture upstream non eseguite; nessuna installazione/configurazione provider/chiamata reale in questa raccolta. Riscontro puntuale.
