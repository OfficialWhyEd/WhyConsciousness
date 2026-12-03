# STUDIO CLAUDE PROFONDO

Distillazione completa di tutte le sessioni Claude di Whyed (Edoardo Porcu).
Data dello studio: 17/10/2026.

## Fonti e metodo

- Archivio attuale: `E:\Dev\WhyConsciousness\MATERIALE\TRACCE-CLAUDE-CODE` (391 sessioni, 90.808 eventi, da metà agosto al 16/10/2026).
- Archivio vecchio PC: `TRACCE-CLAUDE-VECCHIE` (50 cartelle ma solo 19 con contenuto vero, 15.297 eventi).
- Archivio Mac: `TRACCE-MAC` (635 sessioni, da maggio a luglio 2026 più una di settembre).
- Configurazione: `C:/Users/[utente]\.claude` (CLAUDE.md con 2 backup, agents, commands, plans, settings.json, hook, cartella memoria con 349 file) e la copia del Mac in `E:\Cervello\1 DAL MAC`.
- Metodo: conteggi deterministici sul jsonl con script Python nuovi (`analisi-pc-attuale.py`, `analisi-agent.py`, `analisi-vecchie-mac.py`, `analisi-mac-pattern.py`); campione stocastico con seed dichiarato 42, 25 sessioni per era estratte con `random.Random(42)` e lette una per una; 12 casi di studio mirati (6 WhyMotion, 6 System One). Ore in ora locale di Whyed (+2 sul fuso dei file); i giorni sono raggruppati in UTC.
- I numeri completi stanno in `E:\Dev\WhyConsciousness\MATERIALE\STUDI\dati-claude.json`.
- Convenzione: FATTO = contato o letto direttamente nei file; LETTURA = interpretazione.

---

## 1. Numeri generali

Il quadro in una frase: tre archivi, tre ere. Mac (maggio-luglio): poche sessioni, lunghe e discorsive. Vecchio PC (pre-reinstallazione): l'ecosistema matura e si rompe. PC attuale (metà agosto-ottobre): sessioni corte, tantissime, con l'esplosione a ottobre.

### PC attuale (15/08/2026 al 16/10/2026)

- 391 sessioni, 90.808 eventi.
- 2.364 prompt di Whyed, 18.219 pensieri di Claude, 9.676 risposte, 260 compattazioni, 174 errori registrati.
- Testo: 10,16 milioni di caratteri di pensieri (media 558 per pensiero, massimo 80.907), 3,37 milioni di risposte, 0,93 milioni di prompt.
- Sessioni per mese: agosto 50, settembre 92, ottobre 234. Più 15 cartelle "0000-00" senza data, quasi tutte vuote.
- Modelli (eventi): opus-5 28.796, opus-5-5 25.926, sonnet-5-5 3.204, sonnet-5 7, sintetici 197. Tempi: opus-5 domina agosto e settembre; opus-5-5 entra il 22/09 (primo evento 22/09 19:10 UTC, sessione logical-brewing-petal); sonnet-5-5 entra il 01/10 (primo evento 01/10 07:47 UTC), sono i turni di costruzione del metodo a fasi.
- Orari: il 32% delle domande arriva tra le 23 e le 05. Picchi alle 15-16 e alle 23.
- Giorni: giovedì 609 domande, martedì 450, mercoledì 451, lunedì 19 (LETTURA: il lunedì è giorno di pausa).
- Parole più frequenti nelle domande: video 684, prima 526, solo 506, quello 457; poi whyed 360, bene 342, motion 315, claude 292, codex 282, voce 238, hyperframes 185, opus 175.
- Strumenti più usati: Bash 13.433, PowerShell 3.705, Read 2.961, browser Chrome 2.368, Write 1.330, Edit 934, javascript_tool 543, SendUserFile 424 (i file mandati a Whyed per il giudizio), AskUserQuestion 329, WebSearch 307, ToolSearch 565, SendMessage 185, Agent 161 (i subagenti), Skill 78.
- Sessioni più pesanti per pensieri: ethereal-sprouting-elephant 647 pensieri (29/09), buzzing-launching-quokka 502 (23/09), clever-cooking-turtle 496 (12/09), hashed-spinning-puffin 410 (01/10), serialized-roaming-shell 376 (15/10). Record di compattazioni in una sola sessione: 32.
- Il pensiero di Claude è quasi tutto in inglese: italiano solo al 9,2%. I marcatori più frequenti: "i'll" 9.902, "i should" 6.912, "i need" 5.409, "actually" 4.118, "instead" 3.086, "wait" 1.158, "the user" 1.537, "honest" 836, "i was wrong" 7.
- Errori registrati: 174 in totale (116 a settembre, 44 a ottobre, 14 ad agosto). LETTURA: è un minimo, gli errori veri emergono dentro i risultati dei comandi.

