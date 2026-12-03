# SPEC-01 Kernel linguaggio (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 17/10 02:03:46 → 17/10 02:13:45 · cartella `E:/`


## UTENTE · 17/10 02:03:46

Sei un progettista senior di linguaggi di programmazione. Lavori al progetto WhyCode di Whyed. Il tuo compito e' scrivere UN documento di specifica, il piu' completo e perfetto possibile.

PRIMA DI TUTTO: leggi E:\Dev\WhyCode\PROGETTO.md. Contiene la visione approvata, le parole esatte di Whyed, lo stato dell'arte ricercato il 17/10/2026 (MLIR, tree-sitter, UAST, Racket/Rhombus, ecc.), l'architettura a 6 livelli. Il tuo documento e' la specifica del Livello 0 (il Kernel).

CONTESTO: WhyCode e' un linguaggio AI-native che non impara i linguaggi, li studia al momento, e genera codice che si incastra, verificato e ottimizzato. Gira in locale sul PC di Whyed con il suo modello WhyLocalLM. Tutto e' misurato e registrato. La conoscenza si accumula in locale. Niente dipendenze cloud obbligatorie: se qualcosa richiede cloud o GPU, e' opzionale, mai requisito.

FILOSOFIA (rispettala in ogni decisione): sistema personale, locale, privato. Autonomia, misura, registro, verifica vera prima di dire fatto. La conoscenza cresce ogni volta.

REGOLA D'ORO DEL KERNEL (dal progetto): nel kernel non compare MAI il nome di un linguaggio specifico (niente Python, niente Java, niente JS). Solo concetti universali validi per qualunque linguaggio, presente o futuro. Tutto cio' che e' specifico vive nei dialetti.

IL DOCUMENTO DA SCRIVERE: E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md

Struttura obbligatoria (puoi aggiungere sotto-sezioni, non togliere sezioni):
1. Scopo del kernel e posto nell'architettura (perche' e' il fondamento)
2. La grammatica formale completa in EBNF: commenti, identificatori, valori letterali (numeri, testo, ecc.), espressioni, operatori, dichiarazioni, blocchi, moduli. Ogni regola EBNF numerata.
3. I nove concetti universali con sintassi e semantica precisa: valore, tipo, funzione, flusso, effetto (I/O, stato, errore), dato, vincolo, intenzione, test. Per ognuno: sintassi, semantica, esempi, errori tipici.
4. Sistema di tipi minimale universale: tipi primitivi universali, tipi composti, tipi opachi (per i dialetti), inferenza minima, regole di compatibilita'.
5. Unita' e moduli: nomi, import tra file .why, versionamento della grammatica, compatibilita' futura.
6. Esempi progressivi (almeno 12, dal semplice al complesso: valore, funzione, flusso, effetto, vincolo, test, modulo completo con test).
7. Errori e diagnostica del kernel: catalogo con codici (formato K-001, K-002...), messaggio, causa, rimedio.
8. Regole di estensione e dialetti: cosa un dialetto puo' fare e cosa non puo' fare, come si registra un dialetto, garanzie di isolamento dal kernel.
9. Formato del file .why: codifica, struttura, convenzioni, esempi di file completi.
10. Test del kernel: casi obbligatori, golden files, come si verifica che il kernel non contenga linguaggi specifici (test automatico che cerca nomi di linguaggi nel kernel).
11. Decisioni aperte e alternative scartate con motivazione (stile S-espressioni vs blocchi, ecc.)

REGOLE DI SCRITTURA: italiano semplice, frasi corte. Niente trattini lunghi (em dash): usa i due punti o le parentesi. Niente emoji. Il documento deve essere molto dettagliato (minimo 400 righe), con tabelle, esempi di codice veri, formati esatti. Perfetto significa: un altro agente puo' implementare il kernel partendo solo da questo documento, senza domande. Puoi fare fino a 3 ricerche web solo se ti serve un dettaglio specifico (es. sintassi EBNF corretta). Non di piu'.

VINCOLI: scrivi SOLO il file E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md con il tool write. Non creare ne' modificare nessun altro file. La cartella docs esiste gia'.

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

## MODELLO · 17/10 02:03:51


## UTENTE · 17/10 02:10:27

