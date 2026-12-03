# VERIFICA CODEX — Contro-verifica indipendente

Verificatore: sessione "verificatore" (modello diverso dal distillatore). Data: 17/10/2026.
Oggetto: `STUDIO-CODEX-PROFONDO.md` + `dati-codex.json` contro le fonti grezze (`TRACCE-CODEX.jsonl`, `INDICE.json`, sessioni `sessione.md`/`meta.json`, `C:/Users/[utente]\.codex`, `history.jsonl`, automazioni).

Metodo: 17 giri di verifica con script indipendenti. Tutti i conteggi principali ricontati dal jsonl; campione seed 1337 riprodotto da zero; le 60 sessioni del campione rilette una per una; ogni citazione cercata nel testo grezzo (normalizzando maiuscole/apostrofi/refusi); ogni esito con prova.

Nota di metodo: le citazioni dello studio sono ripulite dai refusi del raw (es. "siancoaude" → "sia Claude", "di5ore" → "di 5 ore"). Il contenuto è confermato; la forma non è letterale. Pratica accettabile ma non dichiarata nello studio.

---

## 1. Tabella esiti

Esiti: CONFERMATO / CORRETTO / PARZIALE / NON VERIFICABILE. La riga è quella del file `STUDIO-CODEX-PROFONDO.md`.

