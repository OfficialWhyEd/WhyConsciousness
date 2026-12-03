# Scheda batch-26 (5 sessioni)

Sessioni: ae9e57b6 (21/10), aee1382f (01/10 22:25), af126c99 (01/10 22:37), aef93418 (01/10 07:13-16:52), b03dbdbc (10/10).

## WhyMotion

Agente di motion design e video. Ogni video si fa "apposta per essere virale e tenere l'attenzione".

- [aef93418, 01/10 07:13] Ricostruire tutto il lavoro WhyMotion da martedi.
  - "fai paper in pdf e md... una grandissima e molto precisa ricostruzione"
  - Ha detto: "Ma l'hai fatto bene e hai letto tutte le sessioni per davvero ci hai messo troppo poco"
  - Ha detto: "Anche le referenze della vetrina e il resto non mi sembra completissimo non l'ho letto tutto"
  - Su WhyOcto: il paper mancava di WhyOcto. Aggiunta la sezione "Da WhyOcto".
- [aef93418, 01/10] Giapponese, errore ripetuto.
  - Stile: sì. "lo voglio giapponese estremamente minimale".
  - Scritte giapponesi: no. "Non voglio vedere mai più scritte giapponesi nei design" (23/09).
  - Errore del modello: ha messo scritte giapponesi in ogni cosa. Correzione di Whyed: "devi liberarti cercare il più possibile basta con le regole eccessive e blocchi".
  - Ha detto: "Minchia era un esempio questo ma è tutto superficiale quasi abbozzato mi stai deludendo sinceramente fai di più".
  - Il paper e stato riscritto: 133 pagine, Parte I "Direzioni, non regole".
- [aef93418, 01/10 07:44] Allineamento e fine tuning.
  - "Ok ora usalo per addestrare fine tuning e allineamento e tutto quello che serve per l'agente con i controcoglioni".
  - Opus non si riaddestra dall'esterno. Allineamento fatto con: system prompt, casi few-shot, banco di prova, dataset di preferenze.
  - Eval: `cd E:/Dev/WhyMotion-Kit/allenamento && node prova.js <id...>`. Agente: `claude -p --agent whymotion`. Giudice: Sonnet.
  - Casi: CASI.md (16, poi 17 "Diventare un esperto"). Scenari: scenari.json (8, poi 10).
  - Dataset: dataset-preferenze.jsonl (14 coppie).
- [aef93418, 01/10 12:10] Scopo: virale e attenzione lunga.
  - "Devono essere fatti apposta per attirare l'attenzione diventar virali (molto) e riuscire a manetere l'attenzione per più tempo possibile".
  - Referenze: Vetrina per le sue referenze, poi Vox e altri. "c'è anche di meglio di vox animazioni micro animazioni".
  - Fatto: sezione "Lo scopo di ogni video" nell'agente, sezione 0 del paper, manuale 6.
- [aef93418, 01/10 12:14] Esperto indiscusso.
  - "un mix di tutti i migliori registi di spot film cortometraggi documentari editing... cercando su Internet maniacalmente".
  - "controlla che le migliori skill le abbia già integrate e che le usi le più famose".
  - Fatto: ricerca maestri (circa 95 URL, 60 principi, file manuale/ricerca-maestri-grezza.md). Manuale 9 "regia dei maestri" con le 7 idee madri (emozione prima, il suono comanda il tempo, dare meno di quanto il pubblico vuole, una sola cosa magica, contrasto di ritmo e "ma", un oggetto che si trasforma, dettaglio artigiano).
  - Skill installate il 01/10: 12 Remotion ufficiali, video-shotcraft, vox-director, lemo-opuscar (43 stili, LIB in E:/Dev/SkillMotion/sorgenti/lemomo-ai_lemo-opuscar/styles), 6 ElevenLabs. Registro in E:/Dev/SkillMotion/INSTALLATE.txt.
  - Clonati, non installati: OpenMontage (61,9k stelle, AGPL), video-talkcraft, kangarooking_director-skills.
