---
name: acapella-lab-setup
description: "Toolchain audio su E:\\AcapellaLab (separazione stem, misura mix, mastering): come gira sul PC NUOVO, modelli, tempi reali"
metadata: 
  node_type: memory
  type: project
  originSessionId: bffb2548-ac5c-40ad-bcff-00086757c5ed
  modified: 2026-09-02T19:48:39.983Z
---

Installato il 31/07/2026 su `E:\AcapellaLab`. La toolchain e' sopravvissuta al cambio di PC:
i venv funzionano ancora perche' Python 3.12 sta nello stesso percorso.

## ⚠️ 02/09/2026: si lavora sul PC NUOVO, non piu' sull'HP

Misurato oggi, non riportato da altri: **Ryzen 7 5700X, 8 core / 16 thread, 32 GB di RAM,
GeForce GTX 1050**. Tutto quello che era scritto qui sui tempi dell'i3-3220 non vale piu'.

- **torch e' 2.13.0+cpu, `cuda.is_available()` = False.** La separazione gira su CPU anche
  adesso. Con la 1050 la GPU renderebbe poco (VRAM piccola) e il 5700X ha AVX2, quindi
  la CPU va gia' bene: non perdere tempo a installare torch CUDA senza motivo.
- **I modelli erano spariti** (`C:\tmp\audio-separator-models` non esiste piu' dopo il
  cambio macchina). Ora stanno in **`C:\AI\audio-models`**, e il vecchio vincolo del
  "path protetto" non esiste piu' su questo PC.
- ⚠️ **`ffmpeg` non e' nel PATH di sistema.** `audio-separator` muore subito con
  *"FFmpeg is not installed"*. Sta in `E:\AcapellaLab\bin`: ogni script deve fare
  `os.environ["PATH"] = r"E:\AcapellaLab\bin" + os.pathsep + os.environ["PATH"]`.
- ⚠️ **E: e' pieno: 7,5 GB liberi su 932.** Prima di lanciare separazioni in serie,
  controllare lo spazio. I pesi grossi sono `Games` 191 GB, `Download` 169 GB,
  `SteamLibrary` 111 GB, e i tre backup vecchi (`SALVATAGGIO PRIMA DEL REINSTALL` 67 GB,
  `Backup` 72 GB, `Backup_29-08-2026` 30 GB).

**Ambienti Python 3.12 separati:**
- `venv\` — separazione stem: `audio-separator` 0.44.5 + torch 2.13 CPU, onnxruntime 1.28
- `venv_mix\` — mix/mastering: matchering 2.0.6, pedalboard 0.9.24 (host VST3 reali), pyloudnorm, noisereduce, librosa 0.11, matplotlib
- `bin\` — ffmpeg/ffprobe 8.1.2 statici + yt-dlp

## Quali modelli usare, per cosa

- **voce da tenere:** `vocals_mel_band_roformer.ckpt` (SDR 12.6, full-band). Gli MDX-Net
  tagliano a 17,6 kHz, evitarli per un'acapella da ascoltare.
- **strumenti separati:** `htdemucs_6s.yaml` — 6 stem, e a differenza di htdemucs normale
  tira fuori anche **chitarra e piano** separati da "other".
- **batteria pezzo per pezzo:** `MDX23C-DrumSep-aufr33-jarredou.ckpt` — kick, snare, toms,
  hi-hat, ride, crash. E' questo che permette di identificare i singoli campioni.

**LEZIONE CRITICA — job lunghi:** i processi lanciati dagli strumenti Claude Code muoiono
quando la sessione si chiude, *anche* con `Start-Process` (restano nel job object). Per
sopravvivere vanno creati via WMI:
`Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{CommandLine='cmd.exe /c "percorso.bat"'}`
Verificare con l'albero processi che il padre sia `WmiPrvSE.exe`.

`Estrai Acapella.bat` — trascinarci sopra un file audio, fa tutto.

essentia non e' installabile su Windows (nessuna wheel).

Per il lavoro Goya la catena a 3 stadi sta in `E:\Goya\stem\separa.py`, vedi
[[goya-6-beat-ricostruzione]]. Per il mix e le misure c'e' [[agente-mixy]].
