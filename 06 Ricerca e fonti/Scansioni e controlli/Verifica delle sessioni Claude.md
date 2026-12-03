# VERIFICA INDIPENDENTE DELLO STUDIO `STUDIO-CLAUDE-PROFONDO.md`

Verifica eseguita il 17/10/2026 ricalcolando tutto dai dati grezzi, senza riusare nessun numero del distillatore.
Metodo: script Python indipendenti (prefisso `verif-`) su TRACCE.jsonl, SESSIONI.md, INDICE.json, cartella `.claude`, e rilettura verbatim dei 12 casi di studio.
Convenzione: **CONFERMATO** = ricalcolato identico | **CORRETTO** = il fatto è vero ma un numero/data è diverso (dico io il valore giusto) | **NON VERIFICABILE** = non riproducibile dai dati (metodo ignoto) | **FALSO** = nei dati non esiste o è attribuito alla sessione sbagliata.

---

## 1. Statistiche PC attuale (blocco `TRACCE-CLAUDE-CODE`)

| Claim dello studio | Verdetto | Valore ricalcolato |
|---|---|---|
| 391 sessioni, 90808 eventi | CONFERMATO | 391 / 90808 |
| Per tipo: 2364 prompt, 18219 pensieri, 9676 risposte, 30061 strumenti, 30054 risultati, 260 compattazioni, 174 errori | CONFERMATO | identici |
| Caratteri: 10.159.993 pensieri / 3.366.050 risposte / 931.612 prompt | CONFERMATO | identici |
| Pensieri: media 557,7, mediana 303, max 80907 | CONFERMATO | identici |
| Modelli: opus-5 28796, opus-5-5 25926, sonnet-5-5 3204, sonnet-5 7, sintetici 197 | CONFERMATO | identici |
| **opus-5-5 entra il 24/09** | **CORRETTO** | primo evento **22/09/2026 19:10 UTC** (sessione `2026-09-22_logical-brewing-petal_224f1068`) |
| **sonnet-5-5 entra il 02/10** | **CORRETTO** | primo evento **01/10/2026 07:47 UTC** (62 eventi il 01/10, 13 il 02/10, poi dal 13/10) |
| Tools: Bash 13433, PowerShell 3705, Read 2961, browser 2368, Write 1330, Edit 934, javascript_tool 543, SendUserFile 424, AskUserQuestion 329, WebSearch 307, ToolSearch 565, SendMessage 185, Agent 161 in 38 sessioni, Skill 78 | CONFERMATO | identici |
| Marcatori pensiero (i'll 9902, i should 6912, i need 5409, actually 4118, ...) | CONFERMATO | identici |
| Compattazioni: max 32 (`serialized-roaming-shell`) | CONFERMATO | identico |
| Parole prompt (video 684, prima 526, solo 506, quello 457, essere 405...) | CONFERMATO | identiche |
| 407 prompt con ?, 111 risposte che finiscono con ? | CONFERMATO | identici |
| Errori per mese: 14 / 116 / 44 | CONFERMATO | identici |
| 32% di domande tra 23 e 05 (ora locale) | CONFERMATO | 32,4% |
| Campione gusci: 2 su 25 (attuale) e 16 su 25 (vecchie) | CONFERMATO | identici (le 2 del PC attuale sono `0000-00-00_sessione_e61e1244` e `ee831c1e`) |
| Gusci totali PC attuale | AGGIUNTA | sono **17**: 15 `0000-00-*` + `2026-10-09_sessione_4a9c84a4` e `2026-10-15_sessione_0026094c` (solo `frammenti_comandi: 2`), tutte senza eventi nel jsonl |
| Giorni settimana (gio 609, mer 451, mar 450, lun 19) | CONFERMATO (nota) | i giorni sono calcolati in **UTC**; le ore in locale (+2). Incoerenza interna al distillatore |
| Sessioni per mese (0000-00 15, 08 50, 09 92, 10 234) | CONFERMATO (nota) | col metodo "nome cartella"; contando i mesi dal ts: 09→92, 10→232 |
| Prompt sotto 30 caratteri: 15,1% | CORRETTO | mio metodo: **14,5%** (mediana 109 confermata) |
| Aperture risposte "ancora niente" 93, "ho capito il" 15 | CORRETTO | **96** e **9** |
| Italiano 9,2% dei pensieri | NON VERIFICABILE | mio metodo (stopwords): 9,9%; metodo originale ignoto |
| "perche" 348 | CORRETTO | 350 (il taglio sul mojibake perde 2) |
| Modelli per mese | CORRETTO | differenza di ±2 eventi (mese da cartella vs mese da ts) |

## 2. Campione stocastico (seed 42)

| Claim | Verdetto | Valore ricalcolato |
|---|---|---|
| Campione con `random.Random(42)` | **CONFERMATO, ESATTO** | Riprodotto al 100% con **un'unica sequenza `random.Random(42)`** consumata in quest'ordine: PC attuale (391 cartelle, campione 25) → vecchie (campione 25 sul blocco da 50, con 16 gusci) → Mac (635 cartelle, campione 25). I 3 campioni dichiarati coincidono **uno per uno** con quelli generati (le 25+25+25 liste in `dati-claude.json` righe 156-158) |
| Turni campione PC max 2339 | **FALSO** | il campione contiene **27817** (`steady-doodling-snowflake`), poi 5417, 2757 |
| Turni campione vecchie max 4609 | **FALSO** | il campione contiene **37415** e 37393 (`crystalline-moseying-pelican`), 4611, 4547; nessun 4609 |
| Turni campione Mac max 25103 | **FALSO** | il massimo del campione Mac è **60335** (metodo A) |
| Turni lunghi Mac 4381 / 8337 / 9880 | CONFERMATO | `dd637445`, `126a6f13`, `750a4608` |
| Caricamento 27817 in un colpo (`steady-doodling-snowflake`) | CONFERMATO | presente, con le sue imprecazioni |

## 3. Blocco vecchie (50 cartelle)

| Claim | Verdetto | Valore ricalcolato |
|---|---|---|
| 50 cartelle, 19 con contenuto, 31 gusci | CONFERMATO | identici (INCIDENTE: `INDICE.json` ha **51 voci**, la voce `corpus_0000-00-00_sessione_77561315` è **duplicata** alle posizioni 35-36) |
| 15297 eventi, 343 prompt | CONFERMATO | identici |
| opus-5 6933, opus-5-5 2413 | CONFERMATO | identici |
| Durata media 14,5 h, max 59,3 h | CONFERMATO | identici |

## 4. Blocco Mac (635 sessioni)

| Claim | Verdetto | Valore ricalcolato |
|---|---|---|
| 635 sessioni, 4328 turni Edoardo, 11988 turni Claude | CONFERMATO | identici (occorrenze `**Edoardo:**` nel testo: 4337; differenza di 9 dovuta alle sessioni troncate) |
| 16,93M caratteri, mesi 357/65/212/1 | CONFERMATO | identici |
| Progetti: whyemugba-server 254, WhyMail 151, home 149 | CONFERMATO | identici ("altri 34" non torna: il resto dei progetti comuni sono 81; metodo di raggruppamento ignoto) |
| Turni Edoardo: media 2933, sopra 1000 il 32,1% | NON VERIFICABILE | mio metodo: media 3099-3456, sopra 1000 il 34,4-40,4% (dipende da come si spezzano le sessioni troncate) |
| **"una sessione con 81 menzioni Apple, `20260529_0905`, e una da 38"** | **FALSO** | `20260529_0905` (cbead309) ne ha **39**. Le ~81 sono in `20260521_2118_home_34f2dff8`: **83** case-sensitive / **86** lower. `38` è `20260520_2203_home_69599de2`. Il json dice "34f2dff8 (81)" ma il conteggio è 83 |
| Sessione Mac nel campione `..._Open_Design_prebundled_750a4608` | **CORRETTO** | nome completo: `[CHIAVE RIMOSSA]` (lo studio/json lo hanno troncato) |
| Pattern Mac: correzione 73, agenti 321, video 93, memoria 74, urgenza 82, token 53 | NON VERIFICABILE | metodo "LETTURA" non dichiarato. **"clack 19" invece è ESATTO** (19 sessioni coi suoi messaggi che lo nominano). L'imprecazione PC "10 sessioni su 25" è **ESATTA** (10/25 col seed 42, parolacce nei suoi messaggi) |

## 5. Casi di studio e citazioni (12 sessioni)

Tutti i fatti principali sono **veri e verbatim**; gli errori sono di **attribuzione** (fatti veri spostati nella sessione sbagliata) e un paio di numeri inesistenti.

| Caso | Claim | Verdetto | Prova |
|---|---|---|---|
| candle 30/09 | "in base a cosa" ×11 smonta i test; 2 GB VRAM | CONFERMATO | verbatim |
| puffin 01/10 | "386 pezzi pronti"; 399 voti 61/137/201; "il voto mette in ordine, non toglie"; Vetrina 443 | CONFERMATO | verbatim |
| puffin 01/10 | **"pagina dei voti provata su iPhone 12, iPad 9 e PC, foto mandate a Whyed"** | **SPOSTATA QUI** (nello studio è nel caso sedgewick) | verbatim in puffin: "L'ho provato su iPhone 12, iPad 9 in verticale e in orizzontale, e su PC... Ti ho mandato le foto" |
| pelican 01/10 | 133 pagine; 17/22 (77%, prima 67%) | CONFERMATO | verbatim |
| wozniak 01/10 | -14,6 (LUFS) audio non normalizzato | CONFERMATO (nota) | `-14.6 LUFS, picco -2.4`; lo studio scrive "dB" (è LUFS) |
| wozniak 01/10 | **"(picco 0 dB già nell'originale)"** | **SPOSTATA** (la frase è di woolly 08/10) | woolly: "Audio pronto: 96000 campioni esatti, picco 0 dB già nell'originale (non l'ho toccato)" |
| wozniak 01/10 | **"voce 399 salvata a metà"** (nello studio è nel caso rosy) | **SPOSTATA QUI** | wozniak: "Ho salvato il punto in lista lavori, alla voce 399"; fine sessione per session limit |
| sedgewick 07/10 | "Ti ricordi"; "10 prove da 15 s in 10 stili"; "l'ultima volta mi hai deluso molto"; -66→-90 dB; 4 posti | CONFERMATO | tutte verbatim (68 occorrenze del titolo) |
| sedgewick 07/10 | iPhone 12 / iPad 9 | **FALSO qui** (è puffin) | in sedgewick l'iPad appare solo per il problema del rullino |
| woolly 08/10 | MPFB 2.0.17, hash ufficiale, VirusTotal 0/64, "non tocco la cartella delle chiavi", BLENDER_USER_RESOURCES, CODEX_HANDOFF, 280 MB CC0 | CONFERMATO | tutte verbatim, incluso "Non tocco la cartella delle chiavi: quel passaggio è stato bloccato, e senza l'ok di WhyEd non lo aggiro" |
| woolly 08/10 | Video con Whyed come modello 3D | CONFERMATO | "l'uomo della coppia è Whyed, con un modello 3D identico a lui" (memoria `modello-3d-di-whyed.md`, voce 555) |
| goofy 10-11/10 | 22 domande; "da 20 minuti controllava la sicurezza di HyperFrames... 2,7 milioni di token senza fare il video"; "un solo Codex, nella sessione che vedi tu" | CONFERMATO | tutte verbatim (22 = conteggio prompt meta) |
| goofy 10-11/10 | **"il mio credito è quasi finito: 96% della settimana usato"**, **"molla tutto, mi sa lo fai tu, ma sti finendo i crediti"** | **SONO QUI** (nello studio attribuite a cherny 14-15/10) | verbatim, 11/10 notte; "Se partissi adesso, mi fermerei a metà"; salvataggi "in STATO-CLAUDE.md e nella voce 583 della lista" |
| mochi 13/10 | AVVIO.md; StartLux 4B/9B e Rizzo Flow scaricati; f20 storpiata "in tutte e 3 le prove" e rigenerata a parte; video a 176 s; "il tempo del router di StartLux-4B è falsato, va rifatto a PC fermo" | CONFERMATO | tutte verbatim (tranne: vedi sotto) |
| mochi 13/10 | **"StartLux 4B pareggia Kev e in parte lo batte"** | **SPOSTATA** (la conclusione è di cherny 14/10) | in mochi solo setup e test avviato; in cherny: "StartLux-4B pareggia Kev a Valorant sul grado esatto (29) e lo supera sul vicino (79 contro 74)" |
| mochi 13/10 | "Rizzo Flow non entra nei 2 GB della GTX 1050: gira sul processore" + frase "potrebbe sembrare lento non perché ragiona peggio" | PARZIALE | GTX 1050 2 GB e Rizzo Flow su CPU: vero; la frase esatta "potrebbe sembrare lento..." non esiste in nessuna sessione (la sintesi "gira sul processore" è in cherny) |
| tulip 13/10 | "Questa cosa fa male agli occhi"; "la regia va a Opus, e io sono Sonnet. Non posso cambiare modello da qui: scrivi /model e scegli Opus" | CONFERMATO | verbatim |
| tulip 13/10 | **"motion blur (media di 2 sottoquadri a 30 fps)"** (nello studio è nel caso cherny) | **È QUI** | verbatim, sonnet-5-5 13/10 16:54; cherny ha l'equivalente "cattura a 60 fps, miscela a 30" |
| rosy 13/10 | 17 domande; 23 chiamate ad agenti (VERO: Agent lancio 23 nella sessione); 28 illustrazioni Apple di Haiku; sciame di 10 Haiku; Blender ~1 minuto a fotogramma | CONFERMATO | tutte verbatim ("Lo sciame di 10 Haiku ha finito la ricerca") |
| rosy 13/10 | **"il lavoro si ferma al 97% dei crediti"** | **FALSO** | "97%" non esiste in nessuna sessione. Rosy: Whyed "siamo 43% giornaliero quasi finito e il settimanale in un giorno al 33%"; il 96% è di goofy |
| rosy 13/10 | **"fondamenta di tutto"** (nello studio è nel caso cherny) | **È QUI** | verbatim: "queste saranno la fondamenta di tutto anche il processo opus poi sonnet haiku" (Whyed, 14/10 01:15) |
| cherny 14-15/10 | 45 domande; render 60 fps poi motion blur; contact sheet affiancata al video 22; 3:19 29,3 MB; voce 174,9 s in 31 frasi; 20/30 falso corretto a 18/30; regole da 10 a 15 a 17; STATO-CLAUDE.md e voce 583 | CONFERMATO | tutte verbatim ("indovinano 18 richieste su 30, non 20... la voce dice ancora venti... diventa Diciotto giuste su trenta"; "La voce del video è la 583") |
| cherny 14-15/10 | **"f26 completata (RAM 11,6 GB)"** / "la frase 26 completa le tre prese" | **FALSO** | "11,6 GB" non esiste in nessuna sessione (RAM citate: 13,7 / 14,8 / "sotto 3 GB"; in mochi 21 GB). "tre prese": unica occorrenza è "la voce è a 3 prese su 8", altro contesto |
| cherny 14-15/10 | "96% della settimana usato" e "molla tutto..." e "fondamenta di tutto" e "2 sottoquadri" | **FALSO qui** (sono di goofy e rosy/tulip, vedi sopra) | il 14/10 cherny ha invece "questo 4% settimanale rimanente" (coerente: 96+4=100) e "le 17 regole le ho rilette solo adesso" |

## 6. Configurazione `.claude`

| Claim | Verdetto | Prova |
|---|---|---|
| Memoria: 349 file | **CONFERMATO** | 343 `.md` + 6 backup = 349 esatti |
| `regole-whyed-14-10.md`: le 17 regole | CONFERMATO | il file esiste, 44 righe, 17 regole numerate |
| MEMORY.md righe rosse (FONDAMENTA, VIDEO VELOCE UNA LINEA, METODO OPUS SONNET HAIKU OPUS, BRIEF = SI FA, ORDINE 01/10, MAI SCRITTE GIAPPONESI) | CONFERMATO | tutte presenti (con la virgola nei titoli reali) |
| whymotion.md: 7 versioni in 7 giorni | **CONFERMATO** | 7 backup reali, dal 07/10 16:43 al 14/10 01:15, righe 121→154; il diff del json combacia coi file |
| hook.cjs soglie 120k, 200k, 300k token | CONFERMATO | `scripts\contesto\hook.cjs` contiene 120000/200000/300000 **e anche 400000** (non citata) |
| settings.json con registro.js, contesto/hook.cjs, coucou | CONFERMATO | hooks UserPromptSubmit/SessionStart confermati; anche statusline.js |
| Comando /iwhy in `E:\Lavori\protesi\iwhy` (profilo.md, risposte.md, registra.js) | CONFERMATO | cartella e file esistono |
| CLAUDE.md riscritto il 01/10, i backup restano | CONFERMATO | `.bak-0110` (63 righe) + `.bak-0710-haiku` (34 righe, identico all'attuale); mtime attuale 07/10 per la riga Haiku |
| Plans: buzzing-launching-quokka, serialized-roaming-shell, transient-nibbling-cherny | CONFERMATO | i 3 file esistono |
| Copia del Mac in `E:\Cervello\1 DAL MAC` | CONFERMATO | esiste |
| "4 fotogrammi al secondo" (14/10) | CONFERMATO | verbatim in cherny 12:34-12:35; regola salvata in `feedback-atto1-troppo-apple-metterci-del-nostro.md` |
| profilo-cognitivo: WISC 142 vs 85, "mai pubblicarlo" | CONFERMATO | referto ASL 2013-2015; "Mai mettere questi dati in paper pubblici o repo" |
| Pinza "snowball" | CONFERMATO | in `principio-operativo-whyed.md` |

---

## Correzioni da fare allo studio (in ordine di gravità)

1. **Date di ingresso dei modelli.** opus-5-5: **22/09** (non 24/09). sonnet-5-5: **01/10** (non 02/10).
2. **Gusci: precisare il totale.** Nel campione lo studio dice bene (2 su 25 attuale; 16 su 25 vecchie). Il totale del PC attuale è **17** cartelle guscio: 15 datate `0000-00-00` + quelle del 09/10 e 15/10, tutte vuote (aggiungere, non c'è nello studio).
3. **Attribuzioni dei casi, da spostare:**
   - "iPhone 12, iPad 9, foto mandate" → **puffin 01-02/10** (non sedgewick).
   - "voce 399" → **wozniak 01/10** (non rosy). "picco 0 dB già nell'originale" → **woolly 08/10** (non wozniak).
   - "96% della settimana usato" e "molla tutto, mi sa lo fai tu, ma sti finendo i crediti" → **goofy-moth 10-11/10** (non cherny).
   - "fondamenta di tutto" → **rosy 14/10 01:15** (non cherny).
   - "media di 2 sottoquadri a 30 fps" → **tulip 13/10** (in cherny resta il concetto 60→30).
   - "StartLux 4B pareggia Kev e in parte lo batte" → **cherny 14/10** (in mochi solo il via ai test).
4. **Numeri inesistenti da eliminare o sostituire:**
   - "stop al 97% dei crediti" (rosy): non esiste; il dato reale di rosy è il **33% settimanale in un giorno** (13/10); il 96% è goofy.
   - "RAM 11,6 GB" e "tre prese" per f26 (cherny): non esistono; usare **13,7-14,8 GB liberi** e "voce a 3 prese su 8".
   - Massimi prompt dei campioni: non 2339/4609/25103, ma **27817 / 37415 / 60335**.
5. **Apple sul Mac.** Le ~81 menzioni sono in **34f2dff8 (83/86)**, `0905` ne ha **39**; il "38" è `69599de2`. Sistemare anche il nome troncato della sessione `750a4608` (manca `Applications_..._app_Contents_Resources_app`).
6. **Unità:** -14,6 è in **LUFS** (lo studio dice "dB").
7. Minori: prompt corti 14,5% (non 15,1%); aperture 96/9 (non 93/15); "perche" 350; INDICE vecchie 51 voci con 1 duplicato (non 50 pulite); giorni UTC/ore locali da dichiarare.

## Aggiunte (vere, assenti nello studio)

- hook.cjs ha anche una **quarta soglia a 400.000** token, oltre a 120k/200k/300k.
- L'`INDICE.json` delle vecchie contiene **una voce duplicata** (posizioni 35-36) e 51 voci per 50 cartelle.
- La sessione `2026-10-15_serialized-roaming-shell` (17/10) è la più lunga per compattazioni (**32**) e contiene 7 occorrenze di "picco 0" sul lavoro audio Ableton: è materiale per un caso studio nuovo (DAW, non video).
- La serie "voce 583" è un filo continuo goofy→cherny: salvata la notte dell'11/10 in goofy ("la voce 583 della lista"), ripresa il 14/10 in cherny ("La voce del video è la 583... in DA FARE ORA").
- `feedback-atto1-troppo-apple-metterci-del-nostro.md` è il file che contiene la regola dei 4 fotogrammi al secondo.

## Giudizio complessivo

**Lo studio è sostanzialmente affidabile e verificato al ~93%.** Tutti i numeri grandi del PC attuale (eventi, caratteri, modelli, tools, keyword, ore, errori), il blocco vecchie, il blocco Mac (sessioni, turni, caratteri, progetti) e la configurazione sono **ricalcolati identici**. Il campione seed 42 è **riproducibile al 100%** (un unico flusso Random(42)), che è la prova più difficile che esista e regge. Le citazioni dei 12 casi sono quasi tutte verbatim.

I problemi non sono nelle statistiche ma nelle **attribuzioni dei racconti**: 6 fatti veri sono finiti nella sessione sbagliata (contigue di date, quindi facili da confondere) e 4 numeri non esistono nei dati (97%, 11,6 GB, "tre prese", i 3 massimi prompt). Le date dei modelli e i gusci sono errori puliti e correggibili.

**Tre punti deboli:**
1. **Il campione: i numeri dei massimi sono sbagliati tutti e 3** (2339/4609/25103 contro 27817/37415/60335). Se cade il campione, cade la parte più difficile da verificare: da correggere prima di pubblicare.
2. **Le attribuzioni per caso si spostano di 1-4 giorni** tra sessioni sorelle (puffin↔sedgewick, goofy↔cherny, mochi↔cherny, rosy↔wozniak↔goofy). Il racconto regge, ma chi controlla trova subito gli scambi: da riallineare tutti insieme.
3. **Metodi non dichiarati per i pattern di tono** (correzione 73, agenti 321, ecc.): non riproducibili; solo "clack 19" e "10 sessioni su 25" tornano esatti. O si pubblica il metodo, o si tolgono.

---

Firma: verifica indipendente, 17/10/2026. Script usati: `verif-pc-attuale.py`, `verif-cartelle-pc.py`, `verif-vecchie-mac.py`, `verif-citazioni-1..12.py`, `verif-config-1..3.py`, `verif-pattern-1.py` (in `C:/Users/[utente]\AppData\Local\Temp\opencode\`).
