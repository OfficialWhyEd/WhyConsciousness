---
name: f4u-mastering-drem
description: "Lavoro di analisi/mastering su f4u di Drem — tre versioni misurate, il difetto ricorrente e la sua causa"
metadata: 
  node_type: memory
  type: project
  originSessionId: a5cb4746-9337-466b-b364-da3ca4c18e17
  modified: 2026-08-05T00:27:51.640Z
---

## ⚠️ Stato al 28/08/2026

**f4u E' USCITA.** Il lavoro e' chiuso, non chiedere piu' riscontri su quella.
Drem (Andre, detto anche **Sgocciolo**) ha nominato **piu' volte** il pezzo successivo,
si sono anche visti e sentiti, ma **non si e' mosso niente**. Whyed gli aveva detto di
essere libero, e adesso non lo e' piu': con i 5 pezzi di Goya ([[goya-6-beat-ricostruzione]])
sta riempiendo gli spazi.

**La posizione di Whyed: o dentro o fuori, in amicizia.** Vuole una risposta secca sul
prossimo lavoro, senza rompere il rapporto. Prezzo concordato: **80 euro per mix + master**,
che lui stesso considera bassissimo. Non riaprirlo, e' [[principio-operativo-whyed]]:
il rapporto vale piu' della singola cifra, ma deve produrre.

La leva giusta nei messaggi non e' mettergli fretta, e' **offrirgli il posto**
("ti tengo il posto"): gli dai una cosa invece di chiedergliela e la scadenza viene da se'.

---

Whyed analizza il master di **f4u** (Drem, pop punk, 2:49, 175,8 BPM) per ottenere un lavoro di mastering. Iniziato l'01/08/2026, terza versione misurata il 05/08/2026.

**File**: v1 e v2 in `E:\AUDIO\01 MIE PRODUZIONI\` (`f4u FINAL DEMO.wav`, `f4u FINAL DEMO 2 .wav`), v3 in `C:/Users/[utente]\Downloads\F4U.wav`. Misure e script in `E:\AcapellaLab\f4u_v3\`. Paper di consegna in `E:\AcapellaLab\` (uno per la v1, uno di confronto v1/v2, uno sulla v3).

**Il brano è masterizzato con iZotope Ozone 12** — rivelato da Whyed il 05/08/2026, non era noto durante le prime due analisi.

**Il difetto che regge tutto**: true peak positivo in tutte e tre le versioni (+0,27 / +0,45 / +0,24 dBTP) contro una specifica di consegna di −1,0. La causa è il ceiling del Maximizer a −0,1 dBFS in *sample* peak senza rilevamento inter-sample — il sample peak è esattamente −0,1000 su L e R in tutte e tre. Non dipende dal mix: sopravvive a tre rifacimenti delle voci.

**Il difetto mai affrontato**: energia sopra 4 kHz al 3,67% contro un riferimento del 10–14%, in peggioramento da entrambe le versioni precedenti.

Numeri completi e metodo nel file dell'agente [[agente-mixy]], sezione "Casi misurati". Toolchain in [[acapella-lab-setup]].
