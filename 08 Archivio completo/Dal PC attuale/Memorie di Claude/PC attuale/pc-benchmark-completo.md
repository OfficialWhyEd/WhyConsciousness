---
name: pc-benchmark-completo
description: "Banco di prova completo del 21/08/2026 (paper Il Soffitto dei Due Core per Alessandro) - i numeri, la trappola dei benchmark multi-thread, e il consiglio esterno sullo Xeon da smontare"
metadata: 
  node_type: memory
  type: project
  originSessionId: 983a3276-2b1e-464b-9b1e-06172270f612
  modified: 2026-08-20T23:27:52.757Z
---

Il **21/08/2026** Whyed ha chiesto *"benchmark su multithreading, CPU, RAM, tutto di tutto"*
**da mandare ad Alessandro**, con paper e confronto con i processori consigliati.
Risultato: **`E:\Paper\Il-Soffitto-dei-Due-Core.pdf`**, 15 pagine, firmato `By WhyEd with WhyRig`.
Tutti i dettagli tecnici e la tabella completa dei valori stanno in [[agente-whyrig]], che è
stato aggiornato: **leggere quello prima di rimisurare qualsiasi cosa.**

⚠️ **Qualcuno da fuori (non io) gli ha consigliato uno Xeon E3-1230 v2** come prima voce
d'acquisto, con la lista pasta termica + RAM in coda. **Va smontato ogni volta che ritorna:**
sulla Foxconn 2ADA di preassemblato HP i BIOS OEM H61 non hanno il microcode degli Xeon E3 v2
→ non fa il POST, e il BIOS è fermo al 2015 senza rimedio. L'i7-3770 è la stessa CPU che parte
di sicuro (stesso microcode Ivy Bridge dell'i3-3220 già montato). Vedi [[pc-hardware-whyed]].
**E l'ordine della lista va invertito: la RAM viene prima della CPU**, perché un limite di
capacità manda in swap e un accesso al disco costa 100 µs contro gli 89,8 ns della memoria.

⚠️ **La trappola in cui sono caduto e che vale per qualsiasi benchmark multi-thread futuro:**
se il tempo lo cronometra il thread coordinatore, con N thread di lavoro su N processori logici
quel thread non riceve CPU e si sveglia a lavoro finito → uscivano **28.054 Gop/s**, undicimila
volte il vero. **Il cronometro va dentro ogni thread di lavoro.** Me ne sono accorto solo perché
il numero era fisicamente impossibile: l'errore è finito scritto nel paper, in Sezione 1, ed è
la parte che rende il documento credibile.

**Why:** il paper esce di casa e va a una persona che può contestarlo. Ogni cifra deve reggere,
e le due che non reggevano (throughput a 4 thread, banda di cache falsata dal controllo dei
limiti del JIT) sono state rifatte prima di consegnare.

**How to apply:** i sorgenti `Bench.cs` e `Disk.cs` sono nello scratchpad di quella sessione e
vanno **rigenerati dopo il cambio di CPU o di RAM** — è la stessa misura, ed è il confronto
prima/dopo che dimostrerà se i 100 € sono stati spesi bene. Il metodo di consegna è quello
di [[valorant-paper-specifica]]: PDF locale via Chrome headless, mai Artifact, e
**guardare il PDF pagina per pagina prima di mandarlo** (questa volta ha trovato tre
sovrapposizioni nei grafici, tutte corrette).
