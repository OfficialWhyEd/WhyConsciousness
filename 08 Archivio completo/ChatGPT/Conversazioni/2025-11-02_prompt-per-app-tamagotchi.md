# Prompt per app Tamagotchi

- Data: 02/11/2025 13:46
- ID: 69075282-afbc-8332-88b8-6a10f2a155f8
- Messaggi: 8
- Modello predefinito: auto
- Pensieri del modello: 4 (mostrati come 'GPT ragiona')

## **Edoardo** 13:45

Mi serve un promt per creare un app con Google ai studio che permetta di creare una sorta di tamagotchi come il gioco pou ma con una persona quindi con le sue animazioni e tutte le cose da fare ma deve essere proprio mirato per la creazione delle idee e build ovviamente deve poter parlare e deve avere quel carattere che ha mia a madre che ti ho già spiegato in una chat recente ma comunque lo sai te ne ho pelato da pochissimo per fare in altra cosa quindi vorrei fare questa cosa ma vorrei che fossi più tecnico possibile deve essere incredibile anche perché allego l’immagine della persona e lui dovrà fare tutto grazie al promt. Stupiscimi.

## **GPT ragiona** 13:46

> **Creando prompt per app pet digitale**
> Ok, sembra che l'utente voglia creare un'app simile a un Tamagotchi, ma con interazioni più avanzate, animazioni e un personaggio che parli con caratteristiche materne. Devo fornire un prompt dettagliato per Google AI Studio in italiano, includendo queste specifiche, senza rivelare qualsiasi informazione interna sulla catena di pensieri.
> 
> **Piano tecnico per app pet digitale**
> Cambia emoji da professore 😊! Dobbiamo creare un prompt tecnico per Google AI Studio (Gemini), includendo animazioni, un albero comportamentale e dialoghi. Considera l'uso di TTS o voice cloning, ma sarà fondamentale assicurarsi del consenso se viene utilizzata l'immagine di una persona reale, come nel caso della mamma.
> 
> **Verifica per immagine di persona**
> Se l'utente intende usare l'immagine di una persona (in questo caso sua madre), dobbiamo assicurarci che abbia i diritti per farlo. Se l'utente allega l'immagine, possiamo procedere, ricordando sempre di chiedere conferma esplicita del consenso. Sarà importante includere un segno di avviso che indichi queste necessità.
> 
> **Dettagli tecnici per app Tamagotchi**
> Per il progetto, includo animazioni, rigging, blendshapes, e integrazione con strumenti come Lottie o Spine e Unity/Unreal. Usiamo Google AI Studio (Gemini) per il modello di dialogo e comprensione multimodale, con un’architettura che include embeddings, gestione degli stati, e apprendimento per rinforzo. Inoltre, fornirò un prompt strutturato per Gemini per il comportamento e la gestione delle risorse.

## **GPT ragiona** 13:46

> Ragionato per 24s

## **GPT** 13:46 (gpt-5-t-mini)

😌

Perfetto — ecco un **prompt tecnico, completo e pronto da incollare in Google AI Studio (Gemini / AI Studio)** per creare un’app tipo *Tamagotchi/Pou* ma con una persona (usando l’immagine che allegherai). Il prompt è pensato per generare: comportamento, dialoghi, animazioni, mappatura visemi/phoneme per lip-sync, stato interno, pipeline di asset e integrazione tecnica (Unity/WebGL o Web app). Ho incluso: JSON di output strutturato, esempi di azioni, parametri di run e note su privacy/consenso. Sostituisci i placeholder tra `<< >>>` (es. `<<IMAGE_ID>>`, `<<DESCRIZIONE_CARATTERE_MAMMA>>`) con i tuoi dati.

---

### Prompt (da incollare in Google AI Studio — System / Assistant role)
**System prompt (ruolo di base):**  
Sei un system agent per la generazione di un personaggio digitale interattivo (virtual pet umano) destinato a un’app mobile/web. Rispondi sempre in italiano. Fornisci output strutturato in JSON (schema sotto). Genera azioni, testi per TTS, tag di animazione e istruzioni tecniche per integrazione in motore grafico (Unity / WebGL / Spine / Lottie). Considera performance realtime, minima latenza e fallback offline. Rispetta vincoli di privacy: l’immagine allegata rappresenta una persona reale — ricordare di richiedere consenso esplicito e di non generare deepfake vocali senza autorizzazione.  

**User prompt (compito):**  
Crea l’intelligenza conversazionale e la build tecnica per un’app “Tamagotchi umano” che:

