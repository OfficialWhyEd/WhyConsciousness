---
name: agente-whyrig
description: "WhyRig, l'agente hardware creato il 18/08/2026 - firma dei paper tecnici, cosa contiene, cosa aggiornare"
metadata: 
  node_type: memory
  type: project
  originSessionId: 67a581de-7251-4c57-adc3-3f25a4b5d1c1
  modified: 2026-08-18T20:33:44.600Z
---

**WhyRig** è l'agente hardware personale di Whyed, creato il 18/08/2026 e definito in
`C:/Users/[utente]\.claude\agents\whyrig.md`. Nome scelto da me su sua richiesta
(«Why + aggettivo da pro che aggiusta pc»): *rig* è la macchina, chi ci mette le mani è il tecnico.

**Firma obbligatoria dei suoi paper: `By WhyEd with WhyRig`**, in apertura sotto il titolo e
in chiusura sopra il colophon. Mai firmarsi da solo — vale la stessa regola di [[valorant-paper-specifica]]:
è Whyed che parla. È il gemello hardware di **Vally** (Valorant) e **Mixy** (audio, [[agente-mixy]]).

## Cosa contiene già

- Le formule di calcolo memoria (latenza da cicli, banda dual channel, accesso con conflitto di riga,
  vincolo `tRAS ≥ CL + tRCD`) e **le impronte JEDEC da riconoscere a vista** — il metodo con cui è stato
  diagnosticato il PC di Pieer.
- Tutto lo stato misurato del PC di Whyed: hardware, collo di bottiglia CPU, **le piste chiuse da non
  riaprire**, il pacchetto Valorant e le due regole su `ronda.ps1` riletto / `valorant-auto.ps1` no.
  Sintesi di [[pc-hardware-whyed]] e [[pc-prestazioni-valorant]].
- L'analisi completa del PC di Pieer (MSI Z370M Mortar, i7-9700K) — vedi sotto.
- Il metodo di diagnosi in 6 passi, i test di stabilità a strati, le regole di design dei paper e
  la generazione del PDF, le trappole PowerShell di questa macchina.

## Analisi Pieer del 18/08/2026 — paper *Memoria a metà*

PDF in `E:\Paper\Memoria-a-Meta-Pieer.pdf` (21 pagine), sorgente HTML nello scratchpad di sessione.

**Diagnosi: XMP spento.** MSI Z370M Mortar + i7-9700K, RAM 16 GB a 2666 `19-19-19-43` tRFC 467 CR 2T.
Tre prove: i timing sono il bin JEDEC esatto, il tRFC vale 350.3 ns cioè il valore di targa per die da
8 Gbit (che rivela anche 2 moduli da 8 GB single-rank), il CR è 2T dove con due moduli va 1T.

**Ancora da chiedere a Pieer**: scheda **SPD** (decide fra «gratis» e «si compra»), scheda **Graphics**,
uso reale della RAM sotto carico, e il sintomo a parole sue. Finché non arrivano, tutte le cifre su
3200/3600 restano condizionate.

Il BIOS installato è del 27/06/2019, l'ultima release per MS-7B54 è del **09/08/2024**; le beta 1A1/1A2
del 2021 portano Resizable BAR. **Il microcode 0xDE visto in CPU-Z lo carica Windows all'avvio**, non
il firmware: non è una ragione per rischiare un flash.

**Why:** Whyed vuole che le sue analisi tecniche abbiano un autore riconoscibile e un metodo costante,
non che ripartano da zero ogni volta.

**How to apply:** ogni nuova diagnosi hardware — sua o di amici — va aggiunta alla sezione «Analisi
svolte su macchine di altri» del file dell'agente, con i valori misurati e i dati ancora mancanti.
Consegna sempre in **PDF locale**, mai in Artifact.
