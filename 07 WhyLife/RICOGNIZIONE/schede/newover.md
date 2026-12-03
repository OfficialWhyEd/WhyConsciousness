# newover (the game)
Stato: IN SVILUPPO (motore server con test verdi, nessun client, nessun gioco giocabile) — prova: ho lanciato `node --test` su una copia nel scratchpad, 95 test su 95 passati, 22 suite, 0.2 secondi [visto]. Server non avviato.

1. Identita: RPG sandbox multiplayer "AI-native" di Whyed (firmato Edo/WhyEd). Mondo vivo non scriptato, NPC con "anima" in file, un LLM che racconta. Per ora e un motore server in Node, senza grafica.

2. Dove sta: copia dal Mac in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\newover - the game [visto]. 105 file, circa 1,2 MB, copiati il 18/10. Nessun .git, nessun commit [visto]. Nessun repo su GitHub: `gh repo list` non mostra newover, solo WhyCremisi tra i risultati simili [visto]. Altre copie su PC o su E:\05 BACKUP: non cercate. La memoria dice che la cartella originale sul Mac era ~/Documents/Progetti/newover - the game [dichiarato].

3. Perche e nato: Whyed vuole un gioco per se e gli amici, con orizzonte commerciale, dove il mondo non e scritto a mano e la storia si rigenera. Riferimenti citati: Outer Wilds, Red Dead, Baldur's Gate, Palworld, Scribblenauts, No Man's Sky [dichiarato, design\BRIEF-v3.md e memoria project_gioco_capybara_engine, luglio 2026].

4. Problema che risolve: nessun problema aziendale. E un progetto creativo. Idea tecnica: far costare poco gli NPC intelligenti usando l'LLM solo dove serve.

5. Funzioni reali [visto nel codice, 3823 righe in server, shared e test]
- ECS custom (entita, componenti, sistemi, world) e tick manager.
- World Mood Vector per zona (tensione, prosperita, mistero, decadimento) con decadimento nel tempo.
- Soul file: file Markdown per NPC e oggetti (data\souls: eldrin, mara, frostbrand e altri), con memoria.
- Router LLM a 3 livelli: statico, Groq, Gemini, con cache (level0, level1, level2, router.js).
- Sistemi di gioco: combattimento, dadi, economia, crafting, quest generator, relazioni, pathfinding, movimento, progressione, primo contatto, comportamento entita, audio e animazioni (controller).
- Mondo: generazione terreno con noise simplex (shared\), delta store, zone, placeholder.
- API WebSocket (ws-handler.js) e server\main.js.
- Non visto: client Three.js, grafica, asset, musica. Three e in package.json ma nessun file client.

6. Componenti: Node ES modules, dotenv, ws, three (dichiarato in package.json). LLM: Groq e Gemini via chiavi in .env. Il brief cita anche WFC, pipeline LoRA su Hugging Face, TTS, musica adattiva a stem, ma non li ho visti nel codice [dichiarato].

7. Test e risultati: `node --test test/*.test.js` su copia, 95 pass, 0 fail, 22 suite, 226 ms [visto, oggi]. Coprono combattimento, crafting, economia, ECS, pathfinding, soul file e memoria, mood, terreno, cache LLM, quest, relazioni, delta store, dadi, primo contatto. Tutti puri, senza rete. Non ho provato avvio server, chiamate LLM o WebSocket. Il comando npm usa il glob `test/**/*.test.js` che puo cambiare in base alla shell, io ho usato `test/*.test.js`.

8. Cosa funziona / cosa no
Funziona [visto]: logica dei sistemi sotto test unitari.
Non verificato: server vero, router LLM con chiavi vere, multiplayer.
Manca [visto]: client e grafica, asset, musica, loop di gioco giocabile. Nel brief il "Documento 4" (economia, matchmaking, ladder, thread narrativi) e dichiarato MANCANTE.
Nota: data\souls\objects\sex.md e un oggetto di prova creato dal sistema di crafting ("sex", prima forma dal pensiero), contenuto innocuo. Da ripulire se si mostra a terzi.