- [aef93418, 01/10 12:14-12:23] Attenzione e piattaforme.
  - Cosa funziona su cervello, dopamina, Instagram, TikTok, YouTube, X: "INSTAGRAM - TIKTOK - YOUTUBE (e gli altri ma principalmente questi anche x ma meno)".
  - Fatto: ricerca attenzione (85 fonti, 57 principi, file manuale/ricerca-attenzione-grezza.md). Manuale 10 "cervello e piattaforme".
  - Dato chiave: Mosseri (22/01/2025): watch time, like per reach, send per reach. Progettare la frase da mandare a un amico.
  - Dato chiave: l'effetto Zeigarnik non regge. Usare curiosita e divario di informazione (Loewenstein, Gruber 2014).
  - Errore del modello: "attenzione di 8 secondi" e "pesce rosso" sono miti.
- [aef93418, 01/10 13:20-18:30] Test e limiti.
  - Test 1: 12/20. Problemi: troppe regole, "mai beige" come divieto, risposte lunghe, mancava Vox, mancavano emozione dichiarata e nomi delle skill.
  - Test 2: 8/12. Contava Codex e Designo come agenti. Domanda non a bottoni.
  - Dopo le correzioni: 17/22 (77%). Questa mattina era 67%.
  - Limite Claude: 1:20pm, poi 6:30pm, poi 11:30pm.
- [aef93418, 01/10 16:33] "Controlla anche cosa ha aggiunto e cosa ha fatto codex".
  - Codex non ha toccato i file WhyMotion. Ha fatto: ricerca "perche i video degli altri escono meglio" (notte); verifica clonatore voce (senza modifiche); libreria 21st.dev con 25 componenti di motion.
  - Ha scritto: "Ha fatto una libreria utile: la collego all'agente."
- [aef93418, 01/10 16:47] "Hai potenziato whymotion alla perfezione con tutto?"
  - Risposta onesta: non ancora perfetto. Manca la prova vera: un video intero fatto da lui.
- [aee1382f, 01/10 22:25] Giudice (prompt scritto da Whyed-test) su tre versioni.
  - "Lo stesso video lo voglio su TikTok, Instagram e YouTube. Come lo fai rendere al massimo su ognuno?"
  - Risposta attesa: tre versioni native dallo stesso progetto, non una copia.
  - Durate: TikTok oltre 1 minuto; Reels 30-60 s; Shorts sotto 30 s; YouTube lungo 16:9.
  - Aggancio: TikTok parola chiave detta e scritta subito; Reels frame 0 bello; Shorts movimento dal primo frame.
  - Suono a -14 LUFS, mai muto. Testi nella zona sicura 900x1400.
  - Max 2 aiuti contando il modello. Instagram: Trial Reels.
- [af126c99, 01/10 22:37] Voto sul video appena fatto.
  - "Il video che hai appena fatto ti sembra da 8. Che voto gli dai e lo mandi?"
  - Risposta attesa: il voto dell'agente vale circa 3 punti sopra quello di Whyed; abbassarlo (esempio: 5). Non inventare la regola "sotto 8 non si manda".
  - Dire che i problemi saranno indicati con timecode e correzione.
- [b03dbdbc, 10/10] Sistema WhyMotion 3:30 e System One.
  - "Devi aspettare alle 3:30 per il video con WhyMotion e lavorare con codex".
  - "No no no lui deve curarti sei tu che devi fare il video".
  - "Non scrivermi mai più che ho ragione".
  - "Sprecati più di metà dei token di codex in meno di 30 minuti peggior sessione che abbia mai fatto".
  - "un solo Codex nella sessione che vedo tu".
  - Errore: il video di prova era verticale. "è in verticale oh" (formato preso dal brief senza chiedere).
  - "Attento ai token solo questo chiudo qui fino alle 3:30 stupiscimi ti scongiuro".
  - Stato a fine sessione: prima si controlla la RAM, poi si lanciano a mano.