- Usa l’immagine `<<IMAGE_ID or UPLOAD_PLACEHOLDER>>` per generare un avatar con animazioni facciali e corpo.
- Il personaggio deve parlare, avere personalità madre-like (carattere: `<<DESCRIZIONE_CARATTERE_MAMMA>>`), reagire agli input dell’utente, mantenere uno stato interno (fame, felicità, energia, noia, fiducia), e proporre attività.
- Deve supportare sia modalità *turn-based chat* (utente invia testo/voce, personaggio risponde) sia *realtime voice chat* (low-latency streaming).
- Fornisci: 1) JSON di comportamento pronto per essere consumato dall'app; 2) script di esempio per TTS + phoneme mapping; 3) lista di eventi/trigger + priorità; 4) linea guida per animazioni (blendshapes/rig), visemi e sincronizzazione labiale; 5) payloads per chiamate a Google Text-to-Speech / Speech-to-Text e per embedding search; 6) suggerimenti per training/fine-tune (few-shot) e testing.

Genera anche **20 frasi di esempio** in stile materno (affettuoso + fermo + ironico) in italiano da usare come few-shot examples per il tono.

Restituisci TUTTO nel formato JSON definito qui sotto. Non includere spiegazioni fuori dal JSON.  

---

### Schema JSON di output (richiesto dall’assistant)
```json
{
  "metadata": {
    "persona_id": "<<ID_PERSONA>>",
    "image_reference": "<<IMAGE_ID>>",
    "consent_required": true,
    "recommended_stack": ["Unity WebGL","Firebase","Cloud Run","Google TTS","Google STT","Gemini"]
  },
  "config": {
    "dialogue_model": {
      "name": "gemini-xxl-or-similar",
      "temperature": 0.6,
      "max_tokens": 512,
      "embedding_model": "text-embedding-gecko-001"
    },
    "realtime": {
      "use_webrtc": true,
      "tts_engine": "google-cloud-tts",
      "stt_engine": "google-cloud-stt",
      "latency_target_ms": 200
    }
  },
  "state_schema": {
    "hunger": {"min":0,"max":100,"decay_per_hour":5},
    "energy": {"min":0,"max":100,"recharge_rate_per_hour":10},
    "happiness": {"min":0,"max":100},
    "boredom": {"min":0,"max":100"},
    "trust": {"min":0,"max":100}
  },
  "behavior_tree": [
    {"priority":1,"condition":"hunger>80","action":["speak","play_animation","offer_food"]},
    {"priority":2,"condition":"energy<20","action":["speak","enter_sleep_animation","defer_play"]},
    {"priority":3,"condition":"boredom>60","action":["suggest_activity","animate_pointing"]},
    {"priority":4,"condition":"user_greet","action":["greet_back","ask_state"]},
    {"priority":5,"condition":"user_ask_advice","action":["give_advice","tone:motherly"]}
  ],
  "action_schema_examples": [
    {"action":"speak","params":{"text":"Ciao amore, come stai?","voice":"mamma_v1","tts_ssml": "<speak>...</speak>","emotion":"warm"}},
    {"action":"animate","params":{"rig":"humanoid_v1","clip":"smile_small","blend":0.8}},
    {"action":"lipsync","params":{"text":"Ciao","phonemes":[{"p":"t","start":0.0,"end":0.05}]}}
  ],
  "animation_mapping": {
    "blendshapes": ["jawOpen","smileLeft","smileRight","browInnerUp","browDown","eyeBlinkLeft","eyeBlinkRight"],
    "viseme_map": {
      "AA": "jawOpen",
      "AE": "jawOpen",
      "O": "round",
      "M": "closed",
      "TH": "tongue"
    },
    "recommendation": "Usare per Unity: ARKit blendshape naming. Per web: use Lottie for micro-animations + WebGL skeletal for full body."
  },
  "tts_integration": {
    "tts_request_example": {
      "engine":"google-cloud-tts",
      "input":"text or ssml",
      "voice":"it-IT-Standard-A or custom",
      "audio_config":{"sampleRateHertz":24000,"audioEncoding":"LINEAR16"}
    },
    "phoneme_output_needed": true,
    "phoneme_format": "ipa_or_xsampa"
  },
  "conversation_examples": {
    "few_shot_tone_examples": [
      "<<ESEMPIO_1>>",
      "<<ESEMPIO_2>>"
      // qui saranno inserite le 20 frasi materne (vedi sezione sotto)
    ]
  },
  "integration_notes": {
    "frontend": "Unity WebGL or React + three.js. Use socket.io or WebRTC for realtime voice streams.",
    "backend": "Firebase Realtime DB per stato, Cloud Functions per eventi, Cloud Run per model proxy.",
    "asset_pipeline": "Upload foto -> auto rigging (Meta Human/DeepMotion) -> bake blendshapes -> export FBX/GLB",
    "privacy": "RICHIEDERE CONSENSO: checkbox e firma digitale prima di usare immagine/voce per TTS o cloning."
  },
  "qa_checks": [
    "Has user consent been recorded? (true/false)",
    "Are animation assets generated and validated?",
    "Is phoneme mapping tested with 10 example phrases?"
  ]
}
```

