# Ragionamento interno: SPEC-02 Comprensione (@general subagent)


[17/10 02:03:49] Let me start by reading the PROGETTO.md file to understand the vision and context.


[17/10 02:03:51] Ho letto il PROGETTO.md. Ora devo scrivere la specifica SPEC-02-COMPRENSIONE.md. Prima di scrivere, faccio 2-3 ricerche web mirate per dettagli specifici: l'algoritmo Kajal (come funziona esattamente il ciclo di correzione), e magari dettagli su UAST/Babelfish per le etichette. Fino a 3 ricerche web consentite.

Facciamo un paio di ricerche per dettagli specifici:
1. Kajal: algoritmo, dettagli del ciclo di feedback (BNF inference from examples)
2. Forse grammar prompting o HyGenar per dettagli su esempi negativi
3. UAST Babelfish: elenco etichette

Poi scrivo il documento. Deve essere minimo 400 righe, molto dettagliato, in italiano semplice, senza em dashes, senza emoji, con tabelle, esempi veri, formati esatti, algoritmi passo passo.

Facciamo le ricerche in parallelo.


[17/10 02:04:00] Ho i dettagli su Kajal e HyGenar. Ora faccio una ricerca su UAST (Babelfish / YASA-UAST) per le etichette semantiche universali.


[17/10 02:04:05] Ho tutte le informazioni necessarie. Ora scrivo il documento SPEC-02-COMPRENSIONE.md. Deve essere:
- Minimo 400 righe
- Italiano semplice, frasi corte
- Niente em dash, niente emoji
- Tabelle, esempi veri, formati esatti, algoritmi passo passo
- 10 sezioni obbligatorie

Struttura:
1. Scopo e flusso end-to-end (schema dei passi, input -> Modello di Comprensione)
2. Input possibili e gestione di ognuno (5 tipi)
3. Integrazione tree-sitter (caricamento grammatica, albero concreto, fallback)
4. Inferenza grammaticale automatica (algoritmo Kajal passo passo + esempio TASKFLOW con 2 iterazioni)
5. UAST (20-30 etichette con definizioni, attributi comuni, 3 esempi Python/JS/C, mapping TASKFLOW)
6. Modello di Comprensione (JSON schema campo per campo + esempio completo)
7. Robustezza al rumore (catalogo errori + strategie + protocollo multi-lingua IT/EN/ES)
8. Metriche di comprensione (accuratezza, robustezza, copertura, come si misurano e registrano)
9. Scheda di studio di un linguaggio (rimando a SPEC-06)
10. Decisioni aperte e alternative scartate

Devo creare la cartella E:\Dev\WhyCode\docs\ ? Il vincolo dice: scrivi SOLO il file E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md con il tool write. Non creare né modificare nessun altro file. Prima verifico se la cartella docs esiste.

Il tool write crea automaticamente le cartelle? Probabilmente sì. Ma prima controllo se docs esiste, così so cosa aspettarmi. In realtà, il tool write dovrebbe creare le directory. Faccio un check rapido.

Poi scrivo il documento. Deve essere molto dettagliato, minimo 400 righe. Scrivo in italiano semplice con frasi corte.

Contenuti chiave:

### Sezione 1: Scopo e flusso
- Scopo del Livello 1
- Schema dei passi: ingresso -> classificazione -> parser (tree-sitter o inferenza) -> UAST -> semantica -> Modello di Comprensione -> registro
- Diagramma testuale

### Sezione 2: Input possibili
1. Sorgente di linguaggio noto (es. Python)
2. DSL mai visto (solo esempi)
3. Solo esempi input/output (PBE)
4. Documentazione (prosa tecnica, reference manual)
5. Grammatica fornita (BNF/EBNF/tree-sitter grammar.js)
6. Frasi umane scritte male (multi-lingua)
Per ognuno: cosa arriva, come si riconosce, pipeline, output atteso.

### Sezione 3: Tree-sitter
- Tree-sitter: parser incrementale, error-tolerant, grammatiche in C o WASM
- Caricamento: grammar.js -> tree-sitter generate -> parser.c / wasm; node-tree-sitter bindings
- struttura albero concreto: node types, named nodes, fields, byte ranges, sexp
- fallback quando manca: (a) grammatica WASM scaricabile? no, locale: si prova a trovare in cache locale; (b) inferenza Kajal; (c) parser a token-pattern per emergenza
- esempi di query tree-sitter per estrarre costrutti

