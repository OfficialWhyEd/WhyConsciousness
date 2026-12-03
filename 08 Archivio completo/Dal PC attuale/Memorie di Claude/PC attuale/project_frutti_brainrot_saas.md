---
name: project-frutti-brainrot-saas
description: "Progetto nato 2026-07-13 dopo lungo brainstorm — SaaS per creare video \"frutti brainrot\" (telenovele animate stile @clipfruit1), crediti gratis poi a pagamento. Prima pipeline da terminale, poi il sito."
metadata: 
  node_type: memory
  type: project
  originSessionId: dd9ed876-fd11-4d3f-9024-b416879536f9
---

Direzione scelta dopo un lungo brainstorm (2026-07-13) in cui Edo ha bocciato molte idee (WhyChat, toy, micro-tool, beat-maker). Il seme buono è arrivato da lui: video di frutti con una storia. Riferimento visivo: account TikTok **@clipfruit1**.

**Il prodotto (cosa vendiamo):** un **sistema/sito per CREARE questi video**, modello crediti gratis → poi a pagamento (modello "visto e rivisto", lo sa). L'asso di Edo NON è l'originalità del tool ma le **idee assurde che diventano virali**. Funnel: a fine video un personaggio dice *"se vuoi fare video così vai su questo sito"*.

**Il formato dei video:** verticale 9:16, ~80-90s. Personaggi = **corpo umano + testa di frutto/verdura**, 3D stile Pixar. Contenuto = **micro-telenovele relatable** (tradimenti, dipendenze, riscatto/glow-up) con **voce narrante italiana in prima persona + caption + musica**. Il cuore virale = personaggio assurdo + emozione vera (solitudine, gelosia, riscatto).

**Sequenza decisa da Edo:**
1. PRIMA: pipeline **da terminale** (qui) per produrre i video. **I personaggi li fornisce Edo** (immagini). — segnato su sua richiesta esplicita.
2. DOPO: il **sito** (React), quando tutto funziona e/o i video diventano virali. Il sito che userà Edo sarà **lo stesso** degli utenti.

**Vincoli tecnici (imposti da Edo):**
- **Tutto in CLOUD**, deve funzionare bene, "non voglio problemi" (Mac Intel/Monterey non regge compute pesante locale).
- Animazioni: usare i **migliori modelli video open-source** (via inference hosted, es. Wan/LTX/Hunyuan) — Edo ha citato Veo/LTX. I video generati si **conservano in cloud** (Cloudflare R2, ha già token CF).
- Le immagini dei personaggi = gratis (Pollinations/FLUX già validato in [[reference_image_gen_gratis]]).

**Modello di business (chiarito 2026-07-13):** un **Higgsfield di nicchia**, SOLO per video brainrot. Il "magic" del sito = utente crea/carica un personaggio + scrive **UN prompt** → esce una **storia intera** nel nostro stile (mai identica). Monetizzazione: **piani a crediti** (gratis → pagamento) + **sponsor** quando la pagina tira. Edo fornisce SOLO personaggi + storie; Claude fa tutta la produzione tecnica.

**Motore narrativo (design chiave, 2026-07-13):** = **personaggi principali FISSI e coerenti** (Franko lumaca, Far Orani rana, Triceranthopo, Edoardo — Edo li produce già lui in Pixar 3D di alta qualità, Claude NON li rigenera) **+ comparse randomizzate** (le "ragazze"/rivali: frutta, animali, oggetti a caso) **+ formula di storia strutturata** (telenovela: hook → narratore ingenuo 1a persona → tensione → tradimento/twist → mazzata). Coerenza + struttura + casualità. Questo è il "magic" prompt→storia del sito. Temi: tradimenti, argomenti che scottano, relatable.

**Mandato "studiare lo stile":** i video di riferimento vanno analizzati a fondo (struttura narrativa, ritmo/beat, design personaggi, voce narrante 1a persona, caption, formula virale) e codificati in uno "style bible" che guiderà sia la produzione manuale sia il motore prompt→video del futuro sito.

**Vincolo chiave / onestà:** "open-source" ≠ gratis da eseguire. I modelli video (Wan 2.2 / LTX / Hunyuan) servono GPU cloud (fal.ai / Replicate) = costo di pochi centesimi a clip. L'unica cosa che deve dare Edo è la **API key di un provider** (legata al suo account/pagamento); fal.ai dà crediti gratis all'iscrizione → il clip di test costa 0. Tutto il resto lo fa Claude.

