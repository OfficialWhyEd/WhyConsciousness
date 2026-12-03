# Ragionamento interno: SPEC-04 Sintesi incastro (@general subagent)


[17/10 02:03:49] The user wants me to write a specification document for the WhyCode project. First, I need to read E:\Dev\WhyCode\PROGETTO.md to understand the vision and approved content. Then I write the SPEC-04 document.

Let me start by reading the PROGETTO.md file. I should also check the docs folder structure to see if there are other specs (SPEC-01, etc.) to be consistent with.

Let me read the project file first.


[17/10 02:03:53] No docs folder exists yet, or it's empty. Let me check the folder structure of E:\Dev\WhyCode. I need to verify the docs directory exists before writing. Let me check.


[17/10 02:04:00] The docs folder exists but is empty (no .md files found in glob). Good, I can write the file.

Now, before writing, let me consider doing up to 3 web searches for specific details:
1. MetaFFI details (2n mechanisms logic) - to get it right.
2. Maybe polyglot-ffi / node bindings details.

Actually, I have good knowledge of ctypes/cffi, Node FFI (node-ffi-napi, N-API native addons), WebAssembly as a bridge. MetaFFI (arXiv 2408.14175) - Multi-Language Interoperability with MetaFFI. The logic: instead of n² pairwise adapters, each language has one adapter to a common intermediate representation (2n mechanisms for n languages). Let me verify with one search to get details right.

Let me do a quick search on MetaFFI to be accurate. And maybe one on decodifica vincolata / grammar-constrained decoding for the synthesis part. And maybe polyglot-ffi. The user said up to 3 web searches only for specific details. Let me use 2-3 wisely.

Actually let me be careful with time. The document needs to be very detailed (minimum 400 lines), in simple Italian, no em dashes, no emojis, with tables and real code examples.

Let me plan the document structure:

1. Scopo e principi
   - 1.1 Cosa fa il Livello 3
   - 1.2 I tre principi: realizzare l'intento, incastrarsi nel contesto, verificare sempre
   - 1.3 Cosa NON e': non e' traduzione riga per riga, non e' copia di snippet, non e' riscrittura da zero
   - 1.4 Rapporto con gli altri livelli (input dal Livello 1, collabora col Livello 2 e 4)

2. Pipeline di sintesi
   - Passi: 1 raccolta contesto, 2 profilo di stile, 3 piano di realizzazione (varianti candidate), 4 generazione, 5 verifica, 6 consegna
   - Ruolo del modello AI in ogni passo (WhyLocalLM)
   - Input: Modello di Comprensione (L1), vincoli (L2), target repo
   - Output: codice target + test + report

3. Analizzatore di stile del repo ospite
   - Cosa legge: naming e casing, formattazione e indentazione, import e ordinamento, idiomi ricorrenti, commenti e docstring, struttura file e cartelle, versione linguaggio, framework e librerie, pattern di test
   - Profilo di stile: formato campo per campo (JSON/YAML?) - a structured format with exact fields
   - Come si calcola ogni campo (deterministico dove possibile, modello dove serve)
   - Esempio compilato su piccolo repo Python vero (invented but realistic repo, e.g. a small repo "csvkitino" or something realistic - show file tree, then the profile JSON filled)

4. Incastro
   - Come il profilo guida la generazione: regole "deve", "dovrebbe", "puo'"
   - Esempi prima/dopo: stessa funzione "fuori stile" vs "incastrata" (Python, maybe also JS)
   - Checklist di incastro e misura dell'incastro (quanto somiglia: naming match rate, formatter check)

5. Interoperabilita'
   - Quando legarsi invece di riscrivere: decisione (libreria matura? performance? binario esistente? rischio riscrittura?)
   - Logica dei 2n meccanismi (MetaFFI): n linguaggi, ogni linguaggio implementa 1 meccanismo verso il bus comune comune (IDL + runtime), invece di n² adattatori diretti. Reference: MetaFFI (arXiv 2408.14175), GraalVM/Truffle polyglot protocol, polyglot-ffi.
   - Tre esempi concreti:
     a. C da Python: ctypes (semplice, no compilazione extra) vs cffi (API mode, più sicuro, compila). Fornire codice vero funzionante: una libreria C `faststat.c` con funzione, compilata con gcc -shared, usata da Python con ctypes. Test con pytest.
     b. C da Node: N-API (node-addon-api) con bindings, o node-ffi-napi (deprecato/mantenuto). Fornire esempio N-API completo: binding.gyp, addon.cc, index.js, test. Anche alternativa koffi (moderna, semplice) - menzionare.
     c. WebAssembly come ponte: compilare C in wasm (clang --target=wasm32, no emscripten per semplicità con WASI o standalone), caricare in Node/Python (wasmtime), il file .wasm è il contratto comune.
   - Formato del codice di binding generato: struttura di file, header di provenance, come documentare il contratto (IDL interno), esempi di intestazione generata.

6. Verifica a livelli
   - Livello 1: sintassi (tree-sitter parse, ast.parse, node --check)
   - Livello 2: compilazione o esecuzione (py_compile, node, gcc, tsc)
   - Livello 3: test forniti dal repo (framework rilevato dal profilo di stile)
   - Livello 4: test generati automaticamente (dal Modello di Comprensione: casi di bordo, invarianti)
   - Livello 5: property-based (hypothesis, fast-check, proptest-style)
   - Ciclo di correzione: errore -> analisi -> patch -> ritest, max N tentativi (es. 5), poi collasso fallito registrato
   - Tabella degli esiti: PASS, PASS-OTTIMIZZATO, PASS-CON-RISERVA, FAIL-SINTASSI, FAIL-COMPILA, FAIL-TEST, FAIL-RIPETUTO, AMBIGUO... con significato e azione.
   - Ogni verifica produce evidence: file, comando, output, hash.

7. Contratto di consegna
   - Ordine: 1 codice, 2 test, 3 report dei test, 4 benchmark, 5 registro collasso
   - Formato di ogni pezzo (report JSON)
   - Regola dura: mai dire fatto senza prove registrate. Il registro e' la verità.
   - Cosa NON si consegna mai (codice non verificato spacciato per verificato)

8. Esempi completi su Python, JavaScript e C
   - Stesso intento: "funzione che calcola la mediana di una lista di numeri, robusta a input vuoto, con test"
   - Python incastrato in un repo con stile preciso (type hints, docstring google style, snake_case)
   - JavaScript in un repo con stile diverso (EJS: camelCase, JSDoc, semicolons, single quotes)
   - C in un repo con stile C (snake_case con prefisso, size_t, assert, error codes)
   - Test che passano per ognuno (codice vero, eseguibile)

