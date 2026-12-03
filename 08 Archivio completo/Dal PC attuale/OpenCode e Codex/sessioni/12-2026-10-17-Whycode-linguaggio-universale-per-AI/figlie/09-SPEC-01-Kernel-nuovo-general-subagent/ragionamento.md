# Ragionamento interno: SPEC-01 Kernel nuovo (@general subagent)


[17/10 02:18:11] Il utente vuole che io legga prima E:\Dev\WhyCode\PROGETTO.md per la visione completa, poi scriva un documento di specifica tecnica lungo (minimo 400 righe) su E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md.

Iniziamo leggendo il file PROGETTO.md.


[17/10 02:18:14] Ho letto il progetto. Ora devo scrivere il documento SPEC-01-KERNEL.md con le 11 sezioni richieste, minimo 400 righe, in italiano semplice, senza trattini lunghi (uso due punti o parentesi), senza emoji, con tabelle ed esempi di codice.

Punti chiave:
- Regola d'oro: nel kernel MAI nomi di linguaggi specifici
- 11 sezioni nell'ordine specificato
- Grammatica EBNF completa numerata
- 9 concetti universali: valore, tipo, funzione, flusso, effetto (I/O, stato, errore), dato, vincolo, intenzione, test
- Sistema di tipi minimale universale
- Unità e moduli
- 12 esempi progressivi
- Catalogo errori K-001...
- Regole di estensione e dialetti
- Formato file .why
- Test del kernel (incluso test che verifica assenza nomi linguaggi)
- Decisioni aperte e alternative scartate

Il documento deve essere perfetto: un altro agente deve poter implementare il kernel con solo questo documento.

Ho il via libera per massimo 3 ricerche web se servono dettagli EBNF. Direi che conosco EBNF bene (ISO 14977), ma una verifica veloce potrebbe aiutare. In realtà conosco la sintassi EBNF standard: `=`, `,` concatenazione, `|` alternanza, `[...]` opzionale, `{...}` ripetizione, `(...)` gruppo, `;` terminatore, `(* ... *)` commenti. Posso scrivere tutto senza ricerca. Ma forse una ricerca veloce su EBNF ISO 14977 per essere precisi? Il compito dice "Fino a 3 ricerche web se servono dettagli EBNF". Le ricerche sono opzionali. Direi che posso farne una veloce per confermare la sintassi EBNF standard, ma non è strettamente necessaria. Facciamo senza? Il rischio è che mi sfugga qualche dettaglio. Conosco bene EBNF. Procedo senza ricerca, o meglio, faccio una ricerca veloce per sicurezza sulla sintassi EBNF ISO 14977 per avere esattezza.

In realtà, per non sprecare tempo, scrivo direttamente. Conosco la EBNF:

```
syntax = production, { ";", production };
production = meta_identifier, "=", definitions_list;
```

EBNF ISO 14977:
- `=` definizione
- `,` concatenazione
- `|` alternanza
- `[ ]` opzionale
- `{ }` ripetizione zero o più
- `( )` gruppo
- `-` esclusione
- `(* *)` commento
- `;` terminatore regola
- `? ?` special sequence

Nella mia specifica userò una variante pratica: 
- `:=` o `=` per definizione
- `;` fine regola
- `|` alternanza
- `[ ]` opzionale
- `{ }` zero o più
- `,` concatenazione
- lettere minuscole per le regole
- MAIUSCOLO per i token terminali
- stringhe tra virgolette per i letterali

E' prassi comune usare `::=` oppure `=`. ISO 14977 usa `=`. Userò `=` con `;`.

Ora, il documento. Deve essere almeno 400 righe. 11 sezioni. Devo essere molto dettagliato. Scrivo bozza mentale:

# SPEC-01 — Kernel di WhyCode

Header con metadati: versione, stato, data, autore, dipendenze.

## 1. Scopo del kernel e posto nell'architettura
- Cos'è il kernel, livello 0
- Cosa contiene, cosa non contiene
- Regola d'oro
- Rapporto con gli altri livelli (tabella)
- Requisiti non funzionali: piccolo, stabile, verificabile, senza dipendenze da modelli
- Chi consuma il kernel: parser, verificatore, livelli 1-5
- Vincoli: deterministico, senza nomi linguaggi

## 2. Grammatica formale completa in EBNF
- Notazione EBNF usata (metagrammatica)
- Regole numerate R1...R60+. Devo coprire: commenti, identificatori, valori letterali, espressioni, operatori, dichiarazioni, blocchi, moduli.

Struttura del kernel:
```
Programma = { Dichiarazione }
Dichiarazione = DichiarazioneModulo | DichiarazioneImport | DichiarazioneValore | DichiarazioneTipo | DichiarazioneFunzione | DichiarazioneVincolo | DichiarazioneIntento | DichiarazioneTest
Blocco = "{" { Istruzione } "}"
Istruzione = Dichiarazione | Assegnazione | Espressione | Ritorno | ...
```

Devo decidere sintassi concreta. Il progetto dice "forma a blocchi, stile leggero". Quindi niente parentesi S (decisione aperta esplicitamente menzionata: S-espressioni contro blocchi → scelto blocchi).

Sintassi .why proposta:

```
modulo esempio.nucleo importa ...
tipo Punto { x: Numero, y: Numero }
valore ORIGINE: Punto = { x: 0, y: 0 }
funzione somma(a: Numero, b: Numero) -> Numero {
    ritorna a + b
}
vincolo somma_sicura: per_ogni a, b: somma(a, b) == somma(b, a)
intento "pulisci il file" ...
test "la somma e' commutativa" { asserisci somma(2, 3) == 5 }
```

Devo definire un set limitato di keyword universali in italiano/inglese? Il progetto è in italiano. La sintassi esatta è "una decisione della Fase 0". Io sono la Fase 0 qui. Scegliamo keyword universali. Meglio usare parole italiane visto che il linguaggio è di Whyed? O neutre? Il documento è in italiano ma il linguaggio... Direi keyword in italiano semplice: modulo, importa, da, come, valore, tipo, funzione, ritorna, se, altrimenti, finche, per, in, prova, errore, intento, vincolo, test, asserisci, effetto, esponi, etc.

Hmm, ma il kernel deve essere universale. Le keyword sono arbitrarie, va bene l'italiano. Il PROGETTO.md usa parole italiane (INTENTO, VINCOLI, USCITA). Seguiamo l'italiano. Però attenzione: serve coerenza. Faccio keyword italiane minuscole.

Concetti:
- `modulo nome`
- `importa "percorso.why" come alias`
- `valore nome: Tipo = espressione`
- `tipo Nome = ...` / `tipo Nome { campo: Tipo, ... }` / `tipo Nome opaco`
- `funzione nome(params) -> Tipo effetto { ... }`
- `flusso`: se/altrimenti/se, finche, per ... in ..., interrompi, continua, ritorna
- `effetto`: lettura, scrittura; `effetto Nome`, `esegui`... Gli effetti si dichiarano nelle firme: `funzione leggi(percorso: Testo) -> Testo effetto [io, errore]`
- `dato`: tipi di dato strutturato? `dato` per record/ADT: `dato Punto = { x: Numero, y: Numero }` e `dato Risultato = ok(Valore) | errore(Testo)` (somme di varianti)
- `vincolo nome: predicato`
- `intento "descrizione" { ... }` con campi: richiede, garantisce, vincoli, esempi
- `test "nome" { asserisci ... }`

Sistema di tipi: primitivi universali:
- Nulla (unit)
- Booleano
- Numero (astratto, con sottotipi? No: meglio Numero come primitivo con vincoli di dominio; Scala?) Hmm. Universale: `Numero` (generico), e i dialetti definiscono interi/float. Meglio: primitivi universali: Nulla, Booleano, Numero, Testo, Bytes, Simbolo? Scalare?
  
Direi: Nulla, Booleano, Numero, Testo, Byte. Poi composti: Lista<T>, Insieme<T>, Mappa<K,V>, Tupla<...>, Opzionale<T>, Funzione<(T...)->R>, Flusso<T>, Risultato<T,E>, Riferimento<T>? 

Oggetti opachi dei dialetti: `tipo Finestra opaco` con `esterno "..."`. Nel kernel il tipo opaco è dichiarabile ma senza semantica interna.

Inferenza minima: tipi locali deducibili solo per literal e chiamate dirette; niente inferenza globale; principio di esplicitazione: le firme pubbliche sempre annotate.

Compatibilità: strutturale per i record, nominale per opachi, invariante per parametri generici, conversione esplicita `converti(expr, Tipo)`.

Unità e moduli: nomi file .why, nome modulo = percorso, import solo tra file .why (mai tra linguaggi, quello è livello 3), versionamento grammatica `versione_grammatica = "1.0"` in testa al file, compatibilità futura: regole additive, keyword riservate, spazio ai dialetti con prefisso.

12 esempi progressivi:
1. Un valore letterale e un tipo primitivo
2. Un valore composto (record)
3. Una funzione pura
4. Funzione con flusso condizionale
5. Flusso iterativo (per, finche)
6. Effetto: funzione con I/O dichiarato
7. Gestione errore con Risultato
8. Vincolo su funzione
9. Test della funzione
10. Intento completo con ex
11. Modulo completo con import tra due file
12. Sistema completo: intento + vincoli + test + effetto + modulo (mini progetto)

Catalogo errori K-001...: almeno 20 errori.
- K-001 indentazione/sintassi? Meglio: 
- K-001 espressione attesa
- K-002 parentesi non chiusa
- K-003 identificatore non valido
- K-004 numero malformato
- K-005 testo non chiuso
- K-006 keyword usata come nome
- K-007 tipo sconosciuto
- K-008 tipo incompatibile
- K-009 assegnazione a valore immutabile
- K-010 funzione chiamata con numero errato di argomenti
- K-011 tipo mancante su firma pubblica
- K-012 effetto non dichiarato
- K-013 effetto non consentito nel contesto (funzione pura)
- K-014 ritorno mancante
- K-015 codice irraggiungibile
- K-016 vincolo violato a runtime? Meglio statico
- K-017 import ciclico
- K-018 modulo non trovato
- K-019 versione grammatica non supportata
- K-020 dialetto non registrato
- K-021 dialetto tenta di ridefinire costrutto del kernel
- K-022 pattern non esaustivo
- K-023 uso di nome di linguaggio nel kernel (meta-errore!)
- K-024 nome duplicato nello scope
- K-025 opaco usato senza adattatore del dialetto
- K-026 test senza asserzione
- K-027 intento senza verbo/frase minima
- K-028 cattura errore non gestita
- K-029 ricorsione senza caso base? (forse troppo) 
- K-030 purità: funzione dichiarata pura chiama funzione con effetti

Regole di estensione e dialetti:
- cosa un dialetto può fare: aggiungere tipi opachi, aggiungere vincoli di stile, tradurre verso un linguaggio target, aggiungere predizioni... ma non può cambiare il kernel
- cosa non può: ridefinire keyword, cambiare semantica dei 9 concetti, introdurre nuovi concetti di prima classe? (può introdurre annotazioni con prefisso del dialetto), non può nominare linguaggi nel kernel
- registrazione: file `dialetto.why-meta`? O sezione nel kernel? `registra dialetto nome versione`. Nel formato file: il registro dei dialetti vive nei livelli superiori, ma il kernel definisce il contratto. 
- isolamento: dialetto in namespace separato, il kernel non importa mai un dialetto, dipendenza a senso unico livello N+1 -> N.

Formato .why:
- codifica UTF-8 senza BOM? Con BOM tollerato. Fine riga LF o CRLF indifferenti. Indentazione 4 spazi (solo stilistica, i blocchi sono a graffe). 
- intestazione: `versione_grammatica = "1.0"`, `modulo`, opzionale `descrizione`.
- convenzioni nomi: costanti MAIUSCOLE? Funzioni minuscole_snake? Tipi Maiuscola. 
- commenti: `#` fino a fine riga e `(* ... *)` multilinea? Scegliamo `#` e `///`? Meglio: `#` riga, `(* *)` blocco. 
- esempio file completo.

Test del kernel:
- casi obbligatori per ogni regola EBNF valida/invalida
- golden files: input .why + output AST atteso (formato JSON canonico?) — definire formato AST canonico! Importante: definire serializzazione AST.
- test automatico "kernel puro": scanner euristico che cerca nomi di linguaggi (lista di token proibiti) nei file del kernel; definire come: lista `linguaggi_vietati.txt` + test che fallisce se qualcuno tocca... ma attenzione: la lista stessa contiene nomi di linguaggi! Deve stare FUORI dal kernel (nel test harness, nel repo, in `tests/`), non in `kernel/`. Bene, dettaglio importante.

Decisioni aperte e alternative scartate:
- S-espressioni vs blocchi → scelto blocchi (leggibilità per umani, requisito "si legge")
- Sintassi indentazione-significativa (tipo offside) scartata: fragilità con copia-incolla
- Keyword inglesi scartate a favore italiano? O viceversa? Scelto: keyword italiane, ma alias in inglese nei dialetti?
- `=` unico operatore di assegnazione+uguaglianza scartato
- Effetti tramite monadi esplicite scartate: troppo specifiche di linguaggi funzionali; scelto sistema di righe di effetto dichiarative
- Mutabilità di default scartata: immutabile di default
- Tipi dipendenti scartati: complessità
- Null scartato: Opzionale<T> obbligatorio
- Ereditarietà di classe scartata: composizione + tipi somma
- Macro sistema scartato nel kernel: vive nei dialetti
- Numeri: tipi esatti (I32/F64) nel kernel non ci sono: solo Numero; i dialetti raffi
- Modello nullo (per i senza-modello): il kernel gira senza AI, regole pure. Decisione: kernel senza AI, il collasso vive al livello 2.
- Versionamento semver della grammatica vs data: scelto "MAJOR.MINOR" con regole di compatibilità.
- Errore: eccezioni vs Risultato → scelto Risultato esplicito + `prova` per gli opachi; eccezioni fuori dal kernel.

Devo anche definire AST canonico per i golden files. E il registro dei collassi? No, quello è livello 2, non kernel. Ma cito.

Verifica finale: Test-Path + conteggio righe.

