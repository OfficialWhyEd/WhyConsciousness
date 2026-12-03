# RuView
Stato: PROTOTIPO come progetto di Whyed (codice altrui, solo copia) — prova: remoto github.com/ruvnet/RuView, tutti i commit sono di rUv e di altri autori, licenza MIT di rUv [visto]. Nessun commit di Whyed [visto].

1. Identita: RuView, piattaforma open source di rUv (ruvnet) che usa il WiFi (CSI di sensori ESP32) per rilevare presenza, respiro, battito, movimento e posa delle persone, anche attraverso i muri, senza camere [dichiarato README, letto in estratto].

2. Dove sta: Mac, copia in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\RuView. Circa 837 file fuori da .git [visto]. L'elenco riporta 803 file e 109,8 MB, ultima modifica file 19/10/2026 [dichiarato 01-ELENCO.md]. Il du sulla cartella intera, .git incluso, dice 268 MB [visto]. Ultimo commit 18/05/2026 (firmware ESP32-S3 v0.6.5) [visto]. PC, backup E:\05, GitHub di Whyed: non cercati.

3. Perche e nato: per rUv, ricerca sul sensing WiFi (parte dal lavoro DensePose From WiFi della Carnegie Mellon) [dichiarato README]. Perche Whyed l'ha scaricato: nessuna nota trovata. Le memorie lo nominano solo in un elenco di cartelle in "💻 Progetti" e dicono che il suo venv si e rotto con lo spostamento sul Mac, senza requirements usati da lui [visto in project_documents_riorganizzazione.md]. Il motivo resta un'ipotesi: curiosita o studio, forse per l'idea di sensori e spazi intelligenti.

4. Problema che risolve: monitorare stanze e persone (presenza, sonno, cadute, segni vitali) con hardware da pochi euro, senza cloud e senza telecamere [dichiarato README].

5. Funzioni reali [visto, solo struttura]: cartelle firmware (ESP32), v2 con crate Rust (Cargo.toml, docs, examples), ui, docker, tests, verify, plugins, docs/adr (decisioni di progetto), CHANGELOG. Non ho letto il codice ne lanciato niente.

6. Componenti: Rust 1.85+, firmware ESP32-S3, Python (pyproject, wifi_densepose), UI web e mobile (React, Tauri), Docker, RuVector, Cognitum Seed [dichiarato README]. Cartella .claude con agenti e comandi generici di una suite (di rUv, non di Whyed) [visto per nomi].

7. Test e risultati: test non lanciati. Il README dichiara 1463 test passati e precisione di posa senza camere molto bassa (PCK@20 circa 2,5%, bersaglio 35%+ non ancora misurato) [dichiarato]. Nessun report mio.

8. Cosa funziona / cosa no: non verificato da me. Il README stesso dice "Beta Software". Questa copia e sporca: git status mostra 1036 voci, 986 file cancellati dal disco rispetto al repo, 49 modificati (soprattutto .claude/helpers), 1 non tracciato [visto]. Quindi e copia parziale. Autori dei commit: rUv, altri contributori e dependabot [visto, shortlog]. Nessun autore tipo Whyed, WhyEd, Edo [visto, grep sugli autori vuoto]. Le 49 modifiche locali non le ho confrontate riga per riga: potrebbero essere dello strumento che ha toccato .claude/helpers, non e provato.

9. Maturita: 3 su 5 come progetto di rUv (molto attivo, CI, firmware, release, ma beta). 1 su 5 come progetto di Whyed (nessun codice suo).

10. Competenze che dimostra: di Whyed nessuna in questo repo. Mostra solo interesse per sensori, edge AI e radio.

11. Personalizzabile per altri: licenza MIT, si puo usare e modificare con avviso di copyright [visto LICENSE]. Servirebbero ESP32-S3 e competenza hardware.

12. Settori: sanita domiciliare e assistenza anziani, sicurezza, edifici smart, ospitalita [ipotesi].

13. Problemi aziendali: presenza e occupazione senza telecamere e senza problemi di privacy, rilevare cadute [ipotesi, da README].

14. Lavoro mancante: per Whyed nessuno, non e suo. Se mai servisse: comprare hardware, ricreare l'ambiente, scegliere il repo ufficiale invece di questa copia incompleta.

15. Potenziale commerciale: basso per Whyed come prodotto proprio [ipotesi]. Fuori dal suo campo (musica, video, AI) e dipende da hardware.

16. Assistenza e manutenzione: aggiornamenti upstream molto frequenti, firmware e hardware da seguire. Non sensata per Whyed.

Verdetto per la lista: CODICE ALTRUI (clone di ruvnet/RuView, nessun commit di Whyed, modifiche locali non attribuite).

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda HyperFrame, README (60 righe), LICENSE (5 righe), git remote, git log (20 commit), git shortlog, git status (conteggi e primi 30), elenco cartelle, 01-ELENCO.md, project_documents_riorganizzazione.md, grep sulle memorie e su E:\Lavori.
Fonti non accessibili o non aperte: codice, docs/adr, CHANGELOG, diff delle 49 modifiche, GitHub di Whyed, backup E:\05, sessioni dove l'ha scaricato. Test non lanciati. Credenziali: example.env non aperto, nessuna vista.
Licenze e dipendenze: MIT (rUv). Relazioni con altri progetti Why: nessuna trovata.
