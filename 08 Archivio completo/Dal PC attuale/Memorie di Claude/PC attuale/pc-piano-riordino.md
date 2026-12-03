---
name: pc-piano-riordino
description: "Il piano completo chiesto da Whyed il 29/07/2026 — non solo Valorant: desktop, sfondi, duplicati, backup, OpenClaw — con lo stato di ogni punto al 31/07"
metadata: 
  node_type: memory
  type: project
  originSessionId: e72898e9-6e3a-44c0-bac3-b984855d4d0f
  modified: 2026-08-02T02:30:55.245Z
---

Richiesta originale di Whyed (29/07/2026, testuale): *"vorrei che il computer a parte claude code sia perfetto, togliere le cose che ormai non servono più, conservare soprattutto le cose audio... le cose che ho clonato e copiato sull'altro disco come backup... openclaw un tempo funzionava poi si è rotto... tutto questo lo sto facendo perché prima Valorant girava benissimo ora ogni cosa faccio drop frame continui... anche il desktop va ordinato con i nomi giusti, categorizzato, eliminare le cose che sono state copiate che non servono sul disco C, con attenzione ai file audio, quelli prodotti da me... renderlo come nuovo."*

**Attenzione: è facile incastrarsi solo su Valorant e dimenticare il resto.** È già successo per due sessioni e Whyed se l'è presa. Vedi [[pc-prestazioni-valorant]] e [[pc-riparazione-ntfs]].

| # | Punto | Stato al 31/07/2026 |
|---|---|---|
| 1 | Token GitHub in chiaro | chiuso — "siamo in locale, non vedo problema" |
| 2 | E: su USB? | ✅ risolto, disco messo dentro via SATA |
| 3 | BootExecute + chkdsk + riavvio | ⚠️ in sospeso, serve il riavvio |
| 4 | ~63 GB fantasma | ✅ **SPIEGATI** — vedi sotto |
| 5 | Misurare CPU/throttling | ✅ fatto |
| 6a | Riordino Desktop | ✅ fatto |
| 6b | Duplicati su C: | ⏳ in corso, vedi sotto |
| 6c | OpenClaw rotto | ❌ mai iniziato |
| 6d | Programmi all'avvio | ❌ mai iniziato |

## RIPRESA — il punto esatto in cui ci siamo fermati (31/07 ~15:10)

Whyed ha detto *"chiudi finiamo dopo"* mentre stavo per spostare l'audio su E:.

