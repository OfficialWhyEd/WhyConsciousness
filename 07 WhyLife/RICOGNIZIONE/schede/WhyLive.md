# WhyLive
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: il codice c'e (server.js, bots, platforms.js, salute.js) e parti sono state provate in OBS vero da Claude nelle sessioni di novembre (scritto in STATO.md e nelle memorie), ma nessuna diretta reale e mai partita e oggi nulla e acceso (salute.js lanciata da me il 17/11: 4 KO, OBS, WhyLive e WhyCam spenti). Nessun test automatico nel progetto.

RISPOSTA RAPIDA ai punti di Whyed
- Si puo fare una diretta oggi? [ipotesi, dai documenti] Probabilmente si su Twitch e YouTube, dopo aver aperto OBS con OBS-Why.vbs e aver guardato la salute. Non e mai stata provata una diretta vera con tutto insieme.
- Su quali piattaforme davvero? Twitch: chat e titolo collegati (token in E:\Chiavi), chiave Twitch nel profilo OBS [dichiarato]. YouTube: chiave del canale WhyEd nel multistream, titolo via API, mai provato in onda. TikTok: NON diretto da OBS. La chiave RTMP TikTok cambia a ogni sessione e sta solo in LIVE Studio; il file tiktok-chiave.txt e vuoto. Strada decisa: camera virtuale OBS dentro LIVE Studio, mai provata.
- Cosa e rotto o a meta? Vedi punto 8.

2. Dove sta
- PC: E:\Dev\WhyLive. 169 file fuori da node_modules, circa 9,4 MB (node_modules esclusi), ultimo file modificato 13/11/2026 (server.js, guardia-audio). NON e un repo git (nessun git log). Molte copie .bak e prima-* dentro la cartella al posto della storia.
- GitHub: nessun repo WhyLive o WhyCam in OfficialWhyEd (cercato con gh repo list, solo WhyCremisi, WhyCasino, WhyOcchio, WhyPost, WhyCavalry ecc.).
- Mac: nessuna cartella WhyLive in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti (elenco guardato).
- Backup vecchio Windows E:\05 BACKUP: non presente/non trovato come percorso.
- Stato di avvio: non parte col PC. Si apre dall icona OBS che punta a E:\Dev\WhyLive\OBS-Why.vbs (OBS + WhyCam + WhyLive, li riaccende entro 5 s se muoiono) [dichiarato nelle memorie].
- Cloni di terzi: E:\Dev\obs-web-base (Niek/obs-web, GPLv3, compilato ma poi SPENTO e tolto dall avvio il 02/11) e E:\Dev\social_stream-base (Social Stream Ninja di steveseguin, clonato, mai integrato; la chat unica e di fatto quella scritta da noi in server.js/chat.html).
- Relazione: WhyCam (E:\Dev\WhyCam) e il ponte iPhone via cavo/Wi-Fi (https 8443, rx 8444), progetto a parte; WhyRec (E:\Dev\WhyRec, solo un .cmd "Registra microfono" e una cartella REGISTRAZIONI). Non analizzati.

3. Perche e nato [dichiarato, memoria progetto-whylive-obs-ipad]: voleva OBS open source al posto di TikTok LIVE Studio e controllo da iPad. Nome WhyLive perche WhyChat era gia un chatbot.

4. Problema che risolve: fare dirette e registrazioni da solo, con OBS, senza stare al PC (ADHD, tutto semplice): scene, volumi, chat di tutte le piattaforme in un posto, titolo unico, microfono giusto in automatico, audio che non salta.

5. Funzioni reali [visto nel codice, non fatte girare da me]
- server.js (porta 8460, solo LAN): parla a OBS con obs-websocket v5, pagine /deck (iPad), /chat (overlay), /chatdock (dock in OBS), /sb (soundboard), /bots e /botsdock (dashboard bot). Anteprima della scena a foto, livelli audio, cambio scena, monitor cuffie solo nella scena Switch, microfono Auto (iPhone se senza cavo, Scarlett se col cavo).
- platforms.js: titolo unico dal deck verso YouTube (API, categoria Giochi) e Twitch (Helix). TikTok solo "titolo fisso".
- viewers.js: spettatori per piattaforma (Twitch da IRC pubblico, YouTube dalla pagina, TikTok con tiktok-live-connector).
- salute.js: controllo manuale di WhyCam, WhyLive, OBS, camera virtuale, scena, microfono giusto. Non e automatica ogni minuto (era in lista da fare).
- guardia-audio.js e obs-script/prepara-registrazione.lua: riagganciano "Audio del desktop" e FOCUS dopo l avvio di OBS, muta le catture finestra e app per evitare il clip duro da somma di Traktor (nato dal mix di lavoro perso il 12/11); scrive audio-stato.json, il deck mostra una pillola "AUDIO NON ARRIVA".
- guardia-obs.js, vcam-vert.js (camera virtuale verticale), layout.js, aggiungi.js, fixchat.js (script di sistemazione scene).
- bots\engine.js (306 righe): bot spettatori con direttore Gemini e Groq veloce, 6 personalita (nebbia, pixelrush, ziofede, luna, tryh4rd, kiko), cartelle in stile OpenClaw (SOUL, IDENTITY, MEMORY, DREAMS, HEARTBEAT), filtro errori, pause umane. bots\twitch-send.js (86 righe): account Twitch veri per i bot con rinnovo token. bots\state.json: enabled=false, tutti spenti. Le cartelle agenti sono quasi vuote (MEMORY.md 47 byte, DREAMS 40 byte, tutte create il 07/11).
- Soundboard: la pagina /sb c'e, ma la cartella sounds e VUOTA (0 file).

