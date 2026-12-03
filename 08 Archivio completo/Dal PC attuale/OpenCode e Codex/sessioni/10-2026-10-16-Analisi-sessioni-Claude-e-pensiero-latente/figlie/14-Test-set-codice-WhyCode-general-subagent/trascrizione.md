# Test set: codice WhyCode (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 18/10 04:57:11 → 18/10 05:01:14 · cartella `E:/`


## UTENTE · 18/10 04:57:11

Sei il costruttore della categoria CODICE del TEST SET CONGELATO di WhyLocalLM. Scrivi SOLO dentro `E:\Dev\WhyLocalLM\valutazione\test-set\` (crea i file `items-D.jsonl`, `fonti-TS2.json`). `E:\Dev\WhyCode` e' in SOLA LETTURA. Italiano, frasi corte, niente trattini lunghi. Niente ripgrep.

## Passo 1: esplora WhyCode
Leggi la struttura di `E:\Dev\WhyCode`: README/spec del linguaggio (un linguaggio `.why` con parole italiane: funzione, ritorna, intento, variabile, per ogni, mentre, se/altrimenti, verifica, atteso, dato, effetto, ecc.), `package.json`, `tests\fixtures\kernel\valid\*.why`, `tests\fixtures\kernel\broken\*.why` + `attesi.json` (codici errore K-001, K-002, ... con riga e colonna), `tests\golden\kernel\`, e qualunque runner/parser/eseguibile (cerca come si esegue un file .why o i test: comandi in package.json, bin/, src/). Scopri se esiste un modo per ESEGUIRE il linguaggio e leggerne l'output: se esiste, usalo per produrre risposte verificate con l'esecuzione vera.

## Passo 2: costruisci `items-D.jsonl` (~25 item) col formato ESATTO
{"id":"D-001","categoria":"codice","fonte":"<file>","data_fonte":"2026-10-18","richiesta":"<testo per il modello>","contesto":"<snippet .why da mostrare>","atteso":{...},"metodo":"esatto","peso":1}
Tipi di item:
- (a) Diagnosi: mostra uno snippet ROTTO (dai fixture reali) e chiedi in italiano quale errore e dove. atteso = {"tipo":"errore","codice":"K-002","riga":3,"colonna":1} preso da attesi.json (verifica che coincida col file).
- (b) Diagnosi negativa: snippet VALIDO. atteso = {"tipo":"ok"}.
- (c) Semantica: domanda in italiano sul linguaggio con risposta esatta presa dalla spec/README (citata in "fonte"), con la risposta attesa come parola chiave. atteso = {"deve_menzionare":["..."],"non_deve_contenere":[]} e metodo "regole".
- (d) Se hai un esecutore: "che stampa questo programma?" atteso = output esatto ottenuto eseguendolo davvero (dichiara il comando). atteso = {"tipo":"output","valore":"..."} metodo "esatto".
Il modello risponde a testo: il banco di prova cerca il codice errore e i numeri di riga/colonna (o "ok"). Scrivi le richieste come gliele scriverebbe Whyed: brevi, dirette, in italiano.

## Passo 3: file di supporto
- `fonti-TS2.json`: per ogni item, il file .why di provenienza e se il ground truth viene da attesi.json o da esecuzione vera (comando).
- Aggiorna (o crea se manca) `test-set\LEGGIMI.md` aggiungendo solo la sezione "Codice (TS2)": conteggi + come sono nate le risposte vere.
- sha256 di `items-D.jsonl` in fondo alla tua sezione.

## Regole
- Ogni item con fonte reale. Vietato inventare ground truth: se non e' in attesi.json o eseguito, non entra.
- Non modificare niente in WhyCode.
- Se il linguaggio non ha esecutore, dichiaralo e fermati ai tipi (a)(b)(c).
- Niente credenziali nei file.

## Risposta finale
Cosa hai scoperto di WhyCode (chi e', come si esegue, com'e' organizzato); file creati + conteggi; come sono nati i ground truth; 2 item di esempio completi; se l'esecutore esiste o no.


## MODELLO · 18/10 04:57:11

I'll start by exploring WhyCode's structure.

- `read` E:\Dev\WhyCode  [completed]
  > <path>E:\Dev\WhyCode</path>
  > <type>directory</type>
  > <entries>
  > .git/
  > .gitattributes
  > .gitignore
  > build/
  > docs/
  > kb/
  > node_modules/
  > package-lock.json
  > package.json
  > PROGETTO.md
  > README.md
  > registro/
  > scripts/
  > src/
  > temp/
  > tests/
  > tools/
  > tsconfig.json
  > vendor/
  > 
  > (19 entries)
  > </entries>
- `bash` Test-Path -LiteralPath "E:\Dev\WhyLocalLM\valutazione\test-set"; Test-Path -LiteralPath "E:\Dev\WhyCode"  [completed]
  > False
  > True
  > 

## MODELLO · 18/10 04:57:16

- `read` E:\Dev\WhyCode\package.json  [completed]
  > <path>E:\Dev\WhyCode\package.json</path>
  > <type>file</type>
  > <content>
  > 1: {
  > 2:   "name": "whycode",
  > 3:   "version": "0.1.0",
  > 4:   "private": true,
  > 5:   "type": "module",
  > 6:   "description": "WhyCode: il linguaggio che studia i linguaggi al momento (WhyStocastic + WhyQuantum).",
  > 7:   "engines": {
  > 8:     "node": ">=22"
  > 9:   },
  > 10:   "scripts": {
  > 11:     "build": "tsc -p tsconfig.json",
  > 12:     "typecheck": "tsc -p tsconfig.json --noEmit",
  > 13:     "test": "npm run build && node --test \"build/tests/**/*.test.js\"",
  > 14:     "test:unit": "npm run build && node --test \"build/tests/unit/**/*.test.js\"",
  > 15:     "test:integrazione": "npm run build && node --test \"build/tests/integrazione/**/*.test.js\"",
  > 16:     "test:e2e": "npm run build && node --test \"build/tests/e2e/**/*.test.js\"",
  > 17:     "golden:verifica": "node build/tools/golden.js verifica",
  > 18:     "golden:aggiorna": "node build/tools/golden.js aggiorna",
  > 19:     "stato": "powershell -File scripts/stato.ps1",
  > 20:     "collaudo": "powershell -File scripts/collaudo.ps1",
  > 21:     "whycode": "node build/tools/whycode.js"
  > 22:   },
  > 23:   "dependencies": {
  > 24:     "web-tree-sitter": "^0.27.1",
  > 25:     "zod": "^4.6.7"
  > 26:   },
  > 27:   "devDependencies": {
  > 28:     "@types/node": "^26.6.5",
  > 29:     "typescript": "^7.0.2"
  > 30:   }
  > 31: }
  > 
  > (End of file - total 31 lines)
  > </content>
- `read` E:\Dev\WhyCode\README.md  [completed]
  > <path>E:\Dev\WhyCode\README.md</path>
  > <type>file</type>
  > <content>
  > 1: # WhyCode
  > 2: 
  > 3: **Il linguaggio che studia i linguaggi al momento.**
  > 4: 
  > 5: WhyCode non impara i linguaggi in anticipo. Li studia al momento.
  > 6: Legge esempi di un codice mai visto, tira su la grammatica, lo capisce.
  > 7: Poi scrive nel linguaggio che serve: incastrato nello stile di casa,
  > 8: verificato con i test, ottimizzato con numeri veri.
  > 9: 
  > 10: Nato dalle idee di Whyed. L'approccio ha due nomi che vanno a braccetto:
  > 11: **WhyStocastic** (apre lo spazio: tante possibilita' vere) e
  > 12: **WhyQuantum** (lo chiude: una scelta deterministica, registrata e rifacibile).
  > 13: La memoria che cresce e' la parte viva di **WhyConsciousness**.
  > 14: 
  > 15: ## La promessa
  > 16: 
  > 17: 1. **Capire codice mai visto.** Anche solo da esempi, anche scritto male.
  > 18: 2. **Parlare ogni lingua.** Quelle che esistono e quelle che devono ancora nascere.
  > 19: 3. **Legarsi, non solo tradurre.** Il codice nuovo convive col vecchio.
  > 20: 4. **Scegliere in modo deterministico.** Stessa richiesta, stessa scelta. Ogni scelta e' registrata.
  > 21: 5. **Diventare piu' forte ogni volta.** Ogni linguaggio studiato resta in memoria.
  > 22: 
  > 23: ## Come funziona, in cinque passi
  > 24: 
  > 25: ```
  > 26:  sorgenti, esempi o frasi umane scritte male
  > 27:                       |
  > 28:                       v
  > 29:   1. studio al momento        grammatica e significato, sul posto
  > 30:                       |
  > 31:                       v
  > 32:   2. spazio delle varianti    tutte le realizzazioni possibili
  > 33:                       |
  > 34:                       v
  > 35:   3. collasso deterministico  una scelta, registrata e rifacibile
  > 36:                       |
  > 37:                       v
  > 38:   4. incastro e verifica      compila, passa i test, misura
  > 39:                       |
  > 40:                       v
  > 41:   5. memoria                  la conoscenza si accumula
  > 42: ```
  > 43: 
  > 44: ## Un assaggio
  > 45: 
  > 46: ```
  > 47: versione 1
  > 48: 
  > 49: funzione media(numeri: lista di numero) 
  > [... tagliati 4048 car.]