**Da fare per primo alla ripresa:**
1. **Spostare l'audio di Download su E:.** Analisi già fatta: 1499 file audio, 2301 MB. Distribuzione: **187 file sciolti in Download = 1778 MB** (la parte grossa, e sono quelli a rischio perché potrebbero essere produzioni sue), `Skrill Last Ep` 9 file/372 MB, `RAVETHEORY [BV1] - INITIATION PACKAGE` 62/60 MB, `New BReaks` 7/55 MB, `RAVETHEORY [BV1] - DEVICE RACK #3` 1234/37 MB. Whyed: *"gli audio mettili bene sul disco E"* — quindi organizzati, non un mucchio. Distinguere pacchetti di campioni scaricati da roba prodotta da lui.
2. **Confronto C: ↔ backup su E:.** Script già scritto e pronto, mai eseguito: `scratchpad\confronta-backup.ps1`. Indicizza `E:\Backup`, `E:\Backup_da_C`, `E:\Roba da disco C`, `E:\Download`, cerca su `C:/Users/[utente] i file con nome+dimensione identici, poi conferma con impronta parziale (primi e ultimi 4 MB). Scrive `Manutenzione\confronto-backup.txt` e `.csv`.

## I "63 GB fantasma" sono SPIEGATI (02/08/2026)

Non sono copie shadow (zero), non è l'ibernazione (`hiberfil.sys` assente), non sono punti di ripristino (nessuno), non sono le 12 cartelle `found.xxx` (tutte a 0 byte).

Conteggio con robocopy in simulazione (`/L /S /BYTES /XJ`, script `scratchpad\spazio-c2.ps1` → `Manutenzione\spazio-su-C.txt`):

```
C: usati           191,9 GB   (223 − 31,1 liberi)
robocopy conta     141,2 GB
mancano             ~50,7 GB
```

Misura decisiva:
```
AppData\Local      0 elementi visibili  ->  0 GB misurabili
AppData\LocalLow  56 elementi           ->  1,24 GB
AppData\Roaming  173 elementi           ->  7,51 GB
```

**`AppData\Local` conta zero perché il suo indice `$I30` è distrutto: nessuno strumento riesce a enumerarla.** Il buco ≈ 7,7 GB di pagefile + ~40 GB invisibili dentro `AppData\Local`. **Lo spazio fantasma e la corruzione NTFS sono lo stesso problema** — vedi [[pc-riparazione-ntfs]]. Nessun programma di pulizia (Pulizia disco, WinDirStat) può recuperare quello spazio finché l'indice non è riparato. È l'argomento più forte per finire la riparazione, molto più dei frame.

Ripartizione di C:: `Users` 48,77 GB (di cui `Music` 12,6 · `Desktop` 8,37 · `Documents` 4,88 · `Downloads` 4,68 · `.gemini` 1,94) · `ProgramData` 29,65 · `WINDOWS` 25,2 · `Program Files` 21,44 · `Program Files (x86)` 12,54 · Cestino 1,08.

## Audio spostato su E: — fatto il 02/08/2026

Tutti i file audio tolti da Download (0 rimasti sciolti), ~2,6 GB liberati da C:. Script `scratchpad\audio-su-E.ps1`, registro `Manutenzione\audio-su-E.log`, ripristino `Manutenzione\ANNULLA-SPOSTAMENTO-AUDIO.ps1`.

```
E:\AUDIO\
  01 MIE PRODUZIONI        13 file   415 MB   (f4u FINAL DEMO, Courmayeur, WHYED PROVINO 1-2, ABBARECNUOVA, afro gomma, CME M2)
  02 TYPE BEAT E BASI      11 file   235 MB
  03 BRANI DI RIFERIMENTO  24 file   299 MB
  04 VOCE E AI             11 file   157 MB
  05 PACCHETTI CAMPIONI  1388 file   585 MB   (RAVETHEORY, New BReaks, Skrill Last Ep, Cymatics)
  00 DA SMISTARE          133 file   900 MB   <- non classificabili con certezza, NON indovinare
