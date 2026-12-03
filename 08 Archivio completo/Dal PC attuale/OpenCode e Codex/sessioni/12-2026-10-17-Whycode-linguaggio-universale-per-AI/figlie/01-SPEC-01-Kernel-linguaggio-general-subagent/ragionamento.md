# Ragionamento interno: SPEC-01 Kernel linguaggio (@general subagent)


[17/10 02:03:49] Let me start by reading the PROGETTO.md file to understand the vision, architecture, and constraints before writing the kernel specification.


[17/10 02:03:51] Now I understand the vision. Let me check the docs directory to see if it exists and what's in it.

Let me think about the specification document. It needs to be:
- In Italian, simple and short sentences
- No em dashes, no emoji
- At least 400 lines
- Very detailed with tables, real code examples, exact formats
- Another agent can implement the kernel from this document alone

Structure:
1. Scopo del kernel e posto nell'architettura
2. Grammatica formale completa in EBNF (numbered rules)
3. Nine universal concepts: valore, tipo, funzione, flusso, effetto, dato, vincolo, intenzione, test
4. Minimal universal type system
5. Units and modules
6. Progressive examples (at least 12)
7. Errors and diagnostics with codes K-001, K-002...
8. Extension rules and dialects
9. .why file format
10. Kernel tests
11. Open decisions and discarded alternatives

Golden rule: the kernel NEVER contains the name of a specific language. So my document must be extremely careful: it's a spec ABOUT the kernel, so mentioning languages in the "discarded alternatives" section is probably OK (Racket, Rhombus are referenced in PROGETTO.md). Hmm, but wait: the rule says "nel kernel non compare MAI il nome di un linguaggio specifico". The kernel is the thing being specified, not the spec document. But section 10 says "come si verifica che il kernel non contenga linguaggi specifici (test automatico che cerca nomi di linguaggi nel kernel)". So there's a test that scans the kernel files (the grammar, keywords, etc.) for language names.

