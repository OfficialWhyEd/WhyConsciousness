---
name: Progetto Remotion - struttura e workflow
description: Dove vivono i progetti video Remotion e come crearli
type: project
originSessionId: 78c4064d-8e3a-4014-898f-897ad0be6d97
---
Cartella progetti: ~/Documents/Remotion/

Struttura:
- _template/     ← template base, non toccare
- nuovo-video.sh ← script per creare nuovi progetti
- 01-nome/       ← primo progetto
- 02-nome/       ← secondo progetto
- ...

**Why:** ogni progetto video ha la sua cartella numerata e nominata, così è tutto organizzato e trovabile.

Come creare un nuovo progetto:
  cd ~/Documents/Remotion && ./nuovo-video.sh nome-progetto

Stack template: Remotion 4.0.459, React 19, TypeScript, Tailwind v4, ffmpeg bundled (x86_64).
Render: npm run render → out/video.mp4
Dev: npm run dev → Remotion Studio su localhost

**How to apply:** ogni volta che Edoardo chiede un video, usa questo workflow. Chiedi nome/tema se non specificato, poi crea il progetto con lo script.
