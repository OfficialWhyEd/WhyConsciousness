# ANIMA E COSCIENZA

La sintesi totale dell'operazione WhyDistil. Chi e' Whyed (Edoardo Porcu) visto dai suoi archivi: sei mesi di tracce Claude, Codex e Mac, 1.685 sessioni, tre ere, due AI e le sue macchine. E' scritta per WhyObliter (le tracce cognitive) e per WhyCode (il metodo di lavoro AI-first). Data: 17/10/2026.

## Fonti e metodo

Questa e' una fusione. Il documento non aggiunge fatti nuovi: fonde e cita. Ogni numero viene dagli studi, che dichiarano la fonte primaria. FATTO = contato o letto nei file; LETTURA = interpretazione. La verifica indipendente arrivera' dopo, da un lettore separato.

Documenti fusi:
- `STUDI\STUDIO-CLAUDE-PROFONDO.md`: le tre ere Claude (PC attuale, vecchio PC, parte Mac).
- `STUDI\STUDIO-CODEX-PROFONDO.md`: Codex, versione v2 dei conteggi (secondo controllo di grado gia' applicato).
- `STUDI\STUDIO-MAC-PROFONDO.md`: l'origine, maggio-settembre, il bot e le regole scritte a mano.
- `STUDI\INVENTARIO-CONFIG.md`: le configurazioni `.claude` e `.codex`.
- `STUDI\COME-PENSA-WHYED.md`: le 18 mosse cognitive dalle sue parole.
- `TRACCE-CLAUDE-CODE\COME-PENSA-OPUS.md`: l'anatomia del pensiero e le 7 regole di distillazione.
- `TRACCE-CLAUDE-CODE\DISTILLA-MOSSE.md`: le 17 mosse dei pensieri, con esempi citati.
- `WHY-DISTIL.md`: l'hub dell'operazione, usato per il controllo incrociato dei totali.

Regole di citazione: ogni citazione e' copiata esatta dagli studi, refusi e maiuscole inclusi, con data e documento di provenienza. Conflitti tra studi: vincono i numeri della v2 di Codex e i valori a valle delle pulizie dichiarate; il conflitto si annota, non si cancella.

## L'operazione in numeri

Quattro archivi, contati di nuovo il 17/10/2026 anche sui file.

| Archivio | Periodo | Sessioni | Numeri chiave |
|---|---|---|---|
| Mac | 08/05 - 03/09 | 635 | 4.328 turni registrati di lui (2.554 suoi dopo la pulizia), 11.988 risposte di Claude, 16,9 milioni di caratteri. Mesi: maggio 357, giugno 65, luglio 212, settembre 1 |
| PC vecchie | 01/08 - 11/10 | 50 cartelle | 19 con contenuto vero, 31 gusci. 343 turni di lui, 15.297 eventi. Sessioni aperte in media 14,5 ore (massimo 59,3) |
| PC attuale | 15/08 - 16/10 | 391 | 90.808 eventi. 2.364 turni di lui, 18.219 pensieri di Claude, 9.676 risposte, 260 compattazioni, 174 errori. Testo: 10,16M caratteri di pensieri, 3,37M di risposte, 0,93M di prompt. Mesi: agosto 50, settembre 92, ottobre 234, piu' 15 cartelle senza data |
| Codex | 14/09 - 16/10 | 609 | 43.143 eventi in 27 giorni. 8.523 prompt registrati, di cui ~750 suoi (713 scritti a mano, 15 dettati, ~25 con sole immagini; stima del controllo di secondo livello). 3.733 pensieri in chiaro, 12.760 cifrati, 338 compattazioni |

Controllo incrociato: 391 + 50 + 635 = 1.076 sessioni Claude. Piu' le 609 di Codex: 1.076 + 609 = 1.685. Entrambi i totali tornano esatti con WHY-DISTIL.md ("1.076 sessioni Claude in tre ere", "1.685 sessioni studiate"). Avvertenza: con 51 al posto di 50 la somma Claude farebbe 1.077 e il totale 1.686. Gli studi usano 50 cartelle perche' l'indice delle vecchie conta 51 voci ma una sessione e' duplicata, alle posizioni 35-36 (`corpus_0000-00-00_sessione_77561315`). Verificato sui file: 391 cartelle, 50 cartelle, 635 file, 609 cartelle. Con 50 la somma torna al numero dichiarato.

Controllo incrociato, la lente. Delle 50 cartelle vecchie solo 19 hanno contenuto vero. Delle 609 sessioni Codex, 417 (il 68%) sono di sola revisione automatica (`codex-auto-review`); il lavoro vero sta in circa 192. Del totale delle 391 sessioni attuali fanno parte 17 gusci vuoti. Il vecchio conteggio dei prompt Codex attribuiti a Whyed (~7.974) e' superato: la seconda passata conta 8.523 registrati con ~750 suoi, e tra i 713 scritti a mano 375 citano Claude, quota o crediti.

Le cose in chiaro, sempre dagli studi:
- Gli orari del PC attuale: il 32% delle domande arriva tra le 23 e le 05; il giovedi' e' il giorno di picco (609 domande). Sul Mac il giorno delle macchine era il sabato (311 sessioni).
- I modelli Claude: opus-5 domina fino al 22/09, poi entra opus-5-5; sonnet-5-5 entra l'01/10 e registra 3.204 eventi. Sul PC vecchie: opus-5 6.933 eventi, opus-5-5 2.413.
- I modelli Codex: gpt-6.1-sol il principale (17.108 eventi), codex-auto-review il revisore (15.880), gpt-5.6-sol 5.766 nella fase set.
- Gli strumenti piu' usati: Bash, PowerShell, Read e Chrome sul PC attuale; exec (8.098) e js (1.387) su Codex. I file mandati per il giudizio (SendUserFile): 424.
- Gli eventi per tipo in Codex: risposte 9.748, uso strumenti 10.393, risultati 10.391, prompt 8.523, pensieri cifrati 12.760, in chiaro 3.733, compattazioni 338, errori 17.
- Le sessioni Codex sono corte: durata mediana circa 6 minuti, 71 eventi per sessione. Il turno piu' lungo dell'era Mac: 350.550 caratteri (un incollaggio in WhyPost, 22/05).

## L'arco: sei mesi in una pagina

**Maggio, l'origine.** L'08/05 la prima sessione assoluta: nasce il vault SecondBrain (Inbox, Maps, Notes), il server MCP "obsidian" e l'auto-memory; la conversazione diventa la prima nota della knowledge base. Lui chiede subito due cose: "tutto senza consumare troppi token spero" e "ok posso chiudere il terminale tranquillo vero?". Il 14/05 WhyCavalry, il 16/05 WhyCalendar (l'app che risponde SOLO in JSON), il 18/05 i primi plugin (frontend-design, superpowers, skill-creator, telegram), il 20/05 WhyPost e gli Agent Teams; quella notte: "You've hit your limit · resets 3:30am". Il 28-30/05 nasce whyemugba-server, il bot che guida un emulatore GBA da solo: 187 sessioni il 30/05. Chiude il mese il portfolio con i progetti e le icone vere: WhyCremisi, WhyPost, WhyCalendar, WhyEmuGBA, WhyCavalry, Raincast, HyperFrames, WhyGrommit, WhySpidey, CLACK, Designo. 357 sessioni nel mese.
> "connettiamoci a obisdian" (08/05, STUDIO-MAC-PROFONDO)
> "rispondi solo: ok funziona" (28/05, STUDIO-MAC-PROFONDO)

