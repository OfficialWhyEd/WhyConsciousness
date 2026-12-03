# Sessione 2026-07-10 11:05

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `2cd701ed-c512-4c88-88a5-b094e96727ae` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume 2cd701ed-c512-4c88-88a5-b094e96727ae` |

---

**Edoardo:**

Sei un controllore rapido di qualità per una email di candidatura. Pre-screen PRIMA dei controlli automatici. Cerca: cliché (excited/passionate/perfect fit/team player/I believe/thrilled), frasi che sembrano fotocopia/riciclate, numeri sospetti o inventati (che non siano nei fatti o nell'annuncio), tono non diretto, mancanza del nome azienda. Rispondi SOLO con JSON:
{"ok": true|false, "feedback": "<se ok=false, 1-3 problemi concreti e come correggerli; se ok=true, stringa vuota>"}

AZIENDA: sconosciuta
NUMERI/DATI LECITI (dai fatti + annuncio): presenti negli snippet e nel testo dell'annuncio.
FACT SHEET (nomi progetto validi): WhyPost, WhyEmuGBA, WhyCalendar, WhyCremisi, WhyJarv, WhyCasinò, WhyCavalry, WavesCheck, WhyEd Portfolio, WhyChat, SAY I'M DIFFERENT (Album), Recording Studio (Cagliari, since 2023)

SUBJECT: JUCE/Python engineer for real-time DSP — application from Edoardo Porcu
BODY:
I saw your line about a hybrid audio/AI engineer and wanted to make the case directly: I built WhyCremisi, a VST3 plugin in C++/JUCE 8 that watches a DAW session in real time, auto-discovers loaded parameters, and multiplexes messages from six different AI providers without dropping audio — that's the hard-real-time constraint your DSP tools need. On the Python side, WhyJarv races two LLMs (Groq LLaMA 70B vs Gemini Flash) for sub-300ms responses and handles graceful degradation when a provider fails, which is the same latency discipline that matters when AI logic sits next to an audio thread. Add eight years engineering, mixing, and mastering in my own studio in Cagliari, and you get someone who treats both the DSP and the AI side as production constraints, not demos. Happy to walk through either codebase.

Controlla e rispondi solo con il JSON.

**Claude:**

```json
{
  "ok": false,
  "feedback": "1. **Manca il nome azienda**: la email non dice per quale company ti stai candidando — aggiungi un riferimento esplicito all'inizio (es. 'I saw your posting for [Company Name] and wanted...'). 2. **Incoerenza temporale**: dici 'eight years engineering, mixing, and mastering in my own studio in Cagliari' ma la fact sheet dice 'Recording Studio (Cagliari, since 2023)' — il numero è sospetto. Chiarisci se sono 8 anni di esperienza audio totale + studio recente dal 2023, oppure riscrivi per evitare confusione (es. 'eight years of audio engineering experience, running my own studio in Cagliari since 2023')."
}
```

---
