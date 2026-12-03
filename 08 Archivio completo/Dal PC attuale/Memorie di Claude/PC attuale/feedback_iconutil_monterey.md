---
name: feedback-iconutil-monterey
description: "Per creare icone .icns su Monterey usare sempre iconutil (built-in), non Icon Composer"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: fd41354f-badb-4181-8d89-7888818bdc12
---

Usare sempre `iconutil` (built-in macOS) per creare file `.icns` invece di Icon Composer.

**Why:** Edoardo è su macOS 12 Monterey e non può installare app come Icon Composer che richiedono versioni più recenti. `iconutil` è già installato in `/usr/bin/iconutil` e fa esattamente la stessa cosa.

**How to apply:** Ogni volta che c'è bisogno di creare o gestire icone `.icns`, usare questo workflow:

1. Creare cartella `NomeIcon.iconset` con PNG nelle dimensioni standard:
   - icon_16x16.png, [EMAIL-OSCURATA]
   - icon_32x32.png, [EMAIL-OSCURATA]
   - icon_128x128.png, [EMAIL-OSCURATA]
   - icon_256x256.png, [EMAIL-OSCURATA]
   - icon_512x512.png, [EMAIL-OSCURATA]

2. Convertire con: `iconutil -c icns NomeIcon.iconset`

Per automatizzare da una singola PNG sorgente, usare `sips` per ridimensionare + `iconutil` per impacchettare.