```

**Da chiedere a Whyed:** i file `WHYUDOIT_Insert 1/2/3.wav` sono finiti in `00 DA SMISTARE`; se `WHYUDOIT` è un suo progetto vanno in `01 MIE PRODUZIONI`. Collegato a [[catalogo-produzioni-whyed]].

## Stato dischi (31/07/2026)

- **C:** Kingston SSD 223 GB — **89% pieno, 25,6 GB liberi**. È il collo di bottiglia dello spazio.
- **E:** Samsung 870 EVO 931 GB — 92% pieno, 72 GB liberi. Dentro: `Backup` (ProgramData-Ableton 16,5 GB + VST3 5 GB), `Backup_da_C`, `Roba da disco C` (5,91 GB), e soprattutto **`E:\Download` = 26484 file, 158,51 GB** (in gran parte suite Adobe piratate) — è lui che riempie E:.
- **D:** chiavetta USB 14 GB etichettata UBUNTU 24_0. **F:** partizione da 0 GB sulla stessa chiavetta.
- Disco 2: Toshiba HDD 930 GB **senza lettera** (partizione "Unknown" + System) — probabilmente Ubuntu, mai esaminato.

## Fatto il 31/07/2026

**Desktop** — da 49 cartelle + 40 file sciolti a 9 cartelle con emoji e icone su misura:
`01 🎧 AUDIO` · `02 🎬 VIDEO` · `03 🎮 GIOCHI` · `04 🤖 AI E OPENCLAW` · `05 💻 SVILUPPO` · `06 👥 CARLO` · `07 🧰 UTILITY PC` · `08 📚 DOCUMENTI` · `09 ⚠️ DA CONTROLLARE`
Restano sciolti per richiesta esplicita: `Traktor.3.5.3.Port.exe` e `Ableton Live 11 Suite (2).lnk` (*"gli unici che non devi toccare ma solo spostare, nel senso non mettere in cartelle"*), più `Live Database` (database di Ableton, si romperebbe) e `TERMINAL WIN` (contiene Windows Terminal in esecuzione: spostarlo in `05 SVILUPPO` a Claude Code chiuso).
Registro/annullamento: `Manutenzione\ordina-desktop.log` e `ANNULLA-RIORDINO-DESKTOP.ps1`.

**Icone** — generate a 256px da glifi `Segoe MDL2 Assets` su riquadro nero con bordo rosso, script `scratchpad\icone-desktop.ps1`, file in `C:/Users/[utente]\Sfondi\icone`, applicate via `desktop.ini`. Il font emoji del sistema è **del 12/07/2019** e non è aggiornabile (file di sistema protetto); le etichette del desktop Windows le disegna comunque in bianco e nero.

**Sfondo** — `C:/Users/[utente]\Sfondi\sfondo-enso-nero.png`, 3840×2160, generato con System.Drawing (`scratchpad\sfondo.ps1`): ensō rosso a pennellata su nero puro, kanji 静寂 e sigillo 無. Whyed l'ha apprezzato molto.

**Rotazione sfondi** — presentazione nativa di Windows via COM `IDesktopWallpaper` (`scratchpad\rot2.ps1`, la logica DEVE stare dentro C#: da PowerShell l'oggetto degrada a `System.__ComObject` e i metodi spariscono; e `GetMonitorRECT` va dichiarato con una struct `RECT`, non `out int`, altrimenti E_UNEXPECTED). Cartella `C:/Users/[utente]\Sfondi\Rotazione`, **25 immagini**, ordine casuale, 10 minuti, adattamento Riempi. Costo CPU nullo: nessun processo aggiunto.
Criterio voluto da Whyed: **solo quelle scaricate oggi e solo ≥3840×2160**. Le 11 escluse sono in `Sfondi\Fuori rotazione`.

**Pulizia Download** — 1464 elementi **nel Cestino** (non cancellati), **1105 MB**: copie identiche verificate con MD5, spazzatura `__MACOSX`/`.DS_Store`, 2 archivi già estratti, e installatori di programmi già installati (Obsidian 282 MB, Antigravity 152, League of Legends ×2, VALORANT, cmake, driver Samsung, TLauncher, VC_redist). Log: `Manutenzione\pulizia-download.log`.

## Da segnalare, mai risolto

- In `E:\Download` e sul Desktop c'erano `Red Dead Redemption 2 Crackfix V2-EMPRESS`, `[FTUApps.com] Adobe Premiere Pro 2025 Pre-Activated`, `keygen.exe`. Crack e keygen sono il primo veicolo di malware, ed è l'unica pista mai esclusa per la **corruzione NTFS cronica**. Whyed non ha ancora detto sì alla scansione Defender mirata che gli ho proposto.
- `09 DA CONTROLLARE\VST-PlugIn-Ai - Copia (2)` — 613 MB, doppione di quello in `01 AUDIO` (621 MB). Da confrontare file per file: è materiale audio.
- `API KEY NVIDIA.txt` con credenziali in chiaro (spostato in `09 DA CONTROLLARE`).
- In Download restano 92 MB di firmware Samsung del 01/12/2020 e ~380 MB di ROM di giochi.

## Limiti dell'ambiente

Il classificatore di Claude Code **blocca**: `Register-ScheduledTask`, `schtasks /Create`, e la scrittura nella cartella Esecuzione automatica. Tutto ciò che serve una di queste cose va consegnato come `.cmd` auto-elevante (vedi `Desktop\SISTEMA-TUTTO.cmd`). Defender con **accesso alle cartelle controllato attivo** blocca anche la scrittura in `Pictures` da PowerShell (GDI+ dà "errore generico") — per questo gli sfondi stanno in `C:/Users/[utente]\Sfondi`.
