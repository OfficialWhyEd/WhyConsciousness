# SPEC-02 Comprensione (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 17/10 02:03:46 → 17/10 02:07:40 · cartella `E:/`


## UTENTE · 17/10 02:03:46

Sei un progettista senior di sistemi di analisi del codice e NLP. Lavori al progetto WhyCode di Whyed. Il tuo compito e' scrivere UN documento di specifica, il piu' completo e perfetto possibile.

PRIMA DI TUTTO: leggi E:\Dev\WhyCode\PROGETTO.md. Contiene la visione approvata, le parole esatte di Whyed, lo stato dell'arte ricercato il 17/10/2026 (Kajal, grammar prompting, HyGenar, tree-sitter, Babelfish/UAST, YASA, EASE 2026, MulTypo, WikiTypo), l'architettura a 6 livelli. Il tuo documento e' la specifica del Livello 1 (Comprensione: studiare al momento).

CONTESTO: WhyCode non conosce i linguaggi in anticipo. Li studia al momento: da sorgente, da esempi, da documentazione, o da frasi umane scritte male. Capisce e produce un Modello di Comprensione che dice cosa fa il codice, indipendente dal linguaggio. Gira in locale sul PC di Whyed con WhyLocalLM. Tutto misurato e registrato, niente cloud obbligatorio.

FILOSOFIA: sistema personale, locale, privato. Autonomia, misura, registro, verifica vera. La conoscenza cresce ogni volta.

IL DOCUMENTO DA SCRIVERE: E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md

Struttura obbligatoria (puoi aggiungere sotto-sezioni, non togliere sezioni):
1. Scopo e flusso end-to-end della comprensione (schema dei passi, da input a Modello di Comprensione)
2. Input possibili e gestione di ognuno: sorgente di linguaggio noto, DSL mai visto, solo esempi input/output, documentazione, grammatica fornita, frasi umane (anche scritte male)
3. Integrazione tree-sitter: come si carica una grammatica esistente, struttura dell'albero concreto, fallback quando la grammatica manca
4. Inferenza grammaticale automatica (il cuore dello "studiare al momento"): algoritmo passo passo ispirato a Kajal (esempi, proposta BNF dal modello, parser che prova, errori come feedback, correzione iterativa, criteri di stop, limite iterazioni, cosa fare se non converge). Includi un esempio completo concreto con un mini-DSL inventato ("TASKFLOW" con 5 righe di esempio) e mostra almeno 2 iterazioni di correzione.
5. UAST (albero universale): elenco completo di 20-30 etichette semantiche universali con definizione di ognuna (funzione, ciclo, condizione, chiamata, assegnazione, import, commento, errore, ecc.), attributi comuni, e TRE esempi di mapping: lo stesso piccolo programma scritto in Python, JavaScript e C, mappato a UAST. Piu' il mapping del mini-DSL TASKFLOW.
6. Modello di Comprensione: formato JSON completo con schema campo per campo: intento, contratti (pre/post), invarianti, casi bordo, tipi, effetti (I/O, stato, errori), dipendenze, esempi d'uso, confidenza (0-1), provenienza. Un esempio completo compilato.
7. Robustezza al rumore (test delle lingue umane): catalogo dei tipi di errore (typo da tastiera QWERTY, lettere accentate mancanti, troncamenti, parole in ordine sbagliato, mix di lingue umane, errori da dislessia), strategie per ognuno (normalizzazione, distanza di edit, fonetica, comprensione contestuale del modello), e il protocollo di test multi-lingua: frasi in italiano, inglese e spagnolo scritte male, criteri di superamento.
8. Metriche di comprensione: accuratezza della comprensione, robustezza al rumore, copertura (percentuale di costrutti mappati), come si misurano e si registrano.
9. Scheda di studio di un linguaggio: cosa si salva quando un linguaggio e' stato studiato (rimando alla KB, SPEC-06).
10. Decisioni aperte e alternative scartate.

