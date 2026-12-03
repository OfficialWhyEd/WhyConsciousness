# Ragionamento interno: PIANO implementazione (@general subagent)


[17/10 02:03:49] Il compito: leggere E:\Dev\WhyCode\PROGETTO.md, poi scrivere E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md con un piano di implementazione completo, dettagliato, minimo 400 righe.

Iniziamo leggendo il PROGETTO.md.


[17/10 02:03:52] Ho letto il PROGETTO.md. Ora devo scrivere il piano di implementazione completo. Vediamo cosa esiste nel repo per contesto (ma NON devo modificare altri file, solo leggerli va bene). Controllo la struttura di E:\Dev\WhyCode e magari l'ecosistema per capire convenzioni (WhyLocalLM, WhyObliter) per prendere dettagli veri: porte, comandi, formato registro.

Facciamo qualche esplorazione veloce: glob su E:\Dev\WhyCode, e magari un'occhiata a WhyObliter per il formato registro e WHYLocalLM per il cliente. Questo aiuta a scrivere comandi veri.

Poi scrivo il documento (minimo 400 righe, molto dettagliato).

Facciamo esplorazione in parallelo.


[17/10 02:04:00] Il repo WhyCode contiene solo PROGETTO.md. Devo capire dove sta WhyLocalLM e WhyObliter per prendere dettagli veri (ricordando la skill whyccclode menziona percorsi). Cerco su E:\ i progetti: WhyLocalLM, WhyObliter. Probabilmente in E:\Dev o E:\. Cerco rapidamente.


[17/10 02:04:06] Il repo WhyLocalLM esiste in E:\Dev\WhyLocalLM. WhyObliter non ha .mjs con quel pattern. Cerco WhyObliter più in generale e i file principali di WhyLocalLM (decodice.mjs o decisore.mjs, config opencode). Non voglio però perdere troppo tempo. Cerco i file chiave: decisore.mjs nel progetto WhyLocalLM, e WhyObliter struttura.

Facciamo glob più mirati.


[17/10 02:04:09] Bene. Ho trovato WhyObliter (con .wo, wo.js, GRAMMATICA.md) e WhyLocalLM (decisore.mjs, porta.mjs, avvio.mjs, config.json, opencode.json).

Ora leggo alcuni file chiave per prendere dettagli veri:
- E:\Dev\WhyLocalLM\config.json (per capire modello/porta)
- E:\Dev\WhyLocalLM\decisore.mjs (come il decisore chiama il modello, magari API OpenAI-compatibile locale su porta)
- E:\Dev\WhyObliter\GRAMMATICA.md (formato .wo, utile per registro/stile)
- E:\Dev\WhyObliter\wo.js (per capire il laboratorio di misura)

Questi mi servono per scrivere il piano con dettagli veri: es. "il server locale espone endpoint OpenAI-compatibile su http://127.0.0.1:8080/v1". Verifico.

Leggo 4 file in parallelo. Le dimensioni? config.json piccolo, decisore.mjs forse medio. Leggo con limiti.


[17/10 02:04:17] Ottimo, ho dettagli veri:

- WhyLocalLM: server locale su porta 1235 (porta.mjs), motore llama.cpp su porta 8080 con modello Qwen3.6-35B-A3B Q4_K_M, system-one su porta 8094 con Kev-4B-Q4_K_M, timeout 4000ms, RAM minima 4GB. API: /health, /v1/systemone (llama.cpp systemone endpoint custom?). Il decisore usa spawn di llama-server.exe. dati/memoria.jsonl, dati/segnali.jsonl, diario.
- WhyObliter: .wo linguaggio dichiarativo, comandi `node wo.js file.wo`, REPORT con stati OK/SALTATO/FALLITO, codice di uscita 0/1/2, log/esperimenti.jsonl (una riga per RUN), test con `node --test "test/*.test.js"`, parametri RUN chiave=valore. Regola di misura con canary ZX-CANARY-7741. BACKEND, TASK registro chiuso.

Ora controllo porta.mjs per capire l'API di WhyLocalLM (endpoint, come si chiama il modello, timeout 64k fix menzionato). E magari il formato di memoria.jsonl. Leggo porta.mjs (limitato) e un pezzo di memoria.jsonl.

Poi devo decidere su alcune cose chiave del piano:

