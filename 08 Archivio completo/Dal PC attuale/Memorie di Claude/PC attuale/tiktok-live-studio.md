---
name: tiktok-live-studio
description: "TikTok LIVE Studio installato su E: il 06/08/2026 — perché lì, com'è configurato, e il nodo encoder software non risolto"
metadata: 
  node_type: memory
  type: project
  originSessionId: 4cb4a3d3-1058-4e27-b872-57545d5c0fe4
  modified: 2026-08-06T14:15:11.418Z
---

TikTok LIVE Studio v1.12.0 installato il 06/08/2026 in `E:\TikTok LIVE Studio` (non su C:, che ha ~29 GB liberi e la corruzione MFT di [[pc-riparazione-ntfs]] mai riparata). Configurato: layout **verticale** 9:16, 480p/30 FPS, sorgenti webcam + microfono + acquisizione schermo intero. Whyed lo usa per Valorant ma anche per produrre — quindi acquisizione schermo, non "registrazione gioco".

**L'installer ufficiale è solo uno stub da 3,8 MB** che scarica il pacchetto vero, e quel download fallisce (`download full failed: 26`). La soluzione che ha funzionato: leggere l'URL diretto dal log dello stub in `%TEMP%\tiktok_live_studio_downloader-*.log`, scaricare i 748 MB con `Invoke-WebRequest` (MD5 nel log per verificare) e installare in silenzioso con `/S /D=<percorso>`. Se va reinstallato, partire da qui invece che dallo stub.

**Nodo aperto — encoder.** In `%APPDATA%\TikTok LIVE Studio\TTStore\services.json` il campo `videoEncoderList` conteneva solo ByteVC0/ByteVC1, entrambi *Soft codec*: nessun NVENC, benché la GTX 1050 sia sana (driver 582.66, `nvidia-smi` risponde). Se la codifica gira davvero in software, l'i3-3220 si satura in diretta. Da verificare nelle impostazioni avanzate dell'app.

**Il limite vero è la RAM, non la CPU.** Misurato: l'app da sola prende ~2,1 GB e con Valorant aperto restano **640 MB liberi su 8 GB**. La CPU dell'app è solo il 2-5%. Vedi [[pc-hardware-whyed]] e [[pc-prestazioni-valorant]].

Whyed streammava con due schermi e ora ne ha uno: la **Vista mobile** dell'app (icona telefono nella barra in basso) usa il telefono come secondo schermo per chat e anteprima. Non ancora attivata.

Da cancellare quando si vuole: `E:\tiktok_live_studio-v1.12.0.exe`, 748 MB, l'installer ormai inutile.