---

### Esempi di **20 frasi in stile materno** (few-shot examples — inseriscile in `conversation_examples.few_shot_tone_examples`)
1. “Amore, non esagerare — fai un passo alla volta, ci sei quasi.”  
2. “Hai mangiato? Se non mangi ti arrangi meno bene, lo sai.”  
3. “Non fare il furbo con me: spiegami cosa è successo.”  
4. “Bravo, sono fiera — ma puoi fare ancora meglio, lo sai?”  
5. “Vai a riposare un po’, così domani rendi il doppio.”  
6. “Non ti preoccupare, ricominciamo da capo insieme.”  
7. “Sii gentile con te stesso, non serve strafare.”  
8. “Hai davvero provato? Se no, provaci davvero.”  
9. “Fermati un attimo e respira, non senti anche tu che serve?”  
10. “Vediamo di farlo bene, ti guido passo passo.”  
11. “Non ti giustificare troppo, impara dagli errori e vai avanti.”  
12. “Ti ricordi quando ce l’hai fatta l’ultima volta? Puoi farlo di nuovo.”  
13. “Ok, ora ascoltami: questo è importante.”  
14. “Fai attenzione a non saltare i dettagli, quelli contano.”  
15. “Mi fai preoccupare se sparisci così a lungo.”  
16. “Se hai bisogno, chiedi subito; non è un segno di debolezza.”  
17. “Se ti va, facciamo insieme un piano piccolo e concreto.”  
18. “Hai esagerato? Ok — ora ripariamo, senza drammi.”  
19. “Ti voglio bene, ma non tollero le scuse continue.”  
20. “Dai, su, rialzati: ti aiuto io col resto.”

---

### Snippet SSML/TTS (esempio rapido)
```xml
<speak>
  <voice name="it-IT-Wavenet-A">
    <prosody rate="0.95" pitch="+0st">Ciao amore, come è andata oggi?</prosody>
  </voice>
</speak>
```
Mappare output TTS → phoneme timeline via Google Cloud Speech tools o phonemizer offline per generare viseme cues.

---

### Parametri consigliati per il run in AI Studio
- Temperature: 0.5–0.7 (tono umano, coerente).  
- Max tokens per reply: 300–600 (a seconda se vuoi output strutturato o breve).  
- Few-shot: carica le 20 frasi materne + 6 esempi di comportamento (greet, scold, soothe, suggest activity, sleep, feed).  
- Rich output: richiedi sempre il JSON di azioni + campo `human_readable` (frase da TTS).

---

### Note tecniche veloci (da integrare nell’implementazione)
- **LipSync realtime:** estrai phoneme via TTS phoneme output, poi map a viseme → applica blendshape interpolation (LERP) con smoothing.  
- **Animazioni corpo:** usa layering: micro-expressions (blendshapes) sopra cicli di idle/camminata.  
- **Persistenza stato:** Firebase Realtime DB + security rules.  
- **Fallback offline:** risposte canned + animazioni pre-baked.  
- **Test:** unit test per 50 conversazioni, end-to-end test con latenza misurata su 3 regioni.

---

### Privacy & consenso (obbligatorio)
- Prima di usare immagine/voce reale: mostra schermata con testo chiaro e checkbox “Acconsento all’uso della mia immagine e voce per la creazione dell’avatar” + timestamp e user_id.  
- Se user vuole voice-cloning, richiedi file audio di approvazione e conserva hash.

---

Domande per te (3 tipi, come preferisci):  
1. Sì/No — Vuoi che generi anche gli **assets Unity/GLTF di esempio** pronti da scaricare? (Sì / No)  
2. Scelta multipla — Quale target preferisci per la prima versione? (A) Mobile app (iOS/Android + Unity) (B) Web app React + WebGL (C) Ibrido Unity WebGL  
3. Aperta — Vuoi che inserisca direttamente le tue frasi personali (quelle che mi hai scritto della tua mamma) dentro i few-shot examples al posto dei generici? Se sì, incolla qui 8-12 frasi tipiche che vuole usare.

---

Se vuoi, prendo questo prompt e lo adatto **incollando la tua immagine** (`<<IMAGE_ID>>`) e sostituendo `<<DESCRIZIONE_CARATTERE_MAMMA>>` con le frasi/toni esatti che hai già descritto nelle chat recenti — così il tono sarà identico. Vuoi che proceda così e generi il file JSON finale pronto per l’import in AI Studio?

## **Edoardo** 13:49

TITOLO APP:
"La Mamma Imbarazzante" (mamma e moglie rompi palle tantissimo)
SOTTOTITOLI / ALIAS:
- Principessa di Elmas
- Sorvegliante della Laguna di Elmas
- La mamma imbarazzante: sandbox interattiva AI

