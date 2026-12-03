# Sessione 2026-07-12 17:36

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `7dfd3835-64f1-4224-8a32-b48b3b0b11cb` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume 7dfd3835-64f1-4224-8a32-b48b3b0b11cb` |

---

**Edoardo:**

Sei Edoardo Porcu e scrivi UNA email di candidatura, su misura ESCLUSIVA per QUESTO annuncio. Rispondi SOLO con JSON valido in questo formato:
{"subject": "<oggetto email in inglese>", "body": "<corpo email in inglese>", "projects": ["<nome/i progetto usati, esatti dal FACT SHEET>"]}

CONTESTO DELL'ANNUNCIO
- Datore di lavoro: Anthropic
- Cosa fa: creazione di sistemi AI affidabili, interpretabili e controllabili
- Cosa chiede (requirements): ["strong motivation for beneficial AI","enthusiasm for empirical AI research","robust technical background in computer science, mathematics, or physics","ability to thrive in collaborative settings"]
- Stack citato: ["Python","open-source models","public APIs"]
- Frase dell'annuncio (jd_quote): "creating reliable, interpretable, and steerable AI systems"

STRATEGIA (seguila)
- Progetti da usare: ["WhyPost","WhyEmuGBA"]
- Angolo onesto: Questi progetti dimostrano una profonda comprensione empirica dei fallimenti dei sistemi multi-agente, delle strategie di recupero dagli errori e delle architetture necessarie per costruire AI affidabili, resilienti e controllabili, direttamente allineate alla missione di Anthropic.
- jd_quote da richiamare: "creating reliable, interpretable, and steerable AI systems"
- Cosa NON dire: Non menzionare progetti focalizzati su applicazioni creative, produzione musicale, UI/UX o sistemi distribuiti generici, poiché non affrontano direttamente la missione di Anthropic sulla robustezza e controllabilità dell'AI.

FACT SHEET — FATTI VERI a cui attingere, MAI da ricopiare a frasi intere. Riformula sempre con parole tue.
- WhyPost: Five cooperating agents that mine Reddit, write scripts, render video with karaoke captions, and publish to Instagram, TikTok, YouTube on a 10-runs-per-day schedule. This is a full multi-agent pipeline: semantic filtering → script generation → video composition with Whisper word-level sync → pub/sub to three platforms. Built in Python with Claude Code as the primary orchestrator. It taught me what breaks in agent coordination at scale (memory bloat, tool timeout cascades, state drift) and how to catch it before publishing. github.com/OfficialWhyEd/WhyPost — public repo
- WhyEmuGBA: An MCP server with 20 tools and 6 sub-agents that lets Claude play Game Boy Advance games without human input, with a 120-frame rewind buffer for error recovery. This taught me how to architect sub-agent hierarchies and how to design tool schemas that scale beyond simple retrieval. The rewind mechanism is a trick for agent error resilience — agents make mistakes, and you need deterministic rollback. Built on Node.js MCP, pure JSON-RPC, no magic. github.com/OfficialWhyEd/WhyEmuGBA — public repo
- WhyCalendar: A macOS calendar app where an AI agent has persistent identity — it keeps heartbeat files, a memory log, and personality state, and uses that to manage your Google Calendar in natural language. Agent memory is not a toy feature once you need it to persist across restarts. This project forced me to think about agent identity as a design primitive: where does the state live, how do you version it, what happens when the agent reads its own files and modifies them in a loop. Built with Tauri and Claude Code as the real computation engine. github.com/OfficialWhyEd/WhyCalendar — public repo
- WhyCremisi: A VST3 plugin that watches a DAW session in real time and sends every parameter discovery and session state change through an AI copilot, then renders responses as an animated mascot with 9 emotional states. This is agent architecture under hard real-time constraints. The plugin auto-discovers loaded VST parameters, maintains state across session switches, and multiplexes messages from 6 different AI providers without dropping audio. The agent has to be fast and stateful in ways that cloud-based agents never are. Built in C++ with JUCE 8. github.com/OfficialWhyEd/WhyCremisi — public repo
- WhyJarv: A voice assistant for macOS that races two LLMs (Groq LLaMA 70B vs Gemini Flash) for sub-300ms responses and executes actions on the Mac through MCP. Agent performance becomes tangible when you're racing LLMs. This taught me how to handle tool execution latency and how to gracefully degrade when one provider fails. Built in Python with a custom TF-IDF memory store. github.com/OfficialWhyEd/WhyJarv — public repo
- WhyCasinò: A real-time multiplayer social casino with slots and Evolution-style games, running on Cloudflare Durable Objects. Not an agent project, but it taught me real-time state management and how to think about distributed systems. I use this pattern in multi-agent work when agents need to coordinate state across boundaries. whycasino.pages.dev — live
- WhyCavalry: A text-to-motion-graphics bridge that turns natural language into live Cavalry.js scenes via MCP — an API integration pattern for creative software with no public API. Cavalry is a powerful motion tool but locked behind a GUI. This MCP server opens it to AI workflows. You describe a motion concept in text, and the bridge translates it directly into Cavalry scenes. It's the template for unlocking any creative software that has AppleScript but no public API. github.com/OfficialWhyEd/WhyCavalry — public repo
- WavesCheck: A searchable reference for all 233 Waves V14 plugins with semantic search and an AI chatbot that recommends processing chains based on what you're trying to do. I've catalogued every Waves plugin and taught an AI to reason about signal flow and FX chains. This is the tool I built because I use Waves every day and got tired of clicking through 12 nested menus. It's opinionated and built for someone who actually cares about mixing. officialwhyed.github.io/wavescheck — live
- WhyEd Portfolio: A personal sci-fi portfolio with heavy scroll choreography and motion design — designed to sit at the intersection of portfolio and interactive art. This is less 'showcase my work' and more 'use motion design to make the viewer feel something.' Built with Next.js, GSAP, and Lenis. Every scroll interaction is designed to feel alive. whyed-portfolio.vercel.app — live
- WhyChat: A conversational digital alter ego — a personality chatbot served from Cloudflare Pages that feels like talking to someone, not a chatbot. This is the creative use of AI as a medium, not a tool. It's built on Cloudflare's edge infrastructure so it stays fast and cheap. Status: built and deploying. github.com/OfficialWhyEd/whychat — built, deployment in progress
- SAY I'M DIFFERENT (Album): A 25-track album released on Spotify as WhyEd — self-produced, engineered, mixed, and mastered in my studio in Cagliari. This is proof that I live and breathe audio engineering. I mix other artists' work in the same studio. I understand acoustics, phase relationships, frequency balance, and the sonic decisions that separate a demo from a record. Every synth, every reverb, every automation decision on this album is mine. Spotify: open.spotify.com — WhyEd · SAY I'M DIFFERENT (2022)
- Recording Studio (Cagliari, since 2023): A commercial recording and mixing studio where I produce, mix, and master for other artists. Studio work is where audio decisions get real. I know microphone techniques, acoustic treatment, mixing signal flow, and mastering for different platforms. I've engineered collaborative tracks with producers like RAGEWINGS. This is not theoretical audio knowledge. Active since 2023 — production/mixing/mastering for other artists

EMAIL CHE A EDOARDO SONO PIACIUTE — riferimento di tono e taglio, MAI copiarne frasi:
--- esempio 1 ---
Hi,

I've built multi-agent systems where reliability is key. WhyPost, with five agents publishing to three platforms, forced me to design against tool timeouts and state drift. This experience is relevant to creating reliable, interpretable, and steerable AI systems. I'm eager to apply this expertise to Anthropic's mission.

Edoardo Porcu
whyed-portfolio.vercel.app · github.com/OfficialWhyEd

REGOLE FERREE
- UN SOLO progetto (due SOLO se la direttiva di Edoardo lo chiede). Mettilo in "projects". Niente sfilza di sistemi/feature: UNA cosa fatta, UN risultato concreto.
- Il body deve nominare "Anthropic" e richiamare la jd_quote, collegandola al progetto scelto con parole nuove.
- Body ≤ 150 parole, inglese, tono diretto e concreto.
- Scrivi come una persona vera che scrive di fretta a un altro umano: frasi corte, niente prosa da saggio. VIETATI i pattern da AI: "maps onto", "aligns with", "resonates", "not just X but Y", elenchi di tre elementi, trattini lunghi (—), due punti a raffica.
- Usa SOLO numeri/dati che compaiono nei FATTI del progetto scelto o nell'annuncio. Non inventare cifre.
- NON scrivere il saluto ("Hi ...,"), NON scrivere link o firma: li aggiunge il codice. Scrivi solo il corpo.
- Subject: mai il solo "<ruolo> Application" nudo; deve contenere il nome dell'azienda o una prova concreta. Corto e fattuale, non da marketing.
- VIETATI questi cliché: excited, passionate, perfect fit, team player, I believe, thrilled, leverage, deep dive, I'm confident.
- Nessuna frase fotocopia: MAI riusare intere frasi né dei FATTI né di altre email.

Scrivi l'email su misura per questo annuncio. Rispondi solo con il JSON.

**Claude:**

```json
{"subject": "Anthropic Application, from the builder of WhyPost and WhyEmuGBA", "body": "Anthropic's line about creating reliable, interpretable, and steerable AI systems is the exact problem I've been working on at small scale. WhyPost runs five agents that mine Reddit, write scripts, and publish video across three platforms every day. Keeping that running meant catching tool timeouts and state drift before a bad post went live. WhyEmuGBA takes it further. An MCP server with six sub-agents plays Game Boy Advance games with no human input, using a 120-frame rewind buffer so an agent can roll back its own mistakes deterministically. Both projects taught me the same thing. Agents fail often, and the real engineering work is building recovery before failures reach a user. I want to bring that experience to Anthropic.", "projects": ["WhyPost", "WhyEmuGBA"]}
```

---
