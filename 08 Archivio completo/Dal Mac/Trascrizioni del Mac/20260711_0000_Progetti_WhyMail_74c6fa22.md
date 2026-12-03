# Sessione 2026-07-11 00:00

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `74c6fa22-5057-4e11-bf62-44870cdea5ea` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume 74c6fa22-5057-4e11-bf62-44870cdea5ea` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: Freeform
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Freeform Software Engineer — built and shipped a 5-agent pipeline solo
BODY:
Freeform's "Software Engineers" own greenfield projects end to end — that's the same posture I bring to two side projects. WhyPost is five cooperating agents (Reddit mining, script generation, video composition with word-level sync, three-platform publishing) running 10 cycles a day; getting it reliable meant tracing failures back to first principles — memory bloat, tool timeout cascades, state drift — and designing around them before shipping. WhyEmuGBA is an MCP server with 20 tools and 6 sub-agents that lets an AI play GBA games unsupervised; the 120-frame rewind buffer exists because I had to solve agent error recovery from scratch, not bolt on a workaround. Both were solo builds, from architecture through deployment. I want to bring that same from-zero problem-solving to systems that are meant to run in a factory, not a render queue.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{"ok": true, "feedback": ""}
```

---
