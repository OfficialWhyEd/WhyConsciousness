# SPEC-01 Kernel nuovo (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 17/10 02:18:11 → 17/10 02:21:29 · cartella `E:/`


## UTENTE · 17/10 02:18:11

Sei un progettista senior di linguaggi di programmazione. Scrivi UN documento di specifica tecnica. Compito singolo: creare il file E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md con il tool write.

CONTESTO (leggi prima E:\Dev\WhyCode\PROGETTO.md per la visione completa). WhyCode e' un linguaggio AI-native di Whyed: non impara i linguaggi, li studia al momento, e genera codice che si incastra, verificato e ottimizzato. Architettura a 6 livelli: 0 Kernel, 1 Comprensione, 2 Spazio quantico, 3 Sintesi, 4 Ottimizzazione, 5 Memoria. Il tuo documento e' la specifica del KERNEL (Livello 0), la knowledge base di base.

REGOLA D'ORO: nel kernel non compare MAI il nome di un linguaggio specifico (niente Python, Java, JS). Solo concetti universali validi per qualunque linguaggio presente o futuro. Tutto cio' che e' specifico vive nei dialetti.

IL DOCUMENTO deve contenere queste 11 sezioni, nell'ordine:
1. Scopo del kernel e posto nell'architettura
2. Grammatica formale completa in EBNF, regola per regola numerata (commenti, identificatori, valori letterali, espressioni, operatori, dichiarazioni, blocchi, moduli)
3. I nove concetti universali con sintassi e semantica precisa: valore, tipo, funzione, flusso, effetto (I/O, stato, errore), dato, vincolo, intenzione, test. Per ognuno: sintassi, semantica, esempi, errori tipici
4. Sistema di tipi minimale universale: primitivi universali, composti, tipi opachi per i dialetti, inferenza minima, compatibilita'
5. Unita' e moduli: nomi, import tra file .why, versionamento della grammatica, compatibilita' futura
6. Dodici esempi progressivi di codice .why, dal semplice al complesso (valore, funzione, flusso, effetto, vincolo, test, modulo completo)
7. Catalogo errori del kernel con codici K-001, K-002... (messaggio, causa, rimedio)
8. Regole di estensione e dialetti: cosa un dialetto puo' e non puo' fare, registrazione, isolamento dal kernel
9. Formato del file .why: codifica, struttura, convenzioni, esempio di file completo
10. Test del kernel: casi obbligatori, golden files, test automatico che verifica che il kernel non contenga nomi di linguaggi
11. Decisioni aperte e alternative scartate con motivazione (S-espressioni contro blocchi, ecc.)

REGOLE: italiano semplice, frasi corte, niente trattini lunghi (usa due punti o parentesi), niente emoji. Minimo 400 righe. Tabelle, esempi di codice veri, formati esatti. Perfetto significa: un altro agente puo' implementare il kernel con solo questo documento.

VINCOLI: scrivi SOLO E:\Dev\WhyCode\docs\SPEC-01-KERNEL.md. Non toccare nessun altro file. Fino a 3 ricerche web se servono dettagli EBNF.

ALLA FINE: verifica con PowerShell che il file esista (Test-Path) e conta le righe. Restituisci un summary di massimo 6 righe.


## MODELLO · 17/10 02:18:11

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
- `bash` Test-Path -LiteralPath "E:\Dev\WhyCode\docs"  [completed]
  > True
  > 

## MODELLO · 17/10 02:18:14