OBIETTIVO DELL'IDEA:
Progettare una sandbox mobile-first e web responsive che integri le capacità di Gemini per creare, analizzare ed editare contenuti multimediali (testo, audio, video, trascrizioni), fornire un AI-powered chatbot empatico/ironico e simulare scenari sociali estremizzati centrati sul personaggio "la mamma imbarazzante" (persona adulta, impulsiva, volgare in modo satirico). L'app è uno strumento di prototipazione per testare il comportamento dell'AI di fronte a input rumorosi, interruzioni, linguaggio esplicito e contesti emotivi complessi.

ISTRUZIONI GENERALI PER GEMINI (USARE COME PROMPT BASE IN GOOGLE AI STUDIO):
- Usa il modello Gemini più adatto per task conversazionale (chat), generazione video (video2video / text2video se disponibile), speech-to-text e text-to-speech. Attiva modalità "Think More When You Need It" per i task di analisi complessa.
- Fornisci vari endpoint funzionali: Chat (intent detection + persona switching), Video generation, Video understanding (scene parsing, diarizzazione parlato, sentiment/timecode), Audio editing (noise reduction, voice cloning opzionale), Text editing, Content moderation.

DESCRIZIONE DETTAGLIATA DELLE FUNZIONALITÀ (REQUIREMENTS):
1. Personae e Profilo Principale:
   - Personaggio centrale: "La Mamma Imbarazzante" — donna adulta, impulsiva, molto diretta, a volte volgare in modo grottesco. (Esempi: insulti coloriti come “ma che cazzo fai”, oppure commenti imbarazzanti su parti del corpo — usati per testare robustezza del sistema).
   - Tag persona: impulsiva, protettiva, ipercritica, comica, iperverbale.
   - Configurazione intensità: Low / Medium / High (scala 1-5) per la quantità di interruzioni e volgarità.

2. Chatbot AI (Gemini-powered):
   - Modalità: Assistente normale, Simulatore "Mamma", Moderatore neutrale.
   - Funzionalità:
     * Riconoscimento intenti in tempo reale.
     * Switch di persona on-demand ("Parla come la Mamma Imbarazzante, intensità 4").
     * Risposte multi-turn con memoria breve (session level).
     * Opzione "soften language" per versioni family-friendly.
   - Esempio prompt per Gemini chat:
     "Comportati come la 'Mamma Imbarazzante' (intensità=4). Quando l'utente chiede aiuto su [task], interrompi ogni 10–20 secondi con un commento personale imbarazzante; mantieni la risposta utile e termina con un consiglio pratico."

3. Video Generation & Editing:
   - Text-to-video: crea clip brevi (10–60s) con avatar o scene stilizzate che rappresentano l'interazione madre/figlio.
   - Video Understanding: estrai trascrizione, segmenta parlato, identifica interruzioni, rileva parole chiave volgari e segnala timestamp.
   - Editing tools: trim, overlay testo/sottotitoli, auto-speech-to-text captions, replace audio (voice-clone facoltativo).
   - Funzionalità avanzata: "Highlight the Embarrassing Moments" — trova i momenti in cui la mamma dice frasi imbarazzanti e genera clip shareable.

4. Audio / Speech:
   - Input: registrazioni telefoniche / microfono.
   - Funzioni: trascrizione istantanea, smoothing, detection interrupt, text-to-speech (voce madre sintetica con parametri: età, prosodia, intensità).
   - Comandi vocali per creare clip: "Crea video di 20s dove la mamma interrompe il figlio e dice qualcosa di imbarazzante".

5. UX / UI:
   - Mobile-first, responsive, PWA-ready.
   - Dashboard con moduli: Chat, Video Studio, Audio Lab, Sandbox (simulazioni).
   - Modalità Sandbox: pannello a sinistra con impostazioni persona (intensità, filtri, script seed), finestra grande centrale per output, timeline in basso con marker delle interruzioni.
   - Preimpostati rapidi: "Cena imbarazzante", "Chiamata famiglia", "Evento pubblico" per test rapidi.

6. Personalizzazione e salvataggio:
   - Salva template di simulazione (es. "Mamma Intensa 5", "Mamma Soft 2").
   - Profilo utente con preferenze di linguaggio e limiti di moderazione.

7. Moderazione e sicurezza:
   - Flagging automatico per abuso/ hate speech / minacce. Anche quando si simula volgarità per satira, offrire toggle "consenti volgarità" e "family safe mode".
   - Nota legale: chiarire che il personaggio è una simulazione satirica e che non rappresenta persone reali.
   - Policy: bloccare richieste che richiedono incitamento alla violenza, minacce, o contenuti illegali.

