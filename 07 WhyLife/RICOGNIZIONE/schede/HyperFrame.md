# HyperFrame
Stato: PROTOTIPO come progetto di Whyed (e codice altrui, solo copia) — prova: .git senza nessun commit, remoto heygen-com/hyperframes, licenza Apache 2.0 di HeyGen [visto]. Nessun file di Whyed dentro la cartella [visto per nomi, non confrontato riga per riga].

1. Identita: HyperFrames, framework open source di HeyGen per scrivere video in HTML (con GSAP) e renderizzarli, pensato per agenti AI [visto README].

2. Dove sta: Mac copia in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\HyperFrame, 62 MB, 697 file [visto]. Ultima modifica file 18/10/2026 [visto]. Il .git ha un remoto origin https://github.com/heygen-com/hyperframes ma zero commit. git status: 580 file nuovi in staging (A), 1512 "AD" (aggiunti ma poi cancellati dal disco), 6 "AM" (modificati dopo l'aggiunta). Quindi e una copia parziale, non completa [visto]. PC, backup E:\05, GitHub di Whyed: non cercati.

3. Perche e nato: per HeyGen, video a codice per agenti. Perche Whyed l'ha clonato: nessuna frase sua nella cartella; dalle memorie serve a fare i video a codice (Remotion era bannato fino al 30/09, HyperFrames lo strumento scelto) [dichiarato in memoria feedback_no_remotion, cervello-mac-analisi].

4. Problema che risolve: far scrivere a un agente un video come pagina HTML, con anteprima e render deterministico, senza editor grafico [dichiarato README].

5. Funzioni reali [visto, solo struttura]: pacchetti cli, core, player, producer, shader-transitions, aws-lambda; registry di componenti; 15 skill in skills/ (hyperframes, gsap, three, lottie, tailwind, remotion-to-hyperframes, website-to-hyperframes...); esempi aws-lambda e k8s-jobs; plugin per Claude, Codex, Cursor. Versione cli 0.6.25 [visto package.json]. Non ho letto il codice.

6. Componenti: TypeScript/Node 22, bun, GSAP, Playwright/ffmpeg per il render [dichiarato README], Tailwind v4, Lottie, Three.

7. Test e risultati: test non lanciati da me. Cartella senza node_modules. Prove di Whyed con lo strumento: video13 rifatto con HyperFrames (v2, 30/09, voce, retino, disegni a canvas), voto Designo 6,5, per Whyed "brutto di base" perche l'idea visiva era debole, non lo strumento [dichiarato in memoria feedback-video13-3-su-10, letto in estratto].

8. Cosa funziona / cosa no: strumento usato da Whyed in diversi video (npx hyperframes) [dichiarato]. Questa copia sul Mac e incompleta (1512 file cancellati dal disco rispetto allo staging), quindi da non usare come sorgente; meglio npm o il repo ufficiale.

9. Maturita: 4 su 5 per lo strumento di HeyGen (versione 0.6.x, CI, test, adopters); 1 su 5 come progetto di Whyed (nessun codice suo).

10. Competenze che dimostra: scelta di uno strumento video-per-agenti, integrazione nelle proprie skill. Il lavoro vero di Whyed e fuori dal repo [visto nomi]: skill in C:/Users/[utente]\.claude\skills (hyperframes, hyperframes-animation, -audio, -core, -creative, -keyframes, -registry, remotion-to-hyperframes) ed E:\Dev\WhyMotion-Kit\componenti\catalogo-hyperframes.json (6333 righe) e modello\hyperframes.json (config con authoringSkill general-video). Non aperti per intero.

11. Personalizzabile per altri: Apache 2.0, si puo usare e modificare con avviso di licenza. Il valore riusabile e il catalogo e le skill di Whyed, non il repo.

12. Settori: produzione video marketing, social, spiegazioni, per chi vuole video a codice in serie [ipotesi].

13. Problemi aziendali: produrre molti video simili e personalizzati senza editor, rendering in cloud con Lambda o k8s [dichiarato README].

14. Lavoro mancante: nessuno sul repo. Per Whyed: tenere solo la configurazione e le skill, ignorare questa copia; collegare il catalogo ai video finiti.

15. Potenziale commerciale: basso come codice (e di HeyGen, gratuito) [ipotesi]. Medio come servizio video di Whyed costruito sopra, ma e un'altra scheda (WhyMotion).

16. Assistenza e manutenzione: aggiornamenti upstream frequenti (versione 0.6.x), compatibilita Windows di ffmpeg e Playwright.

Verdetto per la lista: CODICE ALTRUI (clone parziale di heygen-com/hyperframes, nessuna modifica di Whyed vista).

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda dsh-superagent, README (40 righe), LICENSE (5 righe), package.json, ADOPTERS (5 righe), elenco cartelle, git remote, git status, git log, ls skills C:/Users/[utente]\.claude\skills, grep memorie (estratti), inizio di modello/hyperframes.json.
Fonti non accessibili o non aperte: codice dei pacchetti, catalogo-hyperframes.json per intero, risultati allenamento WhyMotion-Kit, video finiti, GitHub di Whyed. Test non lanciati. Nessuna credenziale vista (.env.example non aperto).
Licenze e dipendenze: Apache 2.0, HeyGen. Relazioni: stretta con WhyMotion e WhyMotion-Kit (strumento di render dei video).