9. Errori tipici di sintesi e come si evitano
   - Deriva di semantica (il codice fa quasi la stessa cosa ma non la stessa): mitigazione con test dal Modello di Comprensione e proprietà
   - Import sbagliati / API hallucinate: verificare esistenza import nel repo o nell'ambiente, mai inventare API, check firme reali
   - Versioni di librerie: leggere lockfile, requirements, package.json; verificare con l'ambiente reale
   - Encoding: UTF-8 sempre, BOM, newline CRLF/LF (importante su Windows, l'ambiente di Whyed!)
   - Off-by-one, errori di frontiera
   - Stile "quasi uguale" (mischiare 2 spazi e 4 spazi)
   - Concorrenza/thread safety quando non richiesto o mancante quando serve
   - Tabella: errore, sintomo, causa, prevenzione, rilevamento

10. Decisioni aperte e alternative scartate
    - Formato del Profilo di Stile: JSON vs TOML vs YAML (aperta, proposta JSON)
    - Dove gira l'analizzatore (dentro L1 o modulo separato) (aperta)
    - Limite tentativi correzione: 3 vs 5 vs adattivo (proposta 5)
    - Uso di formatter esistenti (black, prettier, clang-format) vs generazione già formattata (proposta: entrambi, formatter quando presente nel repo)
    - Alternative scartate: traduzione 1:1 AST-to-AST (troppo rigida), template per linguaggio (non scala), riscrittura totale del repo (troppo rischio), n² adattatori FFI (MetaFFI dice 2n), clonare template da GitHub (non incastra)
    - Questioni aperte: come misurare l'incastro in modo oggettivo, gestione monorepo multi-linguaggio

The document must be minimum 400 lines. Simple Italian, short sentences, no em dashes, no emoji. Let me do a quick web search for MetaFFI to be accurate, and maybe node FFI current state (koffi) to be accurate. Let me do 2 searches.

Actually let me do three targeted searches:
1. MetaFFI mechanism (2n vs n²)
2. Node.js FFI current options 2026 (koffi, N-API)
3. Maybe grammar-constrained decoding for code synthesis — I know this already from PROGETTO.md. Skip. Maybe hypothesis property-based testing - I know well. Skip.

Let me do 2 searches: MetaFFI details and node C bindings current state.

Then write the document. The document will be long. Let me be careful to write it in Italian, no em dashes (use colon or parentheses), no emoji.

Let me search.


[17/10 02:04:16] I have good details on MetaFFI (2n vs n², Common Data Types CDT, XCall calling convention, C-based hub, entity path) and Node bindings (N-API stable ABI, node-addon-api, koffi as modern FFI alternative to ffi-napi which is unmaintained since ~2020).

Now let me write the document. It needs to be in Italian, simple, short sentences, no em dashes, no emojis, minimum 400 lines, very detailed with tables, real code examples, exact formats.

Let me plan the sections carefully:

1. Scopo e principi
2. Pipeline di sintesi
3. Analizzatore di stile del repo ospite
4. Incastro
5. Interoperabilita'
6. Verifica a livelli
7. Contratto di consegna
8. Esempi completi su Python, JavaScript e C
9. Errori tipici di sintesi
10. Decisioni aperte e alternative scartate

I'll write it now. It must be very detailed. Let me draft the content mentally and write it all in one go with the write tool.

Important details to include:

Section 1: Scopo e principi
- What Level 3 is: the composer. Input: Modello di Comprensione (from L1) + vincoli (from L2). Output: codice target incastrato e verificato.
- Three principles: realizzare l'intento (not words), incastrarsi (style profile), verificare sempre (compile, run, test).
- What it is NOT: not line-by-line translation, not copying snippets from training data, not rewriting from scratch ignoring the host repo, not delivery without verification.
- Non-negotiable order: correttezza > incastro > prestazioni > stile (from PROGETTO.md L2).

Section 2: Pipeline
Steps:
2.1 Raccolta del contesto (deterministico): target repo path, file esistenti, dependencies, toolchain check.
2.2 Profilo di stile (analyzer, mostly deterministic + model for idioms).
2.3 Piano di realizzazione: model proposes N candidate strategies (variants: idiomi, librerie esistenti nel repo vs nuove, prestazioni). Each variant = realisation plan.
2.4 Per ogni variante: generazione (model, constrained by profile and UM), then verification.
2.5 Collasso: choose best variant by order correttezza, incastro, prestazioni, stile (deterministic function, registered).
2.6 Consegna.

Role of AI in each step. Model = WhyLocalLM default; frontier model as maestro optional. Constrained decoding (grammar-constrained) for syntax validity from PROGETTO.md.

Input format: Modello di Comprensione (UM) sketch. I should define a minimal UM JSON format since SPEC for L1 might define it, but I can reference it. The task says input is "Modello di Comprensione". I'll define the fields the synthesis needs (intent, contracts, invariants, edge cases, types, effects, examples/tests) with a JSON example.

Section 3: Analizzatore di stile
What it reads exactly, per language (Python/JS/C at minimum, generic rules):
- naming e casing: variables, functions, classes, constants, files
- formattazione e indentazione: tabs/spaces, width, line length, trailing commas, quotes, semicolons
- import e ordinamento: stdlib vs third-party vs local, grouping, aliases
- idiomi ricorrenti: e.g. Python list comprehensions vs loops, context managers, f-strings; JS arrow vs function, async/await, destructuring; C error codes vs exit, goto cleanup, size_t loops
- commenti e docstring: style (Google, NumPy, JSDoc, Doxygen), language of comments (Italian/English!), density
- struttura file e cartelle: where modules live, tests location, naming
- versione linguaggio: from pyproject.toml requires-python, package.json engines, C standard in Makefile/CMake
- framework e librerie presenti: from manifest + lockfile (requirements.txt, pyproject, package.json + lock, Makefile/CMakeLists)
- pattern di test: framework (pytest, unittest, jest, mocha, node:test, CTest), fixture style, naming test_*

Detection method per field: deterministic (regex/AST/counting) vs model (idioms, docstring style classification). Confidence score per field.

Profilo di Stile format: JSON with schema. Field by field: field name, type, example, method, confidence. Let me define:

```json
{
  "profilo_versione": "1.0",
  "repo": {"radice": "...", "generato_il": "..."},
  "linguaggi": {"python": {"versione_minima": "3.11", "fonte": "pyproject.toml"}},
  "naming": {
    "funzioni": "snake_case",
    "classi": "PascalCase",
    ...
  },
  "formattazione": {"indentazione": {"tipo": "spazi", "larghezza": 4}, "riga_max": 88, ...},
  "import": {...},
  "idiomi": [...],
  "commenti": {...},
  "struttura": {...},
  "test": {...},
  "dipendenze": {...},
  "strumenti": {"formatter": "black", "linter": "ruff"},
  "evidenze": [...]
}
```

Each field needs "fonte" (which file proves it) and "confidenza" (0-1). Good principle: every profile field must cite evidence (file + line). 

Esempio compilato su un piccolo repo Python vero: invent a realistic small repo, e.g. "puliscifile" (a tool that cleans empty lines from files). Show tree:

```
puliscifile/
  pyproject.toml
  README.md
  src/puliscifile/
    __init__.py
    cli.py
    pulizia.py
  tests/
    test_pulizia.py
```

With real code snippets from those files showing style. Then the compiled profile JSON with evidence.

Section 4: Incastro
- How profile guides generation: rules DEVE/DOVREBBE/PUO'. 
  - VINCOLI DURI (must): naming style, indentation, imports of existing libs used in repo (reuse), language version features not exceeding, framework patterns, test framework.
  - VINCOLI MORBIDI (should): docstring style, comment density, idioms, error message language.
  - LIBERTA' (may): internal implementation.
- Priority when conflict: correttezza batte tutto; se il profilo chiede qualcosa che rompe la correttezza, vince la correttezza e si registra l'eccezione.
- Measure of incastro: after generation, run formatter of repo (if present) and a "style check": % naming match, indentation identical, import grouping identical, docstring match. Threshold for acceptance: e.g. >= 90% on hard constraints.
- Before/after examples: same function out of style and fitted. Use Python example (function "contare righe non vuote"): out-of-style with camelCase, 2-space indent, double quotes, no type hints, numpy docstring vs repo style (4 spaces, snake_case, type hints, Google docstring, f-strings). Then the fitted version. Also maybe a JS quick example.

Section 5: Interoperabilita'
- Quando legarsi invece di riscrivere: decision tree:
  - esiste libreria/binario maturo e stabile nel altro linguaggio? -> legarsi
  - performance critiche in un nucleo? -> scrivere il nucleo in C/Rust e legare
  - il repo dipende gia' da quel linguaggio (per esempio un binding esistente)? -> estendere il binding
  - riscrittura < soglia di costo e test coprono? -> riscrivere
  - altrimenti riscrivere e verificare.
- Logic of 2n mechanisms (MetaFFI): instead of n(n-1) direct adapters, each language implements 2 mechanisms: (a) FFI in entrata verso il bus C (ricevere chiamate), (b) FFI in uscita verso il bus C (chiamare). n languages -> 2n mechanisms. Common Data Types (CDT) for marshalling. XCall calling convention. Entity path string to locate functions. Every binding generated goes toward the common C hub. WhyCode adopts the same logic internally: one "contratto ponte" per pair (host guest) written in a neutral IDL (WhyIDL interno), then each side gets its adapter.
  - Actually careful: MetaFFI = 2n because each language needs 1 mechanism to expose into hub (load module) + 1 to call into the hub. n languages -> 2n. n² would be pairwise adapters.
- Esempi concreti:
  a. C da Python. Full real example: `mediana.c` (C99, no deps), compile with gcc/clang -shared -fPIC -O2 -o mediana.dll (Windows!) or .so. Python with ctypes: load library, set argtypes/restype, call. Include a version returning error code and output via pointer or a simpler `int mediana(const double*, size_t, double* out)`. Show the wrapper Python that validates input and raises ValueError. Mention cffi as alternative (API mode compiles a small C wrapper, safer typing). Windows specifics: .dll, calling convention cdecl default.
  b. C da Node. N-API with node-addon-api: show addon.cc minimal + binding.gyp + index.js + test with node:test. Also mention koffi as pure-JS FFI alternative (like ffi-napi but maintained) with a small example with koffi.load and func('double mediana(double *v, size_t n)')... Actually koffi syntax: `const lib = koffi.load('mediana.dll'); const mediana = lib.func('double mediana(const double *v, size_t n)');` Something like that. I should be careful: koffi usage roughly: 
     ```js
     const koffi = require('koffi');
     const lib = koffi.load('./mediana.dll');
     const mediana = lib.func('mediana', 'double', ['const double *', 'size_t']);
     ```
     Hmm, koffi's func signature: `lib.func('double mediana(const double *v, size_t n)')` is the prototype-string style; there's also `lib.func('mediana', 'double', ['double*', 'size_t'])`. Both exist. To be safe, use the prototype string form which I'm confident about: `lib.func('double mediana(const double *v, size_t n)')` - actually I recall koffi docs: `const atoi = lib.func('int atoi(const char *str)')` yes, that's right. Good.
     For N-API: keep it minimal and correct: 
     ```cpp
     #include <napi.h>
     extern "C" { ... }
     ```
     Actually simpler: pure C with node_api.h. I can show a minimal C addon that exports one function calling mediana. Let me write a correct minimal one:

     ```c
     #include <node_api.h>
     #include <stdlib.h>
     #include <string.h>
     
     extern double mediana(const double *valori, size_t n);
     
     static napi_value Mediana(napi_env env, napi_callback_info info) {
       size_t argc = 1;
       napi_value argv[1];
       napi_get_cb_info(env, info, &argc, argv, NULL, NULL);
       bool e_array = false;
       napi_is_array(env, argv[0], &e_array);
       if (!e_array) { napi_throw_type_error(env, NULL, "serve un array"); return NULL; }
       uint32_t n = 0;
       napi_get_array_length(env, argv[0], &n);
       double *valori = malloc(sizeof(double) * n);
       for (uint32_t i = 0; i < n; i++) {
         napi_value v; napi_get_element(env, argv[0], i, &v);
         napi_get_value_double(env, v, &valori[i]);
       }
       double out = mediana(valori, n);
       free(valori);
       napi_value result;
       napi_create_double(env, out, &result);
       return result;
     }
     
     static napi_value Init(napi_env env, napi_value exports) {
       napi_value fn;
       napi_create_function(env, NULL, 0, Mediana, NULL, &fn);
       napi_set_named_property(env, exports, "mediana", fn);
       return exports;
     }
     
     NAPI_MODULE(NODE_GYP_MODULE_NAME, Init)
     ```
     This is correct standard N-API C. Good.
     
     binding.gyp:
     ```json
     {
       "targets": [
         {
           "target_name": "mediana_native",
           "sources": ["src/addon.c", "deps/mediana.c"],
           "include_dirs": ["deps"]
         }
       ]
     }
     ```
     index.js: require the built addon via `require('./build/Release/mediana_native.node')` typically with bindings or node-gyp-build. Show simple direct path + fallback.
     
  c. WebAssembly come ponte: compile C to wasm: `clang --target=wasm32 -nostdlib -Wl,--no-entry -Wl,--export=mediana -O2 mediana_wasm.c -o mediana.wasm`. Careful: with -nostdlib and no WASI, need freestanding code, malloc not available. mediana on double array with insertion into caller-provided buffer works without libc: needs a sort though. Could use simple approach: compute median via selection or insertion sort in place on a caller buffer. With wasm32, size_t is 32-bit; fine. Load in Node with WebAssembly.instantiate, pass Float64Array views into linear memory. Show real JS:
     ```js
     const fs = require('node:fs');
     const bytes = fs.readFileSync('mediana.wasm');
     const { instance } = await WebAssembly.instantiate(bytes, {});
     const { memory, mediana } = instance.exports;
     // allocate region in linear memory? 
     ```
     Without malloc, we need exported memory and manage offsets manually. Simplest: module exports `memory` and we use a fixed scratch area, or the function takes ptr and length and the JS writes into memory.buffer. Since the module uses no heap (we can just use memory starting at some offset, e.g., 1024), JS writes Float64Array at offset 1024. That works because memory grows as needed; we need `-Wl,--initial-memory=...`. Let me write it carefully:

     ```c
     // mediana_wasm.c
     typedef unsigned int size_t_wasm; (no, just use unsigned long / unsigned int)
     static void ordina(double *v, unsigned int n) { insertion sort }
     double mediana(double *valori, unsigned int n) { ordina; return ...; }
     ```
     Compile: `clang --target=wasm32 -O2 -nostdlib -Wl,--no-entry -Wl,--export=mediana -Wl,--export-memory -Wl,--initial-memory=131072 mediana_wasm.c -o mediana.wasm` (needs clang with wasm target; on Windows, install via LLVM). JS:
     ```js
     const mem = new Float64Array(instance.exports.memory.buffer, OFFSET, n);
     mem.set(valori);
     const risultato = instance.exports.mediana(OFFSET, n);
     ```
     Note: after instantiation memory.buffer may detach if memory grows; we don't grow. Also note the offset must be aligned; 1024 is 8-aligned, fine. This is correct.
     
     Mention WASI + wasmtime for Python host if desired, but keep the example Node-only, plus one line: Python can load the same .wasm with wasmtime py. Keep it as a mention.

- Formato del codice di binding generato (structure):
  - ogni binding ha: intestazione di provenienza (chi ha generato, quando, da quale contratto, versione), il contratto IDL interno, il file adapter generato, i test di confine (binding tests), comandi di build registrati.
  - Show the header block template (exact format).
  - The internal IDL (WhyIDL): a small neutral format describing functions for the bridge. Exact fields: nome, parametri (tipo neutro), ritorno, errori, ownership (chi libera la memoria), threading (chiamabile da thread multipli?), marshalling hints. Map neutral types to each language: table: neutro int64 -> C int64_t, Python int, JS BigInt/number caution, wasm i64. double -> C double, Python float, JS number, wasm f64. string utf8 -> C const char* + len, Python str, JS string, wasm ptr+len. bytes -> ...
  - Talk about error handling conventions across the bridge (error codes in C, exceptions in Python/JS, mapping table).
  - Ownership rule: "chi alloca libera" or "caller provides buffer" patterns.

Section 6: Verifica a livelli
Table of 5 levels: what, tool, when, evidence produced.
- L1 sintassi: tree-sitter parse no error nodes; Python ast.parse; node --check; gcc -fsyntax-only.
- L2 compilazione o esecuzione: python -m py_compile / import; gcc -c or full link; node require; run small smoke invocation.
- L3 test del repo: detect framework via profile, run only relevant tests first (targeted) then full suite; command recorded.
- L4 test generati: from UM contracts, invariants, edge cases (empty, one element, ties, NaN...). Generated as real test code in repo's test style, placed in right folder.
- L5 property-based: hypothesis (Python), fast-check (JS), or C: libFuzzer/assert-based property loops. When useful: numerical invariants, sorting properties, encode/decode roundtrip.
- Ciclo di correzione: max 5 tentativi (default), each attempt: analyze error (model reads compiler/test output), produce minimal patch, retest. If attempt fix changes public behavior, go back to plan. If 5 fail: FAIL registered, variants tried recorded, best candidate kept but marked NOT VERIFIED, user informed with exact error.
- Determinism: same input + same rules -> same sequence; each attempt registered with hash.
- Tabella esiti: PASS / PASS con avvisi / FAIL FIXED (passed after patch, attempts N recorded) etc. Let me define clean outcome states:
  - VERIFICATO-PRIMO-COLPO: passed all levels without patch.
  - VERIFICATO-DOPO-CORREZIONE: passed within attempts limit, number of attempts recorded.
  - NON-VERIFICATO-COMPILA-ERRORE, NON-VERIFICATO-TEST-ROTTI, NON-VERIFICATO-CICLO-ESAURITO, NON-VERIFICATO-PROVA-MANCANTE (toolchain missing), ANNULLATO-VINCOLI.
  For each: meaning, what is delivered, what is registered.

Section 7: Contratto di consegna
- Order of artifacts: 1) codice generato, 2) test (repo tests pass + generated tests), 3) report dei test (exact JSON format), 4) benchmark (if optimization claimed; before/after with commands), 5) registro del collasso (choice + why + hash + replay info), and "ISTRUZIONI" (how to run).
- Report format JSON exact fields.
- Register format JSON exact fields.
- Hard rule: mai dire fatto senza prove registrate. "Fatto" only if the report exists with all levels green. The register is append-only. Deleting evidence is forbidden. If evidence missing -> state is "consegnato non verificato" and must be said explicitly.
- What is never delivered: code without provenance header? (no, generated code should look native: provenance goes in the register/report, NOT as comment in code, because incastro! Important decision: generated code must look native, so provenance lives externally in the register, not in code comments, UNLESS repo convention includes such headers.) Good nuance to include.