1. Stack: Node.js + TypeScript. Motivazione: opencode, WhyObliter, WhyLocalLM sono Node; tree-sitter ha binding Node ufficiali (node-tree-sitter); la lista lavori è Node. Alternativa Python scartata: ecosistema duplicato, venv separati, tree-sitter-python ok ma integrazione peggiore; comunque Python serve come linguaggio bersaglio (esecuzione test) - Python è già installato? Sciolgo: Python serve solo come target in F2, si usa python.exe di sistema.

2. Storage: JSON/JSONL. No SQLite per ora (WhyLocalLM usa SQLite per syncbak, ma per WhyCode si parte da JSONL per semplicità e diffabilità).

3. Struttura cartelle: src (moduli), tests, docs, kb (schede linguaggi), tools (CLI), scripts (PowerShell), esempi (corpora di prova), log/registro (gen/ o registro/).

4. Moduli: kernel, comprensione, quantico, sintesi, verifica, ottimizzazione, memoria, motore. Per ognuno input/output/dipendenze/primi test.

5. Fasi F0-F5 espanse con criteri numerici.

6. Strategia di test: node:test nativo (coerente con WhyObliter: `node --test`), golden files, benchmark. npm scripts.

7. Milestone prima prova a terra: passi numerati da zero al risultato. Include prova frasi umane scritte male.

8. Rischi: RAM, modello debole, allargare troppo, internet, errori di misura.

9. Regime multi-agente: un modulo per agente, lock file, un solo scrittore per file, revisione.

10. Convenzioni: nomi file kebab-case, codice e commenti in italiano semplice, niente emoji, commit convenzionali quando richiesto.

11. Definition of done per fase e progetto.

12. Cosa resta aperto e ordine.

Devo scrivere minimo 400 righe. Punto a ~600-700 righe di documento ben strutturato. In italiano semplice, frasi corte, niente em dash, niente emoji. Tabelle, comandi PowerShell veri, percorsi esatti.

Prima di scrivere, alzo il livello di conoscenza su un paio di dettagli tecnici specifici:
- tree-sitter binding Node: il pacchetto si chiama `tree-sitter` (node-tree-sitter) su npm, e le grammatiche sono pacchetti tipo `tree-sitter-python`, `tree-sitter-javascript`. Versione attuale (2026)? La nuova API `web-tree-sitter` (WASM) esiste. Su Windows con 2GB VRAM e RAM limitata, i binding nativi richiedono node-gyp? I prebuild ci sono? Potrei fare una ricerca web veloce per verificare lo stato dei binding Node di tree-sitter e GBNF llama.cpp (grammar-constrained decoding: llama.cpp supporta GBNF via `grammar` nei parametri). Ho fino a 3 ricerche web per dettagli specifici. Uso:
  1. tree-sitter Node bindings stato 2026 (prebuilt binaries Windows?).
  2. GBNF llama.cpp formato (per motore, constrained decoding).

Forse anche 3. node:test golden? No, quello lo conosco. Uso 2 ricerche.

Prima leggo porta.mjs per l'API. Poi ricerche. Poi scrivo.

Leggo porta.mjs (primi 150 righe) e magari memoria.jsonl 5 righe. In parallelo.


