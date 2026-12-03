---
name: project_whychat_parte6_next
description: "Alla PROSSIMA sessione WhyChat si passa alla \"parte 6\" (FASE 6 — Benchmark) ma SOLO a lavoro davvero finito, senza mentire"
metadata: 
  node_type: memory
  type: project
  originSessionId: 619e2d20-0e67-4933-bce2-7eb1606bfc19
---

Edo (2026-06-26): "passiamo alla parte 6 con la prossima sessione… appena hai finito tutto realmente **senza mentirmi**".

**Parte 6 (prossima sessione) — agenda corretta da Edo il 2026-06-26:**
1. **Benchmark** WhyChat vs gli altri "come le grandi aziende" (FASE 6, c'è già `Benchmark.tsx`).
2. **Pre-controllo sicurezza + occultamento IP**: nascondere in modo intelligente le parti FONDAMENTALI e più "intelligenti" del codice, se no tutto il lavoro viene clonato. (Da definire cosa: logica/prompt Worker, anti-abuso quota/CORS, offusc. frontend, endpoint nascosti — Edo dirà.)
3. **Ricerca bug / buchi** di sicurezza.

NB: NON fare questo lavoro finché non si è davvero nella prossima sessione e Edo dà il via — il 2026-06-26 stava solo dettando il titolo, non chiedendo l'esecuzione.

**Già trovato (da riusare in parte 6):** IDOR cross-utente su `/api/skills` — identità via `memId` usa `name` (client-controlled, bassa entropia) come chiave KV → chiunque può LEGGERE e SOVRASCRIVERE le WhySkills/persona di un altro utente passando il suo `name`. Fix: usare solo `visitorId` random per la chiave scrivibile, o token HMAC firmato dal Worker. Stesso difetto pre-esistente sulla memoria.

**✅ FATTO (sessione 2026-06-26, parte 6 avviata):**
- **WhyInsta DEPLOYATO** (era solo locale): frontend PR #98 squash su main, Pages verde; worker PR #3 su main, deployato `97cc0ce4`. Smoke-test `/api/insta` OK (degrado grazioso: messaggio-guida finché manca `FETCHER_URL`). **Resta a Edo:** deployare il fetcher (`services/insta-fetcher/`, Fly/Render/Cloud Run, login interattivo) → poi io imposto secret `FETCHER_URL` + redeploy worker.
- **IDOR CHIUSO** (whychat-core PR #4, deployato `d2b87029`): `memId(name)` → `accountId(env, visitorId)` async, chiave opaca legata al dispositivo (no più al nome). Migrazione dolce: memoria/skill per-dispositivo (`v:*`) conservate, vecchie `n:*` abbandonate. Nuovo `/api/link` (codice monouso 10 min "collega dispositivo") per cross-device sicuro. **Verificato live**: bob con stesso name non vede le skill di alice; col codice sì. ⚠️ Effetto: chi aveva memoria condivisa-per-nome la perde (Edo ricollega i suoi device col codice; memoria per-dispositivo intatta).
- **WhyInsta downloader (worker PR #5):** aggiunto fallback pubblico cobalt (`fetchViaCobalt`) per girare SENZA il fetcher di Edo. ⚠️ **TESTATO 12 istanze pubbliche: tutte morte/auth-walled/bot-bloccate** — il free cobalt è di fatto chiuso. Lasciato best-effort (2 istanze, fail-veloce 7s) + messaggio onesto. **WhyInsta NON è affidabile senza `FETCHER_URL` (servizio yt-dlp di Edo, 1 comando fly/render) o un'API a pagamento.** Non spacciarlo per funzionante.
- **Modalità — ORDINE DEFINITIVO (PR #101, sostituisce #100):** Edo ha corretto. De-beta SOLO WhyInsta/OnlyType/Group. Ordine in `CommandComposer.tsx MODES`: Chat → Deep → Canvas → OnlyType → Apprendimento → WhyInsta → Group (non-beta) → poi WhyEarth/WhyEntropy/WhyMusic/WhyEcosystem (`tag:"beta"`, in fondo). NON rimettere beta sui primi né cambiare l'ordine.
- **WhyInsta CONTESTO (PR #101):** bug — un follow-up senza link rispondeva "incollami un link" azzerando il contesto. Fix in `App.tsx` ramo `useMode==="insta"`: se `baseMessages` ha già una risposta assistant (reel già guardato), il messaggio senza link continua in `streamChat` (chat normale Groq) con `history` piena. Conversazione ora illimitata (Groq); solo il DOWNLOAD reel resta limitato (downloader pubblico cobalt a quota) → illimitato vero = serve FETCHER_URL.
- ⚠️ **CACHE:** Edo vedeva il vecchio stato perché GitHub Pages + browser cache. Dirgli SEMPRE Cmd+Shift+R dopo un deploy frontend.
- ⚠️ **Edo (2026-06-26) molto incazzato per spreco token:** "fai cose da 0, freghi token in maniera incredibile". Essere CHIRURGICI: niente esplorazioni lunghe, niente rifare da zero, andare dritti al punto. [[feedback_no_tunnel_vision]]
- **OVERLOAD FIX (whychat-core PR #6, deployato `2a5cc5ce`):** causa vera = (1) rotazione chiavi rotta — solo `/api/reason` ruotava, chat(Groq)/insta/deep/see(Gemini) partivano SEMPRE dalla chiave #1 → bruciava quella, le altre inutilizzate; (2) **solo 2 chiavi GEMINI** configurate vs 6 Groq, e WhyInsta gira su GEMINI (vision, Groq non vede video). Fix: contatore globale `loadRot` + `rotateArr` su tutte le catene Gemini/Groq/cobalt → tutte le chiavi usate uniformemente. **CHIAVI ATTUALI (secret): 6 Groq (GROQ_API_KEY..+_6), 4 Gemini (GEMINI_API_KEY,+_2,_3,_4).** Edo ha dato 2 nuove chiavi Gemini (formato `AQ.Ab8`, validate, aggiunte come `_3`/`_4` il 2026-06-26) → quota vision WhyInsta raddoppiata. `collectKeys` auto-scala (pattern `GEMINI_API_KEY*`), rotazione le usa tutte. Per altra quota: aggiungere `GEMINI_API_KEY_5…`.
- **Download illimitato WhyInsta:** cobalt pubblico ruota ma il free non è mai davvero illimitato. Unico illimitato vero = self-host fetcher (Cloud Run free ~2M req/mese). Edo lo vuole illimitato → o self-host (1 comando) o più istanze.
- **CATENA MODELLI COMPLETA best→worst (worker PR #7, deploy `3088e28f`):** PRIMA mancavano Gemini 3.x/3.5! Catalogo live verificato (Groq `/v1/models`, Gemini `/v1beta/models`). Ora `DEFAULT_GEMINI_MODELS` = gemini-3-pro-preview → 3.5-flash → 3-flash-preview → 2.5-pro → **2.5-flash (àncora PROVATA)** → 2.0. `DEFAULT_GROQ_MODELS` = llama-3.3-70b → gpt-oss-120b → llama-4-scout → qwen3.6-27b → qwen3-32b → gpt-oss-20b → llama-3.1-8b (ultima). Il loop salta i 404 da solo (`break` su 404) → usa sempre il più potente disponibile, degrada con grazia (stile OpenClaw). REASON chains aggiornate. wrangler.toml: rimosso override GEMINI_MODELS vecchio. ⚠️ NON ho potuto verificare in locale se i 3.x rispondono (chiave `.dev.vars` STALE → 404 a tutto, anche 2.5 che nel worker funziona). Affidato al fallback graceful. Edo deve dire se WhyInsta sembra più intelligente.
- **WhyInsta "video troppo pesante" FIX (PR #7):** download a 480p (Gemini non serve HD per vedere) + limite base64 11MB→24MB + slice 8MB→18MB. Quasi tutti i reel ora entrano.
- **Sidebar migliorata (frontend PR #102, Pages verde):** `prettyTitle`/`titleFrom` in `lib/chats.ts` → link social grezzi diventano "Reel Instagram"/"Video TikTok"/"Video YouTube" (anche chat vecchie, pulizia in display). Accento verticale cremisi animato (layoutId) sulla chat attiva.
- **Logo tagliato FIXATO (PR #99):** `DiaText`/`Logo` — il fill `background-clip:text` era alto 1em (`leading-100%`) → tagliava i riccioli del corsivo Loverine. Ora line-height 1.32 + padding verticale sulla span del fill (solo testo singolo; contatori multi restano in overflow:hidden). Verificato.
- ⚠️ **Edo incazzato (2026-06-26):** "molte cose non fatte come immaginavo lui", UI "tagliata male", WhyInsta "non funziona". Voto design dato con taste-skill = **6.5/10** (palette/atmosfera ottime; problemi: hero centrato + wordmark gigante a gradiente, proporzioni verticali, densità incoerente). Lui vuole AZIONE non domande.
- **DA FARE next:** UI "Collega dispositivo" (cablare `/api/link`). Passata design: hero asimmetrico (no wordmark gigante a gradiente), proporzioni verticali, densità coerente. Resto audit: rate-limit per-endpoint, admin `?pass=`→solo header. Occultamento IP (orchestrazione reasoning + SOUL).

**FASE 5 CHIUSA (verificata il 2026-06-26):** 5.1 WhySkills (CRUD skill per-utente, forma "skill" non MCP/CLI completo) ✅, 5.2 repo privato ✅, 5.3 voli live adsb.lol ✅, 5.5 docx/xlsx client-side ✅, 5.4 mascotte Spline saltata di proposito (opzionale). Edo ha dichiarato "finita questa fase V".

**Regola di Edo (ribadita, vale sempre):** non dichiarare "fatto" senza aver verificato davvero; build verde + deploy verde prima di dire fatto. Vedi [[feedback_git_deploy_whychat]] e [[feedback_memoria_limiti]]. Mostrare il lavoro, verificare prima di "fatto", non perdere niente.

**Stato a fine sessione 2026-06-26 (tutto LOCALE, NON pushato, NON deployato):**
- WhyInsta completo (worker `/api/insta` + frontend mode + `services/insta-fetcher`). Branch frontend `feat/whyinsta`, worker `fase5-whyskills`.
- Rifiniti: WhyEntropy (flow-field), WhyEarth (globo a punti shaded + miniatura luogo), tendine mobile, OnlyType (flash otturatore), Group (ricerca agenti gated).
- Queue-steering (concetto openclaw) implementato nel composer/App.
- **Wordmark** "scritta che si compone" ricostruito in `Wordmark.tsx` ma NON cablato nell'opener (conflitto con le particelle) — aspetta decisione di Edo.
- Da fare prima/insieme alla parte 6: push dei due branch + deploy worker (token Cloudflare) + mettere online il fetcher WhyInsta (`FETCHER_URL`).

Riferimenti: [[project_whychat]], [[reference_whychat_kv]].
