---
name: pc-nuovo-passaggio
description: "PC nuovo acceso il 31/08-01/09/2026: cosa e' gia' fatto, e le 3 cose ancora aperte (A-XMP, Secure Boot, pompa Kraken)"
metadata:
  node_type: memory
  type: project
---

PC nuovo di Whyed: **Ryzen 7 5700X**, **MSI X470 Gaming Pro Carbon AC**, 32 GB DDR4,
GTX 1050, Kraken 120, case Corsair Carbide 100R, comprato da **Antonio a 320 euro**.
La guida originale in dieci passi resta in **`E:\PC-NUOVO-LEGGIMI.md`** (scritta il 30/08).

## Come e' andata davvero: NON e' stata un'installazione pulita

La guida diceva installazione pulita sul Kingston. Invece il **Kingston con dentro il
Windows 10 del vecchio HP** e' stato acceso sul Ryzen, e poi **aggiornato a Windows 11
in-place** la notte del 01/09/2026 alle 04:01. Prove misurate: `C:\Windows.old` creato
alle 04:01, InstallDate 04:06, build 26200.

**Questa e' la causa della "CPU al 100% fissa"** che lo aveva preoccupato: un Windows
nato su piattaforma Intel i3-3220 acceso di colpo su AM4. WMI Provider Host e Interrupts
al massimo erano driver che cercavano hardware non piu' presente. Il PC sembrava veloce
lo stesso perche' il Ryzen e' potente.
**L'aggiornamento a Windows 11 ha risolto: misurata CPU al 9% a riposo, clock 3401 MHz pieni.**

## Stato misurato il 01/09/2026

- cervello Claude ripristinato: 64 memorie, 169 skill, 3 agenti
- Desktop, Documenti e Download rimessi (oltre 53.000 file)
- 21 programmi su 21 installati, Ableton copiato non reinstallato
- giochi gia' su E:, chipset AMD installato
- Windows **attivato, canale Retail** (non OEM HP: nessun problema di licenza)
- boot tutto sul disco 0 (Kingston, GPT/UEFI): non dipende da E:
- LAN Intel I211: **non e' un residuo Intel**, e' proprio quella della MSI
- fTPM 2.0 attivo, SVM attivo, BIOS 2.J1 del 2023 (regge il 5700X, **non aggiornarlo**)

## Le tre cose ancora aperte

1. **A-XMP non attivo**: la RAM gira a **2133** invece che 3000. Da fare nel BIOS.
2. **Secure Boot spento**: su Windows 11 **Vanguard lo pretende, senza questo Valorant
   non parte** (VAN9001). Se non si attiva, prima disabilitare CSM.
3. **Pompa del Kraken da verificare**: leggere gli RPM nell'Hardware Monitor del BIOS
   (0 RPM = pompa ferma, problema serio) e mettere quell'header su PWM 100% fisso.
   Nel BIOS aveva visto 60 gradi a CPU ferma, che sono alti.

## Da sistemare quando c'e' tempo

- **`C:\Windows.old` occupa 38,6 GB** su C: che ha 59 GB liberi. Cancellandolo si arriva
  a circa 98 GB. Serve solo per tornare a Windows 10 entro 10 giorni: **chiedere prima**.
- Nessuna **immagine di sistema** ancora fatta (passo 9 della guida).
- **Banco di prova non ancora lanciato**: `E:\Paper\banco-di-prova\COMPILA-E-LANCIA.cmd`.
  Da fare **dopo** A-XMP, se no i numeri sono falsati.
- **Alimentatore da chiarire**: la guida del 30/08 dice Sharkoon Rebel P10 550W, il suo
  riassunto dice Cooler Master 500W. Non risolto. Entrambi bastano comunque.
- **RGB del Kraken 120: risolto il 01/09.** Il **Kraken 120 e' l'unico della famiglia
  SENZA cavo USB interno**: NZXT CAM non serve e non lo vedra' mai (misurato: zero
  dispositivi NZXT visti da Windows, ed e' normale su questo modello).
  L'amico aveva ragione sull'adattatore. Collegamenti corretti:
  pompa 3 pin su **PUMP_FAN1**, ventola 4 pin su **CPU_FAN1**, RGB tramite
  l'adattatore **"5V ARGB to NZXT RGB"** (incluso nella scatola, manca) sull'header
  **JRAINBOW** a 3 pin da 5V, freccia allineata al pin 5V.
  **MAI su JRGB a 4 pin da 12V: brucia le luci.**
  Le luci si controllano con **MSI Mystic Light**, non con CAM.
  Essendo la pompa a 3 pin, nel BIOS l'header va in **DC al 100%**, non PWM.
