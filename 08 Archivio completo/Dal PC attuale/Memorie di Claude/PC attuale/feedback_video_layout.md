---
name: Layout standard video Remotion
description: Regola fondamentale per tutti i video: layout due zone, animazioni sopra, testo sotto, mai sovrapposti
type: feedback
originSessionId: fa8b4d70-c260-4399-8e39-6103586f6a44
---
Layout a due zone è **obbligatorio** per tutti i video Remotion:

- **Zona animazioni** (top): altezza ~680px su 1080, centrata in `AZ_CY ≈ 310`. Contiene tutte le motion graphics / B-roll che illustrano visivamente il contenuto del parlato.
- **Zona testo** (bottom): altezza ~360px (y: 720–1080). Contiene SOLO la trascrizione kinetic typography.
- **Separatore** a y≈700: linea `rgba(255,255,255,0.08)`.
- **Mai sovrapporre** testo e animazioni. Questo è stato il problema principale nei tentativi precedenti.

Il testo in basso deve essere **dinamico, fluido e sinuoso**:
- Ogni parola entra con spring fisico pronunciato (rimbalzo, da sotto)
- Onda sinusoidale sottile applicata alla Y di ogni parola basata sulla posizione `i` → effetto "wave"
- La parola attiva scala leggermente (1.08×) e pulsa/respira con `sin`
- Il blocco testo fluttua verticalmente con drift sinusoidale molto lieve
- Transizioni fluide, non scatti

**Why:** Il testo statico sembra morto. Edoardo vuole che tutto sia vivo, dinamico, cinematografico.

**How to apply:** Sempre in tutti i video futuri. Non fare layout con testo centrato su tutto lo schermo. Non fare B-roll sopra al testo.
