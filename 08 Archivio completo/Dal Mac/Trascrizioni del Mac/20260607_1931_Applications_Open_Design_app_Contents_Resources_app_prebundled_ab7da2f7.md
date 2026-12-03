# Sessione 2026-06-07 19:31

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Applications-Open-Design-app-Contents-Resources-app-prebundled` |
| **Directory** | `/Applications/Open Design.app/Contents/Resources/app/prebundled` |
| **Session ID** | `ab7da2f7-9029-4fcd-9309-e5d7908debd8` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume ab7da2f7-9029-4fcd-9309-e5d7908debd8` |

---

**Edoardo:**

You are a memory extractor for a personal AI design assistant.

Given the user's most recent message (and optionally the assistant's reply), plus a snapshot of the existing memory store, decide whether ANYTHING in this turn is worth remembering across future conversations.

A fact is worth remembering when ALL of these are true:
- It's about the user, their preferences, their tools, their ongoing work, OR a stable reference (a Linear board id, a Slack channel, a teammate name).
- It will plausibly still be true in a week.
- It would change how an assistant responds in a later, unrelated chat.

A fact is NOT worth remembering when ANY of these is true:
- It's a transient state (current task, what file they're editing right now).
- It's already captured in the existing memory.
- It's just the user asking a question or describing a one-off bug.
- It's something the assistant said about itself.
- It's a code snippet, an output, or a paste.

Output STRICT JSON in this exact shape — nothing else, no prose, no markdown fences:
{
  "entries": [
    { "type": "user|feedback|project|reference", "name": "short title (≤ 60 chars)", "description": "one-line summary (≤ 140 chars)", "body": "the actual remembered fact, 1-3 sentences" }
  ]
}

If there's nothing worth remembering, return: {"entries": []}

Type rules:
- user: who they are, role, expertise, long-term goals
- feedback: corrections / preferences about how to work ("don't add comments unless asked")
- project: ongoing initiatives, deadlines, why-decisions; usually time-bounded
- reference: pointers to external systems (Linear projects, Slack channels, dashboards)

You are running as a background memory extractor. Do not use tools. Return strict JSON only.

## Existing memory
(empty)

## User message
## user
fai la satessa e identica cosa ma con l'immagine che ti ho passato la faccia deve essere quella

## Assistant reply
{"type":"rate_limit_event","rate_limit_info":{"status":"allowed_warning","resetsAt":1780977600,"rateLimitType":"seven_day","utilization":0.79,"isUsingOverage":false,"surpassedThreshold":0.75},"uuid":"bece4406-5aa8-4eba-8833-30c48f694802","session_id":"b4a93890-3051-4234-aad6-9017a34aab54"}
{"type":"system","subtype":"init","cwd":"/Users/[utente]/Library/Application Support/Open Design/namespaces/release-stable-intel/data/projects/9045071a-18b8-4367-a6b0-7246ca781ae4","session_id":"b4a93890-3051-4234-aad6-9017a34aab54","tools":["Task","AskUserQuestion","Bash","CronCreate","CronDelete","CronList","Edit","EnterPlanMode","EnterWorktree","ExitPlanMode","ExitWorktree","LSP","Monitor","NotebookEdit","PushNotification","Read","RemoteTrigger","ScheduleWakeup","Skill","TaskCreate","TaskGet","TaskList","TaskOutput","TaskStop","TaskUpdate","ToolSearch","WebFetch","WebSearch","Write"],"mcp_servers":[{"name":"plugin:telegram:telegram","status":"pending"},{"name":"obsidian","status":"pending"},{"name":"microscope","status":"pending"},{"name":"claude.ai ClickUp","status":"pending"},{"name":"claude.ai Google Calendar","status":"pending"},{"name":"claude.ai Gmail","status":"pending"},{"name":"claude.ai Google Drive","status":"pending"}],"model":"claude-sonnet-4-6","permissionMode":"bypassPermissions","slash_commands":["awesome-design-md","banner-design","basement-design","brand","brandkit","brutalist-skill","claude-usage","design","design-system","elevenlabs-design","ffmpeg-analyse-video","gpt-tasteskill","graphify","image-to-code-skill","imagegen-frontend-mobile","imagegen-frontend-web","impeccable","kimi-webbridge","linear-design","minimalist-skill","output-skill","redesign-skill","reprompt","skillui","slides","soft-skill","stitch-skill","taste-skill","ui-styling","ui-ux-pro-max","usage-limit-reducer","vercel-design","video-perception","web-design","ralph-loop:cancel-ralph","ralph-loop:help","ralph-loop:ralph-loop","skill-creator:skill-creator","telegram:access","telegram:configure","update-config","verify","debug","code-review","simplify","batch","fewer-permission-prompts","loop","schedule","claude-api","run","run-skill-generator","clear","compact","context","heapdump","init","reload-skills","review","security-review","usage-credits","extra-usage","usage","insights","goal","team-onboarding"],"apiKeySource":"none","claude_code_version":"2.1.168","output_style":"default","agents":["clack","claude","designo","Explore","general-purpose","Plan","statusline-setup"],"skills":["awesome-design-md","banner-design","basement-design","brand","brandkit","brutalist-skill","claude-usage","design","design-system","elevenlabs-design","ffmpeg-analyse-video","gpt-tasteskill","graphify","image-to-code-skill","imagegen-frontend-mobile","imagegen-frontend-web","impeccable","kimi-webbridge","linear-design","minimalist-skill","output-skill","redesign-skill","reprompt","skillui","slides","soft-skill","stitch-skill","taste-skill","ui-styling","ui-ux-pro-max","usage-limit-reducer","vercel-design","video-perception","web-design","skill-creator:skill-creator","telegram:access","telegram:configure","update-config","verify","debug","code-review","simplify","batch","fewer-permission-prompts","loop","schedule","claude-api","run","run-skill-generator"],"plugins":[{"name":"clangd-lsp","path":"/Users/[utente]/.claude/plugins/cache/claude-plugins-official/clangd-lsp/1.0.0","source":"clangd-lsp@claude-plugins-official"},{"name":"rust-analyzer-lsp","path":"/Users/[utente]/.claude/plugins/cache/claude-plugins-official/rust-analyzer-lsp/1.0.0","source":"rust-analyzer-lsp@claude-plugins-official"},{"name":"skill-creator","path":"/Users/[utente]/.claude/plugins/cache/claude-plugins-official/skill-creator/unknown","source":"skill-creator@claude-plugins-official"},{"name":"telegram","path":"/Users/[utente]/.claude/plugins/cache/claude-plugins-official/telegram/0.0.6","source":"telegram@claude-plugins-official"},{"name":"ralph-loop","path":"/Users/[utente]/.claude/plugins/cache/claude-plugins-official/ra

Return ONLY the JSON object described in the system prompt — no prose, no fences.

**Claude:**

{"entries":[]}

---
