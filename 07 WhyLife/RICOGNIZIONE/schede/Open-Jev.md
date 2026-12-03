# Open-Jev (OpenJev / Verdict, di Heman10x-NGU)
Stato: IMPLEMENTATO MA NON VERIFICATO (in parte FATTO VERIFICATO) — prova: ho lanciato 22 test su una copia del codice nella scratchpad con il .venv gia presente: 21 passati, 1 fallito (test_formatting, vedi punto 7). Il modello non e stato caricato. Il lavoro di Whyed (piano-nostro) e un PROTOTIPO di dati, non un modello addestrato.

1. Identita: motore di decisione piccolo (151M parametri, ModernBERT) che risponde a domande a scelta chiusa in un solo passaggio, senza generare testo, con probabilita calibrate. Ispirato al modello Jev di TypeSafe AI. [dichiarato nel README]. Il clone di Whyed e un progetto di un altro autore, a cui Whyed ha aggiunto la cartella piano-nostro per adattarlo a decisioni da browser/agente. [visto]

2. Dove sta
- PC: E:\Dev\Open-Jev. 196 file fuori da .venv e .git (la richiesta diceva 176). Peso: artifacts 585 MB, piano-nostro 33 MB, data 26 MB, .git 7,6 MB, assets 3,5 MB, reports 2,8 MB, il resto sotto 1 MB. Il .venv: du scaduto, non misurato. [visto]
- Perche pesa: artifacts\v2\model.safetensors e 605 MB (peso del modello 151M, 3 cartelle epoch_1..3 con config) [visto, solo nome e dimensione].
- Git: 26 commit, tutti dell autore originale (Hemant / Hemant Kumar), dal 17/09 al 20/09/2026. Ultimo 20/09 "update leaderboard assets to #2 (74.9)". Nessun commit di Whyed. [visto]
- Remote origin: https://github.com/Heman10x-NGU/Verdict-open-jev. Repo PUBBLICO, 118 stelle, licenza Apache 2.0 nel file LICENSE (GitHub la mostra come "other"), ultimo push 21/10/2026 [visto con gh]. Non e un fork su GitHub (isFork false).
- Non c e nessun repo di Whyed su OfficialWhyEd con "jev" nel nome [visto con gh repo list].
- Working tree: unica modifica non salvata e la cartella piano-nostro/ (untracked), creata il 23/09. [visto]
- Mac e backup E:\05 BACKUP: non controllati.

3. Perche e nato
- L originale: dimostrare che per i flussi software basta una decisione veloce e calibrata, non un LLM che genera testo [dichiarato, README].
- Per Whyed: ricerca per il modello locale rapido su poca VRAM (GTX 1050), parte dell agente Why/JEV/Hermes [dichiarato in memoria agente-locale-why-hermes]. piano-nostro/PIANO.md (23/09) dice: costruire un classificatore di decisioni per browser, non un agente generativo [visto].

4. Problema che risolve: scegliere fra opzioni chiuse (ticket, azione, stato pagina, injection si/no) in meno di 35 ms con una fiducia affidabile, per far decidere il codice o passare la mano a un umano. [dichiarato]

5. Funzioni reali [visto nel codice e nei file]
- Pacchetto core: formattazione delle domande, calibrazione (temperatura, ECE, Brier), DAG di decisioni, motore encoder (ModernBERT/GLiClass) e motore causale, tabulari, glossario bancario.
- scripts: train.py, evaluate.py (accuracy, NLL, Brier, ECE, astensione, bootstrap).
- webgpu-demo: demo nel browser (non aperta, non avviata).
- piano-nostro: PIANO.md (398 righe, dataset e licenze: Mind2Web, AgentDojo, InjecAgent, WebArena...), converti_mind2web.py, estrai_nostre.py, baseline.py, data\nostre_decisioni.jsonl (3241 righe, estratte da sessioni locali di Whyed, ho letto solo l inizio di una riga: contiene testo di una sua richiesta reale), mind2web_sample.jsonl (74 righe). Tutto il lavoro e a livello di dati e piano, nessun addestramento fatto.

6. Componenti e tecnologie: Python 3.12 (.venv), PyTorch, transformers, gliclass, safetensors, onnx/onnxruntime, pydantic, pytest; modello heman10x/rlcd-modernbert-151m su Hugging Face; backbone ModernBERT + GLiClass. [visto in pyproject.toml e README]