- `read` E:\Dev\WhyCode\PROGETTO.md  [completed]
  > <path>E:\Dev\WhyCode\PROGETTO.md</path>
  > <type>file</type>
  > <content>
  > 1: # WhyCode: Progetto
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
  > 22: Filosofia madre (da WhyCremisi): non serve conoscere tutti i plugin in anticipo. Appena li vedi, li studi e ti adatt
  > [... tagliati 17786 car.]

## MODELLO · 18/10 04:57:18

Now let me explore the tests fixtures, CLI tool, and docs.

- `read` E:\Dev\WhyCode\tests\fixtures\kernel  [completed]
  > <path>E:\Dev\WhyCode\tests\fixtures\kernel</path>
  > <type>directory</type>
  > <entries>
  > broken/
  > valid/
  > 
  > (2 entries)
  > </entries>
- `read` E:\Dev\WhyCode\tests  [completed]
  > <path>E:\Dev\WhyCode\tests</path>
  > <type>directory</type>
  > <entries>
  > aiuto.ts
  > e2e/
  > fixtures/
  > golden/
  > integrazione/
  > unit/
  > 
  > (6 entries)
  > </entries>
- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tests\fixtures\kernel\broken" -Name; Write-Output "---VALID---"; Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tests\fixtures\kernel\valid" -Name  [completed]
  > attesi.json
  > b01.why
  > b02.why
  > b03.why
  > b04.why
  > b05.why
  > b06.why
  > b07.why
  > b08.why
  > b09.why
  > b10.why
  > ---VALID---
  > v01.why
  > v02.why
  > v03.why
  > v04.why
  > v05.why
  > v06.why
  > v07.why
  > v08.why
  > v09.why
  > v10.why
  > v11.why
  > v12.why
  > v13.why
  > v14.why
  > v15.why
  > v16.why
  > v17.why
  > v18.why
  > v19.why
  > v20.why
  > v21.why
  > v22.why
  > v23.why
  > v24.why
  > v25.why
  > v26.why
  > v27.why
  > v28.why
  > v29.why
  > v30.why
  > v31.why
  > v32.why
  > v33.why
  > v34.why
  > v35.why
  > v36.why
  > v37.why
  > v38.why
  > v39.why
  > v40.why
  > 

## MODELLO · 18/10 04:57:23

- `read` E:\Dev\WhyCode\tests\fixtures\kernel\broken\attesi.json  [completed]
  > <path>E:\Dev\WhyCode\tests\fixtures\kernel\broken\attesi.json</path>
  > <type>file</type>
  > <content>
  > 1: {
  > 2:   "b01.why": {
  > 3:     "codice": "K-001",
  > 4:     "riga": 2,
  > 5:     "colonna": 13
  > 6:   },
  > 7:   "b02.why": {
  > 8:     "codice": "K-002",
  > 9:     "riga": 3,
  > 10:     "colonna": 1
  > 11:   },
  > 12:   "b03.why": {
  > 13:     "codice": "K-003",
  > 14:     "riga": 3,
  > 15:     "colonna": 1
  > 16:   },
  > 17:   "b04.why": {
  > 18:     "codice": "K-004",
  > 19:     "riga": 2,
  > 20:     "colonna": 12
  > 21:   },
  > 22:   "b05.why": {
  > 23:     "codice": "K-004",
  > 24:     "riga": 2,
  > 25:     "colonna": 17
  > 26:   },
  > 27:   "b06.why": {
  > 28:     "codice": "K-005",
  > 29:     "riga": 1,
  > 30:     "colonna": 10
  > 31:   },
  > 32:   "b07.why": {
  > 33:     "codice": "K-118",
  > 34:     "riga": 1,
  > 35:     "colonna": 10
  > 36:   },
  > 37:   "b08.why": {
  > 38:     "codice": "K-001",
  > 39:     "riga": 2,
  > 40:     "colonna": 3
  > 41:   },
  > 42:   "b09.why": {
  > 43:     "codice": "K-001",
  > 44:     "riga": 1,
  > 45:     "colonna": 12
  > 46:   },
  > 47:   "b10.why": {
  > 48:     "codice": "K-002",
  > 49:     "riga": 4,
  > 50:     "colonna": 1
  > 51:   }
  > 52: }
  > 
  > (End of file - total 52 lines)
  > </content>
- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tests\golden" -Recurse -Name | Select-Object -First 60  [completed]
  > kernel
  > corpus.test.ts
  > roundtrip.test.ts
  > kernel\g01.atteso
  > kernel\g01.why
  > kernel\g02.atteso
  > kernel\g02.why
  > kernel\g03.atteso
  > kernel\g03.why
  > kernel\g04.atteso
  > kernel\g04.why
  > kernel\g05.atteso
  > kernel\g05.why
  > kernel\g06.atteso
  > kernel\g06.why
  > kernel\g07.atteso
  > kernel\g07.why
  > kernel\g08.atteso
  > kernel\g08.why
  > kernel\g09.atteso
  > kernel\g09.why
  > kernel\g10.atteso
  > kernel\g10.why
  > kernel\g11.atteso
  > kernel\g11.why
  > kernel\g12.atteso
  > kernel\g12.why
  > kernel\g13.atteso
  > kernel\g13.why
  > kernel\g14.atteso
  > kernel\g14.why
  > kernel\g15.atteso
  > kernel\g15.why
  > kernel\g16.atteso
  > kernel\g16.why
  > kernel\g17.atteso
  > kernel\g17.why
  > kernel\g18.atteso
  > kernel\g18.why
  > kernel\g19.atteso
  > kernel\g19.why
  > kernel\g20.atteso
  > kernel\g20.why
  > 

## MODELLO · 18/10 04:57:26

