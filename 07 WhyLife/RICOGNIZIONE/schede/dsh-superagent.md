# dsh-superagent
Stato: PROTOTIPO (codice di DeepSeek, clonato; Whyed lo ha solo installato e provato in locale) — prova: git log con 1 solo commit di "DeepSeek Harness Team", remoto github deepseek-ai, git status pulito (0 modifiche locali) [visto]. Report di prova in WhyLocalLM del 10/11 e 11/11 [dichiarato in STATO.md, 2 file esistono: visto il nome, aperto solo il primo per 20 righe]. Test non lanciati da me.

1. Identita: un agente di programmazione "proattivo" per un solo repo GitHub, impacchettato come bundle per DeepSeek Harness (dsh). Ascolta GitHub (e Feishu), apre un lavoro quando una persona autorizzata lo chiede, lavora in una sua sessione e risponde, per esempio con una pull request. Ha un pannello web [visto README].

2. Dove sta: E:\Dev\dsh-superagent, 131 MB con node_modules, 228 file senza node_modules, ultima modifica 03/11/2026 [visto]. Remoto origin: github.com/deepseek-ai/dsh-superagent-prototype [visto]. Ultimo commit: 31/10/2026, "feat: add the dsh-superagent research prototype", autore "DeepSeek Harness Team", unico commit [visto]. Profilo di Whyed fuori dalla cartella: C:/Users/[utente]\.dsh\profiles\superagent (cordis.patch.yml) e headless-locale.yml [dichiarato in STATO.md, non aperti]. Mac, backup E:\05, GitHub di Whyed: non cercati.

3. Perche e nato: per il team DeepSeek, uso interno, poi pubblicato come riferimento di ricerca. Il README dice "not an official DeepSeek product", "research prototype", scritto in buona parte da agenti [visto]. Perche Whyed l'ha preso: non c'e una frase sua; dal contesto di STATO.md serve a provare il harness dsh con il suo modello locale (Why, porta 1235) come "superagente" [ipotesi, su base dichiarata].

4. Problema che risolve (per DeepSeek): un agente che lavora per un team senza sprecarne l'attenzione: agisce solo se richiesto o se una regola lo permette, parla solo quando serve [visto docs/000-philosophy nel README].

5. Funzioni reali [visto, solo struttura e README]: src con admission, policy, limits, executor, sources, client; prompts (orchestrator, worker, dispatch, handoff...); skills per GitHub e Feishu; docs numerate 000-008; scripts/dsh-superagent; cordis.patch.yml; 40 circa file di test (vitest). Non ho letto il codice.

6. Componenti: TypeScript, pnpm, tsdown, vitest, plugin per DeepSeek Harness (framework cordis) [visto package.json/config nei nomi]. Modelli: configurabili; Whyed ha puntato il provider al proprio proxy locale con why-veloce, why, why-potente [dichiarato STATO.md].

7. Test e risultati [dichiarato in STATO.md, 10-11/11/2026, non riverificato da me]:
- pnpm install e build ok, typecheck ok; test 1149 passati, 48 falliti per dipendenze POSIX (sleep, tmux).
- Avvio con scripts/dsh-superagent: bloccato (tmux assente, WSL non installato).
- Sessione vera 10/11 col modello 35B: turno 1 in 4m15s (15,4K token, 9,7 tok/s), turno 2 in 53 s.
- 11/11: dsh headless ha usato il tool read su un file di WhyLocalLM e risposto giusto (porta 8090); 182,9 s, 11.874 token di prefill.
- Il pannello e provato solo per la chat, non per i tool. GitHub: bloccato, serve un account agente dedicato.
Report: E:\Dev\WhyLocalLM\distillazione\PROVA-DSH-2026-11-10.md e PROVA-DSH-TOOL-2026-11-11.md.

8. Cosa funziona / cosa no: funziona (secondo STATO.md) build, chat e un tool con il modello locale. Non funziona o non provato: ascolto GitHub, pull request vere, Feishu, avvio con tmux su Windows. Primo turno molto lento (4 minuti), RAM libera scarsa.

9. Maturita: 2 su 5 come progetto di Whyed (installato e provato su un caso, nessun uso reale); il codice in se e di DeepSeek e non e valutabile da me.

10. Competenze che dimostra: scelta e installazione di un harness di agenti di terzi, collegamento a un modello locale con un proxy compatibile OpenAI, prove misurate con report [dichiarato].

11. Personalizzabile per altri: il codice e MIT, quindi riusabile con la nota di copyright DeepSeek. Il lavoro di Whyed e solo la configurazione locale (profilo, proxy, script avvia-dsh.ps1 in MATERIALE/STRUMENTI).

12. Settori: team di sviluppo con repo GitHub [ipotesi]. Per Whyed: nessun repo di team, quindi uso diretto poco chiaro.

13. Problemi aziendali: smaltire richieste e pull request in un repo con poca attenzione umana, ma serve un repo e un team veri [ipotesi].

14. Lavoro mancante: capire a cosa serve a Whyed (nessuno scopo scritto da lui); account agente GitHub dedicato; ambiente con tmux (WSL) o patch per Windows; provarlo su un repo vero; decidere se resta riferimento o si archivia.

15. Potenziale commerciale: basso [ipotesi]. E codice di altri, gratuito, e richiede un team e un repo. Valore possibile solo come esperienza di integrazione con il modello locale.

16. Assistenza e manutenzione: aggiornamenti upstream di DeepSeek (e un prototipo, puo cambiare o sparire), compatibilita Windows, costi del modello se non locale.

Verdetto per la lista: CODICE ALTRUI (clone di DeepSeek, nessuna modifica di Whyed nel repo). Di Whyed sono solo la configurazione e le prove, che stanno fuori dal repo.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyOfferte, README.md (40 righe), LICENSE (5 righe), git log, git remote, git status, elenco cartelle, grep su memoria (2 falsi positivi: nikon, spicetify), riga 17 di E:\Lavori\STATO.md, prime 20 righe di PROVA-DSH-2026-11-10.md.
Fonti non accessibili o non aperte: codice src, docs, SETUP.md, profilo C:/Users/[utente]\.dsh, PROVA-DSH-TOOL-2026-11-11.md, Mac, backup E:\05, GitHub di Whyed. Test non lanciati.
Licenze e dipendenze: MIT, copyright 2026 DeepSeek Harness Team; dipendenze pnpm gia installate in node_modules. Nessuna credenziale vista (grep su cordis.patch.yml senza risultati; la chiave WHY_LOCAL_KEY e finta, dichiarata nel report).
Relazioni: stretta con WhyLocalLM (proxy 1235, motore 8090, cartella distillazione con i report) e con il sistema "Why" locale. Nessun legame visto con altri progetti.