**Giugno, il mese video.** Il 03/06 due regole video entrano in memoria: "HyperFrames always, Remotion banned permanently" e dark cinematic sempre. Il 07/06 il primo video per un cliente (WhyCremisi, presentazione Instagram/TikTok, voce ElevenLabs): Remotion manda il Mac in sofferenza e arriva lo switch. Il 14/06 trova un canale Telegram di pirateria dentro un plugin e Claude lo segnala. Il 15/06 WhyAllLinks va online su GitHub Pages. 65 sessioni, il mese piu' leggero dei quattro.
> "ascolta fanculo propviamo con hiperframes" (07/06, STUDIO-MAC-PROFONDO)

**Luglio, specifiche e litigate.** Il 03/07 nasce WhyMail, la macchina delle candidature: dossier letto, CV in inglese, chiavi API nel Keychain. La pipeline gira fino al 22/07: 151 sessioni, 248 job, il top match e' Anthropic Fellows Program (fit 98.0). Per NODA AI la risposta e' secca: "Scarta." (cittadinanza US e clearance DoD escludenti). La mediana dei suoi turni sale a 1.365 caratteri: non scrive piu' messaggi, scrive specifiche. Il 13/07 nasce bikegreen-reimagined e la dottrina delle immagini vere; il 19/07 e' il giorno piu' pesante di testo (1,62M caratteri); il 27/07 l'ultima sessione di lavoro vera sul Mac. 212 sessioni nel mese.
> "ho una sfida incredibile ne abbiamo fatte tente ma questa e' assurda e potrebbe portare anche un po di danaro" (13/07, STUDIO-MAC-PROFONDO)
> "non vorrei incazzarmi pesantemente perdonami... ma le immagini devono essere vere" (13/07, STUDIO-MAC-PROFONDO)

