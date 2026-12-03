# WhyCasino (WhyCasinò)
Stato: IMPLEMENTATO MA NON VERIFICATO (shell web live e design system, nessun motore giochi, nessuna economia) — prova: test NON lanciati, perche node_modules non c'e e non si installa [visto]. Il README dichiara un sito live e build e test verdi [dichiarato]. Sito non aperto da me.

1. Identita: "social casino" della crew di Whyed. Slot e live casino stile Evolution/Stake, dollari finti (WhyCoins), personaggi e lore degli amici. Per ora e una vetrina con lobby e 50 giochi finti, non si gioca davvero.

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyCasino [visto]. 67 file, circa 15 MB su disco (8 MB di file veri, il resto e .git), con .git.
- La copia e INCOMPLETA: manca tutta la cartella apps\web (la app React). git status mostra 67 voci, quasi tutte " D" (cancellate dal disco, tra cui le 50 cover dei giochi). Il codice dell'app esiste solo su GitHub [visto].
- Il git locale e rotto: `git log` dice "Could not read cf3721e..." (oggetto mancante). Elenco commit leggibile fino a 24ca52e [visto]. Ultimo commit leggibile: 02/07/2026.
- GitHub: OfficialWhyEd/WhyCasino, PUBBLICA, branch main, ultimo push 24/09/2026, circa 1,5 MB, homepage https://whycasino.pages.dev [visto con gh].
- Locale e GitHub NON coincidono: locale arriva a 24ca52e, GitHub ha sopra almeno 67d9710 "Consegna per la sessione cloud e regole di qualita" [visto]. Quindi GitHub e piu avanti.
- Altre copie: nessuna in E:\Dev, nessuna nel backup E:\05 BACKUP\BACKUP WHYED da C\Dev [visto, ls con grep].
- Memorie: citato solo come riga nell'elenco repo (github-officialwhyed.md) e nell'analisi del Mac (cervello-mac-analisi.md) [visto]. Altre menzioni di "casino" nel grep sono per altri progetti. Non ho letto le schede in E:\Lavori\AGENTI-WHY.

3. Perche e nato: gioco per divertirsi tra amici, con la lore e i volti della crew (Far Orani, Frank/Argiam, Dino Estrada, il Pesce, Drem) [dichiarato, README e docs\lore]. Orizzonte commerciale non scritto.

4. Problema che risolve: nessun problema aziendale. E intrattenimento per un gruppo. Il pezzo riusabile e il design system.

