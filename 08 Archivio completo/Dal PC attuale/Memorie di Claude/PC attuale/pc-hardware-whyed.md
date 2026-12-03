---
name: pc-hardware-whyed
description: Configurazione hardware del PC di Whyed e limite CPU che causa il lag su Valorant
metadata: 
  node_type: memory
  type: reference
  originSessionId: e72898e9-6e3a-44c0-bac3-b984855d4d0f
  modified: 2026-08-18T20:45:53.545Z
---

PC desktop `DESKTOP-HMDEI3O`, Windows 10 Home 19045:
- **È un HP Pavilion p6-2300el** (OEM), scheda madre **Foxconn 2ADA** = *Joshua-H61-uATX*, chipset **H61**, socket **LGA1155**, BIOS AMI 8.20 del 01/08/2015, **alimentatore 300 W**, 2 slot RAM (max 16 GB), DDR3-1600 in dual channel.
- CPU **Intel i3-3220** (2 core / 4 thread, 55 W, 2012) — è il collo di bottiglia reale: satura al 100% su Valorant. Il lag in game **non** è più un problema di disco.
- **07/08/2026: Whyed sta pensando di comprare una CPU nuova** (prima aveva detto che non poteva comprare niente — la regola "non proporre hardware" **non vale più per la CPU**). Compatibilità verificata: la 2ADA regge Sandy/Ivy Bridge **fino a 95 W**, e l'**i7-3770** (4c/8t, 77 W) è confermato funzionante su questa scheda in macchine HP. Margine di alimentazione ok: GTX 1050 = 75 W dallo slot, senza connettore aggiuntivo. Alternative: i5-3570 (4c/4t, più economico), i7-3770S (65 W, se si teme il dissipatore OEM). **Il dissipatore di serie è tarato su 55 W: da tenere d'occhio le temperature dopo il cambio.**
- **08/08/2026 — rischio BIOS escluso**: l'i3-3220 già montato *è* Ivy Bridge, quindi il microcode 3ª gen è già nel BIOS 8.20 e non serve nessun aggiornamento per passare a i5-3470/3570 o i7-3770. Gli **Xeon E3 v2 sono invece da evitare** (i BIOS OEM HP non ne hanno il microcode). Prezzi rilevati in Italia: i5-3470 ~25-34 €, i5-3570 ~29-40 €, i7-3770 ~48-60 €, i7-3770S ~80 €. Nessuna CPU si vende con pasta termica preapplicata: va comprata a parte (Arctic MX-4 4 g ~9 €). **Whyed abita a Elmas (CA)**: ha vicino Euronics (Via San Giorgio 3, Elmas), Trony al FASS Shopping Center di Elmas e Trony a I Fenicotteri (Cagliari) — utili solo per pasta termica/accessori, non vendono CPU LGA1155. Preferisce **pagare in contanti**: Amazon "Paga in Contanti" o Subito.it a mano.
- **Rete misurata 08/08/2026**: Ethernet 1 Gbps via cavo, **51,2 Mbps** in download, latenza 26-36 ms → cloud gaming (GeForce NOW) pienamente utilizzabile a 1080p60. RAM 8 GB ma **solo 2,5 GB libera a riposo — da indagare**. Spazio libero: C: 25,5 GB, E: 52,1 GB (Apex ne vuole 75 → in locale non ci sta senza pulizia).
- GPU GTX 1050
- C: Kingston SA400S37240G SSD SATA 224 GB (sistema) — solo ~26 GB liberi
- E: Samsung SSD 870 EVO 1TB SATA (backup/giochi, VALORANT ~77 GB qui)
- Disco TOSHIBA MQ04ABF100 HDD 1TB, più una USB 14 GB
- D: partizione UBUNTU 24_0 (14,4 GB) → all'avvio compare il menu GRUB per scegliere Ubuntu/Windows
- Le porte USB3 non funzionano
- Usa il PC anche per audio (REAPER, plugin Waves/iZotope/IK) — le cose audio sul Desktop sono da conservare

## 18/08/2026 — rilevazione fresca e la scoperta che cambia la priorità

Misurato dopo **47,4 ore di accensione** (paper `E:\Paper\Cosa-Entra-In-Questo-Case.pdf`, 16 pagine).

