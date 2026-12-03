# Verifica 02. Distillazione / WhyDistill (E:\Dev\WhyLocalLM\valutazione), 20/10

Comando: conteggio righe e lettura JSON di ogni `test-set\items-*.jsonl`.
Esito: A 20, B 20, C 20, D 26, E 15, F 15 = 116 compiti. Tutte le righe sono JSON valido (116/116). Il totale torna con il banco di prova.

Comando: lettura di `esiti\base-2026-10-19-congelato.md` (banco su "why", porta 1235, 19/10 16:23).
Esito: punteggio base 71/116 (61,2%). Per categoria: comprensione 7/20 (35%), stile 18/20 (90%), strumenti 19/20 (95%), codice 6/26 (23%), onestà 9/15 (60%), disponibilità 12/15 (80%). Tempo medio 6,6 s a compito.
Nota: il metodo "regole" cerca parole nel testo (es. "manca: modello"). Il voto è severo e grezzo, non dice se la risposta è buona.

Comando: ricerca cartella WhyDistill e file di addestramento in E:\Dev e E:\Cervello.
Esito: NESSUNA cartella WhyDistill. Nessun dataset di distillazione, nessun log di addestramento, nessun modello nuovo. Il dossier 16 dice che l'esito di "WhyDistill Fase 0" non è nel pezzo letto.

Cosa è stato fatto davvero (provato):
- test set congelato (18-19/10), con fonti verificate per la categoria codice (ground truth da WhyCode)
- script `valuta.mjs` (ultima modifica 19/10 16:27) e `misura-velocita.mjs`
- punteggio di partenza salvato, da battere dopo la distillazione

Cosa NON è stato fatto: la distillazione vera (raccolta dati dal maestro, addestramento, confronto con la base).

VERDETTO: Fase 0 "misurare da dove si parte" FINITA E PROVATA. Distillazione vera INTERROTTA, mai partita.
Primo passo per riprendere: decidere quale maestro e quale tipo (dati sintetici o addestramento), poi generare i dati sui punti deboli (comprensione 35%, codice 23%). Tenere la RAM sotto controllo (regola 09/10).
Nota: scrivere nel test set è vietato dopo il congelamento. Non toccarlo.