### Vecchio PC (prima della reinstallazione)

- 50 cartelle, ma solo 19 contengono qualcosa: 343 prompt, 15.297 eventi.
- Modelli: opus-5 6.933 eventi, opus-5-5 2.413.
- Durata: le sessioni restavano aperte in media 14,5 ore (massimo 59,3). Oggi si chiudono e si riaprono.
- 31 cartelle su 50 sono gusci vuoti: solo intestazione o una compattazione. L'indice delle vecchie conta 51 voci: la sessione `corpus_0000-00-00_sessione_77561315` e' duplicata alle posizioni 35-36.
- Nota: l'intestazione di `TRACCE.jsonl` lasciava aperto il "19 contro 51". Risolto: 19 cartelle con contenuto, 31 vuote, totale 50.

### Mac (maggio-luglio 2026)

- 635 sessioni, 4.328 turni di Edoardo, 11.988 risposte di Claude, 16,9 milioni di caratteri totali.
- Mesi: maggio 357 sessioni, giugno 65, luglio 212, settembre 1.
- Progetti: whyemugba-server 254, WhyMail 151, home 149, altri 34.
- I turni di Edoardo sono lunghi: media 2.933 caratteri, il 32,1% sopra i 1.000 (metodo: conteggio caratteri per turno su index.json; ricalcoli alternativi danno medie 3.099-3.456 e quote 34-40%). Sul PC attuale il turno mediano è 109 caratteri e il 15,1% sta sotto i 30 (ricalcolo alternativo: 14,5%). LETTURA: Whyed ha smesso di scrivere temi e ha cominciato a dare comandi; il contesto ora vive nei file, non nel messaggio.
- Temi ricorrenti nel Mac: correzione 73 sessioni, agenti 321, video/motion 93, memoria 74, urgenza 82, token 53, "clack" (il suo agente di allora) 19, Apple come metro già presente.

---

## 2. Come Whyed usa Claude: tecniche e pattern

Conteggi dove ci sono. Ogni punto ha la prova.

1. **Le regole viaggiano con il modello.** CLAUDE.md riscritto il 01/10 ("pochi principi, il resto è giudizio mio; liberati da tutti i pesi"), i backup restano. Ogni lezione importante finisce in un file nella cartella memoria: oggi sono 349 file. Prova: `regole-whyed-14-10.md`, `MEMORY.md`, `profilo-cognitivo-whyed.md`, `preferenze-lavoro-whyed.md`, `principio-operativo-whyed.md`.

2. **Una lista sola come stato condiviso.** `E:\Lavori` con segna.js: cerca, salva, segna fatto. Massimo 3 voci in DA FARE ORA. Voci citate nei casi: 399 (video lyrics salvato a metà) e 583 (video System One). Il comando segna.js compare in decine di sessioni.

3. **Il metodo a fasi: OPUS apre, SONNET costruisce, HAIKU cercano, OPUS chiude.** Nato nel caso System One e scritto in memoria il 14/10 su richiesta esplicita: "salva queste regole... queste saranno la fondamenta di tutto, anche il processo opus poi sonnet haiku". Prova: bright-riding-cherny 14/10; `regole-whyed-14-10.md`; whymotion.md attuale.

4. **La prova che i ruoli erano reali.** In quizzical-moseying-tulip (13/10) Sonnet risponde: "la regia va a Opus, e io sono Sonnet. Non posso cambiare modello da qui: scrivi /model". Da ottobre sonnet-5-5 registra 3.204 eventi: i turni di costruzione sono suoi.

5. **Sciami di Haiku per il lavoro meccanico.** 161 chiamate al tool Agent in 38 sessioni. Top: ethereal-sprouting-elephant 25, rosy-skipping-lemon 23, crystalline-moseying-pelican 23, bright-riding-cherny 10. Nel caso System One: sciame di 10 Haiku per cercare strumenti, 4 in parallelo per una scena, 28 illustrazioni vere raccolte dalle guide Apple. Regola di Claude: "Haiku fa il lavoro meccanico, come scaricare e misurare, e mi risponde in 5 righe".

