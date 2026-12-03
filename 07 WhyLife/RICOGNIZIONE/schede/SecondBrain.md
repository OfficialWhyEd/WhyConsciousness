# SecondBrain (vault Obsidian, voce 114)
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: vault vero con struttura, grafo graphify generato (graph.json 208 KB, wiki 20 file) e 633 trascrizioni. Ma e una copia dal Mac, ferma al 19/10/2026. Non l ho aperto in Obsidian. Il grafo e del 25/07, vecchio.

1. Identita: un vault Obsidian che fa da memoria permanente di Claude. Note a mano (mappe, progetti) piu la cartella automatica "Claude Memory" con memorie e trascrizioni delle sessioni. [visto]

2. Dove sta
- Copia Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\SecondBrain. 1751 file, circa 38 MB. Ultima modifica 19/10/2026 13:34. [visto]
- Originale Mac: ~/Documents/SecondBrain (creato 08/05/2026, dichiarato in memoria). [dichiarato]
- Sul PC Windows: C:/Users/[utente]\Documents\OBSIDIAN\Database. Solo 10 file, 2,4 MB, impostazioni .obsidian e plugin, ultima modifica 18/03/2026. Non e questo vault. Nessuna nota dentro. [visto]
- Altri vault: nessuno trovato in E:\Cervello, E:\Dev e Documents (ricerca fino a profondita 4). Backup E:\05 BACKUP e GitHub non cercati.
- Git: non c e repo in questa cartella (non controllato oltre).

3. Perche e nato: Whyed voleva che ogni conversazione con Claude costruisse una base di conoscenza permanente e collegata in Obsidian. [dichiarato in project_second_brain.md e Setup Second Brain.md]

4. Problema che risolve: perdere il filo tra sessioni e tra Mac e PC. Dare a Claude una memoria che si puo cercare.

5. Funzioni reali [visto]
- Cartelle PARA: Inbox, 00 Maps, 10 Notes (non esiste), 20 Projects, 30 Areas (non esiste), 40 Resources, 50 Archive (non esiste), Templates.
- Home e 3 mappe (Progetti, Aree di vita, Risorse). Le mappe Aree e Risorse sono quasi vuote (22 e 27 byte). Inbox.md e vuoto.
- 3 template (Nota permanente, Progetto, Risorsa).
- Impostazioni Claude nel vault: CLAUDE.md, settings.json, skill graphify (SKILL.md di 55 KB). Hook PostCompact dichiarato, MCP "obsidian" filesystem dichiarato. [dichiarato, non provato]
- Claude Memory: 84 note .md dirette, 633 trascrizioni sessioni, indice index.json presente.
- graphify-out: grafo delle memorie con graph.json, graph.html, GRAPH_REPORT, wiki. Il report parla di 81 file, 320 nodi, 285 archi, 85 comunita (25/07/2026). Il CLAUDE.md del vault dice invece 143 nodi e 35 memorie: numeri vecchi, non allineati.
- graphify-out alla radice del vault: solo 2 file log, vuoti, del 19/10. Il watcher e acceso ma non scrive.

6. Tecnologie: Obsidian, Markdown, wikilink, graphify (skill, grafo senza costi API), MCP filesystem, hook Claude Code, JSON.

7. Test e risultati: nessun test. Numeri contati da me [visto]: 1751 file totali. Per tipo: 954 json, 781 md, 2 html, 2 canvas.

8. Misure per cartella
| Cartella | File | Nota |
|---|---|---|
| Claude Memory | 1710 (98%) | di cui graphify-out 988 (cache), transcripts 635, note dirette 86 |
| 00 Maps | 6 | 4 note + 2 canvas (2 byte, vuoti) |
| 20 Projects | 12 | solo 3 aree, vedi sotto |
| 40 Resources | 1 | copia di una nota di Projects/Remotion |
| Templates | 3 | |
| Inbox | 2 | vuota |
| .claude | 4 | |
| .obsidian | 5 | |
| radice | 6 | CLAUDE.md, 2 prompt per repo Why, Stato Progetti Giugno 2026 |
Date: tutto tra 18/10 e 19/10/2026 (e la data della copia dal Mac, non della scrittura). Trascrizioni da 18/10 04:53 a 19/10 13:34, 16,8 MB in totale. Le sessioni vanno dal 08/05/2026.
Le note vere scritte a mano sono pochissime (circa 10 in Projects e Maps). Il valore sta nella Claude Memory.