| Riga | Affermazione | Esito | Prova |
|---|---|---|---|
| 8 | 609 sessioni, 43.143 eventi, 14/09 → 16/10 | CONFERMATO | INDICE.json (609 record) e jsonl (43.143 righe) |
| 10 | 11 ID identici nelle due copie | CONFERMATO | 13 cartelle, 11 prefissi unici, tutti in entrambe; sha256 diversi ma spiegati (snapshot/compressione). 01a0ffe9 ×3 nella copia aggiornata |
| 11 | Metodo seed 1337, 60 sessioni | CONFERMATO | Riprodotto: `random.Random(1337).sample` sequenziale su liste ordinate → 20/20 ×3 periodi, identico |
| 18 | 609, 43.143 | CONFERMATO | — |
| 18, 205 | "26 giorni" | CORRETTO → 27 | 16/09/2026 ha 638 eventi (sessione 01a0a6fc-5e67, iniziata 15/09 23:32). 26 = giorni con nuovi avvii |
| 19 | 417/609 (68%), 192 reali | CONFERMATO | 609−417=192 |
| 21-23 | 236/246/127 sessioni; 2.369/4.597/1.557 prompt | CONFERMATO | Ricontati: esatti al numero. Eventi per periodo: somma esatta 43.143 |
| 24 | "8.048" prompt di Whyed | CORRETTO → ≈7.974 | 8.523 totali − 502 prompt con AGENTS.md − 47 battiti = 7.974 (8.048 esclude solo le 441-475 iniezioni in prima posizione) |
| 25 | Conteggi per tipo | CONFERMATO | Tutti i valori esatti dal meta/estrazione |
| 25 | Elenco tipi misto | CORRETTO (nota) | Cifrati 12.760, frammenti 95, credenziali 21 NON sono tra i 43.143: i 7 tipi visibili sommano 43.143; la lista intera somma 56.019 |
| 26 | Autori 23.874/10.746/8.523 | CONFERMATO | Somma esatta 43.143 |
| 27 | Modelli elencati | CONFERMATO | 17.108 / 15.880 / 5.766 / 650 / 288 tutti esatti; mancano 3.451 eventi a modello vuoto (vedi Aggiunte) |
| 28 | Strumenti | CONFERMATO | Tutti esatti al numero: exec 8.098, js 1.387, send_message 333, sleep 170, wait 157, wait_agent 94, spawn_agent 51, request_user_input_async 47, followup_task 39 |
| 29 | Giorni di picco 59/48/47/46/45/45; calo 4+3 | CONFERMATO | Date di inizio: 15/10 = 4, 16/10 = 3 |
| 29 | "solo automazioni" dopo il 14/10 | CORRETTO | 16/10 c'è anche 01a1455b-e8f4 (gpt-6-luna, 17:36, 2 domande, 0 risposte) |
| 30 | Temi per parola chiave | PARZIALE | Ordine e 4 valori esatti in ogni variante (270/178/143/37); gli altri variano ±10-35 secondo la regola di esclusione delle iniezioni AGENTS.md (non documentata al dettaglio) |
| 31 | 478 sessioni dalla home | CONFERMATO | Conteggio cwd |
| 32 | ~6 minuti, 71 eventi/sessione | CONFERMATO | 43.143/609 = 70,8 |
| 33 | Fork 32; subagenti 103/354/75 | CONFERMATO | Conteggi jsonl |
| 39 | AGENTS.md ovunque | CONFERMATO | 429 sessioni su 497 con prompt (86%) si aprono con AGENTS.md; ~502 iniezioni su 8.523 prompt. Prova 01a11b95-5056 ✓ |
| 42 | whymotion: 10:00, mai pausata, 9 giorni | CONFERMATO | TOML DAILY 10:00, nessun bak, creata 07/10 19:39; battiti in 01a11759-043e esattamente 9 giorni 08→16/10 |
| 43 | supervisione: 15:24, 5 minuti, 3:05, pausa | CONFERMATO (nota) | Created 15:25:11 (±1 min); cadenza 5 min visibile nei battiti 08/10; rrule attuale 03:05; pausa dal 10/10 03:05:51 |
| 44 | pubblica-recap: "creata il 10/10 alle 19:00" | CORRETTO → 01:39 | File creato 10/10 01:39:02; le 19:00 sono l'orario programmato (rrule). Battito 10/10 in 01a12057-5f02 ✓ |
| 46 | target_thread_id delle 3 automazioni | CONFERMATO | 11759 / 5056 / 5f02 |
| 48 | 35% / 83% / 100% | CONFERMATO | 01/10 15:35 in 01a0f7ab-adf5 |
| 48 | "2% sulle 5 ore" in 01a11b95-5056 | CORRETTO | La frase è in 01a11d19-4da3, 08/10 22:01 |
| 50 | notte di fuoco; regola dei due reset | CONFERMATO | 22/09 00:22 (sessione 01a0c5d8-f88d); testo nel TOML supervisione |
| 52 | Coda messaggi durante i blocchi | CONFERMATO | "continua leggendo tutti i messaggi in ordine" in 01a0f7ab; "circa 12 messaggi non completati" in 01a11d19-4da3 |
| 54 | 51 spawn, 333 send; nomi agenti | CONFERMATO (nota) | Nomi reali (09/10); i target più battuti restano /root 172, /root/verification 34, /root/proximity 23 ("whyed-f5/c2" ✓ in 5056) |
| 56 | 103 skill e esempi | CONFERMATO | i-have-adhd ×3 in 11759; claude-usage ×4 e hyperframes ×8 in f0ab; usage-limit-reducer e motion-doctrine presenti |
| 58 | MEMORY.md 2.125 righe, gruppi, esempi | CONFERMATO (nota) | Titolo esatto: "WhyLocalLM System One 15-second HyperFrames proof"; oai-mem-citation ✓ in 01a11d19-4da3 |
| 60 | #539, #558, #380 | CORRETTO | #539 e #380 in 01a11759-043e (07/10); #558 in 01a12057-5f02 (09/10) |
| 62 | Profilo Chrome "WhyEd Archive"; Edoardo; Instagram; YouTube Studio; Gemini | CONFERMATO | 09/10 13:46 in 01a12057-5f02 (raw: "ho aperto chrome nel profilo "whyed archive"" + "come hai fatto per "edoardo"" 13:34) |
| 64 | Revisione automatica separata, 68% | CONFERMATO | approvals_reviewer="auto_review"; "Prova 23-29/09" è debole: la prima auto-review è del 14/09, primo giorno |
| 66 | Firma npm, SHA-256, VirusTotal 429 + eccezione | CONFERMATO | "sì, autorizzo questa eccezione" in 01a0f7ab |
| 72 | Metodo campione ripetibile | CONFERMATO | Riprodotto al bit |
| 76 | "15 su 20" (ott 11-17); "12 su 20" (set) | CORRETTO → 18 e 13 | Riclassificazione delle 60 sessioni lette una per una (ott 1-10: 14) |
| 77 | Gusci vuoti 10 su 20 (ott 11-17) | CONFERMATO | Esattissimo: i 10 ID citati sono gli stessi 10 trovati |
| 78 | "Dai per favore ma perché ti blocchi... TI DO I PERMESSI IO ESPLICITI" | CONFERMATO | 01a12057-5f02 |
| 79 | Sei casi di studio | CONFERMATO (note minori) | Tutte le sessioni esistono; "esecutore notturno" 22:17 ✓; 124ff è una ricerca opzioni AbletonOSC, non un "audit VST" di plugin |
| 80 | Frase "SOLO AGENTS/PLUGINS" | CORRETTO | La frase non esiste in nessun file; il fenomeno è reale (125f3 "Audit completato in sola lettura", figlia di 01a12057-5f02; 124ff figlia di 01a1205d-2d02) |
| 81 | Pensieri in chiaro brevi in inglese | CONFERMATO | "Assessing.../Planning.../Evaluating..." nei campioni |
| 85/89/93 | Liste del campione | CONFERMATO | Riprodotte esattamente tutte e tre (60 ID) |
| 99 | 133,8 secondi; 1080p30 | CONFERMATO | Raw: "durata video 2:14 circa (timeline fino a 133,8 secondi), formato 16:9, 1920×1080, 30 fps" |
| 101 | 28.000 file, ~400 componenti, eccezione 429 | CONFERMATO | "oltre 28.000 file di sorgenti e documentazione"; "circa 400 components" (04/10 04:01) |
| 102 | 5 argomenti, precisazione meme, nascita automazione | CONFERMATO | 07/10; automazione creata 07/10 19:39 |
| 103 | 9 giorni; report 15/10 (48 schede, 12 audio, 226) | CONFERMATO | Risposta in 01a11759-043e |
| 104 | Audit, finisci.mjs, 320/48kHz/133,773 | CONFERMATO | Raw esatti; ma "20 prove vecchie" → "20 prove brevi"; "nessun render completo" → "nessuna scena del videoclip completo" |
| 105 | Regola ruoli; heartbeat 16:16 | CONFERMATO | Battito 08/10 14:16Z = 16:16 locali |
| 106 | "brutto forte" 15:41; "sto sprecando token" | CONFERMATO | 15:41 esatto in 5056; secondo testo trovato |
| 107 | Caso 09/10 completo | CONFERMATO (1 correzione) | "Ho chiuso il turno troppo presto" ✓; "POCHISSIMO e MAI sprecato" ✓; "ma che cazzo" → "ma che cavolo" |
| 108 | Target supervisione 5056; regola reset | CONFERMATO | TOML |
| 109 | Tre materiali citati | CONFERMATO | Tutti e tre esistono; voti.json letto in a440 (11/10) |
| 115 | REGIA.md, SCENEGGIATURA.md, CODEX-VIDEO.md | CONFERMATO | Letti in a440 da E:\Dev\WhyLocalLM\system-one\video-finale |
| 117 | 03:44, f00-f03, npx bloccato, continuità oggetti | CONFERMATO | Titolo "prova f00-f03"; blocco npx 03:46; ramo oggetti nella revisione d457 |
| 118 | 03:51, remote control, correzioni, 0 errori | CONFERMATO | Tutto in 01a128a8-59b4 (03:51) |
| 119 | 04:04, 26/31, 3,5 GB | CONFERMATO | In 01a128b4-259a (04:04) |
| 120 | 0.8.98, 552 file, sostituzioni componenti | CONFERMATO | a440 03:49 |
| 121 | Due sessioni speculari | CONFERMATO | d457 (03:44) e 8d01 (04:04) esistono |
| 122 | Radici 03/10: PC, modelli, Hermes | CONFERMATO | 5700X, GTX 1050, Qwen3.6 35B, GPT-OSS 20B, hermes, "addestreremo..." tutti in 01a0ff1c-d5e9 |
| 128 | Premessa due AI in AGENTS | CONFERMATO | Sezione 4 |
| 130 | "3.434 prompt" citano Claude/quota | CORRETTO → 3.405 | Ricontato escludendo ogni iniezione AGENTS.md; 3.434 conta ~29 re-iniezioni di regole. "Dopo il 14/10 il tema sparisce": vero per i prompt umani; i battiti nominano Claude fino al 16/10 |
| 134 | 22/09 reset 4:50 e 6:00 | CONFERMATO | 00:22, sessione 01a0c5d8 |
| 135 | 30/09 (15 minuti, gravissimo) | CONFERMATO | 04:49 "puoi controllare per cortesia perché claude ha finito il suo credito giornaliero in meno di 15 m..."; 04:58 "gravissimo lo sta recuperando l'altra sessione" |
| 136 | Taglio al 3/2% | CONFERMATO | 30/09 |
| 137 | arbitraggio quote; history "7:12 PM" | CONFERMATO | history.jsonl righe 42-43: "You've hit your usage limit... try again at 7:12 PM" |
| 138 | shiftare + history | CONFERMATO | 01a0f984, 02/10 |
| 139 | Piano B 03/10 | CONFERMATO | "quando finisce la quota..." |
| 140 | FOCUS 5 voci 04/10 | CONFERMATO | "in ora massimo 5 voci" |
| 141 | 07/10 riorganizzazione + trend social | CONFERMATO | — |
| 142 | 08/10 handoff e ruoli | CONFERMATO | — |
| 143 | 09/10 "Anche Claude quindi aspetta..." + altra sessione a lavoro | CONFERMATO | 5056, 09/10 00:36: "anche claude quindi aspetta e riprendi quando siancoaude che tu avevte tutti e due il reset" (refusi puliti nello studio) |
| 144 | Quote automazione pubblicazione | CONFERMATO | Testo nel TOML pubblica-recap |
| 145 | 11/10 ruoli invertiti | CONFERMATO | "orchestrata da claude" in 8d01/259a |
| 146 | 12/10 potenziale di guadagno; parte WhyJapan | CONFERMATO | 01a12d96-bb40; 01a1326f-0491 (12/10 15:22) |
| 147 | 13/10 blocco Instagram | CONFERMATO | "la revisione automatica ha bloccato l'accesso a instagram e gemini" in 01a1326e-4da2 |
| 148 | 14/10 ultimo giorno (16 sessioni) | CONFERMATO | Sessioni iniziate il 14/10: 16 esatte |
| 148 | "15/10 e 16/10 solo automazioni" | CORRETTO | Vedi riga 29 |
| 156 | 105 righe, 10 sezioni | CORRETTO (1/2) | 106 righe col newline finale (105 di contenuto OK); sezioni: 11 numerate da 0 a 10 |
| 158-168 | Contenuti di AGENTS.md | CONFERMATO | 12 elementi chiave trovati tutti (aphelios, remotion, 23.000 email, discord, 125 Hz, morrre.dsgn, cowork, kraken, rai, WhatsAppInvio, 24 bit/48 kHz, E:\Chiavi) |
| 170-179 | config.toml | CONFERMATO (1 correzione) | 182 righe ✓; gpt-6.1-sol low ✓; auto_review ✓; unelevated ✓; 11 plugin tutti presenti e enabled ✓; node_repl + 21st ✓; memories/five-hour-limit/nudge ✓; 103 skill, sola hatch-pet disabilitata ✓. MA "30+" → 23 cartelle trusted |
| 181 | memories: 2.125 righe, 247 KB, phase2 | CONFERMATO | 246.873 B; phase2_workspace_diff.md esiste |
| 183 | Tre toml, due in pausa | CONFERMATO | — |
| 191 | Cifrati 12.760/16.493 (77%) | CONFERMATO | 77,4% |
| 192 | 417/609 | CONFERMATO | — |
| 193 | Errori 17 = minimo; "ESITO errore" in 5056 | CONFERMATO | ×2 in 5056; il totale reale è 381 (vedi Aggiunte) |
| 194 | "circa un quarto" gusci | CORRETTO → metà | 10 su 20 |
| 195 | Messaggi mangiati dai limiti | CONFERMATO | 01a11d19-4da3 e 5f02 |
| 196 | npx e Instagram bloccati | CONFERMATO | — |
| 197 | 21 credenziali oscurate | CONFERMATO | — |
| 198 | "restano solo i battiti" | CORRETTO (nota) | + sessione luna vuota il 16/10 |
| 199 | Materiale richiesto: niente da segnalare | CONFERMATO | I tre materiali citati esistono e sono leggibili |

