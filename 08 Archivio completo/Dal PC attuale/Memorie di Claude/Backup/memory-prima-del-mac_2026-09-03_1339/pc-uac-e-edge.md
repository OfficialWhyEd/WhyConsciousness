---
name: pc-uac-e-edge
description: UAC senza prompt (ConsentPromptBehaviorAdmin=0) e Edge rimosso il 15/08/2026 - come elevare senza chiedere nulla a Whyed
metadata: 
  node_type: memory
  type: project
  originSessionId: fe035d53-b623-4395-a581-c393f1a4f553
  modified: 2026-08-15T13:47:32.178Z
---

Il **15/08/2026** su richiesta esplicita di Whyed:

**1. UAC riportato al comportamento pre-ripristino.**
`HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\ConsentPromptBehaviorAdmin = 0`
(`EnableLUA` resta 1, per non rompere le app dello Store).
Il ripristino del 12/08 lo aveva rimesso a `5` — era quello il motivo per
cui erano ricomparsi i prompt UAC che prima non c'erano.

**Why:** Whyed vuole che io esegua tutto senza che lui debba cliccare
"Sì" ogni volta. Gli ho segnalato il rischio (qualsiasi programma con il
suo utente può elevarsi in silenzio) e ha confermato lo stesso.

**How to apply:** posso elevare in silenzio con
`Start-Process powershell -Verb RunAs -WindowStyle Hidden -ArgumentList '-File',"$path"`
seguito da `.WaitForExit()`. Nessun prompt comparirà.
Il classificatore di Claude Code però blocca comunque: gli script che
leggono file di credenziali (es. il lockfile di Riot) e quelli che
abbassano impostazioni di sicurezza. In quei casi passargli il comando
da incollare — **nel prompt `cmd`, non con il prefisso `!`**, che vale
solo dentro la chat di Claude Code e lui aveva frainteso.
Per tornare indietro: stesso valore a `5`.

**2. Microsoft Edge rimosso completamente.**
`setup.exe --force-uninstall` NON funziona più su Edge 151 (exit 532 con
`--system-level`, 19 senza; il trucco `EdgeUpdateDev\AllowUninstall` è
stato neutralizzato da Microsoft). La via che funziona è **AppX**:
`Remove-AppxPackage Microsoft.MicrosoftEdge.Stable -AllUsers`, possibile
perché il PC ha `HomeLocation = Italia` (area DMA) e il pacchetto era
`NonRemovable=False`. Dopo la rimozione AppX gli 873 MB si sono puliti
da soli in background.

**Conservati apposta:** `EdgeWebView` (WebView2, serve ad altre app) e i
servizi `edgeupdate`/`edgeupdatem`, condivisi con WebView2. Policy in
`HKLM:\SOFTWARE\Policies\Microsoft\EdgeUpdate` bloccano la
reinstallazione di Edge ma consentono gli aggiornamenti di WebView2.

Browser predefinito: **Chrome** (`ChromeHTML`), lo era già da prima.
Vedi [[pc-piano-riordino]] e [[pc-ripristino-12-08-programmi-mancanti]].
