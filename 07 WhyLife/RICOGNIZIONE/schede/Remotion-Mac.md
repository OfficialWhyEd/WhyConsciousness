# Remotion-Mac
Stato: IMPLEMENTATO MA NON VERIFICATO. Prova: 4 mp4 già renderizzati presenti (visti come file, 20 a 32 MB), ma non guardati, durata non misurata (ffprobe assente su questo PC). Render non rilanciati.

1. Identità: raccolta dei video a codice fatti sul Mac con Remotion 4.0.459 (React, TypeScript). Quattro video più un template e uno script per crearne di nuovi. [visto]

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Remotion [visto]. 737 file in totale (il brief diceva 183, il resto sono .git e ambienti Python). Ultima modifica file: 18/10/2026 (copia).
- Peso (du) [visto]: .git 215 MB (un pack da 220 MB con dentro i video), _template 77 MB (quasi tutto una cartella ffmpeg da 77 MB), cornettino-facts 60 MB, 01-intro-edoardo 30 MB, 06-neural-identity-edoardo 20 MB, .wenv311 14 MB, whycremisi-promo 0,6 MB, il resto sotto 1 MB. Quindi i 192 MB sono ffmpeg, i 4 mp4 e le cartelle dei video. Il .git è tutto dentro il pack.
- Git locale: un solo commit, "Backup totale Remotion", 09/05/2026 (ricavato dal reflog, timestamp 1778289764), autore con nome e IP di rete locale. Origin github.com/OfficialWhyEd/Remotion-Mac [visto in config]. Nota: la cartella .git copiata dal Mac è incompleta (manca refs/heads, c'è solo packed-refs), quindi git log qui dice "not a git repository". Il commit è però leggibile dal reflog e dal packed-refs (ca975e9, branch main).
- GitHub OfficialWhyEd/Remotion-Mac: PRIVATA, nessuna licenza, descrizione vuota. gh api risponde "Git Repository is empty" (409) e contents 404: la repo è VUOTA. pushedAt 09/05/2026 01:18 UTC, ma nessun contenuto arrivato. Probabile push fallito, forse per il pack da 220 MB [ipotesi]. Quindi la copia in Cervello è l'unica con i file, più il backup E:\05 BACKUP (non cercato).
- Cartelle di lavoro sul PC: non esistono copie in E:\Dev di questi progetti (WhyMotion-Kit ha solo la sua struttura).

3. Perché è nato [dichiarato da memoria project_remotion_video_workflow]: 01-intro-edoardo era il template base di tutti i video futuri, con voce ElevenLabs, sottotitoli parola per parola con Whisper e B-roll sincronizzati. Il 18/05 Remotion fu bannato dopo un video mal riuscito, poi sbloccato il 30/09 [dichiarato, feedback_no_remotion].

4. Problema che risolve: fare video con tipografia cinetica e animazioni sincronizzate sull audio, ripetibili da un template.

5. Funzioni reali [visto nel codice, non eseguite]
- 01-intro-edoardo: composizione MioVideo, 1920x1080, 30 fps, 5564 frame = circa 185 s (3 min 5 s). Sorgenti MioVideo.tsx, BRoll.tsx, Root.tsx, circa 320 righe. Contiene transcript.json, FINALIZZA.sh, rename_audio.js. Video renderizzato out/video.mp4 (27 MB).
- 06-neural-identity-edoardo: NeuralIdentity, 1080x1920 verticale, 1800 frame = 60 s. Circa 1375 righe di codice, 4 foto in public. Render out/video.mp4 (20 MB).
- cornettino-facts: ColeotteroFacts, 1080x1920, 2124 frame = circa 71 s. Circa 1400 righe, 5 effetti sonori .wav (impatti, riser, whoosh). Due render, cornettino-facts.mp4 (24 MB) e video.mp4 (32 MB). La memoria parla di 2400 frame e 10 scene: la composizione attuale ha meno frame, quindi la copia è una versione diversa.
- whycremisi-promo: WhyCremisiPromo, 1080x1920, 1510 frame = circa 50 s. Circa 535 righe, public con banner, logo, screenshot, voiceover.json e timestamps. NESSUN mp4 renderizzato.
- _template: MioVideo di 150 frame (5 s), pronto per copiare. nuovo-video.sh crea un nuovo progetto dal template con rsync e npm install (scritto per macOS, usa sed -i '').
- Video finiti esistenti (file visti): 4 mp4 in totale (01-intro, 06-neural, 2 di cornettino). Durate sopra ricavate dai frame, non da ffprobe.

6. Componenti: Remotion 4.0.459, React 19, TypeScript, Tailwind v4, Google Fonts per Remotion, ElevenLabs per la voce, Whisper per i timestamp [dichiarato in memoria, versione Remotion vista in package.json]. avcompat_full.dylib: patch per far girare Remotion su macOS 12 (inutile su Windows). Cartelle .wenv, .wenv311 e .whisper-env* sono ambienti Python (quasi solo link, rotti).

7. Test e risultati: nessun test. Nessun report. Non ho guardato i video né misurato le durate con ffprobe.

8. Cosa funziona / cosa no
- Funziona probabilmente: i 3 video con render, la struttura template + script.
- Non verificato: qualità visiva dei video, sincronia audio. In public di 01-intro non ho visto audio.mp3 (ho elencato solo le prime righe), quindi per rilanciare il render serve ritrovare gli audio.
- Non funziona: la repo GitHub è vuota. Il .git locale è rotto nella copia. node_modules assenti (normale, serve npm install). Tutto legato a percorsi e comandi Mac.

9. Maturità: 2 su 5. Sono lavori veri e finiti (4 video), ma raccolta non verificata, repo online vuota, nessun test, tutto specifico Mac.

10. Competenze che dimostra: video a codice con Remotion, tipografia cinetica, sincronia con Whisper e voce sintetica, video verticali per social, uso di sound design, patch di compatibilità macOS, creazione di un template riutilizzabile.

11. Personalizzabile per altri: sì. Si cambia testo, audio, colori e foto nel template. Mancano però una procedura documentata e voce e timestamp automatici in un solo comando.

12. Settori: social media, creator, piccole aziende per spot e reel, formazione [ipotesi].

13. Problemi aziendali: produrre video brevi ripetibili senza editor tradizionale [ipotesi].

14. Lavoro mancante prima di un cliente
- Guardare i 4 video e scegliere quali mostrare come portfolio.
- Ritrovare gli audio originali e verificare che il render parta sul PC Windows (npm install, ffmpeg).
- Svuotare _template/ffmpeg (77 MB) e togliere dylib e ambienti Python se si vuole un repo leggero. Riparare o rifare il .git e fare un push funzionante (il pack da 220 MB probabilmente era troppo grosso).
- Decidere la licenza della repo.
- Nota licenza Remotion [dichiarato, da riverificare su remotion.dev prima di vendere]: Remotion non è open source puro. È gratis per persone singole, no profit e aziende piccole (soglia indicata a 3 persone o meno), mentre le aziende più grandi, o chi vende servizi usandolo per clienti grandi, devono comprare una licenza Company a pagamento. Per Whyed come persona singola oggi è gratuito. Se fa servizi per clienti grandi o cresce con collaboratori, va controllato. Il fatto che Remotion sia stato bannato e poi sbloccato è una scelta sua, non legale.

15. Potenziale commerciale: basso come prodotto da solo, medio come portfolio di video e base per un servizio di video a codice. [ipotesi]. Nessun prezzo.

16. Assistenza e manutenzione possibili: rifare video con nuovo testo e voce su template, aggiornare Remotion, creare nuovi formati verticali.

Parentele
- WhyMotion e WhyMotion-Kit (E:\Dev\WhyMotion-Kit): il Kit è l'evoluzione. Ha manuale, componenti, ricetta, banco-video, sfx, storie, CLAUDE.md. MOTION_PIPELINE.md cita Remotion come strumento permesso dal 30/09 per video a componenti e sottotitoli [visto]. Quindi Remotion-Mac è un ANTENATO e anche una RACCOLTA DI VIDEO GIÀ FATTI, non un doppione. Il Kit non contiene queste 4 composizioni (non ho cercato a fondo).
- WhyCremisi: whycremisi-promo è lo spot del plugin, è l'unico senza render.
- WhyPost: usa Remotion per i suoi video (cartella remotion in WhyPost), stesso motore, progetto diverso.

Memorie che citano Remotion (solo nomi file in memory\): project_remotion_video_workflow, project_remotion_macos12_fix, project_cornettino_facts, feedback_no_remotion, project_whypost, project_whypost_finale, project_whypost_spec, project_clack_vision, project_hyperframes, pipeline-motion-strumenti, whymotion-agente, feedback_video_layout, feedback_collaborazione, github-officialwhyed, cervello-mac-analisi, reference_after_effects_monterey, reference_elevenlabs, project_documents_riorganizzazione, opus-5-5-metodo-creativo, opus55-corto-e-schizzo, user_profilo, MEMORY.md, indice-archivio.

Fonti lette: ISTRUZIONI-SCHEDA.md, WhyPost.md (formato), Root.tsx e package.json dei progetti, README (solo il modello standard Remotion, nessun testo suo), nuovo-video.sh, .gitignore, .git/config, packed-refs, COMMIT_EDITMSG, logs/HEAD, 4 memorie (prime 14 righe), MOTION_PIPELINE.md (riga su Remotion), gh api.
Fonti non accessibili: ffprobe (non installato, durate non misurate), git log (copia .git rotta), E:\05 BACKUP (non cercato), contenuto della repo GitHub (vuota).
Licenze e dipendenze: Remotion (licenza propria, vedi nota), React, Tailwind, ElevenLabs e Whisper come servizi o strumenti. Nessuna chiave trovata nei sorgenti (grep su chiavi tipiche senza risultati), ma .env non cercati a fondo.
