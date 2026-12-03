---
name: Workflow costruzione video Remotion con audio Edoardo
description: Come si costruisce un video Remotion con kinetic typography + B-roll sincronizzati su audio ElevenLabs — stack completo con tutti i pacchetti
type: project
---

Il video 01-intro-edoardo è il template base per tutti i video futuri. Struttura e workflow da replicare sempre.

**Stack:**
- Remotion 4.0.459 + React 19 + TypeScript + Tailwind v4
- Audio: ElevenLabs (voce italiana) → `public/audio.mp3`
- Timestamp parole: Whisper (word-level) → array `SEGS` in MioVideo.tsx
- Whisper CLI: `/Users/[utente]/Library/Python/3.9/bin/whisper`
- Comando Whisper: `whisper <file> --model medium --language Italian --word_timestamps True --output_format json --output_dir <dir>`

**Pacchetti @remotion SEMPRE installati (standard su ogni nuovo progetto):**
- `@remotion/transitions` — fade, slide, wipe, flip, clockWipe, zoomInOut, zoomBlur — usare con TransitionSeries
- `@remotion/google-fonts` — font Google garantiti nel render finale
- `@remotion/fonts` — font locali con loading garantito
- `@remotion/preload` — preloadAudio/preloadVideo in index.ts per evitare frame bianchi
- `@remotion/lottie` — animazioni Lottie JSON come componenti React (`<Lottie animationData={...} />`)
- `@remotion/gif` — GIF animate come componenti (`<Gif src={...} />`)
- `@remotion/light-leaks` — effetti light leak cinematografici (`<LightLeak />`)
- `@remotion/player` — player React embeddable
- `@remotion/media-parser` — legge metadata video/audio in script Node.js

**Come installare su nuovo progetto (tutti in una volta):**
```
npm install @remotion/transitions@4.0.459 @remotion/google-fonts@4.0.459 @remotion/fonts@4.0.459 @remotion/preload@4.0.459 @remotion/lottie@4.0.459 @remotion/gif@4.0.459 @remotion/light-leaks@4.0.459 @remotion/player@4.0.459 @remotion/media-parser@4.0.459
```

**Cartelle progetti:**
- `~/Remotion/_template` — template base con TUTTI i pacchetti già installati e MioVideo.tsx con tutti gli import pronti
- `~/Remotion/01-intro-edoardo` — video "La Soglia" (2min+, kinetic text + B-Roll, landscape 1920x1080)
- `~/Remotion/il-cornettino` — viral clip coleottero rinoceronte (10s, portrait 1080x1920)
- Nuovo progetto: `cp -r ~/Remotion/_template ~/Remotion/nome-progetto`

**Struttura file standard:**
- `src/MioVideo.tsx` — composizione principale: audio + kinetic text + BRoll
- `src/BRoll.tsx` — tutte le motion graphic B-roll (scene separate)
- `src/index.ts` — registerRoot + preloadAudio/preloadVideo
- `src/Root.tsx` — Composition con id, fps, width, height, durationInFrames
- `public/audio.mp3` — traccia audio
- `public/video.mp4` — video sorgente (se presente)
- `avcompat_full.dylib` — fix macOS 12 (copiare da 01-intro-edoardo)

**Layout a due zone (OBBLIGATORIO per video parlati landscape):**
- Zona animazioni: top ~680px, centrata a AZ_CY ≈ 340px
- Zona testo: bottom ~360px (y: 720–1080)
- MAI sovrapporre testo e animazioni

**Kinetic typography:**
- Ogni parola entra con spring fisico (damping:12, stiffness:120)
- Parola attiva: scala 1.08×, pulse con sin
- Font: Georgia/Charter serif per parole emotive, Inter per normale
- Font size: ≤12 char → 150px, ≤25 char → 120px, else 90px
- ACCENT: dict parola→colore per highlight chiave

**B-Roll:**
- Ogni scena ha finestra temporale in secondi (fi = fade-in/out helper)
- AZ_CX = 960, AZ_CY = 340 per posizionamento centrale (landscape)
- Stile: dark, minimal, cinematografico — meno è più

**Render (macOS 12 Monterey):**
- `npm run render` — usa `--concurrency=1` e Chrome installato
- Script: `remotion render <CompositionId> out/video.mp4 --concurrency=1 --browser-executable="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"`
- Richiede `avcompat_full.dylib` (da 01-intro-edoardo)
- Durata render: ~20 min per ~3 min di video a 30fps su Mac Intel
- Studio preview: `npm run dev` → localhost:3000 (porta custom con --port XXXX)
