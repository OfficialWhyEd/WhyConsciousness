# Goya 20MB LIVE (E:\Goya)
Stato: FATTO VERIFICATO per le ricette e per 3 beat su 6 (stem, acapella, pacchetti) — IMPLEMENTATO MA NON VERIFICATO per 20MB LIVE come consegna finale. Prova: file di pacchetto SOLO con LEGGIMI e date, 105 script, log. Su 20MB LIVE la memoria dice che le correzioni finali le ha fatte Whyed in Ableton [dichiarato].

1. Identita: lavoro per un artista cliente (Goya). Si prepara il beat di 6 brani: stem separati, acapella, melodie rifatte, mix e master. Il brano di punta e "20MB LIVE" (beat 6). Il nome del progetto qui e solo Goya.

2. Dove sta
- PC: E:\Goya. 1546 file contati da me (l'elenco dice 1576), 21,4 GB. Ultima modifica 15/11/2026 (master 20MB LIVE). Nessun .git visto.
- Per cartella [visto]:
  - LAVORO: 561 file, 12,1 GB. Dentro 4 brani: 20MB LIVE (140 file, 4,2 GB), SOLO (235, 5,9 GB), NGDO (122, 0,8 GB), LA MIA NOTTE (64, 1,1 GB).
  - stem: 360 file, 7,5 GB (separazioni e script di lavoro).
  - acapella: 60 file, 1,1 GB.
  - beat: 9 file, 180 MB (6 beat wav, lista, titoli).
  - provini: 7 file, 84 MB (6 provini del cliente).
  - analisi: 8 file (script di misura e confronto con log json).
  - RICERCA: 433 file, 5 MB, e il sorgente di una libreria open source di impronte audio, con una nota di studio (FINGERPRINT-note.md).
  - .lmstudio: 108 file, 1 GB. Non c'entra: e una copia di LM Studio finita qui per errore [ipotesi]. Contiene anche un .gguf.
- Estensioni [visto]: wav 587, py 132, h 111, cc 107, json 106, asd 70 (file Ableton), txt 54, md 40, mid 34, flac 31, mp3 30. h, cc, cpp, dll sono di RICERCA e .lmstudio.
- In LAVORO: wav 365, asd 60, flac 29, json 26, mp3 23, mid 21.
- Mac, backup E:\05 BACKUP, GitHub: non cercati. Un vecchio percorso nei dati: E:/01 AUDIO/Goya.

3. Perche e nato: l'artista manda un provino con voce su un beat scaricato. Whyed lo smonta e lo ricostruisce per lui, e fa da amico esperto che lavora per i brani del cliente. [dichiarato in memoria]. Non vuole che il suo mix venga usato al posto del tecnico del cliente.

4. Problema che risolve: il beat originale e un file unico. Serve avere pezzi separati (kick, 808, synth, voci), voce pulita, tempo esatto e chitarra o melodia nuova, in modo che il tecnico di mix possa lavorare e non ci siano problemi di diritti sui sample. [dichiarato nei LEGGIMI]

5. Funzioni reali [visto nei file]
- Ogni brano segue la stessa procedura: 1 AUDIO, 2 SUONI, 3 MIDI, 4 PEZZI DEL BEAT, 5 MATERIALE, 6 MASTER, 7 (melodia rifatta con servizio AI), 8-10 pacchetti ed export.
- BPM e tonalita misurati: NGDO 128 BPM Do minore, 92,7 battute, 2:56. SOLO 158 BPM Fa minore, 69 battute, 1:44. 20MB LIVE 121 BPM Re# minore, 72 battute poi 96 per il provino. LA MIA NOTTE ha mappa per battuta e testo con tempi.
- Acapella: 5 versioni per brano (3 modelli piu 2 ensemble). Per 20MB LIVE ha vinto Kim FT2 bleedless [dichiarato, memoria].
- Master a 3 livelli: A suave -13 LUFS, B media -11,5, C piena -10. 20MB LIVE ha una cronologia di versioni (v2 fino a v10, "versione 11/12/43") in MASTER\ARCHIVIO e FINALI. Sono circa 82 file, 2,7 GB. Molta ridondanza.
- Versioni finali 20MB LIVE in cartella: "final master" e "final master Last One", wav, 15/11 [visto].

6. Componenti e tecnologie [visto e dichiarato]
- Python (132 script) e .bat. Separazione stem con htdemucs 6s, MDX23C DrumSep, Mel-Band Roformer, BS-Roformer, Kim FT2. Misura BPM con "pettine", fingerprint audio studiato nel sorgente, basic-pitch per MIDI, pedalboard (Rubber Band R3) per stretch, whisper per testo, Ableton, un servizio AI musicale per rifare chitarra/melodia.

7. Test e risultati
- Misure scritte in log e json: analisi\beat.json, provini.json, confronto.json, stem\*bpm_pettine.json, *_allineamento_segmenti.json, sottrazione_v2_b4.json [visto che esistono; contenuto non riletto per intero].
- Punteggi pettine nei LEGGIMI: SOLO 158 = 4,61 contro 161,5 = 2,14. 20MB LIVE 121 = 5,61 contro 2,03. Sfasamento residuo SOLO 0 campioni in 3 punti, 20MB LIVE 21,5 ms costante [dichiarato nei LEGGIMI].
- Nessun test automatico. Il giudizio finale e a orecchio di Whyed.

8. Cosa funziona / cosa no
- Funziona e riusabile: la procedura a cartelle, allineamento a 1.1.1, stem e acapella, pacchetto pulito per il tecnico.
- Non ha funzionato su 20MB LIVE (06/11) [dichiarato in memoria]: base costruita su 72 battute invece di 96 del provino. Warp acceso per errore su clip non richiesti. Stretch della chitarra con picchi abbassati di 1-3,6 dB. Versione a 194 pezzi con giunzioni udibili. "Fatto" detto tre volte guardando solo i numeri. Whyed ha corretto in Ableton. Ha dato "ultima opportunita".
- Il cartello che rimane: la lezione sta in memoria e in agents/mixy.md [dichiarato].

9. Maturita: 3 su 5. Pipeline e script solidi e collaudati su 4 brani. Ma la consegna finale 20MB LIVE ha avuto errori e la cartella e disordinata (decine di master, file .asd, .lmstudio fuori posto).

10. Competenze: separazione stem e acapella con modelli moderni, misura di tempo e fase, ricostruzione di beat, mastering a obiettivi LUFS, preparazione pacchetti per il mix, uso di Ableton, MIDI e sintesi, gestione del cliente e delle consegne.

11. Personalizzabile per altri: si, molto. Basta cambiare brano e provino. La struttura a 10 cartelle e il LEGGIMI per brano si copiano. [ipotesi]

12. Settori: produttori e artisti rap e trap, etichette piccole, studi di mix e master, creator che usano beat scaricati.

13. Problemi aziendali: far diventare un beat acquistato o preso online un progetto pronto per il mix, con stem allineati, tempo e tonalita certi, e senza regalare le parti originali. Tempo risparmiato per il tecnico. [ipotesi]

14. Lavoro mancante prima di un altro cliente
- Un solo script "primo passo" che fa durata e battute del provino contro il beat e avvisa se differiscono (errore del 06/11).
- Riunire i 132 script in una cartella con un indice. Oggi sono sparsi in stem, acapella, analisi.
- Una lista di controllo prima della consegna: nomi file, metadati, file .asd tolti, confronto waveform con l'originale, ascolto delle giunzioni.
- Sistemare i master di 20MB LIVE (tenere finali, archiviare vecchie versioni).
- Spostare .lmstudio e RICERCA fuori dal progetto cliente.
- Chiarire con Whyed cosa e stato davvero consegnato a Goya per 20MB LIVE.

15. Potenziale commerciale: medio [ipotesi]. Un servizio "beat a progetto pronto" ha mercato, ma oggi dipende da molte mani e dall'orecchio di Whyed. Con uno script unico e una procedura scritta potrebbe diventare ripetibile.

16. Assistenza: ritocchi di mix e master, nuova separazione, voce di un nuovo provino, nuovi pacchetti per altri brani. Ogni brano e un lavoro a parte.

Consegnato: dichiarato contro verificabile
- SOLO: pacchetto pronto [visto]. 8 stem (basso 808, chitarra, synth e melodia, voci campionate, kick, rullante, tom, hi-hat), master morbido -11 LUFS in wav e mp3, due versioni (48k 32 float 31/10, e 24 bit 44.1k 02/11), con LEGGIMI. Demo di allineamento di 74 s mandata a Goya il 31/10 [dichiarato in memoria, il file e nella cartella 10 EXPORT].
- NGDO: LEGGIMI con BPM e sezioni, cartella MASTER con 6 file del 06/09 (forte e morbido). Consegna a Goya non verificabile da file.
- LA MIA NOTTE: LEGGIMI, mappa, testo, melodia del 14/10. Nessuna cartella MASTER. Fermo.
- 20MB LIVE: master finali del 15/11 in cartella [visto]. Consegna e conferma del cliente non verificabili da file. Chitarra rifatta in Ableton da Whyed [dichiarato].
- Beat 1 (Funky), 2 e 5 (Torno tra poco): solo il beat e il provino in beat\ e provini\. Nessun lavoro in LAVORO [visto]. Nella lista Lavori: "gli altri 11 beat" ancora da fare [dichiarato].

Segnalazioni
- Segreti: cercate parole come api_key, token e chiavi nei file di lavoro (py, json, txt, md, bat): nessun risultato. .lmstudio e RICERCA non controllati.
- Privacy: testi e voce del cliente nei file. Non aperti e non riportati qui.
- Regola da memoria: nei pacchetti per il cliente niente tracce di strumenti AI, niente nomi del servizio musicale AI.
- Nelle cartelle ci sono cartelle con il nome del servizio AI: da rinominare se si manda il tutto fuori.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda Podcast.md, 5 memorie Goya (testa), lavori.json (grep), 01-ELENCO.md riga 109, LEGGIMI di 20MB LIVE, SOLO, NGDO, pacchetto SOLO, FINGERPRINT-note.md (testa), liste file e conteggi.
Fonti non accessibili o non lette: audio, png, contenuto dei json di misura, log lunghi, Mac, backup vecchio, GitHub.
Licenze e dipendenze: modelli di separazione e librerie open source (licenze da controllare caso per caso), servizio AI musicale con regole di uso proprie, sample di librerie di terzi (kit batteria) e beat scaricato da YouTube con diritti del suo autore.
Relazioni: agente Mixy (audio-mixy), WhyCremisi (stesse ricette di mastering e stem), WhyEd musica (stesso metodo), pacchetti Goya in Album e lavori freelance.
