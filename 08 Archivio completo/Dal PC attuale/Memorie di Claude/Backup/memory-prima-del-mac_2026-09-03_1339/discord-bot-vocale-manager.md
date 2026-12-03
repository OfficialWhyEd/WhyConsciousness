---
name: discord-bot-vocale-manager
description: "Idea parcheggiata del 23/08/2026: bot manager di Live Time che entra in vocale e parla in tempo reale, con memoria delle persone; non da avviare finche' non lo chiede lui"
metadata:
  type: project
---

**Idea sua del 23/08/2026, messa da parte volontariamente.** Parole sue: *«poi ci pensiamo,
era solo un'idea che non volevo dimenticare»*. Quindi **non riproporgliela io**: se ne riparla
quando la tira fuori lui.

## L'idea

Un bot con account e personalita' propria che fa il **manager del server Live Time**
([[discord-live-time]], lui e' owner). Entra in vocale insieme a loro e **parla in tempo reale**,
come una telefonata. Ogni volta che lo chiamano apre la sua chat e **si ricorda i nomi delle
persone e le cose dette**. Il riferimento che ha in testa e' la voce avanzata di ChatGPT, per
latenza e per il fatto che capisce quando e' il suo turno di parlare.
La sua prima ipotesi di realizzazione: **girare l'audio da Chrome dentro Discord**, cioe' solo
il passaggio del microfono.

## Cosa gli ho detto (per non ripetermi da capo)

- **Il limite della via Chrome:** riceve tutte le voci **mescolate in un canale solo**, quindi
  non sa chi ha detto cosa e la memoria per persona non regge.
- **Il vantaggio del bot vero:** Discord consegna **uno stream audio separato per ogni utente**,
  quindi il "chi parla" e' gratis. E con i permessi puo' **mutare, dare ruoli, spostare, aprire
  canali**, cioe' fare davvero il manager invece del ChatGPT in cuffia.
- **Il problema numero uno non e' la latenza, e' il turno di parola** con quattro persone che si
  accavallano. Soluzione: si attiva solo se lo chiamano per nome.
- **Costo:** l'audio realtime si paga a minuto, sei ore di vocale pesano. Con l'attivazione a
  chiamata crolla.
- ⚠️ **Il trucco della CLI Pro non serve qui** ([[claude-cli-come-cervello-bot]]): solo l'avvio
  costa ~10 s sul suo i3-3220. E Claude oggi non ha voce nativa, servirebbero orecchie e bocca
  esterne.
- ⚠️ **Non puo' girare sul suo PC mentre gioca:** 8 GB ([[pc-hardware-whyed]]), e Discord in
  vocale e' intoccabile ([[discord-mai-chiudere]]).
- **Il primo passo giusto quando riparte** e' la prova sporca da venti minuti (cavo audio
  virtuale + ChatGPT voce in Chrome): serve a vedere se gli amici ci parlano davvero o si
  stufano in tre giorni, prima di costruire qualsiasi cosa.

**Why:** e' un'idea sua, buona, e il rischio vero e' che diventi il progetto numero 21 aperto
mentre gli altri restano fermi ([[ultimo-metro-conversione]]: uno esce, uno entra). Lui stesso
l'ha fermata, e questo va rispettato.

**How to apply:** tenerla scritta e basta. Se la riapre, partire dalla prova da venti minuti,
non dal progetto grosso. Non usarla come esempio di "cosa potremmo fare" in altre conversazioni.

## Aggiornamento 23/08/2026, seconda chiacchierata (sempre solo analisi, nulla costruito)

⚠️ **Vincolo suo, non negoziabile:** *«mai con api pagate o cose cosi', tutto gratis o con il
piano Claude Pro»*. Qualsiasi proposta futura che preveda un consumo a pagamento e' gia' scartata.

⚠️ **Ha ribadito di fermarsi:** *«e' solo un'analisi, non facciamo niente per ora, volevo solo
dirtelo»*. Vale ancora la regola: **non riproporgliela io**.

**La catena gratis esiste ed e' realistica.** Verificato sul suo disco il 23/08/2026:
- **ffmpeg** in `E:\AcapellaLab\bin`, **Node v24.19.0**, CLI Claude in `.local\bin\claude.exe`
- **faster-whisper con i modelli small e medium gia' scaricati** in `E:\AcapellaLab\whisper_models`
  (Python in `E:\AcapellaLab\venv_mix\Scripts\python.exe`). Sul suo i3 va usato **small**.
