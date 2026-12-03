# OpenClaw Skill Overview

- Data: 18/03/2026 22:21
- ID: 69bb174f-3ee8-8332-a672-ef22b6253fd5
- Messaggi: 8
- Modello predefinito: auto

## **Edoardo** 22:21

PS C:\WINDOWS\system32> openclaw skills list

🦞 OpenClaw  2026.3.13 (61d171a) — If something's on fire, I can't extinguish it—but I can write a beautiful postmortem.

Skills (26/65 ready)
+-----------+-------------------------------------+-------------------------------------------+------------------------+
| Status    | Skill                               | Description                               | Source                 |
+-----------+-------------------------------------+-------------------------------------------+------------------------+
| ✗ missing | 🔐 1password                        | Set up and use 1Password CLI (op). Use    | openclaw-bundled       |
|           |                                     | when installing the CLI, enabling         |                        |
|           |                                     | desktop app integration, signing in       |                        |
|           |                                     | (single or multi-account), or reading/    |                        |
|           |                                     | injecting/running secrets via op.         |                        |
| ✗ missing | 📝 apple-notes                      | Manage Apple Notes via the `memo` CLI on  | openclaw-bundled       |
|           |                                     | macOS (create, view, edit, delete,        |                        |
|           |                                     | search, move, and export notes). Use      |                        |
|           |                                     | when a user asks OpenClaw to add a note,  |                        |
|           |                                     | list notes, search notes, or manage note  |                        |
|           |                                     | folders.                                  |                        |
| ✗ missing | ⏰ apple-reminders                  | Manage Apple Reminders via remindctl CLI  | openclaw-bundled       |
|           |                                     | (list, add, edit, complete, delete).      |                        |
|           |                                     | Supports lists, date filters, and JSON/   |                        |
|           |                                     | plain output.                             |                        |
| ✗ missing | 🐻 bear-notes                       | Create, search, and manage Bear notes     | openclaw-bundled       |
|           |                                     | via grizzly CLI.                          |                        |
| ✗ missing | 📰 blogwatcher                      | Monitor blogs and RSS/Atom feeds for      | openclaw-bundled       |
|           |                                     | updates using the blogwatcher CLI.        |                        |
| ✗ missing | 🫐  blucli                           | BluOS CLI (blu) for discovery, playback,  | openclaw-bundled       |
|           |                                     | grouping, and volume.                     |                        |
| ✗ missing | 🫧  bluebubbles                      | Use when you need to send or manage       | openclaw-bundled       |
|           |                                     | iMessages via BlueBubbles (recommended    |                        |
|           |                                     | iMessage integration). Calls go through   |                        |
|           |                                     | the generic message tool with             |                        |
|           |                                     | channel="bluebubbles".                    |                        |
| ✗ missing | 📸 camsnap                          | Capture frames or clips from RTSP/ONVIF   | openclaw-bundled       |
|           |                                     | cameras.                                  |                        |
| ✓ ready   | 📦 clawhub                          | Use the ClawHub CLI to search, install,   | openclaw-bundled       |
|           |                                     | update, and publish agent skills from     |                        |
|           |                                     | clawhub.com. Use when you need to fetch   |                        |
|           |                                     | new skills on the fly, sync installed     |                        |
|           |                                     | skills to latest or a specific version,   |                        |
|           |                                     | or publish new/updated skill folders      |                        |
|           |                                     | with the npm-installed clawhub CLI.       |                        |
| ✗ missing | 🧩  coding-agent                     | Delegate coding tasks to Codex, Claude    | openclaw-bundled       |
|           |                                     | Code, or Pi agents via background         |                        |
|           |                                     | process. Use when: (1) building/creating  |                        |
|           |                                     | new features or apps, (2) reviewing PRs   |                        |
|           |                                     | (spawn in temp dir), (3) refactoring      |                        |
|           |                                     | large codebases, (4) iterative coding     |                        |
|           |                                     | that needs file exploration. NOT for:     |                        |
|           |                                     | simple one-liner fixes (just edit),       |                        |
|           |                                     | reading code (use read tool), thread-     |                        |
|           |                                     | bound ACP harness requests in chat (for   |                        |
|           |                                     | example spawn/run Codex or Claude Code    |                        |
|           |                                     | in a Discord thread; use sessions_spawn   |                        |
|           |                                     | with runtime:"acp"), or any work in ~/    |                        |
|           |                                     | clawd workspace (never spawn agents       |                        |
|           |                                     | here). Claude Code: use --print --        |                        |
|           |                                     | permission-mode bypassPermissions (no     |                        |
|           |                                     | PTY). Codex/Pi/OpenCode: pty:true         |                        |
|           |                                     | required.                                 |                        |
| ✗ missing | 🎮 discord                          | Discord ops via the message tool          | openclaw-bundled       |
|           |                                     | (channel=discord).                        |                        |
| ✗ missing | 🛌 eightctl                         | Control Eight Sleep pods (status,         | openclaw-bundled       |
|           |                                     | temperature, alarms, schedules).          |                        |
| ✗ missing | ✨ gemini                           | Gemini CLI for one-shot Q&A, summaries,   | openclaw-bundled       |
|           |                                     | and generation.                           |                        |
| ✗ missing | 📦 gh-issues                        | Fetch GitHub issues, spawn sub-agents to  | openclaw-bundled       |
|           |                                     | implement fixes and open PRs, then        |                        |
|           |                                     | monitor and address PR review comments.   |                        |
|           |                                     | Usage: /gh-issues [owner/repo] [--label   |                        |
|           |                                     | bug] [--limit 5] [--milestone v1.0] [--   |                        |
|           |                                     | assignee @me] [--fork user/repo] [--      |                        |
|           |                                     | watch] [--interval 5] [--reviews-only] [- |                        |
|           |                                     | -cron] [--dry-run] [--model glm-5] [--    |                        |
|           |                                     | notify-channel -1002381931352]            |                        |
| ✗ missing | 🧲  gifgrep                          | Search GIF providers with CLI/TUI,        | openclaw-bundled       |
|           |                                     | download results, and extract stills/     |                        |
|           |                                     | sheets.                                   |                        |
| ✓ ready   | 📦 github                           | Interact with GitHub using the `gh` CLI.  | openclaw-workspace     |
|           |                                     | Use `gh issue`, `gh pr`, `gh run`, and    |                        |
|           |                                     | `gh api` for issues, PRs, CI runs, and    |                        |
|           |                                     | advanced queries.                         |                        |
| ✓ ready   | 📦 gog                              | Google Workspace CLI for Gmail,           | openclaw-workspace     |
|           |                                     | Calendar, Drive, Contacts, Sheets, and    |                        |
|           |                                     | Docs.                                     |                        |
| ✗ missing | 📍 goplaces                         | Query Google Places API (New) via the     | openclaw-bundled       |
|           |                                     | goplaces CLI for text search, place       |                        |
|           |                                     | details, resolve, and reviews. Use for    |                        |
|           |                                     | human-friendly place lookup or JSON       |                        |
|           |                                     | output for scripts.                       |                        |
| ✓ ready   | 📦 healthcheck                      | Host security hardening and risk-         | openclaw-bundled       |
|           |                                     | tolerance configuration for OpenClaw      |                        |
|           |                                     | deployments. Use when a user asks for     |                        |
|           |                                     | security audits, firewall/SSH/update      |                        |
|           |                                     | hardening, risk posture, exposure         |                        |
|           |                                     | review, OpenClaw cron scheduling for      |                        |
|           |                                     | periodic checks, or version status        |                        |
|           |                                     | checks on a machine running OpenClaw      |                        |
|           |                                     | (laptop, workstation, Pi, VPS).           |                        |
| ✗ missing | 📧 himalaya                         | CLI to manage emails via IMAP/SMTP. Use   | openclaw-bundled       |
|           |                                     | `himalaya` to list, read, write, reply,   |                        |
|           |                                     | forward, search, and organize emails      |                        |
|           |                                     | from the terminal. Supports multiple      |                        |
|           |                                     | accounts and message composition with     |                        |
|           |                                     | MML (MIME Meta Language).                 |                        |
| ✗ missing | 📨 imsg                             | iMessage/SMS CLI for listing chats,       | openclaw-bundled       |
|           |                                     | history, and sending messages via         |                        |
|           |                                     | Messages.app.                             |                        |
| ✗ missing | 📦 mcporter                         | Use the mcporter CLI to list, configure,  | openclaw-bundled       |
|           |                                     | auth, and call MCP servers/tools          |                        |
|           |                                     | directly (HTTP or stdio), including ad-   |                        |
|           |                                     | hoc servers, config edits, and CLI/type   |                        |
|           |                                     | generation.                               |                        |
| ✗ missing | 📊 model-usage                      | Use CodexBar CLI local cost usage to      | openclaw-bundled       |
|           |                                     | summarize per-model usage for Codex or    |                        |
|           |                                     | Claude, including the current (most       |                        |
|           |                                     | recent) model or a full model breakdown.  |                        |
|           |                                     | Trigger when asked for model-level usage/ |                        |
|           |                                     | cost data from codexbar, or when you      |                        |
|           |                                     | need a scriptable per-model summary from  |                        |
|           |                                     | codexbar cost JSON.                       |                        |
| ✓ ready   | 📦 nano-banana-pro                  | Generate/edit images with Nano Banana     | openclaw-workspace     |
|           |                                     | Pro (Gemini 3 Pro Image). Use for image   |                        |
|           |                                     | create/modify requests incl. edits.       |                        |
|           |                                     | Supports text-to-image + image-to-image;  |                        |
|           |                                     | 1K/2K/4K; use --input-image.              |                        |
| ✓ ready   | 📦 nano-pdf                         | Edit PDFs with natural-language           | openclaw-workspace     |
|           |                                     | instructions using the nano-pdf CLI.      |                        |
| ✓ ready   | 📦 node-connect                     | Diagnose OpenClaw node connection and     | openclaw-bundled       |
|           |                                     | pairing failures for Android, iOS, and    |                        |
|           |                                     | macOS companion apps. Use when QR/setup   |                        |
|           |                                     | code/manual connect fails, local Wi-Fi    |                        |
|           |                                     | works but VPS/tailnet does not, or        |                        |
|           |                                     | errors mention pairing required,          |                        |
|           |                                     | unauthorized, bootstrap token invalid or  |                        |
|           |                                     | expired, gateway.bind, gateway.remote.    |                        |
|           |                                     | url, Tailscale, or plugins.entries.       |                        |
|           |                                     | device-pair.config.publicUrl.             |                        |
| ✓ ready   | 📦 notion                           | Notion API for creating and managing      | openclaw-workspace     |
|           |                                     | pages, databases, and blocks.             |                        |
| ✓ ready   | 📦 obsidian                         | Work with Obsidian vaults (plain          | openclaw-workspace     |
|           |                                     | Markdown notes) and automate via          |                        |
|           |                                     | obsidian-cli.                             |                        |
| ✗ missing | 🎨 openai-image-gen                 | Batch-generate images via OpenAI Images   | openclaw-bundled       |
|           |                                     | API. Random prompt sampler + `index.      |                        |
|           |                                     | html` gallery.                            |                        |
| ✓ ready   | 📦 openai-whisper                   | Local speech-to-text with the Whisper     | openclaw-workspace     |
|           |                                     | CLI (no API key).                         |                        |
| ✗ missing | 🌐 openai-whisper-api               | Transcribe audio via OpenAI Audio         | openclaw-bundled       |
|           |                                     | Transcriptions API (Whisper).             |                        |
| ✗ missing | 💡 openhue                          | Control Philips Hue lights and scenes     | openclaw-bundled       |
|           |                                     | via the OpenHue CLI.                      |                        |
| ✗ missing | 🧿  oracle                           | Best practices for using the oracle CLI   | openclaw-bundled       |
|           |                                     | (prompt + file bundling, engines,         |                        |
|           |                                     | sessions, and file attachment patterns).  |                        |
| ✗ missing | 🛵 ordercli                         | Foodora-only CLI for checking past        | openclaw-bundled       |
|           |                                     | orders and active order status            |                        |
|           |                                     | (Deliveroo WIP).                          |                        |
| ✗ missing | 👀 peekaboo                         | Capture and automate macOS UI with the    | openclaw-bundled       |
|           |                                     | Peekaboo CLI.                             |                        |
| ✗ missing | 🔊 sag                              | ElevenLabs text-to-speech with mac-style  | openclaw-bundled       |
|           |                                     | say UX.                                   |                        |
| ✗ missing | 📜 session-logs                     | Search and analyze your own session logs  | openclaw-bundled       |
|           |                                     | (older/parent conversations) using jq.    |                        |
| ✗ missing | 🔉 sherpa-onnx-tts                  | Local text-to-speech via sherpa-onnx      | openclaw-bundled       |
|           |                                     | (offline, no cloud)                       |                        |
| ✓ ready   | 📦 skill-creator                    | Create, edit, improve, or audit           | openclaw-bundled       |
|           |                                     | AgentSkills. Use when creating a new      |                        |
|           |                                     | skill from scratch or when asked to       |                        |
|           |                                     | improve, review, audit, tidy up, or       |                        |
|           |                                     | clean up an existing skill or SKILL.md    |                        |
|           |                                     | file. Also use when editing or            |                        |
|           |                                     | restructuring a skill directory (moving   |                        |
|           |                                     | files to references/ or scripts/,         |                        |
|           |                                     | removing stale content, validating        |                        |
|           |                                     | against the AgentSkills spec). Triggers   |                        |
|           |                                     | on phrases like "create a skill",         |                        |
|           |                                     | "author a skill", "tidy up a skill",      |                        |
|           |                                     | "improve this skill", "review the         |                        |
|           |                                     | skill", "clean up the skill", "audit the  |                        |
|           |                                     | skill".                                   |                        |
| ✗ missing | 💬 slack                            | Use when you need to control Slack from   | openclaw-bundled       |
|           |                                     | OpenClaw via the slack tool, including    |                        |
|           |                                     | reacting to messages or pinning/          |                        |
|           |                                     | unpinning items in Slack channels or DMs. |                        |
| ✗ missing | 🌊 songsee                          | Generate spectrograms and feature-panel   | openclaw-bundled       |
|           |                                     | visualizations from audio with the        |                        |
|           |                                     | songsee CLI.                              |                        |
| ✓ ready   | 📦 sonoscli                         | Control Sonos speakers (discover/status/  | openclaw-workspace     |
|           |                                     | play/volume/group).                       |                        |
| ✗ missing | 🎵 spotify-player                   | Terminal Spotify playback/search via      | openclaw-bundled       |
|           |                                     | spogo (preferred) or spotify_player.      |                        |
| ✓ ready   | 📦 summarize                        | Summarize URLs or files with the          | openclaw-workspace     |
|           |                                     | summarize CLI (web, PDFs, images, audio,  |                        |
|           |                                     | YouTube).                                 |                        |
| ✗ missing | ✅ things-mac                       | Manage Things 3 via the `things` CLI on   | openclaw-bundled       |
|           |                                     | macOS (add/update projects+todos via URL  |                        |
|           |                                     | scheme; read/search/list from the local   |                        |
|           |                                     | Things database). Use when a user asks    |                        |
|           |                                     | OpenClaw to add a task to Things, list    |                        |
|           |                                     | inbox/today/upcoming, search tasks, or    |                        |
|           |                                     | inspect projects/areas/tags.              |                        |
| ✗ missing | 🧵  tmux                             | Remote-control tmux sessions for          | openclaw-bundled       |
|           |                                     | interactive CLIs by sending keystrokes    |                        |
|           |                                     | and scraping pane output.                 |                        |
| ✗ missing | 📋 trello                           | Manage Trello boards, lists, and cards    | openclaw-bundled       |
|           |                                     | via the Trello REST API.                  |                        |
| ✗ missing | 🎬 video-frames                     | Extract frames or short clips from        | openclaw-bundled       |
|           |                                     | videos using ffmpeg.                      |                        |
| ✗ missing | 📞 voice-call                       | Start voice calls via the OpenClaw voice- | openclaw-bundled       |
|           |                                     | call plugin.                              |                        |
| ✗ missing | 📱 wacli                            | Send WhatsApp messages to other people    | openclaw-bundled       |
|           |                                     | or search/sync WhatsApp history via the   |                        |
|           |                                     | wacli CLI (not for normal user chats).    |                        |
| ✓ ready   | 📦 weather                          | Get current weather and forecasts (no     | openclaw-workspace     |
|           |                                     | API key required).                        |                        |
| ✗ missing | 🐦 xurl                             | A CLI tool for making authenticated       | openclaw-bundled       |
|           |                                     | requests to the X (Twitter) API. Use      |                        |
|           |                                     | this skill when you need to post tweets,  |                        |
|           |                                     | reply, quote, search, read posts, manage  |                        |
|           |                                     | followers, send DMs, upload media, or     |                        |
|           |                                     | interact with any X API v2 endpoint.      |                        |
| ✓ ready   | 📦 find-skills                      | Helps users discover and install agent    | agents-skills-personal |
|           |                                     | skills when they ask questions like "how  |                        |
|           |                                     | do I do X", "find a skill for X", "is     |                        |
|           |                                     | there a skill that can...", or express    |                        |
|           |                                     | interest in extending capabilities. This  |                        |
|           |                                     | skill should be used when the user is     |                        |
|           |                                     | looking for functionality that might      |                        |
|           |                                     | exist as an installable skill.            |                        |
| ✓ ready   | 📦 api-gateway                      | Connect to 100+ APIs (Google Workspace,   | openclaw-workspace     |
|           |                                     | Microsoft 365, GitHub, Notion, Slack,     |                        |
|           |                                     | Airtable, HubSpot, etc.) with managed     |                        |
|           |                                     | OAuth.                                    |                        |
|           |                                     | Use this skill when users want to         |                        |
|           |                                     | interact with external services.          |                        |
|           |                                     | Security: The MATON_API_KEY               |                        |
|           |                                     | authenticates with Maton.ai but grants    |                        |
|           |                                     | NO access to third-party services by      |                        |
|           |                                     | itself. Each service requires explicit    |                        |
|           |                                     | OAuth authorization by the user through   |                        |
|           |                                     | Maton's connect flow. Access is strictly  |                        |
|           |                                     | scoped to connections the user has        |                        |
|           |                                     | authorized. Provided by Maton (https://   |                        |
|           |                                     | maton.ai).                                |                        |
| ✓ ready   | 📦 auto-updater                     | Automatically update Clawdbot and all     | openclaw-workspace     |
|           |                                     | installed skills once daily. Runs via     |                        |
|           |                                     | cron, checks for updates, applies them,   |                        |
|           |                                     | and messages the user with a summary of   |                        |
|           |                                     | what changed.                             |                        |
| ✓ ready   | 📦 automation-workflows             | Design and implement automation           | openclaw-workspace     |
|           |                                     | workflows to save time and scale          |                        |
|           |                                     | operations as a solopreneur. Use when     |                        |
|           |                                     | identifying repetitive tasks to           |                        |
|           |                                     | automate, building workflows across       |                        |
|           |                                     | tools, setting up triggers and actions,   |                        |
|           |                                     | or optimizing existing automations.       |                        |
|           |                                     | Covers automation opportunity             |                        |
|           |                                     | identification, workflow design, tool     |                        |
|           |                                     | selection (Zapier, Make, n8n), testing,   |                        |
|           |                                     | and maintenance. Trigger on "automate",   |                        |
|           |                                     | "automation", "workflow automation",      |                        |
|           |                                     | "save time", "reduce manual work",        |                        |
|           |                                     | "automate my business", "no-code          |                        |
|           |                                     | automation".                              |                        |
| ✗ missing | 🔍️ baidu-search                     | Search the web using Baidu AI Search      | openclaw-workspace     |
|           |                                     | Engine (BDSE). Use for live information,  |                        |
|           |                                     | documentation, or research topics.        |                        |
| ✓ ready   | 📦 humanizer                        | Remove signs of AI-generated writing      | openclaw-workspace     |
|           |                                     | from text. Use when editing or reviewing  |                        |
|           |                                     | text to make it sound more natural and    |                        |
|           |                                     | human-written. Based on Wikipedia's       |                        |
|           |                                     | comprehensive "Signs of AI writing"       |                        |
|           |                                     | guide. Detects and fixes patterns         |                        |
|           |                                     | including:                                |                        |
|           |                                     | inflated symbolism, promotional           |                        |
|           |                                     | language, superficial -ing analyses,      |                        |
|           |                                     | vague                                     |                        |
|           |                                     | attributions, em dash overuse, rule of    |                        |
|           |                                     | three, AI vocabulary words, negative      |                        |
|           |                                     | parallelisms, and excessive conjunctive   |                        |
|           |                                     | phrases.                                  |                        |
| ✓ ready   | 📦 multi-search-engine              | Multi search engine integration with 17   | openclaw-workspace     |
|           |                                     | engines (8 CN + 9 Global). Supports       |                        |
|           |                                     | advanced search operators, time filters,  |                        |
|           |                                     | site search, privacy engines, and         |                        |
|           |                                     | WolframAlpha knowledge queries. No API    |                        |
|           |                                     | keys required.                            |                        |
| ✓ ready   | 📦 ontology                         | Typed knowledge graph for structured      | openclaw-workspace     |
|           |                                     | agent memory and composable skills. Use   |                        |
|           |                                     | when creating/querying entities (Person,  |                        |
|           |                                     | Project, Task, Event, Document), linking  |                        |
|           |                                     | related objects, enforcing constraints,   |                        |
|           |                                     | planning multi-step actions as graph      |                        |
|           |                                     | transformations, or when skills need to   |                        |
|           |                                     | share state. Trigger on "remember",       |                        |
|           |                                     | "what do I know about", "link X to Y",    |                        |
|           |                                     | "show dependencies", entity CRUD, or      |                        |
|           |                                     | cross-skill data access.                  |                        |
| ✓ ready   | 📦 tavily-search                    | Web search via Tavily API (alternative    | openclaw-workspace     |
|           |                                     | to Brave). Use when the user asks to      |                        |
|           |                                     | search the web / look up sources / find   |                        |
|           |                                     | links and Brave web_search is             |                        |
|           |                                     | unavailable or undesired. Returns a       |                        |
|           |                                     | small set of relevant results (title,     |                        |
|           |                                     | url, snippet) and can optionally include  |                        |
|           |                                     | short answer summaries.                   |                        |
| ✓ ready   | 📦 proactive-agent                  | Transform AI agents from task-followers   | openclaw-workspace     |
|           |                                     | into proactive partners that anticipate   |                        |
|           |                                     | needs and continuously improve. Now with  |                        |
|           |                                     | WAL Protocol, Working Buffer, Autonomous  |                        |
|           |                                     | Crons, and battle-tested patterns. Part   |                        |
|           |                                     | of the Hal Stack 🦞                        |                        |
| ✓ ready   | 📦 Self-Improving + Proactive Agent | Self-reflection + Self-criticism + Self-  | openclaw-workspace     |
|           |                                     | learning + Self-organizing memory. Agent  |                        |
|           |                                     | evaluates its own work, catches           |                        |
|           |                                     | mistakes, and improves permanently. Use   |                        |
|           |                                     | when (1) a command, tool, API, or         |                        |
|           |                                     | operation fails; (2) the user corrects    |                        |
|           |                                     | you or rejects your work; (3) you         |                        |
|           |                                     | realize your knowledge is outdated or     |                        |
|           |                                     | incorrect; (4) you discover a better      |                        |
|           |                                     | approach; (5) the user explicitly         |                        |
|           |                                     | installs or references the skill for the  |                        |
|           |                                     | current task.                             |                        |
| ✓ ready   | 📦 self-improvement                 | Captures learnings, errors, and           | openclaw-workspace     |
|           |                                     | corrections to enable continuous          |                        |
|           |                                     | improvement. Use when: (1) A command or   |                        |
|           |                                     | operation fails unexpectedly, (2) User    |                        |
|           |                                     | corrects Claude ('No, that's wrong...',   |                        |
|           |                                     | 'Actually...'), (3) User requests a       |                        |
|           |                                     | capability that doesn't exist, (4) An     |                        |
|           |                                     | external API or tool fails, (5) Claude    |                        |
|           |                                     | realizes its knowledge is outdated or     |                        |
|           |                                     | incorrect, (6) A better approach is       |                        |
|           |                                     | discovered for a recurring task. Also     |                        |
|           |                                     | review learnings before major tasks.      |                        |
| ✓ ready   | 📦 skill-vetter                     | Security-first skill vetting for AI       | openclaw-workspace

