# Analisi profonda 03: WhyCode (OpenCode, 404 messaggi, 17-19/10)
Letti: i tuoi 13 messaggi veri + dossier 12 + stato del repo. Fatto da me il 20/10 sera.

## Cosa hai chiesto (in una riga)
Una lingua che parla tutte le lingue, esistenti e future. Il modello non deve conoscere ogni linguaggio: lo studia al momento, o ne inventa uno su misura, e il codice che esce è molto ottimizzato. Utile per reverse engineering e per nuovi modi di approccio. Approccio "whystocastic" e "whyquantum", che si sposano con WhyConsciousness. Poi: repo con un README carino.

## Le tue parole che contano
- "non devi fermarti", "concludi".
- "fai test ancora più profondi fino a che WhyCode non è completo, realistico, credibile, competitivo, utilizzabile tutti i giorni".
- Ultimo: "approvo, parti con F1. Vai dritto, senza fermarti a chiedere. Dimmi solo cosa hai fatto quando hai un pezzo che funziona."

## Cosa è stato fatto davvero (con prova)
- F0 kernel committato (55a632e, 9d7212b). Test: 194, poi 240.
- Repo GitHub privata creata il 18/10, push su main fatto da DeepSeek.
- F1 comprensione iniziata (web-tree-sitter WASM 0.25.0). Copertura "ignoto" scesa da 92% a 99% di riconosciuto.
- Ora: branch `comprensione-wip-2026-10-20`, 266 test verdi, tsc pulito (provato 20/10). Main intatto.

## Cosa manca
1. VERIFICATO 20/10 sera: `tsc --noEmit` pulito (0 errori) e 266/266 test verdi sul branch wip. I "12 errori" non ci sono più. Restano i difetti di contenuto (punti 3 e 4).
2. Test di valuta.ts e import.ts scritti ma mai eseguiti.
3. Conflitto UAST: 30 etichette contro 15. Allineamento di FORMATI.md rimandato.
4. Drift degli id prova (UUID contro PR-AAAA).
5. Mini-linguaggi L1-L3 non iniziati.
6. SPEC-01 e FORMATI da approvare da te.
7. Decisioni aperte nel PIANO: sintassi del kernel, 15 etichette UAST, formato comprensione, terza lingua umana, coppia interop F4, benchmark F5, SQLite e binding tree-sitter.
8. README "carino": non confermato.

## Perché (letto nelle tue parole)
WhyCode è la base di WhyObliter e il pezzo che unisce i modelli locali alla filosofia Why. Per te non è solo un tool: è l'idea che l'AI capisca invece di imitare.

## Il rapporto con DeepSeek qui
Solo 13 tuoi messaggi su 404: DeepSeek ha lavorato da solo per ore, come volevi ("vai dritto"). Funzionava. Il difetto: ha lasciato F1 con difetti di contenuto aperti senza dirlo chiaramente. Io: stessa continuità, ma "fatto" solo con test verdi.

## Cosa faccio adesso
Nessun merge senza il tuo OK. Provato: tsc e test verdi. Restano da fare i punti 2-5. Il merge in main aspetta il tuo OK. Prossima analisi: pensiero latente (245 messaggi).
