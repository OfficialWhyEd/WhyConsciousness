# FruitFly (repo GitHub: WhyFruitFly)
Stato: PROTOTIPO — prova: la memoria e il LEGGIMI dichiarano che la simulazione del cervello gira (15/09), ma io non l'ho rilanciata. Test non lanciati (pytest non c'e nella venv, niente installazioni).

1. Identita: esperimento per far girare sul PC il cervello intero (127.400 neuroni, connectome FlyWire) e il corpo (NeuroMechFly) del moscerino della frutta, con server in rete di casa e interfaccia 3D da telefono. [dichiarato nel README, visto nel codice]

2. Dove sta
- E:\Dev\FruitFly: 96 file fuori da venv e node_modules [dato dal brief], 221 MB nel brief. Io ho misurato cervello/modello = 371 MB (dati del modello, repo annidato). La differenza con i 221 MB non e spiegata [da verificare].
- Git locale: 5 commit, branch main e wip-2026-10-20. Ultimo commit eeaa767 del 20/10 "WIP salvataggio 20/10 (non pubblicato)". Gli altri 4 sono del 22/09 [visto]. Working tree pulito [visto].
- Remote git locale: NESSUNO configurato [visto: git remote vuoto].
- GitHub: OfficialWhyEd/WhyFruitFly, PUBBLICA, 0 stelle, licenza assente (null), ultimo push 24/09/2026 [visto con gh].
- Mac e backup vecchio: non cercati.

4 commit su 5 NON coincidono con GitHub. Su GitHub gli ultimi commit sono ca6baf0 (24/09 "README riscritto con la struttura comune") e 925dbca (23/09 "Nomi con il prefisso Why"). Nessuno dei due e nella storia locale [visto]. Quindi la storia pubblica e un'altra (riscritta o rifatta altrove). Il commit del 20/10 non e pubblicato, lo dice il suo stesso messaggio. Su GitHub c'e README.md, in locale c'e solo LEGGIMI.md. Nessun codice dopo il 24/09 e online.

3. Perche e nato: 15/09/2026 con "Aphase 1". Prendere il PRINCIPIO di un cervello vero (stimolo, stato interno, scelta con rumore, movimento) per il comportamento della mascotte Aphi/Aphelios [dichiarato LEGGIMI e memoria prossima-sessione-aphi-3d].

4. Problema che risolve: nessuno commerciale. E ricerca e vetrina: mostrare un cervello vero che gira su un PC di casa. [ipotesi]

5. Funzioni reali
- Prove: prove/01-zucchero.py e prove/02-cammina.py [visto elenco; contenuto non letto].
- Laboratorio Python in lab/backend: engine, controller, worker, service, protocol, server FastAPI con token di sessione (secrets.token_urlsafe, compare_digest) [visto nel codice].
- Archivio esperimenti: catalogo, recorder, replay, bundle [visto elenco file].
- Frontend React + three.js (App.tsx, FlyViewport.tsx) [visto elenco].
- Ponte connectome: docs/connectome/connectome_adapter.py, behavior-map-v1.json, test_connectome_adapter.py, piano a fasi in PIANO-CONNECTOME.md (processo separato, 3 segnali: locomotion, turn, proboscide) [visto, piano letto in parte].
- Il collegamento vero cervello a zampe e dichiarato NON fatto: "e il lavoro di ricerca vero" (LEGGIMI).

6. Tecnologie: Python 3.12, Brian2 (CPU), flygym 2.1 / MuJoCo, FastAPI, SQLite, MCAP, Parquet, React, three.js, Vite. Modello cerebrale di Shiu et al. 2024 (repo philshiu/Drosophila_brain_model), non scritto da Whyed.

7. Test e risultati
- Dichiarati (LEGGIMI): zucchero, 5 prove da 1 s in 76 s, 4 processi, circa 10 GB RAM, cascata di 390 neuroni fino a MN9 a 80 Hz. Camminata a tripode a 0,8 mm/s contro 10-20 di un moscerino vero. [non rifatti]
- Test del lab: 5 file in lab/backend/tests, non lanciati. venv presente ma senza pytest.
- Non c'e un report con numeri e data dei test del lab.

8. Cosa funziona / no
- Dichiarato funzionante: cervello da solo, corpo da solo.
- Dichiarato in corso: fasi 1-3 del lab scritte, resto no (README GitHub: "fasi 1-3 scritte, in corso").
- Non fatto: cervello collegato al corpo. Camminata lenta.
- Rischio d uso: 10 GB di RAM per girare. Regola di casa: mai saturare la RAM.

9. Maturita: 2 su 5. Codice organizzato e con test scritti, piano chiaro. Ma il cuore (cervello che guida il corpo) manca, nessun test provato da me, uso reale nullo fuori dal progetto Minecraft.

10. Competenze: simulazione neuroscientifica, integrazione di modelli di altri (Brian2, MuJoCo), architettura processi separati, server con token, archivio sperimentale, frontend 3D, documentazione di un piano a fasi.

