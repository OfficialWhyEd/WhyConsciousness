---
name: project-whycasino
description: "WhyCasinò — social casino (dollari finti) a tema crew, slot + live casino stile Evolution/Stake"
metadata: 
  node_type: memory
  type: project
  originSessionId: ad486fc6-1181-47c8-879c-dbff43cbfa27
---

**WhyCasinò**: social casino con valuta finta (WhyCoins) per Edoardo e la crew, ispirato a 888/Stake/Evolution ma originale. Repo: `~/Documents/💻 Progetti/WhyCasino/` (git init, non ancora su GitHub). Obiettivo: qualità commerciale, un giorno pubblicabile.

**Architettura decisa:** monorepo pnpm (`apps/web` React+Vite, `packages/ui` design system, `packages/shared` tipi, `services/engine` futuro). Backend giochi live = **Cloudflare Workers + Durable Objects** (game loop server-side che gira anche a zero utenti, WebSocket, provably-fair). Deploy Cloudflare Pages.

**Modello "live":** tavoli real-time con motion-graphics (no dealer umano video), pronti per croupier AI dopo. **Catalogo a parità Evolution** (~50 giochi + slot + Ciurma 4/Pirots) in `docs/lore/GAMES.md`, ognuno con micro-lore nel mondo della crew.

**Personaggi/lore** in `docs/lore/LORE.md`: 🐌 Far Orani (lumaca/faro, gioco-bandiera Crazy Orani), 🏍️🚀 Frank = Argiam (STESSA PERSONA: moto/patatine E astronauta), 🦕 Dino Estrada = Antho/Anthony Estrada (triceratopo con la sua faccia), 🐡 pesce abissi, 🎸 Drem. Catchphrase: SPQR/PAZZESCO/VINARK/RICOTTATI/GALERA/GHE-GO. Alcuni giochi hanno video intro (MotorFrank, People Podcast Slot) → /assets/games/<slug>/intro.mp4.

**Account vs personaggi:** i personaggi lore sono fissi (crew). Gli UTENTI sono separati e la REGISTRAZIONE è APERTA A TUTTI (pubblica): chiunque può iscriversi, creare il proprio account e scegliere il proprio nome/username. NON è invite-only. Requisito del sotto-progetto auth/economia.

**Asset:** generati con Gemini/Nano Banana (`docs/lore/ASSETS.md`). 3 chiavi in `.env` gitignored. ⚠️ BLOCCO SCOPERTO 2026-07-01: le chiavi funzionano per il TESTO ma il FREE TIER ha quota IMMAGINI = 0 ("limit: 0, model gemini-2.5-flash-preview-image"). La generazione immagini (Nano Banana/Imagen) richiede BILLING attivo sul progetto Google (~$0.03-0.04/img). Pipeline pronta in `services/assetgen/generate.mjs` (rotazione chiavi) — serve solo una chiave con billing. ALTERNATIVA GRATIS ILLIMITATA trovata: **Pollinations.ai** (no key, modelli Flux) — `services/assetgen/covers.mjs` genera copertine gratis (sequenziale, backoff 429). Ottima per copertine/sfondi/logo SENZA volto (emblema W+lumaca generato bene). REGOLA FERREA #1 (Edo): i VOLTI degli amici devono restare ESTREMAMENTE FEDELI → serve img2img dalle foto reali (references/images/), meglio Nano Banana con billing; Pollinations text-to-image NON basta per i volti. Handoff completo in `docs/HANDOFF.md`. **Regola #1: face-consistency** — volti reali della crew identici ai reference (foto amici in `references/`, gitignored, mai su GitHub/bundle).

