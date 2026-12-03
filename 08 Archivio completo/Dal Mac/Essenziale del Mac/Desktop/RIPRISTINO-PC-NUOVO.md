# Ripristino Claude Code sul PC nuovo (Windows)

Scritto il 2026-09-03 dal Mac, prima della migrazione.

---

## 1. Cosa devi portare

Sul Mac, sulla Scrivania:

- **`CERVELLO-MAC.zip`** — 642 MB, 15.169 file, integrità verificata.
  Contiene tutta la cartella `.claude`: skill, agent, plugin, settings, transcript, history.
  **Non** contiene `node_modules` (si reinstallano da soli) né `shell-snapshots`/`statsig` (inutili).

Sulla chiavetta Ventoy, in `CLAUDE-BACKUP/`, c'è una seconda copia indipendente:
`claude-config.tar.gz`, `secondbrain.tar.gz`, `personale.tar.gz`, `claude.json`, `CLAUDE-home.md`.

Ti basta **uno dei due**. Sono lo stesso contenuto.

---

## 2. Dove va su Windows

Scompatta lo zip e metti la cartella `.claude` qui:

```
C:/Users/[utente]\.claude
```

Non in Documenti, non sul Desktop. Deve stare nella home dell'utente, allo stesso livello di `Downloads` e `Documents`.

Il file `claude.json` va invece in `C:/Users/[utente]\.claude.json` (fuori dalla cartella, con il punto davanti).

---

## 3. La trappola principale: i percorsi sono tutti Mac

Dentro i settings, i file MCP e i CLAUDE.md ci sono percorsi tipo `/Users/[utente]/...` che su Windows **non esistono**. Vanno riscritti in `C:/Users/[utente]\...`.

I file da controllare per primi:

| File | Cosa contiene di rotto |
|---|---|
| `.claude/mcp.json` | percorsi degli MCP server (5 server, vedi sotto) |
| `.claude/settings.json` | hook, statusline, permessi |
| `.claude/settings.local.json` | permessi locali |
| `.claude/statusline.sh` | script bash, su Windows serve adattarlo o disattivarlo |
| `~/CLAUDE.md` e `~/.claude/CLAUDE.md` | percorsi SecondBrain e skill |

Il modo più veloce: apri una sessione Claude Code sul PC nuovo e digli
*"leggi RIPRISTINO-PC-NUOVO.md e sistema tutti i percorsi Mac in percorsi Windows"*.
Se ne occupa lui in un colpo.

---

## 4. Plugin da reinstallare

I `node_modules` non sono nello zip, quindi i plugin vanno ripresi. La lista esatta:

**Marketplace da aggiungere:**
- `anthropics/claude-plugins-official` (GitHub)
- `thedotmack/claude-mem` (GitHub, autoUpdate attivo)
- `genjutsu` (GitHub, AThev...)
- `i-have-adhd` (locale, sta dentro `.claude/plugins/i-have-adhd`, già nello zip)

**Plugin installati (12):**

```
clangd-lsp@claude-plugins-official
rust-analyzer-lsp@claude-plugins-official
swift-lsp@claude-plugins-official
frontend-design@claude-plugins-official
superpowers@claude-plugins-official
skill-creator@claude-plugins-official
telegram@claude-plugins-official
ralph-loop@claude-plugins-official
hyperframes@claude-plugins-official
i-have-adhd@i-have-adhd
claude-mem@thedotmack
genjutsu@genjutsu
```

Nota: `swift-lsp` e `clangd-lsp` su Windows servono a poco, puoi saltarli.

---

## 5. MCP server (5) — vanno riconfigurati a mano

Sono in `.claude/mcp.json`:

- **github** — serve il token, rigeneralo
- **filesystem** — punta a cartelle Mac, cambia i percorsi
- **claude-video-vision** — verifica che il binario esista su Windows
- **whycavalry** — è il bridge per l'app Cavalry, sta in `/Applications/WhyCavalry.app` → su Windows non esiste, va rifatto o disattivato
- **screenpipe** — installazione separata, era su Monterey

---

## 6. Credenziali — leggi prima di collegare tutto

Nello zip ci sono `.credentials.json`, chiavi API nei settings e token MCP.

Lo zip è passato per chiavetta/rete, ma **quando rimetti in piedi tutto conviene rigenerare le chiavi**, in particolare:
- token GitHub
- chiave Groq (era già segnata come da rigenerare)
- token Cloudflare (quello riusabile sta nel Portachiavi del **Mac**, non nello zip → se il Mac sparisce, quello lo perdi: recuperalo prima dal Portachiavi se ti serve)
- ElevenLabs

---

## 7. Cosa NON è nello zip e rischi di perdere

- **Portachiavi macOS** — token Cloudflare, password varie. Non esportabile automaticamente, va preso a mano dal Mac.
- **I progetti** in `Documents/💻 Progetti` (8,8 GB) — quelli su GitHub li recuperi con `git clone`, gli altri no.
- **`Documents/🎵 Audio & Musica`** (16 GB) e **`📸 Foto & Media`** (7,6 GB) — non toccati, restano sul Mac.
- **SecondBrain** — è nella chiavetta (`secondbrain.tar.gz`, 7 MB) ma **non** nello zip del cervello. Va in `Documents/SecondBrain/`.

---

## 8. Ordine consigliato al primo avvio

1. Installa Claude Code su Windows
2. Fai login (account [EMAIL], via Google)
3. Chiudi Claude Code
4. Copia `.claude` e `.claude.json` nella home
5. Riapri, digli di leggere questo file e sistemare i percorsi
6. Reinstalla i 12 plugin
7. Rigenera le chiavi
8. Rimetti SecondBrain in `Documents/SecondBrain/`

---

## Inventario di quello che stai salvando

- 69 skill
- 2 agent personalizzati (`clack.md`, `designo.md`)
- 12 plugin
- 5 MCP server
- transcript e history complete
- SecondBrain: memorie + transcript + knowledge graph