11. Personalizzabile per altri: parzialmente. Il motore e l archivio sono generici. Il cervello e fisso (modello Shiu). Per altri servirebbe un installer e meno RAM.

12. Settori: divulgazione scientifica, musei e scuole, ricerca sugli agenti, giochi con IA, didattica di neuroscienze. [ipotesi]

13. Problemi aziendali: quasi nessuno. Vetrina di competenza tecnica.

14. Lavoro mancante prima di un cliente
- Allineare GitHub e locale: capire quale storia e quella buona e pubblicare il 20/10 (solo con il suo via).
- Aggiungere licenza (oggi assente) e citazioni: Shiu et al. 2024, FlyWire (Dorkenwald et al.), NeuroMechFly.
- Verificare i dati FlyWire usati: i file CSV e parquet sono nel repo annidato, non nel repo pubblico (gitignore) [visto]. Su GitHub non ci sono dati pesanti.
- Collegare spike e zampe, o dichiarare chiaramente che e solo una demo del principio.
- Test del lab lanciati e riportati con data.
- Installer e demo registrata (video) per mostrarlo senza 10 GB di RAM.

15. Potenziale commerciale: basso come prodotto, medio come vetrina tecnica e divulgazione [ipotesi]. Il tema (cervello di moscerino su un PC di casa) e di sicuro effetto e si lega al Minecraft con le mosche. Nessun cliente evidente.

16. Assistenza: poca. Aggiornare Brian2 e flygym, nuove materializzazioni FlyWire (v783 esiste, mescolare ID v630 e v783 non e consentito, dal piano).

Rischi
- Chiavi: nessuna trovata. Grep su "token/secret" trova solo codice che genera token di sessione a caso e i suoi test, piu documenti e node_modules. Nessuna chiave presente [visto con grep]. File non aperti uno a uno.
- File pesanti nel repo pubblico: nessuno. Su GitHub 50 file leggeri (codice, docs, frontend). Dati, png, mp4 e risultati sono in .gitignore [visto]. Pero lab/frontend/node_modules compare in locale ed e ignorato.
- Licenza: la repo pubblica non ha licenza, quindi per legge e tutto riservato e nessuno puo riusarla. Il modello Shiu e MIT (visto LICENSE). Dati FlyWire: di solito CC-BY 4.0 con obbligo di citazione [mia conoscenza, NON verificata nei file]. Il LICENSE del repo annidato copre il codice, non i dati.
- Privacy: la repo pubblica cita Aphelios (la mascotte) e un progetto personale. Nulla di sensibile visto.
- Messaggi di commit pubblici con "Co-Authored-By: Claude Opus 5.5". Non e un problema, ma e visibile.
- Allineamento: il commit di 20/10 non pubblicato e la storia diversa possono far perdere lavoro se si fa push a forza. Non farlo senza controllare.

Valore
- Divulgazione scientifica: alto interesse, base solida (paper Nature 2024).
- Vetrina tecnica: buona, a patto di una demo visibile.
- Legame con WhyConsciousness: non trovato nelle memorie lette. E affine per tema (cervello, emergenza) ma e solo mia ipotesi, nessun file lo dice.

Relazioni con altri progetti Why
- Minecraft / MoscheWhy: la scheda Minecraft dice che FlyBrain usa un sottografo FlyWire v630 (246 neuroni, 5426 sinapsi) e che "usa il connectome di WhyFruitFly" [dichiarato in quella scheda]. Quindi FruitFly e la base scientifica e dei dati, ma la rete usata nel mod e una versione piccola, non quella da 127k neuroni. Non ho ricontato il json.
- Aphi / Mascotte (E:\Dev\Mascotte\3d, AphiBrain): destinatario originale del principio [dichiarato].
- WhyAlexa e WhyLocalLM: nessun legame diretto visto.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyJapan (formato), LEGGIMI.md, PIANO-CONNECTOME.md (prime 40 righe), .gitignore, elenco file, git log, git remote, gh repo view, gh api (commit, albero, README online head 40), server.py (solo grep token), Readme e LICENSE del repo annidato (head), righe connectome della scheda Minecraft, indice memorie con grep (progetto-minecraft-mosche-connectome, codex-in-parallelo, prossima-sessione-aphi-3d).
Fonti non accessibili o non aperte: contenuto di prove/*.py, engine.py e gli altri sorgenti del lab, test, DESIGN.md e PRODUCT.md, i dati CSV/parquet, galleria-video.md e indeed-profilo-e-cv.md (solo nome file, citano la parola), Mac, backup.
Test non lanciati: pytest assente nella venv e regola di non installare.
Licenze e dipendenze: codice repo pubblico senza licenza; modello Shiu MIT; Brian2, flygym/MuJoCo, FastAPI, React, three.js sono open source ma non controllate una per una.