### Sezione 4: Inferenza grammaticale
- Algoritmo ispirato a Kajal: 
  1. raccolta esempi positivi (min 3-5)
  2. esempi negativi se disponibili (HyGenar)
  3. prompt al modello con few-shot (esempi codice-grammatica)
  4. estrazione grammatica dai tag
  5. parser di prova (Lark-like / propriamente in WhyCode si usa un parser Earley implementato in casa o si adotta lark se Python... ma WhyCode gira locale; decidere: parser Earley proprio o library)
  6. se parse ok su tutti gli esempi positivi -> verifica negativi (se ci sono) -> stop successo
  7. se errore -> messaggio di errore + grammatica corrente -> nuovo giro al modello
  8. limite iterazioni (10 come Kajal, ma WhyCode: 12)
  9. se non converge: grammatica parziale + confidenza bassa + escalation a modello più grande / richiesta esempi aggiuntivi / marcatura "conoscenza incerta"
- Criteri di stop: tutti positivi parsano, tutti negativi respinti, max iterazioni
- Cosa fare se non converge: salvare comunque una grammatica "best effort" con punteggio, aprire richiesta di esempi aggiuntivi, registrare nel registro
- Esempio completo TASKFLOW con 5 righe:
  
  ```
  task pulisci_log {
    ogni riga in "app.log"
    se riga.contiene("ERROR")
    scrivi riga -> "errori.txt"
  }
  ```
  
  Hmm, devo inventare un mini-DSL con 5 righe di esempio. Facciamolo semplice ma con struttura interessante:
  
  Esempi TASKFLOW:
  ```
  task saluta {
    print "ciao"
  }
  ogni giorno -> task saluta
  ```
  
  Meglio un DSL "task flow" con: definizione task, step, condizioni, assegnazioni.
  
  5 righe:
  ```
  task pulisci {
    file = "app.log"
    every line in file
    if line has "ERROR" then write line to "errori.txt"
  }
  ```
  Hmm, questo è 5 righe. Ma "if ... then" per il DSL. Ok.
  
  Vediamo la prima proposta di grammatica (iterazione 1) con un errore, poi l'errore del parser (es. "unexpected token 'if' alla riga 4"), poi iterazione 2 corregge, forse resta un altro problema (es. "write line to" richiede treat di "to" come token) e iterazione 3 ok. L'utente chiede almeno 2 iterazioni di correzione. Faccio iterazione 1 (fallisce), iterazione 2 (fallisce su un caso), iterazione 3 (successo). O iterazione 1 fallisce, iterazione 2 quasi, e mostra che corregge. Ok, minimo 2 iterazioni di correzione: mostro 3.

### Sezione 5: UAST
20-30 etichette. Mi baso su Babelfish roles + concetti propri:
1. FILE (unità sorgente)
2. IMPORT (import/include/require)
3. DECLARATION (dichiarazione di un nome)
4. FUNCTION (definizione di funzione)
5. PARAMETER (parametro formale)
6. RETURN (ritorno di valore)
7. CALL (invocazione)
8. ARGUMENT (argomento attuale)
9. VARIABLE (riferimento a variabile)
10. ASSIGNMENT (assegnazione)
11. LITERAL (valore letterale: string, number, bool)
12. EXPRESSION (espressione generica)
13. OPERATOR (operatore aritmetico/logico/confronto)
14. CONDITION (condizione di un ramo)
15. IF / BRANCH (ramo condizionale) - meglio BRANCH
16. LOOP (ciclo, con sottotipo for/while/foreach)
17. BREAK (interruzione di ciclo)
18. CONTINUE (salto al giro successivo)
19. BLOCK (gruppo di istruzioni)
20. COMMENT (commento)
21. ERROR_HANDLING (try/catch/except) - TRY_CATCH
22. THROW (lanciare errore)
23. TYPE (tipo, annotazione)
24. CLASS / STRUCT (aggregato di dati e metodi)
25. MEMBER (campo o metodo di un aggregato)
26. IDENTIFIER già dentro VARIABLE... meglio tenere: 
27. IO_EFFECT (lettura/scrittura esterna: file, rete, console) - oppure EFFECT
28. MUTATION (modifica di stato)
29. CONDITIONAL_EXPRESSION (ternario)
30. COMMAND (istruzione, generico)

Sono ~28. Bene. Con definizione ognuna + attributi comuni (native_kind, language, span, name, roles, confidence, children, tokens).

Tre esempi di mapping: un piccolo programma in Python, JS, C. Scelgo: "funzione che somma due numeri e stampa risultato" oppure "conta elementi pari in una lista". Un programma piccolo ma con función, ciclo, condizione, chiamata, assegnazione, import.

Python:
```python
import math

def distanza(x1, y1, x2, y2):
    dx = x1 - x2
    dy = y1 - y2
    return math.sqrt(dx*dx + dy*dy)
```

