# SPEC-04 Sintesi incastro (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 17/10 02:03:47 → 17/10 02:10:13 · cartella `E:/`


## UTENTE · 17/10 02:03:47

Sei un progettista senior di sistemi di generazione codice e transpilazione. Lavori al progetto WhyCode di Whyed. Il tuo compito e' scrivere UN documento di specifica, il piu' completo e perfetto possibile.

PRIMA DI TUTTO: leggi E:\Dev\WhyCode\PROGETTO.md. Contiene la visione approvata e le parole esatte di Whyed. La frase chiave sua: "studiarlo al momento e inventarne uno che si incastri". Il tuo documento e' la specifica del Livello 3 (Sintesi e incastro) piu' l'interoperabilita' (legarsi con ogni linguaggio).

CONTESTO: WhyCode compone codice nel linguaggio target come realizzazione dell'intento, non traduzione parola per parola. Studia il codice ospite (naming, convenzioni, librerie, stile) e produce codice che sembra scritto li' dentro. Quando serve, genera binding per legarsi ad altri linguaggi invece di riscrivere. Verifica SEMPRE prima di consegnare: compila, esegue, passa i test. Gira in locale sul PC di Whyed con WhyLocalLM. Niente cloud obbligatorio.

FILOSOFIA: sistema personale, locale, privato. Autonomia, misura, registro, verifica vera. Mai dire fatto senza prova.

IL DOCUMENTO DA SCRIVERE: E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md