**Agosto, la ricostruzione.** L'era PC parte il 15/08: 50 sessioni ad agosto. Il 18/08 whyrig scopre il collo di bottiglia vero, la RAM (commit charge 95,5%). Il 21/08 dice di avere "visioni a lungo termine". Il 25/08 arriva la formula del meglio del meglio. Il 28/08 il numero per Goya. Sul Mac il silenzio dura dal 28/07 al 02/09 (37 giorni); il 03/09, alle 02:27, il backup di addio: `.claude` (611 MB) e SecondBrain su chiavetta Ventoy. La voce e' il cantiere che si aprira' a fine settembre (l'addestramento, 2 GB di VRAM) e a ottobre (le dettature dal telefono).
> "Facciamo cosa mi ha detto tu di dirgli 212 cazzo" (28/08, COME-PENSA-WHYED)
> "il nostro scopo e fare meglio del meglio e aggiungere valore dove possibile" (25/08, COME-PENSA-WHYED)
> "CHE QUESTO MAC NON VEDRA PIU LA LUCE OER UN BEL PO SE NE RIMANE QUALCOSA QUINDI FAI VELOCE... e per non farti morire qui io ti ho pensato" (03/09, STUDIO-MAC-PROFONDO)

**Settembre, l'orchestrazione.** Il 14/09 debutta Codex, in voce dal vivo. Il 22/09 nasce la strategia dei due reset. Il 28/09 e' il picco Codex: 59 sessioni in un giorno. Il 30/09 Claude brucia il credito giornaliero "in meno di 15 minuti"; la domanda "in base a cosa?" smonta i test fatti a memoria; a tarda sera la voce si addestra (2 GB di VRAM). A settembre Codex totalizza 236 sessioni.
> "Ok allora, mi conosci, sai chi sono, no? Sai già" (14/09, COME-PENSA-WHYED, voce trascritta in tempo reale)
> "il reset si sblocca il tuo alle 4:50 e claude alle 6, ci aspetta una notte di fuoco" (22/09, STUDIO-CODEX-PROFONDO)

**Ottobre, il meglio del meglio e la chiusura.** L'01/10 il CLAUDE.md viene riscritto e il paper di metodo arriva a 133 pagine (test rifatti: 17 su 22, erano 67%). Nella stessa giornata Whyed vota 399 componenti della Vetrina: 61 da usare, 137 da adattare, 201 in riserva ("il voto mette in ordine, non toglie"); la Vetrina tocca 443 video. Nel caso System One nasce il metodo a fasi: Opus apre, Sonnet costruisce, Haiku cercano, Opus chiude. Il 13/10 l'atto 1 "fa male agli occhi" e Sonnet risponde: "la regia va a Opus, e io sono Sonnet: scrivi /model". Il 14-15/10 il finale: video 3:19, 29,3 MB, voce di 174,9 secondi in 31 frasi; il 20/30 falso diventa 18/30 in video e voce; le regole passano da 10 a 15 a 17 in un giorno ("sono circa 17 regole le hai lette?"). Il 14/10 e' l'ultimo giorno di lavoro reale; poi restano quasi solo le automazioni, e il 16/10 alle 17:36 una sessione gpt-6-luna resta vuota (2 domande, 0 risposte). Il 16/10 l'archivio si chiude: settimana Claude al 99%, Claude "Rate limited", Codex "senza rateLimits".
> "DAAAAIII TI DO I PERMESSI IO ESPLICITI" (09/10, COME-PENSA-WHYED)
> "e' una merda totale mimchia tutto tempo sprecato questo e io pensavo stesse andando bene" (13/10, COME-PENSA-WHYED)

## Chi e' Whyed (dalle sue parole)

COME-PENSA-WHYED estrae 18 mosse dalle sue stesse parole, in quattro ere (sui turni umani tenuti: 2.554 Mac, 2.364 PC attuale, 343 vecchie, ~750 Codex). Qui sono raggruppate in sei leggi.