**LA COSA NUOVA: il limite non è solo la CPU, è anche la RAM, e la RAM viene prima.**
Il **commit charge è 7781 MB su 8151 fisici (95,5%) a gioco chiuso**, e il pagefile ha toccato un
**picco di 5653 MB**. Tutto il lavoro del guardiano serve a tamponare questo. Per settimane ho
guardato solo la RAM *libera* e ho concluso «è la CPU»: era metà della verità.
**Priorità corretta: prima il kit 2×8 GB DDR3-1600 (20-35 €), poi l'i7-3770 (48-60 €).**
Il BIOS dichiara **16384 MB come massimo supportato** — è la scheda stessa a dirlo.
⚠️ Gli slot sono **2 e sono pieni**: si sostituisce, non si aggiunge.

Valori rilevati, diversi dalle note precedenti:
- **C: 125,5 GB liberi** su 223,6 (erano 25,5) · **E: 94,4 GB liberi** su 931,5 (erano 52,1)
- RAM libera **3855 MB** dopo due giorni accesi — il guardiano regge davvero, verificato a distanza
- Moduli: **Corsair CMV4GX3M1A1600C11 + Micron 8JTF51264AZ-1G6E1**, due marche diverse, 4 GB ciascuno
- Driver GPU **32.0.15.6094 del 14/08/2024** (la vecchia nota «582.66 del 09/06/2026» è sbagliata)
- Pagefile su E: 16384 MB fissi, in uso 1575, **picco 5653**
- Un `SABRENT SCSI Disk Device` da 0 GB compare fra i dischi: box esterno non collegato

**GPU: non comprarla.** In partita la GTX 1050 sta al **15,3%** e la VRAM al 29,6% (era 93% a luglio).
L'unica compatibile sarebbe la **GTX 1650** (75 W, senza connettore, 70-90 €) ma **non va comprata
prima di aver rimisurato con la CPU nuova**.

Altri vincoli confermati: alimentatore 300 W basta per i7-3770 + GTX 1050/1650; **niente schede video
con connettore 6/8 pin**; monitor 60 Hz (inutile un 144 Hz finché i frame non superano i 60);
nessun SSD in più serve (coda disco 0,1); **pasta termica da comprare a parte (~9 €)** e dissipatore
aftermarket (15-20 €) **solo se dopo il cambio CPU si superano gli 80 °C**.

Vedi [[pc-riparazione-ntfs]] e [[agente-whyrig]].

## 22/08/2026 — il Bluetooth del PC è Bluetooth 1.2 e NON ha BLE

Scoperto provando a far vedere al PC un orologio fitness. Il dongle è
`USB\VID_0A12&PID_0001`, dichiarato "Generic Bluetooth Radio", **Cambridge Silicon Radio**:
un clone CSR fasullo, di quelli venduti come "4.0" ma che dentro sono vecchi.

Valori letti da `Get-PnpDeviceProperty`:
- `RadioLmpVersion = 1` → **Bluetooth 1.2** (BLE arriva solo con la 4.0)
- `RadioIsCentralRoleSupported = False` → **non può fare da master BLE**, cioè non può
  connettersi a orologi, cuffie moderne, sensori, tag
- Nessun `Bluetooth LE Enumerator` fra i dispositivi PnP

**Conseguenza pratica, da ricordare sempre**: qualsiasi cosa parli **BLE**
(smartwatch, fitness band, smart ring, tag, sensori, ESP32 in modo BLE)
**non sarà mai visibile da questo PC**. Una scansione Bluetooth qui trova solo roba
BT classico: l'unica cosa rilevata è la **TV LG OLED65C34LA**.

Rimedio se serve davvero: dongle BLE vero con chip **Realtek RTL8761B**
(circa 8-12 €, plug and play su Windows 10). Non ricomprare un "CSR 4.0" generico:
è quasi sempre lo stesso clone.

Nota separata ma della stessa famiglia: **gli orologi fitness in carica non passano dati
via USB**. Il cavetto magnetico ha solo i pin della corrente, quindi collegarlo a una porta
o a un hub non lo fa comparire in nessun modo. Verificato: zero dispositivi nuovi,
e zero installazioni nel log setupapi dopo il 13/08.

## 25/08/2026 — le 2 porte USB 3.0 davanti: e un guasto FISICO, non software