## **GPT** 22:21 (gpt-5-3)

😐: Ok Edo, qui stai guardando una cosa potente ma anche un po’ “grezza” — ti spiego in modo **chiaro e utile davvero**, senza farti impazzire.

---

## 🧠 COSA STAI VEDENDO (tradotto umano)
Quello è l’elenco delle **skill di OpenClaw**.

- **✓ ready → funzionano già**
- **✗ missing → non installate / non configurate**
- **26/65 → hai meno della metà attive**

👉 In pratica: il tuo sistema è **parzialmente operativo**, non completo.

---

## 🔥 COSA SIGNIFICA DAVVERO PER TE
Non è un errore.  
Non è rotto.  
Non devi panicare.

👉 È semplicemente un **framework modulare**:
- Funziona già per alcune cose
- Ma il “vero potenziale” lo sblocchi installando skill

---

## ⚡ LE PIÙ IMPORTANTI CHE TI MANCANO (per te davvero utili)

Ti faccio una selezione **non a caso**, ma pensata per il tuo profilo (musica + lavoro + automation):

### 🎧 Per musica / creativo
- 🎵 spotify-player → controlli Spotify da terminale
- 🌊 songsee → analisi audio (molto interessante per produzione)

### 🤖 Per automazione (QUESTE SONO GOLD)
- 🧩 coding-agent → fa coding avanzato con AI
- 📊 model-usage → controlli costi modelli AI
- 📦 mcporter → connette altri tool/AI (super potente)