Il documento deve essere in italiano semplice, frasi corte, niente trattini lunghi, niente emoji. Devo fare attenzione: niente caratteri "—" o "–". Uso due punti o parentesi.

Ora scrivo il documento. Deve essere lungo, almeno 400 righe. Punto a ~650-750 righe. Devo essere preciso e completo.

Bozza della grammatica EBNF. Facciamo notazione:

Metagrammatica (ISO 14977 semplificata):
- `=` definizione, `;` termine
- `|` alternanza, `,` concatenazione
- `[...]` opzionale, `{...}` zero o più, `(...)` gruppo
- `"..."` terminale letterale, MAIUSCOLE = classi di caratteri/terminali, minuscole = regole
- `(* ... *)` commento
- postfissi: usati `*` `+`? No, uso {} e {} con almeno uno scritto come `{ x }+`? Meglio evitare +, uso notazione esplicita. Posso usare `{...}` per zero o più e definire `uno_o_piu(X) = X, {X}`. Per semplicità permesso scrivere `{X}+`? ISO 14977 non ha +. Mi attengo a ISO: solo {}. Per "uno o più" scrivo la regola esplicita.

Regole numerate R01...R80. Devo coprire bene.

Elenco regole:

Programma e moduli:
R01 programma = { dichiarazione }, [ dichiarazione_intento_principale ]? No, semplifico: modulo_file = [ intestazione ], { dichiarazione }.
R02 intestazione = versione_dichiarazione, nome_modulo_dichiarazione? Ordine: `versione_grammatica = "1.0"` poi `modulo a.b.c`.

Hmm, se uso `versione_grammatica = "1.0"` con il carattere `=`, confligge con le regole di dichiarazione? La riga di intestazione è una direttiva speciale. Definisco:

R02 file = intestazione, corpo_modulo ;
R03 intestazione = "versione_grammatica", "=", testo, ";"? Con punto e virgola come terminatore di dichiarazione? Se uso `;` ovunque, stile simile a C/Rust. O niente terminatori e fine riga significativa? Scegliamo: fine riga è separatore leggero, il punto e virgola è proibito? No.

Decisione concreta: le dichiarazioni NON hanno terminatore; le espressioni usano newline come separatore di istruzione (ma le continuazioni dentro parentesi sono libere). Questo è "stile leggero". Però specificare "newline significativo fuori parentesi" complica la grammatica. Alternativa: punto e virgola obbligatorio come in Rust. Meno "leggero".

Scelgo: separatore di istruzione = newline o `;` equivalgono? I linguaggi fanno una scelta. Facciamo pulito: le istruzioni/dichiarazioni sono separate da fine riga; `;` è ammesso come separatore esplicito opzionale (utile per test). Nella grammatica, gestisco con regola `separatore = NUOVARIGA | ";"`. Semplice e implementabile. No, i casino con newline significativo: dentro parentesi/graffe no. Definisco: la tokenizzazione produce token NUOVARIGA solo quando il livello di parentesi è zero. Questo è il classico approccio (Go-like). Va bene e lo documento.

Keyword: modulo, importa, come, da, valore, tipo, opaco, dato, funzione, puro, effetto, richiede, rtorna... In realtà `ritorna`. Flusso: se, altrimenti, finche, per, in, interrompi, continua, prova, cattura, solleva. Vincolo, intento, test, asserisci, vero, falso, nullo, e, o, non, e altro.

Elenco keyword riservate (R regola): 
```
modulo, importa, come, esponi, valore, tipo, opaco, dato, funzione, puro, effetto, ritorna, se, altrimenti, finche, per, in, interrompi, continua, prova, cattura, solleva, vincolo, intento, test, asserisci, richiede, garantisce, esempio, vero, falso, nullo, e, o, non, converti, fallito, riuscito
```

Hmm ma `e`, `o`, `non` come operatori alfanumerici? In italiano: `e`, `o`, `non`. Carino. Ma rischio collisione con nomi. Sono keyword riservate quindi ok.

Operatori simbolici: `+ - * / % ^ == != < <= > >= = -> : :: . , ( ) { } [ ] < > | & ! ? @ #`

- `=` è assegnazione di `valore`? Uso `valore x: T = expr` (binding). Mutabile: `var x: T = expr`? Il kernel è immutabile di default. Muta­bilità: dichiarazione `stato x: T = expr`? L'effetto "stato" è uno dei 9 concetti (effetto: I/O, stato, errore). Quindi la mutazione richiede dichiarazione di effetto `stato`. 

Dichiarazione di stato locale: `stato contatore: Numero = 0`. E la funzione che la usa deve dichiarare `effetto [stato]`. Ok, bello e coerente.

- Assegnazione: `contatore = contatore + 1` oppure `poni contatore = ...`? Uso `=` per assegnazione (dopo dichiarazione) e `==` per uguaglianza. In dichiarazione `valore x: T = e`.

- Chiamata: `f(a, b)`.
- Accesso campo: `p.x`.
- Index: `l[0]`.
- Pipe? No, teniamolo minimale.

Funzione:
```
funzione somma(a: Numero, b: Numero) -> Numero { ritorna a + b }
funzione stampa(t: Testo) effetto [io] { ... }
funzione pura somma... 
```
Come dichiaro purezza? Default: una funzione senza effetti dichiarati è pura. Se dichiara `effetto [io]` non è pura. Non serve keyword `puro`. Ma un vincolo può richiedere purezza: `vincolo f_e_pura: puro(somma)`. Meglio evitare: la purezza è data dall'assenza di effetti nella firma. Però per chiarezza posso ammettere annotazione `puro` opzionale. Meglio non aggiungere: regola chiara, niente `puro`.

Effetti: categorie universali nel kernel: `io`, `stato`, `errore`, `tempo`, `rete`? I/O, stato, errore sono specificati dal progetto: "effetto (I/O, stato, errore)". Estendibili dai dialetti con nomi propri (prefissati). Kernel: `io`, `stato`, `errore`, `esterno` (chiamate fuori dal controllo, tipo FFI: no, quello è interop livello 3). Tengo tre: io, stato, errore + `tempo` (orologio/casualità)? Casualità e tempo sono universali. Il progetto dice "(I/O, stato, errore)". Aggiungo `tempo` come quarto minimale con motivazione? Meglio restare fedeli: io, stato, errore. I dialetti possono aggiungerne (esempio `isolamento.x`). Ma "tempo" è davvero universale... Il collasso deterministico richiede registrare il tempo. Nel kernel però si vuole minimale. Decisione: il kernel definisce 3 effetti di base (io, stato, errore) e ammette nomi di effetto estesi con namespace `dominio.effetto`. Documento `tempo` come esempio di estensione. Bene.

Errore: `solleva Errore("...")`? O tutto tramite Risultato? I due meccanismi: (a) tipo Risultato<T, E>, (b) `prova/cattura`. Nel kernel, l'errore è un effetto: una funzione che può fallire dichiara `effetto [errore]` e usa `prova { } cattura e { }` e `solleva`. Il tipo `Risultato<T, E>` è il modo senza effetto. Entrambi nel kernel come concetti universali di segnalazione. Ok.

Flusso:
- `se cond { } altrimenti se cond { } altrimenti { }` serve una condizione sempre booleana (no truthiness).
- `finche cond { }`
- `per x in collezione { }`
- `per i da a a b { }`? No, minimale: solo `per ... in`, e `finche`. Range: `per i in intervallo(0, 10)`? Hmm. Serve un modo per contare. `intervallo(a, b)` è una funzione della libreria base, non kernel. Ma esempi vogliono un ciclo su range. Posso definire nella libreria predefinita del kernel `intervallo(fine)`. La libreria predefinita (prelude) fa parte del kernel? Sì, deve: altrimenti ogni programma è scomodo. Definisco un "preludio" piccolo: funzioni su Liste, Mappe, Testo. Con firma, non implementazione (o implementazione in dialetto?). Il preludio è dichiarato nel kernel con semantica descritta; l'implementazione è responsabilità del runtime del dialetto. Bene, lo specifico.

- `interrompi` (break), `continua` (continue), `ritorna expr`.

Dichiarazioni:
- `valore NOME: Tipo = expr`
- `stato NOME: Tipo = expr` (solo in contesti con effetto stato)
- `tipo Nome = tipo_espressione` (alias)
- `tipo Nome { campo: Tipo, ... }` (record)
- `tipo Nome opaco` (senza struttura, dei dialetti)
- `dato Nome = variante(Tipo, ...) | variante | ...` (somma di varianti con carico)
- `funzione ...`
- `vincolo nome: predicato`
- `intento "frase" { richiede ... garantisce ... vincoli ... }` Hmm, intento si esprime come blocco con campi.

Forma intento:
```
intento pulisci_file {
    frase "leggi un file di testo, rimuovi le righe vuote, scrivi il risultato"
    ingressi percorso: Testo
    uscite Testo
    richiede percorso non vuoto
    garantisce nessuna riga vuota nel risultato
    linguaggio: contesto          (* lasciato allo spazio quantico *)
    stile: contesto
}
```

Semplifico: l'intento è dati dichiarativi con campi, non codice. I campi: `frase`, `ingressi`, `uscite`, `richiede`, `garantisce`, `esempi`, `vincoli`. 

- `test "nome" { prepara ... asserisci ... }`
- `importa "file.why" come alias` e selettivo: `importa "file.why" come m { a, b }`? Semplice: `importa "percorso" come nome` e poi `nome.simbolo`. Più `esponi` per visibilità: `esponi valore ...` o attributo? Scegliamo: visibilità di default privata nel modulo, `esponi` davanti alla dichiarazione la rende pubblica. `esponi valore X: T = ...`.

Aspetta: "esponi" come modificatore. Ok.

Tipi composti sintassi:
- `Lista<T>`? O `[T]`? Italiano keyword: `Lista<T>`, `Mappa<K, V>`, `Insieme<T>`, `Opzionale<T>`, `Risultato<T, E>`, tupla `(T1, T2)`, funzione `(T1, T2) -> R`, flusso `Flusso<T>`? "Flusso" (stream). Ok.

Inferenza minima: 
- `valore x = 3` ammesso? Con inferenza minima sì, dal literal. Regole precise: inferenza solo per literal, chiamate di costruttore monomorfe, e `converti`. Firme di funzione: parametri SEMPRE annotati, tipo di ritorno obbligatorio. Campi di record sempre annotati. Variabili locali: annotazione opzionale se l'inizializzatore è literal o espressione con tipo ovvio. Definizione precisa: "il tipo di un binding senza annotazione è il tipo dell'espressione se questa è un literal o un costruttore (record/variante) di tipo già noto; altrimenti errore K-011 richiede annotazione."

