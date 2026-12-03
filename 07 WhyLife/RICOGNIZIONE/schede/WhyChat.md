# WhyChat ("l'anima digitale di WhyEd")
Stato: IMPLEMENTATO MA NON VERIFICATO (sito e worker dichiarati live, 12 test nel worker, nessuna prova mia) — prova: test NON lanciati, node_modules assente; sito e worker non aperti da me [visto]. La memoria dice "LIVE E TESTATO 11/07/2026" [dichiarato, project_whychat.md].

1. Identita: chatbot web con la "personalita" di Whyed (voce, modo di ragionare), con modalita (Chat, Deep, Canvas, OnlyType, WhyInsta, Group, WhyEarth e altre), memoria per utente, sogni notturni e dashboard admin. Una famiglia di tre pezzi: sito pubblico (whychat), worker privato (whychat-core = WhyChatCore), agente OpenClaw (whychat-openclaw).

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\whychat-core [visto]. 12 file, git con 12 commit, ultimo commit 30/06/2026 22:46. Contiene worker\index.ts (121 KB), persona.ts (17 KB), behavior.ts, worker.test.ts, openers.ts, SOUL.md (2 KB), wrangler.toml, TODO.md.
- Locale ha modifiche NON committate: worker\index.ts (+178 righe) e worker.test.ts, piu TODO.md e .wrangler non tracciati [visto, git status e diff --stat].
- GitHub privata OfficialWhyEd/WhyChatCore: PRIVATA, ultimo push 30/06/2026 20:46 UTC, uguale all'ultimo commit locale. Il vecchio nome whychat-core rimanda a questa [visto con gh]. Origin locale punta a whychat-core.
- GitHub pubblica OfficialWhyEd/whychat: PUBBLICA, TypeScript, ultimo push 30/06/2026 21:16 UTC, circa 1 MB, homepage https://officialwhyed.github.io/whychat/ [visto]. Ultimo commit "redesign Mission Control" (#109) [visto]. Contiene frontend, services\insta-fetcher, docs, whychat-openclaw, LICENSE. NON clonata, solo letta via API.
- Cartella del sito (WhyChat, frontend) citata dalla memoria in "Documents/💻 Progetti/WhyChat": NON presente accanto a whychat-core nella copia Mac [visto, ls vuoto].
- Altre copie: nessuna in E:\Dev, nessuna nel backup E:\05 BACKUP\BACKUP WHYED da C\Dev [visto, ls con grep].
- Memorie: project_whychat.md, project_whychat_parte6_next.md, feedback_git_deploy_whychat.md, github-officialwhyed.md, cervello-mac-analisi.md. In E:\Lavori: citato nell'INDICE-AGENTI e in varie schede batch [visto, solo nomi].

3. Perche e nato: dichiarato dalla memoria e dal README: rendere Whyed un assistente completo "con una sola anima", disponibile a chiunque. Modello tecnico preso da WavesCheck (sito statico piu Worker proxy) [dichiarato].

4. Problema che risolve: nessuno aziendale diretto. E un esperimento di identita digitale e vetrina. Il pezzo riusabile e l'architettura (proxy AI con catena di modelli e quote).

5. Funzioni reali [visto nel codice locale e nei file pubblici letti]
- Worker Cloudflare con catena di fallback tra modelli Gemini e Groq, rotazione round robin delle chiavi, salto dei 404 [visto in TODO.md e nei commit].
- Memoria KV per account (identita per dispositivo, codice "collega dispositivo" a 10 minuti), pulizia log con TTL separati.
- WhySkills: istruzioni personalizzate per utente. Endpoint admin (visitatori, profilo AI utente, statistiche). Sogno notturno con cron 01:00 UTC. Eventi NASA, voli adsb.lol per WhyEarth.
- WhyInsta: download Instagram, solo best effort. Dichiarato onestamente non affidabile senza un fetcher proprio [dichiarato, memoria].
- Persona: system prompt (SOUL) in persona.ts, regole di comportamento in behavior.ts, openers in src\persona.
- Da fare secondo TODO.md [visto]: UI "Collega dispositivo", rate limit per endpoint, admin via header e non via ?pass=, hero da ridisegnare, QA stress test.

6. Componenti e tecnologie: TypeScript, Cloudflare Workers e KV (wrangler), Groq (Llama 3.3 70B), Gemini (catena 3.x), Edge TTS Elsa, cobalt, adsb.lol, NASA EONET. Frontend: Vite, React, Tailwind v4, Framer Motion. GitHub Pages con Actions.

7. Test e risultati: worker.test.ts ha 12 casi [visto]. NON lanciati: nessuna dipendenza installata. Non ho report con numeri. La memoria dichiara chat e pensiero profondo testati live (11/07) [dichiarato].

8. Cosa funziona / cosa no
- Dichiarato funzionante: chat, deep, memoria KV, vault, sogni, WhySkills.
- Dichiarato NON funzionante o parziale: WhyInsta senza fetcher, WhyMusic solo interfaccia, WhyEntropy e WhyEarth da sistemare, Group senza ricerca online per agente [dichiarato, STATO-WHYCHAT.md pubblico].
- Il locale e indietro o avanti? Il commit locale coincide con il privato, ma ci sono modifiche non salvate. Il worker locale puo contenere lavoro non su GitHub.