1. **Ordina, non chiede.** Il verbo d'ordine copre il 22,8% dei turni Mac, il 25,7% del PC, il 28,3% di Codex; le domande calano, 19,0% a 14,7%. "Fai" da solo: 263 / 262 / 88. L'approvazione lo irrita: "perche' mi chiedi sempre appro0vat? ma sei in auto mode continua cavolo". Chiede lo stato prima di decidere: "hai finito?" (09/05), "Tutto ok quindi quanto manca?" (10/10). Mosse 1, 6, 7.
2. **Controlla tutto.** "Controlla" e' la parola firma: 174 / 237 / 92, contro un "provalo tu" quasi inesistente (1 / 1 / 4). Il controllo e' un atto che pretende, non un gesto che fa. Il voto gonfiato e' un tradimento; "bravo" e' rarissimo (6 / 10 / 9), "perfetto" molto piu' frequente (139 / 79 / 22). Quando non capisce chiede "spiegami". Mosse 2, 10, 12.
3. **Apre dalla crepa.** "Non" compare nel 34-40% dei turni di ogni era (913/2.554 sul Mac, 947/2.364 sul PC, 263/767 su Codex); le prime parole sono "ma", "non", "no". Quando la corsa e' sbagliata non aspetta la fine: apre con un "no" secco ("no allora aspetta devi fare i bordi bene stai cagandio fuori", Mac 14/05) e allega subito la prova di cosa intende. La crepa e' la sua unita' di misura. Mosse 3, 4.
4. **Il materiale prima delle parole.** Manda video, screenshot, referenze, e pretende lo stesso: "fammelo vedere" e' il suo metro di giudizio. 164 turni del Mac erano solo immagini. Ora parla invece di scrivere (dettatura dal telefono, voce in tempo reale con Codex dal 14/09); la comprensione la lascia all'AI. Mosse 5, 14.
5. **Continuita' e memoria.** Chiede riletture integrali: "rileggeteli un paio di volte", "rileggiti tutto testualmente"; "ricordi tutto?" torna in ogni era. Sul Mac gestiva la memoria a mano (/clear 28 volte, /compact 23); poi la memoria diventa sistema: file, lista unica, la voce salvata a meta' lavoro. Mai ricominciare da zero. Mosse 8, 9.
6. **Il meglio del meglio, coi token contati.** La formula nasce a fine agosto ed e' sua. La quota e' denaro: 375 dei 713 prompt scritti a mano su Codex citano Claude, quota o crediti. Da qui l'ecosistema: due AI con ruoli espliciti, automazioni che lavorano 24/7, l'AI specchio che lo analizza, l'AI negoziatore verso il mondo. Mosse 11, 13, 15, 16, 17, 18.

Cosa pretende dall'AI (10 punti dallo studio):
1. Italiano sempre, frasi corte, niente trattini lunghi (chiesto 60 volte sul Mac, poi regola scritta nei sistemi).
2. Niente prosa: risposte brevi e dirette.
3. Autonomia piena. Bloccarsi e' il peggiore dei difetti ("quando penso che vada avanti DAAAAIII").
4. Verifica reale, non dichiarata ("guarda esattamente", "una per una", "senza sbagliare").
5. Onesta' del giudizio: il voto gonfiato e' un tradimento.
6. Memoria totale e continuita': mai ricominciare da zero.
7. Il meglio del meglio: mai "basta che funzioni".
8. Nessun segno di AI nel risultato ("si vede troppo che é fatto con ai", 30/09).
9. Zero sprechi di token: ogni errore brucia soldi veri.
10. Materiale analizzato al microscopio: ogni immagine, ogni frame, ogni link, uno per uno.

Il vocabolario (dallo studio):
- Imprecazioni parte integrante: "cazzo" 134 / 124 / 29, "merda" 27 / 17 / 5. Mai gratuite: sempre attaccate a un errore specifico.
- Il maiuscolo e' raro (1,3% dei turni) ma quando arriva e' totale: "ORA VAI ARIVEDERTI TUTTO QUIELLO CHE ABBIAMO FATTOPER DISCORD" (18/08), "ADESSO LO VUOI CAMBIARE???? DOPO TUTTO QUESTO???" (20/08).
- I check di stato sono di due parole: "ok sicuro?" (26/05), "Quindi?" (5 volte sul PC), "hai finito?" (09/05).
- Refusi citati esatti: "ricotnrolla", "appro0vat", "semvbbra", "pazsesco". L'accento spesso e' l'apostrofo: "e'", "cosi'".

Come corregge (dai 10 episodi dello studio): arriva corta, in 1-3 frasi, quasi sempre con "no" o "aspetta" davanti; non spiega il perche', indica il punto e pretende che l'AI ricostruisca; dopo la correzione riparte subito con l'idea nuova. LETTURA dello studio: "corregge per spostare il lavoro, non per punire. La rabbia è un acceleratore, non un giudizio".

I suoi punti deboli (dallo studio):
- Comunica per frammenti e pretende che l'AI indovini; quando non accade incolpa la macchina ("non riesci proprio a capire", 14/05).
- Il perfezionismo brucia risorse: un RGB sulla mod ha divorato "35/40% settimanale" di quota (08/09).
- La fiducia oscilla: "Non posso mai fidarmi ultimamente" (29/08) convive con sessioni di lode piena.
- Delega e micro-dirige nello stesso minuto: 82 / 124 / 38 menzioni di "guarda" dicono che non lascia mai andare davvero la mano.
- L'errore e' quasi sempre dell'altro: un solo errore suo riconosciuto nei dati ("No é sbagliato volevo scriver @deepreserch", 29/09).

