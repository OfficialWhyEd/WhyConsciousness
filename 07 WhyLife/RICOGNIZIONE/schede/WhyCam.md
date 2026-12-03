# WhyCam
Stato: IMPLEMENTATO MA NON VERIFICATO (parzialmente verificato a mano il 01/11, solo dichiarato) — prova: codice presente e coerente [visto]; la voce #776 dice "Wi-Fi e cavo verificati, switch mic verificato" [dichiarato 01/11], nessun test o report su file. Server non acceso oggi (porte 8443 e 8444 libere) [visto].

1. Identita: l'iPhone diventa webcam del PC. Una pagina web (PWA con icona) manda video e audio via WebRTC a un server Node sul PC. OBS lo mostra e lo pubblica come OBS Virtual Camera.

2. Dove sta: E:\Dev\WhyCam. Totale 479 MB, 11.840 file, nessun repo git (niente .git) [visto]. Ultima modifica del codice: server.js e tx.html 01/11/2026 02:21. Il log delle visite arriva al 14/11 (l'iPhone ha riaperto la pagina il 12 e il 14/11) [visto]. Mac, backup Windows vecchio e GitHub: non cercati.
I 10.700 file NON sono codice. 10.713 stanno in backup-obs-31-10, copia dei profili OBS del 31/10 (cache del browser interno di OBS, plugin_config/obs-browser e cookie) [visto]. node_modules pesa 7,6 MB (solo ws e selfsigned). Il codice vero sono circa 6 file e poche centinaia di righe.

3. Perche e nato: richiesta di Whyed del 31/10, "semplicita e velocita sopra ogni idea buona": icona sulla home, deve funzionare subito, sempre [dichiarato, memoria progetto-whycam-ibrida-31-10].

4. Problema che risolve: usare l'iPhone (camera migliore) come webcam senza app di terzi. In piu: col cavo l'audio e quello della Scarlett (voce buona), senza cavo quello dell'iPhone.

5. Funzioni reali [visto nel codice]
- server.js: HTTPS 8443 con CA locale (certs/), ripetitore di segnali WebRTC tra iPhone (tx) e OBS (rx), pagina rx su http://127.0.0.1:8444 per la Browser Source di OBS.
- Riconosce il cavo dall'IP 172.20.10.x (rete USB dell'iPhone con Hotspot). Ogni secondo controlla se l'interfaccia compare o sparisce e fa riconnettere l'iPhone una volta sola.
- tx.html: cerca il PC provando 172.20.10.2-20, poi l'host; se il cavo c'e spegne la traccia audio dell'iPhone, altrimenti la tiene; bitrate 18 Mbit col cavo, 8 col Wi-Fi; 1080p30; doppio tocco gira la camera; wake lock; battito ogni 3 s e riconnessione se il PC tace 8 s; riconnessione automatica.
- manifest, icone 180/192/512, logo (cerchio dentro cerchio).
- AVVIA-WhyCam.cmd: lancia server e OBS con collezione "WhyCam" e camera virtuale avviata, minimizzato.
- /stato dice se l'iPhone e collegato e se e via cavo.

6. Componenti e tecnologie: Node, ws, selfsigned, WebRTC, WebSocket, PWA iOS, OBS (Scarlett, RNNoise, Noise Gate), OBS Virtual Camera.

7. Test e risultati: nessun test automatico (package.json: "no test specified"). Non ho lanciato nulla. Ci sono tracce di uso reale: visite.log mostra un iPhone che scarica la CA il 31/10 e apre la pagina piu volte [visto]. Voce #776, istruzione del 01/11 [dichiarato]: Wi-Fi e cavo verificati, switch automatico del microfono verificato nei due versi; il FOCUS in OBS puntava a un dispositivo inesistente, corretto. Da tarare: livelli iPhone (-34 / -46 dB bassi), immagine schiacciata, test audio. err.log vuoto.