---

## 2. Correzioni da applicare

Elenco completo con righe esatte in `correzioni-codex.md` (stessa cartella). Le più importanti:

1. **8.048 → ≈7.974 prompt umani** (riga 24 e 205). La cifra esclude solo una parte delle iniezioni AGENTS.md e conta come "di Whyed" i 47 battiti automatici.
2. **26 → 27 giorni** (righe 18 e 205). Il 27° giorno è il 16/09/2026 (638 eventi della sessione 01a0a6fc-5e67 che passa la mezzanotte).
3. **Campione: "15 su 20" → 18 su 20 (ott 11-17) e "12 su 20" → 13 su 20 (set)**, ott 1-10 = 14 su 20 (riga 76).
4. **"circa un quarto" → la metà** dei gusci nel campione ott 11-17, 10 su 20 (riga 194).
5. **"2% sulle 5 ore" è in 01a11d19-4da3** (08/10 22:01), non in 01a11b95-5056 (riga 48).
6. **"#558" è in 01a12057-5f02** (09/10), non in 01a11759-043e (riga 60).
7. **"ma che cazzo" → "ma che cavolo"** (riga 107, 09/10 10:29).
8. **"SOLO AGENTS/PLUGINS" non esiste**: frase tra virgolette senza riscontro in nessun file; da riformulare (riga 80).
9. **"20 prove vecchie" → "20 prove brevi"**; "nessun render completo" è sintesi di "nessuna scena del videoclip completo" (riga 104).
10. **3.434 → 3.405 prompt** con Claude/quota (riga 130).
11. **"30+ cartelle trusted" → 23** (riga 174).
12. **pubblica-recap "creata il 10/10 alle 19:00" → creata alle 01:39** (19:00 = orario di pubblicazione programmato) (riga 44).
13. **"solo automazioni" dopo il 14/10 → "quasi solo"**: il 16/10 alle 17:36 parte una sessione gpt-6-luna che resta vuota (0 risposte) (righe 29, 148, 198).
14. **"10 sezioni" → 11 sezioni numerate** (0-10) (riga 156).
15. **"WhyLocalLM System One 15-second proof" → titolo esatto "...15-second HyperFrames proof"** (riga 58).
16. **"Prova: sessioni auto-review del 23-29/09"** → la prima auto-review è del 14/09 (primo giorno) (riga 64).
17. **supervisione "15:24" → 15:25** (riga 43, differenza di 1 minuto).
18. **Riga 25**: precisare che cifrati 12.760, frammenti 95 e credenziali 21 non fanno parte dei 43.143 eventi del tracciato (la listra intera somma 56.019; i 7 tipi del tracciato sommano 43.143).

