# BeatCut (WhyBeatCut)
Stato: FATTO VERIFICATO (a livello di prova di esistenza) — prova: 2 video finiti in VIDEO FATTI (23 ANNI.mp4 109 MB, BEAT NGDO GOYA.mp4 95 MB, data 23/09/2026) e log del 23/09 con una corsa completa fino a "FATTO" [visto]. Verifica di sincronia "mediana 8 ms dal beat" solo dichiarata in memoria. Non l'ho fatto girare io.

1. Identita: metti una canzone in una cartella, dopo circa un minuto esce un video 1920x1080 con tagli a tempo di musica. Gira da solo all'avvio del PC.

2. Dove sta
- PC: E:\Dev\BeatCut. 21 file, 551 MB [visto]. Nessun .git locale [visto].
- Cosa pesa: clip-stock 328 MB (10 video scaricati da YouTube, il piu grande 125 MB), VIDEO FATTI 195 MB (2 video), musica 4 MB. Il codice e beatcut.py, 10 KB. Quasi tutto il peso e materiale, non programma.
- Ultima modifica del codice: 23/09/2026. _beatcut.log aggiornato oggi 17/11 12:54.
- GitHub: OfficialWhyEd/WhyBeatCut, pubblica, 0 stelle, nessuna licenza, creata 23/09/2026, ultimo push 24/09/2026 (4 commit, l'ultimo "README riscritto con la struttura comune") [visto via gh].
- Mac, backup E:\05: non cercati.

3. Perche e nato: serviva montare clip a tempo con una canzone senza ore di editor. Prima cercato open source (scartato BeatSync Engine di xpix: solo interfaccia web, niente clip stock, non automatico), poi scritto uno piccolo e locale [dichiarato: README e memoria beatcut-video-a-tempo].

4. Problema che risolve: video musicale grezzo a tempo, senza aprire un editor, per chi ha una canzone e vuole subito qualcosa da pubblicare.

5. Funzioni reali [visto nel codice beatcut.py]
- librosa: parte percussiva, battiti, energia RMS. Tagli piu fitti dove l'energia e alta, piu lenti dove e bassa (1, 2 o 4 battiti; sopra 115 BPM base 2).
- Clip tue (cartella I MIEI VIDEO) con peso 4 contro 1 delle stock.
- Scarica da solo clip stock da YouTube con yt-dlp, usando le ricerche in tema.txt (default: supercar, street racing, drift). Prende 2 minuti per video, max 1080p.
- Toglie le bande nere (cropdetect), forza tutto bt709 30 fps per evitare scatti di colore, codifica libx264 (NVENC non va sulla GTX 1050).
- Modo --guarda: resta acceso e lavora ogni canzone nuova. _fatti.json evita di rifare le canzoni gia fatte (3 voci, una senza video in uscita: Boom Bap freestyle Prova) [visto].

6. Componenti: Python, librosa, numpy, ffmpeg/ffprobe, yt-dlp (da E:\AcapellaLab\bin, presenti [visto]), Utilita di pianificazione Windows.

7. Test e risultati
- Nessun test automatico. Il log tiene la corsa del 23/09: 152 BPM, 116 tagli, 169 s, 10 clip stock, 1 minuto e 8 secondi di lavoro totale (18:51:06 a 18:53:14 incluso avvio) [visto].
- Il log mostra 54 avvii "BeatCut acceso" da settembre a oggi, cioe il PC lo lancia a ogni accesso. Un solo FATTO nel log; il secondo video esiste ma la sua corsa non e nel log attuale [visto, ipotesi: log accorciato o altra corsa].
- Oggi l'attivita pianificata "BeatCut" risulta in stato Running [visto con Get-ScheduledTask]. Non l'ho toccata.
- Non ho guardato i video per giudicare qualita ne sincronia: non ho ne aperto ne misurato.

8. Cosa funziona / cosa no
Funziona oggi? Si, per quanto vedo: e acceso, ha prodotto video veri, aspetta una canzone. Il risultato e un video 1080p di clip (di default macchine) tagliate sui battiti, senza testo, effetti o transizioni, audio della canzone. E un montaggio grezzo, non rifinito [ipotesi dal codice].
Limiti [visto]: percorsi fissi E:\ (BIN), solo 16:9, clip stock da YouTube (diritti: "no copyright" nel testo di ricerca non garantisce niente), tagli uguali per strofa e ritornello, scelta clip casuale senza guardare il contenuto, dipende da yt-dlp (si rompe quando YouTube cambia). Lo stesso Whyed ha scritto nel README "idee per dopo: 9:16, tagli diversi per strofa/ritornello".

Confronto con GitHub: beatcut.py locale e identico a quello su GitHub, a parte la fine riga (10285 byte contro 9991, solo CRLF) [visto con diff]. Su GitHub in piu: README.md e .gitignore. In locale in piu: la cartella dei dati (clip, video fatti, musica) e _beatcut.log, che giustamente non sono nel repo. Quindi: codice uguale, nessuna perdita.

9. Maturita: 3 su 5. Fa una cosa sola e la fa da solo, con prova di video prodotti e avvio automatico. Manca qualita editoriale, formato verticale, test.

10. Competenze: analisi audio (beat tracking, energia), pipeline ffmpeg con gestione colore, automazione Windows, download automatico di materiale, scelta di non reinventare dopo ricerca (BeatSync scartato).

11. Personalizzabile per altri: si, facile in piccolo. Cambi le righe di tema.txt per il tema, metti le clip del cliente in I MIEI VIDEO. Da fare: BIN configurabile, installatore.

12. Settori: musicisti e producer indipendenti (video per ogni pezzo), social media manager, DJ, locali, creator di reel.

13. Problemi aziendali: chi pubblica molta musica o contenuti e non ha tempo o editor. Produrre in serie video a tempo per i social.

14. Lavoro mancante prima di un cliente
- Formato 9:16 (e 1:1), perche i social sono verticali.
- Tagli diversi per strofa e ritornello (non solo energia).
- Scegliere le clip in base al contenuto, non a caso; transizioni, testo, logo.
- Evitare YouTube come fonte (diritti): usare librerie libere (Pexels, Pixabay) o solo clip del cliente.
- Rendere BIN e cartelle configurabili, installatore, requirements.txt.
- Un test con numeri (sincro misurata) salvato in un report; licenza nel repo.
- Interfaccia semplice o app (oggi e una cartella).

15. Potenziale commerciale: basso come prodotto da solo (concorrenza: CapCut, editor automatici con beat sync) [ipotesi]. Medio come strumento interno per i video della sua musica e come pezzo della Slot / WhyMotion / galleria (e gia segnato in lavori.json che va integrato nella Slot, importanza 4).

16. Assistenza e manutenzione: yt-dlp da aggiornare spesso, versioni librosa/ffmpeg, pulizia di clip-stock (330 MB che cresce), controllo che l'attivita pianificata parta.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyCam.md (esempio), elenco file e dimensioni di E:\Dev\BeatCut, LEGGIMI.txt, tema.txt, _fatti.json, _beatcut.log, beatcut.py (prime 260 righe), gh repo view e gh api (commit, albero, README, beatcut.py per il diff), memoria beatcut-video-a-tempo.md, righe con "BeatCut" in galleria-video.md, slot-potenza-github-atipico.md, lavori.json (2 voci: "Slot: cose atipiche..." e "Aggiungere BeatCut nella Slot"). Fonti non accessibili o non cercate: copia Mac, backup E:\05, contenuto dei video, resto di beatcut.py oltre riga 260. Non ho lanciato BeatCut ne test.
Licenze e dipendenze: nessuna licenza nel repo. librosa (ISC), numpy, ffmpeg, yt-dlp (Unlicense). Le clip stock YouTube hanno diritti di terzi.
Relazioni: Slot (da integrare), galleria video, WhyMotion e video a tempo (music-to-video); usa i binari di E:\AcapellaLab.
