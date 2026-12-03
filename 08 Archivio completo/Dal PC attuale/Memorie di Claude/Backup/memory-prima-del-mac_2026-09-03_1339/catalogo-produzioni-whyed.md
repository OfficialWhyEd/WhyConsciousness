---
name: catalogo-produzioni-whyed
description: "Progetto futuro importante — scansionare tutti i dischi, ritrovare e catalogare ogni brano prodotto da Whyed, tenere la versione migliore di ciascuno"
metadata: 
  node_type: memory
  type: project
  originSessionId: bffb2548-ac5c-40ad-bcff-00086757c5ed
  modified: 2026-08-01T05:07:05.467Z
---

Richiesto esplicitamente da Whyed l'01/08/2026 come cosa **importante da fare in futuro**, non subito.

**Obiettivo**: scansionare tutto l'audio sulle sue macchine e ritrovare le **canzoni finite** e le cose che ha prodotto — non i progetti di DAW, non le sessioni aperte, ma i brani conclusi e i bounce definitivi. Per ciascuno tenere la versione di qualità migliore, e recuperarli tutti in un archivio ordinato.

Da escludere: riferimenti commerciali, basi scaricate, note vocali, provini abbandonati. Da tenere: pezzi completi e finiti.

**Il problema concreto:**
- I file sono sparsi: molti sul **Desktop**, molti sul **disco E:**, e in `C:/Users/[utente]\Downloads` (oltre 1200 elementi, centinaia di audio)
- **Molti sono duplicati** in più copie e più versioni
- **Molti hanno nomi strani** o non riconoscibili — il nome del file non basta per capire se è roba sua

**Come affrontarlo quando si farà:**
- Il riconoscimento non può basarsi sul nome. Servono criteri misurabili: impronta audio per trovare i duplicati anche con nomi diversi, e analisi del contenuto per distinguere una produzione da un riferimento commerciale (un master commerciale ha loudness e bilanciamento tipici, un mix di lavoro no)
- Per scegliere "la migliore" fra più versioni dello stesso brano: durata, formato e profondità, presenza di taglio lossy nello spettro, loudness e dinamica
- Va usato [[agente-mixy]], che ha già le ricette di misura e il metodo
- Attenzione allo spazio e ai tempi: vedi i vincoli hardware in [[pc-hardware-whyed]], e la corruzione MFT su C: in [[pc-riparazione-ntfs]]

Collegato al riordino generale in [[pc-piano-riordino]] (i 63 GB non tracciati potrebbero essere in buona parte questo materiale).
