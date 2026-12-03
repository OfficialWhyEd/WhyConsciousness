# WhyPost
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: codice completo (19 moduli Python, circa 4.100 righe in agents\), ma nessun contenuto mai pubblicato trovato: state.json dice published_today 0 e PUBLISHER last_run null, un solo video in coda con stato "rendered", e il log del publisher e una sequenza di crash. Test NON lanciati.

1. Identita: fabbrica di contenuti autonoma per Mac. Idee da news, script con Claude CLI, voce, video Remotion con sottotitoli karaoke, controllo qualita, pubblicazione su IG, TikTok, YouTube Shorts. [dichiarato nel README, confermato in parte dal codice]

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyPost [visto]. 622 file contando venv, graphify-out e .git (il brief diceva 201). Ultimo commit 07/06/2026 20:41, 17 commit [visto].
- 151 MB, cosi divisi [visto con du]: data\whisper_models 142 MB (modello Whisper scaricato), .git 12 MB, graphify-out 2,6 MB, agents 517 KB, remotion 286 KB, venv 250 KB (solo link, la venv e rotta), assets 232 KB, server 77 KB, mission-control 82 KB, docs 56 KB. Il codice vero pesa meno di 1 MB. I 151 MB sono quasi tutti il modello Whisper.
- Git locale: funziona. Origin github.com/OfficialWhyEd/WhyPost. git status mostra 26+ voci: CANCELLATI rispetto al commit la cartella web\ (dashboard React, linear-design), docs\ (landing, piani) e immagini docs; modificati queue.json, state.json, setup_cron.sh, un .dylib. Quindi la copia locale ha MENO della repo pubblica (manca la web app e la landing) [visto].
- GitHub OfficialWhyEd/WhyPost: PUBBLICA, TypeScript (per la parte Remotion e web), ultimo push 07/06/2026 18:41 UTC, "unique hero visual, Mission Control dashboard", licenza NESSUNA (licenseInfo null) [visto con gh]. Homepage https://officialwhyed.github.io/WhyPost. Contiene agents, config.yaml, crontab.txt, queue.json, state.json, web, docs, remotion, server.
- Design: E:\Cervello\1 DAL MAC\...\home\whyPost-design contiene solo DESIGN.md (27 KB) [visto]. E il design system "WhyPost (Ypost)": pixel art 8-bit con ragno mascotte, fondo scuro #0d0d0d, arancione #FF6F20 unico accento. Nota: il README pubblico e la landing usano viola #863bff, quindi il design e la repo non coincidono.
- Altre copie: nessuna in E:\Dev (ls con grep post, pixel, clack: vuoto) [visto]. Non ho cercato nel backup E:\05 BACKUP.
- Memorie che citano WhyPost: github-officialwhyed.md, cervello-mac-analisi.md, project_clack_vision.md e altre (grep sul nome, solo le prime righe lette).

3. Perche e nato [dichiarato]: avere un canale social che si alimenta da solo a costo zero, usando l'abbonamento Claude Pro via CLI invece dell'API. Una memoria lo descrive con ironia come "macchina per" produrre contenuti.

4. Problema che risolve: produrre ogni giorno video brevi senza lavoro manuale. Per un cliente: social media di piccole aziende o creator.

5. Funzioni reali [visto nel codice, non eseguite]
- exel.py: raccoglie idee da Hacker News e da 3 feed RSS (TechCrunch, Wired, Slashdot). ATTENZIONE: il README dice Reddit, ma nel codice non c'e nessuno scraping Reddit (grep "reddit" in agents\*.py: nessun risultato). .env ha REDDIT_CLIENT_ID, SECRET e USER_AGENT, tutti vuoti [visto]. Reddit e quindi dichiarato ma non implementato.
- script_writer.py, claude.py (27 righe: lancia il CLI Claude), asset.py (voce e words.json), clack.py e clack_director.py (render Remotion), safety.py (validazione), publisher.py (492 righe: Instagram Graph API v20, TikTok, YouTube, con limiti giornalieri e settimanali), telemetry.py, calendar_agent.py, opus.py (revisione settimanale), memory.py (apprendimento), template_library, video_analyst, web_search.
- Cartelle server (Flask), mission-control (SwiftUI Mac), remotion, prompts.
- config.yaml: solo Instagram abilitato, TikTok e YouTube disattivati. Blacklist politica, religione, NSFW.
- Crontab: 8 voci vere (06:00 EXEL, 07:00 script, 07:30 asset, 08:00 render, 08:30 safety, ogni 15 min 08-22 publisher, 22:00 telemetry, domenica opus). Il README parla di 10 cron con orari diversi (09:00 ecc): non coincidono [visto].

6. Componenti: Python 3.14, Flask, feedparser, SQLite, Remotion (TypeScript), FFmpeg, Whisper, Claude Code CLI, Instagram Graph API, TikTok Content Posting API, YouTube. Mission Control in SwiftUI e React.

7. Test e risultati
- Nessun file di test trovato nella cartella (non ho cercato a fondo). Test NON lanciati: la venv e rotta (python di sistema non puo usare il pyvenv.cfg Mac) e servirebbe Remotion, FFmpeg, Claude CLI.
- Output reale: un solo video in coda, "AI Demolisce Congettura Matematica", id wp_20260521_010716_00, stato rendered. In data\assets ci sono solo captions.srt e words.json; in data\renders la cartella e VUOTA, nessun mp4 [visto]. Quindi il render finale non e nemmeno presente nella copia.
- state.json: EXEL 29 idee il 21/05, SCRIPT 1 video, ASSET e CLACK 22/05, PUBLISHER mai eseguito.
- data\logs\publisher.log (56 KB, ultima modifica 19/10): contiene 174 righe con errori, tutte "Fatal Python error ... PermissionError ... venv/pyvenv.cfg" cioe il cron macOS non riusciva ad avviare Python. Gli altri log sono da 652 a 1.304 byte con lo stesso errore. Nessuna riga di successo, nessun "dry run" [visto].

