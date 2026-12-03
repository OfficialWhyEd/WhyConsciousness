---
name: riser-metallic-intro
description: "Ogni video HyperFrames deve iniziare con sfx-riser-metallic.wav prima dell'hook — regola fissa"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 9adcf0e9-d98f-4a2f-bc48-89dcc96b4f57
---

Ogni video HyperFrames/TikTok deve avere `sfx-riser-metallic.wav` (azisjs Free SFX Vol 1) all'inizio, PRIMA che inizi l'hook/spiegazione vera e propria.

**Why:** Crea tensione e aspettativa prima del contenuto. L'utente ha confermato che è importante e deve essere sempre presente.

**How to apply:**
- Aggiungi sempre `<audio class="clip" data-start="0" data-duration="1.30" src="assets/sfx-riser-metallic.wav">` in ogni nuovo video HyperFrames
- Il file è in `/Users/[utente]/Documents/Pack Editing/azisjs - Free SFX Vol 1/riser-metallic.wav`
- Deve partire a data-start="0" o leggermente prima dell'animazione principale
- Usa un track-index libero (tipicamente 41+)

Vedi anche: [[sfx-azisjs-free-vol1]]
