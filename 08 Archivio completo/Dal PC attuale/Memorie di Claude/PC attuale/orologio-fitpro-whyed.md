---
name: orologio-fitpro-whyed
description: L'orologio fitness di Whyed identificato il 22/08/2026, famiglia FitPro D20/Y68, chip Telink, cosa si puo e non si puo farci
metadata:
  type: project
---

Il 22/08/2026 Whyed ha collegato al PC un orologio fitness di cui non ricordava il nome,
chiedendo di identificarlo e di farci "qualcosa di molto personale".

**Identificato dalle foto: famiglia FitPro** (i cloni cinesi Apple Watch venduti come
`D20`, `Y68`, `D20s`, `116 Plus`, `T500`). App ufficiale **FitPro**
(`cn.xiaofengkj.fitpro`). Cassa alluminio, schermo circa 1.3-1.44 pollici,
un solo tasto touch, watchface a tre archi colorati, schermate SpO2 / BPM / MMHG.
**Modello preciso non ancora confermato**: serve il nome BLE letto dal telefono.

**La prova che chiude il caso del "non si vede sul PC"**: sotto il cinturino c'e una
**spina USB maschio integrata con SOLO 2 contatti dorati** (visibile in foto).
Due contatti = VBUS e GND. Per i dati servono anche D+ e D-, cioe 4 contatti.
Quindi non e un difetto ne un driver mancante: **quell'attacco e fisicamente
solo alimentazione**. Nessuna porta e nessun hub lo fara mai comparire.

**Dentro c'e un Telink TLSR8232** (BLE 5.0, 512 KB flash, 16 KB RAM, QFN 24 pin).
NON e un Nordic nRF52, quindi **tutto il filone atc1441 / InfiniTime / DaFlasher
non si applica**.

**Firmware custom: SI, ma solo via filo.** Correzione del 25/08/2026: prima qui
c'era scritto che era impossibile, e non e vero. Whyed ha insistito e aveva ragione.

- **Via OTA / BLE = si brucia.** Chi ci ha provato con l'SDK Telink ha brickato
  l'orologio senza ritorno: https://xor.co.za/post/2022-11-30-hacking-smartwatch/
- **Via SWS = si recupera sempre.** SWS e un ingresso a filo singolo che parla al
  chip anche quando il firmware dentro e morto. Il QFN24 non ha pin di reset, ma
  non serve.
- Sul PCB del Y68 i pad sono gia serigrafati: **SWS, GND, RXD, TXD, 3V3**.
- **REGOLA ANTI-BRICK: prima il dump dei 512 KB originali, poi si scrive.** Con il
  backup piu SWS collegato il brick non esiste piu.
- Stesso chip e stessa procedura di **rbaron/m6-reveng** (banda M6), che ha gia
  mappato i pin SPI del display: MOSI, CLK, RS/DC, CS, RST.
- Programmatori open: **pvvx/TLSRPGM** (ESP8266/ESP32) e **pvvx/TlsrComSwireWriter**
  (USB-seriale). Il blue pill funziona ma da problemi di negoziazione velocita.
- Display 1,44" SPI, probabile ST7735S o ST7789. Con firmware proprio si controlla
  ogni pixel: la mascotte a due occhioni e fattibile, sono rettangoli stondati
  disegnati diretti sullo schermo. Niente framebuffer, 32 KB non entrano in 16 KB.
- Rischi veri, in ordine: **aprire la cassa** (vetro incollato, irreversibile), la
  **protezione di lettura** se il produttore l'ha attivata (si scopre al primo
  dump, prima di scrivere niente), saldare su pad piccoli. Il chip in se si salva.

**La strada che invece funziona: Gadgetbridge.** Supporta ufficialmente FitPro
(https://gadgetbridge.org/gadgets/wearables/fitpro/), non serve l'app della marca.
Funzionano notifiche con icone, chiamate, controllo musica, trova telefono,
8 sveglie, meteo, passi in blocchi da 5 minuti, sonno in blocchi da 15 minuti.
Esporta tutto in un **database SQLite** portabile sul PC.

⚠️ **I dati sanitari di questo orologio non valgono niente.** La documentazione di
Gadgetbridge stessa dice che le misure sono "divertenti" e che il contapassi
**conta parecchi passi in piu**. Chi ha aperto un esemplare ha trovato che il
sensore cardiaco **non era un vero PAH8002**. La "pressione in MMHG" e inventata dal
software. Da usare quindi come **giocattolo programmabile e display al polso**,
mai come misura di salute.

**Ostacolo lato PC**: il Bluetooth di questo PC e 1.2 senza BLE, quindi il ponte
deve essere il telefono Android, non il PC. Vedi [[pc-hardware-whyed]].

Prima di trasformare questo in un cantiere vero, applicare [[ultimo-metro-conversione]].
