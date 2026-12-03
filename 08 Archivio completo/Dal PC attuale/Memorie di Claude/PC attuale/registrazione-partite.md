---
name: registrazione-partite
description: "Sistema di registrazione e analisi partite Valorant in E:\\Partite (06/08/2026): perché OBS non funziona su questo PC e qual è la catena che funziona"
metadata: 
  node_type: memory
  type: project
  originSessionId: ef58543c-77d0-4ec9-8d50-70f4dde8f67e
  modified: 2026-08-06T15:56:30.394Z
---

Sistema costruito il 06/08/2026 in `E:\Partite` per registrare le partite di Valorant e analizzarle dopo (dove sbaglia, dove ci sono i cali, che tasti premeva). Vedi [[pc-hardware-whyed]] e [[pc-prestazioni-valorant]].

## Come si usa
`gamerec.exe` è un guardiano residente (~10 MB RAM, CPU ~0): **F8 avvia, F8 ferma**, due beep acuti all'avvio e due gravi allo stop. Ogni registrazione va in `E:\Partite\sessioni\<data_ora>\` con `video.mp4`, `tasti.csv`, `prestazioni.csv`.
Poi: `dati-partita.ps1` (**solo mentre il client Riot è ancora aperto**) e `analizza.ps1` (senza argomenti prende l'ultima sessione).

## ⚠️ OBS su questo PC NON funziona per la cattura — non riprovarci
Registra **schermo nero** sia con Cattura schermo sia con Cattura finestra, in DXGI e in WGC. Nel log: `display: (0x0)`, `id:` vuoto — OBS non risolve il monitor, nemmeno passandogli il device path corretto letto dal registro (`\\?\DISPLAY#SAM08DA#5&29c8bfbc&2&UID4353#{e6f07b5f-...}`). Il monitor era stato ricollegato a un'altra porta (`&1&` → `&2&`) e la vecchia scene collection aveva ancora l'ID vecchio, ma **correggerlo non è bastato**. OBS *vede* l'uscita a livello DXGI (`output 0: attached=true`), quindi il problema è solo nella sorgente di cattura. Ore perse qui.
La **Cattura gioco** è esclusa a prescindere: Vanguard blocca l'hook (`could not open process: (null)`) a meno di eseguire OBS come amministratore.

## La catena che funziona (e costa quasi nulla)
`ffmpeg 7.1.1` in `E:\Partite\ffmpeg71\`, con i frame passati **direttamente** dal filtro all'encoder:
```
-init_hw_device d3d11va -filter_complex ddagrab=output_idx=0:framerate=30 -c:v h264_nvenc ...
```
Misurato: **8% di un core** (~4-5% della CPU totale), 137 MB di RAM, VRAM 1269/2048 MiB.

Tre trappole da evitare:
1. **L'ffmpeg 8.1.2 di `E:\AcapellaLab\bin` non può usare NVENC**: pretende l'API NVENC 13.1, il driver 582.66 espone la 13.0 (`The minimum required Nvidia driver for nvenc is 610.00`). Per questo serve il 7.1.1 a parte. La cattura `ddagrab` invece funziona anche con l'8.1.2.
2. **Mai mettere `hwdownload` nella catena**: far passare i frame dalla RAM costa **92% di un core** invece dell'8%. Su questa CPU è la differenza fra funzionare e no.
3. `hwmap=derive_device=cuda` **non funziona** (`Failed to created derived device context: -40`): ffmpeg non implementa il ponte D3D11→CUDA. Non serve comunque — nvenc digerisce i frame D3D11 così come sono.
4. L'ffmpeg di `YouTube Playlist Downloader` va in access violation con ddagrab.

Fermare ffmpeg con `Kill()` **tronca il video**: va chiuso scrivendo `q` sul suo standard input. Il file è comunque MP4 frammentato (`+frag_keyframe+empty_moov`) come rete di sicurezza.

## ⚠️ I tasti premuti NON sono registrabili in partita (verificato 06/08/2026)
Vanguard blocca sia l'input sintetico sia la **lettura** dello stato tastiera/mouse mentre si è dentro una partita. Misurato in gioco: `GetAsyncKeyState` su W/A/S/D/mouse/Shift/Spazio per 8 secondi consecutivi → **zero rilevazioni**, mentre nello stesso processo `GetSystemTimes` e `GlobalMemoryStatusEx` continuavano a funzionare (quindi il logger girava, era proprio l'input a essere schermato). Nei test **fuori partita, nel menu, funzionava** — è per questo che sembrava a posto.
Conseguenze: niente overlay dei tasti, niente statistica "spari in movimento", e **F8 del guardiano non funziona in partita** (per questo la registrazione va avviata prima di entrare, o direttamente via ffmpeg). Non insistere con Raw Input o hook a basso livello: è esattamente ciò che l'anticheat è fatto per bloccare, e rischierebbe il ban.
Resta valido tutto il resto: video, CPU/RAM, cali di frame, kill/morti dai dati Riot, fotogrammi dei momenti chiave.

## Prima partita vera registrata (06/08/2026, 12 min, 415 MB)
Funzionato: video (ddagrab+NVENC, nessun problema), CPU/RAM. Misurato in partita: **CPU sopra il 95% per il 17% del tempo**, media 67,7%, RAM libera minima 1422 MB — il lag che Whyed lamentava è confermato dai numeri.

Tre cose da correggere prima della prossima:
1. **Whyed tiene attivo l'overlay FPS di Valorant** (in alto a sinistra: `Fps client: NN`, perdita pacchetti, errore colpi, più il grafico in alto a destra). Gli FPS veri sono quindi **scritti dentro il video**: leggerli da lì con OCR sul riquadro, invece di stimarli con `mpdecimate`.
2. **`mpdecimate` su immagine scalata a 320x180 dà falsi positivi al 100%**: le soglie `hi=576:lo=256` sono tarate per la risoluzione piena. Inutilizzabile così — vedi punto 1, non serve più.
3. **La match history restituisce la partita sbagliata se quella appena giocata è stata abbandonata o non è ancora chiusa**: ha dato una partita di un'ora prima e tutti gli eventi sono caduti fuori dal video. Controllare sempre che `gameStartMillis` cada dentro la finestra della registrazione prima di usarne i dati.

Serve `X-Riot-ClientVersion` (dal log del gioco, `release-13.02-shipping-10-5229475`) o la match-history risponde **400**.

## Cosa manca
- **Nessun audio.** ffmpeg da solo non ha un loopback di sistema: servirebbe dirottare l'uscita sul VB-Audio CABLE installato, e mentre gioca resterebbe senza suono. OBS lo faceva senza problemi, ma OBS non cattura.
- L'allineamento kill↔video dipende da `dati-partita.ps1`, che legge la cronologia dal client Riot locale (lockfile + entitlements, `pd.<shard>.a.pvp.net/match-details`). Dà `timeSinceGameStartMillis` per ogni kill: è ciò che rende i marker precisi invece che stimati dai tasti. **Va lanciato prima di chiudere il gioco.**
- `analizza.ps1` non ricodifica mai (su un i3-3220 sarebbero ore): mette i tasti come traccia sottotitoli ASS incorporata e i momenti chiave come capitoli, con `-c copy`.
