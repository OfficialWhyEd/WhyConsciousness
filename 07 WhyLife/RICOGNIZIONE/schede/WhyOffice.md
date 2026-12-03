# WhyOffice
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: 38 test su 38 passati da me il 17/11 su una copia (solo 3 file di test: registry, store, dispatch del server); la suite completa non e certificata nemmeno nei documenti (56 test falliti gia sul codice originale su Windows, dichiarato in PRONTI.md). Nessuna prova sul dispositivo vero (iPad/iPhone). Progetto IN PAUSA per decisione di Whyed dal 20/10.

1. Identita: un ufficio 3D multiplayer nel browser dove sessioni Claude/Codex e agenti sono "dipendenti" con badge, token, budget e terminali. Nato come clone di AgentSystemLabs/agent-office (MIT) e portato nel mondo Why.

2. Dove sta [visto]
- Copia principale: E:\Dev\WhyOffice-unificato. 262 commit, ultimo 20/10/2026 21:22 (branch unificato-2026-10-20), 417 file fuori da node_modules, circa 193 MB con node_modules (207 pacchetti, gia installati). Albero pulito (0 modifiche).
- Origin: GitHub OfficialWhyEd/WhyOffice. Letto con gh: repo PUBBLICA (licenza MIT), ultimo push 02/10/2026. Attenzione: le memorie e la checklist dicono "privata", ma gh risponde isPrivate=false. Il remoto non ha nulla di dopo il 02/10: il lavoro del 03-20/10 (Google, budget, profili, OpenCode, fluidita) esiste SOLO sul PC.
- Upstream: AgentSystemLabs/agent-office (MIT).
- Mac e backup E:\05 BACKUP: non controllati.

Famiglia di copie, chi deriva da chi [visto con git merge-base/is-ancestor]:
- WhyOffice-unificato (262): LA VERA. Contiene dentro stabile/lavoro (253, fino a ecdf66e del 05/10), base e il WIP del 20/10 della cartella WhyOffice. Commit "Unione locale: whyoffice-vero + WIP 20/10 (non pubblicata)" e "Materiale non tracciato recuperato dalle copie".
- WhyOffice-stabile (253, ecdf66e) = WhyOffice-lavoro (253, stessa punta, ramo whyoffice-vero, 2 modifiche non salvate) = WhyOffice-octo-20261004 (253, quasi uguale): gia contenuti nell unificato. Doppioni.
- WhyOffice (193, ramo wip-2026-10-20, b010acf "WIP salvataggio 20/10 non pubblicato"): contenuto nell unificato.
- WhyOffice-base (214, f770b5a 02/10): contenuto nell unificato. WhyOffice-fluidita (217, 02/10) e [CHIAVE RIMOSSA] (245) e -profili-20261004 (246): rami di lavoro, i loro punti di unione sono nell unificato; non ho verificato commit per commit se restano commit solo loro (la fluidita finale 052977e e dentro).
- WhyOffice-lab-motori (39 file), -motori (39 file), -prova (59 file): NON sono repo git. Sono cartelle di prove (lab-motori: 9 sottocartelle OpenCode/Gemini/Groq; prova: script avvia.ps1, log, cartelle home-*). Servono a lanciare la 4600/4601, non sono il codice.
- agent-office (E:\Dev, 3 commit): il clone originale dell upstream con skin Why e stanza Vetrina, e remoto locale dell unificato. C:/Users/[utente]\agent-office contiene solo una cartella OfficialWhyEd\WhyOffice con 2 commit del 01/10 (il primo repo): doppione vecchio.
- Ho provato un du su alcune cartelle e si e bloccato: non ho misurato lab-motori, prova, motori.

3. Perche e nato [dichiarato, VISIONE-01-10 e memoria whyoffice-visione]: priorita dal 01/10. Whyed vuole entrare nel suo mondo con sessioni vere come dipendenti, non usa e getta, e risparmiare token. "Non e un gioco, e serio."

