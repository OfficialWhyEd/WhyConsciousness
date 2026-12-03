# STUDIO CODEX PROFONDO

Distillazione completa di tutte le sessioni Codex di Whyed (Edoardo Porcu).
Data dello studio: 17/10/2026.

## Fonti e metodo

- Archivio Traccia: `E:\Dev\WhyConsciousness\MATERIALE\TRACCE-CODEX` (609 sessioni, 43.143 eventi, dal 14/09/2026 al 16/10/2026).
- Configurazione: `C:/Users/[utente]\.codex` (AGENTS.md, config.toml, automations, memories, 103 skill).
- Controprova vecchio PC: 11 ID ritrovati identici nelle due copie (01a0cb1a, 01a0e7a5, 01a0ea13, 01a0ed4f, 01a0ef88, 01a0f984, 01a0fcac, 01a0fef8, 01a0ffe9, 01a0ffee, 01a12c6e). L'archivio è coerente.
- Metodo: conteggi deterministici sul jsonl (script `stats_codex.py`), campione stocastico con seed dichiarato 1337 (60 sessioni lette una per una), casi di studio mirati.
- Tutti i numeri completi stanno in `E:\Dev\WhyConsciousness\MATERIALE\STUDI\dati-codex.json`.

---

## 1. Numeri generali

- Totale: **609 sessioni**, **43.143 eventi**, **27 giorni** di attività (26 con nuovi avvii: il 16/09/2026 la sessione 01a0a6fc-5e67, iniziata il 15/09 alle 23:32, produce 638 eventi) (14/09/2026 al 16/10/2026).
- Scoperta importante: **417 sessioni su 609 (68%)** sono sessioni del solo sistema di revisione automatica (`codex-auto-review`). Il lavoro vero sta in circa **192 sessioni**.
- Periodi:
  - set: 236 sessioni, 16.652 eventi, 2.369 prompt.
  - ott 1-10: 246 sessioni, 20.779 eventi, 4.597 prompt.
  - ott 11-17: 127 sessioni, 5.712 eventi, 1.557 prompt.