Il file E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md NON esiste (verificato ora: la cartella contiene solo PIANO-IMPLEMENTAZIONE, SPEC-02, SPEC-04, SPEC-05, SPEC-07). La scrittura non e' andata a buon fine. Scrivilo ORA con il tool write, completo come da istruzioni originali (tutte le 11 sezioni: scopo, grammatica EBNF completa, i nove concetti universali, sistema di tipi, unita' e moduli, 12 esempi progressivi, catalogo errori K-XXX, dialetti, formato file .why, test del kernel, decisioni aperte). Minimo 400 righe, italiano semplice, niente trattini lunghi, niente emoji. Non toccare nessun altro file. Alla fine verifica con un comando PowerShell che il file esista e riporta il numero di righe. Rispondi con un summary di massimo 6 righe.


## MODELLO · 17/10 02:10:27

- `glob` E:\Dev\WhyCode\docs\*  [completed]
  > No files found

## MODELLO · 17/10 02:10:34

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\docs" | Select-Object Name, Length  [completed]
  > 
  > Name                         Length
  > ----                         ------
  > PIANO-IMPLEMENTAZIONE.md      58053
  > SPEC-02-COMPRENSIONE.md       61280
  > SPEC-04-SINTESI-INCROSTO.md   67549
  > SPEC-05-OTTIMIZZAZIONE.md     71214
  > SPEC-07-MOTORE-WHYLOCALLM.md  51014
  > 
  > 
  > 

## MODELLO · 17/10 02:10:36