So the spec document itself can mention Racket/Rhombus in section 11 (alternatives discarded), but the kernel grammar itself must not contain language names. I should be careful in the grammar keywords: INTENTO, VINCOLI, etc. are fine (Italian words, universal concepts). Type names: NUMERO, TESTO, BOOLEANO... universal. But no "Python", "JavaScript", etc. Only in section 11 where we discuss alternatives (that's meta-discussion, not kernel content).

Actually wait, let me re-read: "REGOLA D'ORO DEL KERNEL (dal progetto): nel kernel non compare MAI il nome di un linguaggio specifico (niente Python, niente Java, niente JS). Solo concetti universali validi per qualunque linguaggio, presente o futuro. Tutto cio' che e' specifico vive nei dialetti."

So the kernel itself (its grammar, keywords, built-in concepts) must not contain language names. The spec document describes the kernel. Section 11 asks for "Decisioni aperte e alternative scartate con motivazione (stile S-espressioni vs blocchi, ecc.)" - here comparisons to Racket/Rhombus would be natural to mention since PROGETTO.md itself mentions them. I think it's fine to mention language names in the meta sections (11 mostly, maybe a note in 10 about the forbidden-words list which will contain language names as data for the test). Actually, the test in section 10 needs a list of forbidden words, which would include language names. That's fine, it's about the test, not the kernel.

Let me now design the kernel language itself. Key decisions:

**Syntax style**: Blocks (like the PROGETTO.md's illustrative example), lightweight. Keywords in Italian? The project is written in Italian, Whyed is Italian, the example in PROGETTO.md is:

```
INTENTO  leggi il file, pulisci le righe vuote, scrivi il risultato
VINCOLI  linguaggio di uscita: quello del repo; stile: quello del repo; test: fornisci tu
USCITA   codice che compila, test che passano, benchmark registrato
```

That's illustrative. But the kernel grammar should be concrete. Keywords in Italian uppercase? Or lowercase? Let me decide: keywords lowercase Italian (valore, tipo, funzione, flusso, effetto, dato, vincolo, intenzione, test) — nine concepts. Hmm, but Italian words as keywords... The document says "Nel kernel non compare MAI il nome di un linguaggio specifico". Italian keywords are universal concepts, fine.

Actually, wait. Let me think about who will implement this. The kernel will be written in .why files. Keywords: I'll propose lowercase keywords mapped to the nine concepts plus structural words. Let me design a clean grammar:

- `valore` — binding/value declaration: `valore x = 5`
- `tipo` — type declaration: `tipo Positivo = numero con x > 0`
- `funzione` — function: `funzione somma(a: numero, b: numero) -> numero { ... }`
- `flusso` — control flow: `flusso { se ... allora { } altrimenti { } }` or per-each, while...
- `effetto` — effects: `effetto io`, `effetto stato`, `effetto errore`
- `dato` — data: `dato Punto { x: numero, y: numero }`
- `vincolo` — constraint: `vincolo somma(a,b): risultato > a`
- `intenzione` — intent: `intenzione "..." { ... }`
- `test` — test: `test "..." { ... }`

Structure: blocks with braces `{}`. Expressions with infix operators. Types: primitives `numero`, `testo`, `booleano`, `vuoto`, maybe `numero` and `decimale`? Let me think: minimal universal primitives. Universal means valid for any language. Numbers: `numero` (integer) and `decimale` (decimal/fractional). `testo` (text), `booleano` (boolean), `vuoto` (unit/void), `nulla` (nothing/null). Also maybe `bytes`? `dati`? Hmm. Let me keep: numero, decimale, testo, booleano, vuoto, nulla... Actually "vuoto" is the type of no value (unit), "nulla" is absence. Let me think about generality:

Primitives universali:
- `numero` (intero): integer
- `decimale`: fractional
- `testo`: text
- `booleano`: true/false — `vero`/`falso`
- `vuoto`: unit (result of effectful operation with no value)
- `nulla`: absence of value (like null/nil/none) — but many languages ban null... still universal as concept. Perhaps make it `opzionale<T>` instead and `nulla` as the value. Let me include both: type `opzionale<T>` and literal `nulla`.

Composite types:
- lista<T> (list)
- mappa<C, V> (map)
- insieme<T> (set)
- coppia<A, B>? maybe not needed
- opzionale<T>
- risultato<T, E> (result for error handling)
- funzione<T...> -> T (function type)

Opaque types (for dialects): `opaco Nome` — dialect-defined types.

Type inference: minimal: local inference for `valore x = expr` (no annotation needed), function params must be annotated, return type must be annotated. Or infer if body available? Minimal: annotate params and returns explicitly; locals inferred.

Effects: the kernel has effect annotations. `effetto io`, `effetto stato`, `effetto errore`. Functions declare effects: `funzione saluta(...) -> testo effetto io { ... }` or a separate syntax: `effetti: io, errore`. Extra functions: `effetti { io }`? Let me design: after the return type, optionally `effetti [io, stato, errore]`. Pure functions have no efectos clause.

Flow: `flusso` block containing: `se condizione allora { } altrimenti se ... { } altrimenti { }`, `per ogni x in lista { }`, `mentre condizione { }`, `ripeti n volte { }`? Match: `scelta x { caso 1 { } caso 2 { } altrimenti { } }` — universal concept (switch/match). Return: `dai espressione`? Or `ritorna`. Hmm. Let me use `ritorna` — wait, "ritorna" is fine. Or `dai` which is shorter. I'll pick `ritorna` for clarity... Actually let me keep it simple and unambiguous: `ritorna`. Also `interrompi` (break) and `continua` (continue).

Errors: `prova { } se errore (e) { }` — try/catch. Or use risultato<T,E> instead. Provide both: `solleva errore("...")` and `prova ... se errore`. Universal concepts.

Constraints: `vincolo nome(parametri) { afferma condizione, messaggio }` — constraints are pre/post conditions expressed universally. E.g.:

```
vincolo somma_positiva(a: numero, b: numero)
  afferma a >= 0 e b >= 0
  risultato > 0
```

Hmm, let me design: constraints attached to functions or standalone assertions:

```
vincolo nome {
  afferma espressione, "messaggio"
}
```

And `afferma` (assert) inside any block. Also invariants: `invariante` inside loops? Keep minimal: `vincolo` block with `afferma` statements, and constraints can reference `risultato` to talk about function result. And `vale` for the return value? Let me define: in a function, `risultato` refers to the value to return.

Intention: `intenzione "descrizione" { ... }` — a block that declares intent in natural language, containing the code that realizes it. This is the AI-native part: natural language intent + constraints, the system can realize it. Intent has `obiettivo`, `vincola`? Let me design:

```
intenzione pulire_file(cammino: testo) -> testo
  obiettivo "leggere il file, togliere le righe vuote, restituire il testo"
  vincoli { effetto solo io; memoria massima 10 MB }  // hmm
  ...
```

Maybe simpler: `intenzione` declares goal in natural language, optionally with `realizza { ... }` body containing a partial or complete implementation, or `genera` marker meaning "let the system realize this". Since kernel must be implementable offline without model (Phase 0: "regole pure"), the kernel defines the syntax and semantics: `intenzione` is a declaration that the rest of the system (levels 1-4) will realize; if a body is provided, it must match the intent contract; if no body, it is a hole to be filled ("buco dichiarato" / `realizza` da fare).

Test: 

```
test "somma di due numeri" {
  verifica somma(2, 3) uguale 5
}
```

`verifica` assertions: `uguale a`? Let me use: `verifica espressione uguale espressione` and `attendi` for expected errors: `verifica errore { ... }`. And `non_uguale`, `maggiore`, `minore`? Minimal: `uguale` and `diverso` + `vero`. Keep: `verifica <espressione>` (must be booleano), `verifica <espressione> uguale <espressione>`, `verifica <espressione> diverso <espressione>`, `verifica errore <chiamata>`.

Modules: file = modulo. Header: `modulo nome versione 0.1` maybe `modulo nome { ... }`? File is the module; first line `modulo nome` optional? Let me require: first non-comment declaration is `modulo nome` with optional `usa` imports: `usa "percorso/filo.why" come alias`, `usa modulo: nome`. Versioning: `modulo nome grammar 0.1`? The grammar version: `#grammatica 0.1` as a pragma comment maybe. Let me design: `usa "../altro.why" come altro` and exports: `esporta funzione ...` or by default everything public? Decide: top-level declarations are private unless marked `pubblico`. Hmm, simpler: all top-level declarations tilde are public by default, `privato` marks private. Or Racket-like: `fornire` (provide). Let me go: `fornisce somma, Punto` to export explicitly; everything else private. That's clean, deterministic, and matches "modulo" concept. Hmm, but adds friction. For a personal language, explicit export is good for correctness. I'll choose explicit: declarations are private by default, `fornisce` lists exports. Wait, but then every module needs a fornisce list. That's fine, it's one line.

Let me reconsider the keyword language. Italian keywords: valore, tipo, funzione, flusso, se, allora, altrimenti, per, ogni, in, mentre, scelta, caso, ritorna, effetto, effetti, dato, vincolo, intenzione, test, verifica, modulo, usa, fornisce, opaco, afferma, prova, errore, solleva. This is coherent with Whyed (Italian speaker) and with PROGETTO.md's illustrative INTENTO/VINCOLI example (Italian). 

Comments: `#` single line? The example .why file... Let me use `#` for line comments and `#* ... *#`? Or Italian-flavored? Keep `#` and `#[ ... ]#`? Let me do: line comment `# ...`, block comment `#* ... *#`. Config-file style, simple.

Actually wait, maybe `( )` comments would be weird with blocks. `#` is fine (shell/Python-ish, but it's a comment char, universal). Fine.

Whitespace-insensitive, braces for blocks, newlines not significant (except maybe statement separation: semicolon or newline? Decide: statements separated by newlines, no semicolons; but allow `;`? Simpler: newline-separated, semicolon optional as separator. Hmm, for EBNF precision, let me define: statements end at newline or `;`. That's common (Ruby-like). But two statements on one line need `;`. Deterministic and simple.

Operator precedence table: 
1. parentesi ( )
2. chiamata `( )`, accesso `.`... wait do I need member access? For `dato` fields: `punto.x`. Yes: field access `.`, indexing `[ ]`.
3. unario `non`, `-`
4. `*` `/` `%`
5. `+` `-`
6. `==`... Italian ops? Let me keep symbolic operators: `+ - * / %`, comparisons `uguale a` as word-ops? Mixing words and symbols is awkward. Choose: symbolic for math: `+ - * / %`, comparison: `== != < <= > >=`? But with Italian keywords, symbolic comparisons are fine and universal (they're math symbols). `e`, `o`, `non` for boolean (Italian words, avoid `&&`/`||`). Concatenation: `+` works for testo? Define `+` on testo as concatenation? Some languages do, some don't... Universal: text concatenation operator `&`? To keep it predictable: `+` for numbers (numero+numero, decimale mapping), text concatenation via built-in `unisci(a, b)`? Hmm. Let me define operators per type: `+` defined on numero, decimale, and testo (concatenation). That's common enough (JS, Go, Java). OK.

Precedence (low to high):
1. `o`
2. `e`
3. `non` (unary)
4. `== != < <= > >=`
5. `+ -` (binary) and `&`? drop `&`
6. `* / %`
7. unary `-`
8. postfix: call `()`, index `[]`, field `.`, cast? 
9. primary

Assignment: only in `valore` declarations (immutable by default). Mutable: `variabile` keyword? For `effetto stato` we need mutation: `varia x = 5` … `x = x + 1`? Let me define: `valore` immutable, `variabile` mutable. Assignment statement: `x = expr`. That's universal.

Actually for flow constructs also: `per ogni x in lista`, `mentre`, and `ripeti n { }`? Keep three: `mentre` (while), `per ogni` (for-each), `scelta` (match). Skip C-style for. Good: universal and minimal.

`ripeti` — skip. Match `scelta expr { caso valore { } caso altro { } }` with optional default `altrimenti { }`.

Now: nine concepts mapping to keywords:

| Concetto | Keyword | Cosa fa |
|---|---|---|
| valore | `valore` | binding di un valore (immutabile), `variabile` for mutable |
| tipo | `tipo` | dichiarazione di tipo (alias, unione, raffinato) |
| funzione | `funzione` | definizione di funzione |
| flusso | `se`, `mentre`, `per ogni`, `scelta`, `ritorna`, `interrompi`, `continua` | controllo del flusso |
| effetto | `effetti`, `prova`/`solleva`, `legge`, `scrive` | I/O, stato, errore |
| dato | `dato` | struttura di dati con campi |
| vincolo | `vincolo`, `afferma` | condizione che deve valere |
| intenzione | `intenzione`, `obiettivo` | cosa si vuole ottenere, in linguaggio naturale |
| test | `test`, `verifica` | verifica eseguibile |

I/O built-ins: `leggi_testo(cammino)`, `scrivi_testo(cammino, testo)`, `mostra(testo)` (print), `chiedi(testo)` (input). These are universal I/O concepts, effect-tagged: `effetto io`.

Errors: `solleva errore("msg")`, `prova { } se errore (e) { }`, error value has `e.messaggio`. Type: `risultato<T, E>`? and error type `errore` as a dato. Keep: `errore` is a built-in dato with field `messaggio: testo`. `risultato<T>` type: `riuscito(v)` or `fallito(e)`. Hmm, this adds complexity. Minimal approach: errors via `prova/se errore` + `solleva`, and `opzionale<T>` for absence. Skip `risultato<T,E>` from kernel v0.1? But many languages use result types... kernel minimal: choose `prova/se errore/solleva` (homogeneous to many languages) and `opzionale<T>` with `nulla`. That's enough for the kernel. Dialects can add result types. OK wait, but the "type system minimal universal" section: primitives + composites (lista, mappa, insieme, opzionale, funzione) + opachi. Let me include `risultato<T, E>`? Hmm, I'll include it as composite since error-as-value is a big universal pattern and the spec wants completeness. Actually, let me keep kernel small but include both mechanisms? No: two mechanisms to return errors is confusion. Decision: kernel uses exceptions-style (`prova`, `solleva`) as the ONE error mechanism; `opzionale<T>` for no-value. `risultato` stays out, noted in section 11 as discarded alternative (or dialect extension). Good, that's a nice "decisione aperta/scartata" entry.

Units: numbers with units? "Unita' e moduli" in the required structure means: section 5 title is "Unita' e moduli: nomi, import tra file .why, versionamento della grammatica, compatibilita' futura". Ah, "unita'" = compilation units (files), not measurement units. OK: section 5 is about modules/files/naming/imports/versioning.

But measurement units (metri, secondi) could be a type feature... not required. Could mention in open decisions. Maybe add to section 4? "tipi misurati"? Skip, mention in 11 as future extension. Hmm, actually WhyObliter measures things; units of measure could matter for the ecosystem. I'll put it in section 11 open decisions.

Grammar EBNF numbered rules: every rule numbered. Let me write full EBNF:

```ebnf
(* Regola 1 *) file = { commento }, dichiarazione_modulo, { commento | import }, { commento | dichiarazione }, EOF ;
```

Hmm, let me be careful and systematic. Let me write EBNF with numbered comments like `R-001`. The spec says "Ogni regola EBNF numerata" — numbered rules. I'll use `R-001:` prefix style: 

```
R-001  file            = spazi, [ modulo ], { spazi, ( import | dichiarazione ) }, spazi ;
```

Let me draft the full grammar carefully:

Terminal tokens:
- spazio = " " | "\t"
- a_capo = "\r\n" | "\n"
- commento_riga = "#", { qualsiasi - a_capo }, (a_capo | EOF)
- commento_blocco = "#*", { qualsiasi - "*#" }, "*#"

Identifiers: letter (lowercase/uppercase including accented?) then letters/digits/underscore. Italian accents in identifiers? Allow Unicode letters, exclude whitespace/punct. Keep: Unicode letter or `_`, then letters, digits, `_`. Keywords are reserved: cannot be used as identifiers.

Literals:
- numero: digits with optional `_` separators, optional sign is unary op. `[0-9][0-9_]*`
- decimale: `[0-9][0-9_]* . [0-9][0-9_]*` optional exponent `e[+-]?digits`
- testo: `"..."` with escapes `\n \t \" \\ \uXXXX`.
- booleano: `vero` | `falso`
- nulla
- lista literal: `[ e1, e2 ]`
- mappa literal: `{ chiave => valore, ... }` — hmm braces conflict with blocks? In expression position, `{` after `=>`... risky. Use `mappa { "a" => 1 }`? Or Italian: `{ "a": 1 }`? Let me avoid ambiguity: map literal uses `@[ k => v ]`? Ugly. Alternative: no literal syntax for maps/sets; construct via built-ins `mappa_vuota()`, `insieme_da(lista)`. Lists get literal `[ ]` (unambiguous always). Sets: `{ }` could work in expression position but ambiguous with blocks in some contexts... In expression position after `=`, `{` is unambiguous actually. But inside blocks, `valore s = {1, 2}` — the parser sees `{` in expression position, fine. Ambiguity arises for zero-arg... there is no block-expression, so `{` in expression position is always a set? Blocks only appear after keywords (`funzione ... {`, `se ... {`). So `{1, 2, 3}` as set literal in expression position is parseable. BUT visually confusing. The "regola d'oro" and clarity matter. Decision: list literal `[a, b]`, map literal `{ k => v }` in expression position (distinguished by context), set via built-in. Hmm, but I want EBNF uniqueness without context sensitivity ideally... Expression-position `{` = map. `=>` distinguishes? `{k => v}` has `=>`. A map literal with one entry vs block? Block never appears where an expression is expected. It IS context-sensitive-ish but standard approach. 

Alternative cleaner: use Italian keywords: `lista [ ... ]`, `mappa { ... }`? Marked literals! `mappa { "a" => 1, "b" => 2 }`, `insieme { 1, 2, 3 }`, just `[ ]` for list. Keywords make it unambiguous and readable. But verbose. Hmm. Let me think about aesthetics:

```
valore prezzi = mappa { "pane" => 2, "latte" => 3 }
valore priorita = insieme { alta, media, bassa }
valore numeri = [1, 2, 3]
```

That's quite readable, fully unambiguous (keyword-led), easy to parse (keyword decides kind), and in the spirit of "leggibile". I'll adopt marked literals for mappa and insieme, plain `[]` for lista. And empty list `[]`. Tipo: `lista<numero>`, `mappa<testo, numero>`, `insieme<testo>`.

Actually, wait: should I even have sets in the minimal kernel? "dato" concept covers structs. Sets are common. Keep sets, they're small. OK.

Statements:
- dichiarazione_valore: `valore x = expr` / `variabile x = expr` (variabile optional type annot: `variabile x: numero = 0`)
- assegnazione: `x = expr` (only for variabile / on fields? mutation of field `punto.x = 3`? keep: assignable targets: identifier, field path, index)
- espressione_stmt: any expression as statement (function calls)
- ritorna: `ritorna expr` or bare `ritorna`
- se, mentre, per ogni, scelta
- afferma: `afferma expr` with optional `, "msg"`
- interrompi / continua
- prova: `prova { } se errore [ (nome) ] { }` with optional final `sempre { }`? (finally). Include `sempre` (finally)? Universal concept. Include it. Hmm, minimal... Java/Python/JS all have finally. Include.
- solleva: `solleva errore("msg")` — expression or statement? Make `solleva` a statement: `solleva errore("msg")`. Hmm, in expression positions you sometimes want it... keep statement-only, minimal. Wait `solleva` could be expression `solleva errore("msg")` of type bottom `mai`. Include type `mai` (never)? Minimal type theory would have bottom... Keep it out of user-visible types; `solleva` is a statement. OK decision.

Declarations (top-level):
- modulo: `modulo nome` (must be first non-comment line? or optional?). Let me require: a file may start with `modulo nome` — if absent, module name = file name. Simpler: optional. Version: `modulo nome versione 0.1`? The "versionamento della grammatica" section: syntax version pragma `# grammatica 0.1` as comment-pragma at top? Let me define pragma: `#!grammatica 0.1`? Hmm. Or in modulo line: `modulo nome (grammatica 0.1)`? Let me choose: the module header can pin grammar version: `modulo nome grammatica 0.1`. If absent = latest. Compatibilità futura rules: minor versions backward compatible, major may break; a file without pin gets "compatibile" warnings... define carefully in section 5.
- usa: `usa "percorso.why" come alias` — path string, alias identifier. Also `usa modulo_nel_percorso`? Keep path-based only.
- fornisce: `fornisce nome1, nome2` export list. Also clause-based: `fornisce funzione, dato`? No: explicit names.
- funzione: `funzione nome(p: tipo, q: tipo = default) -> tipo effetti [io, errore] { ... }` — optional `privata`? No, default private via fornisce. Doc comment?
- tipo: `tipo Nome = ...` with forms: alias `tipo ID = tipo`, union `tipo Esito = riuscita | fallita(errore)`, refined `tipo Positivo = numero dove x > 0`. Refined types use `dove` (where) with a constraint expression naming the value... syntax: `tipo Positivo = numero dove valore > 0`? Need a binder name: `tipo Positivo = numero dove n > 0`? Hmm: `tipo Positivo = numero dove questo > 0`, `questo` = the value. Let me use `questo`: no wait... In Italian "che": `tipo Positivo = numero che esso > 0`. `esso`? Let me use a binder: `tipo Positivo = numero in n con n > 0`? Awkward. Cleaner: named binder via match-like: `tipo Positivo = numero vale v se v > 0`... Let me simplify: `tipo Positivo = numero dove v > 0` — implicit binder `v`? Too magic. 

Alternative: refined type syntax mirrors vincolo: 
```
tipo Positivo = numero
  vincolo valore > 0
```
with `valore` as the implicit name of the value being tested. And union variants like dato constructors. Let me define:

- alias: `tipo Nome = AltroTipo`
- refined: `tipo Nome = AltroTipo dove condizione` where `questo` refers to the value. I'll go with `questo`: `tipo Positivo = numero dove questo > 0`. Readable in Italian ("questo" = this). Good.
- union: `tipo Forma = cerchio(decimale) | rettangolo(decimale, decimale)` — constructors with parens. Named variants. Matching via `scelta` with `caso cerchio(r) { }`.

- opaco: for dialects: `opaco NomeModello` declaration? Section on opaque types: a dialect registers an opaque type: `tipo opaco Nome` (no structure visible to kernel; dialects provide operations). Syntax: `opaco Nome` as declaration. 

- dato: `dato Punto { x: numero, y: numero }` — struct with named fields, plus methods? No methods (keep functions separate; universal). Mutation: fields assignable if the binding is `variabile`.

- vincolo: 
```
vincolo somma_sicura(a: numero, b: numero)
  afferma a >= 0
  afferma risultato >= a
```
Constraints can be attached: `funzione somma(...) ... { } vincolo somma_sicura`? Or constraints reference declaration by name: `vincolo somma.somma_sicura`? Let me define: a constraint declaration may be free-standing (a named check) and a function may attach constraints via a clause: after signature, `e_vincolata_da somma_sicura`? Hmm, simpler: constraints are written INSIDE the function after the signature? No... Let me do: `vincolo` blocks can appear at top level OR inside a function/module. A constraint inside a function body applies at every return point? That's semantics-heavy. 

Simplest deterministic design: 
- `afferma expr, "msg"` = statement inside any block: if false at runtime, raises kernel error K-xxx (violazione vincolo). 
- `vincolo nome(p: tipo, ...) { afferma ... }` = named reusable condition, callable like a function returning booleano, but tagged as constraint (test runner and verifier treat them specially). Attachable: `funzione f(...) vincolato { ... }`? 

Hmm, let me make it precise and simple:

```
vincolo somma_sicura(a, b: numero) ->  -- no return, it's a predicate block
```

OK here's a cleaner idea. Two forms:
1. Inline: `vincolo espressione, "messaggio"` as a STATEMENT (like afferma but explicitly a contract; actually merge with afferma: `vincolo` and `afferma` are the same? Let me make `vincolo` the statement keyword and drop `afferma`? No, keep both? Minimal: ONE keyword. The nine concepts list "vincolo". Statement: `vincolo x > 0, "x deve essere positivo"`. If condition false: runtime violation, error K-101. That's the statement form.
2. Named: `vincolo nome(parametri tipizzati) { corpo con vincolo/ritorna }`? A named constraint is a boolean predicate: `vincolo positivo(n: numero) { vincolo n > 0, "deve essere positivo" }`. As a declaration, callable: `positivo(x)` returns booleano (vero/falso) without raising? Hmm ambiguity: does the named constraint raise or return? 

Decision: named constraint = predicate that RETURNS booleano and never raises; the body is a single expression: `vincolo positivo(n: numero) = n > 0`? That's just a function then! Indeed: `funzione positivo(n: numero) -> booleano { ritorna n > 0 }`. So named constraints as separate declarations are redundant... unless they carry pre/post roles. 

FINAL decision for kernel:
- `vincolo` is a statement: `vincolo condizione [, messaggio_testo]`. Semantics: if condition false at runtime, the program stops with a violazione del vincolo error (K-101), message included. This is assert/contract.
- Constraints attach to functions as pre/post via `prima`/`dopo` blocks in the function signature? That adds complexity. Alternative: pre/post expressed as ordinary `vincolo` statements at the start of the body (pre) and `vincolo` before ritorna (post). It's a convention, not syntax. But better: `risultato` name available at return validation: add clause `verifica_uscita { vincolo risultato > 0 }`? 

Hmm. Let me keep it honest and minimal: pre/post conditions are written as `vincolo` statements. For the return value, inside the body `risultato` is NOT a thing; instead post-conditions use a clause in the function:

```
funzione somma(a: numero, b: numero) -> numero
  dopo { vincolo risultato == a + b, "la somma deve essere esatta" }
{
  ritorna a + b
}
```

`dopo { }` block: kernel checks it at every return point; inside, `risultato` = the returned value. Pre-condition similarly `prima { }` executed at entry. Hmm, is this too much? It's precise, implementable, and valuable (contracts = verification). I'll include `prima` and `dopo` clause blocks on functions. Actually wait, "prima"/"dopo" as keywords... `prima { vincolo ... } dopo { vincolo ... }`. OK. This is nice: the verifier (Level 3/4) can use these as proof obligations. Good.

- Test:
```
test "nome del test" {
  vincolo somma(2,3) == 5, "2+3 fa 5"   -- hmm, using vincolo inside test?
  verifica somma(2,3) == 5
}
```
Use `verifica`: `verifica expr` or `verifica expr, "msg"`. Actually two assertion statements now (vincolo and verifica)? Both are assertions... Distinction: `vincolo` = contract of the code itself (always active), `verifica` = test assertion (only active inside test). That's a meaningful distinction. OK.

Test expectations for errors: `verifica_errore { solleva... }`? Syntax: 
```
test "errore su input negativo" {
  verifica_errore espressione_chiamata
}
```
Where the expression must raise; if it doesn't, test fails. Good: `verifica_errore chiamata`. 

- Intention:
```
intenzione purifica(cammino: testo) -> testo
  obiettivo "leggere il file, togliere le righe vuote e restituire il contenuto"
  vincoli "solo lettura del file; niente rete; stile del progetto ospite"
  realizza { ... }        -- optional
```
Structure: `intenzione nome(sig) -> tipo` then `obiettivo "..."` (required), optional `vincoli "..."` (natural language constraints, maybe multiple lines), optional `realizza { corpo }` where corpo is kernel code, optional `per { tutti | nome_dialetto }`? The intention targets a dialect/language to realize into: `verso "qualsiasi"`? Careful: kernel can't name languages. There could be a clause `verso riferimento` where riferimento is a dialect NAME (registered dialect, not a language name in kernel). Since dialects have names (opaque to kernel), `intenzione ... verso del_dialetto`. Let me define: `verso X` where X is an identifier of a dialect registered in the system or `qualsiasi`. Kernel grammar-wise it's an identifier. 

Semantics of intenzione: it's a declaration to be realized by Levels 2-3 (collapso). Without a model (Phase 0), an intenzione without `realizza` body is an unimplemented hole: the kernel reports it as "aperta" (not an error, a pending obligation). With `realizza` body, body must typecheck against the signature and satisfy vincoli. This makes the kernel usable with zero AI (regole pure). 

`realizza` — can it appear with `da_fare`? `realizza da_fare`? No: absence of realizza = da realizzare. OK.

- Effect syntax: `effetti [io, stato, errore]` in function signature and intenzione signature. Effect names in kernel: `io`, `stato`, `errore`. Also `tempo` (time/nondeterminism)? Keep three as PROGETTO.md says: "effetto (I/O, stato, errore)". Exactly three: `io`, `stato`, `errore`. 

Rules: 
- potency: pure functions (no effects clause) can only call pure functions and pure built-ins.
- `stato` = mutation of `variabile` at module level? Wait: local mutation inside a function: is that `stato` effect? If local `variabile` mutation is `stato`, nearly every loop is effectful. Decision: local mutation of local variables does NOT require effect (it's invisible outside). Effect `stato` = mutation of module-level mutable state (top-level `variabile`) or fields of a value that escapes? Simpler definition: `stato` = access or mutation of module-level `variabile` declared with `variabile` at top level. Local `variabile` needs no effect. That's clean and implementable. 
- `io` = calls to I/O built-ins: `leggi_testo`, `scrivi_testo`, `mostra`, `chiedi`, plus reader/writer of files... define exact built-in list in section 3/6.
- `errore` = the function may `solleva` or call `prova`? Hmm: `prova` catches. Effect `errore` declared by any function that uses `solleva` directly? And propagation: a function calling an error-effected function must declare `errore`? That's checked statically (conservative). And `prova` handler "consumes" the error effect for its block? Statically: try/catch handles errors, so code inside prova with se errore doesn't propagate `errore` outward if... this gets subtle. Minimal rule for kernel v0.1: effect checking is DECLARED vs USED consistency: a function's declared effects must be a superset of effects directly used in its body (built-ins and directly called functions' declared effects), EXCEPT errors raised inside `prova` blocks with a `se errore` handler are considered handled for direct raises. Unhandled called-function errors: conservative transitive rule. Define precisely in spec. Yes.

Wait, should effects be inferred instead of declared? Minimal inference: "inferenza minima" for types; for effects, let me do: declared optional; if absent, function is pure (no effects) and checker enforces. If declared, enforced. That's strict pure-by-default: good for verification culture.

Built-ins list (universal, no language names): 
- `mostra(testo) -> vuoto` (write to standard output), effect io
- `chiedi(prompt: testo) -> testo` effect io
- `leggi_testo(cammino: testo) -> testo` effect io, error on missing? raises
- `scrivi_testo(cammino: testo, contenuto: testo) -> vuoto`, effect io
- `unisci(lista<testo>, separatore: testo) -> testo` pure
- `dividi(testo, separatore: testo) -> lista<testo>` pure
- `lunghezza(lista<A>) -> numero`, `lunghezza(testo) -> numero` — generics? Built-in polymorphic. Wait, generics: does the kernel have generic functions? `funzione primo<A>(lista: lista<A>) -> A`. Universal concept. Include type parameters in function and dato declarations: `dato Cassa<A> { dentro: lista<A> }`. Yes include: parametric polymorphism (minimal: explicit <?>).
- `convergi_a_numero(testo) -> opzionale<numero>`? Parsing text to number. `numero_da(testo) -> opzionale<numero>` and `testo_da(valore) -> testo`. Names... `numero_da` / `decimale_da` / `testo_di`? Let me define: `converti(valore) -> testo`? Keep: `testo_di(x: A) -> testo` (pure, universal formatting) and `numero_da(t: testo) -> opzionale<numero>`. OK.
- lista ops: `aggiungi(lista, x) -> lista` (pure, returns new) / mutation? Kernel: lists are immutable values, `aggiungi` returns new list. Simpler semantics, no aliasing bugs. Mutable structures live in dialects (opaque). Good decision for verifiability.
- `indice(lista, x) -> opzionale<numero>`? or `contiene(lista, x) -> booleano`. `cerca`? Keep: `contiene`, `posizione`, `prendi(lista, i) -> opzionale<A>`, `scarta(lista, i)`? minimal: `prendi`, `primi(lista, n)`, `scarta_primi`? Enough: `prendi`, `aggiungi`, `contiene`, `lunghezza`, `unisci` (for lista too? `unisci(a,b)` overloaded list and text: ok define overloads clearly), `inverti`, `ordina(lista, comparatore)`. Hmm comparatore = function value `funzione(A,A)->booleano`... function values: kernel has first-class functions? Universal in modern languages. Include: function values/lambdas? Lambda syntax: `(x: numero) => x * 2`? Adds grammar. Include minimal: `azioni`? Let me name: anonymous function `(parametri) => espressione` and function type `funzione(A, B) -> C`? Wait `funzione` is already a keyword; type syntax: `funzione<A, B, C>` no... Function type syntax: `(A, B) -> C` as a type. E.g. `valore doppiatore: (numero) -> numero = (n: numero) => n * 2`. Hmm parens-type vs paren-expr ambiguity in type position: fine, parser knows position. OK include lambdas: keyword-free `(n: numero) => n * 2`. 

Map ops: `metti(mappa, k, v) -> mappa`, `ottieni(mappa, k) -> opzionale<V>`, `chiavi(mappa) -> lista<K>`, `cancella(mappa, k)`. Set ops: `aggiungi_insieme`? Overloading `aggiungi` for insieme too? `aggiungi(insieme, x) -> insieme`. OK overloading by type is fine, defined precisely in tables.

`mostra` etc. exact catalog in section 3 (effetti) and 4.

Now, the worry: scope creep. This is a spec, detail is requested ("il piu' completo e perfetto possibile", min 400 lines). So thorough built-in catalog is good.

Modules: 
- File `nome.why`. Module name = declared `modulo nome` or file stem. Import: `usa "percorso/altrо.why" come alias`. Paths relative to importing file. Cycle detection: import cycles are error K-4xx. 
- Referencing: `alias.nome`. 
- Export: `fornisce a, b, Nome`. Default private.
- Grammar version: `modulo nome grammatica 0.1`. Rules: version format MAJOR.MINOR. Kernel grammar version v0.1. A file with `grammatica 0.x` is loadable by any 0.y with y>=x (additive changes only in minor). Major bump = breaking, tool must refuse or migrate (K-501). Compatibility: new keywords only added in major; minor adds only functions/built-ins? Careful: adding keywords in minor could break identifiers... rule: identifiers that collide with future keywords: reserve? State: from v0.1, all eventual keyword words are NOT reserved in advance (impossible to know); instead "soft keywords" note... Simpler: minor releases may add new keywords only if they were not valid identifiers prior? Can't guarantee. Decision: semantic versioning for the grammar: PATCH = fixes; MINOR = additions that do not change meaning of valid programs; MAJOR = anything that could change meaning (new keywords, changed precedence). This is precise and implementable. 

Semantics of the collapso registry: kernel spec defines the FILE FORMAT for the registry? That's Level 2... The kernel spec should define what kernel guarantees; registry format maybe in section 5 "versionamento"? Not required; leave to SPEC-02. But section 1 explains the place in architecture.

Diagnostics catalog: K-001... Let me create a comprehensive list:

Lexical (K-0xx):
- K-001 carattere non riconosciuto
- K-002 stringa non chiusa
- K-003 commento di blocco non chiuso
- K-004 numero malformato
- K-005 escape sconosciuto in stringa
- K-006 separatore `_` non valido nei numeri
- K-007 parola riservata usata come identificatore

Syntactic (K-1xx):
- K-101 atteso X, trovato Y (generic)
- K-102 blocco non chiuso (parentesi graffa)
- K-103 espressione attesa
- K-104 virgola mancante
- K-105 fine riga inattesa
- K-106 `ritorna` fuori da funzione
- K-107 `interrompi`/`continua` fuori da ciclo
- K-108 modificatore duplicato (e.g. due effetti clause)

Wait, I earlier used K-101 for violazione vincolo. Renumber: use ranges:
- K-0xx lessicali
- K-1xx sintattici
- K-2xx semantici di scoping/nomi
- K-3xx tipi
- K-4xx moduli
- K-5xx versionamento
- K-6xx effetti
- K-7xx vincoli e test (runtime)
- K-8xx intenzione
- K-9xx dialetti

Let me enumerate ~45 errors. Detailed table: codice, fase, messaggio, causa, rimedio. Runtime ones too (violazione vincolo = K-701). Interpreter runtime errors: divisione per zero K-7xx? "errore di esecuzione": divisione per zero K-710, indice fuori intervallo K-711, campo nullo K-712, errore dell'utente non gestito K-713...

Kernel tests section: golden files, conformance suite: parser accepts/rejects, type checker cases, effect checker cases, runtime behavior, module resolution, the no-language-names test (scan .why kernel files for forbidden words with word-boundary regex, using a configurable list; the list itself is data, stored in a JSON outside kernel runtime, e.g. tests/parole_proibite.json), registry determinism test, "no model" test (everything works without WhyLocalLM). Also fuzzing? mention.

Section 11: open decisions & discarded alternatives:
- S-expressions (Lisp style) vs blocks: chose blocks (readability for non-programmer user, matches his illustrative example). Discarded: s-expr (Racket-like), leading-keyword indentation (significant whitespace), full ML syntax.
- Keywords in Italian vs English: chose Italian (Whyed is Italian; the kernel is his language; also avoids accidentally embedding another language's vocabulary). Discarded English keywords: risk of confusion with existing language syntax; also the kernel is personal.
- `nulla`/opzionale vs risultat: chose opzionale + eccezioni; discarded result types as dual mechanism (added later as dialect extension maybe).
- Immutable lists by default; mutable collections as opaque dialect types.
- Registry format: deferred (SPEC-02), kernel only requires hash of (source, version, effects)... 
- Units of measure: deferred.
- Concurrency/async: deferred to dialects (kernel v0.1 single flow, no `parallelo`). Open decision.
- Pattern matching exhaustiveness: chosen requirement? `scelta` on union types must be exhaustive unless `altrimenti` present: static check K-3xx. Or warning? Decision: error. Hmm, maybe warning W-xxx? Kernel has warnings too: W-codes. Add a small warnings table (W-001 naming conventions, W-002 unused value, W-003 scelta non esaustiva? let me make exhaustiveness an error K-309 unless altrimenti presente... Actually "minimal type system" conservative: let me make non-exhaustive scelta on a union type an ERROR (K-305) unless `altrimenti` present. Deterministic and safe.)
- `questo` in refined types: chosen; discarded implicit variable / lambda syntax in tipo dove.
- Determinism: kernel must define what "stesso input stessa scelta" means at kernel level: not kernel's job (Level 2), but kernel guarantees: evaluation order is deterministic and specified (left-to-right), so golden tests are stable. Good to note.

Also section 1: purpose & architecture placement: kernel = Level 0, the base KB; everything is an extension; no language names; no model required (works with pure rules); small and stable; the nine concepts; what kernel provides (parser, type checker, effect checker, interpreter/reference evaluator?) — does the kernel include an evaluator? For tests to run, yes: a reference evaluator (tree-walking interpreter) that can execute pure kernel code and effectful kernel code in a sandbox. The kernel defines its own execution semantics: needed for `test` and for golden files. Yes: reference interpreter is part of kernel deliverables. State it.

Semantics details to pin down for implementability:
- Evaluation order: left to right, arguments before call.
- `e`/`o` short-circuit: yes (define).
- Comparison: only between same-type values except numero/decimale cross? Decide: `numero` and `decimale` are distinct; explicit `decimale_da(numero)` conversion? Or auto-promotion? Minimal inference: no implicit numeric promotion; conversions via functions `decimale_da(n: numero) -> decimale` and `numero_da_decimale(d: decimale) -> opzionale<numero>` (may lose). Hmm, that's annoying for users but deterministic and universal (no coercion bugs). Wait, but arithmetic `1 + 2.5`? Error, must convert. OK... Actually many languages do implicit int->float. Decision: implicit widening numero -> decimale in mixed arithmetic, result decimale. Simpler for users, standard, still deterministic. Hmm, "minimal inference": I'll choose: mixed arithmetic promotes to decimale automatically (documented). Comparisons too. OK.
- Divisione: `/` on numero = integer division? integer division truncation toward zero, and division by zero raises K-710. `%` remainder sign rule: same sign as divisor (Euclidean)? Choose: remainder has sign of dividend (like C/Java/JS)? Or Euclidean (Python)? Pick: saner: `%` always non-negative when divisor positive (Euclidean). Document precisely with examples: `-7 % 3 == 2`. Eh, either is fine as long as documented. Pick Euclidean (mathematically cleaner).
- Overflow: numero is 64-bit signed; overflow = runtime error K-714 (not wraparound: safer, verification-friendly). Document.
- decimale: IEEE 754 binary64; comparisons exact; NaN? Avoid NaN in kernel? `0.0/0.0` raises K-715 (no NaN values exist in kernel). Nice: deterministic. Infinity: overflow to infinity raises K-716? Or allow infinity? Simpler: decimale operations that overflow raise K-716. So kernel decimale values are always finite. Document.
- testo: Unicode, immutable, indexing by codice position? `carattere(testo, i)`... code points vs grapheme clusters: define: positions are in Unicode code points ("punti di codice"). `lunghezza` on testo = code points. Hmm or graphemes? Code points, simpler, document the caveat. Maybe `caratteri(testo) -> lista<testo>` splitting into code points. Fine.
- Equality: structural for all values (lists, maps, data); function values not comparable (K-3xx at typecheck). 

Name conventions: identifiers lowercase with `_` for values/functions, Uppercase for types/data constructors (W-001 warning if not, not error). Module name = file name. Suggest but warn only.

File format section: UTF-8 no BOM (BOM allowed and skipped? K-002? decide: UTF-8, BOM tolerated and ignored), LF preferred, CRLF tolerated, final newline recommended, tabs allowed but discouraged (warn), max line length no limit. Naming: files `nome.why` lowercase, module names match `[a-z_][a-z0-9_]*` with `_`? Module names lowercase. Test file convention: `nome_test.why`? Or tests inside same file `test` blocks. Both allowed; convention `tests/` folder or `<nome>.test.why`? Let me define: tests can live in the same file or in `*_test.why` files; runner `why test` runs all test blocks in given paths. Golden file examples: give complete realistic .why files: e.g. a module `pulizia.why` with full code incl. intenzione, funzione, vincolo, test.

Examples: at least 12 progressive. Plan:
1. valore: `valore saluto = "ciao"` + mostra? (effetti) keep pure: just values and arithmetic.
2. funzione pure.
3. flusso: se/mentre/per ogni.
4. scelta su unione tipo.
5. effetto io: mostra/chiedi/leggi.
6. effetto errore: prova/se errore/solleva.
7. effetto stato: module-level variabile.
8. dato + generico.
9. vincolo inline + prima/dopo.
10. test con verifica e verifica_errore.
11. modulo con usa/fornisce (two files).
12. intenzione piena con realizza + versione grammatica (il mini esempio tipo "leggi file, pulisci righe").
Plus maybe 13: programma completo `main`? Does kernel define entry point `avvio`? A program needs an entry. `funzione avvio() -> vuoto effetti [io]`? Entry point convention: module function named `avvio`. Or top-level statements allowed? Top-level effectful statements: allow or not? Decide: no top-level statements except declarations (deterministic, clean); entry = `avvio` in the run module. Hmm, but then example 1 can't `mostra` without avvio. That's fine, examples show avvio. Add convention: `avvio` = entry point, run via `why esegui file.why`. Include example 13: file completo con avvio + test + intenzione.

Actually let me reconsider: allowing top-level `valore x = 5` is a declaration; is that an expression statement? No, it's a declaration (binding). OK.

Type section: 
- primitives: numero, decimale, testo, booleano, vuoto (unit type, single value `vuoto_valore`? The value of vuoto: literal `nulla`? No no: nulla is for opzionale. `vuoto` has single value written `vuoto_valore`? Ugly. Hmm. In many languages unit value = `()`. Let me define: `vuoto` type has exactly one value, written `vuoto_valore`? Or just no literal: functions with vuoto return can `ritorna` bare. And built-ins returning vuoto (mostra) produce it. Literal needed rarely. Define value name: `vuoto_valore`... I'd rather reuse: bare `nulla` = the unit value? But nulla also = absence in opzionale<A>. Actually: `nulla` IS absence; opzionale<A> = A o nulla. vuoto's value: let me just say the literal is `nulla` for opzionale and for vuoto the single value is written `nulla` too? That conflates: allora `vuoto` = type whose only value is `nulla`? Then opzionale<T> = T o vuoto! Elegant: `nulla` is the single value of type `vuoto`. opzionale<A> accepts A's values or `nulla`. Nice unification, common (like Swift's Void/Unit... roughly). Document: `vuoto` has one value `nulla`. opzionale<A> is the union A | vuoto. OK!
- mai (never/bottom): type of `solleva`? Keep hidden. Mention in type rules as bottom type for exhaustiveness reasoning? Keep in spec as internal-only `mai`. Hmm, or expose `mai`? Internal. Note in section 4.
- composites: lista<A>, mappa<C,V>, insieme<A>, opzionale<A>, (A,B)->C function types. Union types (named): declared via `tipo Nome = v1 | v2(...) {...}` (variant constructors). Structural product: `dato`. Tuples? Discard tuples (dato covers, and lists cover homogenous; add `coppia`? No: discard, mention in 11). 
- opachi: `opaco Nome` — dialect-registered; kernel treats as nominal, no structure; equality: identity? For opaque values, kernel allows: pass around, store, equality if dialect declares? Minimal: opaque values support `==` as identity comparison? Or forbidden in kernel (dialect provides)? Decide: kernel provides only transport: assignment, storing, passing. All operations on opaque values go through dialect-registered functions (which are declared with signatures using the opaque type). `==` forbidden by kernel on opaque (K-3xx) unless dialect registers equality. Clean isolation. 
- Inference rules: local `valore x = e` infers; function params always annotated; returns annotated (no return inference in v0.1: simpler, deterministic error messages). Generic calls infer type args. Literal types: numero: numero, `1.5`: decimale, string: testo, [] needs annotation context or error K-3xx ("lista vuota senza tipo") unless expected type known from context (valore x: lista<numero> = []). Divisibility: `[]` requires expected type. Document as rule.
- Compatibilità: exact nominal for dati/tipi/unioni/opachi; structural for function types (contravariance of params? keep: exact or covariant return/contravariant params? Minimal: exact match, no variance; document as conservative v0.1). `opzionale<A>` accepts `nulla` and A. No implicit conversions except numero->decimale widening. Refined types: `Positivo` (refined subtype of numero) is acceptable where numero expected (subtyping one direction); assigning numero to Positivo requires check: static if literal provably satisfies? Runtime check with K-7xx if not provable. Document: refined types insert runtime checks at assignment sites where static proof unavailable. That's honest verification. 

Books... let me also define semantics of `scelta` patterns: `caso valore_literal { }`, `caso Costruttore(a, b) { }`, `caso _`? Use `altro`/`altrimenti { }`. Guard `se`: `caso cerchio(r) se r > 10 { }`. OK.

Numbers: escaping in text: `\n \t \r \\ \" \u{XXXX}`? Use `\uXXXX`? Choose `\uXXXX` (4 hex) and `\u{...}` for >BMP? Keep `\u{XXXXXX}` braces style for all: `\u{1F600}`. Simpler one form. Decide: `\u{hex}`.

EBNF numbering: I'll number rules R-001 to ~R-090. That's a lot; let me consolidate reasonably, maybe 60-80 rules spanning a few pages. Each rule on its own line with number. Write carefully so it's actually consistent.

Let me draft the EBNF:

```
R-001  file            = spazi, [ intestazione_modulo ], { dichiarazione_top | import | commento_bianco }, spazi, fine_file ;
```

Hmm wait, imports after modulo, declarations anywhere? Let me order: `file = spazi, [intestazione_modulo], { spazi, (import | dichiarazione | commento_bianco), spazi }, EOF ;` — flexible order, simple. But "prima riga = modulo" convention? Let it be flexible but documented: if present, must be the first non-comment thing. Grammar: imports and declarations can interleave. Fine.

Comments as trivia: better model comments as whitespace/trivia, not grammar rules, BUT spec asks "commenti" in grammar. Include trivia rules explicitly.

Terminals:
```
R-002  spazi           = { spazio | a_capo | commento } ;
R-003  spazio          = " " | tab ;
R-004  a_capo          = lf | cr, [ lf ] ;
R-005  commento        = commento_riga | commento_blocco ;
R-006  commento_riga   = "#", { carattere - a_capo - "#*" }... 
```

Hmm wait: if `#` starts line comment and `#*` starts block, then line comment "R-006 commento_riga = '#', {qualsiasi - (cr|lf)}" but if next char is `*` it's block... ambiguity: "#*" would lex as block start. Rule: while scanning `#`, if next char is `*`, it's block comment `#*...*#`, else line comment. But line comment starting with `#*` then not closed... Define lexing priority: longest match: `#*` block first. So a line comment cannot start with `*`. Document. Or choose different delimiters to avoid: line `#`, block `#[ ... ]#`. Hmm `#[ ]#` fine. Actually many: `--[[ ]]`? Lua style. Let me pick `#* ... *#`: cute but the priority issue. `#[ ... ]#` has no priority issue since `[` after `#` can't start line-comment... wait it can: line "#[ x" would lex as block start then expect `]#`... same issue: rule says `#[` always block. Line comment containing `[` right after `#` impossible. Meh. Both fine. I'll go `#` line, `#* *#` block, with longest-match priority documented. Or avoid entirely: block is `#-- ... --#`? Overkill. Decision: `#` line, `#*` `*#` block. Document longest-match. Fine.

```
R-002  spazi            = { spazio_o_acapo | commento } ;
R-003  spazio_o_acapo   = " " | tab | a_capo ;
R-004  a_capo           = lf | cr, [ lf ] ;
R-005  commento         = "#*", { carattere - "*#" }, "*#" | "#", { carattere - (cr | lf) } ;
```

Careful: `"#*" | "#"` ordering: EBNF alternation doesn't encode priority; add note "il lessicatore sceglie la corrispondenza piu' lunga".

Identifiers:
```
R-006  identificatore   = lettera, { lettera | cifra | "_" } ;
R-007  lettera          = carattere_unicode_alfabetico | "_" ;  -- hmm underscore leading
```
Actually Python allows leading `_`. Keep: `identificatore = (lettera | "_"), {lettera | cifra | "_"}`. Let me write:
```
R-006  identificatore   = (lettera | "_"), { lettera | cifra | "_" } ;
R-007  lettera          = una lettera Unicode (categoria L*), comprese accentate ;
R-008  cifra            = "0".."9" ;
```
Keywords reserved list (R-009 enum). Then numbers:
```
R-009  numero_lit       = cifra, { cifra | "_" } ;         (* underscore: no leading/trailing/double *)
R-010  decimale_lit     = numero_lit, ".", numero_lit, [ esponente ] | numero_lit, esponente ;
R-011  esponente        = ("e" | "E"), [ "+" | "-" ], numero_lit ;
```
Wait: `5.` invalid (needs digit after .), `.5` invalid (needs digit before). `5e3` decimale. OK.

Text:
```
R-012  testo_lit        = '"', { carattere_semplice | escape }, '"' ;
R-013  escape           = "\\", ( "n" | "t" | "r" | '"' | "\\" | "u", "{", esadecimale, { esadecimale }, "}" ) ;
R-014  esadecimale      = cifra | "a".."f" | "A".."F" ;
```
Text literal: can it span lines? Newlines inside text: disallow raw newlines (must use `\n`): simpler, avoids indent issues. Document: raw newline in string = K-002.

Bool/null:
```
R-015  vero_lit         = "vero" ;
R-016  falso_lit        = "falso" ;
R-017  nulla_lit        = "nulla" ;
R-018  vuoto_lit... 
```
No: unit value IS nulla. OK.

List:
```
R-018  lista_lit        = "[", [ spazi, espressione, { spazi, ",", spazi, espressione }, [ "," spazi ] ], spazi, "]" ;
```
Trailing comma allowed everywhere lists/maps/sets/params? Allow trailing comma in collection literals and call args? Keep: collections yes, params no (keep simpler). Document.

Sets and maps:
```
R-019  insieme_lit      = "insieme", spazi, "{", [ entries ], "}" ;
R-020  mappa_lit        = "mappa", spazi, "{", [ coppie ], "}" ;
R-021  coppia_mappa     = espressione, spazi, "=>", spazi, espressione ;
```
`=>` also used in lambda? Lambda syntax: `(x: numero) => x * 2`. Lambda params typed: `(x: numero) => ...`. Could have zero params `() => mostra("ciao")`. OK: `R-0xx funzione_anonima = "(", [ parametri_semplice ], ")", spazi, "=>", spazi, espressione ;` Note: expression lambda only (no block body) in v0.1. Document.

Expressions with precedence:
```
R-022  espressione      = espressione_o ;
R-023  espressione_o    = espressione_e, { spazi, "o", spazi, espressione_e } ;
R-024  espressione_e    = espressione_non, { spazi, "e", spazi, espressione_non } ;
R-025  espressione_non  = { "non", spazi }, espressione_confronto ;   -- hmm nesting
```
`non non x` allowed? `{ "non" }` yes allow repeated. Or single: keep `{ }` (allow multiples, semantics even count = identity; fine).

Comparison: `==`, `!=`, `<`, `<=`, `>`, `>=`:
```
R-026  espressione_confronto = espressione_somma, [ spazio, operatore_confronto, spazio, espressione_somma ] ;
```
Non-associative (chains forbidden: `a < b < c` = K-1xx error; must write `a < b e b < c`). Deterministic, avoids confusion. Good decision to document.
```
R-027  operatore_confronto = "==" | "!=" | "<=" | ">=" | "<" | ">" ;
R-028  espressione_somma = espressione_prodotto, { spazio, ("+" | "-"), spazio, espressione_prodotto } ;
R-029  espressione_prodotto = espressione_unaria, { spazio, ("*" | "/" | "%"), spazio, espressione_unaria } ;
R-030  espressione_unaria = "-", spazi, espressione_unaria | espressione_postfissa ;
R-031  espressione_postfissa = espressione_primaria, { accesso } ;
R-032  accesso = spazi, ( chiamata | indice | campo ) ;
R-033  chiamata = "(", [ argomenti ], ")" ;
R-034  argomenti = espressione, { spazio, ",", spazio, espressione }, [ spazio, "," ] ;  -- trailing comma? decided: no for calls? I said collections yes params no... let me allow trailing commas in calls too (harmless, single rule). OK allow.
R-035  indice = "[", spazi, espressione, spazi, "]" ;
R-036  campo = ".", spazi, identificatore ;
```
Primary:
```
R-037  espressione_primaria = letterali | identificatore_qualificato | funzione_anonima | "(" spazi espressione spazi ")" ;
```
Wait qualified name: `alias.nome` — field access vs module access ambiguity! `alias.nome` looks like field access. Type checker resolves: if alias is an imported module name, module access; else field access. Grammar-wise same production. Document resolution rule. Or module access via `::`? Adding `::`... Let me keep `.` with documented resolution (parser produces field access node; semantic phase resolves module refs). Hmm, but spec wants precision: state rule: identifier before `.` that matches imported alias = module access; else field. Fine.

```
R-038  letterali = numero_lit | decimale_lit | testo_lit | vero_lit | falso_lit | nulla_lit | lista_lit | insieme_lit | mappa_lit ;
```

Statements:
```
R-039  blocco = "{", { spazi, istruzione }, spazi, "}" ;
R-040  istruzione = dichiarazione_valore | assegnazione | istruzione_flusso | ritorna | solleva | prova | vincolo_stmt | verifica | espressione ;
```
Wait: `espressione` as statement only allowed if it's a call or solleva? Allow any expression as statement (value discarded, W-002 warning). Simpler grammar, warning for useless expressions except calls. OK.

```
R-041  dichiarazione_valore = ("valore" | "variabile"), spazi, identificatore, [ spazi, ":", spazi, tipo ], spazi, "=", spazi, espressione ;
R-042  assegnazione = percorso, spazi, "=", spazi, espressione ;
R-043  percorso = identificatore, { spazi, (indice | campo) } ;
```
Wait but percorso in expression is postfissa. Assignment target: `percorso` = identifier followed by index/field chain. But `punto.x = 3` vs `percorso`... also base could be a more complex expr? No: assign to named/value path only. But conflict: `a = b` vs expression statement `a`... grammar-wise `percorso "="` distinguishes. OK. Mutable rule: root variable must be declared `variabile` (or field/index of one) else K-202 (assegnazione a valore immutabile).

Flow:
```
R-044  istruzione_flusso = se_stmt | mentre_stmt | per_ogni_stmt | scelta_stmt | interrompi_stmt | continua_stmt ;
R-045  se_stmt = "se", spazi, espressione, spazi, blocco, { spazi, "altrimenti", spazi, "se", ... } ... 
```
Let me write: `se_stmt = "se", spazi, espressione, spazi, blocco, [ spazi, "altrimenti", spazi, ( blocco | se_stmt ) ] ;`
```
R-046  mentre_stmt = "mentre", spazi, espressione, spazi, blocco ;
R-047  per_ogni_stmt = "per", spazi, "ogni", spazi, identificatore, spazi, "in", spazi, espressione, spazi, blocco ;
R-048  scelta_stmt = "scelta", spazi, espressione, spazi, "{", { spazi, caso }, spazi, [ spazi, "altrimenti", spazi, blocco ], spazi, "}" ;
R-049  caso = "caso", spazi, schema, [ spazi, "se", spazi, espressione ], spazi, blocco ;
R-050  schema = letterale | identificatore, [ "(", [ identificatore { ",", identificatore } ], ")" ] | "_" ;
R-051  interrompi_stmt = "interrompi" ;
R-052  continua_stmt = "continua" ;
R-053  ritorna_stmt = "ritorna", [ spazi, espressione ] ;
R-054  solleva_stmt = "solleva", spazi, espressione ;
R-055  prova_stmt = "prova", spazi, blocco, spazi, "se", spazi, "errore", [ spazi, "(", spazi, identificatore, spazi, ")" ], spazi, blocco, [ spazi, "sempre", spazi, blocco ] ;
R-056  vincolo_stmt = "vincolo", spazi, espressione, [ spazi, ",", spazi, testo_lit ] ;
R-057  verifica_stmt = "verifica", spazi, espressione, [ spazi, ",", spazi, testo_lit ] | "verifica_errore", spazi, espressione ;
```

Declarations top-level:
```
R-058  intestazione_modulo = "modulo", spazi, identificatore, [ spazi, "grammatica", spazi, versione ] ;
R-059  versione = numero_lit, ".", numero_lit ;
R-060  import = "usa", spazi, testo_lit, [ spazi, "come", spazi, identificatore ] ;
R-061  dichiarazione = dichiarazione_funzione | dichiarazione_dato | dichiarazione_tipo | dichiarazione_vincolo? no | dichiarazione_intenzione | dichiarazione_test | dichiarazione_fornisce | dichiarazione_opaco | dichiarazione_valore ;
```
Top-level valore: allowed (module constants, possibly effectful? module-level `valore x = leggi_testo(...)`? Initialization order issues... Decide: top-level `valore` initializer must be an expression; evaluation at first use? or module load in order? Deterministic: module constants evaluated in declaration order at load; effectful initializers at top level are forbidden in v0.1 (pure only) to avoid load-order traps. K-2xx if effects used. Document. Top-level `variabile` (module state): allowed, requires `stato` effect on access... and mutation effect `stato`. Module-level variabile for `effetto stato` demo. Yes.

```
R-062  dichiarazione_funzione = "funzione", spazi, firma_funzione, spazi, [ clausola_prima ], [ clausola_dopo ], spazi, blocco ;
R-063  firma_funzione = identificatore, [ parametri_tipo ], spazi, "->", spazi, tipo, [ spazi, "effetti", spazi, elenco_effetti ] ;
R-064  parametri_tipo = "<", tipo, { spazi, ",", spazi, tipo }, ">" ;
R-065  elenco_effetti = "[", spazi, nome_effetto, { spazi, ",", spazi, nome_effetto }, spazi, "]" ;
R-066  nome_effetto = "io" | "stato" | "errore" ;
R-067  clausola_prima = "prima", spazi, blocco ;
R-068  clausola_dopo = "dopo", spazi, blocco ;
R-069  parametri = "(", [ spazi, parametro, { spazi, ",", spazi, parametro }, spazi ], ")" ;
R-070  parametro = identificatore, spazi, ":", spazi, tipo, [ spazi, "=", spazi, espressione ] ;
```
Wait `firma_funzione` includes params: `funzione nome(param: tipo, ...) -> tipo effetti [...]`. And type params `<A, B>`: `funzione primo<A>(l: lista<A>) -> A`. So firma = identificatore, [ "<", ident {,} ">" ], "(", [parametri], ")", "->", tipo, [effetti].

```
R-071  dichiarazione_dato = "dato", spazi, identificatore, [ parametri_generici ], spazi, "{", [ campi ], spazi, "}" ;
R-072  campi = campo_dato, { spazi, ",", spazi, campo_dato }, [ "," ] ;
R-073  campo_dato = identificatore, spazi, ":", spazi, tipo ;
```
Missing `parametri_generici = "<", identificatore, {...}, ">"`. 

```
R-074  dichiarazione_tipo = "tipo", spazi, identificatore, [ parametri_generici ], spazi, "=", spazi, definizione_tipo ;
R-075  definizione_tipo = tipo, [ spazi, "dove", spazi, espressione ] | variante, { spazi, "|", spazi, variante } ;
R-076  variante = identificatore, [ "(", [ tipo, { spazi, ",", spazi, tipo } ], ")" ] ;
```
But `tipo dove` vs `variante|variante` ambiguity: `tipo dove expr` first alternative; a bare tipo (no dove) could parse as variante... resolution: if followed by `|` then union, if `dove` then refined; a bare `tipo X = numero` = alias: first alternative without dove. Parser: try alias/refined (a tipo), then if see `|` it was actually a variant list... ambiguous grammar for LL: `cane | gatto`: `cane` alone parses as tipo (a named type). Then `|`... So parse: parse tipo; if `dove` -> refined; elif `|` -> treat first as variant, parse rest; else alias. Variant `gatto(decimale)` — `gatto ( decimale )` could parse as... `tipo` can't be followed by parens (no type application except generics with `<>`). So `gatto(decimale)` unambiguously variant constructor. OK document the disambiguation algorithm. 

```
R-077  dichiarazione_opaco = "opaco", spazi, identificatore ;
R-078  dichiarazione_intenzione = "intenzione", spazi, firma_funzione, spazi, { riga_intenzione }, [ spazi, "realizza", spazi, blocco ] ;
R-079  riga_intenzione = "obiettivo", spazi, testo_lit | "vincoli", spazi, testo_lit | "verso", spazi, (identificatore | "qualsiasi") ;
```
Order: obiettivo required first. Grammar-wise allow lines, semantic check requires obiettivo. 

```
R-080  dichiarazione_test = "test", spazi, testo_lit, spazi, blocco ;
R-081  dichiarazione_fornisce = "fornisce", spazi, identificatore, { spazi, ",", spazi, identificatore } ;
```

Types grammar:
```
R-082  tipo = (identificatore | "vuoto"...) hmm: tipi primitivi as keywords? numero, decimale, testo, booleano, vuoto: are they keywords or predeclared type names? If they're just predeclared names in a "preludio", then kernel grammar has no built-in types... but spec says kernel type system includes primitives. Simplest: they are keywords (reserved). Then user can't name a type `Testo`. Fine: reserved. R-082 tipo = tipo_prim, [ generici ] | identificatore, [ generici ] | tipo_funzione | "(", tipo ")" ;
R-083  tipo_prim = "numero" | "decimale" | "testo" | "booleano" | "vuoto" ;
R-084  generici = "<", spazi, tipo, { spazi, ",", spazi, tipo }, spazi, ">" ;
R-085  tipo_funzione = "(", [ lista_tipi ], ")", spazi, "->", spazi, tipo ;
R-086  tipo_predefiniti_generici = "lista" | "mappa" | "insieme" | "opzionale" ;
```
Hmm: lista<A> etc: `lista` before `<`: if `lista` not followed by `<`, error. Are `lista/mappa/insieme/opzionale` keywords? Yes, treated as primitive type constructors requiring generics. Fine.

Also `scelta` pattern `letterale` as schema, `_` wildcard: `_` is also valid identifier start... `_` alone as identifier is allowed? Let me reserve `_` alone as wildcard, allow `_nome` identifiers. Document.

Keywords full list: modulo, grammatica, usa, come, fornisce, opaco, funzione, prima, dopo, effetti, dato, tipo, dove, vincolo, intenzione, obiettivo, vincoli, verso, realizza, test, verifica, verifica_errore, valore, variabile, se, altrimenti, mentre, per, ogni, in, scelta, caso, altrimenti, interrompi, continua, ritorna, solleva, prova, errore, sempre, e, o, non, vero, falso, nulla, insieme, mappa, lista, opzionale, numero, decimale, testo, booleano, vuoto, io, stato. Count ~55. Check: `altrimenti` used in se and scelta and also `caso altrimenti`? I used `altrimenti { }` in scelta as default block. OK.

Wait: `se errore (e) { }` uses keyword `errore` but effect name `errore` too, and user error value type `errore`. `errore` as keyword: used in prova clause and as effect name. And there's a built-in `dato errore` with `messaggio` field? If `errore` is a keyword, it can't be a type name declared via `dato errore`. Make it a PREDECLARED type (built-in, like primitives): type `errore` with field `messaggio: testo`, construct: `errore("msg")` call = constructor. Hmm keyword-as-constructor-call `errore("msg")`: fine. So `errore` is keyword (type + constructor + effect + prova clause). It's overloaded in 4 ways... a bit heavy but coherent: it's THE error concept. Document.

Also `e`/`o`/`non` keywords. `vero`/`falso`/`nulla` keywords.

Now "esempi di codice veri" — every example in the doc must be valid per the grammar. I must be careful that each example is valid! Let me write examples mentally type-checked. Keep them simple to reduce error risk.

Example list (13 examples + module pair + full file): I'll write them carefully.

Example 1: valori
```
modulo esempi_valori

valore saluto = "ciao"
valore anno = 2026
valore pi = 3.14159
valore attivo = vero
valore vuoto_di_nulla = nulla
```
Wait `vuoto_di_nulla` unused warning fine. OK.

Example 2: funzione
```
funzione somma(a: numero, b: numero) -> numero {
  ritorna a + b
}

valore totale = somma(2, 3)
```

Example 3: flusso with se/mentre/per ogni. Careful `variabile` and mutation:
```
funzione conta_positivi(numeri: lista<numero>) -> numero {
  variabile conta = 0
  per ogni n in numeri {
    se n > 0 {
      conta = conta + 1
    }
  }
  ritorna conta
}

funzione conto_alla_rovescia(da: numero) -> lista<numero> {
  variabile fuori = []
  variabile i = da
  mentre i > 0 {
    fuori = aggiungi(fuori, i)
    i = i - 1
  }
  ritorna inverti(fuori)
}
```
Wait `variabile fuori = []` — empty list needs type: inference fails! Fix: `variabile fuori: lista<numero> = []`. Good, and it demonstrates annotation. Also `inverti` built-in: `inverti(lista) -> lista`. OK.

Example 4: scelta/matching on union:
```
tipo Forma = cerchio(decimale) | rettangolo(decimale, decimale)

funzione area(f: Forma) -> decimale {
  scelta f {
    caso cerchio(r) { ritorna pi_greco() * r * r }
    caso rettangolo(b, h) { ritorna b * h }
  }
}
```
`pi_greco()` built-in? Or use literal 3.14159. Let me use a module constant. Hmm, define builtin `pi_greco()` pure -> decimale. Fine, add to catalog. Or simpler avoid: `3.14159`. I'll use built-in `pi_greco()` and list it.

Exhaustiveness: both variants covered, no altrimenti: OK per rule.

Wait: `scelta f { caso ... }` — must every branch `ritorna`? Type: scelta as statement; function needs ritorna in each branch or end. My rule: function must end with ritorna on all paths or use scelta where all branches ritorna... Control flow analysis: "all paths return". Keep: checker requires `ritorna` at end of function body OR `scelta` with every branch (incl. altrimenti if present, or exhaustive variants) ending in ritorna. Simpler rule for spec: every function body's last statement must be `ritorna`, `solleva`, or a `scelta` whose every case and the altrimenti (if on union with altrimenti... ) hmm. Let me define precisely: the type checker verifies "cammino di uscita": a statement block "esce" if its last statement is ritorna/solleva, or interrompi/continua inside loops, or an `se`/`scelta` where ALL branches (including altrimenti when present) exit, or scelta exhaustive over union without altrimenti whose all cases exit. Document exactly. K-306 if function may end without returning.

Example 5: dato + generici:
```
dato Coppia<A, B> {
  primo: A,
  secondo: B
}

funzione scambia<A, B>(c: Coppia<A, B>) -> Coppia<B, A> {
  ritorna Coppia { primo: c.secondo, secondo: c.primo }
}
```
Constructor syntax: `Coppia { primo: ... }` — record literal! Need grammar for it: `Costruttore { campo: espressione, ... }` in expression position. Add to primary: `R-xxx costruzione_dato = identificatore, spazi, "{", [ assegnazioni_campo ], "}"`. Ambiguity: `identificatore {` — in expression position `{` follows only in record literal. But blocks: could `se x { }` parse x as expr then `{`... se_stmt has its own shape, parser knows. In expression context, `Foo {` = record. But what about `valore c = if...` no if-expression. OK. Ambiguity with block statement start? Expression statements starting with identifier: `f(x)` then newline then `{`? `{` alone can't start a statement (no bare blocks). So `identificatore "{"" = record construction, deterministic. Also without field names? Require named fields (clearer, deterministic). 

Also matching a dato in scelta? Deep patterns? Keep: `caso` schemas only for union variant constructors and literals and wildcard. Data structs: match on fields via campo access. Deep patterns = future. Document in 11.

Example 6: effetti io (with avvio):
```
modulo benvenuto

funzione avvio() -> vuoto effetti [io] {
  valore nome = chiedi("Come ti chiami? ")
  mostra(unisci(["Ciao, ", nome, "!"], ""))
}

test "avvio non solleva" ... 
```
Hmm testing io-heavy code... keep example without test.

Wait `avvio` returns vuoto and body just calls mostra (which returns vuoto) — last statement must be ritorna? Rule: function body must end with ritorna or exiting statement... `mostra(...)` as last statement: not a return. Either require explicit `ritorna` (bare) at end or allow "last statement is call of vuoto type"? Let me keep STRICT: every function must end with `ritorna` (bare or with expr), `solleva`, or exiting structure. For vuoto functions: end with bare `ritorna`. So:
```
funzione avvio() -> vuoto effetti [io] {
  valore nome = chiedi("Come ti chiami? ")
  mostra(unisci(["Ciao, ", nome, "!"], ""))
  ritorna
}
```
Bare `ritorna` allowed only if return type is vuoto (K-307 else). OK.

Example 7: errore:
```
funzione dividi(a: decimale, b: decimale) -> decimale effetti [errore] {
  se b == 0.0 {
    solleva errore("divisione per zero")
  }
  ritorna a / b
}
```
Wait I said decimale division by zero raises K-715 automatically... conflict: kernel's `/` on decimale with 0 divisor: decide runtime error K-715 built-in? Then user-level solleva demo should use different scenario. Options: `/` by zero = automatic runtime error K-716 (divisione per zero) — but then `dividi` above is redundant... it's fine (explicit check gives nicer message). But kernel auto-error: when with decimale? If automatic for all division, no need user solleva here. Let me make the example use a text parse:
```
funzione eta_valida(eta_testo: testo) -> numero effetti [errore] {
  valore forse_eta = numero_da(eta_testo)
  scelta forse_eta {
    caso nulla { solleva errore("eta non e' un numero") }
    caso n { ... }
  }
}
```
Hmm `caso n` — matching opzionale<T>: pattern `n` is a binding... I only defined schemas: literals, constructor(idents), `_`. Binding pattern = bare identifier IS a binding in my schema grammar (identificatore without parens binds). But then ambiguity with nullary constructor names for nullary variants! Union variants can be nullary: `tipo Esito = riuscita | fallita(testo)`. Pattern `caso riuscita {}` = nullary variant; `caso n {}` = binding? Ambiguous resolution: if identifier is a known nullary constructor/variant or type name => constructor match; else => binding. Type checker resolves (it knows names). Rule: in scelta, an identifier matching a known nullary variant = variant; otherwise binding. Document. Primitives keyword variants can't be shadowed... OK.

For opzionale: how to match? `scelta x { caso nulla { } caso _ { } }`? Pattern `nulla` literal matches nulla; `_` catches value. And take value: `caso _` doesn't bind! Need binding: use a helper builtin? `valore_dentro(opzionale) -> A` buiten? Hmm. Add builtin `dentro(opz: opzionale<A>) -> A` raising K-7xx if nulla? Or let pattern be `caso n se vero`? Ugly. Let me allow binding in broader positions: after literal/constructor patterns bound names... For opzionale, simpler: builtins: `presente(opz) -> booleano`? Wait that needs the value only if present. Provide: `valore_o(opz: opzionale<A>, alternativa: A) -> A` (common or-else) and `dentro(opz) -> A` (raises if nulla). Then no pattern needed:
```
valore forse = numero_da(t)
se forse == nulla { solleva errore("...") }
valore n = dentro(forse)
```
Wait `forse == nulla` — comparing opzionale to nulla: allowed? Equality with nulla: define `==` with nulla true iff operand is nulla (works for any opzionale and even non-opzionale? Define: `x == nulla` true iff x is nulla; allowed on any type; `!=` similarly. And comparing non-nulla value to nulla = false. Document special rule.) Then `dentro(forse)` safe. Also simpler: `scelta forse { caso n { usa n } }`? We decided bare identifier = binding-if-not-nullary. But then `caso nulla` literal then `caso n` binding. That works and is nice:
```
scelta forse {
  caso nulla { solleva errore("...") }
  caso n { ritorna n }
}
```
Wait but binding requires `n` not be a known name: `n` isn't. Good. But is binding-by-default too subtle? It's like Rust/Swift patterns. Document clearly: in `caso`, a bare identifier that is not a declared type/variant name binds, others match. Hmm, actually Rust uses lowercase heuristic. Ours: name-resolution heuristic, deterministic. OK. But what about `caso n se n > 0`? Guard works with binding. Good.

Let me redo example 7 (errore + prova):
```
modulo conversione

funzione eta_da(testo_eta: testo) -> numero effetti [errore] {
  valore forse = numero_da(testo_eta)
  scelta forse {
    caso nulla { solleva errore("eta non valida: " + testo_eta) }
    caso n { ritorna n }
  }
}

funzione eta_sicura(testo_eta: testo) -> opzionale<numero> {
  prova {
    ritorna eta_da(testo_eta)
  } se errore (e) {
    mostra(unisci(["errore: ", e.messaggio], ""))
    ritorna nulla
  }
}
```
Wait: `eta_sicura` calls eta_da which has effect errore; the call is inside prova which catches: does eta_sicura need `effetti [errore]`? Rule: errors raised by called functions inside prova block with handler are caught, so not propagated → eta_sicura pure except... it calls `mostra` = io! So it needs `effetti [io]`. Fix: make it `effetti [io]` or remove mostra. Let me remove mostra:
```
funzione eta_sicura(testo_eta: testo) -> opzionale<numero> {
  prova {
    ritorna eta_da(testo_eta)
  } se errore (e) {
    ritorna nulla
  }
}
```
`e` unused: warning W-002? unused binding warning. Fine or use `se errore { ritorna nulla }` without binding. Let me show binding version elsewhere. OK this works: prova catches effect errore of called function. Rule statement: "un blocco prova con se errore assorbe l'effetto errore per le chiamate al suo interno". So eta_sicura has no effect clause. 

BUT: eta_da body raises inside scelta case... covered. Also `e.messaggio`: field access on built-in errore. Note: in the secondo caso I don't use e, warning. Use `(e)` anyway, doc mentions warnings.

Hmm wait, in eta_da: `scelta forse { caso nulla ...; caso n ... }` — `forse` is opzionale<numero>; patterns: `nulla` literal, `n` binding. Also guard `se`: skip. Exhaustive check: opzionale<T> is "nullable pattern": cases: nulla + binding n covers all → exhaustive? The wildcard/binding covers all. OK.

Example 8: stato:
```
modulo contatore

variabile chiamate = 0

funzione registra() -> numero effetti [stato] {
  chiamate = chiamate + 1
  ritorna chiamate
}
```
Rule: reading AND writing module-level variabile requires `stato` effect. registra reads and writes. OK.

Example 9: vincoli prima/dopo + inline:
```
funzione media(numeri: lista<numero>) -> decimale
  prima {
    vincolo lunghezza(numeri) > 0, "la lista non puo' essere vuota"
  }
  dopo {
    vincolo risultato >= decimale_da(minimo(numeri))
    vincolo risultato <= decimale_da(massimo(numeri))
  }
{
  variabile somma_tot = 0
  ...
}
```
Hmm wait: `prima {}` before body; syntax per grammar R-062: firma, [prima], [dopo], blocco. `risultato` only in dopo. `minimo`/`massimo` builtins on lista<numero> -> numero... For generics needs comparator; define `minimo`/`massimo` for lista<numero> specifically? Add builtins: `minimo(lista<numero>) -> numero` and `massimo(...)` raise K-7xx on empty. OK. `decimale_da(numero)->decimale` conversion builtin. Simplify example to avoid huge body:
```
funzione media(numeri: lista<numero>) -> decimale
  prima {
    vincolo lunghezza(numeri) > 0, "la lista non puo' essere vuota"
  }
  dopo {
    vincolo risultato >= 0.0, "la media non puo' essere negativa"
  }
{
  variabile totale = 0
  per ogni n in numeri {
    totale = totale + n
  }
  ritorna decimale_da(totale) / decimale_da(lunghezza(numeri))
}
```
dopo's vincolo `risultato >= 0.0`: false for negative lists! Bad example. Use `vincolo risultato == media` no... Let me make dopo condition always true-ish: on positive inputs only? prima should then require positivity:
```
prima { vincolo tutti_positivi(numeri)... }
```
No custom helper... inline: hmm `prima` block can contain a loop? It's a blocco (full statements). Yes! Blocks can have any statements. But `vincolo` per element needs loop:
```
prima {
  per ogni n in numeri {
    vincolo n >= 0, "solo numeri non negativi"
  }
  vincolo lunghezza(numeri) > 0, "la lista non puo' essere vuota"
}
```
Now dopo `risultato >= 0.0` holdss... moyenne of nonnegatives with at least one positive... >= 0 yes (could be 0.0 with all zeros, still >= 0). Good.

Example 10: test:
```
test "somma funziona" {
  verifica somma(2, 3) == 5
  verifica somma(0, 0) == 0, "zero piu' zero fa zero"
}

test "divisione per zero" {
  verifica_errore dividi(1.0, 0.0)
}
```
References functions from previous examples... each example should be reasonably standalone but within one doc it's fine to be snippets. I'll note snippets compose into `esempi.why`. Hmm, conflicting definitions (multiple examples define `somma`?). I'll present examples as sections of a growing hypothetical file, or independent files with `modulo` headers. To be safe: give each example its own small module header, or say "frammento". The README says examples progressive. I'll write them mostly as self-contained modules with module line, avoiding duplicate names across what can be copied together.

Example 11: modulo + import: two files `geometria.why` and `report.why`:
```
# geometria.why
modulo geometria

fornisce area_rettangolo, Forma

tipo Forma = cerchio(decimale) | rettangolo(decimale, decimale)

funzione area_rettangolo(b: decimale, h: decimale) -> decimale {
  ritorna b * h
}

funzione area(f: Forma) -> decimale {
  scelta f {
    caso cerchio(r) { ritorna pi_greco() * r * r }
    caso rettangolo(b, h) { ritorna area_rettangolo(b, h) }
  }
}
```
Note: `area` not in fornisce → private (example shows both exported and private; calling area from elsewhere fails with K-201). Good doc point.

```
# report.why
modulo report

usa "geometria.why" come geo

funzione avvio() -> vuoto effetti [io] {
  valore r = geo.area_rettangolo(3.0, 4.0)
  mostra(unisci(["area: ", testo_di(r)], ""))
  ritorna
}
```
Hmm `testo_di(3.0)` => "3.0"? formatting rules: define `testo_di` output format spec: decimale formatted with at least one decimal digit? Define: canonical form; numbers no separators. OK define minimal: `testo_di(decimale)` uses shortest round-trip representation (document). Might be too detailed; state "rappresentazione decimale piu' corta che conserva il valore (round-trip)". OK.

Also `testo_di(r)` where r: decimale. `unisci` list of testo. Good.

Example 12: intenzione full:
```
modulo pulizia

usa "geometria.why" ... no.

intenzione pulisci(cammino: testo) -> testo
  obiettivo "leggere il file al cammino dato, togliere le righe vuote, restituire il testo"
  vincoli "solo lettura del file; nessuna scrittura; nessuna rete"
  verso qualsiasi
  realizza {
    valore contenuto = leggi_testo(cammino)
    valore righe = dividi(contenuto, "\n")
    ...
  }
```
Problem: intent signature needs effects... `intenzione` firma includes effetti clause: `-> testo effetti [io, errore]`. Wait firma_funzione grammar has optional effetti. Intenzione without effects = pure declared. pulisci does io: `-> testo effetti [io, errore]`. But `realizza` block: uses prova? Actually `leggi_testo` raises on missing file: effect errore propagates: declared. Good.

Body:
```
intenzione pulisci(cammino: testo) -> testo effetti [io, errore]
  obiettivo "leggere il file, togliere le righe vuote, restituire il testo pulito"
  vincoli "solo lettura; nessuna riscrittura del file; conservare l'ordine delle righe"
  verso qualsiasi
  realizza {
    valore contenuto = leggi_testo(cammino)
    variabile tenute = []
    per ogni riga in dividi(contenuto, "\n") {
      se riga != "" {
        tenute = aggiungi(tenute, riga)
      }
    }
    ritorna unisci(tenute, "\n")
  }

test "pulisci toglie le righe vuote" {
  # usa un file temporaneo preparato dal runner? Tests need file fixtures...
}
```
Hmm test for io function needs fixtures... mention golden/fixture convention in test section, keep test example on pure part. Or test with a temp path convention `temporaneo("nome")`? Define test helper builtin: `file_finto(contenuto: testo) -> testo` (creates a temp file, returns its path, auto-cleaned)? Nice for kernel tests! Add builtin `temporaneo(contenuto: testo) -> testo` effect io. Then:
```
test "pulisci toglie le righe vuote" {
  valore cammino = temporaneo("a\n\nb\n\n\nc\n")
  verifica pulisci(cammino) == "a\nb\nc"
}
```
Wait pulisci returns "a\nb\nc" — original had trailing newline; splitting "a\n\nb\n\n\nc\n" by "\n" gives [a, "", b, "", "", c, ""] → kept [a,b,c] → join "a\nb\nc". OK matches. 

But test declares no effects... test blocks are effect-free context? Tests need io (temporaneo, and calling pulisci with io/errore). Rule: test blocks implicitly have all effects (they're the orchestration); give test block an implicit effect context "io, stato, errore allowed". Simpler: test bodies may use any effect (tests aren't callable). Document.

Example 13: full file combining everything for the "prima prova" milestone? The milestone is about dialects; kernel example 13: a complete small program: word count:
```
modulo conteggio_parole
```
with avvio reading args? No args concept... `argomenti() -> lista<testo>` builtin? Entry point with args: `funzione avvio(argomenti: lista<testo>) -> numero effetti [io, errore]`? Let me define avvio signature options: `avvio()` or `avvio(argomenti: lista<testo>)`. Return type: vuoto or numero (exit code). Define: avvio may return vuoto or numero (numero = codice di uscita? Hmm deterministic: yes, numero is exit code, vuoto = 0). OK. Example 13 uses argomenti.

Also section 6 needs at least 12 examples; I'll do 13 plus the two-module pair plus full file in section 9. Enough.

Built-in functions catalog: organize by concept with signatures and effects. Let me compile:

Puri (matematica):
- `assoluto(n: numero) -> numero`? or decimale overloads. Keep minimal: `minimo(a: numero, b: numero) -> numero`, `massimo(a, b)`, `assoluto(n: numero) -> numero`, `radice(d: decimale) -> decimale` (negative → K-7xx), `pi_greco() -> decimale`, `intero(d: decimale) -> numero` (truncate toward zero), `arrotonda(d: decimale) -> numero` (half away from zero? define: nearest, .5 away from zero). Hmm keep list tight: assoluto, minimo, massimo, radice, pi_greco, intero, arrotonda, decimale_da, numero_da (wait numero_da parses text: that's text cat; distinct), testo_di.
- testo: `lunghezza(t) -> numero`, `unisci(l: lista<testo>, sep: testo) -> testo`, `dividi(t, sep) -> lista<testo>`, `contiene(t, sotto: testo) -> booleano`, `maiuscolo(t)`, `minuscolo(t)`, `pulisci_spazi(t)`? (trim), `sostituisci(t, da, a)`, `estrai(t, da: numero, quanti: numero) -> testo`, `caratteri(t) -> lista<testo>`, `primo_carattere`? cut. Keep: lunghezza, unisci, dividi, contiene, inizia_con? enough: keep found list.
- liste: `lunghezza(l) -> numero`, `aggiungi(l, x) -> lista`, `contiene(l, x) -> booleano`, `prendi(l, i) -> opzionale<A>` (indices from 0), `inverti(l)`, `unisci_liste(a, b)`? name clash `unisci` overload: `unisci(lista<testo>, testo)` vs `unisci_liste`. Hmm. Let me name text join `incolla(lista<testo>, sep: testo) -> testo`? Italian "incolla" = paste/glue: nice and unambiguous! Use `incolla(parti: lista<testo>, separatore: testo) -> testo`. And `dividi(t, sep)`. And list concat: `unisci(a: lista<A>, b: lista<A>) -> lista<A>`. Clean, no overloads: unisci=lists, incolla=text join, dividi=text split. 
- `primi(l, n) -> lista<A>`? `scarta_primi`? Skip extras: `primi(l, n)` include? eh, include `primi` and `ultimi`? Keep: `primi`, and `indietro`? no. Keep list: lunghezza, aggiungi, contiene, prendi, inverti, unisci, primo(l) -> opzionale<A>, ultimo(l) -> opzionale<A>, ordina(l, confronta) where confronta: (A, A) -> numero? Comparator via `(a, b) => ...` returning booleano `prima_di`? `ordina(l, (a, b: numero distinto?)`. ordina needs generics + function value: `ordina(l: lista<A>, confronta: (A, A) -> booleano) -> lista<A>` where confronta(a,b)=vero means a comes before b. Stability: stable sort defined. OK include. `filtra(l, tieni: (A) -> booleano) -> lista<A>`, `trasforma(l, f: (A) -> B) -> lista<B>` (map), `ripiega(l, iniziale: B, f: (B, A) -> B) -> B` (fold). These four gave the kernel power. Include them.
- mappe: `metti(m, k, v) -> mappa`, `ottieni(m, k) -> opzionale<V>`, `cancella(m, k) -> mappa`, `chiavi(m) -> lista<K>`, `valori(m) -> lista<V>`, `lunghezza(m)`. 
- insiemi: `aggiungi(s, x) -> insieme` (overload with list? `aggiungi` on lista and insieme both: type-directed, fine), `contiene`, `lunghezza`, `tolgi`? `cancella(s, x) -> insieme` reuse name `cancella`. OK.
- opzionale: `dentro(o: opzionale<A>) -> A` raises K-720 if nulla, `o_alternativa(o, alt: A) -> A`, `presente(o) -> booleano`.
- conversioni: `decimale_da(n: numero) -> decimale`, `numero_da(d: decimale) -> opzionale<numero>` (truncation? no: exactness: returns opzionale, nulla if not integral... wait I also have `intero(d) -> numero` truncating. And `numero_da(t: testo) -> opzionale<numero>` parses text. Two `numero_da` overloads by param type: numero_da(decimale) and numero_da(testo): overload on param type, OK but confusing: rename text parse: `numero_da_testo(t: testo) -> opzionale<numero>` and `decimale_da_testo(t) -> opzionale<decimale>`. And `testo_di(x: A) -> testo`. Cleaner. 
- ordine/confronto: `maggiore_di(a, b)`? no: just operators.

Effetti io:
- `mostra(testo) -> vuoto` [io]
- `chiedi(prompt: testo) -> testo` [io]
- `leggi_testo(cammino: testo) -> testo` [io, errore]
- `scrivi_testo(cammino: testo, contenuto: testo) -> vuoto` [io, errore]
- `aggiungi_testo(cammino, contenuto) -> vuoto` [io, errore] (append)
- `esiste(cammino: testo) -> booleano` [io]
- `elenco_cartella(cammino: testo) -> lista<testo>` [io, errore]
- `temporaneo(contenuto: testo) -> testo` [io, errore] (test helper)
- `argomenti() -> lista<testo>` [io]
- `orologio() -> decimale` [io]? time = nondeterminism: effect io. Include `orologio()` seconds since epoch? `orologio() -> numero` (milliseconds since Unix epoch? avoid naming Unix? it's not a language... fine but keep neutral: "millisecondi dall'1/1/1970 UTC"). Include.
- `numero_a_caso(massimo: numero) -> numero`? randomness = nondeterminism. Kernel: include with effect io? Random is a universal effect... but not in "I/O, stato, errore" tripartite. Skip randomness in v0.1, note in section 11 (decisione aperta: effect `tempo`/`caso` future). OK.

Error builtins: `errore(messaggio: testo) -> errore` constructor. `e.messaggio` field. Exception type: only `errore` in v0.1 (no custom error types? custom errors = dialect or future. Keep single errore type with messaggio. Fine, note in 11.)

Now section 3 nine concepts, each: sintassi, semantica, esempi, errori tipici. Write compact but complete.

Section 4 types: primitive table, composite table, opaque, unification/inference minimal rules, compatibility matrix. Refined types + runtime checks. Generic instantiation. Important: define subtyping relations precisely:

- `numero <: decimale`? I said widening in arithmetic — as implicit conversion. So in compatibility: numero is acceptable where decimale expected (implicit conversion). 
- `T <: opzionale<T>` (T value assignable to opzionale<T>). 
- `Positivo <: numero` (refined <: base). Reverse requires runtime check.
- `mai <: T` for bottom (internal).
- funzione types: no variance (exact) in v0.1? Hmm that breaks passing `(Positivo)->X` where `(numero)->X` expected... rare; keep exact + note. Actually allow contravariant params, covariant return (standard sound subtyping)? For a "minimal" spec, exact match is easiest to implement and explain. But then `ordina` callback types with refined... rare. Keep: function types are compared structurally with contravariant parameters and covariant return (it's standard and sound). Hmm, implementability: standard. Include it. And structural equality for function types (no nominal).

- dato equality: structural (all fields comparable; field of function type → whole dato not comparable → `==` K-3xx error if used).
- mappa equality: structural (order-independent). insieme: structural. lista: elementwise.

Section 5: modules, names, imports, versioning, futuro: 
- file name rules `[a-z0-9_]+\.why`, module name = declared or stem.
- alias default = module name (the declared one? or file stem? if no `come`, default alias = module name as declared in the imported file's header... requires reading it; deterministic. OK but simpler: default alias = file stem. Choose file stem (no need to load to know). Hmm if heading says `modulo geometria` but file `forme.why`: alias default = `forme`. Confusing? Choose: default alias = declared module name if header present else stem; implementation: loader reads header anyway. Meh. SIMPLER and deterministic: alias required? `usa "percorso" come nome` — require `come`? Grammar has optional `come`. Decide: `come` optional, default alias = nome del file senza estensione. Document. Fine.)
- import cycles: K-40x error, detection algorithm (DFS).
- duplicate alias: K-401. Missing file: K-402. Path escapes? relative paths allowed, absolute allowed? Allow both; sandbox rules? not kernel's job; note.
- re-export: `fornisce` can list imported aliases? `fornisce geo.area_rettangolo`? Keep: fornisce only local names in v0.1 (note in 11).
- grammar version pinning + compatibility policy table.
- namespace rule: file = one module; no nested modules in v0.1 (decision).
- import is transitive? No: each file imports its own needs; `usa` is per-file. Standard.
- case: identifiers case-sensitive; module names lowercase convention (warning).

Section 7 diagnostics: big table ~40 codes with format: `K-NNN` code, fase (lessico/sintassi/semantica/tipi/moduli/versione/effetti/runtime/intenzione/dialetto), messaggio template, causa, rimedio. Message format: `file.why:riga:colonna: K-101: messaggio`. Max error recovery: report up to N errors? Parser recovers at statement boundaries; max 100 errors then stop. Deterministic ordering (by position). Also warnings W-001..W-005. Output formats: human text + JSON (for tooling): define JSON schema exactly:
```json
{"codice":"K-101","fase":"sintassi","file":"x.why","riga":3,"colonna":5,"messaggio":"...","rimedio":"...","causa":"..."}
```
Diagnostics channel: stderr, exit codes: 0 ok, 1 errori, 2 uso errato, 3 test falliti? Define exit codes. Good for tests.

Section 8 dialects: what a dialect can do: register grammar version baseline, provide opaque types + operations (functions with opaque types in signatures), provide keywords? NO: dialects cannot add keywords to kernel syntax (they provide a PRELUDE of declarations? "dialect = a set of modules + opaque types + naming of the target platform" — since kernel chats with dialects as identifier names in `intenzione ... verso X`). Rules: dialect files are `.why` modules marked as dialect? Define registration file: `dialetto "nome" { opaco ... , fornisce ... }`? Hmm. Let me define: a dialect is: (1) a manifest `dialetto.why`? Simpler: dialect = a folder with `dialetto.json`? We want pure-why? "come si registra un dialetto" needs exact format. Design:

`dialetto.why` file:
```
dialetto geometria_vecchia
  versione 0.3
  opachi PuntoTarget, VettoreTarget
  fornisce operazioni_punto, somma_vettori
```
Hmm inventing a second syntax... Or reuse module syntax: a dialect IS a module with a `dialetto` header instead of `modulo`:

```
dialetto mira
  versione "0.3"
fornisce ...
opaco Punto
...
```
I need grammar for this in the kernel spec section 8. Let me extend grammar: `intestazione_dialetto = "dialetto", spazi, identificatore, [spazi, "versione", spazi, testo_lit]`. And `opaco` declaration as above. Dialect manifest lists: name, version, opaque types, exported operations (kernel-visible), plus non-kernel metadata (target description in natural language fields): 

```
dialetto mira
  versione "0.3"
  descrizione "il linguaggio di destinazione del repo X"  ← natural language, ok
```
Wait but rule d'oro: kernel never names languages. A dialect FILE (user-created, live in dialects/, not in kernel) can name whatever it wants! Kernel CODE (the predefined files shipped as kernel) must not. The dialect manifest format is part of kernel spec but the CONTENT is user/dialect-specific. So fields: `dialetto nome`, `versione "..."`, `opaco T1, T2`, `fornisce ...`, `descrizione "..."`? descrizione is natural-language: not a keyword-conflict? `descrizione` fine.

Do dialects extend grammar? Racket-inspired would let dialects add syntax... but Rule d'Oro + safety: kernel syntax is fixed; dialects add TYPES and OPERATIONS (opaque) and METADATA. They cannot add syntax. Semantics: when the system must realize an `intenzione` `verso mira`, it may use operations of dialect `mira` in the realized code. Isolation guarantees: (1) dialect cannot extend kernel grammar; (2) opaque values only manipulable via declared ops; (3) dialect declarations must typecheck against kernel signatures (K-9xx otherwise); (4) failing dialect never breaks kernel: dialect load errors are confined (K-9xx reported, dialect marked unusable, kernel keeps working); (5) kernel semantic core (types, effects, evaluation) identical with or without dialects.

Also: "come si registra": step by step with exact commands? Spec-level: registration = placing a valid `*.dialetto.why` file? Hmm let me define file suffix: `nome.dialetto.why`. And header keyword `dialetto`. Wait, but then two file "kinds" share `.why`. Fine: kind determined by first declaration keyword (modulo/dialetto). Extend file grammar: `file = [intestazione], ...` where intestazione = modulo | dialetto. OK integrate.

But careful: earlier grammar R-001 had `[intestazione_modulo]`. Change to `[intestazione]` with both.

Section 9 file format: UTF-8 no BOM (BOM: tolerate & strip? decide: tolerate with warning W-0xx? just strip silently. Hmm "perfetto": state: BOM stripped if present). Line endings LF or CRLF. Tabs: allowed in whitespace, discouraged (warning W-003? nah: style, not diag). Max nesting depth for parser: 256 (K-1xx beyond, prevents stack overflows). File naming, encoding errors: invalid UTF-8 = K-001. Full file example: the `pulizia.why` complete with all features + tests. 

Section 10 tests: conformance suite structure:
```
tests/
  golden/
    accetta/   (* valid .why -> expected diagnostics empty + expected output/registry *)
    rifiuta/   (* invalid .why -> expected K-codes *)
  attesi/
    accetta/xxx.atteso   (json: {"diagnostiche":[], "stdout":"...", "uscita":0})
    rifiuta/yyy.atteso   (json: {"codici":["K-101","K-102"]})
```
Rules: golden files update only via explicit command; test runner compares exactly. Determinism test: run twice, byte-identical outputs. Language-name scan test: script scans kernel source (grammar files, builtin catalog, spec examples? no: the kernel implementation source + any .why shipped in kernel) with a forbidden-words list kept OUTSIDE the kernel (e.g. `tests/parole_proibite.txt`): fail if a forbidden word appears as identifier/keyword/string in kernel files. The spec itself (this doc) is excluded (it's documentation, may discuss languages). Also semantic tests: type checker cases (each K-3xx code has ≥1 test), effect tests (each K-6xx), runtime tests (each K-7xx). Coverage requirement: every diagnostic code in section 7 has at least one golden test. Round-trip: pretty-printer? Do we define one? A canonical formatter `why formatta` is valuable for golden tests: define: formatter guarantees idempotency (format(format(x)) == format(x)); tests check idempotency on golden files. Include as required test even if formatter itself is optional tool? Make formatter part of kernel deliverables (small, deterministic). OK.

Also property tests: parse(format(x)) ≡ parse(x) (semantic equality), determinism, and "zero model" test: entire suite passes with WhyLocalLM absent. 

Section 11 open decisions: list ~12 items: S-expr vs blocks (chose blocks: readability + his own illustrative example; discarded s-expr, indent-significant, ML-style let), keywords Italian (chose; discarded English), nullptr via opzionale (discarded raw null/result-types), immutable default (discarded mutable-by-default), statements newline-separated (discarded semicolon-mandatory), no tuples (discarded), no C-style for (discarded), effects declared not inferred (discarded inference; reason: deterministic diagnostics, verification-first), scelta exhaustive-by-error (discarded warnings), single error type v0.1 (custom errors future), no concurrency in kernel (future effect `tempo`/`parallelo`), units of measure (future, related to WhyObliter measurement), nested modules (future), re-export (future), randomness/time effect naming (future `tempo`), pattern matching depth (shallow only; future deep patterns), `risultato` type (discarded as dual mechanism), trailing separators policy, numeric tower minimal (numero/decimale only; no int8/64 variants; dialects map to target widths), testo as code points (discarded graphemes), division semantics (Euclidean remainder; discarded truncation), overflow errors (discarded wraparound), no NaN/Inf in decimale (discarded IEEE specials; reason: determinism).

Also section 2 grammar notes: priorities via long-match, reserved words list, unicode normalization of identifiers? NFC normalize identifiers: yes: identifiers normalized to NFC before comparison (deterministic across keyboards). Include.

Also "versionamento della grammatica" inside section 5: current version 0.1, format `MAJOR.MINOR`, rules as decided.

Line count: this will be way over 400 lines easily. Good.

One more consideration: the doc language: Italian, simple, short sentences, no em dashes, no emoji. I must avoid "—" entirely. Use ":" or parentheses. Also avoid "–". Careful in tables use plain hyphens only in words like "anti-slop"? no. Regular hyphen "-" is fine (not em dash). The instruction: "Niente trattini lunghi (em dash)". Regular hyphens OK.

Also: does the doc itself need to obey rule d'oro? The kernel must not name languages; the SPEC can mention them in section 11 (alternatives) and section 10 (forbidden words test needs examples: I'll reference "una lista configurata di parole proibite" and give example entries? If I put "python" in the doc as an example of forbidden word... The document is meta. I think it's acceptable and useful in section 11 (e.g., "espressioni S in stile Lisp/Racket"). PROGETTO.md itself names Racket/Rhombus. I'll mention language names ONLY in section 11 (motivations) and in section 10's discussion of the scan (saying the list is external config). Keep kernel-side content clean. Even in section 1, avoid language names. Careful: "EBNF" fine. Examples: avoid any code in other languages entirely. Good.

Hmm wait, one thing: keyword `e` and `o` as infix operators: `a e b`. And `non`. Fine.

Operator `==` vs `=` (binding). OK.

Also careful with example 1: `valore vuoto_di_nulla = nulla` — fine but warns unused. Remove to keep examples clean warnings? It's fine.

Another check, example: `variabile fuori: lista<numero> = []` then `aggiungi(fuori, i)`: `aggiungi` returns new list — mutation via reassign. Good.

`per ogni riga in dividi(contenuto, "\n")` — expression as iterable: OK.

In example pulisci: `riga != ""` — string compare fine.

Check `scelta` over opzionale: is opzionale a union type with constructors? I defined opzionale<A> as A or vuoto/null. Patterns: `nulla` and binding. Exhaustive: a binding case covers rest. Fine.

Now check the "entrance" of `scelta` on Forma without altrimenti: exhaustive because union cases cover all → OK; if user adds a variant later, K-305. 

Also datatype construction positional vs named: union variants positional `cerchio(3.0)`; record `Coppia { primo: 1, secondo: "a" }`. Generic record construction: `Coppia { ... }` type inferred from context/fields; `valore c = Coppia { primo: 1, secondo: "a" }` infers `Coppia<numero, testo>`. OK document inference rule.

Type annotation in `scelta` binding patterns: types come from the matched type. OK.

Let me also nail down effect checking algorithm precisely (implementable):

For each function F:
- used_effects(F) = union over all statements/calls in body:
  - call to builtin with effects E → E
  - call to function G → declared_effects(G), EXCEPT if the call occurs inside a `prova` block of F with a `se errore` handler, then subtract `errore`.
  - direct `solleva` → errore, unless inside prova with handler (subtract).
  - read/write of module-level variabile → stato. Wait: reading module var: requires stato too? If reading requires stato, then a pure function using a constant module valore is fine (valore not variabile). yes: only `variabile` triggers.
  - `vincolo` statement: pure itself (evaluates expression; the expression's effects must follow same rules).
  - `intenzione` with realizza: effects of realized body must be subset of declared.
- declared_effects(F) must equal? or superset of used? Require: declared ⊇ used (superset OK: conservative declaration allowed? Reporting W-004 "effetto dichiarato ma non usato" warning). I'll make extra declared = warning, missing = error K-6xx. 

Also propagate through higher-order: passing `(A)->B` function values: effect annotations on function TYPES? Ugh. Function type has no effects in my grammar: `(A, B) -> C`. Then a lambda with io capturing... Memory safety: restrict: function values must be PURE (their types carry no effects). Lambdas with effects: forbidden? Slightly limiting but simple and sound: rule K-6xx: anonymous function bodies must be pure. Hmm but `trasforma(lista, (x) => mostra(x))` would be convenient... but then trasforma needs effects from callback: higher-order effects = complexity. DECIDE: v0.1: function values and type `(A)->B` are pure-only. Documented in section 4 + section 6 (K-601: "funzione anonima con effetti"). Also builtins taking callbacks (filtra, trasforma, ripiega, ordina) are pure. Good, this is a clean verifiable rule, mention future in section 11.

Evaluation semantics (for the reference interpreter): document precisely in... where? Section 1 or 3? Add a subsection in section 3 under each concept + a "semantica di esecuzione" note in section 4? Let me add to section 1 or a dedicated subsection 2.x "note semantiche generali": evaluation order left-to-right, short-circuit e/o, call-by-value, immutability, deep copies irrelevant (immutable). I'll put a "Semantica di esecuzione (normativa)" subsection inside section 3 intro or section 4. Actually make it section 3.0 preamble: "Regole generali di esecuzione". Then nine concepts follow. Good.

Exit codes: `why esegui file.why`: 0 success, 1 avvio raised error, 2 diagnostics errors, 3 internal? Define table.

Now, also section 1 must include: deliverables of kernel: lexer, parser, formatter, type checker, effect checker, reference interpreter, module loader, diagnostic engine, test runner CLI `why`. And non-goals: no codegen for target languages (levels 3+), no model calls, no registry (SPEC-02), no dialects' internals.

Registry/determinism: kernel provides `why verifica`? Not needed.

Alright, also think: "identificatori, valori letterali (numeri, testo, ecc.), espressioni, operatori, dichiarazioni, blocchi, moduli" — covered.

Let me also define operator behavior tables: `+` on numero (64-bit, overflow K-714), decimale, testo (concat); `-`,`*` numero/decimale mixed promote; `/` numero: integer division truncation toward zero; decimale: IEEE; `/` by zero K-716 (both); `%` numero only (decimale `%`? banned K-301: use function? keep numero only). comparisons on numero, decimale, testo (lexicographic by code point), booleano? false<true? disallow booleano ordering (only == / !=). Lists/maps/sets/dati: == and != only (structural). Functions/opaque: no comparison. `==` on any two operands: types must be compatible; `x == nulla` special. Division int: `7 / 2 == 3`, `-7 / 2 == -3` (truncate toward zero); `%`: Euclid: `-7 % 3 == 2`, `7 % -3`? divisor negative: reject? Euclid with negative divisor: r in [0, |d|)? Define: result always in [0, abs(d)) for d != 0. So `7 % -3 == 1`. Document exact.

Now write the document. It'll be long (I aim ~900-1100 lines). Must be careful to keep all consistent. Let me carefully compose.

Also constraints on me: "VINCOLI: scrivi SOLO il file E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md con il tool write. Non creare ne' modificare nessun altro file." So exactly one write. I already read PROGETTO.md (read-only, fine). No other files. Can I do a websearch for EBNF syntax? I know EBNF well; not needed. Skip web searches.

Let me make sure docs directory exists: "La cartella docs esiste gia'." Trust it. Write directly.

Let me now draft the entire document mentally in sections, being precise. I'll write it in Italian. Careful: no em dashes, no emoji. Short sentences.

Structure:

# SPEC-01: Il Kernel di WhyCode
Versione del documento, data, stato.

## 1. Scopo del kernel e posto nell'architettura
- 1.1 Cos'e' il kernel
- 1.2 Cosa il kernel deve fare (deliverable)
- 1.3 Cosa il kernel non fa (non-obiettivi)
- 1.4 La regola d'oro
- 1.5 Requisiti non funzionali (determinismo, no modello, no cloud, no GPU, piccolezza, stabilità)

## 2. Grammatica formale (EBNF)
- 2.0 convenzioni della notazione (EBNF ISO-ish, notazione con virgolette, etc.)
- 2.1 Trivia: spazi e commenti (R-001..R-008)
- 2.2 Identificatori e parole riservate (R-009..R-012 + lista parole riservate)
- 2.3 Letterali (R-013..R-024)
- 2.4 Espressioni (R-025..R-045) + precedenza table
- 2.5 Istruzioni (R-046..R-065)
- 2.6 Dichiarazioni (R-066..R-085)
- 2.7 Tipi (R-086..R-095)
- 2.8 File, moduli, dialetti (R-096..R-102)
- 2.9 Note al parsing (longest match, disambiguazioni, limiti)

Rule count: let me plan numbering to ~R-100. I need to write each rule carefully. Let me enumerate as I write; keep them sequential and referenced in text.

## 3. I nove concetti universali
- 3.0 Semantica di esecuzione generale (normativa)
- 3.1 Valore
- 3.2 Tipo
- 3.3 Funzione
- 3.4 Flusso
- 3.5 Effetto
- 3.6 Dato
- 3.7 Vincolo
- 3.8 Intenzione
- 3.9 Test
Each: sintassi, semantica, esempi, errori tipici.

## 4. Sistema di tipi
- 4.1 Primitivi (table)
- 4.2 Composti (table)
- 4.3 Tipi opachi
- 4.4 Tipi raffinati
- 4.5 Unione e dati
- 4.6 Funzioni (variance)
- 4.7 Inferenza minima (rules list)
- 4.8 Compatibilita' (matrix + conversioni implicite)
- 4.9 Uguaglianza strutturale
- 4.10 tipo mai/bottom interno

## 5. Unita', moduli, versionamento
- 5.1 File e unita' di compilazione
- 5.2 Nomi e visibilita'
- 5.3 Import
- 5.4 Versionamento della grammatica
- 5.5 Compatibilita' futura (policy table)
- 5.6 Catalogo funzioni integrate (big table) — hmm where? Maybe better a separate section? Required structure has no section for builtins; put catalog in section 4? It's functions, put in section 3.3 (funzione)? The catalog is long. I'll add it as subsection 5.6 "Preludio: il catalogo delle funzioni e dei tipi predefiniti". Actually more logical: section 4 covers types; prelude functions fit in 3.3 or standalone. The structure says "puoi aggiungere sotto-sezioni, non togliere sezioni". Adding "5.6 Preludio" is fine, or a section 3.10 "Il preludio (funzioni e tipi predefiniti)". Let me put it as 3.10: "Preludio standard" — no wait, prelude includes types too (errore, opzionale...). Types are in 4. Let me place: 3.10 = preludio funzioni + builtin values; 4.x lists builtin types. OK.

## 6. Esempi progressivi (13+ with two-file example)
## 7. Errori e diagnostica (codes table + warnings + JSON format + exit codes + limiti)
## 8. Estensione e dialetti
## 9. Formato del file .why (+ esempio completo)
## 10. Test del kernel
## 11. Decisioni aperte e alternative scartate

Let me write the material now. I'll be careful with EBNF numbering and consistency. Let me write out all EBNF rules fully now (planning the exact text):

Conventions: EBNF meta: `=` def, `|` alternation, `,` concat, `[ ]` optional, `{ }` zero+, `( )` group, `"..."` terminal literal, `-` difference (x - y), `


[17/10 02:10:27] The user says the file doesn't exist and I need to write it NOW with the write tool. Let me check what's in the docs folder to understand conventions from other SPEC files, then write the complete document.

Let me first look at the existing files to be consistent (they might have numbering conventions etc.). But the instruction says don't touch other files - reading is fine. Let me quickly read a bit of one SPEC to match style, and confirm directory contents. Actually, to save time, I could just read one spec header to see style. Let me glob the docs dir.

Actually the user said "Scrivilo ORA" - write it now. Let me quickly peek at one existing spec to align style (like SPEC-02) - that would help consistency. But it also could consume context. Let me just do a quick listing and maybe read the first 50 lines of one file to see conventions.

Then write the full document. I already planned the whole content in my previous thinking. Now I need to actually produce it as a write tool call. This is a huge document (aiming for 900+ lines). Let me be efficient and write it carefully.

Let me check the docs directory first.


[17/10 02:10:34] The glob tool with that pattern found no files. Let me try with a different pattern.


[17/10 02:10:36] The docs folder exists with other SPEC files. SPEC-01 is missing. Let me peek at one spec briefly to match the style/conventions (e.g., heading style, no em dashes). Let me read the beginning of SPEC-02 to align.


[17/10 02:10:38] The style is clear: `# SPEC-XX: Titolo`, stato, prerequisiti, sections numbered, simple Italian, no em dashes (they use apostrophes like "e'"), tables, code blocks indented or fenced.

Let me check what SPEC-03 might reference about the kernel. Actually, the missing SPEC-01 is exactly what I need to write. Let me also peek at SPEC-04 or others for references to kernel syntax (like K- codes) to be consistent. Actually there's no SPEC-03 in the list either (PIANO-IMPLEMENTAZIONE, SPEC-02, 04, 05, 07). SPEC-06 mentioned as "knowledge base". Let me quickly grep for "K-" codes in existing docs to see if they reference kernel error codes with specific numbering.


[17/10 02:10:43] There's a PIANO-IMPLEMENTAZIONE.md with an "Appendice B. Bozza della grammatica kernel". This is critical: SPEC-01 must be consistent with the plan's draft grammar. Let me read Appendix B of PIANO-IMPLEMENTAZIONE.md (line 786 onwards) and also section around line 197-210 and 308-330 to understand the intended structure (src\kernel etc.).


[17/10 02:10:45] Interesting. The PIANO has a draft grammar with `intento`, `vincoli`, `uscita` blocks. But my SPEC-01 is supposed to be the definitive kernel spec ("la bozza della grammatica sta in docs\KERNEL.md (decisione F0, bozza in appendice B)"). The user's instructions for SPEC-01 are very explicit: 11 sections, 9 universal concepts (valore, tipo, funzione, flusso, effetto, dato, vincolo, intenzione, test), EBNF grammar, etc. The draft in Appendix B is illustrative ("bozza", "si approva in F0"); SPEC-01 supersedes/refines it.

However, I should stay reasonably compatible with the plan where possible:
- Comment `#` to end of line. Good, I chose `#`.
- Names: letters, numbers, underscore. Good.
- Blocks. Good.
- The draft uses `intento`, `vincoli`, `uscita` as top-level blocks. My design uses `intenzione` as a declaration concept. The nine concepts say "intenzione". The draft's `intento` block is the illustrative form from PROGETTO.md section 5 (`INTENTO`, `VINCOLI`, `USCITA`). 

Hmm. Should SPEC-01 adopt the `intento`/`vincoli`/`uscita` block trio as the top-level structure? The user's instructions say: nine concepts with syntax and semantics: valore, tipo, funzione, flusso, effetto, dato, vincolo, intenzione, test. The grammar must cover "commenti, identificatori, valori letterali, espressioni, operatori, dichiarazioni, blocchi, moduli".

There's tension: the appendix B draft is a toy illustrative grammar. SPEC-01 is the real complete grammar. I think the best approach: design the real kernel but keep the spirit: top-level can include an `intenzione` declaration (not a top-level wrapper block). But maybe I should ALSO support the PROGETTO.md section-5 style as the `intenzione` declaration's natural-language clauses: `obiettivo` (the intent), `vincoli` (constraints in natural language), and the output side handled by `verso` (target dialect). That preserves the concept triad INTENTO/VINCOLI/USCITA within `intenzione` declarations:

```
intenzione pulisci(cammino: testo) -> testo effetti [io, errore]
  obiettivo "..."
  vincoli "..."
  verso qualsiasi
```

That maps nicely: obiettivo = INTENTO, vincoli = VINCOLI, verso = USCITA (where the result goes). 

For SPEC-01 I'll write the complete formal grammar as planned. The other specs (02, 04, 05, 07) may reference kernel syntax; let me quickly grep for `.why` examples in those specs to keep syntax compatible. Let me check SPEC-04 (sintesi) and PIANO for any .why code examples, and SPEC-02 for "Modello di Comprensione". Actually to be safe and efficient, let me grep for "valore |funzione |intenzione |vincolo |test " patterns in the docs.


[17/10 02:10:51] Now let me look at the PIANO-IMPLEMENTAZIONE.md section 4.2 about `src\kernel` and the planned CLI (`tools/whycode.js` with commands studia, capisci, traduci, collassa, replay, report). Let me read PIANO lines 100-240 and 300-330 to understand the kernel's expected responsibilities so SPEC-01 matches.


[17/10 02:10:53] I have a good picture now. The plan expects:
- `src\kernel`: tokenizer, parser, AST, pretty-print, evaluator. API: `parse(fonte)`, `stampa(ast)`, `valuta(ast, contesto): Intento`.
- `valuta` transforms the AST into the "modello di intento" used by upper levels! Interesting: the kernel evaluator produces an Intento (the semantic intent model). So `intenzione` declarations are the connection point: `valuta` evaluates the kernel program and yields the intent model.
- Tests: 40 parse files, 10 broken with riga/colonna, 20 roundtrips, empty file, comments-only file.
- `esempi\intenti\pulisci-righe.why` exists as intent files.
- CLI: `node build\tools\whycode.js collassa esempi\intenti\pulisci-righe.why` = collapse an intent file.

So SPEC-01 should define the kernel so that an "intento file" like `pulisci-righe.why` is valid WhyCode: an `intenzione` declaration with obiettivo/vincoli, possibly `verso`, optionally `realizza`.

Also, the appendix B draft shows a possible simplification but it's a "bozza" that "si approva in F0" via docs\KERNEL.md. Note: PIANO says grammar doc will be `docs\KERNEL.md`, but the user explicitly wants `docs\SPEC-01-KERNEL.md` (consistent with the other SPEC files naming). Fine: SPEC-01-KERNEL.md is the file to write.

Also note the UAST tags exist in comprensione; not needed here.

Also check PIANO section 12 maybe lists "decisioni F0"? Let me check what section 12 is about and if there are specific kernel decisions I must respect (e.g., 15 UAST labels). Let me grep quickly for "sezione 12" or "Appendice" content. Actually line 214 says "decisioni F0, elenco in sezione 12". Let me read PIANO around section 12 and any F0 requirements about kernel (maybe a list of 40 test file kinds). Let me read lines 300-345 (F0 section).


[17/10 02:10:58] I now have a solid picture. Key constraints from PIANO that SPEC-01 must be compatible with:

1. Kernel deliverables: tokenizer, parser, AST, pretty-print, valutatore (parse, stampa, valuta).
2. F0 acceptance: parse 40 files, errors with riga+colonna on 10 broken files, 20 roundtrip goldens, empty file, comments-only file.
3. `valuta(ast, contesto): Intento`: the kernel evaluator produces an intent model.
4. Intent files like `esempi\intenti\pulisci-righe.why` are kernel programs (`collassa esempi\intenti\pulisci-righe.why`).
5. Zero network in all tests; zero model required.
6. CLI name `whycode`/`why`? Plan uses `node build\tools\whycode.js`. OK.

Now, about compatibility between my planned syntax and Appendix B draft: the draft is a placeholder ("bozza", "si approva in F0"). SPEC-01 IS the F0 approval document. I'll note in section 11 that the Appendix B sketch was superseded: the real grammar formalizes the same concepts (`intento` becomes `intenzione`, `vincoli`/`uscita` become fields of the intention). Also good: keep `#` comments (draft), lowercase keywords (draft says "Tutto minuscolo"), names with letters/numbers/underscore (draft), blocks (draft), no language names (draft rule 5), errors with riga/colonna (draft rule 6). My design respects all of those. 

One more decision: the draft example uses `intento leggiEscrivi { ... }` as a wrapper containing declarations. My design: `intenzione nome(sig) -> tipo` declaration with `obiettivo`/`vincoli`/`verso`/`realizza`. Slight difference but same concept. To increase compatibility with upper levels ("valuta produces Intento"), I'll make sure `intenzione` and `test` blocks are first-class and the evaluator output (Intento) is described: section 1 defines `valuta` output as "Modello di Intento" with fields derived from intenzione declarations. I'll describe the exact JSON shape of the evaluated intent at a minimal level? The FORMATI.md defines the intent model schema (per PIANO: Scheda Linguaggio, Modello di Comprensione, riga Registro Collasso). The intent model used by quantico (`Intento`) isn't necessarily in FORMATI. To be safe, I'll define a minimal JSON shape of the evaluated kernel program in section 1.5 or section 9? Hmm, the user's required section list doesn't include it explicitly, but "Section 1: scopo e posto nell'architettura (perche' e' il fondamento)" and the requirement "un altro agente puo' implementare il kernel partendo solo da questo documento" strongly suggest specifying `valuta` output minimally. I'll add subsection in section 1: "1.6 Deliverable e API interna" with parse/stampa/valuta signatures and the minimal JSON of `Esito<Kernel>`? AST shape? Hmm, that could balloon. Let me include a compact AST node table (node kinds) and the Intento JSON minimal shape. That makes the spec truly implementable. I'll keep it tight: AST node list ~30 nodes, and Intento JSON with the essence (declarations, intenzioni with obiettivo/vincoli/verso/realizza, test list, effetti usati, hash stabile). Note: the hash/pinnning of collasso is Level 2, but `valuta` output feeds it.

Also PIANO says error format "riga, colonna, cosa manca" and "il parser non tira mai eccezioni crude". Include in section 7.

Exit codes and CLI: `whycode` is the CLI tool; but kernel-level CLI could be `why`. Plan uses `node build\tools\whycode.js studia|capisci|traduci|collassa|replay|report`. Kernel-specific commands: `parsa`, `stampa`, `valuta`, `esegui`? Keep consistent: section 10 defines test commands `npm test`, `npm run golden:verifica`, `npm run golden:aggiorna -- --conferma`. I'll define kernel CLI subcommands: `parsa`, `stampa`, `valuta`, `esegui`, `prova` (run tests of .why files). Keep minimal and consistent with plan's naming (Italian verbs).

Now about SPEC-01's "grammar version": v0.1.

Also: should I keep `variabile`/`valore`? The draft appendix says nothing about it; fine.

One important thing: the user instruction says nine concepts with syntax+semantics+examples+typical errors for each. Also section 6: at least 12 progressive examples. Section 7: error catalog K-001... Section 10: kernel tests including automatic test scanning for language names in kernel. Section 11: open decisions.

Length: minimum 400 lines; I'll aim ~1000-1200 lines. Must be careful to be consistent throughout. Let me now also decide filenames/locations referenced: `tests\golden\`, `npm run golden:verifica` per PIANO.

Let me also double-check the `.why` empty file and comments-only file must parse fine (F0 test). So grammar must allow zero declarations. Yes: `file = spazi, { dichiarazione }, EOF`.

Also "un file con soli commenti" parses fine. Good.

Now, let me also make sure about `valuta` semantics: evaluating a top-level `valore` with pure initializer is fine; what about `avvio`? In F0, `valuta` produces the Intento model, not necessarily running programs. But tests exist? The `test` blocks: F0 kernel "valutazione" = evaluate? I'll define two evaluation modes:
- `valuta(ast, contesto): Intento`: builds the intent model (declarations, constraints, intentions, tests). Never executes effectful code. Raises K-8xx if program invalid? No: `valuta` assumes typechecked AST.
- The reference evaluator for executing kernel code (used by `esegui` and by test blocks) is a separate API `esegui(ast, contesto): Esito<Esecuzione>` that runs `avvio` or test blocks. In F0 maybe only `valuta` is needed, but for kernel tests (golden execution) we need the evaluator too. PIANO 4.2 says "valutare la grammatica" and API has `valuta`. I'll define both, noting `esegui` is required for test blocks and for verifying example behaviors (self-hosting of tests). It fits F0 deliverable "src\kernel completo (parser, stampa, valutazione)".

Time to write. Structure with precise EBNF numbering. I will now carefully produce the final document. Plan the EBNF numbering sequentially as I write; I'll write rules grouped, with numbers R-001 onward. Let me count roughly and just write them in order, being very careful. I'll do the grammar split:

2.1 Notazione e convenzioni: meta only, no rules.
2.2 Trivia: R-001 spazi, R-002 a_capo, R-003 commento, R-004 commento_blocco, R-005 commento_riga, R-006 spazio_o_tab. 

Let me define terminal set:
- R-001 spazio = " " | tab
- R-002 a_capo = lf | cr, [lf]
- R-003 spazi = { spazio | a_capo | commento }
- R-004 commento = commento_blocco | commento_riga (longest match priority note)
- R-005 commento_blocco = "#*", { qualsiasi_carattere - "*#" }, "*#"
- R-006 commento_riga = "#", { qualsiasi_carattere - (cr | lf) }

2.3 Identificatori:
- R-007 identificatore = inizio, { seguito }
- R-008 inizio = lettera_unicode | "_"
- R-009 seguito = lettera_unicode | cifra | "_"
- R-010 cifra = "0".."9"
- R-011 lettera_unicode = lettera nei gruppi Unicode L*, Nd escluso? Keep "categoria L (lettere), inclusi accentati"; NFC normalize.
- R-012 identificatore_riservato... the reserved words list as terminal:
- R-012 parola_riservata = "altrimenti" | "caso" | ... (list)

2.4 Letterali:
- R-013 numero_lit = cifra, { [ "_" ], cifra }  — careful: "1__2" forbidden, trailing/double underscore. Formal: cifra, { cifra | ( "_", cifra ) }. Good.
- R-014 decimale_lit = numero_lit, ".", numero_lit, [ esponente ] | numero_lit, esponente
- R-015 esponente = ("e" | "E"), [ segno ], numero_lit
- R-016 segno = "+" | "-"
- R-017 testo_lit = '"', { carattere_testo | escape }, '"'
- R-018 carattere_testo = qualsiasi_carattere - ( '"' | "\" | cr | lf )
- R-019 escape = "\", ( "n" | "t" | "r" | '"' | "\" | "u", "{", cifra_esadecimale, { cifra_esadecimale }, "}" )
- R-020 cifra_esadecimale = cifra | "a".."f" | "A".."F"
- R-021 vero_lit = "vero"
- R-022 falso_lit = "falso"
- R-023 nulla_lit = "nulla"
- R-024 lista_lit = "[", [ lista_elementi ], "]"
- R-025 lista_elementi = espressione, { spazio_virgola, espressione }, [ spazio_virgola ]
- R-026 spazio_virgola = spazi, ",", spazi
- R-027 insieme_lit = "insieme", spazi, "{", [ lista_elementi ], "}"
- R-028 mappa_lit = "mappa", spazi, "{", [ coppie_mappa ], "}"
- R-029 coppie_mappa = coppia_mappa, { spazio_virgola, coppia_mappa }, [ spazio_virgola ]
- R-030 coppia_mappa = espressione, spazi, "=>", spazi, espressione

2.5 Espressioni:
- R-031 espressione = esp_o
- R-032 esp_o = esp_e, { spazi, "o", spazi, esp_e }
- R-033 esp_e = esp_non, { spazi, "e", spazi, esp_non }
- R-034 esp_non = "non", spazi, esp_non | esp_confronto
- R-035 esp_confronto = esp_somma, [ spazi, op_confronto, spazi, esp_somma ]
- R-036 op_confronto = "==" | "!=" | "<" | "<=" | ">" | ">="
- R-037 esp_somma = esp_prodotto, { spazi, ("+" | "-"), spazi, esp_prodotto }
- R-038 esp_prodotto = esp_unaria, { spazi, ("*" | "/" | "%"), spazi, esp_unaria }
- R-039 esp_unaria = "-", spazi, esp_unaria | esp_postfissa
- R-040 esp_postfissa = esp_primaria, { accesso }
- R-041 accesso = spazi, ( chiamata | indice | campo | costruzione_dato )
- R-042 chiamata = "(", [ argomenti ], ")"
- R-043 argomenti = espressione, { spazio_virgola, espressione }, [ spazio_virgola ]
- R-044 indice = "[", spazi, espressione, spazi, "]"
- R-045 campo = ".", spazi, identificatore
- R-046 costruzione_dato = "{", [ campi_valore ], "}"   — hmm: construction follows a name: `Coppia { ... }`. As an "accesso"? `nome { ... }` where nome is identifier. If I put costruzione_dato under accesso, then `a.b { }` allowed — harmless but weird. Simpler: make it primary-level: `esp_primaria = ... | costruzione` where costruzione = qualificato, spazi, "{", campi, "}". But wait ambiguity: `se x {` — se's condition is espressione; parser in se expects expression then block `{`. If expression grammar allows `ident { }` constructions, then `se x { ritorna }` would parse `x { ... }` as construction!! Ambiguity hell. Fix: only allow construction when the brace contains at least one `campo: espressione` pair? Still ambiguous greedy parse but deterministic rule "if `{` follows a qualified name in expression position, try construction; if fails (no `ident:` first) then backtrack to se-block"?? Backtracking is implementable but ugly. ALTERNATIVE: marked construction keyword: `Coppia da { primo: 1 }`? or use `nuovo Coppia { ... }`? Adding `nuovo` keyword! `nuovo Punto { x: 1, y: 2 }` — unambiguous (keyword-led), readable, universal concept ("create value of type"). YES: `nuovo` prefix. Grammar: R-04x costruzione_dato = "nuovo", spazi, identificatore, [ generici? ], spazi, "{", [ campi_valore ], "}" — put in primary. Type params explicit rarely needed: allow `nuovo Coppia { ... }` inference from context or fields; explicit generics: `nuovo lista`? no lists have literals. For generic dati with ambiguous field types empty? dati must have fields (at least one), so inference from fields works except recursive/empty. Allow optional explicit: `nuovo Coppia<numero, testo> { ... }`. OK include [ generici ] — but `nuovo` in expression: `nuovo` is a keyword now. Good.

Also union variant construction `cerchio(3.0)`: plain call syntax (identifier call) resolved by type checker: if name is variant constructor => construction. Calls and variants share syntax. Deterministic resolution rule: names of declared variants resolve to constructors; name shadows? Function and variant with same name = K-2xx conflict. OK.

- R-047 campi_valore = campo_valore, { spazio_virgola, campo_valore }, [ spazio_virgola ]
- R-048 campo_valore = identificatore, spazi, ":", spazi, espressione
- R-049 funzione_anonima = "(", [ parametri_anonimi ], ")", spazi, "=>", spazi, espressione
- R-050 parametri_anonimi = parametro, { spazio_virgola, parametro }  (parametro reused from function decl: ident : tipo [= esp]) — default values in lambdas? Allow (reuse parametro). OK.
- R-051 esp_primaria = letterale | nome_qualificato | funzione_anonima | costruzione_dato | raggruppamento
- R-052 letterale = numero_lit | decimale_lit | testo_lit | vero_lit | falso_lit | nulla_lit | lista_lit | insieme_lit | mappa_lit
- R-053 nome_qualificato = identificatore, { spazi, ".", spazi, identificatore }
- R-054 raggruppamento = "(", spazi, espressione, spazi, ")"

Wait conflict: funzione_anonima starts with "(" and raggruppamento starts with "(": `( a + b )` vs `(x: numero) => x`. Parser: parse "("; if next tokens match `ident : tipo [, ...] ) =>` then lambda else grouping. Lookahead: after `(`, if `identificatore spazi ":"` then lambda params; if `)` then could be `() =>` (zero params lambda) or error-empty-group. Deterministic: after `(`: if `)` peek next after `)` for `=>`: lambda else error "espressione attesa". Implementable with lookahead. Note it in 2.10 parse notes.

Statement grammar:
- R-055 blocco = "{", { spazi, istruzione, spazi }, spazi_opt? , "}" → write `"{", { spazi, istruzione, spazi }, "}"` (spazi handles trailing).
- R-056 istruzione = dichiarazione_locale | assegnazione | istruzione_flusso | ritorna_istr | solleva_istr | prova_istr | vincolo_istr | verifica_istr | espressione
- R-057 dichiarazione_locale = ("valore" | "variabile"), spazi, identificatore, [ spazi, ":", spazi, tipo ], spazi, "=", spazi, espressione
- R-058 assegnazione = percorso, spazi, "=", spazi, espressione
- R-059 percorso = identificatore, { accesso }   — but accesso includes chiamata/costruzione: must restrict to indice | campo. Define R-059 percorso = identificatore, { spazi, ( indice | campo ) } and note that assignment target chains only index/field.
Ambiguity note: `a.b = c` statement vs expression `a.b` followed by `=`: parser sees `=` → assignment. `a(1) = 2` → parse error (K-1xx) since percorso doesn't allow chiamata: parser must detect: parse percorso greedily with indice/campo only. If user writes `a(1) = 2`, expression-statement parse yields call then finds `=` → K-105? define specific K code "assegnazione a espressione non assegnabile" K-1xx. OK.
- R-060 istruzione_flusso = se_istr | mentre_istr | per_ogni_istr | scelta_istr | interrompi_istr | continua_istr
- R-061 se_istr = "se", spazi, espressione, spazi, blocco, { spazi, "altrimenti", spazi, "se", spazi, espressione, spazi, blocco }, [ spazi, "altrimenti", spazi, blocco ]
- R-062 mentre_istr = "mentre", spazi, espressione, spazi, blocco
- R-063 per_ogni_istr = "per", spazi, "ogni", spazi, identificatore, spazi, "in", spazi, espressione, spazi, blocco
- R-064 scelta_istr = "scelta", spazi, espressione, spazi, "{", spazi, { caso_istr, spazi }, [ "altrimenti", spazi, blocco, spazi ], "}"
- R-065 caso_istr = "caso", spazi, schema, [ spazi, "se", spazi, espressione ], spazi, blocco
- R-066 schema = letterale | "_" | schema_nome
- R-067 schema_nome = identificatore, [ spazi, "(", spazi, identificatore, { spazio_virgola, identificatore }, spazi, ")" ]
- R-068 interrompi_istr = "interrompi"
- R-069 continua_istr = "continua"
- R-070 ritorna_istr = "ritorna", [ spazi, espressione ]
- R-071 solleva_istr = "solleva", spazi, espressione
- R-072 prova_istr = "prova", spazi, blocco, spazi, "se", spazi, "errore", [ spazi, "(", spazi, identificatore, spazi, ")" ], spazi, blocco, [ spazi, "sempre", spazi, blocco ]
- R-073 vincolo_istr = "vincolo", spazi, espressione, [ spazi, ",", spazi, testo_lit ]
- R-074 verifica_istr = "verifica", spazi, espressione, [ spazi, ",", spazi, testo_lit ] | "verifica_errore", spazi, espressione

Top declarations:
- R-075 intestazione = intestazione_modulo | intestazione_dialetto
- R-076 intestazione_modulo = "modulo", spazi, nome_modulo, [ spazi, "grammatica", spazi, versione ]   (wait: is version maybe `versione` keyword? I earlier used "grammatica 0.1": `modulo nome grammatica 0.1`. keep)
- R-077 intestazione_dialetto = "dialetto", spazi, nome_modulo, [ spazi, "versione", spazi, testo_lit ]  — hmm for dialect I use `versione "0.3"` as text. Inconsistent: module grammar version uses `grammatica 0.1` numeric; dialect version `versione "0.3"` text. Make dialect `versione` also MAJOR.MINOR numeric: `versione 0.3`. Consistent, simpler: R-077 = "dialetto", spazi, nome_modulo, [ spazi, "versione", spazi, versione ]. 
- R-078 nome_modulo = identificatore (lowercase convention, warning only)
- R-079 versione = numero_lit, ".", numero_lit
- R-080 import = "usa", spazi, testo_lit, [ spazi, "come", spazi, identificatore ]
- R-081 dichiarazione = dichiarazione_funzione | dichiarazione_dato | dichiarazione_tipo | dichiarazione_opaco | dichiarazione_vincolo? (no standalone) | dichiarazione_intenzione | dichiarazione_test | dichiarazione_fornisce | dichiarazione_valore_top
- R-082 dichiarazione_valore_top = "valore", spazi, identificatore, [ spazi, ":", spazi, tipo ], spazi, "=", spazi, espressione | "variabile", ... same (module state)
Actually simplify: reuse dichiarazione_locale for top level (same syntax). Yes: R-081 dichiarazione = ... | dichiarazione_locale. Careful: top-level `variabile` = module state (stato effect on access) vs local `variabile`: semantic distinction, same syntax. Good.
- R-083 dichiarazione_funzione = "funzione", spazi, firma, spazi, [ clausola_prima, spazi ], [ clausola_dopo, spazi ], blocco
- R-084 firma = identificatore, [ generici_nomi ], spazi, "(", [ parametri ], ")", spazi, "->", spazi, tipo, [ spazi, "effetti", spazi, elenco_effetti ]
- R-085 generici_nomi = "<", spazi, identificatore, { spazio_virgola, identificatore }, spazi, ">"
- R-086 parametri = parametro, { spazio_virgola, parametro }
- R-087 parametro = identificatore, spazi, ":", spazi, tipo, [ spazi, "=", spazi, espressione ]
- R-088 elenco_effetti = "[", spazi, nome_effetto, { spazio_virgola, nome_effetto }, spazi, "]"
- R-089 nome_effetto = "io" | "stato" | "errore"
- R-090 clausola_prima = "prima", spazi, blocco
- R-091 clausola_dopo = "dopo", spazi, blocco
- R-092 dichiarazione_dato = "dato", spazi, identificatore, [ generici_nomi ], spazi, "{", spazi, campi_dato, spazi, "}"
- R-093 campi_dato = campo_dato, { spazio_virgola, campo_dato }, [ "," ]
- R-094 campo_dato = identificatore, spazi, ":", spazi, tipo
- R-095 dichiarazione_tipo = "tipo", spazi, identificatore, [ generici_nomi ], spazi, "=", spazi, definizione_tipo
- R-096 definizione_tipo = tipo_base, [ spazi, "dove", spazi, espressione ] | elenco_varianti
   with parse rule: parse tipo; if `dove` → raffinato; elif `|` → unione (prima variante era nome semplice); else alias. Write EBNF honestly: definizione_tipo = tipo, [spazi, "dove", spazi, espressione] | variante, { spazi, "|", spazi, variante } ; plus disambiguation note.
- R-097 variante = identificatore, [ "(", spazi, tipo, { spazio_virgola, tipo }, spazi, ")" ]
- R-098 dichiarazione_opaco = "opaco", spazi, identificatore, { spazio_virgola, identificatore }
- R-099 dichiarazione_intenzione = "intenzione", spazi, firma, spazi_obbligatori? Rows: { spazi, riga_intenzione }, [ spazi, "realizza", spazi, blocco ]. Need obiettivo first semantical. Write: dichiarazione_intenzione = "intenzione", spazi, firma, spazi, riga_obiettivo, { spazi, riga_intenzione }, [ spazi, "realizza", spazi, blocco ] ; where riga_intenzione includes obiettivo too... cleaner: riga_obiettivo separate: R-100 riga_obiettivo = "obiettivo", spazi, testo_lit ; R-101 riga_intenzione = riga_vincoli | riga_verso | riga_obiettivo (allowed repeated)? Let me do: obiettivo (one, required), then any of vincoli/verso (multiple vincoli allowed, one verso). EBNF: dichiarazione_intenzione = "intenzione", spazi, firma, spazi, riga_obiettivo, { spazi, riga_extra }, [ spazi, "realizza", spazi, blocco ] ; riga_extra = riga_vincoli | riga_verso ; riga_vincoli = "vincoli", spazi, testo_lit ; riga_verso = "verso", spazi, ( identificatore | "qualsiasi" ).
- R-102 dichiarazione_test = "test", spazi, testo_lit, spazi, blocco
- R-103 dichiarazione_fornisce = "fornisce", spazi, identificatore, { spazio_virgola, identificatore }

Types:
- R-104 tipo = tipo_primario, [ spazi, "->"...] no: function types: tipo = tipo_funzione | tipo_nominale | tipo_generico | tipo_raggruppato
- R-105 tipo_funzione = "(", [ spazi, tipo, { spazio_virgola, tipo }, spazi ], ")", spazi, "->", spazi, tipo
   Conflict: `(numero)` grouping vs function... `(numero) -> numero` is function; `(numero)` alone = raggruppamento. Same lookahead approach as lambda. OK.
- R-106 tipo_nominale = identificatore_qualificato (for dialect opaque qualified names: `alias.Tipo`)
- R-107 tipo_generico = ("lista" | "mappa" | "insieme" | "opzionale"), spazi, "<", spazi, tipo, { spazio_virgola, tipo }, spazi, ">"
- R-108 tipo_primario = "numero" | "decimale" | "testo" | "booleano" | "vuoto" | "errore"
- R-109 tipo_raggruppato = "(", spazi, tipo, spazi, ")"
Hmm wait, generic user type `Coppia<numero, testo>`: that's tipo_nominale with args. Merge: R-106 tipo_nominale = identificatore_qualificato, [ spazi, "<", spazi, tipo, { spazio_virgola, tipo }, spazi, ">" ]. And built-in generic constructors lista/mappa/insieme/opzionale: they're keywords so: R-107 tipo_generico_predefinito = ("lista" | "insieme" | "opzionale"), "<", tipo, ">" | "mappa", "<", tipo, ",", tipo, ">". Write precisely.

File:
- R-110 file = spazi, [ intestazione, spazi ], { dichiarazione | import, spazi }, fine_file
- R-111 fine_file = EOF

Hmm I should also allow BOM: fine_file note. And note: if file is empty → valid (no declarations, no header).

Also note about `spazi` used between tokens everywhere in grammar: EBNF written with explicit spazi; implementers tokenize and skip trivia between tokens (annotate).

Numbering: I'll renumber in final doc as R-001...R-099 or so. Let me not obsess; I'll write them sequentially and count as I go. Approximate total ~95 rules. Fine.

Sections and subsections numbering: 1, 1.1...; section 2 with 2.1 EBNF notation, 2.2 trivia, etc.

Also tables:
- precedenza e associatività table.
- operatori per tipo table.
- tipi primitivi table.
- composti table.
- effetti table.
- compatibilità matrix.
- parole riservate list.
- builtins catalog table(s).
- diagnostics tables (errors, warnings).
- JSON diagnostic format.
- exit codes.
- versioning policy table.
- golden test structure tree.
- open decisions table (stile: decisione, scelta, alternative scartate, motivo).

Examples: 14 examples numbered E1..E14 plus full file. Let me finalize example contents (must be valid!):

E1 valori e letterali (pure):
```
modulo primi_passi

valore saluto = "ciao"
valore anno_corrente = 2026
valore pi_greco_approssimato = 3.14159
valore attivo = vero
valore nessuno = nulla
valore priorita = insieme { "alta", "media", "bassa" }
valore prezzi = mappa { "pane" => 2, "latte" => 3 }
valore primi = [2, 3, 5, 7]
```
Wait `nessuno: opzionale<testo>`? `valore nessuno = nulla` infers opzionale<?> unknown: inference rule: `nulla` alone has "ambiguous type" error unless annotated! Fix example: `valore nessuno: opzionale<testo> = nulla`. Good, and this documents the rule.

E2 funzione pura:
```
funzione doppio(n: numero) -> numero {
  ritorna n * 2
}

funzione somma_tre(a: numero, b: numero, c: numero) -> numero {
  ritorna a + b + c
}
```

E3 flusso:
```
funzione conta_positivi(numeri: lista<numero>) -> numero {
  variabile conta = 0
  per ogni n in numeri {
    se n > 0 {
      conta = conta + 1
    }
  }
  ritorna conta
}
```

E4 se annidato e mentre (con annotazione lista vuota):
```
funzione conto_alla_rovescia(da: numero) -> lista<numero> {
  variabile fuori: lista<numero> = []
  variabile i = da
  mentre i > 0 {
    fuori = aggiungi(fuori, i)
    i = i - 1
  }
  ritorna inverti(fuori)
}
```

E5 scelta su unione + tipo:
```
tipo Forma = cerchio(decimale) | rettangolo(decimale, decimale)

funzione area(f: Forma) -> decimale {
  scelta f {
    caso cerchio(r) { ritorna pi_greco() * r * r }
    caso rettangolo(b, h) { ritorna b * h }
  }
}

funzione nome_forma(f: Forma) -> testo {
  scelta f {
    caso cerchio(_) { ritorna "cerchio" }
    caso rettangolo(_, _) { ritorna "rettangolo" }
  }
}
```
Wildcard in constructor args: schema_nome allows identificatore or `_`? I wrote schema_nome with identificatore only. Fix grammar: arguments = schema_arg = identificatore | "_". Good, allow `_` in args. Adjust schema_nome: [ "(", spazi, argomento_schema, { spazio_virgola, argomento_schema }, spazi, ")" ]; argomento_schema = identificatore | "_".

E6 dato generico:
```
dato Coppia<A, B> {
  primo: A,
  secondo: B
}

funzione scambia<A, B>(c: Coppia<A, B>) -> Coppia<B, A> {
  ritorna nuovo Coppia { primo: c.secondo, secondo: c.primo }
}

valore coppia_numeri = nuovo Coppia { primo: 1, secondo: 2.5 }
```
Wait inference: `nuovo Coppia {primo:1, secondo:2.5}` → Coppia<numero, decimale>. OK.

E7 effetto io + avvio:
```
modulo saluto

funzione avvio() -> vuoto effetti [io] {
  valore nome = chiedi("Come ti chiami? ")
  mostra(incolla(["Ciao", nome], ", ") + "!")
  ritorna
}
```
Hmm incolla(["Ciao", nome], ", ") → "Ciao, Mario"; then + "!" → concat. Good.

E8 errore + prova:
```
funzione eta_da(testo_eta: testo) -> numero effetti [errore] {
  valore forse = numero_da_testo(testo_eta)
  scelta forse {
    caso nulla { solleva errore("eta non valida: " + testo_eta) }
    caso n { ritorna n }
  }
}

funzione eta_o_nulla(testo_eta: testo) -> opzionale<numero> {
  prova {
    ritorna eta_da(testo_eta)
  } se errore (e) {
    ritorna nulla
  }
}
```
Wait: eta_o_nulla returns opzionale<numero>: `ritorna eta_da(...)` returns numero, assignable to opzionale<numero> (T <: opzionale<T>). OK. `e` unused → warning; note it, or use `se errore { }` without parens: then no warning. Keep `(e)` and note "warning atteso, e non usato" or just drop binding. I'll keep (e) and in explanation mention you can omit. Fine.

E9 stato:
```
modulo contatore

variabile totale_chiamate = 0

funzione registra() -> numero effetti [stato] {
  totale_chiamate = totale_chiamate + 1
  ritorna totale_chiamate
}
```

E10 vincoli prima/dopo:
```
funzione media(numeri: lista<numero>) -> decimale
  prima {
    vincolo lunghezza(numeri) > 0, "la lista non puo' essere vuota"
    per ogni n in numeri {
      vincolo n >= 0, "solo numeri non negativi"
    }
  }
  dopo {
    vincolo risultato >= 0.0, "la media non puo' essere negativa"
  }
{
  variabile totale = 0
  per ogni n in numeri {
    totale = totale + n
  }
  ritorna decimale_da(totale) / decimale_da(lunghezza(numeri))
}
```

E11 test:
```
test "media di tre numeri" {
  verifica media([2, 4, 6]) == 4.0
  verifica media([0]) == 0.0, "media di un solo zero"
}

test "vincolo media su lista vuota" {
  verifica_errore media([])
}
```
`verifica_errore media([])` — `media([])`: empty list literal needs type: expected type from signature (lista<numero>): context provides. OK per inference rule "expected type known → fine".
Wait: does `media([])` raise? prima vincolo fails → violazione vincolo raises K-701 → verifica_errore passes (any errore counts; but vincolo failure is "errore di violazione" — is it catchable type errore? Decide: violazione vincolo raises an `errore` (K-701), catchable. OK consistent.)

E12 modulo + import (two files):
geometria.why:
```
modulo geometria

fornisce Forma, area, perimetro

tipo Forma = cerchio(decimale) | rettangolo(decimale, decimale)

funzione area(f: Forma) -> decimale {
  scelta f {
    caso cerchio(r) { ritorna pi_greco() * r * r }
    caso rettangolo(b, h) { ritorna b * h }
  }
}

funzione perimetro(f: Forma) -> decimale {
  scelta f {
    caso cerchio(r) { ritorna 2.0 * pi_greco() * r }
    caso rettangolo(b, h) { ritorna 2.0 * (b + h) }
  }
}

funzione interni() -> numero {
  ritorna 0
}
```
report.why:
```
modulo report

usa "geometria.why" come geo

funzione avvio() -> vuoto effetti [io] {
  valore c = geo.cerchio(2.0)
  mostra("area del cerchio: " + testo_di(geo.area(c)))
  ritorna
}
```
`geo.cerchio(2.0)` — variant constructor via qualified name: allowed? nome_qualificato access then call: `geo.cerchio(2.0)` parses as call of campo `geo.cerchio`. Type checker: constructor of imported type must be exported: `cerchio` not in fornisce list! Exported type Forma: are constructors exported with the type? Rule: `fornisce Forma` exports the type AND its constructors (variants). Document that rule. Good. And `interni` is private: mention that `geo.interni()` from outside = K-201.

E13 intenzione (dominio pulizia):
```
modulo pulisci_righe

intenzione pulisci(cammino: testo) -> testo effetti [io, errore]
  obiettivo "leggere il file, togliere le righe vuote, conservare l'ordine, restituire il testo"
  vincoli "solo lettura del file; nessuna riscrittura; nessuna rete"
  verso qualsiasi
  realizza {
    valore contenuto = leggi_testo(cammino)
    variabile tenute: lista<testo> = []
    per ogni riga in dividi(contenuto, "\n") {
      se lunghezza(pulisci_spazi(riga)) > 0 {
        tenute = aggiungi(tenute, riga)
      }
    }
    ritorna incolla(tenute, "\n")
  }

test "toglie le righe vuote" {
  valore cammino = temporaneo("a\n\nb\n\n\nc\n")
  verifica pulisci(cammino) == "a\nb\nc"
  cancella_file(cammino)
}
```
Hmm `cancella_file` builtin — add to catalog: `cancella_file(cammino) -> vuoto` [io, errore]. OK add it.

E14 test sulla tolleranza? No, that's level 1. E14: intenzione senza realizza (buco dichiarato):
```
modulo da_realizzare

intenzione inverti_lista(l: lista<numero>) -> lista<numero>
  obiettivo "restituire la lista con l'ordine dei numeri invertito"
```
Semantics: valid module; `valuta` reports it as "intenzione aperta" (not error), registered as obligation. B12 in tests.

Maybe also an example of scelta with altrimenti and guards: fold into E5? Add small variant to E4 or E5? Add E-guards: 
```
funzione classifica(n: numero) -> testo {
  scelta n {
    caso 0 { ritorna "zero" }
    caso n se n > 0 { ritorna "positivo" }
    caso n { ritorna "negativo" }
  }
}
```
Wait: `caso 0` literal, `caso n se n > 0` binding+guard, `caso n` binding: two bindings `n` in different cases: allowed (separate scopes). Exhaustive: final binding covers. OK fold into E3 or make E15? The requirement: at least 12 examples. I have 14. 

Section 9 full file example: I'll present `pulizia_repo.why` complete with header, imports, type, dati, functions, constraints, intentions, tests: maybe reuse composed content. I'll write a complete "everything" file ~60 lines. Let me draft it:

```
#* pulizia_repo.why: esempio completo di file .why
   Dimostra: intestazioni, import, tipi, dati, funzioni,
   vincoli, intenzione, test, commenti. *#
modulo pulizia_repo
grammatica 0.1

usa "geometria.why" come geo   ← no, keep self-contained: skip import? The requirement: "esempi di file completi" plural. I'll include import of a companion file named in comment... Let me do two files: `pulizia_repo.why` + `strumenti.why` (imported). That makes it complete and realistic.

# strumenti.why
modulo strumenti

fornisce ripulisci_riga, prime_parole

funzione ripulisci_riga(riga: testo) -> testo {
  ritorna pulisci_spazi(sostituisci(riga, "\t", " "))
}

funzione prime_parole(testo_riga: testo, quante: numero) -> lista<testo> {
  prima {
    vincolo quante >= 0, "quante non puo' essere negativo"
  }
  ...
}
```
Hmm `prime_parole`: implement with `primi` builtin: `ritorna primi(dividi(testo_riga, " "), quante)`. Careful: `primi` clamps? define `primi(l, n)`: n<0 → K-7xx? define: if n >= lunghezza → whole list; n<0 → raise K-721. og: prima block vincolo redundant... fine, shows both.

`pulizia_repo.why`:
```
#* pulizia_repo.why *#
modulo pulizia_repo
grammatica 0.1

usa "strumenti.why" come str

dato Rapporto {
  righe_lette: numero,
  righe_tenute: numero
}

tipo Esito = fatto(Rapporto) | mancato(testo)

funzione pulisci(cammino: testo) -> Esito effetti [io, errore] {
  valore contenuto = leggi_testo(cammino)
  variabile tenute: lista<testo> = []
  variabile lette = 0
  per ogni riga in dividi(contenuto, "\n") {
    lette = lette + 1
    valore pulita = str.ripulisci_riga(riga)
    se pulita != "" {
      tenute = aggiungi(tenute, pulita)
    }
  }
  scrivi_testo(cammino, incolla(tenute, "\n"))
  ritorna fatto(nuovo Rapporto { righe_lette: lette, righe_tenute: lunghezza(tenute) })
}

funzione avvio(argomenti: lista<testo>) -> numero effetti [io, errore] {
  scelta argomenti {
    caso [] { ... }
  }
}
```
Hmm pattern matching on list `[]`! I didn't include list patterns. `scelta argomenti { caso [] ... }` — schema = letterale includes lista_lit! `[]` is a lista_lit literal: pattern matching list equality. But `[x]`? A list literal pattern would be equality match against a literal... `caso []` matches empty list. Actually treating lista_lit as pattern = structural equality. Hmm is that sound with bindings inside? I'll define: schema literal = equality match (including list literals with NO bindings inside; expressions not allowed in patterns). So `caso []` works. But binding sub-patterns in lists (`caso [primo, ...]`)? NOT supported v0.1 (deep patterns future). Document. So in avvio:

```
funzione avvio(argomenti: lista<testo>) -> numero effetti [io, errore] {
  se lunghezza(argomenti) != 1 {
    mostra("uso: pulisci <cammino>")
    ritorna 2
  }
  valore cammino = dentro(prendi(argomenti, 0))
  scelta pulisci(cammino) {
    caso fatto(r) {
      mostra("lette: " + testo_di(r.righe_lette) + ", tenute: " + testo_di(r.righe_tenute))
      ritorna 0
    }
    caso mancato(motivo) {
      mostra("errore: " + motivo)
      ritorna 1
    }
  }
}
```
`dentro(prendi(...))`: prendi returns opzionale<testo>; we checked length == 1 so safe. Good, demonstrates dentro. mancato(motivo): fine. And tests in same file:
```
test "pulisci su file temporaneo" {
  valore cammino = temporaneo("ciao  \n\nmondo\n")
  verifica pulisci(cammino) == fatto(nuovo Rapporto { righe_lette: 3, righe_tenute: 2 })
  cancella_file(cammino)
}
```
Wait pulisci writes the file too, fine. Comparing Esito values with ==: structural equality on union values: allowed (fields comparable). OK. righe_lette: "ciao  \n\nmondo\n" split by \n → ["ciao  ", "", "mondo", ""] = 4 lines, not 3! I must be careful. contenuto = "ciao  \n\nmondo\n": dividi by "\n" → ["ciao  ", "", "mondo", ""] → 4 righe lette. tenute: "ciao"(pulita "ciao") kept, "" skipped, "mondo" kept, "" skipped → 2. Fix test: righe_lette: 4. Let me instead choose content "ciao \n\nmondo": split → ["ciao ", "", "mondo"] → 3 lette, 2 tenute. Content without trailing newline. OK test: temporaneo("ciao \n\nmondo"), expect lette 3 tenute 2. And pulisci writes back "ciao\nmondo" (writes even in success; fine).

Hmm wait: `scelta argomenti { caso [] ... }` removed; good, I don't use list patterns anymore. But `scelta pulisci(cammino)` on Esito union: fine.

One inconsistency: pulisci declared `effetti [io, errore]` and does `leggi_testo` [io,errore], `scrivi_testo` [io,errore], calls str.ripulisci_riga (pure) → declared {io, errore} = used. Good. No prova: errors propagate. avvio catches? No: avvio returns numero; if pulisci raises, avvio has errore declared so propagates to runtime top: uncaught error → exit code 1? Runtime rule: uncaught user error in avvio: program terminates with K-702? That's "errore non gestito". Exit: runtime error exit code 1? Define exit codes: 0 ok; 1 errore di esecuzione (uncaught); 2 uso errato CLI; 3 diagnosi statiche; hmm earlier I defined differently; finalize in section 7:
- 0: tutto ok
- 1: errore non gestito a runtime (violazione vincolo, I/O fallita non catturata, ecc.)
- 2: uso errato del comando (argomenti CLI)
- 3: errori statici (sintassi/tipi/effetti) riportati prima di eseguire
- 4: test falliti (in `prova`)
- 5: errore interno del kernel (bug): file di log scritto
Numbers memorable-ish. And `avvio` returning numero overrides exit code when 0-255? Define: if avvio ritorna numero, quello e' il codice di uscita (0-255, altrimenti K-7xx). OK.

Now section 3 nine concepts: for each: definizione, sintassi (rule refs), semantica, esempio, errori tipici (list of K codes + W codes). Also intro 3.0: general execution semantics: evaluation order (left to right; args left to right; `e`/`o` short-circuit), call-by-value with immutable values, scoping (block), shadowing rules (allowed? `valore x` shadow in inner block: allowed? Decide: shadowing of outer local allowed (common), but re-binding same name in same block = K-203. Note error), module init order = declaration order, evaluation is single-threaded deterministic, no concurrency in v0.1.

Memory/performance semantics: values immutable, no observable sharing, deep equality; implementation may share structure (invisible). `variabile` = mutable slot.

Section 4 details:
4.1 primitive table: numero (64-bit signed, overflow K-714), decimale (binary64 finite only, no NaN/inf: result non-finite → K-716), testo (Unicode code points, immutable, NFC not required for content; identifiers NFC), booleano, vuoto (single value nulla)... wait "vuoto" type with value `nulla`: and `errore` built-in type: fields messaggio: testo. Add row.
4.2 composti: lista<T>, mappa<C,V>, insieme<T>, opzionale<T>, function types (treated pure), user named types (dato, unione, raffinato), opaque.
Equality/comparability rules table.
4.3 opachi.
4.4 raffinati: `tipo Positivo = numero dove questo > 0`: binder name `questo`. Ugh: `questo` keyword then? In grammar definizione_tipo dove expression where value referred as `questo`: add `questo` to reserved words. Hmm... In prima/dopo I used `risultato`. In refined I use `questo`. Add both to keyword list (`risultato`, `questo` reserved). OK.
4.5 unioni e dati: variant constructors, equality, exhaustive check.
4.6 tipi funzione: variance, purity requirement.
4.7 inferenza minima: rules R1-R10 (numbered I-1..I-10): literals, annotations win, empty collections need expected type, new record literal inference, generic calls instantiate, nulla needs context, lambda params annotated only (no inference from expected type? allow expected-type check only; params require annotations), if no context → K-3xx "tipo non inferibile". `avvio` etc.
4.8 compatibilità: matrix of assignability: same type; numero→decimale; T→opzionale<T>; refined→base; base→refined (runtime check); union variant→union; function variance; everything→mai? no. Also `nulla`→opzionale<T>/vuoto. Opaque: only itself.
4.9 uguaglianza: structural rules; functions/opaque: == forbidden (K-312) except with nulla? `f == nulla` also forbidden (function vs nulla): rule: `x == nulla` allowed only for opzionale<T> and vuoto-typed... wait vuoto-typed values: `mostra(...) == nulla`? Define: `==`/`!=` with `nulla` allowed when the other operand's type is opzionale<T> or vuoto. For other types K-312. Good.

Section 5: 
5.1 file/unita: one file = one module; `.why`; naming rules; encoding (details in section 9, cross-ref).
5.2 nomi: case-sensitive, NFC, scoping (module scope: declarations + fornisce visibility; local scopes: blocks, functions, case arms, loops); visibility default private; порядок declaration order irrelevant at module level? Forward references: functions can call functions declared later in same module: YES allow (module = simultaneous scope). Top-level valori: initialized in declaration order; referencing a top-level valore declared later = K-204 (ordine di inizializzazione). Document.
5.3 import: path relative to importing file (POSIX separators? Windows? Paths in .why use "/" always; implementers translate. Document), default alias = file stem, cycle detection K-401, missing file K-402, duplicate alias K-403, alias shadowing local name K-403, import of dialect file (dialetto header) → K-404 ("file dialetto non si importa con usa"), qualified access rules.
5.4 versioning: current 0.1; pin syntax; rules PATCH/MINOR/MAJOR; absence = 0.1 pinned? Decide: absence = latest supported; loader records grammar version used in modello; K-501 file demands future MAJOR; K-502 unknown major? merge: K-501 "versione di grammatica non supportata". MINOR forward (file says 0.5, tool has 0.9: OK, uses 0.9 semantics; file says 0.5 loaded by 0.3 tool: K-501). Document table of compatibility.
5.5 compatibilità futura: invariants (no language names, keywords grow only in MAJOR, new builtins in MINOR...), deprecation policy: 1 MAJOR cycle with W-0xx warning.
5.6 preludio catalog: big tables of builtins by category with signature+effects+errori. Also note: preludio names are soft? Builtins can be shadowed by user declarations? Decide: user declaration with builtin name = K-205 (riservato), EXCEPT local shadowing? Keep strict: K-205 everywhere. Hmm, that's restrictive but simple and safe. Document.

Wait — actually one more critical builtin: `errore` constructor. And `mostra`. Fine.

Also `dentro`, `o_alternativa` → let me name `dentro(o)` and `altrimenti_o(o, alt)`? "o_alternativa" is clunky. Italian: `dentro` (unwrap) and `se_manca`? Let me use `dentro(o: opzionale<A>) -> A` raises K-720, and `alternativa(o: opzionale<A>, alt: A) -> A`. OK.

Also `presente`? drop it: `o != nulla` covers. Keep small: dentro, alternativa. Hmm both? alternativa can be built from dentro+prova? Not pure. Keep both? `alternativa(o, alt)`: `se o == nulla { alt } else dentro(o)` — needs expression-if... no if-expression in kernel! So `alternativa` useful. Keep both. Wait, prova catches errore from dentro... works: 
```
prova { ritorna dentro(o) } se errore (e) { ritorna alt }
```
That's valid user code (prova catches K-720 which is type errore? K-720 "dentro di nulla": runtime error type: is it the built-in `errore` type? All runtime errors are `errore` values with messaggio. But can prova catch kernel runtime errors like K-710 division by zero? DECIDE: proof: `prova ... se errore` catches `errore` values raised by `solleva` AND kernel runtime errors (divisione per zero, dentro di nulla, violazione vincolo). Is that good? Verification culture: catching bugs is meh, but the kernel is the runtime: deterministic. I'll allow catching all "errori di esecuzione" (K-7xx) and product `errore` with the message. Document clearly. OK.)

So `alternativa` is derivable; keep it as prelude anyway? Minimalism: keep it (avoids prova boilerplate). Keep both, document that alternativa raises if even alt is... no: alternativa returns alt if nulla, else value; never raises (alt given). OK.

Prelude builtins final list:

Matematica (pure, no effects):
| assoluto(n: numero) -> numero |
| minimo(a: numero, b: numero) -> numero, massimo(a, b) |
| radice(d: decimale) -> decimale [errore K-717 se d < 0]  — pure but can raise runtime error: is radice declared with effect errore? Runtime errors are NOT the `errore` effect! Distinguish: effect `errore` = possibility of `solleva`? or any runtime error? Hmm. If radice can raise K-717, must callers declare errore? That'd make everything effectful. DECIDE: the `errore` effect tracks `solleva` (raised errors, incl. errori del prodotto), NOT kernel runtime faults (K-7xx).  Kernel runtime faults are "guasti" (bugs/violations): they terminate unless caught; they don't require the errore effect; they're catchable by prova though (they're valori errore). Hmm is that inconsistent? Deterministic semantics either way. Rationale: effect tracking is about the PROGRAM's contract (product-level error handling); kernel faults (div by zero, overflow, violazione vincolo) are independent of contract and can happen anywhere; requiring declarations for them would poison every signature with [errore]. So: effetto errore = solleva + (propagazione delle funzioni chiamate). Faults: not tracked. Document precisely in 3.5. And verifica_errore accepts any errore (fault or sollevato). OK.)
| pi_greco() -> decimale |
| intero(d: decimale) -> numero (tronca verso zero) |
| arrotonda(d: decimale) -> numero (mezzo via da zero) |
| radice quadrata: fine.
| minimo_lista(l: lista<numero>) -> numero [fault K-718 su vuota]? earlier named minimo(l) overload. Keep: `minimo_lista`, `massimo_lista`? OR ordina+primo. Keep two builtins, names clear: hmm actually I used `minimo(numeri)` in E10 draft but rewrote to avoid. Keep catalog: minimo(a,b), massimo(a,b) two-arg; skip list versions (users can ripiega). Good: smaller.

Conversioni:
| decimale_da(n: numero) -> decimale |
| numero_da_decimale(d: decimale) -> opzionale<numero> (nulla se non intero) |
| numero_da_testo(t: testo) -> opzionale<numero> |
| decimale_da_testo(t: testo) -> opzionale<decimale> |
| testo_di(v: A) -> testo |

Testo:
| lunghezza(t: testo) -> numero | (overload with lista/mappa/insieme: generic `lunghezza`? Define `lunghezza` polymorphic: testo|lista|mappa|insieme. One name OK via overloading table.)
| incolla(parti: lista<testo>, separatore: testo) -> testo |
| dividi(t: testo, separatore: testo) -> lista<testo> (separatore vuoto: divide in caratteri? define: K-7xx? Choose: separatore "" → ogni punto di codice. Deterministic. Or fault. Choose fault K-722? Meh. I'll define: "" divide in punti di codice, document.) Hmm simpler: fault K-722 "separatore vuoto". Choose fault: fewer surprises? Actually splitting into chars is well-defined and useful... decide: separatore vuoto = ogni punto di codice diventa un elemento; document. Hmm consistency: "a" split "" → ["a"]; "" split "" → []? Ugh edge cases. FAULT K-722. Done: sep vuoto = fault.
| maiuscolo(t) -> testo | minuscolo(t) -> testo |
| pulisci_spazi(t) -> testo | (trim both ends)
| sostituisci(t, da: testo, a: testo) -> testo (da vuoto: fault K-723? define: non sostituisce nulla, ritorna t. OK document: da "" → ritorna t.)
| contiene(t: testo, parte: testo) -> booleano |
| inizia_con(t, prefisso) -> booleano | finisce_con(t, suffisso) -> booleano |
| estrai(t: testo, da: numero, quanti: numero) -> testo (clamp? fault? define: da<0 o da>lunghezza → fault K-724; quanti oltre → fino a fine; quanti<0 → fault) hmm long. Simplify: fault if da or quanti invalid (K-724), else substring. |
| caratteri(t) -> lista<testo> (punti di codice) |
| confronta(a: testo, b: testo) -> numero (per ordina: negativo/primo, zero, positivo) — useful for ordina comparator! ordina(l, (a,b) => confronta(a,b) < 0)?? comparator returning booleano: infine... Let me simplify ordina signature: `ordina(l: lista<A>, prima_di: (A, A) -> booleano) -> lista<A>` where prima_di(a,b) = vero se a va prima. For testo: `(a, b) => a < b`? `<` on testo allowed (lexicographic by code points). So no confronta needed! Drop confronta. |

Liste:
| lunghezza(l) |
| aggiungi(l: lista<A>, x: A) -> lista<A> |
| contiene(l, x: A) -> booleano |
| primo(l) -> opzionale<A> | ultimo(l) -> opzionale<A> |
| prendi(l, i: numero) -> opzionale<A> (i negativo → nulla? define: fuori intervallo = nulla; NO fault. Consistent with opzionale design. OK.) |
| primi(l, n) -> lista<A> (n<=0 → lista vuota; n>lunghezza → tutta. NO fault. Ok wait E in strumenti.prime_parole I put vincolo quante>=0 and primi... with clamp rule, vincolo redundant but harmless example. Fine.) |
| inverti(l) -> lista<A> |
| unisci(a: lista<A>, b: lista<A>) -> lista<A> |
| filtra(l, tieni: (A) -> booleano) -> lista<A> |
| trasforma(l, f: (A) -> B) -> lista<B> |
| ripiega(l, iniziale: B, f: (B, A) -> B) -> B |
| ordina(l, prima_di: (A, A) -> booleano) -> lista<A> (stabile) |
| indici(l) -> lista<numero>? drop. |

Mappe:
| metti(m: mappa<C,V>, c: C, v: V) -> mappa<C,V> |
| ottieni(m, c: C) -> opzionale<V> |
| cancella(m, c: C) -> mappa<C,V> |
| chiavi(m) -> lista<C> (ordine? determinism: mappe = non ordinate; chiavi ordine = ordine di inserimento? must be deterministic for tests! DECIDE: mappe mantengono ordine di inserimento (come oggi molte lingue), chiavi/valori lo rispettano. Deterministic. Document.) |
| valori(m) -> lista<V> |
| lunghezza(m) |

Insiemi:
| aggiungi(s: insieme<A>, x: A) -> insieme<A> (overload) |
| contiene(s, x) -> booleano (overload) |
| cancella(s, x) -> insieme<A> |
| lunghezza(s) |

Opzionale:
| dentro(o) -> A [fault K-720 se nulla] |
| alternativa(o, alt: A) -> A |

Dati generici? `nuovo` is syntax not function.

I/O (effetto io):
| mostra(t: testo) -> vuoto |
| chiedi(prompt: testo) -> testo |
| argomenti() -> lista<testo> |
| orologio() -> numero (millisecondi dal 1970-01-01 UTC) |
| leggi_testo(cammino: testo) -> testo [io, errore] (fault? missing file: raise errore? Decide: it's a product error → `solleva`-style errore (catchable, requires effect errore). YES: file mancante = errore sollevato (effect errore required). Document per-builtin.) |
| scrivi_testo(cammino: testo, contenuto: testo) -> vuoto [io, errore] |
| aggiungi_a_file(cammino, contenuto) -> vuoto [io, errore] |
| esiste(cammino: testo) -> booleano [io] |
| cancella_file(cammino: testo) -> vuoto [io, errore] |
| elenco_cartella(cammino: testo) -> lista<testo> [io, errore] (ordered: alphabetical? deterministic for tests: ORDINE ALFABETICO per punto di codice. Document.) |
| temporaneo(contenuto: testo) -> testo [io, errore] (test helper; creates unique temp file; cleaned by runner at end) |

Errori:
| errore(messaggio: testo) -> errore (constructor) |

Stato: no builtins; `variabile` top-level.

That's ~45 builtins. Good catalog.

Also section 3.5 effects: definition of each effect, checking algorithm, purity, function values pure only, prova absorption, module state details, `avvio` rules.

Now section 7 diagnostics full catalog. Let me enumerate K codes with ranges:

Lessico K-001..K-009:
- K-001 byte/sequenza non valida UTF-8
- K-002 carattere non ammesso
- K-003 stringa non chiusa (a capo prima della chiusura)
- K-004 commento di blocco non chiuso
- K-005 escape sconosciuto
- K-006 numero malformato (underscore doppio/iniziale/finale, cifra mancante dopo il punto)
- K-007 parola riservata usata come nome (identificatore o alias)
- K-008 punto di codice non valido in \u{}
- K-009 profondita' di annidamento oltre il limite (256)

Sintassi K-101..K-112:
- K-101 atteso un token, trovato un altro
- K-102 graffa di chiusura mancante
- K-103 espressione attesa
- K-104 virgola mancante tra elementi
- K-105 fine riga non valida (statement non completo? hmm: statements separated by a_capo? WAIT. I never defined statement separators! Critical! Let me decide: statements are separated by a_capo; a_capo required between statements? Or newline as whitespace (statements terminated by structure)? With blocks, `valore a = 1 valore b = 2` on one line: ambiguous. DECIDE: every statement ends with a_capo or the closing `}`. That is: R-056 istruzione requires terminator: write istruzione = ..., [ ";" ]? Hmm introducing `;`: optional `;`? Keep it strict-simple: newline (a_capo) required as terminator, semicolons NOT allowed in v0.1 (avoid two styles)? But then `valore a = 1; valore b = 2` invalid. Fine: document: one statement per line (terminator = a_capo before next token or `}`). Wait careful: `se x { ... }` then `altrimenti { }` on next line: the se is one statement; the grammar for se_istr includes altrimenti chains: line break between `}` and `altrimenti` allowed because spazi between. If terminator-newline after `}`, then `altrimenti` on next line would be a new statement and fail... but EBNF: se_istr = "se" ... blocco, { spazi, "altrimenti", ... }: spazi ate the newline; the se statement isn't "terminated" until after the last block. Terminator rule: a statement ends when the next token is not part of the grammar. Parser handles naturally (like Lua). So "newline as separator" applies where ambiguity exists (between statements inside blocks): rule: inside a block, after parsing a statement, if the next token can continue the statement (e.g., `altrimenti`), continue, else require a_capo before next statement? Simplest implementable formulation: two consecutive statements must be separated by at least one a_capo (a_capo = one or more c_a... wait `spazi` already includes newlines as trivia. Need: parser enforces that between the end of a statement and the start of the next statement there is at least one newline (unless `}`). Also enforce: no `;` (K-0xx "il punto e virgola non esiste nel kernel"). Hmm strictness ok. Implementable: tokenizer records for each token whether a newline trivia appeared before it (flag "dopo_a_capo"). Statements check the flag. Document in 2.10 and K-105 = "due istruzioni sulla stessa riga".
- K-106 ritorna fuori da una funzione
- K-107 interrompi o continua fuori da un ciclo
- K-108 blocco altrimenti duplicato? covered by K-101. Replace: K-108 scelta senza alcun caso? that's semantic. Let me define syntax ones: K-106, K-107, K-108 "precedenza non associativa" (a < b < c): chain comparison written = K-108. K-109 "assegnazione a un obiettivo non assegnabile" (`a(1) = 2`: parser: percorso parse; on `=` after call → K-109). K-110 "lambda senza =>"? covered K-101. K-110: "livello di annidamento blocchi oltre 256" (parser). K-111 "operatore senza operando" (a +): covered K-103... keep list honest: K-101..K-109 + K-110 depth. Fine. Also define "recovery": parser recovers at a_capo or `}`; max 100 errors.

Semantica/nomi K-201..K-210:
- K-201 nome non dichiarato (o non esportato, con rimedio: aggiungi fornisce)
- K-202 assegnazione a un valore immutabile (valore non variabile)
- K-203 nome gia' dichiarato nello stesso blocco
- K-204 valore di modulo usato prima della sua inizializzazione (ordine dichiarazioni top-level)
- K-205 nome riservato dal kernel (preludio o prefisso) — e.g. redefining builtin
- K-206 campo inesistente su un dato
- K-207 alias di import duplicato? (verso moduli: K-403) keep K-206, K-207: "solleva di un valore non di tipo errore"
- K-208 "risultato usato fuori dalla clausola dopo"
- K-209 "questo usato fuori da un tipo raffinato"
- K-210 "costruttore di variante usato come funzione di prima classe"? no: allow constructors as functions? Keep: K-210 "nome ambiguo tra funzione e costruttore" (conflict declaration).

Tipi K-301..K-315:
- K-301 operatore non applicabile tra questi tipi
- K-302 tipi incompatibili in assegnazione/chiamata
- K-303 lista vuota senza tipo inferibile
- K-304 nulla senza tipo inferibile
- K-305 scelta non esaustiva
- K-306 funzione che puo' terminare senza ritorna
- K-307 ritorna senza valore in funzione che ritorna un valore (o viceversa)
- K-308 tipo non dichiarato
- K-309 numero errato di argomenti
- K-310 tipo generico non risolvibile
- K-311 confronto == su tipi non confrontabili (funzioni, opachi)
- K-312 confronto con nulla su tipo non opzionale
- K-313 campo duplicato in un dato o in nuova costruzione
- K-314 costruzione `nuovo` con campi mancanti o in eccesso
- K-315 valori di ritorno di tipi diversi nei rami di scelta? covered K-302. Replace K-315: "dove su un tipo non raffinabile"? eh. K-315: "variante duplicata in un'unione". OK.

Effetti K-601..K-606:
- K-601 funzione anonima con effetti (deve essere pura)
- K-602 effetto non dichiarato (uso di io/stato/errore senza dichiararlo)
- K-603 effetto sconosciuto nella lista
- K-604 stato di modulo letto o scritto senza effetto stato
- K-605 prova senza se errore valido? syntax-ish; replace: K-605 "intenzione realizza con effetti oltre quelli dichiarati" (subset of K-602 but specific message) → keep as K-605.
- K-606 avvio con effetti oltre [io, errore, stato]? Avvio may have any effects? Decide: avvio can declare any of io/errore/stato. Drop K-606. Replace: K-606 "chiamata a funzione con effetti dentro un contesto puro"? same as K-602. Hmm. K-606: "clausola prima o dopo con effetti non dichiarati dalla funzione"? that's K-602 again but context; keep as specific message.

Moduli K-401..K-406:
- K-401 ciclo di import
- K-402 file importato mancante o non leggibile
- K-403 alias di import duplicato o in conflitto con un nome locale
- K-404 file dialetto importato con usa
- K-405 accesso a un nome privato di un altro modulo
- K-406 due moduli con lo stesso nome caricati (module name collision)

Versionamento K-501..K-502:
- K-501 versione di grammatica non supportata
- K-502 direttiva grammatica duplicata o malformata (covered K-101?) keep as specific.

Runtime K-701..K-725 (faults, tipo errore, catturabili):
- K-701 violazione di vincolo
- K-702 errore non gestito (esce dal programma)
- K-703 verifica fallita (in test / verifica) — actually verifica fallita = test fallito, codice separato? K-703 ok.
- K-704 verifica_errore senza errore
- K-710 divisione o modulo per zero
- K-711 (free) 
- K-714 straripamento di numero
- K-715 (free)
- K-716 decimale non finito (overflow/underflow al infinito o NaN)
- K-717 radice di numero negativo
- K-718 primo/ultimo/prendi fuori intervallo? prendi returns opzionale (no fault); primo/ultimo already opzionale. Free it: K-718 indice fuori intervallo (per estrai) → earlier I said K-724 for estrai. Let me organize cleanly:
  - K-710 divisione o modulo per zero
  - K-711 carattere fuori intervallo (estrai)
  - K-712 quantita' negativa (estrai, primi) — wait primi clamps, no fault. estrai: fault. OK K-712 "argomento di posizione negativo".
  - K-713 conversione non valida? conversions return opzionale (no fault). free.
  - K-714 straripamento di numero
  - K-715 (free) — keep unassigned? no: spec can have gaps? Prefer no gaps: renumber below. Let me just write contiguous 701..720 whatever:
  - K-710 divisione o modulo per zero
  - K-711 posizione negativa o oltre la fine (estrai, caratteri)
  - K-712 intervallo vuoto? no... let me plan: 
Final runtime list:
  - K-701 violazione di vincolo
  - K-702 errore non gestito
  - K-703 verifica fallita
  - K-704 verifica_errore senza errore
  - K-705 dentro di nulla
  - K-710 divisione o modulo per zero
  - K-714 straripamento di numero
  - K-715 decimale non finito
  - K-716 radice di numero negativo
  - K-717 separatore vuoto (dividi)
  - K-718 sostituisci con da vuoto → no (defined as no-op, no fault). Replace K-718: estrai con quanti negativo.
  - K-719 argomenti di avvio richiesti ma assenti? no. K-719 temporaneo non creabile? io error. Free-ish. Let me finalize:
  - K-719 errore di I/O del preludio (fallback generico) — better: I/O errors are `solleva`-style product errors with messaggio; but temporary folder unwritable: same. So prelude io errors all = errore sollevato, message includes path. No K-719 needed.
So runtime: 701,702,703,704,705,710,714,715,716,717,718. Plus K-706? Keep gaps (gaps fine, reserved for future). Document "i numeri non usati sono riservati".

Intenzione K-801..K-804:
- K-801 intenzione senza obiettivo (obiettivo required)
- K-802 verso un dialetto non registrato
- K-803 vincoli duplicati? allowed multiple; skip. K-803: realizza con firma non compatibile (covered K-302)... make K-803: "piu' righe verso in una intenzione"
- K-804: "test referenzia una intenzione aperta"? eh. K-804: nessuna. Stop at K-803.

Dialetti K-901..K-904:
- K-901 dialetto con nome gia' registrato
- K-902 operazione di dialetto con firma non coerente col kernel
- K-903 uso di un tipo opaco senza operazione del dialetto che lo ha definito? no: opaque values usable, only operations restricted... K-903: confronto == su valore opaco
- K-904 dialetto dichiara un tipo con nome di tipo del kernel → K-205 covers. K-904: file dialetto malformato (no header fields?). Let me: K-903 == opaco; K-904 "dialetto senza alcuna operazione esportata" (warning?) make it fine as error? Warning W-005. K-904: "tipo opaco duplicato tra dialetti". OK.

Warnings:
- W-001 nome fuori convenzione (tipo/dato con Maiuscola, resto minuscolo, moduli minuscoli)
- W-002 espressione il cui valore non viene usato
- W-003 variabile dichiarata e mai assegnata dopo? drop. W-003: valore variabile che non cambia mai (suggerisce valore)
- W-004 effetto dichiarato ma mai usato nel corpo
- W-005 dialetto senza operazioni
- W-006 riga oltre 120 caratteri? style, skip. W-006: parametro ombreggiato da un valore locale? fine.

Keep warnings 001-005.

Diagnostic message format exact:
```
<file>:<riga>:<colonna>: <codice>: <messaggio>
  causa: <causa>
  rimedio: <rimedio>
```
and JSON per diagnostic:
```json
{"file":"x.why","riga":4,"colonna":7,"codice":"K-301","fase":"tipi","messaggio":"...","causa":"...","rimedio":"...","gravita":"errore"}
```
fase values: lessico, sintassi, nomi, tipi, effetti, moduli, versione, runtime, intenzione, dialetto, stile (warnings). Provide the table mapping code ranges to fase.

Positions: 1-based riga and colonna; colonna counted in punti di codice? UTF-16? Since implementation likely TS: define colonna = punto di codice (Unicode scalar), 1-based. Document.

Section 10 tests: 
- structure tree with golden dirs
- 40 valid fixtures + 10 broken (F0 acceptance): list categories (empty file, comments only, every example from section 6, headerless, CRLF, BOM, deep nesting 256, keywords as identifiers → errors, etc.)
- golden roundtrip: parse→stampa→parse equality, and stampa idempotent; 20 files
- diagnostics golden: each K-code has at least one case with expected code+position
- execution golden: each builtin has a behavior test; determinism double-run byte-equal
- l'anti-nomi test: scans kernel sources: files list (src\kernel\**, docs? no) + preludes and builtin catalog + this spec's grammar examples? Spec excluded. Implementation: `tests\langue-proibite.txt`? name: `tests\divieti\parole_proibite.txt` — list of language names + file extensions (.py, .js...)? Wait: the kernel projects must not contain e.g. "python". The scan: tokenize kernel .ts sources and kernel .why fixtures; compare identifiers/strings/comment words against list (case-insensitive, word boundary). Where does the list live? OUTSIDE the kernel code (in tests), because the list itself contains language names! Nice detail: else the kernel would contain them. Rules: the word list is data in tests\ (not part of shipped kernel), built from a public list + user additions. Also golden: a test that verifies the scanner catches a seeded violation (test the test). Also note: docs and PROGETTO can name languages; the scan covers src\kernel only (plus any .why files shipped as kernel examples? yes: examples inside kernel dir). Document precisely: scanned roots: src\kernel\**, esempi\kernel\** (if any); excluded: docs, tests\divieti itself, comments? Should comments in kernel code count? YES count everything (simpler, stricter). Document.
- "zero modello" test: kernel test suite passes with motore client absent/stubbed; no network: scan for http/lib imports? assert no require of network modules; test env blocks sockets. 
- fixtures for dialetti: a fake dialect, opaque type ops, K-90x cases.
- command list: `npm test` (unit+integrazione), `npm run golden:verifica`, `npm run golden:aggiorna -- --conferma`, CLI: `node build\tools\whycode.js parsa file.why`, `stampa`, `valuta`, `esegui`, `prova`. Keep consistent with PIANO's whycode.js CLI.
- accepted numbers from F0: 40/10/20; ≥60 tests total; 0 network.

Section 11 open decisions table: each: tema, scelta attuale, alternative scartate, motivo, quando si rivede. ~16 rows:
1. Blocchi con graffe vs S-espressioni (scartate: s-expr stile Lisp, indentazione significativa): leggibilita' per umano non programmatore; il suo esempio in PROGETTO.md usa forma a blocchi; errori con riga/colonna piu' facili.
2. Parole chiave italiane vs inglesi (scartate inglesi): e' il suo linguaggio personale; riduce collisioni con sintassi di altri linguaggi; il progetto e' in italiano.
3. `nuovo` esplicito per costruire dati (scartato `Nome { }` bare): evita ambiguita' con i blocchi di se/mentre.
4. Immutabilita' di default (scartato mutabile di default): analisi piu' semplice, determinismo.
5. Errori con prova/solleva vs tipo risultato (scartato risultato<T,E>): un solo meccanismo in v0.1.
6. nulla + opzionale (scartato null grezzo, scartato assenza implicita).
7. Confronti non associativi (scartata catena a < b < c).
8. Nuova riga come separatore (scartato punto e virgola obbligatorio): forma leggibile; K-105.
9. Numeri: solo numero 64 bit e decimale binario (scartati tipi a larghezza multipla): i dialetti mappano.
10. Divisione troncata e resto euclideo (scartato resto col segno del dividendo): una sola regola, niente sorprese.
11. Guasti (K-7xx) non tracciati come effetto errore (scartato tracciare tutto): firme pulite; i contratti si scrivono con solleva e vincoli.
12. Funzioni anonime pure obbligatorie (scartati effetti di ordine superiore): semplicita' del controllo effetti.
13. Un file = un modulo, niente moduli annidati (scartato): semplicita'.
14. Nessun re-export (scartato): semplicita'.
15. Un solo tipo di errore prodotto (scartati tipi errore definiti dall'utente): v0.1; previsto in minor.
16. Niente concorrenza nel kernel (scartata): il flusso e' uno; dialetti futuri.
17. Unita' di misura dei numeri (rinviato): serve misura (WhyObliter), ma prima il kernel base.
18. Unione tagliata? no. Random invece: niente casualita' nel preludio v0.1 (scartato numero_a_caso): determinismo dei test; sara' effetto dedicato futuro.
19. testo: punti di codice (scartate grafemi): semplicita', documentato il limite.
20. Pattern profondi (scartati in v0.1): casi piatti + guardie; profondi in minor.
21. Segnaposto `_` (wildcard) riservato (scartato nome `_` libero).
22. La bozza di Appendice B del PIANO: superata; i concetti `intento`/`vincoli`/`uscita` vivono nella dichiarazione `intenzione` (obiettivo/vincoli/verso). Nota di compatibilita'.
23. `valuta` produce il Modello di Intento; schema minimo fissato in 1.6; lo schema completo resta in FORMATI.md (fuori dal kernel). good.

Also decisions listed as OPEN (not decided, to decide later phases): registry format (SPEC-02/quantico), units of measure, generics variance details, next version numbers.

Hmm wait, variance: I said contravariant params/covariant return. Keep it decided, simple standard. Fine.

Also: I should double check один subtlety: `per ogni riga in dividi(...)` — iteration over lista; also over mappa? text? Keep: per ogni works on lista, insieme, mappa (iterates... over what? coppia? no coppia/tuple type!). Keep: lista and insieme only. Maps: iterate via chiavi(). Document. Good decision, avoids tuple type.

`scelta` on testo? cases are literals; allowed on any equality-comparable type. OK.

Also `scelta` exhaustiveness: on union: all variants; on opzionale: nulla + binding/wildcard? exhaustive rule: scelta must be exhaustive UNLESS altrimenti. Exhaustive = every variant covered (union), or ends with binding/wildcard schema, or booleano: vero+falso? Allow: on booleano exhaustive with vero and falso? simpler: non-union types: need altrimenti or final binding/wildcard. Refined/numero/testo etc.: same. Document check algorithm:
- union type: all variants covered → ok (with altrimenti also ok; extra → fine)
- booleano: ambos vero e falso → ok
- opzionale: caso nulla + (binding|wildcard) → ok (or via binding alone? binding alone covers all → ok)
- any other: binding/wildcard or altrimenti → ok; else K-305.
OK.

Guards: a case with guard doesn't count as covering (guard may fail): K-305 logic accounts. Document briefly.

Also type of scelta statement: statement, not expression. OK.

One more check: E10 media: `risultato >= 0.0`: numeri non-negativi, lunghezza > 0 → media >= 0. True (unless empty avoided). OK. And result type decimale: `decimale_da(totale) / decimale_da(lunghezza(...))`: decimale division, both fine.

E7: `incolla(["Ciao", nome], ", ") + "!"`: testo + testo concat. OK.

E13 pulisci_spazi(riga) — I use `lunghezza(pulisci_spazi(riga)) > 0` vs earlier `riga != ""`: intent said "togliere le righe vuote": whitespace-only lines should be removed? The obiettivo says "righe vuote". Using pulisci_spazi makes whitespace-only lines count as empty. Document example as "righe vuote (anche con soli spazi)". OK and test E13: temporaneo("a\n\nb\n\n\nc\n") → split: ["a","","b","","","c",""] → tenute: a, b, c → "a\nb\nc". Test expects == "a\nb\nc". OK.

Wait E13 escreve? It only returns text (realizza reads, returns; the obiettivo says "restituire"). No write. Effects [io, errore] — leggi_testo needs io+errore. Good.

Now the AST + Intento minimal shape (subsection 1.6? or section 9?). Put in section 1 as "1.6 API del kernel e modelli dati minimi" — AST node table (tipo, campi essenziali), and Intento JSON. Actually put AST in section 2 end (2.10?) hmm. Keep in 1.6: API contract parse/stampa/valuta/esegui + AST sketch + Intento JSON example. Good.

AST node kinds list (implementable): file, intestazione_modulo, intestazione_dialetto, usa, fornisce, valore, variabile, funzione, firma, parametro, prima, dopo, dato, campo_dato, tipo_alias, tipo_raffinato, tipo_unione, variante, opaco, intenzione, riga_obiettivo... simplify: intenzione carries obiettivo/vincoli[]/verso/realizza. test. blocco. istruzioni: se, mentre, per_ogni, scelta, caso, ritorna, solleva, prova, vincolo, verifica, verifica_errore, assegnazione, espressione. espressioni: numero, decimale, testo, booleano, nulla, lista, insieme, mappa, nome, chiamata, indice, campo, nuovo, anonima, unaria, binaria, raggruppamento (folded). types: tipo_primario, tipo_generico, tipo_nome, tipo_funzione. Fine as a compact table.

Intento JSON minimal:
```json
{
  "modulo": "pulizia_repo",
  "grammatica": "0.1",
  "import": [{"percorso": "strumenti.why", "alias": "str"}],
  "fornisce": ["pulisci", "Esito"],
  "dichiarazioni": {
    "funzioni": [{"nome":"pulisci","firma":"...","effetti":["io","errore"],"posizione":{...}}],
    "dati": [...], "tipi": [...], "opachi": [...], "valori": [...], "variabili": [...]
  },
  "intenzioni": [{"nome":"pulisci","firma":"...","obiettivo":"...","vincoli":["..."],"verso":"qualsiasi","realizza":true}],
  "test": [{"nome":"...","posizione":{"riga":1,"colonna":1}}],
  "effetti_usati": {"io": 3, "stato": 0, "errore": 5},
  "intenzioni_aperte": ["..."],
  "hash": "sha256(canonico)"
}
```
"hash" = sha256 of canonical JSON (stable key order) — feeds collasso determinism. Upper levels use this. Good.

Now — one more thing: previous turn I already planned everything; the previous assistant message (me) apparently didn't deliver the write (the user says file doesn't exist). So now: WRITE IT. It's going to be huge. Let me compose the entire markdown in one write call. I must be thorough but also careful with consistency. Aim ~1100 lines. Let me write.

Also: must avoid em dashes entirely. Use apostrophe style "e'" not accented? The project docs use "e'" (ascii apostrophe) instead of "è". I'll follow that style: simple ASCII-ish Italian with apostrophes for accents, matching existing docs. No emoji. Short sentences. Tables allowed.

Careful: avoid characters like "—" and "–". Also avoid "→"? The existing docs use "->" in code and ASCII. PROGETTO.md uses "->"? It uses "->" in tables? It uses ":" mostly. SPEC-02 uses "|" tables and code blocks with "->"? Line 23: "[P0] Ricezione..." uses "v" as arrows. Avoid unicode arrows: use "->". OK.

Let me draft the complete document now, writing carefully. I'll structure with ## numbered sections matching user requirements 1..11 exactly:

1. Scopo del kernel e posto nell'architettura
2. Grammatica formale completa in EBNF
3. I nove concetti universali
4. Sistema di tipi minimale universale
5. Unita' e moduli
6. Esempi progressivi (13)
7. Errori e diagnostica del kernel
8. Regole di estensione e dialetti
9. Formato del file .why
10. Test del kernel
11. Decisioni aperte e alternative scartate

Header: title, stato, prerequisiti, collegamenti (SPEC-02, SPEC-04, PIANO, FORMATI).

Let me now write the EBNF with sequential numbering. I'll do it in one pass, carefully counting. I'll use format:

    R-001 file = spazi, [ intestazione, spazi ], { spazi, ( import | dichiarazione ) }, fine_file ;

Wait, let me define spazi to include comments and newlines and use it consistently: any two tokens may be separated by spazi. I'll write rules with explicit `spazi` only between meaningful tokens, and state globally: "ogni regola scritta senza spazi tra token intende che tra due token consecutivi e' ammesso spazi (la regola R-001). Nella grammatica qui sotto, spazi e' scritto solo dove serve a chiarire." Hmm, better: state: "Le regole omettono spazi tra token per leggibilita': il livello di tokenizzazione produce token senza trivia. Le regole scritte con spazi espliciti sono quelle dove la distinzione conta (es. espressioni)." Actually simpler and precise: define tokens first; grammar operates on token stream; spazi only inside expression rules to keep unary minus clarity? Unary minus: `a - -b`: tokenizer: "a", "-", "-", "b": parser fine without spaces. `a--b`?? tokenize as a, -, -, b: fine (no -- operator). So expressions don't need spazi either! Simplify: grammar on token stream, no spazi in rules except trivia rules. That's cleaner and more implementable. But then `2.` vs `2 .`? "2 . x"? weird but tokenizer: numero 2 then dot then x: `2 . x` → campo access on number → type error. OK.

BUT one real ambiguity: `1.5` decimal vs `1 . 5`: tokenizer longest match on `1.5` = decimale; `(1).confronta`? no members on primitives. Fine.

With token-stream grammar: rewrite all rules without spazi. Much cleaner. Trivia: between tokens, trivias skipped. Newline flag kept for statement separation.

So: 2.2 states the tokenization model: input text → token stream; trivia (spazio, tab, a_capo, commenti) skipped but a_capo presence recorded per token (field "a_capo_prima": vero/falso). Grammar operates on token stream.

Redo rules:

R-001 file = [ intestazione ], { import | dichiarazione }, EOF ;
R-002 intestazione = intestazione_modulo | intestazione_dialetto ;
R-003 intestazione_modulo = "modulo" , nome_modulo , [ "grammatica" , versione ] ;
R-004 intestazione_dialetto = "dialetto" , nome_modulo , [ "versione" , versione ] ;
R-005 versione = intero , "." , intero ;  (intero = cifre, no underscore? allow plain digits)
R-006 nome_modulo = identificatore ;
R-007 import = "usa" , testo_lit , [ "come" , identificatore ] ;
R-008 dichiarazione = dichiarazione_funzione | dichiarazione_dato | dichiarazione_tipo | dichiarazione_opaco | dichiarazione_intenzione | dichiarazione_test | dichiarazione_fornisce | dichiarazione_valore ;
R-009 dichiarazione_valore = ( "valore" | "variabile" ) , identificatore , [ ":" , tipo ] , "=" , espressione ;
R-010 dichiarazione_funzione = "funzione" , firma , [ clausola_prima ] , [ clausola_dopo ] , blocco ;
R-011 firma = identificatore , [ generici_nomi ] , "(" , [ parametri ] , ")" , "->" , tipo , [ "effetti" , elenco_effetti ] ;
R-012 generici_nomi = "<" , identificatore , { "," , identificatore } , ">" ;
R-013 parametri = parametro , { "," , parametro } ;
R-014 parametro = identificatore , ":" , tipo , [ "=" , espressione ] ;
R-015 elenco_effetti = "[" , nome_effetto , { "," , nome_effetto } , "]" ;
R-016 nome_effetto = "io" | "stato" | "errore" ;
R-017 clausola_prima = "prima" , blocco ;
R-018 clausola_dopo = "dopo" , blocco ;
R-019 dichiarazione_dato = "dato" , identificatore , [ generici_nomi ] , "{" , campi_dato , "}" ;
R-020 campi_dato = campo_dato , { "," , campo_dato } , [ "," ] ;
R-021 campo_dato = identificatore , ":" , tipo ;
R-022 dichiarazione_tipo = "tipo" , identificatore , [ generici_nomi ] , "=" , definizione_tipo ;
R-023 definizione_tipo = tipo , [ "dove" , espressione ] | elenco_varianti ;
R-024 elenco_varianti = variante , { "|" , variante } ;
R-025 variante = identificatore , [ "(" , tipo , { "," , tipo } , ")" ] ;
R-026 dichiarazione_opaco = "opaco" , identificatore , { "," , identificatore } ;
R-027 dichiarazione_intenzione = "intenzione" , firma , riga_obiettivo , { riga_extra } , [ "realizza" , blocco ] ;
R-028 riga_obiettivo = "obiettivo" , testo_lit ;
R-029 riga_extra = "vincoli" , testo_lit | "verso" , identificatore | "qualsiasi" ;
R-030 dichiarazione_test = "test" , testo_lit , blocco ;
R-031 dichiarazione_fornisce = "fornisce" , identificatore , { "," , identificatore } ;
R-032 blocco = "{" , { istruzione } , "}" ;
R-033 istruzione = dichiarazione_locale | assegnazione | se_istr | mentre_istr | per_ogni_istr | scelta_istr | interrompi_istr | continua_istr | ritorna_istr | solleva_istr | prova_istr | vincolo_istr | verifica_istr | espressione ;
R-034 dichiarazione_locale = ( "valore" | "variabile" ) , identificatore , [ ":" , tipo ] , "=" , espressione ;
R-035 assegnazione = percorso , "=" , espressione ;
R-036 percorso = identificatore , { indice | campo } ;
R-037 se_istr = "se" , espressione , blocco , { "altrimenti" , "se" , espressione , blocco } , [ "altrimenti" , blocco ] ;
R-038 mentre_istr = "mentre" , espressione , blocco ;
R-039 per_ogni_istr = "per" , "ogni" , identificatore , "in" , espressione , blocco ;
R-040 scelta_istr = "scelta" , espressione , "{" , { caso_istr } , [ "altrimenti" , blocco ] , "}" ;
R-041 caso_istr = "caso" , schema , [ "se" , espressione ] , blocco ;
R-042 schema = letterale | "_" | schema_nome ;
R-043 schema_nome = identificatore , [ "(" , argomento_schema , { "," , argomento_schema } , ")" ] ;
R-044 argomento_schema = identificatore | "_" ;
R-045 interrompi_istr = "interrompi" ;
R-046 continua_istr = "continua" ;
R-047 ritorna_istr = "ritorna" , [ espressione ] ;
R-048 solleva_istr = "solleva" , espressione ;
R-049 prova_istr = "prova" , blocco , "se" , "errore" , [ "(" , identificatore , ")" ] , blocco , [ "sempre" , blocco ] ;
R-050 vincolo_istr = "vincolo" , espressione , [ "," , testo_lit ] ;
R-051 verifica_istr = "verifica" , espressione , [ "," , testo_lit ] | "verifica_errore" , espressione ;
R-052 espressione = esp_o ;
R-053 esp_o = esp_e , { "o" , esp_e } ;
R-054 esp_e = esp_non , { "e" , esp_non } ;
R-055 esp_non = "non" , esp_non | esp_confronto ;
R-056 esp_confronto = esp_somma , [ operatore_confronto , esp_somma ] ;
R-057 operatore_confronto = "==" | "!=" | "<" | "<=" | ">" | ">=" ;
R-058 esp_somma = esp_prodotto , { ( "+" | "-" ) , esp_prodotto } ;
R-059 esp_prodotto = esp_unaria , { ( "*" | "/" | "%" ) , esp_unaria } ;
R-060 esp_unaria = "-" , esp_unaria | esp_postfissa ;
R-061 esp_postfissa = esp_primaria , { accesso } ;
R-062 accesso = chiamata | indice | campo ;
R-063 chiamata = "(" , [ argomenti ] , ")" ;
R-064 argomenti = espressione , { "," , espressione } , [ "," ] ;
R-065 indice = "[" , espressione , "]" ;
R-066 campo = "." , identificatore ;
R-067 esp_primaria = letterale | nome_qualificato | funzione_anonima | costruzione_dato | raggruppamento ;
R-068 letterale = numero_lit | decimale_lit | testo_lit | vero_lit | falso_lit | nulla_lit | lista_lit | insieme_lit | mappa_lit ;
R-069 nome_qualificato = identificatore , { "." , identificatore } ;
R-070 funzione_anonima = "(" , [ parametri ] , ")" , "=>" , espressione ;
R-071 costruzione_dato = "nuovo" , nome_qualificato , [ generici_argomenti ] , "{" , campi_valore , "}" ;
R-072 generici_argomenti = "<" , tipo , { "," , tipo } , ">" ;
R-073 campi_valore = campo_valore , { "," , campo_valore } , [ "," ] ;
R-074 campo_valore = identificatore , ":" , espressione ;
R-075 raggruppamento = "(" , espressione , ")" ;
R-076 tipo = tipo_funzione | tipo_nominale | tipo_generico | tipo_primario | tipo_raggruppato ;
R-077 tipo_primario = "numero" | "decimale" | "testo" | "booleano" | "vuoto" | "errore" ;
R-078 tipo_generico = ( "lista" | "insieme" | "opzionale" ) , "<" , tipo , ">" | "mappa" , "<" , tipo , "," , tipo , ">" ;
R-079 tipo_nominale = nome_qualificato , [ generici_argomenti ] ;
R-080 tipo_funzione = "(" , [ tipo , { "," , tipo } ] , ")" , "->" , tipo ;
R-081 tipo_raggruppato = "(" , tipo , ")" ;

Literals:
R-082 numero_lit = cifra , { cifra | ( "_" , cifra ) } ;
R-083 decimale_lit = cifra , { cifra | ( "_" , cifra ) } , "." , cifra , { cifra | ( "_" , cifra ) } , [ esponente ] | cifra , { cifra | ( "_" , cifra ) } , esponente ;
R-084 esponente = ( "e" | "E" ) , [ "+" | "-" ] , cifra , { cifra } ;
R-085 testo_lit = '"' , { carattere_testo | sequenza_escape } , '"' ;
R-086 carattere_testo = qualsiasi punto di codice tranne " , \ e i fine riga ;
R-087 sequenza_escape = "\" , ( "n" | "t" | "r" | '"' | "\" | "u" , "{" , esadecimale , { esadecimale } , "}" ) ;
R-088 esadecimale = cifra | "a".."f" | "A".."F" ;
R-089 vero_lit = "vero" ;
R-090 falso_lit = "falso" ;
R-091 nulla_lit = "nulla" ;
R-092 lista_lit = "[" , [ espressione , { "," , espressione } , [ "," ] ] , "]" ;
R-093 insieme_lit = "insieme" , "{" , [ espressione , { "," , espressione } , [ "," ] ] , "}" ;
R-094 mappa_lit = "mappa" , "{" , [ coppia_mappa , { "," , coppia_mappa } , [ "," ] ] , "}" ;
R-095 coppia_mappa = espressione , "=>" , espressione ;

Lexical shared:
R-096 identificatore = ( lettera | "_" ) , { lettera | cifra | "_" } ;
R-097 lettera = lettera Unicode (categoria L), inclusi accenti; il testo si normalizza in NFC prima del confronto ;
R-098 cifra = "0".."9" ;
R-099 intero = cifra , { cifra } ;

Statements terminators: integrated as a constraint in 2.10: two consecutive istruzione within a blocco must be separated by a_capo; the last before "}" not required. Wait `}` on same line: `{ valore a = 1 }` fine (no newline before }). And after last statement newline before } not required. Also nothing between statement and } needed. OK.

Also disambiguation notes in 2.9:
- `(` after ident: chiamata vs raggruppamento? `f(x)` call; expression statement `(a + b) * c` starts with `(`: primary raggruppamento. In parser: esp_primaria on token "(": peek: if immediately ")" then peek "=>" → lambda zero params else K-103; else lookahead scan: `identificatore ":"`? → lambda; else raggruppamento. Note: `(a: b)`? only in lambda. OK.
- unary minus vs subtraction: parser precedence handles.
- `-` unary before posto? standard.
- longest match in tokenizer: `==` vs `=`, `<=` vs `<`, `=>` vs `=`, `!=` vs `!`(=invalid alone → K-002), `>=`, `->` vs `-`. Good.
- keyword vs identifier: identifiers cannot be keywords (K-007).
- `nuovo` followed by name with `.`: constructing imported variant? `nuovo geo.Punto { }` allowed (nome_qualificato). good.
- comparison chain: K-108.
- `=` in expression (non-statement): after esp_postfissa if next is "=" and statement start... assignment only at statement level: parse statement: try percorso `=`? Implementation: at statement start, if token is identificatore: parse percorso (idents, [ ], . only) then if `=` → assegnazione else backtrack to expression parse. Backtracking note. Or parse expression then if `=` check expr is percorso-like → else K-109. Either. Note it.

Reserved words final list (must include all keywords used): altrimenti, caso, come, continua, dato, dialetto, dopo, dove, e, effetti, errore, falso, finisce? no. Let me compile from grammar: modulo, grammatica, dialetto, versione, usa, come, fornisce, opaco, funzione, prima, dopo, effetti, io, stato, errore, dato, tipo, dove, vincolo, intenzione, obiettivo, vincoli, verso, qualsiasi, realizza, test, verifica, verifica_errore, valore, variabile, se, altrimenti, mentre, per, ogni, in, scelta, caso, interrompi, continua, ritorna, solleva, prova, sempre, e, o, non, nuovo, vero, falso, nulla, insieme, mappa, lista, opzionale, numero, decimale, testo, booleano, vuoto, questo(? reserved for refined where expr), risultato (reserved for dopo), dentro? NO dentro is a prelude function (can be shadowed? K-205 reserve prelude names too). `dentro` stays prelude function name, not keyword. `questo` and `risultato` reserved as identifiers (special names in raffinati/dopo). And `_` alone is wildcard not identifier.

Count: ~60. List them in a table grouped.

Prelude functions (not keywords, but reserved as declared names: cannot be redeclared: K-205).

Now, "vs altre lingue" — type name `errore` reserved too (it's in keywords list already).

One more check on EBNF R-023 disambiguation note. And R-071: `nuovo` + nome_qualificato + optional generics + `{`: require at least one campo (dati have ≥1 field: R-019 campi_dato at least 1). OK: campi_valore at least 1 (R-073 non-optional).

R-092 lista_lit empty allowed. insieme_lit empty allowed. mappa empty allowed.

Inference rules I-1..I-8:
I-1: un valore dichiarato con annotazione: il tipo e' l'annotazione, l'espressione deve essere compatibile.
I-2: senza annotazione: il tipo si prende dall'espressione, quando l'espressione ha un tipo inferibile.
I-3: letterali numerici: numero; con punto o esponente: decimale; testo: testo; vero/falso: booleano; nulla: nessun tipo proprio (serve contesto); lista/insieme/mappa vuoti: nessun tipo proprio (serve contesto).
I-4: il contesto atteso (parametro di funzione, campo di un nuovo, ritorno di funzione con tipo dichiarato, altro lato di un confronto... hmm comparison context: `x == []`? Keep: contexts that propagate expected type: assegnazione con annotazione, argomento di chiamata, campo di nuovo, valore di ritorno, elemento di letterale composto... list elements: expected type of elements = elem type of expected list type if present.
I-5: `nuovo Nome { ... }`: inferenza dei parametri generici per unificazione dei campi; se non unificabile → K-310.
I-6: chiamate a funzioni generiche: inferenza dagli argomenti; se resta un generico libero non usato con annotazione esplicita → K-310. Explicit instantiation: `f<numero>(...)`? nome_qualificato followed by `<`? That conflicts with comparison `f < numero`! `f<numero>(x)` vs `f < numero > (x)`... comparison non-assoc so `f < numero > x` parse weirdness. DECIDE: no explicit generic args on calls in v0.1 (inference only). Simpler. Document.
I-7: funzioni anonime: parametri tipizzati obbligatori; il tipo della lambda si calcola dal corpo per il ritorno.
I-8: nessuna inferenza per funzioni dichiarate: firma completa obbligatoria (parametri e ritorno).
I-9: se il tipo non e' inferibile e non c'e' contesto: K-303/K-304.
Good.

Semantics of `avvio`: In a module, `avvio` optional; if present: signature `() -> vuoto|[numero]` with or without one param `lista<testo>`, effects allowed subset of [io, errore, stato]? Actually avvio may need stato? module state: sure allow. avvio with wrong signature: K-2xx? define K-2xx: not in list... add K-211 "firma di avvio non valida". Hmm I listed K-201..K-210; add K-211 avvio. OK. And `prova` semantics: block executes; if a solleva or guasto occurs: se errore catches: binds errore value; sempre runs always (after either), even on... no returns inside prova? If body returns, sempre still runs? Decide: `sempre` runs on every exit of prova (ritorna, errore, fine normale; NOT on interrompi/continua? those are loop control... `ritorna` inside prova: runs sempre then returns. Document. And ritorna inside prova: ritorna from the FUNCTION. OK.)

`verifica` outside test context: semantic? `verifica` allowed only inside `test` blocks: K-2xx: add to names: K-212? Let me fold: K-211 avvio non valida; K-212 verifica fuori da un test. OK.

`vincolo` in test blocks: allowed too (contract checks in tests fine). OK.

Sandbox/security note: file paths in usa and I/O: relative to which base? usa: relative to the file doing the import. io functions: relative to current working directory of the process. Document.

Determinism: mappe insertion order; elenco_cartella alphabetical; orologio non-deterministico by nature (effect io). Documents.

Now write section text. Also remember: "Niente trattini lunghi" — I'll also avoid using "-" as sentence dash; hyphens in compound words like "anti-X" ok but avoid. Use commas/parentheses.

I must also double check I use "effetti" keyword in firma but `intenzione` reuses firma: yes R-011 firma includes optional effetti: intenzione with `-> testo effetti [io, errore]` OK.

For `dialetto` header — the kernel spec section 8: registration: a dialect file `nome.dialetto.why`? Hmm actually simpler: dialect file = same `.why` extension with `dialetto` header. Where do they live? `dialetti\<nome>\dialetto.why`? Keep: file with header `dialetto nome`; the loader registers when told (CLI or config). SPEC-01 defines: syntax, semantics of opaco + operations exported, isolation, error codes. Registration procedure: "il sistema registra un dialetto quando carica un file con intestazione dialetto; il nome deve essere unico (K-901); dialetti\ e' la cartella convenzionale; il registry dei dialetti sta in dialetti\indice.json (fuori dal kernel)". Hmm — indice.json format is not kernel's job but let me define minimal: array of {nome, percorso, versione, data_registrazione}. It helps implementers. But careful about scope creep; modest inclusion is fine since "come si registra un dialetto" is explicitly requested. OK.

Dialect example in section 8: a full example dialect file:
```
dialetto mira
  versione 0.3

opaco Punto
opaco Vettore

fornisce crea_punto, somma, parti_punto

funzione crea_punto(x: decimale, y: decimale) -> Punto
dopo {
  vincolo parti_punto(risultato) == [x, y]  ← hmm list compare
}
{
  ...oh wait: dialect functions have no kernel body! They are declarations only (the dialect implements them elsewhere).
```
Right! A dialect's operations are DECLARED in kernel syntax with signatures, but their implementation lives in the dialect's own world (won't be executed by the kernel evaluator; until then: when `valuta` meets them, they're "esterne"). So dialect function declarations have signature only, no body? Grammar issue: R-010 requires blocco. Need `esterna` marker: `funzione x(...) -> T esterna`? Add keyword `esterna`: R-010 alternative: dichiarazione_funzione = "funzione" , firma , ( blocco | [ clausola_prima ] , [ clausola_dopo ] , "esterna" ) hmm messy: simplest: functions may end with `esterna` keyword instead of a body: `funzione crea_punto(x: decimale, y: decimale) -> Punto esterna`. In plain modules: `esterna` functions = external ops (later: interop); in kernel v0.1: allowed only in dialect files OR marked as external system ops? Allow `esterna` in any module (needed for future interop) but semantics: cannot be executed by interpreter; calls to them raise? For F0: `esterna` in a normal module = K-902-ish? Keep simple: `esterna` allowed only in dialect files (K-904 otherwise? use K-902). Let me add K-905 "funzione esterna fuori da un dialetto"? Getting heavy. Alternative: dialect ops declared with `esterna`; in v0.1 dialect files only. Fine: K-902 message "firma di dialetto non valida" covers misuse in normal file? No: cleanly: error K-905 "esterna consentita solo nei file dialetto". Add it. Whatever: catalog must be cohesive. I'll finalize codes in section 7 carefully and reference them in 8.

Dialect example ops:
```
dialetto mira
  versione 0.3

opaco Punto
opaco Vettore

fornisce crea_punto, coordinate, sposta, somma_vettori

funzione crea_punto(x: decimale, y: decimale) -> Punto esterna
funzione coordinate(p: Punto) -> lista<decimale> esterna
funzione sposta(p: Punto, dx: decimale, dy: decimale) -> Punto esterna
funzione somma_vettori(a: Vettore, b: Vettore) -> Vettore esterna
```
Opaque equality: `==` on Punto → K-903 unless dialect... v0.1: always K-903. OK.

Update R-010: dichiarazione_funzione = "funzione" , firma , ( blocco | [ clausola_prima ] , [ clausola_dopo ] , "esterna" ) ; — prima/dopo on externa allowed (contracts on externals! valuable). OK.

`valuta` on dialect files: produces dialect registration data (nome, versione, opachi, operazioni). OK.

Isolation guarantees (numbered 1-6):
1. Un dialetto non estende la grammatica: nessun nuovo token o parola chiave.
2. I tipi opachi non si ispezionano: solo trasporto e operazioni dichiarate.
3. Le firme delle operazioni si controllano: se non sono coerenti (tipi noti al kernel, effetti dichiarati) il dialetto non si registra (K-902).
4. Un dialetto rotto non ferma il kernel: errore isolato, dialetto marcato non utilizzabile, il resto continua.
5. Il kernel non importa nulla dai dialetti: la dipendenza e' a senso unico (upper layers choose dialect).
6. La rimozione di un dialetto non tocca il kernel: nessun riferimento interno.
Cosa un dialetto PUO' fare: dichiarare opachi, dichiarare operazioni esterne, dichiarare vincoli sulle operazioni, avere un nome e una versione, descrizione testuale? (add `descrizione` row? I had `descrizione` in earlier plan; include: riga_extra for dialetto? Let me add optional lines in dialect header: after versione, allow `descrizione "..."`? dialects may want metadata. Add R-004b: riga_dialetto = "descrizione" , testo_lit ; header allows one descrizione. Hmm keep: intestazione_dialetto = "dialetto" , nome_modulo , [ "versione" , versione ] , [ "descrizione" , testo_lit ] ;. OK add keyword descrizione.)

Now section 9 file format: encoding UTF-8 (BOM tolerated but stripped, with warning W-006? keep silent-strip? SPEC prefer explicit: BOM ignorato silenziosamente; document), a_capo LF o CRLF, fine file con o senza newline finale ammesso, tabs ok as whitespace (indentazione: 2 spazi convenzione), max file size? none. Path conventions: "/" separators. Naming: file `[a-z][a-z0-9_]*\.why` (convenzione, warning W-001 if not? file name warning skip), module name must match file name? Only convention: W-001 if declared module name != file stem? That's a nice convention warning. Add W-001 covers "nome modulo diverso dal nome file".

Full examples in section 9: the two-file complete example (strumenti.why + pulizia_repo.why) with everything. Good.

Now writing section 6 examples: E1..E14 numbering: I'll do 14 including intenzione aperta. Titles:
E1 Valori e letterali (pure)
E2 Funzione pura e chiamata
E3 Flusso: se e per ogni
E4 Flusso: mentre e variabile
E5 Tipo unione e scelta
E6 Dato generico e nuovo
E7 Effetto io e avvio
E8 Effetto errore, solleva e prova
E9 Effetto stato
E10 Vincoli prima e dopo
E11 Test
E12 Due moduli con usa e fornisce
E13 Intenzione con realizza e test
E14 Intenzione aperta (da realizzare)

Each example: code block + short explanation + what it demonstrates + expected result where runnable (exit codes / outputs / diagnostics). Keep explanations short. Ensure examples typecheck per my rules. Let me re-verify each:

E1: 
```
modulo primi_passi

valore saluto = "ciao"
valore anno_corrente = 2026
valore pi_greco_approssimato = 3.14159
valore attivo = vero
valore niente: opzionale<testo> = nulla
valore priorita = insieme { "alta", "media", "bassa" }
valore prezzi = mappa { "pane" => 2, "latte" => 3 }
valore primi = [2, 3, 5, 7]
```
All fine. (unused W-002 for top-level? W-002 only for expression statements; unused values at module level: no warning? fornisce list unused? modules without fornisce: privately used... fine no warnings here. Hmm actually fine.)

E2:
```
funzione doppio(n: numero) -> numero {
  ritorna n * 2
}

funzione somma_tre(a: numero, b: numero, c: numero) -> numero {
  ritorna a + b + c
}

valore dodici = somma_tre(doppio(3), 4, 2)
```
top-level valore referencing functions declared above: order: functions are module-scope simultaneous; valore initializers evaluated in order; functions available regardless of position? I said top-level valori reference module names; forward function refs fine. `24`? doppio(3)=6, 6+4+2=12. OK.

E3:
```
modulo flussi

funzione conta_positivi(numeri: lista<numero>) -> numero {
  variabile conta = 0
  per ogni n in numeri {
    se n > 0 {
      conta = conta + 1
    }
  }
  ritorna conta
}

test "conta i positivi" {
  verifica conta_positivi([-1, 0, 2, 3]) == 2
}
```
Good.

E4:
```
funzione conto_alla_rovescia(da: numero) -> lista<numero> {
  variabile fuori: lista<numero> = []
  variabile i = da
  mentre i > 0 {
    fuori = aggiungi(fuori, i)
    i = i - 1
  }
  ritorna inverti(fuori)
}
```

E5:
```
tipo Forma = cerchio(decimale) | rettangolo(decimale, decimale)

funzione area(f: Forma) -> decimale {
  scelta f {
    caso cerchio(r) { ritorna pi_greco() * r * r }
    caso rettangolo(b, h) { ritorna b * h }
  }
}

funzione nome_forma(f: Forma) -> testo {
  scelta f {
    caso cerchio(_) { ritorna "cerchio" }
    caso rettangolo(_, _) { ritorna "rettangolo" }
  }
}

funzione classifica(n: numero) -> testo {
  scelta n {
    caso 0 { ritorna "zero" }
    caso n se n > 0 { ritorna "positivo" }
    caso n { ritorna "negativo" }
  }
}
```
Wait: in classifica, two `caso n` bindings in different cases: allowed (scopes separate). In scelta on numero without altrimenti: exhaustive because final `caso n` is a binding (covers all). OK. But careful: in `nome_forma` on Forma: both variants → exhaustive (K-305 check ok).

E6:
```
dato Coppia<A, B> {
  primo: A,
  secondo: B
}

funzione scambia<A, B>(c: Coppia<A, B>) -> Coppia<B, A> {
  ritorna nuovo Coppia { primo: c.secondo, secondo: c.primo }
}

valore coppia = nuovo Coppia { primo: 1, secondo: 2.5 }

test "scambia inverte i campi" {
  valore s = scambia(coppia)
  verifica s.primo == 2.5
  verifica s.secondo == 1
}
```
Types: coppia: Coppia<numero, decimale>; scambia infers A=numero,B=decimale → returns Coppia<decimale,numero>; s.primo: decimale == 2.5 ok; s.secondo == 1: numero == numero ok. 

E7:
```
modulo saluto

funzione avvio() -> vuoto effetti [io] {
  valore nome = chiedi("Come ti chiami? ")
  mostra(incolla(["Ciao", nome], ", ") + "!")
  ritorna
}
```

E8:
```
funzione eta_da(testo_eta: testo) -> numero effetti [errore] {
  valore forse = numero_da_testo(testo_eta)
  scelta forse {
    caso nulla { solleva errore("eta non valida: " + testo_eta) }
    caso n { ritorna n }
  }
}

funzione eta_o_nulla(testo_eta: testo) -> opzionale<numero> {
  prova {
    ritorna eta_da(testo_eta)
  } se errore (e) {
    ritorna alternativa(numero_da_testo(testo_eta), 0)
  }
}
```
Hmm second: weird. Simpler: 
```
  prova {
    ritorna eta_da(testo_eta)
  } se errore (e) {
    mostra("non valida")   ← io! then needs [io].
```
Keep pure version: catch and return nulla:
```
funzione eta_o_nulla(testo_eta: testo) -> opzionale<numero> {
  prova {
    ritorna eta_da(testo_eta)
  } se errore (e) {
    ritorna nulla
  }
}
```
warning W-002? `e` unused → not W-002 (that's expression). Unused binding `e`: no warning defined; fine, or drop (e). I'll keep (e) and add prose note: "(e) si puo' omettere se non serve". Fine.

E9:
```
modulo contatore

variabile totale = 0

funzione registra() -> numero effetti [stato] {
  totale = totale + 1
  ritorna totale
}

test "registra conta le chiamate" {
  valore a = registra()
  valore b = registra()
  verifica b == a + 1
}
```
Wait: test calling registra: stato effect inside test: allowed (tests any effects). But test ordering: a and b states: totale starts 0? Module init: totale = 0. a=1,b=2; b==a+1 ok. But if another test ran registra before... test isolation: DECIDE: each test block runs in a fresh instance of the module (state reset) — yes! Deterministic tests: define: every test runs the module initialization fresh (like a new process per test). Document in 3.9. Then fine. Also `verifica` uses a,b values... good.

E10:
```
funzione media(numeri: lista<numero>) -> decimale
  prima {
    vincolo lunghezza(numeri) > 0, "la lista non puo' essere vuota"
    per ogni n in numeri {
      vincolo n >= 0, "solo numeri non negativi"
    }
  }
  dopo {
    vincolo risultato >= 0.0, "la media non puo' essere negativa"
  }
{
  variabile totale = 0
  per ogni n in numeri {
    totale = totale + n
  }
  ritorna decimale_da(totale) / decimale_da(lunghezza(numeri))
}
```

E11:
```
test "media di tre numeri" {
  verifica media([2, 4, 6]) == 4.0
  verifica media([0]) == 0.0, "media di un solo zero"
}

test "liste vuote vietate" {
  verifica_errore media([])
}

test "numeri negativi vietati" {
  verifica_errore media([-1, 2])
}
```
media([]): expected type from signature: lista<numero>: ok inference.

E12: two modules (write inline as two code blocks). 
geometria.why and report.why as drafted; verify report's `geo.cerchio(2.0)`: variant constructor qualified call: allowed per "constructors exported with type". And `mostra(... + testo_di(...))`: testo+testo. avvio effects [io]; calls geo.area pure. OK. Also interni not exported; add prose: chiamare geo.interni() da report = K-405.

E13: as drafted (pulisci with realizza + test). `cancella_file` builtin exists. test: temporaneo("a\n\nb\n\n\nc\n") → expect "a\nb\nc". Let me recount: dividi("a\n\nb\n\n\nc\n","\n") = ["a","","b","","","c",""]; kept: a,b,c → incolla([a,b,c],"\n") = "a\nb\nc". Test: `verifica pulisci(cammino) == "a\nb\nc"`. `pulisci(cammino)` in test: effects io+errore allowed in tests. OK.

E14:
```
modulo da_realizzare

intenzione inverti(l: lista<numero>) -> lista<numero>
  obiettivo "restituire la lista con l'ordine invertito"
  verso qualsiasi
```
Prose: valuta la registra come intenzione aperta; nessun errore. F3/F4 la realizzeranno. OK.

Section 9 full files: strumenti.why + pulizia_repo.why (drafted above). Re-verify pulizia_repo:
- `tipo Esito = fatto(Rapporto) | mancato(testo)` OK.
- pulisci: effects [io, errore]: uses leggi_testo (io,errore), scrivi_testo (io,errore), str.ripulisci_riga (pure imports: importing module's functions: effects of str.ripulisci_riga: declared pure ✔).
- Esito returned: `fatto(nuovo Rapporto {...})`: variant constructor call with a nuovo: `fatto(...)` call form: argument espressione = costruzione. OK.
- avvio(argomenti): returns numero; `dentro(prendi(argomenti, 0))`: prendi→opzionale<testo>, dentro→testo: fine (checked length==1). Effects avvio [io, errore]: mostra io; pulisci called: io,errore ⊆ declared. OK.
- test block: compares Esito values: `pulisci(cammino) == fatto(nuovo Rapporto {...})`: structural equality on union values: allowed. 
- test content "ciao \n\nmondo": split → ["ciao ", "", "mondo"]: lette 3; pulita("ciao ") = "ciao" kept; "" skipped; "mondo" kept → tenute 2. Test expects righe_lette 3, righe_tenute 2. ✔. Also note pulisci writes file "ciao\nmondo". Fine.
- `scelta pulisci(cammino)`: exhaustive fatto/mancato ✔. Both cases ritorna → function exits via scelta: OK per exit-path rule.
- avvio: se without else... after `se lunghezza(...) != 1 { ... ritorna 2 }` then continues; ends with scelta all-cases-return: exit paths OK.

Wait avvio effects: `[io, errore]`: erorre from pulisci propagated ✔; also `dentro(prendi(...))`: dentro raises K-705 fault (not effect) fine.

Also strumenti.prime_parole uses `primi(dividi(...), quante)`: primed builtin. And prima clause with vincolo quante>=0. Function has prima clause and body. OK. Wait: does prime_parole need effect? No: pure: dividi/primi pure ✔.

Section 10 test file categories: list ~14 bullets of fixture categories and numbers: 40 valid = 14 examples of section 6 (count: E1..E14 but E12 is two files → 15 files? whatever: "i 14 esempi piu' i due file completi di sezione 9"), empty file, only comments, only header, CRLF file, BOM file, deep nesting at limit 256, keyword-like names errors... The 10 broken: missing }, missing ), keyword as name, unbounded string, bad escape, chained comparison, assignment target call, two statements same line, return outside function, unterminated block comment... good.

Also spec says section 10 must include "come si verifica che il kernel non contenga linguaggi specifici (test automatico che cerca nomi di linguaggi nel kernel)". Covered with the scan test. Where's the word list: `tests\divieti\parole_proibite.txt` + `tests\divieti\estensioni_proibite.txt` (.py, .js...). Scanned: tutti i file sotto `src\kernel\`, i file `.why` di `esempi\kernel\` e `vendor` no. Also the generated prelude? The builtin catalog is defined in src\kernel. OK. And the scanner normalizes: lowercase, removes punctuation, splits words; flags identifiers, string contents, comments. Self-test: seeded violation file in fixtures must be caught.

Also golden determinism: run parse twice; run tests twice; byte-equal register? No register at kernel. OK.

CLI commands in section 10 or 1? Put CLI table in 1.6 API? Better in section 10 (tests) partially and section 1.6 for APIs. I'll define CLI in 1.6: `node build\tools\whycode.js parsa|stampa|valuta|esegui|prova file.why`. 

Time to write for real. Also structure section 5 title: "Unita' e moduli". Include 5.6 prelude catalog? I said 3.10. Hmm: prelude functions are part of the kernel language surface; conceptually section 3 (funzione) covers sintassi/semantica; the catalog is reference. I'll put the catalog as subsection 4.11? No... Put it as section 5? "Unita' e moduli" no. Create subsection 3.10 "Preludio: il catalogo delle funzioni del kernel". Yes: 3.10 with tables. And 4.x lists pre
