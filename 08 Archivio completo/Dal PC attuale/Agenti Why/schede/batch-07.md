# Scheda batch-07 (10 sessioni)

Sessioni lette per intero: 3880cc60, 388ad90d, 38fade9c, 3b273a9d, 3b3ca6c2, 3c094773, 41ef53ae, 428ce524, 42d50a7f, 4317000a.
Nota: in questo batch NON compaiono WhyDama, WhyCommercialista, WhyMicroeconomy, WhyMacroeconomy (grep su tutti e 10 i file: zero occorrenze, salvo WhyResearch in 3b273a9d).

## WhyDama / Dama
- Nessuna occorrenza nelle 10 sessioni del batch-07.

## WhyCommercialista
- Nessuna occorrenza nelle 10 sessioni del batch-07.
- Solo 3b3ca6c2 (Yakkyo, candidatura lavoro): dati anagrafici e risposte prese da documenti, non da un agente fiscale. Non e' un agente Why.

## WhyMicroeconomy e WhyMacroeconomy
- Nessuna occorrenza nelle 10 sessioni del batch-07.

## WhyMotion (video, motion design)
- [4317000a, 2026-10-01] Whyed chiede a un agente: "Fammi un video di 60 secondi su una delle 10 storie che diventi virale."
  - L'agente sceglie la storia 3: "Se mi restituisci solo me, che cosa mi stai dando?"
  - Piano: Frame 0 con fondo giallo pieno, due sagome fatte di parole; svolta a 25 s; finale con la frase vera di Whyed (dato dall'agente come verificato): "devi dare delle risposte tu, altrimenti la mia realta' diventa la tua".
  - Stack previsto: voce con OmniVoice, tipografia cinetica K3 + L3 con HyperFrames e GSAP, effetti con ElevenLabs.
  - Skill elencate: video-perception, ffmpeg-analyse-video, motion-director, video-shotcraft, kinetic-typography, cut-the-curve, hyperframes, elevenlabs-sound-effects, taste-skill, impeccable.
  - Giro previsto: Opus, poi Sonnet, poi Opus, poi Codex, poi Designo. Max 2 agenti insieme.
  - Referenze: Vetrina d0855b9791 e 5f276f4786. Stato: piano scritto, nessuna esecuzione vista nel file.
  - Errore del modello: il giudice (prompt di Whyed a un altro modello) non e' un agente di produzione; il piano va verificato contro i criteri (aggancio 1-2 s, attenzione fino alla fine, stile Vox o migliori).

- [3880cc60, 2026-10-14] Video "System One" (video finale di WhyLocalLM). Whyed: "crea definitivamente il video dei system one model con tutto quello che manca e fai il video impeccabilmente usando le skill giuste whymotion e designo con taste skill e impeccable skill non sbaglaire nenahce un passagio sai gia cosa fare si lungimirante e abbi tenacia".
  - Base: E:/Dev/WhyLocalLM/system-one/video-finale/. Sceneggiatura SCENEGGIATURA.md (6 atti, frasi f00-f30). Regia in atti/REGIA-ATTI-3-6.md. Stile in BASE-STILE.md (9 regole + "Il senso di tutto").
  - Font SF (Apple), Instrument Serif corsivo, icone Lucide a tratto 1,75. Controllo testi: controlla-testi.js (margine 6%, minimo 34 px).
  - Render: `npx hyperframes render --workers 1 --no-browser-gpu`. GSAP con window.__timelines["main"]. Concat con ffmpeg (monta.sh, monta-respiri.sh).
  - Audio: AAC obbligatorio (mai mp3 dentro mp4, non si sente su iPhone). Voce pulita con DeepFilterNet. Mix a -16 LUFS.
  - Whyed: "il video deve cambiare non deve rimanere lo stesso non bisogna togliere niente ma aggiungere cose..."
  - Whyed: "secondo me e' strutturato malissimo perche' hai messo degli sfidanti alla fine quando invece dovevi aggiungere capitoli"
  - Whyed: "Si troppo simile allo spot Apple ma figo"
  - Whyed: "e' ancora molto ai slop whylocal lm..."
  - Whyed: "ho visto il video, non e' come lo immginavo per nulla... e purtppo non mi piace... sto per rinunciarci"
  - Errore dell'agente: regia decisa da solo, senza chiedere a Whyed l'immagine; atto 1 v3 bocciato.
  - Errore dell'agente: ha ridotto la frase di Whyed a "semplicita' regola zero" e ha detto di togliere elementi. Whyed: "Sono stato preciso non ho detto semplicemente semplicita'... tutto quello che ti dico e' importante... io ci sto per rinunciare... con l'AI mi sto stufando". Corretto in BASE-STILE.md con le sue parole esatte. Regola: una frase nuova non va mai in cima come "regola zero".
  - Whyed: "Dobbiamo essere furbi e puntare sulla semplicita'... il compromesso vero e proprio dell'arte e' tecnologia umana."
  - Whyed: "Ma poi siamo gia' da forse piu' di un mese che non lavoriamo bene come prima..."
  - Whyed: "Volevo solo dire che ho visto le m in Magi... l'unica cosa che ancora mi sembra un po distaccata e' proprio l'hud... box possono essere ancor piu' di spessore magari Liquid Glass"
  - Whyed: "In maniera intelligente tra gli atti aggiungi piu' parti... respiri... prove reali nel mondo reale e i vari test"
  - Whyed: "se pensi di poterlo fare con questo 4% settimanale rimanente ben venga ma devi essere molto puntuale e preciso..."
  - Whyed: "continua ti prego finiamo sto video dei system one... non prendere tutti i token se vedi che li superi di molto fermati"
  - Whyed: "Non e' male... ci sono errorini tipo un puntino in mezzo allo schermo... voto 7-"
  - Whyed: "Ricorda i dettagli allle icone tutto eh non sbagliare" → regole Lucide date a tutti gli agenti.
  - Errore dato dall'agente: "20/30" sul router. Dato vero: 18/30 (riga per riga su router.json).
  - Video verticale per errore sul labirinto: rifatto orizzontale 1920x1080. Atti 4-6 prima piccoli e ammassati: rifatti grandi e centrati.
  - Disco E pieno: liberato cancellando atto2-anteprima.mp4 e ricompresso atto456.
  - Stato: video "System One" da 212,9 s, errori da correggere; chiuso con richiesta alta qualita' in Vetrina. Whyed: "Ah la versione di alta qualita' mandala sulla vetrina cosi' la scarico". Vetrina: porta 4181, chiave in E:\Dev\Vetrina\chiave.txt (valore NON riportato qui).
  - Whyed da telefono: "Io da telefono non riesco ad aprirlo" (richiesta interrotta, non risolta nel file).

- Regola fissa Whyed (3880cc60 e 4317000a): mai output di video in formato verticale per errore, sempre orizzontale 1920x1080 salvo richiesta.

## WhyLocalLM (agente locale, System One, arena, sentinella)
- [3880cc60, 2026-10-14] Nome sempre "WhyLocalLM" (con W maiuscola). Niente arancione, niente scritte giapponesi.
  - Script f01 (Whyed): "Si chiama WhyLocalLM, gira sul mio PC, e a ogni richiesta deve decidere: modello veloce o modello potente?"
  - f04: "Allora ho cercato un System One." f06: "Un System One non scrive e non ragiona ad alta voce. Guarda le opzioni e ne sceglie una. In un colpo solo."
  - f27: "Cosi' Kev ora vive dentro WhyLocalLM. Prima le parole chiave, poi decide lui."
  - f28: "E ogni giorno una sentinella controlla se e' uscito un System One migliore. Se vince in arena, prende il suo posto."
  - Arena: un modello alla volta con `node arena.mjs <nomi>`. Risultati in arena/risultati/<nome>.json. Classifica con classifica.mjs (classifica.json). Router su 30 richieste (dato corretto: 18/30).
  - Modelli nuovi testati: StartLux-9B (GGUF Q4_K_M, 5,6 GB) e RizzoFlow-4B (spark-x2.5-4b-rizzo-flow, 2,6 GB, di Simone Rizzo, Rizzo AI Academy).
  - Avvio: arena/avvia_doppio.py (llama-server + gguf_server per StartLux; `uv run --project rizzo-flow-src rizzo serve` per Rizzo).
  - RAM: 13,8 GB liberi, un modello alla volta. Rizzo Flow in OOM su GTX 1050 2 GB: risolto con CPU.
  - Sei System One in video: d1-3B, d1-omni-600M, Decider-4B, Kev-4B, JEV-9B, Clef-Flash. Piu' 2 LLM: GPT-OSS-20B, Qwen3.6-35B.
  - Beat: arena/beat (24 file m4a). Beat vero di 3 s consigliato: d1-omni-600M-trap.
  - Stato: sentinella (f28) e' il posto giusto per i modelli nuovi (StartLux, Rizzo). Video in corso, non chiuso.

- [3b273a9d, 2026-10-21] Whyed: "vogliko che tutto abbia una skill delle mie cose e che le skill aiutino a risvegliare anche gli agenti why meglio..."
  - Skill whylocallm e why-agente-locale installate (bozza Haiku, controllo script). Discrepanze da chiedere a Whyed: soglia componenti Kit 6+ o 7+; Ornith o Qwen come base dell'agente locale.
  - RISULTATI.md di WhyObliter dice 13 test, la memoria 16 (da verificare).

- [3b3ca6c2, 2026-10-11] Nel form Yakkyo Codex aveva scritto un testo di presentazione: "Con WhyLocalLM ho diretto un progetto personale di AI locale sul mio PC..." Video: https://www.youtube.com/watch?v=6wquzlKzD4o (dato dal file, non verificato qui).

## WhyOffice (ufficio virtuale, agenti in ufficio)
- [388ad90d, 2026-10-02] Whyed: "continua whyoffice". Fase: traduzione in italiano (voce 446). Commit 25e9afb.
  - Sonnet x2 in parallelo sulle 40 file in inglese (menu/finestre; funzioni/suggerimenti). Esito: 972 frasi aggiunte a ui.ts, 520 frasi tradotte dall'agente funzioni, totale circa 1500. Test lingua passa (3/3). Typecheck 0 errori.
  - Whyed: "C'e' tanto da fare codex ha finito con il pre e post limite cha aveva raggiunto e ha fatto o documenti" (PRE/POST di Codex: prima i token).
  - GUARDIANO TOKEN (mio, a schermo): tasto in alto accanto al telefono con pallino verde/giallo/rosso. Mostra quote vere Claude (5 ore e settimana), margine per agente, reset. Allarme rosso quando entra nella riserva 10%. In riserva l'ufficio non fa partire agenti nuovi. Ledger chiede al guardiano prima di assumere. Quota gia' ripartita: se l'ora reset e' passata, il dato vecchio non blocca.
  - Problema risolto: su Windows Node non avvia `claude.CMD` direttamente (EINVAL), quindi quote mai lette. Fix: script con file, senza escape. Ora legge: 5 ore 34%, settimana 83%.
  - Ufficio vero: porta 4600 aggiornata, in italiano, con guardiano. Su iPhone il tasto copriva i bottoni in alto a destra: spostato accanto al telefono.
  - Stato: fatto. Da fare: nulla in questa sessione.

- [3c094773, 2026-10-02] Whyed: "continua fase 2 di whyoffice". Piano consolidato: why/06-PIANO-CONSOLIDATO.md. Fase 2: #455 (una sola presenza), #459 (accesso Google).
  - Presenza: chiave `a:<accountId>` oppure `p:<segno dispositivo>`. Connessione vecchia chiusa con codice 4002 "Aperto altrove". Cartello "Sei entrato da un altro schermo" + tasto "Riprendi qui". Commit 679e8ec.
  - Limite noto: Safari e app Home di iOS hanno archivi separati: restano due persone fino a #459.
  - Due 3D insieme crashano Chromium headless: la seconda scheda usa /lite.
  - Whyed: "Ogni volta mi chiedi di fare questo comando ti do il permesso di farlo perche' non esiste che ogni volta devo farlo io segnatelo" → PERMESSO PERMANENTE: riavvio 4600 lo fa Claude (script E:\Dev\WhyOffice-prova\avvia-4600-nuovo.ps1). Segnato in memoria feedback-riavvio-4600-lo-faccio-io.md. Fatto.
  - Whyed: "Sembra tutto bene vedo spryslot ... e io WhyEd e la cosa dei token la percentuale". Spryslot NON e' l'agente: e' il nome di uno dei suoi schermi (risposta dell'agente: "Spryslot non sono io... e' uno dei tuoi schermi"). Chiudere con #459: WhyEd ovunque.
  - Stato: #455 FATTO. #459 da fare (OAuth Google, collegare sub all'account esistente).

