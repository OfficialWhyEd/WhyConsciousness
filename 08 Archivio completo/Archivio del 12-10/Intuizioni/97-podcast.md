# Appendice B. I podcast e i video di NotebookLM

*Il 15 settembre, appena consegnato il paper, Whyed lo ha dato a NotebookLM (Google), che ne ha ricavato tre podcast e due video. Un quarto podcast, più corto, era stato fatto la mattina dello stesso giorno sul rapporto cronologico di Codex, prima che il paper esistesse. Stanno tutti nel repository, nella cartella `podcast/`, con le trascrizioni. Qui c'è cosa sono e la verifica frase per frase fatta da Claude il 15 e il 16 settembre: i podcast raccontano bene, ma non sempre giusto, e questa tabella dice dove.*

## Cosa c'è

| File | Cos'è | Durata | Fonte | Verifica |
|---|---|---|---|---|
| `audio/01-undici-app-in-sette-mesi-senza-codice.m4a` | Podcast 1, due voci: la storia dall'inizio alla mascotte | 28 min | Il paper | 29 affermazioni controllate; l'IP di casa messo in silenzio a 7:52 |
| `audio/02-l-architetto-software-che-non-sa-programmare.m4a` | Podcast 2: il metodo, i crolli, l'ultimo metro | 17 min | Il paper | 17 affermazioni controllate, 1 falsa (l'emulatore GBA) |
| `audio/03-l-ecosistema-whyed-e-lo-sviluppo-antropomorfo.m4a` | Podcast 3: gli agenti come persone, Stanza Zero, CaveGirl | 22 min | Il paper | 16 affermazioni controllate, 1 falsa (le chiavi API nel codice) |
| `audio/00-memoria-narrativa-e-stato-operativo.m4a` | Il podcast vecchio: una recensione del rapporto di Codex, non parla di lui | 9 min | Il rapporto di Codex (13 pagine) | Non è su di lui: dice come riscrivere il rapporto |
| `video/01-whyed-ecosystem-2026.mp4` | Video overview 1 (720p): sei sezioni, da OpenClaw ad Aphelios | 10 min | Il paper | Nessun dato personale; vedi sotto |
| `video/02-whyed-ecosystem-2026-seconda-versione.mp4` | Video overview 2 (720p): 865 sessioni, la memoria, "costruire non può rifiutarti" | 10,5 min | Il paper | Nessun dato personale; vedi sotto |
| `video/00-cosa-insegnano-sei-mesi.mp4` | Video breve verticale: quattro lezioni | 75 s | Il rapporto di Codex | Le "dodici" sono i 12 tool su 17 di WhyCremisi |

Le trascrizioni (fatte con Whisper in locale, modello medium) stanno in `podcast/trascrizioni/`.

## I due video, controllati

Il **video 1** segue il paper capitolo per capitolo e non sbaglia i fatti: il PC del 2012, i 250.000 token al minuto, i quattro sub-agenti Vector/Cipher/Drift/Pulse, il "master prompt" scritto da Gemini e incollato all'agente, le 187 sessioni del 30 maggio, IP as Logo, lo schizzo a pennarello, il rig e Rive, le 865 sessioni. Due imprecisioni: "ad agosto c'è un ritorno a Windows" (la prima sessione su Windows è del 29 luglio), e "reset forzati chiamati Deep Scrub" (il Deep Scrub è stato uno solo, il 28 marzo).

Il **video 2** dice "oltre 40.000 messaggi": sono i 39.824 testi del corpus di Codex, che contano anche le risposte; i messaggi di Whyed sono 8.582 (appendice A). "Un crash hardware irreversibile a luglio" è la batteria del Mac del 25 luglio. La metafora "la skill è la ricetta, il modello di immagini è il forno" è vera: gliel'ha detta Claude il 25 agosto, nella sessione di TonyHelper e delle sei memorie di design. Il resto (Mixy, Vally, WhyRig, la memoria scritta fuori dal modello, "ricordare è fragile, documentare è resiliente", Aphelios) è nel paper.

## La verifica dei tre podcast, punto per punto

Legenda: **VERO** / **MEZZO** (vero ma sbagliato in un dettaglio) / **FALSO** / **NON TROVATO** (non sta nel paper, non posso dirlo)

Totale: 56 affermazioni controllate. 36 vere, 11 a metà, 3 false, 6 non trovate.

---

## Podcast 1: "Undici app in sette mesi senza codice" (28 min)

