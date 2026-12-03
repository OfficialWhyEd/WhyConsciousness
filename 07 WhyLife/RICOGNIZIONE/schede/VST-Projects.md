# VST-Projects
Stato: IMPLEMENTATO MA NON VERIFICATO (come copia) — prova: cartella gia vista come vecchia copia Mac di WhyCremisi, senza sorgenti. Niente test lanciati.

1. Identita: NON e una raccolta di plugin. E un contenitore con UN solo progetto dentro: WhyCremisi, una copia vecchia (aprile-maggio 2026) arrivata dal Mac. [visto]

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\Dev\VST-Projects. Una sola sottocartella: WhyCremisi. File in radice del progetto con date 18/10/2026 (data di copia). [visto]
- Le cartelle src, Tools, Research, third_party, WhyCremisi-Design e docs sono VUOTE (docs ha un solo file chiamato "#", 89 KB). Il codice C++ non c'e. [visto]
- C'e una cartella .git ma senza oggetti: non e leggibile con git (git log fallisce). Si vedono solo config, HEAD, packed-refs e COMMIT_EDITMSG. Remote: github.com/OfficialWhyEd/WhyCremisi. Rami remoti: master, aura, heartbroken. Ultimo messaggio di commit: "polish: Apple-level hero rewrite + impeccable pass" (lavoro sul sito). [visto]
- Compilato: build e build-rel contengono solo CMakeCache, Makefile e un helper vst3 (860 KB e 204 KB). Nessun file .vst3 o .component. Quindi nessun plugin compilato utilizzabile. [visto]
- Documenti: README (30 KB), STATUS, WORKFLOW, PHILOSOPHY, 10 file in Documentazione, 3 immagini in assets, 2 test Python (mock Ableton OSC, bridge WebSocket). [visto]
- Altre copie: E:\Dev\WhyCremisi (principale, 273 commit, vedi scheda WhyCremisi), E:\Dev\WhyCremisi-prova, E:\Dev\WhyCremisi-backup, backup E:\BACKUP\...\Dev\WhyCremisi. [dalla scheda WhyCremisi, non riaperte]
- Ultima modifica: file 18/10/2026 (copia). Il contenuto STATUS.md dice ultimo aggiornamento 09/05/2026. [visto]

3. Perche e nato [dichiarato nel README/STATUS]: un plugin VST3 sul master con un'AI che controlla la DAW. Lavoro fatto con Carlo ("Edo" e "Carlo" nel CMake e in PENDING_TODO) e due agenti chiamati Aura e Heartbroken. [visto nei file, ruoli dichiarati]

4. Problema che risolve: vedi WhyCremisi. Produttore che vuole comandare la DAW e i plugin con una chat.

5. Funzioni reali [visto nei documenti, il codice qui non c'e]
- STATUS.md dichiara: build JUCE 8.0.12 pulita su macOS 12.6.3 il 09/05 (VST3 e Standalone), fix header Anthropic, parser JSON con nlohmann, fix OSC. [dichiarato]
- README: 14 test, provider AI (Ollama, Groq, Gemini, Claude, OpenAI, OpenRouter). [dichiarato]
- Nessuna funzione verificabile in questa cartella.

6. Componenti e tecnologie: C++17, JUCE (CMake, JUCE_ROOT da variabile o percorsi di 3 persone), React in WebView, OSC/WebSocket, Python per i test. Framework: JUCE soltanto. iPlug2 e nih-plug non compaiono. [visto in CMakeLists]

7. Test e risultati: test non lanciati. Servono Python, Ableton e un OSC attivo, e mancano i sorgenti. I due test Python esistono ma non li ho aperti.

8. Cosa funziona / cosa no: come copia, niente gira. Come archivio di documenti (analisi mercato, specifiche, roadmap, brainstorming) e utile. Il lavoro vero sta in E:\Dev\WhyCremisi.

9. Maturita: 1 su 5 come cartella. Il progetto WhyCremisi e piu avanti, ma qui e una copia vuota di codice.

10. Competenze che dimostra: pianificazione di un plugin, documentazione di mercato e specifiche, protocollo JSON, lavoro in squadra a piu mani.

11. Personalizzabile per altri: no, e una copia. Si lavora su WhyCremisi.

12. Settori: musica, produzione audio.

13. Problemi aziendali: vedi WhyCremisi.

14. Lavoro mancante: niente da fare su questa cartella. Raccomandazione [ipotesi]: non usarla come fonte, tenerla solo come archivio dei documenti del 2026-04/05. Confrontare con E:\Dev\WhyCremisi i file di Documentazione se si vuole recuperare qualcosa che manca.

15. Potenziale commerciale: nessuno per questa copia. Il potenziale e di WhyCremisi [ipotesi].

16. Assistenza: nessuna su questa copia.

Parentele
- VST-Projects e un ANTENATO / DOPPIONE VECCHIO di WhyCremisi: stesso progetto, stesso remote GitHub, stesso README, solo piu vecchio e senza sorgenti. Il vero WhyCremisi ha 273 commit al 22/10/2026 e 113 file di sorgente. [visto lato Mac, dichiarato lato principale]
- VST-PlugIn-Ai (backup Windows, Desktop): sulla copia in E:\05 BACKUP\Backup\Whyed\Desktop\VST-PlugIn-Ai c'e solo una cartella .git, nessun file visibile. Esiste anche "VST-PlugIn-Ai - Copia (2)" uguale, e altre due in ARCHIVIO-UNICO. Non contiene sorgenti leggibili senza ripristino git. [visto]. Non posso dire se sia un altro antenato: [ipotesi] il nome fa pensare a una versione precedente dello stesso plugin, da confermare leggendo la storia git (non fatto, sola lettura).
- GitHub (gh repo list, filtro vst/plugin): OfficialWhyEd/WhyCremisi (pubblico, ultimo push 22/10/2026) e OfficialWhyEd/wavescheck (assistente AI per 233 plugin Waves, non un plugin). Nessun altro repo VST. [visto]
- Memorie con VST-Projects o VST-PlugIn nel testo: pc-piano-riordino.md, project_openclaw whycremisi.md, project_whycremisi.md, whycremisi-vst.md. [visto, solo nomi]

Licenze JUCE (per vendere)
- JUCE 8 e doppia licenza: AGPLv3 o commerciale. NOTICE e README dichiarano MIT per il codice WhyCremisi, ma questo non basta se si usa JUCE. Per vendere un plugin chiuso serve una licenza JUCE commerciale (Indie fino a una soglia di ricavi, poi Pro). Altrimenti si deve rilasciare il codice come AGPL. [dichiarato da conoscenza generale, da ricontrollare sul sito JUCE per le soglie attuali]
- Con GPL/AGPL serve anche attenzione al formato VST3 (SDK Steinberg ora MIT, [ipotesi da verificare]).

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhySpidey (esempio), elenco file della cartella, STATUS.md (prime righe), README.md (prime 40 righe), CMakeLists (righe JUCE), NOTICE, PENDING_TODO (25 righe), .git config, packed-refs, COMMIT_EDITMSG, scheda WhyCremisi (30 righe), elenco backup VST-PlugIn-Ai, gh repo list, grep memorie (solo nomi).
Fonti non accessibili: sorgenti (assenti), storia git (oggetti mancanti), contenuto di VST-PlugIn-Ai oltre .git, Documentazione oltre i nomi, test Python non aperti.
Licenze e dipendenze: MIT dichiarata, JUCE (AGPL o commerciale), nlohmann json.
Relazioni con altri progetti Why: e WhyCremisi, in copia vecchia. Nessuna relazione con altri plugin.