6. **Skill caricate prima di partire.** 78 chiamate Skill e 565 ToolSearch nell'archivio attuale. Il metodo le cita per nome: brainstorming, writing-plans, verification-before-completion, impeccable, taste, hyperframes.

7. **Verifica prima di dire "fatto".** "Prima di mandarti un atto lo controllo sempre a 4 fotogrammi al secondo" (salvato in memoria il 14/10, file `feedback-atto1-troppo-apple-metterci-del-nostro.md`). Nel caso lyrics: contact sheet affiancata alla referenza, audio misurato, prova su iPhone 12 e iPad 9 con le foto mandate a Whyed. SendUserFile: 424 file mandati per il giudizio. I test del paper si rifanno e il punteggio si aggiorna: 17 su 22 (77%, prima 67%).

8. **Onestà brutale, anche contro se stessi.** Nel video System One Claude scopre che il 20/30 dell'agente era falso (applicando le regole riga per riga usciva 18) e corregge video e voce: "diciotto giuste su trenta". Con Rizzo Flow avvisa: "i tempi di Rizzo Flow potrebbero non essere giusti... potrebbe sembrare lento non perché ragiona peggio". Poi verifica e chiude: "l'unica differenza è che Rizzo usa un motore suo".

9. **Le correzioni di Whyed diventano regole scritte.** Le regole passano da 10 a 15 a 17 in un giorno (`regole-whyed-14-10.md`). Ammissione di Claude: "le regole le scrivevo, poi nella pratica non le facevo. Ora le faccio". Correzione di metodo di Whyed: "stai cercando di rifare tutto da zero mentre certi punti erano immagini ritoccate".

10. **Referenze vere, scaricate e misurate.** Apple (Haiku misura verde, grigio e spessore delle linee), iPad M4, Bentomotion (REF-011, 108 secondi, dal suo archivio), Marathon (trailer scaricato). Una referenza morta: "il video w7IZBsgi4FY non è più disponibile". Verdetto di Whyed sul risultato: "troppo simile allo spot Apple ma figo comunque... per i prossimi atti fai di più e usa più componenti".

11. **Backup e reversibilità.** whymotion.md ha 7 versioni in 7 giorni. Nel caso MPFB: `PROVENIENZA.md` con hash SHA-256, VirusTotal 0/64 e istruzioni di rollback; "non tocco la cartella delle chiavi".

12. **La quota come risorsa di produzione.** hook.cjs avvisa a 120k, 200k e 300k token di contesto e suggerisce di chiudere e salvare la voce. Nella notte sul video System One (10-11/10, sessione goofy-squishing-moth): "anche il mio credito è quasi finito: 96% della settimana usato"; salvataggi in STATO-CLAUDE.md e "nella voce 583 della lista"; Whyed: "molla tutto, mi sa lo fai tu, ma sti finendo i crediti cazzo".

13. **Turni corti.** Mediana 109 caratteri, il 32% delle domande tra le 23 e le 5. LETTURA: quando regole e file fanno il lavoro, a Whyed basta una riga.

14. **La protesi iWhy.** In `E:\Lavori\protesi\iwhy`: profilo.md (chi è lui), risposte.md, registra.js. Il comando /iwhy risponde come se fosse Whyed. La memoria esterna è il suo vero sistema: serve a non rispiegare mai due volte la stessa cosa.

---

## 3. Scoperte stocastiche (seed 42)

Metodo: 25 sessioni estratte per era con `random.Random(42)` e lette una per una per i pattern; un pattern vale solo se compare in almeno 3 sessioni. Script: `campione-seed42.py` e `pattern-seed42.py`. Elenchi completi in dati-claude.json.

Scoperte:

