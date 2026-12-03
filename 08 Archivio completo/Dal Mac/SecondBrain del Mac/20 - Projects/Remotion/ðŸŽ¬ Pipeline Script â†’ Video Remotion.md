# 🎬 Pipeline: Script → Audio → Video Remotion

> Leggi uno script ad alta voce → registra l'audio → Whisper lo trascrive con timestamp → Claude Code genera un progetto Remotion sincronizzato → video finale con motion graphics + tua voce.

---

## 📐 Architettura del flusso

```
script.txt
    ↓
🎙️ Tu leggi (registri audio)
    ↓
registrazione.mp3
    ↓
Whisper (locale, gratis)
    ↓
timestamps.json  ←── parola per parola con secondi precisi
    ↓
Claude Code riceve: script.txt + timestamps.json
    ↓
Genera progetto Remotion
    ↓
npx remotion render
    ↓
🎥 video_finale.mp4  (audio tua voce + motion graphics)
```

---

## 🛠️ Setup iniziale (una tantum)

### 1. Installa Python e Whisper

```bash
pip install openai-whisper
```

> Scarica automaticamente il modello (`small` ~500MB, `medium` ~1.5GB).  
> Gira **completamente offline**, nessun costo.

### 2. Installa Node.js + Remotion

```bash
npm install -g create-video
npx create-video@latest my-video
cd my-video
npm install
```

---

## 📋 Workflow giorno per giorno

### Step 1 — Scrivi lo script

Crea `script.txt` con quello che vuoi dire. Esempio:

```
Oggi parliamo di intelligenza artificiale.
Il primo punto è: come funziona un transformer.
Come vedete nel grafico, l'attenzione è tutto.
```

---

### Step 2 — Registra l'audio

Qualsiasi strumento va bene:
- **Audacity** (gratis, desktop)
- **OBS** (se vuoi anche video)
- **Memo vocale** sul telefono

Salva come **`registrazione.mp3`** nella cartella del progetto.

---

### Step 3 — Trascrivi con Whisper

```bash
whisper registrazione.mp3 \
  --output_format json \
  --language it \
  --model medium \
  --word_timestamps True \
  --output_dir ./
```

Output: `registrazione.json` con struttura tipo:

```json
{
  "segments": [
    {
      "start": 0.0,
      "end": 2.4,
      "text": "Oggi parliamo di intelligenza artificiale.",
      "words": [
        { "word": "Oggi", "start": 0.0, "end": 0.3 },
        { "word": "parliamo", "start": 0.3, "end": 0.7 },
        { "word": "di", "start": 0.7, "end": 0.9 },
        { "word": "intelligenza", "start": 0.9, "end": 1.5 },
        { "word": "artificiale", "start": 1.5, "end": 2.4 }
      ]
    }
  ]
}
```

---

### Step 4 — Dai tutto a Claude Code

Apri Claude Code e scrivi:

```
Ho uno script e una trascrizione con timestamp generata da Whisper.
Voglio che tu crei un progetto Remotion dove:
- L'audio è registrazione.mp3 come traccia base
- Le frasi appaiono a schermo sincronizzate con i timestamp
- Ogni concetto chiave ha una grafica/animazione corrispondente
- Stile moderno, testo grande, sfondo scuro

Ecco lo script: [incolla script.txt]
Ecco i timestamp: [incolla registrazione.json]
```

---

### Step 5 — Render del video finale

```bash
cd my-video
npx remotion render src/index.tsx VideoBase out/video_finale.mp4
```

---

## 🧱 Come funziona Remotion (concetti chiave)

```jsx
import { useCurrentFrame, useVideoConfig, Audio, staticFile } from 'remotion';

export const MyVideo = () => {
  const frame = useCurrentFrame();           // frame corrente
  const { fps } = useVideoConfig();          // es. 30fps

  // Converti secondi → frame
  const secondToFrame = (sec) => Math.round(sec * fps);

  // Esempio: mostra testo quando Whisper dice che appare a 2.4s
  const showText = frame >= secondToFrame(2.4);

  return (
    <div style={{ background: '#0f0f0f', width: '100%', height: '100%' }}>
      
      {/* Audio base = tua registrazione */}
      <Audio src={staticFile('registrazione.mp3')} />

      {/* Testo sincronizzato */}
      {showText && (
        <h1 style={{ color: 'white', opacity: showText ? 1 : 0 }}>
          Intelligenza Artificiale
        </h1>
      )}

    </div>
  );
};
```

---

## 📁 Struttura cartella progetto

```
my-video/
├── public/
│   └── registrazione.mp3       ← il tuo audio
├── src/
│   ├── index.tsx                ← entry point Remotion
│   ├── Root.tsx                 ← composizioni
│   └── scenes/
│       ├── Intro.tsx
│       ├── Punto1.tsx
│       └── Outro.tsx
├── script.txt                   ← il tuo testo
├── registrazione.json           ← output Whisper
└── package.json
```

---

## ⚡ Script di automazione (opzionale)

Crea `pipeline.sh` per fare tutto in un comando:

```bash
#!/bin/bash
AUDIO=$1   # es: ./pipeline.sh registrazione.mp3

echo "🎙️ Trascrizione con Whisper..."
whisper "$AUDIO" \
  --output_format json \
  --language it \
  --model medium \
  --word_timestamps True \
  --output_dir ./

echo "✅ Trascrizione completata: ${AUDIO%.mp3}.json"
echo "📋 Ora vai su Claude Code con script.txt + il JSON generato"
```

Uso:
```bash
chmod +x pipeline.sh
./pipeline.sh registrazione.mp3
```

---

## 🔧 Troubleshooting

| Problema | Soluzione |
|---|---|
| Whisper lento | Usa `--model small` invece di `medium` |
| Timestamp imprecisi | Usa `--model large` per maggiore accuratezza |
| Audio non sincronizzato | Verifica che `fps` in Remotion corrisponda al render (default 30) |
| Whisper non trova Python | Installa con `pip3` e usa `python3 -m whisper` |

---

## 🔗 Link utili

- [Remotion Docs](https://www.remotion.dev/docs)
- [Whisper GitHub](https://github.com/openai/whisper)
- [Whisper modelli disponibili](https://github.com/openai/whisper#available-models-and-languages)

---

## ✅ Checklist per ogni video

- [ ] Script scritto e revisionato
- [ ] Audio registrato (mp3)
- [ ] Whisper eseguito → JSON generato
- [ ] JSON + script inviati a Claude Code
- [ ] Progetto Remotion generato e testato in preview (`npx remotion preview`)
- [ ] Video renderizzato (`npx remotion render`)
- [ ] Video finale controllato

---

*Workflow creato con Claude — aggiornato {{date}}*
