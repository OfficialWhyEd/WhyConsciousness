# WhyMail
Stato: IMPLEMENTATO MA NON VERIFICATO nel complesso (pezzi FATTO VERIFICATO) — prova: 14 test passati sui gate di sicurezza (report del 12/10 in 03-MATERIALE\all-tests.txt, letto da me ma non rilanciato), integrità del database controllata; ma Gmail non e collegato, nessun ciclo reale rifatto, dati fermi a luglio.

1. Identita: dashboard locale (porta 8425) che cerca annunci di lavoro, li valuta, scrive email di candidatura su misura, prepara bozze Gmail e testi PEC, e tiene la pipeline delle candidature.

2. Dove sta
- PC principale: E:\Dev\WhyMail-Recovery (recupero del 12/10/2026). Contiene 01-SORGENTI, 02-BACKUP, 03-MATERIALE (prove), 04-DEMO, 05-OPERATIVO\WhyMail (copia che gira su Windows), 06-PORTFOLIO. Circa 30.900 file in totale (node_modules compresi, quindi numero gonfiato). La copia operativa ha 3.494 file fuori da node_modules, ultimo file modificato 12/10/2026. La cartella non e un repo git (nessun git log possibile); la storia sta nei backup (mirror .git e bundle).
- Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyMail, circa 1.486 file, senza node_modules ne web. Ha server, store, docs, data, bin. Le differenze col PC: il recupero dichiara 8 file con modifiche del Mac non presenti su GitHub, riprese nella copia Windows [dichiarato]; sul PC e stato tolto better-sqlite3 (usa SQLite di Node 24), il portachiavi macOS e diventato DPAPI Windows, PDF e Chrome adattati a Windows.
- GitHub: OfficialWhyEd/WhyMail, PRIVATO, ultimo push 12/07/2026, circa 5,9 MB [visto con gh]. Nessun altro repo con WhyMail nel nome.
- Backup vecchio Windows E:\05 BACKUP: non controllato.

3. Perche e nato [dichiarato, memoria project_whymail, luglio 2026]: Whyed voleva una dashboard che cerchi lavoro e gestisca le candidature da sola, anche senza Claude a supervisionare, con regole ferme (PEC mai inviata dal codice, invio solo con approvazione). Dal 12/10 la priorita e farla consultabile da aziende, come pezzo di portfolio.

4. Problema che risolve: cercare lavoro a mano costa tempo e fa perdere il filo (ADHD). Qui: annunci raccolti, punteggio di adattamento, una sola decisione alla volta, email scritta sull annuncio, bozza pronta.

5. Funzioni reali [visto nel recupero e nei file, non rifatte girare da me]
- Pipeline candidature: draft, approvazione, scarto, invio, esiti.
- Ricerca da piu fonti (RemoteOK, WWR, HN, Remotive, Arbeitnow, Jobicy, Reddit RSS, ATS, URL incollato).
- Punteggio con Groq, motore di personalizzazione con controllo dei fatti contro i dati reali.
- Gmail con OAuth e bozze; gate di invio (kill switch 423, PEC 403, no approvazione 409, tetto giornaliero 429, scritture da LAN 403).
- Scheduler e scansione delle risposte, chat (Claude, Groq, Gemini), Store con 55 fatti e 4 documenti, kit CV, PDF lettera, rubrica PEC.
- Demo indipendente (porta 8427) con dati fittizi.

6. Componenti e tecnologie: Node.js 24 ESM, Hono, SQLite, React 18 + Vite + framer-motion, Groq, Gemini, Claude CLI con controllo quota, Gmail API, Chrome headless per i PDF, DPAPI per i segreti. Dipendenze server: hono, @hono/node-server, js-yaml, pino.

7. Test e risultati
- 12/10 [visto, all-tests.txt]: 14 test passati, 0 falliti (gate PEC, kill switch, LAN, tetto, SQLite rollback, DPAPI, PDF). Non rilanciati da me: i test avviano un server e le istruzioni lo vietano.
- 12/10 [visto, database-check.json]: integrita ok, 0 violazioni chiavi, 8 migrazioni. Ho riletto io una copia del backup (scratchpad): confermo.
- Audit npm 0 vulnerabilita note sulla copia (dichiarato nel report, file npm-audit-*.json non aperti).
- Chiamate AI reali, invii reali e ciclo completo: NON eseguiti nel recupero.
- App ora: porta 8425 non risponde (provato adesso). Nessun autostart.

