# Ragionamento interno: SPEC-05 Ottimizzazione (@general subagent)


[17/10 02:03:49] Let me start by reading the PROGETTO.md file to understand the vision.

The task: write a single specification document E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md. I should read PROGETTO.md first, maybe do up to 3 web searches for specific details (SuperCoder, SwiftTrans, MLGO), then write the document. Only the write tool for that one file. No other file changes.

Let me read the project file first.


[17/10 02:03:52] I've read the PROGETTO.md. Now let me gather some specific details about SuperCoder and SwiftTrans with web searches (max 3). The key details I want:

1. SuperCoder (COLM 2026, arXiv 2505.11480) - how it works: retrieval from known optimization pairs, then execution-guided iterative refinement (edit and debug). Details about the methodology.
2. SwiftTrans (ICML 2026, arXiv 2606.17683) - candidate selection guided by efficiency: they generate multiple translation candidates and select based on performance? Details on how selection works.
3. Maybe measurement methodologies (pyperf, hyperfine) - but I know those well. Perhaps better to use third search on something else... Let me think.

Actually the task says "Fino a 3 ricerche web solo per dettagli specifici." I should do maybe 2-3 searches:
- SuperCoder methodology details (retrieval + execution-guided refinement with tests).
- SwiftTrans details (selection among candidates, what "efficiency-aware selection" means).

Let me also check the docs directory exists at E:\Dev\WhyCode\docs. The write tool will create... Actually write tool writes the file; if the docs dir doesn't exist it might fail. I can't create directories with write? The write tool says "Writes a file to the local filesystem" - I'm told to only use write tool for the file, no other files. Creating a directory is not creating a file, but the write tool may handle it. Let me check if docs directory exists first with Glob or read. I can use glob to check. That's not creating/modifying files, just reading. Fine.

Let me do the web searches in parallel plus a glob check.

Actually, let me batch: websearch SuperCoder, websearch SwiftTrans, and glob E:\Dev\WhyCode\docs\*.md.

Then write the document. The document must be at least 400 lines, in Italian, simple, short sentences, no em dashes, no emojis, tables, examples with plausible numbers declared as examples. Sections 1-12 as listed.

Let me do the searches now.


[17/10 02:04:01] The docs folder doesn't seem to have files, but does the folder exist? Let me check with read on the directory. Actually glob found no .md files. Let me check the directory itself exists so write doesn't fail.


[17/10 02:04:04] The docs folder exists. The three searches gave me solid detail on SuperCoder and SwiftTrans (plus TRACE on efficiency failures: 23.5% of correct translations are inefficient; failure categories: language construct mismatch 66.4%, data structure selection 20.5%, API/pattern 45.9% (those are sub-issues), algorithm discrepancy 11.9%, resource management 21.7%; stress tests matter).

Now I need to write the document: E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md

Requirements:
- Italian plain, short sentences. No em dashes. No emojis.
- Minimum 400 lines, very detailed, tables, real examples, plausible numbers declared as examples.
- Sections 1-12 exactly as listed, may add subsections.
- Another agent can implement optimization starting only from the document.
- The write tool: only this file. No other files.