REGOLE DI SCRITTURA: italiano semplice, frasi corte. Niente trattini lunghi (em dash): usa i due punti o le parentesi. Niente emoji. Documento molto dettagliato (minimo 400 righe), con tabelle, esempi veri, formati esatti, algoritmi passo passo. Perfetto significa: un altro agente puo' implementare la comprensione partendo solo da questo documento. Fino a 3 ricerche web solo per dettagli specifici.

VINCOLI: scrivi SOLO il file E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md con il tool write. Non creare ne' modificare nessun altro file.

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

Ho letto il PROGETTO.md. Faccio 3 ricerche mirate sui dettagli chiave (Kajal, HyGenar, UAST) prima di scrivere.

- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://arxiv.org/pdf/2412.08842",
  >       "title": "Kajal: Extracting Grammar of a Source Code Using Large Language Models",
  >       "publish_date": "2024-12-13",
  >       "excerpts": [
  >         "arXiv:2412.08842v1 [cs.SE] 12 Dec 2024\nIn Kajal, this is implemented by creating a prompt from a code snip- pet, which the LLM uses to generate grammar in a specified output format. After the initial inference, the inferred gram- mar is tested by parsing the input code snippet.\nIf parsing succeeds, the record is marked as a correct inferred grammar, and the process moves to the next dataset record. If parsing\nfails, Kajal performs few-shot prompting. This means that it extracts the error message from the parsing library and feeds it back to the LLM as additional context for prompt correction.\nThis feedback loop continues for up to ten iter- ations, providing the error message for each unsuccessful inference until a correct grammar (which can parse the given code snippet from the dataset) is generated or the attempt is marked as failed.\nTo process this code, Kajal generates a prompt with instructions guiding the LLM to produce a gram- mar that can parse it. These instructions specify the input Kajal provides, the expected output format, and the tem- plate for easier grammar extraction from the LLM’s output.\nAdditionally, three code snippets and grammar pairs are included for few-shot learning to assist the LLM’s inference. According to Listing 4, the inferred grammar has 19 rules divided into three sections, each labeled with aliases and documented with comments.\nAfter testing the inferred grammar, a minor issue is detected—a variable named CNAME is incorrectly used as NAME elsewhere, resulting in a parsing exception due to mismatched rules. To address this, Kajal performs another iteration (few- shot prompting), using the error message as a new context for the LLM and requesting a
  > [... tagliati 23169 car.]
- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://arxiv.org/pdf/2505.16978",
  >       "title": "HyGenar: An LLM-Driven Hybrid Genetic Algorithm for Few-Shot Grammar Generation",
  >       "publish_date": null,
  >       "excerpts": [
  >         "arXiv:2505.16978v2 [cs.AI] 1 Jun 2025\nHyGenar: An LLM-Driven Hybrid Genetic Algorithm for Few-Shot Grammar Generation\nIn this pa- per, we aim to study and improve the ability of LLMs for few-shot grammar generation, where grammars are inferred from sets of a small num- ber of positive and negative examples and gen- erated in Backus-Naur Form.\nson and Cordy, 2014a). By relying on characteristic examples (De la Higuera, 2010), grammar infer-\n1The code is open-source and available at https:// github.com/RutaTang/HyGenar.\nAccept Reject\nA Set of Positive Examples A Set of Negative Examples\nadd(1,2,3)\nmerge(x,y)\nfibonacci(9)\nadd(1 2 3)\nmerge[x,y]\nfibonacci 9\n::=  \"(\"  \")\"\n::=  |  \",\"\n::=  |\n::=   |\n::= \"a\" | ... | \"z\"\n::= \"0\" | ... | \"9\"\nGenerated BNF Grammar\nFigure 1: Given a small set of positive and negative examples, LLMs should infer and generate a grammar that accepts all positives and rejects all negatives.\nence enables automated discovery of underlying syntactic or structural patterns.\nThis paper focuses on in- vestigating and improving the ability of LLMs to infer a CFG and generate it in BNF from a given set of positive and negative examples. A correctly generated grammar should accept all positives and reject all negatives.\nWe refer to this process as “few-shot grammar generation”, emphasizing both the grammar inference of CFGs with fewer examples and their generation in BNF, and we use “grammar” to denote a CFG represented in BNF. An example is shown in Figure 1.\nTo explore the capacity of LLMs for few-shot grammar generation, we first construct a dedicated dataset of 540 challenges, each with only 3 pos- itive and 3 negative examples, and use
  > [... tagliati 17736 car.]

## MODELLO · 17/10 02:04:00

Ho i dettagli su Kajal e HyGenar. Una ricerca su UAST per le etichette universali.

- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://sourced.tech/docs-sub/babelfish/uast/roles",
  >       "title": "Roles - babelfish",
  >       "publish_date": null,
  >       "excerpts": [
  >         "babelfish\nbabelfish\nRoles\nRole is the main UAST annotation. It indicates that a node in an AST can be interpreted as acting with certain language-independent role.\n* Role | Go | Java | JavaScript | PHP | Python | Ruby\n* ​ Add ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Alias ​ | ✓ | ​ | ​ | ✓ | ✓ | ✓\n* ​ And ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Annotation ​ | ​ | ✓ | ​ | ​ | ✓ | ​\n* ​ Anonymous ​ | ​ | ✓ | ​ | ✓ | ✓ | ✓\n* ​ ArgsList ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ​\n* ​ Argument ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Arithmetic ​ | ✓ | ✓ | ✓ | ​ | ✓ | ✓\n* ​ Assert ​ | ​ | ✓ | ​ | ​ | ✓ | ​\n* ​ Assignment ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Base ​ | ​ | ✓ | ✓ | ✓ | ✓ | ​\n* ​ Binary ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Bitwise ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Block ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Body ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Boolean ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Break ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Byte ​ | ​ | ​ | ​ | ​ | ​ | ​\n* ​ ByteString ​ | ​ | ​ | ​ | ​ | ✓ | ​\n* ​ Call ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Callee ​ | ✓ | ✓ | ✓ | ​ | ✓ | ​\n* ​ Case ​ | ✓ | ✓ | ✓ | ✓ | ​ | ✓\n* ​ Catch ​ | ​ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Character ​ | ✓ | ✓ | ​ | ​ | ​ | ​\n* ​ Comment ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ​\n* ​ Condition ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Contains ​ | ​ | ​ | ​ | ​ | ✓ | ​\n* ​ Continue ​ | ✓ | ​ | ✓ | ✓ | ✓ | ✓\n* ​ Declaration ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Decrement ​ | ✓ | ✓ | ✓ | ✓ | ​ | ​\n* ​ Default ​ | ​ | ✓ | ​ | ✓ | ​ | ✓\n* ​ Dereference ​ | ✓ | ​ | ​ | ​ | ​ | ​\n* ​ Divide ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ DoWhile ​ | ​ | ✓ | ✓ | ✓ | ​ | ​\n* ​ Documentation ​ | ​ | ✓ | ​ | ✓ | ​ | ​\n* ​ Else ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Entry ​ | ✓ | ​ | ​ | ✓ | ​ | ​\n* ​ Enumeration ​ | ​ | ✓ | ​ | ​ | ​ | ​\n* ​ Equal ​ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓\n* ​ Expression 
  > [... tagliati 16997 car.]

## MODELLO · 17/10 02:04:05

- `bash` Test-Path -LiteralPath "E:\Dev\WhyCode\docs"; Get-ChildItem -LiteralPath "E:\Dev\WhyCode" -Force | Select-Object Name  [completed]
  > True
  > 
  > Name       
  > ----       
  > docs       
  > PROGETTO.md
  > 
  > 
  > 

## MODELLO · 17/10 02:04:35

- `bash` Get-ChildItem -LiteralPath "E:\Dev\WhyCode\docs" -Force | Select-Object Name, Length  [completed]
  > (no output)

## MODELLO · 17/10 02:04:38

Cartella `docs` esiste ed è vuota. Ora scrivo la specifica completa.

- `write` E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md  [completed]
  > Wrote file successfully.

## MODELLO · 17/10 02:07:12

- `bash` (Get-Content -LiteralPath "E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md" | Measure-Object -Line).Lines; Get-ChildItem -LiteralPath "E:\Dev\WhyCode\docs" | Select-Object Name, Length  [completed]
  > 959
  > 
  > Name                     Length
  > ----                     ------
  > PIANO-IMPLEMENTAZIONE.md  58053
  > SPEC-02-COMPRENSIONE.md   61280
  > 
  > 
  > 

## MODELLO · 17/10 02:07:20

Il file è scritto (959 righe). Verifico che non ci siano em dash o emoji per rispettare le regole di scrittura. Nota: `PIANO-IMPLEMENTAZIONE.md` è apparso nel frattempo ma non l'ho creato io, non lo tocco.

- `bash` $c = Get-Content -LiteralPath "E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md" -Raw; "em-dash: $(([regex]::Matches($c, [char]0x2014)).Count)"; "en-dash: $(([regex]::Matches($c, [char]0x2013)).Count)"; "emoji-non-ascii: $(([regex]::Matches($c, '[\u{1F300}-\u{1FAFF}\u{2600}-\u{27BF}]')).Count)"  [completed]
  > em-dash: 0
  > en-dash: 0
  > Eccezione durante la chiamata di "Matches" con "2" argomento/i: "analisi di "[\u{1F300}-\u{1FAFF}\u{2600}-\u{27BF}]" - 
  > Cifre esadecimali insufficienti. in corso..."
  > In riga:1 car:219
  > + ... on-ascii: $(([regex]::Matches($c, '[\u{1F300}-\u{1FAFF}\u{2600}-\u{27 ...
  > +                 ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
  >     + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
  >     + FullyQualifiedErrorId : ArgumentException
  >  
  > emoji-non-ascii: 
  > 

## MODELLO · 17/10 02:07:25

- `bash` $c = [System.IO.File]::ReadAllText("E:\Dev\WhyCode\docs\SPEC-02-COMPRENSIONE.md"); $nonAscii = $c.ToCharArray() | Where-Object { [int]$_ -gt 127 } | Sort-Object -Unique; if ($nonAscii) { "Caratteri non-ASCII trovati: $($nonAscii.Count) unici: $($nonAscii -join ' ')" } else { "Solo ASCII: nessuna emo
[... tagliati 31 car.]  [completed]
  > Solo ASCII: nessuna emoji, nessun carattere strano.
  > 

## MODELLO · 17/10 02:07:28

Fatto. `E:\Dev\WhyCode\docs\SPEC-02-COMPREHENSIONE.md` scritto (959 righe, solo ASCII, zero em dash): tutte le 10 sezioni richieste.

- Contiene: flusso end-to-end a 9 passi, gestione dei 6 tipi di input, integrazione tree-sitter con catena di fallback a 6 gradini, ciclo di inferenza Kajal adattato (pseudocodice, prompt esatto, N_max=12, stop anticipato) con TASKFLOW e 2 correzioni reali, UAST a 30 etichette con mapping di Python/JS/C/TASKFLOW, schema JSON del Modello di Comprensione con esempio compilato, catalogo di 10 errori umani con strategie e protocollo IT/EN/ES (30 frasi, 5 criteri), metriche AC/RR/CP con registro JSONL, scheda di studio,
- Aperto: decisioni 10.1 (formato grammatica, Lark vs parser proprio, linguaggio di implementazione, pesi e soglie) e 3 domande a Whyed (10.3).
- Nota: `PIANO-IMPLEMENTAZIONE.md` e' comparso in docs durante il lavoro, non l'ho creato ne' toccato io.
