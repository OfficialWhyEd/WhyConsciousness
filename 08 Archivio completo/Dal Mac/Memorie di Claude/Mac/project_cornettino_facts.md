---
name: Progetto cornettino-facts video
description: Video TikTok/Reels coleottero rinoceronte — stato aggiornato al 2026-05-19 dopo sessione completa
type: project
originSessionId: a3995eca-49bd-415a-a3e1-897df29c16fc
---
Progetto: ~/Remotion/cornettino-facts/

## Stato al 2026-05-19 (dopo sessione completa)
- MioVideo.tsx: 1320 righe, 10 scene SaaS: intro/forza/corno/innocuo/volo/cutaway/larva/giappone/recap/outro
- Root.tsx: ColeotteroFacts, 1080×1920, 2400f, fps=30
- @remotion/google-fonts@4.0.459 installato
- @remotion/renderer@4.0.459 installato

## Asset pronti
- Audio voiceover: `public/ElevenLabs_2026-05-19T12_11_50_Aita...mp3` (65.78s, 1974 frame)
- B-roll: `public/video.mp4` (copiato da ~/Downloads/IMG_5239.MP4, video coleottero amico di Edoardo)
- Timestamps: `timestamps.json` (177 parole, word-level seconds)
- SFX: `public/sfx/` — riser_intro.wav, sweep_transition.wav, impact_number.wav, whoosh_in.wav, impact_volo.wav

## Completato in sessione
- Sincronizzazione scene/audio allineata ai timestamp Whisper
- Karaoke overlay a bottom:520 (safe zone TikTok confermata)
- ArcSVG rimosso da tutte le scene (vietato)
- Fraunces rimosso (vietato — usa CormorantGaramond italic 700)
- SFX ricchi mappati sui frame Whisper reali
- SceneRecap con highlight attivo (FACT_WINDOWS + gf prop)
- Transition blur su tutti i tagli scena

## Tipografia definitiva (NON usare Fraunces)
- Numeri → CormorantGaramond italic 700 ORANGE
- Enfasi → DMSerifDisplay italic 400 PURPLE
- Normale → Inter 500 WHITE

**Why:** Fraunces era usato in il-cornettino ma Edoardo lo ha rifiutato ("fa schifo"). CormorantGaramond è "quello di Claude" che voleva.
**How to apply:** Qualsiasi modifica tipografica: CormorantGaramond per serif/numeri, mai Fraunces.
