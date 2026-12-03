---
name: minecraft-bot-e-mappa
description: Progetto Minecraft di Whyed - 3 bot AI (Clove/Gerry/Grack) su Mindcraft + mappa 1:1 di Elmas-Assemini-Cagliari da dati reali
metadata: 
  node_type: memory
  type: project
  originSessionId: d6ee3e72-e0e4-4e5f-aa4e-8c73b45bf933
  modified: 2026-08-11T02:13:24.418Z
---

Progetto avviato il 10/08/2026. Tutto sotto `E:\Minecraft\`.

## Mappa fedele del territorio reale
Elmas, Assemini e Cagliari in scala 1:1 (1 blocco = 1 metro), generate con
**Arnis v3.0.0** (`E:\Minecraft\tools\arnis.exe`) da OpenStreetMap + elevazione.

- L'eseguibile GUI accetta comunque gli argomenti da riga di comando:
  `--output-dir="..." --bbox="min_lat,min_lng,max_lat,max_lng"`, e **crea il mondo
  da zero**, level.dat compreso: non serve crearlo prima in Minecraft.
- TRAPPOLA: e' una app GUI, quindi PowerShell con `&` NON aspetta la fine e
  riporta subito "0 minuti". Va lanciata con `Start-Process ... -PassThru`.
- TRAPPOLA: lascia lo spawn a `0,-61,0`, cioe' nell'angolo. Si corregge con
  `E:\Minecraft\bot\sistema-mondo.cjs "<mondo>" "<nome>"`, che cerca a spirale
  il primo punto calpestabile e riscrive level.dat (con backup).
- Arnis costruisce partendo dal **fondo del mondo**: a Elmas il terreno sta a
  Y=-61, non a Y=64. E' normale, non un difetto.
- **Per il survival servono queste opzioni**, altrimenti esce solo una scenografia
  appoggiata sul bedrock, senza niente sotto:
  `--fillground --ground-level 62 --gamemode survival`
  Con `--fillground` Arnis riempie il sottosuolo **e ci mette i minerali**.
  Verificato: superficie a Y=62-73, 127-131 blocchi scavabili sotto, e dentro
  carbone, ferro, oro, redstone, lapis e diamanti. Alberi veri dove OSM segna
  il verde. Costa solo 1,5 minuti in piu' e il peso resta ~330 MB (la pietra
  si comprime benissimo).
- **Fatto: Elmas** (bbox 39.248,9.025,39.288,9.075) = 4304 x 4447 blocchi, 81
  region file, ~330 MB. Due versioni in `%APPDATA%\.minecraft\saves\`:
  "Elmas" (prima prova, creative, terreno a -61, **senza sottosuolo**) e
  **"Elmas Survival"** (quella buona, spawn 2152,63,2224). Native **1.21.4**:
  usare quella versione evita conversioni.
- Per ispezionare un mondo generato: `E:\Minecraft\bot\ispeziona-terreno.cjs`
  dice a che Y sta la superficie, quanto e' profondo il sottosuolo e se ci sono
  minerali - cioe' se e' davvero giocabile.
- Da fare: Assemini e Cagliari come settori successivi (~250 km² in totale).

## I tre bot: si usa Mindcraft, non codice fatto in casa
Whyed ha insistito per cercare prima cosa esisteva gia', e aveva ragione:
**Mindcraft** (`E:\Minecraft\mindcraft`, da github.com/mindcraft-bots/mindcraft)
ha skill library, generazione di codice, RAG, multi-agente e task system.
Entrano nei server **senza alcuna mod** (Mineflayer parla il protocollo di gioco).

- **Clove** = Claude Haiku 4.5 · **Gerry** = Gemini 2.5 Flash · **Grack** = Llama 3.3 70B.
  Profili in `mindcraft/profiles/`, ognuno dichiara il proprio modello in chat.
- Mindcraft vorrebbe `ANTHROPIC_API_KEY` a pagamento. Aggirato scrivendo il
  provider **`mindcraft/src/models/claudecli.js`** (`prefix = 'claude-cli'`), che
  passa dalla CLI e quindi dall'abbonamento Pro - vedi [[claude-cli-come-cervello-bot]].
  `_model_map.js` scopre i provider da solo: basta il file, nessun'altra modifica.
- Chiavi lette da variabili d'ambiente (keys.js ricade su `process.env`), quindi
  niente chiavi in chiaro nei file. Groq vuole **GROQCLOUD_API_KEY**, non GROQ_API_KEY.
- `npm install` FALLISCE per il modulo nativo `gl` (vuole Visual Studio). Risolto
  togliendo `prismarine-viewer` e `node-canvas-webgl` dal package.json e rendendo
  **lazy** i loro import in `src/agent/agent.js`. Costo: niente vision ne' vista 3D
  nel browser (entrambe disattivate di default). Per riaverle servono i Build Tools.
- **Voce**: TTS attivo di default via **Edge TTS** (`msedge-tts`), aggiunto come
  provider `edge/` in `src/agent/speak.js`. Gratuito, voci neurali, quasi zero
  CPU perche' sintetizza sui server Microsoft (serve pero' internet).
  Una voce per bot: Clove=DiegoNeural, Gerry=IsabellaNeural, Grack=Giuseppe
  MultilingualNeural (in it-IT ce ne sono solo 4). La riproduzione usa
  **ffplay gia' presente in `E:\AcapellaLab\bin`** (cercato automaticamente).
  Per farli tacere: variabile `MINDCRAFT_MUTE=1`, gia' pronta in
  "Avvia Clove (muto).bat".
- **Iniziativa**: i "modes" del profilo survival danno gia' comportamento
  autonomo a costo zero (difesa, raccolta oggetti, torce, caccia, sbloccarsi).
  Il ragionamento autonomo vero e' `!goal("...")`, che pero' girava a **una
  chiamata ogni 2 secondi**: con l'abbonamento si esaurisce la quota. Reso
  configurabile (`self_prompt_cooldown` in settings e nei profili):
  Clove 20s, Gerry e Grack 3s.
- Avvio comodo: `E:\Minecraft\Avvia Clove.bat`, `Avvia Clove (muto).bat` e
  `Avvia Gerry e Grack.bat`.
- SICUREZZA: `allow_insecure_coding` va lasciato `false`. Se attivo, il modello
  scrive ed esegue codice sul PC ed e' vulnerabile a prompt injection dalla chat:
  da non usare mai su server pubblici.

Il codice fatto in casa resta in `E:\Minecraft\bot\` (funzionante, con memoria
propria) ma **Mindcraft e' la strada principale**. Di quel codice sopravvive
l'idea del provider CLI, ora innestata in Mindcraft.

## Dove siamo rimasti (11/08/2026, notte)
Clove entra e funziona. Gerry e Grack entravano e uscivano in loop. Cause
trovate e risolte, ma **la prova con tutti e tre non e' ancora riuscita**:
la prossima sessione riparte da li'.

- **La quota gratuita di Gemini e' esaurita** (429). E' quello che faceva
  crashare Gerry: l'errore risaliva e ammazzava il processo dell'agente, che
  veniva riavviato e ricrashava. Si ricarica ogni 24 ore.
- Gli **embedding di Google danno 404** (`text-embedding-004` non c'e' piu').
  Tolti dai profili: Mindcraft ricade su word-overlap e funziona lo stesso.
- Scritto `src/models/fallback.js`: ogni bot ha una **catena di cervelli**, se
  uno fallisce passa al successivo e quello che ha dato 429 va in castigo 5
  minuti. Provato e funzionante (Gemini ko -> Groq risponde in 1,2s).
  ATTENZIONE: non importare `_model_map.js` in cima a quel file, si crea un
  anello chiuso e Node si pianta. Va caricato dentro il metodo.
  ATTENZIONE 2: nel profilo serve **sempre** il campo `"model"` dentro l'oggetto
  model, anche con api fallback, altrimenti `selectAPI` crasha su `.replace`.
- `init_agent.js` ora ha `uncaughtException`/`unhandledRejection`: un errore di
  API non butta piu' giu' il bot.
- Modelli Groq disponibili: llama-3.3-70b-versatile, openai/gpt-oss-120b,
  qwen/qwen3.6-27b, llama-3.1-8b-instant.

## Velocita' della CLI: risolta
Da 12,6s a **1,8-2,5s** per risposta. Due mosse, entrambe in `claudecli.js`:
`--safe-mode --strict-mcp-config` (taglia 4s) e soprattutto il **processo
persistente** in stream-json che si paga l'avvio una volta sola.
Trappole trovate: il system prompt va passato con **`--system-prompt-file`**
(come argomento sfonda il limite della riga di comando di Windows e il processo
muore), e negli handler del processo serve la guardia `this.proc === proc`,
altrimenti la chiusura del processo vecchio ammazza quello nuovo.

## Cosa e' stato aggiunto ai bot
- `src/agent/anima.js`: stati interni che si muovono da soli (umore, energia,
  socialita', curiosita', coraggio), gusti personali estratti alla nascita, e
  soprattutto le **INTENZIONI** - un proposito con un perche' e una condizione
  di chiusura, scelto in modo probabilistico ma pesato da come sta. Whyed ci
  teneva molto: intenzione, non casualita'.
- `src/agent/compagnia.js`: **guinzaglio** (oltre 55-70 blocchi da Whyed
  tornano indietro, controllo ogni 12s in codice puro) e **diario** in
  `bots/<nome>/diario.md` con cosa hanno fatto e perche'.
- L'autonomia parte da sola all'avvio (campo `goal` nel profilo), non serve
  digitare `!goal`.
- Voce: TTS di sistema di Windows, istantaneo e locale, con tono e velocita'
  diversi per bot (`"speak_model": "system/<tono>/<velocita>"`). L'SSML viaggia
  in **Base64**, altrimenti apostrofi e accenti italiani spaccano il comando.
  Edge TTS resta disponibile ma aggiunge 1-2s di attesa.
- Sul Desktop: `AVVIA I BOT.bat`, `AVVIA I BOT (senza voce).bat`, `SOLO CLOVE.bat`.
  Trovano da soli la porta LAN (che cambia ogni volta) e la scrivono in settings.

**Player2 (player2.game) NON si usa**: Whyed lo aveva solo citato come cosa che
usava prima, non come richiesta. Vuole che il progetto resti il nostro.

Vincoli veri: 8 GB di RAM e GTX 1050 con 2 GB di VRAM ([[pc-hardware-whyed]]).
Con Minecraft a ~1,9 GB e tre bot restano ~1,5 GB liberi: conviene tenere
Minecraft a 2 GB in TLauncher.
