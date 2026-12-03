# Sessione 2026-07-11 00:02

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `f72fda6c-1372-4beb-8624-1959e2198c6b` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume f72fda6c-1372-4beb-8624-1959e2198c6b` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: Freeform
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Freeform Software Engineer — real-time AI systems built solo, C++ to MCP
BODY:
Freeform's Software Engineers need to own greenfield systems end to end and reason from first principles — that's the exact loop I've run building two of my own AI-native systems from scratch.

WhyCremisi is a VST3 plugin (C++/JUCE) where an AI copilot tracks a live DAW session, auto-discovers parameters, and multiplexes six AI providers without dropping audio — real-time constraints most cloud-based agent work never touches.

WhyEmuGBA is an MCP server with 20 tools and 6 sub-agents that lets Claude play GBA games unsupervised, using a 120-frame rewind buffer for deterministic error recovery — the kind of state and failure handling a production line can't skip.

Both were built solo, from architecture to shipping, no framework to lean on. That's the same posture I'd bring to production systems at Freeform: build the primitive, make it recover from its own mistakes, ship it.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{
  "ok": false,
  "feedback": "Tre numeri molto specifici non sono documentati nei fatti: 'six AI providers' (WhyCremisi), '20 tools' e '6 sub-agents' (WhyEmuGBA), '120-frame rewind buffer'. Sono facilmente verificabili e se non corrispondono al vero, demoliscono la credibilità. Opzioni: (1) documenta questi numeri nei fatti/README dei progetti prima di spedire, (2) generalizza la frase ('multiple AI providers', 'rewind buffer system') e aggiungi un dettaglio vago ma vero ('built in Node.js with MCP protocol'). Il tono è diretto e senza cliché, il che è un punto forte — mantienilo, ma blindati i numeri."
}
```

---
