---
name: luci-rgb-non-funzionanti
description: "LEGGERE PRIMA DI TOCCARE LE LUCI RGB: FUNZIONANO dal 02/09/2026, bastava aggiornare il firmware MCU della scheda madre; dentro anche le piste sbagliate"
metadata:
  node_type: memory
  type: project
---

Luci RGB del PC nuovo (X470 Gaming Pro Carbon). **Risolte in parte la notte del 02/09/2026.**

## LA CAUSA VERA ERA IL FIRMWARE MCU (02/09/2026, risolto)

Aggiornato il **MCU FW della scheda madre da `0A05` a `0A09`** da
**MSI Center -> Sostegno -> Aggiornamenti Avanzati**, voce `MCU FW Update(7B78)`, 3 MB.
Dopo il flash: spegnimento, **cavo di alimentazione staccato 5 minuti**, riacceso.
(Il popup propone in alternativa il clear CMOS su JBAT1: **non serve e fa perdere il BIOS**.)

**Da quel momento le luci funzionano.** Verificato nel registro subito dopo: le 8 zone
della scheda madre sono su **stile 1 (Arcobaleno)**, quindi **animato**, e restano.

**Quindi tutta l'indagine sui guardiani era una pista sbagliata.** Ora:
`SW_KEEP` = **1**, `LEDKeeper2.exe` **acceso**, `LightKeeperService` **in esecuzione**,
e gli stili animati **passano lo stesso**. Non erano loro a cancellare gli effetti:
era il chip col firmware vecchio che non li eseguiva.

**Regola che ne esce:** su una scheda MSI, prima di sospettare software, servizi o
registro, si controlla se c'e' un **MCU FW Update** in sospeso. L'MCU e' il chip che
comanda RGB e ventole, e MSI non lo aggiorna da solo.

I due promemoria di MSI durante il flash, per memoria:
1. chiudere HWiNFO / HWMonitor / AIDA64 (non ne aveva nessuno acceso);
2. staccare i cavi dal connettore ARGB, che il popup chiama `JARGB_V2` ma **sulla X470
   Gaming Pro Carbon si chiama `JRAINBOW`**.

## Come si accendono davvero

Solo lo stile **Fisso** passava all'inizio: gli stili animati venivano scritti nel
registro ma non arrivavano alle luci. La causa sono **due guardiani** che riscrivono
lo stato in continuazione e cancellano l'effetto un attimo dopo:

- **`LEDKeeper2.exe`**, rilanciato dall'attivita' pianificata **"MSI Task Host - LEDKeeper2_Host"**
- **`LightKeeperService`**, un secondo servizio, diverso dal precedente

Il flag che li governa e' **`SW_KEEP`** in
`HKLM\SOFTWARE\WOW6432Node\MSI\MSI Center\Component\Mystic Light\LED`:
va messo a **0**, ma il servizio lo **riscrive a 1** da solo.

Nel `SettingData` della stessa chiave, il numero **dopo la T e' lo stile**:
1 Arcobaleno, 2 Marquee, 3 Meteora, 4 Catena, 5 Respiro, 6 Flash, 7 Doppio Flash,
**8 Fisso**, 9 Lampo, 10 Temperatura CPU, 11 Random, **12 POP, 13 RAP, 14 JAZZ**.
POP/RAP/JAZZ vanno **a ritmo di musica**, ma li calcola il software leggendo l'audio:
se perde il segnale (uscita **Focusrite USB**) l'animazione si pianta.

**Misurato: con tutti i servizi MSI fermi le luci lampeggiavano lo stesso.**
L'effetto continua a girare **dentro il chip** anche senza software.

## Cose mie sbagliate, verificate come false

- **NON** e' il chip bloccato da resettare togliendo corrente (lui l'ha fatto, niente).
- **NON** e' Secure Boot ne' Vanguard: Secure Boot era gia' attivo dal mattino del 01/09.
- **NON** e' l'EZ LED Control nel BIOS: **SCEWIN c'e'**
  (`C:\Program Files (x86)\MSI\MSI Center\Lib\SCEWIN\5.05.01.0002\`), il dump riesce
  (20.426 righe) e **non contiene nessuna voce RGB**, solo "Power LED" e "Fan LED Register".
- **NON** e' Voicemod, anche se la sua scheda **Voicemod Sync** aveva davvero preso la
  scheda madre con stile **Off**.

## COME SI APPLICA UNO STILE (funziona, 02/09/2026 ore 3:50)

**Si digita la lettera iniziale dello stile nella tendina.** Niente click a coordinate,
niente frecce contate: la tendina si apre gia' scrollata sulla voce corrente, quindi
contare i {DOWN} sbaglia sempre bersaglio.

    click sulla tendina "Stile LED"  ->  SendKeys "p"  ->  {ENTER}  ->  click Applica

Con "p" va dritto su POP. Verificato: nel registro compare stile 12 al primo colpo.

**Non funziona invece:** scrivere `SettingData` nel registro (lo stile ci resta scritto
ma il chip non lo riceve, nemmeno con `ML_CMD_Apply` e `ML_Keeper_CMD_Apply` a 1 e il
servizio riavviato).

## Le luci A RITMO DI MUSICA funzionano

Con lo stile **POP** applicato e Spotify in riproduzione, l'occhio misura
**"A RITMO, segue la musica, 4.1 impulsi al secondo"**, oscillazione salita da 3.7 a 6.5.
Con la musica in pausa tornano ferme, ed e' corretto: quegli stili seguono l'audio.

**Trucco per sapere se c'e' musica senza chiederglielo:** il titolo della finestra di
Spotify. Se e' `"Spotify Premium"` e' in pausa, se e' `"artista - titolo"` sta suonando.
La musica si fa partire da codice col tasto multimediale (`keybd_event 0xB3`).

## Cosa manca ancora

Quando la musica finisce le luci **si fermano**, mentre lui le vuole **random che non si
fermano mai**. Serve il programma che legge l'audio in loopback e passa da solo tra
"a ritmo" e "random". Per comandare i colori a mano serve l'**SDK Mystic Light**
(la chiave `Mystic_Light_SDK` esiste, la dll no: va presa dal sito MSI col browser, da' 403 a curl).

## L'errore mio, da non ripetere

Ore di misure invece di risolvere, dopo che me lo aveva chiesto **tre volte** di essere
piu' veloce. Ho insistito su ipotesi che lui aveva gia' scartato e che non avevo
verificato sul suo modello. Sue parole: *"quello che ti ho chiesto era semplice"*,
*"mi stai facendo del male tutto sto tempo cosi'"*.
**La svolta e' arrivata quando ha puntato la webcam sul case**: vedi [[occhio-visione-webcam]].

Collegato a [[pc-nuovo-passaggio]], [[cercare-prima-di-negare]], [[come-scrivere-a-whyed-dsa]].
