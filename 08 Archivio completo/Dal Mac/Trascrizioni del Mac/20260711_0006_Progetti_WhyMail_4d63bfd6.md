# Sessione 2026-07-11 00:06

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `4d63bfd6-25a2-486a-bc8a-2cc765d439af` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume 4d63bfd6-25a2-486a-bc8a-2cc765d439af` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: airCFO
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: airCFO — the systems behind the AI, not just the AI
BODY:
airCFO caught my attention because a founding engineer building the systems behind an AI product is exactly the problem I keep choosing to solve.

WhyPost runs five agents that mine content, generate scripts, render video, and publish across three platforms on a fixed daily schedule — orchestrated in Python with Claude driving the pipeline. Running it at that cadence exposed the real failure modes of multi-agent systems: memory bloat, tool timeout cascades, state drift — and forced me to build detection before publishing, not after.

WhyEmuGBA pushed this further: a Node/MCP server with 20 tools and 6 sub-agents, where I designed a 120-frame rewind buffer so agents could recover deterministically from their own mistakes rather than corrupting state.

Both taught me the same lesson from opposite angles: coordination and resilience at scale, in TypeScript/Node and Python. That's the mental model I'd bring to your stack.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{
  "ok": true,
  "feedback": ""
}
```

---