### 💻 Per vita reale / lavoro
- 📧 himalaya → gestisci email da terminale
- 📋 trello → task management
- 💬 slack / discord → automazioni social/lavoro

---

## 💣 LA VERITÀ CHE DEVI SAPERE
Adesso OpenClaw è tipo:

👉 “un cervello con metà dei neuroni spenti”

Funziona… ma **non è ancora pericoloso (in senso buono)**

---

## 🚀 COSA FARE SUBITO (step pratici)
Se vuoi usarlo davvero:

1. Installa skill base:
```bash
clawhub search
clawhub install <nome-skill>
```

2. Parti da queste 3:
- coding-agent
- spotify-player
- himalaya

3. Poi test:
```bash
openclaw skills list
```

---

## ⚠️ ATTENZIONE (IMPORTANTE)
⚠️ Livello: 🔴 (4/5)

- Non installare tutto a caso
- Alcune skill richiedono login/API key
- Alcune possono rompere config se fatte male

---

## 🧠 LETTURA TRA LE RIGHE (ti parlo sincero)
Tu non sei uno che deve “vedere liste”.

Tu sei uno che:
- vuole creare roba
- automatizzare
- guadagnare con la musica

👉 OpenClaw può diventare una **arma assurda per te**
ma SOLO se lo configuri bene.

