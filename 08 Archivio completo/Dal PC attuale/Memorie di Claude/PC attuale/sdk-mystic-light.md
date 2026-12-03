---
name: sdk-mystic-light
description: "LEGGERE PRIMA DI PROGRAMMARE LE LUCI: cosa l'SDK MSI permette davvero sulla X470, con i tempi misurati e le funzioni che NON funzionano"
metadata: 
  node_type: memory
  type: reference
  originSessionId: d93cab1d-6f0b-48b9-b24a-80408fc9ad3f
  modified: 2026-09-02T08:52:29.358Z
---

Misurato il **02/09/2026** sulla X470 Gaming Pro Carbon di Whyed. Nessuna di queste
cose sta nella documentazione MSI: sono tutte prove fatte a mano.

## La libreria

`E:\Occhio\sdk\MysticLight_SDK_x64.dll`, presa dalla repo pubblica
`meskill/mystic-light-sdk` (il sito MSI da' **403** ai download automatici).
**Firma verificata**: `Valid`, Micro-Star International.
SHA-256 `[CHIAVE RIMOSSA]`.
**Serve l'amministratore.** Wrapper pronto in `E:\Occhio\mystic.py`.

## Le zone: 8 rispondono, 5 no

`MLAPI_GetDeviceInfo` dice **MSI_MB, 14 led**, ma:

- **zone 0-7** (IO Cover, Mystic Light 1-4, LOGO1, LOGO2, JRGB1) → **rispondono**
- **zone 8-12** (JRAINBOW1, i quattro JCORSAIR) → **sempre -103**, perche' su quegli
  header **non e' collegato niente**. Non e' un bug: e' il case senza strisce.
- zona 13 → rifiuta sempre

Quindi le uniche luci vere sono i **pochi LED della scheda madre**. Per avere luce
vera nel case servono le strisce su JRAINBOW (vedi [[luci-rgb-non-funzionanti]]).

## I tempi, ed e' qui che si decide tutto

| operazione | tempo |
|---|---|
| `MLAPI_SetLedColor` (un colore, una zona) | **660 ms** |
| `MLAPI_SetLedStyle` (uno stile, una zona) | 344-900 ms |
| `MLAPI_SetLedColorEx` | veloce ma **sempre -103**: non supportata |

**Conseguenza: dipingere i colori a mano e' impossibile.** 8 zone × 660 ms = 5 secondi
per fotogramma. Non si segue nessun ritmo. Chi ci prova (io, stamattina) ottiene luci
che sembrano ferme e un log che dice `0.1 aggiornamenti al secondo`.

**La strada giusta: chiedere uno STILE e lasciare che il chip animi da solo.**
Fluido, zero CPU, e non si ferma mai.

## Gli stili che questa scheda accetta

**SI**: `NoAnimation` `Breathing` `Flashing` `Lightning` `Meteor` `Rainbow`
`Random` `Marquee` `Stack`

**NO (-103)**: Steady, DoubleFlashing, WaterDrop, MSI Rainbow, Rainbow Wave,
**Pop, Rap, Jazz**, Play, Movie, Visor, Planetary, Color Shift, Color Wave, Disable.

**Pop/Rap/Jazz non esistono via SDK**: quelli li calcola il software MSI leggendo
l'audio, e si applicano solo dalla sua interfaccia (vedi [[luci-rgb-non-funzionanti]]).

## Altre due porte chiuse

- `MLAPI_SetLedBright` e `MLAPI_GetLedMaxBright` → **-103**: la luminosita' non e'
  regolabile su questa scheda.
- `MLAPI_SetLedColors` (scrittura in blocco) → **access violation** con SAFEARRAY.
- `MLAPI_GetLedName` → **access violation**. I nomi delle zone si leggono invece dal
  registro, in `SettingData` (vedi [[luci-rgb-non-funzionanti]]).

## Trucco che vale sempre

**Per scrivere un colore la zona va prima messa su `NoAnimation`.** Senza quel passaggio
`SetLedColor` risponde -103 e non succede niente. Ed e' il motivo per cui `MLAPI_GetErrorMessage`
va sempre usato: traduce i codici in inglese e fa risparmiare ore
(-103 = *"Requested feature is not supported in the selected LED"*).

Collegato a [[luci-specifica-whyed]], [[luci-rgb-non-funzionanti]], [[occhio-visione-webcam]].