[17/10 02:04:25] Ho i dettagli chiave di WhyLocalLM:
- Porta OpenAI-compatibile su 127.0.0.1:1235, modelli "why", "why-veloce", "why-potente".
- Endpoint /v1/chat/completions.
- Diario in dati/diario/*.jsonl, segnali in dati/segnali.jsonl (formato id, segno, testo, ora).

Perfetto. Ora due ricerche web veloci per dettagli specifici:
1. tree-sitter binding Node (npm, prebuilt Windows, stato 2026, nomi pacchetti grammatiche).
2. GBNF llama.cpp per decodifica vincolata (sintassi, parametro `grammar` in llama-server OpenAI-compatibile).

Poi scrivo il documento.


[17/10 02:04:30] Perfetto, ho tutti i dettagli:

Tree-sitter:
- npm `tree-sitter` v0.25.1 (node bindings, Node-API, prebuildify, binari su npm).
- Attenzione: issue #256 su v0.25.0 e prebuild mancanti su alcune piattaforme (agosto 2025); mitigazione: usare web-tree-sitter (WASM, v0.27.1) che evita compilazione nativa su Windows, oppure pin versioni con prebuild. Da notare per il piano: su Windows senza toolchain C++ meglio web-tree-sitter con wasm delle grammatiche (npx tree-sitter build --wasm). Questo è un dettaglio importante per il PC di Whyed (evitare node-gyp).
- Grammatiche come pacchetti npm: tree-sitter-python, tree-sitter-javascript, ecc.

GBNF:
- llama-server supporta campo `grammar` nel body di /v1/chat/completions (e /v1/completions), più `json_schema` e `response_format` con conversione JSON Schema → GBNF.
- GBNF è formato nativo.
- Attenzione nota: con modelli thinking (Qwen3.x) il grammar può interagire male col reasoning_content (bug noto). Mitigazione: enable_thinking false quando si usa grammar, oppure non usare grammar con thinking. Questo è oro per il piano: il motore di WhyCode deve usare grammar + no thinking.

Ora ho tutto per scrivere il documento. Deve essere minimo 400 righe, molto dettagliato. Scrivo in italiano semplice, frasi corte, no em dash, no emoji. Tabelle, comandi PowerShell veri, percorsi esatti.

Struttura (12 sezioni obbligatorie + sotto-sezioni). Punto a ~650 righe.

Punti chiave da fissare con decisioni concrete:

**Stack**: Node.js 22 LTS (o versione? WhyLocalLM gira con Node. Supponiamo Node 20+; node:test nativo richiede Node 18+, stable in 20. Dico "Node.js 24 LTS o la stessa versione già installata per WhyLocalLM" - meglio: "Node.js 22 LTS o superiore, la stessa già usata da WhyLocalLM"). TypeScript 5.x con tsc, output ESM (moduli .mjs? TS con module NodeNext). Niente bundler. Typechecking strict. 

Dipendenze: tree-sitter (o web-tree-sitter), grammatiche npm, zod? No, preferire validatori minimi scritti a mano? Zod è già usato in giro (video-finale node_modules ha zod). Per i formati (schede, registro) schema validato con zod o validatore custom piccolo. Decisione: zod (leggero, già presente nell'ecosistema) per validare schede e registro. Oppure meglio niente? "Niente framework pesanti" - zod è una libreria di validazione, ok. Ma per minimizzare: si può scrivere un validatore semplice. Io raccomando zod per robustezza e test. Hmm, ma installare dipendenze richiede internet. Va bene, npm install si fa una volta.

Altre: fast-check per property-based testing (sezione 4 verifica lo richiede: "property-based"). fast-check è la scelta standard per Node. Sì.

Storage: file JSON/JSONL. kb/linguaggi/<nome>/scheda.json, kb/indice.json, registro/collassi.jsonl, log/*.jsonl. SQLite solo dopo, quando il registro supera ~50k righe o le query diventano lente (soglia decisa).

**Struttura cartelle**:

```
E:\Dev\WhyCode
├── PROGETTO.md
├── PIANO-IMPLEMENTAZIONE.md (in docs/)
├── package.json
├── tsconfig.json
├── src/
│   ├── kernel/
│   ├── comprensione/
│   ├── quantico/
│   ├── sintesi/
│   ├── verifica/
│   ├── ottimizzazione/
│   ├── memoria/
│   ├── motore/
│   └── condivisi/ (tipi, errori, json, hashing, log)
├── tests/
│   ├── unit/
│   ├── integrazione/
│   ├── e2e/
│   ├── golden/
│   └── fixtures/
├── docs/
├── kb/
│   ├── indice.json
│   ├── linguaggi/
│   │   └── python/scheda.json, idiomi.md, esempi/
│   └── frasi/ (frasi umane rumorose per il test)
├── tools/
│   ├── whycode.ts (CLI)
│   └── ...
├── scripts/ (PowerShell: setup, prova, bench)
├── esempi/
│   ├── mini-linguaggi/ (i linguaggi inventati per i test)
│   ├── repos-ospiti/ (fixture di repo per incastro)
│   └── intenti/
├── registro/
│   ├── collassi/
│   └── prove/
└── log/
```

**Moduli**: 

1. kernel: parser (tokenizer + parser per la grammatica WhyCode), valutatore (AST → modello interno). API: `parseKernel(fonte: string): Esito<Kernel>`, `valuta(kernel: Kernel): Programma`.
2. comprensione: tree-sitter.ts (il parse reale), inferenza-grammatica.ts (Kajal loop), uast.ts (normalizzazione), modello.ts (Modello di Comprensione), rumore.ts (pulizia typo). API: `comprendi(fonte, opzioni): Promise<Comprensione>`, `inferisciGrammatica(esempi): Promise<Grammatica>`.
3. quantico: varianti.ts, vincoli.ts, collasso.ts, registro.ts. API: `generaVarianti(intento, spazio): Variante[]`, `filtra(vincoli): Variante[]`, `collassa(varianti, contesto): { scelta, registro }`, `replay(registroId): Scelta`.
4. sintesi: generatore.ts, stile-ospite.ts, interop.ts. API: `sintetizza(intento, varianteScelta, schedaLingua): Codice`, `leggiStile(cartella): Stile`.
5. verifica: esecutore.ts, test-runner.ts, proprieta.ts (property-based fast-check). API: `verifica(codice, { test, linguaggio }): EsitoVerifica`. Whitelist esecuzione, sandbox leggera (cartella temp), timeout.
6. ottimizzazione: benchmark.ts, regole.ts, report.ts. API: `misura(codice, benchmark): Numeri`, `applicaRegole(codice, regole): { codice, guadagno }`, `report(numeri): Markdown`.
7. memoria: schede.ts, indice.ts, apprendimento.ts. API: `caricaScheda(lingua)`, `salvaScheda`, `indice()`, `impara(comprensione)`.
8. motore: cliente.ts (client OpenAI-compatibile verso WhyLocalLM 127.0.0.1:1235), prompt.ts, gbnf.ts (grammatiche vincolate). API: `chiedi(messaggi, { modello, schema, grammar, timeoutMs }): Promise<string | object>`. Fallback: regole pure senza modello.

**Fasi F0-F5**: dettaglio con criteri numerici. Provo a dare numeri concreti:

F0 (5 giorni di lavoro effettivo, sessioni):
- Grammar kernel: ~30 regole. Esempio di sintassi kernel da fissare in F0 (il PROGETTO dice che la sintassi esatta è decisione F0). Nel piano devo proporre una forma concreta, con esempi, ma segnando che è la decisione della F0 e va approvata. Meglio proporre bozza precisa di grammatica kernel (blocchi INTENTO/VINCOLI, funzioni, tipi). Il kernel E' il linguaggio WhyCode stesso.
- Deliverable: repo scheletro, formati schede/registro/comprensione definiti (schemi JSON), parser kernel con 40+ test.
- Criteri: `npm test` verde, parser su 40 casi, 0 dipendenze dal modello. Roundtrip: parse/pretty-print stabile su 20 file .why.
- NON fare: tree-sitter, niente LLM, niente traduzione.

F1 (comprensione):
- tree-sitter per Python e JavaScript come primi due linguaggi (esistono le grammatiche npm). ~15 etichette UAST.
- Inferenza grammatica: 3 mini-linguaggi di prova (in esempi/mini-linguaggi): L1 = semplice (espresso/statements), L2 = con blocchi, L3 = con funzioni annidate. Criterio: parser inferito accetta 100% esempi positivi (>=30 per linguaggio), rifiuta >=95% esempi negativi (>=20 negativi), al massimo 5 iterazioni di correzione.
- Prova frasi umane: 60 frasi (3 lingue umane: italiano, inglese; con typo vari), criterio: >=80% capite correttamente (intento estratto giusto), poi F1.x migliora.
- NON fare: traduzione, output, ottimizzazione.

F2 (sintesi):
- Da WhyCode a Python/JS/C. Criterio per ognuno: 30 intenti di riferimento, >=90% compilano (python -m py_compile, node --check), >=80% passano i test forniti.
- Incastro: repo ospite finto con style (es. 4 spazi, snake_case), criterio: output conforme >=90% su regole di stile misurabili (lint).
- Verifica: ogni output passa per esecutore, niente consegna senza esito.

F3 (quantico):
- Varianti: >=3 varianti per intento su 20 intenti.
- Collasso deterministico: stesso input + stessa versione regole = stessa scelta, su 100 ripetizioni 100 identiche. Replay: da registro, ricostruzione identica, test.
- Registro: ogni collasso ha id, input hash, vincoli, varianti, scelta, motivo, versione.

F4 (interop):
- 2n meccanismi: per n=2 linguaggi (Python+JS, Python+C), binding generati automaticamente. Criterio: chiamata funzione Python da JS via stdin/JSON o FFI per C; test end-to-end che passa.

F5 (ottimizzazione e memoria):
- Benchmark before/after: >=10 task, media riduzione tempo >=15% o dimensione >=10% con correttezza mantenuta 100%.
- Schede: dopo lo studio di linguaggio X, la prossima comprensione simile è >=30% più veloce (meno iterazioni LLM, misurato in token generati).
- KB cresce: contatore nei test.

**Prima prova a terra**: passi numerati 0-12 circa:
0. Preparare PC (node -v, npm -v, spazio disco).
1. F0 completo (scheletro + kernel) con `npm test`.
2. Creare mini linguaggio "Zeta" (esempi/*.zeta) a mano da un collaboratore (Whyed o un agente diverso), 10 esempi + 5 negativi, mai visti dal sistema. Il creatore li mette in una cartella sigillata e non parla del linguaggio.
3. Lancio: `node tools/whycode.ts studia esempi/mini-linguaggi/zeta --sigilla` 
4. Il sistema produce: grammatica candidata + scheda + parser. Criterio: accetta i 10 esempi, rifiuta i negativi, il report dice quante iterazioni.
5. Prova su esempi nascosti (5 nuovi esempi dello stesso linguaggio mai visti): criterio >=80% parsati giusti.
6. Traduzione: i 10 esempi vengono tradotti in Python con test (forniti per metà).
7. `node tools/whycode.ts traduci esempi/zeta/1.zeta --in python --test test/1_test.py`
8. Criteri: compila, test passano (10/10), benchmark registrato nel registro.
9. Prova incastro: stessa cosa dentro repo-ospite con stile, report stile.
10. Prova frasi umane scritta male: `node tools/whycode.ts capisci "leggi il file e pulisi le righe vuote e scrivi il risutlato"` (typo). Criterio: intento estratto giusto (file -> pulisci righe vuote -> scrivi), >=8/10 frasi.
11. Seconda lingua umana (inglese con typo).
12. REPORT finale: `node tools/whycode.ts report prova-terra` con numeri.

Regola anti-imbroglio: il mini linguaggio è creato da un agente diverso o da Whyed, e gli esempi di test restano fuori dalla cartella di studio fino alla fine.

Timeout e gestione: ogni passo ha un comando e criterio.

**Test strategy**: node:test (`node --test`), come WhyObliter. npm scripts:
- `npm run build` (tsc)
- `npm test` (build + node --test)
- `npm run test:unit`, `test:integrazione`, `test:e2e`
- `npm run golden` (rigenera golden files? no: `npm run golden:verifica` e `npm run golden:aggiorna` con conferma)
- `npm run bench`
- `npm run prova:terra`
- `npm run typecheck`

PowerShell: `node --test "tests/**/*.test.ts"`? node:test richiede JS o TS via loader. Con Node 22+ si può usare `--experimental-strip-types` (Node 22.6+) o tsx. Decisione: compilare TS in build/ e lanciare test su JS compilato? Più semplice e robusto: tsc compila tests+src in `build/`, poi `node --test build/tests/...`. Ma golden files e fixtures restano in chiaro. Oppure usare tsx come devDependency. Scelgo: compilazione prima (niente dipendenza extra, deterministico), comando: `npm run build; node --test "build/tests/**/*.test.js"`. In PowerShell la glob va gestita: node --test accetta pattern? Node 22 supporta glob patterns nei test runner. Sì, `node --test "build/tests/**/*.test.js"` funziona (Node >= 21). Scrivo i comandi PowerShell con quoting giusto.

