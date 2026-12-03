# 02 RELAZIONI tra i progetti di Whyed

Fase C della ricognizione WhyLife. Data: 18/11/2026. Sola lettura.
Fonti: estratto delle schede e del diario (fase B), piu grep a campione su E:\Dev.

Legenda:
- [visto] trovato nel codice o nei file con grep.
- [dichiarato] viene solo da schede, memorie o README.

I numeri di voce sono quelli di 01-ELENCO. Dove la scheda non riporta il numero, scrivo il nome.
Le voci con numero noto dal diario: 1 WhyLocalLM, 2 WhyObliter, 3 WhyCremisi, 4 WhyMail, 5 WhyLive, 6 WhyCam, 7 BeatCut, 8 WhyMotion, 9 WhyOffice, 10 Chimera, 11 WhyAlexa, 12 WhyTFT, 13 Vetrina, 14 WhyNegotiation, 15 WhyOfferte, 17 WhyCommercialist, 18 WhyConsciousness, 19 dsh-superagent, 20 WhyWidget, 21 WhyRec, 22 CanonA2200Webcam, 23 NIKON, 24 WhyMixy, 25 Minecraft, 26 Octo, 27 WhyCode, 28 bikegreen, 29 HyperFrame, 30 newover, 31 RuView, 34 WhyCasino, 35 WhyChat, 36 WhyEd-Portfolio, 37 WhyEmuGBA, 38 WhyJarv, 39 WhyPost, 40 WhySpidey, 41 VST-Projects, 42 Remotion-Mac, 48 wavescheck, 49 WhyCavalry, 53 WhyGrooveMax, 54 WhyJapan, 56 WhatsAppInvio, 58 AI-LOCALE, 60 WhyOpus55-LabSandbox, 70 Coucou-WhyNotch, 76 FruitFly, 79 Occhio, 93 Open-Jev, 107 Podcast, 108 Musica-WhyEd, 109 Goya, 112 Paper, 113 Agenti-Why, 114 SecondBrain.

---

## 1. Famiglie di progetti

Nove famiglie. Alcuni progetti stanno in due famiglie (li segno).

### A. Musica e audio
- Progetti: WhyCremisi (3), WhyMixy (24), Goya (109), Musica-WhyEd (108), WhyGrooveMax (53), BeatCut (7), VST-Projects (41), Chimera (10), wavescheck (48), WhyRec (21), NIKON per l'audio (23).
- Piu maturo: WhyCremisi (3324 controlli passati il 17/11, ma nel DAW provato solo il volume su Live 11). Come servizio vero e pagato, il lavoro Goya con le ricette di WhyMixy (3/5).
- Cosa li lega: stesse ricette audio (stem, acapella, mastering, stretch). Mixy le usa per Goya e per la musica di Whyed. WhyMixy e il pacchetto strumenti che WhyCremisi deve portare dentro [dichiarato]. WhyGrooveMax passa idee a WhyCremisi [dichiarato].

### B. Video e motion
- Progetti: WhyMotion (8), HyperFrame (29), Remotion-Mac (42), WhyOpus55-LabSandbox (60), SpotNightpunk, WhySpidey (40), WhyPost (39), BeatCut (7), Coucou-WhyNotch (70), WhyCavalry (49), basement-design (44), ypost.
- Piu maturo: WhyMotion (kit con 399 componenti votati, 3/5). Il lavoro piu vicino a un cliente vero e SpotNightpunk (spot per un marchio).
- Cosa li lega: stesso motore di render (HyperFrames con GSAP, Remotion, ffmpeg), stessa voce clonata, stesse regole di stile. HyperFrame e solo la copia del framework di terzi che WhyMotion usa.

### C. Agenti e memoria
- Progetti: Agenti-Why (113), WhyNegotiation (14), WhyOfferte (15), WhyCommercialist (17), WhyConsciousness (18), SecondBrain (114), WhyCervello, WhyProtesi (lista E:\Lavori), WhyOffice (9), Octo (26), WhyWidget (20), WhyCode (27), Paper (112).
- Piu maturo: Agenti-Why (3/5, 4 agenti con hook vivi: WhyDama, WhyLife, WhyNegotiation, WhyDelusion) e la lista E:\Lavori (usata ogni giorno).
- Cosa li lega: stesso schema agente .md + skill + hook Node + STATO.md. WhyNegotiation e WhyDama lo ripetono uguale.