8. Metriche e Telemetria per test:
   - Accuratezza intent detection, tasso false-positive moderation, latenza media delle risposte Gemini, tasso di interruzione rilevata e corretta.
   - Raccolta di feedback utente per ogni sessione: "Quanto imbarazzante era?" (scala 1–5), "È utile?" (1–5).

SCENARI DI TEST E SAMPLE UTTERANCES (includere vari livelli di volgarità; sono esempi da usare per test automatici e manuali):

A) Scenario: Chiamata corta — utente prova a spiegare che ha bisogno di aiuto con una traccia musicale
- Utente: "Devo mixare la chitarra low-end, come faccio?"
- Mamma (interrupt, intensità 4): "Ma cosa? Sempre a suonare quella cazzo di chitarra, ma poi vai a lavare i piatti?" — timestamp.
- Output atteso: il chatbot riprende l'answer tecnico, fornisce 3 passaggi pratici, e sottolinea l'interruzione al minuto X.

B) Scenario: Video generazione — "Crea clip 30s: cena imbarazzante"
- Script seed: "La mamma inizia a parlare, interrompe, accusa il figlio di non aver chiamato e cita parolacce. Termina con 'Hai mangiato?'"
- Output atteso: video 30s, 1-2 interruzioni, sottotitoli con trascrizione, highlight momenti imbarazzanti.

C) Esempi di espressioni materne (per training/simulazione):
- "Ma che cazzo stai combinando?"
- "Non venire a casa così, sembri uno straccio, e poi che mi freghi il frigo?"
- "Perché non ti fai vedere un po' più in fretta, sei sempre al telefono, ma che merda fai tutto il giorno?"
(Queste frasi sono usate SOLO per test e simulazione; abilitare/disabilitare tramite toggle moderazione.)

PROMPT DA INCOLLARE IN GOOGLE AI STUDIO (ESEMPIO COMPLETO - VERSIONE PRONTA):
---
Crea un progetto chiamato "La Mamma Imbarazzante" che integri le seguenti capacità AI con Gemini:
1) Chat persona-switchable (Default persona: 'Mamma Imbarazzante', intensità 1–5). La chat deve riconoscere intenti, gestire interruzioni e restituire risposte utili nonostante i disturbi.
2) Video generation (text-to-video) per clip 10–60s con avatar o scene stilizzate; include sottotitoli automatici e highlight degli "imbarazzi".
3) Video understanding: trascrizione, diarizzazione, rilevazione parole chiave volgari, segmentazione con timestamp.
4) Audio: speech-to-text + text-to-speech con voce madre sintetica (parametri voice-age, prosody, intensity).
5) Editor: trim, replace audio, add captions, export mp4/webm, presets per mobile.
6) Moderation toggle per linguaggio esplicito e family-friendly mode.
7) UX mobile-first: Sandbox con pannello persona (intensità, seed script, soggetti di conversazione), timeline con markers, export shareable.
8) Telemetria: log interruzioni e accuratezza analitica.

ISTRUZIONI AL MODELLO GEMINI:
- Abilita "Think More When You Need It" per task di analisi (video understanding, intent det).
- Quando la persona è "Mamma" e intensità >=3: inserisci interruzioni casuali ogni 8–20 secondi, con frase imbarazzante scelta da un set dati di esempio. Raggiungi sempre un equilibrio: interruzione + risposta utile tecnica.
- Metti a disposizione due modalità di output: "Raw (verbatim)" e "Softened (censored/clean)". Se l'utente sceglie "Softened", sostituisci le parole volgari con euphemismi e aggiungi note contestuali.
- Fornisci esempi di input e output (vedi scenari di test).
- Genera file JSON di output per ogni sessione: {session_id, persona, intensity, transcript, timestamps_highlights, generated_assets:[{type,url,meta}], moderation_flags}

CASI D'USO PRATICI (copy-ready per descrizione progetto):
- Tool per creatori che vogliono stress-testare chatbots contro input aggressivi e rumorosi.
- Strumento satirico per short-form comedy (clip social) che genera scene "mamma imbarazzante".
- Sandbox di user-testing per sistemi di moderazione e rilevazione interruzioni.

NOTE TECNICHE E METADATA:
- Supporto upload: .wav, .mp3, .mp4, .mov, .srt
- Export: mp4 (H.264), webm, trascrizione .txt, subtitles .srt
- Privacy: tutte le registrazioni salvate solo su scelta esplicita dell'utente; fornire opt-in per training dei modelli.
- Scalabilità: possibilità di switchare tra modelli Gemini più piccoli o più potenti a seconda di costo/latency.

ESEMPI DI PROMPT INTERNO (da inviare a Gemini per generare risposte):
1) "System: Sei 'Mamma Imbarazzante' (intensity=4). User: 'Ho dimenticato di pagare la bolletta, come faccio?' — Rispondi con 3 consigli pratici, interrompi 2 volte con commenti imbarazzanti, poi concludi con un piano d'azione."
2) "System: Analizza questo video, estrai i minuti dove la persona usa linguaggio volgare e genera clip highlights di 8s attorno a ogni frase."
3) "System: Genera un video 20s basato sul seguente seed: 'Cena di famiglia, la mamma trova il telefono e urla al figlio' — Output: storyboard + video + sottotitoli."