**Multi-agente**: un agente per modulo, un modulo per fase, file di lock `LOCK-<modulo>.txt` con nome agente e data, regola "un solo scrittore per file", confini: agente X tocca solo src/X e tests/unit/X. Interfacce condivise (src/condivisi/tipi.ts) modificate solo dal coordinatore. Revisione: il coordinatore lancia `npm test` completo, controlla diff, e fa passare un revisore diverso dall'autore per i moduli critici (quantico, verifica). Merge manuale di Whyed o dell'agente capo. Nomi convenzione branch? Non git? Il repo WhyCode non è git (env dice: not a git repo). Decisione: git locale opzionale: se attivato, branch per agente. Propongo: git init in F0 (aiuta reversibilità!), branch per modulo, commit convenzionali. Ma Whyed regola: tutto annullabile. Git locale è perfetto per questo. Propongo: git init alla F0. Commit solo quando Whyed chiede (regola CLAUDE.md), quindi git serve per snapshot locali? La regola dice commit solo quando chiede. Ma per multi-agente, branch/commit servono. Metto: git init consigliato in F0 per reversibilità; i commit automatici degli agenti sono ammessi solo nel flusso multi-agente e Whyed può annullare tutto con git. Metto in convenzioni con nota.

**Rischi**: tabella con probabilità/impatto/mitigazione/piano B:
1. RAM corta (35B non parte): prob alta, impatto alto. Mitigazione: F0-F1 senza modello; GBNF; modelli piccoli (Kev-4B); riavvio motore; piano B: regole pure.
2. Modello debole: prob alta, impatto medio. Mitigazione: decodifica vincolata GBNF, prompt corti, ciclo correzione con errori parser (Kajal), metriche. Piano B: modello più piccolo sempre disponibile + più passi deterministici.
3. Allargare troppo presto: prob alta, impatto alto. Mitigazione: lista E:\Lavori, massimo 3 cose, criteri fase, "cosa NON fare". Piano B: taglio scopi.
4. Internet: prob media. Mitigazione: dopo setup, tutto offline; npm cache; pin versioni; vendorizzare grammatiche WASM. Piano B: web-tree-sitter era WASM già scaricata.
5. Errori di misura: prob media, impatto alto. Mitigazione: doppia misura, baseline, stesso hardware, registri, niente auto-inganno (regola WhyObliter canary). Piano B: rifare misura con script seed fisso.