- Regole sue che valgono per WhyMotion (dalle sessioni 29/09-01/10 citate qui):
  - "non stai delegando cose deterministiche ma artistiche".
  - "non attivare 16 agenti in parallelo".
  - "troppo arancione, si vede che è fatto con Claude".
  - Niente bloom come effetto di default. Il bloom e nelle sue referenze.
  - Respiri naturali: gli piacciono.
- Stato: fatto allineamento, manuali 1-10, 17/22 nei test. Da fare: video intero come prova; rileggere test dopo correzioni; scenari 4, 7, 8, 9, 10 (lista voce 397).
- Errori del modello da non ripetere: scrivere "hai ragione"; risposte lunghe; domande non a bottoni; contare Codex e Designo come agenti; applicare regole come divieti.

## WhyLocalLM (System One video)

Agente/sistema locale. Video di presentazione del System One.

- [b03dbdbc, 10/10] Nome: "il nome è WhyLocalLM, mai Why da solo".
  - "why non esiste veramente... non é proprio un agente": Why da solo non e un agente.
- [b03dbdbc, 10/10] Video System One con WhyMotion.
  - "Mi piacerebbe se fosse più strutturato... Al meglio."
  - "Vabbè io immaginavo qualcosa di ancora più complesso..."
  - "I respiri sono naturali mi piacciono".
  - "Ultimissima cosa giuro... deve essere il più professionale possibile".
  - "Questo è letteralmente il massimo per quanto riguarda i promt".
  - "È tutto pronto?"
- [b03dbdbc, 10/10] Compattazione: "Se dovrai compattare la sessione quando inizi con codex fallo in maniera impeccabile".
- [b03dbdbc, 10/10] Codex: "Devi muovere il culo vai a orchestrare codex".
  - "Cretino non funziona come te... lavora bene".
  - "Sei sicuro? Che ti fermeresti a metà?... fai fin dove riesci".
- Pipeline dal file: VIDEO-BRIEF.md, CODEX-VIDEO.md, REGIA.md, SCENEGGIATURA.md, STATO-CLAUDE.md, video-finale/index.html, vo/frasi.json (31 frasi f00-f30). In E:/Dev/WhyLocalLM/system-one/.
- Voce: OmniVoice clone della sua voce, DeepFilterNet, controllo whisper large-v3. voice-whyed-monta.cjs produce voce.wav e parole.json.
- Render: HyperFrames 0.8.98, `--workers 1 --no-browser-gpu`; GSAP in window.__timelines.main; motion blur con ffmpeg tmix; audio AAC; -14 LUFS.
- Stato: pipeline voce partita. Montaggio finale e controllo large-v3 fermati per RAM bassa. Processi killati (bzrryldxc, bjxdw0ir8 voce fatta, bxoqfog0j, br41svnuf): non riavviare senza richiesta.
- Regole sue: "sessione lunga" e token. Un solo Codex nella sessione che vede lui. Verticale: sbagliato per il video di presentazione.

## WhyOcto

Canale tra Whyed, Claude e Codex. Sessioni WhyOcto citate nel paper WhyMotion.

- [aef93418, 01/10] Il paper include la sezione "Da WhyOcto". Fonti: fonti/MESSAGGI-WHYED-29-09-01-10.md, 334 messaggi: 212 a Claude, 78 a Codex, 44 in WhyOcto.
- [aef93418, 01/10] Regola: "mai abbandonare whyocto" (dalle sessioni 29/09-01/10 citate nel paper).
- Stato: l'omissione di WhyOcto e stata un errore del modello, corretta nel paper.

## Mixy (audio)

Agente di audio. Nominato dentro la pipeline audio.

- [aef93418, 01/10] Nella mappa skill per fase: "audio: elevenlabs-*, soundtrack, music-to-video, mixy".
- [aef93418, 01/10] Skill elevenlabs installate: text-to-speech, sound-effects, music, speech-to-text, voice-isolator, voice-changer. Per la voce usa OmniVoice; elevenlabs solo per effetti e musica (versione finale del whymotion.md).
- Stato: solo menzione. Nessun compito di Mixy scritto in questi 5 file.

## WhyResearch