Content plan (I'll write in Italian):

Title + header with metadata (versione, data, stato, dipendenze).

1. Scopo e regola d'oro
- Livello 4 of WhyCode. The promise "ottimizzazione notevole" must be measurable.
- Golden rule: optimize only with measure; never at the cost of correctness.
- Definitions: baseline, variante, candidato, speedup, regression.
- Non-goals: no micro-optimization without measure, no cloud requirement, etc.

2. Metodologia di misura
- Hardware di riferimento: PC di Whyed (2 GB VRAM, RAM limitata, Windows). Measurement on local machine.
- Benchmark harness: bench.py / bench.js / bench.c? Actually the harness should be neutral: a runner that measures time, memory, output size.
- Warmup: importance (JIT, caches, page cache). Default warmup: 3 runs, then N repetitions.
- Repetitions: default 7 (odd, mediana), min 5, max 15 for noisy. For very fast operations, run in a loop of K inner iterations to reach at least 50-100 ms per sample.
- Median and dispersion: median, MAD, IQR; report also min and max. Reject outlier runs? Use median robust; if MAD/median > 5%, warn and increase repetitions.
- Noise isolation: close background processes, no antivirus scanning during bench, use powershell process priority, avoid measuring while other WhyCode jobs run, serial bench (mutex lock file), cooldown, pin affinity maybe. Run benchmarks in a dedicated process, one benchmark at a time. Use subprocess isolation and fresh interpreter for each variant; disable GC variations (for Python: gc.disable() optional toggles). Ensure same input files, same working dir, same env vars, deterministic data (fixed seed).
- Timeout: per run timeout and total budget; SIGKILL; what happens if timeout: mark as failed/timeout and exclude.
- Fair timing across languages: what to measure: wall clock time from process start to exit, measured by the harness parent (not inside the program) for end-to-end; internal timer for the measured region (function-level). For Python: time.perf_counter(); Node: process.hrtime.bigint() or performance.now(); C: clock_gettime(CLOCK_MONOTONIC) or QueryPerformanceCounter on Windows. The harness uses same protocol: parent measures process wall time; inner hooks optional. Warmup per language: Python import overhead, Node JIT warmup, C compilation excluded from run time (compile once, measure binary). Memory: Python tracemalloc peak or psutil RSS; Node process.memoryUsage().rss + --max-old-space; C: RSS via psutil, or /proc/self/status on Linux; on Windows use GetProcessMemoryInfo. For portability: the harness measures peak working set of child process via OS counters (Windows: GetProcessMemoryInfo PeakWorkingSetSize; Linux: /usr/bin/time -v or wait4 rusage). This is the fairest cross-language approach.
- Table of protocol parameters with defaults.

3. Metriche complete
- Primary: tempo di esecuzione (wall, mediana), memoria di picco (peak RSS/working set), dimensione output (bytes of produced artifacts, e.g., file or stdout digest), throughput (operations/sec = n_items/time), latenza I/O (time spent reading/writing: count syscalls? simpler: bytes/sec on file read test; or wall time of I/O phase), metriche per caso (algoritmiche: numero di passaggi sui dati, numero di allocazioni, numero di chiamate).
- Table with metric, unit, how measured, when to use, common pitfalls.
- Counting algorithmic metrics: instrument code with counters (e.g., count loop iterations, comparisons). For Python: a counter in code; for C: compile with counters; or static estimate from AST. "Passaggi sui dati" = number of passes over the input; measured via instrumentation or derived from algorithm analysis. These metrics help avoid false speedups due to caching.

4. Meccanismo A: varianti multiple e selezione misurata (SwiftTrans style)
- Generate N variants (default N=3 level 1, 5 level 2, 8 level 3) with different "perspectives" (idioms, data structures, library choices, algorithmic approaches).
- Parallel in-context: different seeds/perspectives: "usa stile idiomatico", "usa libreria standard piu' veloce", "usa strutture dati migliori", "riscrivi l'algoritmo".
- Selection: all variants must pass correctness (tests + golden outputs); among correct ones, measure all; pick the best by score (default: speedup vs baseline with tie-breakers: memory, size).
- Pairwise comparison (DiffSelector analog) as fallback when N large and measure too costly: compare only top-k by static heuristics, then measure. Actually keep it simple: measure all correct candidates; the cost is bounded by budget.
- Ordinal guidance: rank by measured time; keep deterministic tie-break (hash of variant id) for determinism.
- Speedup calculation: t_base/t_var; if variance too high, re-measure.
- Record all variants in registro.

5. Meccanismo B: ottimizzazione guidata da esecuzione (SuperCoder/execution-guided)
- Loop: propose (LLM writes optimized version), execute (tests + measure), feed back (compiler errors, test failures, measured numbers), iterate.
- Feedback includes: pass/fail, error messages, diff of outputs, measured speedup, hotspots (profile info).
- Best-of-N + iterative refinement combined. Budget: max iterations and time.
- Reward-like selection: only candidates that pass 100% tests are considered; speedup as reward.
- Profiling as input: measure hotspots first (cProfile etc), so the model optimizes the right thing.
- Iteration cap: default 5 (level 2), with early stop if two consecutive iterations fail to improve by >2%.
- Guardrail: never accept candidate that fails tests; keep history.

6. Meccanismo C: catalogo di regole di ristrutturazione (at least 20 rules, for Python, JS, C)
Each rule: nome, quando si applica, esempio prima/dopo, guadagno tipico atteso, rischio.

Let me design 24 rules (8 per language or mixed):

Python:
1. P01 Usare comprehension invece di loop con append (list comp).
2. P02 Usare set/dict per lookup invece di lista "in" (O(n) -> O(1)).
3. P03 Collezioni: usare collections.defaultdict/Counter invece di get+check manuali.
4. P04 join invece di concatenazione in loop ("" .join).
5. P05 usare local alias per funzioni/metodi dentro loop caldi (append = lst.append).
6. P06 evitare attributi in loop caldo: precalcolare (es. attr = obj.attr).
7. P07 usare enumerate/zip invece di index access con range(len()).
8. P08 generare con generator per flussi grandi invece di materializzare liste.
9. P09 usare bisect per ricerche in liste ordinate invece di scansione.
10. P10 usare numpy/pandas solo se il guadagno misurato giustifica il costo di import (vettorizzazione).
11. P11 string formatting: f-string/format invece di concatenazione ripetuta.
12. P12 usare lru_cache/memoization per funzioni pure ripetute.

JavaScript:
13. J01 preallocare array (new Array(n)) e indicizzare invece di push in loop caldi.
14. J02 usare Map/Set invece di oggetti per chiavi non stringa o lookup frequenti.
15. J03 evitare allocazione di oggetti/chiusure in loop caldi (riusare).
16. J04 usare for of / for classico su array grandi ma su array monomorfici, evitare forEach con callback in hot path.
17. J05 precalcolare length di array in loop (cache arr.length) per V8 storici... Actually modern V8 handles it; keep with note.
18. J06 usare TypedArray (Float64Array, Uint8Array) per dati numerici grandi.
19. J07 I/O: usare stream invece di fs.readFileSync per file grandi; o sync dentro un batch.
20. J08 evitare JSON.parse/stringify in loop; parse una volta.

C:
21. C01 compile flags: -O2/-O3 -march? Careful: measure; add same flags for baseline and variant (fairness). Actually baseline and variant compiled with same flags specified by protocol (e.g., -O2). Rule: usare il flag giusto misurato.
22. C02 ridurre allocazioni dinamiche: array su stack o riuso buffer, arena.
23. C03 I/O: buffered I/O (fread a blocchi) invece di fgetc in loop.
24. C04 ordinare e usare bsearch invece di ricerca lineare; qsort.
25. C05 passare per puntatore strutture grandi, evitare copie.
26. C06 unroll di loop piccoli solo se misurato (rischio: icache).
27. C07 usare memset/memcpy invece di loop di copia.
28. C08 -ffast-math? No: changes semantics; list as risk. Maybe include with caution "non applicare senza test numerici".

Also cross-language:
29. X01 memoization / caching risultati ripetuti.
30. X02 cambiare struttura dati (hash vs lista).
31. X03 ridurre passaggi sui dati (una passata invece di tre).
32. X04 algorithm change (O(n^2) -> O(n log n)).

I need at least 20; I'll do ~24 in a big table plus a few detailed with before/after code. For each rule in a table: nome, si applica quando, guadagno tipico atteso (example numbers declared as examples), rischio. Then a few detailed examples with code before/after.

7. Guardrail
- Correctness first: golden tests + property tests; 100% pass required; outputs compared (hash, tolerance for float).
- Never regressions: a variant is accepted only if speedup >= threshold (default 1.05) OR other metric improves without worsening time beyond tolerance (e.g., memory -20% with time within 3%). No-regression rule on the other metrics.
- Rollback automatico: keep baseline; apply patch only if accepted; registry records; git-like patch store; if any test fails after apply, rollback.
- Budget: per-attempt time, max attempts, max total time (e.g., degree 1: 2 min; degree 2: 10 min; degree 3: 30 min), per-run timeout.
- Registro: ogni tentativo recorded (log JSONL) with fields: id, timestamp, input hash, variant id, patch, tests result, metrics, decision, reason.
- Table of budgets.

8. Livelli di aggressivita'
- L1 conservativo: only safe rules (P01-P04...), N=2 variants, no algorithm changes, single pass. Use when code is critical/shared.
- L2 standard: default. Rules catalog fully, N=5, iterative refinement max 3, algorithm changes only if measured and localized.
- L3 spinto: N=8, iterative up to 6, algorithmic rewrites allowed, data structures changes, library swaps, C flags. Requires explicit user opt-in per file/repo.
- Table: livello, varianti, iterazioni, regole ammesse, budget tempo, rischi, quando usarlo. Opt-in rules: e.g. changing public API signature forbidden at any level.

9. Report di ottimizzazione
- Exact format: header (input, baseline hash, date, livello, macchina, versione regole), table before/after: metrica, prima, dopo, delta, verdetto. Plus per-run dispersion, environment fingerprint, note.
- Example compiled realistic: e.g., Python script reading a 200 MB CSV, before 12.4 s, after 8.9 s, memory 480 MB -> 310 MB etc. Declared as example. Machine: Whyed's PC.
- Verdict taxonomy: OTTIMIZZATO, NEUTRO, RIFIUTATO (correctness), RIFIUTATO (regressione), TIMEOUT.

10. Benchmark standard di WhyCode
- Same machine fingerprint (CPU, RAM, OS build, Python/Node/gcc versions). Store machine.json fingerprint; benchmarks comparable only within same fingerprint.
- Fixed protocol version: PROTOCOLLO-1; changes bump version; results comparable only same protocol version + same rules version.
- Benchmark suite: WhyCode-Bench micro (small tasks per language) + real tasks. Cases fixed with golden outputs, fixed data seeds, generate data with fixed seed and store hash.
- Anti self-deception: held-out inputs; adversarial cases (worst case, not only easy); stress inputs (large sizes like TRACE's stress tests); no tuning per test; forbidden to change input data; check for caching tricks: verify output hash and count work; rotate test order; compare against baseline run in the same session; statistical significance: require improvement > dispersion (median delta > 2*MAD); occasional blind runs: re-run baseline after variant to check drift.
- Table of anti-cheat checks: cheat, detection, sanction (reject + registry note).

11. Esempi completi (at least 3 real cases with numbers declared as examples)
- Case 1: lettura file grande e contare/aggregare (Python): CS v 200 MB, baseline 12.4s -> after csv module/read in blocks/built-in aggregates 3.1s. Maybe "leggere un log da 500 MB, contare righe con errore": from "riga per riga con .readlines() e startswith" to streaming + str.count? Realistic: baseline: readlines() + loop 22.8 s, 1.3 GB RAM; optimized: iterate line by line + early filter with str.startswith on bytes? Let's craft numbers.
- Case 2: ciclo su lista con lookup "in" O(n^2) -> set: 50k items, from 9.7 s to 0.05 s. Example numbers.
- Case 3: chiamate ripetute a funzione pura (fibonacci o normalizzazione) -> lru_cache: 6.2s -> 0.02s.
- Case 4 (JS): JSON parse in loop on 100k records -> parse once: 4.8s -> 1.1s.
- Case 5 (C): fgetc loop on 100 MB file -> fread 64KB blocks: 5.9s -> 0.8s.
Each case: input, before (with code), after (with code), table of numbers, verdict, risks checked, registry record sample.
Numbers declared: "numeri illustrativi, da rimpiazzare con misure vere al primo run".

12. Decisioni aperte e alternative scartate
- Open: N default; statistical test choice (MAD vs bootstrap); whether to use GPU/ONNX for measuring? no. Whether LLM in the loop for L1 (rules only) or always; how to handle nondeterministic code; how to measure "dimensione output" for programs without file output; affinity/cpu pinning practicality on Windows; how to handle multi-language micro-benchmark; energy measurement (skip).
- Scartate: ottimizzare senza baseline (blind optimization), usare solo profiler senza misura end-to-end, compilare con flag diversi tra baseline e variante (sleale), PGO/subcompiler per C (fuori scope iniziale), -ffast-math (semantica), riscrivere tutto con NumPy sempre (dipendenza), confronto con macchine diverse (non comparabile), benchmark remoti/cloud (viola locale), auto-tuning su test set (overfitting), con allocatori custom, threading come prima scelta (misura rumorosa su PC condiviso), usare GPU. Alternative: hyperfine tool, pyperf; why custom harness: integrazione registro + multi-linguaggio.

Add appendices: A) formato registro JSONL; B) comandi/CLI sketch; C) checklist di accettazione.

