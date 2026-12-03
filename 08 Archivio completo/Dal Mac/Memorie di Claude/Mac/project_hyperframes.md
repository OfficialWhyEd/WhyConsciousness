---
name: Progetto HyperFrames
description: HeyGen HyperFrames installato in ~/Documents/HyperFrame — alternativa/complemento a Remotion per video programmabili
type: project
originSessionId: a3995eca-49bd-415a-a3e1-897df29c16fc
---
HyperFrames è un monorepo open source di HeyGen per creare video programmabili con React.

**Cartella:** `~/Documents/HyperFrame`
**Repo originale:** https://github.com/heygen-com/hyperframes (nota: URL typo comune "hyperframese")

**Package manager:** Bun (bun.lock, NON npm/yarn)
**Package principali:**
- `@hyperframes/core` — engine core
- `@hyperframes/studio` — UI studio (simile a Remotion Studio)
- `@hyperframes/player` — player React embeddable
- `@hyperframes/producer` — rendering/produzione
- `@hyperframes/cli` — CLI per render
- `@hyperframes/engine` — motore animazioni
- `@hyperframes/shader-transitions` — transizioni GPU shader
- `@hyperframes/aws-lambda` — rendering cloud su Lambda

**Comandi chiave:**
- `bun install` — installa dipendenze (dalla root del monorepo)
- `bun run build` — builda tutti i pacchetti
- `bun run dev` / `bun run studio` — avvia lo studio in dev mode
- `bun run test` — esegue tutti i test

**Why:** Installato come alternativa/complemento a Remotion per esplorare video programmabili con HeyGen.
**How to apply:** Usare Bun (non npm) per tutti i comandi. Lo studio è analogo a Remotion Studio.
