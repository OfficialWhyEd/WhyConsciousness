# SPEC-05 Ottimizzazione (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 17/10 02:03:47 → 17/10 02:07:51 · cartella `E:/`


## UTENTE · 17/10 02:03:47

Sei un progettista senior di sistemi di ottimizzazione del codice e benchmarking. Lavori al progetto WhyCode di Whyed. Il tuo compito e' scrivere UN documento di specifica, il piu' completo e perfetto possibile.

PRIMA DI TUTTO: leggi E:\Dev\WhyCode\PROGETTO.md. Contiene la visione approvata e le parole esatte di Whyed. La frase chiave sua: "la risposta ha un'ottimizzazione di codice notevole". Il tuo documento e' la specifica del Livello 4 (Ottimizzazione con misura).

CONTESTO: WhyCode promette codice non solo corretto ma ottimizzato. "Notevole" e' una promessa misurabile: senza numeri non vale. Il sistema usa varianti multiple, ottimizzazione guidata da esecuzione, e regole di ristrutturazione. Si ispira al meglio che esiste: SuperCoder (COLM 2026, LLM come super-ottimizzatore), SwiftTrans (ICML 2026, efficienza nelle traduzioni), MLGO (LLVM). Regola dura: si ottimizza solo con misura, mai regressioni di correttezza. Gira in locale sul PC di Whyed (2 GB VRAM, RAM limitata), niente cloud obbligatorio.

FILOSOFIA: sistema personale, locale, privato. Autonomia, misura, registro, verifica vera.

IL DOCUMENTO DA SCRIVERE: E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md