JS:
```js
function distanza(x1, y1, x2, y2) {
  const dx = x1 - x2;
  const dy = y1 - y2;
  return Math.sqrt(dx*dx + dy*dy);
}
```
(import non c'è in JS vanilla; uso commento o cambio. Meglio: mostra import in Python, JS senza import, C con #include.)

C:
```c
#include <math.h>

double distanza(double x1, double y1, double x2, double y2) {
    double dx = x1 - x2;
    double dy = y1 - y2;
    return sqrt(dx*dx + dy*dy);
}
```

Mapping UAST in tabella + JSON ridotto per ognuno. E il mapping TASKFLOW.

### Sezione 6: Modello di Comprensione
JSON schema campo per campo:
- schema_version
- id
- provenienza (fonte, tipo input, hash, lingua umana se presente)
- intento (sintesi, dettaglio, testo umano originale normalizzato)
- contratti (pre/post, per funzione)
- invarianti
- casi bordo
- tipi (inferiti)
- effetti (io, stato, errori)
- dipendenze
- esempi d'uso
- confidenza (0-1, con sotto-punteggi: sintassi, semantica, tipi, etc.)
- uast_ref (riferimento all'UAST)
- note e dubbi aperti

Esempio completo compilato: per la funzione distanza, o per TASKFLOW.

### Sezione 7: Robustezza al rumore
Catalogo errori:
1. typo da tastiera QWERTY (lettere adiacenti: "funzione" -> "funzuone")
2. lettere accentate mancanti ("perche" per "perché", "e" per "è")
3. troncamenti ("impor" per "import", "funz" per "funzione")
4. parole in ordine sbagliato ("il file leggi e scrivi il risultato")
5. mix di lingue umane ("read the file e scrivi le righe")
6. errori da dislessia (inversioni: "porcod" per "codice", sostituzioni fonetiche: "k" per "ch", "c" per "qu")

Strategie per ognuno:
- normalizzazione (unicode NFC, lowercase, rimozione punteggiatura)
- distanza di edit (Levenshtein, Damerau per trasposizioni) con soglia
- fonetica (metaphone italiano/adattato, chiavi fonetiche, per dislessia trascrizione fonetica)
- comprensione contestuale del modello (il modello legge la frase intera, sopporta rumore; n-grammi, embedding)
- dizionario personale di Whyed che cresce (da KB): ogni volta che una parola scritta male viene capita, la coppia (variante -> canonico) si salva

Protocollo di test multi-lingua:
- frasi in italiano, inglese, spagnolo scritte male
- tabella con ~9 frasi esempio (3 per lingua) con errori introdotti
- criteri di superamento: intento corretto >= X% (es. 90%), nessuna frase incompresa silenziosamente (deve dire "non ho capito" se sotto soglia), etc.

### Sezione 8: Metriche
- Accuratezza della comprensione: percentuale di Modelli di Comprensione che superano il test di verifica (round-trip: rigenerare comportamento, o giudizio del verificatore)
- Robustezza al rumore: delta di accuratezza tra input pulito e input rumoroso; punteggio per tipo di errore
- Copertura: percentuale di costrutti mappati a UAST; nodi non mappati contati
- Come si misurano: set di test fisso congelato (golden set), registro JSONL, replay; ogni misura con data, versione regole, versione modello
- Formato del record di misura

### Sezione 9: Scheda di studio
Cosa si salva quando un linguaggio è studiato: scheda linguaggio con: nome, aliases, come si riconosce (estensione, shebang, pattern), grammatica (tree-sitter o inferita, con punteggio), UAST mapping (tabella nativa -> universale), idiomi, trappole, esempi canonici, benchmark, versione, data, provenienza. Rimando a SPEC-06 (KB).

### Sezione 10: Decisioni aperte
- Linguaggio di implementazione (Python? Node? Rust?) aperta
- Parser per inferenza: Earley proprio vs libreria
- Dove gira tree-sitter: bindings nativi vs WASM
- UAST: schema proprio (ispirato Babelfish) vs adozione YASA-UAST
- Soglie di confidenza: da calibrare
- Alternative scartate: difetti... (es. "usare solo LLM senza parser di verifica" scartato perché non verifica; "solo grammar prompting" senza ciclo di correzione; "UAST come AST puro senza ruoli"; "uso cloud obbligatorio" scartato per privacy)

Ora, scrivo il documento. Deve essere lungo, minimo 400 righe. Conto di arrivare a ~700-900 righe. Scrivo con attenzione: niente em dash, niente emoji. Italiano semplice.

Nota: il PROGETTO dice "UAST minimo (10-15 etichette universali)" nella Fase 1, ma il documento richiede 20-30 etichette. Va bene, la spec può espandere (livello più ambizioso). Posso notare che la versione minima fase 1 è 15, poi estensione a 28. In realtà meglio: elenco 28 etichette complete, marcando un sottoinsieme "nucleo Fase 1" (15) e il resto come estensione. Così coerente col progetto.

Verifico se esiste la cartella docs.

Poi scrivo il file.

Per l'esempio TASKFLOW, 5 righe di esempio. Definiamo il DSL:

```
task pulisci
  file = ignora_vuote("app.log")
  per ogni riga in file
    se riga contiene "ERROR"
      scrivi riga in "errori.txt"
```

Hmm, 5 righe: task + 4. Ma l'indentazione come significante? Complica l'inferenza. Meglio un DSL con "end" esplicito o con struttura riga-per-riga. Per l'esempio di inferenza, un DSL a righe semplici è meglio.

Proposta TASKFLOW:
```
TASK report
READ "vendite.csv" INTO righe
FOR EACH riga IN righe
SUMMA riga.importo INTO totale
PRINT totale
```
5 righe. E i vocaboli: TASK <nome>, READ <stringa> INTO <nome>, FOR EACH <nome> IN <nome>, SUMMA <expr> INTO <nome>, PRINT <expr>.

Questo è carino perché: keyword maiuscole, nomi, stringhe, accesso a membro (riga.importo), espressioni.

O atteniamoci a qualcosa di leggermente più ricco con condizione, per mostrare IF. Magari:

```
TASK report
READ "vendite.csv" INTO righe
FOR EACH riga IN righe
  IF riga.importo > 100 THEN SUMMA riga.importo INTO totale
PRINT totale
```
Anche 5 righe. Indentazione presente (2 spazi) ma non necessaria se IF e THEN sono inline. La grammatica la tratta come whitespace. Bene.

Iterazione 1: il modello propone una BNF che si aspetta "READ INTO" ecc. ma fa un errore: usa `FOR EACH` definito come due token separati o sbaglia il nome del token `CNAME` vs `NAME` (come nell'esempio Kajal). Un errore realistico: definisce `IF` con condizione `CNAME > NUMBER` ma l'esempio ha `riga.importo` (membro), quindi il parser fallisce a riga 4, colonna dove c'è `>` dopo `riga.importo`. L'errore torna al modello. 

Errori tipici di Lark da citare: "Unexpected token at line 4 col 21. Expected one of: ..."

Iterazione 2: il modello corregge aggiungendo `member: NAME "." NAME`, ma introduce un secondo difetto: `SUMMA` scritto come `SUM` (perde la keyword esatta), quindi errore alla stessa riga su SUMMA. Iterazione 3: sistema. E magari anche un errore del tipo virgolette: `"vendite.csv"` gestito come STRING doppie e singole. Sto a 3 iterazioni, che soddisfa "almeno 2 iterazioni di correzione".

Inoltre: dopo il successo, validazione negativa: TASKFLOW esempio negativo `READ vendite.csv INTO righe` (senza virgolette) deve essere rifiutato. Se la grammatica non lo rifiuta, nuova iterazione o annotazione.

Devo anche includere: prompt esatto dato al modello (formato), formato della risposta con tag <grammar>...</grammar>.

### Formato UAST JSON per i tre programmi

Farò una tabella di mapping per il programma "distanza" + un esempio JSON abbreviato per Python. E tabelle per JS e C con le differenze. Più il mapping TASKFLOW.

### Modello di Comprensione JSON

Schema completo con tutti i campi e un esempio compilato. L'esempio: comprensione della funzione distanza in Python, o del programmino TASKFLOW. Facciamo il Modello per la funzione Python "distanza" che è più ricco di semantica. E magari un secondo mini-esempio per le frasi umane? No, tengo un esempio completo, con tutti i campi riempiti.

Includo anche: confidenza con sotto-punteggi e formula di aggregazione.

### Registro

Il registro delle comprensioni: JSONL, un record per evento (inferenza grammatica, correzione, comprensione completata), campi: timestamp, step, input_hash, iterazione, punteggio, esito. Coerente con WhyObliter style.

Ora scrivo. Prima verifico la cartella.

Titolo: SPEC-02 — Comprensione (Livello 1). 

Attenzione alla formattazione: niente trattini lunghi (—). Uso ":" o parentesi. Anche i trattini medi nei titoli? "SPEC-02" ok, è un trattino normale. Evito — (em dash) e – (en dash). Uso "-" solo in composti tipo "input/output", "pre/post", ok.

Scrivo il documento ora. Devo essere completo ma ordinato. Minimo 400 righe: punto a ~800-900 righe.

Un check: creo solo il file richiesto. Verifico se la dir docs esiste, e se non esiste... il tool write di solito crea le dir parent. Non posso creare dir con altri tool? Il vincolo: "scrivi SOLO il file ... Non creare ne' modificare nessun altro file." Creare la directory non è creare un file. Se write non crea le dir da solo, uso mkdir. Controllo prima.

Devo controllare se la cartella docs esiste.


[17/10 02:04:35] La cartella docs esiste. Controllo cosa c'è dentro (per capire se ci sono altre SPEC con cui allinearsi, tipo SPEC-06 citata).


[17/10 02:04:38] La cartella docs è vuota. Ok, scrivo la SPEC-02-COMPRENSIONE.md. Il documento deve essere molto dettagliato, minimo 400 righe. Scrivo ora.

Punti chiave:
- Italiano semplice, frasi corte
- Niente em dash, niente emoji
- Tabelle, esempi veri, formati esatti, algoritmi passo passo
- 10 sezioni obbligatorie

Faccio attenzione a: usare l'apostrofo semplice ('), non caratteri tipografici strani. Il resto del progetto usa apostrofi come '. Uso quello.

Scrivo un documento lungo, dettagliato, completo. Deve permettere a un altro agente di implementare la comprensione.

Struttura:

# SPEC-02 — Comprensione (Livello 1 di WhyCode)

Intro breve: scopo del documento.

## 1. Scopo e flusso end-to-end
- Cosa fa il livello 1
- Schema dei passi (diagramma testo)
- Pipeline dettagliata: ricezione -> classificazione input -> studio -> UAST -> semantica -> Modello di Comprensione -> registro
- Tabella componenti con responsabilità

## 2. Input possibili e gestione
Tabelle per 5-6 casi. Per ciascuno: come si riconosce, pipeline, output, esempi.

## 3. Integrazione tree-sitter
- Cos'è, perché
- Caricamento grammatica esistente (grammar.js -> generate -> parser.c / wasm)
- Struttura albero concreto (node types, fields, byte ranges)
- Query tree-sitter per il mapping UAST
- Fallback quando manca grammatica (catena di fallback)

## 4. Inferenza grammaticale automatica
- Algoritmo passo passo (Kajal adattato), pseudocodice
- Prompt template
- Criteri di stop, limite iterazioni, non-convergenza
- Esempio TASKFLOW completo con 2+ iterazioni di correzione
- Esempi negativi (HyGenar)

## 5. UAST
- 28 etichette con definizioni (tabella)
- Attributi comuni
- Esempi mapping: Python, JavaScript, C (stesso programma) + TASKFLOW
- Regole di mapping

## 6. Modello di Comprensione
- Schema JSON campo per campo
- Esempio completo compilato

## 7. Robustezza al rumore
- Catalogo tipi di errore + strategie
- Protocollo di test multi-lingua (frasi IT, EN, ES scritte male)
- Criteri di superamento

## 8. Metriche
- Accuratezza, robustezza, copertura
- Come si misurano
- Formato registrazione (JSONL)

## 9. Scheda di studio di un linguaggio
- Cosa contiene, riferimento a SPEC-06

## 10. Decisioni aperte e alternative scartate

Conto le righe mentre scrivo, punto a oltre 400. Sì.

Dettagli da includere nell'esempio TASKFLOW. Invento un mini-DSL "TASKFLOW" con 5 righe di esempio:

```
task pulisci_log {
  input "app.log"
  filter line contains "ERROR"
  write "errori.txt"
}
```

Hmm, meglio qualcosa con più struttura per mostrare l'inferenza. Provo:

```
task pulisci_log
  input app.log
  keep riga contiene "ERROR"
  write errori.txt
end
```

5 righe. Con keyword diverse. Il parser fallirà alla prima iterazione, il modello corregge. Mostro iterazione 1: BNF proposta con errore (es. token CNAME usato come NAME, oppure "contiene" non gestito). L'errore tipico di Kajal: variabile CNAME usata al posto di NAME. Riproduco quel tipo di errore nell'esempio: la prima BNF dichiara `argomento: CNAME` ma la regola per CNAME non esiste, o c'è mismatch.

Meglio simulare un errore realistico: la prima BNF non gestisce la parola "contiene" (la tratta come errore), quindi il parse della riga 3 fallisce con "Unexpected token 'contiene' at line 3". Il modello riceve l'errore e corregge: aggiunge la regola filtro. Iterazione 2: la BNF corregge "contiene" ma sbaglia la keyword "keep" (la scrive "keep_" o dimentica lo spazio o gestisce male il pattern fra virgolette), errore nuovo: "Expected STRING at line 3". Il modello corregge di nuovo: iterazione 3 passa. Mostro 2 iterazioni di correzione complete (iterazione 1 -> errore -> iterazione 2 -> passa oppure iterazione 2 -> secondo errore -> iterazione 3; l'utente chiede "almeno 2 iterazioni di correzione", quindi mostro almeno due cicli di correzione; faccio: iterazione 1 fallisce, iterazione 2 fallisce diversamente, iterazione 3 passa. Così ci sono 2 correzioni vere).

Per l'esempio completo: 5 righe di esempio TASKFLOW. Definisco il linguaggio:

```
TASK pulisci_log
INPUT "app.log"
PER OGNI riga IN INPUT
SE riga CONTIENE "ERROR" ALLORA SCRIVI riga > "errori.txt"
FINE
```

Questo è un po' artificioso. Proviamo qualcosa di più naturale, tipo un DSL di data cleaning:

```
TASK pulisci
READ "vendite.csv"
FILTER importo > 100
MAP importo * 1.22
WRITE "vendite_pulite.csv"
```

5 righe, keyword semplici, espressioni. Buono per l'inferenza. Ma "MAP importo * 1.22" è un po' ambiguo. Va bene, è un DSL inventato.

Vada per questo. Chiamiamolo TASKFLOW:

```
TASK pulisci
READ "vendite.csv"
FILTER riga.importo > 100
MAP riga.importo * 1.22 AS totale
WRITE "vendite_pulite.csv"
```

Hmm, "riga.importo" aggiunge membri. Forse semplifico:

```
TASK pulisci
READ "vendite.csv"
FILTER importo > 100
MAP totale = importo * 1.22
WRITE "vendite_pulite.csv"
```

Bene, 5 righe. Keyword: TASK, READ, FILTER, MAP, WRITE. Stringhe tra virgolette. Espressioni: confronto, assegnazione con moltiplicazione. Nomi: identificatori.

Prima BNF (iterazione 0/1) con errori: non gestisce "MAP totale = ..." (la regola map manca o ha forma sbagliata), e magari usa CNAME/NAME mismatch. Mostro l'errore del parser: "No terminal matches '=' in the map rule at line 4". Il modello corregge. Iterazione 2: ora gestisce MAP ma FILTER ha ">" fuori dalla grammatica (solo "<" gestito per errore). Errore: "Unexpected token '>' at line 3". Corregge. Iterazione 3: parse OK su tutte e 5 le righe. Poi test con esempi negativi (se disponibili): "READ vendite.csv" (senza virgolette) deve essere rifiutato. La grammatica passa anche questo se STRING è richiesto.

Ok. Scriviamo anche la BNF finale completa di TASKFLOW.

UAST: 20-30 etichette. Ne elenco 28:

1. FILE (unità sorgente)
2. IMPORT (import/include/require)
3. DECLARATION (dichiarazione di nome)
4. FUNCTION (definizione di funzione)
5. PARAMETER (parametro)
6. RETURN (ritorno)
7. CALL (chiamata)
8. ARGUMENT (argomento di chiamata)
9. VARIABLE (riferimento a variabile)
10. LITERAL (valore letterale)
11. ASSIGNMENT (assegnazione)
12. EXPRESSION (espressione generica)
13. OPERATOR (operatore aritmetico/logico/confronto)
14. CONDITION (condizione di un ramo o ciclo)
15. BRANCH (diramazione if/else)
16. LOOP (ciclo, con kinds for/while/foreach)
17. BREAK (uscita da ciclo)
18. CONTINUE (salto al giro successivo)
19. BLOCK (gruppo di istruzioni)
20. COMMENT (commento)
21. TYPE (tipo o annotazione di tipo)
22. CLASS (classe/struct/aggregato di dati e comportamento)
23. MEMBER (campo o metodo di una classe)
24. EXCEPTION (gestione errori: try/catch/except)
25. THROW (lanciare errore)
26. IO_EFFECT (effetto di lettura/scrittura esterna: file, rete, console)
27. MUTATION (modifica di stato)
28. EXIT (terminazione del programma)
29. CAST (conversione di tipo)
30. MACRO (definizione di macro, presente in C e simili)

Sono 30. Ok, dico "28 principali, 2 opzionali". Meglio tagliare a un numero pulito: ne metto 28 e lascio CAST e MACRO. Ok, 28 etichette, conto preciso:

1 FILE, 2 IMPORT, 3 DECLARATION, 4 FUNCTION, 5 PARAMETER, 6 RETURN, 7 CALL, 8 ARGUMENT, 9 VARIABLE, 10 LITERAL, 11 ASSIGNMENT, 12 EXPRESSION, 13 OPERATOR, 14 CONDITION, 15 BRANCH, 16 LOOP, 17 BREAK, 18 CONTINUE, 19 BLOCK, 20 COMMENT, 21 TYPE, 22 CLASS, 23 MEMBER, 24 EXCEPTION, 25 THROW, 26 IO_EFFECT, 27 MUTATION, 28 CAST. 

Bene, 28. Aggiungo anche MACRO? No, fermiamoci a 28 ma potrei aggiungere MACRO e EXIT come 29-30. L'utente chiede 20-30, quindi 28-30 va bene. Metto 30: aggiungo EXIT e MACRO. Definisco tutte con una riga di definizione + origine in ogni linguaggio.

Esempio dei tre programmi in Python, JS, C. Programma piccolo: legge un file, conta le righe non vuote, stampa il numero. Oppure: funzione che somma due numeri e la chiama. Meglio qualcosa con: funzione, parametri, variabile, ciclo, condizione, chiamata, IO. Uso lo stesso programma nei tre linguaggi:

```python
import sys

def conta_righe(percorso):
    n = 0
    with open(percorso) as f:
        for riga in f:
            if riga.strip():
                n = n + 1
    return n

print(conta_righe("app.log"))
```

JS (Node):
```javascript
import fs from "fs";

function contaRighe(percorso) {
  let n = 0;
  const righe = fs.readFileSync(percorso, "utf8").split("\n");
  for (const riga of righe) {
    if (riga.trim()) {
      n = n + 1;
    }
  }
  return n;
}

console.log(contaRighe("app.log"));
```

C:
```c
#include <stdio.h>

int conta_righe(const char* percorso) {
    FILE* f = fopen(percorso, "r");
    int n = 0;
    char riga[1024];
    while (fgets(riga, 1024, f)) {
        if (riga[0] != '\n' && riga[0] != '\0') {
            n = n + 1;
        }
    }
    fclose(f);
    return n;
}

int main(void) {
    printf("%d\n", conta_righe("app.log"));
    return 0;
}
```

Poi mostro il mapping UAST per ciascuno in forma tabellare + un albero UAST in JSON parziale per Python, e righe chiave per JS e C. L'utente chiede "TRE esempi di mapping: lo stesso piccolo programma scritto in Python, JavaScript e C, mappato a UAST. Più il mapping del mini-DSL TASKFLOW." Quindi per ognuno un albero o tabella di mapping. Farò per ciascuno: tabella "codice -> etichetta UAST", e per Python anche l'albero JSON completo parziale. Per JS e C le differenze rilevanti.

Modello di Comprensione: schema JSON campo per campo con tabelle, poi esempio completo compilato (per il programma conta_righe in Python o per TASKFLOW). Compilo per conteggio righe.

Robustezza rumore: catalogo con tabella: tipo errore, esempio, strategia. Protocollo test: frasi IT/EN/ES con errori, tabella, criterio superamento (>= 90% intenti corretti, 100% niente crash, ricaduta "non capito" onesta).

Metriche: definizioni, formule, come si misurano (golden set, esperimenti), formato registrazione JSONL.

Scheda di studio: campi, con rimando SPEC-06.

Decisioni aperte: formato BNF vs EBNF, Lark vs parser proprio, modello di default, soglie, alternative scartate (general-purpose parsing senza LLM, regex-only, ecc.)

Riguardo ai nomi dei file SPEC: il documento è SPEC-02, rimando a SPEC-06 per la KB. Coerente col compito.

Ora scrivo il file. Attenzione: niente em dash. Uso due punti e parentesi. Apostrofi normali. Niente emoji. Italiano semplice.

Lunghezza: punto a ~600-700 righe per sicurezza.

Sul tree-sitter: dettagli tecnici corretti. Tree-sitter: grammatiche scritte in grammar.js, generate con `tree-sitter generate` in parser.c, caricabili via binding nativi (node-tree-sitter, py-tree-sitter, rust tree-sitter). Albero concreto con nodi named/unnamed, fields, ranges (row, column, byte). Query language: S-expression, pattern tipo `(function_definition name: (identifier) @name)`. Error recovery: ERROR nodes e MISSING nodes. Incremental parsing: edit + reparse. WASM: grammatiche compilabili in .wasm per web-tree-sitter.

Fallback quando grammatica manca: 1) grammatica fornita dall'utente; 2) inferenza automatica (sezione 4); 3) parser solo-token (lexer euristico) per emergenza; 4) modalità "black box" (solo esempi I/O, nessuna sintassi).

