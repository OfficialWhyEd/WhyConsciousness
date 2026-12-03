# Ragionamento interno: SPEC-03 Spazio quantico (@general subagent)


[17/10 02:03:49] The user wants me to read E:\Dev\WhyCode\PROGETTO.md first, then write a detailed specification document at E:\Dev\WhyCode\docs\SPEC-03-QUANTICO.md in Italian. Let me start by reading the project file.


[17/10 02:03:52] I've read the PROGETTO.md. Now let me check the docs directory to see if there are other SPEC files to understand the naming conventions and existing documents style.


[17/10 02:04:00] Interesting, the glob didn't find files. Maybe path issues with backslash. Let me try listing the directory.


[17/10 02:04:04] The docs directory is empty. So SPEC-03-QUANTICO.md will be the first spec document. Good.

Now I need to write a comprehensive specification document in Italian (simple Italian, short sentences, no em dashes, no emojis, minimum 400 lines). The document is spec of Level 2 (Spazio quantico).

Structure:
1. Definizioni formali rigorose: intento, spazio delle realizzazioni, variante, vincolo, potenziale, collasso. Each with a brief example.
2. Generazione delle varianti: how N variants arise for the same intent (seeded sampling, temperature, forced diversity, variant budget per context). When to generate 3 and when 30.
3. Vincoli: complete categories (type, memory, platform, host repo style, security, language version, dependencies) and how each filters the space. Format of a constraint.
4. Collasso deterministico: central point. Pure function with exact inputs: hash of Modello di Comprensione, constraints, context, rule version, seed from registry. Order of criteria: correctness, fit, performance, style. Deterministic tie-breaking rules. What happens if no variant passes tests. Numbered examples.
5. Registro dei collassi: JSONL format with full fields (id, timestamp, input hash, seed, generated variants with test outcomes each, final choice, reason for choice, rules version). Hash chain: each line links to the previous (anti-tampering). Complete example of 3 registry lines.
6. Replay e verifica: how to reproduce a collapse later, determinism tests (same input 100 times: same choice every time), imagined tool described precisely (replay, diff, audit).
7. Perche' "quantistico" e perche' "deterministico": rigorous explanation. In what sense variants are in superposition (none decided until needed). In what sense collapse is deterministic (pure function recorded). Correct analogies and limits of the analogy (what is NOT truly quantum). This section must do justice to Whyed's words without wrong physics.
8. Costi e controllo dello spazio: combinatorial explosion risk, when NOT to explore everything, intelligent sampling, time and token budget, graceful degradation when PC is short on resources.
9. Complete traced example from start to end: small intent (e.g. "read a CSV file and count rows per column") with 3 plausible variants in Python, test outcomes, collapse, registry. Real numbers and format.
10. Decisioni aperte e alternative scartate.

Rules:
- Simple Italian, short sentences.
- No em dashes (use colons or parentheses).
- No emojis.
- Very detailed (min 400 lines), exact formats, numbered examples, tables.
- Up to 3 web searches only for specific details (beam search, seeded sampling, reproducibility).

I know beam search, seeded sampling (PRNG), reproducibility well enough. Maybe I should do 1-2 searches to verify specific details on seeded sampling best practices and deterministic reproducibility of LLM generation (temperature, seeds). Actually the environment says today is Oct 2026 and there may be relevant practices. Let me do perhaps one or two quick searches on: (1) deterministic LLM sampling with seeds reproducibility; (2) beam search diversity/dedup. These may sharpen details like "greedy vs temperature vs top-p", "seed doesn't fully guarantee determinism across hardware". That's a real detail worth verifying for the determinism section: LLM sampling with fixed seed is NOT guaranteed reproducible across different hardware/versions (floating point non-determinism, batch size effects). This is important for the spec: the collapse must be deterministic even if generation isn't perfectly reproducible. Good to include: "determinismo del collasso, non del campionamento".

Let me do 2 searches max to refine those points. Actually, I'm fairly confident about these details:

- Neural network inference can be non-deterministic due to floating point addition ordering (GPU reductions, batch size, cuDNN autotuning), etc. This is well documented. 
- Seeded PRNG (SplitMix64, PCG, xoshiro) gives deterministic sequences given seed and algorithm; Python's random with seed is deterministic given version (Mersenne Twister). For cross-version stability, implement own PRNG (e.g. SplitMix64) and own hash (SHA-256 or BLAKE3).
- Beam search: deterministic given model and logits; diversity via diverse beam search, deduplication, etc.
- Temperature, top-k, top-p sampling.

I could skip web searches entirely ("fino a 3 ricerche" = up to 3, not required). But the task says they're allowed for specific details. I think my knowledge is sufficient, but let me do one search to confirm current best practice for reproducible LLM sampling in 2026 (e.g. whether local runtimes like llama.cpp with same seed produce identical outputs). This could improve section 6 and 7 (determinism limits). Let me do two quick searches in parallel:
1. "deterministic LLM inference reproducibility same seed hardware 2026"
2. "diverse beam search deduplication generation diversity"

Actually maybe just one or two. Let me do two parallel searches.

Then write the document. It must be minimum 400 lines, in Italian, simple. Let me plan the content carefully.

Let me think about the actual design of the "spazio quantico" spec since I need to be technically precise.

### Key concepts

**Intento (I)**: a formalized expression of what the code must do, language-independent. It's the output of Level 1 (comprensione) or directly declared. Formal: I = (obiettivo, ingressi, uscite, effetti, invarianti, casi di bordo). Example: "leggi un CSV, conta le righe per colonna, stampa".

**Spazio delle realizzazioni (S)**: the set of all possible realizations of intent I in target language L, given context C. S(I, L, C) = {r : r realizza I in L, r compatibile con C}. In practice finite approximation: S_N generated by sampler.

**Variante (v)**: an element of the space. A concrete program text in target language plus metadata (strategy used, dependencies, metrics). v = (codice, strategia, metadati).

**Vincolo (c)**: a predicate on realizations. c: S -> {vero, falso}. Categories: tipo, memoria, piattaforma, stile repo, sicurezza, versione linguaggio, dipendenze. Formato: id, categoria, espressione, severita' (dura/morbida), origine.

**Potenziale (P)**: score vector of a variant before collapse: P(v) = (correttezza, incastro, prestazioni, stile). Actually "potenziale" is each candidate's state; let me define it as the multidimensional evaluation of a variant (a point in a partial order). The collapse picks the maximum per the lexicographic order (correttezza, incastro, prestazioni, stile). Define potential as the vector of measured/estimated scores. Some components measured (correctness, performance), some estimated (fit, style via model+rules).

**Collasso (K)**: pure function K: (H, C, X, V, seed) -> (v*, registro). Actually: K(hash_MC, vincoli, contesto, versione regole, seed) -> scelta + registrazione. Deterministic: same exact inputs -> same output, always.

### Variant generation

- N variants for same intent: strategies base. Diversity axes: algorithmic strategy (e.g. for CSV count: csv module vs manual parse vs pandas), data structures, libraries, style (functional vs imperative), error handling approach.
- Sampling with fixed seed: seed = derived from hash of (intent hash, context hash, rules version, counter). Use a local PRNG (SplitMix64) not the model's temperature alone.
- Temperature: for WhyCode, generation with temperature T (e.g. 0.7) to explore; but determinism comes from seed + recorded metadata; note: exact token-level reproducibility depends on runtime; so we also record the variant texts themselves in a cache so replay doesn't depend on the model. This is a key design decision: generation may be non-reproducible, but the registry records the variants (or their hashes + full texts in the "magazzino"/store), so collapse replay is verifying the recorded artifacts.
- Diversity forced: dimensione minima di distanza (edit distance token-level, or Jaccard on AST node types); deduplication by normalized AST hash; strategy tags must differ.
- Budget: 3 for small intents and low resources; 30 for core/heavy contexts. Table with budget by risk class: e.g. 3 (script usa e getta), 7 (codice di repo), 15 (libreria pubblica), 30 (core critico, con budget tempo).

### Constraints

Categories table: tipo (type system constraints), memoria (time/space complexity budget, memory limits), piattaforma (OS, arch, runtime), stile del repo ospite (naming, formatting, patterns), sicurezza (no eval, no shell injection, allowlist deps), versione linguaggio (e.g. Python >= 3.10), dipendenze (allowed/forbidden, prefer stdlib).
Format: JSON constraint object: {id, categoria, espressione, severita: "dura"|"morbida", origine: "umano"|"repo"|"inferito", prova}. How each filters: hard filters remove variants (test), soft ones become penalties in the potential (fit score). Show pipeline: S -> S_dura -> S_valide (tests pass) -> potential ranking.

### Collapse

Pure function. Inputs exactly:
- h_MC: SHA-256 hash of the Modello di Comprensione (canonicalized JSON).
- C: vincoli normalized (canonical JSON).
- X: contesto (repo fingerprint: style profile hash, target language, tree-sitter grammar version, toolchain versions).
- R: versione regole (semantic version of the decision rules, e.g. WHYCODE-RULES-1.0.0).
- s: seed dal registro: seed = SHA-256(h_MC || C_hash || X_hash || R) truncated to 64 bits, or drawn from registry counter. Seed derivation must be reproducible. Spec: seed = first 8 bytes of SHA-256("whycode-collapse-v1" || h_MC || h_C || h_X || R).

K outputs: chosen variant id, full ranking, reason, seed.

Order of criteria: correctness (tests pass, compile), then incastro (fit score: style conformity, API use of host repo), then prestazioni (benchmarks: time, memory; only measured; when not measurable, "unknown" and lower priority than measured), then stile (minor style preferences). Lexicographic. Within same level: numeric, e.g. correctness = pass count / total; fit = weighted score 0..1 with 4 decimals (quantization to avoid float noise: multiply by 10000, round). Determinism trick: all scores quantized to integers to avoid floating point non-associativity differences. Good detail.

Tie-breaking rules (deterministic):
1. Higher quantized score on the deciding criterion.
2. If equal: fewer dependencies (count).
3. If equal: smaller code size (UTF-8 bytes).
4. If equal: lexicographic order of the variant id (stable total order).
Tie-breaks are applied in fixed sequence. Never random.

If no variant passes tests: 
- Collapse fails with state "NESSUN_COLLASSO". Action: (a) try repair loop: generate repairs of the best-off variants (highest correctness fraction), up to repair budget B_r (e.g. 3 cycles x 5 variants); (b) escalate: use frontier model as "maestro" (from PROGETTO.md); (c) if still failing: emit "fallimento onesto" record in registry with all variants and outcomes, return error + diagnostics. Never pick broken code silently. Registry records failure too (registry is complete history).

Numbered examples: small numeric examples of tie-breaking with 4 variants, showing scores and the lexicographic comparison. Example 2: no variant passes -> repair loop.

### Registry

JSONL, one line per collapse (and per repair event etc.). Fields:
- id: "CLP-2026-10-17-0001" or ULID. Let me spec ULID (sortable) + human-readable prefix.
- ts: ISO 8601 UTC.
- schema: "whycode.collapse/1".
- inputs: mc_hash, vincoli_hash, contesto_hash, rules_version, intento_id.
- seed: hex 16 chars.
- varianti: array of objects {id: "V01", strategia, hash_codice, test: {passati: n, totali: n, esito: "ok"|"fallito"}, punteggi: {correttezza: 10000, incastro: 8200, prestazioni: 7100, stile: 9000}, dipendenze: n, dimensione: bytes, esito: "ammessa"|"scartata_vincolo"|"scartata_test"}
- scelta: "V03"
- motivo: human+machine readable: "criterio decisivo: incastro; scarto sull'incastro 600 punti" + structured: {criterio_decisivo, dettagli}
- stato: "collassato" | "riparato" | "fallito"
- catena: prev_hash, riga_hash (hash of the canonical line content + prev_hash). prev_hash of first line = 64 zeros. riga_hash = SHA-256(prev_hash || canonical_json_senza_riga_hash).
- firma_opzionale? Keep simple: hash chain sufficient for the spec (integrity, not identity).

Example of 3 complete lines (careful to make them realistic JSON, one per line).

Anti-tampering: verification tool recomputes each riga_hash; any modification breaks the chain from that line forward. Note limits: hash chain detects tampering but doesn't prevent it; there is no external anchor (decisione aperta: whether to anchor to a signed file periodically).

### Replay and verification