- Manca solo la voce: **edge-tts** (voce italiana neurale, gratis, non richiede Edge installato,
  che qui non c'e' piu' per [[pc-uac-e-edge]]) oppure **Piper** offline.
- Il "chi parla" e' gratis: `@discordjs/voice` da' **uno stream audio per utente**.

**Il cervello, il punto che gli ho spiegato e che va ripreso da li':**
usare Claude Pro per un vocale con 5 amici **consuma il suo limite Pro**, cioe' rischia di
restare senza Claude Code la sera per lavorare. Soluzione proposta: **Groq free tier per le
chiacchiere veloci** (sub-secondo) e **Claude Pro solo per le azioni da manager**. Gli schemi
piatti di [[claude-cli-come-cervello-bot]] funzionano gia' identici su Groq.

**Latenza onesta:** ~2 s contro i ~0,5 s di ChatGPT. Si abbatte facendolo **parlare in streaming**
(prima frase in voce mentre il modello scrive la seconda): primo suono a ~1 s.

**Dove girerebbe:** non sul suo PC mentre gioca (8 GB). Vie gratis: **Oracle Cloud free tier**
(4 core / 24 GB) o il suo **dual boot Ubuntu** quando non gioca.

## Il riferimento vero che ha in testa: NVIDIA PersonaPlex (analisi 23/08/2026)

Whyed ha chiesto **come fanno ChatGPT e il modello NVIDIA a essere cosi' veloci**. Il modello che
citava e' **PersonaPlex** (lui diceva "personalax"), NVIDIA, gennaio 2026, **7B a pesi aperti**:
`https://research.nvidia.com/labs/adlr/personaplex/` e `https://github.com/NVIDIA/personaplex`.

**Perche' sono veloci, la spiegazione che ha capito:**
1. **Non e' una catena, e' un modello solo.** ASR + LLM + TTS = tre attese in fila. Loro fanno
   audio dentro / audio fuori in **un passaggio unico**. E' il 90% della differenza.
2. **Full duplex: ascolta e parla nello stesso istante**, non a turni. Mentre l'altro parla, sta
   gia' generando.
3. **Da qui viene il "sa quando rispondere"** che lo aveva colpito: il momento in cui parlare e'
   **imparato come parte del parlato**, non deciso da un timer sul silenzio. Per questo puo'
   interrompere, fare "mmh", ridere sopra.
4. **70 ms di cambio turno**, contro **1260 ms di Gemini Live** (18x).
5. Il "persona" del nome e' esattamente cio' che voleva: **ruolo in testo + campione di voce**.

⚠️ **Il muro, ed e' fisico, non economico:** PersonaPlex vuole **24 GB di VRAM** (3090/4090).
Lui ha una **GTX 1050** ([[pc-hardware-whyed]]): non ci entra, e non c'e' trucco o abbonamento
che lo aggiri. **Il costo non e' sparito, si e' spostato dall'API alla GPU.**

**Come gliel'ho chiusa (tono da riusare, gli e' piaciuto):** il modello e' **pubblico e non
scade**, quindi il giorno che ha una scheda seria il livello ChatGPT ce l'ha in casa senza pagare
nessuno. Nel frattempo le opzioni sono: la catena gratis a ~1 s percepito che gira sul suo PC,
oppure il modello quantizzato su GPU in prestito a ore (Colab/Kaggle) **buono per provarlo, non
per tenere un bot acceso in vocale**.

## 23/08/2026 - LA STRADA FURBA: e' gia' scritta, si monta

Whyed ha chiesto se esistesse una repo gia' pronta ("esiste sempre la strada piu' buona,
compatibile e veloce"). **Aveva ragione lui**, trovate:
- ⭐ **`pladisdev/Discord-AI-With-STT`** - fa gia' IL pezzo che gli interessa: **sa il nome di chi
  parla, gestisce piu' persone che parlano insieme, ogni trascrizione esce con lo username**.
- **`KickerMix/Discord-Local-LLM-VoiceChat-Bot`** - tutto locale, **attivazione a parola chiave**.
- **`nullabork/talkbot`** - voce diversa per utente, **Kokoro locale**, zero chiavi API.

⚠️ **DATO HARDWARE CORRETTO (misurato con nvidia-smi):** la GTX 1050 ha **2048 MiB, cioe' 2 GB**,
non 4. Driver 560.94, compute capability 6.1. Conseguenza: **Mini-Omni-2** (~1,5B, il piu' piccolo
speech-to-speech tutto-in-uno, ~4 GB) **non entra**. Quella categoria e' chiusa su questa macchina.

**La combinazione che invece torna nei 2 GB:**
- `faster-whisper small` int8 = **~1 GB VRAM** (gia' scaricato in `E:\AcapellaLab\whisper_models`)
- **Kokoro-82M** per la voce: 2-3 GB **oppure direttamente su CPU**
- cervello su **Groq free** (~0,5 s)
- totale stimato: **sotto il secondo**, tutto gratis
⚠️ **Non puo' girare mentre gioca:** 2 GB condivisi con Valorant sulla stessa scheda.

**Nota sul suo umore, per non ripetere l'errore:** a un certo punto ha letto la mia analisi come
"o paghi o niente" e si e' arrabbiato. **La formulazione giusta e' quella che ha funzionato:**
l'unica cosa che non si ha gratis sono **i 70 ms**, non il bot. E il pezzo che gli interessa
(sa chi parla, ricorda, ha le mani sul server) **ChatGPT non lo da' nemmeno a pagamento**.
