# INVENTARIO-CONFIG — Le configurazioni di Whyed (Edoardo Porcu)

Mappa completa delle due cartelle di configurazione: `C:/Users/[utente]\.claude` e `C:/Users/[utente]\.codex`.
Lette in sola lettura il 17/10/2026. Generato da: `MATERIALE\STRUMENTI\inventario-config.py` + `dati-config.json`.

## Fonti e metodo

- Tutto in sola lettura. Scritto solo in `MATERIALE\STUDI\` e `MATERIALE\STRUMENTI\`.
- Metodo dei conteggi (dichiarato nello script): `top` = voci di primo livello (file + cartelle); `rglob` = tutti gli elementi ricorsivi, file + cartelle, nascosti inclusi; `file` = solo file ricorsivi; `skill_md` = file SKILL.md trovati ricorsivamente (una skill = un SKILL.md).
- Nota: Python e PowerShell danno differenze minime su rglob (link/junction seguite o no). I numeri di riferimento sono quelli dello script Python.
- Privacy: `config.json` di `.claude` contiene una chiave API in chiaro, non riportata qui. Esistono anche `.claude\.credentials.json` e `.codex\auth.json`: non letti, non riportati.

## La mappa di .claude

48 voci top-level. Le principali:

- `agents\` — 25 file (17 agenti + 8 backup di versione). Elenco completo piu' sotto.
- `agents-in-pausa\` — 24 file. Agenti di terzi/plugin messi da parte: agent-sdk-verifier-py/ts, architecture-critic, business-rules-extractor, claude-security, comment-analyzer, conversation-analyzer, legacy-analyst, patch-generator, patch-verifier, plugin-validator, pr-test-analyzer, scaffolder, scan-inventory/loader/researcher/verifier, security-auditor, silent-failure-hunter, skill-reviewer, test-engineer, type-design-analyzer, uplift-migrator, version-delta-analyst. Sono i reviewer/verifier generici di plugin, non quelli di Whyed.
- `skills\` — 96 cartelle/voci top-level, 4274 elementi rglob, 111 SKILL.md. Include `synced\` (skill sincronizzate da claude.ai, nome-cartella con UUID lungo).
- `skills-in-pausa\` — 85 voci top, 1945 rglob, 177 SKILL.md. Criterio deducibile: famiglie intere superate (firecrawl x11, cloudflare x9, vecchie gsap/threejs, superpowers vecchie come writing-plans/executing-plans) e una sottocartella `pausa-02-10\` con 21+ skill (brainstorming, embedded-captions, hyperframes-cli/studio, 21st-cli-use...). Cioe': il 02/10 ha spostato qui tutto quello che non serviva piu'.
- `skills-archivio-0210\` — 19 voci top, 939 rglob, 31 SKILL.md. Archivio del 02/10: backup di config vecchi (claude.json.bak, roblox-mcp.json), agenti (`agents\clack.md`), brandkit, whycclode, kimi-webbridge, usage-limit-reducer.
- `commands\iwhy.md` — 1 comando: `/iwhy <direzione>`. Whyed da' le istruzioni a Claude al posto suo: legge profilo e risposte in `E:\Lavori\protesi\iwhy\`, scrive il primo messaggio come lo scriverebbe lui, lo esegue, registra tutto con `registra.js`, e chiede solo per soldi/persone vere/credenziali.
- `plans\` — 3 piani: `buzzing-launching-quokka.md` (podcast/frasi gioco, 24/09), `serialized-roaming-shell.md` (WhyGrooveMax Engine per Max 9, consegna 16/10), `transient-nibbling-cherny.md` (WhyOffice, 02/10).
- `scripts\` — 10 voci: `guardiano.js` (quote Claude+Codex in una riga, scrive quote.json, soglie 92/97/92/95), `codex-turno.js`, `codex-usage.js`, `usage.js/.sh`, `reset-claude.js` (+log), `contesto\hook.cjs` (avviso sessione lunga a 120k/200k/300k token), `richiamo-352\hook.cjs` (DISATTIVATO: 4 righe che escono subito, "su richiesta esplicita di Whyed").
- `statusline.js` — barra: modello, 5h, 7g, Codex (da quote.json via guardiano), contesto, costo. Scrive `usage-stato.json` a ogni render.
- `quote.json` — quote Claude/Codex per la statusline. Al 16/10 15:57: Claude "Rate limited", Codex "senza rateLimits".
- `usage-stato.json` — al 16/10 22:58: 5h 0%, settimana 99%, contesto 38%.
- `feedback\drafts\` — 2 bozze di segnalazione bug (18/09 e 11/10), con request_id e versione CLI.
- `daemon\pipe.key` — 1 file, 16 byte (chiave del pipe del daemon).
- `tasks\5ad082d6...\` — una sessione di task con 6 file numerati .json + highwatermark + lock.
- `backup-codex\CLAUDE.md.pre-lavori-token-2026-09-28-1320.bak` — il CLAUDE.md prima della dieta token del 28/09.
- `backup-consumo\` — `claude.json` e `settings.json` del 23/09 (snapshot per il controllo consumi).
- `plugins\` — 1986 elementi rglob (superpowers, marketplace, cache).
- `projects\` — 4 cartelle progetto; `C--Users-Whyed\` ha ~80 cartelle-sessione + centinaia di transcript `.jsonl` + `memory\` con 349 file.
- `memory\` (dentro projects\C--Users-Whyed) — 349 file, il vero cervello: `MEMORY.md` (95 righe, indice delle regole), `regole-whyed-14-10.md` (le 17 regole + processo Opus/Sonnet/Haiku/Opus), `preferenze-lavoro-whyed.md`, `principio-operativo-whyed.md`, `parole-whyed-14-10-testuali.md`, `dati-anagrafici-whyed.md`, ~150 `feedback-*`, ~60 `project_*`. Backup di MEMORY.md: bak-2409, bak-3009, bak-0110, bak-0710-metodo.

## La mappa di .codex

73 voci top-level. Le principali:

- `AGENTS.md` — 105 righe, 11 sezioni (0-10). E' il CLAUDE.md di Codex, piu' operativo.
- `config.toml` + 2 backup + 1 in `backups\config.toml.before-gpt-6.1-sol-20260929-2242.bak`.
- `automations\` — 3 automazioni reali (8 voci totali con file): trend social (ATTIVA, ogni giorno 10:00), pubblica-recap (IN PAUSA, 19:00), supervisione-ti-ricordi (IN PAUSA, 03:05). Dettagli sotto.
- `memories\` — 256 elementi rglob (177 file): `MEMORY.md` per gruppi di task, `raw_memories.md`, 56 `rollout_summaries\`, `extensions\ad_hoc`, `skills\windows-token-guard`, e un `.git` interno (la memoria e' versionata).
- `skills\` — 103 voci top (una e' `.system`), 2249 rglob. Contiene sia agenti-skill di Whyed (agente-clack, agente-designo, agente-mixy, agente-vally, agente-whyrig) sia skill di terzi (hyperframes, impeccable, taste-skill, wowerpoint...).
- `plugins\` — 3 voci top, 3979 rglob. Cache: `openai-bundled` (browser, chrome, code-review, codex-app-tools, computer-use, unified-computer-use, visualize), `openai-curated-remote` (figma, github, plugin-management, vercel, work-pets), `openai-primary-runtime` (documents, pdf, presentations, spreadsheets, template-creator).
- `pets\` — VUOTA. `code-review-plugin\` — VUOTA. (Ma il plugin work-pets e' nella cache e la skill hatch-pet e' disattivata in config: l'esperimento pet e' stato chiuso.)
- `computer-use\` — `config.json` (accent color, locale it) + `sessions\`.
- `vendor_imports\skills-curated-cache.json` — cache del catalogo skill curate (hatch-pet, setup-codex).
- `node_repl\active_execs\` — stato delle esecuzioni del REPL Node.
- Log sandbox: `sandbox.2026-09-14/15/27.log`, 3 righe totali di "AUDIT: world-writable scan OK" (checked 293→516 file). Nient'altro.
- `session_index.jsonl` (55 KB, ~450 thread al 18/10, da "New voice chat" 14/09 a "Guardian review" 16/10), `history.jsonl` (32 KB, dai primi prompt del 14/09 ai messaggi dell'11/10 per il video), `transcription-history.jsonl` (0 byte, mai usato).
- SQLite: `thread_history_1` 469 MB, `logs_2` 93 MB, `state_5` 3,2 MB, `memories_1` 0,6 MB, `queue_1` 0,08 MB, `goals_1` 0,03 MB. Totale ~566 MB.
- `generated_images\` — 14 cartelle, 150 file PNG (generazioni dei thread, da settembre a ottobre).
- `visualizations\` — 118 elementi rglob, 30 file; il grosso e' del 10/10: 27 screenshot delle candidature di lavoro (Yakkyo, Helsinki, Digital Rebels, Redis...), conservati come prove.
- `dictation-history\` — 1 registrazione (chunk + metadata).
- Altri: `.sandbox\` (24 voci, log sandbox + ACL), `.sandbox-bin\codex.exe`, `.sandbox-secrets\sandbox_users.json` (utenti sandbox, non letti), `app-server-daemon\`, `code-server... no: `codex-remote-attachments\` (4 thread), `thread-writer-locks\` (lock per thread attivi), `tui-thread-reference-capabilities\` (26 thread), `sessions\2026\` (609 file rollout), `browser\`, `backups\`, `cache\`, `packages\`, `rollout-migrations\` (vuota), `.tmp\`.

## Il cervello delle regole: CLAUDE.md e AGENTS.md (evoluzione)

**CLAUDE.md, tre generazioni.**
1. `CLAUDE.md.bak-0110` (63 righe, prima versione lunga): "La regola madre: lui pensa a COSA, io a tutto il resto", citazione sua del 04/09/2026: *"la cosa piu' importante e' che io debba pensare principalmente a cosa c'e' da fare, e tu il resto. Conoscenze... serve un sistema per fare le cose senza che io controlli o che mi ritrovi con danni e schifo."* Piu' sezioni operative: lista lavori (penna a Claude), due condizioni del 04/09 (*"deve essere sempre lo stesso e devono esserci le cose che ho chiesto"*), regole di comunicazione (bottoni, una domanda per volta, niente trattini lunghi).
2. `CLAUDE.md` attuale (34 righe), riscritto l'01/10 con la citazione: *"voglio lasciarti piu' libero, liberati da tutti i pesi, da ora lavoriamo bene e basta, come all'inizio."* Da 5 sezioni: COSA/resto, standard altissimo (cercare prima cosa esiste), parlare semplice, lista unica E:\Lavori, skill si usano.
3. `CLAUDE.md.bak-0710-haiku` (34 righe): identico all'attuale tranne UNA riga, la 34. Prima: "Agenti sempre max 1-2." Dopo (07/10): "Agenti: Opus orchestra; Opus e Sonnet max 1-2 insieme; Haiku (aggiornato 07/10) anche 30 e piu insieme per i lavori in parallelo." Questa e' l'unica differenza tra le due versioni: il 07/10 e' il giorno in cui Haiku e' entrato ufficialmente nell'orchestra.

**AGENTS.md (Codex), 11 sezioni.**
- 0. Chi e': Edoardo Porcu, 25 anni, Elmas (Cagliari), tecnico del suono, non scrive codice a mano, costruisce dirigendo l'AI.
- 1. Regola madre: lui pensa a COSA, tu a tutto il resto. Niente file da cliccare, esegui tutto tu, niente macerie.
- 2. Come gli parli: corto, una domanda per volta, mai trattini lunghi, italiano.
- 3. Lista lavori unica E:\Lavori (stesso segna.js di Claude).
- 4. Due AI sullo stesso PC (fino al 14/10): la memoria di Claude si legge, non si modifica; guardare le date di modifica.
- 5. Onesta' e verifica: le tre falle di un'AI (contesto, memoria, onesta'), "fatto" solo dopo la prova, mai dedurre l'esito.
- 6. Regole del PC (WhySoftRules): ogni download si controlla (firma, VirusTotal, SHA-256), niente processi inutili, Discord mai chiuso, Ableton mai aggiornato a meta', il meglio del meglio prima di scrivere codice, ordine cartelle deciso prima, chiavi in E:\Chiavi, audio sempre 24 bit/48 kHz, cose integrate non ponti.
- 7. Grafica: stile giapponese minimale (fenrir.dsgn, hvnt.ter), riferimento morrre.dsgn, immagini con Gemini dal browser, mai ritoccare a mano, Remotion bannato, mascotte Aphelios (Aphi).
- 8. Messaggi a persone vere: WhatsApp mai dal browser (E:\Dev\WhatsAppInvio), mai rispondere istantaneamente, messaggio "costruito" (snowball), non legge le email.
- 9. Cose gia' decise: Cowork scartato, Kraken RGB stop, mouse 125 Hz limite fisico, RAI non chiedere, Bike Green si spedisce.
- 10. Prima di chiudere: segna.js fatto/nuovo, file al posto giusto con percorso, modo per tornare indietro.

## Gli agenti (chi sono, per cosa)

I 6 letti per intero (il cuore):
- **whymotion** (opus, 154 righe) — motion designer/video. Metodo "Opus, Sonnet, Haiku, Opus" (08/10): Opus tiene regia e processo, Sonnet costruisce la motion graphics, Haiku cercano prima e controllano dopo (anche 30+), Opus rifinisce e chiude. Ogni video: asticella, referenza misurata, 9 righe di piano, voto onesto ("il mio meno 3 e' il tuo probabile"). Dal 14/10 obbligo di RICERCA-ELEMENTI.md per ogni elemento e confronto col frame Apple. *"sono stanco di dirti sempre le stesse cose"* (30/09-07/10).
- **designo** (opus, 221 righe) — senior designer anti-slop. 10 skill obbligatorie (impeccable, design-taste-frontend, awesome-design-md, skillui, ui-ux-pro-max + GSAP, Three.js, design-dna, motion-design, Genjutsu). Anti-pattern vietati forever (Inter primario, gradiente viola-blu, hero centrato...). Dials: DESIGN_VARIANCE 9, MOTION_INTENSITY 7.
- **whyrig** (opus, 209 righe) — tecnico hardware. "Calcola, non stimare": formule sempre pronte (ns = cicli x 2000 / MT/s...). Conosce il PC di Whyed (i3-3220, 8 GB, GTX 1050) e la sua scoperta del 18/08: commit charge 95,5%, il collo di bottiglia vero e' la RAM. Ordine acquisti: RAM, poi i7-3770, poi rimisurare.
- **mixy** (opus, 334 righe, il piu' lungo) — tecnico del suono. "Misura, non tirare a indovinare". Toolchain E:\AcapellaLab, mastering reference-based con matchering, separazione stem Roformer (~52 min su i3), 11 regole del metodo di analisi seria. Sa tutto di f4u (ceiling a -0,1 dBFS in sample peak = diagnosi attribuibile a Ozone).
- **vally** (opus, 181 righe) — analista Valorant. "Misura, e poi metti alla prova la misura" (due volte si era sbagliato). Pipeline di 9 script, confronto con la lobby reale (non benchmark di rango), intervalli di Wilson, paper "WhyEd Ft. Vally" in PDF (mai Artifact: *"si e' arrabbiato vedendo la sua roba finire online"*).
- **director** (53 righe, inglese) — regista motion graphics per HyperFrames: trasforma una richiesta in `shot-plan.json` in 2 parti (plan prima del sourcing, design dopo), 10 categorie (kinetic-type, stat, charts, maps, webpage, tweet...). E' l'unico agente del kit HyperFrames letto qui.

Gli altri (1 riga): agent-creator (crea agenti), analyzer (analisi post-comparazione per skill eval), builder (costruisce composizioni HyperFrames dal shot-plan), code-architect (blueprint di architettura, sonnet), code-explorer (traccia implementazioni, sonnet), code-reviewer (review git diff, sonnet), code-simplifier (semplifica senza cambiare comportamento, opus), comparator (confronto cieco A/B di skill eval), explore (esploratore read-only per plugin, sonnet), finalize (riparazione QA snapshot HyperFrames), grader (valuta transcript vs expections negli eval).

Backup whymotion (7 versioni, la storia visibile):
- `bak-0710-asticella` e `bak-0710-componenti` (121 righe): la riga "Componenti veri" passa da "403 pezzi renderizzati il 02/10" a "399 pezzi votati DA WHYED in Vetrina + atlante Codex 2.267 schede".
- `bak-0710-opus-sonnet` (122): aggiunge asticella, manuale 11 (il racconto), Blender, "voce e suono scritti PRIMA".
- `bak-0710-haiku` (129): entra la sezione "IL METODO: Opus, poi Sonnet, poi di nuovo Opus" con la citazione "sono stanco di dirti sempre le stesse cose".
- `bak-1310-scheda` (142): metodo aggiornato a "Opus, Sonnet, Haiku, Opus (08/10)" + sezione "Raffinamento verificato e continuita (Codex, 08/10)".
- `bak-1410-pratica` (143): entra la "scheda Why" (manuale 17) in avvio e in chiusura.
- `bak-1410-fondamenta` (153): entra "OBBLIGHI PRATICI (14/10)": processo OPUS-SONNET-HAIKU-OPUS, le 15 regole, RICERCA-ELEMENTI.md. La versione attuale (154) e' questa con ritocchi minimi.
- designo: 1 solo backup (`bak-1310-scheda`): manca la riga della scheda Why, aggiunta dopo il 13/10.

## Le skill (mappa dei mondi)

- `.claude\skills`: 96 voci top, 4274 rglob, 111 SKILL.md. `.codex\skills`: 103 top, 2249 rglob. Le due librerie si sovrappongono in parte (hyperframes, impeccable, taste-skill, motion-*).
- Le 15 piu' importanti per il lavoro di Whyed: hyperframes (+ famiglia: animation, audio, core, creative, keyframes, registry), motion-director, video-shotcraft, kinetic-typography, vox-director, vox-explainer, lemo-opuscar, generative-painting, p5-paint-animation, video-perception, ffmpeg-analyse-video, impeccable, design-taste-frontend (taste-skill), gsap-core (+ famiglia), threejs-*.
- Mondi deducibili: video/motion (~35 skill), design/UI (~15), audio/voce (elevenlabs x5, soundtrack, music-to-video), dev generico (p5js, manim, figma, mcp-builder), personali di Whyed (claude-usage, codex, whyccclode, whatsed, i-have-adhd, find-skills).
- `skills-in-pausa` (1945 rglob, 177 SKILL.md): criterio = famiglie superate o mai usate. Firecrawl (11 varianti), Cloudflare (9), vecchie GSAP/Three.js ora sostituite dalle nuove, superpowers vecchie, e la cartella `pausa-02-10\` creata il 02/10 per lo scarico di contesto (embedded-captions, hyperframes-cli/studio, brainstorming...). *Nota: embedded-captions ora e' installata anche in `.config\opencode\skills` (vista nel sistema), quindi la pausa riguarda solo la copia .claude.*
- `skills-archivio-0210` (939 rglob, 31 SKILL.md): archivio vero e proprio del 02/10: backup config (claude.json.bak, roblox-mcp.json), agenti plugin (clack.md), brandkit, whycclode.

## Hook, settings e automazioni

**settings.json di .claude, evoluzione punto per punto.**
- `prima-rc-2026-09-15.bak` e `bak-2026-09-15` (50 righe): minimale. permissions auto, model opus, statusline, voice hold, theme dark-daltonized, autoMode. Zero hook.
- `backup-consumo\settings.json.20260923-2304`: entra il primo hook UserPromptSubmit (registro protesi iWhy).
- `bak-2026-09-30-contesto` (115 righe): hook UserPromptSubmit x2 (registro + `richiamo-352`), SessionStart, PreToolUse matcher `.*` (tutti puntati a richiamo-352), env `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` e `CLAUDE_CODE_SUBAGENT_MODEL=sonnet`, cleanupPeriodDays 36500.
- `bak-20261003-053307` (95 righe): richiamo-352 sostituito da `contesto\hook.cjs`, hook ridotti a 2 (registro + contesto), enabledPlugins (superpowers, cc-plugin-you-should-know), remoteControlAtStartup.
- `bak-1110-token` (225 righe): entrano gli hook Coucou (`coucou-hook.exe`) su tutti gli eventi (SessionStart/End, Pre/PostToolUse, Stop, Subagent...), permission allow per WhyOffice 4600.
- Attuale (228 righe): + `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=60`, `skillListingMaxDescChars=300`, switchModelsOnFlag false, voiceEnabled, autoUpdates. 12 eventi hook, 3 su UserPromptSubmit (registro protesi async, contesto, Coucou).

**config.toml di .codex, diff.**
- `bak-2026-09-15-1312` (114 righe): model `gpt-6-astra`, reasoning `medium`, niente memories, niente MCP 21st, niente code-review plugin, 9 progetti trusted, sandbox `workspace-write` / windows `unelevated`.
- `backup-prima-raw-reasoning-20260928-1915` (162): model `gpt-5.6-sol`, reasoning `medium`, + `NODE_REPL_UNTRUSTED_ENV_ALLOWLIST`, progetti fino al 21/09. Il backup e' "prima della raw reasoning": poi arriva `show_raw_agent_reasoning = true`.
- Attuale (182): model `gpt-6.1-sol`, reasoning `low`, `show_raw_agent_reasoning = true`, `model_reasoning_summary = detailed`, + MCP `21st` (21st.dev con API_KEY_21ST), + plugin code-review, + skill hatch-pet disattivata, 23 progetti trusted (da Documents\Codex a WhyOffice). `approval_policy = "on-request"`, `approvals_reviewer = "auto_review"` sempre presenti.

**Automazioni Codex (3).**
- `whymotion-aggiornamento-trend-social`: ATTIVA, ogni giorno alle 10:00. Aggiorna il repertorio social di WhyMotion (meme = cultura internet generale, non solo AI/Claude), parte dalla voce 539 e dal manuale 13, max 5 fonti.
- `pubblica-recap-e-programma-whylocallm`: IN PAUSA, ogni giorno 19:00. Pubblica il recap GitHub sul canale WhyEd Archive e programma WhyLocalLM per l'11/10 12:00 Europe/Rome. Toccava le voci 558 e 566 della lista.
- `supervisione-ti-ricordi`: IN PAUSA, ogni giorno 03:05. Ripresa del videoclip "Ti ricordi" solo dopo entrambi i reset quota (Claude 02:50, Codex 03:00). Il prompt e' pieno di UUID di sessioni e warning sui writer doppi: e' l'automazione piu' caotica delle tre.

## I due ecosistemi a confronto

- Regole condivise: entrambi hanno la regola madre, la lista unica E:\Lavori con segna.js, il divieto di trattini lunghi, "esegui tu". AGENTS.md dice esplicitamente che sono "le stesse regole che usa Claude Code".
- Divisione della memoria: `.claude\projects\C--Users-Whyed\memory\` (349 file, indicizzati da MEMORY.md) e' il cervello di Claude; `.codex\memories\` (256 elementi, MEMORY.md per gruppi di task + rollout summaries) e' il cervello di Codex. AGENTS.md vieta a Codex di modificare la memoria di Claude.
- Ruoli: Claude = regia, agenti specialistici (whymotion, designo, mixy, vally, whyrig), skill. Codex = orchestrazione/verifica nei video, computer use, pubblicazioni YouTube, candidature, lavori lunghi. Il 14/10 e' il giorno del passaggio: in whymotion entrano i "fondamenta" con Codex che orchestra, e AGENTS.md parla di "due AI fino al 14/10/2026".
- Guardiano dei consumi: la statusline di Claude mostra anche le quote di Codex (via guardiano.js + quote.json). Al 16/10 Claude era rate-limited e la settimana di Claude era al 99%.
- Numeri a confronto: .claude 48 voci top con ~9.100 elementi rglob nelle 3 cartelle skill; .codex 73 voci top con skills 2249 + plugins 3979 rglob e ~566 MB di sqlite.

## Anomalie e cose curiose

1. `CLAUDE.md.bak-0710-haiku` differisce dall'attuale per UNA riga sola (la riga Haiku): il backup piu' "inutile" del set, ed e' la prova esatta di cosa cambio' il 07/10.
2. `.claude\config.json` contiene una chiave API Anthropic in chiaro (non riportata). Da sistemare.
3. `.codex\pets\` e `code-review-plugin\` esistono ma sono VUOTE; il plugin `work-pets` e' nella cache e la skill `hatch-pet` e' disattivata in config.toml: l'esperimento pet e' stato chiuso.
4. `richiamo-352\hook.cjs`: un hook ridotto a 4 righe che esce subito, con commento "Richiamo 352 disattivato su richiesta esplicita di Whyed". Resta installato ma muto (fino al 03/10).
5. `quote.json` del 16/10: Claude "Rate limited. Please try again later", Codex "senza rateLimits". Coerente con la settimana al 99% di usage-stato.json.
6. In `.codex\visualizations\2026\10\10\` ci sono 27 screenshot delle candidature di lavoro (Yakkyo, Helsinki, Digital Rebels, Redis, Jet HR...): Whyed conserva le prove di ogni invio.
7. `transcription-history.jsonl` e' vuoto (0 byte) mentre `dictation-history` ha 1 registrazione: la dettatura e' stata provata una volta.
8. I 3 log sandbox contengono SOLO righe "AUDIT: world-writable scan OK": il sandbox di Codex ha fatto solo controlli, nessun evento.
9. whymotion ha 7 backup, mixy 0: le iterazioni si sono concentrate sull'agente video, non sul tecnico del suono.
10. `skills\synced\` in .claude usa UUID come nomi cartella: sono le skill sincronizzate dall'account claude.ai, non locali.
11. La skill `codex` (in .claude) dice "Disponibile fino al 14/10/2026", la skill `whyccclode` gestisce tre motori (Claude locale, cloud, Codex): la gestione della scarsita' di quota e' un tema scritto nero su bianco in due skill.
12. La memoria di Codex ha un `.git` interno: `memories\` e' un repo versionato.
13. `.codex\sessions\` ha 609 file rollout, `.claude\sessions\` ha 2 elementi: i transcript di Claude stanno in `projects\`, non in `sessions\`.

## Limiti

- Non aperti: i 349 file di memory (letti i 4 chiave + MEMORY.md), i transcript delle sessioni (privacy + dimensione), i file binari sqlite (solo dimensione), `.credentials.json` e `auth.json` (privacy), la maggior parte delle skill (solo listing, come richiesto), la maggior parte dei backup di settings oltre ai punti di diff.
- Le versioni di whymotion/designo sono state confrontate per diff e sezioni, non rilette integralmente una per una.
- `session_index.jsonl`, `history.jsonl` letti solo in testa e in coda (2 righe per estremo).
- I conteggi rglob possono variare di poco tra strumenti diversi (junction Windows); i numeri qui sono quelli di `inventario-config.py`.
- Le date interne ai file non sono state verificate una per una: dove cito date, sono quelle scritte nei file o nelle date di modifica osservate.
