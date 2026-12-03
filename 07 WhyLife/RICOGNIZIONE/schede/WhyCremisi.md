# WhyCremisi
Stato: IMPLEMENTATO MA NON VERIFICATO (nel DAW) — prova: 3324 controlli, 0 falliti, lanciati da me il 17/11/2026 sul test gia compilato (build-t2, 22/10). Ma e provato dal vivo solo il volume traccia in Ableton Live 11. Reaper, Linux, Mac e Ableton 12 non provati.

1. Identita: plugin VST3 (C++ con JUCE 8, interfaccia React in WebView) da mettere sul master. Dentro c'e una chat AI che comanda la DAW (play, tracce, volumi, parametri dei plugin) e si ricorda le cose. Ableton per primo, Reaper secondo. In piu e previsto un sito con una DAW nel browser. [dichiarato, README e memoria]

2. Dove sta
- PC principale: E:\Dev\WhyCremisi. 3,2 GB con le build (tutte le cartelle build-*, node_modules). Sorgenti C++: 113 file .cpp/.h, circa 24.750 righe in src\ [visto]. Ramo corrente feat/conferma-reale-comandi-daw. 273 commit, primo 09/04/2026, ultimo 22/10/2026 19:18 ("Avvio parte 5"). Nessun commit dopo il 22/10 [visto]. Working tree con 37 voci non tracciate o modificate: quasi tutte cartelle di ricerca e design in Documentazione\ e una modifica a webview-ui\src\components\onboarding\catalog.js. Git su quella cartella dice "dubious ownership": l'ho letto con un -c temporaneo, senza toccare la configurazione.
- Il ramo feat/ e 54 commit avanti a master. master e fermo al 04/08/2026 [visto]. Non e stato unito.
- GitHub: OfficialWhyEd/WhyCremisi, pubblico, ultimo push 22/10/2026 20:51 [visto, gh]. Dichiara licenza MIT nel README.
- E:\Dev\WhyCremisi-prova (1,3 GB, 37 voci in radice): copia di lavoro con piu cose. Ultimo commit 22/10 22:51 ("Gemini con riserve collegate..."), file fino all 11/11. Ha LISTA-INFINITA.md, OBIETTIVI-VERI.md, MANUALE-OPERATIVO.md e log di test. Il suo test-ultima.log (8/11) dice 4225 controlli, 0 falliti, piu del principale. E la copia dove ha lavorato DeepSeek/OpenCode [ipotesi, dai nomi dei file].
- E:\Dev\WhyCremisi-backup (3,3 MB): non e una copia del progetto. Sono patch (fase1, fase2, FL, Reaper, porta MIDI) e un device_WhyCremisi-08-11.py, tutti dell 8/11/2026. Lavoro per FL Studio e Reaper, non applicato al principale [visto, solo elenco].
- E:\Dev\WhyCremisi-per-Carlo.bundle (79 MB, 22/10 16:09): bundle git per dare il progetto a Carlo. Non aperto.
- Backup vecchio Windows: E:\05 BACKUP\BACKUP WHYED da C\Dev\WhyCremisi, fermo al 15/10/2026 (cartella), CMakeLists del 04/08, sorgenti piu piccoli (senza mcp, memory, music, samples, skills). Non e piu recente del principale. Dimensione non misurata (il calcolo e troppo lento).
- Mac: non controllato.

3. Perche e nato [dichiarato]: avere un assistente che sta dentro la DAW e agisce, non solo consiglia. Whyed (15/10 e 22/10) vuole che faccia tutto quello che promette il README, extra compresi, e che sia "per tutti, in ogni DAW, senza installare nulla" (OBIETTIVI-VERI.md in WhyCremisi-prova).

4. Problema che risolve: il produttore musicale deve fare a mano mix, volumi, parametri e ricerca di sample. Qui lo chiede in chat e il plugin agisce, con conferma letta dalla DAW. [dichiarato]