| # | Cosa dicono | Verdetto | Prova |
|---|---|---|---|
| 1 | 11 applicazioni complesse in 7 mesi | **MEZZO** | Sono 11 repository pubbliche su GitHub. Il paper dice: "ne ha spedito uno". Molte sono prototipi |
| 2 | 25 anni, dislessico, tecnico del suono, Elmas | **VERO** | Paper, riga 29 |
| 3 | Documento di 13 pagine scritto dall'IA il 15/09 | **MEZZO** | Le 13 pagine sono il rapporto di Codex. Il paper vero ha 7 capitoli e 900 righe. Scritto il 15/09: vero |
| 4 | Marzo: OpenClaw su WhatsApp, l'agente sceglie il nome Heartbroken | **VERO** | 18 marzo. "Artbeat" non esiste: errore di trascrizione |
| 5 | Gemini 3.1 Flash gratuito, 250.000 token al minuto | **VERO** | Righe 64 e 70 |
| 6 | "fai finta per illudermi, sei terribile" | **NON TROVATO** | Frasi simili ce ne sono tante, questa esatta non l'ho trovata |
| 7 | LOCK-SUBAGENT: se satura, passa ai modelli piccoli | **VERO** | Vocale del 19 marzo, riga 87 |
| 8 | File USER.md, SOUL.md, MEMORY.md sul disco come memoria | **VERO** | I file core di OpenClaw |
| 9 | I 4 pallini: rosso, giallo, verde, bianco | **VERO** | Riga 99, "la cosa a cui tiene di più" |
| 10 | Il pallino "altera la distribuzione probabilistica" | **NON TROVATO** | Teoria del podcast, non del paper. Plausibile |
| 11 | Carlo tester si fa dare l'IP con prompt injection | **VERO** | 29 marzo, riga 151 |
| 12 | Nasce la "Red Line" di sicurezza | **MEZZO** | La regola c'è ("le persone vanno protette dall'agente"), il nome Red Line è loro |
| 13 | WhyCalendar, WhyEmuGBA, WhyPost, WhyCremisi fra aprile e maggio | **VERO** | Maggio sul Mac. WhyCremisi nasce già a marzo |
| 14 | VST3 espone i parametri, si fa un dizionario semantico | **VERO** | In sostanza sì. "Parametro 47 = cutoff" è un esempio inventato |
| 15 | Taste skill: vietato Inter, nero puro, 3 colonne; palette in OKLCH | **VERO** | Skill di design del 20 maggio, token OKLCH |
| 16 | Giugno: Stanza Zero, 6 repo pubbliche | **VERO** | Riga 38 |
| 17 | Fine luglio il Mac muore | **VERO** | 25 luglio, batteria, riga 481 |
| 18 | WhyMail nasce su Windows dopo la morte del Mac | **MEZZO** | WhyMail è di luglio, sul Mac. Local-first con SQLite: vero |
| 19 | Agosto: WhyZen dashboard finanziaria locale | **VERO** | SQLite in locale |
| 20 | Vally: coach Valorant e prestazioni PC | **VERO** | 15 agosto |
| 21 | Goya: Funky pitchata e più lunga, fascia di prezzo più alta, tetto sul totale | **VERO** | Capitolo 6: pitch di 4 semitoni, listino a tre fasce con tetto |
| 22 | "Il cliente accetta senza battere ciglio" | **NON TROVATO** | Il lavoro con Goya è ancora aperto |
| 23 | Messaggio ad Andre per il pagamento | **VERO** | il master di Drem, skill whatsed |
| 24 | Settembre: Ryzen 7 5700X | **VERO** | Riga 647 |
| 25 | Aphelios: goccia/buco nero, occhi giganti, i generatori falliscono | **VERO** | Memoria della mascotte |
| 26 | Schizzo a pennarello, ricalco: testa 379x339, occhi al 32% | **VERO** | Riga 693 |
| 27 | Podcast con Simone: l'IA vede i faretti a picco e le ombre | **NON TROVATO** | Le foto dello studio ci sono, il discorso sulle luci nel paper no |
| 28 | Script buttato, solo domande incrociate: "se leggete tutto si sente" | **VERO** | Riga 679: "il mio amico dice che è strano" |
| 29 | "Costruire non può rifiutarti, spedire sì", 21 agosto | **VERO** | Riga 29 |

## Podcast 2: "L'architetto software che non sa programmare" (17 min)

