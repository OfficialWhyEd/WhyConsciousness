---
name: project-wavescheck
description: "WavesCheck — sito reference dei 233 plugin Waves V14, live su GitHub Pages"
metadata: 
  node_type: memory
  type: project
  originSessionId: 1c621dae-2b50-4965-a702-8c04044343be
---

**WavesCheck By WhyEd** — reference visiva di tutti i 233 plugin Waves Complete V14 con ricerca semantica intelligente (cerca per uso/strumento/vibe, non solo per nome: "scaldare la voce", "loud master", "anni 80").

- **Live:** https://officialwhyed.github.io/wavescheck/ (GitHub Pages)
- **Repo:** https://github.com/OfficialWhyEd/wavescheck — account GitHub `OfficialWhyEd`, account Vercel `officialwhyed` (Vercel scartato, si usa Pages)
- **Locale:** `~/Documents/💻 Progetti/WavesCheck/` — sito statico, `index.html` self-contained (HTML+CSS+JS inline) + `waves-imgs/` (229 anteprime). Nessuna build. Deploy automatico: `git push` su `main` → Pages aggiorna. Serve `.nojekyll` (altrimenti il build Pages fallisce).

**Preferenze emerse:** Edoardo vuole il sito **semplice e compatto**, NON cinematic. Ho fatto una versione cinematic (hero a tutto schermo, spotlight, GSAP) ed è stata **scartata** perché "prende troppo spazio". I file cinematic restano in `assets/`+`vendor/` se mai servissero, ma non sono pubblicati. Immagini con `object-fit: contain` centrate; 3 file erano HTML rotti (Center, S1 Imager, Waves Harmony) → resi placeholder. Palette ambra su charcoal (no viola). Vedi [[feedback_collaborazione]].

**Da fare se richiesto:** renderla "più bella" senza stravolgere/appesantire; aggiungere feature di ricerca "intelligentissime mai viste".