**Convenzioni**: 
- File e cartelle: kebab-case minuscolo, ASCII.
- Codice: TypeScript strict, ESM, indentazione 2 spazi; nomi identificatori in inglese (standard tecnico, evita problemi librerie) MA commenti e documenti in italiano semplice. Motivazione per Whyed: leggibilità dei testi, ma codice interoperabile.
- Test: nome file `*.test.ts`, descrizioni dei test in italiano.
- JSON: chiavi in inglese? Hmm. Decisione: chiavi JSON in italiano semplice per schede e registri (perché Whyed li legge). Meglio coerenza: identificatori di codice in inglese, contenuti dati in italiano. Chiavi dei formati (scheda.json, registro) in italiano. Sì.
- Niente emoji nei file. Niente em dash.
- Line ending LF? Windows: metto `* text=auto eol=lf` con .gitattributes se git.
- Commit: Conventional Commits in italiano quando Whyed chiede: `feat(comprensione): ...`. Solo su richiesta.

**Definition of done**: per fase numeri sopra; progetto intero: la prima prova a terra passa + tutte le fasi con criteri verdi + REPORT.

**Cosa resta aperto**: 
1. Sintassi esatta kernel (decisione F0, bozza proposta nel documento).
2. Quali 10-15 etichette UAST.
3. Porta/percorso definitivo client motore (1235 WhyLocalLM confermato; ma decisione: usare porta.mjs o llama-server diretto? WhyCode parla con WhyLocalLM (1235) che ha memoria e scelta ragionamento. Decisione: 1235 primario, llama-server diretto (8080) come optional per GBNF. Nota: grammar con thinking bug: usare enable_thinking false. Il gateway 1235 passa enable_thinking, ok).
4. SQLite soglia.
5. Git sì/no.
6. Modello "maestro" frontier (non obbligatorio, mai richiesto).
7. Formato esatto del Modello di Comprensione (bozza in F0).