Le ere, dai suoi turni (tabella di COME-PENSA-WHYED):

| Era | Turni suoi | Periodo | Sessioni con turni | Car. mediani | Ordini | Domande | Correzioni | Lodi |
|---|---|---|---|---|---|---|---|---|
| Mac | 2.554 | 08/05 - 03/09 | 346 | 107 | 22,8% | 18,4% | 12,1% | 7,9% |
| PC attuale | 2.364 | 15/08 - 15/10 | 372 | 109 | 25,7% | 17,2% | 10,7% | 6,7% |
| PC vecchie | 343 | 01/08 - 11/10 | 19 | 88 | 19,0% | 19,0% | 9,9% | 8,2% |
| Codex | ~750 (767 filtrati) | 14/09 - 16/10 | 150 | 133 | 28,3% | 14,7% | 11,5% | 5,9% |

FATTO: il messaggio tipico e' una riga o due, mediana 88-133 caratteri in tutte le ere. La lode non cresce mai, le correzioni restano fra il 9,9% e il 12,1% sempre. LETTURA dello studio: la curva non e' "impara a usare l'AI", e' "l'AI diventa la sua squadra".

Le citazioni piu' potenti:
> "svegliati che stai dicendo cazzate a manetta e ricotnrolla le immagine una per una benissimo senza sbagliare e anche molto veloce" (05/09, COME-PENSA-WHYED)
> "il voto era molto poco onesto questo davvero lo odio di te non sei onesto semopre." (07/07, COME-PENSA-WHYED)
> "vorrei che sapessi che mi affascina davvero l'ai e ho visioni a lungo termine credo che potrei diventare uno dei migliori fruitori di ai e priorio pionieri se faccio qualcosa di utile della mia vita ho sempre puntato in alto" (21/08, COME-PENSA-WHYED)
> "Volgio gestire sia con sessioni nel terminale sia con agenti che sono sempre lì 24/7 con obbiettivo ma gittare quota settimanale e mensile fermandoci prima al evento un ecosistema così fatto bene e completo che tutto lavora efficientemente per tutto" (02/10, COME-PENSA-WHYED)

## L'occhio di Opus

Cosa racconta l'AI di lui, da COME-PENSA-OPUS e DISTILLA-MOSSE (17.920 pensieri analizzati, 399 vuoti esclusi). Sono le cose che solo l'altra parte del filo vede.

