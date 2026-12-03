# Sessione 2026-07-11 00:03

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `c4b6fadf-2aeb-4e96-b85f-e43efb5c8bf3` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume c4b6fadf-2aeb-4e96-b85f-e43efb5c8bf3` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: Freeform
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Freeform Software Engineer — WhyPost & WhyEmuGBA, Built Solo End-to-End
BODY:
Freeform's Software Engineers own significant, greenfield work end to end — that's the bar I've been building toward outside a job title.

WhyPost is a five-agent pipeline I run daily: Reddit mining, script writing, video rendering with word-level caption sync, then publishing across three platforms. I designed the coordination layer myself and learned the hard way what breaks agent systems at scale — memory bloat, timeout cascades, state drift — and how to catch it before it ships.

WhyEmuGBA pushed further into first-principles problem solving: a Node.js MCP server with sub-agents playing Game Boy Advance games unassisted, plus a 120-frame rewind buffer so the system can recover from its own mistakes deterministically rather than crash.

Both were solo builds, planned, built, and shipped by me alone — the full lifecycle Freeform is asking for.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{"ok": true, "feedback": ""}
```

---
