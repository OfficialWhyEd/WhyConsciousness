# STATO WhyConsciousness

Memoria dell agente whyconsciousness. Si legge all inizio, si aggiorna alla fine (FATTO, PROSSIMO, BLOCCATO).
Creato il 18/11/2026 dalla ricognizione WhyLife. Le righe sotto sono copiate dalle fonti, non riscritte: vanno verificate prima di fidarsi.

## Adesso
- (da riempire alla prossima sessione dell agente)

## Dal vecchio STATO generale (E:\Lavori\STATO.md, fermo al 31/10 e righe dopo)
## VERIFICA E RIPRESA 3/11/2026 (WhyConsciousness)
5. WhyConsciousness: Q19-Q25, 9 correzioni, mail ai ricercatori ancora bozze.
- WhyLocalLM #624 (priorità 1, con WhyConsciousness #5): distillazione dai pensieri di Claude/Codex + WhyObliter + velocità. FATTO 21-22/10: estratto prompt -> pensiero -> risposta da 843 file Claude e 624 file Codex (25 .jsonl + 599 .jsonl.zst); 2.459 record grezzi (2.065 Claude + 394 Codex), 0 test set. SFT v1: 2.423 coppie totali; formato risposta 2.067 train/356 val, formato pensiero 1.624 train/342 val (1.966 pensieri veri Claude; 355 sintesi Codex escluse); 1.751 con un turno di contesto, val stratificata per fonte, 0 sovrapposizione sessioni/prompt e 0 test set. Codex: 355 risposte finali + 102 risposte reali senza pensiero (le sintesi non sono pensieri veri); 6.766 candidate sintetiche e 407 prompt sintetici scartati. Prossimo: congelare v1; baseline quando la porta 8080 e libera (ora la occupa Ableton); DoRA appena c'e' la GPU. La regola fonti vietate cambia: i pensieri sono il teacher vero, le risposte finali non devono citarli. Pilot locale archiviato, non è dataset. Dettaglio in DISTILLAZIONE sez. 6/9; file e `MANIFEST-v1.json` in `E:\Dev\WhyLocalLM\dati\sft-pensieri`.
- WhyConsciousness: chiudere Q19-Q25 e le 9 correzioni.

## Dalla ricognizione 17-18/11 (E:\Lavori\WHYLIFE\RICOGNIZIONE-MAPPA.md)
- **URGENTE** Repo GitHub WhyConsciousness PUBBLICA (verificato con gh 17/11): almeno 7 file con nomi psicologici o di salute (analisi psicologiche, depressione). Non aperti. Renderla privata?
- **WhyChat (alta priorita)**: repo GitHub PUBBLICA whychat contiene email personale e ID account Cloudflare (ACCESSO-KV.md), nome completo nel README e la cartella whychat-openclaw (USER, MEMORY, IDENTITY, DREAMS). Valutare di renderla privata come WhyConsciousness. Cronologia commit pubblici da controllare.
- Agenti Why: hook di whyalbum, whyofferte, whyresearch, whyocto non registrati in settings.json; molti agenti citano uno STATO.md che non esiste (WhyCremisi, WhyCode, WhyLive, WhyLocalLM, WhyMail-Recovery, WhyConsciousness).
- 17/11: scheda 17/105 WhyCommercialist | IDEA NON IMPLEMENTATA (solo ricerca del 07/11, nessun agente o skill) | 1/5 | medio come strumento interno. Non pronta per vendere senza commercialista. Prossima: WhyConsciousness.
- 17/11: scheda 18/105 WhyConsciousness | PROTOTIPO (dossier fatti, esperimenti non eseguiti, mail non inviate fino al 3/11) | 2/5 | medio come contenuto. Repo PUBBLICA con file personali di salute: chiesto a Whyed. Prossima: dsh-superagent.

## Diario
- 18/11 file creato (ricognizione WhyLife, risposta D35).

