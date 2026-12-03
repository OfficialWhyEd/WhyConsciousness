---
name: skill-design-e-mascotte
description: "Catalogo delle Agent Skill per mascotte, loghi, icone e design trovate il 25/08/2026 - da usare invece di disegnare a mano"
metadata: 
  node_type: memory
  type: reference
  originSessionId: 29d624db-0632-4ac2-8a3f-4225ef7f1e4c
  modified: 2026-08-25T17:01:24.993Z
---

Skill e repo da usare per qualunque lavoro di design, mascotte, loghi e icone.
Vedi [[branding-ip-as-logo]] per la regola: **mai disegnare a mano**.

**Mascotte e loghi**
- `s1dashu/ip-as-logo-skill` (4.2k) - la principale, IP mascot logo
- `WillNam/ip-as-logo-skill-plus` - stessa + 20 brand preset + template per settore
- `heminghaoa/ip-as-logo-gallery` - esempi gia' fatti

**Icone e asset web**
- `alonw0/web-asset-generator` (488) - favicon, app icon, immagini social
- `wukangcheng2944/claude-skill-icon-finder` - icone da Lucide, Heroicons, Phosphor, Tabler

**Design generale**
- `anthropics/skills` (171k) - dentro ci sono `canvas-design` (PNG/PDF), `algorithmic-art` (p5.js), `brand-guidelines`, `frontend-design` (anti AI slop), `web-artifacts-builder`
- `rampstackco/claude-skills` (749) - 59 skill: brand, design, contenuti, SEO, dev
- `uxKero/anydesign` (163) - da immagine/URL/Figma tira fuori un design.md completo
- `wholiver/swiftui-design-skill` - sei regole anti AI slop, revisione a cinque dimensioni

**Generazione immagini (serve per far girare ip-as-logo)**
- `sanjay3290/ai-skills` (404) - skill `imagen`, usa l'API di Google Gemini
- `MomoFadaly/image-gen` - router su 10 modelli (Gemini, GPT Image, Flux)
- `kjx-talesofai/claude-skill-image-generation` - GPT Image 2 con reference locali
- `anandpareek-hub/pixelbin-claude-skill` - 85+ API immagini e video

**Il blocco:** tutte richiedono una API key (Google Gemini o OpenAI). In Claude Code non c'e' nessun generatore di immagini attivo di default.