5. Funzioni reali [visto nel codice, non tutte provate]
- Chat con modelli: Ollama, Groq, Gemini, Claude, ChatGPT, OpenAI, OpenRouter; catena di riserva (ChainProvider). Commit del 22/10: tutti ricevono gli strumenti DAW.
- Strumenti registrati in OscBridge.cpp (circa 37 nomi): daw.transport (play, stop, record, tempo), daw.track (volume, pan, mute, solo), daw.plugin (setParam, bypass), daw.marker, device.list/params/setParam/dictionary (solo Ableton), dsp.* (bypass, compressore, limiter, stato), mix.analyze, mix.levels, mix.snapshot save/recall, music.compose (note), beat.create, samples.scan/search, memory.*, skill.*, mcp.call/list, ableton.setup, ui.showPanels.
- Conferma reale: gli strumenti daw.* passano da dispatchDawCommand. L esito e "confirmed" solo se Live, riletto dopo il comando, da il valore atteso; altrimenti "mismatch", "submitted", "rejected". Punto di ripristino e annulla per ogni comando confermato (OscBridge.cpp, circa righe 3547-3640 e 4340-4400).
- Ableton: ricezione OSC, installazione di AbletonOSC (da casella spuntata). Reaper: script che aggiunge la superficie OSC a reaper.ini (con backup). Mackie e McuProtocol presenti.
- DSP interno (EQ, compressore, limiter, analizzatore): parte in bypass per non alterare il master.
- Accesso account (Supabase, email e Google), installer Windows 0.2.0 (WhyCremisi-Setup-0.2.0.exe, 22/10), pacchetto Linux, aggiornamenti firmati Ed25519 (spenti senza chiave pubblica compilata) [dichiarato in AVVIO-PARTE-5.md, installer esiste in build-installer\out].
- Memoria (agent\, memory\), skill, client MCP, compositore di note, libreria sample.

6. Componenti e tecnologie: C++17, JUCE 8 (plugin, WebView2), nlohmann json, CMake, React + Vite (webview-ui\), OSC/WebSocket, TweetNaCl per le firme, Python (mock server, test con pedalboard), Supabase per l account.

7. Test e risultati
- [lanciato da me, 17/11/2026] build-t2\WhyCremisiTests_artefacts\Release\WhyCremisiTests.exe, timeout 60 s: "3324 controlli, 0 falliti". Il file e del 22/10. Coincide con AVVIO-PARTE-5.md. Non l ho ricompilato.
- [visto] il test e unitario con server finti: non prova Ableton ne Reaper veri. Puo aver scritto file temporanei suoi.
- [dichiarato, STATUS.md 1/8] prove con audio vero via pedalboard: con bypass delta 0,00 dB, nessun NaN. Questo ha trovato un compressore attivo per errore.
- [dichiarato, TEST-CARLO-REAPER-LINUX.md] Provato: Live 11 su Windows (volume tracce confermato dai fader); installer Windows e script Reaper su copie di reaper.ini. NON provato: Reaper dal vivo, Linux dal vivo, aggiornamento contro release vera.
- [dichiarato, README] badge "2856 checks": vecchio, non allineato.
- Altre build: plugin VST3 compilato esiste in build-t2 (22/10 16:45, 5,7 MB) e build-20261010 (10/10). Non l ho caricato in nessuna DAW.

8. Cosa funziona / cosa no
Smentita della memoria whycremisi-quadro-reale (04/08): "12 tool su 17 non fanno nulla" era vero ad agosto, non lo e piu sul codice di oggi. Gli strumenti daw.* ora chiamano dispatchDawCommand e riportano "confirmed" solo con rilettura di Live; i commit 10/10 e 22/10 lo correggono [visto]. Non e pero provato che tutti i comandi arrivino in una DAW vera: la prova dal vivo dichiarata e solo il volume traccia su Live 11.
Resta aperto:
- Controllo dei plugin di terze parti: AudioPluginFormatManager e KnownPluginList non compaiono in src\ [visto, grep]. La promessa centrale del README (ogni parametro di ogni plugin) c e solo per i device di Ableton via OSC, non per VST generici.
- Conferma solo per Live. Per Reaper e altre DAW lo stato resta "non confermato".
- Il finto spettro con Math.sin(Date.now()) esiste ancora in webview-ui\src\App.jsx (circa riga 1896), a plugin scollegato.
- Memoria 2 livelli su 5 [dichiarato audit, non rifatto].
- Sito: esiste solo una landing GitHub Pages (link nel README) e 8 schede di ricerca (Documentazione\SITO-RICERCA-22-10). Nessun codice di DAW nel browser trovato.
- Design nuovo (Awwwards, reattivo alla musica): solo documenti, non realizzato.
- Prova in un DAW su Windows: in TODO.md ancora aperta.
- master non unito, 54 commit solo sul ramo di lavoro. Il ramo ha pero lo stesso repo remoto.

9. Maturita: 3/5. Il codice e grosso e in parte serio (conferma reale, ripristino, installer, firma aggiornamenti, 3324 test). Ma e mai stato usato da una persona vera in un DAW oltre al volume su Live 11, la promessa centrale (plugin di terzi) manca, e il design nuovo non c e.

10. Competenze che dimostra: C++ e JUCE, plugin audio VST3, protocolli OSC/WebSocket, integrazione con piu LLM e tool calling, UI React in WebView, installer e aggiornamenti firmati, test automatici, onesta nella misura (ha trovato e tolto il compressore che alterava il master, e i "successi" finti), ricerca di mercato e licenze.

