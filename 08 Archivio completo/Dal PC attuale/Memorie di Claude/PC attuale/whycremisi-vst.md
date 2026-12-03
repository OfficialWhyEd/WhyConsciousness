---
name: whycremisi-vst
description: "Plugin VST WhyCremisi: dove sta il codice, com'è installato per Ableton, dove sono i log, cosa è verificato"
metadata: 
  node_type: memory
  type: project
  originSessionId: 25b5de5b-0630-4ed5-b115-414e5a4700a9
  modified: 2026-08-04T04:46:08.146Z
---

Plugin VST **WhyCremisi** — co-pilota AI per la produzione musicale: JUCE 8, C++17, VST3/AU/Standalone, UI React in WebView2, bridge OSC verso Reaper/Ableton, AI multi-provider. Per la visione vedi [[whycremisi-obiettivi]].

**Repo:** github.com/OfficialWhyEd/**WhyCremisi** (rinominato: il vecchio `VST-PlugIn-Ai` reindirizza ma non va usato).
**Copia di lavoro:** `E:\Dev\WhyCremisi`, branch `master`.

**JUCE sta in `E:\CARTELLE\JUCE`**, non più sul Desktop. Il CMake cercava solo il vecchio percorso e dal 04/08/2026 non riusciva più a riconfigurare: ora prova prima E:.

**INSTALLATO** in `C:\Program Files\Common Files\VST3\WhyCremisi.vst3`. Per installare serve l'elevazione: `Tools\installa-vst3.cmd` si auto-eleva (da lanciare con `Start-Process -Verb RunAs`; resta su una pausa finale, il file è già copiato). In Ableton: Preferenze → Plug-Ins → Rescan.

**LOG — leggerli sempre prima di diagnosticare qualsiasi cosa:** `%APPDATA%\WhyCremisi\whycremisi.log`. Scrive sempre, anche in Release. Ruota a 5 MB. Dal 04/08/2026 **anche il percorso in streaming scrive l'esito**: prima loggava solo quello non-streaming, che non è il predefinito, e ogni diagnosi partiva da un log fermo a "Prompt received".

**Test automatici:** `cmake -B build-test -DBUILD_UNIT_TESTS=ON`, target `WhyCremisiTests`, poi `WhyCremisiTests.exe whycremisi` (senza la categoria parte l'intera suite JUCE). **2094 controlli, 0 falliti** al 04/08/2026. `src/ai/tests/AiEngineTest.cpp` copre proprio i difetti che rendevano il plugin muto.

**04/08/2026 — riparata la causa del "non funziona niente".** Non era un difetto solo:
- `saveUserSettings` scriveva il provider leggendo un parametro APVTS che la UI non aggiorna mai: sul disco finiva sempre `"Ollama"`, con la maiuscola che il ripristino non riconosceva. Al riavvio: Ollama + chiave Google + modello Gemini → servizio locale spento. Ora c'è `AiEngine::providerToId/providerFromId`, unica conversione per tutti.
- Lo streaming di **ogni** provider scartava il motivo dei fallimenti. Un errore HTTP non dà stream nullo, dà uno stream col JSON dell'errore, che il ciclo scartava cercando righe `data: `. Ora c'è `openStreamingPost` che legge lo status e `AIProvider::getLastError()`.
- Annullando una richiesta il segnale di fine non arrivava mai → `aiProcessing` restava alto → ogni prompt successivo rifiutato con "AI is already processing" per il resto della sessione. Ora il segnale arriva sempre, c'è una guardia che rilascia il flag comunque vada, e una richiesta ferma da 2 minuti viene abbandonata.
- La chiamata di rete teneva `engineMutex` per tutta la durata: un servizio che non risponde bloccava anche il cambio modello. Ora `currentProvider` è `shared_ptr`, si copia sotto lock e la rete si aspetta liberi.

**Accesso (04/08/2026):** `ai.status` (config.get) dice al colpo provider, modello, se c'è chiave o abbonamento e se è `ready` — **il plugin è la fonte di verità, non il localStorage della UI**. Prima la UI riversava la sua copia a ogni connessione e cancellava l'abbonamento Claude appena collegato. Un token vuoto non cancella più niente senza `clear: true`. `ai.apiKey` non pretende più il campo `provider`. `testConnection` verifica davvero su tutti (quello di OpenAI rispondeva `true` senza controllare). Le impostazioni stanno in `%APPDATA%\WhyCremisi\impostazioni.json` (backup del file rotto: `.prima-della-riparazione`).

**Cosa NON è ancora verificato:** il comportamento dentro un DAW vero con le correzioni nuove (Whyed deve riprovare), il dialogo con Ableton (serve AbletonOSC, non installato — `Tools\installa-abletonosc.cmd`, software di terzi quindi lo lancia lui), macOS.

**Cosa manca e perché serve infrastruttura, non codice:** OAuth completo con rientro automatico (serve un client registrato presso ogni fornitore più una pagina di ritorno) e OpenRouter a chiave zero (serve un proxy che tenga la chiave lato server). Entrambi dipendono dal sito, che non esiste; il nome dell'azienda non è deciso (proposto "WhyEd Audio"). Il collegamento Claude oggi passa da `claude setup-token` di Claude Code, che è la via legittima.

**Scelte da ricordare:** la catena DSP parte **bypassata**; le porte predefinite sono di Reaper, per Live serve il preset `daw.preset: ableton` (11000/11001); il plugin parla il dialetto AbletonOSC. Guida in `Documentazione/ABLETON.md`.