## 27/11/2026 - seduta coscienza (PRIVATA)
Tutto in MATERIALE/CONVERSAZIONI-PRIVATE/2026-11-27-seduta-coscienza (MATERIALE e in .gitignore, non va su GitHub):
sessione integrale con Claude, 19 salvataggi WhyLife, intuizioni contro ricerca, conversazione con Gemini (txt+json) e analisi.

## 28/11 confronto finito
Elenco in MATERIALE/ELENCO-COSA-MANCA-28-11.md: ORO 648 (soprattutto Cervello/VIDEO/03 RICERCA, il paper con le versioni; OpenClaw dal Mac; WHYLIFE/RACCOLTA; ChatGPT export), DA VEDERE 289, RUMORE 537. Niente spostato, aspetta il suo OK.

## 28/11 secondo giro
Trovata cartella intera mancante: E:/Paper/Studio coscienza AI e quantistica (DIARI-PRIMARI-MAC 421 file + 4 md). Anche .codex (9: history, memorie). ORO ora 1191. Elenco aggiornato. Restano fuori: contenuto di PDF/Word, Mac fisico, export Claude/ChatGPT/Gemini/Telegram dopo 15/10.

## 28/11 controllo completo
Letti anche 565 PDF/Word dentro (28 nuovi). Corretto falso positivo "anima" (animation). Archivi personali (Cervello, Paper, .codex, Documents/Codex, RACCOLTA, THE-KEY) inclusi interi. FINALE: ORO 1448, DA VEDERE 160, RUMORE 4307. Script e finale.json nello scratchpad della sessione 088aca69. Buchi rimasti: Mac fisico, export Claude/ChatGPT/Gemini/Telegram dopo 15/10, audio solo dal nome.

## 28/11 controllo per contenuto
Testi confrontati con impronte di tutta la repo. Nuovi 1067, in parte 255, gia dentro 161 (non servono), media 125. Da copiare 1447. Elenco definitivo in MATERIALE/ELENCO-COSA-MANCA-28-11.md. Vocali Telegram = TTS di Area, testo gia in chat-01.md.

## 28/11 COPIA FATTA
MATERIALE/RECUPERO-28-11 (privata, in .gitignore): 19.813 file, 1.623 MB, 0 errori, percorsi originali conservati (E/..., C/...).
Dentro: i 1.447 dell'elenco + TUTTI i testi e documenti (md, txt, json, jsonl, html, pdf, docx, rtf, csv, vtt, srt) di E:/Cervello, E:/Paper/Studio coscienza, E:/Lavori/WHYLIFE (senza skill e WHYCLIPS-GTA6), saltati 4.904 gia in repo o doppi.
NON copiati per spazio (disco E 38 GB liberi): video, foto, audio, zip, app del Mac (circa 85 GB). Restano negli originali, intatti.
Rumore tecnico dentro la copia (cargo, pnpm, Steam, Waves, estensioni): lasciato, va marcato nel catalogo.
Script: copia.py nello scratchpad della sessione 088aca69.
Prossimo: analisi scientifica (PIANO-ANALISI.md).

## 28/11 pomeriggio, ultimo controllo
Buco trovato e chiuso: sessioni Claude Code dopo il 17/10 dove Whyed parla di coscienza (21, solo testo, 4,3 MB) in MATERIALE/TRACCE-CLAUDE-CODE/dopo-17-10. Una sessione Codex in MATERIALE/TRACCE-CODEX/dopo-17-10. Telegram (Area, HB) verificato dentro RECUPERO-28-11 (50 file). Repo GitHub privata.
Fuori restano: chat dell'app Claude (claude.ai) mai esportate, Mac fisico, video/foto/audio (negli originali). Domanda aperta di Whyed: come arrivare a Faggin usando la repo come ponte.
## 28/11 sera, ricerca su tutto il PC
Scansione di C e E: ogni file di testo o documento con parole sulla coscienza, confrontato byte per byte con la repo. Mancavano 467 file (347 MB): copiati tutti in RECUPERO-28-11, elenco in AGGIUNTI-28-11-SERA.txt. Fonti: Download/Documenti, Desktop OpenClaw e DOCUMENTI, WhyOffice MATERIALE, backup memoria Claude, Codex, WhyLocalLM diario e pensieri, CV.