L'algoritmo Kajal: 5 componenti: prompt builder, LLM, parser extractor (estrae grammatica da tag), lark parser, feedback loop fino a 10 iterazioni. Adatto: uso di tag <grammar>...</grammar>, few-shot con 3 coppie codice-grammatica, errore del parser come feedback.

HyGenar: esempi positivi + negativi, grammatica deve accettare tutti i positivi e rifiutare tutti i negativi; algoritmo genetico ibrido con LLM. In WhyCode: se ci sono esempi negativi, vengono usati come vincolo finale; se non ci sono, ne genero di plausibili? Attenzione: generare negativi automaticamente è rischioso (potrebbero essere validi). Meglio: negativi solo se forniti, o negativi "morfologici" evidenti (es. riga con caratteri strani). Ok.

Protocollo rumore: esempi concreti di frasi sbagliate in IT, EN, ES.

IT: "leggi il file e scrivi le righe vuote in un altro file" -> scritto male: "lege il fle e scrvi le rige vuote in un altro fle"
EN: "read the file and remove empty lines" -> "reed teh file and remoove emty lines"
ES: "lee el archivo y quita las lineas vacias" -> "le el archvo y kita las lineas vasias"

Mw: il modello deve produrre stesso intento normalizzato. Criterio: l'intento estratto deve contenere le azioni chiave (leggi file, rimuovi righe vuote, scrivi risultato) e i ruoli (input, output). Superamento: >= 85% frasi con intento corretto su 30 frasi (10 per lingua), zero crash, i casi non capiti dichiarati esplicitamente con confidenza < 0.5.

