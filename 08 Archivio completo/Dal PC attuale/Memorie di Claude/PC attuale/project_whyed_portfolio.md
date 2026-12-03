---
name: whyed-portfolio
description: "Portfolio personale WhyEd in Next.js — stato sessione 2026-05-30, mobile in corso con /impeccable"
metadata: 
  node_type: memory
  type: project
  originSessionId: 5bad6076-607f-4b44-9656-9e6248262788
---

Progetto portfolio personale di Edoardo, deployato su Vercel (repo GitHub: OfficialWhyEd/whyed-portfolio).

**Cartella locale:** `~/Documents/WhyEd Portfolio/`

**Why:** Portfolio per presentarsi a collaboratori musicali, founder, recruiter creativi. Deve comunicare figura rara: tecnico che capisce la musica + musicista che costruisce strumenti.

**Stack:** Next.js 14, GSAP + ScrollTrigger, inline styles + globals.css, no Tailwind.

## Stato al 2026-05-30

### Completato
- Hero con cross-fade scroll foto naturale → foto rossa (GSAP ScrollTrigger)
- Portrait con mask-image iOS-compatible (singolo gradiente left→right)
- Timeline redesign: linea glow 2px, scan light animato, ring pulse, label badge, anno mobile
- Mobile CSS base: Timeline flat (border-left + ::before dot), Work grid 1 colonna, About foto singola
- Colori mobile: `--dim: #d2cfc9`, `--faint: #aaa7a2`
- HyperFrames rimosso dai progetti
- Deploy Vercel attivo — ogni git push aggiorna il sito

### IN CORSO — riprendere qui
**Skill caricata:** `/impeccable` (skill al percorso `~/.claude/skills/impeccable/`)
**Prossimo step suggerito:** `$impeccable adapt` per audit sistematico mobile/responsive OPPURE `$impeccable audit` per vedere tutto ciò che è rotto.

**Problemi mobile ancora aperti (segnalati dall'utente):**
- Testi piccoli grigi ancora poco leggibili su alcuni componenti
- Layout generale mobile "fa schifo" — non ancora verificato dopo ultimo push
- Non ancora testato: Ecosystem.jsx, Contact.jsx, Studio.jsx, Lab.jsx su mobile
- Sezione About: foto overlapping → singola foto (fix pushato ma non confermato visivamente)
- Work grid: 3 colonne → 1 colonna (fix pushato ma non confermato visivamente)

**Ultimo commit pushato:** `2bdd083` — "rimuove HyperFrames dai progetti"

## File chiave
- `~/Documents/WhyEd Portfolio/app/globals.css` — tutti gli stili + mobile CSS in fondo
- `~/Documents/WhyEd Portfolio/components/Hero.jsx`
- `~/Documents/WhyEd Portfolio/components/Timeline.jsx`
- `~/Documents/WhyEd Portfolio/components/Work.jsx`
- `~/Documents/WhyEd Portfolio/components/About.jsx`
- `~/Documents/WhyEd Portfolio/lib/projects.js` — dati progetti
- `~/Documents/WhyEd Portfolio/public/` — immagini (edoardo-eyes-dark.jpg, edoardo-eyes-red-gen.jpg, ecc.)

**How to apply:** All'inizio della prossima sessione sul portfolio, leggere questo file. Riprendere da `/impeccable adapt` o `audit` per il mobile. Dev server: `cd ~/Documents/WhyEd\ Portfolio && npm run dev` (porta 3000).

## Stato al 2026-07-11 (percorso NUOVO: ~/Documents/💻 Progetti/WhyEd Portfolio/)

**BILINGUE IT/EN LIVE (commit `a8919e2`, deploy Vercel verificato in produzione):** `lib/i18n.jsx` = LangProvider + `L(it,en)` + LangToggle nella nav («it/en», mono, rosso sull'attiva). Default = lingua browser (recruiter estero vede EN), scelta persistita in localStorage `whyed-lang`. Tradotte TUTTE le sezioni (Hero/Work/Timeline/Studio/Ecosystem/Lab/About/Contact/SideNav, progetti in lib/projects.js). Il lavoro era della sessione ec6f5a57 (2026-07-11 mattina) morta sul limite a build in corso — ripreso, verificato a video in entrambe le lingue, committato e deployato la sera stessa.

**RISOLTO — le «2 cose da togliere» erano Screenpipe e Raincast** (non progetti suoi, erano nel portfolio per errore). Rimossi il 2026-07-11 sera (commit `588b12f`).

**GIRO GRANDE 2026-07-11 notte (Fable 5, commit `588b12f`, deploy Vercel verificato live):** su richiesta di Edo «rivedi tutto, mobile migliore, aggiungi i programmi mancanti». Fatto: (1) **via Screenpipe e Raincast**, dentro **WhyMail, WhyCasinò (LIVE), WavesCheck (LIVE), WhyChat, WhyJarv** → 12 progetti software in `lib/projects.js`, tutti suoi, tutti bilingui IT/EN; (2) **screenshot reali** catturati dai siti/app live (whycasino.png, wavescheck.png, whymail.png in public/projects) — WhyMail va screenshottato col server acceso (`env PATH=... node server/index.mjs`, porta 8425), altrimenti esce la pagina d'errore; (3) **Work.jsx**: mappa immagini ri-agganciata ai nuovi id, vecchia libreria SVG per-pattern (200 righe, testo hardcoded scollegato) sostituita da UN thumbnail brandizzato data-driven; **badge «LIVE» reso ONESTO** (solo `p.live`, linka al sito, niente pallino pulsante = tell AI); (4) **mobile**: featured card da 58/42 affiancate → impilate (immagine sopra), righe musica compatte, verificato 390px con device-metrics veri, zero overflow. **Insidia**: `--window-size` di Chrome headless mente sul viewport CSS — per il mobile vero serve `Emulation.setDeviceMetricsOverride` via CDP (script in scratchpad shot-portfolio.mjs).

**CV allineato al portfolio (2026-07-11 notte, in 📄 Personale/CV Master EN, copia in WhyMail store/docs, commit WhyMail `1d07609`):** aggiunti **WhyMail e CLACK** → tutti i 12 progetti del portfolio sono nel CV; nota «A selection from 15+ shipped tools» sotto il titolo progetti (Edo: «non posso metterle tutte, sono troppe»); **consenso GDPR bilingue** in fondo (Reg. UE 2016/679 + D.Lgs. 196/2003). Tenuto in **2 pagine**: il segreto è stato togliere `break-inside:avoid` dalle entry (creava vuoti che spingevano su una 3ª pagina) + comprimere la sezione musica a una riga. Design coerente col portfolio (nome heavy, tagline mono «//» rossa). Date esperienze ancora vuote (Edo deve confermarle).