Il PC e un **HP Pavilion p6-2300el**, scheda madre **Foxconn 2ADA**, BIOS 8.20 del 2015.

Le uniche porte USB 3.0 sono le **due blu sul pannello davanti**. Dietro non ce ne sono.
Sono servite da un **Texas Instruments xHCI** (`PCI\VEN_104C&DEV_8241&SUBSYS_2ADA103C`),
driver `oem8.inf` v1.0.0.6 del 17/07/2015, che pero usa il servizio Microsoft `USBXHCI`.

**Perche il software e escluso, provato il 25/08:**
- `ProblemCode = 0`, servizio `USBXHCI` **in esecuzione**
- `USBXHCI.SYS` (620.472 byte, 14/08/2026) si legge **per intero** senza errori
- **Windows e stato reinstallato da zero il 12/08/2026 e le porte sono morte lo stesso**

Quest'ultimo e il punto: un sistema operativo nuovo di zecca non le ha risuscitate.
Quindi non e driver, non e registro, non e la corruzione NTFS.

**Restano solo il cavo del pannello frontale, il suo connettore da 19 pin sulla scheda
madre, o la schedina dietro le porte.** Per guardarci: PC spento e staccato dalla
corrente, due viti a manopola sul fianco sinistro, cavo grosso dal pannello davanti
a una presa blu marcata `USB3`.

⚠️ **Errore mio da non ripetere:** avevo concluso "non e il cavo" perche l'hub radice
3.0 non aveva mai enumerato niente. Falso ragionamento: **tutti** i dispositivi USB
risultano installati il 12/08/2026 07:26, cioe nati con Windows nuovo. L'assenza di
storia non provava niente. Controllare sempre `DEVPKEY_Device_FirstInstallDate`
prima di trarre conclusioni dalla cronologia PnP.

Nota: i 6 dispositivi USB falliti nel registro (`descrittore non riuscito`,
`impostazione non riuscita`) **non stanno sulle porte frontali**: i genitori sono
`VID_2109` (hub VIA Labs, il suo hub esterno) e `VID_1A40` (hub Terminus). Sono
problemi dell'hub esterno, questione separata.

### 25/08/2026 — cosa e stato provato sulle USB3, e ha fallito

Sessione con Claude Code lanciato **da terminale amministratore** (senza elevazione
non si fa niente di questo: `pnputil` risponde accesso negato, e il classificatore
blocca sia `Start-Process -Verb RunAs` sia la modifica di `settings.json`).

Fatto davvero, in ordine:

1. `pnputil /export-driver oem8.inf` → backup in
   `C:/Users/[utente]\Manutenzione\driver-TI-usb3-backup` (4 file: `tixhcifilters.inf`,
   `TIxHCIufilter.sys` 39.032 B, `TIxHCIlfilter.sys` 34.424 B, il .cat).
2. `pnputil /delete-driver oem8.inf /uninstall /force` → "Pacchetto driver eliminato".
3. `pnputil /scan-devices`.
4. `Disable-PnpDevice` + `Enable-PnpDevice` sul controller (ciclo a caldo).

Risultato: il controller ora e **`usbxhci.inf`, Microsoft 10.0.19041.5794**,
`UpperFilters` e `LowerFilters` **vuoti**, i due .sys **cancellati dal disco**,
stato OK e ProblemCode 0. **Le porte continuano a non vedere niente**: chiavetta
inserita, zero figli sotto `USB\ROOT_HUB30\5&39C9CA1E&0&0`, zero dischi USB.

⚠️ **Non riprovare la via software.** Windows nuovo, driver Microsoft pulito, nessun
filtro, ciclo di alimentazione: quattro prove indipendenti, tutte negative.
**Resta solo il pannello frontale** (cavo, connettore 19 pin, schedina dietro le porte,
o un polyfuse bruciato sulla scheda madre).

Dettaglio emerso solo a filtro rimosso: il nome vero e **"USB 3.0 eXtensible 0.96"**,
cioe il chip implementa una **bozza pre-1.0** dello standard xHCI. Spiega perche TI
ci aveva messo sopra due filtri.

Se un giorno serve rimettere il driver TI: il backup e ancora li.
Unica prova gratis rimasta: **riprovare la chiavetta dopo un riavvio fatto per altri
motivi** (non riavviare apposta, e gia stato ciclato a caldo senza effetto).