Struttura obbligatoria (puoi aggiungere sotto-sezioni, non togliere sezioni):
1. Scopo e regola d'oro: si ottimizza solo con misura, e mai al prezzo della correttezza.
2. Metodologia di misura: harness di benchmark, warmup, numero di ripetizioni, mediana e dispersione, isolamento del rumore di fondo (PC con altri processi), timeout, misurazione su macchina locale. Come si misura il tempo in Python, Node.js e C in modo equo.
3. Metriche complete: tempo di esecuzione, memoria di picco, dimensione output, throughput, latenza I/O, e metriche per caso (algoritmiche: numero di passaggi sui dati).
4. Meccanismo A: varianti multiple e selezione misurata (stile SwiftTrans): si generano varianti ottimizzate, si misurano tutte, si sceglie la migliore corretta.
5. Meccanismo B: ottimizzazione guidata da esecuzione (stile SuperCoder e execution-guided): i test guidano la ricerca, il modello propone, l'esecuzione verifica, si itera.
6. Meccanismo C: catalogo di regole di ristrutturazione per Python, JavaScript e C (almeno 20 regole: loop, allocazioni, strutture dati, I/O, caching, tipi, librerie standard piu' veloci, vettorizzazione dove sensata). Per ogni regola: nome, quando si applica, esempio prima/dopo, guadagno tipico atteso, rischio.
7. Guardrail: correttezza prima di tutto, mai regressioni, rollback automatico, budget di tempo per tentativo, massimo tentativi, registrazione di ogni tentativo nel registro.
8. Livelli di aggressivita': 1 conservativo, 2 standard, 3 spinto. Cosa cambia tra i livelli, quando usare ognuno.
9. Report di ottimizzazione: formato esatto before/after con tabella (tempo, memoria, dimensione, verdetto), esempio compilato e realistico.
10. Benchmark standard di WhyCode: come si confrontano i risultati tra sessioni diverse (stessa macchina, stessa versione delle regole, protocollo fisso). Come si evita l'autoinganno (benchmark truccati, casi facili).
11. Esempi completi: almeno 3 casi reali ottimizzati con numeri (es. lettura file grande, ciclo su lista, chiamate ripetute).
12. Decisioni aperte e alternative scartate.

REGOLE DI SCRITTURA: italiano semplice, frasi corte. Niente trattini lunghi (em dash): usa i due punti o le parentesi. Niente emoji. Documento molto dettagliato (minimo 400 righe), con tabelle, esempi veri, numeri plausibili ma dichiarati come esempi. Perfetto significa: un altro agente puo' implementare l'ottimizzazione partendo solo da questo documento. Fino a 3 ricerche web solo per dettagli specifici.

VINCOLI: scrivi SOLO il file E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md con il tool write. Non creare ne' modificare nessun altro file.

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

## MODELLO · 17/10 02:03:52

Ho letto il PROGETTO.md. Ora faccio le ricerche web necessarie (SuperCoder e SwiftTrans) e controllo la cartella docs.

- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://arxiv.org/pdf/2505.11480",
  >       "title": "SuperCoder: Assembly Program Superoptimization with Large Language Models",
  >       "publish_date": null,
  >       "excerpts": [
  >         "Published as a conference paper at COLM 2026\nSuperCoder: Assembly Program Superoptimization with Large Language Models\nStarting from Qwen2.5- Coder-7B-Instruct (61.4% correctness, 1.10× speedup), the fine-tuned model SuperCoder attains 95.0% correctness and 1.46× average speedup, with additional improvement enabled by Best-of-N sampling and iterative re- finement.\nThe second, super- optimization, develops search algorithms that directly explore the space of all possible programs, aiming to discover the correct variant with the best performance rather than relying on a fixed set of transformation rules (Schkufza et al., 2013).\narXiv:2505.11480v4 [cs.CL] 8 Aug 2026\nWe optimize speedup explicitly in the reward function, making RL well-suited to superoptimization.\n2\nPublished as a conference paper at COLM 2026\nTo our knowledge, SuperCoder is among the first works to use reward-based RL for LLM- based code performance optimization that directly optimizes end-to-end runtime speedup under correctness constraints.\nIn contrast, SuperCoder formulates the task as post-compiler assembly superoptimization, providing a more direct path to real-world performance improvements.\nOur reinforcement learning approach is highly effective: starting from the base model Qwen2.5-Coder-7B-Instruct, which achieves 61.4% correctness and a modest 1.10× speedup, the fine-tuned model SuperCoder attains 95.0% correctness and 1.46× average speedup, with further improvement enabled by Best-of-N sampling and iterative refinement.\n( x , y ) ∈T 1 [ ˜ P ( x ) = y ],\nspeedup( s , a ) = t ( P )/ t ( ˜ P ),\n5\nPublished as a conference paper at COLM 2026\nwhich denote the fraction of test cases passed and the speedup of 
  > [... tagliati 20133 car.]
- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://arxiv.org/html/2606.17683v1",
  >       "title": "Bridging Functional Correctness and Runtime Efficiency Gaps in LLM-Based Code Translation",
  >       "publish_date": null,
  >       "excerpts": [
  >         "arXiv is now an independent nonprofit! Learn more ×\narXiv logo Back to arXiv\nWhy HTML? Report Issue Back to Abstract Download PDF\nLicense: arXiv.org perpetual non-exclusive license\narXiv:2606.17683v1 [cs.CL] 16 Jun 2026\nBridging Functional Correctness and Runtime Efficiency Gaps\nTherefore, our work proposes SwiftTrans , a code translation framework comprising two key stages: (1) Multi-Perspective Exploration , where MpTranslator leverages parallel in-context learning (ICL) to generate diverse translation candidates; and (2) Difference-Aware Selection , where DiffSelector identifies the optimal candidate by explicitly\nTo support the evaluation of runtime efficiency in translated programs, we extend existing benchmarks, CodeNet and F2SBench, and introduce a new benchmark, SwiftBench . Experimental results across all three benchmarks show that SwiftTrans achieves consistent improvements in both correctness and runtime efficiency.\nStraightforward solutions, like complex prompts or post-hoc optimization modules, often improve efficiency at the cost of correctness due to increased complexity.\nOur work introduces SwiftTrans , a code translation framework designed to ensure both correctness and runtime efficiency.\nSwiftTrans first employs a Multi-Perspective Translator (MpTranslator) to generate diverse translation candidates from the source code, and then applies a Difference-Aware Selector (DiffSelector) to identify the optimal one.\nServing as a pairwise LLM-as-a-judge, DiffSelector performs fine-grained comparisons between translation candidates, considering both correctness and efficiency. It employs an efficient linear-time selection strategy, inspired by bubble sor
  > [... tagliati 22932 car.]
- `glob` E:\Dev\WhyCode  [completed]
  > No files found

## MODELLO · 17/10 02:04:01

- `read` E:\Dev\WhyCode  [completed]
  > <path>E:\Dev\WhyCode</path>
  > <type>directory</type>
  > <entries>
  > docs/
  > PROGETTO.md
  > 
  > (2 entries)
  > </entries>

## MODELLO · 17/10 02:04:04

Due ricerche fatte. Ne uso una terza per i dettagli di MLGO (ispirazione per le regole di ristrutturazione).

- `websearch`   [completed]
  > {
  >   "search_id": "[CHIAVE RIMOSSA]",
  >   "results": [
  >     {
  >       "url": "https://arxiv.org/abs/2101.04808",
  >       "title": "[2101.04808] MLGO: a Machine Learning Guided Compiler Optimizations Framework",
  >       "publish_date": "2021-01-13",
  >       "excerpts": [
  >         "archive\nSearch Submit Donate Log in\nComputer Science > Programming Languages\narXiv:2101.04808 (cs)\n[Submitted on 13 Jan 2021]\nTitle: MLGO: a Machine Learning Guided Compiler Optimizations Framework\nAuthors: Mircea Trofin (1), Yundi Qian (1), Eugene Brevdo (1), Zinan Lin (2), Krzysztof Choromanski (1), David Li (1) ((1) Google, Inc., (2) Carnegie Mellon University)\nView PDF HTML (experimental)\nAbstract: Leveraging machine-learning (ML) techniques for compiler optimizations has been widely studied and explored in academia.\nHowever, the adoption of ML in general-purpose, industry strength compilers has yet to happen. We propose MLGO, a framework for integrating ML techniques systematically in an industrial compiler -- LLVM.\nAs a case study, we present the details and results of replacing the heuristics-based inlining-for-size optimization in LLVM with machine learned models. To the best of our knowledge, this work is the first full integration of ML in a complex compiler pass in a real-world setting. It is available in the main LLVM repository.\nWe use two different ML algorithms: Policy Gradient and Evolution Strategies, to train the inlining-for-size model, and achieve up to 7% size reduction, when compared to state of the art LLVM -Oz.\nThe same model, trained on one corpus, generalizes well to a diversity of real-world targets, as well as to the same set of targets after months of active development. This property of the trained models is beneficial to deploy ML techniques in real-world settings.\n* Comments: | First two authors are equal contributors\n* Subjects: | Programming Languages (cs.PL) ; Machine Learning (cs.LG)\n* Cite as: | arXiv:2101.04808 [cs.PL]\n* | (or 
  > [... tagliati 19201 car.]

## MODELLO · 17/10 02:04:53

Ho tutto il materiale. Scrivo il documento di specifica.

- `write` E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md  [completed]
  > Wrote file successfully.

## MODELLO · 17/10 02:07:42

- `bash` (Get-Content "E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md" | Measure-Object -Line).Lines  [completed]
  > 921
  > 

## MODELLO · 17/10 02:07:45

Documento scritto: `E:\Dev\WhyCode\docs\SPEC-05-OTTIMIZZAZIONE.md`, 921 righe.

Summary (max 6 righe):
- Contiene le 12 sezioni richieste: regola d'oro, protocollo di misura (PROTOCOLLO-1 con warmup, mediana+MAD, interleaving, timeout, calibrazione), metriche complete, i tre meccanismi (A varianti multiple stile SwiftTrans, B ciclo execution-guided stile SuperCoder, C catalogo con 29 regole Python/JS/C/trasversali con prima/dopo, guadagni e rischi), guardrail, 3 livelli di aggressivita', report before/after con esempio compilato, benchmark standard con tabella anti-autoinganno, 5 casi completi con numeri.
- Aggiunte: appendici A (formato registro JSONL), B (comandi harness bozza), C (checklist di accettazione), riferimenti con i fatti chiave dei paper (SuperCoder 1,46x, SwiftTrans, TRACE 23,5%, MLGO -7%).
- Tutti i numeri sono dichiarati come esempi illustrativi da sostituire al primo run reale.
- Aperto: numero N varianti di default, scelta MAD contro bootstrap, CPU pinning, confronto output non deterministici, repo senza test, modello locale a livello 1, PGO per C, misura energia.