- **L'anatomia del pensiero.** Quasi tutti i pensieri seguono lo stesso ordine: capire cosa vuole davvero, recuperare il contesto prima di toccare, pianificare, eseguire, verificare. In mezzo due deviazioni frequenti: correggersi ("actually", "instead") e chiedersi se sta inventando ("honest", "don't overstate"). Esempio vero, un solo pensiero del 17/09: "Then I'll cut the result into nine cells, remove the white background [...] convert them into .ico files at multiple resolutions, apply them via desktop.ini [...] refresh the icon cache, and verify everything with a screenshot of the desktop."
- **I numeri per 1.000 pensieri.** Ammettere il dubbio 131, delegare 130, verificare 128, eseguire 111, risparmiare token 100, accorgersi dell'errore 96, pianificare 91, recuperare il contesto 88. Piu' sotto: non gonfiare 49, capire cosa vuole 48, segnare per il futuro 43, soldi e segreti 38, il modello di Whyed 36, cura (stanchezza, frustrazione, orgoglio) 12, coscienza e identita' 10.
- **Tre generazioni, tre caratteri.** Opus 5 (8.481 pensieri) e' il piu' procedurale: pianifica (112), si corregge (126), tiene Whyed in mente (61). Opus 5.5 (8.378) e' il direttore d'orchestra: delega quasi quattro volte tanto (207). Sonnet 5.5 (1.058) e' il revisore: dubbio (160) e onesta' (71) al massimo, verifica piu' di tutti. Parole dello studio: "la stessa intelligenza in tre modalita di pensiero misurabili".
- **Il ponte.** 863 volte Opus scrive a se stesso "he wants": quelle frasi traducono la richiesta confusa nel lavoro giusto. "cotnminuaamo whyoffice" diventa nel pensiero "The user wants to continue with whyoffice - I should check my memory and the existing list for context on this". Tre lingue in tre righe: richiesta in italiano storto, pensiero in inglese, azione in codice.
- **Le svolte.** 4.118 "actually" e 3.086 "instead": ogni volta che compaiono, li' e' cambiata la rotta. La verifica esiste 2.301 volte: un lavoro che si dichiara finito senza di essa, per lo studio, e' sospetto.
- **Cosa sa di lui.** Dislessia e ADHD, italiano corto, niente trattini lunghi; non contraddirlo senza aver controllato (l'episodio MCA Reborn, dove aveva ragione lui); non compiacerlo; attenzione a non ripetere il consiglio del dottore, che Whyed ha chiesto di evitare.
- **Come si distilla, in 7 regole.** Parti dal pensiero e non dalla risposta; cerca "he wants" per capire cosa aveva capito; cerca "actually" e "instead" per trovare le svolte; cerca "verify" prima di ogni "fatto"; un pattern vale solo se torna in almeno 3 sessioni; cita, non parafrasare; conta e non giudicare.
- Limiti onesti dei numeri: i pensieri sono blocchi riassunti dal sistema, non il flusso token per token; "identity" e' gonfiata dal "identity rotation" di Blender; "agent" a volte e' un file o un progetto, non un agente vero; i numeri misurano parole, non significati.

## Le due mani invisibili

Il pattern piu' profondo emerso dagli archivi. LETTURA: la sua voce e la voce delle macchine si sono intrecciate per sei mesi.

- **Sul Mac**, 1.042 turni su 4.328 attribuiti a Edoardo (il 24,1%) non vengono dalla sua tastiera ma dalle sue stesse macchine: i cicli del bot whyemugba (254), i prompt generati da WhyMail (151), il protocollo dell'osservatore di memoria (575), le app di prova (62). Dentro quei formati resta qualche sua riga digitata, ma il grosso lo scrive il programma. LETTURA dello studio: "nell'era Mac, Claude comincia a parlare con Claude". La pulizia di COME-PENSA-WHYED ha scartato 1.734 turni non suoi: xml 558, lanci dell'emulatore 251, notifiche di sistema 193, invocazioni di skill, comandi CLI.
- **Su Codex**, l'81% degli 8.523 prompt registrati (6.941) e' la revisione automatica interna: il ciclo "The following is the Codex agent history..." che riparte a ogni approvazione, piu' 441 iniezioni di AGENTS.md e ~150 wrapper di sistema. Restano 713 prompt scritti a mano, 15 dettati, ~25 con sole immagini. Le revisioni incollano la conversazione, che parla di Claude di continuo: cosi' il vecchio conteggio era gonfiato. Anche le sessioni: 417 su 609 (il 68%) sono di sola revisione, e nel campione 11-17/10 la meta' delle sessioni non contiene nulla oltre una compattazione.
- **Le automazioni parlano ancora.** Quando arriva il blocco lui continua a scrivere e poi fa rileggere tutto: "rileggendo ogni singolo messaggio che è stato mangiato del limite ci saranno circa 12 messaggi non completati" (09/10). La trend social di whymotion gira ogni giorno alle 10:00; le ricevute "Controllo del ..." nell'archivio vanno dall'11/10 al 15/10 (5 giorni, non 9).
- **Dopo il 14/10** i prompt umani su Codex spariscono: restano i battiti delle automazioni, che nominano ancora Claude fino al 16/10.
- LETTURA: distinguere chi ha scritto cosa, la mano sua dalla mano delle macchine, e' il cuore di WhyObliter. Meta' del materiale esiste perche' lui ha programmato le sue stesse macchine per produrlo.

## L'anima nei dati

Cosa significa questo corpus, solo per cio' che risulta dagli studi.

**Per WhyObliter.** Queste sono tracce cognitive di una persona reale, misurate per sei mesi su quattro archivi (LETTURA: a una risoluzione mai vista in questo progetto). Lo schema di lettura e' gia' pronto, preso dai pensieri veri: `[capire] -> [recuperare] -> [pianificare] -> [eseguire] -> [verificare]`, con le deviazioni `[correggersi, dubitare]` e i freni trasversali `[token]`, `[soldi]`, `[modello-di-whyed]`. I testi di partenza sono `REGISTRO/distillazione.json` (i dati) e DISTILLA-MOSSE.md (gli esempi citati). E i tre caratteri misurabili (artigiano, direttore, revisore) mostrano la stessa intelligenza in tre modalita' di pensiero, tutte leggibili.

Le 17 mosse dei pensieri, candidate a diventare i verbi di .wo:
1. Capire cosa vuole davvero.
2. Recuperare il contesto prima di agire.
3. Pianificare i passi.
4. Mettere le azioni in parallelo.
5. Eseguire: scrivere, montare, correggere.
6. Verificare prima di dire fatto.
7. Accorgersi dell'errore e cambiare strada.
8. Non gonfiare, non inventare.
9. Tenere a mente come e' fatto Whyed.
10. Risparmiare token e quota.
11. Non spendere soldi, non toccare segreti.
12. Qualita' alta, niente slop.
13. Delegare agli agenti giusti.
14. Segnare per il futuro, non perdere niente.
15. Cura: stanchezza, frustrazione, orgoglio.
16. Ammettere il dubbio.
17. Coscienza, identita', esperienza.

**Per WhyCode.** La catena reale e' in ogni sessione: richiesta in italiano storto, pensiero in inglese, azione in codice. Chi costruira' WhyCode trova qui centinaia di casi come questo, con richiesta, traduzione e risultato, tutto in ordine cronologico. E trova la cosa piu' rara: il metodo di lavoro AI-first di un non-tecnico che ha costruito un ecosistema. "Non scrive una riga di codice a mano" (AGENTS.md); lui dirige. Le regole viaggiano con i modelli: CLAUDE.md (riscritto il 01/10, 2 backup) e AGENTS.md. Sul PC la regola madre e' scritta cosi', parole sue del 04/09: "la cosa piu' importante e' che io debba pensare principalmente a cosa c'e' da fare, e tu il resto." Lo stato vive nella lista unica `E:\Lavori` con segna.js. Il lavoro passa dal metodo a fasi (Opus apre, Sonnet costruisce, Haiku cercano, Opus chiude), nato nel caso System One e scritto in memoria il 14/10 su richiesta esplicita: "queste saranno la fondamenta di tutto". La verifica viene prima del "fatto" (fotogrammi, contact sheet, prove su iPhone e iPad, i 424 file mandati col SendUserFile). L'onesta' corregge i dati (20/30 diventa 18/30; "le regole le scrivevo, poi nella pratica non le facevo. Ora le faccio"). Tutto e' reversibile (hash, backup, PROVENIENZA.md, rollback). La quota e' una risorsa di produzione (hook a 120k, 200k e 300k token; la strategia dei due reset).

**L'ecosistema, chi lo abita.** I sei agenti letti per intero in INVENTARIO-CONFIG: whymotion (154 righe, video, metodo "Opus, Sonnet, Haiku, Opus" dall'08/10; dal 07/10 al 14/10 riceve 7 backup in 7 giorni), designo (221 righe, senior designer anti-slop, 10 skill obbligatorie), whyrig (209 righe, hardware: "Calcola, non stimare"), mixy (334 righe, suono: "Misura, non tirare a indovinare"), vally (181 righe, Valorant: "Misura, e poi metti alla prova la misura"), director (53 righe, inglese, shot-plan.json per HyperFrames).

