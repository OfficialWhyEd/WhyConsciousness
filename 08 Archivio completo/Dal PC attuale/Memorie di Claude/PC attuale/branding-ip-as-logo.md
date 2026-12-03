---
name: branding-ip-as-logo
description: "LEGGERE PRIMA DI DISEGNARE QUALSIASI LOGO, ICONA O MASCOTTE - si usa la skill ip-as-logo, NON si disegna a mano"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 29d624db-0632-4ac2-8a3f-4225ef7f1e4c
  modified: 2026-08-25T16:59:36.396Z
---

Per mascotte, loghi e icone Whyed usa l'approccio **IP as logo**: il personaggio (l'IP) non sta accanto al marchio, e' esso stesso il marchio.

**NON disegnare mai a mano (SVG, GDI+, System.Drawing).** Il 25/08/2026 l'ho fatto per l'icona di TonyHelper e la sua risposta e' stata "ma che cazz, perche questa cagata". La skill esiste apposta ed e' molto meglio.

**Le repo da usare** (clonare, leggere SKILL.md e seguirlo alla lettera):
- `https://github.com/s1dashu/ip-as-logo-skill` - l'originale, 4.2k stelle
- `https://github.com/WillNam/ip-as-logo-skill-plus` - stessa cosa piu' `references/brand-presets.md` (20+ preset per brand) e `references/industry-templates.md` (fintech, gaming, AI, food...). **Sono i preset di cui parla lui.**

**Come funziona la skill:**
- 3 direzioni proposte prima di generare, poi 6 candidati (A1/A2/B1/B2/C1/C2)
- esattamente 3 colori: 2 per l'IP + 1 per lo sfondo pieno
- 4-7 forme geometriche grandi, contorni spessi e arrotondati, niente punte
- personaggio in basso a sinistra o a destra, mai centrato, occupa 85-95%
- deve reggere a 32x32 come siluette nera

**Il vincolo che blocca tutto:** la skill richiede un modello di immagini di alto livello (GPT Image 2, Nano Banana Pro, Seedance 5.0 Pro) e **vieta esplicitamente di ripiegare su SVG**. In Claude Code non ho nessun tool di generazione immagini. Quindi o lui abilita un tool/API key, o gli preparo i 6 prompt gia' pronti da incollare altrove.

Vale per tutti i suoi progetti: [[whycremisi-obiettivi]], [[discord-live-time]], [[github-officialwhyed]].
Sul lato grafico dei paper vale invece [[valorant-paper-specifica]] (minimale, esagoni, simmetria).