---

## 💬 TI FACCIO 3 DOMANDE (importanti davvero)

1. 👉 Vuoi che ti costruisca io una **config perfetta OpenClaw per musica + soldi**?  
2. 👉 Vuoi usarlo più per **automazione (AI che lavora per te)** o per cose base?  
3. 👉 Quanto sei disposto a smanettare da 1 a 10?

Se mi rispondi bene, ti faccio una build che ti cambia il gioco 😈

## **Edoardo** 22:23

dimmi tutte quelle da scaricare subito

## **GPT** 22:23 (gpt-5-3)

😤: Ok, adesso facciamo le cose **serie e pulite**.  
Niente lista infinita inutile → ti do **solo quelle che ti servono davvero SUBITO** per diventare operativo.

---

# 🚀 🔥 PACCHETTO BASE OBBLIGATORIO (installa queste ORA)

Queste sono le fondamenta. Senza queste, stai usando OpenClaw al 40%.

### 🤖 CORE AI / AUTOMAZIONE
- 🧩 **coding-agent** → crea codice, tool, automazioni
- 📦 **mcporter** → collega API e strumenti esterni
- 📊 **model-usage** → controlli costi AI (fondamentale se inizi a usarlo davvero)

---

### 💼 PRODUTTIVITÀ REALE (vita + lavoro)
- 📧 **himalaya** → email da terminale (importantissimo per lavoro serio)
- 📋 **trello** → gestione task/progetti
- 💬 **discord** → integrazione comunicazione (utile anche per community/musica)

