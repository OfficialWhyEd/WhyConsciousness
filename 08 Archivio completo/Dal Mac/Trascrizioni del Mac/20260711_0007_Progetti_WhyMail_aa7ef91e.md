# Sessione 2026-07-11 00:07

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `aa7ef91e-7bb8-4a5d-a15e-068f30d2401c` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume aa7ef91e-7bb8-4a5d-a15e-068f30d2401c` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: airCFO
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Founding Engineer at airCFO — coordination systems I've already built
BODY:
airCFO needs someone who can actually hold the whole system in their head while pushing coding agents to their limits. I've spent the last year doing exactly that outside a company.

WhyPost runs five agents end-to-end — filtering, script writing, video assembly with word-level sync, publishing across three platforms — orchestrated with Claude Code. Running it daily surfaced the real failure modes of multi-agent pipelines: memory bloat, tool timeouts cascading into each other, state silently drifting. I built the checks that catch those before anything ships, not after.

WhyEmuGBA pushed that further into tool design and hierarchy: an MCP server with dozens of tools split across several sub-agents, with a frame-buffer rewind so an agent that makes a bad move can roll back deterministically instead of compounding the error.

Both are Claude + MCP, Node and Python, built for the same reason airCFO needs a founding engineer: someone who designs the systems behind the agents, not just the prompts.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{
  "ok": true,
  "feedback": ""
}
```

---