### D. Modello locale e misura
- Progetti: WhyLocalLM (1), WhyObliter (2), AI-LOCALE (58), Open-Jev (93), dsh-superagent (19), Why-LMStudio, WhyCode (27, come cliente), WhyJapan (54, come cliente).
- Piu maturo: WhyObliter (18/18 test, nucleo piccolo e solido) e WhyLocalLM come architettura.
- Cosa li lega: la porta 1235 e il proxy di WhyLocalLM. WhyObliter misura i modelli, dsh-superagent e WhyCode e WhyJapan ci parlano.

### E. Live, stream e camere
- Progetti: WhyLive (5), WhyCam (6), WhyRec (21), CanonA2200Webcam (22), NIKON (23), Occhio (79), WhyAlexa (11, per il microfono).
- Piu maturo: WhyLive (3/5), ma nessuna diretta vera e mai partita.
- Cosa li lega: OBS, la scheda audio Scarlett, la catena voce. CanonA2200 e NIKON sono tentativi diversi per avere una camera migliore, senza codice condiviso con WhyCam.

### F. Assistenti vocali e chat
- Progetti: WhyAlexa (11), WhyJarv (38), WhyChat e WhyChatCore (35), Octo (26), WhatsAppInvio (56), WhyEmuGBA (37).
- Piu maturo: WhyChat (3/5, dichiarato live). Octo e l'unico usato davvero a fine settembre.
- Cosa li lega: coppia Groq e Gemini con fallback, anima in file MD, sogni notturni, voce neurale. WhyJarv (Mac) e la generazione precedente di WhyAlexa (Windows).

### G. Lavoro, candidature e vetrina
- Progetti: WhyMail (4), WhyEd-Portfolio (36), wavescheck (48), WhyAllLinks, bikegreen-reimagined (28), WhyCasino (34, come vetrina UI), franco-portfolio, WhyCommercialist (17), WhyNegotiation (14).
- Piu maturo: WhyMail (motore e gate provati) e WhyEd-Portfolio (online, risponde 200 [visto in fase B]).
- Cosa li lega: lo scopo e trovare lavoro o clienti. Il portfolio mostra gli altri progetti.

### H. Giochi, mondi e creature
- Progetti: Minecraft (25), FruitFly (76), newover (30), WhyCasino (34), WhyBlox, Test-Ai (32), WhyTFT (12), Coucou-WhyNotch (70) e Aphelios/Mascotte, WhySpidey (40).
- Piu maturo: newover (95/95 test, ma nessun client). Minecraft e FruitFly condividono davvero il connectome.
- Cosa li lega: anima, memoria e sogni degli NPC (come WhyAlexa). Aphi e la mascotte comune.

### I. PC, hardware e ricerca personale
- Progetti: Paper (112), WhyConsciousness (18), TonyHelper, MisuraMouse/WhyMouse, WhyWidget (20), WhyZen, Podcast (107), WhyOfferte (15), RuView (31), EdenNX2.
- Piu maturo: Paper (3,5/5, PDF finiti).
- Cosa li lega: ricerca e strumenti personali, quasi tutti fuori dal filone prodotto. TonyHelper e Paper si legano all'agente WhyRig.
- Nota: WhyLife (E:\Lavori\WHYLIFE), WhyDama e WhyAnalysis non sono prodotti. Non li apro (regola).

---

## 2. Componenti fondamentali (i mattoni)