Struttura obbligatoria (puoi aggiungere sotto-sezioni, non togliere sezioni):
1. Scopo e principi: realizzare l'intento, incastrarsi nel contesto, verificare sempre. Cosa NON e' (non e' traduzione riga per riga).
2. Pipeline di sintesi: da Modello di Comprensione (input) a codice target (output), passo passo, con il ruolo del modello AI in ogni passo.
3. Analizzatore di stile del repo ospite: cosa legge esattamente (naming e casing, formattazione e indentazione, import e ordinamento, idiomi ricorrenti, stile commenti e docstring, struttura file e cartelle, versione del linguaggio, framework e librerie presenti, pattern di test usati). Formato del "Profilo di stile" campo per campo. Esempio compilato su un piccolo repo Python vero.
4. Incastro: come il Profilo di stile guida la generazione. Esempi prima/dopo: la stessa funzione scritta "fuori stile" e "incastrata".
5. Interoperabilita' (legarsi con ogni linguaggio): quando conviene legarsi invece di riscrivere. FFI automatici con la logica dei 2n meccanismi invece di n al quadrato (riferimento a MetaFFI). Esempi concreti: chiamare codice C da Python (ctypes/cffi), codice C da Node (bindings), WebAssembly come ponte. Formato del codice di binding generato.
6. Verifica a livelli: 1 sintassi (parser), 2 compilazione o esecuzione, 3 test forniti dal repo, 4 test generati automaticamente, 5 property-based quando utile. Ciclo di correzione: errore, analisi, patch, ritest, limite di tentativi. Tabella degli esiti possibili.
7. Contratto di consegna: cosa si consegna (codice, test, report dei test, benchmark, registro) e in quale ordine. Regola dura: mai dire fatto senza prove registrate.
8. Esempi completi su Python, JavaScript e C: stesso intento, tre realizzazioni incastrate, con i test che passano.
9. Errori tipici di sintesi e come si evitano (deriva di semantica, import sbagliati, versioni di librerie, encoding).
10. Decisioni aperte e alternative scartate.

REGOLE DI SCRITTURA: italiano semplice, frasi corte. Niente trattini lunghi (em dash): usa i due punti o le parentesi. Niente emoji. Documento molto dettagliato (minimo 400 righe), con tabelle, esempi di codice veri, formati esatti. Perfetto significa: un altro agente puo' implementare la sintesi partendo solo da questo documento. Fino a 3 ricerche web solo per dettagli specifici.

VINCOLI: scrivi SOLO il file E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md con il tool write. Non creare ne' modificare nessun altro file.

OUTPUT FINALE: un summary di massimo 6 righe su cosa contiene il documento e cosa e' rimasto aperto.


## MODELLO · 17/10 02:03:49

- `read` E:\Dev\WhyCode\PROGETTO.md  [completed]
  > <path>E:\Dev\WhyCode\PROGETTO.md</path>
  > <type>file</type>
  > <content>
  > 1: # WhyCode — Progetto
  > 2: 
  > 3: Progettazione avviata il 17/10/2026.
  > 4: Le parole di Whyed sono la fonte. Lo stato dell'arte e' la base da cui partire.
  > 5: 
  > 6: ---
  > 7: 
  > 8: ## 1. Cos'e' WhyCode
  > 9: 
  > 10: Parole di Whyed, 14/10/2026:
  > 11: 
  > 12: > "un linguaggio di codice come gli altri con la particolarita' incredibilmente intelligente e assurda che puo' essere ogni linguaggio esistente e legarsi con ogni linguaggio o meno, una specie di codice quantico che lavora in reverse engineering al momento per trovare sempre la composizione giusta e continua di qualsiasi codice in maniera deterministica ma appunto quantistica, per renderlo estremamente flessibile che abbia il risultato di qualunque codice che esistera' e che gia' esiste con un sistema di comprensione momentanea ed adattamento che ogni volta e' sempre piu' resistente conoscendo ed adattando tutti i linguaggi (test possono essere ad esempio far comprendere ogni parola ogni frase leggibile male da ogni lingua ma comprensibile), questa e' la stessa filosofia di whycremisi che non serve che conosca tutti i plugin appena li vede e' cosi' intelligente da studiarlo al momento ed adattarsi"
  > 13: 
  > 14: Parole di Whyed, 17/10/2026:
  > 15: 
  > 16: > "una lingua che parla tutte le lingue esistenti e quelle che esisteranno, ha una knowledge base di base AI che lavora in modo tale da sostanzialmente non sapere ogni singolo linguaggio di programmazione esistente, gli basta studiare al momento il linguaggio e il modello e' cosi' intelligente e il codice di whycode e' cosi' sviluppato da studiarlo al momento e inventarne uno che si incastri... la risposta ha un'ottimizzazione di codice notevole"
  > 17: 
  > 18: In una riga:
  > 19: 
  > 20: **WhyCode non impara i linguaggi. Li studia al momento. Poi genera il codice giusto, che si incastra, verificato e ottimizzato.**
  > 21: 
  > 22: Filosofia madre (da WhyCremisi): non serve conoscere tutti i plugin in anticipo. Appena li vedi, li studi e ti adat
  > [... tagliati 15130 car.]
- `glob` E:\Dev\WhyCode  [completed]
  > No files found

## MODELLO · 17/10 02:03:53

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode" -Force | Select-Object Name, Mode; Test-Path -LiteralPath "E:\Dev\WhyCode\docs"  [completed]
  > 
  > Name        Mode  
  > ----        ----  
  > docs        d-----
  > PROGETTO.md -a----
  > True
  > 
  > 
  > 

## MODELLO · 17/10 02:04:00

- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://metaffi.github.io/",
  >       "title": "MetaFFI",
  >       "publish_date": null,
  >       "excerpts": [
  >         "* Skip to primary navigation\nMetaFFI\nJust Call. Any Language Module from Any Language. Like dlopen + dlsym , but for JARs, Python packages, and Go modules. Each language runs in its native runtime.\nGet Started View on GitHub\nNative Runtimes, Microsecond Calls\nEach language runs in its own original runtime — no VMs, interpreters, or recompilation. Cross-language calls complete in microseconds.\nTwo Ways to Call\nLoad and call dynamically at runtime, or generate typed stubs with the host compiler for IDE autocomplete and type safety. Your choice.\nNo Bridge Code in Your App\nNo JNI wrappers, CPython embedding, or cgo in your application code. Write your host code in one language only.\nQuick Taste\nUse Apache log4j from Python — no JVM bridge code, no compilation step:\nDynamic Loading Generated Stubs (Host Compiler)\nfrom metaffi import MetaFFIRuntime , MetaFFITypes from metaffi.metaffi_types import new_metaffi_type_info runtime = MetaFFIRuntime ( \"openjdk\" ) module = runtime .\nSupported Languages\n* Language | Runtime | Status\n* Go | Go runtime via cgo | v1.22+\n* JVM | JVM via JNI | Tested on 11, 21, 22\n* Python 3 | CPython via CPython API | v3.11+\nTested Operating Systems\n* OS | Tested\n* Windows | Windows 11, Server 2022\n* Ubuntu | 24.04\nHow It Works\nMetaFFI works like dlopen / LoadLibrary + dlsym / GetProcAddress , but for language modules instead of native binaries. It uses Foreign Function Interface (FFI) and embedding mechanisms to link language runtimes together through a C-based hub.\nEach language continues to run in its own original runtime — there is no virtual machine, interpreter, or recompilation involved.\nThe system uses an entity path string to locate functions, methods, fields, and constructors within foreign modules, and a capab
  > [... tagliati 20729 car.]
- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://nodejs.org/download/nightly/v26.0.0-nightly202603250d7e4b1d4b/docs/api/n-api.html",
  >       "title": "Node-API | Node.js v26.0.0 Documentation",
  >       "publish_date": null,
  >       "excerpts": [
  >         "Stability: 2 - Stable\nNode-API (formerly N-API) is an API for building native Addons. It is independent from the underlying JavaScript runtime (for example, V8) and is maintained as part of Node.js itself. This API will be Application Binary Interface (ABI) stable across versions of Node.js.\nNode-API is a C API that ensures ABI stability across Node.js versions and different compiler levels. With this stability guarantee, it is possible to write addons in other programming languages on top of Node-API. Refer to language and engine bindings for more programming languages and engines support details.\nnode-addon-api is the official C++ binding that provides a more efficient way to write C++ code that calls Node-API. This wrapper is a header-only library that offers an inlinable C++ API. Binaries built with node-addon-api will depend on the symbols of the Node-API C-based functions exported by Node.js.\nThe following code snippet is an example of node-addon-api :\nObject obj  =  Object :: New ( env ); obj [ \"foo\" ]  =  String :: New ( env ,  \"bar\" ); copy\nThe above node-addon-api C++ code is equivalent to the following C-based Node-API code:\nEven though the addon is written in C++, it still gets the benefits of the ABI stability provided by the C Node-API.\nWhen using node-addon-api instead of the C APIs, start with the API docs for node-addon-api .\nThe Node-API Resource offers an excellent orientation and tips for developers just getting started with Node-API and node-addon-api .\nImplications of ABI stability #\nAlthough Node-API provides an ABI stability guarantee, other parts of Node.js do not, and any external libraries used from the addon may not. In partic
  > [... tagliati 18726 car.]

## MODELLO · 17/10 02:04:16

Ho letto PROGETTO.md e fatto 2 ricerche (MetaFFI, binding Node). Scrivo la specifica.

- `invalid`   [completed]
  > The arguments provided to the tool are invalid: Invalid input for tool write: JSON parsing failed: Text: {"filePath": "E:\\Dev\\WhyCode\\docs\\SPEC-04-SINTESI-INCROSTO.md", "content": "# SPEC-04: Sintesi e incastro (Livello 3) e interoperabilita'\n\n| Campo | Valore |\n|---|---|\n| Progetto | WhyCode |\n| Livello | 3 (Sintesi e incastro) + modulo Interop |\n| Stato | Specifica completa, pronta per implementazione |\n| Data | 17/10/2026 |\n| Fonte di verita' | E:\\Dev\\WhyCode\\PROGETTO.md (visione approvata, parole di Whyed) |\n| Frase guida | \"studiarlo al momento e inventarne uno che si incastri\" |\n| Documenti collegati | SPEC-01 (kernel), SPEC-02 (comprensione), SPEC-03 (spazio quantico). Questa specifica usa i loro output ma non li ridefinisce. |\n| Prerequisito di fase | Fase 2 della roadmap (da WhyCode verso Python, JavaScript, C) |\n\nQuesto documento definisce come WhyCode trasforma un intento compreso (Modello di\nComprensione) in codice reale, scritto nel linguaggio giusto, incastrato nello stile\ndel repo ospite, legato ad altri linguaggi quando conviene, e verificato prima di\ndirsi fatto.\n\n---\n\n## 1. Scopo e principi\n\n### 1.1 Cosa fa il Livello 3\n\nIl Livello 3 e' il compositore. Prende:\n\n- il Modello di Comprensione (output del Livello 1): cosa va fatto, con contratti,\n  invarianti, casi di bordo, esempi;\n- i vincoli (dal Livello 2): linguaggio di uscita, piattaforma, memoria, stile;\n- il repo ospite: il codice dove il risultato deve vivere.\n\nE produce:\n\n- codice sorgente nel linguaggio target;\n- test;\n- prove di verifica (compilazione, esecuzione, test);\n- il registro del collasso e la sua motivazione.\n\n### 1.2 I tre principi\n\n1. **Realizzare l'intento.** L'input e' un significato, non un testo da copiare.\n   Il codice di uscita nasce dall'intento e dalle regole del linguaggio target.\n2. **Incastrarsi nel contesto.** Il codice deve sembrare scritto da chi vive in\n   quel repo: stessi nomi, stessa formattazione, stessi impo
  > [... tagliati 42387 car.]

## MODELLO · 17/10 02:07:19

Il contenuto era troppo grande per una singola chiamata. Procedo a blocchi: scrivo il file in parti.

- `write` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Wrote file successfully.

## MODELLO · 17/10 02:07:27

- `read` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > <path>E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md</path>
  > <type>file</type>
  > <content>
  > 1: # SPEC-04: Sintesi e incastro (Livello 3) e interoperabilita'
  > 2: 
  > 3: | Campo | Valore |
  > 4: |---|---|
  > 5: | Progetto | WhyCode |
  > 6: | Livello | 3 (Sintesi e incastro) + modulo Interop |
  > 7: | Stato | Specifica pronta per implementazione |
  > 8: | Data | 17/10/2026 |
  > 9: | Fonte di verita' | E:\Dev\WhyCode\PROGETTO.md (visione approvata, parole di Whyed) |
  > 10: | Frase guida | "studiarlo al momento e inventarne uno che si incastri" |
  > 11: | Documenti collegati | SPEC-01 (kernel), SPEC-02 (comprensione), SPEC-03 (spazio quantico). Questa specifica consuma i loro output, non li ridefinisce. |
  > 12: | Prerequisito di fase | Fase 2 della roadmap (da WhyCode verso Python, JavaScript, C) |
  > 13: 
  > 14: Questo documento definisce come WhyCode trasforma un intento compreso (Modello di
  > 15: Comprensione) in codice reale: scritto nel linguaggio giusto, incastrato nello stile
  > 16: del repo ospite, legato ad altri linguaggi quando conviene, e verificato prima di
  > 17: dirsi fatto.
  > 18: 
  > 19: <!-- CONTINUA -->
  > 
  > (End of file - total 19 lines)
  > </content>

## MODELLO · 17/10 02:07:29

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:07:44

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:07:53

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:08

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:17

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:25

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:31

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:41

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:50

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:08:58

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:09:09

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:09:16

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:09:25

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:09:38

- `edit` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > Edit applied successfully.

## MODELLO · 17/10 02:09:51

- `bash` $f = "E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md"; (Get-Content -LiteralPath $f).Count; (Select-String -LiteralPath $f -Pattern "CONTINUA").Count; (Select-String -LiteralPath $f -Pattern ([char]0x2014)).Count; (Select-String -LiteralPath $f -Pattern "Firmе").Count  [completed]
  > 1701
  > 1
  > 0
  > 0
  > 

## MODELLO · 17/10 02:09:54

- `bash` Select-String -LiteralPath "E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md" -Pattern "CONTINUA" | ForEach-Object { "$($_.LineNumber): $($_.Line)" }  [completed]
  > 808:    Node. E' la strada robusta. Si compila una volta e continua a funzionare.
  > 

## MODELLO · 17/10 02:09:57

- `bash` $f = "E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md"; (Get-Content -LiteralPath $f | Select-String -Pattern "^## ").Line  [completed]
  > ## 1. Scopo e principi
  > ## 2. Pipeline di sintesi
  > ## 3. Analizzatore di stile del repo ospite
  > ## 4. Incastro: come il profilo guida la generazione
  > ## 5. Interoperabilita': legarsi con ogni linguaggio
  > ## 6. Verifica a livelli
  > ## 7. Contratto di consegna
  > ## 8. Esempi completi su Python, JavaScript e C
  > ## 9. Errori tipici di sintesi e come si evitano
  > ## 10. Decisioni aperte e alternative scartate
  > ## Appendice A: glossario minimo
  > ## Appendice B: comandi di riferimento (prima versione)
  > 

## MODELLO · 17/10 02:10:01

- `read` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > <path>E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md</path>
  > <type>file</type>
  > <content>
  > 1640:    contesto.
  > 1641: 7. **GraalVM/Truffle come dipendenza obbligatoria.** Scartata come dipendenza
  > 1642:    (pesantissima sul PC di Whyed), tenuta come ispirazione per il protocollo.
  > 1643: 8. **Cloud come default.** Scartata: vincolo di progetto. WhyLocalLM esegue in
  > 1644:    locale; il frontier e' solo maestro opzionale.
  > 1645: 9. **Commenti di provenienza nel codice di prodotto.** Scartata: rompe
  > 1646:    l'incastro. La provenienza vive nel registro e nei file di binding.
  > 1647: 10. **Una sola variante per intento (niente spazio delle possibilita').**
  > 1648:     Scartata: tradisce il Livello 2. La sintesi consuma i candidati del collasso,
  > 1649:     non decide da sola al primo tentativo.
  > 1650: 
  > 1651: ### 10.3 Cosa manca ancora (onesta')
  > 1652: 
  > 1653: - La metrica dell'incastro resta qualitativa finche' non si chiude la decisione 2.
  > 1654:   Si misura con il gate di stile, che e' oggettivo sui duri ma grossolano sui
  > 1655:   morbidi ("sembra di casa" non e' ancora un numero).
  > 1656: - Il costo del replay completo (rifare i passi per verificare la stessa scelta)
  > 1657:   si conoscera' solo con WhyLocalLM vero. Se e' troppo lento, si riduce il replay
  > 1658:   al solo collasso (gli input delle varianti sono registrati, non si rigenerano).
  > 1659: - La qualita' dei test generati dipendera' dalla qualita' dell'UM. Un UM povero
  > 1660:   produce test poveri. La catena e' forte quanto il suo anello piu' debole, e
  > 1661:   l'anello e' il Livello 1.
  > 1662: 
  > 1663: ---
  > 1664: 
  > 1665: ## Appendice A: glossario minimo
  > 1666: 
  > 1667: | Termine | Significato in questo documento |
  > 1668: |---|---|
  > 1669: | UM (Modello di Comprensione) | la rappresentazione dell'intento, output del Livello 1 |
  > 1670: | Profilo di Stile | la fotografia delle convenzioni del repo ospite (sezione 3) |
  > 1671: | Incastro | quanto il codice nuovo sembra scritto li' dentro (sezione 4) |
  > 1672: | Collasso | la scelta registrata della varia
  > [... tagliati 1596 car.]

## MODELLO · 17/10 02:10:03

- `bash` $f = "E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md"; $n = (Get-Content -LiteralPath $f | Select-String -Pattern "Tipo neutro").LineNumber; $n; (Get-Content -LiteralPath $f)[($n-2)..($n+10)]  [completed]
  > 652
  > 1594
  > Chiamata al metodo non riuscita. [System.Object[]] non contiene un metodo denominato 'op_Subtraction'.
  > In riga:1 car:147
  > + ... utro").LineNumber; $n; (Get-Content -LiteralPath $f)[($n-2)..($n+10)]
  > +                            ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >     + CategoryInfo          : InvalidOperation: (op_Subtraction:String) [], RuntimeException
  >     + FullyQualifiedErrorId : MethodNotFound
  >  
  > 

## MODELLO · 17/10 02:10:07

- `read` E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md  [completed]
  > <path>E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md</path>
  > <type>file</type>
  > <content>
  > 648: Questo e' esattamente il risparmio 2n di MetaFFI.
  > 649: 
  > 650: ### 5.3 Tipi neutri e mappa verso i linguaggi
  > 651: 
  > 652: | Tipo neutro | C | Python | JavaScript | WebAssembly |
  > 653: |---|---|---|---|---|
  > 654: | i32 | `int32_t` | `int` | `number` | `i32` |
  > 655: | i64 | `int64_t` | `int` | `BigInt` (attenzione) | `i64` |
  > 656: | f64 | `double` | `float` | `number` | `f64` |
  > 657: | bool | `int` (0 o 1) | `bool` | `boolean` | `i32` |
  > 658: | string_utf8 | `const char*` + `size_t` | `str` | `string` | ptr + len |
  > 659: | array_f64 | `const double*` + `size_t` | `Sequence[float]` | `Float64Array` | ptr + len |
  > 660: | ptr_out_f64 | `double*` | riferimento ctypes | vista su memoria | ptr |
  > 661: | errore | codice `int` | eccezione mappata | eccezione mappata | codice `i32` |
  > 662: 
  > 663: Regole di proprieta' della memoria, sempre dichiarate nel contratto:
  > 664: 
  > 665: - "prestato": chi riceve non libera mai;
  > 666: - "ceduto": chi riceve diventa proprietario e libera;
  > 667: - default di WhyCode: **prestato**, piu' il pattern "il chiamante fornisce il
  > 668:   buffer di uscita". E' il piu' semplice da verificare e il piu' sicuro.
  > 669: 
  > 670: ### 5.4 Esempio 1: codice C da Python (ctypes)
  > 671: 
  > 672: Il codice C da riusare (repo `libstat`, C11). File `mediana.h`:
  > 673: 
  > 674: ```c
  > 675: #ifndef MEDIANA_H
  > 
  > (Showing lines 648-675 of 1701. Use offset=676 to continue.)
  > </content>

## MODELLO · 17/10 02:10:09

Fatto. Scritto solo `E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md` (1701 righe, tutte le 10 sezioni richieste piu' 2 appendici).

Contiene: pipeline di sintesi S0-S8 col ruolo del modello passo per passo; Profilo di Stile campo per campo con esempio compilato su un repo Python vero; incastro con prima/dopo e gate di stile; interop con logica 2n (MetaFFI), esempi veri ctypes, N-API, koffi, WebAssembly, formato WhyIDL; verifica a 5 livelli con ciclo di correzione e tabella esiti; contratto di consegna con formati JSON esatti di report e registro; esempi completi mediana in Python, JS e C con test; tabella dei 16 errori tipici; decisioni aperte e alternative scartate.

Rimasto aperto: metrica formale dell'incastro, limite tentativi, formato profilo JSON/TOML, sandbox test, preferenze ctypes/wasm, monorepo, tutti elencati in sezione 10.1 con proposta e chi decide.
