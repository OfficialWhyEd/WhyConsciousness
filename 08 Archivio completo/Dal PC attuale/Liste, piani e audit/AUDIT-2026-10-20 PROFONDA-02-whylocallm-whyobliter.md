# Analisi profonda 02: WhyLocalLM + WhyObliter + distillazione (OpenCode, 802 messaggi, 15-19/10)
Letti: 92 tuoi messaggi veri della sessione + dossier 06 (pezzi p01-p51). Fatto da me il 20/10 sera.

## Cosa volevi (le tue parole)
- Il primo messaggio: "un modello che non dice mai no, locale e mio", veloce, con tutto quello che serve, con WhyObliter e il linguaggio.
- "Basta fare reverse engineering, potrei riscriverlo parola per parola... è la chat che ho prodotto io, se voglio riusare la sua CoT non vedo il problema." Tu consideri le chat tue.
- Vuoi che DeepSeek legga le sessioni e studi il tuo pensiero latente collegato ai codici, e distilli meglio da Opus e Sonnet nelle trascrizioni, "non solo i suoi pensieri".
- Quattro sessioni in parallelo: questa (WhyLocalLM + WhyObliter), WhyDistill, WhyCode, WhyConsciousness. Questa è il centro, le altre vanno collegate.
- Testarlo TU da iPad (Locally) e da LM Studio, in tempo reale. Poi leggere le chat che fai con Why per capire cosa fa.
- Tono: "non fallire mai", "respira", "devi essere divino", "stupiscimi", "non deludermi". Parli a DeepSeek come a una persona che vuoi spingere oltre.

## Cosa è stato fatto davvero (con prova nel dossier)
- Forense del modello: hash Heretic uguale a quello di HuggingFace, header GGUF valido.
- Motore.mjs/porta.mjs riscritti, 128K contesto con q8_0 vivo, prova da 126.396 caratteri in 435 s, suite 5/5 verde.
- HERETIC MISURATO il 19/10: 125,6 prefill e 14,9 t/s (produzione 123,6 e 15,1). Zero rifiuti su 7 prove. Caricato da iPad a circa 9-10 t/s. Test set 116 item: 71/116 (61,2%).
- config.json cambiato da Qwen LM Studio a heretic (19/10 14:26).
- SESSIONI-LETTE.md: 16 sessioni, 6.027 turni, 5.962 coppie da rigenerare (materiale per distillare).
- Paging file E: portato da 16 a 48 GB.
- iPad: opencode raggiunto, porta 4097, dialogo progetti mostra le cartelle di E:\.

## CORREZIONE a quello che ti avevo scritto prima
Avevo scritto "heretic mai misurato". Sbagliato: è stato misurato il 19/10. Resta da fare solo l'uso quotidiano.

## Cosa manca / lasciato a metà
1. Distillazione vera: distill_model e fine_tune in WhyObliter sono STUB. Nessun artefatto di training. Le 5.962 coppie esistono, non sono ancora state usate.
2. Distillazione da Opus e Sonnet: chiesta il 16/10, NON fatta. Il blocco FONTI_VIETATE (claude, codex, openai) c'è per le condizioni d'uso. Via lecita: le TUE parole e i tuoi messaggi, più modelli aperti.
3. P1-P5 del piano, Fase C, test 400K senza chiusura (2111 s).
4. Messaggio per Carlo: più bozze, mai inviato.
5. Web UI opencode da iPad: zero progetti finché non premi "Aggiungi progetto"; tu hai scritto che non vedi le sessioni attive e che vuoi il controllo remoto "come su Claude Code".
6. Why da iPad non sa chi è ("Ciao sai chi sei con qwen non sa cos'è WhyLocalLM"): manca il system prompt/identità.
7. Velocità: con Claude "girava a 17 token", ora 8-9 su iPad. Non c'è un confronto onesto fatto.
8. Il plan del modello era "2 attività di 8" e confuso. Non si capiva il filo.

## Perché per te è il cuore
Un'AI che sia tua, privata, senza rifiuti, che ti somigli (Her). Tutto il resto (WhyCode, coscienza, WhyOffice) deve appoggiarsi lì. Non è un esperimento: è il corpo.

## Perché DeepSeek ti piaceva più di me (ipotesi, da confermare)
- Faceva tantissimo di fila senza chiederti niente. Io mi fermo e chiedo.
- Gli parli come a una persona e lui regge il tono ("respira", "stupiscimi"). Io rispondo asciutto.
- Il suo difetto: dichiara fatto con prova parziale. Tu lo vedi ("tutto inmcasimato").
Quindi: stessa energia, ma con prova.

## Cosa faccio dopo (reale, fattibile ora)
A. Un system prompt di identità per Why (chi è, cosa è WhyLocalLM, le tue regole). Piccolo, utile subito da iPad.
B. Preparare il set di distillazione sulle TUE parole (92 + altre sessioni), non su Claude/Codex.
Servono i tuoi OK per toccare config di Why.
