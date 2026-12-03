---
name: skill-whatsed
description: "LEGGERE PRIMA DI SCRIVERGLI UNA BOZZA DI MESSAGGIO: esiste la skill WhatsEd costruita su 806 messaggi veri, e il dato che sbagliavo sempre"
metadata:
  type: feedback
---

Esiste la skill **`whatsed`** (WhatsEd) in `C:/Users/[utente]\.claude\skills\whatsed\`.
Va invocata **ogni volta** che si prepara un messaggio che Whyed manda a una persona vera.

Non e' scritta a intuito: e' misurata su **806 messaggi suoi** (29/07 - 28/08/2026) estratti
dalle trascrizioni con `estrai.py`, che sta dentro la cartella della skill. Se serve
riaggiornarla, si rilancia quello.

**Il dato che sbagliavo sempre: solo il 3% dei suoi messaggi va a capo.** Scrive un blocco
unico, senza righe vuote, senza punto finale (83%), quasi senza virgole (9%), mediana
**95 caratteri**. Le mie bozze erano lunghe, spezzate in paragrafi, piene di grassetti e
di numeri in bold: lui le ha bocciate tre volte di fila il 28/08 dicendo
*"sembra un preventivo di un'azienda"* e *"non scritto da un essere umano"*.

Installata anche la skill pubblica `humanize-writing` (jpeggdev), ma e' generica e in
inglese, serve per i testi lunghi. Per i messaggi vale la sua.

**Why:** e' rimasto molto arrabbiato perche' gli scrivo da mesi e continuavo a rifare lo
stesso errore senza costruirmi una base. La lezione non e' sui messaggi: e' che quando lui
corregge due volte la stessa cosa, va **misurata dai dati che ho gia'**, non indovinata.

**How to apply:** invocare `whatsed` prima di scrivere la bozza, non dopo che l'ha
bocciata. Vale per [[goya-6-beat-ricostruzione]], per i clienti e per gli amici.
Per gli annunci Discord restano valide [[discord-annunci-regole]].