---

### 🎧 MUSICA / CREATOR (QUESTE SONO PER TE)
- 🎵 **spotify-player** → controllo musica veloce
- 🌊 **songsee** → analisi audio (molto underrated per producer)
- 🎬 **video-frames** → estrai clip / contenuti social

---

### 🧠 AUTOMAZIONE AVANZATA (TI CAMBIA IL GIOCO)
- ✨ **gemini** → AI alternativa per confronto/idee
- 🧿 **oracle** → best practices AI (se lo impari → livello pro)
- 📜 **session-logs** → analizza conversazioni (utile per migliorarti)

---

### ⚡ EXTRA UTILI (ma non obbligatori subito)
- 📱 **wacli** → WhatsApp automation
- 📋 **trello** → task management (se non usi altro)
- 📦 **gh-issues** → se inizi progetti seri coding

---

# 🧪 COMANDO PRATICO (copia e vai)
Installa così, uno per uno:

```bash id="install-pack"
clawhub install coding-agent
clawhub install mcporter
clawhub install model-usage
clawhub install himalaya
clawhub install trello
clawhub install discord
clawhub install spotify-player
clawhub install songsee
clawhub install video-frames
clawhub install gemini
clawhub install oracle
clawhub install session-logs
```

---

# ⚠️ ATTENZIONE (non fare cazzate)
⚠️ Livello: 🔴 (5/5)

- Alcune ti chiederanno login → NON saltare passaggi
- Se qualcosa non funziona → NON reinstallare tutto a caso
- Non installare 50 skill insieme → parti da queste

---

# 🧠 VERITÀ IMPORTANTE
Se installi queste:

👉 passi da “giocattolo” a **sistema serio**

Se NON le installi:
👉 resterai bloccato a smanettare senza risultati (come già ti sta succedendo col PC)

---

# 🎯 TI PORTO OLTRE (se vuoi)
Se vuoi facciamo step dopo:

👉 ti creo io:
- automazioni per musica  
- pipeline contenuti  
- AI che lavora mentre non fai niente  

---

# 💬 DIMMI QUESTO ORA:

1. 👉 Vuoi usarlo per fare soldi o solo smanettare?  
2. 👉 Ti interessa più musica o automazione pura?  
3. 👉 Vuoi che ti costruisca io una **routine automatica giornaliera con OpenClaw**?

## **Edoardo** 22:41

Skills (26/65 ready)

+-----------+-------------------------------------+-------------------------------------------+------------------------+| Status    | Skill                               | Description                               | Source                 |+-----------+-------------------------------------+-------------------------------------------+------------------------+| ✗ missing | 🔐 1password                        | Set up and use 1Password CLI (op). Use    | openclaw-bundled       ||           |                                     | when installing the CLI, enabling         |                        ||           |                                     | desktop app integration, signing in       |                        ||           |                                     | (single or multi-account), or reading/    |                        ||           |                                     | injecting/running secrets via op.         |                        || ✗ missing | 📝 apple-notes                      | Manage Apple Notes via the `memo` CLI on  | openclaw-bundled       ||           |                                     | macOS (create, view, edit, delete,        |                        ||           |                                     | search, move, and export notes). Use      |                        ||           |                                     | when a user asks OpenClaw to add a note,  |                        ||           |                                     | list notes, search notes, or manage note  |                        ||           |                                     | folders.                                  |                        || ✗ missing | ⏰ apple-reminders                  | Manage Apple Reminders via remindctl CLI  | openclaw-bundled       |