9. Maturita: 2 su 5. Architettura chiara e testata, design scritto molto bene, ma zero gioco da vedere.

10. Competenze: architettura di sistemi di gioco, ECS, orchestrazione LLM a costi bassi (3 tier, cache, fallback tra chiavi), design di gioco documentato, ricerca prima di costruire, test unitari, disciplina di processo (AGENTS.md con regole su licenze CC0, conferme prima di cambiare schemi).

11. Personalizzabile per altri: il motore si, come base per NPC con memoria e missioni generate per un altro mondo o tema. Il gioco intero no, e visione personale. Serve client e contenuti.

12. Settori: giochi indie, esperienze narrative, simulazioni sociali, formazione con personaggi simulati, prototipi per studi che vogliono NPC con LLM economici.

13. Problemi aziendali: contenere il costo di NPC con LLM (budget di cognizione a tier) e coerenza della storia (codice tiene lo stato, LLM racconta). Utile come pezzo di prova, non come prodotto per un cliente.

14. Lavoro mancante prima di un cliente
- Client giocabile (la memoria cita il fork di Capybara 2D come scheletro, non visto qui) e prima demo che si vede.
- Avviare il server e provare router Groq e Gemini dal vivo.
- Scrivere il Documento 4 mancante.
- Git, CHANGELOG (AGENTS.md lo richiede, non c'e), README della radice.
- Ruotare le chiavi: .env con 4 chiavi Groq e 2 Gemini e dentro la copia, presente chiave in .env (non copiate qui). .gitignore lo esclude ma la cartella e stata copiata.
- Asset CC0 verificati, musica di Whyed a stem.

15. Potenziale commerciale: medio come gioco o demo tecnica, basso come prodotto vendibile a breve [ipotesi]. Il vero valore e il motore NPC a costo contenuto e l'idea musica adattiva di un producer, ma i giochi con NPC LLM sono un campo affollato (AI Town, altri) e serve un gioco da vedere.

16. Assistenza e manutenzione: cambio di API Groq e Gemini, quote delle chiavi, aggiornamento di three e ws. Se ci sono utenti, serve gestione dei salvataggi e dello schema (AGENTS.md vieta di cambiarlo senza conferma).

RISCHIO ORIGINALITA: non e un rifacimento di un gioco famoso. Prende ispirazioni di meccaniche (dadi, famigli, creazione oggetti, musica adattiva) mescolate, e nelle note ha l'idea di rimescolare asset CC0. Il rischio e solo la somiglianza di singole meccaniche con Palworld e Scribblenauts, normale e non copiabile come marchio. Codice scritto da Whyed con agenti, non copiato da altri repo [visto nello stile, ipotesi sull'autore; il brief lo firma Edo/WhyEd].

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyTFT, elenco completo file, package.json, AGENTS.md, design\README.md, inizio di design\BRIEF-v3.md, .env.example/.env (solo nomi delle variabili), data\souls\objects\sex.md (prime righe), memoria project_gioco_capybara_engine.md (inizio), righe di indice-archivio.md, grep newover in memoria e in E:\Lavori (solo nomi file), gh repo list. Test lanciati su copia.
Fonti non accessibili o non aperte: doc5, doc6, giocher\ (paper, knowledge, sottotitoli), codice dei sistemi (letto solo l'elenco), Mac originale, E:\05 BACKUP, le sessioni in E:\Lavori\AGENTS-WHY che citano newover.
Licenze e dipendenze: package.json private, nessuna licenza. Dipendenze non installate (nessun node_modules). Chiavi in .env.
Relazioni: usa WhyChat (Groq e Gemini, stessi fallback), idea musica adattiva legata a Mixy e WhyCremisi, agente Giocher (dottrina estetica). Nel Mac vicino a WhyCasino, WhyEmuGba.