Metriche: 
- Accuratezza comprensione: percentuale di compiti in cui il Modello di Comprensione supera la verifica (test di round-trip o giudizio umano su golden set).
- Robustezza: Accuratezza(rumoroso) / Accuratezza(pulito), o delta.
- Copertura: percentuale di nodi dell'albero concreto mappati a un'etichetta UAST, peso per rilevanza.

Registrazione: file JSONL in E:\Dev\WhyCode\registro\comprensione.jsonl (rimando al formato del registro dei collassi). Ogni riga: evento, timestamp, input hash, lingua, metriche, esito.

Scheda di studio (sezione 9): campi: id lingua, nome, alias, come si riconosce (estensioni, shebang, pattern), grammatica (tipo: tree-sitter esistente / inferita BNF / fornita), parser, mapping UAST (tabella nativa -> universale), idiomi noti, trappole note, esempi canonici, contatore usi, ultima modifica, provenienza, confidenza. Rimando a SPEC-06 per storage.

Decisioni aperte (sezione 10): 
1. Formato grammatica interna: BNF puro vs EBNF vs formato Lark.
2. Parser: lark-like proprio in locale vs libreria.
3. Modello: quale WhyLocalLM minimo per il ciclo Kajal.
4. Numero iterazioni e soglie.
5. UAST: schema fisso vs estendibile.
6. Mapping: regole per-linguaggio a mano vs inferite.
Alternative scartate: regex-only (fragile), parsing universale GLR senza LLM (non studia), dump AST senza etichette (non universale), solo LLM senza parser (niente verifica, allucinazioni), grammatiche precaricate per tutti i linguaggi (contraddice il principio).

