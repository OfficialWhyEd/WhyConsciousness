---
name: discord-mai-chiudere
description: LEGGERE PRIMA DI CHIUDERE PROCESSI - Discord non va MAI chiuso da script di pulizia RAM o simili
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 5acf5a91-8094-4a45-9ef2-5c23fe163d14
  modified: 2026-08-19T20:21:55.047Z
---

Discord non va mai chiuso da script automatici (pulizia RAM, ottimizzazione pre-gioco, ecc.). Il 19/08/2026 lo script `C:/Users/[utente]\Desktop\LiberaRAM.cmd` lo ha terminato e Whyed è uscito dalla chat vocale mentre stava per giocare: reazione molto negativa.

**Perché:** Discord lo usa in vocale mentre gioca a Valorant, quindi chiuderlo interrompe la partita e la conversazione con gli altri. È parte del setup di gioco, non un'app di sfondo.

**How to apply:** in qualsiasi script che termina processi, Discord (e `Update.exe`, il launcher di Discord) va nella lista degli intoccabili insieme a Valorant, Riot e al terminale. Se un elenco di processi da chiudere lo include, toglierlo prima di eseguire. Vale anche per il server [[discord-live-time]], dove è owner.
