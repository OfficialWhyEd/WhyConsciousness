# WhyJarv
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: il codice c'e (server.py da 164 KB, 5 file di test, un build report del 01/06/2026 con "BUILD OK"), ma pytest non e installato e le funzioni vere (Mac, microfono, API) non si possono provare qui. Test NON lanciati.

1. Identita: assistente vocale personale per Mac. Fa partire insieme Groq LLaMA 70B e Gemini Flash, vince chi risponde prima. Per le azioni vere usa il Claude Code CLI. [dichiarato nel README, confermato in parte dal codice]

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyJarv [visto]. 133 file totali, 8,2 MB (con .venv e .git). Il brief diceva 86 file e 2,4 MB: contava senza venv. Date dei file 18-19/10 (data di copia, non di lavoro).
- Git locale: ROTTO. `git log` da errore "Could not read 317452e..." e "Failed to traverse parents". Oggetti mancanti nella copia [visto]. Origin: github.com/OfficialWhyEd/WhyJarv.
- git status: 26 voci. Cancellati rispetto all'ultimo commit: intera cartella frontend\ (React, Three.js, orb), docs\ (landing, piani, spec) e logo [visto]. Modificati: binari WhyJarv.app, JarvisOverlay, helpers, start.sh. Quindi la copia locale ha MENO della repo pubblica (manca tutto il frontend) [visto].
- GitHub OfficialWhyEd/WhyJarv: PUBBLICA, Python, ultimo push 07/06/2026 18:41 UTC, ultimo commit "unique hero visual, race UI" [visto con gh]. Homepage https://officialwhyed.github.io/WhyJarv. Contiene frontend, docs, .env.example. Licenza risultata "Other" (vedi sotto).
- Altre copie: nessuna in E:\Dev, nessuna nel backup E:\05 BACKUP\BACKUP WHYED da C\Dev [visto, ls con grep].
- Memorie: project_whyjarv.md (stato del 03/06/2026), github-officialwhyed.md, cervello-mac-analisi.md, feedback_progetti_preview_non_testati.md.

3. Perche e nato [dichiarato, memoria e CLAUDE.md]: avere un Jarvis personale sempre attivo sul Mac, senza browser, risposta sotto 300 ms, sveglia con due battiti di mani o parola. CLAUDE.md locale dice: "Fork di ethanplusai/jarvis, completamente riscritto". LICENSE (MIT, letta in pubblico) porta "Copyright (c) 2026 Ethan Rogers" e il titolo "JARVIS Voice AI Assistant". Quindi e un derivato di un progetto di altri [visto].

4. Problema che risolve: nessuno aziendale. E un assistente personale con latenza bassa. L'idea riusabile e la "gara" tra due modelli per ridurre l'attesa.

5. Funzioni reali [visto nei file, non eseguite]
- server.py FastAPI su porta 8340 con WebSocket; generate_response usa Gemini, Groq, fallback Claude CLI [BUILD_REPORT e memoria].
- voice_native.py (24 KB): PyAudio, Groq Whisper, voce macOS `say -v Alice`, doppio battito di mani.
- actions.py: AppleScript (con funzione di escape contro injection, testata da test_applescript_escape.py).
- Accesso a Calendario, Mail, Note, schermo, browser (Playwright): file calendar_access, mail_access, notes_access, screen, browser.
- Memoria SQLite con TF-IDF (memory_store.py, memory.py). Presenti data\atomic_memory.db e jarvis.db (ignorati da git, dati personali non aperti).
- planner.py (29 KB), learning, evolution, ab_testing, qa, suggestions, monitor, tracking, 6 template di prompt YAML.
- menu_bar.py (rumps), WhyJarv.app e JarvisOverlay (binari Mac).
- Frontend Three.js: NON presente in locale, solo in GitHub.

6. Componenti: Python 3.14 (venv Mac), FastAPI, uvicorn, websockets, Playwright, PyYAML, google-genai, PyAudio, rumps, Swift per helper e overlay. Modelli: Groq llama-3.3-70b, Gemini Flash, Whisper su Groq, Claude CLI. ElevenLabs citato in .env (voce, uso non verificato).

7. Test e risultati
- 5 file di test, 846 righe: applescript_escape, browser_integration, classifier, e2e_pipeline, feedback_loop [visto].
- .pytest_cache\lastfailed e `{}`: l'ultima corsa su Mac non aveva fallimenti [visto, ma senza data ne numeri].
- Io: python di sistema ha fastapi, uvicorn, pydantic, playwright, yaml. pytest assente. Non installato, test NON lanciati.
- test_classifier.py dichiara di richiedere ANTHROPIC_API_KEY e chiamare l'API, ma BUILD_REPORT dice che anthropic e stato rimosso: incoerenza, test forse vecchio.