Scrivo ora. Farò il testo completo. Usare intestazioni markdown, tabelle, blocchi di codice.

Devo fare attenzione: l'utente ha detto "minimo 400 righe". Ci tengo sopra le 400, punto a 600+.

Anche: "Niente trattini lunghi (em dash): usa i due punti o le parentesi." Quindi evito "—". Anche en dash? "trattini lunghi" specifica em dash. Uso solo trattini brevi "-" per intervalli se serve. Nei titoli uso "SPEC-02" ok.

Vado.


[17/10 02:07:12] Il file è stato scritto. Ora verifico che sia stato scritto correttamente e conto le righe.


[17/10 02:07:20] Interessante: c'è un file PIANO-IMPLEMENTAZIONE.md che è apparso nella cartella docs. Ma non l'ho creato io. Quando ho listato la cartella prima era vuota. Aspetta, forse qualcun altro (Whyed o un altro agente) l'ha creato nel frattempo. Non l'ho creato io. Io ho scritto solo SPEC-02-COMPRENSIONE.md. Il vincolo era: scrivere SOLO il file SPEC-02-COMPRENSIONE.md. L'ho rispettato. Il PIANO-IMPLEMENTAZIONE.md è di qualcun altro, apparso nel frattempo (magari Whyed o un'altra sessione lo sta scrivendo in parallelo). Non lo tocco.

Il file SPEC-02-COMPRENSIONE.md ha 959 righe, minimo 400 rispettato. Ora devo fare un check di qualità: rileggere alcune parti per verificare che non ci siano em dash o emoji. Ho usato "->" e ":" ovunque. Nel documento ho scritto "1045" ... verifichiamo che non ci siano caratteri em dash. Cerco.


[17/10 02:07:25] Em dash e en dash: 0. Il check emoji è fallito per sintassi regex PowerShell (che non supporta \u{...}). Uso un check diverso: cerco caratteri non-ASCII nel file.


[17/10 02:07:28] Il documento è pulito: 0 em dash, 0 en dash, solo ASCII. 959 righe, minimo 400 rispettato. Ora devo consegnare il summary di massimo 6 righe.

Tutto fatto:
- Letto PROGETTO.md
- 3 ricerche web fatte (Kajal, HyGenar, UAST/Babelfish)
- Scritto solo E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md (959 righe)
- Nessun altro file toccato (PIANO-IMPLEMENTAZIONE.md apparso da altri, non mio)

Summary max 6 righe: cosa contiene e cosa è rimasto aperto.
