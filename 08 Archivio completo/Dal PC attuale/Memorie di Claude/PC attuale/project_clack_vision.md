---
name: CLACK — Visione agente editor video
description: CLACK deve essere un editor AI autonomo che studia i video virali, scarica template, usa karaoke captions e produce video di qualità pari ai top creators
type: project
originSessionId: 2104e55b-30c8-4d1c-ae05-4256eee720ce
---
CLACK non è solo un renderer Remotion. È un agente editor con autonomia totale:

1. **Karaoke captions**: la voce deve essere trascritta parola per parola, sincronizzata al millisecondo. edge-tts SubMaker genera i timestamp — Remotion li usa per il karaoke.

2. **Ricerca virale**: CLACK scarica con yt-dlp i video trending su TikTok/Instagram, li analizza per stile editing, hook timing, motion graphics, e salva le insight in `clack_memory.json`.

3. **Template library**: CLACK ha libertà totale di scaricare template Remotion da GitHub, npm, o costruirne di nuovi ispirandosi ai video analizzati.

4. **Memoria editoriale**: ogni video pubblicato aggiorna `data/clack_memory.json` con cosa ha funzionato (hook style, caption density, cut timing, colori, music energy).

5. **Analisi video con Claude**: CLACK usa `claude -p` per analizzare trascrizioni + metadati dei video virali e capire il pattern editoriale.

**Why:** il primo video era "terribile" — sfondo piatto, testo statico. I top creators usano karaoke captions esplosive, B-roll dinamico, sound design, hook nei primi 2 secondi.

**How to apply:** ogni volta che si lavora su CLACK o sui template Remotion, ricordare che l'obiettivo è video indistinguibili da quelli di creators con 1M+ follower. Karaoke captions + motion graphics sono non negoziabili.

## Template Remotion valutati per TikTok/IG (2026-05-20)

CLACK ha analizzato 80+ template da GitHub. Top picks per karaoke/virale:
- `ayush-that/jiang-clips` — pipeline longform→vertical clips con scoring AI (score 7/10, non karaoke)
- `reactvideoeditor/remotion-templates` — 80 template, valutare per karaoke_ready e visual_impact

Integrazione con WhyPost: CLACK agisce come agente CLACK nel team WhyPost per render video.

## Idee future da Edoardo
- Agente persistente @agent-clack che si ricorda tutto tra sessioni (proposto 2026-05-20)
- Possibile nome: CLACK come agente con memoria propria
