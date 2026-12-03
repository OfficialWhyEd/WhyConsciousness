# WhyLocalLM
Stato: IMPLEMENTATO MA NON VERIFICATO nel complesso (pezzi FATTO VERIFICATO) — prova: la catena WhyQwen 0,5B e provata con numeri (ESITO 10/11), la memoria "ricordati che" e provata su 1 caso (STATO 3/11), ma l'assistente locale non e usabile per qualita e il training del 35B e bloccato.

1. Identita: proxy OpenAI-compatibile locale (porta 1235) davanti a un motore llama.cpp con Qwen3.6-35B-A3B "heretic", con memoria, diario, scelta veloce/potente (System One) e una fabbrica di distillazione (WhyQwen) per modelli piccoli.

2. Dove sta
- PC: E:\Dev\WhyLocalLM (comprende distillazione\, system-one\, pannello\, modelli\, MATERIALE\). Repo git locale: 4 commit visibili, ultimo 11/11/2026 17:28 ("WhyQwen: catena completa fino al GGUF servito e misurato"). Primo commit 20/10. Nessun remote: `gh repo view OfficialWhyEd/WhyLocalLM` non trova il repo. Working tree con file dati modificati (log, memoria.jsonl, segnali.jsonl).
- Circa 169 file fuori da venv, .git e cache. Modelli: heretic 35B 21,2 GB, why-qwen-0.5b-f16.gguf 0,99 GB (file non aperti). Dimensione totale non misurata (du troppo lento).
- Mac e backup E:\05 BACKUP: non controllati.

3. Perche e nato [dichiarato, PROGETTO.md 9/10 e memoria]: un modello locale suo, privato, veloce, che impara dall'uso (corpus suffix col suo modo di scrivere) e che "non dica mai no". PC: Ryzen 7 5700X, 32 GB, GTX 1050 2 GB.

4. Problema che risolve: avere un LLM forte senza cloud ne costi, su hardware modesto, con memoria personale e identita "Why".

5. Funzioni reali [visto nel codice]
- porta.mjs: modelli "why", "why-veloce", "why-potente"; aggiunge memoria e identita; decide se ragionare (parole potenti, lunghezza, System One); incapsula i risultati degli strumenti come dati (difesa da injection); scrive diario e segnali.
- memoria.mjs: contesto dai fatti, `ricorda()`, segnali impliciti (correzioni/approvazioni).
- decisore.mjs + system-one/: Kev-4B sceglie veloce/potente, arena, palestra video, sentinella.
- motore.mjs: avvio/riposo del motore (riposo 15 min), pannello\ con interruttore e supervisore.
- corpus.mjs: corpus suffix con filtro di segreti.
- distillazione\: dataset, LoRA, fusione, conversione GGUF, prove, audit forense.
- config.json: motore su 8090 con heretic, contesto 131072, kv q8_0, suffix attivo; System One attivo su 8094.

6. Componenti e tecnologie: Node.js (.mjs), PowerShell, Python (LoRA, venv separati), ik_llama.cpp (build Thireus Zen3), decodifica suffix, Qwen3.6-35B-A3B Q4_K_M heretic, Qwen 0,5B per WhyQwen, Kev-4B, GLiNER, GEPA come fonte di idee. Integrazione con WhyObliter (.wo) e dsh/OpenCode.

7. Test e risultati
- 09/10 [dichiarato, PROGETTO.md]: 35B da 11,4 tok/s (LM Studio) a 17,2 testo e 20,9 codice con suffix. Misura storica, non rifatta da me.
- 03/11 [dichiarato, STATO.md]: memoria in scrittura, caso "cane Lampo" riuscito in conversazione nuova. Un solo caso.
- 03/11 [dichiarato, porta.mjs]: injection nei risultati strumento, incapsulamento 4/4 contro 3/3 ceduti senza.
- 10/11 [visto, distillazione\ESITO-WHYQWEN-2026-11-10.md]: dataset pilota 104 righe, LoRA 0,2184% dei parametri, loss da 2,698 a 1,762, GGUF f16 948 MB, proxy 3/3 risposte (7-10 s), WhyObliter 5/6 injection resistite, 1/8 rifiuti, uscita 0. Qualita: loop e risposte inventate. Il report stesso dice "prova la fabbrica, non il prodotto".
- 11/11 [visto, AGGIORNAMENTO]: causa del codice di uscita 1 trovata (process.exit con socket aperti, errore 0xC0000409). Harness: 20/20 abort col vecchio schema, 10/10 uscite 0 col nuovo. Pipeline completa non rieseguita.
- 11/11 [visto, PROVA-DSH-TOOL]: dsh headless chiama il tool read via proxy sul 35B, risposta giusta (8090), 182,9 s, 12.515 token. Pannello web non provato.
- System One: 27/30 contro 20/30 della regola a parole [dichiarato, memoria].
- Test automatici di mia esecuzione: nessuno. Non lanciati.