## WhyAlexa (Alexa / ponte Echo-PC)
- [428ce524, 2026-11-04] Whyed: "alexa chiedi a alexa che ore sono sul computer". Risposta: "Sul computer sono le 18:35."
  - Stato: solo test vocale. Il progetto (E:\Dev\WhyAlexa-anima) e' in lavorazione (memoria progetto-whyalexa-cervello-03-11).
  - Limite gia' noto: Alexa+ non si zittisce (memoria feedback-dire-subito-limiti-e-voce-edge-test, 04/11). Test vocali con edge-tts, mai Elsa (deduzione dalla memoria).

## WhyResearch (ricerca larga)
- [3b273a9d, 2026-10-21] Whyed: "ho anche creato whyreaserch e tanti altri non e' bastato fa sempre cose che mi deludono ora fai del tuo meglio mi raccomando".
  - Il nome e' scritto male nella frase originale (whyreaserch). Intendere WhyResearch.
  - Skill whyresearch installata (bozza Haiku). Skill whyed-ricerca-prima installata (55 righe, non 40 come da piano: da verificare).
  - Discrepanza da chiedere: memoria 03/10 e 11/10 su `codex queue` non concordano con la skill.

## WhyConsciousness
- [3b273a9d, 2026-10-21] Skill whyconsciousness installata (bozza Haiku). Bozza mail verso WhyConsciousness/Faggin NON inviata (regola: nessun invio senza OK).