|           |                                     | (list, add, edit, complete, delete).      |                        ||           |                                     | Supports lists, date filters, and JSON/   |                        ||           |                                     | plain output.                             |                        || ✗ missing | 🐻 bear-notes                       | Create, search, and manage Bear notes     | openclaw-bundled       ||           |                                     | via grizzly CLI.                          |                        || ✗ missing | 📰 blogwatcher                      | Monitor blogs and RSS/Atom feeds for      | openclaw-bundled       ||           |                                     | updates using the blogwatcher CLI.        |                        || ✗ missing | 🫐  blucli                           | BluOS CLI (blu) for discovery, playback,  | openclaw-bundled       ||           |                                     | grouping, and volume.                     |                        || ✗ missing | 🫧  bluebubbles                      | Use when you need to send or manage       | openclaw-bundled       ||           |                                     | iMessages via BlueBubbles (recommended    |                        ||           |                                     | iMessage integration). Calls go through   |                        ||           |                                     | the generic message tool with             |                        ||           |                                     | channel="bluebubbles".                    |                        || ✗ missing | 📸 camsnap                          | Capture frames or clips from RTSP/ONVIF   | openclaw-bundled       ||           |                                     | cameras.                                  |                        || ✓ ready   | 📦 clawhub                          | Use the ClawHub CLI to search, install,   | openclaw-bundled       ||           |                                     | update, and publish agent skills from     |                        ||           |                                     | clawhub.com. Use when you need to fetch   |                        ||           |                                     | new skills on the fly, sync installed     |                        ||           |                                     | skills to latest or a specific version,   |                        ||           |                                     | or publish new/updated skill folders      |                        ||           |                                     | with the npm-installed clawhub CLI.       |                        || ✗ missing | 🧩  coding-agent                     | Delegate coding tasks to Codex, Claude    | openclaw-bundled       ||           |                                     | Code, or Pi agents via background         |                        ||           |                                     | process. Use when: (1) building/creating  |                        ||           |                                     | new features or apps, (2) reviewing PRs   |                        ||           |                                     | (spawn in temp dir), (3) refactoring      |                        ||           |                                     | large codebases, (4) iterative coding     |                        ||           |                                     | that needs file exploration. NOT for:     |                        ||           |                                     | simple one-liner fixes (just edit),       |                        ||           |                                     | reading code (use read tool), thread-     |                        ||           |                                     | bound ACP harness requests in chat (for   |                        ||           |                                     | example spawn/run Codex or Claude Code    |                        ||           |                                     | in a Discord thread; use sessions_spawn   |                        ||           |                                     | with runtime:"acp"), or any work in ~/    |                        ||           |                                     | clawd workspace (never spawn agents       |                        ||           |                                     | here). Claude Code: use --print --        |                        ||           |                                     | permission-mode bypassPermissions (no     |                        ||           |                                     | PTY). Codex/Pi/OpenCode: pty:true         |                        ||           |                                     | required.                                 |                        || ✗ missing | 🎮 discord                          | Discord ops via the message tool          | openclaw-bundled       ||           |                                     | (channel=discord).                        |                        || ✗ missing | 🛌 eightctl                         | Control Eight Sleep pods (status,         | openclaw-bundled       ||           |                                     | temperature, alarms, schedules).          |                        || ✗ missing | ✨ gemini                           | Gemini CLI for one-shot Q&A, summaries,   | openclaw-bundled       |