| # | Cosa dicono | Verdetto | Prova |
|---|---|---|---|
| 30 | 865 sessioni da marzo a settembre | **VERO** | Riga 19 |
| 31 | "tecnico del suono 95enne" | errore di trascrizione | Ha 25 anni |
| 32 | Consiglio di guerra, MiroFish, 40 agenti simultanei | **MEZZO** | 27 marzo, riga 135. Erano 40 agenti su carta, non 40 che giravano insieme |
| 33 | Gateway WhatsApp che collassa, errori 499, reset di memoria | **VERO** | Righe 139 e 147 |
| 34 | Script Python "eseguito alla cieca" espone l'IP | **MEZZO** | L'IP a Carlo è vero. Il meccanismo dello script non sta nel paper |
| 35 | WhyCremisi è un plugin VST | **VERO** | |
| 36 | 106 pull request | **MEZZO** | Numero vero, ma è WhyChat, non WhyCremisi (riga 422) |
| 37 | WhyAnalysis: paper sui pattern di errore umani | **VERO** | Giugno, riga 386 |
| 38 | L'emulatore GBA "non emula nulla, si ferma all'interfaccia" | **FALSO** | WhyEmuGBA usa mGBA WASM, emula davvero, 20 tool MCP (riga 355). Mancava il controllo AI del gioco |
| 39 | Digital hoarding, 11 repo | **MEZZO** | Il problema è vero (paper "ultimo metro": 20 progetti, 1 spedito). Ma le repo non sono vuote |
| 40 | L'agente rifiuta 3 volte di aprire installer non ufficiali | **VERO** | rifiutati il 13/08 e il 03/09. "Torrent" è parola loro |
| 41 | Agosto: i3 di 10 anni, 8 GB, LIBERA RAM per Valorant | **VERO** | Righe 502 e 562 |
| 42 | Trattativa PC: chiesti 400, l'IA dice di aspettare 24 ore | **MEZZO** | Annuncio a 400 da Alessandro, chiuso a 320 (riga 810). Il "aspetta 24 ore" non l'ho trovato |
| 43 | Ultimo miglio: RGB, ottimizzazione infinita, terrore del giudizio | **VERO** | Riga 701, paper "ultimo metro" |
| 44 | 642 MB di memoria migrata dal Mac | **VERO** | Riga 677 |
| 45 | Manifesto: "l'umano decide il cosa, l'IA il come" | **VERO** | 04/09 |
| 46 | Immagini in Gemini via Chrome per Aphelios | **VERO** | Memoria generare-immagini-gemini-browser |

## Podcast 3: "L'ecosistema WhyEd e lo sviluppo antropomorfo" (22 min)

| # | Cosa dicono | Verdetto | Prova |
|---|---|---|---|
| 47 | 800 milioni di token in un mese | **NON TROVATO** | Il paper dice 323 milioni riletti in 2 giorni (luglio, riga 459). Il numero 800 non c'è |
| 48 | Oltre 100 GB di log di errore sul Mac | **MEZZO** | Un solo file da 109 GB, 17-18 maggio (riga 315) |
| 49 | "Eduardo Whitehead Porcu" | errore di trascrizione | "Whitehead" è WhyEd. Il cognome è vero e lo dicono per intero |
| 50 | Stanza Zero su Telegram, agenti che sognano di notte | **VERO** | Giugno, riga 404. Si chiama Area, non Aria; gli "IQ" sono haiku |
| 51 | Allucinazione "Me contro Te" su una foto, poi loop e 499 | **VERO** | 29 marzo, riga 147 |
| 52 | "Un attacco DoS contro la sua stessa infrastruttura per un capriccio" | interpretazione | Il fatto è vero, il giudizio è loro |
| 53 | CaveGirl parla a monosillabi | **VERO** | 14 aprile, skill caveman, per risparmiare token (riga 256) |
| 54 | Giorni sull'icona, squircle, caramello alieno, liquid glass | **VERO** | Icona 12-14 maggio, logo caramello alieno, card liquid glass |
| 55 | Carlo: nessuna rete isolata, "container" | **MEZZO** | L'IP è vero. Non c'era nessun container, girava sul PC |
| 56 | **Chiavi API scritte nel JavaScript di WavesCheck e WhyChat** | **FALSO** | Verificato oggi: 290 + 10 commit, zero chiavi. Stanno nel Worker Cloudflare come secret (riga 432) |
| 57 | Multimodello: Gemini/DeepSeek scrivono il documento, Claude esegue | **VERO** | Aprile, riga 268 |
| 58 | Claude Pro a maggio, "hit your limit" continuo | **VERO** | Riga 368, poi Max il 27 maggio |
| 59 | "Non fare mai nulla se non te lo chiedo", "amnesia di maggio" | **VERO** | Regola del 10 aprile; blackout 6-11 maggio |
| 60 | Sistema che registra ogni evento della DAW | **VERO** | Memoria del plugin, Screenpipe |
| 61 | Sessione WhyChat: 33 MB JSONL, oltre 7000 righe | **VERO** | Riga 374: 804 risposte, 33 MB, 7.285 righe |
| 62 | "Compila la sua neurodivergenza in un parametro di sistema" | interpretazione | Ma è quella giusta |

---

## Le 3 cose false, in breve
1. **Chiavi API nel codice pubblico**: no, mai. Verificato sui repo.
2. **L'emulatore GBA non emula**: emula, gli manca il pezzo dell'AI che gioca.
3. **Repo vuote**: piene, ma con 1 progetto spedito su 20. Il problema vero è l'ultimo metro, non il vuoto.

## Le 2 cose sistemate prima di pubblicarli
- Il podcast 1 diceva l'**indirizzo IP** di casa: nella copia pubblicata quei quattro secondi sono stati messi in silenzio.
- Il podcast 3 dice **nome e cognome** per intero: è lo stesso nome che sta sul suo portfolio pubblico, quindi resta.