8. Cosa funziona / cosa no
Oggi la attacca e funziona? Risposta onesta: SI, ma non e plug and play. Funziona se prima si avvia a mano AVVIA-WhyCam.cmd (o c'e un avvio automatico), l'iPhone ha la CA installata, la pagina e aperta e il telefono sveglio con schermo acceso. Oggi il server e spento [visto], quindi collegando il cavo adesso non succede nulla finche non si lancia lo script.
Funziona [dichiarato]: video e audio, cambio cavo/Wi-Fi.
Non funziona o non chiuso [dichiarato/visto]: avvio automatico del server (negato dal sistema, serve OK di Whyed); iPhone che deve avere la pagina aperta (iOS non permette di aprirla da solo alla connessione del cavo, e il Shortcut con "caricatore collegato" non e implementato: non ho trovato nulla nel codice [visto]); taratura gate (-34/-42 dB da tarare); immagine schiacciata; Hotspot USB da attivare; TikTok Live non cambia audio da solo; supporto treppiede.
Altro [visto]: il cavo e riconosciuto dalla rete 172.20.10.x, quindi richiede l'Hotspot personale acceso. Una sola sessione iPhone alla volta. Nessuna cifratura utile oltre la CA locale: la CA (ca.key) e dentro la cartella certs.

9. Maturita: 2 su 5. Catena completa e ben pensata, usata davvero dal telefono, ma con passi manuali (CA, pagina aperta, Hotspot, avvio) e senza prova scritta.

10. Competenze: WebRTC, WebSocket, PWA su iOS, PKI locale, reti USB tethering, integrazione OBS, audio live (gate, RNNoise), attenzione a UX semplice.

11. Personalizzabile per altri: in teoria si (stessa pagina, un PC). In pratica no: CA da installare, IP e percorsi E:\ fissi, OBS configurato a mano.

12. Settori: streamer, creator, lezioni e riunioni da casa, piccoli studi.

13. Problemi aziendali: chi ha una webcam scadente ma un iPhone buono e non vuole pagare o configurare app. Il mercato ha gia soluzioni mature [ipotesi], quindi l'unico vantaggio e la semplicita e l'audio Scarlett.

14. Lavoro mancante prima di un cliente
- Avvio automatico del server e di OBS al login (serve il suo OK, non l'ho fatto).
- Verifica scritta: un test con data, risoluzione, latenza, durata continua, riavvii.
- Installazione della CA guidata, oppure togliere la CA (es. dominio con certificato vero).
- Sistemare immagine schiacciata e livelli gate.
- Risolvere "pagina da aprire a mano": ricerca (voce #776 propone Shortcut iOS o servizio Windows; non fatta).
- Pulire cartella: spostare backup-obs-31-10 (471 MB) fuori, mettere git e README.
- Test su altri iPhone e iOS.

15. Potenziale commerciale: basso come prodotto [ipotesi] (concorrenza gia matura: Camo, Continuity Camera, iVCam). Medio come pezzo del sistema WhyLive per lui.

16. Assistenza e manutenzione: poca, ma iOS cambia spesso i permessi di camera e PWA; certificati e IP da rinnovare; OBS da aggiornare.

Fonti lette: ISTRUZIONI-SCHEDA.md, memoria progetto-whycam-ibrida-31-10.md, voce #776 (segna.js vedi, sola lettura), server.js, tx.html (inizio e fine), rx.html, package.json, AVVIA-WhyCam.cmd, manifest.json, server.log, visite.log (prime e ultime righe, IP omessi), elenco cartelle. Fonti non accessibili o non cercate: STATO/README (non esistono in WhyCam), copia Mac, backup E:\05, GitHub. Non ho aperto i profili OBS ne i certificati. Non ho fatto girare niente.
Licenze e dipendenze: ws (MIT), selfsigned; progetto senza licenza scritta (ISC di default nel package).
Relazioni: parte di WhyLive (scena OBS WhyCam, Scarlett, catena voce; non rifatta qui). Con CanonA2200Webcam (driver, chdkptp, docs/STATO.md) e le cartelle NIKON (video e foto D3100; c'e "Video 4 con audio iPhone.mp4" e script OBS-Why.ps1) condivide solo lo scopo "camera meglio della webcam": sono tentativi diversi, non codice condiviso [visto solo elenco file].