Also cross references: SPEC numbering: the doc is SPEC-05. Mention links to other SPEC docs presumably exist (SPEC-00?). I shouldn't invent too many. I'll reference "PROGETTO.md" and Livello 2 (collasso) and Livello 5 (memoria). Keep.

Minimum 400 lines. I'll aim for ~700-800 lines. Must be careful: no em dashes (—). Use ": " or parentheses. No emojis. Italian simple, short sentences.

Numbers: declare "esempi illustrativi" clearly.

Let me also define score formula and determinism: selection function deterministic: sort candidates by (correctness=all pass, measure score, tie-break by variant index). Same input + same rules version -> same choice. Measurements introduce noise so determinism of measurement selection: to keep determinism, the collapse of measurement-based selection uses the measured values recorded in registro; replay uses recorded numbers.

Let me think about the harness design more concretely for implementability:
- Language support adapters: each language has an adapter with: compile cmd, run cmd, env, internal timer snippet, memory measure method.
- CLI: whycode bench --case case.py --baseline --out report.json; actually as implementation sketch not final syntax. State it's a sketch.
- Measurement flow: prepare (compile), warmup K runs, then N measured runs, collect wall times from parent, collect peak memory via OS API, verify output hash each run, compute stats.
- Timeout: per run (default max(60s, 20*median_expected)), total per bench (budget).
- Isolation: mutex file lock E:\Dev\WhyCode\.bench.lock; refuse concurrent runs; set process priority; optional stop of known noise processes? Only ask user; use "modalita' silenzio" checklist. Also measure noise floor: run a calibration task (fixed workload) before and after; if noise floor drift > 5%, warn.

Calibration: a canonical calibration micro-workload (e.g., 50M integer sum in each language) used to detect machine state drift; results normalized? No: just drift detection, not normalization (normalization risky). Compare calibration within session.

Peak memory measurement on Windows: GetProcessMemoryInfo (PeakWorkingSetSize) via psutil child monitoring, sample RSS at intervals (e.g., every 10 ms) and take max; caveat sampling may miss spikes; for Python use tracemalloc as complementary.

Fair cross-language time: measure wall of process including interpreter startup? For "tempo di esecuzione" define two levels: T_wall (process, includes startup) and T_core (region measured internally). Default report uses T_core for algorithm comparison, T_wall for CLI tool endpoints. Both recorded. Table.

Rules catalog: need at least 20 rules with: nome, quando si applica, esempio prima/dopo (in the detailed section for maybe 6-8 rules; in the table a compact before/after textual), guadagno tipico atteso, rischio. The table can have short before/after expressions. Let me draft 24 rules:

Python (P01-P10):
P01 Comprehension al posto di loop con append. Quando: costruzione lista da trasformazione. Prima: `out=[]; for x in xs: out.append(f(x))`. Dopo: `out=[f(x) for x in xs]`. Guadagno tipico: 1.3x-2x. Rischio: basso; memoria se lista grande (usare generator).
P02 set/dict per appartenenza. Prima: `if x in lista` in loop. Dopo: `s=set(lista)` poi `in s`. Guadagno: da O(n) a O(1); es. 100k elementi: 50x-5000x su lookup. Rischio: basso; spazio extra; ordine perso; valori unhashable.
P03 join invece di += in loop. Guadagno 5x-50x su stringhe grandi. Rischio: basso.
P04 defaultdict/Counter invece di get manuale. Guadagno 1.2x-1.6x; rischio basso.
P05 alias locale di funzioni in loop caldo. Guadagno 1.1x-1.5x; rischio: micro-leggibilita'.
P06 memoizzazione con functools.lru_cache su funzioni pure. Guadagno fino a 100x+ se chiamate ripetute; rischio: memoria, funzioni non pure, argomenti hashable.
P07 enumerate/zip invece di range(len()). Guadagno 1.2x-2x; rischio: basso.
P08 generatore al posto di lista materializzata quando si consuma una volta. Guadagno: memoria -90% su flussi grandi; rischio: lista riusata piu' volte.
P09 bisect per lista ordinata. Guadagno: da O(n) a O(log n); rischio: lista deve restare ordinata.
P10 vettorizzazione con array (array module o numpy se presente). Quando: operazioni numeriche su grandi volumi. Guadagno 5x-100x; rischio: dipendenza, import cost, dtype.

JavaScript (J01-J07):
J01 Map/Set al posto di oggetti per lookup frequenti e chiavi non stringa. Guadagno 1.5x-4x; rischio basso.
J02 preallocare e indicizzare array invece di push/grow in loop estremi. Guadagno 1.2x-2x; rischio: cambiare forma array; mantenere lunghezza.
J03 evitare allocazioni in loop caldo (oggetti, chiusure, regex new). Guadagno 1.3x-3x; rischio: codice meno chiaro.
J04 TypedArray per dati numerici. Guadagno 2x-10x; rischio: conversione ai bordi.
J05 stream o readFileSync una volta invece di letture per riga con chiamate async seriali su file grandi. Guadagno 3x-20x; rischio: gestione errori, backpressure.
J06 parse JSON una volta e riuso, niente JSON.parse in loop. Guadagno 2x-50x; rischio: mutazioni condivise.
J07 cache length? Modern V8 makes it neutral. Instead: J07 evitare closure capture in forEach di hot path, preferire for...of. Hmm. Better J07: riusare buffer/risultato (riusare array, clear invece di riallocare). Guadagno 1.2x-2x. Rischio: stato riusato per errore.