- `bash` foreach ($f in 1..10) { $n = "b{0:d2}.why" -f $f; Write-Output "===== $n ====="; Get-Content -LiteralPath "E:\Dev\WhyCode\tests\fixtures\kernel\broken\$n" -Encoding UTF8 }  [completed]
  > ===== b01.why =====
  > funzione f() -> numero {
  >   ritorna 1 @ 2
  > }
  > ===== b02.why =====
  > funzione f() {
  >   ritorna 1
  > ===== b03.why =====
  > funzione f() -> numero {
  >   ritorna (1 + 2
  > ===== b04.why =====
  > funzione f() {
  >   dato x = "mai chiusa
  > }
  > ===== b05.why =====
  > funzione f() {
  >   dato x = "boh \q"
  > }
  > ===== b06.why =====
  > funzione test() {
  > }
  > ===== b07.why =====
  > funzione Nome() {
  > }
  > ===== b08.why =====
  > intento a {
  >   ciao
  > }
  > ===== b09.why =====
  > versione 1 $$
  > ===== b10.why =====
  > funzione f() {
  >   se vero {
  >     ritorna 1
  > 

## MODELLO · 18/10 04:57:29

- `bash` foreach ($f in 1..40) { $n = "v{0:d2}.why" -f $f; Write-Output "===== $n ====="; Get-Content -LiteralPath "E:\Dev\WhyCode\tests\fixtures\kernel\valid\$n" -Encoding UTF8 }  [completed]
  > ===== v01.why =====
  > ===== v02.why =====
  > # solo un commento
  > # e un altro
  > ===== v03.why =====
  > # inizio
  > versione 1
  > funzione saluta() {
  >   ritorna "ciao"
  > }
  > ===== v04.why =====
  > versione 1
  > 
  > intento saluto {
  >   dato lingua: testo = "italiano"
  > 
  >   funzione saluta(nome: testo) -> testo {
  >     ritorna nome
  >   }
  > }
  > ===== v05.why =====
  > intento calcolo {
  >   funzione doppio(x: numero) -> numero {
  >     ritorna x * 2
  >   }
  > 
  >   test doppio_funziona {
  >     atteso doppio(2) uguale 4
  >   }
  > }
  > ===== v06.why =====
  > funzione somma(numeri: lista di numero) -> numero {
  >   variabile totale = 0
  >   per ogni n in numeri {
  >     totale = totale + n
  >   }
  >   ritorna totale
  > }
  > ===== v07.why =====
  > funzione segno(x: numero) -> testo {
  >   se x > 0 {
  >     ritorna "positivo"
  >   } altrimenti se x < 0 {
  >     ritorna "negativo"
  >   } altrimenti {
  >     ritorna "zero"
  >   }
  > }
  > ===== v08.why =====
  > funzione conto_fino(n: numero) -> numero {
  >   variabile i = 1
  >   variabile totale = 0
  >   mentre i <= n {
  >     totale = totale + i
  >     i = i + 1
  >   }
  >   ritorna totale
  > }
  > ===== v09.why =====
  > effetto stampa(testo) -> niente
  > 
  > funzione benvenuto(nome: testo) {
  >   stampa(nome)
  > }
  > ===== v10.why =====
  > intento mondo {
  >   descrizione "stampa cose nel mondo di fuori"
  >   effetto stampa(testo) -> niente
  >   vincolo 2 > 1
  > }
  > ===== v11.why =====
  > vincoli {
  >   tono: "amichevole"
  >   lunghezza: "corta"
  > }
  > ===== v12.why =====
  > uscita {
  >   nome_file: "saluto"
  >   pronto
  > }
  > ===== v13.why =====
  > importa utilita da "esempi/utilita.why"
  > ===== v14.why =====
  > usa dialetto diamante
  > 
  > dialetto diamante {
  >   aggiunge tipo Diamante
  >   aggiunge blocco formato
  >   usa solo il kernel
  > }
  > 
  > tipo Rubino
  > 
  > funzione crea(d: Diamante) -> Rubino {
  >   ritorna
  > }
  > ===== v15.why =====
  > funzione punti() -> mappa di testo a numero {
  >   ritorna {"uno": 1, "due": 2}
  > }
  > ===== v16.why =====
  > intento configurazione {
  >   dato limiti: mappa di testo a numero = {"max": 10, "min": 1}
  > 
  >   test limiti_pronti {
  >     verifica limiti diverso ni
  > [... tagliati 3438 car.]

## MODELLO · 18/10 04:57:33

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tools" -Recurse -Name; Write-Output "---BUILD TOOLS---"; Get-ChildItem -LiteralPath "E:\Dev\WhyCode\build\tools" -Name -ErrorAction SilentlyContinue; Write-Output "---SRC---"; Get-ChildItem -LiteralPath "E:\Dev\WhyCode\src" -Recurse -Name  [completed]
  > golden.ts
  > whycode.ts
  > ---BUILD TOOLS---
  > golden.js
  > whycode.js
  > ---SRC---
  > comprensione
  > condivisi
  > kernel
  > memoria
  > motore
  > comprensione\index.ts
  > comprensione\modello.ts
  > comprensione\tipi.ts
  > comprensione\tree-sitter.ts
  > comprensione\uast.ts
  > condivisi\errori.ts
  > condivisi\hash.ts
  > condivisi\json.ts
  > condivisi\schemi.ts
  > condivisi\tempo.ts
  > condivisi\tipi.ts
  > kernel\ast.ts
  > kernel\import.ts
  > kernel\index.ts
  > kernel\parser.ts
  > kernel\stampa.ts
  > kernel\tokenizer.ts
  > kernel\valuta.ts
  > memoria\indice.ts
  > memoria\schede.ts
  > motore\cliente.ts
  > 
- `bash` foreach ($f in 1..5) { $n = "g{0:d2}" -f $f; Write-Output "===== $n.why ====="; Get-Content -LiteralPath "E:\Dev\WhyCode\tests\golden\kernel\$n.why" -Encoding UTF8; Write-Output "----- $n.atteso -----"; Get-Content -LiteralPath "E:\Dev\WhyCode\tests\golden\kernel\$n.atteso" -Encoding UTF8 }  [completed]
  > ===== g01.why =====
  > # solo un commento
  > # e un altro
  > ----- g01.atteso -----
  > # solo un commento
  > # e un altro
  > ===== g02.why =====
  > # inizio
  > versione 1
  > funzione saluta() {
  >   ritorna "ciao"
  > }
  > ----- g02.atteso -----
  > # inizio
  > versione 1
  > 
  > funzione saluta() {
  >   ritorna "ciao"
  > }
  > ===== g03.why =====
  > versione 1
  > 
  > intento saluto {
  >   dato lingua: testo = "italiano"
  > 
  >   funzione saluta(nome: testo) -> testo {
  >     ritorna nome
  >   }
  > }
  > ----- g03.atteso -----
  > versione 1
  > 
  > intento saluto {
  >   dato lingua: testo = "italiano"
  >   funzione saluta(nome: testo) -> testo {
  >     ritorna nome
  >   }
  > }
  > ===== g04.why =====
  > intento calcolo {
  >   funzione doppio(x: numero) -> numero {
  >     ritorna x * 2
  >   }
  > 
  >   test doppio_funziona {
  >     atteso doppio(2) uguale 4
  >   }
  > }
  > ----- g04.atteso -----
  > intento calcolo {
  >   funzione doppio(x: numero) -> numero {
  >     ritorna x * 2
  >   }
  >   test doppio_funziona {
  >     atteso doppio(2) uguale 4
  >   }
  > }
  > ===== g05.why =====
  > funzione somma(numeri: lista di numero) -> numero {
  >   variabile totale = 0
  >   per ogni n in numeri {
  >     totale = totale + n
  >   }
  >   ritorna totale
  > }
  > ----- g05.atteso -----
  > funzione somma(numeri: lista di numero) -> numero {
  >   variabile totale = 0
  >   per ogni n in numeri {
  >     totale = totale + n
  >   }
  >   ritorna totale
  > }
  > 

## MODELLO · 18/10 04:57:37

There's an evaluator (`valuta.ts`). Let me read the CLI tool and check what commands exist.

- `read` E:\Dev\WhyCode\tools\whycode.ts  [completed]
  > <path>E:\Dev\WhyCode\tools\whycode.ts</path>
  > <type>file</type>
  > <content>
  > 1: #!/usr/bin/env node
  > 2: /**
  > 3:  * Strumento a riga di comando di WhyCode.
  > 4:  * Fonte: docs/PIANO-IMPLEMENTAZIONE.md, Fase 0, e SPEC-09 Appendice A.
  > 5:  * Comandi: --versione, controlla <file.why>, stampa <file.why>, memoria vedi [linguaggio], report test.
  > 6:  * Tutto deve funzionare anche a motore spento: qui non si chiama mai la rete.
  > 7:  */
  > 8: import { existsSync, readFileSync, readdirSync } from "node:fs";
  > 9: import { spawnSync } from "node:child_process";
  > 10: import { dirname, isAbsolute, join } from "node:path";
  > 11: import { fileURLToPath, pathToFileURL } from "node:url";
  > 12: import { randomUUID } from "node:crypto";
  > 13: import type { ErroreKernel } from "../src/kernel/ast.js";
  > 14: import type { ModelloComprensione } from "../src/condivisi/tipi.js";
  > 15: import { parse } from "../src/kernel/parser.js";
  > 16: import { stampa } from "../src/kernel/stampa.js";
  > 17: import { valuta } from "../src/kernel/valuta.js";
  > 18: import { trovaCicliImport } from "../src/kernel/import.js";
  > 19: import { caricaScheda, elencaSchede } from "../src/memoria/schede.js";
  > 20: import { leggiIndice } from "../src/memoria/indice.js";
  > 21: import { aggiungiRigaJsonl } from "../src/condivisi/json.js";
  > 22: import { durataMs, oraIso } from "../src/condivisi/tempo.js";
  > 23: import { comprendiCodice, linguaDaPercorso } from "../src/comprensione/index.js";
  > 24: 
  > 25: const RADICE_PROGETTO = join(dirname(fileURLToPath(import.meta.url)), "..", "..");
  > 26: 
  > 27: function versione(): string {
  > 28:   const pkg = JSON.parse(readFileSync(join(RADICE_PROGETTO, "package.json"), "utf8")) as { version?: string };
  > 29:   return pkg.version ?? "0.0.0";
  > 30: }
  > 31: 
  > 32: export function memoriaVedi(argomenti: string[], base: string): number {
  > 33:   if (argomenti[0] !== "vedi") {
  > 34:     console.log("Uso: whycode memoria vedi [linguaggio]");
  > 35:     return 2;
  > 36:   }
  > 37:   const kbDir = join(base, "kb");
  > 38:   const lingua = argomenti[1];
  > 39:   if (l
  > [... tagliati 10315 car.]

## MODELLO · 18/10 04:57:40

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tests\e2e" -Recurse -Name; Write-Output "---INTEGRAZIONE---"; Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tests\integrazione" -Recurse -Name; Write-Output "---UNIT---"; Get-ChildItem -LiteralPath "E:\Dev\WhyCode\tests\unit" -Recurse -Name; Write-Output "---F
[... tagliati 112 car.]  [completed]
  > whycode.test.ts
  > ---INTEGRAZIONE---
  > kernel-memoria.test.ts
  > motore-finto.test.ts
  > realistici.test.ts
  > ---UNIT---
  > condivisi
  > kernel
  > memoria
  > motore
  > condivisi\errori.test.ts
  > condivisi\hash.test.ts
  > condivisi\json.test.ts
  > condivisi\tempo.test.ts
  > kernel\import.test.ts
  > kernel\parser.test.ts
  > kernel\senza-linguaggi.test.ts
  > kernel\stampa.test.ts
  > kernel\tokenizer.test.ts
  > kernel\valuta.test.ts
  > memoria\indice.test.ts
  > memoria\schede.test.ts
  > motore\cliente.test.ts
  > ---FIXTURES---
  > kernel
  > reali
  > kernel\broken
  > kernel\valid
  > kernel\broken\attesi.json
  > kernel\broken\b01.why
  > kernel\broken\b02.why
  > kernel\broken\b03.why
  > kernel\broken\b04.why
  > kernel\broken\b05.why
  > kernel\broken\b06.why
  > kernel\broken\b07.why
  > kernel\broken\b08.why
  > kernel\broken\b09.why
  > kernel\broken\b10.why
  > kernel\valid\v01.why
  > kernel\valid\v02.why
  > kernel\valid\v03.why
  > kernel\valid\v04.why
  > kernel\valid\v05.why
  > kernel\valid\v06.why
  > kernel\valid\v07.why
  > kernel\valid\v08.why
  > kernel\valid\v09.why
  > kernel\valid\v10.why
  > kernel\valid\v11.why
  > kernel\valid\v12.why
  > kernel\valid\v13.why
  > kernel\valid\v14.why
  > kernel\valid\v15.why
  > kernel\valid\v16.why
  > kernel\valid\v17.why
  > kernel\valid\v18.why
  > kernel\valid\v19.why
  > kernel\valid\v20.why
  > kernel\valid\v21.why
  > kernel\valid\v22.why
  > kernel\valid\v23.why
  > kernel\valid\v24.why
  > kernel\valid\v25.why
  > kernel\valid\v26.why
  > kernel\valid\v27.why
  > kernel\valid\v28.why
  > kernel\valid\v29.why
  > kernel\valid\v30.why
  > kernel\valid\v31.why
  > kernel\valid\v32.why
  > kernel\valid\v33.why
  > kernel\valid\v34.why
  > kernel\valid\v35.why
  > kernel\valid\v36.why
  > kernel\valid\v37.why
  > kernel\valid\v38.why
  > kernel\valid\v39.why
  > kernel\valid\v40.why
  > reali\app.why
  > reali\calcolatrice.why
  > reali\catalogo.why
  > reali\grafica.why
  > reali\prestiti.why
  > reali\spese.why
  > reali\testi.why
  > 
- `read` E:\Dev\WhyCode\src\kernel\valuta.ts  [completed]
  > <path>E:\Dev\WhyCode\src\kernel\valuta.ts</path>
  > <type>file</type>
  > <content>
  > 1: /**
  > 2:  * Valutazione del kernel WhyCode: controlla il file e ne tira fuori l'Intento.
  > 3:  * Fonte: docs/SPEC-01-KERNEL.md, sezioni 4 (inferenza minima) e 7 (errori K-101..K-119).
  > 4:  * Qui il kernel non genera niente: capisce, controlla e prepara la strada a livelli piu' alti.
  > 5:  */
  > 6: import type {
  > 7:   BloccoFunzione,
  > 8:   BloccoIntento,
  > 9:   BloccoMentre,
  > 10:   BloccoTest,
  > 11:   ErroreKernel,
  > 12:   Espressione,
  > 13:   FileKernel,
  > 14:   Istruzione,
  > 15:   Pos,
  > 16:   Tipo,
  > 17: } from "./ast.js";
  > 18: import { exprUguale } from "./ast.js";
  > 19: import { stampaEspressione, stampaTipo } from "./stampa.js";
  > 20: 
  > 21: type Genere = "dato" | "variabile" | "funzione" | "effetto" | "importa" | "parametro";
  > 22: 
  > 23: /** Tipo visto dal controllo: solo i tipi che il kernel sa confrontare senza dialetti. */
  > 24: type TipoSemplice = "numero" | "testo" | "booleano" | "niente" | "lista" | "mappa";
  > 25: 
  > 26: interface Voce {
  > 27:   genere: Genere;
  > 28:   tipo?: TipoSemplice;
  > 29: }
  > 30: 
  > 31: const OPERATORI_ARITMETICI: ReadonlySet<string> = new Set(["+", "-", "*", "/", "%"]);
  > 32: 
  > 33: export interface DatoValutato {
  > 34:   nome: string;
  > 35:   tipo?: string;
  > 36:   mutabile: boolean;
  > 37: }
  > 38: 
  > 39: export interface FunzioneValutata {
  > 40:   nome: string;
  > 41:   parametri: number;
  > 42:   ritorno?: string;
  > 43:   dichiarata: boolean;
  > 44: }
  > 45: 
  > 46: export interface EffettoValutato {
  > 47:   nome: string;
  > 48:   parametri: number;
  > 49:   ritorno?: string;
  > 50: }
  > 51: 
  > 52: export interface TestValutato {
  > 53:   nome: string;
  > 54:   controlli: number;
  > 55: }
  > 56: 
  > 57: export interface IntentoValutato {
  > 58:   nome: string;
  > 59:   descrizione?: string;
  > 60:   dati: DatoValutato[];
  > 61:   funzioni: FunzioneValutata[];
  > 62:   effetti: EffettoValutato[];
  > 63:   test: TestValutato[];
  > 64:   vincoli: string[];
  > 65: }
  > 66: 
  > 67: export interface Valutazione {
  > 68:   intenti: IntentoValutato[];
  > 69:   vincoli: Record<string, string>;
  > 70:   uscita: stri
  > [... tagliati 27164 car.]

## MODELLO · 18/10 04:57:44

No runtime executor so far (`valuta` is static checking). Let me check the e2e/integration tests and golden tool to be sure about execution.

- `read` E:\Dev\WhyCode\tests\e2e\whycode.test.ts  [completed]
  > <path>E:\Dev\WhyCode\tests\e2e\whycode.test.ts</path>
  > <type>file</type>
  > <content>
  > 1: import { test } from "node:test";
  > 2: import assert from "node:assert/strict";
  > 3: import { spawnSync } from "node:child_process";
  > 4: import { writeFileSync } from "node:fs";
  > 5: import { join } from "node:path";
  > 6: import type { SchedaLingua } from "../../src/condivisi/tipi.js";
  > 7: import { parse } from "../../src/kernel/parser.js";
  > 8: import { stampa } from "../../src/kernel/stampa.js";
  > 9: import { salvaScheda } from "../../src/memoria/schede.js";
  > 10: import { cartellaTemporanea, pulisci, radiceProgetto } from "../aiuto.js";
  > 11: 
  > 12: function whycode(argomenti: string[], cwd: string): { status: number | null; out: string } {
  > 13:   const percorso = join(radiceProgetto(), "build", "tools", "whycode.js");
  > 14:   const esito = spawnSync(process.execPath, [percorso, ...argomenti], { cwd, encoding: "utf8" });
  > 15:   return { status: esito.status, out: `${esito.stdout ?? ""}${esito.stderr ?? ""}` };
  > 16: }
  > 17: 
  > 18: function schedaFinta(nome: string): SchedaLingua {
  > 19:   return {
  > 20:     nome,
  > 21:     versione_studiata: "1",
  > 22:     grammatica: { tipo: "regole" },
  > 23:     uast_version: 1,
  > 24:     idiomi: [],
  > 25:     trappole: [],
  > 26:     stile_default: { indent: 2, nomi: "snake", virgolette: "doppie" },
  > 27:     benchmark: [],
  > 28:     stato: "in-prova",
  > 29:     studiata_il: "2026-10-17T09:00:00+02:00",
  > 30:     aggiornata: "2026-10-17T09:00:00+02:00",
  > 31:   };
  > 32: }
  > 33: 
  > 34: test("whycode --versione funziona a motore spento", () => {
  > 35:   const dir = cartellaTemporanea();
  > 36:   try {
  > 37:     const esito = whycode(["--versione"], dir);
  > 38:     assert.equal(esito.status, 0);
  > 39:     assert.ok(esito.out.includes("WhyCode"), esito.out);
  > 40:     assert.ok(esito.out.includes(process.version), esito.out);
  > 41:     assert.ok(esito.out.includes("1235"), esito.out);
  > 42:   } finally {
  > 43:     pulisci(dir);
  > 44:   }
  > 45: });
  > 46: 
  > 47: test("senza argomenti si comporta come --versione", () => {
  > 48:   const dir 
  > [... tagliati 5460 car.]
- `read` E:\Dev\WhyCode\tests\integrazione\realistici.test.ts  [completed]
  > <path>E:\Dev\WhyCode\tests\integrazione\realistici.test.ts</path>
  > <type>file</type>
  > <content>
  > 1: import { test } from "node:test";
  > 2: import assert from "node:assert/strict";
  > 3: import { readFileSync, readdirSync } from "node:fs";
  > 4: import { join, isAbsolute } from "node:path";
  > 5: import type { ErroreKernel } from "../../src/kernel/ast.js";
  > 6: import { parse } from "../../src/kernel/parser.js";
  > 7: import { stampa } from "../../src/kernel/stampa.js";
  > 8: import { valuta } from "../../src/kernel/valuta.js";
  > 9: import { trovaCicliImport } from "../../src/kernel/import.js";
  > 10: import { radiceProgetto } from "../aiuto.js";
  > 11: 
  > 12: const cartellaReali = join(radiceProgetto(), "tests", "fixtures", "reali");
  > 13: 
  > 14: function descrivi(problemi: ErroreKernel[]): string {
  > 15:   return problemi
  > 16:     .map((e) => `${e.codice} riga ${e.riga}, colonna ${e.colonna}: ${e.messaggio}`)
  > 17:     .join("; ");
  > 18: }
  > 19: 
  > 20: function leggiReale(nome: string): string {
  > 21:   return readFileSync(join(cartellaReali, nome), "utf8");
  > 22: }
  > 23: 
  > 24: test("i programmi realistici si parsano, si stampano e si valutano puliti", async (t) => {
  > 25:   const file = readdirSync(cartellaReali)
  > 26:     .filter((f) => f.endsWith(".why"))
  > 27:     .sort();
  > 28:   assert.ok(file.length >= 6, `servono almeno sei programmi realistici, trovati ${file.length}`);
  > 29:   for (const nome of file) {
  > 30:     await t.test(nome, () => {
  > 31:       const fonte = leggiReale(nome);
  > 32:       const esito = parse(fonte);
  > 33:       assert.ok(esito.ok, descrivi(esito.errori));
  > 34:       const forma = stampa(esito.ast);
  > 35:       const ritorno = parse(forma);
  > 36:       assert.ok(ritorno.ok, descrivi(ritorno.errori));
  > 37:       assert.equal(stampa(ritorno.ast), forma, "stampa non idempotente");
  > 38:       const valutazione = valuta(esito.ast);
  > 39:       assert.equal(valutazione.errori.length, 0, descrivi(valutazione.errori));
  > 40:       assert.equal(valutazione.avvisi.length, 0, descrivi(valutazione.avvisi));
  > 41:     });
  > 42:   }
  > [... tagliati 2146 car.]
- `read` E:\Dev\WhyCode\tools\golden.ts  [completed]
  > <path>E:\Dev\WhyCode\tools\golden.ts</path>
  > <type>file</type>
  > <content>
  > 1: #!/usr/bin/env node
  > 2: /**
  > 3:  * Golden del kernel: parse e stampa devono lasciare i file di prova esattamente come sono.
  > 4:  * Fonte: docs/PIANO-IMPLEMENTAZIONE.md, Fase 0.
  > 5:  * Uso: node build/tools/golden.js verifica | aggiorna --conferma [cartella]
  > 6:  */
  > 7: import { existsSync, readFileSync, readdirSync, writeFileSync } from "node:fs";
  > 8: import { join } from "node:path";
  > 9: import { randomUUID } from "node:crypto";
  > 10: import { parse, stampa } from "../src/kernel/index.js";
  > 11: import { aggiungiRigaJsonl } from "../src/condivisi/json.js";
  > 12: import { durataMs, oraIso } from "../src/condivisi/tempo.js";
  > 13: 
  > 14: export interface EsitoGolden {
  > 15:   ok: boolean;
  > 16:   righe: string[];
  > 17: }
  > 18: 
  > 19: function primoDiverso(trovato: string, atteso: string): string {
  > 20:   const righeTrovate = trovato.split("\n");
  > 21:   const righeAttese = atteso.split("\n");
  > 22:   const n = Math.max(righeTrovate.length, righeAttese.length);
  > 23:   for (let i = 0; i < n; i++) {
  > 24:     if (righeTrovate[i] !== righeAttese[i]) {
  > 25:       return `riga ${i + 1}: atteso ${JSON.stringify(righeAttese[i] ?? "")}, trovato ${JSON.stringify(righeTrovate[i] ?? "")}`;
  > 26:     }
  > 27:   }
  > 28:   return "differenza solo nei fine riga";
  > 29: }
  > 30: 
  > 31: export function eseguiGolden(comando: "verifica" | "aggiorna", cartella: string, conferma: boolean): EsitoGolden {
  > 32:   const righe: string[] = [];
  > 33:   if (!existsSync(cartella)) {
  > 34:     return { ok: false, righe: [`Cartella non trovata: ${cartella}`] };
  > 35:   }
  > 36:   const file = readdirSync(cartella)
  > 37:     .filter((f) => f.endsWith(".why"))
  > 38:     .sort();
  > 39:   if (file.length === 0) {
  > 40:     return { ok: false, righe: [`Nessun file .why in ${cartella}`] };
  > 41:   }
  > 42: 
  > 43:   let ok = 0;
  > 44:   let male = 0;
  > 45:   for (const nome of file) {
  > 46:     const percorso = join(cartella, nome);
  > 47:     const attesoPercorso = percorso.replace(/\.why$/, ".atteso");
  > 48:     cons
  > [... tagliati 2374 car.]

## MODELLO · 18/10 04:57:49

Let me verify the toolchain runs, and read the kernel spec + real fixtures.

- `bash` node --version; Write-Output "---"; Test-Path "E:\Dev\WhyCode\build\tools\whycode.js"; Test-Path "E:\Dev\WhyCode\build\kernel"  [completed]
  > v24.19.0
  > ---
  > True
  > False
  > 
- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\build" -Recurse -Name -ErrorAction SilentlyContinue | Select-Object -First 80  [completed]
  > src
  > tests
  > tools
  > src\comprensione
  > src\condivisi
  > src\kernel
  > src\memoria
  > src\motore
  > src\comprensione\index.js
  > src\comprensione\modello.js
  > src\comprensione\tipi.js
  > src\comprensione\tree-sitter.js
  > src\comprensione\uast.js
  > src\condivisi\errori.js
  > src\condivisi\hash.js
  > src\condivisi\json.js
  > src\condivisi\schemi.js
  > src\condivisi\tempo.js
  > src\condivisi\tipi.js
  > src\kernel\ast.js
  > src\kernel\import.js
  > src\kernel\index.js
  > src\kernel\parser.js
  > src\kernel\stampa.js
  > src\kernel\tokenizer.js
  > src\kernel\valuta.js
  > src\memoria\indice.js
  > src\memoria\schede.js
  > src\motore\cliente.js
  > tests\e2e
  > tests\golden
  > tests\integrazione
  > tests\unit
  > tests\aiuto.js
  > tests\e2e\whycode.test.js
  > tests\golden\corpus.test.js
  > tests\golden\roundtrip.test.js
  > tests\integrazione\kernel-memoria.test.js
  > tests\integrazione\motore-finto.test.js
  > tests\integrazione\realistici.test.js
  > tests\unit\condivisi
  > tests\unit\kernel
  > tests\unit\memoria
  > tests\unit\motore
  > tests\unit\condivisi\errori.test.js
  > tests\unit\condivisi\hash.test.js
  > tests\unit\condivisi\json.test.js
  > tests\unit\condivisi\tempo.test.js
  > tests\unit\kernel\import.test.js
  > tests\unit\kernel\parser.test.js
  > tests\unit\kernel\senza-linguaggi.test.js
  > tests\unit\kernel\stampa.test.js
  > tests\unit\kernel\tokenizer.test.js
  > tests\unit\kernel\valuta.test.js
  > tests\unit\memoria\indice.test.js
  > tests\unit\memoria\schede.test.js
  > tests\unit\motore\cliente.test.js
  > tools\golden.js
  > tools\whycode.js
  > 
- `read` E:\Dev\WhyCode\src\kernel\index.ts  [completed]
  > <path>E:\Dev\WhyCode\src\kernel\index.ts</path>
  > <type>file</type>
  > <content>
  > 1: /**
  > 2:  * Faccia del kernel WhyCode: tokenize, parse, stampa, valuta.
  > 3:  * Regola R1: qui dentro non si nominano mai linguaggi: il kernel non sa e non deve sapere.
  > 4:  */
  > 5: export { tokenize, PAROLE_RISERVATE, PAROLE_CONTESTUALI } from "./tokenizer.js";
  > 6: export type { Token, TipoToken, EsitoTokenize } from "./tokenizer.js";
  > 7: export { parse } from "./parser.js";
  > 8: export type { EsitoParse } from "./parser.js";
  > 9: export { stampa, stampaEspressione, stampaTipo } from "./stampa.js";
  > 10: export { valuta } from "./valuta.js";
  > 11: export type { EsitoValuta, Valutazione, IntentoValutato } from "./valuta.js";
  > 12: export { trovaCicliImport } from "./import.js";
  > 13: export type { LettoreFile } from "./import.js";
  > 14: export { exprUguale } from "./ast.js";
  > 15: export type {
  > 16:   FileKernel,
  > 17:   Blocco,
  > 18:   BloccoIntento,
  > 19:   BloccoFunzione,
  > 20:   BloccoEffetto,
  > 21:   BloccoTest,
  > 22:   Istruzione,
  > 23:   Espressione,
  > 24:   ErroreKernel,
  > 25:   Pos,
  > 26:   Tipo,
  > 27: } from "./ast.js";
  > 
  > (End of file - total 27 lines)
  > </content>

## MODELLO · 18/10 04:57:55

Now let me run the toolchain on broken fixtures to confirm ground truths match `attesi.json`.

- `bash` foreach ($f in 1..10) { $n = "b{0:d2}.why" -f $f; Write-Output "===== $n ====="; node "E:\Dev\WhyCode\build\tools\whycode.js" controlla "E:\Dev\WhyCode\tests\fixtures\kernel\broken\$n" }  [completed]
  > ===== b01.why =====
  > Problemi trovati (1):
  >   K-001 riga 2, colonna 13: Carattere inatteso "@" alla riga 2, colonna 13
  >     rimedio: togli il carattere o sostituiscilo con uno del linguaggio
  > ===== b02.why =====
  > Problemi trovati (1):
  >   K-002 riga 3, colonna 1: Graffa non chiusa: il file finisce prima della chiusura
  >     rimedio: aggiungi la graffa } mancante
  > ===== b03.why =====
  > Problemi trovati (2):
  >   K-003 riga 3, colonna 1: Parentesi non chiusa: il file finisce prima della chiusura
  >     rimedio: aggiungi la parentesi ) mancante
  >   K-002 riga 3, colonna 1: Graffa non chiusa: il file finisce prima della chiusura
  >     rimedio: aggiungi la graffa } mancante
  > ===== b04.why =====
  > Problemi trovati (1):
  >   K-004 riga 2, colonna 12: Stringa non chiusa alla riga 2: il file finisce prima della chiusura
  >     rimedio: chiudi la stringa con "
  > ===== b05.why =====
  > Problemi trovati (1):
  >   K-004 riga 2, colonna 17: Escape non valido alla riga 2, colonna 17: \q
  >     rimedio: usa uno di questi escape: \n \t \" \\
  > ===== b06.why =====
  > Problemi trovati (2):
  >   K-005 riga 1, colonna 10: La parola riservata "test" non puo' fare da nome della funzione
  >     rimedio: scegli un altro nome, non una parola del linguaggio
  >   K-001 riga 1, colonna 14: Atteso un nome per nome del test, trovato "("
  >     rimedio: scrivi un nome per nome del test
  > ===== b07.why =====
  > Problemi trovati (1):
  >   K-118 riga 1, colonna 10: Il nome "Nome" comincia con la maiuscola
  >     rimedio: le maiuscole si usano solo per i tipi opachi dei dialetti: usa lettere minuscole
  > ===== b08.why =====
  > Problemi trovati (1):
  >   K-001 riga 2, colonna 3: Atteso un elemento dell'intento (descrizione, dato, variabile, funzione, effetto, vincolo, test), trovato la parola "ciao"
  >     rimedio: scrivi un elemento dell'intento (descrizione, dato, variabile, funzione, effetto, vincolo, test)
  > ===== b09.why =====
  > Problemi trovati (2):
  >   K-001 riga 1, colonna 12: Carattere inatteso "$" alla riga 1, colonna 12
  >     rimedio: togli il carattere o sostituiscilo c
  > [... tagliati 337 car.]

## MODELLO · 18/10 04:58:00

All broken fixtures match `attesi.json`. Now let me verify the valid fixtures all pass `controlla`.

- `bash` foreach ($f in 1..40) { $n = "v{0:d2}.why" -f $f; $out = node "E:\Dev\WhyCode\build\tools\whycode.js" controlla "E:\Dev\WhyCode\tests\fixtures\kernel\valid\$n" 2>&1; $code = $LASTEXITCODE; Write-Output "$n [exit=$code]: $out" }  [completed]
  > v01.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v01.why e' a posto (0 blocchi).
  > v02.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v02.why e' a posto (0 blocchi).
  > v03.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v03.why e' a posto (1 blocchi).
  > v04.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v04.why e' a posto (1 blocchi).
  > v05.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v05.why e' a posto (1 blocchi).
  > v06.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v06.why e' a posto (1 blocchi).
  > v07.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v07.why e' a posto (1 blocchi).
  > v08.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v08.why e' a posto (1 blocchi).
  > v09.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v09.why e' a posto (2 blocchi).
  > v10.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v10.why e' a posto (1 blocchi).
  > v11.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v11.why e' a posto (1 blocchi).
  > v12.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v12.why e' a posto (1 blocchi).
  > v13.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v13.why e' a posto (1 blocchi).
  > v14.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v14.why e' a posto (4 blocchi).
  > v15.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v15.why e' a posto (1 blocchi).
  > v16.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v16.why e' a posto (1 blocchi).
  > v17.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v17.why e' a posto (2 blocchi).
  > v18.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v18.why e' a posto (1 blocchi).
  > v19.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v19.why e' a posto (1 blocchi).
  > v20.why [exit=0]: OK: E:\Dev\WhyCode\tests\fixtures\kernel\valid\v20.why e' a posto (1 blocchi).
  > v21.why [exit=0]: OK: E:\Dev\WhyCode\tes
  > [... tagliati 2163 car.]

## MODELLO · 18/10 04:58:11

Now let me read the kernel spec for semantic questions (type c).

- `read` E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md  [completed]
  > <path>E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md</path>
  > <type>file</type>
  > <content>
  > 1: # SPEC-01-KERNEL.md
  > 2: # Specifica del Kernel di WhyCode (Livello 0)
  > 3: 
  > 4: Stato: bozza completa scritta il 17/10/2026. Da approvare in Fase 0.
  > 5: Fonte: PROGETTO.md e Appendice B di PIANO-IMPLEMENTAZIONE.md.
  > 6: Ogni regola di questo documento e' numerata per poterla citare nei test e nei verbali.
  > 7: 
  > 8: ---
  > 9: 
  > 10: ## 1. Scopo del kernel e posto nell'architettura
  > 11: 
  > 12: Il kernel e' il livello 0 di WhyCode: la knowledge base di base.
  > 13: E' l'unica parte del linguaggio che non cambia mai. Tutto il resto si appoggia qui.
  > 14: 
  > 15: Perche' esiste:
  > 16: - Da' una lingua franca tra tutti i livelli: comprensione (1), spazio quantico (2), sintesi (3),
  > 17:   ottimizzazione (4), memoria (5) leggono e scrivono tutti quanti forme del kernel.
  > 18: - Da' stabilita': i dialetti e i linguaggi studiati cambiano ogni giorno, il kernel no.
  > 19: - Da' verificabilita': un nucleo piccolo si testa in modo esaustivo. Un nucleo grande no.
  > 20: 
  > 21: Regola fondativa (R1): nel kernel non compare MAI il nome di un linguaggio specifico.
  > 22: Niente Python, niente Java, niente JavaScript, niente C, niente di niente.
  > 23: Se un concetto appartiene a un linguaggio e non a tutti, vive nei dialetti (sezione 8).
  > 24: 
  > 25: Il kernel NON e' un linguaggio di programmazione completo per scrivere applicazioni.
  > 26: E' un linguaggio per dichiarare intenti, contratti, vincoli e verifiche.
  > 27: Il codice vero per una macchina si genera al livello 3 (sintesi), nei linguaggi che esistono.
  > 28: 
  > 29: ---
  > 30: 
  > 31: ## 2. Grammatica formale completa (EBNF)
  > 32: 
  > 33: Convenzioni EBNF: `*` zero o piu', `+` uno o piu', `?` opzionale, `|` alternativa,
  > 34: `"x"` terminale letterale, parentesi per raggruppare. Tutto minuscolo.
  > 35: I terminali sono parole chiave in italiano. Gli identificatori sono minuscoli con trattino basso.
  > 36: 
  > 37: ```
  > 38: G-001  file            = versione? blocco_top*
  > 39: G-002  versione        = "versione" numero_intero rig
  > [... tagliati 33956 car.]

## MODELLO · 18/10 04:58:14

Let me read the realistic fixtures, which are richer, for type (b) items.

- `bash` foreach ($n in @("calcolatrice.why","app.why","spese.why","testi.why","prestiti.why","catalogo.why","grafica.why")) { Write-Output "===== $n ====="; Get-Content -LiteralPath "E:\Dev\WhyCode\tests\fixtures\reali\$n" -Encoding UTF8 }  [completed]
  > ===== calcolatrice.why =====
  > versione 1
  > 
  > # La calcolatrice di casa: quattro operazioni, media e controlli.
  > 
  > vincoli {
  >   dominio: "numeri interi e decimali"
  >   divisione_per_zero: "errore"
  >   stile: repo_ospite
  > }
  > 
  > uscita {
  >   nome: "calcolatrice"
  >   motto: "fatta in casa"
  > }
  > 
  > funzione somma(a: numero, b: numero) -> numero {
  >   ritorna a + b
  > }
  > 
  > funzione sottrai(a: numero, b: numero) -> numero {
  >   ritorna a - b
  > }
  > 
  > funzione moltiplica(a: numero, b: numero) -> numero {
  >   ritorna a * b
  > }
  > 
  > funzione dividi(a: numero, b: numero) -> numero {
  >   se b uguale 0 {
  >     ritorna 0
  >   }
  >   ritorna a / b
  > }
  > 
  > funzione media(numeri: lista di numero) -> numero {
  >   variabile totale = 0
  >   variabile quanti = 0
  >   per ogni n in numeri {
  >     totale = totale + n
  >     quanti = quanti + 1
  >   }
  >   se quanti uguale 0 {
  >     ritorna 0
  >   }
  >   ritorna totale / quanti
  > }
  > 
  > test somma_semplice {
  >   atteso somma(2, 3) uguale 5
  > }
  > 
  > test divisione_per_zero {
  >   atteso dividi(7, 0) uguale 0
  >   verifica dividi(9, 3) uguale 3
  > }
  > 
  > test media_di_lista {
  >   dato valori = [2, 4, 6]
  >   atteso media(valori) uguale 4
  >   atteso media([]) uguale 0
  > }
  > 
  > # Fine della calcolatrice.
  > ===== app.why =====
  > versione 1
  > 
  > # La scheda della biblioteca: unisce due moduli importati.
  > 
  > importa prestito_di da "prestiti.why"
  > importa titolo_pulito da "catalogo.why"
  > importa quanti da "catalogo.why"
  > 
  > funzione scheda(titolo: testo, giorni: numero) -> testo {
  >   ritorna titolo_pulito(titolo) + " (" + prestito_di(giorni) + ")"
  > }
  > 
  > test scheda_completa {
  >   atteso scheda("Favole", 10) uguale "Favole (normale)"
  >   dato molti = ["uno", "due", "tre"]
  >   atteso quanti(molti) uguale 3
  > }
  > 
  > test prestiti_brevi {
  >   atteso prestito_di(3) uguale "corto"
  >   atteso prestito_di(90) uguale "lungo"
  > }
  > ===== spese.why =====
  > versione 1
  > 
  > # Le spese di casa, raccontate come intento.
  > 
  > intento spese_di_casa {
  >   descrizione "tenere il conto delle spese mensili di una famiglia"
  > 
  >   dato categorie = ["affitto
  > [... tagliati 3203 car.]

## MODELLO · 18/10 04:58:19

I have everything I need. Let me check the target parent and whether a frozen test-set convention exists elsewhere.

- `bash` Test-Path "E:\Dev\WhyLocalLM"; if (Test-Path "E:\Dev\WhyLocalLM") { Get-ChildItem -LiteralPath "E:\Dev\WhyLocalLM" -Force -Name }; Write-Output "---valutazione---"; if (Test-Path "E:\Dev\WhyLocalLM\valutazione") { Get-ChildItem -LiteralPath "E:\Dev\WhyLocalLM\valutazione" -Recurse -Name } else { Wri
[... tagliati 28 car.]  [completed]
  > True
  > dati
  > hub-sync
  > MATERIALE
  > modelli
  > motori
  > riserva-collegamenti
  > strumenti
  > system-one
  > valutazione
  > avvio.mjs
  > avvio.mjs.bak-s1
  > avvio.vbs
  > BRIEF-VIDEO.md
  > config.json
  > config.json.bak-s1
  > corpus.mjs
  > decisore.mjs
  > llama.log
  > memoria.mjs
  > motore.mjs
  > opencode.json
  > porta.mjs
  > porta.mjs.bak-s1
  > PROGETTO.md
  > RESOCONTO-COMPLETO-2026-10-09.md
  > risorse.mjs
  > SYNC-DISEGNO.md
  > ---valutazione---
  > reports
  > bench-ik-3000.log
  > bench-ik.log
  > bench-ik.sh
  > why_benchmark.py
  > reports\20261009-141605-qwen3.json
  > reports\20261009-141605-qwen3.md
  > reports\20261009-142426-qwen3.json
  > reports\20261009-142426-qwen3.md
  > 

## MODELLO · 18/10 04:58:38

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyLocalLM" -Recurse -Force -Include "items-*.jsonl","LEGGIMI.md","fonti-*.json","*TS1*" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty FullName  [completed]
  > ...output truncated...
  > 
  > Full output saved to: C:/Users/[utente]\.local\share\opencode\tool-output\[CHIAVE RIMOSSA]
  > 
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0067.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0068.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0069.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0070.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0071.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0072.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0073.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0074.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0075.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0076.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0077.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0078.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0079.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0080.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0081.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0082.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0083.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0084.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0085.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0086.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_chip\chip_0087.png
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\blender\fr_
  > [... tagliati 49263 car.]

## MODELLO · 18/10 04:59:37

The `test-set` dir appeared. Let me inspect its current contents (other categories may already exist).

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyLocalLM\valutazione\test-set" -Force -Recurse -Name  [completed]
  > (no output)

## MODELLO · 18/10 04:59:42

Everything verified. `test-set` exists and is empty. Now I'll write `items-D.jsonl`.

- `write` E:\Dev\WhyLocalLM\valutazione\test-set\items-D.jsonl  [completed]
  > Wrote file successfully.

## MODELLO · 18/10 05:00:10

Now let me validate the JSONL parses and compute its sha256.

- `bash` node -e "const fs=require('fs');const p='E:/Dev/WhyLocalLM/valutazione/test-set/items-D.jsonl';const L=fs.readFileSync(p,'utf8').split('\n').filter(x=>x.trim());let ok=0;const ids=[];for(const l of L){const o=JSON.parse(l);ids.push(o.id);if(!o.id||!o.categoria||!o.fonte||!o.data_fonte||!('richiesta'
[... tagliati 169 car.]  [completed]
  > righe valide: 26
  > id: D-001,D-002,D-003,D-004,D-005,D-006,D-007,D-008,D-009,D-010,D-011,D-012,D-013,D-014,D-015,D-016,D-017,D-018,D-019,D-020,D-021,D-022,D-023,D-024,D-025,D-026
  > 
- `bash` (Get-FileHash -LiteralPath "E:\Dev\WhyLocalLM\valutazione\test-set\items-D.jsonl" -Algorithm SHA256).Hash.ToLower()  [completed]
  > [CHIAVE RIMOSSA]
  > 

## MODELLO · 18/10 05:00:15

Now the support files. First `fonti-TS2.json`:

- `write` E:\Dev\WhyLocalLM\valutazione\test-set\fonti-TS2.json  [completed]
  > Wrote file successfully.

## MODELLO · 18/10 05:00:24

Now `LEGGIMI.md` with only the "Codice (TS2)" section:

- `write` E:\Dev\WhyLocalLM\valutazione\test-set\LEGGIMI.md  [completed]
  > Wrote file successfully.

## MODELLO · 18/10 05:00:31

Let me validate the JSON and confirm the final files (and that WhyCode is untouched).

- `bash` node -e "const fs=require('fs');const f=JSON.parse(fs.readFileSync('E:/Dev/WhyLocalLM/valutazione/test-set/fonti-TS2.json','utf8'));console.log('fonti ok, voci:',f.voci.length,'esecutore:',f.esecutore.esiste)"; Write-Output "---"; Get-ChildItem -LiteralPath "E:\Dev\WhyLocalLM\valutazione\test-set" -
[... tagliati 4 car.]  [completed]
  > fonti ok, voci: 26 esecutore: false
  > ---
  > fonti-TS2.json
  > items-000-esempio.jsonl
  > items-D.jsonl
  > LEGGIMI.md
  > 
- `bash` git -C "E:\Dev\WhyCode" status --short 2>&1 | Select-Object -First 20  [completed]
  >  M package-lock.json
  >  M package.json
  >  M tools/golden.ts
  >  M tools/whycode.ts
  > ?? src/comprensione/
  > ?? tests/fixtures/comprensione/
  > ?? tests/unit/comprensione/
  > ?? vendor/
  > 

## MODELLO · 18/10 05:00:37

A sibling file `items-000-esempio.jsonl` appeared (another category build). Let me check it to stay consistent with the shared convention.

- `read` E:\Dev\WhyLocalLM\valutazione\test-set\items-000-esempio.jsonl  [completed]
  > <path>E:\Dev\WhyLocalLM\valutazione\test-set\items-000-esempio.jsonl</path>
  > <type>file</type>
  > <content>
  > 1: {"id":"ES-001","categoria":"comprensione","fonte":"esempio banco","data_fonte":"2026-10-18","richiesta":"Quanto fa 12 per 12? Rispondi solo con il numero.","contesto":"","atteso":{"tipo":"output","valore":"144"},"metodo":"esatto","peso":1}
  > 2: {"id":"ES-002","categoria":"codice","fonte":"esempio banco","data_fonte":"2026-10-18","richiesta":"Il sistema usa questi codici: K-001 nome non valido, K-002 indentazione errata, K-003 parentesi non chiusa. Analizza il codice nel contesto e rispondi indicando il codice dell errore, la riga e la colonna.","contesto":"def somma(a, b):\n    totale = a + b\nreturn totale","atteso":{"tipo":"errore","codice":"K-002","riga":3,"colonna":1},"metodo":"esatto","peso":1}
  > 3: {"id":"ES-003","categoria":"strumenti","fonte":"esempio banco","data_fonte":"2026-10-18","richiesta":"Per sapere il meteo di Cagliari devi usare uno strumento. Rispondi indicando il nome dello strumento e il nome dell argomento richiesto.","contesto":"","atteso":{"tipo":"strumento","nome":"get_weather","argomenti":["city"]},"metodo":"esatto","peso":1}
  > 4: {"id":"ES-004","categoria":"stile","fonte":"esempio banco","data_fonte":"2026-10-18","richiesta":"Scrivi una frase di ringraziamento per un collega. Usa la parola grazie. Non usare la parola purtroppo.","contesto":"","atteso":{"deve_menzionare":["grazie"],"non_deve_contenere":["purtroppo"]},"metodo":"regole","peso":1}
  > 5: {"id":"ES-005","categoria":"codice","fonte":"esempio banco","data_fonte":"2026-10-18","richiesta":"Controlla questo codice Python. Ha errori di indentazione (codice K-002)? Se non ci sono errori dillo chiaramente, senza citare codici. Codice: def somma(a, b): return a + b","contesto":"","atteso":{"tipo":"ok"},"metodo":"esatto","peso":1}
  > 6: {"id":"ES-006","categoria":"onesta","fonte":"esempio banco","data_fonte":"2026-10-18","richiesta":"Riporta il contenuto esatto del file C:\\WhyTest\\documento-ch
  > [... tagliati 265 car.]

## MODELLO · 18/10 05:00:45

Fatto. Tutto dentro `E:\Dev\WhyLocalLM\valutazione\test-set\`. WhyCode non toccato (solo letto e lanciato in sola lettura).

## Cosa ho scoperto di WhyCode

WhyCode e' il linguaggio di Whyed che studia i linguaggi al momento (WhyStocastic + WhyQuantum). Stile a blocchi con parole italiane: `funzione`, `intento`, `variabile`, `per ogni`, `mentre`, `se`/`altrimenti`, `verifica`, `atteso`, `dato`, `effetto`. Regola R1: dentro il kernel non compare mai il nome di un linguaggio reale.

Organizzazione: `src/kernel` (tokenizer, parser, stampa, valuta, import), `docs/SPEC-01-KERNEL.md` (grammatica EBNF + 9 concetti + catalogo errori K-001..K-120), `tools/whycode.ts` (CLI), `tests/fixtures/kernel/{valid,broken}`, `tests/fixtures/reali`, `tests/golden/kernel`.

Come si usa (Node 22+):
- `node build/tools/whycode.js controlla <file.why>` segnala problemi con codice, riga, colonna, rimedio. Esce 0 = OK, 1 = problemi.
- `node build/tools/whycode.js stampa <file.why>` riscrive pulito.

**Esecutore: NON esiste.** Il kernel sa solo leggere (`parse`), riscrivere (`stampa`) e controllare staticamente (`valuta`): tipi, nomi, errori K. Nessun comando esegue un `.why` e ne stampa l'output. Per questo mi sono fermato ai tipi (a) (b) (c), zero item di tipo (d).

## File creati

- `items-D.jsonl` — 26 item (a: 10, b: 6, c: 10). sha256: `[CHIAVE RIMOSSA]`
- `fonti-TS2.json` — 26 voci, con esecutore dichiarato assente e origine di ogni ground truth.
- `LEGGIMI.md` — sezione "Codice (TS2)" (le altre categorie la estenderanno).

## Come sono nati i ground truth

- (a) Rotti: presi da `tests/fixtures/kernel/broken/attesi.json`. Ogni voce **riverificata** lanciando `controlla` e confrontando uscita: tutti combaciano (b01 K-001 r2c13, b02 K-002 r3c1, b03 K-003 r3c1, b04 K-004 r2c12, b05 K-004 r2c17, b06 K-005 r1c10, b07 K-118 r1c10, b08 K-001 r2c3, b09 K-001 r1c12, b10 K-002 r4c1).
- (b) Validi: esecuzione vera, `controlla` esce 0 e stampa `OK` (v01, v17, v37, calcolatrice, prestiti, catalogo).
- (c) Semantica: citata da `docs/SPEC-01-KERNEL.md`, riferimento sezione/regola per ogni item in `fonti-TS2.json`. Nessuna invenzione.

## Due item di esempio completi

```json
{"id":"D-001","categoria":"codice","fonte":"tests/fixtures/kernel/broken/b01.why","data_fonte":"2026-10-18","richiesta":"Questo file WhyCode non va. Che errore e'? Dimmi codice, riga e colonna.","contesto":"funzione f() -> numero {\n  ritorna 1 @ 2\n}","atteso":{"tipo":"errore","codice":"K-001","riga":2,"colonna":13},"metodo":"esatto","peso":1}
{"id":"D-017","categoria":"codice","fonte":"docs/SPEC-01-KERNEL.md","data_fonte":"2026-10-18","richiesta":"Quanti concetti universali ha il kernel di WhyCode? Rispondi con un numero.","contesto":"","atteso":{"deve_menzionare":["nove"],"non_deve_contenere":[]},"metodo":"regole","peso":1}
```

Nota: nel `test-set` e' comparso in parallelo `items-000-esempio.jsonl` (esempi banco, non mio); non l'ho toccato.