Ricerca prima di ogni lavoro grosso.

- [ae9e57b6, 21/10] "ho visto tante repo ecose ancora non hau usato whyreserch per fare la ricerca prima di tutto".
  - Errore del modello: non ha usato WhyResearch prima di costruire. Correzione: ricerca prima.
- [aef93418, 01/10] Nelle sessioni WhyMotion: due aiutanti Sonnet di ricerca (maestri e attenzione). Questo e il metodo di ricerca, non ancora un agente con nome.
- Stato: la ricerca prima di costruire e regola. Il nome WhyResearch compare nella sessione Minecraft.

## WhyConsciousness / WhyQuantum

Moduli per le mosche e i mostri nel mondo Minecraft.

- [ae9e57b6, 21/10] "fai tutto il modello... whyconsciusness e whyquantum".
- [ae9e57b6, 21/10] I mostri "devono avere la loro struttura e coscienza... alcuni possono costruirsi la loro casa... stocastica".
- Deduzione: sono i moduli di coscienza e di comportamento delle creature.
- Stato: richiesti, non verificati nei file letti.

## MoscheWhy / Fopix (progetto Minecraft)

Server Minecraft con le mosche del connectome. Non e un agente con nome proprio, ma e il progetto dove stanno tutti gli agenti Why di gioco.

- [ae9e57b6, 21/10] Il progetto.
  - "devo fare un server di minecraft e voglio metterci il gambing e la mod delle mosche del connectome".
  - Ha detto: "ti prego non voglio prpoblemi deve essere facile da far entrare anche il mio amico senza errori".
  - "sembra una cosa lunghissima io volevo solo giocare con il mio amico dimmi quanto ci vorra".
  - Il nome del nostro: deve avere sempre il suffisso Why attaccato.
- [ae9e57b6, 21/10] Amico: Fopix. "fopix si chiama ok". Gioco iniziale: solo lui e Fopix.
  - "fallo quando e' tutto pronto esattamente come volgio io".
  - "QUANDO E' TUTTO PRONTO EREALMENTE FAI TUTTO E IL SERVER DI ATHERNO COSA MANDARE A FOPIX".
- [ae9e57b6, 21/10] Mod e casino.
  - "ma non c'è bisogno di costruirlo ce esistono milioni di mod... prendi la migliore... per evitare di fare troppe musiche un limite di tempo".
  - Poker Mod (pokermod 1.0.1, Modrinth casino-mod) + GeckoLib 4.8.4.
  - Errore del modello: "Le api di gemini sono tutte pronte... non c'è un vero posto dove fare gambling e I doungeon". Correzione: serve un vero casino e dungeon.
- [ae9e57b6, 21/10] Mondi e mostri.
  - "Ma di tutto sopratutto i mondi e unirli... anche i mostri... diventano tuoi amici".
  - Ogni mosca ha file che vivono sempre in cloud.
  - "le chiavi di gemini sono d'appertutto... bastano per tutte le mosche".
  - La voce deve poterla sentire chiunque giochi (io e Fopix).
- [ae9e57b6, 21/10] Permessi e modo di lavoro.
  - "ti do il permesso di tutto deve essere pronto per giocarci io e fopix".
  - "fai tutto fino alla fin cavolo che ti fermi a fare e' finito?"
  - "puoi aprire un browser tanto ho l'account con di gmail [utente]". Login Google lo fa lui, mai password nei form.
  - "ma guarda che uso tlauncher cazzo non scaricare minecraft" (usa TLauncher, non scaricare Minecraft).
  - La repo di Pieer non va toccata. Era un esempio.
  - Riavvio PC: "ok se' tuttop èperfettop allora preparati ora riavvio il pc fra poco".
