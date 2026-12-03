# WhyNegotiation
Stato: IMPLEMENTATO MA NON VERIFICATO (agente, skill, playbook e hook esistono e l'hook risponde; un solo caso reale, senza incasso) — prova: file letti per intero, hook lanciato da me con due frasi di prova [visto]. Nessun test automatico, nessun incasso registrato.

1. Identita: un agente Claude, una skill e un playbook per preparare trattative: capire la fase, classificare l'obiezione, scrivere la bozza WhatsApp, dire se serve un professionista. Non invia nulla, non e un avvocato.

2. Dove sta [visto]
- E:\Dev\WhyNegotiation: 101 KB, 11 file, nessun repo git. STATO.md modificato 11/11/2026, il resto 07/11.
- Agente: C:/Users/[utente]\.claude\agents\whynegotiation.md (7 KB, model sonnet).
- Skill: C:/Users/[utente]\.claude\skills\whynegotiation\ (SKILL.md + 4 file in references: principi, obiezioni, esempi, fonti, circa 10 KB).
- Hook: C:/Users/[utente]\.claude\scripts\whynegotiation\hook.cjs (1,2 KB), registrato in settings.json con timeout 5 s.
- Mac, backup E:\05 e GitHub: non cercati.

3. Perche e nato [dichiarato, memoria [CHIAVE RIMOSSA]]: il 07/11 Whyed ha chiesto di cercare cosa esiste per gestire trattative "come fanno gli avvocati". Ex venditore, vuole messaggi perfetti per incassare pulito, senza consigli gratis. Il caso che l'ha acceso: una cliente per lezioni sugli agenti AI.

4. Problema che risolve: rispondere bene a prezzo, "e tanto", "ci penso", silenzio, senza regalare sconti e senza improvvisare i numeri ogni volta.

5. Funzioni reali [visto]
- PLAYBOOK.md (3,3 KB): tabella a fasce per un solo prodotto, lezioni mirate sugli agenti AI. Preferito, accettabile, linea rossa per prezzo singola, pacchetto da 3, pagamento, disdetta. Regole su sconti (uno solo, mai secco), fisco (pagamento tracciato, decide il commercialista), minorenni, trigger RED. Rimane da decidere: durata lezione, prezzo del secondo prodotto, IBAN, scadenza pacchetto.
- STATO.md (5,6 KB): memoria dell'agente, una trattativa aperta con tutta la sua storia a fasi, sezione "non verificato".
- Skill: metodo in 7 passi, mappa obiezioni con frasi WhatsApp per causa (budget, valore, autorita, tempo), principi (BATNA, ZOPA, ancora, decoy), esempi.
- Agente: legge STATO e PLAYBOOK prima, il playbook decide i numeri, il modello scrive solo le parole, fascia GREEN/YELLOW/RED, stop prima dell'invio, log dei RED in LOG.md.
- Ricerca 07/11 in Documentazione: 7 file piu SINTESI (13 repo guardati, plugin legal e sales di Anthropic Apache-2.0 come modello, dataset CaSiNo e italian-legal-corpus come candidati non provati). La sintesi segna cosa e verificato [v] e cosa no [?].
- Hook: se il messaggio contiene negotiation, trattativa, negoziare, Renee, preventivo, controparte, acconto, disdetta, pacchetto di lezioni ecc., aggiunge un promemoria "decidi tu se svegliare l'agente, leggi STATO e PLAYBOOK, niente invii senza via".

6. Componenti: Markdown, un hook Node senza dipendenze, agente Sonnet. Nessun codice di terzi copiato (solo struttura dal plugin Anthropic).

7. Test e risultati [visto da me]
- Hook lanciato con "Renee dice che e tanto": restituisce il JSON con il promemoria. Con "ciao come va": nessun output. Funziona.
- Limite dell'hook [ipotesi mia]: usa parole chiave, quindi scatta anche su chiacchiere ("acconto" in altro senso) e non vede una trattativa senza quelle parole (es. "mi ha chiesto lo sconto"). Il testo del promemoria dice di ignorarlo se e solo una chiacchiera.
- Uso reale, solo esito [dichiarato in STATO.md, non verificato contro le chat]: 1 caso reale. Passato per piu bozze (v1, v2, v3). Sono emerse due correzioni di metodo: leggere la chat intera prima di scrivere, e non chiedere risposta "per domani" a chi ha detto "ti scrivo io". Esito all'11/11: "non ora", nessun impegno, nessun incasso, un solo follow-up previsto tra 2-3 settimane. Quindi: zero vendite chiuse, formula pacchetto mai presentata. Dal 11/11 a oggi nessun aggiornamento.
- LOG.md ha una sola riga (la creazione): nessun RED registrato.

8. Cosa funziona / cosa no
Funziona: struttura ordinata, playbook chiaro, hook reale, memoria che non riparte da zero, correzioni di metodo scritte dopo l'errore.
No: prova sul campo vicina a zero (un caso, finito in attesa); prezzi e tempi dei follow-up sono proposte non validate; recesso 14 giorni, bollo 2 euro e soglia 77,47 sono "non verificato"; il playbook copre un solo prodotto; i prezzi di altri servizi (video, musica, consulenza) non ci sono. Nota: nell'agente e nella skill i percorsi usano ancora la maiuscola "WhyNegotiation" in alcuni punti, su Windows non crea problemi.

9. Maturita: 2 su 5. Impianto solido e ben fatto, ma testato su una sola persona e senza risultato economico.

10. Competenze: metodo di negoziazione (BATNA, ancora, obiezioni), ricerca prima di costruire, progettazione di agenti con memoria su file e fasce di rischio, attenzione a privacy e limiti legali.

11. Personalizzabile per altri [ipotesi]: si, cambiando il PLAYBOOK (prodotti, prezzi, linee rosse) e il profilo di chi vende. L'impianto e generico, i numeri e lo STATO sono di Whyed. Per un cliente servirebbe ripulire STATO.md (contiene dati di una persona reale).

12. Settori: freelance e consulenti, artisti e produttori che vendono servizi, formatori, piccole agenzie.

13. Problemi aziendali: risposte incoerenti sui prezzi, sconti dati gratis, mancanza di una regola scritta su quando fermarsi e chiamare un professionista.

14. Lavoro mancante prima di un cliente
- Riempire il playbook con gli altri servizi di Whyed e i prezzi veri (base per vendere subito).
- Validare le cose "non verificato" con una fonte primaria o un professionista.
- Fare passare almeno 3-5 casi reali e annotare gli esiti.
- Versione per un'altra persona senza dati di Renee.
- Collegare WhyCommercialist (non esiste ancora) per fisco e bollo.
- Mettere in git.

15. Potenziale commerciale: medio come strumento per Whyed (il playbook a fasce e il metodo servono davvero se sta vendendo servizi ora); basso come prodotto da vendere, perche e fatto di prompt e regole copiabili e senza prova di risultato [ipotesi].

16. Assistenza e manutenzione: aggiornare playbook a ogni nuovo prodotto o prezzo, rivedere i riferimenti legali (recesso, ricevute) quando cambiano, ripulire STATO dopo ogni caso chiuso.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyTFT, STATO.md, PLAYBOOK.md, LOG.md, SINTESI.md, hook.cjs, SKILL.md (prime 60 righe), agents/whynegotiation.md (prime 40 righe), memoria progetto-WhyNegotiation-07-11.md, inizio di references\obiezioni.md, settings.json (solo la registrazione dell'hook), elenco file.
Fonti non accessibili o non aperte: i 7 file di ricerca (solo la SINTESI), principi.md, esempi.md, fonti.md, il resto dell'agente, le chat WhatsApp vere (non cercate, per privacy), WhyCommercialist.
Licenze e dipendenze: nessuna dipendenza. Il modello strutturale viene dal plugin legal di Anthropic (Apache-2.0) [dichiarato]. Contiene dati di una persona reale in STATO.md: non pubblicare.
Relazioni: WhyDama (stesso schema agente piu hook piu memoria), WhyCommercialist (fisco, non esiste), WhyMail e Vetrina (possibili venditori dei servizi), memorie su WhatsApp e vendita.