| Mattone | Dove vive | Chi lo usa | Prova | Riusabile per clienti? |
|---|---|---|---|---|
| Proxy modello locale, porta 1235 | E:\Dev\WhyLocalLM (config.json, porta.mjs, pannello) | WhyCode (src\motore\cliente.ts), WhyJapan (backend\app.py), WhyObliter (lib\compiti.js), dsh-superagent, Why-LMStudio, OpenCode | [visto] nel codice di WhyLocalLM, WhyCode, WhyJapan, WhyObliter | Si come architettura. No cosi com'e: richiede PC potente e modelli di terzi con licenza da verificare. |
| Metodo di misura .wo | E:\Dev\WhyObliter | WhyLocalLM (numeri di WhyQwen e 35B), dsh | [visto] 18 test; il legame con WhyLocalLM e [dichiarato] | Si. Zero dipendenze npm, piccolo, testato. |
| Pipeline audio: stem, acapella, BPM, stretch, mastering | E:\Dev\WhyMixy (moduli), E:\Goya (132 script), E:\AcapellaLab (venv, audio-separator, ffmpeg) | Goya, Musica-WhyEd, WhyCremisi (via MCP), BeatCut, WhatsAppInvio (python in AcapellaLab) | [visto] i percorsi E:\AcapellaLab in beatcut.py, ascolta.js, trascrivi-vocale.py, whymixy_mcp.py; [dichiarato] il collegamento mcp.json di WhyCremisi (grep nel repo non lo ha trovato) | Si, come servizio per artisti. Attenzione: matchering e pedalboard sono GPLv3 (scritto in LICENZE.md di WhyMixy). |
| Coppia Groq + Gemini con fallback tra chiavi | WhyMail (services/chatbot, llm-meter, keychain), Octo (consulenti.js), WhyOffice-unificato (engine-floor.ts), WhyAlexa, newover, WhyChat, WhyLive, WhyCremisi (catalog.js) | circa 8 progetti | [visto] grep: WhyMail, Octo, WhyOffice, WhyAlexa, WhyCremisi; WhyChat, newover, WhyLive [dichiarato] | Si, come modulo. Le chiavi stanno in E:\Chiavi e non vanno mai copiate. |
| Chiavi in E:\Chiavi | E:\Chiavi (non letta) | WhyAlexa, WhyLive, WhyMail, WhyOffice, Octo, WhyMixy e altri | [visto] percorsi nel codice di WhyAlexa, WhyLive, WhatsAppInvio, Octo | No. E la cassaforte di Whyed. Un cliente avrebbe le sue. |
| Memoria e anima in file MD, sogni notturni | WhyAlexa, WhyChat, Minecraft (mosche), newover (NPC), Agenti-Why (STATO.md), SecondBrain, E:\Lavori\STATO.md | WhyAlexa, WhyChat, Minecraft, newover, tutti gli agenti | [dichiarato] nelle schede; la struttura STATO.md e [visto] negli agenti | Si. E il filo piu forte di tutta la raccolta. Ma i file contengono dati personali. |
| Schema agente + skill + hook + STATO.md | C:/Users/[utente]\.claude\agents, \scripts\whydama, whylife, whynegotiation, whydelusion | WhyDama, WhyLife, WhyNegotiation, WhyDelusion, WhyMixy, WhyCremisi, WhyLive, WhyMail e altri | [visto] cartelle hook in .claude\scripts | Si, come kit dopo pulizia dei dati personali (scheda Agenti-Why). |
| Lista E:\Lavori + segna.js + STATO.md | E:\Lavori | tutte le sessioni, WhyWidget, WhyProtesi (copia GitHub) | [visto] E:\Lavori esiste con piani e STATO; WhyWidget legge segna.js [dichiarato] | Si come metodo (WhyProtesi). Come prodotto e un sistema personale. |
| Render video a codice: HyperFrames + GSAP | E:\Dev\WhyMotion-Kit, HyperFrame (copia Apache 2.0), SpotNightpunk, WhyOpus55-LabSandbox, WhyLocalLM\system-one\video-finale | WhyMotion, SpotNightpunk, Lab, video System One | [visto] hyperframes in package.json di Lab (0.8.96) e video-finale (0.8.98) | Si. Apache 2.0 per HyperFrames. Servono musica e font con licenza. |
| Remotion | E:\Dev\Remotion-Mac (copia in E:\Cervello), WhyPost, WhySpidey, WhyMotion | Remotion-Mac, WhyPost, WhySpidey | [dichiarato] (grep sui package.json scelti non lo ha trovato; sta nelle copie del Mac) | Con cautela. Licenza Company a pagamento se si vende ad aziende grandi. |
| Voce clonata OmniVoice + DeepFilterNet | E:\Dev\WhyMotion-Kit\strumenti (voce-whyed-genera.py, voce-whyed-scegli.py) | WhyMotion, video di System One, Lab, SpotNightpunk | [visto] omnivoice in 82 file di WhyMotion-Kit, WhyLocalLM\video-finale, Lab | Si come strumento interno. E la voce di Whyed: per clienti serve il loro consenso e una voce loro. |
| Voce neurale edge-tts | WhyAlexa (ascolto.py), WhyJapan, Minecraft (MoscaVoce), WhyChat | 4 progetti | [visto] in WhyAlexa\ascolto.py; gli altri [dichiarato] | Si, ma usa un servizio online non ufficiale. |
| Trascrizione whisper (Groq o locale) | WhatsAppInvio (trascrivi-vocale.py), WhyAlexa (ascolto.py), WhyJapan (backend), WhyMotion-Kit (strumenti), WhyLive (chiave Groq) | 5 progetti | [visto] grep whisper | Si. |
| ffmpeg (copia in screenpipe e in AcapellaLab) | C:/Users/[utente]\AppData\Local\screenpipe\ffmpeg.exe, E:\AcapellaLab\bin | WhyRec, WhyLive, BeatCut, Vetrina, WhyMotion, Nikon | [visto] beatcut.py usa AcapellaLab; screenpipe [dichiarato] | Si. Licenza ffmpeg da controllare (LGPL o GPL a seconda della build). |
| Connectome FlyWire e modello Shiu | E:\Dev\FruitFly | FruitFly, Minecraft (mosche) | [dichiarato] nella scheda Minecraft | Si come divulgazione. Citare FlyWire e Shiu et al. |
| Mascotte Aphi (Aphelios) | E:\Dev\Mascotte (766 MB), repo Aphelios | Coucou-WhyNotch, Podcast e la slot, WhyCasino, WhyMotion | [dichiarato] | Si, e un asset di Whyed. Marchio da proteggere. |
| Skill di design: designo, impeccable, taste-skill | skill installate | bikegreen, WhyCasino, WhyEd-Portfolio, WhyCremisi, wavescheck | [dichiarato] | Si come metodo. Alcune skill sono di terzi. |
| JUCE 8 (plugin) | E:\Dev\WhyCremisi, WhyCremisi-prova, VST-Projects | WhyCremisi | [visto] JUCE in CMakeLists (34 e 36 righe) | Solo con licenza JUCE commerciale se si chiude il codice. |