4. Problema che risolve: vedere e governare piu agenti AI insieme (chi lavora, quanto consuma, chi riposa), con budget e limiti per agente, da PC e da iPad.

5. Funzioni reali [visto nel codice e nei documenti, non fatte girare da me]
- Server Node/TypeScript con 93 file di test, src/server con circa 60 moduli: worker con terminali PTY condivisi, hook, budget per agente (assegnato, consumato, residuo, avvisi prima del limite), guardiano per provider con quote Claude e Codex lette dalla CLI, lettura sessioni in sola lettura (cartella sessioni), profili agente persistenti (5 profili, SOUL/IDENTITY/AGENTS in Markdown), ripresa dei worker dopo riavvio senza riavviarli, controllo worker OpenCode e WhyOcto, login con Google, presenza (stesso dispositivo = una persona), italiano (circa 1500 frasi), gradini automatici di fluidita per dispositivo.
- Client 3D (three.js, Vite, xterm, excalidraw): stanze, sala tavoli, Vetrina con video, terminale usabile su iPad.
- Provider nel codice: Claude, Codex, OpenCode, Gemini, Groq, grok, pi.

6. Componenti e tecnologie: Node 20+, TypeScript, Vite, three.js e three-mesh-bvh, node-pty, xterm, ws, selfsigned (HTTPS), excalidraw, marked. Licenza MIT. Dipendenze esterne: CLI Claude e Codex, OpenCode, API Google.

7. Test e risultati
- Da me, 17/11: copia in scratchpad (senza .git e dist), `node --import tsx --import=#tests/css --test` su client-registry, client-store, server-dispatch: 38 pass, 0 fail, 9,7 s. Non ho lanciato la suite intera, ne build, ne server.
- [dichiarato] PIANO-CONSOLIDATO 04/10: 70 test mirati, typecheck e build passati; 12 violazioni dimensioni file preesistenti; suite completa non certificata; clone.test.ts 6 falliti su 8; test di partenza dell upstream 457 ok e 56 falliti su Windows. Il commit del 20/10 "Test: riallineati registry, store e dispatch al codice attuale" e "tetti alzati ai valori attuali, debito da spezzare segnato" mostra che i test sono stati sistemati in fondo, ma senza un report finale con numeri.
- [dichiarato] Lag su iPad e iPhone: 6-13 fps misurati il 02/10 contro obiettivo 30; poi lavoro "Fluidita" (lotti, risoluzione 0.75). Nessun numero finale su dispositivo vero.

8. Cosa funziona / cosa no
- Funziona [prova mia]: il blocco di base testato (registro client, store, dispatch server, rotte, WebSocket con origine controllata, hook solo da worker con token).
- Dichiarato funzionante dai documenti: budget persistente e avvisi, login Google, lettura sessioni, profili, terminali, sala.
- Non certificato (parole del piano 04/10): dipendente completo 24/7, memoria usata nei nuovi incarichi, riposo autonomo, dialogo con i guardiani, budget ricevuto dalla CLI Codex su Windows.
- Mancano rispetto alla visione di Whyed: ufficio a piu piani uguale al suo PC, cintura e leaderboard, emozioni e personalita, voci, casella "cose che non vanno", stanza lingue, stanza allenamento, modello locale dentro. Spuntate nella checklist solo 3 voci su circa 60 (repo, logo, Vetrina).
- Non e un programma nativo come WhyWidget: e una pagina web.
- Oggi non gira: porte 4600/4601 non controllate in modo affidabile (il comando netstat si e bloccato con il resto); [dichiarato] la 4600 era l ufficio vero da WhyOffice-stabile, riavviato a mano con ufficio-4600.ps1. Avvio previsto: AVVIA-WHYOFFICE.cmd, porta 4600, password in E:\Chiavi\whyoffice.txt (non letta). Non l ho lanciato.
- 23 messaggi di Whyed del 02/10 restarono in coda a Codex e mai lavorati.