- **La ventola del radiatore non e' quella del Kraken: e' prestata da Alessandro e fa un
  leggero rumore.** Da capire se il rumore e' la ventola (se e' a 3 pin gira sempre al 100%)
  oppure la **pompa con aria dentro** (in quel caso il radiatore e' montato male: la pompa
  non deve mai essere il punto piu' alto del circuito). Collegato ai 60 gradi nel BIOS.
- **Accessori: concordati con Antonio il 01/09/2026, li porta alle 16.** Mancavano
  ventole del case, ventola del radiatore, adattatore RGB NZXT e le viti. In piu' regala
  una **scheda di rete WiFi** (la X470 si dichiara senza sigla AC e infatti misurato:
  nessun WiFi e nessun Bluetooth). Il **controller Corsair NON serve** e non ce l'aveva.
- **Il case va aperto una volta sola**, quando ha i pezzi in mano: ventola sul radiatore
  (CPU_FAN1), due ventole del case (davanti dentro, dietro fuori), adattatore RGB su
  JRAINBOW, scheda WiFi nello slot (verificato: **slot PCIe liberi ci sono**), e controllo
  del cavo pompa su PUMP_FAN1. Il BIOS si fa **dopo**, a case chiuso.
- Su **Windows 10 Valorant partiva senza Secure Boot** ed era corretto: quel requisito
  Vanguard lo impone **solo su Windows 11**. Da ora serve.

Collegato a [[pc-hardware-whyed]], [[pc-nuovo-regola-sicurezza]], [[pc-benchmark-completo]].

## Misure del 01/09/2026 dopo il giro nel BIOS

Scheda confermata **X470 Gaming Pro Carbon AC VER 1.1**, alimentatore **Cooler Master
MWE 500** (non lo Sharkoon), BIOS E7B78AMS.2J1. RAM Corsair XMP 3000 15-17-17-35.

Sistemato: **A-XMP era gia' su Profile 1 ma DRAM Frequency era forzata a mano a 2133**,
e il valore manuale vinceva sul profilo. Messa su Auto: ora **3000 MHz** reali.
**Game Boost disattivato** (bloccava i core a frequenza fissa).
**Pompa spostata da SYS_FAN1 a PUMP_FAN1**, in **DC Mode** perche' il cavo e' a 3 pin.

Letture: CPU **34 gradi** (erano 43), MOS 42, pompa **1468 RPM**, 12V a 12.096.

### Due cose ancora aperte

1. **Secure Boot.** Un briefing esterno consigliava `mbr2gpt` prima di togliere CSM:
   **e' sbagliato e non va fatto.** Misurato: disco 0 gia' **GPT**, Windows avvia gia' in
   **UEFI**, partizione EFI System presente, e `mbr2gpt /validate` fallisce con codice 7
   proprio perche' non c'e' nessun MBR da convertire. Serve **solo** mettere
   BIOS CSM/UEFI Mode su UEFI, salvare, rientrare e attivare Secure Boot.
2. **Ventola del radiatore a 3191 RPM** su SYS_FAN3: e' il doppio del normale per una 120,
   ed e' li' il rumore. **CPU_FAN1 e' vuoto.** Spostarla su CPU_FAN1 con una curva la lega
   alla temperatura CPU e toglie l'header vuoto.

## Manutenzione del 01/09/2026 pomeriggio: aggiornamenti e audio

**Driver video.** Aveva il **560.94, vecchio di un anno**. Installato il **582.66**
(`32.0.15.8266`, data 09/06/2026), firma NVIDIA verificata prima di lanciarlo, con
`-s -clean -noreboot`. Nota che vale per il futuro: la **GTX 1050 e' Pascal**, e NVIDIA
per queste schede pubblica ormai **solo Security Update Driver**, non piu' driver nuovi
per i giochi. **Il 582.x e' l'ultimo ramo che vedra'.** Non cercare driver piu' recenti.

**La latenza audio non era colpa di Ableton.** Era Windows che addormentava la
**Scarlett 2i2** (USB, `VID_1235&PID_8202`). Sistemato:
- **sospensione selettiva USB disattivata** (CA e CC)
- **risparmio energia tolto a 10 dispositivi** via `MSPower_DeviceEnable` in `root\wmi`
- **NetworkThrottlingIndex** da 10 a `0xffffffff`
- **SFIO Priority** del profilo **Pro Audio** da Normal a **High**

**Nahimic tolto di mezzo.** Su questa scheda arriva insieme al Realtek e mette effetti
sul segnale: dannoso con Focusrite e Ableton. Fatto: servizio **fermo e disabilitato**,
**dispositivo virtuale "Nahimic mirroring device" disabilitato**, e soprattutto
l'aggiornamento **"Nahimic - MEDIA - 2.0.1.0" NASCOSTO in Windows Update** (`IsHidden`),
perche' altrimenti **torna da solo**. Se ricompare, e' quello.

**Non e' riuscito**: disattivare i miglioramenti audio sull'endpoint Focusrite via
registro. Le chiavi `MMDevices\Audio\Render\...\Properties` sono protette da ACL e
danno "Accesso al Registro di sistema non consentito" anche da elevato. **Si fa a mano**
in tre clic dalle impostazioni audio.

**Bloatware MSI rimosso**: AiPPT (PixelBloom AI) e Dropbox Redeem Launcher, disinstallati
con i loro uninstaller silenziosi. **MSI Center resta ma e' un guscio vuoto**: dentro non
ha nessun modulo, nemmeno Mystic Light.

**Attenzione su OpenRGB**: e' l'alternativa ovvia a Mystic Light, ma usa **WinRing0** per
l'SMBus e **Riot Vanguard lo blocca**. Su questo PC, che gioca a Valorant, la strada
giusta per le luci resta **Mystic Light dentro MSI Center**. La X470 e' del 2018: se il
modulo nuovo non la rileva, serve il **Mystic Light standalone 3.x**, e va preso **solo
dal sito MSI ufficiale**, mai da Softpedia o aurasync (vedi [[pc-nuovo-regola-sicurezza]]).
`msi.com` risponde **403 a curl** (Akamai): il download va fatto dal browser.

**Programmi aggiornati** (winget): AIDA64 8.35, CPU-Z 2.20.2, VS Code 1.135, Python
3.12.10, .NET Desktop 9.0.19, GameInput 3.4.218, VC++ 2013, WindowsAppRuntime 1.5.9.