5. Funzioni reali [visto nei file presenti in locale]
- Design system in packages\ui: token CSS, tema, componenti (GameCard, BetPanel, FeaturedCarousel, LiveWinsMarquee, JackpotTicker, Leaderboard, MobileTabBar, WalletBadge, AchievementBadge e altri).
- packages\shared: tipi di dominio e logica classifiche con test (leaderboard.test.ts).
- services\assetgen: due script per generare copertine (Pollinations gratis, Gemini Nano Banana con rotazione chiavi).
- Docs: HANDOFF, lore, catalogo 50 giochi, pipeline asset, spec e piano della shell.
- Non visto qui (solo su GitHub, dichiarato dall'HANDOFF): app web con lobby, categorie, pagina gioco, classifiche, profilo, 50 giochi in mock\games.ts.
- NON esistono [dichiarato dalla roadmap e dall'HANDOFF]: motore giochi live, RNG delle slot, wallet persistente, login, achievement lato server, social (storie, post), PWA.

6. Componenti e tecnologie: pnpm monorepo, React 18, TypeScript, Vite, Framer Motion, React Router, Vitest. Deploy Cloudflare Pages. Piano: Cloudflare Workers e Durable Objects per i giochi live. Immagini: Pollinations, Gemini, Cloudflare FLUX.2 (piano).

7. Test e risultati: test NON lanciati (nessuna dipendenza installata). Dichiarato: leaderboard 3 test su 3 verdi (HANDOFF, 01/07/2026). Verificato solo che il file di test esiste.

8. Cosa funziona / cosa no
Dichiarato che funziona: sito live con lobby e design premium per iPhone. Non verificato da me.
Non c'e: tutto cio che fa un casino vero (giocare, vincere, saldo). I 50 giochi sono schede finte con titolo e cover.
Cover: l'HANDOFF dice che le copertine sono da generare e l'ultimo commit locale dice "50 cover"; nella copia locale mancano.

9. Maturita: 2 su 5. Vetrina e design molto curati, zero meccanica di gioco, copia locale rotta e indietro rispetto a GitHub.

10. Competenze che dimostra: UI e design system premium mobile first, monorepo TypeScript, deploy su Cloudflare, pipeline di asset con AI gratuiti e a rotazione di chiavi, documentazione di handoff molto chiara, worldbuilding.

11. Personalizzabile per altri: il design system e la shell si, per una piattaforma di giochi a punti, quiz, fidelity o gamification interna. Il tema casino con volti degli amici no, e personale.

12. Settori: gamification per brand e eventi, app di intrattenimento sociale, community di creator, giochi promozionali a punti [ipotesi].

13. Problemi aziendali: coinvolgimento della community con classifiche, achievement, bonus giornalieri. Va bene come demo di front end, non come prodotto [ipotesi].

14. Lavoro mancante prima di un cliente
- Recuperare apps\web da GitHub (clone pulito) e allineare il locale, che e rotto e indietro.
- Costruire davvero motore giochi, RNG, wallet, login, anti abuso. Oggi non c'e nulla.
- Cover e volti: i volti degli amici sono dati personali e immagini di persone vere. Serve il loro consenso scritto prima di renderli pubblici (la repo e pubblica). Le foto reali sono nella cartella references (nella copia sono presenti, 16 foto e 3 video) e la repo le tiene gitignored: da verificare.
- Chiavi: presente chiave in .env (3 chiavi Gemini, nomi GEMINI_API_KEY, _2, _3). .gitignore lo esclude, ma meglio ruotarle.
- Nel HANDOFF compare un ID di account Cloudflare in chiaro e il token andava creato: controllare che nulla di segreto sia finito su GitHub pubblico.
- Marchio: i giochi imitano titoli di Evolution (Crazy Time, ecc.) e nomi come Stake. Il README dice "originale", ma i nomi e i format vanno controllati per marchi e diritti.

15. Potenziale commerciale: basso come casino, medio come demo di UI o base di gamification [ipotesi]. Non scrivo prezzi.

RISCHIO LEGALE (da non sottovalutare): in Italia il gioco d'azzardo e regolato da ADM. Con soldi finti, senza deposito e senza prelievo, il rischio e basso, ed e quello che dice il README. Diventa un rischio serio se si aggiungono acquisti di WhyCoins con soldi veri, premi reali, codici promo con valore, sponsor o pubblicita da gioco d'azzardo, oppure se e aperto a minori. L'HANDOFF prevede registrazione aperta a tutti, bonus anti zero, ruota giornaliera, classifiche e codici promo: sono meccaniche di "social casino" e in alcuni paesi e piattaforme (Apple, Google, Meta) hanno regole sul gioco simulato. Premi o acquisti reali per ora NON ci sono [dichiarato]. Segnato come rischio, non come divieto. Per un uso commerciale serve un parere legale.

16. Assistenza e manutenzione possibili: aggiornamento delle dipendenze, hosting Cloudflare, moderazione utenti se aperta al pubblico, gestione dei dati degli iscritti (GDPR), quote dei servizi immagine. Se sale il motore live, costi dei Durable Objects.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda newover, README.md, package.json, docs\HANDOFF.md, grep su docs\lore, elenco file, git log, git status, git remote, gh repo view, gh api commits, nomi variabili di .env (solo nomi), grep memoria e E:\Lavori.
Fonti non accessibili o non aperte: cartella apps\web (assente in locale), codice dei componenti ui (solo elenco), docs\lore per intero, sito whycasino.pages.dev (non aperto), repo GitHub clonata (non fatto), schede in E:\Lavori\AGENTI-WHY, backup oltre il grep sul nome.
Licenze e dipendenze: package.json private, nessuna licenza visibile; dipendenze non installate. Repo pubblica senza licenza dichiarata [non verificato].
Relazioni con altri progetti Why: stessa mano di newover (vicino nel Mac), design con designo, impeccable e taste-skill, regole 21st.dev. Il casino dentro il progetto Minecraft (MondoMosche) e un'altra cosa, non e questo repo.