**LIVE al 2026-07-01:** sotto-progetto 1 (shell + design system) COSTRUITO, buildato, testato e DEPLOYATO.
- Repo GitHub PUBBLICO: https://github.com/OfficialWhyEd/whycasino (account OfficialWhyEd)
- Sito live: https://whycasino.pages.dev (Cloudflare Pages, progetto "whycasino", branch main). Deploy: `pnpm --filter web build && wrangler pages deploy apps/web/dist --project-name whycasino --branch main`
- Stack fatto: monorepo pnpm (via corepack), apps/web (React+Vite), packages/ui (design system dark-neon), packages/shared (tipi + leaderboard TDD 3/3). 50 giochi in apps/web/src/mock/games.ts. Shell: lobby, categorie, gioco, classifiche daily/weekly, profilo.
- REDESIGN premium fatto dall'agente designo (5 skill in ordine, iPhone-first): bottom tab bar glass con safe-area, hero "in vetrina" (Crazy Orani), rail scroll-snap, componente Segmented, font Space Grotesk + Plus Jakarta Sans, key-art per cover mancanti. Commit 991c562+275bead, DEPLOYATO su whycasino.pages.dev. Build 321kB/102kB gzip.
- Nota: pnpm non era installato → attivato con `corepack prepare pnpm@9 --activate`. Push GitHub richiedeva `git config http.postBuffer 524288000`.

**Feature richiesta (retention): PWA "Aggiungi alla schermata Home".** WhyCasinò installabile come app col suo logo (manifest + service worker, no store). Pop-up-tutorial fatto bene mostrato dopo la presentazione iniziale + ogni tot: spiega "schiaccia Condividi → Aggiungi alla schermata Home" con immagine (Edo manda l'immagine). iOS Safari = tutorial manuale (Share sheet); Android = beforeinstallprompt nativo. Da costruire dopo il redesign designo, con la nuova UI.

**FASE 2 — visione social + economia (da fare in nuova sessione, dopo designo). Deve essere impeccabile.**

SOCIAL (parte importante ma NON il fulcro del sito):
- Ogni utente ha il proprio profilo; può modificare immagine profilo E immagine copertina.
- Storie (stile IG), Post (condividere vincite specifiche).
- Real-time: si vede che gioco sta giocando uno (se sta giocando).
- Sezione dedicata per ognuna di queste cose.
- Achievement mostrati nel profilo; ranking in base a QUANTO vinci → sei migliore/peggiore di chi gioca ora, punteggio più o meno alto.
- Gli achievement RESTANO anche se perdi valuta.

ECONOMIA (fondamentale, non ancora progettata):
- Gestire RTP (Return To Player) e il "banco" come i migliori (studiare come fa Stake: backend, RTP, come i vari giochi sono impostati per avere certi valori, dall'inizio alla fine).
- REGOLA CHIAVE: non far MAI finire i soldi a zero definitivamente — meccanismi di rientro: GIRI GRATUITI che regalano spin, RUOTA BONUS GIORNALIERA (Edo: "ruota di meson de multiverso giornaliera"), ricariche/bonus intelligenti. WhyCoins finti.
- L'economia deve essere REALE, COMPETITIVA e REALISTICA (credibile come i veri casino), bilanciata bene dal punto di vista economico, non finta. Struttura intelligente, aperta a tutti, divertente.
- Fonti di monete/ricompense: ACHIEVEMENT (danno monete + cose divertenti da sbloccare, oltre a restare sul profilo), CODICI PROMOZIONALI che Edo si inventa ogni tanto (riscattabili → serve pannello admin per crearli), giri gratuiti, ruota giornaliera, bonus.

Edo vuole: quando designo ha finito TUTTO il redesign, AVVISARLO → si passa alla fase 2 in un'altra sessione.

**Prossimo:** sotto-progetto 2 = motore giochi live (Durable Objects, Crazy Orani per primo) + generazione asset Nano Banana (chiavi in .env, gemini-3-pro-image). Ogni gioco va trattato con pari cura (richiesta Edo). Vedi [[feedback-5skills-sempre]] [[reference-bibbia-design-skills]] [[feedback-riusa-codice-esistente]] [[reference-cloudflare-deploy]].
