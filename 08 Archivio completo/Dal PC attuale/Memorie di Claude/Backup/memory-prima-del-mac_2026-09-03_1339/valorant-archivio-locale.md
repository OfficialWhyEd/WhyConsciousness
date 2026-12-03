---
name: valorant-archivio-locale
description: "Archivio Valorant in E:\\ValorantStats - chiave HenrikDev, script, cosa contiene e i limiti reali dei dati"
metadata: 
  node_type: memory
  type: project
  originSessionId: fe035d53-b623-4395-a581-c393f1a4f553
  modified: 2026-08-16T04:25:33.772Z
---

Archivio partite Valorant di Whyed, creato il **15/08/2026** in
**`E:\ValorantStats`**. È **cumulativo**: `scarica.ps1` salta le partite
già presenti, quindi lo storico cresce e non si perde quando l'API
smetterà di servire le partite vecchie.

- `config.json` — chiave HenrikDev (`HDEV-…`), Riot ID, regione, PUUID,
  limite di 30 richieste/minuto. **La chiave sta qui, non dentro gli
  script.**
- `scarica.ps1` — scarica rango, elenco lifetime e dettaglio di ogni
  partita. Gestisce da solo il rate limit: 3 s fra le richieste, e su
  errore 429 aspetta 30 s e ritenta fino a 3 volte. Whyed ha detto
  esplicitamente di non chiedergli nulla su questo.
- `analizza.ps1` — produce `analisi.json` + report a schermo.
- `partite\<matchid>.json` — dettaglio completo, uno per partita.

**Primo scaricamento (15/08/2026):** 36 partite, dal 09/03 al 15/08 —
24 Competitive, 6 Deathmatch, 3 Unrated, 3 Swiftplay.

**16/08/2026:** +12 partite → **48 in archivio, 34 Competitive**. Rango
**Iron 3, 0 RR**. Media storica sulle Competitive: ACS 113, ADR 79,
K/D 0,50, HS 16,8%, **winrate 44,1%** (15W-19L). Le 8 partite prima
del 16/08 erano il periodo peggiore: ACS 89, K/D 0,44.

⚠️ **La partita del 16/08 04:57 (Breeze, persa 9-13) è l'anomalia da
ricordare:** 15/14/0, ACS 160, ADR 110 — il **triplo delle uccisioni**
della sua media e il 3° miglior K/D dell'archivio, la migliore da tre
settimane. È la prima partita giocata **dopo il ripristino delle
ottimizzazioni** di quella notte. Dentro la partita: **11 round su 22 a
zero uccisioni**, ma un round da solo (il 10°) vale 4 uccisioni e 702
danni; **0 first blood e 0 first death** in 22 round e morte media al
secondo 36,5 → entra sempre dopo, mai per primo; **0 assist con Fade**,
mentre nelle partite precedenti ne faceva 3-8. Ha smesso di giocare di
utility e ha iniziato a sparare.

**Cosa contengono davvero i dati:** per ogni round danno, colpi per zona,
uccisioni, economia (loadout, speso, arma, armatura) e abilità lanciate;
per ogni uccisione arma, tempo nel round e **coordinate x/y di tutti e 10
i giocatori** in quell'istante. Ci sono quindi i dati posizionali per le
mappe di calore, e le statistiche di tutti gli avversari e compagni — da
cui si ricava la media della lobby.

**Limiti da non dimenticare:**
- **Valorant non ha replay.** Non esiste nessun file da scaricare, né via
  API né dal gioco. Questo archivio è il massimo ottenibile.
- L'endpoint `lifetime/mmr-history` torna **vuoto** per questo account.
- `ability_casts` torna **0**: l'API restituisce il campo vuoto.
- Il profilo su op.gg/tracker.gg risulta **privato** — quei siti non
  servono a niente finché Whyed non fa il login con Riot Sign On. La
  chiave HenrikDev invece funziona lo stesso, ed è la via giusta.

Per il formato dei report vedi [[valorant-paper-specifica]].