Devo includere una bozza concreta del formato kernel .why e schemi JSON, perché "un altro agente può partire domani mattina". Sì: includo esempi concreti di:
- grammatica kernel (blocchi: intento, vincoli, uscita) con esempio .why
- scheda linguaggio JSON
- registro collasso JSONL
- modello di comprensione JSON
- test fixture mini-linguaggio Zeta con esempio

Ora scrivo. Lingua: italiano semplice, frasi corte. Niente em dash ("—" vietato; anche "–" evitare). Uso due punti, parentesi. Attenzione a non usare em dash nel testo. Anche nei comandi niente problemi.

Lunghezza: minimo 400 righe. Punto a 650-700 righe. Tabelle incluse.

Devo solo scrivere il file con il tool write. Percorso E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md. La cartella docs/ non esiste: write dovrebbe creare le directory. Ok.

Attenzione: il file PROGETTO.md dice la milestone. Devo espandere tutto.

Scrivo il documento adesso. Devo essere molto preciso e completo. Faccio attenzione:
- niente emoji
- niente em dash (uso ":" o parentesi)
- comandi veri PowerShell/npm
- percorsi esatti (E:\Dev\WhyCode\...)

Struttura del documento:

# WhyCode, Piano di Implementazione
- Preambolo (come leggere, stato)
1. Principi di ingegneria
2. Stack tecnico
3. Struttura cartelle
4. Moduli
5. Fasi F0-F5
6. Strategia di test
7. Prima prova a terra (milestone)
8. Rischi e mitigazioni
9. Regime multi-agente
10. Convenzioni
11. Definition of done
12. Cosa resta aperto
Appendici: A schemi JSON concreti, B bozza grammatica kernel, C comandi rapidi.

