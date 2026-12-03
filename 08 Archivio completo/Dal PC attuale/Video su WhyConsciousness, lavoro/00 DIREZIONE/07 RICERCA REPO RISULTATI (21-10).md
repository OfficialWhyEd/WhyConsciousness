# Ricerca repo per i nuovi video: risultati (21/10/2026)

Metodo: 7 ricercatori Haiku in parallelo (solo web), poi io ho controllato stelle, data ultimo push e licenza con `gh api` (tag VERIFICATO). Il resto è "dichiarato dal ricercatore, non verificato".
Collegato a: 06 NUOVI VIDEO, RICERCA REPO E TWEET 0xwhrrari. Niente installato, niente scaricato.

## SCOPO
Queste sono le repo e gli strumenti verificati. Il taglio per ingrandire WhyMotion, guardando cosa usa la gente su Instagram, TikTok e X, è nel file 08 COSA USA LA GENTE, INGRANDIRE WHYMOTION (21-10).md.

## La mia scelta (cosa metterei nella pipeline)

| Ruolo | Scelta | Perché |
|---|---|---|
| Regia (tutta) | **video-shotcraft** (già installata) | 12,7k stelle, push 17/10, Apache-2.0. 152 ricette di shot, 209 stili, sound design. VERIFICATO |
| Metodo frame + controllo | **howseen-ai/claude-motion-design** | 605 stelle, push 04/10, MIT. seek(t), Playwright, contact sheet, motion blur, loudnorm. Quasi uguale al nostro BANCO. VERIFICATO |
| Motion a codice | **HyperFrames** (68,4k, push 20/10, Apache-2.0) + **Remotion** (65,6k, push 20/10, licenza speciale da leggere) | già nelle skill. VERIFICATI |
| 3D | **blender-mcp** (ahujasid, 31,8k, push 20/10, MIT) | base Blender. VERIFICATO. Three.js WebGPU/TSL per shader |
| Taglio talking head | **auto-editor** (5,6k, push 20/10, Unlicense) + **faster-whisper** (26k, push 16/10, MIT) | silenzi + trascrizione. VERIFICATI |
| Schermo | **getopenscreen/openscreen** (4,7k, push 20/10, MIT) | il fork vivo; l'originale è archiviato. VERIFICATO |
| Verticale 9:16 | studiare **OpenShorts** (6,9k, push 20/10, MIT) | face tracking MediaPipe. VERIFICATO |
| Musica locale | **ACE-Step 1.5** (13,8k, push 11/10, MIT) | per Mixy, sotto 4 GB dichiarati. VERIFICATO |
| Matting (sfondo) | **MatAnyone 2** | 916 stelle, ultimo push 28/07, licenza da leggere. VERIFICATO in parte |
| Struttura agente | idea di **OpenMontage** | 70k stelle, ma AGPL-3.0 (non MIT come detto): solo idee, non il codice |

## Idee da rubare
- Da claude-motion-design: seek(t), bozza a 540p poi master, controllo pop/flash/seam, contact sheet, -14 LUFS.
- Dal tweet: contact sheet + 3 difetti con timestamp, regole di movimento per classe, gate di approvazione, cartella motion-studio.
- Da OpenMontage: la chat fa il regista, ogni scelta creativa passa da approvazione.
- Da Agent OS (dev.to): una clip Playwright per beat, contesto chiuso, dati veri.
- Il nostro sistema (BASE-STILE, banco, critica) è già più completo di quanto letto: nessuna fonte ha "critic" e "gate" come ruoli separati.

## Scartati o deboli
- remotion-video-director: 44 stelle, ultimo push marzo, nessuna licenza. Non vale.
- video-use (browser-use): 29k stelle, MIT, ma è montaggio, non regia. Da guardare per il taglio.
- MoneyPrinterTurbo, ShortGPT, short-video-maker e simili: stock generico, sono slop, voto 2-5.
- Pictory, Tella: a pagamento.
- Motion Canvas, Revideo, Theatre.js, Rive, mo.js: date non verificate, non adottare ora.
- Correzione sguardo: nessun modello buono trovato.
- Wan, LTX, Hunyuan (video generativo): possibili, ma VRAM non verificata e pesanti. Non ora (regola RAM).

## Da verificare ancora (buchi)
- Non cercato: b-roll automatico, sync audio telefono + PC, sottotitoli animati.
- Non verificati: DeepFilterNet, resemble-enhance, Demucs, beat detection, RIFE, F5-TTS vs OmniVoice, SeedVR2 (repo ufficiale).
- Reddit di ingbulk, X, Hacker News: i ricercatori non li hanno trovati. Letto solo il tweet 0xwhrrari.
- Licenza di Remotion per uso aziendale e licenza MatAnyone 2.
- Skills.sh e parte TSL: errore di limite richieste, da ritentare.
- Liste raccolte: awesome-opus5-5-videos, PDoomVideo (dichiarate, non aperte).

## Dettaglio per tema (voti dei ricercatori, 1-10)
**Regia/skill:** video-shotcraft 9, Remotion plugin ufficiale 7, video-use 6, videoagent-director 6 (non verificato).
**Blender/3D:** blender-mcp 8, blender-mcp-server jlpschell 7, Three.js WebGPU/TSL 9, webgpu-claude-skill dgreenheck 7 (1,25k stelle, push aprile), After Effects MCP 7, DaVinci Resolve MCP 7, Poly Haven 9 e ambientCG 8 (CC0).
**Motion graphics:** Remotion 9, HyperFrames 8, Manim Community 8, motion-skills iart-ai (MIT, da verificare).
**Talking head:** auto-editor 9, faster-whisper 9, WhisperX 8, getopenscreen 8, OpenShorts 7, PowerEditor 6 (nuovo, licenza noncommercial), podcli, chatmonteur, resolve-jcut 6.
**Faceless:** OpenMontage 7, pipeline OpenClaw Remotion (Gitee, cinese) 6, template prompt-to-video Remotion 5.
**Modelli locali:** MatAnyone 2 8, SAM 3 8, ACE-Step 8, F5-TTS 7, Wan 2.1 1.3B 7, RVM 7, SeedVR2 7.
**Workflow Opus 5.5:** claude-motion-design 9, Agent OS 8, motion-graphics-skills charlie947 7 (352 stelle, MIT), makevoid music-video skill 6 (servizi a pagamento).
