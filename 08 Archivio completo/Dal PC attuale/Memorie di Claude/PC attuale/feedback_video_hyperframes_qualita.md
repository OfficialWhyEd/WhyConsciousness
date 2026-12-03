---
name: feedback-video-hyperframes-qualita
description: "Il video ADHD-hyperfocus era visivamente brutto — evitare cream/light background, emoji, web UI patterns in HyperFrames"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: a8e67085-221a-417d-b3a1-c851ce55bc70
---

Il primo tentativo del video ADHD-hyperfocus (compositions/adhd-hyperfocus/index.html) era oggettivamente brutto nonostante lint clean e audio buono. Solo la voce e la spiegazione erano buone.

**Why:** Il design cream/light background + emoji illustrative + ghost words + accent bars era un pattern web UI, non cinematografico. Tradiva le regole di video-composition.md che dicono: "Two focal points minimum. Fill the frame. Anchor to edges. Split frames."

**How to apply:** Per video HyperFrames:
- Background sempre dark (nero assoluto o dark purple profondo) — mai cream/light
- Mai emoji come "illustrazioni" — usare elementi grafici veri (SVG, CSS shapes, tipografia oversized)
- Mai il pattern "small italic gray intro + large bold dark keyword" su sfondo chiaro — è web, non video
- Le scene devono essere cinematic: dati visivi, grafici, testo grande che riempie il frame
- Riferimento stilistico: Video 2 analizzato (dark cinematic B&W documentary, monospace, redacted boxes)
- Ispirarsi alla palette dell'analisi neuropsicologica: void nero, rosso #b91c1c, bianco, tipografia Inter/Crimson Pro