Conto righe mentre scrivo: punto a molto più di 400.

Dettagli su node:test e TypeScript: uso build con tsc e test su build. package.json scripts:

```json
{
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "typecheck": "tsc -p tsconfig.json --noEmit",
    "test": "npm run build && node --test \"build/tests/**/*.test.js\"",
    "test:unit": "npm run build && node --test \"build/tests/unit/**/*.test.js\"",
    "test:integrazione": "npm run build && node --test \"build/tests/integrazione/**/*.test.js\"",
    "test:e2e": "npm run build && node --test \"build/tests/e2e/**/*.test.js\"",
    "golden:verifica": "node build/tools/golden.js verifica",
    "golden:aggiorna": "node build/tools/golden.js aggiorna --conferma",
    "bench": "node build/tools/bench.js",
    "prova:terra": "node build/tools/prova-terra.js"
  }
}
```

Versione Node: richiedere Node >= 20.19 o la stessa di WhyLocalLM. Documento: verifica con `node -v`. Node 22 LTS consigliato.

tsconfig: target ES2022, module NodeNext, moduleResolution NodeNext, strict true, outDir build, rootDir "." includendo src, tests, tools.

Dipendenze runtime: tree-sitter o web-tree-sitter (decido: partire con web-tree-sitter WASM per evitare node-gyp su Windows, verificare le grammatiche wasm bundled; se i prebuild funzionano, tree-sitter nativo è più veloce. Decisione: F1 parte con `web-tree-sitter` + wasm delle grammatiche (nessuna compilazione C++, robusto su Windows). Se serve velocità dopo la misura, si valuta il binding nativo. Buona motivazione con fonte issue prebuild mancanti).
- tree-sitter-python, tree-sitter-javascript (per i wasm).
- zod per validare formati.
- fast-check per property-based (dev).
- Niente altro. Niente framework web, niente ORM, niente bundler.

Dev: typescript, @types/node, fast-check.

CLI: tools/whycode.ts con sottocomandi: studia, capisci, traduci, collassa, replay, report, memoria, prova-terra.

Ambiente Windows: uso `Set-ExecutionPolicy`? no. Comandi: `cd E:\Dev\WhyCode`, `npm install`, `npm run build`. PowerShell: attenzione a `\"` nei comandi con glob. `node --test "build/tests/**/*.test.js"` in PowerShell funziona perché il glob lo risolve Node stesso tra virgolette. Ok.

Modulo motore dettagli:
- cliente.ts: POST http://127.0.0.1:1235/v1/chat/completions, model "why-veloce" / "why-potente", timeout configurabile (default 120000), retry 2, mai cloud obbligatorio.
- Prompt: system corto in italiano, per task. Output vincolato GBNF: campo "grammar" nel body. Nota bug: con thinking models il grammar può entrare in conflitto (nota dal web: Qwen3.x thinking + grammar bug). Quindi: quando si usa grammar, forzare enable_thinking false (chat_template_kwargs.enable_thinking=false) e usare why-veloce. Questa è una regola dura del modulo motore.
- Fallback: se il server non risponde (health check con timeout 2s fallisce), si usa il percorso a regole pure. Il sistema non si blocca mai (requisito F0 nel PROGETTO).

Verifica/esecuzione codice generato: cartella di lavoro temp in E:\Dev\WhyCode\temp\esecuzione\<id>, copia codice, esegui con timeout 10s default, RAM guard: controllo os.freemem() > 1GB prima di eseguire (evita di bloccare il PC), niente rete per i test (regola: i test non usano internet), whitelist comandi: python, node, clang/gcc se presente, fermare su comandi sconosciuti. Registro di ogni esecuzione in registro/prove/<data>.jsonl.

Registro collassi: una riga JSONL per collasso:
```json
{"id":"CL-20261017-0001","ora":"2026-10-17T...","intento_hash":"sha256:...","vincoli":{...},"varianti":["V1","V2"],"scelta":"V1","motivo":"correttezza poi incastro","versione_regole":"0.3.0","input":"...","esito_verifica":"ok"}
```

Scheda linguaggio kb/linguaggi/python/scheda.json:
```json
{
  "nome": "python",
  "versione_studiata": "3.13",
  "grammatica": "tree-sitter-python (npm)",
  "uast_version": 1,
  "idiomi": ["..."],
  "trappole": ["indentazione significativa", "..."],
  "stile_default": {"indent": 4, "nomi": "snake_case"},
  "benchmark": [],
  "aggiornata": "2026-10-17"
}
```