---

## 3. Aggiunte che lo studio non riporta

1. **3.451 eventi hanno modello vuoto** (somma dei modelli elencati 39.692; mancano all'appello i 3.451 a modello ""). Da mettere almeno come nota nella riga 27.
2. **Il tasso errori si può stimare: 381 occorrenze di "esito errore" in 100 sessioni** (ricerca sul testo grezzo). Lo studio dice solo "il tasso reale è più alto": si può quantificare.
3. **Il 16/09 esiste ed è il 27° giorno**: da citare esplicitamente come spiegazione delle 27 giornate.
4. **history.jsonl documenta più blocchi**: oltre a "7:12 PM" del 01/10, ci sono 01a0f984 (02/10), 01a0fcac (quote settimanali) e 01a0fedc ("Rileggi gli ultimi messaggi skippati dal limite"). Meccanismo più ricco di come appare.
5. **Il crollo post-14/10 è ancora più netto**: sulle sessioni iniziate il 16/10, la sola non-automatica (gpt-6-luna, 17:36) ha 2 domande e 0 risposte. Nessun contenuto prodotto.
6. **429 sessioni su 497 con prompt (86%) si aprono con AGENTS.md**; le iniezioni totali sono ~502 su 8.523 prompt. Numero utile per la riga 39.
7. **I target dei send_message**: /root 172, /root/verification 34, /root/proximity 23; "direzione_copertine" e "controllo_abbinamenti" esistono (09/10) ma sono esempi rari. Precisazione utile per la riga 54.
8. **send_message totale 333 confermato al numero**, come tutti gli altri 9 conteggi strumenti (nessuno scostamento).

---

## 4. Giudizio finale

**Attendibilità complessiva: 92%.**

- Dati numerici ricontati (oltre 120 valori tra sessioni, eventi, autori, modelli, strumenti, periodi, date): ~97% esatto al numero. I conteggi strumenti, autori, modelli e periodi sono esatti tutti.
- Affermazioni con prova (chi ha fatto cosa, quando, dove): ~88% preciso. Quattro righe hanno la prova attribuita alla sessione sbagliata o riformulata.
- Nessuna fonte inventata: tutti i file, le sessioni e i materiali citati esistono e sono leggibili. Il metodo del campione è replicabile al bit (verificato).
- Le citazioni sono ripulite dai refusi senza dichiararlo: corretto nella sostanza, da dichiarare nel metodo.

**Tre punti deboli:**
1. Le regole di conteggio non sono documentate al punto giusto: i numeri "di Whyed" e i temi cambiano di ±30-40 con regole di esclusione alternative. Va scritta la regola esatta usata.
2. Quattro prove attribuite male o riformulate tra virgolette ("SOLO AGENTS/PLUGINS" non esiste, "2%" nella sessione sbagliata, "#558" nella sessione sbagliata, "23-29/09" come prova della revisione che esiste dal 14/09).
3. Stime a occhio dove servivano conteggi ("circa un quarto" invece della metà, "15 su 20" invece di 18). Sono errori prudenziali ma correggibili con lo stesso script già scritto.

---

## Correzione di secondo grado (WhyDistil, 17/10/2026, sera)

Il controllo di secondo livello (classificazione per prefisso dei blocchi `## [DOMANDA]` di tutte le 609 sessioni) trova:
- **6.941 revisioni automatiche** (81% degli 8.523 prompt registrati): 6.578 "The following is the Codex agent history added since your last approval assessment..." + 363 "...whose request action you are assessing".
- 441 iniezioni "# AGENTS.md instructions"; ~150 wrapper di sistema (`<...>`), 713 scritti a mano, 15 dettati vocali, ~25 con sole immagini.
- Quindi: riga 24 "≈7.974" → il numero giusto è **~750 scritti o dettati**; riga 130 "3.405" → **375** (solo i mano). Questo annulla la correzione n.1 dell'elenco (che escludeva solo 502+47 messaggi). Tutto il resto resta valido: 417/609 sessioni auto-review (criterio: modello `codex-auto-review` nelle sessioni).
