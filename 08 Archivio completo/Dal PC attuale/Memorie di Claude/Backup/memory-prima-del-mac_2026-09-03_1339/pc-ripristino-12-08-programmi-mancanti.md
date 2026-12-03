---
name: pc-ripristino-12-08-programmi-mancanti
description: "Il ripristino del 12/08/2026 ha rimesso impostazioni e icone ma NON i programmi: 33 collegamenti orfani, Ableton con la cartella rinominata"
metadata: 
  node_type: memory
  type: project
  originSessionId: 7f6699d2-dfe2-400d-b64d-baf720b6cd0e
  modified: 2026-08-14T14:43:21.590Z
---

Il backup/ripristino del profilo fatto il **12/08/2026** (sessione `3e78da6d`, con `REGISTRO\barra-applicazioni.reg`, `barra-posizione.reg` e la cartella `TaskBar`) ha rimesso a posto **impostazioni, registro, icone appuntate e `AppData\Roaming`**, ma **non i programmi installati in `Program Files`**. Risultato: le icone sono tornate, i programmi dietro no.

**Why:** il 14/08/2026 Whyed ha chiesto *"non trovo winrar che ho scaricato, non doveva tornare tutto come prima?"*. Non aveva scaricato niente: cliccava l'icona ripristinata di WinRAR, residuo dell'installazione dell'11/04/2024, che puntava a un `WinRAR.exe` inesistente. Aspettarsi che il ripristino avesse rimesso anche i programmi è la lettura naturale — vale la pena spiegarlo prima che lo scopra da solo con un altro programma.

**How to apply:** verificato il 14/08/2026 con `WScript.Shell.CreateShortcut().TargetPath` + `Test-Path` su barra applicazioni e menu Start (utente + `ProgramData`): **33 collegamenti puntano nel vuoto**. Mancano davvero: Steam (ma i giochi in `E:\SteamLibrary` ci sono), FL Studio 2025, Spotify, VS Code, Blender 4.4, Python 3.12, CurseForge, Roblox, Moises, Ollama, Antigravity, Firebot, DroidCam, Webex, CapCut (era su `D:\`, la chiavetta). Opera manca ma è normale: ora usa Opera GX.

**Ableton è il caso delicato, ancora aperto.** Il programma c'è, ma `C:\ProgramData\Ableton\Live 11 Suite` non esiste più: ci sono `..Live 11 Suite_updated_updated` (12/08/2026, il giorno del ripristino) e `.Live 11 Suite_updated` (17/01/2026), entrambe con `Program\Ableton Live 11 Suite.exe`. Il collegamento cerca il nome originale. **Non rinominare a caso** — capire prima quale è l'installazione buona. Collegato a [[pc-piano-riordino]] e [[acapella-lab-setup]].

**Fatto il 14/08/2026:** WinRAR 7.23 italiano x64 scaricato da `https://www.rarlab.com/rar/winrar-x64-723it.exe` e installato in silenzio con `/S` (elevazione via `Start-Process -Verb RunAs`, exit code 0). Associazione `.rar` ripristinata.

Il resto Whyed l'ha rimandato: *"per ora va bene"* — non reinstallare né ripulire i collegamenti finché non lo chiede.

## 29/08/2026: il caso Ableton e' CHIUSO

Risolto. Le due cartelle erano: `.Live 11 Suite_updated` (17/01/26, **4,59 GB**, exe 11.3.13)
= l'installazione **buona e completa**, e `..Live 11 Suite_updated_updated` (12/08/26,
**0,92 GB**) = residuo **incompleto** nato il giorno del ripristino.

**Il criterio che ha deciso e' la dimensione, non la data:** 4,59 GB contro 0,92 GB.
La piu' recente era quella rotta.

Fatto: la buona rinominata in `C:\ProgramData\Ableton\Live 11 Suite` (il nome che i
collegamenti cercavano), la monca isolata come `_INCOMPLETA_DA_ELIMINARE_0.92GB`
(**non ancora cancellata**, si puo' eliminare quando Whyed conferma).
Rimossi 2 collegamenti doppioni rotti: resta **un solo `Ableton Live 11 Suite.lnk`, funzionante**.

**Backup del 29/08/2026:** `E:\Backup_29-08-2026` con Desktop, Documents, Manutenzione
e `.claude` per intero, **64.794 file / 29,57 GB**. Nota: robocopy esce con **codice 1
quando ha copiato con successo**, e PowerShell lo segnala come errore. Non e' un errore.
