# Sessione 2026-07-10 11:04

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `0ec56e59-d4d2-42d1-89e5-25c845166e7a` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume 0ec56e59-d4d2-42d1-89e5-25c845166e7a` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: sconosciuta
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Hybrid Audio/AI Engineer — JUCE + Python DSP, WhyEd Porcu
BODY:
Your line about a hybrid audio/AI engineer describes exactly the intersection I've been building in. I wrote WhyCremisi, a JUCE 8 VST3 plugin in C++ that watches a live DAW session and pipes every parameter and state change through an AI layer in real time — it multiplexes messages from six AI providers without ever dropping audio, so the hard real-time constraint of a DSP tool is something I've already had to design around, not just read about.

On the Python side, WhyJarv is a voice assistant that races two LLMs against each other for sub-300ms responses and executes actions through MCP, with graceful degradation when a provider lags. That's the same latency discipline your real-time DSP tools need, applied to the AI half of the stack.

Together these cover the JUCE and Python sides you're hiring for, both under real-time pressure rather than as separate skills bolted together.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{"ok": true, "feedback": ""}
```

---