1. **Il vecchio PC è per metà vuoto.** Nel campione, 16 cartelle su 25 non contengono un solo messaggio: gusci. Esteso: 31 delle 50. Ogni statistica "per cartella" va letta con questa lente.
2. **Anche l'archivio attuale ha gusci**: 2 sessioni su 25 del campione hanno 0 messaggi (le "0000-00-00"). Nell'archivio intero sono 17 (15 datate 0000-00-00, piu' 09/10 e 15/10), tutte vuote.
3. **Sul PC attuale il pattern più forte è l'imprecazione (10 sessioni su 25).** Poi estetica bello/figo/al meglio 9, prova/verifica 8, lode 7, urgenza 7, delega agli agenti per nome 7, token 5, attenzione 5, memoria 4, correzione 3, fammi vedere 3. LETTURA: il tono è diretto e colorito, ma il contenuto dei comandi è tecnico.
4. **La sessione più emotiva del campione: steady-doodling-snowflake (13/10, 24 messaggi).** Qui stanno imprecazioni 15, urgenza 12, lode 9, e un solo messaggio da 27.817 caratteri (incolla un pensiero intero di Claude per farlo rileggere). Tema: il video System One che andava male. LETTURA: quando è deluso non abbandona, raddoppia.
5. **Le altre due ere confermano.** Vecchie: estetica 7/25, delega 7, lode 6, verifica 6, urgenza 6 (su 16 gusci). Mac: prova/verifica 16/25, imprecazioni 9, token 5, lode 5, Apple 3 (con una sessione da 83 menzioni Apple — 20260521_2118_home_34f2dff8 — e una da 39, 20260529_0905; la sessione da 38 è fuori campione). FATTO: "Apple come metro" attraversa tutte e tre le ere.
6. **I turni lunghi del Mac sono morti col Mac.** Nel campione Mac ci sono turni da 4.381, 8.337 e 9.880 caratteri (WhyMail, Open Design). Nel campione attuale il massimo è 27.817, ma è il pensiero di Claude incollato citato al punto 4, non un turno scritto. LETTURA: il sistema a file e regole ha sostituito i mega-messaggi.

Campione PC attuale (25 su 391):

0000-00-00_sessione_e61e1244, 0000-00-00_sessione_ee831c1e, 2026-08-15_sessione_fe035d53, 2026-08-16_sessione_c7bb91a2, 2026-08-22_sessione_92fa5409, 2026-08-23_sessione_89a7237a, 2026-08-27_sessione_00e7a0f0, 2026-08-28_sessione_1f216ace, 2026-09-02_sessione_c3376c5c, 2026-09-15_sessione_1224be34, 2026-09-17_sessione_282df68d, 2026-09-18_sessione_18c5672d, 2026-09-18_sessione_c3a22295, 2026-09-22_sessione_bd10ad49, 2026-09-24_sessione_32250946, 2026-10-01_sessione_cb7d72e0, 2026-10-02_sessione_2aa611c7, 2026-10-02_sessione_6f83c91e, 2026-10-02_sessione_8468a830, 2026-10-02_sessione_be1fe4a2, 2026-10-02_sessione_d46c0784, 2026-10-03_sessione_2ab36d9b, 2026-10-09_sessione_5b038b84, 2026-10-13_steady-doodling-snowflake_4b1f1b51, 2026-10-14_distributed-crafting-knuth_ae2bf655.

Campione vecchio PC (25 su 50):

corpus_0000-00-00_sessione_07edb5f6, corpus_0000-00-00_sessione_13f7792a, corpus_0000-00-00_sessione_25d00d92, corpus_0000-00-00_sessione_302b967b, corpus_0000-00-00_sessione_430ee45a, corpus_0000-00-00_sessione_47579129, corpus_0000-00-00_sessione_5884f976, corpus_0000-00-00_sessione_603f736d, corpus_0000-00-00_sessione_6878721a, corpus_0000-00-00_sessione_6d6da2ef, corpus_0000-00-00_sessione_7b800cb8, corpus_0000-00-00_sessione_94e3ca22, corpus_0000-00-00_sessione_9f156357, corpus_0000-00-00_sessione_dc5389cd, corpus_0000-00-00_sessione_ded8fefd, corpus_0000-00-00_sessione_ed733cc4, corpus_2026-09-15_typed-questing-turtle_b49d54e7, reinst_2026-08-01_rustling-scribbling-shore_25b5de5b, reinst_2026-08-04_sessione_196fe275, vecc_2026-09-22_logical-brewing-petal_224f1068, vecc_2026-09-29_crystalline-moseying-pelican_ac6a4f39, vecc_2026-09-30_crystalline-moseying-pelican_ac6a4f39, vecc_2026-09-30_dynamic-hatching-candle_9132b54f, vecc_2026-10-01_sessione_f0166839, vecc_2026-10-10_sessione_16a50431.

Campione Mac (25 su 635):

20260516_1141_home_17274ff4, 20260516_1141_home_ef3751d7, 20260518_1534_home_0d01b776, 20260521_2118_home_34f2dff8, 20260522_1511_home_31fa96df, [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], 20260529_0905_home_cbead309, [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], 20260605_1315_home_06edb644, 20260607_1220_home_b569c555, [CHIAVE RIMOSSA], 20260610_1659_home_4a1fe986, [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], [CHIAVE RIMOSSA], 20260727_1900_home_230ddd0d.

---

## 4. Caso A: WhyMotion

Cos'è: il marchio video di Whyed. Videoclip, repertorio social, libreria di componenti. Claude è regia e costruzione; Codex orchestra e revisiona; Whyed vota e giudica.

- **30/09, dynamic-hatching-candle.** L'addestramento della voce (2 GB di VRAM). La domanda di Whyed "in base a cosa?" smonta dei test fatti a memoria: lezione sui test veri.
- **01/10, hashed-spinning-puffin.** Scoperta grossa: "HyperFrames ha già 386 pezzi pronti per video (motion blur, grana, scramble, contatori)". Claude li prova davvero e scrive il generatore di `PROVATI.md` (l'elenco si rifà da solo a ogni voto). Whyed ne vota 399: 61 da usare, 137 da adattare, 201 in riserva. Regola: "il voto mette in ordine, non toglie". La Vetrina arriva a 443 video; Claude sistema la pagina che laggava con 443 copertine 3D in memoria. Pagina dei voti provata su iPhone 12, iPad 9 (anche in orizzontale) e PC, con le foto mandate a Whyed il 02/10.
- **01/10, vast-sparking-pelican.** Il paper di metodo riscritto da zero: 133 pagine. I test rifatti: 17 su 22 (77%, erano 67%).
- **01/10, hashed-coalescing-wozniak.** Il video 19 con voce OmniVoice: audio originale non normalizzato, misurato a -14,6 LUFS di media (master con picco -2,4). La voce 399 della lista è salvata qui, a metà sessione, prima del limite di sessione.
- **07/10, crystalline-wobbling-sedgewick.** "Ti ricordi" lyrics: 10 prove da 15 secondi in 10 stili diversi, voto suo e di Codex ("l'ultima volta mi hai deluso molto"). Vincenti: la chat (la canzone come messaggi su un telefono 3D) e "q10 dentro la o". La voce del riferimento era registrata bassa: DeepFilterNet la pulisce da -66 a -90 dB. Qui l'iPad compare solo per il problema del salvataggio video nel rullino. Il metodo a fasi era stato sepolto da un cambio di regole: recuperato e scritto in 4 posti.
- **08-09/10, woolly-fluttering-panda.** Video con Whyed come modello 3D. MPFB 2.0.17 (MakeHuman per Blender): SHA-256 verificato contro l'ufficiale, VirusTotal 0/64, installazione isolata in una cartella del progetto (BLENDER_USER_RESOURCES) senza toccare le preferenze di Blender. "Non tocco la cartella delle chiavi". Il CODEX_HANDOFF consegna la timeline 0-133,8 secondi con la palette in hex. Assets di sistema CC0 da 280 MB verificati col loro hash. Sulle mani e i primi piani decide l'accordo con Codex: MPFB sì o no.

---

## 5. Caso B: System One (video WhyLocalLM)

Cos'è: il video del modello locale di Whyed. Qui nasce il metodo a fasi. Claude dirige (Opus apre, Sonnet costruisce, Haiku cercano, Opus chiude), Codex esegue alla lettera, Whyed guarda e corregge.

- **10/10, cosmic-percolating-parnas** (22 domande). L'arena dei modelli: gare su router, grado Valorant, mira, beat; classifica e sentinella per i modelli nuovi. Kev-4B è il più bravo sul testo: router 87%, grado 29% esatto e 74% vicino. La RAM finisce durante un labirinto di prova.
- **10-11/10, goofy-squishing-moth** (30 domande). Il video passa a Claude. Scoperta: "Codex non stava costruendo: da 20 minuti controllava la sicurezza del pacchetto HyperFrames (hash, firme, VirusTotal) e aveva bruciato 2,7 milioni di token senza fare il video". Regola di Whyed: un solo Codex nella sessione che vedi. L'atto 1 esce verticale: da rifare.
- **13/10, melodic-inventing-mochi.** Ripartenza da AVVIO.md. Arena dei modelli nuovi: StartLux 4B e 9B e Rizzo Flow scaricati e messi in arena (il tempo del router di StartLux-4B risulta falsato: "va rifatto a PC fermo"). Rizzo Flow è un LoRA che gira sul processore sui 2 GB della GTX 1050. Il verdetto sul campo ("StartLux-4B pareggia Kev a Valorant, 29 esatti e 79 vicini contro 74") arriva il 14/10 in cherny. La frase f20 esce storpiata in tutte e 3 le prove: rigenerata a parte senza toccare le altre. Il video arriva a 176 secondi.
- **13/10, quizzical-moseying-tulip.** L'atto 1 "fa male agli occhi": Whyed lo boccia. Sonnet: "la regia va a Opus, e io sono Sonnet: scrivi /model". È il momento in cui i ruoli diventano espliciti.
- **13/10, rosy-skipping-lemon** (23 chiamate ad agenti). Whyed: "prova a ricostruire esattamente cosa voglio, guarda la chat con Sonnet". Da qui nascono le regole. Haiku raccoglie 28 illustrazioni dalle guide Apple e misura verde, grigio e linee. Sciame di 10 Haiku per gli strumenti (GitHub, Hugging Face). Blender: 1 minuto a fotogramma. Whyed: "siamo 43% giornaliero quasi finito e il settimanale in un giorno al 33% un furto". Qui dice anche: "queste saranno la fondamenta di tutto, anche il processo opus poi sonnet haiku".
- **14-15/10, bright-riding-cherny** (45 domande). Il finale. Render a 60 fps, poi motion blur (media di 2 sottoquadri a 30 fps), contact sheet affiancata al video 22. Il video finale: 3:19, 29,3 MB, voce di 174,9 secondi in 31 frasi (RAM libera 13,7-14,8 GB, un solo processo pesante alla volta; la voce nuova arriva "a 3 prese su 8"). Il 20/30 falso diventa 18/30 in video e voce. Le regole passano da 10 a 15 a 17 in un giorno: Whyed, "sono circa 17 regole le hai lette?"; Claude, "le 17 regole le ho rilette solo adesso". Salvataggi in STATO-CLAUDE.md e voce 583 ("in DA FARE ORA"). Whyed concede "questo 4% settimanale rimanente".

---

## 6. L'evoluzione di .claude e delle regole

**Era Mac.** Agenti propri (clack), graphify, SecondBrain. Apple era già il metro (83 menzioni in una sola sessione, 34f2dff8).

**CLAUDE.md.** Riscritto il 01/10 insieme a Whyed: da versione lunga a 5 principi (lui pensa a COSA; prima si guarda cosa esiste; parlargli semplice; la lista è una sola; le skill si usano). Le versioni vecchie restano come backup (`CLAUDE.md.bak-0110` e `.bak-0710-haiku`).

**whymotion.md, 7 versioni in 7 giorni (diff esatto in dati-claude.json):**

- v1 componenti (07/10 16:43, 121 righe): elenco componenti, manuale 11, Blender.
- v2 asticella (07/10 17:32): nasce LEGGIMI.md come ingresso unico e l'asticella di qualità.
- v3 opus-sonnet (07/10 22:53): METODO Opus, poi Sonnet, poi Opus.
- v4 haiku (07/10 23:04, 129 righe): nella notte entra Haiku come cercatore (fino a 30+ in parallelo).
- v5 scheda (13/10 14:00, 142 righe): sezione di raffinamento di Codex eliminata; METODO aggiornato a Opus, Sonnet, Haiku, Opus; "voce pulita"; manuale 17.
- v6 pratica (14/10 01:12, 143 righe): OBBLIGHI PRATICI (15 regole) e RICERCA-ELEMENTI.md.
- v7 attuale (14/10 01:15, 154 righe): FONDAMENTA. OPUS apre, SONNET costruisce, HAIKU cercano, OPUS chiude.

**La memoria.** 349 file in `projects\C--Users-Whyed\memory`. Filone voce 583: salvata l'11/10 in goofy, ripresa il 14/10 in cherny. Caso nuovo possibile: `2026-10-15_serialized-roaming-shell` (32 compattazioni, record; lavoro audio Ableton con 7 occorrenze di "picco 0"). Indice `MEMORY.md` con le righe rosse: FONDAMENTA, VIDEO VELOCE UNA LINEA, METODO OPUS SONNET HAIKU OPUS, BRIEF = SI FA, ORDINE 01/10, MAI SCRITTE GIAPPONESI. `regole-whyed-14-10.md`: le 17 regole. `profilo-cognitivo-whyed.md`: dal referto (mai pubblicarlo). `preferenze-lavoro-whyed.md`: "esegui tu tutti i comandi, io non devo fare nulla"; automatizzare raggruppando, non ripetendo. `principio-operativo-whyed.md`: autosufficienza senza bruciare le relazioni, "snowball".

**Hooks e comandi.** settings.json con registro.js (traccia le sessioni), `contesto\hook.cjs` (soglie 120k, 200k, 300k token, più una quarta a 400.000), coucou. Comando `/iwhy` (profilo.md + risposte.md + registra.js). Plans: buzzing-launching-quokka (piano onesto del 24/09), serialized-roaming-shell, transient-nibbling-cherny. LAVORI.md.

---

## 7. Il metodo di lavoro completo, ricostruito

1. Whyed decide COSA, Claude fa tutto il resto. Nessun passaggio manuale per lui. Prova: `preferenze-lavoro-whyed.md`.
2. Prima si guarda cosa esiste: registry, pezzi già provati, referenze scaricate e misurate. Solo dopo si costruisce.
3. Una lista sola (`E:\Lavori`) come stato condiviso. segna.js scrive; Whyed decide le priorità; 3 voci in DA FARE ORA.
4. Il processo a fasi è la scoperta del periodo: Opus interpreta e apre, Sonnet costruisce, Haiku cercano e misurano, Opus chiude. Nato nel caso System One, scritto in memoria il 14/10.
5. Il contesto vive nei file, non nei messaggi: turno mediano 109 caratteri; AVVIO.md e STATO-CLAUDE.md per ripartire; la voce salvata in lista a metà lavoro.
6. Verifica sempre prima di consegnare: fotogrammi a 4 al secondo, contact sheet accanto alla referenza, audio e voce misurati, prove su iPhone e iPad, foto mandate.
7. Onestà totale: i dati falsi si correggono (20/30 diventa 18/30), i limiti si dichiarano (Rizzo Flow sul processore), gli errori si ammettono ("le regole le scrivevo, poi non le facevo").
8. La quota è una risorsa: Haiku per il meccanico, Sonnet per costruire, Opus per regia e rifinitura; avvisi di contesto; salvataggi prima del blocco; sessioni notturne.
9. Tutto reversibile: versioni numerate, backup, PROVENIENZA.md con hash e rollback.
10. La parola finale è sempre di Whyed: vota i componenti, vota gli stili, boccia ("fa male agli occhi") e il video si rifà.

---

## 8. Limiti e punti deboli

- 31 cartelle su 50 del vecchio PC sono vuote; 15 sessioni dell'archivio attuale non hanno data.
- Nel campione attuale 2 su 25 sono gusci; nel campione vecchie 16 su 25 (64%).
- I prompt contati includono anche blocchi automatici e incollaggi: caso estremo, un "messaggio di Whyed" da 27.817 caratteri che in realtà è un pensiero di Claude incollato.
- I pensieri sono in inglese al 90,8%: la parte interna del ragionamento è standardizzata, non personale. Non esiste un diario italiano del modello.
- Mojibake nei log (caratteri corrotti tipo "perch"): le citazioni per il paper vanno riverificate sui file originali, non sui report.
- La durata delle vecchie sessioni è la distanza tra primo e ultimo evento, non il tempo di lavoro reale.
- Le sessioni cloud (claude.ai/code) non sono in locale: l'archivio copre solo Claude Code.
- Dati sensibili: nei transcript ci sono il referto cognitivo, percorsi, contatti, foto personali. Da maneggiare con cura e non pubblicare.
- Non trovato: archivio delle sessioni cloud; il contenuto delle 31 cartelle vuote; le sessioni Mac di agosto (mai esistite: agosto è lavorato sul PC).
- Alcune intestazioni di indice dichiarano date parziali: fidarsi dei file, non delle intestazioni.

---

## In una riga

Tre archivi (Mac 635, vecchio PC 50, PC attuale 391: 1.076 cartelle in totale), quattro mesi di lavoro, e un metodo che si è scritto da solo mentre lavorava: regole nei file, una lista sola, Opus che apre e chiude, Sonnet che costruisce, Haiku che cercano, e la parola finale sempre a Whyed.

---

Studio verificato da un secondo lettore indipendente il 17/10/2026: circa il 93% delle affermazioni confermato, le correzioni sono già dentro questo testo. Dettagli e prove in `VERIFICA-CLAUDE.md`.
