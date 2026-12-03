---
name: project-video-ai-generation
description: Workflow per generare clip video AI gratis (Veo 3.1 / LTX) e montarle in HyperFrames
metadata: 
  node_type: memory
  type: project
  originSessionId: c02e892b-93e9-4095-bcda-ad24b97cd6dd
---

Workflow video di Edo: **generare clip con AI → montarle in HyperFrames**.

Le clip AI vengono scaricate come `.mp4` e usate come media/asset dentro [[project_hyperframes]] per il montaggio finale (HyperFrames tratta i video come media playback).

## Generatore di clip — stato reale (giugno 2026)
NON esiste "gratis + illimitato + qualità top + API": c'è sempre un compromesso.
- **Veo 3.1 — NON gratis/illimitato.** API (Gemini/Vertex/fal/Replicate) = a pagamento a secondo (~$0.15/s Fast, $0.40/s Standard), nessun free tier. AI Studio dà solo test limitato. Consumer: AI Pro $19.99/mese = 3 video/giorno. Buona qualità ma costa. ❌ non rientra nella regola di Edo "gratis e illimitato".
- **Open source (Wan 2.2 / LTX-Video / HunyuanVideo)** — Apache 2.0, davvero illimitati, no watermark, commerciale ok, **scriptabili via API/script**. Servono 24GB+ VRAM → NON sul Mac di Edo. Via **Google Colab** (GPU gratis a tempo, con limiti di sessione). Questa è l'unica via "gratis + illimitato + automazione".
- **LTX Studio web** — free = 800 crediti una tantum, non si rinnovano, solo uso personale. Solo per provare.

## STRATEGIA SCELTA (2026-06-19)
**Uso primario = MOTION GRAPHICS.** Quindi il motore principale è [[project_hyperframes]] (skill motion-graphics: kinetic typography, conteggi, grafici, logo sting — gratis/illimitato per definizione, niente crediti). I generatori AI servono SOLO per clip realistiche/cinematiche da inserire come ingrediente nel montaggio.

Logica mix per le clip AI realistiche:
- **Veo free** (Google AI Studio / Flow) → per la clip "wow"/realistica finché ci sono generazioni gratis (poche/giorno).
- **Veo esaurito → fallback Wan 2.2 / LTX-Video su Colab** (illimitati, gratis), in base a cosa serve.
- Tutte le clip → `.mp4` → montaggio in HyperFrames.

**How to apply:** se Edo chiede "un video"/motion graphics → parti da HyperFrames, non dai generatori AI. Proponi clip AI solo se serve footage realistico.

## Vincoli hardware
Mac Intel i7-4770HQ, grafica integrata, macOS 12.7.6 → **nessuna generazione AI in locale**. Solo cloud/browser. (LTX-Desktop.app è arm64-only = non installabile su questo Mac, dmg da cancellare.)

**Why:** Edo credeva LTX fosse illimitato; in realtà ha crediti limitati. Veo 3.1 è più potente E più gratis sul suo hardware.
**How to apply:** Per nuove clip AI proponi Veo 3.1 via Google AI Studio; LTX come ripiego. Montaggio sempre in HyperFrames.

⚠️ Pipeline end-to-end (genera → importa in HyperFrames) NON ancora testata al 2026-06-19 — verificare al primo video vero e aggiornare questa memoria.