Compatibilità:
- record: strutturale (con nome? decidere: strutturale ma il nome è un'etichetta; due record con stessi campi e tipi sono compatibili). Hmm, per determinismo meglio nominale? Il progetto: tipi minimali. Scelgo: i record `tipo Nome { }` sono nominali; le "forme anonime" come `(T1, T2)` e tuple strutturali. Compatibilità: nominale per tipi dichiarati, strutturale solo per tuple. Semplifica l'incastro? La conversione esplicita `converti`. Documento.
- Opzionale<T> e T non compatibili: serve `converti` o match. No null.
- Generici invarianti.
- Sottotipizzazione: nessuna, tranne `Nulla` bottom? Teniamo: nessuna sottotipizzazione. Uguaglianza solo tra stesso tipo.

Moduli:
- nome file = `percorso/relativo/nome.why`? Import path relativo alla radice del progetto, con `/`; senza `.why`? Es: `importa "nucleo/geometria" come geo`. Decidere: percorso senza estensione, sempre relativo alla radice progetto (radice definita dal file `whycode.toml`? No, quello è oltre). Semplice: relativo al file corrente con `./` e `../`, e radice con `//`? Hmm. Prendo modello Go-ish semplificato: ogni percorso è relativo alla radice del progetto; la radice è la cartella che contiene `whycode.mod`? Sto complicando.

Kernel: "unità = file. Il nome del modulo è il percorso del file dalla radice del progetto, senza estensione. L'import è un percorso letterale relativo alla radice." E definizione della radice: cartella più alta che contiene `radice.why`? Facciamo: il file `modulo.why-radice`? Brutto.

Alternativa: percorso relativo al file che importa (come Python/JS). `importa "./geometria" come geo`, `importa "../util/math" come m`. Questo è universale e non serve radice. Sì, scelgo relativo al file. Il nome canonico del modulo è il percorso normalizzato dalla radice (per il registro del collasso serve stabilità). La radice si definisce al livello progetto: la cartella del file principale passato al compilatore. Ok, semplice.

Versionamento della grammatica:
- `versione_grammatica = "1.0"` obbligatoria, prima riga utile.
- Major: cambi incompatibili (mai o quasi). Minor: aggiunte compatibili. Parser rifiuta major diverso (K-019), accetta minor più alto con warning? No: accetta minor <= propria, e per minor > propria errore. Regola: un parser della versione X.Y accetta file con major == X e minor <= Y. Compatibilità futura: keyword nuove solo con prefisso `@`? Le parole riservate crescono: design per riservare TUTTE le parole del lessico di controllo ora, in modo che aggiunte future non rompano identificatori. Documento la "lista di riserva estesa": alcune parole sono riservate anche se non usate (esempi: `eredita`, `astratto`, `par`). Bene.

- Dialetti: registrazione: il kernel definisce un'interfaccia di registrazione (contratto, non codice): un dialetto dichiara nome, versione, estensioni (tipi opachi, effetti, vincoli di stile, realizzatori). Il file di registro sta FUORI dal kernel directory. Live in `dialetti/`. Isolamento: il kernel non contiene mai import di dialetti; la dipendenza è dialetto -> kernel. Un dialetto non può: ridefinire keyword, cambiare semantica, nascondere errori del kernel, aggiungere concetti di prima classe fuori dalla lista aperta (effetti, tipi opachi, annotazioni prefissate). Estensioni ammesse: tipi opachi con nome, nomi di effetto con namespace, annotazioni `@dialetto.nota`, vincoli di stile, realizzatori (livello 3) e schede (livello 5). 

Annotazioni: sintassi `@nome(args)` davanti a dichiarazioni. Nel kernel esistono? Definisco che il kernel le ammette nella GRAMMATICA ma non ne definisce nessuna: `annotazione = "@", nome_qualificato, [ "(", argomenti, ")" ]`. I dialetti le definiscono. La grammatica le accetta e il kernel le ignora? O le rifiuta se non registrate? Regola: il kernel accetta sintatticamente; un parser kernel puro rifiuta annotazioni non registrate (K-020) salvo `@meta.*`. Ok.

AST canonico: per golden files. Formato JSON serializzato in modo canonico (chiavi ordinate, niente spazi variabili). Ogni nodo: `{"nodo": "nome", ...}`. Elenco nodi principali. Firme di posizione: riga, colonna, byte. Include sempre `versione_grammatica`.

Errori: formato messaggio: `K-XXX: <messaggio>. riga R, colonna C. <rimedio>`. Tabella con codice, titolo, causa, rimedio.

Golden files: cartelle `tests/golden/validi/casoNN.why` + `.ast.json`; `tests/golden/invalidi/casoNN.why` + `.errore.txt` con il codice atteso. Test del linguaggio vietato: file `tests/zero-linguaggi/linguaggi_vietati.txt` (liste tipo "python", "java", ...) MA questo file contiene nomi di linguaggi e sta in tests/, non in kernel/. Il test scansiona ricorsivamente `kernel/` (tutti i file: .md inclusi) e fallisce se trova un termine della lista (case-insensitive, word boundary). Eccezione: nessuna. Anche i commenti. La directory kernel/ non contiene mai questi token.

Aspetta: nel mio documento SPEC-01-KERNEL.md io dovrò menzionare... hmm. Se il test scansiona kernel/ e questo documento sta in docs/, non è toccato. Ma io devo scrivere la lista di parole vietate "nel test harness". Posso citare esempi di nomi di linguaggi nel documento (sezione 10)? Il vincolo "nel kernel non compare MAI il nome di un linguaggio" si riferisce ai file del kernel (cartella kernel/). Il documento docs/SPEC-01 può menzionarli per spiegare il test? Rischioso: meglio evitare del tutto di scrivere nomi di linguaggi nel documento. Posso dire "nomi di linguaggi noti" senza elencarli, e dire che la lista sta in tests/. Meglio non scrivere MAI nomi di linguaggi specifici, coerente con lo spirito. Nella sezione decisioni aperte potrei voler dire "battere Python"... no. Evito. Il documento menziona solo "linguaggio X". Perfetto, ottima disciplina.

Ma attenzione: il PROGETTO.md mio context menziona Python ecc. ma non lo copio. Ok.

Il catalogo errori deve avere ~24 voci. K-001...K-030.

Esempi progressivi: 12, ognuno con codice vero in .why. Numerati. Devo scrivere codice coerente con la grammatica che definisco. Devo stare attentissimo alla coerenza! Rileggo la grammatica mentre scrivo gli esempi.

Definisco finalmente la sintassi concreta precisa:

```why
versione_grammatica = "1.0"
modulo esempio.saluti

esponi valore SALUTO: Testo = "ciao"

funzione saluta(nome: Testo) -> Testo {
    ritorna SALUTO + ", " + nome
}

test "saluta" {
    asserisci saluta("mondo") == "ciao, mondo"
}
```

Keyword lista finale:
- Struttura: `versione_grammatica`, `modulo`, `importa`, `come`, `esponi`
- Dichiarazioni: `valore`, `stato`, `tipo`, `opaco`, `dato`, `funzione`, `vincolo`, `intento`, `test`
- Intento campi: `frase`, `ingressi`, `uscite`, `richiede`, `garantisce`, `esempi`  (hmm anche `vincoli`)
- Istruzioni: `ritorna`, `se`, `altrimenti`, `finche`, `per`, `in`, `interrompi`, `continua`, `prova`, `cattura`, `solleva`, `asserisci`, `prepara`
- Effetti: `effetto`
- Operatori parola: `e`, `o`, `non`
- Letterali: `vero`, `falso`, `nullo`
- Predecessore? `fatto` (unit value)? Il valore unit: `nullo` copre? "nullo" per unit o per assenza? Opzionale copre assenza. Unit: uso `nullo` come valore unità. Hmm ambiguità con "null". Meglio `unita`? Parola più chiara: `vuoto`? Uso `nullo` per il valore unità di tipo `Nulla`. E l'assenza è `Opzionale` con `alcuno(v)/nessuno()`. Ok. Costruttori opzionale: `alcuno(x)` e `nessuno()`. Sono funzioni del preludio.
- `converti(expr, Tipo)` funzione builtin del kernel.

Grammatica EBNF numerata. Scriviamola. Uso minuscolo regole, MAIUSCOLO token. `NUOVARIGA` come token emesso dal lessico solo a profondità zero di parentesi (()[]{}). Punto: il tokenizzatore deve gestire questo. Documento la regola lessicale L-1.

Regole (numerazione R01...):

R01 file = versione, { dichiarazione } ;
R02 versione = "versione_grammatica", "=", ( TESTOLET | TESTORIGA ), NUOVARIGA ;
   semplifico: "versione_grammatica" "=" testolett
R03 dichiarazione = [ annotazione ], [ esponi ], corpo_dichiarazione ;
R04 corpo_dichiarazione = dichiarazione_modulo | dichiarazione_import | dichiarazione_valore | dichiarazione_stato | dichiarazione_tipo | dichiarazione_dato | dichiarazione_funzione | dichiarazione_vincolo | dichiarazione_intento | dichiarazione_test ;
R05 dichiarazione_modulo = "modulo", nome_qualificato, NUOVARIGA? Terminatore: faccio che NUOVARIGA sia stile libero (zero o più) tra dichiarazioni: uso regola `separatore = NUOVARIGA | ";"`, come detto. Nei produzione includo i separatori esplicitamente? Meglio: definisco che NUOVARIGA e `;` sono ignorabili liberamente TRA dichiarazioni e istruzioni (il parser li salta), e dentro un blocco servono SOLO come separatori tra istruzioni dove necessario? Questo complica.

Decisione netta: `;` NON esiste? Troppo impattante? No: "fine riga significativa a profondità zero" stile Go. Ma con Go le graffe: `if x {` la graffa resta stessa riga. Per non impazzire: regola di auto-inserimento del separatore: una NUOVARIGA diventa token separatore solo se l'ultimo token della riga può chiudere un'istruzione e la riga non finisce con un operatore, virgola, o graffa aperta. Beh, questo è il classico ASI, fonte di bug. 

Alternativa più pulita e universale per un linguaggio di macchine: `;` obbligatorio come separatore di dichiarazione/istruzione. Semplice, senza ambiguità, facile da implementare, "stile leggero" resta nella formattazione. Rhombus e Rust usano questo. Scelgo: separatore `;` obbligatorio. MA lo chiamo "terminatore facoltativo alla fine di un blocco": semplifico: obbligatorio, eccetto dopo `}` di blocco dove è facoltativo. Regola: `separatore = ";"`; dopo un blocco `}` il `;` è facoltativo (stile Rust). Ok.

Quindi:
R05 separatore = ";" ;
R06 separatore_facoltativo = [ ";" ] ; (dopo "}" di blocco)

e file = versione, { dichiarazione, separatore }? Con facoltativo dopo blocchi diventa: { dichiarazione, [ ";" ] } — no! Non può essere facoltativo sempre, altrimenti `a = 1 b = 2` ambiguo? Non è ambiguo per un parser LR: `valore a = 1\nvalore b = 2` senza `;`... il parser vedrebbe `1 valore` errore. Con `[;]` facoltativo tra dichiarazioni, il parser accetta anche senza; ma allora a che serve? Il punto è: non serve NEWLINE nel lessico, `;` separa. La facoltatività dopo `}` è per comodità visiva. Ma implementativamente `{ D [;] }` è semplicissimo: prova a consumare `;` se c'è. Il rischio: `valore a = 1 valore b = 2` verrebbe... no, l'inizializzatore `1` seguito da `valore` = errore sintattico, giusto. Ok: `;` obbligatorio tra dichiarazioni/istruzioni semplici, facoltativo subito dopo `}` di chiusura blocco. La regola semplice: `[ ";" ]` ovunque, e il parser va bene lo stesso (un `;` extra doppio si può accettare o no; definisco: `;` vuoto extra NON ammesso, K-001). Per essere precisi: dichiarazione seguita da `;` obbligatorio a meno che la dichiarazione termini con `}`. Definisco nel testo, e nella EBNF: uso `fine = ";"` e nel file `{ dichiarazione, fine }`, precisando in prosa che dopo `}` finale di una dichiarazione il `;` è facoltativo. Semplice da capire.

Hmm, però poi `prova { } cattura e { }` è un'istruzione... le istruzioni dentro blocchi seguono la stessa regola.

Bene. Ora lessico:

R10 commento = "#", { carattere_qualsiasi_tranne_fine_riga } | "(*", { ... }, "*)".
R11 nome = lettera_o_trattino_basso, { lettera | cifra | "_" }.
  Lettere: latine a-z A-Z PIU' unicode? Per "ogni lingua": identificatori Unicode ammessi (lettere di qualunque alfabeto). Definisco classi: LETTERA_UNICODE = tutte le lettere per categoria Unicode L*, PIU' `_`. Cifre: Nd. Semplice e universale.
R12 nome_qualificato = nome, { ".", nome }.
R13 keyword = elenco (tabella). Libreria? No.

Valori letterali:
- interi: `0`, `42`, `1_000`? separatori underscore: sì, leggibilità. `NUMERO_INTERO = cifra, { cifra | "_" }` con regola che `_` non inizio/fine e non doppio? Semplifico: `{ cifra }` gruppi separati da singolo `_`. Alternative: senza underscore, minimalismo. Faccio con underscore ammesso con regole (consecutivi no, finale no).
- decimali: `3.14`, `1e9`, `2.5e-3`.
- testo: `"..."` con escape `\n \t \\ \" \u{...}`. Multiline `"""..."""`? Utile ma opzionale: sì, ammetto `TESTORIGA = '"""', ...` per esempi e intenti lunghi. 
- booleani: vero/falso. Unit: nullo.
- liste: `[1, 2, 3]`, mappe: `{ "a": 1 }`? Conflitto con blocchi! `{` usato per blocchi. Mappa letterale ambigua in posizione di espressione: `valore m = { "a": 1 }` — il parser sa che dopo `=` arriva espressione, quindi `{` = mappa. In posizione di dichiarazione `tipo P {` = blocco. Ambiguità gestibile con parser contestuale, ma meglio evitare: mappe con sintassi `mappa { "a": 1 }`? Brutto. Alternativa: la mappa si costruisce con funzione `mappa(...)`? Faccio: literal mappa = `{ chiave: valore, ... }` ammesso SOLO in posizione di espressione (il parser lo distingue contestualmente, è una LL context). Va bene, documento. Insieme literal? `insieme { }`... no, per insiemi uso lista + `insieme([...])` del preludio. Mappe letterali sì, perché comuni. Ok.
- tupla: `(a, b)` MA `(a)` = raggruppamento. Tupla di 1 elemento: non esiste, usa il valore. Tupla vuota `()` = unit? `()` è il valore unità, tipo Nulla. Ma anche `nullo`? Ridondante. Decisione: il valore unità si scrive `()`? O `nullo`? Keyword `nullo` più descrittiva. Tolgo `()` come valore; `()` solo in tipi funzione? Per le firme: `funzione f() -> Nulla`. Chiamata `f()`. Ok. E tuple: `(a, b)` due o più elementi. Ambiguità con raggruppamento: in posizione di espressione `(a, b)` è tupla, `(a)` è raggruppamento. Fine.
- costruzione record: `Nome { campo: valore, ... }` — di nuovo conflitto contestuale `Punto { x: 1, y: 2 }`. In espressione, dopo un nome che è un tipo noto, `{` può iniziare costruzione record. Ma `se x { }`... il parser deve sapere che `se` aspetta condizione che termina prima di `{`. Con LL(1) e lookahead: `se` parsing espressione fino a `{`. Il problema classico `f(x) {` ... Ambiguità `x {` (costruzione record) vs `x` condizione e `{` blocco? In `se x { ... }`, il parser di `se` legge espressione; quando vede `x` e poi `{`, deve decidere se `{` è parte dell'espressione (record costruzione). Soluzione: costruzione record richiede `Nome { campo: ...` con i due punti; il parser può fare lookahead su `Nome { nome :`. Comunque, per pulizia definitiva: uso prefisso obbligatorio per record: `Nuovo Punto { x: 1 }`? Introduco keyword `nuovo`: `nuovo Punto { x: 1, y: 2 }`. Elimina ogni ambiguità. E le varianti dato: `ok(3)` sono chiamate normali. Sì! `nuovo` keyword. Bella decisione, la documento. Aggiorno keyword: + `nuovo`.

Tuple comunque con parentesi, ok.

Espressioni e precedenza operatori:
Livelli (alta precedenza prima):
1. primario: literal, nome, `(expr)`, `(expr, expr...)` tupla, `[...]` lista, `{...}` mappa, `nuovo Tipo {...}`, accesso `.campo`, `.metodo(...)`? metodi: no, solo campi e chiamate `f(args)`. Chiamata postfissa `expr(args)` e index `expr[expr]`.
2. unario: `-`, `non`, `!`? solo `-` e `non`.
3. potenza `^` (destra associativa)
4. `*`, `/`, `%`
5. `+`, `-`
6. confronti: `<`, `<=`, `>`, `>=`
7. uguaglianza: `==`, `!=`
8. `e`
9. `o`
10. `??`? no.
Condizionale: niente operatore ternario? `se` è statement. Espressione condizionale utile: `se c allora a altrimenti b`? Per minimalismo: niente ternario, si usa una funzione o blocco. Hmm, ma negli esempi serve. Ammetto espressione `se ... allora ... altrimenti ...`? Aggiunge complessità. Decisione: NO ternario nel kernel, si usa funzione o blocco `se`. Minimale. Ok.

Assegnazione: `posto = expr`? No: `=` per assegnazione di stato. Statement: `assegnazione = nome, "=", espressione ;` (solo a `stato` dichiarati). Documento.

Concatenazione testi: `+`. Uguaglianza strutturale: `==` su record/tuple/liste = struttura ricorsiva. Definito nel kernel.

Pipe di errore? No.

`prova { } cattura e { }` statement. `solleva expr` dove expr: Errore (tipo opaco? no, tipo preludio `Errore` con campo `messaggio: Testo`). Il kernel definisce il tipo `Errore` di base? Sì, nel preludio: `dato Errore`? I dialetti mappano gli errori nativi. Ok, preludio.

Vincoli sintassi: `vincolo nome: predicato;` dove predicato è espressione Booleana su valori e funzioni. Vincoli possono essere su: funzione (quantificatori `per_ogni`?), tipi (`per_ogni x: Tipo: pred`). Quantificatori come parole: `per_ogni`. Aggiungo alla lista: `per_ogni`, `esiste`. Sintassi: `vincolo nomes: per_ogni a: Numero, b: Numero: somma(a,b) == somma(b,a);` I vincoli sono dichiarativi: il kernel ne definisce l'AST e la semantica di verifica (livello di verifica: esecuzione su campioni o prova non richiesta nel kernel; il kernel richiede solo che siano ben tipati e valutabili). Ok.

Intendi:
```
intento pulisci_file {
    frase "leggi un file di testo, togli le righe vuote, scrivi il risultato";
    ingressi percorso: Testo;
    uscite: Testo;
    richiede percorso != "";
    garantisce nessuna_riga_vuota(risultato);
    vincoli: stile = "come il contesto";  -> hmm campo aperto
    esempi { ... }
}
```
Semplifico i campi intento: `frase`, `ingressi`, `uscite`, `richiede`, `garantisce`, `esempi`. I vincoli di linguaggio/stile sono aggiunti dai livelli 2-3, non kernel. Ma il campo `vincoli` è utile: lista di vincoli nominati riferiti. Faccio: i campi `richiede` e `garantisce` contengono predicati; gli esempi contengono coppie ingresso/uscita. Non `vincoli` (i vincoli sono già first-class). Ok.

Sintassi esempi:
```
esempi {
    caso(ingresso = "a\n\nb", atteso = "a\nb")
}
```
Uso `caso(ingresso..., atteso...)`. Introduco keyword `caso`. Ok lista cresce: `caso`.

Test:
```
test "nome" {
    prepara x = calcola();
    asserisci x == 3;
}
```
`prepara` = binding locale senza tipo (inferenza literal). O semplicemente uso `valore` dentro test? `valore` è dichiarazione; dentro un blocco ammessa? Sì, le dichiarazioni nel kernel sono ammesse in qualunque blocco (valore/stato locali). Allora non serve `prepara`! Dentro test: `valore r = saluta("mondo"); asserisci r == ...`. Meno keyword, meglio. Togli `prepara`. E nei blocchi funzione `valore` locale ok.

Allora keyword finali:
versione_grammatica, modulo, importa, come, esponi, valore, stato, tipo, opaco, dato, funzione, ritorna, se, altrimenti, finche, per, in, interrompi, continua, prova, cattura, solleva, vincolo, intento, test, asserisci, effetto, vero, falso, nullo, nuovo, e, o, non, per_ogni, esiste, frase, ingressi, uscite, richiede, garantisce, esempi, caso, Nulla? 

Tipo `Nulla` è un tipo predefinito, maiuscolo come tutti i tipi: i tipi del preludio sono nomi (Nulla, Booleano, Numero, Testo, Byte, Lista, Mappa, Insieme, Opzionale, Risultato, Errore, Flusso?). Keyword o no? Sono identificatori riservati del preludio (riservati ma non keyword; anche se il kernel li riserva). Uso distinzione: "nomi riservati del preludio". `Nulla` tipo del valore `nullo`.

Firma funzione con effetti:
```
funzione leggi_file(percorso: Testo) -> Risultato<Testo, Errore> effetto [io]
```
ordine: `-> Tipo effetto [lista]`. Liste effetto: `effetto [io, stato]`.

Dato:
```
dato Esito = riuscito(Testo) | fallito(Errore);
```
varianti con carico. Uso costruzione `riuscito("ok")`.

Preludio da definire nella spec (tabella): funzioni e tipi del preludio. Devo elencare: 
- Tipi: Nulla, Booleano, Numero, Testo, Byte, Lista<T>, Mappa<K,V>, Insieme<T>, Opzionale<T>, Risultato<T,E>, Errore, Flusso<T>? (Flusso è per streaming: lo lascio come tipo opaco del preludio? Meglio escluderlo dal kernel, i dialetti lo aggiungono.)
- Funzioni: lunghezza, aggiungi, primo, ultimo, map/`trasforma`, `filtra`, `piega` (fold), `intervallo`, testo: `unisci`, `dividi`, `contiene`, `sostituisci`; numeri: `min`, `max`, `assoluto`, `arrotonda`; I/O: `leggi_testo`, `scrivi_testo`; opzionali: `alcuno`, `nessuno`, `e_presente`, `valore_o`? Hmm nomi in italiano. Devo essere preciso ma il preludio può essere descritto a livello di elenco con firme principali e rimandare dettagli a SPEC successiva? Il compito dice: un altro agente può implementare il kernel con solo questo documento. Il preludio completo con firme è lungo. Faccio una tabella con firme dei principali (15-20 funzioni), dicendo che l'insieme minimo obbligatorio è quello e che i dialetti possono aggiungere. Ok.

Preludio ordine alfabetico tabella.

AST canonico: definisco elenco tipi nodo (30 nodi) con campi. Json con chiavi: `n`, `riga`, `col`, `figli`... Formato preciso: 
```json
{"nodo":"File","versione":"1.0","modulo":"a.b","dichiarazioni":[...]}
```
Serializzazione: JSON, chiavi in ordine alfabetico? Meglio ordine canonico esplicito per tipologia di nodo (l'ordine dei campi lo fisso io per ciascun nodo). Niente spazi extra, indentazione 2 spazi consentita? Per golden: formattazione canonica unica (compatto, separatori standard). Definisco: JSON con indentazione di 2 spazi, nuova riga finale, UTF-8, ordine campi = ordine di elenco nella spec. Le posizioni `r` e `c` (riga 1-based, colonna 1-based su caratteri, non byte; posizione su carattere Unicode, non byte). Bene.

Ora scrivo tutti i 12 esempi con codice .why VALIDO secondo la mia grammatica. Li scrivo con cura.

Esempio 1: valore e tipo primitivo
```
versione_grammatica = "1.0";
```
Hmm: la versione termina con `;`? La definisco come direttiva di intestazione SENZA `;`. Scegliamo: la riga versione è `versione_grammatica = "1.0";` con `;`? Uniformità dice `;`. Ma è una meta-direttiva. Faccio: è una dichiarazione come le altre e vuole il `;`? La tratto nella EBNF come `dichiarazione_versione` che appartiene alla lista dichiarazioni, obbligatoria come prima. Oppure senza `;`. Decido: CON `;`, uniforme, semplice: `versione_grammatica = "1.0";`. 

Esempio 1:
```why
versione_grammatica = "1.0";
modulo esempi.uno;

valore ANNIVERSARIO: Numero = 17;
valore NOME: Testo = "WhyCode";
valore ATTIVO: Booleano = vero;
```

Esempio 2: record:
```why
versione_grammatica = "1.0";
modulo esempi.due;

tipo Punto { x: Numero, y: Numero };

valore ORIGINE: Punto = nuovo Punto { x: 0, y: 0 };
```

Esempio 3: funzione pura:
```why
versione_grammatica = "1.0";
modulo esempi.tre;

funzione doppio(n: Numero) -> Numero {
    ritorna n * 2;
}
```

Esempio 4: se/altrimenti + espressioni, valore locale:
```why
funzione grado(n: Numero) -> Testo {
    se n < 0 {
        ritorna "negativo";
    } altrimenti se n == 0 {
        ritorna "zero";
    } altrimenti {
        ritorna "positivo";
    }
}
```

Esempio 5: per/finche:
```why
funzione somma_fino(n: Numero) -> Numero {
    stato totale: Numero = 0;
    per i in intervallo(1, n + 1) effetto [stato] {
        totale = totale + i;
    }
    ritorna totale;
}
```
Hmm: il blocco `per` che muta stato: il corpo usa assegnazione a `totale`, che è `stato` → richiede effetto stato nel contesto funzione. Come si dichiara? La FIRMA dichiara `effetto [stato]`:
```why
funzione somma_fino(n: Numero) -> Numero effetto [stato] {
```
E l'uso di `stato` locale deve riflettersi nella firma? Sì: regola "una funzione che usa `stato` o assegna, dichiara effetto [stato]" altrimenti K-012/K-013. Questo rende `somma_fino` con effetto, che è strano per una funzione che dovrebbe essere pura matematicamente (lo stato è locale, non osservabile). Distinzione: stato LOCALE vs stato ESTERNO. Stati locali a una funzione sono invisibili fuori: non contano come effetto osservabile. Regola: `stato` locale (dichiarato e usato solo entro la funzione, mai catturato da closure) non richiede dichiarazione di effetto. Effetto `stato` serve per stato condiviso: livello modulo o catturato in closure. Questo è più sensato (come è nella realtà: la mutazione locale non è un effetto). 

Quindi: mutazione di stato locale ok senza effetto. `stato` a livello modulo + assegnazioni = effetto `stato` richiesto nel contesto chiamante.

Esempio 5 semplificato:
```why
funzione somma_fino(n: Numero) -> Numero {
    stato totale: Numero = 0;
    per i in intervallo(1, n + 1) {
        totale = totale + i;
    }
    ritorna totale;
}
```
Ok! E `intervallo(a, b)` = numeri da a (incluso) a b (escluso)? Definisco semantica esatta nel preludio: `intervallo(inizio, fine)` produce lista/sequenza di Numeri interi da inizio incluso a fine escluso. Se fine <= inizio, vuoto. Solo interi (errori K se non interi? a runtime errore del preludio). Ok.

Esempio 6: effetto io:
```why
funzione salva(percorso: Testo, contenuto: Testo) effetto [io] {
    scrivi_testo(percorso, contenuto);
}
```
Effetto senza tipo di ritorno: se manca `-> T`, il ritorno è Nulla implicitamente? Meglio: obbligatorio dichiarare `-> Nulla`? Più esplicito: `-> Nulla` obbligatorio? "Sintassi: funzione nome(par) -> T [effetto [...]]". Obbligo `->`. Ma per funzioni che non ritornano nulla è verbose... per principio di esplicitezza: obbligatorio SEMPRE. Deciso: `-> Nulla` obbligatorio. Aggiorno esempi.

Esimo 6:
```why
funzione salva(percorso: Testo, contenuto: Testo) -> Nulla effetto [io] {
    scrivi_testo(percorso, contenuto);
}
```

Esempio 7: errore con Risultato:
```why
funzione dividi(a: Numero, b: Numero) -> Risultato<Numero, Errore> {
    se b == 0 {
        ritorna fallito(nuovo Errore { messaggio: "divisione per zero" });
    }
    ritorna riuscito(a / b);
}
```
Qui uso costruttori `riuscito`/`fallito` del preludio Risultato. E `Errore` come tipo record preludio. Costruzione `nuovo Errore { messaggio: ... }` ok se Errore è record. Bene.

Esempio 8: vincolo:
```why
funzione somma(a: Numero, b: Numero) -> Numero {
    ritorna a + b;
}

vincolo somma_commutativa: per_ogni a: Numero, b: Numero: somma(a, b) == somma(b, a);
```
Sintassi vincolo: `vincolo NOME: predicato;` dove predicato può iniziare con quantificatore `per_ogni ...:`. Ok.

Esempio 9: test:
```why
test "somma e commutativa sui casi di base" {
    asserisci somma(2, 3) == somma(3, 2);
    asserisci somma(0, 0) == 0;
}
```

Esempio 10: intento:
```why
intento pulisci {
    frase "leggi un file, rimuovi righe vuote, scrivi il risultato";
    ingressi percorso: Testo;
    uscite: Testo;
    richiede percorso != "";
    garantisce non_contiene(risultato, "\n\n");
    esempi {
        caso(ingresso = "a,\n\nb", atteso = "a,\nb");
    }
}
```
Hmm `esempi` con `caso(...)`: campi con nome. Il caso ha nomi arbitrari? `caso(ingresso = ..., atteso = ...)`: dentro `caso` coppie nome = valore. Ammesso come sintassi speciale dei campi intento. Ok, lo documento come "le parentesi di caso contengono coppie nome = espressione".

Ma attenzione `garantisce non_contiene(risultato, ...)`: `risultato` è nome magico? Meglio: nel campo `garantisce`, il valore dell'uscita si chiama `uscita`. Uso `uscita` come nome riservato CONTESTUALE del campo garantisce. Documento: dentro `garantisce` il nome `uscita` indica il valore in uscita. E dentro `richiede`, `ingressi` sono disponibili per nome. Ok.

Esempio 11: moduli e import. Due file:
`esempi/geometria.why`:
```why
versione_grammatica = "1.0";
modulo esempi.geometria;

tipo Punto { x: Numero, y: Numero };

esponi funzione distanza(a: Punto, b: Punto) -> Numero {
    valore dx: Numero = a.x - b.x;
    valore dy: Numero = a.y - b.y;
    ritorna radice(dx * dx + dy * dy);
}
```
`radice` nel preludio. Ok.

`esempi/main.why`:
```why
versione_grammatica = "1.0";
modulo esempi.principale;

importa "./geometria" come geo;

valore A: geo.Punto = nuovo geo.Punto { x: 0, y: 0 };
valore B: geo.Punto = nuovo geo.Punto { x: 3, y: 4 };

test "distanza 3-4-5" {
    asserisci geo.distanza(A, B) == 5;
}
```
Import con `./` esplicito? Deciso prima: relativo al file. `importa "./geometria" come geo;`. Ok. Accesso tipo qualificato `geo.Punto` nelle annotazioni di tipo: i tipi importati si qualificano? Onestamente è più pulito permettere `importa ... come geo` e usare `geo.Punto`, `geo.distanza`. Sì.

Esempio 12: mini progetto completo che mette tutto insieme: intento + vincoli + test + modulo + effetti + errore. Un file `esempi/pulizia.why`:

```why
versione_grammatica = "1.0";
modulo esempi.pulizia;

importa "./testo" come testo;

intento pulisci_file {
    frase "leggere un file di testo, rimuovere le righe vuote, riscrivere il file";
    ingressi percorso: Testo;
    uscite: Risultato<Nulla, Errore>;
    richiede percorso != "";
    garantisce vero;   (* hmm, garantire cosa? *)
    esempi {
        caso(ingresso = "/tmp/a", atteso = riuscito(nullo));
    }
}
```
Garantisce: `se riuscito allora il file non contiene righe vuote`. Meglio espresso: `garantisce: con(oscura...` troppo. Semplifico l'esempio 12: funzione che compone tutto:

```why
funzione pulisci(percorso: Testo) -> Risultato<Nulla, Errore> effetto [io] {
    prova {
        valore contenuto: Testo = leggi_testo(percorso);
        valore righe: Lista<Testo> = dividi(contenuto, "\n");
        valore tenute: Lista<Testo> = filtra(righe, non_vuota);
        scrivi_testo(percorso, unisci(tenute, "\n"));
        ritorna riuscito(nullo);
    } cattura e: Errore {
        ritorna fallito(e);
    }
}
```
`non_vuota` funzione definita sopra: `funzione non_vuota(r: Testo) -> Booleano { ritorna lunghezza(r) > 0; }`. `prova/cattura`: le funzioni io sollevano se falliscono? Definisco: le funzioni del preludio `leggi_testo`/`scrivi_testo` hanno `effetto [io, errore]` e su fallimento sollevano un `Errore`. `prova { } cattura e: Errore { }` cattura. Ok, coerente.

Test completo:
```why
test "pulisci rimuove le righe vuote" {
    (* preparazione: scrive un file temporaneo, esegue, controlla *)
    scrivi_testo("esempi/prova.tmp", "a\n\nb\n");
    valore esito: Risultato<Nulla, Errore> = pulisci("esempi/prova.tmp");
    asserisci riuscito_o(esito);
    asserisci leggi_testo("esempi/prova.tmp") == "a\nb\n";
}
```
`riuscito_o` -> meglio `ha_riuscito(esito)` nel preludio. E il test usa effetto io: i test possono avere effetti. Ok.

Bene, gli esempi ci sono. Ora per ogni esempio nella spec metto commento e spiegazione breve. Uso commenti `(* ... *)` o `#`. Nei file .why uso `#` line comments.

Nei blocchi di codice markdown devo stare attento che la EBNF con `{ }` non venga interpretata: uso code fences.

Regola: nel testo del documento non uso mai trattini lunghi. Attento anche a "piu'" (oksenza accento? Uso accenti: italiano corretto con à è ì ò ù). Il CLAUDE.md di Whyed scrive senza accenti ("e'"), ma la regola del compito dice "italiano semplice, frasi corte, niente trattini lunghi". Non vieta gli accenti. Uso accenti corretti per qualità: "è", "più". Il PROGETTO.md usa "e'"... per continuità di stile potrei usare "e'". Ma un documento formale con accenti veri è più pulito. Hmm, il PROGETTO.md scritto da lui usa e' senza accento per dislessia? Uso accenti corretti: è più leggibile. Ok.

Evito anche l'em dash e en dash. Uso due punti, virgole, parentesi.

Ora il conteggio righe: minimo 400. Punto a 650+.

Struttura del file:

```
# SPEC-01 — Kernel di WhyCode

| Campo | Valore |
|---|---|
| Documento | SPEC-01 |
| Oggetto | Livello 0, Kernel |
| Versione | 1.0.0 |
| Data | 17/10/2026 |
| Stato | Proposta per approvazione |
| Dipende da | PROGETTO.md |
| Regola d'oro | ... |

Indice? Sì, breve.

## 1. Scopo del kernel e posto nell'architettura
...

## 2. Grammatica formale completa in EBNF
### 2.1 Notazione
### 2.2 Meta-
### 2.3 Lessico (R01-Rxx)
### 2.4 Sintassi (Rxx-)
Tabelle keyword.
Regole numerate R01...R75 circa.

## 3. I nove concetti universali
Per ognuno: sintassi, semantica, esempi, errori tipici. Nove sottosezioni con tabelle.

## 4. Sistema di tipi
## 5. Unità e moduli
## 6. Dodici esempi progressivi
## 7. Catalogo errori
## 8. Regole di estensione e dialetti
## 9. Formato del file .why
## 10. Test del kernel
## 11. Decisioni aperte e alternative scartate
```

Numerazione regole EBNF: metto R01-R90. Devo scrivere tutte le regole per: commenti, identificatori, valori letterali, espressioni, operatori, dichiarazioni, blocchi, moduli. Facciamolo in modo completo.

LESSICO:
- R01: file_testuale = { carattere }  (definizione intuitiva)
- R02: commento_riga = "#", { carattere_eccetto_fine_riga }
- R03: commento_blocco = "(*", { carattere } -, "*)", con nota non annidabile? Annidabile: sì farlo annidabile è più sicuro: "(* ... (* ... *) ... *)" . Definisco annidabile. Semplice da implementare ricorsivamente.
- R04: spazio = " " | "\t" | "\r" | "\n"  ... ma newline è significativo? NO: ho deciso `;` come separatore, newline è spazio bianco puro! Ottimo: il lessico è semplice, no ASI. Newline non è token. 
- R05: nome = lettera, { lettera | cifra | "_" } dove lettera = LETTERA_UNICODE | "_", cifra = CIFRA_UNICODE.
- R06: numero_intero = cifra, { [ "_" ], cifra } — preciso: gruppi di cifre separati da singolo underscore.
- R07: numero_decimale = parte_intera, ".", cifre, [ esponente ] | parte_intera, esponente
- R08: esponente = ("e"|"E"), [ "+"|"-" ], cifre.
- R09: testo = '"', { carattere_testo | escape }, '"'
- R10: carattere_testo = qualsiasi carattere eccetto '"' '\\' e controllo non stampabile (a capo no! single-line)
- R11: escape = "\\", ("n"|"t"|"r"|"\\"|'"'|"0"|"u{", cifre_esadecimali, "}")
- R12: testo_grezzo = '"""', ... '"""' multilinea, senza escape, conserva tutto tranne la sequenza di chiusura.
- R13: booleano = "vero" | "falso"
- R14: unita = "nullo"
- R15: operatore (elenco terminali)
- R16: delimitatore (elenco)

SINTASSI:
- R20: file = versione, { dichiarazione }, EOF
- R21: versione = "versione_grammatica", "=", testo, ";"
- R22: separatore = ";"
- R23: dichiarazione = { annotazione }, [ esponi ], (dich_modulo | dich_import | dich_valore | dich_stato | dich_tipo | dich_record | dich_opaco | dich_dato | dich_funzione | dich_vincolo | dich_intento | dich_test), fine_dichiarazione
  fine_dichiarazione: `;` obbligatorio, FACOLTATIVO se la dichiarazione termina con "}". Scrivo due alternative o lo dico in prosa. EBNF: uso `terminatore_facoltativo` definita come `[ ";" ]` e nel corpo delle dichiarazioni che finiscono con blocco uso direttamente l'assenza, e aggiungo la regola generale in prosa: "il `;` dopo la graffa di chiusura di una dichiarazione è ammesso e ignorato". Più semplice: definisco R22 `([";"])` e ogni produzione di dichiarazione NON include `;` ma il file = versione, { dichiarazione, [ ";"] }? Uff. Definizione praticabile: file = versione, { dichiarazione, fini }. dichiarazione include già il `;` nel caso semplice; dopo blocchi il `;` è facoltativo. Nella EBNF uso una regola `fine = ";"` e in ciascuna produzione con blocco finale scrivo `[ fine ]`. Le produzioni senza blocco scrivono `fine`. Chiaro e implementabile. 

- R24: annotazione = "@", nome_qualificato, [ "(", [ argomenti_annotazione ], ")" ]
- R25: dich_modulo = "modulo", nome_qualificato, fine
- R26: dich_import = "importa", testo, "come", nome, fine
- R27: dich_valore = "valore", nome, [ ":", tipo ], "=", espressione, fine
- R28: dich_stato = "stato", nome, [ ":", tipo ], "=", espressione, fine
- R29: dich_tipo = "tipo", NomeTipo, "=", tipo, fine   (alias)
- R30: dich_record = "tipo", NomeTipo, "{", [ elenco_campi ], "}", [ fine ]
- R31: elenco_campi = campo, { ",", campo }, [ "," ]
- R32: campo = nome, ":", tipo
- R33: dich_opaco = "tipo", NomeTipo, "opaco", [ "(", argomenti opzionali ),], fine. Semplice: "tipo" NomeTipo "opaco" fine. Con parametri generici? `tipo Maniglia opaco` senza generici. I generici degli opachi: `tipo Contesto<T> opaco`? Minimale no, opaco semplice. Ok.
- R34: dich_dato = "dato", NomeTipo, [ parametri_tipo ], "=", variante, { "|", variante }, fine
- R35: variante = nome, [ "(", [ tipi ], ")" ]
- R36: parametri_tipo = "<", nome, {",", nome}, ">"
- R37: dich_funzione = "funzione", nome, "(", [ parametri ], ")", "->", tipo, [ blocco_effetto ], blocco_funzione, [fine]
- R38: parametri = parametro, { ",", parametro }, [","]
- R39: parametro = nome, ":", tipo
- R40: blocco_effetto = "effetto", "[", elenco_effetti, "]"  (almeno uno)
- R41: effetto = nome_qualificato
- R42: blocco_funzione = "{", { istruzione }, "}"
- R43: dich_vincolo = "vincolo", nome, ":", predicato, fine
- R44: predicato = [ quantificatori ], espressione_booleana
- R45: quantificatori = quantificatore, { ",", quantificatore }, ":"
- R46: quantificatore = ("per_ogni" | "esiste"), nome, { ",", nome }, ":", tipo
- R47: dich_intento = "intento", nome, "{", { campo_intento }, "}", [fine]
- R48: campo_intento = ("frase", testo | "ingressi", ingressi | "uscite", ":", tipo | "richiede", predicato | "garantisce", predicato | "esempi", blocco_esempi), fine
- R49: ingressi = ingresso, {",", ingresso}
- R50: ingresso = nome, ":", tipo
- R51: blocco_esempi = "{", { caso }, "}"
- R52: caso = "caso", "(", coppia_caso, {",", coppia_caso}, ")", fine
- R53: coppia_caso = nome, "=", espressione
- R54: dich_test = "test", testo, blocco, [fine]

Istruzioni:
- R60: istruzione = dichiarazione_locale | assegnazione | istruzione_ritorno | istruzione_se | istruzione_finche | istruzione_per | istruzione_interrompi | istruzione_continua | istruzione_prova | istruzione_solleva | istruzione_asserisci | espressione_istruzione
- R61: dichiarazione_locale = (dich_valore | dich_stato | dich_tipo | dich_record | dich_opaco | dich_dato | dich_funzione | dich_vincolo), fine
  (funzioni locali? ammesse: sì, "funzione dentro funzione" = closure se cattura. Semplice dichiararlo. Lo ammetto.)
- R62: assegnazione = nome, "=", espressione, fine   (solo nome semplice? o percorso p.x = v? Mutazione di campi: serve? Per il kernel: solo stato di primo livello e campi di stato: ammetto `posto = espressione` dove posto = nome { "." nome } | nome "[" espr "]"... complichiamoci poco: `posto = nome, { ".", nome | "[", espressione, "]" }`. Ok.)
- R63: istruzione_ritorno = "ritorna", [ espressione ], fine
- R64: istruzione_se = "se", espressione, blocco, { "altrimenti se" implicit: "altrimenti", "se" .. } Via EBNF: istruzione_se = "se", espressione, blocco, [ "altrimenti", ( istruzione_se | blocco ) ] , [fine];
- R65: istruzione_finche = "finche", espressione, blocco, [fine]
- R66: istruzione_per = "per", nome, "in", espressione, blocco, [fine]
- R67: istruzione_interrompi = "interrompi", fine
- R68: istruzione_continua = "continua", fine
- R69: istruzione_prova = "prova", blocco, "cattura", nome, ":", tipo, blocco, [fine]
- R70: istruzione_solleva = "solleva", espressione, fine
- R71: istruzione_asserisci = "asserisci", espressione, [ ",", testo ]?, fine. Semplice: "asserisci" espressione fine.
- R72: espressione_istruzione = espressione, fine

Espressioni (precedenza crescente):
- R80: espressione = espressione_o
- R81: espressione_o = espressione_e, { "o", espressione_e }
- R82: espressione_e = espressione_uguaglianza, { "e", espressione_uguaglianza }
- R83: espressione_uguaglianza = espressione_confronto, { ("==" | "!="), espressione_confronto }
- R84: espressione_confronto = espressione_additiva, { ("<" | "<=" | ">" | ">="), espressione_additiva }
- R85: espressione_additiva = espressione_moltiplicativa, { ("+" | "-"), espressione_moltiplicativa }
- R86: espressione_moltiplicativa = espressione_potenza, { ("*" | "/" | "%"), espressione_potenza }
- R87: espressione_potenza = espressione_unaria, [ "^", espressione_potenza ]  (destra)
- R88: espressione_unaria = [ "-" | "non" ], espressione_postfissa
- R89: espressione_postfissa = primario, { chiamata | accesso_campo | indicizzazione }
- R90: chiamata = "(", [ argomenti ], ")"
- R91: accesso_campo = ".", nome
- R92: indicizzazione = "[", espressione, "]"
- R93: primario = valore_letterale | nome_qualificato | "(", espressione, ")" | tupla | lista | mappa | costruzione_record | conversione? `converti(e, Tipo)` è chiamata normale a funzione builtin: no regola speciale.
- R94: tupla = "(", espressione, ",", espressione, { ",", espressione }, [ "," ], ")"
- R95: lista = "[", [ elenco_espressioni ], "]"
- R96: mappa = "{", [ coppie_mappa ], "}"
- R97: coppie_mappa = coppia_mappa, { ",", coppia_mappa }, [","]
- R98: coppia_mappa = espressione, ":", espressione
- R99: costruzione_record = "nuovo", nome_qualificato, [ argomenti_tipo ], "{", elenco_campi_record, "}"
- R100: elenco_campi_record = campo_record, {",", campo_record}, [","]
- R101: campo_record = nome, ":", espressione
- R102: argomenti_tipo = "<", tipo, {",",tipo}, ">"
- R103: argomenti = espressione, {",", espressione}, [","]
- R104: valore_letterale = numero | testo | testo_grezzo | booleano | unita | "nullo"

Tipi:
- R110: tipo = tipo_primario | tipo_composto | nome_qualificato
  meglio: tipo = (nome_qualificato, [ argomenti_tipo ]) | tipo_tupla | tipo_funzione | tipo_lista? Uso nomi generici: `Lista<Numero>` è nome+argomenti. Tuple: R111 tipo_tupla = "(", tipo, ",", tipo, {",",tipo}, ")". Funzione: R112 tipo_funzione = "(", [ tipi ], ")", "->", tipo. Ok. Quindi tipo = nome_qualificato [ "<" tipo {"," tipo} ">" ] | tipo_tupla | tipo_funzione | "(" tipo ")" per raggruppamento.
- R113: tipo = tipo_base, [ rappr? ] No.

Effetti nel tipo funzione non si scrivono (solo nelle firme). Ok.

Mappa come tipo: `Mappa<Testo, Numero>` dal preludio. Ok.

Conteggio regole circa 70. Bene.

AST canonico: elenco nodi. Devo definire i nodi principali con campi. Faccio 25-30 voci tabella. 

Nomi nodo (inglese o italiano? per macchine va bene inglese corto o italiano; coerenza col linguaggio italiano: uso italiano minuscolo tipo PascalCase? Uso nomi tipo `File`, `Versione`, `Modulo`, `Import`, `Valore`, `Stato`, `TipoAlias`, `Record`, `Opaco`, `Dato`, `Variante`, `Funzione`, `Parametro`, `Effetto`, `Vincolo`, `Intento`, `CampoIntento`, `Esempi`, `Caso`, `Test`, `Blocco`, `Se`, `Finche`, `Per`, `Interrompi`, `Continua`, `Prova`, `Solleva`, `Asserisci`, `Ritorna`, `EspressioneIst`, `Assegna`, `Binaria`, `Unaria`, `Chiamata`, `Campo`, `Indice`, `Nome`, `Numero`, `Testo`, `Booleano`, `Nullo`, `Lista`, `Mappa`, `Tupla`, `Nuovo`, `Annotazione`, `TipoNome`, `TipoTupla`, `TipoFunzione`.

Con posizione: ogni nodo ha `r` e `c` (1-based). I terminali hanno `r`, `c`, `v` (valore). E definisco serializzazione: compact JSON, chiavi nell'ordine definito. Per i golden, definisco formato "una riga per nodo"? No, JSON con 2 spazi, ordine campi fisso. Ok.

Test del kernel: 
- Test lessico: casi per ogni regola lista (tabella casi obbligatori: ~30 casi).
- Golden validi: almeno 12 (coincidono con gli esempi) + altri per annotazioni, mappe, tuple, stringhe raw, commenti annidati, unicode ident.
- Golden invalidi: almeno 25 corrispondenti ai codici K.
- Test zero-linguaggi: algoritmo esatto: scansione ricorsiva `kernel/**`; tokenizza per parole (regex `[A-Za-z]+` plus unicode?), confronta case-fold con ogni termine della lista `tests/zero-linguaggi/linguaggi_vietati.txt`; se trova, fallisce con percorso, riga, termine. Eccezioni minime: la parola può apparire dentro... no, nessuna eccezione. Anche i nomi delle variabili. Regola di manutenzione: quando si aggiunge un linguaggio al mondo, si aggiunge alla lista; il test protegge tutti i file del kernel, SPEC inclusa? SPEC sta in docs/. Decidere: il test copre `kernel/` E questo documento `docs/SPEC-01-KERNEL.md`? Il documento potrebbe dover elencare la lista vietata... no, lista sta in tests/. Il documento non nomina linguaggi mai, quindi può essere scansionato anche lui. Sì: scansiona `kernel/` + `docs/SPEC-*.md`. Forte e verificabile. Bene.
- Determinismo: test che il parsing dello stesso file produce AST identico byte per byte su 2 esecuzioni (no timestamp nell'AST).
- Copertura: ogni regola Rxx ha almeno un caso di accettazione e uno di rifiuto? Elenco requisiti.

Decisioni aperte: 
- D-01: bilanciamento di ogni decisione? No: decisioni aperte vere: 
  - A-01: nome e sintassi del campo `garantisce` quando serve nominare uscita multipla (aperta).
  - A-02: quantificatori: campionamento di controllo o solo dichiarativi (aperta).
  - A-03: risoluzione import quando esistono più file omonimi (anche se ora è path semplice, case-sensitivity: definisco case-sensitive ovunque; aperta la normalizzazione Unicode dei nomi: NFC obbligatorio? Decido: i nomi sono normalizzati NFC per confronto; aperta la scelta se rifiutare nomi non-NFC in input: decido rifiuto con K-003? Meglio: rifiuto. Allora non è aperta.) 
  - A-04: `Flusso<T>` (streaming) nel kernel o dialetti: aperta, oggi fuori.
  - A-05: metodi sugli opachi: oggi no, chiamata con primo argomento. Aperta.
- Alternative scartate: S-espressioni, indentazione significativa, eccezioni implicite, null, classi/ereditarietà, keyword inglesi, `;` opzionale ASI, mappe con sintassi `[:]`, operatori simbolici `&&/||` (usiamo e/o parole), `!` per non, tipi numerici fissi nel kernel, sistema macro nel kernel, generici con variance, condizionale ternario, `switch` (sostituito da `se` + dato), `while` con due keyword, decoratori pesanti (annotazioni leggere ammesse), mutabilità di default.

Anche la domanda: perché italiano per le keyword? Motivazione: leggibilità per l'autore del progetto e per il kernel che deve essere studiabile da umani; i dialetti possono registrare alias. Ok.

Dimensione: sto per scrivere un documento molto lungo. Devo produrre il file con write in una volta. Circa 700 righe. Attenzione ai limiti di output: il tool write ha limiti? Generalmente posso scrivere file lunghi. Meglio scrivere ~600-700 righe in un colpo. Se tronca, problema. Faccio il documento denso ma entro limiti ragionevoli (600-700 righe, righe corte). 

Poi verifica: Test-Path e (Get-Content | Measure-Object -Line). 

Nota: nel comando PowerShell: 
`Test-Path -LiteralPath "E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md"; (Get-Content -LiteralPath "E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md" | Measure-Object -Line).Lines`

Ricerca web EBNF: ho tutto chiaro, salto le ricerche (sono opzionali: "se servono"). Non servono, conosco EBNF ISO 14977 e la applico. Meglio così, meno tempo.

Hmm, un momento: il documento deve rispettare "niente trattini lunghi". Sto attento a non usare "—". Uso ":" o parentesi.

Inoltre "italiano semplice, frasi corte". Ok.

Devo ora scrivere il documento completo. Lo abbozzo:

---

# SPEC-01: Kernel di WhyCode

Tabella metadati.

Legenda: nel documento "il kernel" = Livello 0.

## 1. Scopo del kernel e posto nell'architettura

Cos'è il kernel: la knowledge base di base. Minimo, stabile, senza modelli AI. Chi lo usa: parsing (livello 1), spazio quantico (livello 2), sintesi (livello 3), ottimizzazione (livello 4), memoria (livello 5).

Tabella livelli 0-5 e cosa il kernel fornisce a ciascuno.

Regole d'oro del kernel (RDO):
- RDO-1: nessun nome di linguaggio. Mai. Nemmeno nei commenti, negli esempi, nei nomi dei test.
- RDO-2: solo concetti universali.
- RDO-3: piccolo e stabile. Ogni aggiunta deve passare il test "vale per ogni linguaggio presente e futuro?".
- RDO-4: deterministico. Stesso input, stesso AST.
- RDO-5: senza AI. Il kernel funziona anche senza modello.
- RDO-6: estendibile senza modifiche. Tutto il resto sta sopra.

Requisiti non funzionali: dimensione (grammatica <= 80 regole), parser implementabile in qualunque linguaggio in ~2000 righe, nessuna dipendenza esterna, AST serializzabile.

Cosa NON è il kernel: elenco (non ha idiomi, non conosce librerie, non traduce, non ottimizza, non contiene il collasso).

## 2. Grammatica formale completa in EBNF

### 2.1 Notazione
Tabella metagrammatica ISO 14977 adattata:
- `=` definizione, `;` fine regola
- `,` concatenazione
- `|` alternativa
- `[x]` opzionale
- `{x}` zero o più
- `(x)` gruppo
- `"x"` terminale
- MAIUSCOLO classe di caratteri
- minuscolo regola
- `(* *)` commento nella grammatica

### 2.2 Proprietà della grammatica
- LL(2)? Dire: progettata per LL(1) salvo due casi con lookahead limitato elencati (mappa-literal vs blocco dopo espressione? Con `nuovo` per record, la mappa `{` in posizione di espressione è distinguibile perché in quella posizione non può esserci un blocco. Punto: primario `{` = mappa sempre; il blocco non è mai un'espressione nel kernel. Quindi LL(1) pulito!). `altrimenti se` gestito. Dire: la grammatica è LL(1) con lookahead 1, salvo `altrimenti se` (2 token). Bello, lo dichiaro.
- Terminazione: `;` obbligatorio.

### 2.3 Lessico
R01-R19 con tabella keyword riservate.

Keyword riservate (tabella con categoria): elenco:
versione_grammatica, modulo, importa, come, esponi, annotazione @, valore, stato, tipo, opaco, dato, funzione, effetto, ritorna, se, altrimenti, finche, per, in, interrompi, continua, prova, cattura, solleva, asserisci, vincolo, intento, test, frase, ingressi, uscite, richiede, garantisce, esempi, caso, nuovo, vero, falso, nullo, e, o, non, per_ogni, esiste.

E parole riservate estese (riservate ma non usate ancora): elenco per compatibilità futura: astratto, eredita, implementa, par, attendi, getta, lancia, connetti, modella, osserva, privato, proteggi, genera, esegui, sincronizza. (Riservarle ora evita rotture.)

Nomi riservati del preludio: Nulla, Booleano, Numero, Testo, Byte, Lista, Mappa, Insieme, Opzionale, Risultato, Errore (e funzioni preludio).

### 2.4 Sintassi
R20-R113 (le regole sopra, riorganizzate e numerate in modo continuo e ordinato per gruppi: file e moduli, dichiarazioni, tipi, istruzioni, espressioni).

### 2.5 Tavola di precedenza operatori (tabella)

### 2.6 Stato LL(1) e note di parsing (2 punti con lookahead: "altrimenti se"; testo_grezzo vs testo: guarda tripletta; commento blocco annidato: gestito dal lessico; niente altro).

## 3. I nove concetti universali
Per ognuno: definizione, sintassi nel kernel (link regole), semantica (regole precise), esempio, errori tipici (link K). 9 sottosezioni.

1. Valore: binding immutabile `valore`, immutabilità, uguaglianza strutturale, copia (semantica di valore, nessuna condivisione osservabile di... beh liste/mappe sono strutture; semantica: i valori composti sono immutabili; le strutture persistere? Semplice: immutabili, l'implementazione può condividere).
2. Tipo: tipi descrivono valori; nominale vs strutturale; sistema nella sezione 4.
3. Funzione: firma, parametri per valore (nessun riferimento), tipo di ritorno obbligatorio, effetti nella firma, funzioni locali, ricorsione libera (nessuna keyword ricorsione), chiamata per valore, niente overloading (decidere: no overloading, motivi e alternativa), niente default args? Decidere: no default (esplicitezza). Niente variadica nel kernel? Ammettere `...`? No. I dialetti per varargs (mappatura).
4. Flusso: sequenza, se, finche, per, ritorno, interrompi/continua; nessun goto; condizione sempre Booleano (no truthiness); valutazione espressioni: sinistra-destra, corto circuito `e`/`o`; ordine di esecuzione definito.
5. Effetto: io, stato, errore; sistema di righe di effetto; purezza = assenza; propagazione (una funzione con effetto può chiamare pure; una pura non può chiamare con effetto (K-013)); stato locale non conta; effetto errore e prova/solleva; effetti additivi e dichiarati; i dialetti aggiungono effetti con namespace.
6. Dato: record (nominali), dato a varianti (somme), tuple, liste, mappe; esaustività pattern? Non abbiamo match! Hmm: senza pattern matching, come si usa un tipo somma? Con `se` e funzioni di test? Serve un modo per discriminare varianti. Opzioni: (a) aggiungere `incontra` (match) nel kernel. (b) senza match, dato è inutile. Il kernel deve avere i concetti universali e il match è universale (ogni linguaggio ha un modo di discriminare). Meglio aggiungere una istruzione `incontra` (match) minimale: 
```
incontra esito {
    riuscito(v) { ritorna v; }
    fallito(e) { ritorna 0; }
}
```
Aggiungo keyword `incontra` e regole:
R: istruzione_incontra = "incontra", espressione, "{", { ramo_incontro }, "}" 
R: ramo_incontro = modello, blocco
R: modello = nome_variante [ "(", nome {"," nome} ")" ] | "_" 
I rami esaustivi: se il tipo è un `dato` e manca una variante e non c'è `_`: K-022. `_` = qualsiasi. Modelli solo per varianti di dato e `_`: semplice e universale. Aggiungo. Ottima cosa, e documento la decisione (alternative scartate: pattern completi stile guard, scartati; match esaustivo sì).
  Aggiorno keyword: + `incontra`, `_` come token speciale (wildcard). 
7. Vincolo: dichiarativi, quantificatori, valutazione (il kernel definisce semantica di VALUTAZIONE: un vincolo si può verificare su campioni; il kernel non impone prova formale: la verifica è a livelli superiori; qui: ben tipato, valutabile, e i test del kernel ne controllano la coerenza). Vincoli su funzioni e su valori di modulo. Errori: vincolo falsificato (K-016 runtime), vincolo mal tipato (K-007/K-008).
8. Intenzione: blocco dichiarativo; campi; semantica: è un DATO per i livelli superiori, il kernel non la esegue; nomi contestuali `uscita`; ogni intento è indipendente dal linguaggio (divieto esplicito di campi che nominano linguaggi: il kernel rifiuta testo che nomina linguaggi? No: il testo della frase è libero, ma il kernel non lo interpreta; il divieto riguarda i file del kernel, non gli input utente. Da chiarire qui: un utente PUÒ scrivere "usa il linguaggio del repo"; la regola riguarda il codice del kernel, non i programmi .why. Importante distinguere!).
9. Test: blocco eseguibile, asserzioni, semantica di esecuzione (ordine, fallimento ferma il test), test del modulo, niente side effects proibiti? I test possono avere effetti (io per fixture). Ogni `test` è una dichiarazione di livello modulo. `asserisci` fallito = errore di test (K-030? no: i test falliti sono esito, non errore di compilazione; codice E-semantica runtime: T-xxx? Definisco: i fallimenti a runtime usano prefisso R (runtime) e i test QT? Il catalogo errori è del KERNEL (compilazione). aggiungo sezione: errori di esecuzione: R-001 asserzione fallita... Ma il compito chiede "Catalogo errori del kernel con codici K-001..." quindi solo K. I fallimenti runtime li cito brevemente nella sezione test come `esito del test`, non codice K.)

Errori tipici per ognuno dei 9: collegati ai K.

## 4. Sistema di tipi
- Primitivi: Nulla, Booleano, Numero, Testo, Byte. Motivazioni: Numero astratto (un solo tipo numerico nel kernel, i dialetti restringono con vincoli di dominio), Testo = sequenza di code point Unicode (NFC), Byte = ottetto.
- Composti: Lista<T>, Mappa<K,V>, Insieme<T>, Opzionale<T>, Risultato<T,E>, tupla, tipo funzione, record, dato, opachi.
- Opachi: `tipo Nome opaco`, senza struttura; i dialetti li mappano su tipi concreti (scheda del dialetto); uguaglianza solo con `==` se il dialetto definisce uguaglianza strutturale? Definisco: opachi confrontabili solo se il dialetto registra un predicato di uguaglianza; altrimenti `==` su opachi è errore K-025.
- Inferenza minima: regole precise in tabella (da literal; da costruzione; da converti; niente altro). Firme sempre annotate: parametri, ritorno, campi record, ingressi/uscite intento.
- Compatibilità: tabelle. Regole: T compatibile T. Numero non compatibile Booleano. Opzionale<T> non compatibile T (serve alcuno). Lista invariante. Nessuna conversione implicita tranne: literal intero in contesto decimale? NO: Numero è unico tipo, fine. Il literal numerico ha tipo Numero, non ci sono sottotipi: nessuna conversione implicita. 
- Uguaglianza: strutturale per tutto tranne opachi e funzioni (funzioni non confrontabili K-008). 
- Esaustività: incontra su dato.
- Niente null: Opzionale.
- Generici invarianti, dichiarazione dei parametri tipo via `dato Nome<T> = ...` e `tipo Nome<T> opaco`? Opachi senza generici (deciso). Record generici? Non nel kernel (K-025? no). Semplice: generici solo su `dato`. Ok documento. Hmm, ma Lista<T> è preludio quindi ok.

## 5. Unità e moduli
- File = unità. Nome modulo = nome_qualificato nella dichiarazione `modulo`. Percorso import relativo al file. Estensione .why. 
- Visibilità: default privato, `esponi` pubblico. I simboli esposti formano l'interfaccia.
- Import: sintassi; regole: nessun ciclo (K-017), path case-sensitive, la stessa unità una volta (K-024 dup?), alias unico per file.
- Versionamento grammatica: semantica MAJOR.MINOR: X.Y parser accetta major == X, minor <= Y; minor più nuovo = K-019; major diverso = K-019. 
- Compatibilità futura: parole riservate estese, regole additive solo in minor, deprecazioni: major. La rimozione di keyword mai; semantica stabile.
- Radice progetto e nome canonico per il registro: risoluzione del percorso, normalizzazione, `..` rifiutato? Ammesso `../`? Per semplicità: ammessi `./` e `../` ma il path normalizzato non può uscire dalla radice del progetto (K-018 variante). Ok.

## 6. Dodici esempi progressivi
E01...E12 come sopra, con spiegazione 2-3 righe ciascuno. Ognuno completo di `versione_grammatica` e `modulo` (per i file completi). Gli esempi 1-10 sono file completi brevi. 11: due file. 12: file completo con tutto.

## 7. Catalogo errori
Tabella: Codice, Nome, Messaggio (canonico), Causa, Rimedio. K-001..K-030, 30 voci. E regola sul formato del messaggio: `K-XXX | riga R, colonna C | messaggio | suggerimento`. Formato macchina: JSON opzionale? Definisco formato di output di default: testo; flag per JSON. Ok:

`errore[K-008]: tipo incompatibile, atteso Numero, trovato Testo (riga 4, colonna 12). Suggerimento: converti il valore o correggi il tipo.`

Almeno 30 codici elencati. Devo coprire: lesico 001-006, tipi 007-010, funzione 011-014, flusso 015-018, moduli 019-021, intento/vincolo/test 022-024, dialetti/annotazioni 025-027, generali 028-030.

Riscrivo lista (30):
- K-001: Carattere inatteso (lessico)
- K-002: Commento di blocco non chiuso
- K-003: Nome non valido (o non NFC)
- K-004: Numero malformato
- K-005: Testo non chiuso
- K-006: Parola riservata usata come nome
- K-007: Tipo sconosciuto
- K-008: Tipo incompatibile
- K-009: Annotazione mancante richiesta (tipo di ritorno)? meglio: K-009: Annotazione di tipo richiesta (inferenza impossibile)
- K-010: Operazione non valida per il tipo (es: Testo + Numero? deciso: `+` su Testo concatena, su Numero somma, misto errore)
- K-011: Chiamata con argomenti errati (numero o tipi)
- K-012: Funzione non pura usata in contesto puro (effetto non dichiarato dal chiamante)
- K-013: Effetto sconosciuto (non registrato nel kernel né nei dialetti attivi)
- K-014: Ritorno mancante o tipo di ritorno errato
- K-015: Assegnazione a valore non mutabile (valore immutabile o parametro)
- K-016: Condizione non booleana (no truthiness)
- K-017: Codice irraggiungibile
- K-018: Import non risolto o percorso fuori radice
- K-019: Import ciclico
- K-020: Versione di grammatica non supportata
- K-021: Dialetto non registrato (annotazione/tipo opaco senza dialetto)
- K-022: Ramo `incontra` non esaustivo
- K-023: Modello `incontra` non valido per il tipo
- K-024: Nome duplicato nello stesso scope
- K-025: Uso di tipo opaco senza regola del dialetto
- K-026: Vincolo mal formato (predicato non booleano o quantificatore errato)
- K-027: Intento incompleto (manca frase o uscite)
- K-028: Test senza asserzioni
- K-029: Separatore `;` mancante
- K-030: Parola di linguaggio nella directory del kernel (meta-errore del test, non del compilatore). Hmm, K-030 come meta errore va bene ma è strano nel catalogo errori del kernel. Meglio K-030: Dipendenza del kernel su dialetto (inversione di dipendenza). E il meta test è nella sezione 10 senza codice K... ma carino dargli un codice. Lo chiamo Z-001 (zero-linguaggi) nella sezione 10, fuori dal catalogo K. Meglio.
  Allora K-030: Riservato/futuro? Meglio avere numeri pieni: aggiungo K-030: Errore interno del kernel (invariante violata). Ok.

Anche K-012 vs K-013 chiariti. E "solleva" in contesto senza effetto errore: parte di K-012? Aggiungo nella causa.

## 8. Estensioni e dialetti
- Modello: kernel <- dialetti <- ... I dialetti non modificano il kernel.
- Cosa può: (lista) tipi opachi + regole di mappatura; nomi di effetto con namespace (dominio.effetto); annotazioni @dialetto.* con semantica dichiarata; vincoli di stile; realizzatori (livello 3) e schede (livello 5); alias di keyword? NO: i dialetti NON possono aggiungere keyword (compatibilità). Le estensioni di sintassi usano solo `@annotazione(...)`.
- Cosa non può: (lista) ridefinire keyword; cambiare semantica dei 9 concetti; alterare il parsing dei file che non li dichiarano; aggiungere concetti first-class; rendere opzionali gli errori del kernel; introdurre nomi di linguaggio... (i dialetti POSSONO nominare linguaggi: il divieto vale solo per il kernel! Importante precisazione).
- Registrazione: contratto `SchedaDialetto` con campi: nome, versione, estensioni, mappa opachi, effetti, annotazioni. La scheda vive in `dialetti/` fuori dal kernel. Attivazione per progetto. Isolamento: un file .why senza `@dialetto.*` e senza opachi del dialetto parseggia e tipa identico con o senza dialetti attivi (test obbligatorio).
- Annotazioni ignote: parser kernel senza dialetti attivi rifiuta K-021; con dialetto attivo che le dichiara, ok.

## 9. Formato del file .why
- UTF-8 senza BOM (BOM tollerato e scartato, con avviso). Newline LF o CRLF indifferenti. Indentazione: 4 spazi di convenzione, non significativa.
- Struttura: versione prima; modulo secondo; import dopo; poi dichiarazioni. Regola d'ordine: NON obbligatoria? Definiamo ordine vincolante per leggibilità: versione, modulo, import*, dichiarazioni*. Il parser impone? Sì impone (K-001 variante? no: errore di struttura: uso K-001 generale? Meglio una regola precisa: "ordinamento imposto": uso K-001 "dichiarazione fuori ordine"? Aggiungo al K-001 causa possibile. Ok, o creo K-009?? No tengo K-001 generico con messaggio specifico. Hmm, meglio codice dedicato... Ho già 30. Sostituisco K-017 (irraggiungibile) resta, e aggiungo in K-001 "causa: dichiarazione fuori dall'ordine previsto". Accettabile.
- Convenzioni nomi: tipi GrandeCammello, valori/funzioni serpentina_piccola, costanti TUTTO_MAIUSCOLO, effetti/annotazioni minuscole, nomi import brevi. Le convenzioni sono raccomandazioni, non imposte dal parser (tranne la maiuscola per i tipi? Imposta? No: raccomandazione; il compilatore avvisa. Meglio: raccomandazione con avviso W-xxx? Semplice: raccomandazione, nessun avviso nel kernel.)
- Commenti: `#` riga; `(* ... *)` annidabili per blocchi e meta.
- Esempio di file completo (il mini progetto, con tutte le parti). Lungo ~40 righe.
- Limiti: dimensione file consigliata; lunghezza riga libera; nessun limite hard di profondità (implementazioni: >= 256 livelli). 

## 10. Test del kernel
- Livelli di test: lessico, sintassi, tipi, semantica statica, moduli, golden, zero-linguaggi, determinismo.
- Casi obbligatori: tabella di ~30 casi minimi (input, atteso: ok o codice K atteso). 
- Golden files: struttura cartelle:
```
tests/golden/
  validi/E01.why + E01.ast.json
  invalidi/K008-01.why + K008-01.errore.txt
```
Regole golden: AST canonico (formato sez 2.7/9?), byte-identical su sistemi diversi (solo LF nei file golden, JSON compatto con indentazione 2, fine riga LF, niente numeri float non determinati).
- AST canonico: definizione dei nodi (tabella 25-30 nodi con campi) e regole di serializzazione.
- Test zero-linguaggi: algoritmo preciso + Z-001 + lista in tests/zero-linguaggi/linguaggi_vietati.txt + scansione di kernel/ e docs/SPEC-*.md + come si aggiunge un termine (quando nasce un linguaggio nuovo).
- Test determinismo: doppio parse byte-equal; parse con dialetti attivi vs spenti su file senza annotazioni: AST identico (isolamento).
- Definition of done: soglie (100% casi obbligatori, ogni regola EBNF coperta da almeno un caso ok e uno errato, zero-linguaggi verde).

## 11. Decisioni aperte e alternative scartate
- Decisioni CHIUSE (con motivazione) e APERTE (con opzioni).
- Elenco chiusure: blocchi vs S-espressioni; `;` vs ASI; italiano vs inglese keyword; immutabile di default vs mutabile; `nuovo` esplicito per record; Opzionale vs null; Risultato+effetto errore vs eccezioni sole; match `incontra` minimale vs pattern ricchi; keyword pipeline `|` scartata; ternario scartato; classi/ereditarietà scartate; macro nel kernel scartate; tipi numerici fissi fuori; Numero astratto dentro; nominale vs strutturale (record nominali); niente overloading; niente varargs; niente default args; effetti come righe vs monadi; generici invarianti; inferenza minima vs Hindley-Milner (scartata: determinismo messaggi e semplicità).
- Aperte: A-01 campi multipli uscita intento; A-02 semantica di verifica dei vincoli; A-03 Flusso<T>; A-04 metodi su opachi; A-05 stringhe: interpolazione? (oggi `+` o unisci; aperta); A-06 import selettivo; A-07 pipeline operator; A-08 dialetti: più dialetti simultanei? (oggi sì se non confliggono, aperta la politica di conflitto). Ognuna: opzioni, chi decide, entro quando.

Fine documento: "Registro revisioni" con tabella.

Devo anche mettere la sezione AST canonico da qualche parte: la metto in sezione 10 (test) come 10.x, oppure in sezione 9 (formato file)? L'AST non è il formato del file. La metto in sezione 10 perché serve ai golden. Ok, sotto-sezione 10.2 "AST canonico".

Ora attenzione ai conteggi: le 11 sezioni devono esserci tutte e nell'ordine. Ok.

Scriviamo ora il testo. Devo essere efficiente ma completo. Scrivo con attenzione ai dettagli EBNF coerenti con gli esempi.

Ricontrollo alcuni esempi con la grammatica:

E01: ok. `versione_grammatica = "1.0";` R21 con `;` dentro la regola: definisco versione = "versione_grammatica" "=" testo ";" — e nel file = versione {dich} ; ok.

`modulo esempi.uno;` R25 nome_qualificato + fine.

`valore ANNIVERSARIO: Numero = 17;` ok.

E02: `tipo Punto { x: Numero, y: Numero };` record + `;` facoltativo dopo `}`: scrivo con `;` per abitudine, ammesso.

`valore ORIGINE: Punto = nuovo Punto { x: 0, y: 0 };` ok.

E03: funzione: `funzione doppio(n: Numero) -> Numero { ... }` senza `;` dopo `}`: facoltativo ok.

Esempio divisione: `se b == 0 { ritorna fallito(nuovo Errore { messaggio: "divisione per zero" }); }` — `fallito(...)` è costruttore variante di `Risultato`? Risultato è un dato preludio: `dato Risultato<T, E> = riuscito(T) | fallito(E);`. Costruzione variante: `fallito(nuovo Errore { messaggio: "..." })` = chiamata posizionale con struttura di costruzione. Definisco: `nome_variante(argomenti_posizionali)` dove i tipi sono quelli dichiarati. Ok.

`nuovo Errore { messaggio: ... }`: Errore è record del preludio `tipo Errore { messaggio: Testo }`. Ok.

Prova/cattura:
```
prova {
    ...
} cattura e: Errore {
    ...
}
```
R69 ok.

`filtra(righe, non_vuota)` con funzione come valore: `non_vuota` come nome che si riferisce a una funzione: i nomi di funzione sono valori di tipo funzione. Ok, tipo funzione `(Testo) -> Booleano`.

`unisci(tenute, "\n")` preludio.

Test 12: `scrivi_testo("esempi/prova.tmp", "a\n\nb\n");` escape `\n` ok.

`ha_riuscito(esito)` preludio su Risultato.

Intent E10: 
```
intento pulisci {
    frase "leggi un file, rimuovi le righe vuote, scrivi il risultato";
    ingressi percorso: Testo;
    uscite: Testo;
    richiede percorso != "";
    garantisce non_contiene(uscita, "\n\n");
    esempi {
        caso(ingresso = "a\n\nb", atteso = "a\nb");
    }
}
```
R47-R53: campo_ingressi = "ingressi" ingressi fine; ingressi = nome ":" tipo {virgola...}. Ok. `uscite` tipo singolo: `"uscite" ":" tipo fine`? Se più uscite: per ora singola (nota aperta A-01). Ok.

Dentro `garantisce`: predicato, dove `uscita` nome contestuale. Documento.

E11 import: `importa "./geometria" come geo;` e uso `geo.Punto` in annotazioni: tipo = nome_qualificato ok ("geo.Punto" = nome.nome). `nuovo geo.Punto {...}`: R99 nome_qualificato ok. `geo.distanza(A, B)` chiamata su nome_qualificato: espressione_postfissa su primario nome_qualificato ok.

E12 completo. Devo anche includere un `incontra` da qualche parte: lo uso in E12 o in un esempio dedicato. Meglio: nell'esempio 12, uso `incontra esito` invece di ha_riuscito? Carino:
```
incontra esito {
    riuscito(v) { ritorna v; }
    fallito(e) { ritorna 0; }
}
```
Questo in una funzione `valore_o_zero`. Ok lo aggiungo in E12. E nel preludio metto comunque `valore_o(esito, predefinito)`.

Anche l'esempio "se" multiplo ok.

Ora attenzione: `per i in intervallo(...)` - `i` si dichiara implicitamente: tipo inferito da Lista<Numero> → Numero. Regola: il tipo dell'elemento è quello della Lista; per Mappe iterare dà tuple? Semplice: `per` itera su `Lista<T>` (elemento T); su Mappe e Insiemi: iterazione definita dal preludio? Kernel: `per` ammette qualunque valore "iterabile": Lista<T> (T) e Insieme<T> (T) e Mappa<K,V> ((K,V)). Definisco nel kernel: Lista, Insieme, Mappa sono iterabili con elementi T, T, (K,V). Ok, scrivo nella semantica del flusso.

`incontra` su Risultato (che è `dato`) per l'esaustività: i rami devono coprire tutte le varianti o `_`. Ok.

Controllo semantica `stato` a livello modulo: 
```
stato CONTATORE: Numero = 0;
```
E l'effetto stato: dove si dichiara l'effetto? Nella funzione che tocca stato di modulo: `effetto [stato]`. Chi assegna `CONTATORE = ...` fuori da funzioni (top-level)? I top-level statement non esistono (solo dichiarazioni): ok, niente mutazioni top-level. Quindi l'effetto stato è nelle funzioni. E il main? Non c'è `main` nel kernel! Un programma eseguibile: qual è l'entry point? Serve: Entry point = test e intenti? Il kernel è per moduli; l'esecuzione è del runtime/dei dialetti. Definisco: nessun main nel kernel; l'esecuzione avviene tramite `test` (test runner) e tramite le funzioni esposte invocate dal contesto (livello 3). Documento questa decisione (importante!). Un linguaggio eseguibile ha bisogno di un entry: per ora: qualunque funzione esposta può essere invocata; il runtime del dialetto genera un main. Ok.

Ora scrivo il documento per davvero. Attenzione a:
- niente emoji
- niente trattini lunghi
- italiano semplice
- tabelle markdown
- code fences con why
- 11 sezioni

Una considerazione sulla lunghezza del write: sarà ~700 righe, ~45-55KB. Spero vada bene. Se il limite colpisce, potrei dover riscrivere in parti con edit. Provo con write singolo. Meglio restare ~600-650 righe dense. 

Iniziamo la stesura finale. Uso intestazione con titolo e metadati, poi sezioni. Cerco di essere preciso nei formati (esempio messaggio errore, AST json).

AST dettaglio: definisco i nodi in tabella:

| Nodo | Campi (oltre r, c) | Note |
| File | versione, modulo, dichiarazioni[] | r=1,c=1 |
| Versione | valore | stringa versione |
| Modulo | nome | |
| Import | percorso, alias | |
| Esponi | (non è nodo, è flag booleano `pubblico` sulle dichiarazioni) | ok |
| Annotazione | nome, argomenti[] | |
| Valore | nome, tipo?, espressione | tipo=null se inferito |
| Stato | nome, tipo?, espressione | |
| TipoAlias | nome, tipo | |
| Record | nome, campi[] | Campo=nome, tipo |
| Opaco | nome | |
| Dato | nome, parametri[], varianti[] | Variante=nome, tipi[] |
| Funzione | nome, parametri[], ritorno, effetti[], corpo | Parametro=nome, tipo |
| Vincolo | nome, quantificatori[], predicato | |
| Intento | nome, campi[] | Campi vari |
| Test | nome, corpo | corpo=Blocco |
| Blocco | istruzioni[] | |
| Ritorna | espressione? | |
| Se | condizione, allora, altrimenti? | |
| Finche | condizione, corpo | |
| Per | nome, iterabile, corpo | |
| Incontra | soggetto, rami[] | Ramo=modello, corpo |
| Modello | variante, nomi[] oppure wildcard=true | |
| Prova | corpo, nomeErrore, tipoErrore, cattura | |
| Solleva | espressione | |
| Asserisci | espressione | |
| Interrompi/Continua | | |
| Assegna | posto, espressione | posto=Percorso |
| Percorso | base, passi[] | passo=Campo(nome) o Indice(espressione) |
| EspressioneIst | espressione | |
| Binaria | op, sinistra, destra | |
| Unaria | op, operando | |
| Chiamata | funzione, argomenti[] | |
| Campo | oggetto, nome | |
| Indice | oggetto, indice | |
| NomeRif | percorso (lista di nomi) | |
| NumeroLit | testo, tipo | intero/decimale, valore normalizzato |
| TestoLit | valore | |
| BoloLit | valore | |
| NulloLit | | |
| ListaLit | elementi[] | |
| MappaLit | coppie[] | |
| TuplaLit | elementi[] | |
| Nuovo | tipo, argomentiTipo[], campi[] | |
| TipoRif | percorso, argomenti[] | |
| TipoTupla | elementi[] | |
| TipoFunzione | parametri[], ritorno | |

Serializzazione: JSON, UTF-8, LF, indentazione 2 spazi, ordine campi = ordine in tabella, `null` per assente, posizioni comunque presenti su ogni nodo. Numeri: i literal numerici come stringa normalizzata (niente float in JSON per determinismo) — regola precisa: NumeroLit ha campo "testo" (come scritto, underscore rimossi) e "genere": "intero"|"decimale". Bene.

Formato messaggi errore: definisco:
```
errore: K-008
riga: 4, colonna: 12
messaggio: tipo incompatibile: atteso Numero, trovato Testo
rimedio: converte il valore con converti(...) o correggi l'annotazione
```
E in una riga: `K-008 riga 4:12 tipo incompatibile: atteso Numero, trovato Testo. Rimedio: ...`.

Ok, scrivo. Piego la lunghezza ragionevole. Conterò:

Linee approssimative: 
- header+meta: 25
- sez 1: 45
- sez 2: 150 (con EBNF ~100)
- sez 3: 100
- sez 4: 60
- sez 5: 45
- sez 6: 130 (12 esempi con codice)
- sez 7: 45 (tabella 30)
- sez 8: 45
- sez 9: 70 (file completo)
- sez 10: 80 (tabella AST + casi)
- sez 11: 60
Totale ~855. Forse troppo per un write singolo? I write tool possono gestire anche 100KB. Rischio: troncamento dell'output del modello. Devo bilanciare: documento completo ma non gonfio. Target ~650 righe. Comprimo dove posso (tabella errori compatta, esempi compatti).

Per sicurezza, potrei scrivere il file in due write? No, write sovrascrive. Potrei scrivere prima metà con write, poi appendere con edit? Edit richiede oldString... posso fare write parte 1, poi edit che aggiunge alla fine (oldString = ultima riga unica, newString = ultima riga + resto). Fattibile se serve. Provo prima con un write unico; se esce troncato (lo vedo dal risultato o rileggendo), correggo.

Meglio: piano B pronto. Scrivo con write. Poi read rapida della coda per controllare che il file finisca con la sezione 11 e il registro revisioni.

Vado. Scrivo il documento ora, con concentrazione sulla coerenza sintattica.

Qualche altra decisione da fissare per coerenza:

- `funzione` in blocco: ammessa, sintassi uguale (R61 include dich_funzione — ma dich_funzione termina con blocco e fine facoltativa; dentro blocchi ok).
- In una funzione, `valore` locale senza tipo: inferenza da literal.
- `ritorna` senza espressione solo se il tipo di ritorno è Nulla.
- `se` dentro espressioni no.
- Uguaglianza su `Risultato` (dato): strutturale, ok.
- Il tipo `Testo`: concat con `+`, confronto con `==`, ordine con `<`: ammesso? Definisco: `<` su Testo = ordine lessicografico per code point. Numero: `%` solo su... Numero è astratto: `%` definito solo per interi: se operandi non interi errore a runtime? Nel kernel: `%` richiede valori interi, verificato a runtime (R-xxx). Accenno: gli operatori hanno semantica nella sezione concetti (valore/espressione) e le violazioni di dominio sono errori di esecuzione, non di tipo, perché Numero è uno. Questo è un punto debole del tipo unico Numero, ma coerente col minimalismo. I dialetti restringono con `Numero<Intero>`? No: i dialetti mappano Numero su tipi concreti e possono introdurre vincoli di dominio. Ok, documento nelle decisioni.

- `converti(x, Tipo)`: builtin kernel, regole: consentito solo tra tipi con regola di conversione nota: Numero<->Testo? Decido: converti ammette: intero↔decimale (entro Numero non serve), Numero↔Testo (parsing/stampa), Testo↔Byte? No. Semplifico: `converti` nel kernel converge tra i primitivi quando esiste una funzione del preludio registrata (`a_testo`, `a_numero`...). Hmm, allora tanto vale usare le funzioni del preludio. Tolgo `converti` dal kernel? Serve per i dialetti (opachi). Definisco: `converti(espressione, Tipo)` è builtin: il kernel definisce per i primitivi una tabella di conversioni ammesse: Numero->Testo (canonica), Testo->Numero (se parse valido, altrimenti solleva errore), Booleano->Testo, e le conversioni degli opachi definite dai dialetti (K-025 se manca). Le conversioni implicite non esistono. Ok.

Lista preludio finale (tabella con firme):
Tipi: Nulla, Booleano, Numero, Testo, Byte, Lista<T>, Mappa<K,V>, Insieme<T>, Opzionale<T>, Risultato<T,E>, Errore, Funzione (già tipo funzione).
Funzioni:
- lunghezza(c: Lista<T>) -> Numero
- vuota(c: Lista<T>) -> Booleano? hmm "vuota" su Testo/Lista/Mappa/Insieme.
- aggiungi(l: Lista<T>, x: T) -> Lista<T>
- concatena(a: Lista<T>, b: Lista<T>) -> Lista<T>
- trasforma(l: Lista<T>, f: (T) -> U) -> Lista<U>
- filtra(l: Lista<T>, f: (T) -> Booleano) -> Lista<T>
- piega(l: Lista<T>, iniziale: U, f: (U, T) -> U) -> U
- intervallo(inizio: Numero, fine: Numero) -> Lista<Numero>
- primo(l: Lista<T>) -> Opzionale<T>
- ultimo -> Opzionale<T>
- cerca(l: Lista<T>, f: (T)->Booleano) -> Opzionale<T>
- contiene(l: Lista<T>, x: T) -> Booleano
- ordina(l: Lista<T>) -> Lista<T>  (richiede ordine del tipo: primitivi; opachi solo con regola del dialetto? semplifico: solo T ordinabili primitivi, altrimenti errore K-010 all'istanziazione? Troppo. Mettiamo: ordina per primitivi; per altri tipi errore a runtime R. Ok, accenno.)
- testo: dividi(t: Testo, sep: Testo) -> Lista<Testo>, unisci(l: Lista<Testo>, sep: Testo) -> Testo, contiene(t, s) -> Booleano (overload? no! due `contiene` = overloading vietato. Rinomino: `contiene_testo`? Brutto. Uso nomi distinti: per liste `contiene_lista`? Bruttissimo.

Hmm, overloading vietato crea attriti nei nomi. Alternative: ammettere overloading? No. Soluzione: nomi per dominio: `contiene` (Testo, Testo), `membro` (Lista<T>, T)?
