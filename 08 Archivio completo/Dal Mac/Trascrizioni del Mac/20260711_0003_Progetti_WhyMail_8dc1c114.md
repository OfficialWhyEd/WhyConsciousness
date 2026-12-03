# Sessione 2026-07-11 00:03

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `8dc1c114-b9f1-4f43-b9d0-5bc4f0823a35` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume 8dc1c114-b9f1-4f43-b9d0-5bc4f0823a35` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: Freeform
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Real-time, first-principles systems — for Freeform's Software Engineers
BODY:
Freeform's line about Software Engineers who own greenfield work and reason from first principles matches how I build. WhyCremisi is a VST3 plugin in C++/JUCE that watches a live DAW session and routes every parameter change through an AI copilot in real time — the agent has to stay fast and stateful, multiplexing several AI providers without dropping audio, with no cloud-latency safety net. WhyEmuGBA is an MCP server built in Node.js that lets Claude play Game Boy Advance games unsupervised, with a rewind buffer so the agent can roll back after a bad move instead of getting stuck. Both were greenfield, solo builds where I owned the architecture end to end: state management, error recovery, tool orchestration under real constraints. That's the same first-principles approach I'd bring to production systems for industrial manufacturing.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{
  "ok": true,
  "feedback": ""
}
```

---
