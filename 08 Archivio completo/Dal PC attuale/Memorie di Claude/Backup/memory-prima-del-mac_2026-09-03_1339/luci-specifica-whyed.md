---
name: luci-specifica-whyed
description: "LA SPECIFICA COMPLETA delle luci come le vuole Whyed: mai ferme, random, a ritmo di musica E di voce, sincronizzate col wallpaper"
metadata: 
  node_type: memory
  originSessionId: d93cab1d-6f0b-48b9-b24a-80408fc9ad3f
  modified: 2026-09-02T01:55:42.068Z
---

**Questa e' la richiesta, tutta intera.** Raccolta dai suoi messaggi del 01/09 (15:17 e
15:52) e completata da lui la notte del **02/09/2026**. Se manca un pezzo, il lavoro non
e' finito, anche se le luci si accendono.

## Le regole delle luci, parole sue

1. **Non si devono MAI fermare.** *"anche quando non c'e' musica devono funzionare le luci
   [...] basta che non si fermi che c'e' per un motivo"*. Questa e' la condizione piu'
   importante di tutte.
2. **Tutto vario**: *"tutti i tipi di led randomici e tutti gli effetti randomici"*.
   Non un effetto scelto e lasciato li': **stili random E led random**, che cambiano da soli.
3. **A ritmo quando c'e' musica**, *"e a volte a impulso delle parole"*.
4. **Quando la musica non c'e', deve reagire lo stesso e restare figo**: alla **voce**
   e a **tutti i suoni in entrata**, non solo alla musica. Quindi **microfono + audio di
   sistema**, non solo il loopback dell'uscita.
5. **Il desktop sincronizzato con le luci**: sua idea del 01/09, il wallpaper con la
   **sua scheda madre** che si illumina uguale alle luci vere ([[occhio-visione-webcam]]
   nasce da li'). Ha detto che **va bene anche senza**, ma resta l'idea che gli piaceva.

## Dove siamo al 02/09/2026, ore 4

**Fatto:** le luci si accendono, e con lo stile **POP** vanno davvero a ritmo di musica
(misurato: *"segue la musica, 4.1 impulsi al secondo"*). Il metodo per applicare gli stili
e' in [[luci-rgb-non-funzionanti]].

**Non fatto, ed e' il cuore della richiesta:** quando la musica finisce **si fermano**.
Nessuno stile di Mystic Light fa da solo il passaggio tra "a ritmo" e "random".

## Cosa va costruito

Un programma che gira e:

- ascolta **due sorgenti**: il loopback dell'uscita (musica) **e il microfono** (voce, suoni
  della stanza). Attenzione: l'uscita e' la **Focusrite USB**, ed e' li' che gli stili
  musicali di MSI perdono il segnale e si piantano
- quando c'e' suono → pulsa a ritmo, con **impulso sulle parole** (transienti)
- quando non c'e' suono → **effetti e colori random che continuano**, mai fermo
- **cambia stile da solo** ogni tanto, cosi' resta vario
- comanda i colori tramite l'**SDK Mystic Light** (da scaricare dal sito MSI col browser:
  la chiave `Mystic_Light_SDK` c'e' gia' nel registro, la dll no)
- si verifica da solo con [[occhio-visione-webcam]], che sa gia' dire se le luci sono
  ferme, a ritmo o random

**Vincolo:** Regola 2 delle [[whysoftrules]]. Si accende e si spegne quando lo dice lui.

Collegato a [[luci-rgb-non-funzionanti]], [[pc-nuovo-passaggio]], [[whysoftrules]].

## 02/09/2026: il programma e' stato TOLTO, su sua richiesta

Avevo costruito `luci.py` con 15 effetti che reagivano al suono. Funzionava e i numeri
lo dicevano, ma **per lui il risultato era brutto**: la striscia e' una sola, poco
luminosa, e i miei colori gli piacevano meno dei suoi. Sue parole:
*"fanculo tutto [...] ora voglio impostarli io e che funzionino"*.

**Fatto:** programma fermato, attivita' pianificata "LUCI WhyEd" cancellata, `LUCI.cmd`
rimosso, e **MSI riportato esattamente com'era**: SW_KEEP a 1, LEDKeeper2 riattivato,
i tre servizi su Automatico. Le luci le imposta lui da Mystic Light.

**NON riproporgli il programma.** Se un giorno lo rivuole lo dira' lui, e il codice
sta in [[sdk-mystic-light]] insieme a tutte le misure.

**Quello che resta ed e' buono:** [[occhio-visione-webcam]], che lui stesso ha detto
essere "fatto bene" e che servira' per [[visione-sorveglianza-ai]].
