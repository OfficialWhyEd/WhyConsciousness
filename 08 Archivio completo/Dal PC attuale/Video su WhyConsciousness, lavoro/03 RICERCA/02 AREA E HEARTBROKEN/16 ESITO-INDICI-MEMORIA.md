# Esito della verifica degli indici di memoria

Cinque database letti in sola lettura. Le tabelle files e chunks sono state confrontate con i file corrispondenti, senza copiare embedding o contatti. Fonte e hash nel registro 14.

| Database | Chunk | File indicizzati | File mancanti oggi | Chunk divergenti |
|---|---:|---:|---:|---:|
| cavegirl | 5 | 2 | 0 | 1 |
| grokka | 16 | 3 | 0 | 0 |
| heartbroken | 71 | 19 | 0 | 0 |
| jetty | 3 | 1 | 0 | 0 |
| main | 0 | 0 | 0 | 0 |

Il database di Heartbroken non contiene diari grezzi aggiuntivi: tutti i 71 chunk confrontati coincidono con le righe dei file esistenti. Ciò non certifica che la memoria sia completa rispetto a tutta la storia, soltanto che l'indice esaminato è coerente con quei documenti.

Cavegirl conserva una piccola variante: l'indice include una regola di persistenza della skill caveman che il file corrente non contiene. Il testo della variante è salvato nel registro 15. Non è un nuovo diario e non prova da solo un cambiamento del comportamento.

Il database main non contiene chunk in questo snapshot. I sei sogni finali del registro 10 esistono comunque nei JSONL main: una ricerca limitata all'indice di memoria li avrebbe mancati. Questo è un motivo concreto per controllare in parallelo file, sessioni e database.

Attribuzione: chunks.model identifica il modello di indicizzazione/embedding e non va usato come prova del modello generatore del testo. Per i sogni, il modello riportato è quello dei messaggi assistant nel JSONL.

Il primo controllo dei database non ha trovato il diario grezzo di Area. Non conclude che sia perduto: lo snapshot è del vecchio Windows e le sessioni Mac indicano percorsi ulteriori da recuperare.