8. Cosa funziona / cosa no
- Funziona probabilmente: ricerca idee, script, voce, sottotitoli, un video renderizzato il 22/05 (dichiarato dallo stato, mp4 assente qui).
- Non funziona/non provato: nessuna pubblicazione mai avvenuta, per quanto ho visto. Token IG e TikTok vuoti. Il cron ha iniziato a rompersi per permessi macOS.
- Il badge del README dice "status: production" e "posts every day": NON e dimostrato da nulla di quello che ho visto. Affermazione pubblica non supportata.

9. Maturita: 2 su 5. Architettura ampia e pulita con 17 commit, ma pipeline mai chiusa fino alla pubblicazione, Reddit non implementato, cron rotto, nessun test, copia locale incompleta.

10. Competenze che dimostra: orchestrazione di piu agenti, pipeline video automatica (Remotion, Whisper, FFmpeg), uso headless di Claude CLI, integrazione API social (Graph, TikTok, YouTube), design system, dashboard (SwiftUI e React), comunicazione di prodotto (README, landing, banner).

11. Personalizzabile per altri: si, per argomenti, lingua, voce, template video e piattaforme (config.yaml e template_library). Ma ogni cliente richiede le sue app sviluppatore Meta e TikTok, e un Mac o un server per i cron.

12. Settori: social media management, piccole aziende, creator, editoria tech, agenzie [ipotesi].

13. Problemi aziendali: costo e costanza della produzione di contenuti social [ipotesi].

14. Lavoro mancante prima di un cliente
- RISCHIO ACCOUNT: Instagram e TikTok limitano la pubblicazione automatica. Servono app approvate (Meta richiede app review per instagram_content_publish, TikTok audit per il Content Posting API; senza audit i post restano privati). Pubblicare in massa contenuti simili puo portare a limitazioni dell'account per spam. Non ho verificato i termini aggiornati: da controllare.
- REDDIT: il README lo promette ma il codice non lo usa. Se lo si aggiunge, servono API ufficiali e rispetto dei termini (no scraping, no ripubblicazione di contenuti di altri senza permesso). Oggi le fonti sono HN e feed RSS: ripubblicare notizie riscritte pone anche un tema di copyright e di fonte.
- CONTENUTI AI: pubblicati senza dire che sono AI. Voce sintetica e script generati. Nel codice di publisher.py non ho trovato nessuna etichetta "AI generated" (grep su disclosure e label: niente). TikTok, YouTube e Meta chiedono di segnalare i contenuti sintetici realistici; in UE l'AI Act prevede obblighi di trasparenza. Aggiungere etichetta e dichiarazione.
- CHIAVI: .env locale con 13 variabili, TUTTE VUOTE. Presente file .env, ignorato da git (git check-ignore lo conferma) e non tracciato. In pubblico c'e solo .env.example. Nessuna chiave reale trovata, nessun cookie di sessione.
- README pubblico: promette "status: production", "ogni giorno", "zero costi", "120fps", "quality gate sotto 90%". Da allineare alla realta. Anche l'uso del Claude Pro CLI come motore di un servizio automatico potrebbe non rispettare i termini d'uso dell'abbonamento: da controllare prima di venderlo.
- Licenza assente: senza LICENSE nessuno puo legalmente riusarlo. Decidere.
- Percorsi fissi /Users/[utente] nel crontab e nella venv: da rendere portabili.
- Recuperare web\ e docs\ cancellati in locale (stanno su GitHub), il render mp4, e rifare la venv.
- Provare un ciclo completo in modalita prova (post in privato) e salvare il log come prova.
- Design: allineare il DESIGN.md (arancione, ragno pixel) con il sito (viola).

15. Potenziale commerciale: medio come servizio per piccole aziende e creator (contenuti social automatici), ma alto rischio di piattaforma e di normativa; come vetrina di competenze e buono [ipotesi]. Niente prezzi.

16. Assistenza e manutenzione possibili: rinnovo token Meta e TikTok (scadono), cambi delle API social, aggiornamento dei feed RSS, aggiornamento di Remotion e Whisper, cambi del CLI Claude, monitoraggio dei cron, gestione di blocchi o rimozioni di post, backup di data\*.db.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyJarv, README (prime 60 righe), config.yaml (prime 40), crontab.txt, state.json e queue.json (primi byte), .env (solo nomi e se vuoti), .env.example (intestazione), elenco file, git log, git status, git remote, du, log del publisher (inizio e fine), grep su exel.py, publisher.py, safety.py, DESIGN.md (prime 25 righe), gh repo view e gh api (commit e contenuti), memorie (solo grep).
Fonti non accessibili o non aperte: pagina live GitHub Pages, i sorgenti oltre i grep, server\, mission-control\, remotion\, prompts, test (non cercati), backup E:\05 BACKUP, web\ e docs\ locali (cancellati), mp4 renderizzato (assente), dati dei database SQLite, contenuto reale della repo pubblica oltre all'elenco.
Licenze e dipendenze: nessuna licenza dichiarata nella repo. Dipendenze non verificate una per una (venv rotta, requirements.txt non letto).
Relazioni con altri progetti Why: parente di WhyJarv (stesso periodo giugno 2026, stessa repo-vetrina con landing). Il motore video riprende il lavoro CLACK e Remotion. Ha in comune con WhyMotion il rendering video a codice. Non e un doppione: e l'unico progetto di pubblicazione automatica sui social.