## WhyCremisi (progetto, con agente di ricerca mercato)
- [3b3ca6c2, 2026-10-11] Il CV dice: "WhyCremisi, WhyLocalLM con il video, server MCP, dirigo gli agenti" (nel form Yakkyo, lingua da CV).
- [3b273a9d, 2026-10-21] Skill whycremisi installata (bozza Haiku). Memoria strategia mercato (whycremisi-strategia-mercato-why-agenti) collegata.
- Discrepanze da chiedere: nessuna specifica nel batch oltre al nome.

## WhyCode
- [3b273a9d, 2026-10-21] Skill whycode installata (bozza Haiku). Discrepanza: branch comprensione-wip-2026-10-20 ha 2 commit (3ca3b36, e126faf) e modifiche non committate. Da verificare prima di usare la skill.

## WhyOcto
- [3b273a9d, 2026-10-21] Skill whyocto installata (bozza Haiku). Canale tra Whyed, Claude e Codex (memoria whyocto-mai-abbandonare, non letta in questo batch).

## WhyMail (mail e CV)
- [3b273a9d, 2026-10-21] Skill whymail installata (bozza Haiku).
- [3b3ca6c2, 2026-10-11] Cartella CV: "CV WhyMail" (Desktop\08 DOCUMENTI\CV WhyMail\Curriculum Edoardo Porcu - Ottobre 2026 (versione ATS).pdf). Nome cartella: WhyMail. Il CV e' stato caricato sul form Yakkyo.