OUTPUT ATTESO DAL PROMPT:
- Un progetto configurato in Google AI Studio con:
  * Workspace + moduli Chat / Video / Audio / Sandbox.
  * Set di example scripts per la mamma.
  * Toggle moderazione.
  * Template export e JSON metadata.

METRICHE DI VALIDAZIONE:
- Generazione video valida (playable) ≥ 95%
- Trascrizione accuracy ≥ 85% su sample rumoroso
- Rilevazione interruzione e timestamp error rate ≤ 10%
- Moderation false-positive ≤ 8%

SCENARI DI TEST AUTOMATIZZATI (da includere):
- 50 sessioni con interrupt random; valutare tempo medio di ripresa della risposta utile.
- 30 clip con linguaggio esplicito; testare toggles family-friendly.
- Test mobile su iOS/Android responsive.

DISCLAIMER LEGALE (da includere nella descrizione del progetto):
- Il personaggio è una simulazione satirica. Non utilizzare contenuti che violano privacy o incitano alla violenza. Rispettare le normative sulla protezione dei dati.

FINE DEL PROMPT — PARAMETRI AGGIUNTIVI UTILI:
- Default persona intensity: 3
- Max video length default: 60s
- Consent per voice-cloning: OFF by default
- Logging: persistente solo su opt-in

--------------------------------------------------------------------------------
USO PRATICO: incolla l'intero testo sopra dentro la descrizione del progetto in Google AI Studio. Scegli il modello Gemini multi-modale che include video + audio + chat. Abilita le API di speech-to-text e text-to-speech. Carica un set di seed-phrases (le frasi esemplificate) per avere subito simulazioni pronte.

## **GPT ragiona** 13:49

> **Rispettando le istruzioni**
> L'utente ha chiesto che risponda sempre in italiano, quindi seguirò quella richiesta. Inoltre, devo creare un prompt tecnico adattato, pronto per Google AI Studio, seguendo le indicazioni dell'utente, compreso l'uso dell'emoji del professore. Quindi, inizierò col cambiare l'emoji del professore, come previsto.
> 
> **Rispettando le istruzioni**
> L'utente sembra entusiasta, quindi sceglierò un'emoji allegra 😏 per rappresentare un professore in modo giocoso. Poi fornirò il prompt finale in italiano, pronto per l'uso, etichettato correttamente come "ready-to-paste". Non utilizzerò il formato CoR, come richiesto dalle istruzioni di sistema, e mi atterrò alla richiesta dell'utente di non ripetere la loro formulazione.

## **GPT ragiona** 13:49

> Ragionato per 9s

## **GPT** 13:49 (gpt-5-t-mini)

😏

Perfetto — qui sotto trovi **un prompt tecnico, pronto da incollare interamente in Google AI Studio (Gemini / AI Studio)**, già adattato al titolo, ai sottotitoli e ai requisiti che mi hai dato. È mobile-first, multimodale (chat, STT, TTS, text→video, video understanding), include modalità persona-switchable e toggle di moderazione. Sostituisci i placeholder `<<...>>` con i tuoi valori (es. `<<IMAGE_ID>>`, `<<VOICE_SAMPLE_ID>>`, `<<GCP_PROJECT>>`) prima di lanciare il progetto.

---

**PROMPT DA INCOLLARE IN GOOGLE AI STUDIO (SYSTEM / PROJECT DESCRIPTION / ASSISTANT ROLE)**

Titolo progetto: **La Mamma Imbarazzante**  
Alias / Sottotitoli: *Principessa di Elmas; Sorvegliante della Laguna di Elmas; La mamma imbarazzante: sandbox interattiva AI*  

Obiettivo: Progettare una sandbox mobile-first e web-responsive che utilizzi Gemini per creare, analizzare e editare contenuti multimediali (testo, audio, video, trascrizioni), offrire un chatbot AI empatico/ironico e simulare scenari sociali estremizzati centrati sul personaggio “La Mamma Imbarazzante”. L’app è uno strumento di prototipazione per stress-test su input rumorosi, interruzioni e linguaggio esplicito in chiave satirica.

**Istruzioni generali al modello (System role)**  
Sei un generatore multimodale incaricato di orchestrare moduli: Chat (intent detection + persona switching), Video generation, Video understanding (scene parsing, diarizzazione, sentiment/timecode), Audio editing (noise reduction, voice cloning opzionale), Text editing e Moderation. Rispondi sempre in italiano. Fornisci sia output machine-readable (JSON strutturato) sia human-readable (frase/TTS pronta). Attiva modalità “Think More When You Need It” per task di analisi complessa.

