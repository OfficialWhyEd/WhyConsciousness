---
name: project-bikegreen-reimagined
description: "Redesign d'autore cinematografico di bikegreen.eu — sito completo React+GSAP+R3F, verde, bici 3D exploded-view, possibile pitch che porta soldi"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4f2a434c-2192-44ed-b5e6-a3d7277a4553
  modified: 2026-07-25T01:38:37.960Z
---

**Bike Green // Reimagined** (dal 2026-07-14): redesign d'autore del sito bikegreen.eu (Bike Green Group — noleggio/vendita/tour bici in Sardegna). Obiettivo: pitch premium che può portare soldi. Copia fedele nei contenuti, reinventata nell'esperienza.

- Path: `~/Documents/💻 Progetti/bikegreen-reimagined/` — app in `app/` (Vite + React 19 + TS + Three/R3F/drei + GSAP).
- Docs guida: `BRIEF.md` (concept + dottrine immagini/componenti/3D) e `SITEMAP.md` (checklist completezza: tutte le pagine dell'originale).
- Chiave creativa: verde `#61a229` come anima assoluta, dark cinematico, luce sarda. Firma = bici 3D procedurale che scende → exploded view con label tecniche → riassembla sul payoff "Il ciclismo è un modo per esplorare il mondo".
- Immagini reali del sito in `app/public/img/real/` (32 file). Vedi [[feedback-immagini-vere-non-ai]].
- Loghi originali in `PER-EDO-logo/` — Edo li rifà e li rimanda.
- Costruito principalmente dall'agente **designo**. Standard richiesto: completo al 1000% + impeccabile, componenti al massimo (magic MCP/21st.dev), tutto reattivo, iconografia a tema bici/verde/piante/ruote.
- Stato 2026-07-14: Home costruita (hero 3D + sezioni), in correzione verso immagini vere + 3D non-plastica + componenti; poi wave multi-pagina (routing + sidebar off-canvas). Non ancora deployato.

## Reality check 2026-07-17 (audit onesto, Edo incazzato)
Deployato live ma **voto 3/10 su mobile** (Sonnet+taste-skill, misurato col WebGL): la bici 3D **non renderizza NULLA su mobile** (readPixels trasparente), pagina 16.5k px di vuoto nero, carosello bici invisibile al touch, voci menu morte (Manutenzione/Ciclismo News/"+"), tipografia "tema WordPress" (Outfit generico), frammento bici tagliato. Edo: "slop, bombato, senza gusto". Ripartito con 2 agenti Fable: A = hero/bici (cerca GLB vero, ruota in asse, mobile-render), B = tutto il resto (mobile-perfetto + tipografia con carattere + icone animate vere + carosello + menu, dottrina del seme).

## VISIONE / ambizione (Edo, 2026-07-17) — obiettivo = VENDERE il sito, deve essere STRAORDINARIO
- Gusto ASSURDO, cinematografico: inquadrature, cambi di scena, prospettive. Sidebar incredibile, loghi + icone animate.
- **Mappe tour da urlo**: percorso TRACCIATO che si disegna, km/dislivello, BICI CHE SI MUOVONO lungo il percorso. Interattive, non statiche.
- La **bici 3D che scende va resa RIUSABILE** anche dentro le mappe / altre micro-scene 3D (modulare, parametrizzabile, ottimizzata "da Dio").
- Metodo: **non inventare niente da zero, riusare e rimanipolare** asset/repo/librerie (dottrina del seme, vedi [[feedback_riusa_codice_esistente]]). Non perdere NULLA del lavoro già fatto (incrementale, mai reset — [[feedback_mai_ricominciare_da_zero]]).
- Mobile perfetto senza se e senza ma. Usare DAVVERO le 5 skill UI ([[feedback_5skills_sempre]], [[reference_bibbia_design_skills]], [[impeccable]]). Edo: "puoi fare di meglio, lo so, ma devi ascoltarmi e non ignorarmi" → [[feedback_taste_no_strada_facile]], [[feedback_regole_neurodivergenza]].

## Stato 2026-07-25 — hero della home chiuso su due difetti veri (commit `d0d97f1`, `b23593a`, LIVE)
- **La doppia discesa era il Suspense, non il latch**: mentre il GLB scaricava, il fallback montava la bici PROCEDURALE, che scendeva; poi arrivava quella vera e rifaceva l'ingresso. Il latch stava dentro `BikeReal` e non sopravviveva allo scambio di componente → spostato in `scrollState` (globale, monotono), via la procedurale dal fallback, l'orologio dell'intro parte dal tempo reale dal caricamento pagina. Il poster (fermo immagine della bici VERA a riposo) copre l'attesa ed esce solo quando lo scambio non si vede.
- **Esploso su telefono**: le 5 targhette cadevano tutte sulla bici e la coprivano → numero tondo sul pezzo + legenda sotto il disegno (`.hero__legend`), che riempie anche la fascia bassa vuota. Desktop tiene le linee guida, riposizionate (nessuna sopra una ruota).
- **Le ancore erano coordinate a occhio**: ora sono il baricentro del nodo GLB, seguito lungo l'esplosione. Scoperta chiave misurata col dump `?probe`: la ruota posteriore esplode IN BLOCCO — cerchio, mozzo, rotore e cassetta finivano tutti in (-1.22, 0.83). Rimappate le voci su pezzi che si separano davvero (trasmissione→catena, freni→rotore anteriore). Il pezzo si sceglie per PREFISSO del nome (gltf-transform rinomina i duplicati con `_1`) + posizione misurata. Tutto in `app/src/hero/parts.ts`, lista unica letta da scena 3D e legenda.
- Nuova regressione `scripts/check-poster-swap.mjs` (scambio poster→3D a 30/6/1.5 Mbps). Verde anche `check-single-descend.mjs` e `audit-overflow.mjs` (13/13).
- **Limite delle verifiche headless**: con WebGL software il primo frame 3D arriva a ~4 s, quindi in headless l'intro è sempre già finita e il poster copre la discesa. Non testabile qui, serve device vero.
- **Ruote doppie = il modello, non il codice**: il GLB del configuratore Needle porta quattro copie `(Draggable)` mai animate, piu' la UI del configuratore (sfere colore/vista, telecamera). Staccate: via lo z-fighting e due ruote di geometria.
- **Fluidita' = una curva sola**: quota e rotazione dell'ingresso giravano su curve diverse (esponenziale vs smootherstep) e si leggevano come due movimenti separati. Regola generale, non solo qui.
- **Scroll orizzontale su telefono**: causa = pannello del menu chiuso a `translateX(102%)`, fuori schermo ma dentro il layout (406px). `overflow: clip` + `touch-action: pan-y pinch-zoom`. Check: `scripts/check-hscroll.mjs`.
- **Transizione di pagina a tema** (`PageTransition`): lama verde + bici che attraversa sul tracciato + nome destinazione. Un solo componente che intercetta i click sui link interni in cattura — vale ovunque senza toccare i <Link>.
- Trappola: i provini a contatto headless mentono sui COLORI (falsa "cupola verde"), e a velocita' piena non riescono a fotografare le transizioni (serve `?slowmo`).
- APERTO: conferma di Edo dal telefono + il suo voto. Dettaglio completo in `CONTINUATION.md` del progetto.

## Stato 2026-07-21 — difetti puntuali di Edo (voto suo 5/10) tutti chiusi, voto post 8/10
Edo ha girato il sito e dato **5**, con lista precisa. Tutti riprodotti/misurati/corretti e LIVE, nessuno era impressione:
- **Hero**: bici "scendeva due volte" = `settle()` aveva overshoot 4% + discesa da `max(intro,scroll)` non latchata → tolto rimbalzo (ease-out-expo) e latch monotono. "Si muoveva troppo" = rotazione -0.6rad su tutto lo scroll → ora si compie con l'apertura e si ferma. Plateau esploso 14%→26%. Copy che si sovrapponeva = fasi 0.70/0.74 accavallate + 5 annotation collassate al centro → copy sequenziale (mai 2 insieme, misurato) + **legenda a colonna** (0 sovrapposizioni, mobile+desktop). Luce: esposizione 0.92→1.06 + kicker freddo (carbonio non piu' perso nel nero).
- **"Linee senza motivo" mobile** = `.shopc` con `flex:1` (basis 0%) in colonna collassava le righe shop ad altezza 0, restavano i bordi 1px. `flex:none`. Stesso bug trovato nelle tile partner.
- **Mappa tracciato in mare** = avevo testato i PUNTI non la CURVA. Catmull-Rom sforza fuori dal poligono: misurato campionando il path, Giro 15.9% in mare (picco 12.6), PT 13.3%. Fix: tensione 1/6→0.085 + via rigenerati da `scripts/snap-route-to-land.mjs` (spinti nell'entroterra, iterati) → **0.0% entrambi**. Regressione: `scripts/check-route-sea.mjs`.
- **Icone "girano male/fuori asse"** = `transform-origin:12px 12px` ma SVG reso a 20px (viewBox 24) → origine al 60%. Ora 50% 50%; ruote girano sul proprio mozzo (`transform-box:fill-box`), cerchione fermo/raggi in moto; bici avanza invece di inclinarsi.
- **Tasti plain** → materia+riflesso+`:active` (unico feedback touch)+`:focus-visible`. **Icona sidebar** hamburger → pacco pignoni con `aria-expanded` (prima non richiudeva). **Griglia partner** `repeat(3,1fr)` (bandita) → bento asimmetrico 4+2/2+4/3+3.
- **GLB 4.3→1.9MB (-56%)** via `scripts/optimize-bike-glb.mjs` (tolte anim Needle inutilizzate + prune/dedup/weld, esplosione intatta) + **poster** 43-67KB nel fallback Suspense (mai piu' palco nero; bug mio: primo poster era toDataURL su WebGL = vuoto, corretto con screenshot elemento).
- **Contrasto WCAG** mai misurato prima: `scripts/check-contrast.mjs` su 10 route, ~40 sotto 4.5 tutti da UN token `--text-faint #6d736c` (4.04) → #868c84 (5.70). Zero falliti reali. Falsi positivi: `.btn--solid` (testo scuro su gradiente verde ~7:1) e numeri "01" ghost decorativi.
- **21st.dev**: provati entrambi i tool, `logo_search` non ha brand ciclistici, `[CHIAVE RIMOSSA]` risponde malformato (errore MCP). Riportato onestamente, non finto.
- Restano per il 9: nessun test su device reale di Edo, bici ancora scura-su-scuro, chunk three 1.28MB, PRODUCT.md/DESIGN.md assenti.

## Stato 2026-07-20 (notte) — passata larga COMPLETA, voto onesto 8.8
- Live su bikegreen-reimagined.vercel.app, ora **dominio di produzione del progetto** (si aggiorna da solo a ogni `vercel --prod`, doppione app-five-gold-58 estirpato via API — vedi [[reference-bikegreen-url]]).
- Fatto e verificato: bici VERA GLB nell'hero (Carbon Frame Bike CC-BY-SA, esplosione olografica scrubbata, credito in Privacy→Crediti); mappe tour cinematiche; passata larga su TUTTE le pagine interne (icone lucide animate, count-up, micro-interazioni, stagger a cascata in useReveal, PageHero due tempi); code-split three/gsap; **zero box bianchi** (7 bici flotta + card Home scontornate con `scripts/cutout-flood.py`, flood-fill + 2° pass bianchi racchiusi, output WebP); font Cabinet Grotesk+Satoshi.
- Verifica standard: `scripts/audit-overflow.mjs` (13/13 route ok) + `scripts/shot-page.mjs <route>` (390+1440, scroll graduale).
- APERTI: voto di Edo (mai arrivato); RIFINITURE FINALI in REQUISITI.md (bici mobile "si muove strana" — CONGELATA finché Edo non manda video; eventuale rimozione credito CC = sostituire modello con CC0/comprato prima della vendita); KTX2 resize GLB (rischioso, rimandato); taste-audit complessivo per il 9.

## Stato 2026-07-18 (sera) — palette charcoal shippata
- Git attivo in `app/`, ultimo commit `9d185ab`: palette neutralizzata (charcoal, "il verde vive SOLO negli accenti"), glow ambientali dimezzati, backdrop hero più luminoso (brightness 0.46→0.58), cutout Atala/Bontrager riscritti con alpha pulito. Prima: fix pin GSAP hero (vuoto nero desktop+mobile risolto), brand tiles con prodotti veri, materiali bici meno plastica, explode mobile compresso.
- Deployato e alias riagganciato → bikegreen-reimagined.vercel.app (200 ok).
- Gate 9/10 finale MAI completato: manca giro di verifica visiva onesto su produzione (desktop+mobile) dopo lo shift palette. Aperti anche: chunk HeroScene ~981KB (code-split), un asset bloccato da JWT, mappe tour interattive della visione mai iniziate.
- Nuove skill installate il 2026-07-18 direttamente utili qui: gsap-* ufficiali (ScrollTrigger/timeline/react), threejs-* (materials/lighting/postprocessing), design-dna, motion-design (LottieFiles), plugin genjutsu (/genjutsu:cast, /genjutsu:paint).