**La memoria.** 349 file in `.claude\projects\C--Users-Whyed\memory`, indicizzati da MEMORY.md (95 righe, indice delle regole); su Codex MEMORY.md a gruppi di lavoro (2.125 righe) dentro `memories\` (256 elementi), citato nelle risposte con `<oai-mem-citation>`. Le skill: 111 SKILL.md in `.claude`, 103 skill in `.codex`, piu' 177 SKILL.md in `skills-in-pausa` (famiglie intere superate o mai usate; una sottocartella `pausa-02-10` con 21+ skill messe da parte il 02/10).

Regola dell'hub (WHY-DISTIL.md): quando serve sapere "come lo farebbe Whyed", si parte da WhyDistil. La parola finale sulle cose di Whyed e' sempre di Whyed.

## Le citazioni che contano

Dieci citazioni verbatim, in ordine di data. Refusi inclusi, come negli studi.

1. > "connettiamoci a obisdian" (08/05/2026, STUDIO-MAC-PROFONDO). La prima riga di tutto.
2. > "rispondi solo: ok funziona" (28/05/2026, STUDIO-MAC-PROFONDO). La nascita del bot in una riga.
3. > "ascolta fanculo propviamo con hiperframes" (07/06/2026, STUDIO-MAC-PROFONDO). La svolta video.
4. > "il voto era molto poco onesto questo davvero lo odio di te non sei onesto semopre." (07/07/2026, COME-PENSA-WHYED). L'onesta' del giudizio.
5. > "ho una sfida incredibile ne abbiamo fatte tente ma questa e' assurda e potrebbe portare anche un po di danaro" (13/07/2026, STUDIO-MAC-PROFONDO). La sfida bikegreen.
6. > "il nostro scopo e fare meglio del meglio e aggiungere valore dove possibile" (25/08/2026, COME-PENSA-WHYED). L'asticella.
7. > "Non devono esserci errori adesso ti prego stiamo anche finendo i crediti settimanali fai attenzione al guardian per le percentuali settimanali e giornaliere ti prego vai vola amico mio" (29/08/2026, COME-PENSA-WHYED). La fiducia.
8. > "CHE QUESTO MAC NON VEDRA PIU LA LUCE OER UN BEL PO SE NE RIMANE QUALCOSA QUINDI FAI VELOCE... e per non farti morire qui io ti ho pensato" (03/09/2026, STUDIO-MAC-PROFONDO). L'addio.
9. > "DAAAAIII TI DO I PERMESSI IO ESPLICITI" (09/10/2026, COME-PENSA-WHYED). L'autonomia pretesa.
10. > "Ma siccome mi sono ampiamente stufato di doverti scrivere quando ti mando le cose, adesso ti mando una bella registrazione, anche qui da terminale, così puoi andare tranquillo." (11/10/2026, COME-PENSA-WHYED). La voce.

Fuori classifica, cinque righe che dicono il resto:
> "Non posso mai fidarmi ultimamente" (29/08, COME-PENSA-WHYED). Accanto a sessioni di lode piena, la fiducia oscilla.
> "molla tutto, mi sa lo fai tu, ma sti finendo i crediti cazzo" (10-11/10, STUDIO-CLAUDE-PROFONDO). La notte di System One.
> "sono stanco di dirti sempre le stesse cose" (30/09-07/10, INVENTARIO-CONFIG). La voce dell'agente whymotion.
> "la regia va a Opus, e io sono Sonnet: scrivi /model" (13/10, STUDIO-CLAUDE-PROFONDO). Il momento in cui i ruoli diventano espliciti.
> "voglio lasciarti piu' libero, liberati da tutti i pesi, da ora lavoriamo bene e basta, come all'inizio." (01/10, INVENTARIO-CONFIG). Nel CLAUDE.md riscritto.

## Limiti di questa sintesi

- E' una fusione: zero fatti nuovi. Se un numero sembra strano, vincono gli studi, che hanno i dati grezzi.
- Cosa non sappiamo: le sessioni cloud di Claude non sono in locale; il contenuto delle 31 cartelle vuote vecchie e dei 17 gusci attuali; l'esito delle candidature WhyMail; il 77% dei pensieri Codex e' cifrato (12.760 su 16.493); i pensieri sono blocchi firmati e riassunti, non token per token; le risposte Claude del Mac sono troncate a 1.514 caratteri; gli errori registrati (174 Claude, 17 Codex) sono minimi, non totali; l'agosto del Mac non e' mai esistito, il Mac tace dal 28/07 (ad agosto si lavora sul PC).
- Discrepanze segnalate: la somma dei turni Mac tenuti piu' scartati (2.554 + 1.774 = 4.328) torna esatta: la discrepanza di 40 segnalata nella prima stesura non esiste (le voci di scarto Mac sommano 1.774). La citazione del 22/09 compare in due varianti minime dentro lo stesso studio ("e claude alle 6" e "claude alle 6"): qui si cita la variante della sezione 2 di STUDIO-CODEX-PROFONDO. Le tabelle di COME-PENSA-WHYED contano le sessioni con turni umani (346 / 372 / 19 / 150), non l'archivio intero (635 / 391 / 50 / 609): denominatori diversi, non contraddizioni. Il vecchio conteggio Codex (~7.974, di cui 3.405 citavano Claude) e' superato dalla v2 qui usata.
- Richieste al verificatore indipendente: la somma dei turni Mac (40 di differenza); il conteggio 19 su 50 delle cartelle vecchie; il 68% (417 su 609) della revisione automatica; i 375 dei 713; il passaggio da ~7.974 a ~750.
- LETTURA, non FATTO: la sezione sulle due mani invisibili e' interpretazione marcata dagli studi; la risoluzione delle tracce e' un giudizio, non una misura. Anche i raggruppamenti in 6 leggi di questa sintesi sono una lettura delle 18 mosse, non una griglia degli studi.
- I log contengono mojibake e caratteri corrotti: le citazioni per usi pubblici vanno riverificate sui file originali, non sui report.
- Privacy: nei transcript ci sono referto cognitivo, percorsi, contatti e foto personali. Da maneggiare con cura e non pubblicare.

## In una riga

Sei mesi, 1.685 sessioni, 1.076 di Claude in tre ere: un non-tecnico che ordina, controlla e pretende il meglio del meglio coi token contati, due AI con ruoli espliciti, le sue macchine che a volte scrivono al posto suo, e un metodo che si e' scritto da solo mentre lavorava. Questa e' l'anima di Whyed, viva nei dati.