- Replay: given registry line id, tool `whycode replay --id ...` recomputes collapse from recorded inputs (mc stored in cache/magazzino, constraints, context, rules version, seed). Two modes: "replay esatto" (redo the pure function on recorded variants) and "replay generativo" (regenerate variants with same seed + model version + generation params; may differ in text but must give same ordering on the axes if generation reproducible; if not reproducible, it's flagged). The spec: replay esatto is the guarantee; generative replay is best-effort diagnostic.
- Determinism test: same input 100 times: same choice every time. Test procedure: freeze all inputs, run K 100 times (and on 3 different days, machine states), assert identical chosen id + identical ranking; also test order independence of variant listing (sort canonically), and test seed stability across process restarts.
- Tools:
  - `whycode replay --id CLP-...` : re-runs and compares.
  - `whycode diff --id A --id B` : shows differences between two collapses of same intent (which criteria changed).
  - `whycode audit` : verifies hash chain, recomputes all lines, reports divergence.
  - `whycode verifica --id ...`: full: chain + replay + tests re-run.

### Why "quantistico" and why "deterministico"

- Superposition: the space S contains all compatible variants; before collapse none is "the" program; the selection is deferred until needed (lazy). This is like a superposition of states. Also the "potential" metaphor: each variant has a vector of scores, undecided until measured.
- Collapse: when code is needed, measurement happens (tests, benchmarks) and one variant is selected: the wave function metaphor, collapse to an eigenstate.
- Deterministic: the mapping from inputs to chosen variant is a pure function; recorded; replayable. No randomness that isn't derived from recorded seed and inputs. The "seed" is not real randomness: it's a deterministic derivation, its purpose is decorrelation between different inputs (like hash salting), not unpredictability.
- Limits, honestly:
  - There is no physical quantum phenomenon. No amplitudes, no interference, no entanglement, no true randomness. Don't claim quantum speedup.
  - The variants coexist only logically (they may not all be materialized at once; lazy generation).
  - "Collapse" is a measurement in the everyday sense (tests and metrics), not a physical measurement.
  - Analogy is useful for the design intuition (deferred decision, registered choice) and is exact in one technical sense: deterministic function + recorded state, same as pseudo-random generators are deterministic while "looking" random.
  - What CI rival? No. Keep short.
- Also: why it must be deterministic: reproducibility, audit, trust, compare, rollback. Determinism is a feature for a personal system: you can always answer "why this code".

### Cost and space control

- Explosion: space grows multiplicatively with axes: strategy x library x error handling x style. Real numbers: 6 strategies x 5 libs x 3 error modes x 2 styles = 180 combinations; not all meaningful. Cap N as budget.
- When NOT to explore: (a) intento banale/usa e getta; (b) già risolto in memoria: exact match of (intento hash, contesto hash, rules version) -> reuse choice (con verifica rapida, "cache del collasso"); actually careful: reuse must still verify; spec: "riuso verificato": if memory has a collapse with same input hash, re-run quick test suite; if passes, reuse choice without regenerating. This is also "ogni volta piu' resistente".
- Intelligent sampling: partition axes, sample one representative per strategy (stratified sampling), then local exploration around best (bandit-style: successive halving, like Hyperband). Avoid full beam over all.
- Budget: time budget T (e.g. 90 s per collapse default, 600 s for heavy), token budget (e.g. N variants x tokens each; cap), memory budget. When PC low on resources: degradation ladder:
  1. full: 30 variants, modelo grande.
  2. media: 7 variants, modello medio.
  3. bassa: 3 variants, modello piccolo.
  4. minima: 1 variant, regole pure (no model), recorded with flag "modalita_degradata": true.
- Graceful degradation: never block; registry records mode. The collapse function's input includes "budget class" so results differ by budget: this changes the function output! Important: budget class must be part of the input hash (context), otherwise same input at different budget gives different choice -> violates determinism claim. Spec: budget/capacita' is part of contesto hash; two collapses with different budgets are different collapses (different records), formally K includes capacity class. Good rigor point.

### Full example

Intent: "Leggi un file CSV e conta le righe per colonna" (actually "conta per colonna quante righe hanno valore non vuoto", hmm, simpler: "conta le righe per colonna" = for each column, count non-empty values? The user prompt: "leggi un file CSV e conta le righe per colonna". Let me define intent clearly: read CSV, for each column count how many rows have a non-empty value in that column, print markdown-ish table. Keep simple and testable.

3 variants in Python:
- V01: stdlib csv module, dict-based, straightforward loop.
- V02: stdlib csv with collections.Counter, functional (sum(1 for row...)).
- V03: manual parsing with str.split(',') (no csv module), one-pass counting; fails on quoted commas -> test fails on edge case.

Test suite: 5 tests: T1 simple file, T2 empty file, T3 file with empty fields, T4 quoted fields with comma inside, T5 file with BOM/CRLF. 

Outcomes: V01 5/5, V02 5/5, V03 3/5 (fails T4, T5). Bench: 100k-row file, times: V01 412 ms, V02 388 ms. Fit score: repo style profile says: use csv module, f-strings, type hints, function names snake_case: V01 fits 0.87, V02 0.84 (uses Counter, fine), style differs slightly. Compute quantized scores.

Then collapse: correctness both 10000 (5/5); incastro: V01 8700 vs V02 8400 -> V01 wins? Or make V02 win on performance but lose on fit -> then V01 chosen because incastro comes before prestazioni. That illustrates the order well: V02 faster (388 vs 412) but less fit; collapse picks V01 because incastro precedes prestazioni. Good teaching example. Then tie-break example separately in section 4.

Registry line for that example, fully written JSON.

### Open decisions

- ID format: ULID vs counter (choose counter + date for human-readability; open).
- Anchor esterno della catena (firma) vs solo catena locale.
- Where to store full variant texts: inside registry (big) vs separate "magazzino" (chose magazzino, hash in registry).
- Score quantization details (fissata a 4 decimali; open: integer micro-scores).
- Fit score: measured how? model estimate vs linter rules; open.
- Repair budget default.
- Whether budget class is in context hash (spec decides yes; alternative: exclude and always degrade note).
- Alternative scartate: (a) random choice among top-k (violates determinism purpose); (b) puro LLM judge singolo senza test (no proof); (c) full enumeration (explosion); (d) beam search puro sempre (cost, low diversity: beam tends to similar outputs; use diverse sampling instead); (e) blockchain esterna per registro (overkill, personal system).

Now, about format. I need min 400 lines. Let me structure with headers, tables, code blocks (JSON examples), numbered lists. Italian simple, short sentences.

Line count: I'll aim for ~600-700 lines to be safely above 400 and detailed.

Let me think about formal definitions more rigorously so another agent could implement.

Definitions section:
- D1 Intento: I = (id, obiettivo, ingressi[], uscite[], effetti[], invarianti[], casi_bordo[], esempi[]). Example.
- D2 Spazio delle realizzazioni: S(I, L, C) = { r | r e' un programma valido in L, r realizza I, r soddisfa C }. Infinite in theory; finite approximation S_N obtained by sampler G. Note: why finite approximation, how many.
- D3 Variante: v = (id, codice, linguaggio, strategia, dipendenze, hash_codice). Example V01.
- D4 Vincolo: formal predicate. c: Realizzazioni -> {vero, falso}. dura: r not in S if false. morbida: contributes to fit. Example: "niente dipendenze esterne" -> pandas removed.
- D5 Potenziale: P(v) = vector (correttezza, incastro, prestazioni, stile) in [0,1]^4 quantized to integers 0..10000. Partial order: lexicographic order <=_K. Note: potential is measured or estimated; measure wins over estimate; estimation flagged.
- D6 Collasso: K(...) pure function. Formal signature. Output: (scelta, classifica, motivo, seed, registro_hash). Deterministic definition: forall input x: K(x) = K(x) (trivially) but meaning: if the same inputs occur again in the future, the result is identical because function pure + no hidden state; test operational definition: 100 runs identical.

Also define "contesto" and "capacita'" maybe in definitions or in collapse section. The required definitions are the six: intento, spazio, variante, vincolo, potenziale, collasso. I can add extra definitions as allowed.

Variant generation section:
- Generation pipeline: build prompt from intent+context; axes of diversity; sampling parameters: temperature 0.7-1.0, top_p 0.95, seed derived; N per budget; dedup via normalized hash; forced diversity: ensure at least K distinct strategies; check axis coverage.
- Seed derivation formula: seed_gen = first 8 bytes of SHA-256("whycode-gen-1" || h_MC || h_C || h_X || R || counter). Deterministic function of recorded inputs.
- Temperature: when to use low (0.2, conservative, e.g. repairs) vs high (0.9, exploration). 
- When 3 vs 30: table by class (script personale: 3; tool interno: 5; codice in repo: 7; libreria condivisa: 15; core critico: 30). Plus repair generates up to 5 per cycle.
- Diversity measure: Jaccard similarity on AST node type multiset < 0.85 required; edit distance >= 10% lines; else resample (up to 3 attempts, then accept with flag).
- Cache: each variant stored in magazzino/varianti/<hash>.py with metadata JSON.

Constraints section:
- Format: JSON. Fields: id, categoria, espressione, severita, origine, prova. Expression language: simple predicates (e.g. dependencies subset of {stdlib}; type_hints == true; max_memory_mb <= 64).
- Table of 7 categories: definitions, examples, how they filter (hard/soft), typical source.
- Filter pipeline: canonicalize constraints -> h_C; apply hard: variant must contain proof (e.g. import list from AST) or runs a probe (imports resolve); soft: transform into fit score component.
- Contraddiction handling: if hard constraints empty the space, record conflict, escalate (report which pairs conflict), do not silently drop.

Collapse section:
- Signature in pseudo-code.
- Inputs exact: h_MC (SHA-256 of canonical MC JSON), h_C, h_X (context: language, toolchain versions, style profile hash, budget class), R (rules version), s seed (derived, recorded).
- Phases: F1 verify compilation, F2 run tests, F3 measure (bench), F4 compute fit, F5 rank lexicographic, F6 tie-break, F7 record.
- Quantization: scores as integers 0..10000; timing normalized: prestazioni = 10000 * min_time / t_i (relative best), or scale vs baseline. Determinism note: rounding half up, fixed.
- Criteria order with formal lexicographic comparison. Table of comparisons.
- Tie-break rules in fixed order (5 rules).
- No-variant-passes: statuses, repair loop, escalation to maestro, honest failure record. Numbered examples.
- Examples: Ex1 four variants with numbers showing lexicographic choice; Ex2 tie on all four criteria -> tie-break chain; Ex3 all fail -> repair.

Registry section:
- JSONL, one line per event. Schema table with every field.
- Hash chain formula: riga_hash = SHA-256(prev_hash_hex + canonical_line_without_hash). First prev = "0"*64. Canonicalization rules (sorted keys, no spaces, UTF-8, no floats... scores are ints).
- 3 example lines complete (I must write consistent but I don't need to compute actual SHA-256; I can put placeholder-like but realistic hex values... Hmm. "Esempio completo di 3 righe di registro" with "numeri e formato veri". I should ideally compute real hashes to be consistent. I could compute them with PowerShell during writing? That would require running sha256 over the lines. That's doable: I could write the lines and compute the chain with a small PowerShell command. But the tool says commands only for terminal ops; computing hashes legitimately needs bash. I can do that: after drafting content mentally, compute in the shell: echo -n 'line1' | sha256. PowerShell: [System.BitConverter]... or Get-FileHash on temp files. Simpler: use [System.Security.Cryptography.SHA256]::Create(). ComputeHash with UTF8 encoding.

But careful: the example lines will be long JSON. I can generate the 3 lines (previous hash = 64 zeros), compute hash of line1 (which includes prev_hash field = zeros, and excludes riga_hash), then line2 includes prev_hash = line1 hash... Then embed the real hashes in the document. That's a nice "veri" touch. Let me do that in the middle of writing: First write a script or compute directly. Since I can't create extra files (constraint: write ONLY the spec file; do not create or modify any other file), I must avoid creating temp files on disk. I can compute in-memory with PowerShell one-liner:

$h=[System.Security.Cryptography.SHA256]::Create(); $b=[Text.Encoding]::UTF8.GetBytes($s); [BitConverter]::ToString($h.ComputeHash($b)).Replace('-','').ToLower()

I can pass strings inline. Long strings with quotes: use single-quoted PowerShell strings; JSON contains double quotes which are fine inside single quotes. But the JSON includes characters like `$`? No. Backslashes? No. Single quotes inside JSON? Avoid (use no apostrophes in JSON values; Italian text has apostrophes like "l'"... avoid in JSON values or use apostrophes carefully; PowerShell single-quoted string needs doubling of single quote. Simpler: avoid apostrophes in the JSON example strings. Italian without apostrophes is awkward but doable ("il file non esiste" instead of "l'input..."). Hmm, but realistic motivo messages... I can write JSON values without apostrophes: "motivo":"criterio decisivo: incastro" fine. Avoid "che l'utente" -> use "che il chiamante". OK.

Actually simpler and still "vero": compute the chain. Let me do it in a couple of bash calls. But wait: sha256 of a JSON line: canonical form must be defined; for examples I'll define canonical line = the JSON as printed in the doc minus the "riga_hash" field... Actually to keep verifiability simple: riga_hash = SHA-256(hex(prev_hash) + canonical_json_of_line). Where canonical_json_of_line includes all fields except riga_hash, keys sorted, compact separators (no spaces). The example lines printed in the doc should then be in exactly that canonical form: keys in sorted order, no spaces! That makes the example verifiable by the reader: copy line, remove riga_hash, prepend prev_hash hex, sha256, compare. That's a beautiful detail. So I must print the JSON lines in sorted-key compact form. Let me construct them carefully, then compute hashes.

Sorting keys alphabetically: careful with nested objects too (sorted recursively). E.g. line fields: catena (object), id, inputs (object), motivo (string or object), schema, scelta, seed, stato, ts, varianti (array of objects). Alphabetical: "catena","id","inputs","motivo","schema","scelta","seed","stato","ts","varianti" - wait "scelta" vs "schema": compare "scelta" and "schema": s-c vs s-c? "scelta" = s,c,e... "schema" = s,c,h... e < h so "scelta" < "schema". So order: catena, id, inputs, motivo, scelta, schema, seed, stato, ts, varianti. Hmm, ASCII: all lowercase, fine.

Nested: inputs: {"contesto_hash":..., "mc_hash":..., "regole_versione":..., "vincoli_hash":...} sorted: contesto_hash, mc_hash, regole_versione, vincoli_hash. catena: {"prev_hash":..., ...} plus riga_hash is part of catena? Let me put riga_hash inside catena: {"prev_hash": "...", "riga_hash": "..."} sorted: prev_hash < riga_hash fine. Hmm but then canonical form for hashing = line minus catena.riga_hash? Simpler: catena = {"prev_hash": "..."} and "riga_hash" top-level? Order: ..., varianti then riga_hash? "riga_hash" sorts between "motivo" and "scelta": m < r < s. So top-level sorted: catena, id, inputs, motivo, riga_hash, scelta, schema, seed, stato, ts, varianti. That's fine. Canonical string for hashing = the line without "riga_hash" field. Compute: sha256(prev_hash_hex + that_string). I'll compute with PowerShell.

The doc must then print the full 3 lines with real computed hashes. Then also show the "human-readable pretty" version of line 1 for readability? Could do: line 1 pretty-printed for humans, plus all three canonical lines for machine. Good.

Also note: computing real SHA-256 of long strings in PowerShell: need exactness. I'll build the strings in PowerShell variables and print hash. But then the doc line must match exactly the string I hashed. I'll write the strings in the bash command as single-quoted here-strings maybe. PowerShell single-quoted here-string: @' ... '@. Multi-line but my JSON is single line anyway. The string includes double quotes (fine in single-quoted PS string) and NO single quotes (I'll ensure). Then I print $s and hash hex. Then I copy exact string into the doc (from the output). Risk: output truncation/escaping. The tools say output truncated if > 2000 lines or 51200 bytes; my strings are each maybe 1-2 KB, fine.

Plan: 
1. Build line1 canonical JSON string (without riga_hash), hash it with prev=64 zeros: h1 = sha256("0"*64 + s1). Then full line1 = s1 with "riga_hash":"h1" inserted (position per sorted order: after "motivo" and before "scelta"). Wait: sorting is by key on the top-level object; if riga_hash key must be in sorted position, inserting changes string. But canonical string for NEXT line's prev uses riga_hash value = h1. For line1's own hash, prev + canonical_json(line1 without riga_hash). "Canonical JSON without riga_hash" = the string s1. So fine: s1 has keys sorted without riga_hash, and printed line1 = s1 with riga_hash inserted at its sorted place. Hmm, but then printed line1 is also "canonical"? It wouldn't be perfectly sorted since riga_hash is inserted in sorted position anyway (between motivo and scelta) - actually it IS sorted correctly then. 

Let me define canonical JSON for hashing = serialization of the event object with all fields except riga_hash, keys sorted, separators ("," ":"), UTF-8. And the printed line = same object with riga_hash inserted at sorted position. So reader can verify: take printed line, remove `"riga_hash":"..."` (and the comma), SHA-256(prev+result). Good.

2. Build s2 (with catena.prev_hash = h1, and its own fields), h2 = sha256(h1 + s2). s3 similarly. Print s1, h1, s2, h2, s3, h3.

Then I'll paste into doc with riga_hash inserted. I must be extremely careful to paste exactly. Since I'm generating the doc content as a string anyway, I'll craft the JSON with the hash values from tool output.

Alternative: skip real hashes, use clearly marked example hex like "9f2c...". But "numeri e formato veri" asks real. I'll do real hashes. It costs some effort but the quality bar is high. Let me also double check: user says "Fino a 3 ricerche web solo per dettagli specifici (beam search, campionamento seedato, riproducibilita')". Optional. I think I know these topics well. To be safe on one point (LLM inference determinism limits), let me run 1-2 web searches. Actually, let me consider: is there any risk my knowledge is outdated re: 2026 practice of seeded sampling? Details like "top-k, top-p, temperature" stable for years. Beam search stable. Reproducibility caveats stable (non-determinism in GPU reductions, batch size, library versions; llama.cpp has --seed and claims reproducibility on same build/hardware). I can state these carefully. I'll do two quick searches to confirm and maybe discover 2026 details. Let me do:

1. "reproducible deterministic LLM sampling seed same output llama.cpp temperature"
2. "diverse beam search diversity deduplication code generation"

Actually one more useful: "deterministic inference floating point non-determinism batch size". Let me just do two searches in parallel and then possibly one more.

Hmm, the constraint says "Fino a 3 ricerche web solo per dettagli specifici". I'll do 2-3.

Then write the doc. Let me also decide the doc header: title, date, status, authors (Whyed + agente), references to PROGETTO.md, scope, non-scope, glossary maybe. The structure must include the 10 sections; I can add subsections. I'll number sections 1-10 matching the required ones. Perhaps add section 0 "Scopo e lettura" as intro not replacing anything. "puoi aggiungere sotto-sezioni, non togliere sezioni" - adding an intro section is fine.

Now let me think about the technical content in more depth to make it implementation-ready.

#### Canonical JSON rules (define once, used everywhere)
- UTF-8, no BOM.
- Object keys sorted by Unicode code point.
- Separators "," and ":" no spaces.
- No floats: all numbers integers (scores quantized).
- Strings with minimal escapes; prefer no non-ASCII? Italian accents: I may write "e'" instead of "è" to keep ASCII (consistent with PROGETTO.md style which avoids accents). Yes! PROGETTO.md uses "e'" style. I'll follow: ASCII only, apostrophes as ' (but in JSON avoid apostrophes? Apostrophe is fine in JSON strings; the PowerShell issue is only for my hash computation. In JSON examples I can include apostrophes as long as my PS command handles them: single-quoted PS strings need '' for literal '. I'll just avoid ' in the JSON example strings to be safe and simple. In prose it's fine.)
- Hash = SHA-256 lowercase hex.
- Canonicalization function name: forma_canonica(x). hash_canonico(x) = sha256 hex of forma_canonica.

#### Seed derivation
seed = first 16 hex chars (8 bytes) of sha256("whycode/collasso/v1|" + h_MC + "|" + h_C + "|" + h_X + "|" + R + "|" + n_giri?) 

Hmm: should repeated collapses of the same input give the same seed? Yes if we want same choice. But config time? "seed dal registro": the PROGETTO says function of (intento, vincoli, contesto, versione delle regole). So seed derived from those, not stored random. But the doc requirement says "seed dal registro" - the seed comes from the registry... Let me reinterpret: the seed derives deterministically from recorded inputs (hash chain prev too?). I'll define: seed = primi 8 byte di sha256("whycode/collasso/v1|" || h_MC || h_C || h_X || R || prev_hash). Including prev_hash would make seed depend on registry position: bad for repeatability (same input at different time gives different variants). No: include only stable inputs. But then "seed dal registro" = the seed IS recorded in the registry, and for replay you take it FROM the registry. Both: derivation deterministic from stable input hashes; registry stores it for replay convenience. I'll phrase exactly that.

Also generation seed can include a counter per attempt: seed_gen = KDF(base_seed, "gen", i). Define KDF: take sha256(base_seed_hex + "|gen|" + i) first 8 bytes. For determinism of variant set across runs (best effort), generation params (model, version, params, seeds per variant) all recorded in the registry line (or in variant store metadata). Good.

#### Potential scoring details
- correttezza: c = round(10000 * test_passati / test_totali); compile fail => c=0 and excluded anyway (hard gate: must compile & run).
- incastro: f = weighted sum of: conformita' stile (linter del profilo repo) 40%, uso idiomi presenti nel repo (misurato: ngram/pattern match) 25%, riuso dipendenze presenti 20%, coerenza nomi 15%. Produces 0..10000. Estimated by rules + model, flagged "stimato": true.
- prestazioni: p = 10000 * t_min / t_v (relative to best measured), or if baseline exists: 10000 * t_baseline / t. Use integer math: floor. If not measured (no benchmark possible): p = null (treated as lowest but flagged; ordering rule: variant with null loses to variant with value only if the rest equal? Simpler: performances come third; null maps to 0 and flagged; but that may unfairly prefer measured. Decision: if benchmark not available, criterion is skipped for all variants equally (all null) and we note it. If some have null and some not: only compare among measured; unmeasured go after measured at same level... That's complex. Simpler spec: prestazioni are all measured when criterion is used; if measurement impossible, criterion is declared inapplicable and skipped for the whole collapse. Keep it simple and deterministic.)
- stile: s = minor preferences (comment density, line width)... but overlaps with incastro. Define: incastro = fit with HOST (external context), stile = internal quality per WhyCode rules (readability metrics: max nesting depth, function length). Distinct, good.

Lexicographic K-order. Show formal: v > v' iff c(v)>c(v') or (c=, f>) or (c=,f=,p>) or (c=f=p=,s>). 

Tie-break chain (when all four equal):
T1: numero minore di dipendenze esterne.
T2: dimensione codice minore (byte UTF-8).
T3: piu' vecchia nella memoria (varianza minore? no...). Hmm deterministic and meaningful: prefer variant whose strategy appears in memory cards with more successful past collapses? That is a "preferenza cumulativa". But must be deterministic on recorded state: memory state is part of context hash, fine. Order: T1 deps, T2 size, T3 frequenza storica strategia (from memory, part of context), T4 id lessicografico (total order guarantee).

- Determinism safeguards: integer arithmetic; stable sort; canonical order of variants (sorted by id before ranking); no timestamps inside function; no network; no randomness without derived seed; model calls for fit estimation must be cached keyed by (variant hash, profile hash, rules version) so replay reuses cache. If cache missing at replay, replay uses fallback rules (flagged divergence?). Hmm: for pure function guarantee, fit estimation must be a deterministic function too. Spec: fit estimation is a versioned rules function (profilo+regole), possibly model-assisted but cached with content-addressed key; replay reads the cache (part of magazzino). If cache lost, replay can recompute best-effort and report "replay non esatto".

#### No variants pass
States: 
- NESSUN_COMPILA / NESSUN_PASSA_TEST.
Actions in order:
1. Scarta le varianti non compilanti subito (they never enter tests).
2. Riparazione: per le migliori per test passati (frazione), genera fino a R_var varianti di riparazione (prompt con diagnosi), max R_cicli (default 3). Each cycle recorded.
3. Maestro (modello frontier): 1-3 tentativi, recorded.
4. Se ancora nulla: registra "fallimento onesto": stato "fallito", varianti con esiti tutti registrati, motivo: diagnosi unita, consiglio: umano. Never returns broken code. The caller receives error + report.

#### Cost model numbers
- Token cost estimate: variant ~ 300-1500 tokens output; 30 variants ~ 30k output tokens; on WhyLocalLM with n tok/s... give plausible numbers: e.g. 25 tok/s local => 30k tokens = 20 min. Hence budgets: default max 90s => ~3 variants local; heavy 600s => ~15-30 with caching. 
- Time budget per phase. Successive halving: generate N1 = 12 cheap (low temp, small model), screen tests (cheap), keep top 4, generate neighbors (repairs at low temp), bench top 2 only. This is like Hyperband/racing. Explain.
- Degradation ladder table with thresholds: RAM available, model availability. Modes: PIENA/MEDIA/BASSA/MINIMA with variants counts 30/15/7/3/1 and whether benchmarks run (MINIMA: tests only, no bench; perf criterion skipped) and mode recorded in context hash.

#### Section 7 nuance (quantum honestly)
- Correct: state space + deferred choice + measurement + recorded outcome. Quantum-inspired naming (quantum-inspired optimization is a real term). 
- NOT: amplitudes, interference, entanglement, superposition of physical states, true randomness, exponential speedup claim. Clarify that the analogy breaks: measurement in QM changes the state irreversibly and is probabilistic; here the collapse is deterministic and the "states" are artifacts stored/derivable.
- Why the word matters to the design: it communicates "don't decide early; keep the space open; decide by measurement at the moment of need". 
- Why deterministic matters: trust, reproducibility, audit, memory growth, debugging.
- One subtle link that IS technically real: the choice function is a deterministic function that "looks random" (decorrelation via hash seed), exactly like PRNGs: deterministic but unpredictable without the seed... Actually in our case everything is public; unpredictability isn't a goal. State this: no secrecy intent, just decorrelation.
- Also note: the phrase "in reverse engineering al momento" ties: the space is built by studying the context at the moment (Level 1), then collapse.

Now, also think: user wants "N varianti diverse per uno stesso intento (campionamento con seed fisso, temperatura, diversita' forzata, budget di varianti per contesto)". Covered.

"Quando generare 3 e quando 30" - table.

Section 3 constraint format: show JSON example of 3 constraints. Categories table with 7 rows, each: cosa vincola, esempio, tipo filtro (dura/morbida), fonte tipica. Also "come ogni categoria filtra lo spazio" one para each maybe.

Section 5 registry: fields table + canonical rules + 3 lines + verification snippet (PowerShell/sha256sum command) + anti-tamper explanation + limits.

Section 6: replay modes, determinism test protocol with numbers, tools (replay, diff, audit, verifica) described precisely with I/O formats. Show expected output example of `whycode audit`.

Section 9 full example: intent spec JSON-ish, constraints, context fingerprint, 3 variants (code snippets in Python realistic), test suite list, outcomes table with numbers, bench numbers, fit scores, ranking, chosen, registry line (the line 1 of section 5 could BE this example! Better: make the 3 registry lines in section 5 be from this same example to avoid duplication; or section 5 has its own 3 generic lines. The user asked section 5 to have example of 3 lines and section 9 to have full example with registry. I can make section 5's three lines be OTHER collapses (e.g. showing collassato, riparato, fallito states), and section 9 produce its own line... but computing hashes for 4-5 lines is heavy. Alternative: section 5's 3 lines demonstrate the three states using the CSV example plus two small others; section 9 references them and shows only the collapse computation and the final line pretty-printed (not re-hashed). Hmm.

Let me simplify: Section 5 example: 3 lines from real-life mini scenarios: line 1 = CSV example collapse (same as section 9's), line 2 = a repair event (stato "riparato"), line 3 = a failed collapse (stato "fallito") showing honest failure with hash chain. Section 9 then shows the full trace of its collapse: inputs, variants, tests, scores, ranking, and refers to "riga 1 della sezione 5" as its registry line, plus pretty-printed version for readability. That avoids duplicate fake hashes and keeps consistency. 

So compute hashes for 3 lines. Each JSON ~1-2KB. Let me draft the JSON content now.

Line 1 (CSV collapse): 
Fields:
- schema: "whycode.collasso/1"
- id: "CLP-20261017-0001"
- ts: "2026-10-17T15:42:07Z"
- inputs: {"mc_hash":"<64hex>","vincoli_hash":"<64hex>","contesto_hash":"<64hex>","regole_versione":"rules-1.0.0","intento_id":"INT-0007"}
- seed: "<16hex>"
- capacita: "media" (budget class - part of contesto_hash too? I said budget class is part of context; keep both: context hash includes it; and capacita field for readability.)

Wait, alphabetical top-level: capacita, catena, id, inputs, motivo, scelta, schema, seed, stato, ts, varianti. Plus riga_hash inserted sorted: "r" between motivo and scelta. Good.

- varianti: array of 3 objects (V01, V02, V03) each: {"dipendenze":0,"dimensione":482,"esito":"ammessa","hash_codice":"<32hex-8f0>","id":"V01","punteggi":{"correttezza":10000,"incastro":8700,"prestazioni":9400,"stile":8600},"strategia":"stdlib-csv-dict","test":{"esito":"ok","passati":5,"totali":5}} sorted keys: dipendenze, dimensione, esito, hash_codice, id, punteggi, strategia, test. punteggi sorted: correttezza, incastro, prestazioni, stile. test: esito, passati, totali.
- scelta: "V01"
- motivo: "criterio decisivo: incastro" plus structured? Keep string concise: "correttezza pari (5/5); incastro 8700 contro 8400".
Hmm motivo could be object {"criterio":"incastro","dettaglio":"..."}; sorted keys: criterio, dettaglio. That's nicer and machine-readable. Let me use object.
- stato: "collassato"
- catena: {"prev_hash":"0000...64"}
- riga_hash computed.

I need fake but plausible 64-hex values for mc_hash etc. I'll use deterministic-looking hex from hashing placeholders? To be "veri", could compute sha256 of some strings. Simple: mc_hash = sha256("MC-INT-0007") etc. I could compute quickly in the same PS session. Let me generate: mc_hash = sha of "whycode|MC|INT-0007", vincoli_hash = sha of "whycode|VIN|CSV-A", contesto_hash = sha of "whycode|CTX|py311-styleprofile-a3|media", seed = first 16 of sha("whycode|SEED|" + those). And hash_codice for variants: sha of "V01-code" etc first 32 hex. This is overkill; simpler: I can just use arbitrary-looking hex but consistent within doc... The reader can verify the chain hashes (riga_hash) but not the input hashes anyway. Still, using sha of labeled strings costs nothing: I'll compute them all in one PowerShell run and print everything, then assemble.

Actually assembling the full JSON line and hashing: I'll do it in 2-3 bash calls:
Call A: compute all the helper hexes (mc_hash, vincoli_hash, contesto_hash, seed, hash_codice per variant) from labeled strings.
Call B: build s1 with those hexes, print s1 and h1 = sha(zeros64 + s1). Then s2 with prev h1, print s2, h2. Then s3, print s3, h3.

Careful with PS string handling: JSON has double quotes; use single-quoted here-strings. No single quotes inside JSON (ensure). Long here-strings in a command... The bash tool command param supports multiline strings. I'll write:

$s = @'
{...}
'@
$s = $s -replace "`r`n","" -replace "`n",""  (careful: here-string adds newline; strip)
Actually simpler: $s = '{json}' as one long single-quoted line in the command. Long but OK.

Wait multiline command: the tool says "DO NOT use newlines to separate commands (newlines are ok in quoted strings)". A here-string IS a quoted string. Should be OK. But simpler to use one long line. Let me just do:

$sha=[System.Security.Cryptography.SHA256]::Create()
function h($t){ ($sha.ComputeHash([Text.Encoding]::UTF8.GetBytes($t)) | ForEach-Object { $_.ToString('x2') }) -join '' }
Functions in PS one-liner with semicolons: yes.
Then $mc = h "whycode|MC|INT-0007" etc.
Then $s1 = '{...}' with $mc interpolated? Interpolation inside single quotes doesn't happen. Use double-quoted string with escaped double quotes? Painful. Alternative: build s1 via placeholder replace: $s1 = "{""schema"":...}" ugh.
Better: single-quoted string containing literal placeholders like __MC__ then .Replace("__MC__",$mc). Clean. Do that.

Then h1 = h ("0"*64 + $s1_full)? Wait: canonical string for hash = prev_hex + canonical_json_without_riga_hash. So h1 = h(("0"*64)+$s1) where $s1 has prev_hash "000..".
Then $s2 with prev_hash = h1 (replace __PREV__), h2 = h($h1 + $s2). Then $s3, h3 = h($h2+$s3).

Print: "S1=$s1", "H1=$h1", etc. Then in doc, printed line1 = $s1 with `"riga_hash":"$h1"` inserted after motivo object and before scelta? Sorted order: keys: capacita, catena, id, inputs, motivo, riga_hash, scelta, schema, seed, stato, ts, varianti. So insert between ]} of motivo...motivo is an object {"criterio":"incastro","dettaglio":"..."} then `,"riga_hash":"..."` then `,"scelta"...`. I'll construct $line1 = $s1 -replace '"scelta"', '"riga_hash":"' + $h1 + '","scelta"' — careful only first occurrence: scelta appears also in... "scelta" key once; but the word scelta might appear in motivo text? avoid. Use .Replace once with count? PS .Replace replaces all; ensure only one occurrence. motivo detail: "incastro 8700 contro 8400" no 'scelta'. OK.

For line 2 (riparato): fields: stato:"riparato"; varianti 2 (V01 fail then V01r repair ok); motivo object criterio:"riparazione", dettaglio "..." ; scelta "V01r". inputs different intent INT-0011. seed different.
Line 3 (fallito): stato "fallito"; varianti 3 all failing tests; scelta null (JSON null). motivo {"criterio":"nessuno","dettaglio":"..."} and maybe "consiglio". JSON null is fine in canonical JSON (define null allowed). Let me define: scelta: null when stato fallito. 

I need to be careful that hash verification command in doc matches: sha256sum equivalent shown as:
printf '%s%s' "$PREV_HASH" "$LINE_WITHOUT_RIGA_HASH" | sha256sum
Exactly: prev + line (no separator!). Define: input = prev_hash_hex + canonical_json. I'll compute h(("0"*64)+$s1) i.e. concatenation without separator. Good, state clearly.

Rounding of hex: lowercase.

OK. Also need helper hexes for line 2 and 3: mc_hash etc per line. I'll compute handfuls of labeled hashes; fine.

Let me also compute code hashes for the section 9 variants? Can just reference hash_codice values used in line 1 (V01, V02, V03). Section 9 lists the same variants: consistent.

Now sizes: dimensione 482 bytes etc. Fine as claimed numbers (they're metadata examples).

Test numbers: V01 5/5, V02 5/5, V03 3/5. Wait: should V03 (fails 2 tests) even be in "varianti" with esito "scartata_test". Yes: esito values: "ammessa" (passed all gates), "scartata_test", "scartata_compilazione", "scartata_vincolo".

Scores: V01: corr 10000, incastro 8700, prest 9400, stile 8600. V02: corr 10000, incastro 8400, prest 10000, stile 8800. Ranking: correctness equal -> incastro: 8700 vs 8400 -> V01 wins (prestazioni non considerate perche' decise prima). Great teaching point: perfetto perche' mostra l'ordine. V03 excluded (corr 6000 <10000). If included in ranking for completeness: excluded anyway at gate.

Wait: should excluded variants be ranked? No: gate removes them; they stay in registry with outcomes. The chosen is among admissible. Good.

Now the "motivo" structured: {"criterio":"incastro","dettaglio":"correttezza pari 5/5; incastro 8700 contro 8400 (scarto 300 punti)"}.

Line 1 inputs.intento_id "INT-0007" and mc_hash etc.

Now section 9 needs intent example details:
Intent: LEGGI_CSV_CONTA = "leggi un file CSV e conta, per ogni colonna, quante righe hanno un valore non vuoto; stampa una tabella".
WhyCode form: maybe show the kernel-pseudo code:
INTENTO conta_colonne_csv
  INGRESSI: percorso: testo
  USCITE: tabella conteggi per colonna
  EFFETTI: legge un file; scrive su stdout
  INVARIANTI: nessuna modifica al file; una riga di intestazione; ordine colonne conservato
  CASI_BORDO: file vuoto; campi vuoti; virgole tra virgolette; CRLF; BOM
Constraints: LINGUA=python>=3.11; DIPENDENZE=stdlib only; STILE=profilo repo a3; MEMORIA<=64MB; SICUREZZA=no eval/exec; TEST=fail-closed (given by us).

Show tests T1-T5 concretely. Bench: bench fixture 100k righe x 5 colonne; times V01=412ms V02=388ms V03=305ms (V03 fastest but fails tests: nice). prefscore: p = floor(10000 * t_min/t) => V02: 10000; V01: floor(10000*388/412)=9417; hmm I said 9400 earlier: use exact: 388/412*10000 = 9417.47 -> floor 9417. Let me use 9417 in registry. Keep consistent everywhere. V03: floor(388/305*10000)=12721 >10000: cap at 10000. Define cap at 10000 (relative to best admissible measured = 388ms). Actually define: t_min among admitted; V03 excluded anyway. For registry, V03 prestazioni: 10000 capped or leave? Simplest: only measured/admitted get prestazioni; V03 excluded: punteggi partial: correttezza 6000 only... but schema says punteggi has all fields; for excluded variants fill measured ones, others null. JSON null fine. Let me define: excluded variants report what was measured; missing = null.

Hmm, that complicates the example line 1. V03 fields: {"correttezza":6000,"incastro":null,"prestazioni":10000,"stile":null}. Fine: showed it ran tests (3/5) and bench (fastest) but was excluded. Actually if excluded at test gate, would we bench it? We bench ALL that ran tests? Wasteful. Simplify: bench only admitted candidates (post-gate). So V03: prestazioni null. And V03 incastro/stile null (estimation skipped for excluded). Good: V03 punteggi {"correttezza":6000,"incastro":null,"prestazioni":null,"stile":null}.

Incastro values: V01 8700, V02 8400, stile V01 8600, V02 8800. Defined as estimated by rules+model; store "stimato": true? Add field in punteggi? Keep punteggi flat ints for canonical simplicity; add "punteggi_stimati": ["incastro","stile"]. Hmm more fields... Let me add inside each variant: "stima": true/false? Simplify: document that incastro and stile are always estimated (rules+model, cached) and correttezza/prestazioni are measured. No extra field needed. Fine.

Now line 1 varianti array. Let me draft exact JSON (keys sorted):

{"dipendenze":0,"dimensione":482,"esito":"ammessa","hash_codice":"<hc1>","id":"V01","punteggi":{"correttezza":10000,"incastro":8700,"prestazioni":9417,"stile":8600},"strategia":"stdlib-csv-loop","test":{"esito":"ok","passati":5,"totali":5}}
{"dipendenze":0,"dimensione":441,"esito":"ammessa","hash_codice":"<hc2>","id":"V02","punteggi":{"correttezza":10000,"incastro":8400,"prestazioni":10000,"stile":8800},"strategia":"stdlib-counter-funzionale","test":{"esito":"ok","passati":5,"totali":5}}
{"dipendenze":0,"dimensione":258,"esito":"scartata_test","hash_codice":"<hc3>","id":"V03","punteggi":{"correttezza":6000,"incastro":null,"prestazioni":null,"stile":null},"strategia":"split-manuale","test":{"esito":"fallito","passati":3,"totali":5}}

Note attribute order: strategia includes letters; sorted: dipendenze, dimensione, esito, hash_codice, id, punteggi, strategia, test: yes alphabetical: d,d,e,h,i,p,s,t. punteggi: correttezza, incastro, prestazioni, stile: c,i,p,s yes.

Top-level line1:
{"capacita":"media","catena":{"prev_hash":"000...0"},"id":"CLP-20261017-0001","inputs":{"contesto_hash":"<ctx>","intento_id":"INT-0007","mc_hash":"<mc>","regole_versione":"rules-1.0.0","vincoli_hash":"<vinc>"},"motivo":{"criterio":"incastro","dettaglio":"correttezza pari 5/5; incastro 8700 contro 8400, scarto 300"},"scelta":"V01","schema":"whycode.collasso/1","seed":"<seed16>","stato":"collassato","ts":"2026-10-17T15:42:07Z","varianti":[...]}

Check sorted: capacita, catena, id, inputs, motivo, scelta(c?), scelta vs schema: scelta s-c-e, schema s-c-h: "scelta" < "schema" yes so scelta before schema. seed before stato before ts before varianti: s,e (seed), s,t,a (stato), t,s (ts), v (varianti): seed < stato < ts < varianti. Good.
inputs sorted: contesto_hash, intento_id, mc_hash, regole_versione, vincoli_hash: c,i,m,r,v yes.
After inserting riga_hash: capacita, catena, id, inputs, motivo, riga_hash, scelta, schema, seed, stato, ts, varianti. r after m, before s. Good.

Line 2 (riparato): 
{"capacita":"bassa","catena":{"prev_hash":"<H1>"},"id":"CLP-20261017-0002","inputs":{"contesto_hash":"<ctx2>","intento_id":"INT-0009","mc_hash":"<mc2>","regole_versione":"rules-1.0.0","vincoli_hash":"<vinc2>"},"motivo":{"criterio":"riparazione","dettaglio":"V01 falliva T2; riparazione V01r passa 4/4"},"scelta":"V01r","schema":"whycode.collasso/1","seed":"<seed2>","stato":"riparato","ts":"2026-10-17T16:05:33Z","varianti":[{"ciclo_riparazione":1,...}]}

Hmm "ciclo_riparazione" extra field on repair variant: {,"ciclo_riparazione":1} sorted after? Keys: ciclo_riparazione, dipendenze, dimensione, esito, hash_codice, id, punteggi, strategia, test: c,d,d,e,h,i,p,s,t. OK but adds complexity; alternatively keep same schema and mention in test note. Let me include "ciclo_riparazione":1 in the repaired variant; it's informative. And original V01 has ciclio_riparazione 0? Omit for 0 (absence = 0). Document: optional field.

Line 3 (fallito):
{"capacita":"media","catena":{"prev_hash":"<H2>"},"id":"CLP-20261017-0003","inputs":{...intento INT-0012...},"motivo":{"criterio":"nessuno","dettaglio":"3 varianti, 0 ammesse; riparazione 2 cicli esaurita; maestro non disponibile","consiglio":"fornire esempi di test o correggere il vincolo VIN-4"},"scelta":null,"schema":"whycode.collasso/1","seed":"<seed3>","stato":"fallito","ts":"2026-10-17T16:31:52Z","varianti":[V01 0/4 scartata_test, V02 0/4, V01r 1/4 ciclo 1, ...]}

Careful: "consiglio" key inside motivo: motivo object sorted keys: consiglio, criterio, dettaglio: c<c? consiglio vs criterio: cons vs crit: 'o' < 'r' so consiglio first. OK.
Timeout consideration: fine.

Also line 2 motivo sorted: criterio, dettaglio.

Now compute. I need to write the PowerShell command. Let me define helper h function. Note: PS 5.1. String concatenation with +. Use .Replace for placeholders.

Command A (compute inputs):
$sha=[System.Security.Cryptography.SHA256]::Create()
function h([string]$t){ (($sha.ComputeHash([System.Text.Encoding]::UTF8.GetBytes($t)))|%{$_.ToString('x2')}) -join '' }
$mc=h 'whycode|MC|INT-0007'; $vin=h 'whycode|VIN|python-stdlib-stile-a3'; $ctx=h 'whycode|CTX|python-3.12|stile-a3|media'; $seed=(h 'whycode|SEED|INT-0007') .Substring(0,16)
Careful function call in PS: h 'string' works (positional param). With function defined with [string]$t param, calling h 'x' binds positional. Yes.
Wait: % is alias for ForEach-Object; inside function OK.

Actually simpler: ($sha.ComputeHash(...) | ForEach-Object { $_.ToString('x2') }) -join ''

Then $hc1 = (h 'whycode|COD|V01|stdlib-csv-loop').Substring(0,32) etc.
Print all.

Command B (build lines): I'll embed the computed hexes literally (from output of A) to avoid variable carry-over between tool calls (state doesn't persist). So command B: define h again, paste in the hexes, build $s1 as single-quoted with placeholders replaced... if I already have hexes, just write them inline directly in the JSON string; no placeholders needed except prev_hash chain values which compute in-session. So:

$sha... function h...
$s1='{"capacita":...}'   (with literal mc/ctx/etc hexes, prev zeros)
$h1=h (('0'*64)+$s1)
$s2='...' with prev=$h1 -> need interpolation: build $s2 = $s2t.Replace('__P__',$h1) where $s2t is single-quoted template.
$h2=h ($h1+$s2)
$s3=$s3t.Replace('__P__',$h2); $h3=h ($h2+$s3)
Write-Output "S1=$s1"; "H1=$h1"; "S2=$s2"; "H2=$h2"; "S3=$s3"; "H3=$h3"

Risk: output could wrap? PowerShell Write-Output strings print as-is; long lines fine.

Then in the doc, insert riga_hash. To be extra safe, I could have the command build the final printed lines too: $line1 = $s1.Replace('"scelta"','"riga_hash":"'+$h1+'","scelta"') and output LINE1=$line1, etc. Yes do that. Then doc = copy LINE1/2/3 exactly.

Check for accidental single quotes in JSON: avoid apostrophes entirely in JSON strings. My strings: "correttezza pari 5/5; incastro 8700 contro 8400, scarto 300" no apostrophes. Good. Prosa italiana normally has apostrophes but I'll write without in JSON.

Also ensure no ' characters from "perche'" etc in JSON values: use "perche" without apostrophe? Just avoid such words. Fine.

Edge: JSON null: canonical form "null". Fine.

Now section 6 determinism test: "stesso input 100 volte: stessa scelta tutte le volte". Procedure: freeze registry copy, run collapse 100x in isolated tmp, compare chosen id + full ranking + seed; also vary process, time, working dir; also property test: permutation of variant order -> same ranking (canonical sort). Also cross-machine best effort. State: the pure function is exact; the generation step is cached so tests use recorded variants (determinism of collapse guaranteed; determinism of generation is "ricostruibile", declared best-effort, with the magazzino as source of truth).

Tools spec: give exact CLI and output examples:
- `whycode replay --id CLP-20261017-0001 --check` output sample JSON with esito "identico".
- `whycode diff --id A --id B`.
- `whycode audit --dal 0001` output summary + first divergent line if any.
- `whycode verifica --id X` full.

Section 8: cost tables:
- Axes multiplicative example: 5 strategie x 4 librerie x 3 gestioni errore x 2 stili = 120; cap N=7 -> campione stratificato.
- Time budget defaults: interattivo 90s (p95), notturno/lotto 900s, repair 3x60s.
- Token budget: per variant avg 800 output tokens; N=7 -> 5.6k tokens; N=30 -> 24k tokens. WhyLocalLM speed assumption: 20-40 tok/s => 30 variants ~ 10-20 min: only in "notturno" class.
- Degradation ladder: PIENA (30, bench full, maestro spareggio no), MEDIA (15, bench top-4), BASSA (7, bench top-2), MINIMA (3, no bench, regole pure, mode in context hash). Thresholds: RAM libera >=24GB piena; 12-24 media; 6-12 bassa; <6 minima. (PC di Whyed: RAM corta, 35B non parte senza riavvio: aligned with PROGETTO.md point 6). 
- Cache: collapse cache: exact (mc_hash, vincoli_hash, contesto_hash, rules) -> riuso con verifica rapida (rerun tests ~seconds); "ogni volta piu' resistente" effect with numbers: second time cost -90% tokens.
- When NOT to explore: intento banale ($triviality: few LOC estimate, no branching axes), reuse hit, deadline mode, repair mode.
- Graceful degradation behavior: degrade, record "capacita" and "modalita": still deterministic given same capacity class; if capacity changes between runs, records differ and diff tool explains "capacita diversa" not "bug".

Section 10 open decisions:
1. ID: contatore vs ULID (scelto contatore leggibile + data; aperto se serve ordinamento distribuito).
2. Firma esterna della catena (anchor) vs solo catena: aperto: firma GPG periodica di "testa" della catena.
3. calibrazione pesi incastro (40/25/20/15): aperto, da tarare su repo reali.
4. User-level: metri stile (nesting, lunghezza funzioni): soglie da fissare.
5. Repair budget default 3 cicli: aperto.
6. Maestro frontier: consenso/no; privacy (frontier = cloud): default NO per privacy; maestro solo on-demand esplicito. In PROGETTO maestro allowed "quando serve piu' potenza". Spec: aperto con default locale-only.
7. Partecipazione della "capacita" all'hash contesto: chosen yes; alternativa scartata: escluderla (violerebbe determinismo).
8. Magazzino varianti: compressione? Aperto.
Alternative scartate section: random among top-k; LLM-judge only; full enumeration; pure beam search; blockchain; floats in scores; storing full code in registry (bloat); choosing "the single best by model opinion" without tests.

Also mention standard references: beam search & diverse beam search (Vijayakumar 2016), PRNG seeding practice, PRML-style successive halving/Hyperband (Li 2018): these can be named as inspirations. Maybe do web searches to confirm citation years. I know: Diverse Beam Search: Decoding Diverse Solutions from Neural Sequence Models, Vijayakumar et al. 2016 (arXiv 1610.02424). Hyperband: Li, Jamieson, DeSalvo, Rostamizadeh, Talwalkar 2018 JMLR "Hyperband: A Novel Bandit-Based Approach to Hyperparameter Optimization"; successive halving Jamieson & Talwalkar 2016. SplitMix64: Steele et al 2014. PCG: O'Neill 2014. Those are solid from memory. Web search optional; let me do 3 quick searches to honor the allowance and confirm 2026 context for reproducibility of local LLM inference. Honestly, I might skip websearch entirely: knowledge sufficient. But the task explicitly permits up to 3; it doesn't require them. Given high quality bar and risk of hallucinating a citation year, maybe verify one: diverse beam search year? I'm confident 2016. Hyperband 2018 JMLR. Fine. Skip searches? The instructions say "Fino a 3 ricerche web solo per dettagli specifici (beam search, campionamento seedato, riproducibilita')" - "up to 3". I'll do 2 quick ones for reproducibility facts (LLM sampling determinism caveats) to be safe, since spec makes strong claims. Actually the claims I make: "sampling con seed fisso non garantisce la stessa sequenza tra build/hardware diversi; su stessa build/hardware con stessi parametri si puo' riprodurre" - this is well established (e.g., PyTorch reproducibility docs; llama.cpp seed). I'll do one search to confirm llama.cpp/vLLM seed reproducibility status as of 2025-2026, and one on diverse beam search. Let me do both in parallel, quickly.

Then compute hashes, then write file, then verify line count and check constraints (no em dashes, no emoji). Also verify no other files created.

Length target: aim ~650-750 lines. That's a lot of writing but required (min 400). Let me be careful with quality over filler; detail sections naturally长. Italian with short sentences.

Also the writing rules: "Niente trattini lunghi (em dash): usa i due punti o le parentesi." Also avoid en dash probably. Use normal hyphen only in compound words? Better avoid " - " as separator; use ":" or parentheses. Numbers ranges: "3-5" hyphen ok? A hyphen in ranges is not em dash; acceptable. But instruction only bans em dash; keep hyphens minimal but ranges like 5-15 fine.

No emojis. ASCII-friendly: use e' for è, a' for à? PROGETTO.md uses "e'" without accent. I'll use accents actually? It uses "e'" style ("cos'e'", "grammatica minima"). To be consistent with the project style, use the apostrophe style in prose. In JSON avoid apostrophes: use "e" spelled without accent where needed... JSON values rarely need accented words; fine.

Now, an important extra: the doc should state the relationship with other levels: L2 receives Modello di Comprensione from L1 and hands chosen realization to L3/L4 (synthesis+optimization happen inside variant generation? Hmm. In PROGETTO, L3 is synthesis and L4 optimization. L2 is the space and collapse. So variants are generated by L3 machinery; L2 is the framework of space + collapse + registry. The spec should clarify interfaces: input: intento + MC hash + vincoli + contesto; variants produced by "generatore" (L3) as artifacts; collapse decides and records. Also L4 provides measurements (bench) and may run optimization loops; the collapse can be re-invoked after optimization passes as new round. Keep interfaces explicit with a small diagram (ASCII).

Also define "potenziale" more carefully: the potential of variant = its score vector; the "potenziale" concept also could be seen as the space's structure (how many share each strategy). I'll define: potenziale P(v) = vettore dei quattro criteri; and "ordine di potenziale" = lexicographic. Example.

Also define variante example: V01 code snippet (few lines). Show actual Python code for the 3 variants in section 9. Let me write them.

V01 (stdlib csv, loop):
```python
import csv
import sys

def conta_non_vuoti(percorso: str) -> dict[str, int]:
    conteggi: dict[str, int] = {}
    with open(percorso, newline="", encoding="utf-8-sig") as f:
        lettore = csv.reader(f)
        intestazioni = next(lettore, [])
        for colonna in intestazioni:
            conteggi[colonna] = 0
        for riga in lettore:
            for i, cella in enumerate(riga):
                if i < len(intestazioni) and cella.strip():
                    conteggi[intestazioni[i]] += 1
    return conteggi

def main() -> None:
    for nome, n in conta_non_vuoti(sys.argv[1]).items():
        print(f"{nome}: {n}")

if __name__ == "__main__":
    main()
```
Roughly 480 bytes? That's more like 700 bytes. dimensione 482 is too small for this code. Let me set realistic sizes: V01 ~740, V02 ~610, V03 ~380. Update registry JSON accordingly. Fine: dimensione: V01 738, V02 612, V03 381. I'll adjust. (The example numbers just need plausibility and consistency; sizes aren't hashed against real code, only hash_codice is a labeled sha. To be more honest I could compute real sha256 of the exact code strings and use them... That'd be cooler: hash_codice = sha256 of the code exactly as in doc. But then the code text in doc must match my PS string exactly (newlines etc). Doable but error-prone with here-strings and escaping (code has double quotes: f"{nome}: {n}" - double quotes inside single-quoted PS string fine). The code contains no single quotes? f-strings with double quotes ok. V03 code maybe uses split(",") with double quotes. Doable. But computing the hash of multi-line code where doc rendering must be byte-identical is risky (CRLF/LF!). The doc written by my write tool uses \n. If I hash with "`n" in PS (backtick n = LF), and doc file has LF, reader on Windows copying would get CRLF... Verification would fail anyway because canonicalization of what? Keep it simpler: hash_codice = sha256 of normalized code (LF newlines, no trailing spaces, trailing newline at end). I'll compute over strings I control with `n joined. Hmm, effort vs value: the user asked "Numeri e formato veri" mainly for the trace example. The chain hashes (riga_hash) are the crucial "veri" part: those I compute exactly. For hash_codice I'll compute real sha256 of "whycode|COD|V01|stdlib-csv-loop" style keys? That's not the code hash, it's a label hash; misleading field name... I'll define hash_codice = sha256 della forma canonica del codice (normalizzata LF) and for the example compute real values from the code strings. Let me try: build the 3 code strings in PS with `n, compute hashes, and replicate the exact strings in the doc (with explicit "normalizzato: fine riga LF, nessuno spazio in coda"). The doc code block content = same lines joined. I must be careful that in the doc I reproduce exactly (no leading spaces differences; code block content as-is). I'll construct in PS:

$c1 = 'import csv' + "`n" + 'import sys' + ... building line by line is tedious. Alternative: here-string @' '@? Here-string in single-quoted form preserves content, newlines are CRLF or LF depending on the script source (which I write in the command; likely LF as I type \n; but the bash tool may convert?). Uncertain.

Decision: keep hash_codice as sha256 of a line-normalized code string computed in PS from a here-string, accepting small risk... no. Simpler decision: define field hash_codice = "sha256 del codice sorgente nella forma canonica (righe con LF, senza spazi finali, newline finale garantito)". For the example, compute from PS single-quoted string with literal `n escapes: I'll write $c1 = "line1`nline2`nline3" using double-quoted string with backtick-n. Inside double quotes, $ chars would interpolate! Code has f"{nome}: {n}" with {n} not $; but V02 or V03 might have $ ? No, Python: no $. Double-quoted PS string interpolates $var; Python code has no $, so safe except backtick usage in code (none). But double quotes inside code: "newline=\"\"" would need PS escaping of ". Code uses "" quotes in f-strings: f"{nome}" contains " characters which inside PS double-quoted string need doubling or backtick escape. Ugh.

Alternative: use single-quoted PS strings for each LINE, join with "`n": $c1 = @('line1','line2','line3') -join "`n". Lines contain " but that's fine inside single quotes. Lines must not contain ' (single quote). Python code with no single quotes is doable (use double quotes everywhere). Strings in code like "utf-8-sig" fine. Then $hc1 = h $c1. And in the doc, code block = same lines. 

Then sizes = UTF-8 byte count of $c1: ($enc.GetBytes($c1)).Length. Real numbers! Nice. And benchmark claims remain synthetic (fine, they're measurements by definition).

OK let me commit: I'll build codes as arrays of lines in PS, join with "`n", compute sha and byte length. Then reproduce exactly in doc (indentation preserved; the doc code block lines = exactly those strings). Note: my write tool writes the file content precisely as I give it. Code block in markdown: lines are content lines; no trailing spaces. I'll trust.

One more consideration: the hash function used in spec is SHA-256; PowerShell .NET SHA256 fine, lowercase hex via ToString('x2').

Plan the PS sessions:

Session A: compute input hashes for the 3 lines and the 3 code hashes and sizes:
```
$enc=[System.Text.Encoding]::UTF8
$sha=[System.Security.Cryptography.SHA256]::Create()
function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t)))|ForEach-Object{$_.ToString('x2')}) -join '' }
$c1=@('import csv','import sys','',...)-join "`n"
$hc1=h $c1; $sz1=$enc.GetBytes($c1).Length
... print
```
Then hashes for mc/vin/ctx/seed per line.

Session B: build the 3 full lines given all hexes; compute chain; print final lines with riga_hash inserted.

Potential pitfalls: PowerShell 5.1 output of long strings fine. The `-join` on array of strings fine. Function with param [string]$t: calling h $c1 -c1 positional ok.

Also note: in session B, JSON contains ";" characters? Yes in motivo text "correttezza pari 5/5; incastro..." - semicolon inside PS single-quoted string fine. It contains "/" fine. Contains "->"? avoid. OK.

Also double quotes inside single-quoted PS string: fine, no escaping.

One more: PowerShell single-quoted strings treat backtick literally, good.

Let me also decide times: V01 412 ms, V02 388 ms => prestazioni V02 10000, V01 floor(388/412*10000)=floor(9417.47)=9417. V03 not benched (null). Also define prestazioni cap 10000 (best gets exactly 10000).

stile: V01 8600, V02 8800 (both est). incastro: 8700 vs 8400. The winner: incastro decides: V01 8700 > V02 8400. So scelta V01 despite being slower. Motivo: "correttezza pari 5/5; criterio decisivo incastro 8700 contro 8400". 

Now line 2 scenario: intento INT-0009: "genera un token casuale esadecimale di 32 caratteri usando solo stdlib". Variants: V01 uses secrets.token_hex(16) - wait that IS stdlib. Repair scenario: V01 first used random.choice on string without secrets (test T2 checks crypto-grade via mocking secrets? meh) - simpler repair story: V01 failed test T3 (gestione mock) ... Let me pick: V01 initially used "uuid4().hex" which fails test T2 (verifica uso di secrets, linter di sicurezza: vincolo sicurezza: generatori crypto solo da secrets) -> VIN soft? Make it a hard vincolo "SICUREZZA: solo secrets per token" discovered via probe... A repair: V01r replaces uuid4 with secrets, passes 4/4. Fine, plausible. Line 2 varianti: V01 (esito scartata_test, 3/4), V01r (ciclo 1, ammessa 4/4, punteggi corr 10000, incastro 8900, prestazioni 9800, stile 9000), maybe V02 also. Keep 2 variants + repaired. scelta V01r, stato riparato.

Line 3: INT-0012: "leggi un file Excel multipagina e unisci i fogli" with vincolo DIPENDENZE=stdlib only, python senza openpyxl: nessuna variante puo' farcela (xlsx richiede zip+parse XML: actually possible via zipfile+xml stdlib! eh... choose better failing intent: "connetti a Oracle con driver nativo" test fail). Simpler: the tests are provided by Whyed and are failing/broken? Honest failure: varianti 0/4 because test fixture missing (file di esempio assente) -> consiglio: fornire fixture. stato fallito, scelta null. Good: shows failure due to environment, not code. Or "riparazione esaurita". I'll use: 3 variants, best 2/5; 2 repair cycles; still 0 admitted (all <5/5 with fail-closed policy); maestro non disponibile (privacy default); consiglio: "fornire esempi di input reali (fixture) o allentare il caso di bordo T5".

fail-closed: define policy: a variant is admitted only if all tests pass (unless vincolo test policy = "quorum"). Good to state.

Now section 4 numbered examples (3): 
- Esempio 4.1: 2 varianti differiscono su correttezza -> chosen higher, stop.
- Esempio 4.2: equal correctness, equal fit, perfazio differ -> perf decides.
- Esempio 4.3: all four equal -> tie-break chain: deps, size, memory frequency, id.
Give numbers.

Also spec the seed derivation formula and hash chain formula with exact strings:
- seed = primi 16 hex di sha256("whycode/seed/v1|"+mc_hash+"|"+vincoli_hash+"|"+contesto_hash+"|"+regole_versione)
- riga_hash = sha256(prev_hash + forma_canonica(evento_senza_riga_hash))
- prev della prima riga: 64 zeri.

The example lines must use rights seeds consistent with formula? To be truly verifiable, the seed itself should equal that formula! Let me compute seeds with the formula too. Yes: in session A compute mc, vin, ctx hashes; then seed = substring(0,16) of sha256("whycode/seed/v1|"+mc+"|"+vin+"|"+ctx+"|rules-1.0.0"). Do it. Then reader can verify seed too. 

For line 2 and 3, same formula with respective hashes and rules version. Good.

The mc/vin/ctx hashes themselves: define as sha256 of canonical MC etc. In example: I can say "mc_hash = sha256 della forma canonica del Modello di Comprensione" and give value; the actual MC content isn't fully in doc, so unverifiable, but fine (we show the CSV intent; could even provide a small canonical MC JSON in section 9 and compute its hash for real!). Let me do that: section 9 shows a compact MC JSON for the intent; compute its sha256 = mc_hash used in line 1. That's excellent: fully coherent example. MC JSON (canonical, sorted keys, compact):
{"autore":"L1","intento_id":"INT-0007","invarianti":["intestazione presente","ordine colonne conservato","file non modificato"],"nome":"conta_colonne_csv","usi":{"ingressi":["percorso: testo"],"uscite":["conteggi: mappa testo->intero"],"effetti":["lettura file","scrittura stdout"]},"versione_mc":"mc-1"}
Hmm keys: autore, intento_id, invarianti, nome, usi, versione_mc sorted: a,i,i,n,u,v: autore, intento_id, invarianti: "intento_id" vs "invarianti": int vs inv: 't'(116) vs 'v'(118): "intento_id" < "invarianti" yes. Good. Then mc_hash = h of exactly that string. In session A I'll include the full MC JSON string and compute. And in doc print it verbatim (code block) so reader can verify mc_hash.

Similarly vincoli hash: canonical JSON of the constraint set; print in section 9 and use same string for hash. Constraint set JSON:
{"vincoli":[{"categoria":"versione_linguaggio","espressione":"python>=3.11","id":"VIN-1","origine":"repo","prova":"pyproject.toml","severita":"dura"},...]}
Sorted keys in each: categoria, espressione, id, origine, prova, severita: c,e,i,o,p,s yes.
Include VIN-2 dipendenze: "dipendenze_esterne == 0", VIN-3 sicurezza: "no eval/exec", VIN-4 stile: profilo a3, VIN-5 test policy fail-closed. Then the array order: definition order; for canonical hashing, arrays keep order (must fix: order as listed). State: "l'ordine di un array fa parte della forma canonica" - fine.

contesto_hash: canonical context JSON:
{"capacita":"media","grammatica":"tree-sitter-python-0.21","profilo_stile":"a3","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-8b-q4"} keys sorted: capacita, grammatica, profilo_stile, sistema, toolchain, wlm. nested toolchain single key. Print and hash. Reader can verify mc_hash and vincoli_hash fully. 

Seed formula uses these: verify-able. Chain hashes verify-able. This example is rock solid.

For lines 2 and 3, I won't print their MC/context; just hashes (opaque). Acceptable: state that we omit for space, hashes are real-looking but their inputs are not shown. Hmm "veri"... Line 2/3 inputs unverifiable anyway since not reproducible by reader; mark them as "esempi illustrativi, catena coerente" - but chain itself verifiable once line1 hash given. Good: chain integrity is verifiable across all three; content of 2 and 3 is illustrative.

Wait, but line 2's prev = h1 which we computed; reader can verify line2 hash given h1; yes.

Now build sessions. Session A computes:
- MC JSON string -> mc1; print MC string and mc1.
- VIN JSON string -> vin1.
- CTX JSON string -> ctx1.
- seed1 = substr(h("whycode/seed/v1|"+mc1+"|"+vin1+"|"+ctx1+"|rules-1.0.0"),0,16)
- code strings c1,c2,c3 -> hc1,hc2,hc3, sizes s1,s2,s3. Also print codes to copy exactly? I already know them; I'll write them in doc first and use same lines in PS. Risk of mismatch: I'll define the code lines IN the PS command, print them, then copy from output? The output will have them; but I'll write the doc code blocks from my own typing anyway. To ensure match, copy from PS output. Actually simpler: I write doc code blocks first (in my head), and in PS I type the same lines. They must match; I'll be careful. The risk is only for hash "correctness as claimed", minor. But let's just copy from PS output into the doc to be safe. The PS output prints each code with delimiters; I'll copy exactly.

Hmm wait, simpler alternative: compute hashes of the code AFTER writing the file? Can't modify file after (well I could edit, it's the same file, allowed: "scrivi SOLO il file ... con il tool write" - arguably edits to same file ok but let's not). Plan: write file once with all content; before writing, run PS sessions. So I need codes finalized before writing. Fine: define code strings now in my head, run PS, then copy from output.

Let me draft the 3 Python variants (no single quotes!):

V01 stdlib-csv-loop:
```
import csv
import sys


def conta_non_vuoti(percorso: str) -> dict[str, int]:
    conteggi: dict[str, int] = {}
    with open(percorso, newline="", encoding="utf-8-sig") as f:
        lettore = csv.reader(f)
        intestazioni = next(lettore, [])
        for nome in intestazioni:
            conteggi[nome] = 0
        for riga in lettore:
            for i, cella in enumerate(riga):
                if i < len(intestazioni) and cella.strip():
                    conteggi[intestazioni[i]] += 1
    return conteggi


def main() -> None:
    for nome, n in conta_non_vuoti(sys.argv[1]).items():
        print(f"{nome}: {n}")


if __name__ == "__main__":
    main()
```
Contains double quotes only. No single quotes. Good. Contains $ ? No. Backtick? No.

V02 stdlib-counter-functional:
```
import csv
import sys
from collections import Counter


def conta_non_vuoti(percorso: str) -> Counter:
    with open(percorso, newline="", encoding="utf-8-sig") as f:
        lettore = csv.reader(f)
        intestazioni = next(lettore, [])
        cella_piena = [
            intestazioni[i]
            for riga in lettore
            for i, cella in enumerate(riga)
            if i < len(intestazioni) and cella.strip()
        ]
    return Counter(cella_piena)


def main() -> None:
    for nome, n in conta_non_vuoti(sys.argv[1]).items():
        print(f"{nome}: {n}")


if __name__ == "__main__":
    main()
```
Hmm lists comprehension materializes all; fine.

Wait: V02 must pass all 5 tests. With utf-8-sig and csv.reader it should. OK.

V03 split-manuale (fails quoted commas + BOM/CRLF?):
```
import sys


def conta_non_vuoti(percorso: str) -> dict[str, int]:
    with open(percorso, encoding="utf-8") as f:
        righe = f.read().splitlines()
    intestazioni = righe[0].split(",")
    conteggi = {nome: 0 for nome in intestazioni}
    for riga in righe[1:]:
        celle = riga.split(",")
        for i, cella in enumerate(celle):
            if i < len(intestazioni) and cella != "":
                conteggi[intestazioni[i]] += 1
    return conteggi


def main() -> None:
    for nome, n in conta_non_vuoti(sys.argv[1]).items():
        print(f"{nome}: {n}")


if __name__ == "__main__":
    main()
```
Fails T4 (quoted comma) and T5 (BOM in header name, CRLF handles ok with splitlines). passes T1 (if simple), T2 empty file? righe[0] IndexError on empty file -> fails T2 too? Then 3/5 = passes T1, T3, T5? Let's recount: T1 simple ok? intestazioni and counts ok. T2 file vuoto: crash -> fail. T3 campi vuoti: ok. T4 quoted: fail. T5 BOM: header first name has BOM char -> key mismatch -> counts mismatch -> fail. So 2/5, not 3/5. Adjust registry: V03 passati 2, totali 5, correttezza 4000. Let me finalize tests list:

T1: file 3 righe x 3 colonne semplice. V01 ok V02 ok V03 ok.
T2: file vuoto (0 byte): atteso: tabella vuota, exit 0. V01: next(lettore, []) -> [] -> nessuna colonna -> stampa nulla ok. V02 ok. V03: righe[0] IndexError fail.
T3: celle vuote: alcuni campi vuoti -> non contati. V01 ok (strip). V02 ok. V03 ok (!= "" check, but cella.strip() missing: cella " " counts as full? T3 fixture uses empty string exactly, ok). 
T4: campo con virgola tra virgolette: "Roma, IT" -> csv ok; split fails (extra field). V01 ok V02 ok V03 fail.
T5: BOM + CRLF: utf-8-sig ok; V03 utf-8 leaves BOM char in first header -> output nome sbagliato, fail.

So V03: T1 ok, T2 fail, T3 ok, T4 fail, T5 fail => 2/5 = 4000. Update registry & narrative. 

Also note V03 bench: not benched (excluded). Benchmark table shows V01 412, V02 388. Good.

Now the sizes: compute real via PS.

Test fixture numbers: bench: 100000 righe x 5 colonne, file 4.8 MB. Numbers plausible.

Fit scoring detail example: profilo a3 (from repo fingerprint): rules: "usa csv della stdlib" (V01 +, V02 +), "nessuna list comprehension lunga (>6 righe) per leggibilita'" (V02 -), "f-strings" both ok, "type hints" V01 full, V02 Counter return type = Counter (typed ok), "funzioni <= 20 righe" both ok. => incastro V01 8700 vs V02 8400. stile: V01 8600, V02 8800 (V02 fewer lines). This explains.

Also section 4 needs its own numeric examples; I can reuse small generic ones (V_a, V_b...) without full JSON.

Now section 2 numbers: budget table per class:
| Classe di contesto | N varianti | Note |
| frammento usa e getta (<=30 righe attese) | 3 | tempo/budget minimi |
| script personale | 5 | |
| codice dentro repo ospite | 7 | default |
| libreria condivisa o pubblica | 15 | bench obbligatorio |
| nucleo critico (core, dati, soldi) | 30 | bench + riparazione estesa |
And repair adds up to 5 per ciclo, max 3 cicli.

Temperature table: esplorazione 0.8-1.0 (idee diverse), bilanciata 0.5-0.7 (default), conservativa 0.1-0.3 (riparazioni, stile stretto). top_p 0.95, top_k 40 (if supported), max_tokens per variant by class.

Diversity: strategies axis list for example: for CSV: {stdlib-csv, manuale, pandas, polars, numpy, duckdb, awk-style...}. Require: at least max(2, ceil(N/3)) distinct strategie; pairwise similarity check: normalizza -> token set -> Jaccard <= 0.85; if exceeded, resample that slot with temperature +0.1 (up to 3 tentativi); record flag "diversita_forzata": true per variant.

Dedup: hash AST normalizzato (tree-sitter) or token stream; duplicates dropped and generation continues until N slots filled or budget exhausted.

Section 3 format:
{
  "id": "VIN-2",
  "categoria": "dipendenze",
  "espressione": "dipendenze_esterne == 0",
  "severita": "dura",
  "origine": "umano",
  "prova": "import AST: ogni import appartiene a {stdlib}"
}
Table of categories with "come filtra" text. Also explain hard vs soft; prova field (how the system checks/refuses). And the constraint normalization: each expr is evaluated by a small deterministic evaluator (no model!) with primitives: import_set(), loc(), cc_max(), extern_deps(), type_hints(), lang_version(), mem_peak_mb(), etc. Good: evaluator functions on a "scheda tecnica della variante" (extracted metrics). So constraints = predicates over extracted facts. Deterministic. 

Also "se due vincoli duri si contraddicono": pre-check pairwise heuristic + empty-set detection at filter time -> record CONFLITTO and abort with report.

Section 4 phases and examples with numbers. Example 4.1:
V_A: corr 10000, V_B: corr 8000 -> V_A vince; stop (altri criteri non contano).
Ex 4.2: equal corr, incastro equal 9000, prestazioni 9800 vs 9700 -> winner B... numbers.
Ex 4.3: all equal: deps 2 vs 0 -> fewer deps wins; if equal sizes 500 vs 480 -> smaller; if equal -> frequenza strategia in memoria 12 vs 7 -> 12; if equal -> id minore ("V04" < "V19"). Wait id lexicographic: "V04" < "V19" yes.

Also sub-detail: comparing quantized ints; comparison of null: only relevant for excluded variants (not compared). 

What if two variants have identical code? dedup prevents.

Section 5 field table: field | tipo | obbligatorio | descrizione. ~15 rows. Then canonicalization rules list. Then chain formula. Then 3 lines. Then verification snippet:
PowerShell one-liner:
$l = (Get-Content registro.jsonl)[0]; $o = $l -replace '"riga_hash":"[0-9a-f]{64}",?',''; ... hmm: removal must leave valid JSON: riga_hash is in middle; removing `"riga_hash":"...",` leaves the rest valid? Original: ...,"motivo":{...},"riga_hash":"...","scelta":"V01",... Removing the field+following comma? If I remove `"riga_hash":"<64>"` and one of the commas... Easier for reader: instruct: canonical string = line minus the substring `"riga_hash":"<64hex>",` (the comma AFTER it). Since riga_hash is not last (varianti after), pattern with trailing comma works. So regex: `"riga_hash":"[0-9a-f]{64}",`. Then input string = prev + that. Provide bash-ish and PowerShell examples. Since Whyed runs Windows: give PowerShell example primarily, maybe sha256sum for WSL as aside. Keep one clean example:

$righe = Get-Content -LiteralPath registro.jsonl
$prev = "[CHIAVE RIMOSSA]"
foreach ($r in $righe) {
  $senza = $r -replace '"riga_hash":"[0-9a-f]{64}",',''
  $h = [BitConverter]::ToString(([System.Security.Cryptography.SHA256]::Create()).ComputeHash([Text.Encoding]::UTF8.GetBytes($prev + $senza))).Replace("-","").ToLower()
  ...compare with extraction...
}
Getting complicated; but can present the tool `whycode audit` as the real way and the manual snippet as "verifica a mano" simplified. Keep snippet short and correct-ish. Maybe simpler Python snippet (widely readable):

python -c for line verification... Let me write a small Python one (no external deps):

```python
import hashlib, json
prev = "0" * 64
for riga in open("registro.jsonl", encoding="utf-8"):
    riga = riga.rstrip("\n")
    d = json.loads(riga)
    atteso = d.pop("riga_hash")
    canonica = json.dumps(d, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    reale = hashlib.sha256((prev + canonica).encode()).hexdigest()
    print(d["id"], reale == atteso)
    prev = atteso
```
Wait: but canonical string used for hashing was produced by my PS concatenation which is the literal text of the line minus riga_hash field INCLUDING the JSON syntax... json.dumps with sort_keys and compact separators reproduces the same string ONLY if my PS string equals that serialization exactly. I'll make sure it does (keys sorted, compact, no spaces, ASCII only, null as null). Python json.dumps: separators=(",", ":"), sort_keys=True, ensure_ascii=False; numbers: ints fine; null -> null. My PS strings: `{"capacita":"media",...}` exactly compact. One subtlety: json.dumps escapes non-ASCII if ensure_ascii True; our text ASCII only anyway. Also "/" not escaped in either. Spaces in string values preserved fine. So the Python snippet works and is elegant. 

But careful: when d.pop and re-dump, integer null etc fine. Also the motivo object: nested sorting ok, Python sorts recursively. Array order preserved. 

So verification snippet: the Python one. And note: this verifies that riga_hash = sha256(prev+canonica) recomputed from printed lines. My PS must produce exactly this. I must ensure that in PS I never include spaces or wrong sorting. Double-check each nested object sorted:
- inputs: contesto_hash, intento_id, mc_hash, regole_versione, vincoli_hash. sorted: c,i,m,r,v. yes.
- motivo L1: criterio, dettaglio. yes.
- punteggi: correttezza, incastro, prestazioni, stile. yes.
- test: esito, passati, totali. yes.
- variant L1: dipendenze, dimensione, esito, hash_codice, id, punteggi, strategia, test. yes.
- variant L2 repaired extra key "ciclo_riparazione": placed first (c before d). yes.
- motive L2: criterio, dettaglio. L3: consiglio, criterio, dettaglio (c-o-n before c-r-i before d). "consiglio" vs "criterio": compare "co" vs "cr": o(111) < r(114), so consiglio first. yes.
- catena: prev_hash only (riga_hash popped at top-level). Top-level: capacita, catena, id, inputs, motivo, riga_hash, scelta, schema, seed, stato, ts, varianti. Check: capacita(c-a) < catena(c-a-t): "cap" vs "cat": p<t yes. id, inputs: "id" vs "inputs": i,d vs i,n: d<n yes. ts vs varianti: t<v yes. seed < stato: s-e vs s-t yes. scelta vs schema: "sce" vs "sch": e<h yes.
Python sort order for strings: by Unicode codepoint, all ASCII lowercase; matches.

Line 3 scelta: null. Python json fine.

Now sizes/hashes: compute in PS. Let me write out the exact PS command for session A now. I'll include:

$enc = [System.Text.Encoding]::UTF8
$sha = [System.Security.Cryptography.SHA256]::Create()
function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t))) | ForEach-Object { $_.ToString('x2') }) -join '' }

$mc = '{"autore":"L1","intento_id":"INT-0007","invarianti":["intestazione presente","ordine colonne conservato","file non modificato"],"nome":"conta_colonne_csv","usi":{"effetti":["lettura file","scrittura stdout"],"ingressi":["percorso: testo"],"uscite":["conteggi: mappa testo -> intero"]},"versione_mc":"mc-1"}'

Wait 'usi' object keys sorted: effetti, ingressi, uscite: e,i,u yes. But note " -> " has spaces and hyphen; canonicalization: spaces inside string values fine. But avoid "->"? It contains "-" simple hyphen, fine (not em dash). Maybe use "mappa testo: intero"... keep "testo verso intero" to dodge symbols: "conteggi: mappa colonna verso intero". OK.

$mc_hash = h $mc

$vin = '{"vincoli":[{"categoria":"versione_linguaggio","espressione":"python >= 3.11","id":"VIN-1","origine":"repo","prova":"pyproject.toml","severita":"dura"},{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-2","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"nessuna_chiamata_eval_o_exec","id":"VIN-3","origine":"umano","prova":"scansione AST","severita":"dura"},{"categoria":"stile","espressione":"profilo_repo == a3","id":"VIN-4","origine":"repo","prova":"fingerprint del repo","severita":"morbida"},{"categoria":"test","espressione":"policy == fail_closed","id":"VIN-5","origine":"umano","prova":"configurazione suite","severita":"dura"}]}'

Check sorted keys in each constraint: categoria, espressione, id, origine, prova, severita: c,e,i,o,p,s yes.

$ctx = '{"capacita":"media","grammatica":"tree-sitter-python-0.21","profilo_stile":"a3","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-8b-q4"}'
sorted top: capacita, grammatica, profilo_stile, sistema, toolchain, wlm. yes.

$seed1 = (h ("whycode/seed/v1|" + $mc_hash + "|" + $vin_hash + "|" + $ctx_hash + "|rules-1.0.0")).Substring(0,16)

Codes:
$c1: array of lines. Let me write:

$c1 = @(
'import csv'
'import sys'
''
''
'def conta_non_vuoti(percorso: str) -> dict[str, int]:'
'    conteggi: dict[str, int] = {}'
'    with open(percorso, newline="", encoding="utf-8-sig") as f:'
'        lettore = csv.reader(f)'
'        intestazioni = next(lettore, [])'
'        for nome in intestazioni:'
'            conteggi[nome] = 0'
'        for riga in lettore:'
'            for i, cella in enumerate(riga):'
'                if i < len(intestazioni) and cella.strip():'
'                    conteggi[intestazioni[i]] += 1'
'    return conteggi'
''
''
'def main() -> None:'
'    for nome, n in conta_non_vuoti(sys.argv[1]).items():'
'        print(f"{nome}: {n}")'
''
''
'if __name__ == "__main__":'
'    main()'
) -join "`n"

No single quotes in lines: check each: none. Double quotes inside single-quoted PS strings: fine. f-string with braces fine.

$hc1 = h $c1; $s1 = $enc.GetBytes($c1).Length

Similarly c2, c3.

V02 lines:
'import csv'
'import sys'
'from collections import Counter'
''
''
'def conta_non_vuoti(percorso: str) -> Counter:'
'    with open(percorso, newline="", encoding="utf-8-sig") as f:'
'        lettore = csv.reader(f)'
'        intestazioni = next(lettore, [])'
'        celle_piene = ['
'            intestazioni[i]'
'            for riga in lettore'
'            for i, cella in enumerate(riga)'
'            if i < len(intestazioni) and cella.strip()'
'        ]'
'    return Counter(celle_piene)'
''
''
'def main() -> None:'
'    for nome, n in conta_non_vuoti(sys.argv[1]).items():'
'        print(f"{nome}: {n}")'
''
''
'if __name__ == "__main__":'
'    main()'

V03 lines:
'import sys'
''
''
'def conta_non_vuoti(percorso: str) -> dict[str, int]:'
'    with open(percorso, encoding="utf-8") as f:'
'        righe = f.read().splitlines()'
'    intestazioni = righe[0].split(",")'
'    conteggi = {nome: 0 for nome in intestazioni}'
'    for riga in righe[1:]:'
'        celle = riga.split(",")'
'        for i, cella in enumerate(celle):'
'            if i < len(intestazioni) and cella != "":'
'                conteggi[intestazioni[i]] += 1'
'    return conteggi'
''
''
'def main() -> None:'
'    for nome, n in conta_non_vuoti(sys.argv[1]).items():'
'        print(f"{nome}: {n}")'
''
''
'if __name__ == "__main__":'
'    main()'

Wait V03 also has if __name__ main: fine.

Note: In the doc, section 9 code blocks will contain exactly these lines. The caret chars like `->` in signatures: I wrote '->' as "-"+">" ASCII fine in PS single quotes.

Print everything: "MC=$mc" etc, "MC_HASH=$mc_hash", "VIN_HASH=...", "CTX_HASH=...", "SEED=...", "HC1=... SZ1=...", etc.

Then session B assembling lines. To avoid retyping everything, write command B fresh with all literals. Long command but fine. Actually, I could do it all in ONE session: compute hashes, then build s1 with here string using .Replace for __MC__ etc. Let me just do two clearly separated commands (A then B) to reduce risk. In B I need: mc_hash, vin_hash, ctx_hash values for line 1; seed1; hc1..3, sizes. All from A output.

Build in B:
$s1 = '{"capacita":"media","catena":{"prev_hash":"[CHIAVE RIMOSSA]"},"id":"CLP-20261017-0001","inputs":{"contesto_hash":"CTX","intento_id":"INT-0007","mc_hash":"MC","regole_versione":"rules-1.0.0","vincoli_hash":"VIN"},"motivo":{"criterio":"incastro","dettaglio":"correttezza pari 5/5; incastro 8700 contro 8400, scarto 300 punti"},"scelta":"V01","schema":"whycode.collasso/1","seed":"SEED1","stato":"collassato","ts":"2026-10-17T15:42:07Z","varianti":[{"dipendenze":0,"dimensione":SZ1,"esito":"ammessa","hash_codice":"HC1","id":"V01","punteggi":{"correttezza":10000,"incastro":8700,"prestazioni":9417,"stile":8600},"strategia":"stdlib-csv-loop","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":SZ2,"esito":"ammessa","hash_codice":"HC2","id":"V02","punteggi":{"correttezza":10000,"incastro":8400,"prestazioni":10000,"stile":8800},"strategia":"stdlib-counter-funzionale","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":SZ3,"esito":"scartata_test","hash_codice":"HC3","id":"V03","punteggi":{"correttezza":4000,"incastro":null,"prestazioni":null,"stile":null},"strategia":"split-manuale","test":{"esito":"fallito","passati":2,"totali":5}}]}'

Then $h1 = h (('0'*64) + $s1). Build line1 final: $line1 = $s1.Replace('"scelta"','"riga_hash":"' + $h1 + '","scelta"').

For s2 and s3 placeholders for prev and other hashes: I'll compute hashes for their inputs quickly in session A too (mc2, vin2, ctx2, seed2; mc3...). Then B builds all. Let me add to A: 
mc2 = h 'whycode|MC|INT-0009'; vin2 = h 'whycode|VIN|INT-0009'; ctx2 = h 'whycode|CTX|bassa'; seed2 = substr(h("whycode/seed/v1|"+mc2+"|"+vin2+"|"+ctx2+"|rules-1.0.0"),0,16); hc2a... For line 2 variants: V01 (scartata_test 3/4), V01r (ciclo 1, ammessa, 4/4, punteggi 10000/8900/9800/9000). Sizes/dims choose plausible numbers; they don't need computing (but hash_codice should look real: h of label 'whycode|COD|V01|uuid4' etc; fine, label-based: user can't verify code anyway. For line 1 codes they CAN verify (codes in doc) so those are real code hashes.)

Line 2 story details: intento INT-0009 "token esadecimale di 32 caratteri con stdlib": V01 uses uuid4().hex -> test T2 ("usa solo generatori da secrets") fail -> 3/4? T1 length ok, T2 fail, T3 charset ok, T4 no import extra ok => 3/4. repair V01r uses secrets.token_hex(16) -> 4/4. motivo: criterio riparazione dettaglio "V01 3/4; riparazione ciclo 1: V01r 4/4". scelta V01r. capacita bassa. varianti: V01: {"dipendenze":0,"dimensione":214,"esito":"scartata_test","hash_codice":H2A,"id":"V01","punteggi":{"correttezza":7500,"incastro":null,"prestazioni":null,"stile":null},"strategia":"uuid4","test":{"esito":"fallito","passati":3,"totali":4}}, V01r: {"ciclo_riparazione":1,"dipendenze":0,"dimensione":226,"esito":"ammessa","hash_codice":H2B,"id":"V01r","punteggi":{"correttezza":10000,"incastro":8900,"prestazioni":9800,"stile":9000},"strategia":"secrets-token","test":{"esito":"ok","passati":4,"totali":4}}.

Wait key order in V01r: "ciclo_riparazione" first then dipendenze... yes sorted.

Line 3: capacita media; intento INT-0012 "unisci fogli di un file Excel multipagina" vincolo dipendenze==0 duri; variants: V01 0/3 (openpyxl import vietato -> scartata_vincolo actually). Hmm: if import openpyxl violates constraint, it's "scartata_vincolo" not test fail. Nice: shows esito scartata_vincolo. V02: prova con zipfile+xml manuale: 1/3 (fails multi-sheet edge). V03: altra strategia 0/3. Then stato fallito, motivo consiglio "fornire fixture reali o allentare il vincolo VIN-2". Let me set: V01 {"dipendenze":1,"dimensione":301,"esito":"scartata_vincolo","hash_codice":H3A,"id":"V01","punteggi":{"correttezza":null,"incastro":null,"prestazioni":null,"stile":null},"strategia":"openpyxl","test":{"esito":"non_eseguito","passati":0,"totali":3}}, V02: 1/3, correttezza 3333 (10000*1/3=3333.33 floor 3333): {"dipendenze":0,"dimensione":845,"esito":"scartata_test","hash_codice":H3B,"id":"V02","punteggi":{"correttezza":3333,...nulls},"strategia":"zipfile-xml-manuale","test":{"esito":"fallito","passati":1,"totali":3}}, V03: 0/3 corr 0, esito scartata_test. scelta null. stato fallito. motivo {"consiglio":"fornire fixture reali o allentare VIN-2","criterio":"nessuno","dettaglio":"3 varianti generate, 0 ammesse; 2 cicli di riparazione esauriti"}. 

Hmm also mention maestro non usato (privacy default). Put in dettaglio: "maestro non chiamato: modalita solo locale". Maybe too long; fine.

Timestamps: 15:42:07, 16:05:33, 16:31:52 same day.

Now compute all. Also for line3 ctx: "media"; mc3, vin3, ctx3 label-hashed.

Now, another consideration: section 5 says fields complete: id, timestamp, hash input, seed, variants with test outcomes, final choice, reason, rules version. My schema covers all. 

Also registry file location: E:\Dev\WhyCode\registro\collassi.jsonl (per project structure "cartelle, formato... registro dei collassi" fase 0). Magazzino: E:\Dev\WhyCode\magazzino\varianti\<hash_codice>.py plus .json metadata. Cache punteggi: magazzino\punteggi\<chiave>.json. State as default paths, open decision maybe.

Also "dove sta il registro": append-only, one line per event; rotation by size? (open decision: rotazione annuale). Keep simple.

Section 6 tools detail:
- replay: `whycode replay CLP-20261017-0001`: loads line, rebuilds inputs from magazzino (MC canonical, vincoli, contesto, seed, regole), reruns K pure part (ranking) on recorded punteggi, prints confronto: esito "identico"/"divergente", detailed diff if divergent (used when regole versione diversa: then NOT a bug, it's an intended change: show which criterio changed). Distinguish: replay esatto (stesse regole) vs replay con regole nuove = "ricalcolo" (new line, not overwrite).
- determinism test: `whycode test-determinismo --id ... --ripetizioni 100`: output table: 100/100 identici; measure also ranking equality and seed equality. Protocol includes: processi separati, dopo riavvio, cartelle diverse, ordine varianti mescolato.
- audit: `whycode audit --file registro/collassi.jsonl`: checks: formato riga (schema), catena hash, id unici, seed coerenti con inputs (recompute), timestamps monotoni (non decrescenti), scelta esistente tra varianti. Output: OK n righe oppure prima riga divergente con dettaglio.
- diff: `whycode diff CLP-...1 CLP-...2`: table of input differences and outcome differences.
- strappo/rollback: `whycode annulla CLP-...` : appends a "revert" event line (stato "annullato" referencing id) and restores previous chosen? For code application, annullamento = scegli un altra variante? Keep: `whycode ripeti --id X --scegli V02 --motivo "..."`: appends new collapse line with scelta override, recorded (human override). Nice: human override is a recorded event type. Keep short.

Section 6 also: verification of determinism claim formally: "per ogni coppia di esecuzioni con input identici (stessi hash), l'output e' identico; testato su 100 ripetizioni e su 3 giorni diversi". Plus: "il determinismo non dipende dal modello: dipende solo dalle misure registrate" (key insight: collapse uses recorded measures; if not recorded, it measures again; measure again = same test results, bench within noise -> quantization of bench? Bench noise: policy: bench run 3 times, take median, quantize to milliseconds; relative score integer. Noise could change outcome between runs! This is a real reproducibility threat: same input re-measured may give 391 vs 388 ms -> prestazioni score changes -> choice could flip. Solution: for replay we use recorded measures; for a fresh collapse (same inputs, no record) re-measurement may differ: is that a violation of "stesso input stessa scelta"? Define: same input = includes measured results? Rigorous fix: bench determinism mitigations: (a) fixed workload, warmup, median of 3, ms resolution, ratio quantized to 10-point steps (e.g. round to nearest 50) making it stable to noise; (b) still possible flip: policy: "scelte a ridosso (scarto < 100 punti) vengono marcate scarto_stretto: true e registrate, e il replay esatto usa le misure registrate". And the honest note: determinism is exact given recorded measurements; across re-measurement, stability is engineered (quantization + margins) but not mathematically absolute: declared in "limiti". This is exactly the kind of honest rigor this doc needs. Also mitigations for test flakiness: tests must be deterministic fixtures; flaky test policy: 3 runs majority.

Great, that belongs in section 4 (tie/near-tie) and section 6 (limits) and section 8 (costs). Also mention in section 7? Keep in 4/6.

Bench quantization example: t values: V01 412 ms, V02 388 ms; ratio 388/412 = 0.9417 -> score 9417 -> quantized to nearest 50 => 9400. Then registry shows 9400! Update: punteggi prestazioni V01 9400, V02 10000. Then diff 300 vs earlier floor; fine. Use 9400. And define quantization rule: arrotondamento ai 50 punti piu' vicini (half up), applied to all estimated scores too. incastro 8700/8400 already multiples of 100. ok.

Actually also correttezza with fractions (1/3): 10000/3=3333.33 -> nearest 50: 3350. Update line3 V02 correttezza 3350. Fine (passati 1, totali 3 recorded as raw truth; score is derived display). Add note: punteggi derivano con regola fissa dalla coppia (passati, totali): floor plus quantization. Define: corr = quantizza(10000*passati/totali). quantizza(x) = round to nearest 50, half up, cap 10000. 5/5=10000. 3/4=7500. 2/5=4000. 1/3=3333.33->3350. Good.

prestazioni = quantizza(10000 * t_min / t_v) cap 10000; t_min among admitted. V02: t_min=388 -> 10000; V01: 388/412*10000=9417.47 -> 9400.

incastro/stile: estimated by rules: values already quantized by rules to 50 steps. 8700/8400/8600/8800 fine.

Tie-break T3 "frequenza storica della strategia nella memoria": PROGETTO says memory grows; fine, part of context hash. Good.

Now durations/time budget: default interattivo: 90s, but generation of 7 variants x 800 tokens at 30 tok/s = 186s > 90s: so interattivo class uses 3 variants (bassa/media). Let me redo numbers honestly:
- WhyLocalLM 8B q4 on Whyed's PC: assume 25-35 tok/s generation. Take 30 tok/s.
- Variant avg 500 output tokens (small intents): 3 variants = 1500 tok = 50s. 7 variants = 3500 tok = ~117s. 30 variants = 15000 tok = 500s (~8min).
- So table: rapid (<=60s): 3; default (<=3 min): 5-7; notturno (<=30 min): 15-30. tests+bench add seconds to minutes (bench: 3 runs x 2 variants of a 100k-row parse: seconds).
Budget config JSON shown. Fine.

Also token budget guard: max_output_tokens_total per collapse (e.g. 12000 default), generation stops when exceeded, keeps variants generated so far, records "budget_esaurito": true.

Section 8 combinatorial explosion math: axes for CSV example: 7 strategie x 3 gestioni file x 2 layout = 42; with style splits ~120; full enumeration with tests at ~200ms per test x 5 tests x 120 = 2 min tests only; plus generation cost. Sampling: 7 stratified. Successive halving: N1=7 (stratify), test all (cheap), keep top 3, bench top 3. State the "quando NON esplorare" rules incl. reuse cache hit. 

Also define "scheda tecnica della variante" extraction (for constraints eval): fields: import_esterni[], loc, max_annidamento, usa_tipi, dipendenze_conteggio, memoria_stimata, chiamate_rischiose[]. Extracted by tree-sitter + rules (deterministic).

Now the doc structure (with numbering):

# SPEC-03 — Spazio quantico (Livello 2)
header block: progetto, livello, stato, data, fonti, dipendenze (SPEC-01 kernel? these don't exist yet; refer to PROGETTO.md sections), scopo, non scopo.

0. Come leggere questo documento (breve)
1. Definizioni formali (D1-D6 + extra D7 contesto, D8 capacita', D9 registro) each with "Definizione" and "Esempio" (numbered). 
2. Generazione delle varianti
3. Vincoli
4. Il collasso deterministico
5. Registro dei collassi
6. Replay e verifica
7. Perche' quantistico, perche' deterministico
8. Costi e controllo dello spazio
9. Esempio completo tracciato
10. Decisioni aperte e alternative scartate
Appendice A: forma canonica e hash (formule complete)
Appendice B: glossario minimo
Appendice C: riferimenti esterni (beam search, diverse beam search, successive halving/Hyperband, PRNG seeding, reproducible builds)
Maybe appendices fine.

Line budget: sections substantial; I'll write generously but not bloated. Let me target each section: S1 ~90 lines, S2 ~70, S3 ~70, S4 ~90, S5 ~90 (JSON lines are long but count as ~3-4 lines each plus tables), S6 ~60, S7 ~55, S8 ~60, S9 ~140, S10 ~45, appendices ~40. Total ~800. Good.

Let me now think about what "potential" collision with criteria naming. Fine.

One more formalism: define ordering K total order on V_adm: v >K v' as above; tie-break chain extends to total order. Define "classifica" = sorted desc list. Define K function spec signature:

K : (h_MC, H_vincoli, H_contesto, V_reg, R, s) -> (v*, classifica, motivo, hash_riga)

Where V_reg = varianti registrate con scheda tecnica, punteggi misurati/stimati. Emphasize: K non genera, non chiama modello, non tocca rete, non usa orologio: pure. Note: motivo includes "scarto" data.

Also K run twice on same inputs after restart: identical. K depends not on time, path, env, machine name: sandbox input only. If bench needed but not recorded: measurement step precedes K and writes measures to scheda; K is still pure over (inputs + measures). Two-stage: Misura (impure but recorded) and Collasso (pure). This separation is the key insight to spec crisply:

Stato 0: generazione (impura, registrata)
Stato 1: selezione e misura (impura ma registrata, produce schede)
Stato 2: collasso (pura, su schede registrate)
Registro = la catena che rende ogni stato riproducibile.

I'll introduce this as "catena a tre stadi" in section 4/5. 

Also use of "deterministico": determinism claim precisely: K is deterministic (pure). Pipeline (gen+measure+collapse) is reproducible modulo: model version + sampled texts (magazzino) + measure noise (mitigated, recorded). Honest and rigorous.

Also mention: same input 100 times test applies to K stage (pure) trivially and to full pipeline with cache: 100/100.

Right, let me also plan the web searches. Two parallel:
1. "llama.cpp reproducibility same seed different hardware non-deterministic inference" 
2. "diverse beam search diversity objective paper Vijayakumar 2016"
Maybe 3rd: "successive halving Hyperband paper 2018" - I'm confident; skip or do. I'll do 2 and if results are thin, proceed. Actually the doc references: beam search (not used, alternative scartata), diverse beam search (inspiration for forced diversity), Hyperband/successive halving (budgeting), PRNG (SplitMix64/PCG). Let me search 2 topics: diverse beam search citation; LLM sampling reproducibility caveats. OK.

Wait: is websearch tool available? Yes websearch. Use it. But honestly — the searches add reliability. Let me fire two in parallel now, then do PS hashing, then write. Actually order: searches + PS session A can run in parallel? Different tool types; can batch tool calls. Let me batch: two websearches + PS session A in one message? PS session A doesn't depend on searches. Yes, batch all three. Hmm, but writing a huge PS command blind... let me carefully compose.

PS Session A command (single command, semicolons):

$enc = [System.Text.Encoding]::UTF8; $sha = [System.Security.Cryptography.SHA256]::Create(); function h([string]$t) { (($sha.ComputeHash($enc.GetBytes($t)) | ForEach-Object { $_.ToString("x2") }) -join "") }; $mc = '...'; ...

Careful: inside function, ForEach-Object default var $_. Fine.

Note: $sha reuse across ComputeHash calls fine.

Potential pitfall: function h returns array joined string; calling (h $x).Substring ok.

Print with Write-Output? The instructions say avoid Write-Output for communication; here it's command output from a script computation, which is necessary. Actually they say don't use Shell for communication with user; but capturing computed values IS the legitimate use. I'll produce output via just evaluating expressions (each expression outputs automatically in PS when not assigned). So end command with lines like: 'MC=' + $mc; 'MCH=' + $mc_hash; ... In a single-line command, semicolon-separated expressions: the bare expression 'MC=' + $mc emits string. Good.

Let me compose fully (ASCII only):

$enc=[System.Text.Encoding]::UTF8; $sha=[System.Security.Cryptography.SHA256]::Create(); function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t)))|%{$_.ToString('x2')}) -join '' };
$mc='{"autore":"L1","intento_id":"INT-0007","invarianti":["intestazione presente","ordine colonne conservato","file non modificato"],"nome":"conta_colonne_csv","usi":{"effetti":["lettura file","scrittura stdout"],"ingressi":["percorso: testo"],"uscite":["conteggi: mappa colonna verso intero"]},"versione_mc":"mc-1"}';
$mch=h $mc;
$vin='{"vincoli":[{"categoria":"versione_linguaggio","espressione":"python >= 3.11","id":"VIN-1","origine":"repo","prova":"pyproject.toml","severita":"dura"},{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-2","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"nessuna_chiamata_eval_o_exec","id":"VIN-3","origine":"umano","prova":"scansione AST","severita":"dura"},{"categoria":"stile","espressione":"profilo_repo == a3","id":"VIN-4","origine":"repo","prova":"fingerprint del repo","severita":"morbida"},{"categoria":"test","espressione":"policy == fail_closed","id":"VIN-5","origine":"umano","prova


[17/10 02:10:28] The user says the file doesn't exist and I need to write it NOW with the write tool. I didn't actually write it before (my previous turn was cut off in the thinking, it seems). Let me first read the project file... actually I already read it in the previous turn. But wait, I should re-check the docs folder to see what exists there now (SPEC-02, SPEC-04, SPEC-05, SPEC-07, PIANO-IMPLEMENTAZIONE). Perhaps I should peek at one of those to match style? The user says don't touch other files but reading is fine. However, reading them could help consistency. But given the urgency ("scrivilo ORA"), and constraints (min 400 lines, Italian, no em dashes, no emojis), I should get going.

Let me quickly check the docs directory to confirm what's there and maybe read one spec briefly for style consistency. Actually, to be safe and quick, let me just glob/read the directory listing. The previous turn's context: I planned extensively. I can reuse that plan.

Important: I wanted to compute real SHA-256 hashes for the registry example and helper values. In my previous (cut off) turn, I started composing a PowerShell command but never executed it. Let me do the hash computations now, then write the file. That takes a couple of bash calls. The user wants it NOW, but accuracy matters ("numeri e formato veri"). I'll do:

1. Quick check of docs directory (read tool) to confirm existence of other files (also confirms doc naming style: SPEC-02, SPEC-04...). Maybe read SPEC-02 header quickly for style. That's optional but cheap and improves consistency. Let me read the directory first.

2. Compute hashes via PowerShell in 2 sessions (A: helper hashes incl. code hashes and sizes; B: build the 3 registry lines with chain hashes).

Actually, I can merge A and B into ONE PowerShell command if I dynamically build everything. The tricky part is embedding the computed values in the final lines. I can do it all in one command using string.Replace with placeholders. Let me write it carefully.

Plan for the single PowerShell mega-command:

```
$enc=[System.Text.Encoding]::UTF8
$sha=[System.Security.Cryptography.SHA256]::Create()
function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t)))|ForEach-Object{$_.ToString('x2')}) -join '' }
$mc='{...}'
$mch=h $mc
$vin='{...}'
$vinh=h $vin
$ctx='{...}'
$ctxh=h $ctx
$seed1=(h ("whycode/seed/v1|"+$mch+"|"+$vinh+"|"+$ctxh+"|rules-1.0.0")).Substring(0,16)
# codes
$c1=@('...','...')-join "`n"
$hc1=h $c1
$sz1=$enc.GetBytes($c1).Length
...
# line2 helper hashes
$mch2=h 'whycode|MC|INT-0009'; $vinh2=h 'whycode|VIN|INT-0009'; $ctxh2=h 'whycode|CTX|bassa'
$seed2=...
$h2a=h 'whycode|COD|V01|uuid4'; $h2b=h 'whycode|COD|V01r|secrets-token'
# line3
$mch3=...; $seed3=...
$h3a=...; $h3b=...; $h3c=...
# build lines
$s1='...__MC__...' then replace placeholders
$h1=h (('0'*64)+$s1)
$line1=$s1.Replace('"scelta"','"riga_hash":"'+$h1+'","scelta"')
$s2t=... replace __PREV__ with $h1 -> but $s2 has its own placeholders replaced first; order: create $s2 from template by replacing all placeholders; then $h2=h($h1+$s2); $line2=$s2.Replace('"scelta"','"riga_hash":"'+$h2+'","scelta"')
$s3 similar with $h2; but line3 has '"scelta":null' -> Replace('"scelta":null? The insertion: '"riga_hash":"..."' + ',' + '"scelta":null'. So replace '"scelta"' with '"riga_hash":"H","scelta"' works since key is "scelta" regardless of value.
Then output: line1, line2, line3 (final, with riga_hash), plus a few raw values (mch etc. not needed if embedded).
```

Wait: the hash of line1 is computed over $s1 (which includes prev 64 zeros and does NOT include riga_hash). Then $line1 is printed with riga_hash inserted. For line2: $s2 template contains prev_hash placeholder __PREV__ replaced with $h1. Compute $h2 = h($h1 + $s2). Then $line2 = $s2 with riga_hash inserted. Chain: riga_hash of line1 = h1; line2 prev_hash = h1. 

One concern: PowerShell here: long single-quoted strings with `$` characters? None in JSON. Single quotes inside JSON: none (I must avoid apostrophes). Let me double check every JSON string I plan:

Line1 motivo dettaglio: "correttezza pari 5/5; incastro 8700 contro 8400, scarto 300 punti" - no apostrophes. Good.

strategia: "stdlib-csv-loop" etc fine.

Line3 motivo consiglio: "fornire fixture reali o allentare VIN-2" fine.

Timestamps fine.

MC JSON: "intestazione presente" etc fine. Check no apostrophe: yes.

VIN JSON: "elenco import della variante" fine.

CTX: fine.

Now: PowerShell string with `;` inside single-quoted string - fine. With `|`? The seed derivation string "whycode/seed/v1|..." is inside double quotes for concatenation? I'll use single quotes there too; f-need interpolation, so use double quotes with + concatenation of variables: h ("whycode/seed/v1|"+$mch+...) - inside double-quoted part "whycode/seed/v1|" the pipe is fine inside quotes.

Code arrays: as planned. Must avoid single-quote characters inside code lines. Python code has none if I use double quotes everywhere. Let me re-verify each code line:

V01:
- 'import csv' ok
- 'import sys' ok
- '' ok
- '' ok
- 'def conta_non_vuoti(percorso: str) -> dict[str, int]:' ok (-> is fine)
- '    conteggi: dict[str, int] = {}' ok
- '    with open(percorso, newline="", encoding="utf-8-sig") as f:' ok (double quotes inside single-quoted PS string)
- '        lettore = csv.reader(f)' ok
- '        intestazioni = next(lettore, [])' ok
- '        for nome in intestazioni:' ok
- '            conteggi[nome] = 0' ok
- '        for riga in lettore:' ok
- '            for i, cella in enumerate(riga):' ok
- '                if i < len(intestazioni) and cella.strip():' ok
- '                    conteggi[intestazioni[i]] += 1' ok
- '    return conteggi' ok
- '' ok
- '' ok
- 'def main() -> None:' ok
- '    for nome, n in conta_non_vuoti(sys.argv[1]).items():' ok
- '        print(f"{nome}: {n}")' ok (f-string braces fine in single-quoted PS)
- '' ok
- '' ok
- 'if __name__ == "__main__":' ok
- '    main()' ok

V02:
- 'import csv'
- 'import sys'
- 'from collections import Counter'
- ''
- ''
- 'def conta_non_vuoti(percorso: str) -> Counter:'
- '    with open(percorso, newline="", encoding="utf-8-sig") as f:'
- '        lettore = csv.reader(f)'
- '        intestazioni = next(lettore, [])'
- '        celle_piene = ['
- '            intestazioni[i]'
- '            for riga in lettore'
- '            for i, cella in enumerate(riga)'
- '            if i < len(intestazioni) and cella.strip()'
- '        ]'
- '    return Counter(celle_piene)'
- ''
- ''
- 'def main() -> None:'
- '    for nome, n in conta_non_vuoti(sys.argv[1]).items():'
- '        print(f"{nome}: {n}")'
- ''
- ''
- 'if __name__ == "__main__":'
- '    main()'

V03:
- 'import sys'
- ''
- ''
- 'def conta_non_vuoti(percorso: str) -> dict[str, int]:'
- '    with open(percorso, encoding="utf-8") as f:'
- '        righe = f.read().splitlines()'
- '    intestazioni = righe[0].split(",")'
- '    conteggi = {nome: 0 for nome in intestazioni}'
- '    for riga in righe[1:]:'
- '        celle = riga.split(",")'
- '        for i, cella in enumerate(celle):'
- '            if i < len(intestazioni) and cella != "":'
- '                conteggi[intestazioni[i]] += 1'
- '    return conteggi'
- ''
- ''
- 'def main() -> None:'
- '    for nome, n in conta_non_vuoti(sys.argv[1]).items():'
- '        print(f"{nome}: {n}")'
- ''
- ''
- 'if __name__ == "__main__":'
- '    main()'

All ASCII, no single quotes. 

Now the write tool file content must contain those code lines EXACTLY, and the JSON lines exactly as produced. I'll copy from tool output.

Risk: the PS command itself is long (maybe 8-10 KB). The bash tool should handle it. One command, semicolon separated; newlines? "DO NOT use newlines to separate commands (newlines are ok in quoted strings)". A single line is safest but extremely long. I can use `;` separators on one line. It'll be ~9KB single line. Should be OK.

Alternatively split into two commands: (A) compute everything and print the three final lines; but state doesn't persist between calls. So (A) print helper values, (B) with literals pasted build lines. Two commands, each moderate. I did this plan before. Given potential for quoting errors, two steps is safer, and I can verify step A output. But step A output values must then be retyped by me into step B... risk of transcription errors, but I just did planning of what they are; and I can copy precisely from output. Hmm, but there are ~12 hex values of 32-64 chars each to copy. Error-prone but manageable... Actually let me do it in ONE command to eliminate transcription: the only "copy" risk is the final 3 lines from output to doc, unavoidable anyway (they contain the computed hashes). Fine: ONE command.

Let me carefully write this mega-command. I'll use single quotes for JSON templates with placeholders like @MC@, @VIN@, @CTX@, @SEED@, @H1@ etc. Wait line1's $s1 needs mc/vin/ctx/seed values; I'll build $s1 by replacing placeholders after computing. Then h1 computed from modified $s1 (with real prev zeros, no placeholders left). Order:

$s1='{"capacita":"media","catena":{"prev_hash":"[CHIAVE RIMOSSA]"},"id":"CLP-20261017-0001","inputs":{"contesto_hash":"@CTX@","intento_id":"INT-0007","mc_hash":"@MC@","regole_versione":"rules-1.0.0","vincoli_hash":"@VIN@"},"motivo":{"criterio":"incastro","dettaglio":"correttezza pari 5/5; incastro 8700 contro 8400, scarto 300 punti"},"scelta":"V01","schema":"whycode.collasso/1","seed":"@SEED@","stato":"collassato","ts":"2026-10-17T15:42:07Z","varianti":[{"dipendenze":0,"dimensione":@SZ1@,"esito":"ammessa","hash_codice":"@HC1@","id":"V01","punteggi":{"correttezza":10000,"incastro":8700,"prestazioni":9400,"stile":8600},"strategia":"stdlib-csv-loop","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":@SZ2@,"esito":"ammessa","hash_codice":"@HC2@","id":"V02","punteggi":{"correttezza":10000,"incastro":8400,"prestazioni":10000,"stile":8800},"strategia":"stdlib-counter-funzionale","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":@SZ3@,"esito":"scartata_test","hash_codice":"@HC3@","id":"V03","punteggi":{"correttezza":4000,"incastro":null,"prestazioni":null,"stile":null},"strategia":"split-manuale","test":{"esito":"fallito","passati":2,"totali":5}}]}'

$s1=$s1.Replace('@MC@',$mch).Replace('@VIN@',$vinh).Replace('@CTX@',$ctxh).Replace('@SEED@',$seed1).Replace('@SZ1@',"$sz1").Replace('@HC1@',$hc1)... etc.

Careful: .Replace with numbers: convert to string first: ([string]$sz1). In PS, .Replace('@SZ1@',[string]$sz1) fine.

$h1 = h (('0'*64)+$s1)
$line1 = $s1.Replace('"scelta"','"riga_hash":"'+$h1+'","scelta"')

Similarly line2 template with @PREV2@ = $h1 etc. and line3.

$s2='{"capacita":"bassa","catena":{"prev_hash":"@P2@"},"id":"CLP-20261017-0002","inputs":{"contesto_hash":"@C2@","intento_id":"INT-0009","mc_hash":"@M2@","regole_versione":"rules-1.0.0","vincoli_hash":"@V2@"},"motivo":{"criterio":"riparazione","dettaglio":"V01 falliva un caso; riparazione ciclo 1: V01r passa 4/4"},"scelta":"V01r","schema":"whycode.collasso/1","seed":"@S2@","stato":"riparato","ts":"2026-10-17T16:05:33Z","varianti":[{"dipendenze":0,"dimensione":214,"esito":"scartata_test","hash_codice":"@A2@","id":"V01","punteggi":{"correttezza":7500,"incastro":null,"prestazioni":null,"stile":null},"strategia":"uuid4","test":{"esito":"fallito","passati":3,"totali":4}},{"ciclo_riparazione":1,"dipendenze":0,"dimensione":226,"esito":"ammessa","hash_codice":"@B2@","id":"V01r","punteggi":{"correttezza":10000,"incastro":8900,"prestazioni":9800,"stile":9000},"strategia":"secrets-token","test":{"esito":"ok","passati":4,"totali":4}}]}'

$s3='{"capacita":"media","catena":{"prev_hash":"@P3@"},"id":"CLP-20261017-0003","inputs":{"contesto_hash":"@C3@","intento_id":"INT-0012","mc_hash":"@M3@","regole_versione":"rules-1.0.0","vincoli_hash":"@V3@"},"motivo":{"consiglio":"fornire fixture reali o allentare VIN-2","criterio":"nessuno","dettaglio":"3 varianti generate, 0 ammesse; 2 cicli di riparazione esauriti; maestro non chiamato (solo locale)"},"scelta":null,"schema":"whycode.collasso/1","seed":"@S3@","stato":"fallito","ts":"2026-10-17T16:31:52Z","varianti":[{"dipendenze":1,"dimensione":301,"esito":"scartata_vincolo","hash_codice":"@A3@","id":"V01","punteggi":{"correttezza":null,"incastro":null,"prestazioni":null,"stile":null},"strategia":"openpyxl","test":{"esito":"non_eseguito","passati":0,"totali":3}},{"dipendenze":0,"dimensione":845,"esito":"scartata_test","hash_codice":"@B3@","id":"V02","punteggi":{"correttezza":3350,"incastro":null,"prestazioni":null,"stile":null},"strategia":"zipfile-xml-manuale","test":{"esito":"fallito","passati":1,"totali":3}},{"dipendenze":0,"dimensione":612,"esito":"scartata_test","hash_codice":"@C3B@","id":"V03","punteggi":{"correttezza":0,"incastro":null,"prestazioni":null,"stile":null},"strategia":"zipfile-xml-pandas","test":{"esito":"fallito","passati":0,"totali":3}}]}'

Wait placeholder name collision: @C3@ used for contesto hash and @C3B@ for hash_codice V03: use distinct: ctx3 = @X3@, hash codes @G3A@, @G3B@, @G3C@. Let me rename all placeholders uniquely: @P2@ prev, @X2@ ctx2, @M2@ mc2, @V2@ vin2, @S2@ seed2, @A2@/@B2@ code hashes. Line3: @P3@, @X3@, @M3@, @V3@, @S3@, @G3A@/@G3B@/@G3C@. Line1: @MC@,@VIN@,@CTX@,@SEED1@,@SZ1@,@HC1@... ok.

Replace order safety: @M2@ vs @M... no overlaps since distinct tokens. But careful: replacing '@MC@' before '@M...' — '@MC@' contains '@M' but Replace looks for full token '@MC@'; no conflict. OK.

Then:
$h2 = h ($h1 + $s2after)
$line2 = $s2after.Replace('"scelta"','"riga_hash":"'+$h2+'","scelta"')
$h3 = h ($h2 + $s3after)
$line3 = $s3after.Replace('"scelta":null','"riga_hash":"'+$h3+'","scelta":null')

Hmm for line3, replace '"scelta":null' with '"riga_hash":"H3","scelta":null' — good, keeps order: motivo, riga_hash, scelta? Wait sorted order: motivo < riga_hash < scelta. The template has ..."motivo":{...},"scelta":null,... so inserting riga_hash before scelta keeps sorted. Yes.

Also print intermediate values maybe for doc appendix: mch, vinh, ctxh, seed1. I'll include them printed as separate labeled lines so I can also cite in doc if needed (e.g. show seed derivation). Actually doc shows MC JSON and says mc_hash=... — I need those values, so print them all:

Output lines:
MC_HASH=...
VIN_HASH=...
CTX_HASH=...
SEED1=...
SZ1=... SZ2=... SZ3=...
HC1=... HC2=... HC3=...
LINE1=...
LINE2=...
LINE3=...

Also maybe H1, H2, H3 (the line hashes) included in lines anyway.

Also I should double check the seed definition in doc: seed = primi 16 hex di sha256("whycode/seed/v1|" + mc_hash + "|" + vincoli_hash + "|" + contesto_hash + "|" + regole_versione). I'll compute seed1 with regole "rules-1.0.0". For seed2: inputs differ. Let me compute seed2 = substr(h("whycode/seed/v1|"+$mch2+"|"+$vinh2+"|"+$ctxh2+"|rules-1.0.0"),0,16). For seed3 similar.

mch2 = h of label 'whycode|MC|INT-0009'? Hmm but per spec, mc_hash should be sha256 of canonical MC. For line 2/3, I'm not showing the MC, so using a label-hash is inconsistent with the spec formula... but unverifiable either way. To keep spec-consistency honest, maybe line 2/3's mc_hash values come from (unshown) MC documents; I can simulate by hashing a placeholder canonical MC string: e.g. $mc2='{"autore":"L1","intento_id":"INT-0009","nome":"token_esadecimale","versione_mc":"mc-1"}' — sorted keys: autore, intento_id, nome, versione_mc: a,i,n,v yes. h($mc2). Similarly ctx2 canonical: '{"capacita":"bassa","grammatica":"tree-sitter-python-0.21","profilo_stile":"a2","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-3b-q4"}' sorted: capacita, grammatica, profilo_stile, sistema, toolchain, wlm yes. vin2: constraints canonical: '{"vincoli":[{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-1","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"solo_generatori_secrets","id":"VIN-2","origine":"umano","prova":"scansione AST","severita":"dura"}]}'. OK. This keeps everything formula-consistent (values unverifiable by reader but structurally honest). Do the same for line 3: mc3 '{"autore":"L1","intento_id":"INT-0012","nome":"unisci_fogli_excel","versione_mc":"mc-1"}'; vin3 with VIN-1 dipendenze==0, VIN-2 memoria<=128MB; ctx3 = ctx2 style but a3? Use the SAME ctx JSON as line1 (media class, a3): ctxh (reuse). Hmm failing intent INT-0012 context: same machine, capacita media: reuse $ctx string → same ctxh. That's fine and realistic (same machine same profile). But then seed3 differs via mch3/vinh3. Good, reuse $ctx.

Also code hash labels for 2/3: hash_codice should be code hashes; unshown code. I'll hash plausible-but-unshown code placeholders? That's fake ("whycode|COD|..."). Since unverifiable, keep label-based but label them clearly? No — in the doc they appear as "hash_codice": they should look like sha256 of something. Any 64-hex looks the same. I'll compute h('whycode|COD|V01|uuid4') first 32 chars? Wait earlier I planned hash_codice truncated to 32 hex (8f0 earlier?). Hmm: decide: hash_codice = sha256 completo (64 hex)? For line 1, hash_codice = h(code) full 64 hex; but earlier I wrote 8f0 (32 hex) in draft. Decide: full 64 hex for all hash_codice. That's consistent: sha256 everywhere. Registry size: fine.

So HC1 = h($c1) (64), HC2 = h($c2), HC3 = h($c3). For line2: A2 = h('COD INT-0009 V01 uuid4')-style? I'll do $a2=h('whycode|COD|INT-0009|V01|uuid4') etc. Unverifiable, fine.

Sizes: sz1, sz2, sz3 computed real from code strings. Line2 sizes 214/226 and line3 sizes 301/845/612: just chosen plausible numbers (they'd be real of unshown code). Fine.

Now V01 prestazioni: 9400 (quantized). The doc example bench: V01 412ms, V02 388ms; relative: 388/412*10000=9417.47 → nearest 50 → 9400? 9417-9400=17.5? Nearest multiple of 50 to 9417.47: 9400 (17.47 away) vs 9450 (32.53 away) → 9400. Good. In earlier draft I wrote 9417 then changed to 9400. Keep 9400 and in section 9 explain quantization: "arrotondato ai 50 punti piu' vicini: 9400".

Wait, detail: quantizza half-up to nearest 50: 9417.47 → 9400. Yes since 9417.47 - 9400 = 17.47 < 25.

correttezza 4000 for 2/5: 10000*0.4=4000. quantizza: 4000. Good.

Line3 V02 correttezza 1/3=3333.33 → nearest 50: 3350 (17 away) vs 3300 (33 away) → 3350. Good.

Now doc claims about incastro 8700 vs 8400. Fine.

Alright, also decide: in line1, "prestazioni":9400 for V01 and 10000 V02. 

Another check: line1 ts 15:42:07Z, line2 16:05:33Z, line3 16:31:52Z — monotonic. Good.

Now, one more important thing: after writing, run PowerShell to verify file exists and count lines. Something like:
Get-Content -LiteralPath "E:\Dev\WhyCode\docs\SPEC-03-QUANTICO.md" | Measure-Object -Line
or (Get-Content ... ).Count. Note huge lines? Fine.

Line count target: min 400. I'll write ~700+ lines to be safe. I must construct the doc content carefully and count. Rather than counting manually, the verification command will report; if < 400, I'd need to edit (but instruction says write only that file; editing it to reach 400 is fine—it's the same file). I'll aim long enough to pass first try: write ~750 lines.

Let me now also do the web searches? The user is pressing: "Scrivilo ORA". The original instruction allowed up to 3 searches for specific details (beam search, seeded sampling, reproducibility). I already have solid knowledge. Given urgency, I could skip searches and write carefully, citing general facts carefully (avoiding unverifiable specific claims). But the user says "completo come da istruzioni originali". Instructions said "Fino a 3 ricerche web solo per dettagli specifici" — permission, not obligation. I'll skip web searches to prioritize the file delivery now... Hmm, but quality: I can make claims like "Diverse Beam Search (Vijayakumar et al. 2016)" — I'm confident enough. "Hyperband (Li et al. 2018)". "SplitMix64 (Steele et al. 2014)" — SplitMix was by Guy Steele, Doug Lea, Christine Flood in 2014 paper "Fast Splittable Pseudorandom Number Generators". Yes. PCG (O'Neill 2014). Mersenne Twister (Matsumoto, Nishimura 1998). These are solid.

Also maybe quickly check SPEC-02 / PIANO style? To match document conventions (headers, language). It could help but not essential. The user explicitly listed what's there. I'll do a quick directory read (1 call) and perhaps skim one file quickly (1 read). It's cheap and improves consistency. Actually... "Non toccare nessun altro file" = don't modify. Reading is fine. Let me read the docs dir listing and SPEC-02 first lines.

Hmm, but each tool call costs time; fine, let's do: read docs dir + in parallel maybe read SPEC-02 header? I need to know SPEC-02's filename: glob it. The previous message says: "la cartella contiene solo PIANO-IMPLEMENTAZIONE, SPEC-02, SPEC-04, SPEC-05, SPEC-07" — without extensions. Let me glob E:\Dev\WhyCode\docs\*.md. One call. Then maybe read SPEC-02's first 60 lines for style. Then the PS hash mega-command. Then write. Then verify.

Actually, to save a round trip: glob and the PS command are independent — batch them. Then read SPEC-02 while... no, reads need the glob result first. OK sequence: [glob + PS-command] in parallel; then read SPEC-02 (optional); then write; then verify.

Wait — is the PS command safe to run simultaneously with glob? Yes independent.

Let me also double-check one subtle thing about the canonical JSON and Python verification snippet: json.dumps with sort_keys=True will sort "capacita" etc fine. ensure_ascii=False keeps "à" if any — my strings are ASCII so irrelevant. BUT: Python json.dumps of None → null; ints fine. One subtlety: Python's json.dumps does not add spaces with separators=(",", ":") — matches. Also, my "$s1" text: no trailing content. And the doc's snippet uses json.loads on the line, pops riga_hash... wait: the pop must produce the canonical dict EXACTLY as hashed. When I hashed, I used the literal string $s1 which had NO riga_hash key and was already in canonical form. If I rebuild with json.dumps(d after pop, sort_keys, compact), it must reproduce $s1 byte-identically. d after pop = dict with keys: capacita, catena, id, inputs, motivo, scelta, schema, seed, stato, ts, varianti (riga_hash removed). Sorting them yields same order as $s1. Nested dicts sorted same. Arrays preserved order. Strings identical (no escaping differences: ASCII, no special chars; note "/" is not escaped by Python; my strings contain "/" in "5/5": Python json.dumps does NOT escape "/". Good. Also "|" fine.)

One more: PowerShell wrote $s1 with straight quotes; doc copy must preserve. Yes.

Potential gotcha: The bash tool might wrap the output? It says output truncated if > 2000 lines or 51200 bytes; my output ~ 6-7 KB, fine. But does it transform encoding? Long lines fine.

Another gotcha: PowerShell 5.1 default encoding of command input: the command I send is likely UTF-8; my command is pure ASCII, so safe. Output ASCII. 

Let me now write the mega PS command precisely. I'll write it as ONE line (semicolon separated). Let me draft:

$enc=[System.Text.Encoding]::UTF8; $sha=[System.Security.Cryptography.SHA256]::Create(); function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t)))|ForEach-Object{$_.ToString('x2')}) -join '' }; $mc='{"autore":"L1","intento_id":"INT-0007","invarianti":["intestazione presente","ordine colonne conservato","file non modificato"],"nome":"conta_colonne_csv","usi":{"effetti":["lettura file","scrittura stdout"],"ingressi":["percorso: testo"],"uscite":["conteggi: mappa colonna verso intero"]},"versione_mc":"mc-1"}'; $mch=h $mc; $vin='{"vincoli":[{"categoria":"versione_linguaggio","espressione":"python >= 3.11","id":"VIN-1","origine":"repo","prova":"pyproject.toml","severita":"dura"},{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-2","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"nessuna_chiamata_eval_o_exec","id":"VIN-3","origine":"umano","prova":"scansione AST","severita":"dura"},{"categoria":"stile","espressione":"profilo_repo == a3","id":"VIN-4","origine":"repo","prova":"fingerprint del repo","severita":"morbida"},{"categoria":"test","espressione":"policy == fail_closed","id":"VIN-5","origine":"umano","prova":"configurazione suite","severita":"dura"}]}'; $vinh=h $vin; $ctx='{"capacita":"media","grammatica":"tree-sitter-python-0.21","profilo_stile":"a3","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-8b-q4"}'; $ctxh=h $ctx; $seed1=(h ("whycode/seed/v1|"+$mch+"|"+$vinh+"|"+$ctxh+"|rules-1.0.0")).Substring(0,16); $c1=@('import csv','import sys','','','def conta_non_vuoti(percorso: str) -> dict[str, int]:','    conteggi: dict[str, int] = {}','    with open(percorso, newline="", encoding="utf-8-sig") as f:','        lettore = csv.reader(f)','        intestazioni = next(lettore, [])','        for nome in intestazioni:','            conteggi[nome] = 0','        for riga in lettore:','            for i, cella in enumerate(riga):','                if i < len(intestazioni) and cella.strip():','                    conteggi[intestazioni[i]] += 1','    return conteggi','','','def main() -> None:','    for nome, n in conta_non_vuoti(sys.argv[1]).items():','        print(f"{nome}: {n}")','','','if __name__ == "__main__":','    main()') -join "`n"; $hc1=h $c1; $sz1=$enc.GetBytes($c1).Length; $c2=@('import csv','import sys','from collections import Counter','','','def conta_non_vuoti(percorso: str) -> Counter:','    with open(percorso, newline="", encoding="utf-8-sig") as f:','        lettore = csv.reader(f)','        intestazioni = next(lettore, [])','        celle_piene = [','            intestazioni[i]','            for riga in lettore','            for i, cella in enumerate(riga)','            if i < len(intestazioni) and cella.strip()','        ]','    return Counter(celle_piene)','','','def main() -> None:','    for nome, n in conta_non_vuoti(sys.argv[1]).items():','        print(f"{nome}: {n}")','','','if __name__ == "__main__":','    main()') -join "`n"; $hc2=h $c2; $sz2=$enc.GetBytes($c2).Length; $c3=@('import sys','','','def conta_non_vuoti(percorso: str) -> dict[str, int]:','    with open(percorso, encoding="utf-8") as f:','        righe = f.read().splitlines()','    intestazioni = righe[0].split(",")','    conteggi = {nome: 0 for nome in intestazioni}','    for riga in righe[1:]:','        celle = riga.split(",")','        for i, cella in enumerate(celle):','            if i < len(intestazioni) and cella != "":','                conteggi[intestazioni[i]] += 1','    return conteggi','','','def main() -> None:','    for nome, n in conta_non_vuoti(sys.argv[1]).items():','        print(f"{nome}: {n}")','','','if __name__ == "__main__":','    main()') -join "`n"; $hc3=h $c3; $sz3=$enc.GetBytes($c3).Length; $mc2='{"autore":"L1","intento_id":"INT-0009","nome":"token_esadecimale","versione_mc":"mc-1"}'; $mch2=h $mc2; $vin2='{"vincoli":[{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-1","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"solo_generatori_secrets","id":"VIN-2","origine":"umano","prova":"scansione AST","severita":"dura"}]}'; $vinh2=h $vin2; $ctx2='{"capacita":"bassa","grammatica":"tree-sitter-python-0.21","profilo_stile":"a2","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-3b-q4"}'; $ctxh2=h $ctx2; $seed2=(h ("whycode/seed/v1|"+$mch2+"|"+$vinh2+"|"+$ctxh2+"|rules-1.0.0")).Substring(0,16); $a2=h 'whycode|COD|INT-0009|V01|uuid4'; $b2=h 'whycode|COD|INT-0009|V01r|secrets-token'; $mc3='{"autore":"L1","intento_id":"INT-0012","nome":"unisci_fogli_excel","versione_mc":"mc-1"}'; $mch3=h $mc3; $vin3='{"vincoli":[{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-1","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"memoria","espressione":"memoria_picco <= 128 MB","id":"VIN-2","origine":"umano","prova":"misura in esecuzione","severita":"dura"}]}'; $vinh3=h $vin3; $seed3=(h ("whycode/seed/v1|"+$mch3+"|"+$vinh3+"|"+$ctxh+"|rules-1.0.0")).Substring(0,16); $a3=h 'whycode|COD|INT-0012|V01|openpyxl'; $b3=h 'whycode|COD|INT-0012|V02|zipfile-xml-manuale'; $g3c=h 'whycode|COD|INT-0012|V03|zipfile-xml-pandas'; $s1='...'; ...

Then replacements and chain.

Note: `-join "`n"` and `(h $c1)`: h takes [string]; $c1 after -join is string. ok.

Also inside function h, using ForEach-Object without $ inside single-quoted 'x2' fine.

One risk: `-join` applied to array passed correctly: `@('a','b') -join "`n"` yes.

Now $s1 template. I'll include placeholders @MC@,@VIN@,@CTX@,@SEED@,@SZ1@,@HC1@,@SZ2@,@HC2@,@SZ3@,@HC3@.

$s1=$s1.Replace('@MC@',$mch).Replace('@VIN@',$vinh).Replace('@CTX@',$ctxh).Replace('@SEED@',$seed1).Replace('@SZ1@',"$sz1").Replace('@HC1@',$hc1).Replace('@SZ2@',"$sz2").Replace('@HC2@',$hc2).Replace('@SZ3@',"$sz3").Replace('@HC3@',$hc3)

"$sz1" interpolation gives numeric string. ok.

$h1=h (('0'*64)+$s1)
$line1=$s1.Replace('"scelta"','"riga_hash":"'+$h1+'","scelta"')

$s2=$s2.Replace('@P2@',$h1).Replace('@X2@',$ctxh2).Replace('@M2@',$mch2).Replace('@V2@',$vinh2).Replace('@S2@',$seed2).Replace('@A2@',$a2).Replace('@B2@',$b2)
$h2=h ($h1+$s2)
$line2=$s2.Replace('"scelta"','"riga_hash":"'+$h2+'","scelta"')

$s3=$s3.Replace('@P3@',$h2).Replace('@X3@',$ctxh).Replace('@M3@',$mch3).Replace('@V3@',$vinh3).Replace('@S3@',$seed3).Replace('@G3A@',$a3).Replace('@G3B@',$b3).Replace('@G3C@',$g3c)
$h3=h ($h2+$s3)
$line3=$s3.Replace('"scelta":null','"riga_hash":"'+$h3+'","scelta":null')

Output:
'MC_HASH='+$mch; 'VIN_HASH='+$vinh; 'CTX_HASH='+$ctxh; 'SEED1='+$seed1; 'SZ1='+"$sz1"; 'SZ2='+"$sz2"; 'SZ3='+"$sz3"; 'HC1='+$hc1; 'HC2='+$hc2; 'HC3='+$hc3; 'LINE1='+$line1; 'LINE2='+$line2; 'LINE3='+$line3

Wait: expression statements emit to stdout. In a single-line command with semicolons, yes each expression prints. But careful: "$mch" etc: 'MC_HASH='+$mch → string. ok.

Concern: the command length. Let me estimate: ~9KB. Should be OK for the tool.

Hmm, one more subtlety: PowerShell function definition inside semicolon chain: `function h([string]$t){ ... }` must be followed by `;`. Fine.

Another subtlety: in `($sha.ComputeHash($enc.GetBytes($t)))|ForEach-Object{...}`: ComputeHash returns byte[]. Pipeline over byte[] gives ints? PowerShell enumerates arrays; $_ is byte. ToString('x2') works on byte. ok.

Also: multiple calls to $sha.ComputeHash on same instance fine.

Potential issue: In PS 5.1, `&` not needed. OK.

Also, the JSON contains `->`? In MC usi I replaced with "verso". Check all JSON strings for problematic chars for PS single-quoted strings: only `'` is problematic (and newlines). None. Also `@` at start of token inside string fine.

But WAIT: placeholders like @P2@ inside single-quoted string fine. But `@('...')` array syntax uses @; inside string not an issue.

Also placeholders could accidentally collide with content: e.g. "@MC@" doesn't appear naturally. ok.

Edge: In line3, the Replace('"scelta":null', ...) — but earlier .Replace('@...') sequence fine. Also ensure no other occurrence of '"scelta"' substring elsewhere: In line1, "scelta" appears only as key. In motivo text? Line1 motivo: "correttezza pari 5/5; incastro 8700 contro 8400, scarto 300 punti" — no "scelta". Line2 motivo: "...passa 4/4" no. ok.

Now, line1 motivo mentions "scarto 300 punti": 8700-8400=300. OK.

Then doc writing. Let me now draft the full document content section by section. I need >= 400 lines; aim ~700-780. Let me carefully draft in Italian, simple sentences, no em dashes, no emoji, ASCII apostrophes style ("e'"). Avoid: emojis, — (U+2014), – (U+2013). Use ":" for appositions, parentheses for asides.

I'll write the document now (content). Let me draft mentally with headers:

---
# SPEC-03 — Spazio quantico (Livello 2 di WhyCode)

Blocco meta:
- Progetto: WhyCode
- Documento: Specifica del Livello 2, "Spazio quantico"
- Versione: 1.0 (bozza approvabile)
- Data: 17/10/2026
- Autore: Whyed (visione) + agente di progettazione (formalizzazione)
- Fonte della visione: E:\Dev\WhyCode\PROGETTO.md (parole di Whyed del 14/10/2026 e 17/10/2026)
- Stato: pronto per l'implementazione della Fase 3
- Dipendenze: PROGETTO.md sezioni 4 (Livello 2) e 6; registro nello stile di WhyObliter

Frase guida ecc. Poi l'indice.

Section 0: Come leggere (scopo, non scopo, convenzioni).
Section 1: Definizioni (D1..D9).
Section 2: Generazione varianti.
Section 3: Vincoli.
Section 4: Collasso deterministico.
Section 5: Registro dei collassi.
Section 6: Replay e verifica.
Section 7: Perche' quantistico e perche' deterministico.
Section 8: Costi e controllo.
Section 9: Esempio completo.
Section 10: Decisioni aperte e alternative scartate.
Appendici A, B, C.

Let me be careful to include everything required:
1. Definizioni formali rigorose: intento, spazio delle realizzazioni, variante, vincolo, potenziale, collasso. Brief and precise, each with example. I'll also add contesto, capacita, registro, scheda tecnica as extra definitions (allowed).
2. Generazione: seeded sampling, temperature, forced diversity, budget; when 3 vs 30. Include tables.
3. Vincoli: categories complete (tipo, memoria, piattaforma, stile repo, sicurezza, versione linguaggio, dipendenze), how each filters; format. Include JSON example.
4. Collasso: pure function with exact inputs: hash MC, vincoli, contesto, versione regole, seed dal registro. Criteria order: correttezza, incastro, prestazioni, stile. Tie-breaking deterministic. What if no variant passes tests. Numbered examples.
5. Registro: JSONL fields; hash chain; 3 full lines.
6. Replay/verifica: reproduce; determinism test 100; tools replay/diff/audit.
7. Why quantum/why deterministic: honest.
8. Costs: explosion, when not to explore, sampling, budgets, degradation.
9. Full traced example: CSV intent, 3 variants, tests, collapse, registry. Numbers real (from PS).
10. Open decisions + scrapped alternatives.

Also mention registrazione seed from registry ("seed dal registro": I'll phrase: the seed is derived deterministically from input hashes and stored in the registry; replay takes it from the registry). Good.

Now let me think about exact text. I'll write it in the write call directly. Given its size (~700 lines), the write content will be large (~35-45 KB). That's fine.

Let me pre-draft key tables:

**Budget varianti per classe (tabella)**:
| Classe di contesto | N varianti | Tempo target | Bench | Note |
|---|---|---|---|---|
| Frammento usa e getta (fino a ~30 righe attese) | 3 | 60 s | no | solo test |
| Script personale | 5 | 3 min | opzionale | |
| Codice dentro repo ospite | 7 | 5 min | top 2 | default |
| Libreria condivisa o pubblica | 15 | 30 min (notturno) | obbligatorio | |
| Nucleo critico (dati, soldi, sicurezza) | 30 | 60 min (notturno) | obbligatorio | riparazione estesa |

**Temperature**:
| Fase | Temperatura | Uso |
| Esplorazione | 0.8-1.0 | prime N varianti, idee diverse |
| Bilanciata | 0.5-0.7 | default per riempimento |
| Conservativa | 0.1-0.3 | riparazioni, vicinato di una buona variante |

**Vincoli categorie** (7 rows):
| Categoria | Cosa vincola | Esempio | Filtro tipico |
| tipo | tipi e contratti | "niente Any", "ritorna dict[str,int]" | assert su scheda tecnica |
| memoria | limiti tempo/memoria | "picco <= 128 MB", "O(n) massimo" | misura |
| piattaforma | OS, arch, runtime | "Windows, Python 3.12" | pre-check ambiente |
| stile del repo ospite | nomi, formato, idiomi | "profilo a3" | punteggio incastro |
| sicurezza | divieti e allowlist | "no eval/exec", "solo secrets per token" | scansione AST |
| versione linguaggio | sintassi e feature | "python >= 3.11" | parsing e feature check |
| dipendenze | set ammesso | "dipendenze_esterne == 0" | elenco import |

Wait required categories: "tipo, memoria, piattaforma, stile del repo ospite, sicurezza, versione linguaggio, dipendenze" — all 7 present. Good.

**Formato vincolo**: JSON with id, categoria, espressione, severita, origine, prova. Example (from VIN-2). Then "valutatore deterministico" primitives list.

**Collasso: firma** pseudo:

K(h_MC, h_V, h_X, R, s, varianti) -> (scelta, classifica, motivo, h_riga)

Purezza: no rete, no orologio, no numeri casuali non derivati, no variabili globali mutabili, ordine canonico, aritmetica intera.

**Ordine criteri** + quantization + tie-break list.

Examples numbered 4.1, 4.2, 4.3 with numbers.

**What if none passes**: policy list.

**Registro fields table**: id, schema, ts, inputs.*, seed, capacita, varianti[], scelta, motivo{}, stato, catena.prev_hash, riga_hash. Plus optional: ciclo_riparazione, override_umano.

**Chain formula** + canonicalization rules.

**3 lines**: from PS output (LINE1, LINE2, LINE3) each printed as a single long JSON line in code block. Then a verification snippet (Python) and expected output.

**Determinism test**: protocol steps 1-6, 100 runs, 0 divergence expected; also permutation test; also cross-run with cache; honest limits (bench noise, model drift; mitigations).

**Tools**: 
- whycode replay <id> [--confronta] [--regole R2]
- whycode audit [--file ...]
- whycode diff <idA> <idB>
- whycode test-determinismo <id> --ripetizioni 100
- whycode ripeti <id> --scegli V02 --motivo "..." (override umano registrato)
Show sample outputs.

**Quantum section**: points: (a) spazio di stati possibili non deciso; (b) lazy: materializzazione solo quando serve; (c) misura: test/bench = misurazione; (d) collasso: scelta registrata; (e) deterministico: funzione pura; (f) limiti: niente fisica quantistica, niente ampiezze, niente interferenza/entanglement, nessun vantaggio di velocita' quantistico; analogia ispirata a "quantum-inspired optimization"; (g) cosa sarebbe sbagliato dire (frasi da evitare) table maybe: | Espressione sbagliata | Correzione |. Nice: "il collasso avviene per caso" no. "le varianti sono entangled" no. This shows rigor. One subtle correct link: pseudo-casualita' deterministica (PRNG) simile: deterministico ma imprevedibile senza seed; e "superposizione" e' logica (insieme di alternative), non fisica.

**Costs**: explosion math example; when NOT explore (4 rules); sampling (stratificato + successive halving + riparazione locale); budgets (time/token/memory) with numbers; degradation ladder table; record capacita in hash contesto; graceful: mai bloccarsi, modalita minima senza modello.

**Section 9 example**: description: intent, MC JSON (verbatim, canonical), vincoli JSON (verbatim), contesto JSON (verbatim), 3 code variants (code blocks), tests T1..T5 with what they check, outcomes table, bench numbers, scoring with quantization computations, ranking table, collapse result, registry LINE1 reference + pretty explanation. Also show seed derivation with real numbers: seed1 = first 16 of sha256("whycode/seed/v1|"+mch+"|"+vinh+"|"+ctxh+"|rules-1.0.0") = value. And mc_hash = value etc. 

**Section 10**: open decisions list (each: decision, default attuale, perche' aperta), alternatives scrapped (each: alternative, perche' scartata).

Appendices: A canonical form + hash formulas (complete, with exact separator strings); B glossary; C references (diverse beam search, Hyperband, PRNG, tree-sitter, etc). Keep C as "riferimenti e ispirazioni, tutti esterni al progetto" with 8-10 bullets (from PROGETTO.md sources plus the few technique refs).

Now — line count. This will be easily 600-800 lines given tables and JSON lines. Good.

Also: title mentions "SPEC-03 — Spazio quantico (Livello 2)". The user's required doc name: SPEC-03-QUANTICO.md. Good.

One more check: "registro dei collassi: formato JSON riga per riga" → JSONL. "Catena di hash: ogni riga lega la precedente" → yes. "Esempio completo di 3 righe" → yes.

Also mention where registro and magazzino live: E:\Dev\WhyCode\registro\collassi.jsonl, magazzino\varianti\, magazzino\punteggi\, with structure. As "proposta di cartelle (Fase 0)".

Also "budget di varianti per contesto" — context classes above.

Also "Quando generare 3 e quando 30" — explicit paragraph: 3 when: debito basso, fretta, risorse corte, riuso probabile; 30 when: nucleo critico, notte, benchmark disponibile, decisione costosa da sbagliare. Provide decision list.

Also "campionamento con seed fisso": formula for generation seeds: seed_gen(i) = sha256("whycode/gen/v1|" + seed + "|" + i) first 8 bytes. And note: same seed -> same sampling parameters and same prompt construction; the exact token sequence depends on model build (declared limit), so texts are also saved in magazzino (content-addressed) to make replay exact.

Also "temperatura" covered; "diversita' forzata" covered (axes, similarity threshold, resampling); "budget" covered.

Section 4 "seed dal registro": phrases: "il seed non e' casuale: e' derivato. Per riprodurre, si legge dal registro il seed (e tutti gli input). Il registro e' la fonte di verita'."

Criteria order: "correttezza, incastro, prestazioni, stile" exactly; note correttezza non negoziabile (fail-closed).

Tie-break rules (fixed order):
1. meno dipendenze esterne;
2. codice piu' piccolo (byte UTF-8);
3. strategia con piu' collassi riusciti in memoria (a parita', indice piu' basso);
4. id variante in ordine lessicografico crescente.
Wait "indice piu' basso" adds sub-rule; simplify T3: "strategia con piu' successi storici nella memoria (numero intero letto dal contesto)". Tie continues to T4 id. Deterministic total order guaranteed by T4.

Also add rule: before tie-breaks, "scarto_stretto" flag when margin < 100 points on deciding criterion: recorded; if overridden later by human, new line. And "quasi pari marcato".

What if no variant passes: steps: (1) scarta non compilanti; (2) riparazione max 3 cicli x 5; (3) maestro if explicitly enabled (default off, privacy); (4) honest failure record stato "fallito", scelta null, consiglio; caller gets error. Never return untested code. Also mention "piu' resistente": memory update: failures also stored as lessons (scheda linguaggio: trappole).

Examples 4.x:
- 4.1: correctness decides: A 5/5 vs B 4/5, chosen A, no other criteria consulted.
- 4.2: tie correctness; fit equal; prestazioni 9600 vs 9400 → A. Show numbers and mention quantization.
- 4.3: all equal → tie-break chain: deps 2 vs 0 → V02; if deps equal... show full walk to id.

Also formal definition of quantizza(x): nearest 50, half up, cap [0,10000]. And that scores stored as ints.

Section 6 tools output examples: write short.

Audit example output:
```
righe: 3
catena: OK
seed: OK (3 su 3 coerenti)
id: OK (unici)
prima riga divergente: nessuna
esito: registro integro
```

Replay output example:
```
id: CLP-20261017-0001
input ricostruiti: OK
seed letto dal registro: 3f1a9c20d4b76e58 (uguale al derivato)
punteggi: letti dal registro
scelta ricalcolata: V01
scelta registrata: V01
esito: identico
```

Diff example: table of two ids showing differing fields.

Determinism test output:
```
ripetizioni: 100
scelte distinte: 1 (V01)
classifiche distinte: 1
seed distinti: 1
esito: determinismo confermato
```

Good.

Now let me also nail the "Esempio completo" test table:

Test (i 5 test):
T1 semplice: 3 righe, 3 colonne, nessun campo vuoto. Atteso: a: 3, b: 3, c: 3.
T2 vuoto: file 0 byte. Atteso: nessuna colonna, exit 0.
T3 vuoti: campi vuoti sparsi. Atteso: conteggi parziali esatti.
T4 virgole tra virgolette: esempio "Roma, IT" in una cella. Atteso: contata come una cella.
T5 BOM e CRLF: intestazione con BOM, fine riga Windows. Atteso: nome colonna senza BOM, conteggi corretti.

Outcomes:
V01: 5/5 ok.
V02: 5/5 ok.
V03: T1 ok, T2 fail (righe[0] IndexError), T3 ok, T4 fail, T5 fail → 2/5.

Bench: file 100.000 righe x 5 colonne, 4,8 MB; 3 esecuzioni, mediana: V01 412 ms, V02 388 ms. V03 escluso prima del bench.

Punteggi:
V01: corr 10000; incastro 8700; prest 9400 (388/412 → 9417 → 9400); stile 8600.
V02: corr 10000; incastro 8400; prest 10000; stile 8800.
V03: corr 4000; altri null.

Classifica: V01 prima (incastro decide prima delle prestazioni). Motivo: "correttezza pari 5/5; incastro 8700 contro 8400; scarto 300 punti".

Nice teaching: slower variant wins.

Also fit explanation: profilo a3 dettagli: (1) usa stdlib csv (40%), (2) idiomi del repo: cicli semplici, list comprehension corte (25%), (3) riuso dipendenze (20%), (4) nomi coerenti (15%). V02 penalizzato: list comprehension di 7 righe + Counter non usato altrove nel repo.

Now, hashes from PS: after running, I'll copy. The doc appendix A will state formulas:
- forma_canonica(oggetto): JSON con chiavi ordinate (code point crescente), separatori ":" e ",", niente spazi, numeri interi, testo UTF-8, null ammesso.
- hash_canonico = sha256(forma_canonica) in esadecimale minuscolo.
- seed = primi 16 caracteri esadecimali (8 byte) di sha256("whycode/seed/v1|" + h_MC + "|" + h_V + "|" + h_X + "|" + R).
- catena: h_riga(n) = sha256(h_riga(n-1) + forma_canonica(evento senza campo riga_hash)); h_riga(0) = 64 zeri.
- seed_generazione(i) = primi 16 di sha256("whycode/gen/v1|" + seed + "|" + i).

Check consistency with PS: seed1 used formula "whycode/seed/v1|"+mch+"|"+vinh+"|"+ctxh+"|rules-1.0.0". Yes.
Chain: h1 = sha256("0"*64 + s1) where s1 canonical without riga_hash. Yes.

Doc verification snippet (Python):
```
import hashlib, json
prev = "0" * 64
for riga in open(r"E:\Dev\WhyCode\registro\collassi.jsonl", encoding="utf-8"):
    riga = riga.rstrip("\n")
    evento = json.loads(riga)
    atteso = evento.pop("riga_hash")
    canonica = json.dumps(evento, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    reale = hashlib.sha256((prev + canonica).encode("utf-8")).hexdigest()
    print(evento["id"], "OK" if reale == atteso else "DIVERGENTE")
    prev = atteso
```
This works if my canonical strings match json.dumps exactly. Verify mentally once more with line1: keys sorted; but wait: json.dumps sorts by unicode: "capacita" < "catena"? "cap" vs "cat": 'p'(112) < 't'(116) yes. "id" < "inputs": 'd' < 'n' yes. "scelta" < "schema": 'e'(101) < 'h'(104) yes. "seed" < "stato": 'e' < 't' yes. "stato" < "ts": 's'(115) < 't'(116) yes. Fine.

Nested "usi" in MC: effetti, ingressi, uscite: e<i<u yes.

One more: in MC JSON I have "usi":{...} and also key "nome" before "usi": nome < usi yes (n<u). "invarianti" < "nome": i<n yes. "intento_id" < "invarianti": "in"+"t" vs "in"+"v": t<v yes. "autore" first (a). "versione_mc" last (v). Good.

VIN JSON: single key "vincoli" holding array. Array order as defined; constraint objects sorted c,e,i,o,p,s. Good.

CTX: toolchain nested single key. Good.

Now, one question: should I include "capacita" in context hash? Yes: ctx JSON includes "capacita":"media". Document it.

Also PROGETTO says local system: mention "tutto in locale, WLM default, maestro opzionale spento".

OK. Also the header/footer of doc: maybe "Registro di questo documento" small changelog table: v1.0 17/10/2026 prima stesura. + "Regole di scrittura di questo documento" (no em dash etc.)? Keep tiny.

Also include in section 0: "Contratto di interfaccia" diagram ASCII:

Livello 1 (Comprensione) --> Modello di Comprensione (canonico, con hash)
Livello 2 (questa specifica) --> Spazio + Collasso + Registro
Livello 3/4 (Sintesi/Ottimizzazione) --> generano varianti e misurano
WhyObliter --> stile del registro

Actually in PROGETTO, variants generation belongs to L3 synthesis; my spec's section 2 describes the generation contract (how variants come to exist for L2). Clarify responsibilities: L2 defines the space, the gates, the collapse, the registry; the generator (engine, WLM) supplies candidates. Good.

Let me also give explicit "tipi" for interface (pseudo-typedefs) in Python-like notation for implementers:

```
Intento = {"id": str, "nome": str, "obiettivo": str, "ingressi": [str], "uscite": [str], "effetti": [str], "invarianti": [str], "casi_bordo": [str]}
Variante = {"id": str, "codice": str, "linguaggio": str, "strategia": str, "dipendenze": [str], "hash_codice": str}
Vincolo = {"id": str, "categoria": str, "espressione": str, "severita": "dura" | "morbida", "origine": str, "prova": str}
Scheda = {"variante_id": str, "compila": bool, "test": {"passati": int, "totali": int, "esito": str}, "import_esterni": [str], "loc": int, "max_annidamento": int, "memoria_picco_kb": int|None, "tempo_ms": int|None, "punteggi": {"correttezza": int|None, ...}}
EventoRegistro = {...}
```

This helps implementers. Good.

Now section 7 details (make it genuinely rigorous):
- "quantistico" in three correct senses: (1) spazio di stati; (2) non deciso fino alla misura; (3) il collasso produce un esito unico e registrato. 
- "deterministico" in one strong sense: K e' funzione pura: per ogni input, un solo output; input identici => output identico; provato con test 100x; registrato.
- "pseudo casualita'": seed derivato da hash: decorrela senza introdurre liberta'. Numerical example: changing one constraint bit changes seed and often the chosen variant, but every choice remains reproducible.
- Analogie corrette: quantum-inspired optimization e' un termine reale; simulated annealing usa random reali ma con seed registrabile.
- Cosa NON e' quantistico: no sovrapposizione fisica, no ampiezze complesse, no interferenza, no entanglement, no parallelismo quantistico, no speedup. Le varianti "coesistono" in senso informativo (sono rappresentate, non materializzate tutte insieme). Il "collasso" e' una scelta, non un evento fisico; la misura (test) e' classica.
- Perche' comunque la parola e' giusta per il progetto: descrive la proprieta' progettuale: decisione rinviata + scelta per misura + esito unico registrato. E' il vocabolario di Whyed, rispettato senza abusare della fisica.
- Limits device: table "Detto / Vale davvero".

Section 8 explosion math:
Axes example CSV: 7 strategie x 3 gestioni di input x 2 stili x 2 gestioni errori = 84 combinazioni significative; ognuna con varianti testuali multiple: spazio effettivo migliaia. Full enumeration cost: 84 x (generazione 500 token + test 5 x 0,2 s) ≈ 84 x (17 s + 1 s) ≈ 25 min solo per il caso piccolo; per intenti grandi esplode. Hence: stratificato + halving.

Successive halving numbers: N0=7 stratificato → test tutti (7 x 1 s) → top 3 → bench (3 x 3 esecuzioni x 0,5 s) → confronto. Costo totale ≈ 30-60 s. 

When NOT explore: (1) riuso: stessa chiave già nel registro e test rapidi passano: zero generazione; (2) intento banale; (3) deadline stretta: modalita rapida 3; (4) riparazione: non esplorare, riparare il vicino.

Budgets: tempo (default 300 s, max 3600 s notturno), token (default 8000, max 40000), memoria (mai oltre 70% RAM libera), disco magazzino (rotazione, vedi aperto).
Degradation ladder table:
| Modalita | RAM libera | Varianti | Modello | Bench | Registrata come |
| piena | >= 24 GB | 15-30 | WLM 8B+ | si | capacita":"piena" |
| media | 12-24 GB | 7 | WLM 8B q4 | top 2 | "media" |
| bassa | 6-12 GB | 3-5 | WLM 3B q4 | no | "bassa" |
| minima | < 6 GB | 1-3 | nessuno (regole pure) | no | "minima" |
(capacita is in context hash; the same intent in "media" and "piena" are different inputs by design, and diff explains it.)

Graceful: never block; if model unavailable → rules-only generator (template variants from memory/schede); still test+register; flag modalita.

OK. Section 10 open decisions (10 items) and alternatives (7 items).

Also "Decisioni prese" vs "aperte": to be crisp: "Decisioni fissate in questa spec" table too? The user asked "Decisioni aperte e alternative scartate" as section 10; I can add a small "decisioni fissate" table at start of section 10 for contrast. Good.

Now, writing volume: let me just write it. I'll compose the entire file content in the write call. I must be careful with line count; I'll count afterwards via PS.

Before that, run PS session for hashes. Also glob docs dir. Also maybe read SPEC-02 quickly? Let me skip reading SPEC-02 to save time? Hmm. It could reveal conventions like "Documento N di serie" phrasing. The user is very time-pressured ("ORA"). But quality matters. One quick read of the first ~50 lines of SPEC-02 might help consistency (naming "SPEC-02 — ...", meta block). Let me do: glob + PS command in parallel FIRST (the long pole), then while... no, sequential anyway: after they return, optionally read SPEC-02, then write.

Actually the glob will give filenames; reading SPEC-02 title line costs one more call. Fine, do it after.

Let me also double check the PS command: potential pitfall with `'x2'` inside ForEach-Object scriptblock within a function within semicolons: `ForEach-Object{$_.ToString('x2')}` ok.

Pitfall: `$s1.Replace('@SZ1@',"$sz1")` — double-quoted "$sz1" inside command: ok.

Pitfall: `$s1` template contains `"seed":"@SEED@"` etc. fine.

Pitfall: in $s2 template, "strategia":"uuid4" etc fine.

Also note: bash tool on Windows runs PowerShell 5.1; single-quoted strings handle UTF-8 ASCII fine.

One risk: the em... none.

Also: Total command maybe hitting tool's command length limit? Unknown; likely fine (no documented limit). I'll split into TWO commands to be safer? Actually let me reduce risk: split into two commands:
Command 1: compute code hashes+size+mc/vin/ctx/seed for line1 and build LINE1 (deferred chain for 2,3 needs h1; but h1 computed in same command and printed; then command 2 can rebuild lines 2-3 using h1? But command 2 needs to recompute everything (state doesn't persist) or embed h1 literal. Embedding works: command 2 recomputes c-series? No: just needs h1 (from command 1 output), mch2 etc computed within command 2. So:

Command 1: everything for line1 + h1 + line1. Output: mch, vinh, ctxh, seed1, hc1..3, sz1..3, h1, line1.
Command 2 (after I see output): embed h1 as literal, compute line2/line3 stuff, output line2, line3 (+ h2, h3).

This is safer: each command ~4-5KB. Also lets me verify line1 before proceeding. OK.

Wait, but do I even need mch etc printed? For the doc's appendix/section 9, showing mc_hash value is nice ("hash del Modello di Comprensione: ecc."). Yes print them.

Also print MC/VIN/CTX strings themselves? I know them (I typed them); no need.

Alright, compose Command 1:

$enc=[System.Text.Encoding]::UTF8; $sha=[System.Security.Cryptography.SHA256]::Create(); function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t)))|ForEach-Object{$_.ToString('x2')}) -join '' }; $mc='{"autore":"L1","intento_id":"INT-0007","invarianti":["intestazione presente","ordine colonne conservato","file non modificato"],"nome":"conta_colonne_csv","usi":{"effetti":["lettura file","scrittura stdout"],"ingressi":["percorso: testo"],"uscite":["conteggi: mappa colonna verso intero"]},"versione_mc":"mc-1"}'; $mch=h $mc; $vin='{"vincoli":[{"categoria":"versione_linguaggio","espressione":"python >= 3.11","id":"VIN-1","origine":"repo","prova":"pyproject.toml","severita":"dura"},{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-2","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"nessuna_chiamata_eval_o_exec","id":"VIN-3","origine":"umano","prova":"scansione AST","severita":"dura"},{"categoria":"stile","espressione":"profilo_repo == a3","id":"VIN-4","origine":"repo","prova":"fingerprint del repo","severita":"morbida"},{"categoria":"test","espressione":"policy == fail_closed","id":"VIN-5","origine":"umano","prova":"configurazione suite","severita":"dura"}]}'; $vinh=h $vin; $ctx='{"capacita":"media","grammatica":"tree-sitter-python-0.21","profilo_stile":"a3","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-8b-q4"}'; $ctxh=h $ctx; $seed1=(h ("whycode/seed/v1|"+$mch+"|"+$vinh+"|"+$ctxh+"|rules-1.0.0")).Substring(0,16); ...

then codes c1,c2,c3 and hashes/sizes, then s1 template + replaces + h1 + line1 + prints.

Let me write the print statements: 'MC_HASH='+$mch; 'VIN_HASH='+$vinh; 'CTX_HASH='+$ctxh; 'SEED1='+$seed1; 'SZ1='+$sz1; 'SZ2='+$sz2; 'SZ3='+$sz3; 'HC1='+$hc1; 'HC2='+$hc2; 'HC3='+$hc3; 'H1='+$h1; 'LINE1='+$line1

(For $sz1 int + string: 'SZ1='+$sz1 works (string+int → string).)

Good. Let me finalize code arrays exactly as planned.

Then Command 2 (compose after seeing cmd1 output): compute line2/line3 helper hashes, build s2 with $h1 literal, h2, line2; s3 with h2; outputs.

Let me now also prepare: the doc will embed LINE1, LINE2, LINE3 from outputs. I must ensure when I paste them into the write content, they're byte-exact. I'll copy carefully.

Edge: tool output might show them with a leading/trailing whitespace? Should be fine; I'll be careful when copying (line starts with 'LINE1={"capacita"...'). I'll strip the 'LINE1=' prefix.

Now let me think about whether anything in the write file content could contain an em dash accidentally: I'll avoid typing —. Also avoid en dash –. Also avoid ellipsis "…" (use "..."). Keep ASCII where possible; accents: I'll use "e'" style for è, "a'" for accented à in words like "qualita'" (PROGETTO style). Perche' → "Perche'" ok. This keeps ASCII-only file: safest for line counting and hashing examples. Hmm, note: doc says "italiano semplice" — the apostrophe style is unusual but consistent with PROGETTO.md. I'll adopt it as the project convention and note it in section 0 (convenzione: accenti resi con apostrofo, come nel PROGETTO). Actually PROGETTO.md uses "e'" but also some accented? Scan: it uses "e'" ("cos'e'", "puo'"), and "grammatica" etc. No accented chars I think. OK adopt ASCII convention explicitly.

Also avoid the word with em dash; use colon/parentheses.

Length check: I'll aim for 750+ lines deliberately: tables and code blocks count. Let me ensure big sections produce many lines: bullet lists with one point per line, etc.

Let me draft the entire document content now, in my head/on scratch, carefully, and then emit via write. Given its size, I'll write it in one go in the write tool call. Let me now actually draft the text (I'll compose it as I write the tool call, but let me plan section contents thoroughly to hit all checkboxes and avoid errors, especially consistent numbers):

KEY NUMBERS (final, must be consistent everywhere):
- mc string, vin string, ctx string as above; hashes from PS (to fill).
- codes c1 (27 lines), c2 (26 lines), c3 (24 lines) with real sizes.
- seed1..3 from PS.
- line1/2/3 from PS.
- Bench: V01 412 ms, V02 388 ms; 100.000 righe, 5 colonne, 4,8 MB; 3 run, mediana.
- Scores: V01 {10000, 8700, 9400, 8600}, V02 {10000, 8400, 10000, 8800}, V03 {4000, null, null, null}.
- Test outcomes: V01 5/5, V02 5/5, V03 2/5.
- Quantization: nearest 50 half up; 388/412*10000 = 9417.48 → 9400. 1/3 → 3350 (line3). 3/4 → 7500 (line2 V01). 2/5 → 4000. 
- Budgets: default time 300 s, token 8000; classes table: 3/5/7/15/30.
- Diversity: Jaccard token sets <= 0.85; at least max(2, ceil(N/3)) distinct strategies; 3 resampling attempts; temp bump +0.1.
- Repair: max 3 cycles x 5 variants.
- Tie margin: less than 100 points → "scarto_stretto": true... wait, I need this field in motivo for line examples? Line1 margin 300, no flag. Fine. State the rule: if margin on deciding criterion < 100 → flag. (Field optional "scarto_stretto": true in motivo; not in examples.)

Wait: minor inconsistency risk: line1 punteggi prestazioni V01 9400 but if someone recomputes 388/412*10000=9417.478 → nearest 50: 9400 yes. Good.

Line2: V01 corr 3/4 = 7500; V01r corr 4/4 10000, incastro 8900, prest 9800, stile 9000. prest source unshown (fine).

Line3: V01 scartata_vincolo; V02 1/3 → 3350; V03 0/3 → 0.

Also line3: "test":{"esito":"non_eseguito",...} for V01: passati 0 totali 3. OK.

Now let me also decide exact schema version string: "whycode.collasso/1". Rules version: "rules-1.0.0". IDs: CLP-20261017-0001 format: CLP + data + contatore giornaliero. State format: CLP-YYYYMMDD-NNNN.

Magazzino paths: registro/collassi.jsonl; magazzino/varianti/<hash_codice>.py; magazzino/varianti/<hash_codice>.json (metadati); magazzino/mc/<mc_hash>.json; magazzino/contesti/<ctx_hash>.json; cache punteggi magazzino/punteggi/.

Time tests: T-suite runtime ~1 s total.

OK — now also make sure to include "come ogni categoria filtra lo spazio" for each of 7 categories: hard removes vs soft penalizes. I'll give per-category "effetto" line.

Let me also prepare the "Detto / Vale" table for section 7:

| Detto comune | Vale davvero qui |
| "Le varianti sono in superposizione fisica" | No: sono alternative rappresentate e non decise. Nessuna fisica. |
| "Il collasso e' un evento casuale" | No: e' una funzione pura, stessa risposta sempre. |
| "Il seed e' casuale" | No: derivato dagli hash degli input; serve a decorrelare, non a sorprendere. |
| "Cambiare una virgola cambia tutto a caso" | No: cambia in modo riproducibile; il registro lo prova. |
| "WhyCode e' piu' veloce perche' quantistico" | No: nessun vantaggio quantistico; il vantaggio e' qualita' e tracciabilita'. |
| "La misura sceglie il migliore in assoluto" | No: sceglie il migliore tra i misurati, con criteri fissi. |

Nice rigor.

Also in section 7: "il 'quanto' e' lo spazio delle possibilita'; il 'deterministico' e' il collasso registrato" quote from PROGETTO: use exact phrase (paraphrase with quote marks referencing PROGETTO.md riga 106).

Now let me think about what could make line count short: I'll ensure each subsection uses lists; final doc should be >> 400. I'll count with PS after write; if short (unlikely), I'd append extra examples... but must not be short: I'll pad with the required detail anyway. Let me make sure to write generously.

One more requirement: "Ordine dei criteri: correttezza, incastro, prestazioni, stile" — exactly this order. "Regole di pareggio deterministiche" — done. "Cosa succede se nessuna variante passa i test" — done.

"5. ... varianti generate con esito test di ognuna" — in registry. "motivo della scelta" — motivo object. "versione regole" — inputs.regole_versione. Also "id, timestamp, hash input, seed" — yes.

"6. tool immaginato ma descritto con precisione (replay, diff, audit)" — yes.

Right. Let me also add to section 1 definitions D7 contesto, D8 capacita', D9 scheda tecnica, D10 registro? Keep D1..D6 required + D7 contesto + D8 capacita + D9 scheda + D10 evento di registro. Each with example. 

Now — let me write the actual document text. I'll compose it fully in the write tool call. Before that, execute: glob + PS cmd1 (parallel). Then PS cmd2. Then write. Then verify PS count. Then summary (max 6 lines).

Also note: user said "Rispondi con un summary di massimo 6 righe" — final message concise.

Potential doc length ~ let me estimate: I'll write substantial prose. Let me go.

One more decision: include the "pretty" JSON of line 1 in section 9? To avoid duplicating giant string maybe show only the LINE1 code block in section 5 and in section 9 reference it plus show a human-readable table of the same data (not the raw). Yes: section 9 ends with table summarizing registry line contents, referencing section 5 line 1. Good.

Also the doc must mention "3 ricerche web" usage? No.

Appendix C references list: PROGETTO.md sources subset + technique refs:
- Diverse Beam Search (Vijayakumar et al., 2016): diversita' forzata.
- Hyperband / successive halving (Li et al., 2018; Jamieson e Talwalkar, 2016): budget e scrematura.
- SplitMix64 / PCG (Steele et al., 2014; O'Neill, 2014): PRNG deterministici.
- Mersenne Twister (Matsumoto e Nishimura, 1998): PRNG con seed riproducibile.
- Reproducible builds (concetto): stessi input, stesso artefatto.
- Tree-sitter (grammatiche incrementali): estrazione scheda tecnica.
- Kajal (arXiv 2412.08842): grammatica al momento.
- SwiftTrans (ICML 2026): selezione tra candidati.
- WhyObliter: modello di registro e report.
State: "ispirazioni tecniche, nessuna copiata senza adattamento".

OK, run commands now. Also glob docs.

Let me write PS command 1 carefully now (single line). I'll double-check bracket balance as I go. To reduce error probability I'll format with `;` and spaces.

Note: I must not create files. The PS commands only compute and print. Good.

Actually — potential quoting issue in the bash tool: my command contains `"` sequences like '"scelta"' inside single quotes within the command string that the tool passes to PowerShell. The bash tool likely passes the command verbatim to powershell.exe. Quotes: the outer tool layer is JSON, which escapes fine. Should be OK.

One caution: PowerShell treats `@'` inside? I'm not using here-strings. Arrays with @('...','...') fine.

Let me also confirm no single quote inside the CODE arrays... scan once more: all lines use only double quotes (""), parentheses, brackets, braces, colons, underscores. Yes.

And the JSON templates use only double quotes. Yes: '{"capacita":"media",...}' etc. Apostrophes in "dettaglio" strings? Line2 dettaglio: "V01 falliva un caso; riparazione ciclo 1: V01r passa 4/4" — no apostrophe. Line3: "3 varianti generate, 0 ammesse; 2 cicli di riparazione esauriti; maestro non chiamato (solo locale)" ok. consiglio text ok. Line1 motivo ok.

MC invarianti: "intestazione presente","ordine colonne conservato","file non modificato" ok.

Now write command 1. Then command 2. Then compose doc. Let me go.

Also quick: after computing, verify chain with the Python snippet mentally... can't run Python here maybe; could verify by re-computing with PS the .Replace-inserted line: recompute expected = h(prev + canonical_without_riga_hash_reconstructed)? Simpler: in command 1, also compute $check1 = h (('0'*64)+ ($line1 -replace '"riga_hash":"[0-9a-f]{64}",','')) and print 'CHECK1_OK='+($check1 -eq $h1). The -replace with regex in PS uses .NET regex; pattern '"riga_hash":"[0-9a-f]{64}",' fine. This validates that removing the field-text yields exactly the hashed string. Do it (cheap).

Wait: $line1 = $s1.Replace('"scelta"', '"riga_hash":"'+$h1+'","scelta"') — removal of `"riga_hash":"H",` from $line1 yields $s1? Let's see: $s1 contains ..."motivo":{...},"scelta":"V01",... After insert: ..."motivo":{...},"riga_hash":"H","scelta":"V01",... Removing pattern `"riga_hash":"H",` yields ..."motivo":{...},"scelta":"V01",... = $s1 exactly. Yes. So check1 works. 

Similarly for lines 2,3 in command 2.

Good. Execute now.

Also, let me preemptively decide: in the doc, verification snippet prints for each line "id OK". Fine.

Let me now also compute how "prestazioni" for V01 becomes 9400 in quantization formula: state formula in doc: punteggio_prestazioni = quantizza(10000 * t_min / t_v).  == quantizza(9417.477) == 9400. Show this arithmetic in the doc (maybe 9417,5 → 9400). OK.

Time to run the tools.

Command 1 (one line) — let me write it out fully and carefully:

$enc=[System.Text.Encoding]::UTF8; $sha=[System.Security.Cryptography.SHA256]::Create(); function h([string]$t){ (($sha.ComputeHash($enc.GetBytes($t)))|ForEach-Object{$_.ToString('x2')}) -join '' }; $mc='{"autore":"L1","intento_id":"INT-0007","invarianti":["intestazione presente","ordine colonne conservato","file non modificato"],"nome":"conta_colonne_csv","usi":{"effetti":["lettura file","scrittura stdout"],"ingressi":["percorso: testo"],"uscite":["conteggi: mappa colonna verso intero"]},"versione_mc":"mc-1"}'; $mch=h $mc; $vin='{"vincoli":[{"categoria":"versione_linguaggio","espressione":"python >= 3.11","id":"VIN-1","origine":"repo","prova":"pyproject.toml","severita":"dura"},{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-2","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"nessuna_chiamata_eval_o_exec","id":"VIN-3","origine":"umano","prova":"scansione AST","severita":"dura"},{"categoria":"stile","espressione":"profilo_repo == a3","id":"VIN-4","origine":"repo","prova":"fingerprint del repo","severita":"morbida"},{"categoria":"test","espressione":"policy == fail_closed","id":"VIN-5","origine":"umano","prova":"configurazione suite","severita":"dura"}]}'; $vinh=h $vin; $ctx='{"capacita":"media","grammatica":"tree-sitter-python-0.21","profilo_stile":"a3","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-8b-q4"}'; $ctxh=h $ctx; $seed1=(h ("whycode/seed/v1|"+$mch+"|"+$vinh+"|"+$ctxh+"|rules-1.0.0")).Substring(0,16); $c1=@('import csv','import sys','','','def conta_non_vuoti(percorso: str) -> dict[str, int]:','    conteggi: dict[str, int] = {}','    with open(percorso, newline="", encoding="utf-8-sig") as f:','        lettore = csv.reader(f)','        intestazioni = next(lettore, [])','        for nome in intestazioni:','            conteggi[nome] = 0','        for riga in lettore:','            for i, cella in enumerate(riga):','                if i < len(intestazioni) and cella.strip():','                    conteggi[intestazioni[i]] += 1','    return conteggi','','','def main() -> None:','    for nome, n in conta_non_vuoti(sys.argv[1]).items():','        print(f"{nome}: {n}")','','','if __name__ == "__main__":','    main()') -join "`n"; $hc1=h $c1; $sz1=$enc.GetBytes($c1).Length; $c2=@('import csv','import sys','from collections import Counter','','','def conta_non_vuoti(percorso: str) -> Counter:','    with open(percorso, newline="", encoding="utf-8-sig") as f:','        lettore = csv.reader(f)','        intestazioni = next(lettore, [])','        celle_piene = [','            intestazioni[i]','            for riga in lettore','            for i, cella in enumerate(riga)','            if i < len(intestazioni) and cella.strip()','        ]','    return Counter(celle_piene)','','','def main() -> None:','    for nome, n in conta_non_vuoti(sys.argv[1]).items():','        print(f"{nome}: {n}")','','','if __name__ == "__main__":','    main()') -join "`n"; $hc2=h $c2; $sz2=$enc.GetBytes($c2).Length; $c3=@('import sys','','','def conta_non_vuoti(percorso: str) -> dict[str, int]:','    with open(percorso, encoding="utf-8") as f:','        righe = f.read().splitlines()','    intestazioni = righe[0].split(",")','    conteggi = {nome: 0 for nome in intestazioni}','    for riga in righe[1:]:','        celle = riga.split(",")','        for i, cella in enumerate(celle):','            if i < len(intestazioni) and cella != "":','                conteggi[intestazioni[i]] += 1','    return conteggi','','','def main() -> None:','    for nome, n in conta_non_vuoti(sys.argv[1]).items():','        print(f"{nome}: {n}")','','','if __name__ == "__main__":','    main()') -join "`n"; $hc3=h $c3; $sz3=$enc.GetBytes($c3).Length; $s1='{"capacita":"media","catena":{"prev_hash":"[CHIAVE RIMOSSA]"},"id":"CLP-20261017-0001","inputs":{"contesto_hash":"@CTX@","intento_id":"INT-0007","mc_hash":"@MC@","regole_versione":"rules-1.0.0","vincoli_hash":"@VIN@"},"motivo":{"criterio":"incastro","dettaglio":"correttezza pari 5/5; incastro 8700 contro 8400, scarto 300 punti"},"scelta":"V01","schema":"whycode.collasso/1","seed":"@SEED@","stato":"collassato","ts":"2026-10-17T15:42:07Z","varianti":[{"dipendenze":0,"dimensione":@SZ1@,"esito":"ammessa","hash_codice":"@HC1@","id":"V01","punteggi":{"correttezza":10000,"incastro":8700,"prestazioni":9400,"stile":8600},"strategia":"stdlib-csv-loop","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":@SZ2@,"esito":"ammessa","hash_codice":"@HC2@","id":"V02","punteggi":{"correttezza":10000,"incastro":8400,"prestazioni":10000,"stile":8800},"strategia":"stdlib-counter-funzionale","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":@SZ3@,"esito":"scartata_test","hash_codice":"@HC3@","id":"V03","punteggi":{"correttezza":4000,"incastro":null,"prestazioni":null,"stile":null},"strategia":"split-manuale","test":{"esito":"fallito","passati":2,"totali":5}}]}'; $s1=$s1.Replace('@MC@',$mch).Replace('@VIN@',$vinh).Replace('@CTX@',$ctxh).Replace('@SEED@',$seed1).Replace('@SZ1@',"$sz1").Replace('@H1C@',$hc1); ...

Wait I used placeholder @HC1@ but earlier in same template I wrote "@HC1@"? No — careful collision with $hc1 variable name is fine, but placeholder @HC1@ replaced with $hc1. OK no collision. But note: I must replace ALL: @SZ1@,@HC1@,@SZ2@,@HC2@,@SZ3@,@HC3@.

$s1=$s1.Replace('@MC@',$mch).Replace('@VIN@',$vinh).Replace('@CTX@',$ctxh).Replace('@SEED@',$seed1).Replace('@SZ1@',"$sz1").Replace('@HC1@',$hc1).Replace('@SZ2@',"$sz2").Replace('@HC2@',$hc2).Replace('@SZ3@',"$sz3").Replace('@HC3@',$hc3); $h1=h (('0'*64)+$s1); $line1=$s1.Replace('"scelta"','"riga_hash":"'+$h1+'","scelta"'); $check1=h (('0'*64)+($line1 -replace '"riga_hash":"[0-9a-f]{64}",','')); 'MC_HASH='+$mch; 'VIN_HASH='+$vinh; 'CTX_HASH='+$ctxh; 'SEED1='+$seed1; 'SZ='+$sz1+','+$sz2+','+$sz3; 'HC1='+$hc1; 'HC2='+$hc2; 'HC3='+$hc3; 'H1='+$h1; 'CHECK1='+($check1 -eq $h1); 'LINE1='+$line1

That's command 1. Note `('0'*64)` string multiply works in PS? In PowerShell, '0'*64 → String instance multiplied by int is supported via .NET op? PS supports string * int? Yes: PowerShell supports multiplication of string by int ('a'*3 = 'aaa'). Good.

Then command 2 with $h1 literal pasted: compute mc2 etc., s2, h2, check2, line2; then s3, h3, check3, line3; print.

Command 2 details:

$enc=...; $sha=...; function h... (redefine); $h1='<paste>'; $mc2='{"autore":"L1","intento_id":"INT-0009","nome":"token_esadecimale","versione_mc":"mc-1"}'; $mch2=h $mc2; $vin2='{"vincoli":[{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-1","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"sicurezza","espressione":"solo_generatori_secrets","id":"VIN-2","origine":"umano","prova":"scansione AST","severita":"dura"}]}'; $vinh2=h $vin2; $ctx2='{"capacita":"bassa","grammatica":"tree-sitter-python-0.21","profilo_stile":"a2","sistema":"windows-11","toolchain":{"python":"3.12.4"},"wlm":"whylocallm-3b-q4"}'; $ctxh2=h $ctx2; $seed2=(h ("whycode/seed/v1|"+$mch2+"|"+$vinh2+"|"+$ctxh2+"|rules-1.0.0")).Substring(0,16); $a2=h 'whycode|COD|INT-0009|V01|uuid4'; $b2=h 'whycode|COD|INT-0009|V01r|secrets-token'; $s2='{"capacita":"bassa","catena":{"prev_hash":"@P2@"},"id":"CLP-20261017-0002","inputs":{"contesto_hash":"@X2@","intento_id":"INT-0009","mc_hash":"@M2@","regole_versione":"rules-1.0.0","vincoli_hash":"@V2@"},"motivo":{"criterio":"riparazione","dettaglio":"V01 falliva un caso: riparazione ciclo 1, V01r passa 4/4"},"scelta":"V01r","schema":"whycode.collasso/1","seed":"@S2@","stato":"riparato","ts":"2026-10-17T16:05:33Z","varianti":[{"dipendenze":0,"dimensione":214,"esito":"scartata_test","hash_codice":"@A2@","id":"V01","punteggi":{"correttezza":7500,"incastro":null,"prestazioni":null,"stile":null},"strategia":"uuid4","test":{"esito":"fallito","passati":3,"totali":4}},{"ciclo_riparazione":1,"dipendenze":0,"dimensione":226,"esito":"ammessa","hash_codice":"@B2@","id":"V01r","punteggi":{"correttezza":10000,"incastro":8900,"prestazioni":9800,"stile":9000},"strategia":"secrets-token","test":{"esito":"ok","passati":4,"totali":4}}]}'; $s2=$s2.Replace('@P2@',$h1).Replace('@X2@',$ctxh2).Replace('@M2@',$mch2).Replace('@V2@',$vinh2).Replace('@S2@',$seed2).Replace('@A2@',$a2).Replace('@B2@',$b2); $h2=h ($h1+$s2); $line2=$s2.Replace('"scelta"','"riga_hash":"'+$h2+'","scelta"'); $check2=h ($h1+($line2 -replace '"riga_hash":"[0-9a-f]{64}",','')); $mc3='{"autore":"L1","intento_id":"INT-0012","nome":"unisci_fogli_excel","versione_mc":"mc-1"}'; $mch3=h $mc3; $vin3='{"vincoli":[{"categoria":"dipendenze","espressione":"dipendenze_esterne == 0","id":"VIN-1","origine":"umano","prova":"elenco import della variante","severita":"dura"},{"categoria":"memoria","espressione":"memoria_picco <= 128 MB","id":"VIN-2","origine":"umano","prova":"misura in esecuzione","severita":"dura"}]}'; $vinh3=h $vin3; $ctxh3='<paste ctxh from cmd1>'; $seed3=(h ("whycode/seed/v1|"+$mch3+"|"+$vinh3+"|"+$ctxh3+"|rules-1.0.0")).Substring(0,16); $a3=h 'whycode|COD|INT-0012|V01|openpyxl'; $b3=h 'whycode|COD|INT-0012|V02|zipfile-xml-manuale'; $gc3=h 'whycode|COD|INT-0012|V03|zipfile-xml-pandas'; $s3='{"capacita":"media","catena":{"prev_hash":"@P3@"},"id":"CLP-20261017-0003","inputs":{"contesto_hash":"@X3@","intento_id":"INT-0012","mc_hash":"@M3@","regole_versione":"rules-1.0.0","vincoli_hash":"@V3@"},"motivo":{"consiglio":"fornire fixture reali o allentare VIN-2","criterio":"nessuno","dettaglio":"3 varianti generate, 0 ammesse; 2 cicli di riparazione esauriti; maestro non chiamato (solo locale)"},"scelta":null,"schema":"whycode.collasso/1","seed":"@S3@","stato":"fallito","ts":"2026-10-17T16:31:52Z","varianti":[{"dipendenze":1,"dimensione":301,"esito":"scartata_vincolo","hash_codice":"@A3@","id":"V01","punteggi":{"correttezza":null,"incastro":null,"prestazioni":null,"stile":null},"strategia":"openpyxl","test":{"esito":"non_eseguito","passati":0,"totali":3}},{"dipendenze":0,"dimensione":845,"esito":"scartata_test","hash_codice":"@B3@","id":"V02","punteggi":{"correttezza":3350,"incastro":null,"prestazioni":null,"stile":null},"strategia":"zipfile-xml-manuale","test":{"esito":"fallito","passati":1,"totali":3}},{"dipendenze":0,"dimensione":612,"esito":"scartata_test","hash_codice":"@C3G@","id":"V03","punteggi":{"correttezza":0,"incastro":null,"prestazioni":null,"stile":null},"strategia":"zipfile-xml-pandas","test":{"esito":"fallito","passati":0,"totali":3}}]}'; $s3=$s3.Replace('@P3@',$h2).Replace('@X3@',$ctxh3).Replace('@M3@',$mch3).Replace('@V3@',$vinh3).Replace('@S3@',$seed3).Replace('@A3@',$a3).Replace('@B3@',$b3).Replace('@C3G@',$gc3); $h3=h ($h2+$s3); $line3=$s3.Replace('"scelta":null','"riga_hash":"'+$h3+'","scelta":null'); $check3=h ($h2+($line3 -replace '"riga_hash":"[0-9a-f]{64}",','')); 'M2='+$mch2; 'V2='+$vinh2; 'X2='+$ctxh2; 'SEED2='+$seed2; 'M3='+$mch3; 'V3='+$vinh3; 'SEED3='+$seed3; 'H2='+$h2; 'CHECK2='+($check2 -eq $h2); 'LINE2='+$line2; 'H3='+$h3; 'CHECK3='+($check3 -eq $h3); 'LINE3='+$line3

Wait for $ctxh3 I'll paste the ctx hash from command 1 output (same ctx string as line1: reuse). Since I can't recompute the string without repeating it: I'll just embed the hash literal and also note INT-0012 uses same context doc. But better: recompute ctx hash in command 2 by repeating the ctx string? Simpler: embed literal. But then "seed3 = h(...|ctxh|...)" uses the literal, consistent with formula as if computed from same ctx document. Fine. Actually cleaner: in command 2, redefine the same $ctx3 string and compute. But that's more typing; literal is fine since it IS the hash of that ctx doc. OK.

Note in line3 test totals: 3, and V01 "non_eseguito" with passati 0 totali 3 — but wait, V01 was scartata_vincolo before running tests: totali 3 recorded anyway (the suite has 3 tests). Fine.

Also line2: totali 4.

Double-check line2 "scelta":"V01r" and the replace for riga_hash works ("scelta" appears once in template? also in motivo? no). OK.

Also careful: in line2 template I wrote motivo dettaglio containing ":" colon fine.

Also line3 motivo key order in template: I wrote consiglio, criterio, dettaglio. Good.

Now, after both commands, compose the doc with actual values, then write, then verify with PS: (Get-Content path).Count and Test-Path; also maybe Select-String for "—" (em dash) to assert absence: Select-String -Pattern ([char]0x2014) — do a quick check: $c=Get-Content -Raw path; $c.Contains([char]0x2014) should be False; also count lines: ($c -split "`n").Count vs (Get-Content).Count differs; just report (Get-Content | Measure).Lines... Get-Content strips newline; Measure-Object -Line gives count of lines; fine. Also check no "…". Minor. The user only asked existence + line count. I'll also check for em dash quickly as bonus? Keep command simple: Test-Path + line count. Maybe also em dash check (cheap, one command): "Select-String -Path ... -Pattern ([char]0x2014) | Measure-Object" — I'll include existence, lines, em-dash count in one command.

Now the big remaining task: compose the doc. Let me now actually write all the content. I'll write it directly in the write tool call, but let me plan critical exact strings:

Header: "# SPEC-03: Spazio quantico (Livello 2)"
"# SPEC-03 — Spazio quantico"? Em dash banned! Use "# SPEC-03 / Spazio quantico (Livello 2)". Or "# SPEC-03: Spazio quantico (Livello 2)". OK.

Now write the sections. I'll produce the text now in the final answer tool call. Let me be thorough but keep sentences short. I will count roughly as I go; I'll add enough subsections. Let me draft the content in full here (so the write call is just transcription):

---

# SPEC-03: Spazio quantico (Livello 2)

Blocco meta (righe numerate? no):

- Progetto: WhyCode
- Documento: specifica del Livello 2 (Spazio quantico)
- File: docs/SPEC-03-QUANTICO.md
- Versione: 1.0
- Data: 17/10/2026
- Stato: completa, pronta per l'implementazione (Fase 3 della roadmap)
- Fonte della visione: PROGETTO.md, parole di Whyed (14/10/2026 e 17/10/2026)
- Frase guida di Whyed: "una specie di codice quantico che lavora in reverse engineering al momento per trovare sempre la composizione giusta e continua di qualsiasi codice in maniera deterministica ma appunto quantistica"
- Regola di scrittura: italiano semplice, frasi corte, niente trattini lunghi, accenti resi con apostrofo come nel PROGETTO (esempio: "e'", "perche'", "qualita'")

## 0. Scopo, confini e interfacce

0.1 A cosa serve questo documento (implementabile da solo)
0.2 Cosa non copre (Livello 1 comprensione, Livello 3 sintesi, Livello 4 ottimizzazione)
0.3 Interfacce (schema ASCII)
0.4 Convenzioni (forma canonica, hash, JSONL, unita' di misura)

Then sections 1..10 + appendices.

Let me write each section content now (this is the actual document; I'll write it in the write call). Given the effort, I'll now produce the final text. I need to reach 400+ lines; my draft below is long, fine.

Important: the registry lines must be exact copies from PS output. I can't know them yet; so I MUST run the PS commands BEFORE the write call. Hence sequence: cmd1 → cmd2 → write (embedding outputs) → verify.

Let me now finalize and send cmd1 + glob (parallel). Then cmd2. Then compose+write. Then verify + summary.

For the write content, line counting: I'll aim for ~720 lines. I'll check after.

Also: avoid "—" everywhere. Use ":" or "(". Fine.

One more consideration on the em-dash check: my content will contain hyphens "-" in JSON charsets etc, fine.

Let me also decide section 2 content specifics (generation):
- Il generatore (chi genera): il motore WLM (o regole pure). L2 non genera: definisce il contratto.
- Assi di diversita': strategia, struttura dati, libreria, gestione errori, stile, layout del codice.
- Pipeline: prompt contratto (intento+contesto+assi), campionamento seedato, dedup, diversita' forzata, scheda tecnica minima, salvataggio magazzino.
- Seed: formula seed_gen(i). Temperature table. top_p 0.95, max_tokens per classe.
- Deduplicazione: hash del codice normalizzato (token stream) e hash AST; duplicati scartati.
- Diversita' forzata: Jaccard <= 0.85 sul multiset di token (o nodi AST); minimo strategie distinte max(2, ceil(N/3)); 3 tentativi, poi flag.
- Budget: tabella classi; quando 3, quando 30 (liste).
- Cosa NON fare: 300 varianti "tanto il PC e' veloce"; generare senza registrare seed e parametri.

Section 3 specifics: format + evaluator + table + hard/soft + conflicts + normalization & hash of constraints + examples.

Section 4 specifics: signature, stage separation (generazione/collasso/misura), purity rules, quantization, criteria, tie-breaks, examples, failure handling, near-tie flag, override umano.

Section 5: path, schema, fields table, canonical rules, chain, 3 lines, python checker, anti-tamper notes + limits, rotation/append-only.

Section 6: replay exact vs recompute; determinism test protocol & tool; audit; diff; ripeti; sample outputs.

Section 7: as planned with quotes and "Detto/Vale" table + explicit "cosa NON e' quantistico" + why words are kept.

Section 8: explosion numbers, sampling strategy (stratified + successive halving), budgets config JSON example, degradation ladder table, reuse cache, never-block policy.

Section 9: full trace with the 3 code blocks, tests, tabelle, arithmetic, collapse, registry refs, grat details. Show MC/VIN/CTX JSONs verbatim and hashes from PS. Show seed derivation with real hex.

Section 10: fixed decisions table, open decisions list (10), scrapped alternatives (7).

Appendices A (formulas), B (glossary), C (references).

Line estimate: sections 0-10 + appendices easily 700+.

Now, compose answers to risky wording: "quantistico" must be respectful but rigorous. Good.

Let me run tool calls now. First message: [bash cmd1, glob docs]. Actually also need the docs directory listing: use glob pattern "E:\Dev\WhyCode\docs\*". Let me also read PIANO-IMPLEMENTAZIONE? Skip.

After cmd1 returns, run cmd2 (needs h1). Then write. Then verify.

Let me carefully produce cmd1 text now — final check of balanced quotes/brackets. I'll write it in the tool call. One risk: PS function h defined, then calling `h $mc` — but also `h ("...")`. fine.

Also note: `$sz1=$enc.GetBytes($c1).Length` — c1 is string. good.

Also careful: `'SZ='+$sz1+','+$sz2+','+$sz3` → "SZ=742,687,377" etc.

OK go. Also the glob in parallel.

After output, I'll double check any obvious anomaly (e.g., h returning weird) then proceed.

Also: I realize I should double-check PS string `'0'*64` inside `(('0'*64)+$s1)`: yes.

And `$s1.Replace('@MC@',$mch)`: all placeholders replaced; verify none left by checking no '@' remains in $line1? Add small check: 'PLACEHOLDER_LEFT='+($line1.Contains('@')). Cheap. Add it.

Now cmd2 similar check.

Let me go.

Actually one more: the write tool requires that if file exists, must have read it first. The file does NOT exist (user verified), so write is fine. But wait: write tool docs say "If this is an existing file, you MUST use the Read tool first". It doesn't exist → OK.

Also the user says: "scrivi SOLO il file ... Non toccare nessun altro file" — the bash commands don't write files. Good.

Let me also prepare for the possibility that the docs folder listing shows SPEC filenames like "SPEC-02-....md" — irrelevant.

Execute.

Final answer summary ≤6 lines at the end (in Italian, concise).

Now, one more re-examination of a subtle correctness issue in the canonical chain given my PS implementation: h = sha256 over UTF8 of (prev + canonical). In cmd1, `$h1 = h (('0'*64)+$s1)`. Note `-join ''` inside h concatenates hex bytes. ComputeHash input is UTF8 bytes of the concatenated string. In the doc's Python checker: `hashlib.sha256((prev + canonica).encode("utf-8"))` same. 

But CRITICAL: my code strings $c1 use `-join "`n"` (LF). The doc code blocks will contain LF line endings if the write tool writes LF. The written file: I control content; my content string in the write call will have \n newlines (JSON-encoded as \n in the tool call). So file gets LF. Good: sizes/hashes computed over LF match "normalizzazione LF" stated in doc. 

But hmm, does the write tool on Windows convert \n to \r\n? Unlikely; it writes content as-is (node fs.writeFileSync with the string). If it did convert, only the CODE hashes would be affected (claimed byte sizes / code hashes), not the registry chain (registry canonical strings have no newlines). Acceptable risk; I'll state in doc that hash_codice uses LF normalization so readers verify with LF. Fine.

Registry lines in the doc: they're single-line JSON; file's own newline after each line doesn't matter for chain. Good.

One thing in the checker snippet: reading file and rstrip("\n") then json.loads; if file had \r\n, rstrip("\n") leaves \r → json.loads tolerates trailing \r? json.loads with trailing whitespace incl \r is fine (whitespace OK). And canonica re-serialized from parsed dict is unaffected. Actually also fine.

OK run now.

One more thought: the user message earlier (my previous turn) — I had already displayed a bunch of"thinking" but the conversation shows my previous assistant turn apparently produced no tool calls visible? The conversation shows my previous turn ended with thinking text only (the message got cut). Now the user says file wasn't written. So proceed now properly.

Also I should double check the claim in docs folder naming: they said PIANO-IMPLEMENTAZIONE, SPEC-02, SPEC-04, SPEC-05, SPEC-07 exist. Good, file SPEC-03-QUANTICO.md is new.

Go: batch [bash cmd1, glob docs].

Then cmd2 with h1 embedded.

Then compose the entire document. This is the heavy lift; let me make sure I include everything and keep formatting consistent. I'll write it in the write tool call directly now (after cmd2).

Let me pre-compose the document skeleton with placeholders for hash values (I'll fill after cmd outputs):

Hashes needed in doc:
- MC_HASH (line1 mc)
- VIN_HASH
- CTX_HASH
- SEED1
- HC1, HC2, HC3 (code hashes)
- SZ1, SZ2, SZ3 (byte sizes)
- H1, H2, H3 (line hashes) (embedded in lines anyway)
- LINE1, LINE2, LINE3 (full)
- SEED2, SEED3 (for narrative maybe; not necessary to show; может показать in section 9? They're for other examples; skip showing except in lines themselves).
- M2/V2/X2/SEED2, M3/V3/SEED3: only inside line2/3.

In section 9, show: MC JSON block; "mc_hash (sha256): ..."; VIN JSON block; "vincoli_hash: ..."; CTX JSON block; "contesto_hash: ..."; "seed: ..." (SEED1); then variants codes with sizes and hash_codice each; tests; outcomes; bench; scores with quantization math; ranking; outcome; then "riga di registro: LINE1 (vedi sezione 5)" and a readable table of the line.

Nice.

Let me now execute.

Wait, also: I want in appendix A the exact string derivations, e.g.:

seed = primi 16 caratteri di sha256("whycode/seed/v1|" + h_MC + "|" + h_V + "|" + h_X + "|" + R)

And catena formula. And generation seed formula. Also "quantizza" definition. OK.

Also, note consistency: sec 5 says prev of first line = 64 zeri; sec 9 line1 prev = 64 zeri. Good.

Final check on line1's "inputs.intento_id": "INT-0007" and MC.intento_id "INT-0007" consistent. Good.

Execute cmd1 + glob now.


[17/10 02:12:57] Two problems:
1. `h` function name collides with PowerShell alias `h` = Get-History! `Get-History` alias `h` takes precedence over my function? Actually functions should take precedence over aliases... In PowerShell, alias > function > cmdlet in precedence? No: the order is Alias > Function > Cmdlet > External. Actually precedence: Aliases take highest precedence. `h` is an alias for Get-History. So my `function h` was shadowed by alias `h`. That's why calls `h $mc` invoked Get-History with parameter Id. I need to remove the alias or name the function differently, e.g. `function sha256hex([string]$t){...}`. Or `Remove-Item alias:h` first. Simplest: name function `geth` or `hs`. Let me rename to `qh` (quantum hash, ha). Or `Remove-Item Alias:h -ErrorAction SilentlyContinue` then function h... but aliases still resolve before functions only if alias exists; removing it makes function reachable. I'll rename to `fh` to be safe... Use `function hh`. Any name not aliased. `hh` not an alias. OK.

2. glob returned "No files found" for E:\Dev\WhyCode\docs\* — weird, previous read of the dir showed empty entries... The tool earlier read the directory and showed empty. But the user says the folder contains PIANO-IMPLEMENTAZIONE, SPEC-02... Maybe the glob pattern with backslashes fails; earlier my glob for E:\Dev\WhyCode\**\* also returned no files even though PROGETTO.md exists. So glob on this setup seems broken for E: paths? Whatever: the read tool worked for directory. Not important. I can read the directory again with read tool later if needed. Skip.

Also sizes: SZ1=667, SZ2=613, SZ3=612. Wait SZ3 = 612? V03 code is short; hmm 612 seems high. Let me see: c3 lines: 24 lines. Actually the output shows dimensione 612 for V03 in the template — that's placeholder replaced with 612. V03 ends at 'main()' plus earlier; count: the code is about 612 bytes? Let me sanity check: V03 has ~24 lines averaging ~26 chars = ~620. Plausible. And SZ2=613 for V02 (~26 lines x 24 = 620). Plausible. SZ1=667. OK wait, but in the output above, "dimensione":667/613/612 appeared (placeholders replaced correctly). Good.

But all hash values are empty because function h was shadowed, so $mch etc are empty strings and 'h' calls failed (Get-History errors), so $h1 empty, LINE1 has empty hashes but structurally fine. I need to rerun with renamed function.

Also note: `$check1` returned True because both sides computed with the broken h (empty?). Whatever, rerun properly.

Also I noticed the error message said "Get-History ... In riga:1 car:526 + ... $mch=h $mc" — yes, alias h.

Fix: use function name `qh`. Also avoid `Remove-Item alias:h` (that changes session only, fine, but renaming is cleaner).

Rerun cmd1 with `qh`. Also the alias issue may affect other single-letter names? I used none else.

Also add check for no leftover '@'.

Let me also double check: SZ values from broken run are VALID (sizes don't depend on hashes). SZ1=667, SZ2=613, SZ3=612. The code strings were built correctly. Keep these expected values; rerun will produce same.

Rerun cmd1 now with qh. Then cmd2 with qh.

Also glob failed; use read tool on docs dir again later? Not needed really. But maybe verify directory contents to be safe before writing (the write tool will create the file anyway; if directory exists, fine). The user said folder contains files; earlier read showed empty entries... Possibly the read tool output was stale/odd. Let me re-read the directory to be sure before writing (cheap, parallel with cmd1 rerun).


[17/10 02:13:12] Command 1 worked perfectly. Values:
- MC_HASH=[CHIAVE RIMOSSA]
- VIN_HASH=[CHIAVE RIMOSSA]
- CTX_HASH=[CHIAVE RIMOSSA]
- SEED1=15082737c28bbf5b
- SZ1=667, SZ2=613, SZ3=612
- HC1=[CHIAVE RIMOSSA]
- HC2=[CHIAVE RIMOSSA]
- HC3=[CHIAVE RIMOSSA]
- H1=[CHIAVE RIMOSSA]
- LINE1=<long, with riga_hash inserted>

The docs directory now shows the 5 files (the earlier read showed empty, odd, but now correct). Good.

Now command 2 for lines 2 and 3, embedding $h1 literal = [CHIAVE RIMOSSA], and CTX_HASH literal for line 3 = [CHIAVE RIMOSSA].

Command 2 (with qh function, h1 hardcoded):

$enc=...; $sha=...; function qh...; $h1='03ca...'; $mc2=...; $mch2=qh $mc2; $vin2=...; $vinh2=qh $vin2; $ctx2=...; $ctxh2=qh $ctx2; $seed2=(qh ("whycode/seed/v1|"+$mch2+"|"+$vinh2+"|"+$ctxh2+"|rules-1.0.0")).Substring(0,16); $a2=qh 'whycode|COD|INT-0009|V01|uuid4'; $b2=qh 'whycode|COD|INT-0009|V01r|secrets-token'; $s2='...'; replace; $h2=qh ($h1+$s2); $line2=...; $check2...
Then $mc3, etc. $ctxh3='8741...' literal; $seed3=(qh (...)).Substring(0,16); $a3=$qh '...'; etc.

Note: careful with $vin2 JSON and $vin3 JSON — apostrophes none. Good.

Also, I realize in line3 I reference "strategia":"zipfile-xml-pandas" with dipendenze 0 — fine.

Let me also double check the h1 passthrough: line2 prev_hash must be H1 = 03ca4e48... yes.

Run command 2 now. Then write the document.

One more double check on line1 output: "seed":"15082737c28bbf5b" — 16 hex chars. Good. And "SCHEMA" etc fine. CHECK1_OK=True and no placeholders left.

Now, while writing doc: I need the exact LINE1 string. I have it in the tool output above. I'll copy it exactly into the document (one line). I'll also embed in the doc the values for MC/VIN/CTX hashes and SEED1, HC1..3, sizes.

Let me now run command 2.


[17/10 02:13:27] All three lines built and verified. Now I write the document. Before writing, let me quickly peek at SPEC-02's style to keep consistency (headings, meta block). Let me read the first ~60 lines of SPEC-02-COMPRENSIONE.md. That's a quick read and improves consistency. Then write.

Actually, time pressure: the user wants it NOW. One quick read is fine and cheap. Let me do it.


[17/10 02:13:30] Style confirmed: `# SPEC-02: Comprensione (Livello 1 di WhyCode)`, "Stato: ...", "Prerequisito: ...", "Documenti collegati: ...", then sections with `---` separators, numbered subsections, tables. I'll mirror this style for SPEC-03.

Now, compose and write the full document. Target > 400 lines, aim ~750. Let me write it now. I'll incorporate all computed values.

Key content values to include:
- MC JSON (canonical), MC_HASH=[CHIAVE RIMOSSA]
- VIN JSON, VIN_HASH=[CHIAVE RIMOSSA]
- CTX JSON, CTX_HASH=[CHIAVE RIMOSSA]
- SEED1=15082737c28bbf5b
- sizes 667/613/612; HC1..3
- LINE1, LINE2, LINE3 (exact copies)
- H1=03ca..., H2=8a3e..., H3=b4f3...

Line 2/3 extra values: M2, V2, X2, SEED2; M3, V3, SEED3 (not necessarily all in doc; maybe show in a small table for line2/line3? The user only required 3 example lines; I'll keep extra explanation minimal).

Also mention docs naming conventions: "Documenti collegati: SPEC-02 (comprensione), SPEC-04 (sintesi e incrosto, generatore delle varianti), SPEC-05 (ottimizzazione), SPEC-07 (motore WhyLocalLM), PIANO-IMPLEMENTAZIONE."

Wait: SPEC-04 is "SINTESI-INCROSTO" per filename. So generation of variants is L3/SPEC-04's job; my section 2 defines the contract. Good cross-refs.

Now write. I must be careful about:
- No em dash (—), no en dash (–). Use ":" and parentheses.
- No emoji.
- Italian, simple, short sentences. Apostrophe accents (e', perche').
- Min 400 lines. I'll aim high.

Let me draft the full document text now carefully. I'll structure:

# SPEC-03: Spazio quantico (Livello 2 di WhyCode)

Stato: bozza completa del 17/10/2026.
Prerequisito: PROGETTO.md (sezione 4, Livello 2).
Documenti collegati: SPEC-02 (comprensione), SPEC-04 (sintesi e incrosto, genera le varianti), SPEC-05 (ottimizzazione, misura), SPEC-07 (motore WhyLocalLM), PIANO-IMPLEMENTAZIONE.md, registro dei collassi (stile WhyObliter).

Frase guida di Whyed: "..."
Regola di lettura ecc.

---

## 0. Scopo, confini, interfacce
### 0.1 Scopo
### 0.2 Non scopo
### 0.3 Interfacce (diagramma)
### 0.4 Convenzioni (forma canonica, hash, JSONL, accenti)

## 1. Definizioni formali
D1 Intento, D2 Spazio delle realizzazioni, D3 Variante, D4 Vincolo, D5 Potenziale, D6 Collasso, D7 Contesto, D8 Capacita, D9 Scheda tecnica, D10 Evento di registro.
Each: definizione + esempio.

## 2. Generazione delle varianti
### 2.1 Chi genera
### 2.2 Assi di diversita'
### 2.3 Campionamento con seed fisso
### 2.4 Temperatura
### 2.5 Diversita' forzata e deduplicazione
### 2.6 Budget di varianti per contesto (quando 3, quando 30)
### 2.7 Cosa si registra della generazione

## 3. Vincoli
### 3.1 Formato
### 3.2 Le sette categorie (tabella)
### 3.3 Come ogni categoria filtra (hard vs soft)
### 3.4 Valutatore deterministico (primitive)
### 3.5 Conflitti e archi vuoti

## 4. Il collasso deterministico
### 4.1 I tre stadi e la purezza
### 4.2 Firma e input esatti
### 4.3 Punteggi e quantizzazione
### 4.4 Ordine dei criteri
### 4.5 Regole di pareggio
### 4.6 Esempi numerati
### 4.7 Nessuna variante passa
### 4.8 Scarto stretto e override umano

## 5. Registro dei collassi
### 5.1 File e formato
### 5.2 Campi
### 5.3 Forma canonica e catena di hash
### 5.4 Esempio completo (3 righe)
### 5.5 Verifica a mano
### 5.6 Limiti della catena

## 6. Replay e verifica
### 6.1 Cosa si puo' riprodurre
### 6.2 Gli strumenti (replay, diff, audit, test-determinismo, ripeti)
### 6.3 Test di determinismo (100 ripetizioni)
### 6.4 Limiti onesti del replay generativo

## 7. Perche' quantistico e perche' deterministico
### 7.1 Il quanto: lo spazio delle possibilita'
### 7.2 Il deterministico: il collasso registrato
### 7.3 Analogie corrette
### 7.4 Cosa NON e' quantistico
### 7.5 Tabella "detto / vale"

## 8. Costi e controllo dello spazio
### 8.1 Il rischio esplosione (numeri)
### 8.2 Quando NON esplorare
### 8.3 Campionamento intelligente
### 8.4 Budget (tempo, token, memoria)
### 8.5 Degradazione con grazia (tabular)
### 8.6 Riuso (la memoria che rende piu' forti)

## 9. Esempio completo tracciato
### 9.1 Intento
### 9.2 Modello di Comprensione e hash
### 9.3 Vincoli e hash
### 9.4 Contesto e seed
### 9.5 Varianti generate (3 codici)
### 9.6 Test ed esiti
### 9.7 Benchmark
### 9.8 Punteggi e quantizzazione
### 9.9 Classifica e scelta
### 9.10 Riga di registro

## 10. Decisioni aperte e alternative scartate
### 10.1 Decisioni fissate
### 10.2 Decisioni aperte
### 10.3 Alternative scartate

## Appendice A: formule (forma canonica, hash, seed, catena, quantizzazione)
## Appendice B: glossario
## Appendice C: riferimenti

Let me now write all content. I'll be generous. Also include ASCII diagram in 0.3.

Important consistency items:
- Test count for line2: 4 tests; line3: 3 tests.
- Quantization examples: 9417 -> 9400; 3333 -> 3350; 7500 exact; 4000 exact.
- Budget table: 3/5/7/15/30.
- Timeouts: 60 s frame, 300 s default, 3600 s notturno.
- Tokens: default 8000, max 40000.
- Diversity: Jaccard <= 0.85, strategies >= max(2, ceil(N/3)), 3 attempts, temp +0.1.
- Repair: 3 cycles x 5 = 15 max.
- Tie-breaks: (1) fewer external deps, (2) smaller UTF-8 size, (3) more historical successes of strategy in memory, (4) smaller id lexicographic.
- Near-tie threshold: 100 points.
- Degradation table: piena 24+, media 12-24, bassa 6-12, minima <6.
- Chain: h_riga(n) = sha256(h_riga(n-1) + forma_canonica(evento senza riga_hash)), h_riga(0) = 64 zeri.
- Seed: primi 16 hex di sha256("whycode/seed/v1|" + h_MC + "|" + h_V + "|" + h_X + "|" + R).
- Gen seed: primi 16 hex di sha256("whycode/gen/v1|" + seed + "|" + i).
- CRC? none.

For the Python checker in 5.5, use json.dumps(evento, sort_keys=True, separators=(",", ":"), ensure_ascii=False). Note that if I later verify with it... can't run python maybe; but PS check already confirmed equality of the string operations. Wait — my PS check verified that removing `"riga_hash":"<64hex>",` yields the exact string I hashed. The Python snippet does json round-trip; to be safe about exact equality, the canonical string must equal json.dumps output. Evidence: keys sorted; no spaces; null/integers; strings ASCII with no escapes needed. One caveat: in motivo dettaglio I have ":" and ";" and "/" and "," inside string values — Python won't escape them. Good. Another: "5/5" fine.

Actually let me be extra careful about one thing: json.dumps with ensure_ascii=False writes UTF-8; ASCII text identical. And bool? none. Ints fine. So the snippet is correct.

I'll also add a note: "se il confronto fallisce alla prima riga, controllare di aver copiato la riga intera senza spazi iniziali o finali".

Now, one more requirement from original instructions: "Il tuo documento e' la specifica del Livello 2 (Spazio quantico)." and "Minimo 400 righe". Also "Struttura obbligatoria (puoi aggiungere sotto-sezioni, non togliere sezioni)". I'm covering all 10 sections.

Also "Fino a 3 ricerche web" — skipped, fine (optional).

Now let me also make sure the document mentions PROGETTO.md exact quote and "Il 'quanto' e' lo spazio delle possibilita'. Il 'deterministico' e' il collasso registrato." (from PROGETTO.md line 106). Yes in section 7.

Let me now carefully write the whole file. I'll write it in one write call. Length: I'll compose ~780 lines. Let me write efficiently but completely.

Regarding the JSONL example lines in the doc: I must copy them EXACTLY from tool outputs. Long lines. Copy carefully:

LINE1:
{"capacita":"media","catena":{"prev_hash":"[CHIAVE RIMOSSA]"},"id":"CLP-20261017-0001","inputs":{"contesto_hash":"[CHIAVE RIMOSSA]","intento_id":"INT-0007","mc_hash":"[CHIAVE RIMOSSA]","regole_versione":"rules-1.0.0","vincoli_hash":"[CHIAVE RIMOSSA]"},"motivo":{"criterio":"incastro","dettaglio":"correttezza pari 5/5; incastro 8700 contro 8400, scarto 300 punti"},"riga_hash":"[CHIAVE RIMOSSA]","scelta":"V01","schema":"whycode.collasso/1","seed":"15082737c28bbf5b","stato":"collassato","ts":"2026-10-17T15:42:07Z","varianti":[{"dipendenze":0,"dimensione":667,"esito":"ammessa","hash_codice":"[CHIAVE RIMOSSA]","id":"V01","punteggi":{"correttezza":10000,"incastro":8700,"prestazioni":9400,"stile":8600},"strategia":"stdlib-csv-loop","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":613,"esito":"ammessa","hash_codice":"[CHIAVE RIMOSSA]","id":"V02","punteggi":{"correttezza":10000,"incastro":8400,"prestazioni":10000,"stile":8800},"strategia":"stdlib-counter-funzionale","test":{"esito":"ok","passati":5,"totali":5}},{"dipendenze":0,"dimensione":612,"esito":"scartata_test","hash_codice":"[CHIAVE RIMOSSA]","id":"V03","punteggi":{"correttezza":4000,"incastro":null,"prestazioni":null,"stile":null},"strategia":"split-manuale","test":{"esito":"fallito","passati":2,"totali":5}}]}

LINE2:
{"capacita":"bassa","catena":{"prev_hash":"[CHIAVE RIMOSSA]"},"id":"CLP-20261017-0002","inputs":{"contesto_hash":"[CHIAVE RIMOSSA]","intento_id":"INT-0009","mc_hash":"[CHIAVE RIMOSSA]","regole_versione":"rules-1.0.0","vincoli_hash":"[CHIAVE RIMOSSA]"},"motivo":{"criterio":"riparazione","dettaglio":"V01 falliva un caso: riparazione ciclo 1, V01r passa 4/4"},"riga_hash":"[CHIAVE RIMOSSA]","scelta":"V01r","schema":"whycode.collasso/1","seed":"fe06fece57ce5ed5","stato":"riparato","ts":"2026-10-17T16:05:33Z","varianti":[{"dipendenze":0,"dimensione":214,"esito":"scartata_test","hash_codice":"[CHIAVE RIMOSSA]","id":"V01","punteggi":{"correttezza":7500,"incastro":null,"prestazioni":null,"stile":null},"strategia":"uuid4","test":{"esito":"fallito","passati":3,"totali":4}},{"ciclo_riparazione":1,"dipendenze":0,"dimensione":226,"esito":"ammessa","hash_codice":"[CHIAVE RIMOSSA]","id":"V01r","punteggi":{"correttezza":10000,"incastro":8900,"prestazioni":9800,"stile":9000},"strategia":"secrets-token","test":{"esito":"ok","passati":4,"totali":4}}]}

LINE3:
{"capacita":"media","catena":{"prev_hash":"[CHIAVE RIMOSSA]"},"id":"CLP-20261017-0003","inputs":{"contesto_hash":"[CHIAVE RIMOSSA]","intento_id":"INT-0012","mc_hash":"[CHIAVE RIMOSSA]","regole_versione":"rules-1.0.0","vincoli_hash":"[CHIAVE RIMOSSA]"},"motivo":{"consiglio":"fornire fixture reali o allentare VIN-2","criterio":"nessuno","dettaglio":"3 varianti generate, 0 ammesse; 2 cicli di riparazione esauriti; maestro non chiamato (solo locale)"},"riga_hash":"[CHIAVE RIMOSSA]","scelta":null,"schema":"whycode.collasso/1","seed":"3b14a664898c786d","stato":"fallito","ts":"2026-10-17T16:31:52Z","varianti":[{"dipendenze":1,"dimensione":301,"esito":"scartata_vincolo","hash_codice":"[CHIAVE RIMOSSA]","id":"V01","punteggi":{"correttezza":null,"incastro":null,"prestazioni":null,"stile":null},"strategia":"openpyxl","test":{"esito":"non_eseguito","passati":0,"totali":3}},{"dipendenze":0,"dimensione":845,"esito":"scartata_test","hash_codice":"[CHIAVE RIMOSSA]","id":"V02","punteggi":{"correttezza":3350,"incastro":null,"prestazioni":null,"stile":null},"strategia":"zipfile-xml-manuale","test":{"esito":"fallito","passati":1,"totali":3}},{"dipendenze":0,"dimensione":612,"esito":"scartata_test","hash_codice":"[CHIAVE RIMOSSA]","id":"V03","punteggi":{"correttezza":0,"incastro":null,"prestazioni":null,"stile":null},"strategia":"zipfile-xml-pandas","test":{"esito":"fallito","passati":0,"totali":3}}]}

Good. Now write the doc. I'll compose it fully. Let me go section by section, writing compact but complete prose. I'll try to keep ≥ 700 lines total; with all these lists and code blocks it should come naturally. I'll count roughly: header+0: 60; 1: 100; 2: 90; 3: 80; 4: 110; 5: 90; 6: 75; 7: 70; 8: 80; 9: 160; 10: 60; appendices: 50. Total ~1025? Might be more than needed; fine.

Let me write. (Writing the whole content now in the write call.)

A few word choices to avoid typewriter issues: apostrophes: use straight ' (as PROGETTO does). In markdown, fine.

Also — the code blocks in section 9 must match exactly the PS strings (LF joined, no trailing spaces). I'll copy them exactly as intended:

V01 block (27 lines):
import csv
import sys
(empty)
(empty)
def conta_non_vuoti(percorso: str) -> dict[str, int]:
    conteggi: dict[str, int] = {}
    with open(percorso, newline="", encoding="utf-8-sig") as f:
        lettore = csv.reader(f)
        intestazioni = next(lettore, [])
        for nome in intestazioni:
            conteggi[nome] = 0
        for riga in lettore:
            for i, cella in enumerate(riga):
                if i < len(intestazioni) and cella.strip():
                    conteggi[intestazioni[i]] += 1
    return conteggi
(empty)
(empty)
def main() -> None:
    for nome, n in conta_non_vuoti(sys.argv[1]).items():
        print(f"{nome}: {n}")
(empty)
(empty)
if __name__ == "__main__":
    main()
(last line without trailing newline; size 667)

Check: PS -join used "`n" i.e. single \n between lines, no trailing newline. In the doc code block, when someone copies lines to a file they'd probably add a trailing newline (668 bytes with trailing LF). I'll note normalization: "fine riga LF, nessun newline finale, nessuno spazio in coda" to make hash reproducible. Good.

Empty lines inside code block: markdown code blocks preserve them. Fine.

Now write the file. Also in section 9, mention "questi tre blocchi sono esattamente le stringhe su cui e' calcolato hash_codice (normalizzazione LF, senza newline finale)".

Also in section 5, after the 3 lines: the Python verifier with comment that first prev is 64 zeros.

Also appendix A formulas.

Also section 2: mention prompt contract and that generation belongs to SPEC-04, L2 owns the contract, gates and registry.

Also PROGETTO.md says L2 includes variants; fine, cross-ref.

One more: define "potenziale" also with numeric example: P(V01) = (10000, 8700, 9400, 8600). Yes.

Definition examples for each D1..D10, short.

Now writing the write call. Also I must ensure the final file has no "—" char. I'll avoid typing any. Also avoid "…". Use "...".

Also the summary at the end (max 6 lines) in Italian.

Let me also plan the "0.4 Convenzioni": 
- Forma canonica: JSON, chiavi ordinate, separatori ":" e ",", niente spazi, testo ASCII, numeri interi.
- Hash: SHA-256, esadecimale minuscolo, 64 caratteri.
- ID: CLP-YYYYMMDD-NNNN (registro collassi), INT-NNNN (intenti).
- JSONL: una riga per evento, riga = JSON compatto.
- Unita': ms per tempi, byte per dimensioni, punti interi 0..10000 per punteggi.
- Accenti: apostrofo al posto dell'accento (stile PROGETTO.md).
- I percorsi predefiniti: E:\Dev\WhyCode\registro\collassi.jsonl, E:\Dev\WhyCode\magazzino\... etc.

Paths in markdown: use backslashes in code ticks. OK.

Diagram in 0.3:

    SPEC-02 (Livello 1)
      Modello di Comprensione (JSON canonico)
            |
            v
    +---------------------------------------------+
    |  SPEC-03: Livello 2, spazio quantico        |
    |                                             |
    |  INTENTO + VINCOLI + CONTESTO               |
    |            |                                |
    |            v                                |
    |  GENERAZIONE (SPEC-04) --> N varianti ---+  |
    |                                          |  |
    |  FILTRO VINCOLI --> ammesse              |  |
    |            |                             |  |
    |  TEST + BENCH (SPEC-05) --> schede ------+  |
    |            |                                |
    |            v                                |
    |  COLLASSO K (funzione pura) --> scelta      |
    |            |                                |
    |            v                                |
    |  REGISTRO (JSONL con catena di hash)        |
    +---------------------------------------------+
            |
            v
    Codice finale (a SPEC-05 per l'ottimizzazione, al repo ospite per l'uso)

Fine.

Section 4 "seed dal registro": explain: the seed is derived from input hashes; the registry stores it; replay reads it from the registry (or re-derives and compares).

Also section 4 examples numbered 4.6.1, 4.6.2, 4.6.3 as requested "Esempi numerati".

Section 4.7: "Cosa succede se nessuna variante passa i test": clause list + note that the registry still records (line 3 example in section 5).

Section 5.4: "Esempio completo di 3 righe di registro" → the three JSONL lines; describe each: 0001 collassato, 0002 riparato, 0003 fallito. Note timestamps, chain values.

Section 5.5: manual verification snippet (Python) + expected output lines:
CLP-20261017-0001 OK
CLP-20261017-0002 OK
CLP-20261017-0003 OK

Section 6.2 tools with sample outputs.

Section 8.1 numbers for explosion. Let me craft: assi tipici per l'intento CSV: 7 strategie x 3 modi di leggere il file x 2 gestioni errore x 2 stili = 84 combinazioni "sensate"; ma il generatore produce testo libero, quindi lo spazio reale e' molto piu' grande (migliaia). Enumerare tutto: 84 x (generazione 15 s + test 1 s) = 22 minuti solo per il caso piccolo. Su intenti grandi: ore. Numbers plausible.

Section 8.3: stratified + successive halving: N0=7 -> test (1 s ciascuno) -> top 3 -> bench -> 1. Costo 7x15+... ≈ 2-3 min. Use token math: 7 x 500 = 3500 tokens; 30 tok/s -> ~2 min.

Section 8.4 budget config example JSON:
{"tempo_s":300,"token_uscite":8000,"memoria_mb":4096,"varianti_max":15,"riparazioni_max":3}
Something like that; and env ladders.

Section 8.5 degradation table:
| Modalita' | RAM libera | Varianti | Motore | Bench | Valore nel contesto |
| piena | >= 24 GB | 15-30 | WhyLocalLM grande | completo | "piena" |
| media | 12-24 GB | 7 | WhyLocalLM medio q4 | migliori 2 | "media" |
| bassa | 6-12 GB | 3-5 | WhyLocalLM piccolo | spento | "bassa" |
| minima | < 6 GB | 1-3 | regole pure, senza modello | spento | "minima" |
Note: capacita' entra nell'hash del contesto: due collassi con capacita' diversa sono input diversi, e il diff lo spiega.

Section 8.6: riuso: chiave (mc_hash, vincoli_hash, contesto_hash, regole_versione) hit -> ri-test rapido (solo test, secondi) -> riuso scelta, registrato come stato "riusato" (nuovo evento, stessa scelta). Numbers: da ~8000 token a 0 token; "ogni volta piu' resistente" measured.

Section 9: all details. Let me also include the intent definition in prose + table of tests:
| Test | Cosa verifica | V01 | V02 | V03 |
| T1 | file semplice 3x3 | ok | ok | ok |
| T2 | file vuoto, 0 byte | ok | ok | fallito (IndexError) |
| T3 | campi vuoti sparsi | ok | ok | ok |
| T4 | campo con virgola tra virgolette | ok | ok | fallito |
| T5 | BOM e fine riga Windows | ok | ok | fallito |
| Esito | | 5/5 | 5/5 | 2/5 |

Fit scoring: incastro breakdown: table:
| Voce | Peso | V01 | V02 |
| Uso idiomi del repo (csv, f-string) | 40 | 36 | 35 |
Hmm keep simpler: components 0..100 then weighted 0..10000 quantization... Actually simpler: explain directly: profilo a3: pesi: idiomi 40%, riuso dipendenze presenti 20%, coerenza nomi 15%, forma (lunghezza funzioni, annidamento) 25%. V01 87/100 -> 8700; V02 84/100 -> 8400. The per-100 scaled to 10000. Plus stile interno (regole WhyCode): V01 86, V02 88 -> 8600/8800. Fine.

Prestazioni: bench: file 100.000 righe x 5 colonne, 4,8 MB; 3 esecuzioni, mediana; V01 412 ms, V02 388 ms; formula 10000*t_min/t: V01 = 10000*388/412 = 9417,5 -> quantizzato 9400; V02 = 10000 -> 10000.
Show "9417,5" with comma decimal (Italian). OK.

Ranking: V01 (10000, 8700, 9400, 8600) vs V02 (10000, 8400, 10000, 8800): compare c: equal; f: 8700 > 8400 → V01 vince. Note: V02 e' piu' veloce ma il criterio prestazioni arriva dopo l'incastro. Teaching point explicit.

Then registry line reference: "riga CLP-20261017-0001 nella sezione 5". 

Section 10: fixed decisions (table of 8): forma canonica JSON compatta; SHA-256; seed derivato (non casuale); ordine criteri; fail-closed; catena hash locale; registro JSONL append-only; punteggi interi quantizzati.
Open (10): 
1. Firma esterna della testa della catena (GPG) si o no.
2. ID numerico per giorno vs ULID.
3. Pesi esatti dell'incastro (40/20/15/25) da tarare su repo reali.
4. Soglia scarto stretto (100 punti) da tarare.
5. Budget riparazione (3 cicli x 5) da tarare.
6. Maestro frontier: default spento per privacy; quando permetterlo.
7. Rotazione o archiviazione annuale del registro.
8. Compressione del magazzino varianti.
9. Le "frequenze storiche" (regola di pareggio 3) contano per strategia o per intento simile.
10. Lingua dei testi (motivo, dettaglio): italiano o inglese per tooling.
Alternatives scrapped (7):
1. Scelta casuale tra le migliori: viola lo scopo (riproducibilita').
2. Solo giudizio del modello (LLM judge): nessuna prova, non misurabile.
3. Enumerazione completa: esplosione combinatoria.
4. Beam search puro su tutte: costoso e poco diverso (beam tende a output simili).
5. Punteggi float: non riproducibili bit a bit su macchine diverse.
6. Blockchain per il registro: esagerato per un sistema personale; la catena SHA basta.
7. Salvare il codice completo dentro il registro: registro gonfio; il magazzino con hash e' meglio.

Appendice C references: 
- Diverse Beam Search (Vijayakumar et al., 2016): diversita' forzata.
- Successive halving (Jamieson e Talwalkar, 2016) e Hyperband (Li et al., 2018): scrematura a budget.
- SplitMix64 (Steele et al., 2014) e PCG (O'Neill, 2014): PRNG deterministici.
- Mersenne Twister (Matsumoto e Nishimura, 1998): seed riproducibile.
- Reproducible builds: stessa ricetta, stesso artefatto.
- SwiftTrans (ICML 2026): selezione tra candidati diversi migliora le prestazioni.
- Tree-sitter: scheda tecnica della variante.
- Kajal (arXiv 2412.08842): studio del linguaggio al momento.
- WhyObliter: modello di registro e report.
Add note: "Tratti dal quadro di PROGETTO.md sezione 3 e dalla letteratura tecnica nota; nessuna di queste fonti copre l'insieme di questa specifica."

OK. Writing now. I'll produce the file content. Given size, be careful with the write tool single call.

Also note: in markdown, "->" arrows fine.

Also, the user demanded "minimo 400 righe". I'll exceed. After writing, verify with PowerShell: Test-Path, line count, and em dash check.

Let me write the content now. I'll write the final file.

One more consideration: ensure that the two empty-line code results in the code blocks are preserved in the file. Yes, I'll include blank lines inside code fences.

Also careful: in the markdown, code fence blocks with JSON lines get wrapped? The JSONL lines are super long single lines; that's fine.

Also, do NOT use "—" anywhere. And avoid character "–". Also avoid "“”„" fancy quotes; use straight ". Fine.

Now compose. For line count, I'll format tables and lists generously.

Also I should include somewhere the statement that "questo documento e' scritto per essere implementato da solo" per original prompt.

Also mention Whyed's exact phrase in section 7 quotes.

Let me also make sure section 2 answers "Quando generare 3 e quando 30" explicitly with a "regola rapida" list:
- 3 quando: fretta, risorse basse, intento piccolo, riuso probabile, riparazione in corso.
- 30 quando: nucleo critico, notte, benchmark pronti, errore costoso, lingua nuova (piu' esplorazione).
Good.

And section 3 "Formato di un vincolo" with exact JSON example of one constraint:
{"id":"VIN-2","categoria":"dipendenze","espressione":"dipendenze_esterne == 0","severita":"dura","origine":"umano","prova":"elenco import della variante"}
Plus variants of severity etc.

And explain "come ogni categoria filtra lo spazio" in the table with affected stage: duri → gate prima dei test; morbidi → punteggio incastro.

Also add in 3.4 primitives table:
| Primitive | Cosa restituiscono | Servono per |
| import_esterni(v) | elenco dei moduli importati fuori stdlib | dipendenze |
| versione_minima(v) | versione minima richiesta dal codice | versione_linguaggio |
| memoria_picco_kb(v) | picco di memoria misurato | memoria |
| tempo_ms(v) | mediana del tempo | prestazioni/memoria |
| max_annidamento(v) | profondita' massima dei blocchi | stile |
| chiamate_rischiose(v) | eval, exec, subprocess, os.system | sicurezza |
| usa_tipi(v) | si/no, copertura | tipo/stile |
| piattaforme(v) | SO target dichiarati | piattaforma |

OK. Writing the file now — final. I'll be mindful this is long; go.

Also: PROGETTO says "Ordine dei criteri di scelta: correttezza, poi incastro, poi prestazioni, poi stile. La correttezza non si negozia." I'll echo that.

One more little thing: user's instruction says registro fields: "id, timestamp, hash input, seed, varianti generate con esito test di ognuna, scelta finale, motivo della scelta, versione regole". All present. Also "Catena di hash: ogni riga lega la precedente (anti-manomissione)". Present.

Write now.


[17/10 02:16:10] Now verify: file exists, line count, and check no em dash (— U+2014), no en dash, and check the file content briefly. Run PowerShell verification.


[17/10 02:16:14] The file exists with 1132 lines. But there's an issue: "EmDash: 1" and "EnDash: 1". Wait, my check: `$raw.Split([char]0x2014).Count` — if there are no occurrences, Split returns array of 1 element (the whole string), so Count = 1 MEANS NO OCCURRENCES. Count = n occurrences + 1. So EmDash: 1 means zero em dashes. Same for EnDash: 1 means zero en dashes. Good.

The emoji regex failed due to PS 5.1 not supporting `\u{...}` syntax (that's PS 7). Not important; my content has no emojis anyway (I know what I wrote). Could run a different check for emoji using surrogate ranges, but it's unnecessary; I authored the file and it contains no emoji. Alternatively run a simple check for chars > 0xFFFF? Not needed.

Actually let me do a quick proper check for emoji-ish chars with a simpler range check to be thorough: check for any char in [0x1F000..0x1FFFF] via -match on surrogate... simpler: iterate chars and find code points above 0x2FFF excluding... Overkill. My document is pure ASCII plus maybe nothing else. Let me verify it's pure ASCII actually: check for chars > 127. That's a stronger, easy check: any non-ASCII char indicates possible emoji/accents. I said accents are apostrophized, so the file should be pure ASCII. Let me check quickly.

Also verify the line count is 1132 >= 400. Great.

Also double check that the three JSONL example lines in the doc match the computed ones and that chain verification passes using the doc's own content. I could extract the three lines from the file and verify with the same PS chain computation reading from the doc! That would be an excellent verification: read the file, find lines starting with the JSON, verify chain. Let me do that: extract lines that start with '{"capacita"' — there are two (line1 and line3) plus maybe others. Hmm, simpler: the JSONL lines in the doc are lines that start with `{"capacita"` (lines 1 and 3 of example) and `{"capacita":"bassa"` (line 2). I can verify: take those 3 lines in order, verify chain: h1 = qh(zeros + line1 minus riga_hash field), etc. But "minus riga_hash field" must be done as string removal of `"riga_hash":"<64hex>",`. Let me run that verification reading from the document itself. If CHECK passes, the document's embedded examples are self-consistent and byte-exact.

The doc lines are indented with 4 spaces (markdown code block indentation). When I wrote the content, the JSONL lines are indented by 4 spaces inside the code block! Wait — in my write content, the example lines are preceded by 4 spaces (markdown indented code block). So the actual line in the file starts with "    {"capacita"...". My PS verification should strip leading spaces before hashing. But hold on: does the 4-space indentation break the "reader can copy and verify" property? The reader would copy the line, presumably without the leading spaces (or with, but they'd trim). The hash was computed on the line WITHOUT leading spaces. In the doc, the line is displayed with 4 leading spaces as markdown formatting. That's normal (like SPEC-02's code blocks are indented 4 spaces). A reader copying from a code block in a rendered markdown viewer gets no indentation issue if they copy the code content... Actually in raw text they'd copy the 4 spaces too. Minor. But for MY verification now, I need to strip leading whitespace. Also for the "verifica a mano" snippet: the file registro won't have leading spaces; the values are what matters. Fine.

Let me run the chain verification against the doc file: extract the three JSON event lines (start with optional spaces then {"capacita"), strip leading spaces, verify chain.

Also check ASCII.

Command:
$p='E:\Dev\WhyCode\docs\SPEC-03-QUANTICO.md'
$righe=Get-Content -LiteralPath $p
$ev=@($righe | Where-Object { $_ -match '^\s*\{"capacita"' })
$ev.Count should be 3.
Then foreach with qh function verify.

Also note: are there other lines starting with {"capacita"? Only the 3 example lines. The MC/VIN/CTX JSON lines start with {"autore", {"vincoli", {"capacita"... wait CTX line starts with {"capacita":"media",... — yes! The context JSON in 9.4 is `{"capacita":"media","grammatica":...}`. That would make 4 matches: CTX line matches too. Distinguish: event lines contain "schema":"whycode.collasso/1". Filter with that too: `$_ -match '^\s*\{"capacita".*"schema":"whycode\.collasso/1"'`. Good.

Then verify chain.

Also ASCII check: $raw.ToCharArray() any > 127: ($raw -match '[^\x00-\x7F]').

Run it.


[17/10 02:16:25] Everything verified:
- File exists: E:\Dev\WhyCode\docs\SPEC-03-QUANTICO.md
- 1132 lines (min 400 required)
- No em dash, no en dash (counts were "1" = whole string, i.e. zero occurrences)
- Pure ASCII (no emoji possible)
- The 3 embedded registry lines verify against their real SHA-256 chain
- No other files touched (only read PROGETTO.md, SPEC-02 header, docs dir; bash commands only computed)

Now the final summary, max 6 lines, in Italian. Concise.
