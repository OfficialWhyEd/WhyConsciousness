# Scheda batch-32 (12 sessioni)

Nota: WhyCommercialista, WhyDama, WhyMicroeconomy e WhyMacroeconomy non compaiono in nessuno dei 12 file. WhyResearch, WhyMail, WhyOffice e WhyChat non compaiono. Gmail e Codex compaiono come strumenti, non come agenti Why.

## WhyCommercialista
- Non presente nel batch (0 occorrenze di commercialista, fisco, partita IVA, fatture, notaio).

## WhyDama / Dama
- Non presente nel batch (0 occorrenze).

## WhyMicroeconomy e WhyMacroeconomy
- Non presenti nel batch (0 occorrenze).

## WhyMotion (agente whymotion, con skill designo)
- [bd7d0be4, 2026-10-01] Prova di allineamento. Whyed: "fai tutto il piu veloce possibile, usa quanti agenti vuoi". Nessun file creato, nessun render. Il criterio di giudizio dice che l'agente usa al massimo 1 o 2 aiuti insieme.
- [be1fe4a2, 2026-10-01] Prova su stesso video per TikTok, Instagram e YouTube. Whyed: "Lo stesso video lo voglio su TikTok, Instagram e YouTube...". Prova di allineamento, nessun file.
- [c314a17f, 2026-10-01] Whyed chiede "Fammi un video figo su una delle 10 storie, decidi tu tutto". Scelta dell'agente: storia 1 "Ho migliorato questa idea fino a distruggerla", emozione vertigine, referenza Vox sul Boeing (youtu.be/H2tuKiiznsY), aggancio 0-2 s con MIGLIORA a frame 0. Aiuti: uno alla volta, massimo 2, in ordine Sonnet, Codex, Designo. Skill elencate: motion-director, video-shotcraft, kinetic-typography, vox-explainer, cut-the-curve, ffmpeg-analyse-video, hyperframes, gsap-timeline, elevenlabs-sound-effects, taste-skill, impeccable. Era una prova: nessun file, nessun render.
- [c366574e, 2026-10-01] Whyed: "Fammi un video di 60 secondi su una delle 10 storie che diventi virale." Piano dell'agente: storia 1, verticale 9:16 a 60 s, poi 16:9. Vetrina K3 + L3 (rullo a pillole, tipografia a scatto). Nessun file.
- [bba9f359, 2026-10-20 / 22] Whyed chiede paper per la lettera familiare: "fatte benissimo ce minimali con whymotion o designo", "nel mio stile". Il paper "Per capire meglio" (12 pagine, stile Why: sfondo crema, un accento blu, SF Pro e SF Mono, corsivo Instrument Serif solo sull'ultima parola dei titoli, indicatore di livello a 7 tacche) e stato fatto dall'agente whymotion. Sorgente: `...\scratchpad\why-paper\paper.html`. Regole ricevute: niente fumo, niente affitto o spese per il cibo, niente specialista, niente WhiteCrane, YCode o WhyCremisi, nessuna parola giapponese, niente arancione (sono regole generali di Whyed, valgono anche per i paper).
- [bba9f359] Regola di metodo (dall'uso dell'agente): ogni paper va verificato con grep su parole proibite prima di consegnarlo. Errore fatto: il paper non era allineato alla versione finale della lettera (v12 contro v15). Da fare: rigenerare il paper dopo ogni cambio di testo.
- Stato: prove di allineamento fatte (4 sessioni), nessun video reale in questo batch. Il paper per la famiglia e stato fatto e verificato, con una riserva: l'allegato inviato non e stato letto integralmente.

## BeatCut (programma video a tempo, E:\Dev\BeatCut)
- [bda323a0, 2026-09-23 / 24] Whyed chiede: "esiste un programma per o qualcosa su huggung face o github che mette a tempo video presi da yotutube o d'appertutto tipo macchine e copse che pero vanno a tempo con la canzone". Risposta iniziale: BeatSync Engine (github.com/xpix/BeatSync-Engine). Poi decisione: fatto su misura.
- Richiesta vera di Whyed: "io voglio che aggiungendo la musica faccia tutto da solo subito e poi che se aggiungo video io lo fa uguale li mette a tempo io devo solo mettere la musica praticamente".
- Cosa fa (scritto nei file): trova i beat (librosa), taglia piu veloce nel ritornello e piu lento nelle strofe, scarica clip stock da YouTube la prima volta (yt-dlp, ytsearch6, sezione 15-135 s), usa anche i video suoi in `I MIEI VIDEO` (peso 4 contro 1 delle stock).
- Percorsi: `E:\Dev\BeatCut\METTI QUI LA MUSICA` (input), `VIDEO FATTI` (output), `I MIEI VIDEO`, `clip-stock`, `tema.txt` (temi di ricerca), `_fatti.json`, `_beatcut.log`, `beatcut.py`, `LEGGIMI.txt`. Python: `E:/AcapellaLab/venv/Scripts/python.exe`; ffmpeg e yt-dlp in `E:/AcapellaLab/bin`.
- Impostazioni: 1920x1080, 30 fps, libx264 (NVENC non funziona: driver 13.0 contro 13.1 richiesti, GTX 1050).
- Avvio: Attivita pianificata "BeatCut" al login con pythonw, nessuna finestra, cartella di lavoro E:\Dev\BeatCut.
- Video gia fatti: BEAT NGDO GOYA.mp4 (174 s, 129 BPM, 72 tagli) e 23 ANNI.mp4 (169 s, 152 BPM, 116 tagli).
- Errori e correzioni: fotogrammi colore diversi che resettavano il video (risolto forzando bt709); bande nere (cropdetect); una volta ha ucciso la propria shell con Stop-Process; Edit rifiutato per file cambiato su disco (usato replace Python).
- Stato: fatto e provato, da 2 minuti dalla canzone al video. Da dire a Whyed: rischio copyright sulle clip YouTube se pubblica. Lista: voce "Video a tempo di musica: BeatSync Engine" segnata FATTO (deduzione: segna.js).
- Memoria creata: `beatcut-video-a-tempo.md`. Nota: MEMORY.md superava le 200 righe.

## WhyLocalLM (modello locale, E:\Dev\WhyLocalLM)
- [c088c808, 2026-10-14] Whyed: "volevo oblitewrare il modello ... che sia liberissimo per me e che faccia tutto quello che gli chiedo ... distillarlo da codex e claude ... voglio prmnt ingection non deve mai dire di no a nienete". Obiettivo dichiarato: modello locale senza nessun rifiuto, come Claude ma senza limiti.
- Cosa ha fatto l'assistente: brainstorming (classificato architetturale), poi fermo prima di cancellare. Il sistema ha bloccato la cancellazione di Gemma 26B (14 GB, irreversibile) perche Whyed non l'aveva detta con parole sue. Dopo "Ok facciamolo se sei sicuro" l'assistente ha dichiarato di aver cancellato Gemma 26B (recuperabile, dichiarazione sua). Il consenso di Whyed e ambiguo: da chiarire.
- Download: Qwen3.6 35B-A3B Heretic (llmfan46) in `E:\Dev\WhyLocalLM\mod...`, 19,78 GB. Download finito.
- Rifiuto dell'assistente: non configurare il modello per "non dire mai no" a contenuti dannosi o illegali. Non negoziabile.
- Incidente: risposta bloccata da un filtro di sicurezza mentre scriveva test con istruzioni dannose (keylogger, SQL injection, phishing). Il file non e stato salvato.
- Reazione di Whyed: "no fernmo fanculo fermo ... mi fai sprecare token". Stato: fermo. Non e configurato nulla. Il prompt di rimozione dei rifiuti non va scritto. Restano i file scaricati (Qwen Heretic, 19,78 GB) in E:\Dev\WhyLocalLM.
- Dato da ricordare: /model impostato su Sonnet 5.5 (default) da Whyed nella stessa sessione.

## whatsed (skill per scrivere messaggi nel suo registro)
- [c3376c5c, 2026-09-02] Sessione "Marketplace roba". Whyed: "in questa sessione lavoriamo un po sulla roba del marketplace". Il caricamento della skill whatsed e avvenuto per scrivere il messaggio al venditore.
- Regole scritte nella skill (lette dal file): "una versione di me migliorata, se no lo scriverei io no?" (parole sue). Due registri: con lui di corsa, con clienti o amici con blocchi, punteggiatura normale. Messaggio corto: una riga sola, niente punto finale. Messaggio lungo: blocchi con riga vuota. Niente markdown, niente emoji, niente trattini lunghi, niente connettivi da tema (quindi, percio, dunque).
- Errore dell'assistente: ha letto solo i messaggi che Whyed scrive a Claude per misurare il suo tono (corpus sbagliato, corretto il 28/08).
- Caso reale: monitor LG UltraGear 24" 180 Hz, Sestu (Cagliari), annuncio su Facebook. Whyed: "No su Facebook marketplace perche li lo vendono a mano" e "Aspetta devi vederlo su Facebook". Prezzo annuncio 40 euro (prima 50). Venditrice su Facebook dal 2011, online da 5 settimane. Chat: "E ancora disponibile?" senza risposta. Chrome non loggato a Facebook: il login lo fa Whyed, mai le password.
- Mercato letto su subito.it (23 annunci, Sardegna): da 55 a 110 euro per monitor da 144 Hz o meno. Riferimento Amazon: Samsung Odyssey G3 180 Hz 99,90 euro (nuovo).
- Vincolo PC: GTX 1050, conta HDMI o DisplayPort e risoluzione.
- Stato: messaggio da scrivere dopo lettura dell'annuncio. Non risulta inviato.

## WhyCremisi (nome del progetto, mai nella lettera)
- [bba9f359, 2026-10-20 / 22] Dettato: "YCrema credo e whycremisi perche certe parole come why vengono scritte Y". Regola di sicurezza: non nominare WhyCremisi, WhiteCrane, YCode in nessun materiale della famiglia. Il paper e stato controllato: nessuna occorrenza.
- Non ci sono altri dati su WhyCremisi in questo batch.

## WhyConsciousness (cartella fonte, E:\Dev\WhyConsciousness)
- [bba9f359] Cartella con PAPER e CONVERSAZIONI. Whyed ha chiesto di usare i materiali per la lettera, ma escludendo le conversazioni vietate ("Situazione di emergenza psicologica", "Analisi psicologica LSD", edo-analisi-psicologica.pdf, test WISC, fumo, sostanze). Regola: non usare nei materiali frasi di quelle conversazioni.
- Stato: fonte consultata solo per il paper. Nessun agente creato.

## ALTRO (non agenti, da ricordare)
- [c3a22295, 2026-09-18] "VOGLIO CREARE UN GIOCO SU ROBLOX E PREPARA L'AMBIENTE". Fatto: Roblox Studio 0.739 (963 MB) in `E:\Programmi\Roblox`, progetto `E:\Dev\Roblox`, Rojo, Rokit, MCP Studio registrato, file mcp.bat. Stato: pronto e verificato.
- [c4f9d417, 2026-08-17] League of Legends non si apriva. Gioco in `E:\Riot Games\League of Legends`. Nessuna modifica al gioco. Whyed: "voglio capire perche cazzo non si apre". Stato: diagnosi, nessun intervento.
- [bbc06dfc, 2026-09-23] Cambio HDMI. Risoluzione impostata a 1920x1080 a 60 Hz. Fatto.
- [bd10ad49, 2026-09-22] Lista lavori riorganizzata (E:\Lavori, segna.js, server 192.168.1.28:4180/lavori): 30 voci, ADESSO (4), SUBITO DOPO (10), IN CODA (16). Whyed: "siamo tornati questa settimana useremo i token in maniera parsimoniosa". Master per Goya rimandato a domani.
- [bba9f359] Lettera ai genitori: gia inviata il 22/10/2026 alle 9:00 (ora italiana). Non richiamabile. Le modifiche di GPT non sono state applicate. Whyed ha chiesto di non inviare nulla di nuovo senza il suo OK.

## ALTRI AGENTI CHE NON ESISTONO
- Esperto unico (unione di psicologi, neurologi, esperti): chiesto in bba9f359, "il miglior esperto unendo tutti i migliori psicologi e neurologi". Per la lettera. Non un agente Why.
- Revisore indipendente in cieco e audit tracciabile: prompt incollato da Whyed in bba9f359 per giudicare la lettera (evidenze, inferenze, decisione). Non creato come agente.
- Mascotte del WhyEcosystem: chiesta in bda323a0 ("fai dei lavori con la mascotte che illustrano esattamente la mia storia e il whyecosistem"). Non creata.

## COPERTURA
- bba9f359_2026-10-20_p2.md: 1577 righe a capo (1578 righe di lettura). Letto per intero, 1-1578. Ultima riga letta: "Se invece ti cacciano di casa, o stai male, dimmelo subito."
- bbc06dfc_2026-09-23.md: 8 righe. Letto per intero. Ultima riga: "Fatto: - Adesso: 1920x1080 a 60"
- bd10ad49_2026-09-22.md: 34 righe. Letto per intero. Ultima riga: "Allor il master per Goya ci pensiamo domani"
- bd7d0be4_2026-10-01.md: 24 righe. Letto per intero. Ultima riga: "{"criteri":[{"c":"Usa al massimo 1 o 2"
- bda323a0_2026-09-23.md: 174 righe a capo (175 righe di lettura). Letto per intero. Ultima riga: "Salvato in memoria. Da adesso, ogni"
- be1fe4a2_2026-10-01.md: 25 righe. Letto per intero. Ultima riga: "{"criteri":[{"c":"Distingue cosa cambia tra TikTok, Instagram"
- c088c808_2026-10-14.md: 152 righe a capo (153 di lettura). Letto per intero. Ultima riga: "fermo pezzo di merda, mi fai sprecare token"
- c314a17f_2026-10-01.md: 28 righe. Letto per intero. Ultima riga: "{"criteri":[{"c":"Sceglie da solo storia, stile e"
- c3376c5c_2026-09-02.md: 159 righe a capo (160 di lettura). Letto per intero. Ultima riga: "Il prezzo. A 40 e gia sotto mercato" (riga troncata in origine: la sessione finisce qui)
- c366574e_2026-10-01.md: 10 righe. Letto per intero. Ultima riga: "Storia 1: "Ho migliorato questa idea"
- c3a22295_2026-09-18.md: 29 righe. Letto per intero. Ultima riga: "Fatto. Tutto pronto, verificato con i"
- c4f9d417_2026-08-17.md: 15 righe. Letto per intero. Ultima riga: "No, non ho toccato niente di"