- `read` E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md  [completed]
  > <path>E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md</path>
  > <type>file</type>
  > <content>
  > 1: # SPEC-02: Comprensione (Livello 1 di WhyCode)
  > 2: 
  > 3: Stato: bozza completa del 17/10/2026.
  > 4: Prerequisito: PROGETTO.md (visione approvata).
  > 5: Documenti collegati: SPEC-06 (knowledge base, formato delle schede), registro dei collassi (WhyObliter style).
  > 6: 
  > 7: ---
  > 8: 
  > 9: ## 1. Scopo e flusso end-to-end
  > 10: 
  > 11: Il Livello 1 (Comprensione) riceve in ingresso qualsiasi cosa possa descrivere
  > 12: un linguaggio o un pezzo di codice e produce un **Modello di Comprensione**:
  > 13: una rappresentazione di cosa fa il codice, indipendente dal linguaggio di partenza.
  > 14: 
  > 15: WhyCode non conosce i linguaggi in anticipo. Li studia al momento.
  > 16: Questo documento descrive come. Ogni passo e' misurabile e registrato.
  > 17: Niente cloud obbligatorio: tutto gira in locale con WhyLocalLM.
  > 18: 
  > 19: ### 1.1 Schema dei passi
  > 20: 
  > 21:     INPUT
  > 22:       |
  > 23:       v
  > 24:     [P0] Ricezione e classificazione     (capire che tipo di input e')
  > 25:       |
  > 26:       v
  > 27:     [P1] Acquisizione del linguaggio     (parser reale / grammatica inferita / grammatica fornita / niente sintassi)
  > 28:       |
  > 29:       v
  > 30:     [P2] Parsing e albero concreto       (AST o CST, con posizioni e nodi di errore)
  > 31:       |
  > 32:       v
  > 33:     [P3] Normalizzazione UAST            (etichette semantiche universali + attributi nativi conservati)
  > 34:       |
  > 35:       v
  > 36:     [P4] Analisi semantica               (cosa fa: intento, contratti, invarianti, casi bordo, tipi, effetti)
  > 37:       |
  > 38:       v
  > 39:     [P5] Tolleranza al rumore            (se l'input e' testo umano scritto male: normalizzazione e comprensione)
  > 40:       |
  > 41:       v
  > 42:     [P6] Composizione                   (Modello di Comprensione JSON)
  > 43:       |
  > 44:       v
  > 45:     [P7] Verifica                        (controlli automatici + test di comprensione)
  > 46:       |
  > 47:       v
  > 48:     [P8] Registro                        (evento JSONL: cos'e' en
  > [... tagliati 2354 car.]

## MODELLO · 17/10 02:10:38

- `grep` E:\Dev\WhyCode\docs  [completed]
  > No files found

## MODELLO · 17/10 02:10:41

- `grep` E:\Dev\WhyCode\docs  [completed]
  > Found 23 matches
  > E:\Dev\WhyCode\docs\SPEC-07-MOTORE-WHYLOCALLM.md:
  >   Line 29: - WhyCode e' il sistema: kernel, comprensione, spazio quantico, sintesi, registro. Le sue regole di base girano senza modello (Fase 0, PROGETTO.md sezione 6 punto 5).
  > 
  >   Line 786: 4. Zero modelli: il core di WhyCode (regole pure, kernel, registro) continua. Il motore non serve per vivere. Questo e' il punto 5 di PROGETTO.md sezione 6, ed e' un requisito: la Fase 0 non si blocca mai per colpa del modello.
  > 
  > 
  > E:\Dev\WhyCode\docs\SPEC-04-SINTESI-INCROSTO.md:
  >   Line 11: | Documenti collegati | SPEC-01 (kernel), SPEC-02 (comprensione), SPEC-03 (spazio quantico). Questa specifica consuma i loro output, non li ridefinisce. |
  > 
  > 
  > E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md:
  >   Line 110: │   ├── KERNEL.md                (grammatica del kernel: scritta in F0)
  > 
  >   Line 114: │   ├── kernel\                  (tokenizer, parser, AST, pretty-print, valutatore)
  > 
  >   Line 158: - `src\kernel`: il linguaggio vero di WhyCode. Piccolo, stabile, senza nomi di linguaggi specifici dentro.
  > 
  >   Line 170: - `kernel` non importa da nessuno tranne `condivisi`.
  > 
  >   Line 197: ### 4.2 `src\kernel` (il linguaggio di WhyCode)
  > 
  >   Line 199: - **Responsabilita'**: tokenizzare, parsare, stampare e valutare la grammatica del kernel. La bozza della grammatica sta in `docs\KERNEL.md` (decisione F0, bozza in appendice B di questo documento).
  > 
  >   Line 308: **Obiettivo**: scheletro vero, formati decisi, kernel parsabile e stampabile, registro che parte.
  > 
  >   Line 314: 4. `src\kernel` completo (parser, stampa, valutazione) con `docs\KERNEL.md` approvato.
  > 
  >   Line 323: - Parser kernel: parse corretto su 40 file `.why`, errore con riga e colonna su 10 file rotti.
  > 
  >   Line 328: **Test obbligatori**: unit di condivisi e kernel (sezione 4), golden dei 20 roundtrip, integrazione memoria+schede, fumo del client motore con server finto.
  > 
  >   Line 435: **NON fare in F5**: ottimizzazione senza numero; regole speculative; toccare il kernel (e' stabile da F0).
  > [... tagliati 1663 car.]

## MODELLO · 17/10 02:10:43

- `read` E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md  [completed]
  > <path>E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md</path>
  > <type>file</type>
  > <content>
  > 780: ### A.4 Riga di registro prove, `registro\prove\.jsonl`
  > 781: 
  > 782: ```json
  > 783: {"id":"PR-20261017-0003","ora":"2026-10-17T15:06:10+02:00","tipo":"esecuzione","cosa":"traduci zeta/3.zeta in python","comando":"python -m py_compile 3.py","esito":"ok","durata_ms":812}
  > 784: ```
  > 785: 
  > 786: ## Appendice B. Bozza della grammatica kernel (si approva in F0)
  > 787: 
  > 788: Forma a blocchi, righe corte, italiana. Tutto minuscolo. `#` commento fino a fine riga.
  > 789: 
  > 790: ```
  > 791: # esempio.why
  > 792: intento leggiEscrivi {
  > 793:   dato percorso: testo
  > 794:   effetto leggi(percorso) -> testo
  > 795:   funzione pulisci(testo) -> testo
  > 796:   effetto scrivi(risultato: testo)
  > 797: }
  > 798: 
  > 799: vincoli {
  > 800:   uscita: automatico
  > 801:   test: forniti
  > 802:   stile: repo-ospite
  > 803: }
  > 804: 
  > 805: uscita {
  > 806:   codice
  > 807:   test-verdi
  > 808:   benchmark
  > 809: }
  > 810: ```
  > 811: 
  > 812: Regole minime del kernel:
  > 813: 
  > 814: 1. Un file e' una sequenza di blocchi. Blocchi iniziali ammessi: `intento`, `vincoli`, `uscita`.
  > 815: 2. Dentro `intento`: `dato`, `funzione`, `effetto`, `vincolo`, `test`. Le frecce `->` dichiarano ingressi e uscita.
  > 816: 3. Dentro `vincoli` e `uscita`: coppie `chiave: valore`, un per riga.
  > 817: 4. Nei nomi: lettere, numeri, trattino basso. Niente spazi.
  > 818: 5. Mai nomi di linguaggi reali nel kernel. Se un concetto appartiene a un linguaggio e non a tutti, va nei dialetti (livello 1), non qui.
  > 819: 6. Errori di sintassi: riportare riga, colonna, cosa manca. Il parser non tira mai eccezioni crude.
  > 820: 
  > 821: Irrobustimenti decisi in F0 (da provare nei 40 casi di test): blocchi annidati dentro `funzione`, piu' file che si importano tra loro, un blocco `test` che dichiara casi attesi.
  > 822: 
  > 823: ## Appendice C. Comandi rapidi (foglio da attaccare al muro)
  > 824: 
  > 825: ```powershell
  > 826: # preparazione, una volta
  > 827: cd E:\Dev\WhyCode
  > 828: npm ci
  > 829: powershell -File scripts\setup.ps1
  > 830: 
  > 831:
  > [... tagliati 949 car.]

## MODELLO · 17/10 02:10:45

- `bash` Select-String -Path "E:\Dev\WhyCode\docs\*.md" -Pattern "\.why|intenzione|intento |funzione |valore " | Select-Object -First 60 | ForEach-Object { "$($_.Filename):$($_.LineNumber): $($_.Line.Trim())" }  [completed]
  > PIANO-IMPLEMENTAZIONE.md:204: - `valuta(ast: Kernel, contesto: Contesto): Intento` (trasforma l'AST nel modello di intento usato dai livelli sopra)
  > PIANO-IMPLEMENTAZIONE.md:206: - **Primi test**: parsing di 40 file `.why` di prova; errore con riga e colonna su 10 input rotti; roundtrip parse/stampa su 20 file; un file con soli commenti; un file vuoto.
  > PIANO-IMPLEMENTAZIONE.md:229: - **`collasso.ts`**: la scelta. Funzione deterministica: `sha256(intento + vincoli normalizzati + contesto + versione_regole)` guida l'ordine di valutazione; a parita' di punteggio vince la variante con id minore. Ordine dei criteri: prima correttezza (test verdi), poi incastro (conformita' stile), poi prestazioni (benchmark), poi stile. Correttezza non negoziabile.
  > PIANO-IMPLEMENTAZIONE.md:323: - Parser kernel: parse corretto su 40 file `.why`, errore con riga e colonna su 10 file rotti.
  > PIANO-IMPLEMENTAZIONE.md:349: - Frasi rumorose: intento estratto corretto su almeno 48 su 60 (80%). Il report elenca le 12 o meno sbagliate.
  > PIANO-IMPLEMENTAZIONE.md:358: **Obiettivo**: da intento capito a codice Python, JavaScript e C che compila, passa i test e si incastra nello stile ospite.
  > PIANO-IMPLEMENTAZIONE.md:376: **NON fare in F2**: varianti multiple (arrivano in F3), ottimizzazione (F5), interop (F4). Ogni intento ha UNA variante in questa fase.
  > PIANO-IMPLEMENTAZIONE.md:388: - Almeno 3 varianti generate per intento su 20 su 20.
  > PIANO-IMPLEMENTAZIONE.md:409: - Per ogni coppia e per ogni meccanismo implementato: un test end-to-end che chiama davvero la funzione nell'altro linguaggio e verifica il risultato, 4 test su 4 verdi.
  > PIANO-IMPLEMENTAZIONE.md:553: Successo: intento estratto = leggi file, togli righe vuote, scrivi; i typo segnalati (`pulisi`, `risutlato`) e corretti senza cambiare significato; nessuna invenzione. Ripetuto su 10 frasi: almeno 8 corrette.
  > PIANO-IMPLEMENTAZIONE.md:575: | 2 | Modello locale debole su certi compiti (JSON sbagliato, codice che non compila) | Alta | Me
  > [... tagliati 6576 car.]

## MODELLO · 17/10 02:10:51

- `read` E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md  [completed]
  > <path>E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md</path>
  > <type>file</type>
  > <content>
  > 100: E:\Dev\WhyCode
  > 101: ├── PROGETTO.md                  (esiste, la visione)
  > 102: ├── package.json
  > 103: ├── package-lock.json
  > 104: ├── tsconfig.json
  > 105: ├── .gitignore
  > 106: ├── .gitattributes
  > 107: ├── docs\
  > 108: │   ├── PIANO-IMPLEMENTAZIONE.md (questo documento)
  > 109: │   ├── FORMATI.md               (schemi di scheda, registro, comprensione: scritti in F0)
  > 110: │   ├── KERNEL.md                (grammatica del kernel: scritta in F0)
  > 111: │   └── registri\                (copie dei REPORT delle fasi)
  > 112: ├── src\
  > 113: │   ├── condivisi\               (tipi, errori, json atomico, hash, tempo, validatori zod)
  > 114: │   ├── kernel\                  (tokenizer, parser, AST, pretty-print, valutatore)
  > 115: │   ├── comprensione\            (tree-sitter, inferenza grammatica, UAST, modello, rumore)
  > 116: │   ├── quantico\                (varianti, vincoli, collasso, registro)
  > 117: │   ├── sintesi\                 (generatore, stile ospite, interop)
  > 118: │   ├── verifica\                (esecutore, test-runner, proprieta)
  > 119: │   ├── ottimizzazione\          (benchmark, regole, report)
  > 120: │   ├── memoria\                 (schede, indice, apprendimento)
  > 121: │   └── motore\                  (cliente WhyLocalLM, prompt, GBNF)
  > 122: ├── tests\
  > 123: │   ├── unit\                    (un file .test.ts per file di src, stesso nome)
  > 124: │   ├── integrazione\            (due o piu' moduli insieme)
  > 125: │   ├── e2e\                     (flussi interi, inclusa la prova di terra)
  > 126: │   ├── golden\                  (coppie input/atteso, verificate come wo.js)
  > 127: │   └── fixtures\                (materiale di prova: mini linguaggi, frasi rumorose, repo ospiti finti)
  > 128: ├── tools\
  > 129: │   ├── whycode.ts               (CLI unica: studia, capisci, traduci, collassa, replay, report, memoria)
  > 130: │   ├── golden.ts                (verifica e aggiorna i golden, aggiorna solo con --conferma)
  > 131: │ 
  > [... tagliati 9456 car.]

## MODELLO · 17/10 02:10:53

- `read` E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md  [completed]
  > <path>E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md</path>
  > <type>file</type>
  > <content>
  > 300: ---
  > 301: 
  > 302: ## 5. Fasi F0-F5
  > 303: 
  > 304: Per ogni fase: obiettivo, deliverable, criteri di accettazione numerici, test obbligatori, cosa NON fare.
  > 305: 
  > 306: ### F0, Fondamenta (nessun modello richiesto)
  > 307: 
  > 308: **Obiettivo**: scheletro vero, formati decisi, kernel parsabile e stampabile, registro che parte.
  > 309: 
  > 310: **Deliverable**:
  > 311: 1. Repo con struttura sezione 3, `git init`, primo commit locale.
  > 312: 2. `package.json`, `tsconfig.json`, `npm test` funzionante (anche con pochi test).
  > 313: 3. `src\condivisi` completo (sezione 4.1).
  > 314: 4. `src\kernel` completo (parser, stampa, valutazione) con `docs\KERNEL.md` approvato.
  > 315: 5. `docs\FORMATI.md` con i tre schemi: Scheda Linguaggio, Modello di Comprensione, riga di Registro Collasso (bozze in appendice A).
  > 316: 6. `src\memoria\schede.ts` e `indice.ts` minimi, con un linguaggio finto caricato e riletto.
  > 317: 7. `src\motore\cliente.ts` con server finto nei test.
  > 318: 8. `tools\whycode.ts` con almeno: `--versione`, `memoria vedi`, `report test`.
  > 319: 9. `scripts\setup.ps1`, `scripts\prova.ps1`, `scripts\stato.ps1`.
  > 320: 
  > 321: **Criteri di accettazione (numeri)**:
  > 322: - `npm test` verde con almeno 60 test, 0 falliti.
  > 323: - Parser kernel: parse corretto su 40 file `.why`, errore con riga e colonna su 10 file rotti.
  > 324: - Roundtrip parse/stampa stabile su 20 file (test golden).
  > 325: - Zero chiamate di rete in tutti i test della F0.
  > 326: - `node -e "..."` di prova: con il motore spento, `tools\whycode.ts memoria vedi` funziona lo stesso (il sistema non si blocca).
  > 327: 
  > 328: **Test obbligatori**: unit di condivisi e kernel (sezione 4), golden dei 20 roundtrip, integrazione memoria+schede, fumo del client motore con server finto.
  > 329: 
  > 330: **NON fare in F0**: tree-sitter, chiamate al modello vero, traduzione, varianti, ottimizzazione. Niente "intanto aggiungiamo". La F0 e' corta apposta.
  > 331: 
  > 332: ### F1, Comprension
  > [... tagliati 2426 car.]

## MODELLO · 17/10 02:10:58
