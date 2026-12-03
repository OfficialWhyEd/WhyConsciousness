---
name: project-migrazione-mac-windows
description: Migrazione del cervello Claude Code dal MacBook (fuori uso) a un PC Windows nuovo — dove sono i backup e cosa manca
metadata: 
  node_type: memory
  type: project
  originSessionId: dce73f58-7744-483c-b21f-ccffebd04334
  modified: 2026-09-03T03:23:03.217Z
---

Il 2026-09-03 Edo ha messo in salvo la configurazione Claude Code perché il MacBook "non vedrà più la luce per un bel po'" (coerente con [[project-mac-batteria-morta]]: batteria in Permanent Battery Failure). Il PC nuovo è **Windows**, non un altro Mac.

**Due copie indipendenti create, entrambe ancora sul Mac al 2026-09-03:**

1. `~/Desktop/CERVELLO-MAC.zip` — 642 MB, 15.169 file, `zip -T` OK. Tutta `.claude` senza `node_modules`/`shell-snapshots`/`statsig`.
2. `/Volumes/Ventoy/CLAUDE-BACKUP/` (chiavetta exFAT 4 GB) — `claude-config.tar.gz` 611 MB + `secondbrain.tar.gz` 7 MB + `personale.tar.gz` 178 MB + `claude.json` + `CLAUDE-home.md`.

**Guida di ripristino completa**: `~/Desktop/RIPRISTINO-PC-NUOVO.md` — percorsi Windows, 12 plugin da reinstallare, 5 MCP server da riconfigurare, chiavi da rigenerare.

**Il trasferimento NON è ancora avvenuto.** Edo non era né al Mac né al PC. Serve chiavetta in mano o il PC acceso sulla stessa rete.

**Cosa si perde se il Mac sparisce davvero:**
- Portachiavi macOS (token Cloudflare riusabile, vedi [[reference-cloudflare-deploy]]) — non esportato, va preso a mano
- Progetti in `Documents/💻 Progetti` (8,8 GB) non su GitHub
- Audio & Musica (16 GB), Foto & Media (7,6 GB)

**Why:** Edo tiene al fatto che il contesto e il lavoro sopravvivano al cambio macchina — non è solo un backup tecnico.

**How to apply:** se in una sessione futura Edo chiede della migrazione, partire da `RIPRISTINO-PC-NUOVO.md` e verificare se il trasferimento è stato completato prima di rifare il lavoro. Non ricreare i backup da zero: esistono già (cfr. [[feedback-mai-ricominciare-da-zero]]).

**Nota tecnica emersa:** `zip -x "*/node_modules/*"` attraversa comunque tutto l'albero prima di filtrare — su 4,4 GB di node_modules ci mette >11 min al 99% CPU. La forma veloce è `find ... -prune ... | zip -@`. Vale per ogni backup futuro su questa macchina.

**Nota macOS:** durante il lavoro il Terminale ha perso l'accesso ai volumi rimovibili (EPERM su tutta la chiavetta, anche in lettura, con volume sano e montato rw). Fix: Preferenze di Sistema → Sicurezza e Privacy → Privacy → File e cartelle → Terminale → Volumi rimovibili. Il Finder invece continua a funzionare.
