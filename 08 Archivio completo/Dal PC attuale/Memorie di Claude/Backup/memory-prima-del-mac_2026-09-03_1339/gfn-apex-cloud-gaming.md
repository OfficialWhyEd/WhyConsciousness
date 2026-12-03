---
name: gfn-apex-cloud-gaming
description: "GeForce NOW su questo PC — il collo di bottiglia misurato è la CPU nel compositing del client, non rete né GPU"
metadata: 
  node_type: memory
  type: project
  originSessionId: 9242dbac-f6b2-47d3-b2ba-f82fdeede205
  modified: 2026-08-10T04:13:02.209Z
---

GeForce NOW installato il 10/08/2026 per giocare ad Apex Legends. Apex su GFN passa dall'**EA app**, non da Steam: nelle Impostazioni → Connessioni **non esiste** una voce EA (solo Ubisoft, Battle.net, Epic, Gaijin, Steam, Xbox). Il login EA si fa dentro la sessione di streaming, al primo avvio.

**Diagnosi dell'input delay (misurata dai log `geronimo.log`), 10/08/2026:**

- Rete verso il server GFN: **Avg RTD 41-42 ms**, packet loss 0,00%, frame drop 0,00%, BW-score 93-98. La rete **non** è il problema (il ping a Cloudflare, 95 ms, è fuorviante: il datacenter NVIDIA è molto più vicino).
- GPU locale GTX 1050: **VideoDecode 11%, 3D 2%, VRAM 218/1962 MB**. Quasi a riposo, NVDEC funziona. Il punteggio `SA GPU: 0.64` è un voto sulla *classe* della scheda, non sul carico — non va letto come saturazione.
- **Collo di bottiglia reale: la CPU.** Il processo client (Chromium/CEF) gira con ~169 thread su un **i3-3220 a 2 core**; 2.779 s di CPU accumulati in una sessione. Il ritardo nasce nel compositing/presentazione del frame, non nel decode.
- Sintomi risultanti: frame delivery time 33-54 ms, frame arrival jitter 17-32 ms. Peggiora nelle rotazioni di visuale perché i frame crescono (43.000 → 66.500 byte) proprio quando la CPU è più carica.
- Monitor Samsung S24B350 a **60 Hz**: tetto fisico aggiuntivo di ~16 ms. A 1920×1080 accetta **solo 50/59/60 Hz** — i 75 Hz esistono unicamente a risoluzioni 4:3/5:4 (1280×1024 e inferiori), quindi inutilizzabili. Il `MaxRefreshRate: 75` di `Win32_VideoController` è fuorviante, non riguarda il 1080p.
- Alla scrivania c'era anche una **TV LG** collegata in duplica (scollegata il 10/08/2026): teneva il compositing allineato al display più lento.
- Causa più probabile del ritardo residuo: **client GFN in finestra 1335×889** invece che a schermo intero → stream 1080p riscalato (immagine molle) + 2-3 frame di ritardo dal compositor DWM, che combaciano con i 33-54 ms misurati.

**Cosa aiuta:** risoluzione a 1280×720 (meno pixel da comporre = meno CPU), bitrate manuale ~20 Mbps invece dell'automatico che oscilla 20-34, VSync off, overlay Rich Presence Discord off, priorità alta al processo. Script pronto in `C:/Users/[utente]\Desktop\Gioca su GeForce NOW.bat`.

**Misura dal vivo durante una partita vera (10/08/2026, dopo gli interventi) — questi sono i numeri buoni:**

| | Prima | Dopo |
|---|---|---|
| Perdite di focus (`hasFocus: 0`) | 116 in una sessione | **0** |
| Frame time | 32 ms (30 fps) | 16 ms (60 fps) |
| Consegna frame (fdt) | 33-54 ms | 23-32 ms |
| Jitter (faj) | 17-32 ms | 9-16 ms |
| Latenza rete (rtd) | 42 ms | 37 ms |
| CPU | — | 23% totale, GFN al 9% |

La causa vera era la **perdita di focus ripetuta della finestra di gioco**: a ogni perdita Windows declassa il processo, GFN dimezza il frame rate a 30 fps e sgancia il mouse — da cui il movimento a scatti nelle rotazioni. Risolta chiudendo le app in background. Whyed ha confermato che ora va molto meglio.

**Pavimento fisiologico residuo: ~70-80 ms** (37 di rete + ~28 di consegna/decodifica + monitor 60 Hz). Non è riducibile con le impostazioni: non cercare altri guasti sotto questa soglia.

**Lezione di metodo:** su questo problema ho dato tre diagnosi sbagliate di fila (rete, GPU, CPU) interpretando i log invece di misurare durante il gioco vero. Le misure prese col client fermo sul menu **non valgono**: il client a riposo sta al 3% di CPU e la sua finestra è un 1335×889 che non c'entra con lo streaming, che gira già in `fullscreen: 1`. Misurare sempre dal vivo, in partita.

**Upgrade che risolverebbe davvero:** socket LGA1155, quindi un i5-3470 o i7-3770 usato (~20-40 €) porta da 2 a 4 core. È l'intervento con il miglior rapporto costo/beneficio su questo PC — vale anche per [[pc-prestazioni-valorant]] e [[pc-hardware-whyed]].