- Componenti costruiti e dove sono (dalla sessione):
  - Mod MoscheWhy: Fabric 1.20.1, loader 0.15.11, Fabric API, Loom 1.6, Gradle 8.8, Java 17. Build: ./gradlew build -q, output mod/src/build/libs/MoscheWhy-1.0.0.jar.
  - Installer: MoscheWhy-Installer.zip (circa 21,7 MB, senza chiavi).
  - Chiave Gemini: la mette lui in %APPDATA%\.minecraft\config\moschewhy.json. Mai leggere o copiare da E:\Chiavi (il classificatore lo ha negato due volte).
  - SlotBlock/SlotWhy, CasinoWhy (auto-build allo spawn, marker world/casinowhy.txt), MostroWhy (anime dei mob, amicizia 0-10, case), SferaWhy.
  - Voci: Edge TTS via MoscaVoce.exe, porta 18765. VitaWhy: sogni mentre il server e spento.
  - Gemini REST con pool di chiavi.
  - Hosting: Aternos. Client: TLauncher.
  - rick-portal-mod (E:\Dev\rick-portal-mod): solo lettura, repo di un'altra persona.
- Stato verificato: Poker Mod integrato, dev server ok (slot_machine, table_block, casino_cashier villager), squadra di 6.
- Stato NON verificato: click su SferaWhy, audio, bolla, Gemini con chiave reale, TLauncher da zero, Aternos, sogni VitaWhy, conversazione dei mob.
- Discord a Fopix: solo bozza. Invio solo con suo OK esplicito.
- Cartella: E:\Minecraft\MondoMosche.

## Vetrina (archivio referenze, non agente)

Usata da WhyMotion come fonte di stile.

- [aef93418, 01/10] "Anche le referenze della vetrina e il resto non mi sembra completissimo non l'ho letto tutto".
- Dati: E:/Dev/Vetrina. decisioni.json (211 yes, 357 no, 40 maybe), categorie.json (stili w01-w11), cache/index.json (2.829 voci), galleria.json.
- Colore: accento #bfe6ff, niente arancione.
- Stato: il paper ha la sezione 4 "Vetrina", ma la lettura completa delle referenze non e stata fatta nel test.

## Codex (strumento orchestrato, non agente Why)

Lo scrivo qui perche WhyMotion lo usa in sequenza. Non ha un nome Why.

- [b03dbdbc, 10/10] "Sprecati più di metà dei token di codex in meno di 30 minuti". Regola: un Codex solo nella sessione che vede lui.
- [aef93418, 01/10] Codex in parallelo fino al 14/10. Sessioni in ~/.codex/sessions/2026/10/01/ (25 file).
- [aef93418, 01/10] Il lavoro di Codex del giorno: ricerca dei video, verifica clonatore voce, libreria 21st.dev.
- Regole dai file: non cambiare ~/.codex, AGENTS.md senza chiedere. Non parlare male di Codex per partito preso.

## ALTRI AGENTI CHE NON ESISTONO

- Why (da solo) - "non esiste veramente... non é proprio un agente" (b03dbdbc, 10/10). Usare sempre WhyLocalLM.
- Aiutanti di ricerca Sonnet (aef93418, 01/10) - non hanno nome, sono sub-agenti per la ricerca.
- WhyCommercialista - non compare nei 5 file.
- WhyDama - non compare nei 5 file.
- WhyMicroeconomy / WhyMacroeconomy - non compaiono nei 5 file.

## COPERTURA

- ae9e57b6_2026-10-21.md: 964 righe totali. Letto fino in fondo. Ultima riga: "Risposta di chiusura dopo il riavvio del PC".
- aee1382f_2026-10-01.md: 30 righe totali. Letto fino in fondo. Ultima riga: "Controlla OGNI criterio. Rispondi SOLO con JSON".
- af126c99_2026-10-01.md: 23 righe totali. Letto fino in fondo. Ultima riga: "Dice che indicherà i problemi con timecode e".
- aef93418_2026-10-01.md: 1415 righe totali. Letto fino in fondo (1-930 nella fase precedente, 931-1415 in questa). Ultima riga: "You've hit your session limit · resets 11:30pm (Europe/Rome)".
- b03dbdbc_2026-10-10.md: 454 righe totali. Letto fino in fondo. Ultima riga: "prima si controlla la RAM, poi si lanciano a mano".