---

## 3. Doppioni, copie e versioni divergenti

| Gruppo | Cosa ho trovato | Versione vera |
|---|---|---|
| WhyCremisi: 5 posti | E:\Dev\WhyCremisi (GitHub, ultimo push 22/10), WhyCremisi-prova (DeepSeek, 4225 test, 11/11, CMakeLists [visto]), WhyCremisi-backup (patch FL e Reaper dell'8/11), WhyCremisi-per-Carlo.bundle, VST-Projects (copia vecchia del Mac, src vuota) | Il codice piu avanti sembra WhyCremisi-prova [dichiarato nel diario]. Il principale e quello su GitHub. Da unire. VST-Projects e solo antenato. |
| WhyOffice: circa 14 cartelle | WhyOffice-unificato (262 commit), WhyOffice, WhyOffice-base, -budget, -fluidita, -lab-motori, -lavoro, -motori, -octo, -profili, -prova, -stabile, agent-office (upstream) | WhyOffice-unificato [visto in elenco E:\Dev e nel diario]. Il resto sono prove o copie. Il lavoro 03-20/10 non e su GitHub. |
| WhyMail: 3 copie dello stesso codice | WhyMail-Recovery\01-SORGENTI, \02-BACKUP\MAC-ORIGINALE, \05-OPERATIVO (stessi file services/*.mjs [visto]) | 05-OPERATIVO e quello che gira (porta 8425). Le altre due sono recupero. |
| Octo dentro WhyOffice | Octo-qa, Octo-prova copiati in WhyOffice-unificato\why\MATERIALE (consulenti.js uguale [visto]) | E:\Dev\Octo. Le altre sono prove dentro un altro progetto. |
| WhyChat e WhyChatCore | Sito pubblico, worker privato (WhyChatCore), agente OpenClaw | Sono tre pezzi dello stesso prodotto. WhyChatCore e il nucleo privato. Non e un doppione. |
| Mac e PC | Remotion-Mac, WhyJarv, WhyPost, WhyCalendar, WhyEmuGBA, WhyCavalry, newover, WhyCasino, openclaw-dashboard, bikegreen, WhyEd-Portfolio, SecondBrain | Copie dal Mac, quasi tutte incomplete, rotte o senza git. Spesso GitHub e piu avanti. |
| ValorantStats / Vally / WhyVallyAgent | Nelle schede: WhyVallyAgent (88, GitHub), agente vally | Una sola linea. Il lavoro vero e l'agente vally e lo script HenrikDev. Non ho cercato ValorantStats in E:\Dev: [dichiarato]. |
| WhyBeatsAndTalkSlot e Podcast | La slot vive dentro la cartella Podcast (976 MB) e su GitHub | La slot e un lavoro a parte. Podcast e solo carta. |
| WhyLocalLM e AI-LOCALE | AI-LOCALE e il fascicolo (28/09 a 12/10), WhyLocalLM e il codice | WhyLocalLM. AI-LOCALE e archivio e antenato. |
| Why-LMStudio | Banco di prova velocita, 18 misure | Antenato di WhyLocalLM. |
| WhyWidget: 3 versioni | E:\Dev\WhyWidget, E:\Lavori\widget (forse la viva), GitHub | Da chiarire. |
| Grommit, openclaw-dashboard, WhyGrommit Monitor.app | Pezzi dello stesso sistema OpenClaw sul Mac. Grommit e vuoto (copia fallita) | Nessuna utilizzabile. Sorgenti mancanti. |
| NIKON: 2 cartelle | Foto/video esportati e nuovi video | Sono lo stesso archivio in due cartelle. |
| MisuraMouse e WhyMouse | Stesso progetto, 7 file | Uno solo. |
| TonyHelper 1.0.1: 2 copie | E:\Dev e backup del 29/08 | Una sola. |
| newover (31 e 118) | Voce doppia nell'elenco | Corretta nel diario. |
| Dev come copie di terzi | chimera, chimera-lab, EdenNX2, HyperFrame, RuView, dsh-superagent, Open-Jev (base), agent-office, llama.cpp, obs-web-base, social_stream-base, rick-portal-mod, PortalGun | Codice altrui. Non sono progetti di Whyed. rick-portal-mod e PortalGun sono esclusi. |

---

## 4. Tecnologie

Conteggio fatto sulle schede e sul diario (circa 124 voci, molte schede non elencano la stack). I numeri sono approssimativi. Segno quanti progetti la nominano.

| Tecnologia | Progetti | Volte |
|---|---|---|
| Node.js / JavaScript | WhyLive, Octo, Vetrina, WhatsAppInvio, WhyAlexa, WhyCam, WhyZen, WhyObliter, WhyLocalLM, WhyNegotiation (hook), WhyMail, WhyOffice, newover, WhyTFT, WhyWidget, WhyChat, Agenti-Why (hook) | circa 20 |
| Python | WhyMixy, BeatCut, Goya, Occhio, WhyJapan, WhyAlexa, FruitFly, WhyJarv, WhyPost, WhatsAppInvio, Open-Jev, Test-Ai, Canon A2200 | circa 14 |
| TypeScript / React / Vite | WhyCremisi (UI), WhyChat, WhyCasino, WhyCode, WhyOffice, WhyMail, Remotion-Mac, WhyPost, WhyEd-Portfolio, wavescheck | circa 12 |
| Groq + Gemini | WhyMail, Octo, WhyOffice, WhyAlexa, WhyChat, newover, WhyLive, WhyJarv, wavescheck, WhyCasino (immagini), Minecraft, Podcast | circa 12 |
| ffmpeg | WhyRec, WhyLive, BeatCut, Vetrina, WhyMotion, WhyPost, Nikon, WhyMixy, Lab, Canon | circa 10 |
| GSAP / Three.js | WhyMotion, SpotNightpunk, Lab, HyperFrame, WhyEd-Portfolio, bikegreen, wavescheck, WhySpidey, WhyOffice | circa 9 |
| Claude Code CLI come cervello | WhyAlexa, WhyMail, WhyZen, WhyPost, WhyJarv, WhyCavalry, WhyCalendar, WhyEmuGBA | circa 8 |
| Remotion | Remotion-Mac, WhyPost, WhySpidey, WhyMotion (permesso dal 30/09) | 4 |
| HyperFrames | WhyMotion, HyperFrame, SpotNightpunk, Lab, video System One | 5 |
| Cloudflare (Workers, Pages) | WhyChat, WhyCasino, wavescheck, Podcast (slot) | 4 |
| Vercel | WhyEd-Portfolio, bikegreen, slot | 3 |
| Edge TTS | WhyAlexa, WhyJapan, Minecraft, WhyChat | 4 |
| Whisper | WhatsAppInvio, WhyAlexa, WhyJapan, WhyMotion, WhyPost, Remotion-Mac, WhyLive | 7 |
| Modelli locali (llama.cpp, Qwen, Gemma) | WhyLocalLM, WhyObliter, WhyJapan, AI-LOCALE, dsh-superagent, Open-Jev | 6 |
| JUCE / C++ | WhyCremisi, VST-Projects | 2 |
| Rust | Chimera, RuView, Coucou-WhyNotch | 3 (tutti di terzi o fork) |
| MCP | WhyMixy, WhyCavalry, WhyEmuGBA, SecondBrain | 4 |
| Electron / Tauri | WhyCavalry, WhyCalendar, Coucou-WhyNotch | 3 |
| Ableton (.als) | Musica-WhyEd, Goya | 2 |
| OBS | WhyLive, WhyCam, WhyRec | 3 |
| SQLite | WhyZen, WhyMail, WhyJapan, FruitFly, WhyChat | 5 |
| Baileys (WhatsApp non ufficiale) | WhatsAppInvio | 1 |

### Licenze di terzi da rispettare

| Licenza | Dove | Cosa significa |
|---|---|---|
| JUCE 8: AGPLv3 oppure commerciale | WhyCremisi, VST-Projects | Per un plugin chiuso serve licenza JUCE commerciale. Il MIT dichiarato nel README non basta. |
| GPLv3 | matchering e pedalboard in WhyMixy; CHDK, chdkptp e Zadig in CanonA2200; Eden (EdenNX2); adattatore VST3 di Chimera; obs-web-base; PriceBuddy; Blender | Da sostituire o da rilasciare con sorgente se si distribuisce. |
| Apache 2.0 | HyperFrames (HeyGen), Open-Jev, OpenCV, plugin legal di Anthropic (modello di WhyNegotiation) | Tenere avviso e nota di licenza. |
| MIT | Coucou, WhyOffice (upstream), dsh-superagent, RuView, Chimera, WhyJapan, WhyWidget, Discount Bandit, modello Shiu, WhyJarv (Ethan Rogers) | Tenere la nota di copyright. WhyJarv e un fork: chiarire cosa e riscritto. |
| Licenza propria | Remotion (gratis per singoli e piccoli team, Company a pagamento per aziende grandi) | Da riverificare prima di vendere. |
| Asset riservati | Coucou: nome, Mochi, icone, suoni (Louis Raille). Waves: marchio e immagini. Pack campioni (KSHMR, Skrillex, Nikko Hunt, Soundream). Beat e clip scaricati da YouTube. DLL MSI. Modello GLB bikegreen. | Non vendere ne ridistribuire. |
| Condizioni del modello | Gemma, Qwen, heretic, Kev-4B | Non lette in dettaglio. |
| Dataset | CC BY 4.0 (citare), CC BY-NC-SA (non commerciale), WebLINX (NC, escluso) | Solo ricerca per quelli NC. |
| Senza licenza | quasi tutti i repo pubblici di Whyed (WhyBeatCut, WhyOcchio, WhyFruitFly, WhyCode, WhyCavalry, WhyPost, WhyEmuGBA, wavescheck e altri) | Per legge diritti riservati: nessuno puo riusarli. |

---

## 5. Infrastruttura

### Porte e servizi locali

| Porta | Servizio | Chi si collega | Prova |
|---|---|---|---|
| 1235 | Proxy WhyLocalLM (OpenAI compatibile) | WhyCode, WhyJapan, WhyObliter, dsh-superagent, OpenCode, Why-LMStudio, WhyAlexa (possibile) | [visto] WhyLocalLM, WhyCode (src\motore\cliente.ts), WhyJapan (backend\app.py), WhyObliter (lib\compiti.js) |
| 8090 | Motore llama.cpp dietro il proxy | WhyLocalLM, System One (startlux) | [visto] nei server.py di startlux e in dsh [dichiarato] |
| 4600 | WhyOffice (ufficio 3D) | Octo (whyoffice.js e redirect in server.js) | [visto] E:\Dev\Octo\whyoffice.js e server.js |
| 80 | Octo | iPhone e iPad | [visto] server.log "Octo su 80" in fase B |
| 4181 / 4182 | Vetrina (http e https) | iPad, legge E:\Dev\Octo\data\chats | [visto] server.js e codici.js di Vetrina leggono Octo |
| 8425 | WhyMail | browser | [dichiarato] (nel codice di WhyMail non ho cercato la porta) |
| 8427 | Demo WhyMail con dati finti | browser | [dichiarato] |
| 8443 / 8444 | WhyCam (https e rx) | OBS | [dichiarato]; fase B: spente |
| 4174 | WhyZen | browser | [dichiarato] |
| 9876 | WhyEmuGBA | Claude Code | [dichiarato] |

### Sistema che tiene tutto insieme (schema)

```
Whyed (voce e testo)
   |
   v
Claude Code / Codex / OpenCode  -- hook (.claude\scripts) --> whydama, whylife,
   |                                                          whynegotiation, whydelusion
   |-- agenti (.claude\agents, 33 file) --> STATO.md di ogni progetto
   |-- lista E:\Lavori (segna.js, STATO.md)  <-- WhyWidget, WhyProtesi
   |
   +--> WhyLocalLM :1235 --> motore :8090 (Qwen heretic, System One)
   |        ^ clienti: WhyCode, WhyJapan, WhyObliter (misura), dsh-superagent
   |
   +--> Octo :80 --> WhyOffice :4600 (ufficio) <-- Vetrina :4181 legge le chat di Octo
   |
   +--> audio: WhyMixy + E:\AcapellaLab + E:\Goya --> Goya, Musica, WhyCremisi
   |
   +--> video: WhyMotion-Kit + HyperFrames + OmniVoice --> spot, video, Lab
   |
   +--> live: WhyLive + OBS + WhyCam :8443 + WhyRec (Scarlett)
   |
   +--> chiavi: E:\Chiavi (Groq, Gemini, YouTube, Twitch...) --> WhyMail, WhyLive,
                WhyAlexa, Octo, WhyOffice
```

### Dipendenze da dischi e programmi
- Disco E: contiene quasi tutto. Se E: manca, nulla gira.
- E:\AcapellaLab: usato da BeatCut, WhatsAppInvio, WhyMixy [visto].
- ffmpeg di screenpipe: WhyRec, WhyLive [dichiarato].
- OBS con plugin obs-multi-rtmp e Vertical Canvas (in C:\ProgramData\obs-studio): WhyLive.
- Claude CLI e abbonamento: WhyZen, WhyMail, WhyAlexa, WhyPost. Un cliente non puo usarli cosi.
- Hook come punti di ingresso: 4 registrati in settings.json [visto in fase B].

---

## 6. Fili interrotti

1. Mac: i progetti del Mac sono copie parziali. Grommit e vuoto (copia fallita per timeout, 192.168.1.28:8080). Mancano le cartelle public (openclaw-dashboard), web (WhyEmuGBA), app (bikegreen), frontend (WhyJarv), sorgenti di WhyGrommit Monitor.app. La repo GitHub Remotion-Mac e vuota.
2. Remotion: il motore video di WhyPost e di Remotion-Mac e solo nelle copie Mac. Sul PC i video usano HyperFrames. Il grep sui package.json scelti non ha trovato Remotion in WhyMotion-Kit. [visto]
3. Collegamento WhyMixy a WhyCremisi: dichiarato (mcp.json). Nel repo E:\Dev\WhyCremisi non ho trovato i nomi dei tool con il mio grep. Da verificare. [da verificare]
4. WhyOcto e WhyOffice: Octo punta alla porta 4600 [visto]. Ma WhyOffice e in pausa dal 20/10 e il lavoro 03-20/10 non e su GitHub.
5. Chiavi: tutto ruota su E:\Chiavi, mai letta. WhyLive aspetta chiave TikTok RTMP e altre. WhyAlexa usa cookie Amazon che scadono. WhyMail ha Gmail scollegato. Nei dossier di Paper ci sono chiavi in 8 file (scheda Paper).
6. STATO.md assenti: Octo senza README e git. Occhio senza git e README. Vetrina senza documentazione. Metà degli agenti senza STATO (scheda Agenti-Why). WhyZen con piano che dice "senza remote" mentre il remote esiste.
7. Dipendenze non installate: WhyCasino, WhyChat, WhyEd-Portfolio, newover, WhyJapan senza node_modules nella copia letta. I test non si lanciano senza installare.
8. Hermes mai installato, Telegram mai configurato (AI-LOCALE). WhyCommercialist e citato da WhyNegotiation "quando esiste", ma non esiste.
9. Dati non scaricati: dataset di Chimera mai scaricati, firmware e giochi di EdenNX2 assenti.
10. WhyLocalLM: training 35B bloccato, nessun backup remoto, nessun remote git. dsh-superagent: 48 test falliti per dipendenze POSIX.
11. Collegamenti dichiarati senza codice: WhyLive con WhyLocalLM e WhyConsciousness per i bot, WhyScreen, inserti motion, TV e luci di WhyAlexa. Non esistono nel codice.
12. Repo pubbliche con licenza assente: WhyOffice e WhyConsciousness pubblici, mentre le memorie dicono privati (chiesto a Whyed in fase B).
13. Slot e GitHub: WhyBeatsAndTalkSlot (293 MB) solo su GitHub, sito online non controllato.

---

## 7. Cosa emerge per la fase D (solo osservazioni)

1. Il cuore tecnico sono pochi mattoni, non 124 progetti: proxy 1235, pipeline audio, render video a codice, coppia Groq+Gemini, schema agente e memoria MD. Moltissimi progetti li riusano.
2. Un sistema "secondario" e in realta centrale: la porta 1235 e il proxy WhyLocalLM servono almeno quattro progetti [visto]. E:\AcapellaLab (cartella di strumenti) e usata da tre progetti senza essere un progetto [visto]. E:\Chiavi regge tutto.
3. L'infrastruttura audio di Goya (132 script) e riusabile per altri artisti. Nasce da un lavoro cliente vero e non solo da una idea.
4. WhyObliter e piccolo, testato e senza dipendenze: e il mattone piu pulito.
5. Il filo "anima, memoria, sogni" attraversa WhyAlexa, WhyChat, Minecraft, newover e gli agenti. Sembra la competenza piu originale di Whyed.
6. Molto del codice nelle cartelle non e suo: Chimera, HyperFrame, RuView, EdenNX2, dsh, Open-Jev (base), Coucou, WhyJarv (fork), agent-office. Va tenuto separato dal suo.
7. I progetti con meno ostacoli di licenza sono: WhyObliter, WhyJapan (MIT), WhyWidget (MIT), WhyNegotiation, Agenti-Why. Quelli con ostacoli: WhyCremisi (JUCE), WhyMixy (GPL), Coucou (asset), WhyJarv (fork), Remotion (licenza propria).
8. Molte copie divergenti (WhyCremisi, WhyOffice, WhyMail, Mac/PC): prima di valutare serve sapere quale e la versione vera.
9. Nessun progetto e provato con un utente vero a parte WhyMixy per Goya, WhyEd-Portfolio (online) e wavescheck (online). Quasi tutto e "implementato ma non verificato".
10. Parti personali (WhyLife, WhyAnalysis, WhyDama, Nikon con persone in foto, STATO di WhyNegotiation con dati reali, WhyMail con dati personali) vanno escluse da ogni confronto o pacchetto.
11. Dubbi da chiarire con Whyed: WhyOffice pubblico o privato, versione vera di WhyCremisi, dove vive il WhyWidget vivo, se E:\Chiavi e tutta su E:.

Limiti di questa fase: ho letto lo scarico delle schede e fatto grep a campione. Non ho rilanciato nulla. I conteggi delle tecnologie sono stime dalle schede.
