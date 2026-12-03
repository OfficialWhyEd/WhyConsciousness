# WhyRec
Stato: IMPLEMENTATO MA NON VERIFICATO (da me) — prova: script .cmd letto per intero [visto]; la prova di 3 secondi esiste (prova_3s.wav, 430 KB, 31/10) ma non l'ho ascoltata, non ho lanciato nulla. La memoria dice "provato 3 s, funziona" [dichiarato].

1. Identita: un solo file .cmd con doppio clic. Registra il microfono dalla scheda audio Scarlett in WAV 24 bit. Si ferma con Q. Non e un progetto vero, e un attrezzo.

2. Dove sta: E:\Dev\WhyRec, 425 KB, 2 file piu la cartella REGISTRAZIONI (contiene solo prova_3s.wav). Ultima modifica 31/10/2026 alle 13:40 [visto]. Nessun repo git. Su GitHub: nessun repo OfficialWhyEd/WhyRec [visto, gh risponde "non trovato"]. Mac e backup E:\05: non cercati.

3. Perche e nato: serviva registrare la voce dalla Scarlett senza aprire Ableton per le prove normali, nel lavoro Nikon D3100 + audio separato [dichiarato, memoria nikon-video-audio-iphone-sincronizzato, sezione 31/10].

4. Problema che risolve: registrare subito, con un clic, un audio pulito e con data nel nome, senza programmi pesanti.

5. Funzioni reali [visto nel .cmd]
- Prende l'ora, crea il nome mic_AAAA-MM-GG_HH-MM-SS.wav.
- Chiama ffmpeg (quello di screenpipe) sul dispositivo "Analogue 1 + 2 (Focusrite USB Audio)".
- Mono, 48 kHz, 24 bit (pcm_s24le), salva in REGISTRAZIONI.
- Messaggio finale con il percorso. Per fermare si preme Q.

6. Componenti: file batch Windows, PowerShell (solo per la data), ffmpeg di screenpipe in C:/Users/[utente]\AppData\Local\screenpipe\ffmpeg.exe, DirectShow.

7. Test e risultati: nessun test automatico. Un file di prova di 3 s [visto come file, non ascoltato]. Dimensione coerente: 48000 x 3 x 3 byte = circa 432 KB, quindi il file e plausibile mono 24 bit 48 kHz [calcolo mio].

8. Cosa funziona / cosa no
Funziona: probabilmente, per quanto sopra. No: dipende dal nome esatto del dispositivo e dal percorso fisso di ffmpeg dentro screenpipe (se screenpipe si aggiorna o si disinstalla, si rompe). Nessun controllo errori se la Scarlett e scollegata. Solo mono, un canale. Nessun noise gate, nessuna catena voce.

9. Maturita: 2 su 5. Funziona come utensile personale, ma e un file singolo con percorsi fissi.

10. Competenze: uso di ffmpeg e DirectShow, scripting batch, flusso audio per video.

11. Personalizzabile per altri: solo cambiando nome dispositivo e percorso ffmpeg. Per altri non e un prodotto.

12. Settori: creator, podcast, voice over amatoriale. Valore commerciale quasi nullo da solo.

13. Problemi aziendali: nessuno.

14. Lavoro mancante prima di un cliente: ffmpeg proprio, scelta del dispositivo, errori chiari, canali stereo, interfaccia, test. In pratica converrebbe assorbirlo in WhyCam o WhyLive.

15. Potenziale commerciale: basso [ipotesi]. Esistono gratis OBS, Audacity, Reaper.

16. Assistenza e manutenzione: minima. Da sistemare solo se cambia scheda audio o ffmpeg.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyTFT, il file .cmd, ls della cartella, memoria nikon-video-audio-iphone-sincronizzato.md (sezione WhyRec), grep "WhyRec" nelle memorie, in E:\Lavori\STATO.md (nessuna riga), in E:\Dev\WhyLive e E:\Dev\WhyCam (nessun risultato nei .md/.js/.json/.cmd), gh repo view. Non aperti: prova_3s.wav. E:\Lavori\lavori.json non esiste.
Fonti non accessibili: Mac, E:\05 BACKUP (non cercati).
Licenze e dipendenze: nessuna licenza. Dipende da ffmpeg dentro screenpipe.
Relazioni: pezzo a se, NON parte di WhyLive o WhyCam (nessun riferimento trovato nei loro file). E legato per scopo al lavoro Nikon + audio Scarlett e alla catena voce di WhyCam/WhyLive.