Modello di comprensione:
```json
{
  "linguaggio": "zeta",
  "versione": 1,
  "intenti": [{"id": "I1", "descrizione": "leggi un numero e stampa il doppio", "test": ["2 -> 4"]}],
  "usi": [{"nome": "doppio", "input": ["numero"], "output": "numero"}],
  "flusso": ["letto", "calcolato", "stampato"],
  "effetti": ["stampa"],
  "incertezze": []
}
```

Kernel bozza .why:
```
INTENTO leggi file, togli righe vuote, scrivi risultato
VINCOLI
  lingua uscita: quella del repo
  stile: quello del repo
  test: forniti
USCITA
  codice + test verdi + benchmark
```
E una forma più programmatica? Il kernel è un linguaggio vero: serve grammatica minima a blocchi. Proposta:

```
# esempio.why
intento leggiFile {
  dato percorso: testo
  effetto leggi(percorso) -> testo
  funzione pulisci(testo) -> testo
  effetto scrivi(risultato)
}

vincoli {
  uscita: automatico
  test: forniti
}
```

Decisione F0, ma bozza concreta. Va bene: è una bozza da approvare.

Fasi con numeri:
- F0: 40 test minimi, 30 regole grammatica, 0 uso modello, 6 formati definiti.
- F1: 2 linguaggi tree-sitter, 3 mini linguaggi, soglie sopra.
- F2: 3 target, 30 intenti, soglie.
- F3: 100 collassi replay identici.
- F4: 2 coppie linguaggi.
- F5: 10 task, 15% numeri.

Multi-agente: tabella moduli/agenti, lock file formato, confine, revisione.

Adesso scrivo davvero. Deve essere lungo e completo. Uso il tool write.

Immagino ~700 righe. Ok. Scrivo con cura l'italiano semplice. Evito em dash. Uso "->" nei diagrammi okay. Niente emoji.

Attenzione: la regola "niente trattini lunghi (em dash)" ma i trattini normali nei path Windows vanno bene, e le frecce "->" ok.

Controllo: mai scrivere "—". Uso virgole, due punti, parentesi.

Scrivo il contenuto ora. Curo le tabelle markdown.

Anche: menzionare regola di misura WhyObliter (canary, stati OK/SALTATO/FALLITO, codici uscita 0/1/2) e riusarla nel report di WhyCode. Coerenza ecosistema.

Report: ogni comando produce REPORT con stati OK/SALTATO/FALLITO e codice di uscita 0/1/2, come wo.js. Bello: coerenza.

Golden files: tests/golden/<caso>/input + atteso. Verifica: `npm run golden:verifica`. Aggiorna solo con --conferma (come wo.js --conferma). Coerenza.

Log: registro/prove e log/esperimenti.jsonl style.

Definizione di done per fase: criteri verdi + REPORT archiviato + niente test rossi + documentazione aggiornata + annullabilità (git o backup).

Annullabilità: ogni operazione scrive su file in modo atomico (scrivi su .tmp poi rename), e prima di scrivere su file esistenti fuori dalle zone di lavoro fa backup .bak-<data> come fanno in WhyLocalLM (es. config.json.bak-s1). Regola ecosistema: backup prima di scrivere. Includo.

Ora scrivo. Poi alla fine: summary max 6 righe.

Devo anche verificare dopo la scrittura che il file esista? Il write conferma. Magari un read veloce di controllo o wc -l per contare righe. Faccio un `bash` con `(Get-Content ... | Measure-Object -Line).Lines` dopo. Il vincolo: non creare/modificare altri file. Contare righe è solo lettura. Ok.

Scrivo il documento.


[17/10 02:07:12] Ora verifico che il file esista e conto le righe (solo lettura, nessun altro file creato).


[17/10 02:07:20] 648 righe, ben oltre il minimo di 400. Il documento è scritto. Verifico velocemente che non ci siano em dash o emoji nel file? Potrei fare un grep rapido per em dash e emoji. Facciamo un check veloce con ripgrep se disponibile: cerco il carattere em dash U+2014 e U+2013.


[17/10 02:07:23] rg non esiste. Uso Select-String direttamente.


[17/10 02:07:26] Pulito. Ora il summary finale, massimo 6 righe. Cosa contiene il documento e cosa è rimasto aperto.