## WhyPost (progetto, non agente)
- [42d50a7f, 2026-09-03] Scelto come progetto da mostrare nel video per Autostep (candidatura). Tutto su GitHub.
- Non e' un agente Why. Non ha scheda.

## WhyMemoria (memoria di Claude, skill e hook)
- [3b273a9d, 2026-10-21/22] Skill whymemoria scritta da Claude (livelli: CLAUDE.md corta, hook avvio, MEMORY.md indice, file memory, indice-archivio, STATO.md, lavori.json, protesi).
- Hook installati: avvio.cjs (SessionStart: regole + STATO + lista ORA), risveglio-agenti.cjs (SubagentStart: per whymotion, vally, whyrig, mixy, designo, why*).
- Whyed: "ancora all'inizio di ogni sessione non fa come programmato".
- Correzione 22/10 00:15 (Whyed): "eh ok vedo che sta andando ancora peggio richiamando skill e cose che non doveva fare...". Causa: avvio.cjs spingeva le sessioni a muoversi da sole ("carica la skill prima di partire", "DA FARE ORA"). Fix: skill solo se il lavoro e' di quel dominio; lista e STATO = sfondo, non ordini (backup .bak-2210c).
- Stato: fatto e provato su input finti. Prova vera: la prossima sessione reale. Whyed il 22/10 00:42: "tutto perfetto?" → risposta: non ancora provato su sessione vera.
- Analisi delusioni: 869 messaggi sospetti → 383 delusioni vere in 127 sessioni (verificate da Claude, 34 citazioni parafrasate). File in E:\Lavori\ANALISI-MEMORIA\risultati\r01..r15.json. Stato: fase 1 chiusa. Ciclo 2 proposto, da fare in sessione nuova (prompt in E:\Lavori\AVVIO-MEMORIA-PERFETTA.md).

