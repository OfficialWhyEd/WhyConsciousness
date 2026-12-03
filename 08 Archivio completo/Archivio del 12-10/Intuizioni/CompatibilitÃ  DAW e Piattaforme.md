# WhyCremisi — Compatibilità DAW e Piattaforme

> Obiettivo: funzionare su ogni DAW esistente, su Mac, Windows e Linux.
> Strategia a tre livelli: getPlayHead() → OSC → MIDI CC.

---

## Il Problema Fondamentale

La maggior parte dei DAW **non supporta OSC nativamente**.
Se dipendi solo da OSC, il plugin funziona con 2-3 DAW su decine.

La soluzione è costruire il supporto a strati:

---

## I Tre Livelli di Comunicazione

### Livello 1 — getPlayHead() `[OGNI DAW, ZERO CONFIG]`

L'API VST3/AU standard espone lo stato del transport direttamente.
**Non richiede nessuna configurazione dall'utente.**

```cpp
if (auto* ph = getPlayHead()) {
    juce::AudioPlayHead::CurrentPositionInfo pos;
    ph->getCurrentPosition(pos);
    // pos.isPlaying, pos.isRecording
    // pos.bpm, pos.timeInSeconds, pos.ppqPosition
    // pos.timeSigNumerator, pos.timeSigDenominator
    // pos.isLooping, pos.ppqLoopStart, pos.ppqLoopEnd
}
```

**Funziona in:** Ableton · Logic · REAPER · FL Studio · Cubase · Nuendo · Studio One · Bitwig · GarageBand · Pro Tools · Reason · e qualsiasi altro DAW VST3/AU compliant.

**Dati disponibili:** play/stop, recording, BPM, posizione in secondi e beats, time signature, loop.

**Limite:** read-only. Non puoi comandare il DAW, solo leggerlo.

---

### Livello 2 — OSC `[DAW compatibili, controllo avanzato]`

Per DAW che supportano OSC, il plugin può **anche scrivere** — cambiare volumi, mutare tracce, settare BPM, ecc.

**Dual-send:** ogni comando viene inviato sia con indirizzi AbletonOSC che REAPER, così funziona con entrambi senza configurazione manuale.

| DAW | Come abilitare | Capacità |
|---|---|---|
| **Ableton Live** | Installa AbletonOSC (script Python) | Controllo totale via Live API |
| **REAPER** | Settings → Control/OSC/web → Add OSC device | Controllo transport + parametri |
| **Bitwig Studio** | Settings → Controllers → OSC | Transport + note + parametri |

**Indirizzi AbletonOSC supportati:**
```
/live/song/get/is_playing      → transport
/live/song/get/tempo           → BPM
/live/song/get/current_song_time → posizione
/live/song/start_playing       → play
/live/song/stop_playing        → stop
/live/track/N/set/volume       → volume traccia N (0-1 lineare)
/live/track/N/set/panning      → pan traccia N (-1 a 1)
/live/track/N/set/mute         → mute
/live/track/N/set/solo         → solo
/live/master_track/set/volume  → volume master
```

---

### Livello 3 — MIDI CC `[futuro, universale per controllo]`

**Ogni DAW** accetta MIDI. Il plugin può generare MIDI CC output che il DAW mappa su parametri.

Questo permetterà di controllare volume, mute, pan su qualsiasi DAW senza OSC — basta creare una mappatura MIDI nel DAW (5 minuti di setup).

**Status:** da implementare. Priorità dopo stabilizzazione OSC.

---

## Matrice Compatibilità

