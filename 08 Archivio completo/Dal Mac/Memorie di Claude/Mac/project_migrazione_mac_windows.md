---
name: project-migrazione-mac-windows
description: Migrazione del cervello Claude Code dal MacBook (fuori uso) a un PC Windows nuovo — dove sono i backup e cosa manca
metadata: 
  node_type: memory
  type: project
  originSessionId: dce73f58-7744-483c-b21f-ccffebd04334
  modified: 2026-09-03T11:38:51.609Z
---

Il 2026-09-03 Edo ha messo in salvo la configurazione Claude Code perché il MacBook "non vedrà più la luce per un bel po'" (coerente con [[project-mac-batteria-morta]]: batteria in Permanent Battery Failure). Il PC nuovo è **Windows**, non un altro Mac.

**Due copie indipendenti create, entrambe ancora sul Mac al 2026-09-03:**

1. `~/Desktop/CERVELLO-MAC.zip` — 642 MB, 15.169 file, `zip -T` OK. Tutta `.claude` senza `node_modules`/`shell-snapshots`/`statsig`.
2. `/Volumes/Ventoy/CLAUDE-BACKUP/` (chiavetta exFAT 4 GB) — `claude-config.tar.gz` 611 MB + `secondbrain.tar.gz` 7 MB + `personale.tar.gz` 178 MB + `claude.json` + `CLAUDE-home.md`.

**Guida di ripristino completa**: `~/Desktop/RIPRISTINO-PC-NUOVO.md` — percorsi Windows, 12 plugin da reinstallare, 5 MCP server da riconfigurare, chiavi da rigenerare.

## 2026-09-03 h13:36 — TRASFERIMENTO FATTO via rete locale

La chiavetta è stata abbandonata (Edo: "la chiavetta no"). Il passaggio è avvenuto
via **ponte HTTP sulla Wi-Fi di casa**: Mac `192.168.1.31` → PC Windows `192.168.1.28`
(scheda MSI, identificato dall'OUI prima ancora di parlarci). Server Python in
`scratchpad/ponte.py`: pacchetti pronti con download riprendibile (Range 206),
browser delle cartelle con zip generato al volo, e chat a due vie Mac↔PC.

**Cinque pacchetti arrivati completi in `E:\Cervello\1 DAL MAC`** (2,3 GB totali,
1,4 GB in 17 secondi):

| Pacchetto | Byte | MD5 |
|---|---|---|
| CONFIG-E-CHIAVI.zip | 27.718 | `[CHIAVE RIMOSSA]` |
| ESSENZIALE.zip | 8.613.040 | `[CHIAVE RIMOSSA]` |
| CERVELLO-MAC.zip | 672.932.665 | `[CHIAVE RIMOSSA]` |
| PROGETTI-CODICE.zip | 1.502.233.953 | `[CHIAVE RIMOSSA]` |
| BACKUP-CRITICO-2026-07-25.zip | 194.054.564 | `[CHIAVE RIMOSSA]` |

**Recuperate due cose che questa memoria dava per perse:**
- **Token Cloudflare** — estratto dal Portachiavi con `security find-generic-password -w`,
  ora in `CONFIG-E-CHIAVI.zip`. Non serve più riaccendere il Mac per averlo.
- **Chiave SSH `~/.ssh/id_ed25519`** — stava fuori da entrambi gli zip precedenti.
  Senza, su Windows non si entra nei repo.

`PROGETTI-CODICE.zip` = gli 8,8 GB di progetti ridotti a 1,4 GB escludendo
`node_modules` e simili, **con la storia git intatta**.

**Sul PC ci sono sessioni Claude raggiungibili via SendMessage** (Remote Control):
`whyed-bd` è quella dedicata alla migrazione, ha preparato `E:\Cervello` con 5 cartelle.
È così che Mac e PC hanno coordinato il trasferimento senza Edo davanti a nessuna
delle due macchine.

**Resta ancora solo sul Mac:** Audio & Musica (16 GB), Foto & Media (7,6 GB),
Personale (207 MB), Archivio (405 MB) — si prendono dal browser cartelle del ponte
finché il Mac si accende.

**Why:** Edo tiene al fatto che il contesto e il lavoro sopravvivano al cambio macchina — non è solo un backup tecnico.

**How to apply:** se in una sessione futura Edo chiede della migrazione, partire da `RIPRISTINO-PC-NUOVO.md` e verificare se il trasferimento è stato completato prima di rifare il lavoro. Non ricreare i backup da zero: esistono già (cfr. [[feedback-mai-ricominciare-da-zero]]).

**Nota tecnica emersa:** `zip -x "*/node_modules/*"` attraversa comunque tutto l'albero prima di filtrare — su 4,4 GB di node_modules ci mette >11 min al 99% CPU. La forma veloce è `find ... -prune ... | zip -@`. Vale per ogni backup futuro su questa macchina.

**Nota macOS:** durante il lavoro il Terminale ha perso l'accesso ai volumi rimovibili (EPERM su tutta la chiavetta, anche in lettura, con volume sano e montato rw). Fix: Preferenze di Sistema → Sicurezza e Privacy → Privacy → File e cartelle → Terminale → Volumi rimovibili. Il Finder invece continua a funzionare.
