---
data: 2026-05-08
tags: setup, obsidian, second-brain
tipo: nota-progetto
---

# Setup Second Brain con Claude

## Cosa abbiamo costruito

Vault Obsidian a `~/Documents/SecondBrain/` connesso a Claude Code via MCP filesystem server.

### Struttura vault

| Cartella | Scopo |
|----------|-------|
| `Inbox/` | Cattura veloce |
| `00 - Maps/` | MOC — mappe di contenuto |
| `10 - Notes/` | Note permanenti |
| `20 - Projects/` | Progetti attivi |
| `30 - Areas/` | Aree di vita |
| `40 - Resources/` | Riferimenti |
| `50 - Archive/` | Archivio |
| `Templates/` | Template |
| `🧠 Claude Memory/` | Memoria automatica di Claude |

### Connessione tecnica

- **MCP server** `obsidian` — `npx @modelcontextprotocol/server-filesystem` punta a `~/Documents/SecondBrain`
- **autoMemoryDirectory** → `~/Documents/SecondBrain/🧠 Claude Memory`
- **PostCompact hook** → salva sommari di compattazione come note datate

## Intenzione

Tutto ciò che viene discusso con Claude confluisce nel vault in modo permanente, costruendo una knowledge base interconnessa nel tempo.

## Connessioni

- [[🗺️ Home]]
- [[README]]