| DAW | OS | Formato | Transport | Controllo tracce | Note |
|---|---|---|---|---|---|
| Ableton Live 10/11/12 | Mac·Win | VST3 | ✅ getPlayHead | ✅ OSC+AbletonOSC | Script Python necessario |
| Logic Pro X/11 | Mac only | **AU** | ✅ getPlayHead | ❌ (futuro MIDI) | Solo AU, no VST3 |
| GarageBand | Mac only | **AU** | ✅ getPlayHead | ❌ | Solo AU |
| REAPER | Mac·Win·Linux | VST3 | ✅ getPlayHead | ✅ OSC built-in | Nessun extra |
| Bitwig Studio | Mac·Win·Linux | VST3 | ✅ getPlayHead | ✅ OSC built-in | Nessun extra |
| FL Studio | Mac·Win | VST3 | ✅ getPlayHead | ❌ (futuro MIDI) | |
| Cubase 12/13 | Mac·Win | VST3 | ✅ getPlayHead | ❌ (futuro MIDI) | |
| Nuendo | Mac·Win | VST3 | ✅ getPlayHead | ❌ (futuro MIDI) | |
| Studio One 6 | Mac·Win | VST3 | ✅ getPlayHead | ❌ (futuro MIDI) | |
| Pro Tools | Mac·Win | AAX* | ✅ getPlayHead | ❌ | *AAX da aggiungere |
| Reason 12 | Mac·Win | VST3 | ✅ getPlayHead | ❌ | |
| Ardour | Linux | VST3 | ✅ getPlayHead | ✅ OSC built-in | |
| LMMS | Linux | VST3 | ✅ getPlayHead | ❌ | |

---

## Formati Plugin

| Formato | Generato | Target | Status |
|---|---|---|---|
| VST3 | ✅ | Ableton·REAPER·FL·Cubase·Studio One·Bitwig | Funzionante |
| AU | ✅ | Logic Pro·GarageBand (macOS only) | Aggiunto 09/05/2026 |
| Standalone | ✅ | Test senza DAW | Funzionante |
| AAX | ❌ | Pro Tools | Da implementare (richiede SDK Avid) |
| CLAP | ❌ | REAPER·Bitwig (futuro) | Pianificato |

---

## Piattaforme Build

### macOS (attuale)
- Compilatore: AppleClang 14
- Target: macOS 10.15+ (Catalina)
- Formato output: VST3 + AU + Standalone
- Testato: ✅ Intel Mac, macOS Monterey 12.x

### Windows (da verificare)
```cmake
# In CMakeLists.txt è già presente:
elseif(EXISTS "C:/Users/[utente]/Desktop/CARTELLE/JUCE")
    set(JUCE_ROOT "C:/Users/[utente]/Desktop/CARTELLE/JUCE")
```
- Compilatore: MSVC 2022 (raccomandato) o MinGW
- CURL: via vcpkg (`vcpkg install curl:x64-windows`)
- Formato output: VST3 + Standalone
- Status: ⚠️ non ancora testato

### Linux (da verificare)
```cmake
# In CMakeLists.txt:
find_package(PkgConfig REQUIRED)
pkg_check_modules(GTK REQUIRED gtk+-3.0)
pkg_check_modules(WEBKIT REQUIRED webkit2gtk-4.1)
```
- Dipendenze: `libgtk-3-dev libwebkit2gtk-4.1-dev libcurl4-openssl-dev`
- Formato output: VST3 + Standalone
- Status: ⚠️ non ancora testato

---

## Setup Guide per AbletonOSC

1. Scarica AbletonOSC da GitHub (Ideoforms/AbletonOSC)
2. Copia la cartella in `~/Music/Ableton/User Library/Remote Scripts/`
3. In Ableton: Preferences → Link/Tempo/MIDI → Control Surface → AbletonOSC
4. Configura Input/Output port → default 11000/11001
5. **Importante:** WhyCremisi usa porta 9001 come target, non 11001
   → Modifica `AbletonOSC/server.py` cambiando la porta di send a 9001
   → oppure configura il plugin per usare porta 11001

---

## Setup Guide per REAPER

1. REAPER: Preferences → Control/OSC/web → Add
2. Mode: OSC (Open Sound Control)
3. Device IP/port: `127.0.0.1:9001` (dove WhyCremisi ascolta)
4. Local listen port: `9000` (dove WhyCremisi invia)
5. Pattern file: lascia default o carica template WhyCremisi

---

*Ultimo aggiornamento: 09/05/2026 — Heartbroken-Claude*