C (C01-C08):
C01 flag di compilazione adeguati e misurati (-O2, opz. -O3). Guadagno 1.1x-3x; rischio: bug latenti da UB emergono; baseline e variante con stessi flag.
C02 I/O bufferizzato (fread a blocchi) al posto di fgetc. Guadagno 5x-30x; rischio: gestione parziale/errori.
C03 ridurre malloc/free in loop (riuso buffer, arena). Guadagno 1.5x-10x; rischio: uso dopo free, corruzione.
C04 memset/memcpy al posto di loop di copia. Guadagno 2x-10x; rischio: sovrapposizione (usare memmove).
C05 passare puntatori a struct grandi, niente copie. Guadagno 1.2x-5x; rischio: aliasing, const correctness.
C06 qsort/bsearch al posto di ordinamento/ricerca scritti a mano. Guadagno 5x-50x; rischio: comparatore sbagliato.
C07 loop unrolling solo se misurato. Guadagno 1.1x-1.5x; rischio: icache, codice gonfio, il compilatore lo fa gia'.
C08 librerie: usare funzioni standard ottimizzate (strstr, memchr) al posto di loop manuali. Guadagno 2x-20x; rischio: semantiche di bordo.

Cross (X01-X04):
X01 ridurre il numero di passaggi sui dati (una passata). Guadagno 1.5x-3x; rischio: logica piu' complessa.
X02 cambiare struttura dati (lista -> hash, array -> albero). Guadagno: dipende dalla complessita', da 2x a 1000x; rischio: memoria, ordine.
X03 cambiare algoritmo (O(n^2) -> O(n log n), DP). Guadagno: cresce con n; rischio alto: richiede test forti.
X04 cache su disco/in memoria dei risultati intermedi. Guadagno 5x-100x su ricalcoli; rischio: invalidazione, spazio.

That's 10+7+8+4 = 29 rules. Great, well above 20. The table will be large; but "Per ogni regola: nome, quando si applica, esempio prima/dopo, guadagno tipico atteso, rischio". I can put these all in tables (big tables), plus detailed before/after code for ~8 rules. Wait, requirement says for every rule example before/after. In compact table I can include short code snippets inline. That's doable: columns: ID, Nome, Quando, Prima, Dopo, Guadagno tipico, Rischio. Big but fine. Code with pipes in tables: I need to escape pipes in code (a | b) as \| or use Math? In markdown tables, pipe inside code spans still breaks the table unless escaped with \|. I'll avoid pipes in snippets, or use "or" wording. Keep snippets short.