9. Progetti in 20 Projects [visto]
- WhyCremisi: 8 note (Overview, Architettura Sessione e Memoria, BotFace Design Vision, Compatibilita DAW, Design System, 2 sessioni maggio, standalone StartUp 1.html 88 KB). Presente in elenco.
- Remotion: 2 note (pipeline script video, fix render macOS 12). Presente in elenco (voce 42).
- Nessun altro progetto in 20 Projects.
Nomi che compaiono nel vault ma NON in 01-ELENCO.md: BotFace (e parte di WhyCremisi, forse non serve), SafeHaven (nota reference_safehaven_style), Area (bot Telegram, paper di analisi solo sul Mac, da memoria-unificata), CLACK (citato in CLAUDE.md e nel grafo, video layout). Da controllare se sono progetti veri.
In elenco ci sono, e il vault li cita: WhyPost, WhyJarv, WhyCavalry, WhyChat, bikegreen, newover/Giocher. "Stato Progetti Giugno 2026" li descrive (WhyPost "codice 100% completo, 10 cron", WhyJarv funzionante): [dichiarato, non verificato].

Maturita: 2/5. Struttura buona e memoria ricca, ma e un archivio fermo. Quasi nessuna nota curata, 3 cartelle PARA mai create, mappe vuote, watcher muto, grafo non aggiornato, mai provato su Windows.

10. Competenze: costruire una memoria a lungo termine per agenti, Obsidian e PARA, MCP, hook, knowledge graph.

11. Personalizzabile per altri: si, come kit "memoria dell AI per un professionista o uno studio". Servono template e pulizia. [ipotesi]

12. Settori: freelance, studi creativi, consulenti, piccoli team, formazione.

13. Problemi aziendali: conoscenza sparsa nelle chat, ripartire da zero a ogni sessione, onboarding di nuove persone. [ipotesi]

14. Lavoro mancante prima di un cliente
- Togliere dati personali (profilo, piano, feedback, trascrizioni). Presente anche una nota con possibile chiave API: project_whychat.md (non copiata qui). Le trascrizioni non le ho aperte.
- Decidere se il vault resta sul Mac, o va su Windows. Oggi sul PC c e un vault Obsidian vuoto con altro nome.
- Rigenerare il grafo e allineare i numeri.
- Riempire Inbox, Aree, Risorse o toglierle.
- Collegare con WhyCervello e WhyProtesi (vedi sotto) invece di tre sistemi separati.
- Provare che hook e MCP funzionano davvero.

15. Potenziale commerciale: medio [ipotesi]. L idea "memoria Obsidian + grafo per agenti" e richiesta, ma serve la parte pulita e demo. Niente prezzi. Come portfolio e gia buono.

16. Assistenza: aggiornare graphify, riordinare le note a ogni mese, archiviare le trascrizioni vecchie, controllare hook dopo gli aggiornamenti di Claude Code.

Fonti lette: ISTRUZIONI-SCHEDA, scheda Agenti-Why, memorie project_second_brain, Setup Second Brain, memoria-unificata-mac-windows (prime righe), Home, Mappa Progetti, CLAUDE.md del vault, Inbox README, Stato Progetti Giugno 2026 (prime 60 righe), GRAPH_REPORT (25 righe), 01-ELENCO.
Fonti non accessibili o non aperte: trascrizioni (635), user_profilo.md e altre note personali (non aperto), foto/audio/video (nessuno), E:\05 BACKUP, GitHub, Mac originale.
Licenze e dipendenze: Obsidian (gratis uso personale), graphify (skill locale), MCP filesystem (open source).
Relazioni: WhyCervello (voce 91, archivio ricercabile dell export ChatGPT) e WhyProtesi (voce 89, ogni messaggio registrato) fanno la stessa idea in altro modo: memoria cercabile dell AI. Collegate a Agenti-Why (memoria per agente), WhyCremisi, Remotion, WhyPost, WhyJarv. La memoria unificata Mac e Windows (decisa 29/08/2026) doveva fare da ponte: questo vault e la parte Mac. [dichiarato]