6. Componenti e tecnologie: Node.js (CommonJS), ws, tiktok-live-connector 2.5, youtube-chat 2.2, obs-websocket v5, OBS 32 con plugin obs-multi-rtmp 0.7.4.5 e Vertical Canvas 1.6.7 (in C:\ProgramData\obs-studio\plugins), Lua per OBS, Gemini e Groq (chiavi in E:\Chiavi, anche whisper-large-v3-turbo), ffmpeg (di screenpipe), Twitch Helix, YouTube Data API v3, Focusrite Scarlett, WhyCam.

7. Test e risultati
- Nessuna suite di test nel progetto. Nessun report con numeri in file. [dichiarato in STATO.md]: stress test OBS 10/11 con 1 frame perso su 20.578; cavo e Wi-Fi provati nei due versi (2-4 s); registrazione 12/11 provata con audio (-7 dB); prova 30 s con musica picco -1,7 e flat 0 il 13/11. Provati da Claude, non da me.
- Da me, 17/11: salute.js con timeout 60 s, 4 KO perche tutto spento. guardia-audio.log (645 KB, ultima riga 15/11 04:44) mostra "GUASTO Audio del desktop" e riagganci ripetuti: [visto] il guasto torna.
- audio-stato.json (17/11 12:53): ok=false, guasto "Audio del desktop", obs=false.

8. Cosa funziona / cosa no
Dichiarato funzionante (da memorie e STATO.md): scene sistemate e backup, chat unica Twitch/YouTube, avvio unico con watchdog, deck su iPad (layout, scheda Audio, selettore mic), cambio automatico cavo/Wi-Fi, titolo unico verso Twitch e YouTube (provato da codice il 10/11), chiave YouTube nel multistream, guardia audio.
Rotto o a meta:
- Nessuna diretta reale mai fatta con il multistream (YouTube mai provato in onda).
- TikTok: nessuna chiave in file, passa da LIVE Studio con camera virtuale (non provato); titolo da impostare a mano.
- Anteprima su iPad vero non ancora vista da Whyed (a fine novembre risulta ancora aperta nei piani). Cinque, sei diverse decisioni (Blade, obs-web, deck nostro) sono finite con "WhyLive resta la base".
- Perdita di memoria di WhyLive (10 GB e 16.000 socket del 02/11): causa NON trovata, tamponata con limite node 700 MB e riavvio automatico.
- Alert (follower, sub) esistono in OBS (StreamElements, Twitch) ma mai provati davvero. Widget StreamElements orfano.
- Layout scene "a caso" in parte sistemato (chat), supporto iPhone e soffitto da fare (fisico).
- Bot: scritti, non collaudati (B10 da fare), tutti spenti. Mancano gli account Twitch dei bot e la registrazione app Twitch (2FA); YouTube per i bot da fare; la memoria dei bot e quasi vuota. Pool chiavi: 1 Gemini e 1 Groq invece di 25+10 pianificate. Una chiave Gemini fu mostrata per errore il 10/11 ("da ruotare").
- Audio: il mix di lavoro del 12/11 (3 mix) e andato perso per clip duro; ora ci sono i fix ma "Audio del desktop" risulta ancora in guasto nei log del 15/11.
- Disco E: quasi pieno (7,9 GB liberi il 13/11, circa 3 ore di registrazione) [dichiarato].
- TikTok chat: @_whyed_ in config, si collega da sola quando parte la live (non provato).
- salute.js non automatica; WhyScreen (video con inserti) e catena voce con ducking non fatte.
- Stato del piano: l ultimo aggiornamento sono le note del 13/11; il piano COMPLETO dice "ora siamo sui BOT", ma STATO mostra lavoro piu recente sull audio.

