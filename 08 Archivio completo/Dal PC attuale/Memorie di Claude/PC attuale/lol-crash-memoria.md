---
name: lol-crash-memoria
description: "League of Legends non si apre / cade a metà: non è l'installazione, è la RAM — l'ecosistema Riot da solo prende ~2,1 GB degli 8 GB totali"
metadata: 
  node_type: memory
  type: project
  originSessionId: c4f9d417-e15f-4add-b37b-95958b14812c
  modified: 2026-08-17T19:31:47.178Z
---

**17/08/2026, ore 21:30.** Whyed: *"voglio capire perché cazzo non si apre league of legends ma hai fatto qualcosa tu"*. Risposta verificata: **no, l'installazione è integra** — è il patcher stesso a dirlo nel log (`Verification completed ... 466 existing files`, `Patcher Install is up to date`). Il gioco sta in `E:\Riot Games\League of Legends`, patch **16.16** installata oggi alle 20:47-20:57.

**La causa vera è l'esaurimento di memoria.** Nel registro eventi di Windows non c'è **nessun** evento 1000 (crash con modulo/DLL colpevole). Ci sono invece tre eventi **1001 `RADAR_PRE_LEAK_64`**, che è Windows che segnala un processo che sta divorando RAM:

| ora | processo segnalato |
|---|---|
| 20:49 | `RiotClientServices.exe` 136.0.3.4787 |
| 21:09 | `LeagueClient.exe` 16.16.807.2339 |
| 21:29 | `League of Legends.exe` 16.16.804.9184 |

Misura dei consumi con la partita in corso (8 GB totali, 3,5 liberi): **il solo ecosistema Riot ≈ 2,1 GB** — `Riot Client` 663 MB in **6 processi**, `RiotClientServices` 423, `League of Legends` 548, `vgc` (Vanguard) 260, `LeagueClientUxRender` 211 in 6 processi. Accanto: Discord 457 MB in 6 processi, `svchost` 614.

**How to apply:** quando dice che un gioco Riot "non si apre", non partire dai file — guardare `Get-WinEvent` Application id 1001 e i consumi di RAM. Il sintomo è che il client parte, entra in partita e **cade al caricamento**, poi al riavvio si riconnette alla stessa partita (stesso IP server). Rimedio pratico: chiudere Discord e il browser *prima* di aprire League, e non lasciare il Riot Client in background. Il pagefile sta su `E:` (16 GB allocati, 2,4 usati) e va bene così.

Contesto: la RAM è il vero secondo collo di bottiglia dopo la CPU — vedi [[pc-hardware-whyed]] (i3-3220, 8 GB, 2 slot) e [[pc-prestazioni-valorant]]. Nota di spazio: **C: ora ha 125,5 GB liberi** (a fine luglio ne aveva 25,6), E: 94,4 GB — [[pc-piano-riordino]] è da aggiornare su questo punto.
