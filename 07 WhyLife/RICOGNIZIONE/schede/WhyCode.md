# WhyCode
Stato: IN SVILUPPO (nucleo FATTO VERIFICATO) — prova: 283 test passati, 0 falliti, lanciati da me il 17/11/2026 su una copia fuori dal repo (npm test: tsc + node --test, 6 s). Include il lavoro non committato. Le promesse grandi (scrivere in ogni linguaggio, ottimizzare, incastro) restano IDEA NON IMPLEMENTATA.

1. Identita: un linguaggio con kernel proprio (sintassi in italiano) pensato per studiare al momento codice mai visto, ricavarne la grammatica e scrivere nel linguaggio che serve. Due idee guida: WhyStocastic (apre le varianti) e WhyQuantum (sceglie in modo deterministico e registrato).

2. Dove sta
- PC: E:\Dev\WhyCode. 645 file fuori da .git e node_modules, 11 MB. node_modules 46 MB (installato, 6 pacchetti). src: circa 4.900 righe TypeScript. 26 file di test.
- Git locale: 4 commit [visto]. Branch attivo comprensione-wip-2026-10-20, ultimo commit e126faf del 20/10/2026 (266/266 test, 12 errori tsc chiusi). Main si ferma a 9d7212b del 18/10.
- GitHub: OfficialWhyEd/WhyCode, PUBBLICA [visto con gh], senza licenza. Ultimo push 18/10/2026 02:28, cioe main. Il branch comprensione non e su GitHub: 2 commit solo locali.
- Lavoro NON committato [visto, git status]: 6 file modificati (comprensione/index.ts, whycode.ts, test) e nuovi: src/comprensione/inferenza-grammatica.ts (10 KB, 20/10), esempi/mini-linguaggi (l1, l2, l3), test golden, test mini-linguaggi, test unit inferenza. Se il disco si perde, vanno persi.
- Mac e backup E:\05 BACKUP: non controllati.

3. Perche e nato [dichiarato, README e agente]: idee di Whyed (14/10 "far comprendere ogni parola ogni frase leggibile male", 17/10 "ottimizzazione di codice notevole"). Filosofia presa da WhyCremisi: non serve conoscere tutto in anticipo.

4. Problema che risolve [dichiarato]: leggere e integrare codice in linguaggi sconosciuti, rari o interni di un'azienda, senza avere un modello preaddestrato su quel linguaggio.

5. Funzioni reali [visto]
- Kernel: tokenizer, parser, AST, valutatore, stampa, import (src/kernel). README dice K-001..K-120, non contati da me.
- Memoria: schede salvate e ricaricate con storico e backup, nomi con traversale rifiutati (src/memoria).
- Motore: client verso WhyLocalLM (HTTP), retry, errori codificati, JSON validato con zod (src/motore).
- Comprensione: UAST, tree-sitter (web-tree-sitter, cartella vendor 852 KB) e, non committata, inferenza-grammatica.ts per i mini-linguaggi.
- CLI node build/tools/whycode.js con controlla e stampa; golden test; scripts collaudo e stato (PowerShell, non lanciati).

6. Componenti: TypeScript 7, Node 22+, web-tree-sitter 0.27, zod 4. Motore LLM esterno: WhyLocalLM (porta 1235). Docs: 11 file (SPEC-01..09, PIANO, FORMATI).

7. Test e risultati
- [lanciato da me, 17/11/2026] 283 test, 283 passati, 0 falliti, 4,4 s di test. Nessun test usa un modello vero, motore finto.
- [dichiarato, commit] 240 test e collaudo superato il 18/10 (Fase 0); 266 il 20/10.
- Non lanciati: npm run collaudo (PowerShell), golden:verifica a parte, qualsiasi prova col motore acceso.

8. Cosa funziona / cosa no
Funziona: kernel, memoria, motore come client, base della comprensione, tutto coperto da test.
Non c'e [visto dalla struttura, le SPEC 04 e 05 non hanno cartella in src]: sintesi in altri linguaggi, incastro nello stile di casa, ottimizzazione con misure. WhyStocastic e WhyQuantum sono nelle SPEC (SPEC-03), da me non verificato che il codice le implementi. La cartella kb e vuota, registro quasi vuoto. Nessuna prova su codice reale di un linguaggio sconosciuto, solo 3 mini-linguaggi di esempio.

9. Maturita: 2/5. Base solida e ben testata, ma la promessa del README e quasi tutta ancora da costruire. Il merito e la disciplina dei test.

10. Competenze: progettazione di linguaggi (tokenizer, parser, valutatore), AST e UAST, inferenza di grammatica, TypeScript rigoroso, test e golden test, specifiche scritte prima del codice, integrazione con LLM locale.

11. Personalizzabile per altri: in parte. Il kernel e le schede sono generici, il motore e legato a WhyLocalLM. [ipotesi]

12. Settori: aziende con linguaggi interni o legacy (DSL, COBOL, script di macchine), tool per sviluppatori, migrazione di codice. [ipotesi]

13. Problemi aziendali: capire e documentare codice in linguaggi poco diffusi, tradurre in modo verificato verso linguaggi moderni. [ipotesi]

14. Lavoro mancante prima di un cliente
- Committare e spingere subito il branch e il lavoro non committato; decidere il merge in main (serve il suo OK).
- Implementare sintesi, incastro e ottimizzazione (SPEC 04, 05) con prove vere.
- Prova su un linguaggio reale mai visto con risultato misurato.
- Licenza, README aggiornato a cio che esiste davvero, installazione semplice.
- Dimostrazione pubblica (demo) con numeri.

15. Potenziale commerciale: medio, ma lontano [ipotesi]. L'idea e forte e rara, oggi pero non c'e un prodotto da mostrare.

16. Assistenza e manutenzione possibili: aggiornare grammatiche e parser, estendere a nuovi linguaggi del cliente, test e collaudo ad ogni cambio, manutenzione del motore locale. [ipotesi]

Fonti lette: ISTRUZIONI-SCHEDA.md; scheda esempio WhyObliter.md; README.md (prime 60 righe); package.json; agente whycode.md (prime 100 righe); memoria opencode-sessioni-12-19-10.md (righe che citano WhyCode); git status, log, branch; gh repo view e gh api commits; elenchi cartelle; output di npm test.
Fonti non lette o non accessibili: contenuto di docs\SPEC-*, PROGETTO.md, codice di kernel e comprensione (solo conteggi e nomi), scripts PowerShell, Mac, E:\05 BACKUP.
Licenze e dipendenze: licenza non dichiarata (repo pubblico senza licenza). Dipendenze: web-tree-sitter, zod, TypeScript. Nessuna chiave trovata.
Relazioni: WhyLocalLM (motore), WhyConsciousness (memoria che cresce), WhyCremisi (filosofia), WhyObliter (altro linguaggio, distinto).