9. Maturita: 3/5. Infrastruttura (OBS controllato, avvio unico, guardie audio) solida e curata dopo molti incidenti; la prova finale, una diretta vera su piu piattaforme, manca, e i bot sono solo codice.

10. Competenze che dimostra: integrazione con obs-websocket, Node, gestione di processi e watchdog, API Twitch/YouTube con OAuth, scripting Lua in OBS, diagnosi audio (clip duro, fase, copie) con misure, agenti LLM con personalita e fallback tra chiavi, attenzione ai casi sporchi (riavvii, cavo).

11. Personalizzabile per altri: parzialmente. Percorsi, nomi scena e dispositivi (FOCUS, Scarlett, WhyCam iPhone, "Dispositivo di cattura video 2") sono suoi e cablati nel codice. Serve un config per scene, canali, chiavi. [ipotesi]

12. Settori: streamer e creator, piccoli studi di registrazione, formazione online, eventi dal vivo, podcast video. [ipotesi]

13. Problemi aziendali: dirette multipiattaforma gestibili da una persona sola, chat unificata, titolo coerente, audio che non salta, monitoraggio dello stato. [ipotesi]

14. Lavoro mancante prima di un cliente
- Fare UNA diretta di prova privata (YouTube non in elenco) con OK di Whyed e annotare i numeri.
- Provare TikTok via LIVE Studio con camera virtuale.
- Mettere il progetto in git, togliere le copie .bak, repo privato senza chiavi.
- Trovare la perdita di memoria e metterci un test.
- Alert reali, anteprima su iPad vero, soundboard con suoni.
- Bot: account, collaudo B10, memoria; regole delle piattaforme sui bot (meglio dichiarati). Scartato dal piano il gonfiare spettatori.
- Config separata dai percorsi personali; salute automatica; ruotare la chiave Gemini esposta; liberare spazio sul disco E:.

15. Potenziale commerciale: medio come servizio su misura per creator [ipotesi]; i bot spettatori hanno rischio sulle regole delle piattaforme. Nessun prezzo.

16. Assistenza e manutenzione possibili: aggiornare plugin OBS e libreria TikTok (si rompe spesso, gia patchata il 10/11), rinnovo token Twitch/YouTube, controllo salute e audio prima di ogni live, backup scene, monitoraggio disco e memoria.

Fonti lette: ISTRUZIONI-SCHEDA.md; scheda WhyMail.md; agente whylive.md; PIANO-WHYLIVE-01-11.md (prime 100 righe); PIANO-WHYLIVE-COMPLETO.md (circa 200 righe); memorie progetto-whylive-obs-ipad, progetto-whybot-live-gemini-groq, progetto-chiavi-stream-01-11, feedback-catena-voce-live-ducking, feedback-obs-riavvio-audio-traktor-12-11 (prime 60 righe ciascuna); STATO.md righe 455-480; E:\Dev\WhyLive: elenco cartella, config.json (senza segreti), titolo.txt, audio-stato.json, package.json, salute.js, platforms.js, prime 60 righe di server.js, viewers.js (prime righe), bots\state.json (inizio), elenco bots\agenti e web, coda del guardia-audio.log; elenchi di E:\Chiavi (solo nomi), Mac, E:\Dev; gh repo list; salute.js lanciata (timeout 60 s, nessun server avviato).
Fonti non accessibili o non lette: engine.js e twitch-send.js per intero, deck.html, chat.html, bots.html, guardia-audio.js, obs-script .lua, RICERCA-BOT-WHYLIVE-07-11.md (esiste, non aperta), memorie WhyCam e WhyScreen, cartelle obs-web-base e social_stream-base oltre l elenco, E:\05 BACKUP, contenuto di E:\Chiavi (volutamente), config OBS reale (non toccata).
Licenze e dipendenze: licenza del progetto non indicata. Dipendenze: ws, tiktok-live-connector, youtube-chat. obs-web-base e GPLv3 (dichiarato). social_stream-base: licenza non letta. Contiene riferimenti a credenziali in E:\Chiavi (token Twitch/YouTube, client Google, chiavi stream) e il canale/@ pubblici nel config; nessun valore copiato qui.
Relazioni: WhyCam (iPhone via cavo/Wi-Fi, microfono), WhyRec, WhyLocalLM e WhyConsciousness (da riusare per i bot, non ancora fatto), Mixy (catena voce, recupero mix), WhyMotion e WhyScreen (video registrati, non fatto), WhyOffice (chiave Groq).
