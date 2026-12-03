# WhyEmuGBA
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: codice TypeScript di circa 1900 righe presente, un log di sessione del 28/05/2026 [visto], ma test non lanciati e nessuna prova che un gioco sia stato giocato davvero.

1. Identita: ponte tra un'AI (Claude Code o opencode) e un emulatore GBA nel browser (mGBA WASM). Server Node.js su porta 9876, strumenti MCP, sotto-agenti, memoria che impara dal gioco, rewind.

2. Dove sta
- Copia A (progetto): E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyEmuGba [visto]. 26 file, 1,6 MB, 5 commit, ultimo 07/06/2026 20:41. Contiene README, DESIGN.md, PRODUCT.md, DESIGN-REFERENCE.md, assets, docs (landing page), icon, reports (4 report WhyPost), server\src (6 file ts), sessions.
- Copia B: ...\home\whyemugba [visto]. 59 file, 19 MB, 1 commit (d03e2b4, 06/06/2026). Ha in piu: la ROM, dist compilato, WhyEmuGba.app (bundle Mac), graphify-out, memory.json, opencode.jsonc, log di sessione. NON ha assets e docs.
- Confronto: B e la versione vecchia (primo commit), A e la piu nuova e curata. A ha la cartella web mancante: in entrambe `git status` mostra web\ (app.js, icone, font) e docs\ come CANCELLATI nel disco ma presenti in git. Quindi il frontend del browser non e nelle copie, va recuperato da GitHub [visto]. README diverso (A 10 KB, B 6,6 KB).
- GitHub PUBBLICA OfficialWhyEd/WhyEmuGBA, JavaScript, ultimo push 07/06/2026 18:41 UTC, 668 KB, homepage https://officialwhyed.github.io/WhyEmuGBA, NESSUNA licenza [visto con gh]. Il commit pubblico coincide con l'ultimo locale. Contiene web\, docs\, server\src, reports, assets [visto, albero via API]. Non clonata.
- Altre copie: nessuna in E:\Dev [visto]. Memorie: github-officialwhyed.md, cervello-mac-analisi.md, indice-archivio.md (voce project_whyemugba) [visto, solo grep].

3. Perche e nato: README dichiara un ponte in tempo reale tra opencode e un emulatore GBA, "Claude gioca davvero, non simulato" [dichiarato].

4. Problema che risolve: nessuno aziendale. E una vetrina tecnica di agenti AI che controllano un'interfaccia in tempo reale.

5. Funzioni reali
- [visto nel codice] 6 sotto-agenti definiti in sub-agents.ts: Vision, Battle, Explorer, Text, Controller, Memory. Moduli: memory.ts (memoria di gioco), improvements.ts (auto miglioramenti), session-store.ts (sessioni), tts.ts. index.ts di 1373 righe: server HTTP e WebSocket.
- [dichiarato] 20 strumenti MCP, rewind di 120 stati, salvataggio automatico ogni 30 s, voce in ingresso e uscita, finestra emulatore trascinabile. Il numero 20 non l'ho contato (il grep sul codice non lo ha confermato).
- [dichiarato] Da fare: mascotte a 7 stati, integrazione WhyPost.

6. Componenti: TypeScript, Node.js, ws, @thenick775/mgba-wasm, MCP su stdio, browser JS, TTS con `say` di macOS. Percorsi del README sono tutti Mac (~/.whyemugba, /Users/[utente]). README stesso dice "macOS only", "experimental".

7. Test e risultati: nessun test automatico [visto]. node_modules assente, test e avvio NON lanciati. Unica prova di uso: sessions\2026-05-28 log di 12 righe, server avviato, ROM di Pokemon FireRed caricata, chat con l'AI che risponde in modo generico e parla di "Pokemon Rubino" (gioco sbagliato rispetto alla ROM). Non prova che l'AI abbia giocato.

8. Cosa funziona / cosa no
- Funziona (dichiarato e coerente col log): server si avvia, interfaccia web si collega, ROM si carica, la chat risponde.
- Non verificato: controllo vero dei pulsanti, vista dei frame, memoria che impara. Quel log suggerisce che la risposta AI era testo libero, non azioni di gioco.
- Rotto nelle copie locali: web\ mancante. Dipende da macOS.

9. Maturita: 2 su 5. Idea forte e codice reale, ma un solo log, nessun test, dipendenze Mac, frontend assente dalle copie, nessuna licenza.

10. Competenze: server MCP, WebSocket, emulazione WASM, sistema multi agente, memoria persistente, landing page e design system curato (DESIGN.md, report di audit).

11. Personalizzabile per altri: la parte MCP e sotto-agenti si puo riusare per altri casi "AI che guida un'interfaccia" (test automatici di app, demo interattive) [ipotesi].

12. Settori: demo di agenti, formazione sull'AI, game testing, contenuti (video e live) [ipotesi].

13. Problemi aziendali: test automatici di interfacce con un agente che vede lo schermo, QA di giochi. Lontano dal progetto attuale [ipotesi].

14. Lavoro mancante prima di un cliente
- RISCHIO LEGALE SERIO: in B c'e una ROM commerciale scaricata, 1 file .gba da 16 MB, gioco Pokemon FireRed (copyright Nintendo/Game Freak). Non e tracciata da git perche roms\ e *.gba sono in .gitignore, e nella repo pubblica NON compare (verificato sull'albero via API). Tenerla solo locale o toglierla dal backup che si condivide. Non pubblicare mai ROM. La repo pubblica non include ne ROM ne emulatore commerciale, ma il README cita giochi: va bene finche non si distribuiscono file.
- Aggiungere una licenza (la repo pubblica non ne ha).
- Recuperare web\ da GitHub, installare dipendenze, far girare su Windows (tolta `say`, percorsi Mac).
- Provare un giro vero: AI che preme tasti e vede i frame, con video come prova. Contare i 20 strumenti.
- Il README pubblico ha un invito Discord e Instagram: controllare che i link siano validi. Il badge "Not cheating" e solo marketing.

15. Potenziale commerciale: basso come prodotto (nicchia, rischio ROM), medio come demo e contenuto virale (video, live, portfolio) [ipotesi]. Niente prezzi.

16. Assistenza e manutenzione possibili: aggiornare mgba-wasm e API MCP, porting Windows, correggere bug, pulizia licenze. Per un cliente: poco, il caso d'uso e di vetrina.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyChat, README (primi 90 righe), .gitignore, package.json, elenco file di A e B, git log, status, remote, sub-agents.ts (solo nomi), log sessione, memory.json, opencode.jsonc, gh repo view, commit e albero GitHub, diff -rq tra A e B, grep memorie.
Fonti non accessibili o non aperte: sito live, web\app.js (assente in locale), index.ts per intero, i 4 report in reports\, landing page, WhyEmuGba.app, memoria project_whyemugba.md (citata nell'indice, non aperta), test e avvio (node_modules assente).
Licenze e dipendenze: nessuna licenza nella repo. mGBA e MPL-2.0 [ipotesi, non verificato qui]. Dipendenze non installate.
Relazioni con altri progetti Why: usa opencode, parente di WhyPost (mascotte, report), WhyOctoo e WhyAlexa (agenti che controllano il PC) per l'idea, stesso design lime della famiglia GitHub OfficialWhyEd.