9. Maturita: 3 su 5. Prodotto ampio e vivo per un progetto personale, con sicurezza lavorata (IDOR chiuso, CORS, IP hashato). Ma nessun test passato da me, modifiche non committate, TODO di sicurezza aperti e dati personali nella repo pubblica.

10. Competenze che dimostra: architettura serverless su Cloudflare, proxy AI con fallback e quote multi chiave, memoria per utente, sicurezza applicata (IDOR, rate limit), prompt di persona, frontend premium con design system, documentazione di stato molto curata.

11. Personalizzabile per altri: si. Sostituendo SOUL e persona si ottiene un "gemello digitale" di un professionista, di un brand o di un creator. Il resto (worker, memoria, catena modelli) e generico [ipotesi].

12. Settori: personal branding, assistenti di marca, FAQ intelligenti per studi e negozi, community di creator, formazione [ipotesi].

13. Problemi aziendali: risposte 24 ore su 24 con la voce dell'azienda, raccolta lead con memoria del visitatore. Servono moderazione e GDPR [ipotesi].

14. Lavoro mancante prima di un cliente
- RISCHIO DATI PERSONALI NELLA REPO PUBBLICA (letto, non copiato): ACCESSO-KV.md contiene l'email personale di Whyed e un ID account Cloudflare dentro un link. wrangler.toml (privato) ha la stessa email in un commento. Il README pubblico nomina nome e cognome completo, dice che il prompt e distillato da "380+ sessioni" e da "due paper neuropsicologici", e rimanda a una cartella di analisi personali. Va tolto o riscritto.
- whychat-openclaw nella repo pubblica contiene USER.md, MEMORY.md, IDENTITY.md e DREAMS.md (dimensioni tra 0,5 e 1,2 KB). Il README di quella cartella dice che USER.md e "chi e Edoardo". Contenuto NON letto per intero, solo le intestazioni: va controllato che non ci siano dati personali o clinici. SOUL.md non compare nell'elenco pubblico, ma nel worker privato la persona c'e per intero.
- Persona vera (persona.ts e SOUL.md) e nel repo PRIVATO: bene. In pubblico c'e solo src\persona\openers.ts. Restano rischi indiretti: il commit history pubblico puo contenere versioni vecchie di SOUL o USER, non verificato.
- La persona nasce da analisi psicologiche e documenti personali di Whyed. Per clienti va rifatta da zero con materiale loro, mai riusare quella.
- Chiave: presente chiave nei secret del worker (non nel repo), ma l'ID del namespace KV e dell'account sono nei file. Controllare che nessun token sia finito nella cronologia (la memoria ricorda un quasi incidente con chiavi in chiaro, bloccato dallo scanner).
- Salvare o buttare le modifiche locali di index.ts, riallineare con GitHub, installare dipendenze e lanciare i 12 test.
- Chiudere i TODO di sicurezza (rate limit per endpoint, admin solo header). Pagina privacy e consenso: la memoria salva conversazioni di chiunque, IP hashato.
- WhyInsta: o si toglie o serve un fetcher proprio. Rischio termini d'uso di Instagram.

15. Potenziale commerciale: medio come base di "gemello digitale" o assistente di marca personalizzato, basso come prodotto generico contro chatbot noti [ipotesi]. Niente prezzi.

16. Assistenza e manutenzione possibili: rotazione chiavi e quote Gemini e Groq, cambi di modelli (la catena si rompe quando spariscono), costi KV e worker, aggiornamento prompt, moderazione, richieste GDPR di cancellazione, monitoraggio errori.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyCasino, README.md, TODO.md, wrangler.toml (con ID redatti), intestazioni di persona.ts, git log, git status, git diff --stat, git remote, gh repo list e view, gh api contents e commits, README, STATO-WHYCHAT.md, ROADMAP.md e ACCESSO-KV.md della repo pubblica (iniziali righe), intestazioni di USER.md e MEMORY.md pubblici, README di whychat-openclaw, memorie project_whychat, parte6_next, feedback_git_deploy_whychat, INDICE-AGENTI (solo grep).
Fonti non accessibili o non aperte: sito e worker live, repo pubblica clonata, cartella del sito WhyChat sul Mac (assente accanto), contenuto di SOUL.md e persona.ts oltre poche righe, USER.md e MEMORY.md per intero, cronologia dei commit pubblici, file clinici o psicologici (non aperti per regola), backup oltre il grep sul nome.
Licenze e dipendenze: la repo pubblica ha un file LICENSE (tipo non letto). Dipendenze non installate, quindi test non lanciati.
Relazioni con altri progetti Why: parente di WhyAlexa (anima in MD e sogni), WhyLife (identita di Whyed), OpenClaw/Area (agente sul Mac, sogna alle 03:00), WhyMail e WhyLive (stesso schema chiavi Gemini e Groq con fallback).