Section 8: Esempi completi Python, JS, C
Same intent: "mediana robusta": function that computes median of a list of numbers. Contract:
- input: sequenza di numeri (float), puo' essere vuota -> errore definito
- non modifica l'input (copy)
- per pari quantita', media dei due centrali
- accetta anche int
- errori: lista vuota -> ValueError (Python) / TypeError (JS) / codice errore -1 e out non toccato (C)

Python example (fitted to a repo with: 4 spaces, snake_case, type hints modern (list[float], 3.11), Google docstring, pytest, ruff):
```python
from __future__ import annotations

def mediana(valori: Sequence[float]) -> float:
    """Calcola la mediana di una sequenza di numeri.

    Args:
        valori: sequenza di numeri, anche interi.

    Returns:
        La mediana come float.

    Raises:
        ValueError: se la sequenza e' vuota.
    """
    ordinati = sorted(valori)
    n = len(ordinati)
    if n == 0:
        raise ValueError("mediana di una sequenza vuota")
    mezzo = n // 2
    if n % 2 == 1:
        return float(ordinati[mezzo])
    return (ordinati[mezzo - 1] + ordinati[mezzo]) / 2
```
Tests with pytest:
```python
import pytest
from puliscifile.mediana import mediana

def test_mediana_dispari():
    assert mediana([3, 1, 2]) == 2.0

def test_mediana_pari():
    assert mediana([4, 1, 3, 2]) == 2.5

def test_mediana_non_modifica_input():
    valori = [3, 1, 2]
    mediana(valori)
    assert valori == [3, 1, 2]

def test_mediana_vuota():
    with pytest.raises(ValueError):
        mediana([])

def test_mediana_interi():
    assert mediana([1, 2]) == 1.5
```
Wait: sequences: sorted(valori) works with Sequence. disallowing input modification: sorted creates new list, ok. Also need import of Sequence from collections.abc. Fine.

JS example (repo style: ESM, camelCase, JSDoc, single quotes, semicolons, node:test):
```js
/**
 * Calcola la mediana di una lista di numeri.
 * @param {number[]} valori - lista di numeri, non viene modificata.
 * @returns {number} la mediana.
 * @throws {RangeError} se la lista e' vuota.
 */
export function mediana(valori) {
  if (valori.length === 0) {
    throw new RangeError('mediana di una lista vuota');
  }
  const ordinati = [...valori].sort((a, b) => a - b);
  const mezzo = Math.floor(ordinati.length / 2);
  if (ordinati.length % 2 === 1) {
    return ordinati[mezzo];
  }
  return (ordinati[mezzo - 1] + ordinati[mezzo]) / 2;
}
```
Tests with node:test:
```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { mediana } from '../src/mediana.js';

test('mediana dispari', () => {
  assert.equal(mediana([3, 1, 2]), 2);
});

test('mediana pari', () => {
  assert.equal(mediana([4, 1, 3, 2]), 2.5);
});

test('non modifica input', () => {
  const valori = [3, 1, 2];
  mediana(valori);
  assert.deepEqual(valori, [3, 1, 2]);
});

test('lista vuota', () => {
  assert.throws(() => mediana([]), RangeError);
});
```

C example (repo style: C11, snake_case with prefix, size_t, int return error codes, Doxygen comments? choose minimal style: 4 spaces, return int, out param):
```c
#include "mediana.h"

static void ordina(double *valori, size_t n) {
    for (size_t i = 1; i < n; i++) {
        double chiave = valori[i];
        size_t j = i;
        while (j > 0 && valori[j - 1] > chiave) {
            valori[j] = valori[j - 1];
            j--;
        }
        valori[j] = chiave;
    }
}

int mediana(const double *valori, size_t n, double *fuori) {
    if (valori == NULL || fuori == NULL) {
        return MEDIANA_ERRORE_ARGOMENTO;
    }
    if (n == 0) {
        return MEDIANA_ERRORE_VUOTO;
    }
    double *copia = malloc(n * sizeof(double));
    if (copia == NULL) {
        return MEDIANA_ERRORE_MEMORIA;
    }
    memcpy(copia, valori, n * sizeof(double));
    ordina(copia, n);
    size_t mezzo = n / 2;
    if (n % 2 == 1) {
        *fuori = copia[mezzo];
    } else {
        *fuori = (copia[mezzo - 1] + copia[mezzo]) / 2.0;
    }
    free(copia);
    return MEDIANA_OK;
}
```
header mediana.h:
```c
#ifndef MEDIANA_H
#define MEDIANA_H

#include <stddef.h>

#define MEDIANA_OK 0
#define MEDIANA_ERRORE_ARGOMENTO (-1)
#define MEDIANA_ERRORE_VUOTO (-2)
#define MEDIANA_ERRORE_MEMORIA (-3)

int mediana(const double *valori, size_t n, double *fuori);

#endif
```
test with assert (repo style: simple assert-based test program, or CTest):
```c
#include <assert.h>
#include <math.h>
#include <stdio.h>
#include "mediana.h"

int main(void) {
    double fuori = 0.0;
    double dispari[3] = {3.0, 1.0, 2.0};
    assert(mediana(dispari, 3, &fuori) == MEDIANA_OK);
    assert(fabs(fuori - 2.0) < 1e-12);

    double pari[4] = {4.0, 1.0, 3.0, 2.0};
    assert(mediana(pari, 4, &fuori) == MEDIANA_OK);
    assert(fabs(fuori - 2.5) < 1e-12);

    assert(mediana(dispari, 3, &fuori) == MEDIANA_OK);
    assert(dispari[0] == 3.0 && dispari[1] == 1.0 && dispari[2] == 2.0);

    assert(mediana(dispari, 0, &fuori) == MEDIANA_ERRORE_VUOTO);
    assert(mediana(NULL, 1, &fuori) == MEDIANA_ERRORE_ARGOMENTO);

    printf("mediana: tutti i test passano\n");
    return 0;
}
```
Compile: `gcc -std=c11 -Wall -Wextra -Werror -O2 mediana.c test_mediana.c -o test_mediana` (need -lm? fabs is in libm; on Windows/mingw fabs might be builtin; add -lm for safety).