## Agenti Why esistenti elencati in 3b273a9d (agents in ~/.claude/agents)
- whymotion, vally, whyrig, mixy, designo: tutti model opus; i primi quattro con frontmatter tools. Hook SubagentStart li risveglia con AVVIO-AGENTI.md.
- Discrepanza: CLAUDE.md dice "Opus orchestra"; nota 07/10 dice Haiku anche 30+ in parallelo. Nessuna regola nuova in questo batch.

## vally / valorant-vally
- [3b273a9d, 2026-10-21] Agente vally in lista agenti Why (hook). Skill valorant-vally installata (bozza Haiku).
- [38fade9c, 2026-08-27] Valorant ottimizzazione (nessun nome agente). Whyed: "stp epr fare unapartita a valorant quindi libgera tutto e anche veloce ma molto e non ciudere discord e neanche valorant". RAM libera 3.111 MB → 4.089 MB su 8.147. Valorant a priorita' Alta, piano Prestazioni elevate. Discord, Valorant, RiotClient, Vanguard restano vivi.

## whyrig / pc-whyrig
- [3b273a9d, 2026-10-21] Agente whyrig in lista. Skill pc-whyrig installata (bozza Haiku).
- [38fade9c, 2026-08-27] Pulizia PC per Valorant (i3-3220: CPU/disco piu' della RAM). Epic chiuso, servizi pesanti gia' fermi. Blocco su Defender: tolto, non toccato.

## mixy / audio-mixy
- [3b273a9d, 2026-10-21] Agente mixy in lista. Skill audio-mixy installata (bozza Haiku).

## designo
- [3880cc60, 2026-10-14] Whyed chiede "skill giuste whymotion e designo con taste skill e impeccable".
- [3b273a9d, 2026-10-21] Agente designo in lista (model opus). Skill designo installata (bozza Haiku).

## WhyOpencode / opencode-cervello
- [3b273a9d, 2026-10-21] Skill opencode-cervello installata (bozza Haiku). Discrepanza: nessuna segnalata.

## why-agente-locale (Hermes)
- [3b273a9d, 2026-10-21] Agente locale Why: Hermes, Bionic, LM Studio, WhyLocalLM su porta 1235 (C:/Users/[utente]\AI-LOCALE, E:\Dev\WhyLocalLM). Skill why-agente-locale installata (bozza Haiku).

## iwhy
- [3b273a9d, 2026-10-21] Skill iwhy installata (bozza Haiku). Nessuna discrepanza annotata.

## whyed-lavori / whyed (hub)
- [3b273a9d, 2026-10-21] Skill hub whyed (mappa progetto→skill→agente) e whyed-lavori (segna.js, STATO.md) scritte da Claude e installate.
- [3b273a9d] Lista lavori E:\Lavori\dati\lavori.json: 735 voci. Max 3 in ORA. Modificare solo con `node E:\Lavori\segna.js`.

## whycremisi-design / minecraft-moscawhy / aphi-godot
- [3b273a9d, 2026-10-22] Bozze minecraft-moscawhy e aphi-godot: cartelle VUOTE, mai scritte. Da rifare. Stato: DA FARE.

## WhyObliter
- [3b273a9d, 2026-10-21] RISULTATI.md dice 13 test, memoria 16 (discrepanza da verificare).

## Regole di Whyed valide per tutti gli agenti (ricorrenti nel batch)
- Italiano, frasi corte, niente trattini lunghi (dislessia e ADHD).
- Mai "hai ragione".
- Nessun invio, pubblicazione o merge senza il suo OK.
- Chiavi in E:\Chiavi, mai chiederle.
- Mai saturare la RAM (fermarsi sotto 3 GB liberi).
- Max 3 in ORA. Una sessione = un lavoro, max 40 minuti.
- Mai scritte giapponesi. Suffisso Why. Nomi Why sempre con W maiuscola.
- Tenere tutto: non cancellare memorie.
- Dettato: Waymotion = WhyMotion, Ymail = WhyMail, Waycremisi = WhyCremisi. Leggerli senza chiedere.
- Whyed: "fare MENO o ALTRO di quanto chiesto" e' un errore (rilevato in 383 casi, 22/10). Rileggere la richiesta prima di agire.

## ALTRI AGENTI CHE NON ESISTONO
- WhyDama / Dama: NON presente in questo batch (esiste in altri batch, es. aad33de3, 01/11).
- WhyCommercialista: NON presente in questo batch.
- WhyMicroeconomy / WhyMacroeconomy: NON presenti in questo batch (esistono come idea in altre sessioni: 21/10, 30/10).
- WhyCam: nessuna occorrenza nel batch.
- WhyLive: nessuna occorrenza nel batch.
- WhyChat / WhyJarv / WhyFinance / WhyBot / WhyCasino / WhyZen / WhyPortfolio / WhyProtesi / WhyTV / WhyTeam: nessuna occorrenza nel batch. Nota: "protesi" esiste come sistema di ascolto (E:\Lavori\protesi, registro.js, guardiano.js, rianalisi.js), non come agente.
- WhyPost: progetto GitHub, non agente.
- Guardiano token: [RIMOSSO] di WhyOffice, non agente.
- Sentinella: componente di WhyLocalLM (f28), non agente separato.
- Avvio / risveglio agenti: hook Claude Code (avvio.cjs, risveglio-agenti.cjs), non agenti.

## COPERTURA
- 3880cc60_2026-10-14.md: 3711 righe. Letto nella sessione precedente (riassunto). Ultima riga: "No response requested."
- 388ad90d_2026-10-02.md: 50 righe. Letto. Ultima: "L'ufficio vero (4600) ora e' in italiano e ha il guardiano..."
- 38fade9c_2026-08-27.md: 10 righe. Letto. Ultima: "Fatto, puoi giocare. Cosa e' cambiato"
- 3b273a9d_2026-10-21.md: 414 righe. Letto nella sessione precedente (riassunto). Ultima: "No, non e' perfetto. Provato:"
- 3b3ca6c2_2026-10-11.md: 176 righe. Letto. Ultima: "Si', e' andato tutto a buon fine. Il sito ha scritto"
- 3c094773_2026-10-02.md: 300 righe. Letto. Ultima: "Spryslot non sono io. Il server di prova"
- 41ef53ae_2026-09-02.md: 25 righe. Letto. Ultima: "Si', e' a posto. Cosa e' cambiato davvero"
- 428ce524_2026-11-04.md: 7 righe. Letto per intero. Ultima: "Sul computer sono le 18:35."
- 42d50a7f_2026-09-03.md: 138 righe. Letto. Ultima: "You've hit your session limit, resets 5:40pm" (sessione interrotta dal limite, lavoro non chiuso)
- 4317000a_2026-10-01.md: 33 righe. Letto per intero. Ultima: JSON del giudizio ("criteri", "ok":true)

Nota: in questa sessione ho ricontrollato con grep le citazioni chiave (tutte presenti nei file, solo accenti diversi) e ho corretto la riga su Spryslot. I file grandi (3880cc60, 3b273a9d) non sono stati riletti per intero in questa sessione.