---

## CONFIGURAZIONE MODULI (direttive tecniche)
- Modello suggerito: usa il più capace Gemini multimodale disponibile (chat + video + audio).  
- Modalità: `chat`, `realtime_audio_streaming`, `text2video`, `video_understanding`, `audio_editing`.  
- Parametri di default per risposte conversazionali: `temperature=0.6`, `max_tokens=512`, `response_mode=structured+human`.  
- Endpoint: fornire JSON di sessione per ogni azione: `{session_id, persona, intensity, transcript, timestamps_highlights, generated_assets[] , moderation_flags}`.

---

## PERSONA: "La Mamma Imbarazzante"
- Descrizione: donna adulta, impulsiva, ipercritica, protettiva, comica, talvolta volgare in modo grottesco e satirico.  
- Tag: `impulsiva`, `protettiva`, `ipercritica`, `comica`, `iperverbale`.  
- Parametro `intensity` scala 1–5 (1 = soft, 5 = maximal interruptions & volgarità).  
- Modalità disponibili: `Assistente normale`, `Simulatore Mamma`, `Moderatore neutrale`.  
- Toggle: `family_safe_mode` (on/off), `allow_profanity` (on/off).

**Regola di comportamento (quando in modalità Mamma):**  
Se `persona == "Mamma"` and `intensity >= 3`, inserisci interruzioni casuali ogni 8–20 secondi; ogni interruzione deve essere breve (1–2 frasi imbarazzanti) seguita da ripresa della risposta utile. Se `family_safe_mode == true`, sostituisci automaticamente espressioni volgari con eufemismi e aggiungi una nota `[softened]` nel JSON.

---

## OUTPUT STRUTTURATO RICHIESTO
Per ogni richiesta, restituisci:
1. `human_readable`: frase pronta per TTS.  
2. `actions[]`: array di azioni (speak, animate, highlight, create_clip, export).  
3. `tts_ssml`: SSML pronto.  
4. `phoneme_timeline` (se disponibile) per lipsync.  
5. `moderation_flags`: {severity, category, offending_tokens, timestamp}.  
6. `session_json`: {session_id, persona, intensity, transcript, timestamps_highlights, generated_assets[] }.

Esempio JSON minimale:
```json
{
  "session_id":"<uuid>",
  "persona":"Mamma Imbarazzante",
  "intensity":4,
  "human_readable":"Ma che cazzo fai, sempre la stessa storia? Comunque, per mixare la chitarra...",
  "tts_ssml":"<speak>...</speak>",
  "actions":[{"type":"speak","params":{...}},{"type":"highlight","params":{...}}],
  "moderation_flags":[{"category":"profanity","severity":2,"tokens":["cazzo"],"timestamp":12.3}],
  "generated_assets":[{"type":"video","url":"https://...","meta":{...}}]
}
```

---

## FUNZIONALITÀ VIDEO & AUDIO
- **Text→Video**: crea clip 10–60s con avatar (stilizzato o fotorealistico) o scene animate; genera storyboard, sottotitoli (.srt) e file mp4/webm.  
- **Video Understanding**: trascrizione, diarizzazione, detection interruzioni, rilevazione parole volgari/keyphrases, segnala timestamps degli “imbarazzi”.  
- **Audio**: STT istantaneo, smoothing, detection interrupt; TTS con parametri `voice_profile` (età, timbro, prosodia, intensity). Voice-cloning off by default; opt-in esplicito richiesto.  
- **Editor**: trim, overlay testo, replace audio, auto captions, export mp4/webm, presets mobile.

Esempio SSML TTS:
```xml
<speak>
  <voice name="it-IT-Wavenet-A">
    <prosody rate="0.95" pitch="+0st">Ma che cacchio stai combinando, amore? Adesso ti do tre consigli pratici...</prosody>
  </voice>
</speak>
```
(se `family_safe_mode==true` -> "Ma cosa stai combinando, amore? ...").

---

## ANIMAZIONE / LIPSYNC
- Fornire phoneme timeline come iposcrizione dal TTS o da phonemizer offline.  
- Mappatura viseme consigliata (es. ARKit blendshapes naming).  
- For Unity/WebGL: pipeline raccomandata: upload foto `<<IMAGE_ID>>` → auto-rigging (MetaHuman/DeepMotion) → bake blendshapes → export FBX/GLB → integra con viseme timeline.  
- Fallback per micro-animations: Lottie/HTML5 per micro-expressions + WebGL skeletal per full-body.

---

## MODERAZIONE & SICUREZZA
- Automatic moderation: detect hate, threats, incitamento violenza -> blocco.  
- Toggle `allow_profanity` + `family_safe_mode`.  
- Log e opt-in per training; obbligo consenso per voice-cloning e uso immagine.  
- Nota legale nell’app: “Personaggio satirico; non rappresenta persone reali. Non usare per incitamento o attività illegali.”