## 01/12 VERSIONE PUBBLICA ONLINE
Whyed: "non ho nulla da nascondere", fuori solo chiavi, password e cose che possono ritorcersi contro.
Script unico: MATERIALE/STRUMENTI/crea_pubblica.py (rifà tutto da origin/main; tiene la .git della pubblica spostandola prima). Resoconto: MATERIALE/PUBBLICA-REPORT.json.
https://github.com/OfficialWhyEd/WhyConsciousness-Pubblica PUBBLICA, 549 file su 553, storia nuova, autore noreply. Verificata da fuori.
Fuori 4: emergenza trip cannabis, 2 LSD personali, Recupero chat storiche (fatti privati di altri). Coperti dentro testo, PDF e Word: ID Telegram, percorsi, account, 2 email, numeri.
Per aggiornarla: rilanciare lo script, poi commit e push in E:\Dev\WhyConsciousness-Pubblica.

## 01/12 sera, PUBBLICA RIFATTA (piano che deve sopravvivere alle compattazioni)
Whyed: la pubblica e un casino, illeggibile, piena di buchi. NON e solo Area: deve avere TUTTO
(WhyLife, scansioni, ricerche, file del PC, del vecchio Mac, del vecchio PC Windows). Titolo vero,
immagine con SF Pro nel nostro stile (come le demo), README in ogni cartella.
Script: MATERIALE/STRUMENTI/crea_pubblica.py v2 (v1 salvata accanto). Struttura:
01 Inizia qui (guide + diario del lavoro) / 02 Intuizioni / 03 Paper / 04 Area, HeartBroken e OpenClaw
(cronologie, Area, HeartBroken, Grommit con diari, Stanza Zero, chat Telegram) / 05 Conversazioni /
06 Ricerca e fonti (dossier, registri e verifiche, scansioni, catalogo, studi) / 07 WhyLife /
08 Archivio completo (dal catalogo 09 ANALISI/catalogo.csv: intuizioni, paper, diari, dossier, fonti,
conversazioni; per provenienza: vecchio PC Windows, Mac, PC attuale, ChatGPT, archivio 12-10) / 09 Grafici.
Fuori: chiavi, password, credentials, openclaw.json, file droghe, testi scritti da altri (mail famiglia),
file con dati di terzi fuori da WhyLife, video e audio, file oltre 15 MB.
Poi: hero.png (SF Pro, nero, corsivo serif verde), README, rinomina repo (pubblica = WhyConsciousness,
privata = WhyConsciousness-Privata), Pages, verifica, resoconto a Whyed su Area/OpenClaw e su tutto.

### 01/12 notte, avanzamento pubblica
- Giro 1 dello script v2: 5.989 file, 204 MB, residui 0, altro 0. 08 Archivio 5.139 file.
- Coperture controllate: [NUM] sono numeri veri (negozi, Twilio); [CHIAVE RIMOSSA] quasi tutte dentro immagini base64. Nessuna chiave intera rimasta, solo prefissi troncati.
- Aggiunti README principale (MATERIALE/PUBBLICA-ASSETS/README.md, con {TABELLA} e {NFILE}) e assets/hero.png. Giro 2 in corso.
- Dopo: commit, rinomina repo (pubblica = WhyConsciousness, privata = WhyConsciousness-Privata), remote, Pages, verifica online, resoconto a Whyed.

- 01/12 notte: copertina rifatta (niente linea, niente gradiente che tagliava la s; sottotitolo "Coscienza, intelligenza artificiale e realtà." dal README originale, niente date, niente "tre agenti"). README pubblico riscritto partendo dal README della privata. 5.915 file. Prossimo: commit, rinomina, Pages.
