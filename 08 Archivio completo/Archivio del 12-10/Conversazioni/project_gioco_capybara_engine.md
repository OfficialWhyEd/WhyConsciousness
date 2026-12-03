---
name: project_gioco_capybara_engine
description: newover — RPG sandbox multiplayer AI-native di Edo; agente Giocher + strategia motore fork Capybara + dottrina di design distillata da playlist
metadata: 
  node_type: memory
  type: project
  originSessionId: cb727604-83f5-4e18-9eee-88f4400dbb44
  modified: 2026-07-24T12:46:49.988Z
---

Progetto gioco di Edo: **newover** — RPG sandbox multiplayer AI-native. Mondo vivo, non
scriptato, stocastico (rif. Outer Wilds, Red Dead), missioni che si rigenerano ogni giorno,
storia infinita personalizzata. Pilastri: combattimento a dadi (Baldur's Gate), famigli+gare
(Palworld), oggetti dal nulla (Scribblenauts), economia/skin + evoluzione elaborate. Per sé e
amici, ma con orizzonte commerciale (licenze contano già). Cartella:
`~/Documents/💻 Progetti/newover - the game/`.

**Strategia motore (Brief v2.0, 2026-07-24 — RICOGNIZIONE, non decisa):** revisione della
premessa "custom da zero" (= mesi di plumbing indifferenziato). Ricetta = **fork di Capybara**
([d-liya/capybara_2d_engine](https://github.com/d-liya/capybara_2d_engine), MIT, 2.5D,
agent-friendly: `src/Game.ts` in un file, `.claude/skills`, `npc-primitives`) come scheletro +
**layer cognitivo su WhyChat** (loop stile AI Town riscritto, min 3 chiavi Groq + 2 Gemini) +
asset rimescolati + sistemi proprietari. Il valore vive nel **bridge** (gioco + NPC vivi).
Confronto: Capybara (scheletro senza cervello) vs AI Town (cervello senza gioco) vs nAIVE
(completo ma licenza a 3 anni). Divisione netta: engine=corpo, LLM=cervello, mai cablato dentro.
Da verificare su Mac Intel Monterey ([[project_progetti_preview_non_testati]] mindset).

**Estetica:** kawaii ma serio/curato, pixel-art 2.5D, massimo impatto col minimo di risorse.
Regola d'oro (= [[feedback_taste_no_strada_facile]]): **UN anchor pack** (candidato *Tiny
Swords*), tutto il resto piegato a quello (palette Lospec + ripasso Aseprite). Fonti: itch.io,
Kenney, game-icons.net. Asset mai da zero/grezzi; animazioni con telegraph, qualità pro.

**Agente Giocher (creato 2026-07-24):** il "cervello" del progetto (gusto+priorità), non
motore. "Addestrato" analizzando la playlist YouTube `PLOTeY-EsQSeA` (8 video game-dev) →
appunti-fonte citati + **paper-dottrina stile Apple/Anthropic** "Style and Systems by Necessity"
(6 principi, tesi: la costrizione È l'estetica). In `newover - the game/giocher/`. Metodo video
riusabile (yt-dlp + whisper), registro dei visti per flusso incrementale (Edo può aggiungere
video). Paper live: [[reference_paper_giocher]]. Combacia con [[project_stanza_zero_vision]] e i
progetti Claude-as-brain [[project_whycavalry_mcp]] / [[project_whyemugba]].

Codice esistente (tentativo DeepSeek, ECS da zero in JS, 95 test verdi) superato dalla strategia
fork: da rifare, non ancora rimosso ([[feedback_mai_ricominciare_da_zero]]: archiviare, non cancellare).

**Design canon (2026-07-24, in `newover - the game/design/`):** Brief v3.0 + Doc5 (Postilla) +
Doc6 salvati. ⚠️ manca il "Documento 4" (economia/matchmaking/ladder), citato ma non fornito.
Evoluzioni chiave v3: combattimento a **8 layer** (il dado è solo il substrato); **musica
adattiva generativa** = il fossato competitivo (Edo è audio engineer London School of Sound,
stem originali stile No Man's Sky); cognizione NPC a **3 livelli** (L3 LLM / L2 GOAP / L1
behavior-tree); pipeline asset **LoRA su HF** (l'anchor style diventa un generatore) + Wan2.2
per animare + Kokoro/Chatterbox TTS; **AI Director** = un cervello, quattro uscite (difficoltà/
eventi/musica/tono NPC) — è dove è confluito il World Mood Vector. Doc5: **modello a 3 strati**
(canonico/sociale/personale, regola "aggiunge mai contraddice", test delle testimonianze); casa
come ancora; generosità basata sul bisogno = relazione sociale non drop. Doc6: NPC che fanno
figli (crossover di soul-file, = allevamento famigli); **cognizione come budget** con
promozione per attenzione (tier 3/2/1); telefono diegetico + social in-game (feed = livello di
scoperta degli eventi emergenti). **Rischio n.1 = lo scope** (≈5 giochi): la verticale sottile
(NPC vivo → memoria → musica → 1 combattimento) è l'intera scommessa.