|           |                                     | and generation.                           |                        || ✗ missing | 📦 gh-issues                        | Fetch GitHub issues, spawn sub-agents to  | openclaw-bundled       ||           |                                     | implement fixes and open PRs, then        |                        ||           |                                     | monitor and address PR review comments.   |                        ||           |                                     | Usage: /gh-issues [owner/repo] [--label   |                        ||           |                                     | bug] [--limit 5] [--milestone v1.0] [--   |                        ||           |                                     | assignee @me] [--fork user/repo] [--      |                        ||           |                                     | watch] [--interval 5] [--reviews-only] [- |                        ||           |                                     | -cron] [--dry-run] [--model glm-5] [--    |                        ||           |                                     | notify-channel -1002381931352]            |                        || ✗ missing | 🧲  gifgrep                          | Search GIF providers with CLI/TUI,        | openclaw-bundled       ||           |                                     | download results, and extract stills/     |                        ||           |                                     | sheets.                                   |                        || ✓ ready   | 📦 github                           | Interact with GitHub using the `gh` CLI.  | openclaw-workspace     ||           |                                     | Use `gh issue`, `gh pr`, `gh run`, and    |                        ||           |                                     | `gh api` for issues, PRs, CI runs, and    |                        ||           |                                     | advanced queries.                         |                        || ✓ ready   | 📦 gog                              | Google Workspace CLI for Gmail,           | openclaw-workspace     ||           |                                     | Calendar, Drive, Contacts, Sheets, and    |                        ||           |                                     | Docs.                                     |                        || ✗ missing | 📍 goplaces                         | Query Google Places API (New) via the     | openclaw-bundled       ||           |                                     | goplaces CLI for text search, place       |                        ||           |                                     | details, resolve, and reviews. Use for    |                        ||           |                                     | human-friendly place lookup or JSON       |                        ||           |                                     | output for scripts.                       |                        || ✓ ready   | 📦 healthcheck                      | Host security hardening and risk-         | openclaw-bundled       ||           |                                     | tolerance configuration for OpenClaw      |                        ||           |                                     | deployments. Use when a user asks for     |                        ||           |                                     | security audits, firewall/SSH/update      |                        ||           |                                     | hardening, risk posture, exposure         |                        ||           |                                     | review, OpenClaw cron scheduling for      |                        ||           |                                     | periodic checks, or version status        |                        ||           |                                     | checks on a machine running OpenClaw      |                        ||           |                                     | (laptop, workstation, Pi, VPS).           |                        || ✗ missing | 📧 himalaya                         | CLI to manage emails via IMAP/SMTP. Use   | openclaw-bundled       ||           |                                     | `himalaya` to list, read, write, reply,   |                        ||           |                                     | forward, search, and organize emails      |                        ||           |                                     | from the terminal. Supports multiple      |                        ||           |                                     | accounts and message composition with     |                        ||           |                                     | MML (MIME Meta Language).                 |                        || ✗ missing | 📨 imsg                             | iMessage/SMS CLI for listing chats,       | openclaw-bundled       ||           |                                     | history, and sending messages via         |                        ||           |                                     | Messages.app.                             |                        || ✗ missing | 📦 mcporter                         | Use the mcporter CLI to list, configure,  | openclaw-bundled       ||           |                                     | auth, and call MCP servers/tools          |                        ||           |                                     | directly (HTTP or stdio), including ad-   |                        ||           |                                     | hoc servers, config edits, and CLI/type   |                        ||           |                                     | generation.                               |                        || ✗ missing | 📊 model-usage                      | Use CodexBar CLI local cost usage to      | openclaw-bundled       ||           |                                     | summarize per-model usage for Codex or    |                        ||           |                                     | Claude, including the current (most       |                        ||           |                                     | recent) model or a full model breakdown.  |                        ||           |                                     | Trigger when asked for model-level usage/ |                        ||           |                                     | cost data from codexbar, or when you      |                        ||           |                                     | need a scriptable per-model summary from  |                        ||           |                                     | codexbar cost JSON.                       |                        || ✓ ready   | 📦 nano-banana-pro                  | Generate/edit images with Nano Banana     | openclaw-workspace     ||           |                                     | Pro (Gemini 3 Pro Image). Use for image   |                        ||           |                                     | create/modify requests incl. edits.       |                        ||           |                                     | Supports text-to-image + image-to-image;  |                        ||           |                                     | 1K/2K/4K; use --input-image.              |                        || ✓ ready   | 📦 nano-pdf                         | Edit PDFs with natural-language           | openclaw-workspace     ||           |                                     | instructions using the nano-pdf CLI.      |                        || ✓ ready   | 📦 node-connect                     | Diagnose OpenClaw node connection and     | openclaw-bundled       ||           |                                     | pairing failures for Android, iOS, and    |                        ||           |                                     | macOS companion apps. Use when QR/setup   |                        ||           |                                     | code/manual connect fails, local Wi-Fi    |                        ||           |                                     | works but VPS/tailnet does not, or        |                        ||           |                                     | errors mention pairing required,          |                        ||           |                                     | unauthorized, bootstrap token invalid or  |                        ||           |                                     | expired, gateway.bind, gateway.remote.    |                        ||           |                                     | url, Tailscale, or plugins.entries.       |                        ||           |                                     | device-pair.config.publicUrl.             |                        || ✓ ready   | 📦 notion                           | Notion API for creating and managing      | openclaw-workspace     ||           |                                     | pages, databases, and blocks.             |                        || ✓ ready   | 📦 obsidian                         | Work with Obsidian vaults (plain          | openclaw-workspace     ||           |                                     | Markdown notes) and automate via          |                        ||           |                                     | obsidian-cli.                             |                        || ✗ missing | 🎨 openai-image-gen                 | Batch-generate images via OpenAI Images   | openclaw-bundled       ||           |                                     | API. Random prompt sampler + `index.      |                        ||           |                                     | html` gallery.                            |                        || ✓ ready   | 📦 openai-whisper                   | Local speech-to-text with the Whisper     | openclaw-workspace     ||           |                                     | CLI (no API key).                         |                        || ✗ missing | 🌐 openai-whisper-api               | Transcribe audio via OpenAI Audio         | openclaw-bundled       ||           |                                     | Transcriptions API (Whisper).             |                        || ✗ missing | 💡 openhue                          | Control Philips Hue lights and scenes     | openclaw-bundled       ||           |                                     | via the OpenHue CLI.                      |                        || ✗ missing | 🧿  oracle                           | Best practices for using the oracle CLI   | openclaw-bundled       ||           |                                     | (prompt + file bundling, engines,         |                        ||           |                                     | sessions, and file attachment patterns).  |                        || ✗ missing | 🛵 ordercli                         | Foodora-only CLI for checking past        | openclaw-bundled       ||           |                                     | orders and active order status            |                        ||           |                                     | (Deliveroo WIP).                          |                        || ✗ missing | 👀 peekaboo                         | Capture and automate macOS UI with the    | openclaw-bundled       ||           |                                     | Peekaboo CLI.                             |                        || ✗ missing | 🔊 sag                              | ElevenLabs text-to-speech with mac-style  | openclaw-bundled       ||           |                                     | say UX.                                   |                        || ✗ missing | 📜 session-logs                     | Search and analyze your own session logs  | openclaw-bundled       ||           |                                     | (older/parent conversations) using jq.    |                        || ✗ missing | 🔉 sherpa-onnx-tts                  | Local text-to-speech via sherpa-onnx      | openclaw-bundled       ||           |                                     | (offline, no cloud)                       |                        || ✓ ready   | 📦 skill-creator                    | Create, edit, improve, or audit           | openclaw-bundled       ||           |                                     | AgentSkills. Use when creating a new      |                        ||           |                                     | skill from scratch or when asked to       |                        ||           |                                     | improve, review, audit, tidy up, or       |                        ||           |                                     | clean up an existing skill or SKILL.md    |                        ||           |                                     | file. Also use when editing or            |                        ||           |                                     | restructuring a skill directory (moving   |                        ||           |                                     | files to references/ or scripts/,         |                        ||           |                                     | removing stale content, validating        |                        ||           |                                     | against the AgentSkills spec). Triggers   |                        ||           |                                     | on phrases like "create a skill",         |                        ||           |                                     | "author a skill", "tidy up a skill",      |                        ||           |                                     | "improve this skill", "review the         |                        ||           |                                     | skill", "clean up the skill", "audit the  |                        ||           |                                     | skill".                                   |                        || ✗ missing | 💬 slack                            | Use when you need to control Slack from   | openclaw-bundled       ||           |                                     | OpenClaw via the slack tool, including    |                        ||           |                                     | reacting to messages or pinning/          |                        ||           |                                     | unpinning items in Slack channels or DMs. |                        || ✗ missing | 🌊 songsee                          | Generate spectrograms and feature-panel   | openclaw-bundled       ||           |                                     | visualizations from audio with the        |                        ||           |                                     | songsee CLI.                              |                        || ✓ ready   | 📦 sonoscli                         | Control Sonos speakers (discover/status/  | openclaw-workspace     ||           |                                     | play/volume/group).                       |                        || ✗ missing | 🎵 spotify-player                   | Terminal Spotify playback/search via      | openclaw-bundled       ||           |                                     | spogo (preferred) or spotify_player.      |                        || ✓ ready   | 📦 summarize                        | Summarize URLs or files with the          | openclaw-workspace     ||           |                                     | summarize CLI (web, PDFs, images, audio,  |                        ||           |                                     | YouTube).                                 |                        || ✗ missing | ✅ things-mac                       | Manage Things 3 via the `things` CLI on   | openclaw-bundled       |

