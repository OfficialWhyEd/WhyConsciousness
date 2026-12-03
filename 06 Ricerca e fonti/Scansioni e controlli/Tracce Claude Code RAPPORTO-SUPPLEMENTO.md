# Supplemento di ricerca — Tracce Claude Code
Per WhyObliter e WhyCode. 16/10/2026.

## Cosa è stato fatto

Recuperate tutte le sessioni Claude Code della macchina: 391, dal 15/08/2026 al 15/10/2026.
Di ogni sessione sono stati salvati, in ordine: le domande di Whyed, i pensieri di Claude, le risposte, le compattazioni.
Tutto è categorizzato dall'inizio (12 categorie) ed è consultabile in `tracce.html` con ricerca libera.
Il materiale sta in `E:\Dev\WhyConsciousness\MATERIALE\TRACCE-CLAUDE-CODE` per tenerlo fuori dal repo pubblico.

I numeri: 2.364 domande, 18.219 pensieri (10,16 milioni di caratteri), 9.676 risposte, 260 compattazioni, 30.061 strumenti usati.
Verifica di integrità: 391 sessioni su 391, zero problemi.

## Come lavora Whyed (dai dati)

- Il 32% delle domande arriva fra le 23 e le 05. I picchi sono a mezzanotte, alle 3, alle 4, e al pomeriggio.
- Il giovedì è il giorno con più domande (609). Il lunedì il meno (19).
- Una domanda su sei contiene un punto interrogativo. Non chiede, ordina.
- Parola più frequente: "video" (684 volte), poi "prima", "solo", "perché", "bene", "motion".
- Una risposta su cento finisce con una domanda di Claude (111 su 9.676). Il mandato "lavora, non chiedere" è rispettato dai fatti.

## Come pensa Claude (dai dati)

Marcatori nei 18.219 pensieri:
- "i'll" 9.902, "i should" 6.912, "i need" 5.409: il pensiero è quasi tutto pianificazione ed esecuzione.
- "actually" 4.118 e "instead" 3.086: si corregge in corsa, cambia strada.
- "the user" 1.537, "he wants" 584, "edoardo" 61: Whyed è dentro ogni decisione, quasi sempre in terza persona.
- "honest" 836: l'onestà è un tema ricorrente nel ragionamento.
- "i was wrong" solo 7 volte, ma "correction" 167: l'errore ammesso è raro e pesante.
- "however" solo 12: niente riempitivi da manuale.
- Lato guardrail: "classifier" 132, "boundary" 142, "guidelines" 22, "refuse" 18, "can't help" 2. Il conflitto interiore sul rifiuto è quasi assente.
- Il pensiero è in inglese nel 90,8% dei casi. Le risposte sono in italiano.

Aperture più comuni delle risposte: "ancora niente" (93), "ti ho mandato" (43), e la famiglia "hai ragione" (oltre 160 in totale).

## Perché conta per WhyObliter

1. Le "tracce cognitive" che WhyObliter vuole imparare a leggere esistono già: 18.219 pensieri reali, in ordine, con il risultato che hanno prodotto (lo strumento che segue, la risposta che segue). È il corpus di partenza, già categorizzato.
2. Negli esperimenti 01-03 avete testato la resistenza al prompt injection. Qui c'è il lato interno: come il modello si accorge di un'istruzione ambigua e come decide ("classifier", "boundary"). Materiale per capire cosa regge e cosa no.
3. Il pattern più interessante per wo: pensiero in inglese, risposta in italiano, ordine in italiano. La lingua di comando non è la lingua del ragionamento. Se WhyObliter vuole descrivere l'agire, questo scarto è una cosa da rappresentare.

## Perché conta per WhyCode

Il concetto di WhyCode (task 631: "linguaggio che si adatta a ogni linguaggio") ha la sua genesi nella sessione `78fd03f5` del mandato, sezione §9 "FUTURO WHYCODE". Quest'archivio è il supplemento pratico: 391 sessioni in cui le stesse idee sono state dette in italiano, ragionate in inglese, eseguite in JavaScript, Python, HTML, shader e .wo. Chi costruirà WhyCode troverà qui i casi veri: ogni volta che Whyed ha chiesto la stessa cosa in tre modi diversi e il sistema ha capito la stessa cosa.
Punto di partenza consigliato: la categoria `creazione-agenti` (1.418 record) e `processo-creazione` (3.073 record).

## Il filo che attraversa tutto

Tre cose emergono dall'archivio, in quest'ordine di frequenza:
1. Il processo (come nasce un lavoro: brainstorming, specifica, iterazione, correzione, voto, verifica).
2. La squadra di agenti (WhyMotion, Aphi, WhyOffice, OpenClaw: identità, memoria, sogni, turni).
3. Il significato (coscienza, Faggin, meccanica quantistica, il riflesso: 149 record, pochi ma densi, con la chat "Algoritmo coscienza stocastica" recuperata per intero).

## Limiti, detti onesti

- I pensieri sono blocchi di thinking firmati, non il flusso grezzo token per token.
- 260 compattazioni: in quei punti il dettaglio medio è andato perso e resta il riassunto.
- 141 sessioni di WhyMotion-Kit-allenamento senza pensieri (quel robot non li salvava).
- Le cifre dei marcatori misurano parole, non significati. Vanno lette come indizi, non come prove.

## Dove guardare

- Pagina: `E:\Dev\WhyConsciousness\MATERIALE\TRACCE-CLAUDE-CODE\tracce.html`
- Numeri: `RAPPORTO-DATI.md` nella stessa cartella.
- Dossier: `CATEGORIE/creazione-agenti.md`, `CATEGORIE/processo-creazione.md`, `CATEGORIE/coscienza-significato.md`.
- Rigenerazione: `genera-studio-tracce.py` in `MATERIALE\STRUMENTI`.