8. Cosa funziona / cosa no
- Dichiarato funzionante (memoria 03/06): server, race Groq e Gemini, pipeline vocale nativa, chat live SSE.
- Problema aperto dichiarato: icona Dock con logo Python invece di WJ, probabile soluzione py2app.
- Il brief dice "sotto 300 ms" e il README "247 ms": numeri dichiarati, nessuna misura trovata.
- Funziona solo su macOS (AppleScript, say, rumps). Su Windows non gira.

9. Maturita: 2 su 5. Tanto codice e un prodotto ampio, ma git locale corrotto, frontend mancante in locale, test non provati da me, ultimo lavoro dichiarato a inizio giugno, solo Mac. Il README e curato, la repo e pubblica con landing.

10. Competenze che dimostra: orchestrazione di piu LLM in parallelo, pipeline vocale (STT, LLM, TTS), automazione macOS, memoria locale con ricerca TF-IDF, FastAPI, Swift di base, packaging di app Mac, comunicazione di prodotto (README, landing).

11. Personalizzabile per altri: in teoria si, cambiando nome, voce, parole di attivazione e azioni. Ma e pensato per un Mac e un utente. Prima serve verificare la licenza e il fork.

12. Settori: assistenti personali, produttivita, accessibilita (uso a mani libere) [ipotesi].

13. Problemi aziendali: poco diretto. Al massimo demo di assistente vocale a bassa latenza. Per aziende servirebbe riscriverlo piu generico [ipotesi].

14. Lavoro mancante prima di un cliente
- LICENZA E ORIGINE: e un fork di ethanplusai/jarvis con LICENSE a nome Ethan Rogers. Va chiarito cosa e riscritto e cosa no, e rispettare la MIT (mantenere la nota). GitHub la mostra come "Other". Rischio se venduto come proprio.
- CHIAVI: file .env locale con 5 variabili (Gemini, Groq, ElevenLabs, nome utente): presente chiave in .env. NON tracciato in git e in .gitignore, e in pubblico c'e solo .env.example [visto]. Va solo controllato che la cronologia pubblica non le abbia mai contenute (non verificato) e nel dubbio ruotarle.
- Dati personali: README pubblico con link Instagram e Discord personali; memoria dice USER_NAME con nome reale. data\*.db locali con conversazioni, non pubblici.
- Riparare git: o riclonare dalla pubblica (non l'ho fatto) e riapplicare le modifiche locali sul .app e start.sh.
- Provare davvero su Mac: misura di latenza, test, correzione icona Dock.
- Rimuovere o aggiornare test_classifier (dipende da Anthropic, ormai tolto).
- Portabilita: Windows/Linux non supportati.

15. Potenziale commerciale: basso come prodotto, medio come vetrina di competenze (race di modelli, voce, automazione) [ipotesi]. Niente prezzi.

16. Assistenza e manutenzione possibili: rotazione chiavi, cambi dei modelli Groq e Gemini quando spariscono, permessi macOS (TCC) che cambiano, aggiornamenti Python, correzione bug vocali, backup della memoria SQLite.

Fonti lette: ISTRUZIONI-SCHEDA.md, schede WhyChat e WhyAlexa (30 righe), README (prime 100 righe), BUILD_REPORT.md, BUILD_STATUS.txt, .gitignore, .env (solo nomi variabili), requirements.txt, intestazioni di test_classifier e test_applescript_escape, .pytest_cache, CLAUDE.md e CONTRIBUTING (grep), elenco file, git status e remote, gh repo view, gh api commits e contents, LICENSE pubblica (prime 5 righe), project_whyjarv.md (60 righe), grep nelle memorie.
Fonti non accessibili o non aperte: git log locale (oggetti mancanti), sito live e landing, frontend (assente in locale, non clonato da GitHub), DESIGN.md, server.py e gli altri sorgenti oltre l'elenco, i due database SQLite, WhyJarv.app e binari, backup (solo grep sul nome), test eseguiti (pytest assente).
Licenze e dipendenze: MIT a nome Ethan Rogers (dal progetto originale). Dipendenze Python elencate in requirements.txt, in parte gia sul PC; google-genai, PyAudio, rumps non verificati.
Relazioni con altri progetti Why: NON e antenato di WhyAlexa (che e Windows, Claude Haiku e Edge TTS), ma e un parente concettuale e di una generazione precedente: stesso schema (microfono, Groq Whisper, parola di attivazione, anima in MD, "jarvis" tra le parole di attivazione di WhyAlexa). WhyAlexa nasce a novembre su PC e riprende l'idea per Windows. Con WhyChat condivide la coppia Groq e Gemini con fallback, ma e una cosa diversa (chat web contro assistente vocale desktop). Non e un doppione: e l'assistente vocale per Mac, WhyAlexa e quello per PC.