9. Maturita: 2/5. Base tecnica ricca e in parte testata, ma la maggior parte e codice dell upstream; la parte nostra (budget, profili, guardiano) e solo parzialmente certificata, mai provata su iPad, e la visione originale e coperta in piccola parte. In pausa.

10. Competenze che dimostra: orchestrazione di agenti e terminali, gestione budget e quote token per provider, TypeScript full stack con 3D, test e diagnosi su Windows, lavoro con rami e worktree, tanta documentazione di processo.

11. Personalizzabile per altri: si, in parte. L upstream e gia pensato per team (password, account, Google, GitHub). Percorsi E:\Lavori, profili Why e lingua italiana sono suoi. [ipotesi]

12. Settori: team di sviluppo che usano piu agenti AI, studi e agenzie con molti lavori in parallelo, formazione sull uso di agenti. [ipotesi]

13. Problemi aziendali: controllare i costi in token di piu agenti, avere un quadro unico di chi lavora a cosa, riprendere i lavori dopo un riavvio senza perdere sessioni. [ipotesi]

14. Lavoro mancante prima di un cliente
- Decidere quale copia tenere (l unificato) e archiviare le altre; mettere l unificato su GitHub (oggi il remoto e fermo al 02/10) dopo aver controllato che non ci siano chiavi o materiale personale in why/ e MATERIALE.
- Chiarire se il repo deve essere pubblico o privato (oggi e pubblico con dentro la linea personale di Whyed: PRONTI.md, specifiche, messaggi in coda). Da controllare prima di tutto.
- Far passare TUTTA la suite di test su Windows e Linux e togliere il debito dimensioni.
- Build e avvio pulito da zero con una guida; misura reale su iPad.
- Distinguere cosa e upstream e cosa e nostro; rispettare la licenza non commerciale dei progetti studiati (office-for-claude-agents).
- Una demo semplice (1 sessione vera con badge e budget) invece della visione intera.

15. Potenziale commerciale: basso come prodotto da solo oggi (nasce da un progetto MIT altrui, il valore aggiunto e il budget per agente e il guardiano), medio solo come dimostrazione o strumento interno se il tema "governare costi e agenti" resta caldo [ipotesi]. Nessun prezzo.

16. Assistenza e manutenzione possibili: tenere il fork allineato all upstream, aggiornare gli adattatori delle CLI Claude e Codex (cambiano spesso), rinnovo token Google, monitoraggio dei limiti, test su dispositivi.

Fonti lette: ISTRUZIONI-SCHEDA.md; scheda WhyLive.md (esempio); E:\Lavori\WHYOFFICE-VISIONE-01-10.md (100 righe); memoria whyoffice-visione.md; feedback-fare-davvero-non-raccogliere-contesto.md (solo la riga sulla pausa); skill whyoffice SKILL.md (40 righe); git log e status di tutte le copie; package.json, elenco cartelle e why\PRONTI.md (60 righe) e why\06-PIANO-CONSOLIDATO.md (40 righe) dell unificato; gh repo view e commits di OfficialWhyEd/WhyOffice (sola lettura); 3 file di test lanciati su copia.
Fonti non accessibili o non lette: README.md (testo upstream), CLAUDE.md, 01-SPECIFICA, 02-IDEE, 04-RICERCA, il codice dei moduli (letto solo l elenco), E:\Chiavi, Mac, E:\05 BACKUP, WHYOFFICE-DIREZIONI e PASSAGGIO, le copie lab-motori/motori/prova oltre l elenco, stato delle porte 4600/4601.
Licenze e dipendenze: MIT (upstream AgentSystemLabs). Studiati ma non copiabili: office-for-claude-agents (aggiunte non commerciali). pixel-agents MIT. Il progetto contiene riferimenti a password e credenziali in E:\Chiavi, nessun valore copiato.
Relazioni: WhyOcto (il tasto WhyOffice lo apre da iPad), WhyLocalLM (condizione per riprenderlo), Codex e OpenCode (provider e worker), WhyLive (chiave Groq), JEV/Open-Jev (idea leaderboard), WhyMail e altri non collegati.
