# WhyJapan
Stato: FATTO VERIFICATO (come MVP testuale locale) — prova: 7 test backend passati da me il 17/11/2026 su una copia in scratchpad (4,6 s). Voce, microfono e pronuncia NON verificati.

1. Identita: app locale per studiare il giapponese. Chat col tutor (Gemma 12B locale), lezioni, schede FSRS, errori ed export. [visto nel codice, dichiarato nel README]

2. Dove sta
- E:\Dev\WhyJapan: 2,2 MB senza node_modules e .venv. Git locale, 2 commit: 12/10 (audit e MVP modulare) e 13/10 "Implement local WhyJapan desktop app with persistent chat and FSRS". Working tree pulito [visto].
- Remote git: nessuno. Su GitHub (gh repo list) nessun repo con "japan" [visto]. Il NOTICE dice "nessun repository pubblico".
- C:/Users/[utente]\whyjapan-backend-stage: backend.py 194 righe (app.py), providers.py, store.py, data 12/10 [visto].
- Mac e backup vecchio: non cercati.

3. Perche e nato: lavoro 596 in lista. Studiare giapponese con conversazione vera. In memoria compare il sogno Giappone/Perth (progetto-ricerca-lavoro-sogni-indipendenza) [dichiarato in memoria, letta solo la riga d indice]. Quindi forse uso personale.

4. Problema: praticare il giapponese parlando con un tutor, tutto in locale, senza costi cloud.

5. Funzioni reali [visto]
- Backend FastAPI, SQLite, sessione con cookie e CSRF.
- Conversazione testuale, cronologia salvata, lezione iniziale, schede con scheduling FSRS, profilo, errori, export.
- Frontend TypeScript/Vite gia compilato (dist).
- Dichiarato non fatto nel README: microfono reale, ASR giapponese, voce giapponese, pronuncia, iPad/LAN, cancellazione dati, percorso N5-N1.

6. Tecnologie: Python 3.12, FastAPI, uvicorn, httpx, py-fsrs, faster-whisper, PyAV, SQLite, TypeScript, Vite. LLM: Gemma4 12B via llama.cpp CPU, porta 1235.

7. Test
- Eseguiti da me su copia: 7 su 7 OK, 4,6 s (copia in scratchpad, venv del progetto, nessuna installazione).
- Report dichiarati in 02-VERIFICHE/05-CONSEGNA.md (13/10): LLM 4,6 token/s, 7,6 GB RAM con --no-repack, ASR su audio italiano sintetico 2 s per 6 s. Letti, non rifatti.

8. Funziona / no
- Funziona (dichiarato e test): chat testuale locale, persistenza, FSRS.
- Non c e: voce giapponese, microfono provato, pronuncia, accesso da iPad.
- Rischio d uso: 4,6 token/s su CPU, lento per una conversazione naturale. Il README stesso non promette tempo reale.
- Nota qualita: il modello ha tradotto male "yoroshiku" nel campione (dichiarato).

9. Maturita: 2 su 5. Codice ordinato e testato, documentazione onesta, ma e un MVP solo testo, usato da una persona su un PC.

10. Competenze: architettura locale privacy first, FastAPI, FSRS, LLM locale, ASR, documentazione con evidenze e limiti dichiarati.

11. Personalizzabile per altri: si, in teoria. Il codice e generico per una lingua. Serve scegliere lingua, lezioni e modello. Oggi no senza lavoro.

12. Settori: scuole di lingue, autodidatti, aziende con personale in trasferta.

13. Problemi aziendali: praticare una lingua senza insegnante, dati che non escono dal PC.

14. Lavoro mancante prima di un cliente
- Voce in ingresso e uscita provate su microfono reale.
- Lezioni vere (oggi una sola originale) e percorso adattivo.
- Cancellazione dati, TLS, accoppiamento iPad, installer.
- Scelta licenza modello Gemma e controllo di PyAV/FFmpeg prima di distribuire (dal NOTICE).
- Velocita: serve GPU o modello piu piccolo.

15. Potenziale commerciale: basso come prodotto, basso-medio come vetrina tecnica [ipotesi]. App per un solo utente con requisiti pesanti (12 GB di modello). Mercato delle app di lingue molto affollato. Come pezzo di portfolio mostra LLM locale e FSRS.

16. Assistenza: poca, finche e locale. Aggiornare dipendenze e modello.

Rischi
- Chiavi API: nessuna trovata in providers.py e backend/app.py (grep). Providers usa URL locale configurabile. Verificato solo con grep, non lettura integrale.
- Dati personali: data/ contiene whyjapan.sqlite3 (+wal), log e runtime.json, escluso da Git (.gitignore) [visto]. Non aperto. Il DB contiene la sua chat di prova.
- MATERIALE: 1,5 MB di file sintetici di prova (wav sintetico, json, log). Nessuna licenza esterna in questa cartella [visto elenco]. 03-IDENTITA/MATERIALE e vuota.
- Licenza codice: MIT, Edoardo Porcu [visto LICENSE]. Modello Gemma e FFmpeg hanno condizioni proprie.
- Regola "mai scritte giapponesi nei video": WhyJapan NON e un video, quindi non la viola. Ma l app mostra testo giapponese per forza (lo scopo e studiare). Il README dice "codice ornamentale giapponese rimosso" e stile minimale. La regola va segnata come attenzione se mai si facessero video o grafiche promozionali [segnalazione].

Confronto whyjapan-backend-stage con E:\Dev\WhyJapan\backend
- app.py diverso: stage 194 righe, repo 310 righe. Il repo e la versione NUOVA e piu completa (stage del 12/10, repo del 13/10). Le prime righe confermano stile diverso (import compatti vs docstring). [visto]
- providers.py e store.py esistono solo nello stage; nel repo non ci sono [visto con ls]. Non ho confrontato il contenuto. Lo stage sembra una bozza precedente. Non cancellare prima di una verifica.

Fonti lette: ISTRUZIONI-SCHEDA, scheda wavescheck, README, NOTICE, LICENSE, 05-CONSEGNA (60 righe), 02-ARCHITETTURA-MVP (40 righe), 00-REGISTRO (30 righe), requirements, .gitignore, elenchi cartelle, git log e status, gh repo list, grep chiavi, righe di indice della memoria, esecuzione test.
Fonti non accessibili o non aperte: 01-AUDIT.md, 03-BACKEND.md, contenuto di data/ e dei file in MATERIALE, frontend/src (solo grep), app in esecuzione (non avviata), Mac e E:\05 BACKUP.
Licenze e dipendenze: MIT codice. Dipendenze MIT/BSD/Apache. Gemma sotto condizioni Gemma. Il NOTICE ammette dipendenze transitive non auditate.
Relazioni: voce 596 in E:\Lavori. Parente di WhyLocalLM (LLM locale, stesse porte e runtime) e di Why agente locale. Sogno Giappone legato a WhyLife.