- Prompt scritti o dettati da Whyed: **~750** (713 scritti a mano con regola dichiarata — fuori revisioni automatiche, iniezioni AGENTS.md, wrapper di sistema, blocchi tecnici e messaggi consegnati da Claude Code — più 15 dettati vocali e ~25 con sole immagini, stima del controllo di secondo livello del 17/10). L'**81%** dei **8.523** prompt registrati (6.941) è la revisione automatica interna: il ciclo "The following is the Codex agent history..." che riparte a ogni approvazione. Il valore precedente ≈7.974 contava le revisioni come sue.
- Eventi per tipo: risposte 9.748, uso strumenti 10.393, risultati 10.391, prompt 8.523, **pensieri cifrati 12.760**, pensieri in chiaro 3.733, compattazioni 338, frammenti di contesto 95, credenziali oscurate 21, errori 17. I 7 tipi del tracciato sommano esattamente 43.143; pensieri cifrati, frammenti di contesto e credenziali oscurate NON fanno parte dei 43.143 (stanno nella raccolta, esclusi dal jsonl: la lista intera somma 56.019).
- Autori: Codex 23.874 eventi, sistema 10.746, Whyed 8.523.
- Modelli (eventi): **gpt-6.1-sol 17.108** (il principale), codex-auto-review 15.880 (il revisore), gpt-5.6-sol 5.766 (fase set), gpt-6-astra 650, gpt-6-luna 288.
- Strumenti più usati: exec 8.098, js 1.387, send_message 333, sleep 170, wait 157, wait_agent 94, **spawn_agent 51** (subagenti), request_user_input_async 47, followup_task 39.
- Giorni di picco: 28/09 (59 sessioni), 04/10 (48), 29/09 (47), 12/10 (46), 23/09 e 03/10 (45). Dopo il 14/10 crollo: 4 sessioni il 15/10 e 3 il 16/10, quasi tutte automazioni: il 16/10 alle 17:36 parte anche una sessione gpt-6-luna (01a1455b-e8f4) che resta vuota (2 domande, 0 risposte, 0 strumenti).
- Temi (sessioni per parola chiave): claude_quota 378, ricerca_esplorazione 365, repo_installazioni 323, debug_guasti 307, whymotion_video 270, social_pubblicazione 202, app_why 178, audio_musica 164, modello_locale 143, pc_sistema 59, notch_windows_ui 37. 164 senza tema (spesso revisioni).
- Luogo di lavoro: 478 sessioni partono da `C:/Users/[utente] (la home). Il resto da E:\Dev, E:\01 Audio, o dalla cartella scratch `Documents\Codex`.
- Durata mediana di una sessione: circa **6 minuti**. Densità media: **71 eventi** per sessione.
- Fork: 32 sessioni continuano un altro thread. Subagenti: 103 chiamate nel set, 354 nel ott 1-10, 75 nel ott 11-17.

---

## 2. Come Whyed usa Codex: tecniche e pattern

1. **Regole iniettate ovunque.** Quasi ogni sessione si apre con lo stesso testo: AGENTS.md. Le regole viaggiano con il modello, non si rispiegano. Prova: 01a11b95-5056, 08/10/2026.

2. **Automazioni (heartbeat).** Tre automazioni trovate in `C:/Users/[utente]\.codex\automations`:
   - `whymotion-aggiornamento-trend-social`: ogni giorno alle 10:00, mai pausata dal 08/10 al 16/10. Ha funzionato 9 giorni di fila. Prova: heartbeat nei prompt di 01a11759-043e, 08/10 al 16/10.
   - `supervisione-ti-ricordi`: nata l'08/10 alle 15:25 come controllo ogni 5 minuti, poi spostata alle 3:05 di notte, poi in pausa. Prova: 01a11b95-5056, 08/10.
   - `pubblica-recap-e-programma-whylocallm`: creata il 10/10 alle 01:39 per pubblicare su YouTube (la pubblicazione è programmata ogni giorno alle 19:00), in pausa. Prova: heartbeat in 01a12057-5f02, 10/10.

3. **Le automazioni tornano nella stessa sessione.** Ogni automazione ha `target_thread_id`: la trend social vive in 01a11759-043e, la supervisione in 01a11b95-5056, la pubblicazione in 01a12057-5f02. Ogni battito è un prompt nello stesso thread.

4. **Gestione delle quote ossessiva e precisa.** Whyed controlla i limiti prima di ogni lavoro. Prova: 01a0f7ab-adf5, 01/10, "Il budget Codex è al 35% delle 5 ore e all'83% settimanale. Claude è al 100% delle 5 ore: procedo qui, senza avviare sessioni Claude". E 01a11d19-4da3, 08/10 22:01, "La quota Codex è ora al 2% sulle 5 ore".

5. **Strategia dei due reset.** Si consumava il limite fino al 2-3% e si aspettava il reset di Claude e di Codex. Prova: 22/09, "il reset si sblocca il tuo alle 4:50 e claude alle 6, ci aspetta una notte di fuoco". Regola scritta nell'automazione: "Ripresa SOLO DOPO ENTRAMBI i reset di 5 ore. Non consumare un reset manuale". Prova: supervisione-ti-ricordi, 10/10.

6. **Messaggi in coda durante il blocco.** Quando arrivava "You've hit your usage limit" Whyed continuava a scrivere e poi faceva rileggere tutto. Prova: 01a0f7ab-adf5, 01/10, "Continua leggendo tutti i messaggi in ordine da quando si è bloccato il limit session". E 01a11d19-4da3, 09/10, "rileggendo ogni singolo messaggio che è stato mangiato del limite ci saranno circa 12 messaggi non completati".

7. **Subagenti e messaggeria interna.** `spawn_agent` 51 volte, `send_message` 333 volte verso agenti tipo "direzione_copertine", "controllo_abbinamenti". Prova: conteggi strumenti in dati-codex.json, sessioni 08-10/10. Le sessioni parallele hanno nomi veri: "whyed-f5", "whyed-c2". Prova: 01a11b95-5056, 08/10.

8. **Skill caricate prima del lavoro.** 103 skill in `C:/Users/[utente]\.codex\skills`. Codex le annuncia nel primo messaggio. Esempi ricorrenti: i-have-adhd, claude-usage, verification-before-completion, hyperframes, motion-doctrine, usage-limit-reducer. Prova: risposte in 01a11759-043e e 01a0f7ab-adf5.

9. **Memoria a Task Group.** `memories\MEMORY.md` (2.125 righe) contiene gruppi di lavoro con sezioni "User preferences", "Reusable knowledge", "Failures and how to do differently". Esempi: "Claude Code context-lightening audit", "WhyEd Archive publishing", "WhyLocalLM System One 15-second HyperFrames proof". Le risposte citano la memoria con `<oai-mem-citation>`. Prova: risposta in 01a11d19-4da3, 08/10.

10. **La lista unica come stato condiviso.** `node E:\Lavori\segna.js` appare in continuazione: voce #539 (repertorio social WhyMotion), #558 (archivio YouTube), #380 (lyrics). Codex la legge e la aggiorna da solo. Prova: #539, #537 e #380 in 01a11759-043e (07/10); #558 in 01a12057-5f02 (09/10).

11. **Browser e computer-use reali.** Profili Chrome con nome (Edoardo, WhyEd Archive), Instagram, YouTube Studio, Gemini per le immagini. Prova: 01a12057-5f02, 09/10, "Ho aperto Chrome nel profilo WhyEd Archive".

12. **Revisione automatica come sistema separato.** Ogni azione sensibile passa da un secondo modello (`approvals_reviewer = "auto_review"`) che risponde in JSON con `risk_level`, `user_authorization`, `outcome`, `rationale`. Il 68% delle sessioni nasce da qui. Prova: config.toml (approvals_reviewer = "auto_review") e la prima sessione auto-review, del 14/09/2026 (primo giorno dell'archivio).

13. **Controlli di sicurezza duri.** Firma npm, hash SHA-256, VirusTotal prima di installare. Con VirusTotal in errore 429 è servita un'eccezione esplicita di Whyed. Prova: 01a0f7ab-adf5, 01/10.

---

## 3. Scoperte stocastiche (seed 1337)

Metodo: 20 sessioni estratte per fascia (set, ott 1-10, ott 11-17) con `random.Random(1337)` unico e tre estrazioni sequenziali su liste ordinate. Le 60 sessioni sono state lette una per una. Il metodo è ripetibile e registrato in dati-codex.json.

Scoperte principali:

1. **Il campione conferma la scoperta dei revisori automatici.** In ott 11-17, 18 sessioni su 20 sono di sola revisione. Nel set, 13 su 20 (ott 1-10: 14 su 20).
2. **Sessioni guscio vuoto**: solo una compattazione, zero domande e zero risposte. Nel campione ott 11-17 sono **10 su 20**. Prova: 01a13559-4390, 01a13275-739d, 01a12de3-4414, 01a12ab8-a46b, 01a1408a-e55f, 01a13537-64d8, 01a13b6e-8581, 01a13278-c413, 01a13279-11b3, 01a12d56-28ad (13-15/10).
3. **Le domande di Whyed sono scritte di getto**: italiano veloce, errori di battitura, energia e ironia. Esempio: "Dai per favore ma perché ti blocchi... TI DO I PERMESSI IO ESPLICITI" (01a12057-5f02, 09/10).
4. **Il lavoro vero nel campione è vario**: parere di design su 8 fogli numerati con controllo dei trattini vietati (01a0ede5-fb67, 29/09), critica da art director per il sito Octo (01a0ee33-860b, 29/09), connectome del FruitFly Lab (01a0cde6-6ec2, 23/09), controllo del credito di Claude (01a0f037-f7d3, 30/09), esecutore notturno per slot-web-pro con 90 chiamate (01a0d510-dd4f, 24/09), audit VST di Ableton via AbletonOSC (01a124ff-110f, 10/10), WhyJapan intero backend e frontend (01a1326f-0491 e 01a1326f-2a93, 12-13/10).
5. **Sessioni di audit con solo le regole**: audit veloci in sola lettura con AGENTS.md e i plugin nel contesto. Prova: 01a125f3-89d0 (10/10, "Audit completato in sola lettura. Ho inviato al task principale i riferimenti riga per riga", figlia di 01a12057-5f02) e 01a124ff-110f (10/10, ricerca opzioni AbletonOSC, figlia di 01a1205d-2d02).
6. **I pensieri in chiaro sono brevi note in inglese** di pianificazione: "Assessing...", "Planning...", "Evaluating...". Il resto è cifrato.

Sessioni campionate, set (20 su 236):

l_2026-09-29_01a0ea11-2c7b, l_2026-09-28_01a0e8f8-aa21, l_2026-09-29_01a0ede5-fb67, l_2026-09-24_01a0d510-e8f1, l_2026-09-28_01a0e904-ca8f, l_2026-09-28_01a0e904-e480, l_2026-09-29_01a0ee33-860b, l_2026-09-23_01a0cde6-6ec2, l_2026-09-29_01a0eeda-c2c4, l_2026-09-30_01a0f037-f7d3, l_2026-09-24_01a0d3fd-73d2, l_2026-09-28_01a0e4ee-5e46, l_2026-09-29_01a0ea17-9e61, l_2026-09-29_01a0ef0c-0f0c, l_2026-09-24_01a0d510-dd4f, l_2026-09-30_01a0f413-8f45, l_2026-09-24_01a0d190-576e, l_2026-09-28_01a0e50e-2d41, l_2026-09-29_01a0ed8c-5cb9, l_2026-09-23_01a0cf8e-f5f6.

Sessioni campionate, ott 1-10 (20 su 246):

l_2026-10-09_01a12057-5f02, l_2026-10-08_01a11b5e-f123, l_2026-10-10_01a12337-8e71, l_2026-10-10_01a125f3-89d0, l_2026-10-03_01a101f8-eef1, l_2026-10-01_01a0f8d1-c603, l_2026-10-04_01a10431-5314, l_2026-10-09_01a1211e-936d, l_2026-10-07_01a11759-043e, l_2026-10-03_01a1045e-0b3d, l_2026-10-10_01a12520-5098, l_2026-10-01_01a0f635-40b1, l_2026-10-04_01a104f1-bdc7, l_2026-10-08_01a11c1b-bdd3, l_2026-10-08_01a11b95-9cbc, l_2026-10-03_01a10169-6429, l_2026-10-10_01a124ff-110f, l_2026-10-04_01a10428-4093, l_2026-10-09_01a120c6-789f, l_2026-10-09_01a11dbb-1e19.

Sessioni campionate, ott 11-17 (20 su 127):

l_2026-10-13_01a13559-4390, l_2026-10-12_01a12d95-f412, l_2026-10-13_01a13275-739d, l_2026-10-11_01a1289c-a061, l_2026-10-14_01a13968-eede, l_2026-10-12_01a12de3-4414, l_2026-10-12_01a1326f-0491, l_2026-10-11_01a12ab8-a46b, l_2026-10-12_01a13046-71b0, l_2026-10-11_01a12c6f-1ad6, l_2026-10-15_01a1408a-e55f, l_2026-10-11_01a12b77-9331, l_2026-10-13_01a13537-64d8, l_2026-10-14_01a13b6e-8581, l_2026-10-12_01a12d96-bb40, l_2026-10-13_01a13278-c413, l_2026-10-13_01a13279-11b3, l_2026-10-14_01a13bd6-9e4e, l_2026-10-12_01a1326f-2a93, l_2026-10-12_01a12d56-28ad.

---

## 4. Caso A: WhyMotion

Cos'è: il marchio/agente video di Whyed. Videoclip "Ti ricordi" (133,8 secondi, 1080p30), repertorio meme e trend social, base componenti per motion graphics.

- **01/10, 01a0f7ab-adf5.** Parte il paper approfondito su motion design e codici. Codex installa la CLI 21st.dev con eccezione firmata da Whyed (VirusTotal dava errore 429), archivia oltre **28.000 file** di sorgenti e documentazione, produce un paper PDF. Al 04/10 Whyed ha votato **circa 400 componenti** e chiede il controllo.
- **07/10, 01a11759-043e.** Whyed riorganizza il lavoro: "Siccome non voglio appesantire... Claude controlla le cose da fare più importanti divise in argomenti". Nascono 5 argomenti apribili nella lista, verificati con click reali. Nasce la precisazione sui meme: "meme significa cultura internet generale... non ridurre tutto a Claude, quote, coding o agenti". Qui nasce l'automazione trend social.
- **L'automazione lavora 9 giorni di fila** (08/10 al 16/10). Ultimo report letto: 15/10, "48 schede meme/formati, 12 audio, nessun duplicato. Mystery of Love: 226 creazioni ad alta copertura in 7 giorni". Prova: risposta in 01a11759-043e, 15/10.
- **08/10, 01a11b95-5056.** Arriva l'handoff "HANDOFF CHATGPT -> CODEX | WHYED - TI RICORDI" (dalla chat ChatGPT alla macchina, cartella `E:\Dev\WhyMotion-Kit\lavori\lyrics-ti-ricordi\`). Codex fa l'audit in sola lettura: trova 20 prove brevi, nessuna scena del videoclip completo; scopre un rischio nell'export (`finisci.mjs` applica normalizzazione e limiter all'audio, ma la regia vuole l'originale; MP3 320 kbps, 48 kHz, 133,773 secondi).
- **La regola dei ruoli**: "CLAUDE REALIZZA IL VIDEO, CODEX ORCHESTRA E ASCOLTA LE SUE OBIEZIONI". Prova: heartbeat in 01a11b95-5056, 08/10 16:16.
- **La qualità non convince.** Whyed: "É brutto forte il video ahahah però dai almeno ci ha provato" (08/10 15:41) e "io pensavo a qualcosa di molto più figo... sto sprecando token" (08/10 17:21). Il video finisce, ma il giudizio resta duro.
- **09/10, 01a11d19-4da3.** Prosegue la "extended version". Problemi: Claude risulta inattivo e il messaggio era in inbox non letta ("Ho chiuso il turno troppo presto"); Whyed manda 3 foto del modello e detta regole nuove: stile misto tipo Valorant, foto reali; regola Astra: "da usare POCHISSIMO e MAI sprecato". Poi 12 messaggi mangiati dal limite da rileggere. Alle 10:29: "minchia non ci siamo per nulla... ma che cavolo state facendo".
- **La coda del caso**: il target dell'automazione di supervisione è la sessione 01a11b95-5056; l'automazione chiede di riprendere "SOLO DOPO ENTRAMBI i reset" e di non bruciare i reset manuali.
- Materiali citati: `E:\Dev\WhyMotion-Kit\manuale\13-social-meme-e-claude.md`, `E:\Dev\Opus55-riferimenti\03_RICERCHE\2026-10-07-social-claude\01-RICERCA.md`, voti componenti in `voti.json`.

---

## 5. Caso B: System One (video WhyLocalLM)

Cos'è: la prova di 15 secondi del video WhyLocalLM, in HyperFrames, dentro `E:/Dev/WhyLocalLM/system-one`. Qui i ruoli sono invertiti: **il video lo dirige Claude, Codex lo costruisce**. File guida: REGIA.md e SCENEGGIATURA.md (sopra tutto), CODEX-VIDEO.md (le istruzioni di esecuzione).

- **11/10, ore 03:44, 01a128a1-a440.** Prima sessione: legge CODEX-VIDEO.md, monta la composizione f00-f03, check statico con 0 errori, ramo "continuità degli oggetti": card rossa, W, richiesta, griglia, caricamento. La revisione automatica blocca `npx --yes` e chiede la verifica del pacchetto.
- **03:51, 01a128a8-59b4.** Sessione spostata nel remote control: "Claude: ti ho spostato nel remote control perché Whyed ti veda dal telefono. Continua esattamente da dove eri". Regole: "Niente audit di sicurezza", "il credito è poco". Correzioni: 2 sovrapposizioni di testo, terza card tagliata al primo frame, la W troppo aperta. Check finale: **0 errori** di runtime, layout e contrasto.
- **04:04, 01a128b4-259a.** Terza sessione: "Continuo sessione codex orchestrata da Claude". Il check passa una seconda volta. La voce OmniVoice è alla frase **26 di 31**: il render resta in attesa, con arresto automatico se la RAM libera scende sotto **3,5 GB**. Regola operativa: un solo processo pesante alla volta.
- **Verifiche di sicurezza fatte bene**: HyperFrames 0.8.98 verificato (firma npm valida, 552 file corrispondenti), componenti del copione sotto voto 8 sostituiti e annotati (`chat-message` -> `chat-thread`, `code-terminal-run` -> `inline-highlight`).
- **Le due sessioni speculari di revisione**: 01a128a1-d457 e 01a128b4-8d01 controllano in parallelo ogni azione delle sessioni di lavoro.
- **Radici, 03/10, 01a0ff1c-d5e9.** La scelta del modello locale: PC verificato (Ryzen 7 5700X, 32 GB RAM, GTX 1050 con 2 GB). Modelli trovati: Qwen3.6 35B A3B Q4_K_M e GPT-OSS 20B. Regola: tutti i modelli su E:. Per il controllo a distanza nasce l'idea Hermes su Telegram. Parole di Whyed: "addestreremo con Claude e codex per fare fine tuning e allineamento".

---

## 6. Il flusso Claude + Codex: timeline

Premessa scritta in AGENTS.md: "Due AI sullo stesso PC (Codex e Claude Code, fino al 14/10/2026)". La memoria di Claude è leggibile ma non modificabile. La lista `E:\Lavori` è lo stato comune. I due strumenti lavoravano a turni, coordinati da Whyed.

Numeri del flusso: **375 dei ~750 prompt scritti a mano** citano Claude, quota o crediti. Il vecchio 3.405 era gonfiato: le revisioni automatiche incollano la conversazione, che parla di Claude di continuo. Dopo il 14/10 spariscono i prompt umani; i battiti automatici nominano ancora Claude fino al 16/10.

Timeline con prove:

- **22/09**: prima strategia dei reset. "il reset si sblocca il tuo alle 4:50, claude alle 6, ci aspetta una notte di fuoco".
- **30/09, 01a0f037-f7d3**: Claude brucia il credito giornaliero "in meno di 15 minuti". Whyed a Codex: "puoi controllare?" e "gravissimo lo sta recuperando l'altra sessione". Il conflitto tra i due strumenti è documentato nelle risposte: "Qui ho sbagliato io: dovevo comunicare il richiamo... la collaborazione deve aiutarti".
- **30/09**: nasce la strategia del taglio al 2-3%: "quando lo stiamo per finire abbiamo il reset... lo facciamo verso il 3/2%" più il reset settimanale da attivare con cura.
- **01/10, 01a0f7ab-adf5**: arbitraggio esplicito delle quote (35% / 83% / 100%). Nel `history.jsonl` si leggono i blocchi veri: "You've hit your usage limit... try again at 7:12 PM". Whyed scrive comunque e poi fa rileggere la coda.
- **02/10**: le idee per WhyOffice "da shiftare in maniera giusta a Claude" (01a0f984, registrato in history.jsonl). Codex fa da ponte tra i due mondi.
- **03/10**: piano B dichiarato: "quando finisce la quota di Claude il piano di codex deve essere pronto così possiamo testarlo".
- **04/10**: la lista FOCUS di Claude entra in Codex (regola: massimo 5 voci in ORA, una voce nuova entra solo se ne esce un'altra).
- **07/10, 01a11759-043e**: Codex riorganizza il lavoro di Claude per argomenti, per non appesantirlo. Nasce la trend social di WhyMotion.
- **08/10, 01a11b95-5056**: handoff "Ti ricordi". Ruoli scritti: Claude realizza, Codex orchestra e ascolta le obiezioni.
- **09/10**: attesa congiunta. "Anche Claude quindi aspetta e riprendi quando sia Claude che tu avevate tutti e due il reset" e "attenzione c'è un'altra sessione a lavoro".
- **10/10**: l'automazione di pubblicazione si blocca per il limite giornaliero di YouTube: "Se la quota o il browser sono ancora bloccati, comunica il motivo senza dichiarare pubblicato o programmato". Prova: automazione pubblica-recap-e-programma-whylocallm.
- **11/10**: per System One i ruoli si invertono: Claude dirige, Codex esegue alla lettera. Prova: 01a128b4-259a "Continuo sessione codex orchestrata da Claude".
- **12/10**: prompt di visione a Codex ("devo precisare una cosa fondamentale... il criterio principale deve essere il potenziale di guadagno"). Parte WhyJapan.
- **13/10**: la revisione automatica blocca l'accesso a Instagram per il logo di WhyJapan: "la revisione automatica ha bloccato l'accesso".
- **14/10**: ultimo giorno di lavoro reale (16 sessioni, confermate al numero). Dopo restano quasi solo i battiti: 15/10 e 16/10 a prevalenza automazioni (il 16/10 una sessione luna resta vuota).

Il metodo di Whyed in una riga: due AI con ruoli espliciti, quote contate, reset aspettati, una lista sola, e i risultati verificati uno per uno.

---

## 7. AGENTS.md e configurazione: il metodo scritto

**AGENTS.md** (105 righe di contenuto, 11 sezioni numerate da 0 a 10). Prima riga: "Sono le stesse regole che usa Claude Code, costruite in mesi di lavoro. Non sono preferenze: sono regole."

- Sezione 0, chi è: Edoardo Porcu, 25 anni, Elmas (Cagliari), tecnico del suono. "Non scrive una riga di codice a mano." iPhone, PC Windows con dischi C: e E:. Segue spesso la sessione dal telefono.
- Sezione 1, regola madre: "lui pensa a COSA, tu a tutto il resto". Non chiedergli di aggiornare niente. Non lasciargli macerie. Niente file da cliccare. Esegui tutto tu.
- Sezione 2, come parlargli (dislessico, memoria di lavoro bassa): corto, una domanda per volta, numeri in grassetto, **mai trattini lunghi**, italiano anche con errori di battitura senza correggerlo.
- Sezione 3, la lista: una sola, `E:\Lavori`, comanda lui ma "la penna ce l'hai tu". DA FARE ORA, più avanti, lascia stare. Si aggiorna con segna.js, mai a mano.
- Sezione 4, due AI: memoria di Claude leggibile ma non modificabile; non pestarsi i piedi (guardare la data di modifica dei file).
- Sezione 5, onestà: le tre falle di un'AI sono "contesto, memoria, onestà". "Fatto" solo dopo averlo provato come lo usa lui. "Cercare prima di negare". Mai ricominciare da zero.
- Sezione 6, regole del PC: ogni file scaricato si controlla prima (firma, VirusTotal, hash); niente processi inutili; Discord intoccabile; Ableton non si aggiorna a metà; "il meglio del meglio" (prima cercare cosa esiste); l'ordine delle cartelle si decide prima; chiavi in `E:\Chiavi`; audio sempre 24 bit 48 kHz; cose integrate, non ponti.
- Sezione 7, grafica: stile giapponese minimale, riferimento Instagram `morrre.dsgn`, immagini con Gemini, mai ritoccare a mano, mascotte Aphelios, Remotion bannato per i video.
- Sezione 8, messaggi a persone vere: WhatsApp mai dal browser, solo da `E:\Dev\WhatsAppInvio`; mai risposte istantanee; non gli si manda email (23.000 non lette).
- Sezione 9, già deciso: Cowork scartato, Kraken stop, mouse 125 Hz limite fisico, RAI non chiedere.
- Sezione 10, prima di chiudere: `segna.js fatto` / `nuovo`, percorsi chiari, sempre un modo per tornare indietro.

**config.toml** (182 righe). Punti che raccontano il metodo:

- Modello: `gpt-6.1-sol`, `model_reasoning_effort = "low"` (risparmio), ma i pensieri restano registrati (`show_raw_agent_reasoning = true`).
- Approvazioni: `approval_policy = "on-request"` con `approvals_reviewer = "auto_review"` (il revisore JSON).
- Sandbox: `workspace-write`, su Windows "unelevated". 23 cartelle di progetto dichiarate "trusted".
- Plugin attivi: browser, computer-use, unified-computer-use, visualize, documents, pdf, spreadsheets, presentations, template-creator, chrome, code-review.
- Server MCP: `node_repl` (il motore di exec e js) e `21st` (`https://21st.dev/api/mcp`).
- `features.memories = true` e status line con `five-hour-limit` e `weekly-limit`: i limiti sempre sotto gli occhi.
- `notice.hide_rate_limit_model_nudge = true`: vuole gestire i limiti a modo suo.
- Skill: 103 cartelle, da `i-have-adhd` a `hyperframes`, da `whatsed` a `verification-before-completion`. Solo `hatch-pet` è disabilitata.