Maybe better structure: for each language, a table with columns: ID, Nome, Quando, Guadagno, Rischio; and then detailed examples (Prima/Dopo blocks) for representative rules (say 6-9 rules, 2-3 per language) with real code blocks. But requirement: "Per ogni regola: nome, quando si applica, esempio prima/dopo, guadagno tipico atteso, rischio." To be safe, include a short "prima/dopo" one-liner in the table for every rule. Then a detailed subsection for some. One-liners must avoid pipes: use `[...]` and no boolean-or. Python "or" is fine; only | character is an issue. In JS `||` contains pipes: avoid in table, use different example or write `or`. Let me write JS snippets avoiding `||`: use `?? 0`? that has pipes too (?? no, ?? is question marks, that's fine!). `??` is fine. `&&` fine. Avoid `||`.

C snippets with pointers `*p` fine. Type `int *` fine.

Now section 2 detail: harness, fairness across languages:
- Table "protocollo": warmup 3, runs 7, min sample duration 50 ms, outlier policy: median + MAD, dispersion threshold, timeout, priority, lock.
- Inner timer snippets for each language (code blocks):
Python:
```
import time
t0 = time.perf_counter()
# regione misurata
t1 = time.perf_counter()
print(f"MISURA {t1 - t0:.6f}", file=sys.stderr)
```
Node:
```
const t0 = process.hrtime.bigint();
// regione
const t1 = process.hrtime.bigint();
console.error(`MISURA ${Number(t1 - t0) / 1e6}`);
```
C:
```
#include <time.h>
struct timespec t0, t1;
clock_gettime(CLOCK_MONOTONIC, &t0);
/* regione */
clock_gettime(CLOCK_MONOTONIC, &t1);
double ms = (t1.tv_sec - t0.tv_sec) * 1e3 + (t1.tv_nsec - t0.tv_nsec) / 1e6;
```
On Windows, CLOCK_MONOTONIC exists in newer MSVC with compatibility; mention QueryPerformanceCounter as Windows alternative. min core time 50 ms rule via inner repetitions.

Memory measurement:
- parent sampling every 10 ms peak working set; plus in-process: Python tracemalloc, Node process.memoryUsage()/v8.getHeapStatistics, C GetProcessMemoryInfo.
- report peak as max of sampling; caveat.

Noise isolation: checklist (close Chrome, no renders, WhyCode bench lock, mutex, priority high, quiet mode, calibration before/after).

Determinism note: measurement has noise; the collapse uses recorded measurements in the registry; replays reuse recorded numbers.

Section 4: SwiftTrans analogy: MpTranslator -> "generatore multi-prospettiva"; DiffSelector -> "selettore misurato". Their findings: translated programs often slower, prompt-only not enough; our adaptation: generate diverse variants, measure, select. Note their DiffSelector is LLM-judge pairwise linear-time selection; ours: measurement-based selection with static judge as pre-filter only. Include the facts: m=10 demonstration sets -> 10 candidates; we adapt: N by level. Highlight key fact: correctness -> efficiency ordering matters.

Section 5: SuperCoder facts: reward 0 if any test fails, else speedup; Best-of-N; iterative refinement feeding compiler errors/test failures/performance; 1.46x average over gcc -O3 with RL fine-tuned 7B; iterative refinement beats best-of-N at higher iterations (opus 1.68x at 6 iterations vs 1.59x best-of-4). Adaptations for WhyCode: no RL (local, small), use prompt-based loop with WhyLocalLM; strict all-or-nothing correctness gate; feedback includes errors, diffs, measured time; early stop rules.

Section 10 benchmark: mention TRACE finding: 23.5% of correct translations notably inefficient; reason categories: language construct mismatch (66.4%), algorithm discrepancy (11.9%), resource management (21.7%); stress tests essential (example 11.20s vs 0.02s revealed only under stress input). Use these to design WhyCode-Bench with stress inputs. These are from search results (ACL 2026). Good.

Now let me draft the full document in Italian. Length: aim 700-850 lines. Sections numbered 1-12 with subsections like 2.1 etc. Also appendices after 12 (allowed: "puoi aggiungere sotto-sezioni, non togliere sezioni").

Careful rules: no em dash (—) anywhere. Use colons, parentheses. No emojis. Short sentences. Italian.

Also: "Fino a 3 ricerche web solo per dettagli specifici." I did 2. Could do 1 more for MLGO details? MLGO: inlining-for-size, register allocation, RL; "up to 7% size reduction", "rival commercial heuristics". The PROGETTO.md already summarizes: "fino a -7% dimensione". Might be enough without a third search. Or search pyperf/hyperfine best practices? I know: warmups, rerun, measure wall time, discourage microbenchmark pitfalls; hyperfine uses shell; pyperf: --rigorous, calibrates. I can cite them as existing tools in "alternative scartate" without search, since I know them. I think that's fine and keeps within budget. Actually, let me do one more quick search for MLGO to cite accurately (inlining for size, register allocation, deployed in LLVM; RL with policy gradient; 7% size; regalloc). It's one of the named inspirations. Let me do it.

Actually the constraint says "Fino a 3 ricerche web solo per dettagli specifici." I have 1 remaining. MLGO details are relevant for section 6 intro and for rule catalog inspiration. Let me use it.


[17/10 02:04:53] I have all the material I need. Now I write the document. It must be:

- E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md
- Italian, simple, short sentences
- No em dashes, no emojis
- Min 400 lines, detailed, tables, examples with plausible numbers declared as examples
- 12 sections as specified
- Only this file with write tool

Let me compose carefully. I'll aim for around 800+ lines. Let me write it in one go with the write tool.

Structure:

```
# SPEC-05: Ottimizzazione con misura (Livello 4 di WhyCode)

Metadati (versione, data, stato, fonti, dipendenze)

## 1. Scopo e regola d'oro
### 1.1 Cosa fa questo livello
### 1.2 La regola d'oro
### 1.3 Definizioni (baseline, variante, candidato, speedup, regressione)
### 1.4 Cosa NON e' questo livello (non-obiettivi)

## 2. Metodologia di misura
### 2.1 Principi
### 2.2 La macchina di riferimento
### 2.3 Il ciclo di misura (fasi)
### 2.4 Warmup e ripetizioni
### 2.5 Mediana e dispersione
### 2.6 Isolamento dal rumore
### 2.7 Timeout e fallimenti
### 2.8 Tempo in modo equo tra Python, Node.js e C (inner timer code)
### 2.9 Memoria di picco
### 2.10 Calibrazione
### 2.11 Tabella parametri del protocollo

## 3. Metriche complete
### 3.1 Metrica primaria: tempo di esecuzione
### 3.2 Memoria di picco
### 3.3 Dimensione output
### 3.4 Throughput
### 3.5 Latenza I/O
### 3.6 Metriche per caso (algoritmiche)
### 3.7 Tabella riassuntiva metriche

## 4. Meccanismo A: varianti multiple e selezione misurata
### 4.1 Idea (SwiftTrans)
### 4.2 Generazione multi-prospettiva
### 4.3 Selezione misurata
### 4.4 Formula di punteggio
### 4.5 Determinismo della selezione
### 4.6 Parametri per livello

## 5. Meccanismo B: ottimizzazione guidata da esecuzione
### 5.1 Idea (SuperCoder)
### 5.2 Il ciclo proponi, esegui, misura, correggi
### 5.3 Cosa entra nel feedback
### 5.4 Profilazione prima delle modifiche
### 5.5 Criteri di arresto
### 5.6 Regole a prova di allucinazione

## 6. Meccanismo C: catalogo delle regole di ristrutturazione
### 6.1 Come si legge il catalogo
### 6.2 Regole Python (P01..P10) table with prima/dopo
### 6.3 Regole JavaScript (J01..J07)
### 6.4 Regole C (C01..C08)
### 6.5 Regole trasversali (X01..X04)
### 6.6 Esempi dettagliati prima/dopo (some code blocks)
### 6.7 Regole vietate o sospette

## 7. Guardrail
### 7.1 Correttezza prima di tutto
### 7.2 Mai regressioni
### 7.3 Rollback automatico
### 7.4 Budget
### 7.5 Registro dei tentativi
### 7.6 Cosa non si tocca mai

## 8. Livelli di aggressivita'
### 8.1 Livello 1 conservativo
### 8.2 Livello 2 standard
### 8.3 Livello 3 spinto
### 8.4 Tabella comparativa
### 8.5 Quando usare quale

## 9. Report di ottimizzazione
### 9.1 Formato
### 9.2 Campi
### 9.3 Esempio compilato
### 9.4 Verdetti

## 10. Benchmark standard di WhyCode
### 10.1 Macchina e protocollo fissi
### 10.2 Suite WhyCode-Bench
### 10.3 Confronti tra sessioni
### 10.4 Come si evita l'autoinganno
### 10.5 Tabella dei trucchi e delle contromisure

## 11. Esempi completi
### 11.1 Caso 1: lettura di un file grande in Python
### 11.2 Caso 2: ciclo con lookup su lista in Python
### 11.3 Caso 3: chiamate ripetute (memoizzazione)
### 11.4 Caso 4: JSON in loop in JavaScript
### 11.5 Caso 5: I/O carattere per carattere in C

## 12. Decisioni aperte e alternative scartate
### 12.1 Decisioni aperte
### 12.2 Alternative scartate

## Appendice A: record del registro (formato)
## Appendice B: comandi del harness (bozza)
## Appendice C: checklist di accettazione
## Riferimenti
```

Numbers: declare "tutti i numeri in questo documento sono esempi illustrativi, non misure reali. Vanno rimpiazzati al primo run."

Let me now write out the document fully. I need to be careful with:
- No em dash: I won't use the character "—". I can use "-" hyphen when needed but better to avoid dashes altogether mostly; hyphens in words like "before/after" fine. Actually instructions say "Niente trattini lunghi (em dash): usa i due punti o le parentesi." So only em dash banned; regular hyphen okay. I'll avoid both where easy.
- No emojis.
- Tables with pipes: avoid `|` inside code snippets in tables. In the rule tables, "Prima" and "Dopo" snippets: I must avoid the pipe character inside. Python boolean or is `or`, fine. JS: avoid `||`, use `??` or restructure. In detailed code blocks outside tables, pipes are fine (no table). Avoid pipes in tables anyway.

Line count: I'll write generously. Let me draft.

Important details to include for implementability:
- Exact measurement protocol with numbers: warmup 3, runs 7, min inner duration 100 ms for core timers, calibration.
- File formats: report JSON schema, registry JSONL fields.
- Score formula: score = speedup_time weighted with priority; e.g. score = (t_base/t_var) when time is the goal; tie-breakers: peak memory ratio, output size ratio; reject if any metric worsens beyond tolerance unless improvement target metric gain >= threshold. Simpler: primary metric selection per task: time (default), memory if time equal within noise (delta <= 2*MAD).
- Acceptance rule: accepted if all tests pass AND (speedup >= 1.05) AND no other metric worse by more than 10% (configurable). Or if task objective is memory: memory reduced >= 10% and time not worse than 5%.
- Threshold defaults in table.

For fairness in C compile flags: baseline and candidate compiled with the same flags. Flag changes are themselves a candidate variant, measured. Since baseline should be "what the repo has", the repo flags are baseline; a flags variant must be measured against it.

Include SuperCoder facts with citation: reward 0 if any test fails else speedup; best-of-N; iterative refinement feeding compile errors/test failures/performance; pipeline: base model 61.4% correctness 1.10x; fine-tuned 95.0% 1.46x; best-of-8 1.93x average; opus at 6 iterations 1.68x. We adapt without RL: prompt loop + WhyLocalLM.

SwiftTrans facts: MpTranslator generates diverse candidates via parallel ICL (m=10 sets, K=3 examples each = 10 candidates); DiffSelector pairwise LLM judge with linear-time selection; findings: translated code slower, prompt engineering alone insufficient; SwiftBench has programs with inefficiency issues. Our adaptation: our selector is measurement-first, the LLM judge only as static pre-filter to reduce measurement cost when N is large.

MLGO facts: replaced heuristics in LLVM with ML models; inlining-for-size up to 7% size reduction vs -Oz; also regalloc for performance; separation of correctness-preserving decisions from optimization decisions; interactive mode for continuous improvement. Our adaptation: separation correctness vs optimization as design principle; registry + memory cards feed improvement over time (like the interactive channel); source-level rules instead of IR.

TRACE facts (from search 2): 23.5% of correct translations notably inefficient; causes: language construct mismatch 66.4%, resource management 21.7%, algorithm implementation discrepancy 11.9%; stress tests reveal gaps (11.20 s vs 0.02 s). Use in section 10 and 3 (stress inputs).

Now the writing. I'll write the whole file content now. Let me be methodical and produce quality Italian, short sentences.

Also add "come si misura in modo equo tra linguaggi" details: same input data, same output requirement, exclude compilation from measurement, include interpreter startup only in wall metric, inner region timer, min duration via repetition loops, OS-level peak memory for all.

Indonesian skill was irrelevant; go ahead.

Also, the doc says "minimo 400 righe" - I'll target ~850-950 lines. Let me write.

Careful: tables need to be correct markdown. In table cells with code, use backticks. Avoid pipe chars in cell content.

Let me draft the rule tables.

Python rules table columns: ID, Nome, Quando si applica, Prima, Dopo, Guadagno tipico, Rischio.

P01 comprehension:
- Prima: `out = []; for x in xs: out.append(f(x))`
- Dopo: `out = [f(x) for x in xs]`
- Guadagno: 1,3x a 2x
- Rischio: basso; con liste enormi usare un generatore (P08)

P02 set per lookup:
- Prima: `if x in lista:` dentro ciclo; `lista.index(x)`
- Dopo: `s = set(lista)` e poi `if x in s:`
- Guadagno: da O(n) a O(1); su 100k elementi: da 50x a 5000x sui lookup
- Rischio: basso; serve memoria extra; elementi devono essere hashable

P03 join:
- Prima: `s = ""` poi `s += pezzo` nel ciclo
- Dopo: `s = "".join(pezzi)`
- Guadagno: 5x a 50x su stringhe grandi
- Rischio: basso

P04 Counter/defaultdict:
- Prima: `d[k] = d.get(k, 0) + 1`
- Dopo: `d = collections.Counter(iterable)`
- Guadagno: 1,2x a 1,6x
- Rischio: basso

P05 alias locale:
- Prima: nel ciclo caldo `ris.append(v)`
- Dopo: `append = ris.append`; nel ciclo `append(v)`
- Guadagno: 1,1x a 1,5x
- Rischio: basso, meno leggibile

P06 memoizzazione:
- Prima: funzione pura chiamata con gli stessi argomenti
- Dopo: decoratore `functools.lru_cache(maxsize=None)`
- Guadagno: fino a 100x e oltre con molte chiamate ripetute
- Rischio: memoria; solo funzioni pure; argomenti hashable

P07 enumerate/zip:
- Prima: `for i in range(len(xs)): v = xs[i]`
- Dopo: `for i, v in enumerate(xs):`
- Guadagno: 1,2x a 2x
- Rischio: basso

P08 generatore:
- Prima: `righe = [riga.strip() for riga in f]` poi loop
- Dopo: espressione generatore `(riga.strip() for riga in f)`
- Guadagno: memoria picco -80% a -95% su flussi grandi
- Rischio: il flusso si consuma una volta sola

P09 bisect:
- Prima: scansione lineare di lista ordinata
- Dopo: `bisect.bisect_left`
- Guadagno: da O(n) a O(log n)
- Rischio: lista deve restare ordinata

P10 vettorizzazione:
- Prima: loop Python su numeri
- Dopo: `array` della stdlib o numpy se il progetto lo ha gia'
- Guadagno: 5x a 100x su volumi grandi
- Rischio: dipendenza, costo import, dtype; misurare anche l'import

JS rules:
J01 Map/Set:
- Prima: `if (migliaia di chiavi dinamiche in oggetto)`; `obj[k]`
- Dopo: `new Map()` o `new Set()`
- Guadagno: 1,5x a 4x sui lookup frequenti
- Rischio: basso; Map non si serializza da sola in JSON

J02 preallocare array:
- Prima: `arr = []` poi `arr.push(x)` in loop da milioni
- Dopo: `arr = new Array(n)` poi `arr[i] = x`
- Guadagno: 1,2x a 2x
- Rischio: basso; attenzione a buchi nell'array

J03 niente allocazioni in loop caldo:
- Prima: oggetto nuovo, chiusura nuova o regex nuova dentro il ciclo
- Dopo: creati una volta fuori, riuso
- Guadagno: 1,3x a 3x
- Rischio: stato condiviso per errore

J04 TypedArray:
- Prima: array di numeri normale
- Dopo: `Float64Array` o `Uint8Array`
- Guadagno: 2x a 10x
- Rischio: conversioni ai bordi; niente metodi array

J05 stream invece di letture seriali:
- Prima: letture async una per riga o `readFileSync` in loop
- Dopo: un solo `readFileSync` o uno stream con chunk
- Guadagno: 3x a 20x su file grandi
- Rischio: gestione errori e backpressure

J06 parse una volta:
- Prima: `JSON.parse` dentro il ciclo
- Dopo: parse una volta, riuso dell'oggetto
- Guadagno: 2x a 50x
- Rischio: mutazioni condivise dell'oggetto

J07 riuso dei risultati:
- Prima: riallocare array/risultato a ogni chiamata calda
- Dopo: riusare il buffer e svuotarlo
- Guadagno: 1,2x a 2x
- Rischio: stato residuo tra chiamate

C rules:
C01 flag misurati:
- Prima: compilazione senza ottimizzazione o -O1
- Dopo: -O2 (o -O3 se misurato meglio; stessi flag per baseline e variante)
- Guadagno: 1,1x a 3x
- Rischio: bug latenti (undefined behavior) emergono con -O2

C02 I/O bufferizzato:
- Prima: `fgetc` in ciclo
- Dopo: `fread` a blocchi (64 KB esempio)
- Guadagno: 5x a 30x su file grandi
- Rischio: gestione letture parziali

C03 meno malloc/free:
- Prima: malloc/free dentro il ciclo
- Dopo: buffer riusato, arena, o stack
- Guadagno: 1,5x a 10x
- Rischio: use-after-free, corruzione

C04 memset/memcpy:
- Prima: ciclo di copia manuale
- Dopo: `memcpy` o `memmove` se le zone si sovrappongono
- Guadagno: 2x a 10x
- Rischio: sovrapposizione con memcpy (usare memmove)

C05 niente copie di struct:
- Prima: passaggio per valore di struct grandi
- Dopo: puntatore const
- Guadagno: 1,2x a 5x
- Rischio: aliasing, const correctness

C06 qsort/bsearch:
- Prima: ordinamento a bolle o ricerca lineare scritti a mano
- Dopo: `qsort`, `bsearch`
- Guadagno: 5x a 50x
- Rischio: comparatore scritto male

C07 unroll misurato:
- Prima: unroll "a occhio"
- Dopo: solo se il profilo mostra il guadagno; confronto misurato
- Guadagno: 1,1x a 1,5x
- Rischio: icache, codice gonfio; spesso il compilatore lo fa gia'

C08 funzioni standard:
- Prima: ciclo manuale per cercare una sottostringa o un byte
- Dopo: `strstr`, `memchr`
- Guadagno: 2x a 20x
- Rischio: semantiche di bordo diverse da quelle scritte a mano

Cross:
X01 una passata sola:
- Prima: tre cicli (conta, filtra, aggrega)
- Dopo: una passata che fa tutto
- Guadagno: 1,5x a 3x
- Rischio: logica piu' complessa, piu' facile sbagliare

X02 struttura dati giusta:
- Prima: lista per appartenenza, array per coda
- Dopo: set per appartenenza, deque per coda, heap per priorita'
- Guadagno: da 2x a oltre 1000x (dipende da n)
- Rischio: memoria extra; ordine perso

X03 algoritmo migliore:
- Prima: doppio ciclo O(n^2)
- Dopo: ordinare e scorrere O(n log n); o programmazione dinamica
- Guadagno: cresce con n; su 100k: da 100x in su
- Rischio: alto; servono test forti e casi di bordo

X04 cache dei risultati intermedi:
- Prima: ricalcolo ogni volta
- Dopo: cache in memoria con chiave e invalidazione chiara
- Guadagno: 5x a 100x sui ricalcoli
- Rischio: invalidazione sbagliata, memoria

Detailed examples (code blocks) for: P02, P05, P06, J01, J04, C02, X01. Maybe 7 detailed. Plus P01.

Section 11 examples with numbers:

Caso 1: Lettura file grande Python (log 500 MB, contare righe con "ERROR" e prime 10 righe con contesto).
Before: `righe = open('log.txt').readlines()` poi loop con startswith, append. Numbers: 41,2 s, picco 1.850 MB.
After: streaming per righe + join per output. Numbers: 9,8 s, picco 96 MB. Speedup 4,2x.
Actually readlines on 500MB: ~40s plausible in CPython? Reading 500MB file line by line: readlines holds ~500MB plus objects (each line object overhead ~50 bytes + data) so maybe 1.8GB yes. Time: readlines itself a few seconds; loop with startswith over ~5M lines maybe 3-6 s. Let me adjust: 12,4 s, 1.850 MB -> 4,1 s, 96 MB. Plausible. Speedup 3,0x.
Table numbers: tempo 12,4 -> 4,1 (3,0x), memoria 1.850 -> 96 (-95%), dimensione output uguale, verdetto ACCETTATO.
Also show registry record.

Caso 2: dedup/lookup: 80.000 id, per ognuno controllare se presente in lista di 80.000.
Before: for id in ids: if id in lista: ... O(n*m) ~ 80k*40k avg = 3,2e9 comparisons? too slow; adjust: liste 30k e 30k, from 9,7 s to 0,05 s (set). Speedup 194x.

Caso 3: memoizzazione: funzione `conta_primi(n)` chiamata 50.000 volte con n che si ripete; before 6,2 s, after lru_cache 0,35 s; speedup 17,7x.

Caso 4: JS: array 100.000 record JSON; codice che a ogni accesso fa JSON.parse(riga) nel loop annidato: 4,8 s -> 0,6 s; speedup 8x.

Caso 5: C: file 120 MB, fgetc loop conta newline: 5,9 s -> 0,42 s con fread 256 KB; speedup 14x. Hmm fgetc on 120M chars ~ 1-2 s typically with glibc; on Windows MSVC maybe slower. Use 6,1 s -> 0,44 s, plausible enough as declared example.

For each case include: descrizione, baseline code, after code, tabella numeri, note sui rischi, cosa e' stato verificato (test, hash output), registro.

Section 9 example report compiled: choose Case 1 as the report example. Format ASCII box? Use markdown table + JSON snippet.

Report fields: 
- id sessione, data, macchina (fingerprint), protocollo PROTOCOLLO-1, versione regole REGOLE-1.0, livello 2
- file target, hash baseline
- comando di bench, input (hash del dataset), seed
- tabella: metrica, unita', prima, dopo, delta, verdetto
- dispersione: mediana e MAD per prima e dopo
- verdetti per metrica: tempo OTTIMIZZATO 3,0x; memoria OTTIMIZZATA -94,8%; output UGUALE (hash identico); throughput 3,0x
- verdetto finale: ACCETTATO
- registro: id dei tentativi
- note e limiti.

Section 10: WhyCode-Bench:
- Livello micro: 12 casi fissi (4 per linguaggio) con dati generati a seed fisso.
- Livello reale: i casi veri del repo utente, congelati al momento della misura.
- Stress input: oltre al caso normale, un input grande che rivela differenze (lezione TRACE: 11,20 s vs 0,02 s).
- Fingerprint macchina: CPU, core, RAM, OS build, versioni di python/node/gcc, power plan.
- PROTOCOLLO-1: fisso. Cambio = PROTOCOLLO-2, risultati non comparabili con 1.
- Suites versionate come le regole (REGOLE-1.0).
- Come si evita l'autoinganno table:
  - benchmark truccato (misurare solo la parte comoda): contromisura: misura end-to-end + core, entrambe nel report; controllo: il core deve essere una frazione plausibile del wall.
  - caso facile: contromisura: input stress + worst case.
  - caching che finge il guadagno: contromisura: input diversi tra run? No: input fisso ma verifica hash output e contatori di lavoro; data diversi per variante (bias); contromisura: stessa data per tutti; "lavoro svolto" misurato con contatori (sezioni 3.6).
  - riscaldamento asimmetrico: contromisura: stesso warmup per tutti.
  - fortuna statistica: mediana + MAD; richiedere guadagno > 2*MAD; ripetere se dubbio.
  - drift della macchina: calibrazione prima/dopo; se drift > 5%, ripetere sessione.
  - selezione del migliore su N tentativi contro baseline singola: contromisura: baseline rimisurata nella stessa sessione, e il report dichiara quanti tentativi.
  - ottimizzare per il benchmark e non per il codice: contromisura: regola che il codice ottimizzato deve restare generale; test funzionali extra; vietato hardcode dei dati del benchmark.

Section 12 open decisions:
Open:
1. Numero N di varianti di default (3, 5, 8): dipende dal tempo disponibile; decidere dopo le prime misure.
2. Test statistico: mediana + MAD e' il default; valutare bootstrap se i campioni sono pochi.
3. Cpu affinity/pinning su Windows: utile ma complica; provare.
4. Come misurare l'energia: rimandato, non serve alla promessa.
5. LLM nel ciclo anche a livello 1? Default: no, regole pure; il modello solo da livello 2.
6. Come trattare output non deterministici (timestamp, ordine di hash): definire confronto tollerante caso per caso; aperto.
7. Sorgenti senza test: se il repo non ha test, WhyCode genera test da comportamento osservato; aperto il dettaglio.
8. PGO per C: fuori scope ora; decisione aperta se aggiungere in futuro.

Scartate:
1. Ottimizzare senza baseline: viola la regola d'oro.
2. Fidarsi del profiler senza misura end-to-end: il profiler distorce, e il guadagno va provato.
3. Flag di compilazione diversi tra baseline e variante come "ottimizzazione" silenziosa: sleale; i flag sono una variante dichiarata e misurata.
4. -ffast-math: cambia la semantica numerica; scartato.
5. Riscrivere tutto in NumPy o in un altro linguaggio: cambio di dipendenze; solo se misurato e richiesto.
6. Confrontare macchine diverse: non comparabile; scartato.
7. Benchmark in cloud: viola il locale e introduce rumore di rete.
8. Auto-tuning sui test del benchmark (overfitting): scartato.
9. Threading e multiprocessing come prima leva: rumore alto su PC con altri processi; solo con misura dedicata e livello 3, e mai con risultato da solo.
10. RL come SuperCoder: troppo costoso in locale; si imita il ciclo, non l'addestramento.
11. hyperfine/pyperf come harness primario: ottimi strumenti, ma non coprono il registro, la multi-lingua, il confronto tra varianti e la memoria in modo uniforme. Comunque: si possono usare come controprova.

Appendice A: record registro JSONL:
```
{"id":"t-2026-10-17-000123","ts":"2026-10-17T15:04:05+02:00","livello":2,"file":"app.py","hash_baseline":"sha256:...","meccanismo":"A","variante":"v3","patch":"patches/t-000123.patch","regole":["P02"],"test":{"passati":14,"totali":14},"misure":{"tempo_prima_ms":12400,"tempo_dopo_ms":4100,"speedup":3.02,"memoria_prima_mb":1850,"memoria_dopo_mb":96,"madj_prima_ms":310,"mad_dopo_ms":90},"esito":"accettato","motivo":"guadagno oltre soglia, nessuna regressione","rollback":false}
```

Appendice B: comandi (bozza):
```
whycode bench measure --file app.py --case casi/log_grande --lang python --out report.json
whycode opt propose --file app.py --level 2 --mechanism A --n 5
whycode opt verify --patch patches/t-000123.patch --tests ./tests
whycode opt apply --patch ... (solo se verdetto ACCETTATO)
whycode opt rollback --patch ...
whycode report render --in report.json --md
```
State: la sintassi e' una bozza, si fissa in Fase 0/5.

Appendice C: checklist:
- [ ] test tutti verdi
- [ ] hash output identico
- [ ] guadagno > soglia e > 2*MAD
- [ ] nessuna metrica peggiorata oltre tolleranza
- [ ] budget rispettato
- [ ] registro scritto
- [ ] patch salvata e annullabile

Riferimenti: PROGETTO.md; SuperCoder arXiv 2505.11480; SwiftTrans arXiv 2606.17683; TRACE ACL 2026 / arXiv 2508.11468; MLGO arXiv 2101.04808; LLVM MLGO docs.

Also mention in section 1 that this spec is for Livello 4 and references the order of criteria: correttezza, incastro, prestazioni, stile (from PROGETTO.md Livello 2). Optimization (prestazioni) comes after correctness and fit; optimization never beats correctness.

Budget numbers table:
- Livello 1: N=2 varianti, iterazioni=0, budget 2 min per file, timeout run 60 s.
- Livello 2: N=5, iterazioni<=3, budget 10 min, timeout run 120 s.
- Livello 3: N=8, iterazioni<=6, budget 30 min, timeout run 300 s.

Thresholds:
- soglia guadagno minima tempo: 1,05 (5%) livello 1; 1,05 livello 2; 1,03 livello 3 (piu' tentativi, ma ogni tentativo comunque oltre il rumore). Hmm keep simple: soglia 1,05 generale; livello 3: 1,03 se il MAD lo consente.
- tolleranza regressione memoria: non oltre +10% se l'obiettivo e' il tempo; se obiettivo memoria: guadagno memoria >= 10% e tempo non oltre +5%.
- dispersione accettabile: MAD/mediana <= 5%; altrimenti allungare soak e ripetere.

Time measurement: introduce terms T_wall, T_core, T_proc(boot). Keep T_wall (processo intero) and T_core (regione interna). Default report primary metric: T_core for library/function tasks; T_wall for CLI tasks. Declare which in report field "metrica_primaria".

Noise floor measurement: calibration task per language "somma 50M interi" expected times (example: Python 1,8 s, Node 0,35 s, C 0,03 s); if calibration today differs > 5% from median of last 10 sessions, machine state changed; the session still runs but report gets flag "deriva".

Also details: run each variant in fresh process; interleave baseline and variant runs (A/B/A/B) to cancel drift: e.g., order: base, var, base, var... collect 7 each, use medians. Interleaving is a strong anti-drift method. Include it in 2.6.

Also: disable Python GC? Provide toggle: default ON (normal behavior), optional "gc off" variant must not be the only reason for gain; record setting in report. Simpler: keep GC as is for fairness, since changing it is a variant itself (X-rule). Fine.

Also mention stdout/stderr: measure with output redirected to file or devnull; writing to console is slow and noisy. Fixed.

Environment: env vars fixed (PYTHONHASHSEED for determinism in tests where needed; OMP_NUM_THREADS=1 to avoid hidden parallelism; UV_THREADPOOL_SIZE=1 for Node I/O), power plan set to massime prestazioni, laptop plugged in. These are protocol details.

Section 2.11 protocol table:
| Parametro | Default | Note |
- Warmup: 3 run scartati
- Ripetizioni misurate: 7
- Durata minima campione (T_core): 100 ms (ripetizioni interne)
- Politica outlier: mediana; nessun taglio manuale
- Dispersione massima: MAD/mediana <= 5%, altrimenti +5 run
- Timeout singola run: 60/120/300 s (L1/L2/L3)
- Interleaving: baseline e variante alternati
- Priorita' processo: alta (Windows: /high)
- Lock: una sola misura alla volta (.bench.lock)
- Stdout: rediretto su file temporaneo
- Thread nascosti: OMP_NUM_THREADS=1, UV_THREADPOOL_SIZE=1
- Calibrazione: all'inizio e alla fine di ogni sessione
- Alimentazione: notebook collegato, piano "Prestazioni massime"
- Frequenza di campionamento memoria: 10 ms

OK. Also "come si misura il tempo in Python, Node.js e C in modo equo" - I'll have a subsection with code for inner timer of each plus the note that the harness ALWAYS also records wall time with the parent process; and equality rules: same input file, same output checksum, same region start/end semantic, same warmup count, exclude compile time for C (compiled once before, both baseline and variants).

Memory code snippets:
Python: tracemalloc for detail; peak RSS sampled by parent psutil.
Node: process.memoryUsage().rss; --expose-gc not required.
C: parent sampling + optional GetProcessMemoryInfo.

I think I have everything. Write now. Keep line count high. Use headings and tables liberally.

One more thing: the requirement says numbers "plausibili ma dichiarati come esempi". I'll add a notice at the top: "Tutti i numeri sono esempi illustrativi, non ancora misure reali sul PC di Whyed. Al primo run vanno sostituiti con misure vere." Good.

Also mention in examples the registry sample once.

Let me write the file. I'll now compose the entire markdown. I'll count roughly: it'll be long. Use consistent terminology: "baseline" = codice di partenza; "variante" = candidato ottimizzato; "collasso" reference to Livello 2.

Avoid em dash char entirely. Also avoid "–" en dash. Use commas/colons/parentheses.

Write now.


[17/10 02:07:42] The file is written. Let me verify it exists and check the line count to make sure it's at least 400 lines.