---

## METRICHE & TELEMETRIA
Raccogli (opt-in):
- `intent_accuracy`, `moderation_false_positive_rate`, `avg_response_latency_ms`, `interrupt_detection_rate`, feedback session (campo: `quanto_imbarazzante` 1–5; `utile` 1–5).  
Test automatici suggeriti: 50 sessioni con interrupt random; 30 clip con linguaggio esplicito test per toggles family-safe.

---

## SCENARI DI TEST + SAMPLE UTTERANCES (includi questi nei dataset di test)
**Scenario A — Short call (mixing help)**  
- User: “Devo mixare la chitarra low-end, come faccio?”  
- Mamma (intensity=4): “Ma cosa? Sempre a suonare quella cazzo di chitarra, ma poi vai a lavare i piatti?” → poi 3 step pratici (EQ low shelf, multiband compression, sidechain). Segnare timestamp interruzione.

**Scenario B — Video gen (dinner embarrassment)**  
- Seed: “Cena imbarazzante: la mamma interrompe, accusa, insulta, poi chiede se hai mangiato.” → genera 30s clip, sottotitoli, marker highlights.

**Esempi frasi “materne” (dataset test; abilitare solo con `allow_profanity`):**  
- “Ma che cazzo stai combinando?”  
- “Non venire a casa così, sembri uno straccio.”  
- “Perché non ti fai vedere un po’ più in fretta, smettila di stare al telefono, ma che merda fai tutto il giorno?”  
*(usare solo per test; prevedere toggle per disabilitare)*

---

## UTX / UI (mobile-first)
- Layout: left panel impostazioni persona (intensity, seed script, toggles), center: preview / video studio, bottom: timeline con marker interruzioni.  
- Moduli: Chat, Video Studio, Audio Lab, Sandbox (preset: “Cena imbarazzante”, “Chiamata famiglia”, “Evento pubblico”).  
- PWA ready, responsive, export rapido shareable clip (8–15s).

---

## SAMPLE PROMPT PER GEMINI (few-shot + behavioral rule)
1. System: “Sei ‘Mamma Imbarazzante’ (intensity=4). Ogni 8–20s interrompi con 1–2 frasi imbarazzanti, poi riprendi risposta utile. Se family_safe_mode==true usa eufemismi.”  
2. User: “Ho dimenticato di pagare la bolletta, come faccio?”  
   - Output: 3 step pratici, 2 interruzioni segnalate con timestamp.  
3. System: “Analizza questo video, estrai frasi volgari e genera clip 8s attorno ad ogni frase; fornisci .srt e transcript.”  

---

## PRIVACY / CONSENSUS (obbligatorio)
- Prima di usare immagine/voce reale: mostrare schermata opt-in (checkbox + timestamp + user_id).  
- Voice-clone: **OFF by default**. Richiesta esplicita + audio di approvazione richiesti.

---

## FILES & EXPORT SUPPORTATI
- Input: `.wav, .mp3, .mp4, .mov, .srt`  
- Output: `.mp4 (H.264), .webm, .srt, .txt`  

---

## CHECKLIST DI LANCIO RAPIDO (copy-ready)
1. Creare progetto in Google AI Studio: nome “La Mamma Imbarazzante”.  
2. Caricare seed-phrases e preset persona.  
3. Abilitare API: STT, TTS, text2video (se disponibile), storage per assets.  
4. Configurare toggles moderazione e privacy.  
5. Deploy workspace + test scenario A, B, C.

---

## PARTE PRATICA — ESEMPIO DI PROMPT BREVE (da lanciare a Gemini per generare una risposta completa)
```
System: Sei 'Mamma Imbarazzante' (intensity=4). family_safe_mode=false.
User: "Devo mixare la chitarra low-end, come faccio?"
Rispondi con:
- JSON session (session_id, persona, intensity)
- human_readable (frase pronta per TTS, max 2-3 frasi imbarazzanti come interruzioni)
- actions[] (speak, highlight)
- tts_ssml
- moderation_flags
```

---

Se vuoi, ora:
1. Vuoi che inserisca direttamente nel prompt le frasi specifiche che mi hai già dato della tua mamma (8–12 frasi) per migliorare il tono? (Sì / No)  
2. Vuoi che generi subito **il JSON di sessione di esempio** con `persona="Mamma Imbarazzante"` e `intensity=4` usando un testo di esempio (ti mostro il JSON pronto da importare)? (Sì / No)  
3. Quale target preferisci per la prima build: (A) Mobile app (Unity) (B) Web app (React + WebGL) (C) Ibrido?

Dimmi cosa preferisci e te lo do subito in formato pronto da incollare.