**memories**: `MEMORY.md` a Task Group (2.125 righe), più `raw_memories.md` (247 KB) e `phase2_workspace_diff.md`. Ogni gruppo: preferenze utente, conoscenza riusabile, fallimenti e come fare diversamente. Codex impara le regole una volta e le ritrova.

**automations**: tre toml, due in pausa. La trend social è quella andata avanti più a lungo.

Cosa dice tutto questo del metodo di Whyed: regole scritte una volta e iniettate sempre; i limiti trattati come una risorsa di produzione; ruoli espliciti tra le AI; una lista sola per due strumenti; verifica prima di dire "fatto"; e la parola finale sempre a lui.

---

## 8. Limiti e punti deboli

- **Pensieri cifrati**: 12.760 su 16.493 (77%) sono illeggibili. Solo 3.733 pensieri sono in chiaro. La parte più interna del ragionamento di Codex non si può citare. Anche i meta delle compattazioni e i messaggi tra subagenti sono cifrati.
- **Le sessioni di revisione gonfiano tutti i numeri**: 417 su 609 sono solo auto-review. Ogni conteggio "per sessione" va letto con questa lente.
- **Errori registrati solo 17**: gli errori veri compaiono dentro i risultati ("ESITO errore", visibile in 01a11b95-5056, 08/10). Il tasso reale è più alto. Il dato 17 è un minimo, non un totale.
- **Sessioni guscio vuoto**: la metà del campione ott 11-17 (10 su 20) non contiene nulla oltre una compattazione. La sessione esiste, il contenuto no.
- **Messaggi mangiati dai limiti**: più volte Whyed ha dovuto chiedere di "rileggere i messaggi in coda". Il transcript non li conserva sempre in ordine. Prova: 01a12057-5f02 e 01a11d19-4da3, 09/10.
- **La revisione automatica a volte ostacola**: ha bloccato `npx --yes` (01a128a1-a440, 11/10) e l'accesso a Instagram per un logo (13/10). Le regole di sicurezza di Whyed e la revisione a volte tirano in direzioni opposte.
- **Dati sensibili**: 21 credenziali oscurate, ma nei transcript restano percorsi, contatti e dettagli personali. Da maneggiare con cura.
- **Dopo il 14/10 Codex sparisce dall'uso**: il periodo si chiude con l'ultimo giorno di lavoro reale; restano quasi solo i battiti delle automazioni fino al 16/10 (più una sessione luna, vuota, il 16/10).
- Materiale richiesto non trovato: **niente da segnalare**. Tutte le fonti indicate esistono e sono leggibili.

---

## In una riga

Tre settimane di lavoro: 609 sessioni, ~750 prompt scritti o dettati, 27 giorni, un ecosistema dove Codex e Claude si passano il lavoro, le quote si contano al punto percentuale, i reset si aspettano insieme, e ogni cosa detta resta scritta.

---

Studio verificato da un secondo lettore indipendente il 17/10/2026: circa il 92% delle affermazioni confermato, le correzioni sono già dentro questo testo. Dettagli, prove e aggiunte in `VERIFICA-CODEX.md`.

Seconda passata WhyDistil (17/10/2026): i conteggi dei prompt sono stati rifatti blocco per blocco sull'intero archivio — la revisione automatica interna è l'81% degli 8.523 registrati; i prompt di Whyed sono ~750. Regola di conteggio in `dati-codex.json` (chiavi `autori`, `claude_mentions`).