**Stack tecnico deciso (tutto gratis, validato in ricerca 2026-07-13):**
- Voce: **edge-tts** (voce it-IT-DiegoNeural, no chiave) ✅ funziona da terminale
- Caption: **faster-whisper** ✅
- Volti IDENTICI (requisito forte di Edo): **face-lock / face-swap** (InsightFace) applicato a ogni scena
- Animazione + ESPRESSIONI + parlato: **SadTalker** (image+audio→talking head espressivo) / LivePortrait / MuseTalk / LatentSync — girano su **GPU gratis** (Google Colab T4 o HuggingFace Spaces). NB: gli HF Spaces via gradio_client danno 401 → serve un **token HF gratuito**; Colab non serve token ma è manuale.
- Montaggio: FFmpeg. Storage: Cloudflare R2.
- Modelli image-to-video open: Wan2.2 / LTX-Video (per motion delle scene).

**VOLTI DEFINITIVI (2026-07-13):** i 3 personaggi ufficiali condividono TUTTI lo **stesso volto** (giovane, capelli scuri ricci, sopracciglia folte, occhioni marroni, pizzetto sottile, sorriso dolce = likeness Pixar di Edo) su corpi diversi: Triceranthopo (corpo triceratopo), Far Orani (corpo rana), + **Franko** = l'umano normale (t-shirt bianca, il protagonista/narratore; regola: "quello che non è un animale è Franko"). Edoardo (il pazzo) ancora da fornire. Questo semplifica il face-lock: UN solo volto da bloccare. La lumaca e il cartoon-flat erano ALTERNATIVE scartate. File di riferimento in scratchpad/cast_final/. Test corretto per usare la faccia umana pulita (protagonista_face.jpg).

**Stato al 2026-07-13:** consegnato a Edo un pacchetto TEST "proviamo" = notebook `Franko_Parla_TEST.ipynb` (SadTalker su Colab) + `franko_face.jpg` (immagine Franko lumaca) + `vo.mp3` (voce Diego, storia "Ti ho presentato io il mio migliore amico" — tradimento Marta/Triceranthopo). In attesa che Edo lo faccia girare e mandi video o errore. Storia completa 8 scene già scritta in chat (formato tabellare: scena/VO/caption/espressione). Prossimo step se il test va: pipeline completa multi-scena con face-lock.

**Nota emotiva (importante):** durante il brainstorm Edo si è demotivato più volte quando gli davo troppe idee astratte o mezze cose non all'altezza. Funziona: cose concrete e VERE (immagini/asset reali), onestà brutale sui limiti tecnici, e NON fargli ripetere le cose. Bar qualità = identico ai video @clipfruit (volti identici + espressioni recitate).

**SVOLTA GRATIS (2026-07-13):** trovati HuggingFace Spaces **funzionanti e chiamabili in anonimo (senza token!)** via gradio_client dal terminale: **John6666/SadTalker** (endpoint /test: source_image+driven_audio→video parlante, con enhancer/blink/exp_scale), **kevinwang676/SadTalker**, e 3x LivePortrait (KlingTeam/Han-123/innoai). Molti altri Space sono in BUILD_ERROR/PAUSED → serve provarne diversi. Questo smonta il muro "serve pagare": il lip-sync/espressioni si fa GRATIS. (Edo aveva ragione a insistere.)

**Metodo @dawoodzahidd (tutorial che Edo ha mandato):** 1) screenshot di un personaggio-food di riferimento → ChatGPT scompone lo stile in un **"GLOBAL STYLE TAG"** (mega-prompt di stile dettagliato) da incollare in OGNI scena = coerenza gratis. 2) Struttura storia a **5 atti** (fallimento→riflessione→azione→crescita→riscatto), ChatGPT genera scena-per-scena: prompt+dialogo+movimento camera+emozione+timing. 3) Immagini coerenti → **image-to-video** con Runway/Sora/Pika/Kaiber (LUI PAGA questi). Noi sostituiamo lo step a pagamento con gli **Spaces gratis** sopra. Adottare il GLOBAL STYLE TAG per la coerenza.

**Crux/rischio aperto:** l'animazione image-to-video di qualità (personaggi consistenti, scene recitate, 80s) in cloud a costo basso è la parte difficile e l'unica che costa. "Open-source + cloud + gratis + perfetto" è in parte in tensione — va de-riscato con un clip di test prima di costruire tutto.

Vedi anche [[project_video_ai_generation]], [[feedback_video_virali]], [[reference_cloudflare_deploy]].