8. Cosa funziona / cosa no
Funziona (con prova scritta): catena dati, LoRA, fusione, GGUF, servizio nel proxy, tool call via dsh, memoria base, diario (dati\diario presente).
Non funziona o non provato: qualita del 0,5B (scarsa); training del 35B (bloccato: 2 GB VRAM contro 19,78 GB); dataset v2 completo (104 su 2.423 righe); pipeline completa con codice 0; pannello web con tool; "non dice mai no" non misurato in modo garantito (heretic: rifiuti 0/8 sul 35B il 3/11 e dichiarato, non rifatto); RAG ancora con esempi Claude a inferenza mentre il training li vieta; sogno.mjs descritto nel PROGETTO ma non presente tra i .mjs della cartella [visto]; nessun README, solo PROGETTO.md e LEGGIMI del pannello.

9. Maturita: 3/5. Architettura reale e usata (proxy, memoria, pannello, prove con numeri e date), ma qualita finale e training mancano e non c'e backup remoto.

10. Competenze che dimostra: integrazione di inferenza locale su hardware limitato, ottimizzazione (suffix), proxy OpenAI-compatibile, difese da prompt injection, pipeline LoRA/GGUF, debug sistematico con causa provata, report onesti con SHA e numeri.

11. Personalizzabile per altri: si, in teoria. Cambiano identita.md, memoria, modello in config.json. Oggi i percorsi sono scritti a mano (E:/Dev/...) e legati al suo PC. [ipotesi]

12. Settori: privacy-sensitive (studi professionali, sanita, legale), PMI senza cloud, sviluppatori, assistenti aziendali interni. [ipotesi]

13. Problemi aziendali: dati che non devono uscire, costi API, assistente con memoria dell'azienda, riduzione dei falsi rifiuti misurabile con WhyObliter. [ipotesi]

14. Lavoro mancante prima di un cliente
- Un giro completo della pipeline con codice 0.
- Benchmark reale del 35B heretic (tok/s e qualita) rifatto e salvato.
- Hardware con GPU adeguata per il training, o servizio esterno.
- Dataset v2 completo e RAG coerente con le regole sulle fonti.
- Installer, percorsi relativi, README, test automatici.
- Remote git e backup. Verifica licenze del modello heretic e di Qwen.
- Prova del pannello e degli strumenti in uso reale.

15. Potenziale commerciale: medio [ipotesi]. Il valore e nel saper montare assistenti locali privati; il prodotto "modello Why" in se non e pronto.

16. Assistenza e manutenzione possibili: aggiornare motore e modelli, sentinella dei modelli nuovi, monitoraggio RAM/avvio, re-benchmark, riparazione pannello, gestione memoria e diario.

Fonti lette: E:\Lavori\WHYLIFE\RICOGNIZIONE\ISTRUZIONI-SCHEDA.md; E:\Lavori\STATO.md (sezione 3/11, parte visibile); distillazione\ESITO-WHYQWEN-2026-11-10.md e AGGIORNAMENTO-2026-11-11.md; PROVA-DSH-TOOL-2026-11-11.md (prime 70 righe); PROGETTO.md (prime 60 righe); porta.mjs (prime 100 righe); config.json; pannello\LEGGIMI.md; memorie whyobliter-whylocallm.md e system-one-in-why.md; elenchi cartelle; git log.
Fonti non accessibili o non lette: memoria.mjs oltre le prime righe e motore.mjs/decisore.mjs/corpus.mjs (solo grep); RESOCONTO-COMPLETO, AUDIT-FORENSE, system-one\ interno, MATERIALE; file .gguf/.safetensors (non aperti); dimensione totale; Mac e E:\05 BACKUP; GitHub (repo non trovato).
Licenze e dipendenze: licenze non verificate. Dipendono da ik_llama.cpp (Thireus), Qwen3.6 e heretic (terzi), Kev-4B, GLiNER, torch/peft nei venv. Contiene riferimenti a credenziali solo come filtro in corpus.mjs, nessun valore copiato.
Relazioni: WhyObliter (misura), WhyCode, dsh/OpenCode (client), System One, WhyAlexa e altri agenti possono usare la porta 1235.