8. Cosa funziona / cosa no
Candidature gestite davvero, dai dati [visto, ricalcolato da me sul backup consistente]: 14 in totale. 8 bozze, 1 inviata (11/07/2026), 5 chiuse. Ultimo annuncio trovato 10/07/2026. 384 annunci, 309 aziende, 21 annunci con fit 70 o piu, 240 mai valutati. Il report dice che quella "sent" e un dato storico, non una consegna verificata. Le candidature di ottobre non sono state importate.
Rotto o mancante [dichiarato nel recupero]: Gmail non collegato (configured=false); i token del Mac non recuperati; il segreto del client Google e stato esposto in memorie, da ruotare; il modello Groq storico (llama-3.3-70b) non e piu nel catalogo; Gemini 2.0 flash non nel catalogo; Reddit bloccato (serve OAuth); rubrica PEC vuota (0 destinatari); chiamate esterne bloccate (modalita PROVA); ricerca automatica spenta; il CV e il kit contengono affermazioni storiche non affidabili (studio di registrazione, competenze di programmazione) da correggere prima di qualunque invio; difesa SSRF incompleta sui redirect; nessuna prova di idempotenza dell invio; backup solo sullo stesso disco E:; UI bocciata da lui il 07/07 (brief Apple in docs\BRIEF-UI-APPLE.md), poi lavori fino a voto esterno 5/10 e oltre, ultima valutazione in docs\VOTO-TASTE-2026-07-10.md (non aperta).

9. Maturita: 3/5. Il motore, i gate e il database sono solidi e provati; l uso reale per cercare lavoro oggi no: serve ricollegare Gmail, scegliere un modello attuale, ripulire il profilo.

10. Competenze che dimostra: backend Node/SQLite, integrazioni (Gmail OAuth, LLM con fallback e controllo quota), sicurezza pratica (gate, kill switch, anti-SSRF, segreti cifrati), recupero dati e backup verificati, UI React, disciplina nei confini (nessun invio automatico, PEC solo manuale).

11. Personalizzabile per altri: si. Cambiano profilo, fatti, template, ruoli target e chiavi. Oggi profilo, percorsi e portachiavi sono suoi. [ipotesi]

12. Settori: chi cerca lavoro (freelance, tech, creativi), agenzie di placement, orientamento al lavoro, scuole e corsi. [ipotesi]

13. Problemi aziendali: gestire un flusso di candidature in uscita con controllo umano, evitare email fotocopia, tracciare esiti e follow-up. [ipotesi]

14. Lavoro mancante prima di un cliente
- Correggere CV, kit e snippet con il profilo vero (diff da approvare).
- Ricollegare Gmail con client nuovo, provare su destinatario di prova.
- Scegliere e testare un modello Groq/Gemini attuale con dati fittizi.
- Chiudere SSRF e provare idempotenza dell invio.
- Importare i dati dopo luglio, o ripartire pulito.
- Autostart, backup fuori dal disco E:, repo separato senza dati personali.
- Decidere la UI con un solo riferimento approvato.

15. Potenziale commerciale: basso come prodotto per lui, medio come demo/portfolio e come base per un servizio ad altri [ipotesi]. Nessun prezzo inventato.

16. Assistenza e manutenzione possibili: aggiornare modelli e fonti (si rompono spesso), rinnovo token Gmail, backup, monitoraggio quota, correzione profilo, nuovi template follow-up.

Fonti lette: ISTRUZIONI-SCHEDA.md; scheda WhyLocalLM.md (esempio); WHYMAIL_RECOVERY.md (prime 200 righe); 03-MATERIALE\all-tests.txt (coda) e database-check.json; memoria project_whymail.md (prime 80 righe); agente whymail.md; gh repo view; elenchi cartelle PC e Mac; conteggi sul backup DB (copia in scratchpad, sola lettura); package.json.
Fonti non accessibili o non lette: codice sorgente riga per riga; docs\VOTO-TASTE, CANTIERI, PROSSIMA-SESSIONE; restanti file di 03-MATERIALE; npm-audit; skill whymail; E:\05 BACKUP; git log (cartella non e un repo, storia solo nei backup non aperti); test non rilanciati; coda delle memorie oltre riga 80.
Licenze e dipendenze: licenza non verificata, repo privato. Dipendenze open source (hono, js-yaml, pino, react, vite). Contiene credenziali e dati personali in data\credentials, data\whymail.db e backup (cifrati DPAPI solo in parte). Nessun valore copiato qui.
Relazioni: WhyOffice (chiavi Groq/Gemini riusate), WhyCalendar (client OAuth Google), WhyChat (struttura chat), Designo e hallmark (UI), WhyNegotiation (candidature come trattativa), WhyLife (lavoro e reddito).