11. Personalizzabile per altri: si, in parte. Le skill, il dizionario dei device e i modelli sono configurabili. Per un cliente serve un pacchetto per una DAW sola, in italiano e inglese. [ipotesi]

12. Settori dove serve: produttori musicali, studi di registrazione, insegnanti di produzione, label. [ipotesi]

13. Problemi aziendali che risolve: tempo perso in mix ripetitivi, formazione di chi inizia, assistenza dentro il programma invece che su YouTube. [ipotesi]

14. Lavoro mancante prima di un cliente
- Provare dal vivo, con un log: Ableton 12, Reaper, almeno 10 comandi per DAW. Poi un test con una persona vera (Carlo ha la guida).
- Controllo dei VST di terzi (scansione plugin) o dire chiaramente che non c e.
- Firma del codice Windows (SmartScreen), chiave pubblica per gli aggiornamenti, release beta pubblicata.
- Unire master e il ramo, portare in un unico posto cio che sta in WhyCremisi-prova e nelle patch del 8/11 (FL, Reaper), spegnere il finto spettro.
- Mac (AU): non verificato.
- Decidere chi paga i modelli e come: costi per utente (WhyMicroeconomy).
- Il sito con la DAW nel browser e tutto da costruire.

15. Potenziale commerciale: medio [ipotesi]. Idea forte e attuale (SINTESI: nessuno ha l auto-discovery completa), ma il mercato ha gia ableton-mcp e simili, il lavoro mancante e tanto, e il 17/11 Whyed ha messo il progetto in pausa per vendere servizi piu rapidi (memoria feedback-whycremisi-pausa-vendere-subito-17-11). Prezzi ipotizzati nei documenti (Plus 12 dollari, Studio 29) non verificati.

16. Assistenza e manutenzione possibili: aggiornare le liste dei modelli (cambiano di continuo), mantenere gli script di collegamento a ogni nuova versione di Live e Reaper, compatibilita con JUCE e WebView2, supporto di installazione. [ipotesi]

Fonti lette: ISTRUZIONI-SCHEDA.md; schede WhyObliter.md; memorie whycremisi-quadro-reale.md (letta per intero), whycremisi-obiettivo-tutto-il-readme.md, feedback-whycremisi-pausa-vendere-subito-17-11.md (prime righe); E:\Lavori\RICERCA-WHYCREMISI\SINTESI.md (solo l inizio, 1500 caratteri); in E:\Dev\WhyCremisi: AVVIO-PARTE-5.md, VERSION, README.md (prime 40 righe), TEST-CARLO-REAPER-LINUX.md (prime 30), Documentazione\STATUS.md (prime 60), COLLAUDO.md (prime 50), TODO.md (prime 30), PIANO-VERO-2026-10-21.md (prime 40), elenchi di cartelle, git log e stato (con -c temporaneo), parti di src\bridge\OscBridge.cpp (grep e righe 3540-3560, 4340-4395), grep di AudioPluginFormatManager e Math.sin; in WhyCremisi-prova: OBIETTIVI-VERI.md, LISTA-INFINITA.md (inizio), tail di test-ultima.log; elenchi di WhyCremisi-backup e del backup E:\05; gh repo view e api (commit, pages, release, licenza).
Fonti non lette o non accessibili: le 24 schede della ricerca, ROADMAP.md, ARCHITECTURE.md, AUDIT.md (solo conosciuto dalla memoria), il resto di OscBridge.cpp (circa 5000 righe), webview-ui\src quasi tutto, il bundle per Carlo, le patch del backup, Mac, la landing GitHub Pages (non aperta), la lista dei tool effettivamente esposti ai modelli (ho contato i nomi nel codice, non ToolRegistry per intero), dimensione del backup E:\05. Non ho caricato il VST3 in nessuna DAW. Il risultato di gh pages e release non e stato letto nei dettagli.
Licenze e dipendenze: MIT dichiarata nel README (nessun file LICENSE letto), NOTICE presente. JUCE 8 (licenza JUCE da verificare per il prodotto chiuso), nlohmann json, TweetNaCl, React, Supabase. Regola dichiarata: niente GPL, AGPL, CC-NC dentro il plugin. Il repo contiene credenziali? Nessuna vista. Dei file in E:\Chiavi non ho letto nulla.
Relazioni: WhyMixy (tool da portare dentro, prefisso Why), WhyLocalLM e WhyObliter (modelli locali e misure, "rimasti" in AVVIO-PARTE-5), WhyCode, WhyResearch (ricerche in Documentazione), WhyMicroeconomy e WhyMacroeconomy (prezzi, mercato), Carlo (collaboratore per test Reaper/Linux), DeepSeek/OpenCode (hanno lavorato nella copia -prova).
