---
name: Progetto Second Brain
description: Setup vault Obsidian connesso a Claude come knowledge base permanente
type: project
originSessionId: 71eacf27-1e95-44af-8e1e-b529dfdc5513
---
Vault Obsidian creato a `~/Documents/SecondBrain/` il 2026-05-08.

**Why:** L'utente vuole che ogni conversazione con Claude costruisca una knowledge base permanente e interconnessa in Obsidian.

**How to apply:** Scrivere note nel vault durante ogni conversazione. Usare il MCP server `obsidian` già configurato per leggere/scrivere file nel vault.

### Configurazione tecnica
- MCP server `obsidian`: `npx @modelcontextprotocol/server-filesystem /Users/[utente]/Documents/SecondBrain`
- `autoMemoryDirectory`: `~/Documents/SecondBrain/🧠 Claude Memory`
- Hook PostCompact: salva sommari di compattazione nel vault