|           |                                     | macOS (add/update projects+todos via URL  |                        ||           |                                     | scheme; read/search/list from the local   |                        ||           |                                     | Things database). Use when a user asks    |                        ||           |                                     | OpenClaw to add a task to Things, list    |                        ||           |                                     | inbox/today/upcoming, search tasks, or    |                        ||           |                                     | inspect projects/areas/tags.              |                        || ✗ missing | 🧵  tmux                             | Remote-control tmux sessions for          | openclaw-bundled       ||           |                                     | interactive CLIs by sending keystrokes    |                        ||           |                                     | and scraping pane output.                 |                        || ✗ missing | 📋 trello                           | Manage Trello boards, lists, and cards    | openclaw-bundled       ||           |                                     | via the Trello REST API.                  |                        || ✗ missing | 🎬 video-frames                     | Extract frames or short clips from        | openclaw-bundled       ||           |                                     | videos using ffmpeg.                      |                        || ✗ missing | 📞 voice-call                       | Start voice calls via the OpenClaw voice- | openclaw-bundled       ||           |                                     | call plugin.                              |                        || ✗ missing | 📱 wacli                            | Send WhatsApp messages to other people    | openclaw-bundled       ||           |                                     | or search/sync WhatsApp history via the   |                        ||           |                                     | wacli CLI (not for normal user chats).    |                        || ✓ ready   | 📦 weather                          | Get current weather and forecasts (no     | openclaw-workspace     ||           |                                     | API key required).                        |                        || ✗ missing | 🐦 xurl                             | A CLI tool for making authenticated       | openclaw-bundled       ||           |                                     | requests to the X (Twitter) API. Use      |                        ||           |                                     | this skill when you need to post tweets,  |                        ||           |                                     | reply, quote, search, read posts, manage  |                        ||           |                                     | followers, send DMs, upload media, or     |                        ||           |                                     | interact with any X API v2 endpoint.      |                        || ✓ ready   | 📦 find-skills                      | Helps users discover and install agent    | agents-skills-personal ||           |                                     | skills when they ask questions like "how  |                        ||           |                                     | do I do X", "find a skill for X", "is     |                        ||           |                                     | there a skill that can...", or express    |                        ||           |                                     | interest in extending capabilities. This  |                        ||           |                                     | skill should be used when the user is     |                        ||           |                                     | looking for functionality that might      |                        ||           |                                     | exist as an installable skill.            |                        || ✓ ready   | 📦 api-gateway                      | Connect to 100+ APIs (Google Workspace,   | openclaw-workspace     ||           |                                     | Microsoft 365, GitHub, Notion, Slack,     |                        ||           |                                     | Airtable, HubSpot, etc.) with managed     |                        ||           |                                     | OAuth.                                    |                        ||           |                                     | Use this skill when users want to         |                        ||           |                                     | interact with external services.          |                        ||           |                                     | Security: The MATON_API_KEY               |                        ||           |                                     | authenticates with Maton.ai but grants    |                        ||           |                                     | NO access to third-party services by      |                        ||           |                                     | itself. Each service requires explicit    |                        ||           |                                     | OAuth authorization by the user through   |                        ||           |                                     | Maton's connect flow. Access is strictly  |                        ||           |                                     | scoped to connections the user has        |                        ||           |                                     | authorized. Provided by Maton (https://   |                        ||           |                                     | maton.ai).                                |                        || ✓ ready   | 📦 auto-updater                     | Automatically update Clawdbot and all     | openclaw-workspace     ||           |                                     | installed skills once daily. Runs via     |                        ||           |                                     | cron, checks for updates, applies them,   |                        ||           |                                     | and messages the user with a summary of   |                        ||           |                                     | what changed.                             |                        || ✓ ready   | 📦 automation-workflows             | Design and implement automation           | openclaw-workspace     ||           |                                     | workflows to save time and scale          |                        ||           |                                     | operations as a solopreneur. Use when     |                        ||           |                                     | identifying repetitive tasks to           |                        ||           |                                     | automate, building workflows across       |                        ||           |                                     | tools, setting up triggers and actions,   |                        ||           |                                     | or optimizing existing automations.       |                        ||           |                                     | Covers automation opportunity             |                        ||           |                                     | identification, workflow design, tool     |                        ||           |                                     | selection (Zapier, Make, n8n), testing,   |                        ||           |                                     | and maintenance. Trigger on "automate",   |                        ||           |                                     | "automation", "workflow automation",      |                        ||           |                                     | "save time", "reduce manual work",        |                        ||           |                                     | "automate my business", "no-code          |                        ||           |                                     | automation".                              |                        || ✗ missing | 🔍️ baidu-search                     | Search the web using Baidu AI Search      | openclaw-workspace  dimmi solo quelle che mancano

## **GPT** 22:41 (gpt-5-3)

😎: Perfetto, ora andiamo **chirurgici**.  
Ti elenco **SOLO quelle mancanti che devi installare davvero**, niente spam.

---

# 🚀 🔥 INSTALLA QUESTE (le essenziali tra quelle mancanti)

## 🤖 CORE (OBBLIGATORIE)
- 🧩 coding-agent  
- 📦 mcporter  
- 📊 model-usage  

---

## 💼 LAVORO / PRODUTTIVITÀ
- 📧 himalaya  
- 📋 trello  
- 💬 discord  

---

## 🎧 MUSICA / CREATOR
- 🎵 spotify-player  
- 🌊 songsee  
- 🎬 video-frames  

---

## 🧠 AVANZATE (TI FANNO SALIRE DI LIVELLO)
- ✨ gemini  
- 🧿 oracle  
- 📜 session-logs  

---

# ⚡ COMANDO PRONTO (copia e incolla)

```bash
clawhub install coding-agent
clawhub install mcporter
clawhub install model-usage
clawhub install himalaya
clawhub install trello
clawhub install discord
clawhub install spotify-player
clawhub install songsee
clawhub install video-frames
clawhub install gemini
clawhub install oracle
clawhub install session-logs
```

---

# ❌ IGNORA QUESTE (inutili per te ora)
Non installare:
- apple-notes / bear / apple-reminders (sei su Windows)
- blucli / eightctl / openhue (hardware che non hai)
- 1password (solo se usi password manager avanzato)
- baidu-search (inutile nel tuo caso)

---

# ⚠️ ATTENZIONE
⚠️ Livello: 🔴 (4/5)

Se installi solo queste:
👉 sei **al 90% del potenziale reale**

Se inizi a installare tutto:
👉 ti perdi e rompi tutto

---

# 💬 DIMMI ORA

1. 👉 Vuoi che ti faccia una **config perfetta per fare soldi con queste skill**?  
2. 👉 Vuoi automatizzare musica (tipo pubblicazioni, contenuti, ecc)?  
3. 👉 Sei pronto a fare il passo serio o stai ancora testando?

## **Edoardo** 22:55

come si chiama quello snap che fa le foto

## **GPT** 22:55 (gpt-5-3)

😄: Quello che cerchi si chiama:

👉 **📸 camsnap**

---

## 🧠 COSA FA
- Scatta foto da:
  - telecamere IP (RTSP)
  - webcam compatibili
- Può anche:
  - registrare clip
  - catturare frame video

---

## 🚀 COME INSTALLARLO
```bash
clawhub install camsnap
```

---

## ⚠️ ATTENZIONE
⚠️ Livello: 🟡 (3/5)

- Funziona solo se hai:
  - una webcam configurata  
  - oppure una camera IP  
- Se non hai nulla collegato → non serve a niente

---

## 💬 DOMANDE VELOCI

1. 👉 Vuoi usarlo con webcam del PC o telecamera esterna?  
2. 👉 Ti serve per sicurezza o per fare contenuti?  
3. 👉 Vuoi che ti spiego anche come usarlo dopo installazione?