7. Test e risultati
- Test lanciati da me: tests/test_calibration, test_formatting, test_dag, test_primitives, test_tabular su copia nella scratchpad: 21 passati, 1 fallito in 3,7 s. Il fallito (test_format_query_choice) si aspetta le etichette senza prefisso, ma il codice ora scrive "It is ..." (modifica v1.4 del 20/09). Quindi il test e rimasto vecchio, non il codice rotto: [ipotesi]. Non ho lanciato i test che caricano il modello (engine, parity, browser).
- Numeri dichiarati dal README (non rifatti da me): su 231 compiti JevBench, easy 85,4 a 87,5%, standard 62,5 a 69,4%, hard 36,9% invariato, ECE hard 0,298 a 0,118, secondo posto in classifica (74,9). [dichiarato]
- Modello di Whyed: nessun risultato, perche non e stato addestrato.

8. Cosa funziona / cosa no
- Funziona (provato): formattazione, calibrazione, DAG, primitive, tabulari.
- Dichiarato funzionante: inferenza veloce e calibrata dell originale.
- Non c e: addestramento sui dati di Whyed, collegamento reale con Why o con System One. L arena in memoria (system-one-in-why) dice che JEV-9B GGUF non ha testa decisionale e gareggia come LLM: e un altro oggetto, non questo [dichiarato in memoria].
- La GTX 1050 da 2 GB non basta per il training, serve Kaggle o Colab [dichiarato, PIANO.md].

9. Maturita: 2 su 5 per la parte di Whyed (piano e dati, un giorno di lavoro). L originale e piu maturo (test, benchmark, demo, licenza) ma non e suo.

10. Competenze che dimostra: leggere e valutare un progetto open source, scegliere dataset con attenzione alle licenze (Mind2Web, esclusi WebLINX non commerciale e AgentTrek senza licenza), preparare un dataset di decisioni reali dai propri log, capire calibrazione e classificatori a scelta chiusa. [visto nel PIANO.md]

11. Personalizzabile per altri: l originale si, con dati e domande proprie (Apache 2.0). Il lavoro di Whyed va ripulito dai dati personali prima di condividerlo.

12. Settori: assistenza clienti e smistamento ticket, antifrode, banche (c e un glossario bancario), sicurezza degli agenti (prompt injection), automazione di browser. [dichiarato nel README]

13. Problemi aziendali: decisioni ripetitive veloci ed economiche con soglia di fiducia e passaggio a un umano. [ipotesi sulla base del README]

14. Lavoro mancante prima di un cliente
- Capire se Whyed vuole usarlo davvero in Why o solo studiarlo.
- Aggiornare test_formatting e rilanciare tutta la suite, modello compreso.
- Addestrare su Kaggle o Colab e misurare prima e dopo con evaluate.py.
- Le 3241 decisioni vengono da sue sessioni private: etichette per stato pagina e conferma non esistono ancora e il PIANO dice di non inventarle.
- Chiarire licenze del modello e dei dati se usato a pagamento.

15. Potenziale commerciale: basso come prodotto di Whyed (e lavoro altrui), medio come competenza e come pezzo di un agente locale veloce. [ipotesi]

16. Assistenza: aggiornare dipendenze, riallineare i test alle novita dell autore originale (git pull non fatto), riaddestrare se cambia il tipo di decisioni.

Segnalazioni
- Segreti: grep su nomi file (api key, token, secret) trova solo file di tokenizer e codice (parola "token" del linguaggio dei modelli). Nessuna chiave vera vista. Presente "token" in artifacts\tokenizer.json, core\engine_*.py ecc. Falsi positivi.
- Privacy: piano-nostro\data\nostre_decisioni.jsonl contiene testo di sue richieste reali. Non va pubblicato. Il .gitignore non lo elenca, ma la cartella e ancora untracked (non committata).
- Discrepanza: la memoria e la scheda AI-LOCALE dicono "clone di Zefan-Cai/Open-Jev", ma il remote vero e Heman10x-NGU/Verdict-open-jev [visto]. Da correggere.

Fonti lette: README (primi 100 righe), pyproject.toml, LICENSE (inizio), .gitignore, PIANO.md (60 righe), git log/status/remote/shortlog, gh repo view, elenchi cartelle e dimensioni, schede AI-LOCALE e WhyLocalLM (prime righe), memorie system-one-in-why e agente-locale-why-hermes (righe con "jev"), test su copia.
Fonti non accessibili o non lette: webgpu-demo, scripts, core (solo nomi), reports, .venv (peso), model.safetensors (solo dimensione), Mac, E:\05 BACKUP, repo Hugging Face.
Licenze e dipendenze: Apache 2.0 [visto]. Dataset citati nel piano con licenze miste (CC BY 4.0, MIT, Apache, CC BY-NC-SA da evitare in commerciale).
Relazioni: AI-LOCALE (fascicolo dell agente Why, richiama Open-Jev come ricerca), WhyLocalLM e System One (stessa idea di decisione veloce, ma oggetti diversi), Hermes/Why.
