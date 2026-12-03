---
name: whycremisi-obiettivi
description: "Cosa deve diventare WhyCremisi: la visione di Whyed, non solo lo stato del codice"
metadata: 
  node_type: memory
  type: project
  originSessionId: 25b5de5b-0630-4ed5-b115-414e5a4700a9
  modified: 2026-08-04T16:42:59.405Z
---

Obiettivi di **WhyCremisi** dichiarati da Whyed l'01/08/2026. Vanno tenuti presenti a ogni sessione: il progetto è ambizioso e le decisioni tecniche vanno prese guardando qui, non solo al codice esistente. Per lo stato tecnico vedi [[whycremisi-vst]].

**L'idea di fondo:** un plugin che possa fare *tutto* dentro la DAW. Controllo completo del DAW, non solo suggerimenti. Deve ricordarsi ogni cosa che si fa, sessione dopo sessione. La barra di comando è il punto d'ingresso: da lì si deve poter chiedere qualunque cosa.

**Livello di qualità richiesto:** deve reggere il confronto con un plugin di punta tipo Ozone — struttura fatta bene, moderna, non un prototipo. Windows è la piattaforma principale, ma deve funzionare anche su Mac. Niente sprechi di token: le informazioni sono già dentro il plugin, vanno usate.

**La parte Claude è prioritaria.** Il modello di punta è **Claude Opus 5**. Nella schermata iniziale si sceglie il provider (Claude, GPT, Gemini…): la sezione Claude deve essere la migliore possibile.
- Chi ha già **Claude Pro / Claude Code** deve poter fare login e usare Claude dentro il plugin senza incollare una API key.
- Serve la **scelta del modello**: Haiku, Sonnet 5, Opus 5 — cambiabile al volo, con memoria e stato del plugin che restano gli stessi.
- Serve mostrare l'**usage** (consumo), sia per Claude sia per GPT.

**Accesso senza spendere:** chi non ha né abbonamento né chiave a pagamento deve poter usare comunque il plugin. La strada scelta (01/08/2026) è **OpenRouter**, con i suoi modelli gratuiti; l'altra è Ollama in locale. Nota: la chiave OpenRouter va comunque creata, ma è gratuita.

**Strumenti di analisi:** tutto ciò che usiamo fuori dal DAW per giudicare un pezzo (le ricette di [[agente-mixy]], `E:\AcapellaLab\analisi_completa.py`) va portato **dentro** il plugin e reso disponibile all'AI. Fatto il 02/08/2026: loudness range, centroide, rolloff, energia per dieci bande, più il tool `mix.analyze` che le restituisce con i valori di riferimento. Whyed vuole che questo continui: ogni nuova misura o strumento utile va integrato, e vanno cercati aggiornamenti — il VST deve diventare più solido e più capace nel tempo, non restare fermo.

**Design:** i loghi e gli asset ci sono già tutti. Da migliorare: allineamenti, elementi fuori posto, il BotFace.

**Lingua — richiesto il 04/08/2026, da fare.** L'interfaccia deve essere multilingua: la lingua si sceglie dalle **impostazioni**, ma il plugin deve **indovinarla da solo** al primo avvio — dalla lingua di sistema, o almeno da quella di Ableton. Oggi le stringhe sono scritte a mano nei componenti (il 04/08 ho tradotto in italiano la parte principale; il rack è ancora in inglese): serve prima un meccanismo di traduzione, non altre sostituzioni a mano. Whyed ha detto esplicitamente di riprenderlo la prossima volta.

**Numeri finti — fatto il 04/08/2026.** Il cruscotto "Live Analysis" li ricavava da formule sul livello dei meter (`correlazione = 0,62 + livello·0,15`, `RMS = LUFS + 2,1`, `true peak = picco + 0,3`, le sei bande tutte `livello·k + c`). Ora arrivano dall'analizzatore vero via `updateMixMetrics`, e si mostra "—" quando non c'è segnale. **La regola per il futuro: se un numero non viene da una misura, non si mostra.** Whyed se n'è accorto da solo — non fidarsi di un pannello solo perché il layout è convincente.

Nello stesso spirito è sparito il consiglio EQ inventato: senza audio il motore proponeva "taglia 2,4 dB fra 200 e 400 Hz" al 98% di confidenza, i "transienti %" venivano dalla correlazione, e i dB da tagliare dipendevano dallo **stile della personalità del chatbot**. Ora senza segnale non c'è consiglio, e la personalità cambia le parole, mai i numeri.

**Come lavorare:** Whyed vuole andare veloce. Meno spiegazioni preliminari, più cose fatte. Le specifiche di cosa deve fare il plugin sono già scritte in `Documentazione/` e `Research/` nel repo — leggerle lì invece di richiederle.
