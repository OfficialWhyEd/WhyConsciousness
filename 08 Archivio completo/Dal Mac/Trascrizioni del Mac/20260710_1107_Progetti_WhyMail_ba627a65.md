# Sessione 2026-07-10 11:07

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `ba627a65-ec84-4870-a1f3-1969b112537e` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume ba627a65-ec84-4870-a1f3-1969b112537e` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: sconosciuta
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: Real-time audio/AI hybrid — proof from a JUCE plugin, not a resume line
BODY:
Sconosciuta, you're looking for a hybrid audio/AI engineer, and that's the exact seam I've been working in.

I built a VST3 plugin (WhyCremisi, C++/JUCE 8) that watches a live DAW session and pipes every parameter change through an AI copilot in real time — auto-discovering loaded parameters, holding state across session switches, multiplexing six AI providers without ever dropping audio. That's the JUCE/DSP-adjacent, hard-real-time constraint work your req list is asking for.

On the Python side, WhyJarv is a voice assistant that races two LLMs head-to-head for sub-300ms responses and executes actions live — it's where I learned to handle tool-execution latency and graceful degradation under real-time pressure, the same discipline real-time audio/AI tooling demands.

I also run a commercial recording studio in Cagliari, so the audio side isn't abstract — I know signal flow and what breaks when latency creeps in.

Happy to walk through either codebase.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{
  "ok": false,
  "feedback": "1. **Nome azienda placeholder**: 'Sconosciuta' non è compilato — ripaghi l'email con il nome reale dell'azienda. È la red flag più grande, sembra una bozza/copia-incolla. 2. Per il resto: concrete, skill-forward, niente cliché. Basta compilare il nome e va."
}
```

---