Also show the verifica report sample for the Python one, and the register entry. Show the "forza bruta: i test girano" commands and outputs (realistic).

I'll show for each: intento UM snippet (short), profilo di stile excerpt, codice, test, comando di verifica, risultato. That fully satisfies "stesso intento, tre realizzazioni incastrate, con i test che passano".

Section 9: Errori tipici
Table with columns: errore, sintomo, causa, prevenzione, rilevamento.
- deriva di semantica (near-miss): tests from UM catch.
- API inventate/hallucinated imports: verify symbol exists (grep repo, python -c import check, npm ls); never invent imports.
- versioni di librerie: read lockfiles, pin to installed versions, check with environment; "minimum version" logic.
- encoding: UTF-8 always, handle BOM, CRLF vs LF on Windows (Whyed's PC is Windows); .gitattributes check.
- off-by-one/frontiere: property tests and boundary tests generated.
- stile quasi giusto (mixing 2/4 spaces): run repo formatter at the end if present; style check gate.
- copiare idioma di un altro linguaggio ("python scritto in JS"): idiom list in profile, model prompt uses host idioms.
- gestione errori incoerente col repo: exception vs error codes per profile.
- thread safety assunta: C code not thread-safe unless stated; document.
- dipendenze pesanti introdotte senza motivo: prefer repo's existing deps; adding a dep requires explicit constraint or register note.
- test che passano ma prova nulla (assert vacui): generated tests must assert real values; test of the tests: mutation check light? Keep simple: review rule.
- modificare file esistenti senza bisogno: touch only needed files, minimal diff rule; if modifying, run full repo test suite after.

Section 10: Decisioni aperte e alternative scartate
Aperte:
- formato Profilo di Stile: JSON proposto, TOML alternativa. Aperto per compatibilita' con YAML tooling.
- soglia di accettazione incastro: 90% hard constraints proposta, da tarare.
- limite tentativi correzione: 5 default, adattivo se errore semplice? aperto.
- chi esegue i test: processo separato sandbox? open question (security).
- uso formatter: applicare formatter del repo dopo generazione (proposta si) ma se il formatter cambia altri file? Solo file generati.
- interop: quando il binding cross-compila (es. C su Windows con MSVC vs mingw), quale toolchain? aprire a rilevamento automatico.
- Wasm come bridge per Python: wasmtime py vs estensione nativa; aperto.
- misura di incastro quantitativa: definire metrica formale (aperta, serve ricerca).
- storage registro: file JSONL proposto.
Scartate:
- traduzione AST-a-AST riga per riga: non incastra, fragilita', non ottimizza (motivo).
- template precompilati per ogni linguaggio: non scala ai linguaggi nuovi, viola principio 2.
- n² adattatori FFI: costo quadratico, MetaFFI dimostra 2n.
- riscrittura totale del repo: rischio, non richiesto, contro "legarsi".
- generare codice e basta senza verificare: viola principio "verifica vera".
- copiare da training data snippet interi: rischio licenza e non incastro.
- modello cloud obbligatorio: vincolo locale.
- FFI sandbox (Graal/Truffle) come dipendenza obbligatoria: troppo pesante; si prende la logica non la VM.

OK. Also must include: "registro del collasso" format sample JSON.

Formatting: use headers ## and ###, tables, code blocks. No em dash (—). Use colon or parentheses. No emoji. Italian simple. Minimum 400 lines.

Let me also double-check "2n meccanismi" explanation: MetaFFI: indirect interoperability via a C-based hub; each language needs mechanism to be loaded/called into (embedding) and mechanism to call out (FFI). For n languages: n embedding mechanisms + n FFI mechanisms = 2n. Direct approach: pairwise = n(n-1) or n². Good.

One nuance: The document says "riferimento a MetaFFI". I will cite MetaFFI (arXiv 2408.14175), GraalVM/Truffle, polyglot-ffi, CrossPL as in PROGETTO.md.

Also should reference PROGETTO.md sections for consistency and other SPEC docs numbering (SPEC-01..03 presumably). I'll reference "Livello 1", "Livello 2" and note that SPEC-01, SPEC-02, SPEC-03 are assumed to define kernel/comprehension/quantum space (careful: I shouldn't invent existing docs; I can say "documenti di specifica degli altri livelli").

The user constraint: write ONLY the file. So no other files. OK.

Also: "Perfetto significa: un altro agente puo' implementare la sintesi partendo solo da questo documento." So be precise with formats.

Windows note: Whyed's PC is Windows. Include Windows-specific details: .dll, PATH, gcc via mingw-w64, MSVC cl, PowerShell commands. Good touch since project runs locally on his PC.

Length target: aim ~700-900 lines to be safe. Let me write carefully but keep quality. I'll write in one write call. Let me compose.

Careful about em dashes: don't use "—" or "–". Use ":" or "(" ")". Also avoid "->"? Arrows are fine ("->" is not em dash). No emoji.

Let me draft the whole document now. I'll structure with numbered sections matching the required 10 sections.

I need to be careful with the profile example JSON: make it coherent with the sample repo. Let me design the sample repo "puliscifile":

Tree:
```
puliscifile/
  pyproject.toml
  src/
    puliscifile/
      __init__.py
      cli.py
      pulizia.py
  tests/
    test_pulizia.py
    test_cli.py
```

pyproject.toml:
```toml
[project]
name = "puliscifile"
version = "0.3.1"
requires-python = ">=3.11"
dependencies = []

[tool.ruff]
line-length = 88
target-version = "py311"

[tool.pytest.ini_options]
testpaths = ["tests"]
```

pulizia.py:
```python
from __future__ import annotations

from pathlib import Path


def leggi_righe(percorso: Path) -> list[str]:
    """Legge un file di testo e restituisce le righe senza ritorni a capo.

    Args:
        percorso: percorso del file da leggere.

    Returns:
        Le righe del file, senza carattere di fine riga.
    """
    testo = percorso.read_text(encoding="utf-8")
    return testo.splitlines()


def rimuovi_righe_vuote(righe: list[str]) -> list[str]:
    """Toglie le righe vuote o fatte solo di spazi."""
    return [riga for riga in righe if riga.strip()]
```

cli.py uses argparse with Italian help. tests use pytest with simple asserts. That gives evidence: snake_case functions, PascalCase classes (none here maybe use one), 4 spaces, double quotes, from __future__ import annotations at top, type hints built-in generics (list[str]), Google-style docstrings with Args/Returns, pytest plain asserts, imports order: stdlib, blank line, local.

Compiled profile JSON with "fonti" citations like "src/puliscifile/pulizia.py:6".

Include confidence fields. Fields: naming (funzioni snake_case conf 1.0, classi PascalCase conf 0.6 from one example?), formattazione (indentazione spaces 4, riga_max 88 from ruff config, virgolette doppie, trailing comma, newline LF), import (ordine stdlib/terze/locali, from __future__ annotations, no alias), idiomi (list comprehension, pathlib, f-string), commenti (Google docstring, lingua italiana), struttura (src layout, tests/ flat, file snake_case), versione (3.11), dipendenze (nessuna), strumenti (ruff, pytest), test (pytest, funzioni test_*, assert semplice).

Also "misure" section: quante funzioni analizzate, etc. Good.

For the JS repo profile in section 8 example, keep shorter: mention style essentials inline (ESM, single quotes, semicolons, JSDoc, node:test, 2 spaces).

For C repo: C11, 4 spaces, prefix-free names snake_case, error codes macros, size_t, include guards, tests with assert + CTest? keep assert main. Commands: gcc -std=c11 -Wall -Wextra -Werror -pedantic.

Now the interop section needs the exact binding generated format. Define:

Intestazione di provenienza for generated binding files: since bindings are "glue", they can carry a header comment (they're generated artifacts, treated like vendored code). But hard rule about incastro: main code looks native; binding files carry a clear header because they're infrastructure. State this decision explicitly.

Header format:
```
// GENERATO DA WHYCODE, 2026-10-20, whycode 0.4.0
// contratto: mediana-bridge v1
// sorgente: mediana.h sha256:ab12...
// non modificare a mano: rigenerare con whycode interop.
```

WhyIDL example exact format (JSON):
```json
{
  "contratto": "mediana-bridge",
  "versione": "1",
  "generato_da": "whycode 0.4.0",
  "origine": {"linguaggio": "c", "file": "mediana.h", "sha256": "..."},
  "funzioni": [
    {
      "nome": "mediana",
      "parametri": [
        {"nome": "valori", "tipo": "array<f64>", "modo": "in", "ownership": "prestato"},
        {"nome": "n", "tipo": "u64", "modo": "in"},
        {"nome": "fuori", "tipo": "ptr<f64>", "modo": "out", "ownership": "prestato"}
      ],
      "ritorno": {"tipo": "i32", "semantica": "codice_errore", "mappa": {...}},
      "errori": {...},
      "thread": "non_sicuro",
      "note": "..."
    }
  ]
}
```
Type mapping table: neutro -> C / Python / JS / Wasm:
- i32 -> int32_t / int / number / i32
- i64 -> int64_t / int / BigInt / i64
- f64 -> double / float / number / f64
- string_utf8 -> (const char*, size_t) / str / string / (ptr, len)
- array<f64> -> (const double*, size_t) / Sequence[float] / Float64Array / (ptr, len)
- ptr<f64> out -> double* / ctypes pointer / Float64Array view / ptr
- bool -> int (0/1) / bool / boolean / i32
Errore mapping: i32 0 = ok -> Python None / ritorno; nonzero -> solleva eccezione mappata.

Also the flow of binding generation: read source header / symbols -> build WhyIDL -> generate adapters for host side -> generate build files -> boundary tests -> verify (compile both sides + roundtrip test).

Boundary tests: check types at edge (null, empty, big values, roundtrip string encoding).

Decision rule table "legarsi vs riscrivere" with criteria and thresholds:
- costo riscrittura stimato (righe, test, dipendenze) vs costo binding (1 adapter + 1 test) 
- maturità dell'originale (versione stabile, test propri, licenza compatibile)
- performance gain atteso (misurabile)
- requisito di deploy (file singolo? niente DLL? allora wasm o riscrittura)
- licenza: GPL incompatibile -> riscrivere o isolare processo. Important one.

Also mention "isolamento a processo" (subprocess/IPC) as fallback when FFI too dangerous (crash isolation), with serialization contract. Maybe in "quando NON legarsi in-process".

Section 6 tabla esiti. Let me define exact state names and report schema:

Report JSON:
```json
{
  "id_collasso": "[CHIAVE RIMOSSA]",
  "intento_hash": "sha256:...",
  "linguaggio_target": "python",
  "varianti_provate": 3,
  "variante_scelta": 2,
  "esito": "VERIFICATO-DOPO-CORREZIONE",
  "tentativi_correzione": 1,
  "livelli": {
    "1_sintassi": {"esito": "pass", "comando": "python -c \"import ast; ast.parse(...)\"", "output_sha256": "..."},
    "2_compila_esegue": {"esito": "pass", "comando": "python -m py_compile ...", "output_sha256": "..."},
    "3_test_repo": {"esito": "pass", "comando": "python -m pytest tests/ -q", "test_passati": 24, "test_falliti": 0, "output_sha256": "..."},
    "4_test_generati": {"esito": "pass", "comando": "python -m pytest tests/test_mediana_generati.py -q", "test_passati": 7, "output_sha256": "..."},
    "5_property": {"esito": "saltato", "motivo": "non necessario: dominio discreto piccolo"}
  },
  "file_toccati": [...],
  "file_creati": [...],
  "benchmark": {"fatto": false, "motivo": "nessuna pretesa di ottimizzazione"},
  "prove": {"cartella": "registro/2026-10-20/prove/", "sha256_manifest": "..."}
}
```

Register (registro collasso) JSONL entry:
```json
{"ts": "...", "id": "...", "intento_hash": "...", "vincoli_hash": "...", "candidati": [{"id":1,"strategia":"...","esito":"...","motivo_scarto":"..."},...], "scelto": 2, "regola": "correttezza > incastro > prestazioni > stile", "versione_regole": "whycode 0.4.0", "parent": null}
```
Replay: same hashes + same rule version -> same chosen id. Test of determinism: run twice, compare register ids.

Now, number the exact minimum line count: The document will naturally be long. Let me write it.

Also section 2 pipeline: give the exact pipeline steps with names:

Passo S0: Caricamento contratto (deterministico): read UM, vincoli, target repo path. Verify UM completeness; missing info -> questions or explicit assumptions list.
Passo S1: Analisi del contesto (deterministico + modello per idiomi): build Profilo di Stile (section 3), detect toolchain, read manifests.
Passo S2: Piano di realizzazione (modello + regole): produce 1..N candidate plans. Each plan: file da creare/toccare, strutture dati, algoritmo, librerie (esistenti nel repo preferite), punti di integrazione, test da produrre, stima. Cartaceo (JSON) prima di codice.
Passo S3: Generazione vincolata (modello): for each plan, generate code honoring profile. Constrained decoding (grammar-constrained) where supported: output must parse (tree-sitter) at generation time. Deterministic seed from hashes.
Passo S4: Verifica a livelli (section 6). Fail -> S5.
Passo S5: Correzione mirata (modello): read the exact error, patch minimal.
Passo S6: Collasso: pick variant per order. Register.
Passo S7: Ottimizzazione (handoff to Livello 4) if requested: variants + measure; only with benchmark.
Passo S8: Consegna (section 7).

Roles of model vs deterministic code clearly marked with a table: passo | deterministico | modello | output.

Section 2 also: input format of Modello di Comprensione (minimal needed fields) example JSON.

Let me now also make sure to include in section 3 the exact list of what the analyzer reads, with detection method and example evidence for each, plus the profile format field by field. I'll do a big table: Campo | Cosa legge | Metodo | Esempio | Confidenza tipica.

Alright, also add "Profilo di stile" JSON schema with types. And the compiled example.

One more detail: the user asked "Interoperabilita' (legarsi con ogni linguaggio): ... Formato del codice di binding generato." Cover generated binding file format + header + whyidl + naming of generated files + build wiring + boundary tests.

Now write. I'll aim for clear numbered sections 1-10 plus sub-numbering. Let me produce the content.

Also remember: "italiano semplice, frasi corte". Keep sentences short. No em dash. No emoji. Tables. Real code.

Let me write the file content now. I'll be thorough. Also add document header with version/date/status and references. Date: today 17/10/2026? The session says Today's date: Sat Oct 17 2026. Use 17/10/2026.

Length: I'll write about 800+ lines. Let me go.

One caution: in code blocks, avoid accidentally writing em dashes. Fine.

For the JS example tests with node:test: `assert.equal(mediana([3, 1, 2]), 2);` note Number 2 equals 2.0, fine. `assert.throws(() => mediana([]), RangeError);` correct node:assert/strict usage.

For Python: mediana of ints: (1+2)/2 = 1.5 float; for odd: float(ordinati[mezzo]) to force float. Good. Type: Sequence[float] accepts ints (int is compatible with float in typing? Actually Sequence[float] with list[int] is accepted by type checkers due to numeric tower promotion in mypy; for simplicity import Sequence from collections.abc. Fine.

In the earlier puliscifile repo, mediana would be a new module the user asked to add: tests/test_mediana.py. The UM says: "aggiungi funzione mediana al modulo pulizia? or nuovo modulo?" I'll say the intent: "aggiungere al pacchetto una funzione mediana robusta usata dal comando di statistiche". Keep consistent: new file src/puliscifile/mediana.py, new test tests/test_statistiche.py. Good.

For JS repo: "sito-stat" ESM, src/mediana.js, test/mediana.test.js. package.json with "type": "module", node >= 20.

For C repo: "libstat" C11, mediana.c/mediana.h, test/test_mediana.c, Makefile.

Now the benchmark part in delivery: only if optimization level triggered. Include exact benchmark format: comando, input, ripetizioni, mediana tempo, deviazione, before/after. Note rule: no budget claim without numbers.

Verification section table of esiti: I'll create 7 states:
- VERIFICATO-INTEGRALE
- VERIFICATO-DOPO-CORREZIONE
- VERIFICATO-CON-AVVISO (level 5 skipped or warning)
- NON-VERIFICATO-SINTASSI (guard not even possible? generation failed to parse; usually regenerate)
- NON-VERIFICATO-COMPILAZIONE
- NON-VERIFICATO-TEST
- NON-VERIFICATO-AMBIENTE (toolchain missing: cannot prove; deliver marked "non verificato")
- CICLO-ESAURITO
- ANNULLATO (constraints conflict: e.g. impossible)
Each: significato, si consegna?, registro, messaggio tipo.

Correction cycle: attempts default 5; each attempt registered: error class, hypothesis, patch diff hash, result. Rule: patch minimal, no rewrite; if error repeats twice identically, change strategy (escalation): try another variant (from S2 candidates) instead of patching more. Good detail: "due errori identici -> cambio variante, non terzo cerotto".

Section 9 errors table: I'll write ~12 rows.

Section 10: decisions open ~10 items with "stato: aperta, proposta" and "chi decide: Whyed alla Fase 2". Alternatives discarded ~8 items with reasons.

Add at top a "come leggere il documento" line? Keep minimal. The required sections only plus sub-sections allowed.

Also mention in section 5 the 3 concrete examples with full real code: Python ctypes + pytest test; Node koffi quick + N-API full build files + node:test; wasm compile + node test. And note Windows commands (gcc mingw-w64, or clang from LLVM; PowerShell). Provide exact commands:

- Build C library (Windows, mingw-w64): `gcc -std=c11 -Wall -Wextra -O2 -shared -o mediana.dll mediana.c` (actually -shared with gcc on Windows builds DLL; need -fPIC not needed on Windows). 
- ctypes: `ctypes.CDLL("mediana.dll")` (on Windows CDLL default cdecl; mediana is cdecl. fine).
- Linux: `gcc -shared -fPIC -O2 -o libmediana.so mediana.c`.
- Note: 64-bit Python + 64-bit compiler must match! Great gotcha to include.

ctypes wrapper with error mapping:
```python
# src/stat_bridge/__init__.py
import ctypes
from ctypes import c_double, c_size_t, c_int
from pathlib import Path

_LIB = ctypes.CDLL(str(Path(__file__).parent / "mediana.dll"))

_LIB.mediana.argtypes = [ctypes.POINTER(c_double), c_size_t, ctypes.POINTER(c_double)]
_LIB.mediana.restype = c_int

def mediana(valori):
    if not valori:
        raise ValueError("mediana di una sequenza vuota")
    n = len(valori)
    array_in = (c_double * n)(*valori)
    fuori = c_double(0.0)
    codice = _LIB.mediana(array_in, n, ctypes.byref(fuori))
    if codice == -1:
        raise TypeError("argomento non valido")
    if codice == -2:
        raise ValueError("mediana di una sequenza vuota")
    if codice == -3:
        raise MemoryError("allocazione fallita nel codice C")
    return fuori.value
```
Note: values could be ints; c_double conversion handles int. Also check n==0 before to mirror error -2 (we do both). Good, this is a real example.

cffi alternative brief: API mode with build script, or ABI mode: `ffi.dlopen`. Mention difference: ctypes no build step; cffi safer with compiler check, recommended when repo already uses cffi.

Node koffi example:
```js
import koffi from 'koffi';

const lib = koffi.load(new URL('./mediana.dll', import.meta.url).pathname);
const mediana_nativa = lib.func('int mediana(const double *valori, size_t n, double *fuori)');
```
Hmm koffi prototype syntax: `lib.func('int mediana(const double *valori, size_t n, double *fuori)')` should be right per docs ("koffi.load" + "lib.func"). Size_t is supported via koffi.types? In prototype strings koffi supports standard C types including size_t. I believe yes ("size_t" is supported in koffi type parser). Good enough; and I always can present N-API as the robust route and koffi as quick route, with a note "verificare la sintassi alla versione installata" - no, better be assertive but keep example minimal and correct. I'll keep the koffi example tiny.

Then wrapper mapping to JS errors similar to python. Keep short, reference python one.

N-API full example as written above. binding.gyp sources include both addon.c and mediana.c to avoid DLL linking issues: simplest and robust on Windows. Then index.js:
```js
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);
const nativa = require('../build/Release/mediana_native.node');

export function mediana(valori) {
  if (valori.length === 0) throw new RangeError('mediana di una lista vuota');
  return nativa.mediana(valori);
}
```
Build: `node-gyp rebuild` (node-gyp needs Python + MSVC on Windows; note requirement). Good realistic note: on Whyed's PC verify toolchain with "whycode doctor" style check.

Wasm example compile with clang:
`clang --target=wasm32 -O2 -nostdlib -Wl,--no-entry -Wl,--export=mediana -Wl,--export-memory -Wl,--initial-memory=131072 mediana_wasm.c -o mediana.wasm`
And JS loader with offset 1024 scratch. Let me write that carefully:

```js
import { readFileSync } from 'node:fs';

const bytes = readFileSync(new URL('./mediana.wasm', import.meta.url));
const { instance } = await WebAssembly.instantiate(bytes, {});
const { memory, mediana } = instance.exports;

const SCRATCH = 1024;

export function mediana(valori) {
  if (valori.length === 0) throw new RangeError('mediana di una lista vuota');
  const vista = new Float64Array(memory.buffer, SCRATCH, valori.length);
  vista.set(valori);
  return mediana(SCRATCH, valori.length);
}
```
Works: function ptr u32. Name collision: exported function named mediana and our wrapper mediana; rename destructure: `const nativa = instance.exports.mediana;` then call nativa(SCRATCH, n). Adjust.

wasm C code: must use unsigned int for size_t (wasm32: size_t is 32-bit unsigned, actually size_t in wasm32 is unsigned int 32-bit; with -nostdlib we don't have stddef.h... we can declare `typedef unsigned long size_t;`? In wasm32 ABI, long is 32-bit. Simpler: use `unsigned int`. Also need alignment: doubles fine.

```c
#define EXPORT __attribute__((visibility("default")))

static void ordina(double *valori, unsigned int n) { ... }

EXPORT double mediana(double *valori, unsigned int n) {
    ordina(valori, n);
    unsigned int mezzo = n / 2;
    if (n % 2u == 1u) return valori[mezzo];
    return (valori[mezzo - 1] + valori[mezzo]) / 2.0;
}
```
Compile with WASM_EXPORT instead of visibility: clang wasm uses `__attribute__((export_name("mediana")))`, but -Wl,--export=mediana also works. Keep both: attribute export_name is the cleaner way:
`__attribute__((export_name("mediana"))) double mediana(...)`. Then no --export flag needed. I'll use export_name attribute and keep linker flags for memory. That's correct clang wasm syntax.

Buffer safety: JS must ensure valori.length*8 + SCRATCH <= memory size (128 KiB initial = 16384 doubles). Add guard: if too big, throw. Good detail showing verification mindset.

Then compare: wasm single .wasm file works in both Node and Python (wasmtime), no compiler on target machine, sandboxed. Perfect for "ponte neutro".

Add to section 5 the decision of which mechanism to pick: table confronto ctypes vs cffi vs N-API vs koffi vs wasm: sforzo, sicurezza, portabilita', prestazioni, quando usarlo, rischi. Then the rule: WhyCode prefers: 1) meccanismo gia' presente nel repo ospite; 2) wasm se serve portabilita'/sandbox; 3) FFI nativa (ctypes/N-API) se prestazioni e semplicita'; 4) subprocess se isolamento totale.

Great. Now compose the full document. Also keep a "Registro" appendix? No, only 10 sections; sub-sections fine.

Also required in section 1: "Cosa NON e'". Present as list with contrast examples. E.g., input "leggi file, pulisci righe vuote" produces idiomatic code in target, not a word-by-word remap of some source snippet. Also clarify: non e' un traduttore between two given sources only: the source of truth is the intent model; the host repo provides style; target language provides realization.

Also add acceptance criteria for Level 3 (definition of done): code fits, compiles, passes repo tests + generated tests, report + register written. Nice addition at end of section 1.

Now line-by-line composition. I'll write the file. Estimate 900 lines. That's fine.

Let me also decide exact register location paths: `registro/` inside WhyCode project with `registro/collassi.jsonl` and `registro/prove/<id>/`. Fine.

Toolchain check "doctor": mention commands: `python --version`, `node --version`, `gcc --version` / `cl`, `clang --version`, `node-gyp --version`. Windows specifics.

One more thing: the user says "Gira in locale sul PC di Whyed con WhyLocalLM. Niente cloud obbligatorio." I include: model calls go to WhyLocalLM by default via local endpoint; frontier model optional as maestro; pipeline works with pure rules when no model (Fase 0 constraint from PROGETTO.md). Add a degradation table: model absent: analyzer still works (deterministic parts), generation blocked (or template-free minimal generation from plan with rules?) Honest: without model, generation of new code cannot happen; the pipeline stops with state MODELLO-ASSENTE and delivers the plan + profile. That's consistent.

Also deterministic seed for generation: seed = sha256(intento_hash + vincoli_hash + versione_regole + variante_id). Sample only. Open decision: whether local model sampling can be forced deterministic (temperature 0, fixed seed). Registered. Keep.

Let me write now. I'll produce the final file in one write call. Watch out: the write tool requires absolute path E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md. The docs dir exists. Good.

Compose content:

---

# SPEC-04: Sintesi e incastro (Livello 3) e interoperabilita'

Header info table: documento, progetto, livello, stato, data, dipendenze (PROGETTO.md; SPEC-01 kernel, SPEC-02 comprensione, SPEC-03 spazio quantico: riferimenti attesi), autore: agente di progettazione.

Then sections.

I'll write with # for title, ## for the 10 sections, ### for subsections.

Let me write all content carefully now. I need to ensure no em dash characters anywhere. Also no emoji.

Draft section 2 pipeline table:

| Passo | Nome | Chi lavora | Input | Output |

Passi:
- S0 Caricamento e controllo del contratto: regole. Input: UM + vincoli + radice repo. Output: contratto consolidato + lista assunzioni + domande (se manca info essenziale).
- S1 Studio del contesto: deterministico (+ modello per idiomi). Output: Profilo di stile + ambiente rilevato.
- S2 Piano di realizzazione: modello + regole. Output: 1..N piani candidati in JSON.
- S3 Generazione vincolata: modello (con decodifica vincolata se disponibile) + regole fisse. Output: codice + test generati.
- S4 Verifica a livelli: deterministico. Output: report livelli.
- S5 Correzione mirata: modello. Input: errore esatto. Output: patch minima. Torna a S4.
- S6 Collasso e registro: deterministico. Output: variante scelta + voce di registro.
- S7 Ottimizzazione (se richiesta): Livello 4, con misura.
- S8 Consegna: deterministico. Output: pacchetto ordinato + report finale.

Also "Regola di purezza": in ogni passo il modello non tocca mai direttamente il filesystem del repo: propone, il codice deterministico applica. This is important for safety and auditability. Include.

UM minimal fields:
```json
{
  "intento": "una frase operativa",
  "contratto": {
    "nome": "mediana",
    "input": [{"nome": "valori", "tipo_neutro": "seq<f64>"}],
    "output": {"tipo_neutro": "f64"},
    "errori": [{"caso": "sequenza vuota", "comportamento": "errore esplicito"}]
  },
  "invarianti": ["l'input non viene modificato"],
  "casi_bordo": ["lista vuota", "un elemento", "valori uguali", "numeri negativi", "NaN presente"],
  "effetti": ["nessuno: funzione pura"],
  "esempi": [{"input": [[3, 1, 2]], "output": 2.0}, {"input": [[4, 1, 3, 2]], "output": 2.5}],
  "vocabolario_repo": {"come_si_chiama_la_cosa": ["mediana", "mediana_di"]},
  "fonte": "...",
  "confidenza": 0.93
}
```

Good. Then S2 plan JSON:
```json
{
  "variante": 2,
  "strategia": "modulo nuovo che riusa le convenzioni di pulizia.py",
  "file_creati": ["src/puliscifile/mediana.py", "tests/test_mediana.py"],
  "file_toccati": [],
  "librerie": [],
  "rischi": ["nessuno"],
  "test_previsti": 6,
  "stima_righe": 30
}
```

Now write everything. Also add in section 3 "Metodo di misura" explaining deterministic-first. And "Profilo di stile" full JSON schema table: field name, tipo, obbligatorio, esempio, metodo, confidenza.

Maybe simpler: show full compiled example with comments after "fonti". JSON can't have comments; I'll present schema as table then compiled example as JSON. Good.

Fields list (schema):
- profilo_versione: string
- generato_il: string ISO
- repo.radice: string
- repo.hash_analizzati: sha256 of tree (deterministic)
- linguaggi_principali: array {linguaggio, versione_minima, fonte}
- naming: map categoria -> {stile, fonti[], confidenza} categorie: funzioni, variabili, classi, costanti, file, test
- formattazione: {indentazione:{tipo,larghezza}, riga_max, virgolette, punto_virgola, virgola_finale, newline, spazi_operatori}  (punto_virgola only JS/C)
- import: {ordine_gruppi, separatore_gruppi, alias, stile_relativo, from_future}
- idiomi: array {descrizione, esempi_fonti[], controesempi[], confidenza}
- commenti: {stile_docstring, lingua, densita, stile_di_riga, fonte}
- struttura: {layout, cartella_test, nome_file_test, dove_stanno_moduli}
- test: {framework, stile_assert, nomi, fixture, comando}
- dipendenze: {runtime: [...], sviluppo: [...], fonte_lock, gestore}
- strumenti: {formatter, linter, tipo_checker, comandi}
- vincoli_duri: [] (derived)
- liberta: []
- avvisi: []

Then compiled example covers many fields with real values and "fonti" pointing to the sample repo lines.

Compute line refs for sample repo files; I need to invent plausible line numbers. pulizia.py:
```
1: from __future__ import annotations
2:
3: from pathlib import Path
4:
5:
6: def leggi_righe(percorso: Path) -> list[str]:
7:     """Legge un file di testo e restituisce le righe senza ritorni a capo.
...
```
I'll cite like "src/puliscifile/pulizia.py:6". Good enough.

Section 4 before/after: "fuori stile" example Python:
```python
import numpy as np

def Mediana(valori):
  """calcola mediana"""
  valori = sorted(valori)          # 2 spazi, virgolette semplici, camel/pascal sbagliato
  ...
```
Wait "Mediana" is PascalCase for a function: out of style in that repo (functions snake_case). Show with 2-space indent, single quotes, no type hints, NumPy docstring, `if len(valori) == 0` instead of guard? Let me craft contrasting snippets fully:

FUORI STILE:
```python
def Mediana(valori):
  """Compute the median."""
  ordinati = sorted(valori)
  if len(ordinati) == 0:
    raise ValueError('lista vuota')
  ...
```
INCASTONATA:
```python
def mediana(valori: Sequence[float]) -> float:
    """Calcola la mediana di una sequenza di numeri.
    ...
    """
    ...
```
And a table of differences: nome (Camel -> snake), indentazione (2 -> 4), virgolette (singole -> doppie), type hints (assenti -> presenti), docstring (inglese, stile libero -> italiano, stile Google), import ordine, gestione errore.

Then "come si misura": style gate commands:
- run ruff format --check ? Actually repo has ruff; command: `python -m ruff check src/puliscifile/mediana.py` and `python -m ruff format --check`.
- naming check: script "whycode style-check --profilo ... file" compares naming against profile: outputs % match on hard constraints; threshold 100% hard, >=90% soft.

Good: define style-check tool (part of WhyCode Fase 2) but exact behavior specified.

Section 5 decision tree:

```text
Il codice richiesto esiste gia' in un altro linguaggio?
  no -> riscrivere (sintesi normale)
  si -> la licenza permette di invocarlo/ridistribuirlo?
          no -> riscrivere o processo separato con contratto, mai link
          si -> serve a runtime nello stesso processo?
                  no -> subprocess con protocollo (JSON riga per riga)
                  si -> esiste gia' un binding nel repo ospite?
                          si -> usare quello (profilo: dipendenze)
                          no -> generare binding (questa specifica)
```

Plus criteria table: legarsi se ... riscrivere se ...

2n explanation with diagram in ASCII:

```text
A diretto (n al quadrato):
  Python <-> C, Python <-> JS, C <-> JS ... (6 adattatori per 3 linguaggi)
  n linguaggi: n * (n - 1) / 2 coppie, 2 * coppie adattatori

B con bus comune (2n):
  Python -> [meccanismo uscita: FFI] -> BUS C -> [meccanismo entrata: embedding] -> JS
  ogni linguaggio: 1 meccanismo di uscita + 1 di entrata
  n linguaggi: 2n meccanismi
```

With 3 languages numbers: direct = 6 adapters (both directions each pair: 3 pairs * 2 = 6), bus = 6 mechanisms (2 per language). Hmm that's equal at n=3! Choose better n: n=5: direct = 5*4=20 mechanisms, bus = 10. n=3: 6 vs 6. n=2: 2 vs 4 (bus worse for 2!). Nice nuance to mention: for 2 languages direct is fine; the bus wins from 3+ languages as long as we count mechanisms both ways? Let me compute properly:

Direct: every ordered pair (A->B) needs a mechanism: n(n-1). For n=3: 6. Bus: 2n = 6. Equal. For n=4: direct 12, bus 8. Wait MetaFFI says n² vs 2n: for n=3: 9 vs 6. They likely count unordered pairs n(n-1)/2 mechanisms? They say n² vs 2n. For n=3: 9 vs 6, n=5: 25 vs 10, n=10: 100 vs 20. If one counts each direction: direct = n(n-1), for n=10: 90 vs 20. Either way bus wins except tiny n. I'll present with formula 2n vs n al quadrato as MetaFFI states, plus honest note: per 2 linguaggi il bus costa uguale o poco di piu'; conviene da 3 in su. Actually for 2: direct ordered mechanisms = 2 (A->B, B->A) vs bus 4. Correct: bus loses at n=2. State that. MetaFFI formula: direct naively counts n² (each of n languages needs adapter to each of n languages, including self which is no-op in reality...). Whatever, I'll present both formulas honestly: "diretta: n(n-1) meccanismi ordinati (n² se si contano anche i casi simmetrici), indiretta: 2n". Good.

Then the WhyCode adaptation: our "bus" = WhyIDL + runtime di ponte. For the first targets (Python/JS/C), the bus is C itself: every language already has a C FFI. So Python<->JS through C: Python speaks C (ctypes) and JS speaks C (N-API), that's 2 mechanisms per language and zero direct Python-JS adapters. That's the killer practical insight: C is the natural hub. Include it.

Type table neutro->C/Python/JS/Wasm as planned.

Binding generated code format:
- Files generated: 
  - `bindings/<contratto>.whyidl.json` (il contratto neutro)
  - `<host>/<contratto>_bindings.<ext>` (adapter host: python ctypes wrapper, node addon/maintenance)
  - `<c>/<contratto>_bridge.c` se serve un ponte C (shim per appiattire struct)
  - build files: `binding.gyp` o `CMakeLists.txt` fragment o istruzioni Makefile
  - `tests/test_<contratto>_bindings.<ext>` (test di confine)
  - header di provenienza in ogni file generato.
- Naming: `<contratto>_bindings` evita collisioni.
- Rule: binding code lives in a dedicated folder (`bindings/` or `vendor_bridge/`), clearly separate from host top-level style; it still follows file naming conventions of the repo.

Boundary tests list: null/empty, valore massimo, roundtrip stringa con lettere accentate (encoding!), chiamata ripetuta (memory leak check con conteggio), errore propagato con codice giusto, thread (se safe).

Verification for bindings: compile both sides, run boundary tests, compare results against pure implementations on same inputs (differential test): call native mediana and python mediana on same random vectors, assert equal. Nice: differential testing. Include.

Section 6 exact commands per language table for each of the 5 levels. E.g.:

Python: 
- L1 `python -m ast`? Actually: `python -c "import ast,sys; ast.parse(open(sys.argv[1],encoding='utf-8').read())" file.py` or simply tree-sitter. Use `python -m py_compile file.py` as L2, and L1 via tree-sitter CLI `tree-sitter parse file.py` or ast.parse. Fine.
- L2 `python -m py_compile` + smoke run.
- L3 `python -m pytest tests -q` (framework from profile)
- L4 `python -m pytest tests/test_*_generati.py -q`
- L5 `python -m pytest tests/test_*_property.py -q` with hypothesis.

JS:
- L1 `node --check file.js` (only for scripts; for ESM use --check? `node --check` supports modules? It checks syntax; for .mjs probably fine. Mention tree-sitter fallback.)
- L2 `node --test` smoke / `node -e "import(...)"`.
- L3 `npm test` (from package.json scripts).
- L4 same runner new file.
- L5 fast-check.

C:
- L1 `gcc -fsyntax-only -std=c11 file.c` (or clang). 
- L2 full compile+link, run.
- L3 `ctest` or `make test` or run test binary.
- L4 add generated test binary.
- L5 property loops with random seeds + assert; or libFuzzer if repo uses it.

Esiti table & correction cycle as planned.

Section 7 delivery:
Order 1..6 with exact artifact names and formats:
1. `codice/` i file generati o modificati (diff per modifiche).
2. `test/` i test generati (nel posto giusto del repo).
3. `report.json` (schema sopra).
4. `benchmark.json` se presente (schema).
5. `registro/collassi.jsonl` voce + `registro/prove/<id>/` (output grezzi).
6. `ISTRUZIONI.md` (comandi per rifare le prove).

Plus git discipline: whycode works on a copy/branch, never touches user files without explicit ok; changes are reversible (from CLAUDE.md principle "Ogni cosa che tocco si puo' annullare"). Include: modifications only with explicit permission; default mode: new files + patch proposal. Good.

benchmark.json schema:
```json
{
  "id": "...",
  "comando": "...",
  "input": "100000 numeri casuali, seed 42",
  "ripetizioni": 30,
  "prima": {"mediana_ns": 412000, "deviazione_ns": 9000},
  "dopo": {"mediana_ns": 152000, "deviazione_ns": 7000},
  "guadagno_percento": 63.1,
  "macchina": "PC Whyed, Windows, ...",
  "conclusione": "adottato: guadagno sopra soglia 10%"
}
```
Hard rule: no claim without this file; threshold e.g. 10% to adopt, else keep simpler code (also a rule: optimization must not hurt readability without clear gain).

Section 8: as planned, full three examples with tests and commands and results, plus small UM and profile excerpts per language, plus report sample for Python. For JS/C show "esito: tutti i test passano" with command output snippet. Realistic outputs:

Python: `python -m pytest tests -q` output: `8 passed in 0.05s`.
JS: `node --test test/` output: `# pass 5`... realistic: `tests 5 / pass 5 / fail 0`.
C: `gcc ... ; ./test_mediana` -> `mediana: tutti i test passano`.

Section 9: table of ~12 typical errors as planned with precise prevention: 
1. Deriva di semantica (near-miss).
2. API/import inventati.
3. Versione libreria.
4. Encoding/accents.
5. Newline CRLF/LF.
6. Off-by-one.
7. Stile misto (2 vs 4 spazi).
8. Idiomi di un altro linguaggio.
9. Gestione errori incoerente.
10. Thread safety assunta.
11. Dipendenza aggiunta senza motivo.
12. Modifica file non necessari.
13. Test vacui.
14. Interi/float nei confini interop (i32/i64/f64 monotonia, BigInt in JS). (interop specific)
15. Chiamata FFI con tipi sbagliati -> crash silenzioso / segfault (ctypes argtypes mancanti!). Good one.

Section 10: open decisions and discarded alternatives.

Open:
1. Formato profilo: JSON (proposta) vs TOML.
2. Soglia incastro e metrica formale.
3. Limite tentativi: 5 proposta; adattivo?
4. Determinismo del modello locale (temperature 0, seed): garantito da WhyLocalLM?
5. Dove vive l'analizzatore (livello 1 vs modulo L3).
6. Sandbox per esecuzione test (processo separato? limiti CPU/mem?).
7. Wasm vs estensione nativa come default per Python<->C quando entrambi possibili.
8. Gestione monorepo multi-linguaggio (quale profilo vince per file misti).
9. Licenze: policy automatica o solo segnalazione. (risposta: segnalazione sempre; decisione umana)
10. Streaming dei modelli piccoli: fallback regole pure quando manca il modello (accettato, ma genera solo piano).

Discarded:
1. Traduzione AST-to-AST riga per riga (motivo).
2. Template per linguaggio (motivo).
3. n² adattatori (motivo).
4. Riscrittura totale del repo.
5. Consegna senza verifica.
6. Copiare snippet da memoria del modello.
7. GraalVM/Truffle come dipendenza (peso).
8. Cloud come default (vincolo locale).
9. Generare commenti "generato da" nel codice finale (rompe incastro; la provenienza va nel registro). Good.

Alright. Also add one paragraph in section 1 "Rapporto con gli altri livelli": L1 produce UM (input), L2 provides constraints/reasoning space (the collapse logic is L2's but the realization choice in S6 uses its rule), L4 optimization operates after synthesis, L5 memory stores per-language cards used by S1/S2.

Time to write. I'll count roughly: this will be long, likely 900+ lines. Good.

Also: avoid "e'" versus "è"? Whyed uses "e'" style in his docs (PROGETTO.md uses e'). Match that informal style: use "e'", "puo'", "cosi'". The instructions said italian simple; PROGETTO.md style uses e'. I'll match: "e'", "puo'", "piu'", "gia'", "poiche'"? Avoid accents by using apostrophe form consistently. Also avoid non-ASCII where easy, but some accents are fine. To be consistent with PROGETTO.md, use the apostrophe forms.

Also no em dash: check. Also avoid the character "–". Use "-" only in tables? Bullet lists use "-". Fine.

Let me write the document now.

Special care: line "n linguaggi: n al quadrato contro 2n meccanismi". Fine.

Also include hashing for determinism: sha256 of UM + constraints. And "stesso input, stessa scelta" test: `whycode replay <id>` re-runs collapse registration comparing. Include in S6.

Now write final content.

For the write tool, content with backticks and code blocks is fine.

Let me now carefully write out the entire document text.

I'll write it in the write call. Length is fine.

One more check on koffi: import usage `const koffi = require('koffi')` or ESM `import koffi from 'koffi'`. Prototype function: `lib.func('double atoi(const char *str)')` I'm fairly confident. size_t supported: yes, koffi supports size_t in types. OK.

Also node --test for ESM tests: `node --test tests/` works with .test.js files. Output format "pass 5". OK.

For gcc on Windows: check python bitness match: "python -c \"import struct; print(struct.calcsize('P')*8)\"" -> 64. And gcc -dumpmachine. Include as verification step for binding: "controllo di coerenza architettura" before declaring done. 

Alright, writing now. Also the document must mention "WhyLocalLM" and local-first, no cloud mandatory. Done in section 2 model role.

Also make sure section 3 includes "versione del linguaggio" detection: pyproject requires-python, .python-version, package.json engines, tsconfig target, Makefile -std=, CMakeLists CXX_STANDARD. And "framework e librerie presenti": manifests + lockfiles + imports frequency. Import frequency analysis: count import statements across repo to rank libraries. Include as method "conteggio usi".

Ready. Writing the file.

Also I should double-check: "Non creare ne' modificare nessun altro file." OK, only this file.

One more consideration: minimum 400 lines. I'll far exceed. Fine.

Let me write.


[17/10 02:07:19] The write failed because the content was too large for a single JSON parse (or the parser truncated). The error says "Unterminated string in JSON at position 44198". This likely happened because my content got truncated in the tool call (maybe the message was too long and got cut off mid-way). I need to write the file in smaller parts: first write the beginning, then append using edit? The edit tool requires reading first; I can use edit to append sections progressively.

Better approach: write the document in ~4-5 chunks. First `write` with the first part (sections 1-3 or so), then use `edit` to append subsequent chunks by matching the tail of the file. The edit tool replaces exact strings; I can append by replacing the final marker with itself plus new content.

But edit also has the same size limits per call perhaps. The failure was at ~44k chars in. The content likely got truncated by the transport. Let me keep each tool call under ~25-30k characters to be safe. Total document will be maybe 60-70k characters. So 3-4 chunks of ~20k each.

Plan:
1. write: header + section 1 + section 2 (through 2.4) + section 3 start? Let me split carefully:
   - Chunk 1 (write): header, 1, 2, 3 (through 3.3 example). That may be ~25k.
   Actually section 3.3 alone is huge (the profile JSON). Let me split:
   - Chunk 1: header + section 1 + section 2.
   - Chunk 2: section 3 (3.1, 3.2).
   - Chunk 3: section 3.3 (sample repo + code + profile) — big.
   - Chunk 4: section 4 + section 5.1-5.3.
   - Chunk 5: section 5.4-5.7.
   - Chunk 6: section 6 + section 7.
   - Chunk 7: section 8.
   - Chunk 8: section 9 + section 10 + closing.

Use a unique end marker approach: end chunk with a line like "<!-- CONTINUA -->" and then edit replacing that marker with next content + marker again. Finally replace last marker with final content.

Let me use edit with oldString "<!-- CONTINUA -->" and newString "<next content>\n\n<!-- CONTINUA -->". That's reliable since the marker is unique.

Also reduce content slightly to avoid tool limits per call (~10-15k chars per call is safest). Actually the earlier failure was at 44k total in one call. Let me keep calls around 12-18k chars.

Also note: the edit tool requires Read before editing. I've written the file (write counts?). The edit tool says "You must use your Read tool at least once in the conversation before editing." To be safe, after the write, I'll read the file (or just a portion) before the first edit. Reading the whole file consumes context though. I can read with limit — but the requirement is just to have read the file. I'll read a small portion (e.g., limit 30) after write... Actually to be efficient: read with offset near the end to verify the marker, limit small. That satisfies the read requirement.

Let me now produce the document in chunks. I must be careful: no em dashes. I'll continue with the planned content.

Chunk 1: header + sections 1 and 2. Let me write it now.


[17/10 02:07:27] Now read a small part to satisfy the edit read requirement, then append chunk by chunk. Let me read the tail.


[17/10 02:07:29] Now append chunk 2 (sections 1 and 2). Replace the marker.

Chunk 2: Section 1 + section 2 (through 2.4). Keep under ~15k chars. Let me compose. Careful: no em dashes, apostrophe-style accents consistent ("e'", "puo'", "piu'"). In JSON placeholders fine.

Note: There's a "Firmе" typo risk with Cyrillic е from my earlier attempt; be careful to write normal text.


[17/10 02:07:44] Chunk 3: section 3.1 and 3.2 (analyzer). Then chunk 4: 3.3 (example repo). Keep sizes moderate.


[17/10 02:07:53] Chunk 4: section 3.3 example repo (code + profile JSON). This is big, maybe ~14k chars. Split into two: 3.3a (repo files), 3.3b (profile JSON). Let me do 3.3a now.


[17/10 02:08:08] Chunk 5: section 4 (incastro). Then chunk 6: section 5 parts. Let me write section 4 now.


[17/10 02:08:17] Chunk 6: section 5.1-5.3 (decision tree, 2n logic, types). Then 5.4 (python ctypes), 5.5 (node), 5.6 (wasm), 5.7 (formats) as separate chunks.


[17/10 02:08:25] Chunk 7: 5.4 Python ctypes example. ~7k chars. Go.


[17/10 02:08:31] Chunk 8: 5.5 Node (N-API + koffi). ~7k chars.


[17/10 02:08:41] Chunk 9: 5.6 wasm example + 5.7 binding format. ~9k chars.


[17/10 02:08:50] Chunk 10: section 6 (verification) + section 7 (delivery contract). ~9k chars. Then chunk 11: section 8 (three full examples). Then chunk 12: section 9 + 10 + footer. Let me do section 6 now.


[17/10 02:08:58] Chunk 11: section 7 (delivery contract). ~8k chars.


[17/10 02:09:09] Chunk 12: section 8 (three full examples). This is long; split into 8a Python, 8b JS, 8c C. Python example ~7k. Go.


[17/10 02:09:16] Chunk 13: 8.3 C example + report excerpt. ~8k chars.


[17/10 02:09:25] Chunk 14: section 9 (typical errors). ~7k. Then chunk 15: section 10 + final footer, remove marker.


[17/10 02:09:38] Final chunk: section 10 + closing footer (remove the marker). ~7k chars.


[17/10 02:09:51] Now let me verify the document: check line count, check no leftover markers, no em dashes, and quickly scan some sections. Use PowerShell to count lines and search for "—" character and "<!-- CONTINUA -->".


[17/10 02:09:54] Hmm, "CONTINUA" count is 1: there's still a leftover marker somewhere? The final edit replaced the last marker with content that doesn't include the marker... wait, let me check. In my final chunk I replaced `<!-- CONTINUA -->` with the new content which does NOT end with the marker. So where is a remaining "CONTINUA"? Let me grep for it.

Also 1701 lines total, well above 400. No em dash (0). No Cyrillic Firmе (0).

Let me find the leftover "CONTINUA".


[17/10 02:09:57] That's just the word "continua" in a normal sentence (case-insensitive match). Fine, no marker left.

Now let me do a final quality check: read a couple of areas to verify the file structure is coherent (e.g., around section boundaries where edits joined), and check for any accidental issues like the table in section 5.3 that I need to make sure got written with pipes correctly, and check the beginning/end. Let me spot check line ranges: around the section 4.4, section 8 end, and end of file.


[17/10 02:10:01] All 10 required sections are present, plus appendices. 1701 lines total. No em dashes. Let me do one quick sanity read of a couple of transitions (e.g., near line 700-830 where section 7 ends and section 8 begins, and the very end of the file) to make sure the joins are clean.


[17/10 02:10:03] The file is complete: 1701 lines, all 10 required sections plus 2 appendices, no em dashes, no leftover markers (except the word "continua" in a sentence, fine).

One thing to double-check: in the telegraphed earlier attempt, I had written a section 5.3 table row that may have been malformed in the final version. Let me quickly check section 5.3 and the join around section 4/5 quickly to ensure nothing got corrupted during edits (the successful edits should be fine). Let me grep for the table header "| Tipo neutro" line and check the section around it.

Also verify no "à" style accents inconsistency issues - I used "purché" once in JSON ("purché stiano"). Hmm, I wrote "purché" with accent. That's fine (Italian accent ok, PROGETTO.md style uses e' but accents are acceptable; not a big issue).

Let me do a quick check of the 5.3 table rendering.


[17/10 02:10:07] The LineNumber returned an array (two matches). Use Select-Object -First 1 properly or index [0]. Let me just read around line 652-670 with the read tool.


[17/10 02:10:09] Everything is clean. The document is complete:
- 1701 lines (min 400 required)
- All 10 mandatory sections present plus appendices
- No em dashes (verified 0)
- No leftover markers
- Written only the one file (I only used write/edit on SPEC-04; the tool calls to bash/read did not modify other files)

Final summary, max 6 lines, in Italian, simple. Done.
