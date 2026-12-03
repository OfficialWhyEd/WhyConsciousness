---
name: reference-image-gen-gratis
description: "Migliori API di generazione immagini AI gratuite/illimitate (Pollinations, Cloudflare Workers AI FLUX.2) — riusabili in ogni progetto"
metadata: 
  node_type: memory
  type: reference
  originSessionId: ad486fc6-1181-47c8-879c-dbff43cbfa27
---

Generazione immagini AI **gratis** (utile per ogni progetto, non solo WhyCasinò). Classifica onesta al 2026-07-01:

## 1. Pollinations.ai — gratis, SENZA chiave, illimitata, zero setup
- URL diretta: `https://image.pollinations.ai/prompt/<PROMPT_URLENCODED>?width=768&height=1024&nologo=true&model=flux&seed=<n>`
- Fai una GET, torna l'immagine. Modelli: `flux` (qualità), `turbo` (SDXL veloce).
- Limite: throttling su richieste concorrenti/rapide (429) → usare **sequenziale con backoff** (8s,16s…). Non serve chiave.
- Migliore per: partenza istantanea, copertine/sfondi/loghi SENZA volto.

## 2. Cloudflare Workers AI — gratis (free tier giornaliero), serve account Cloudflare (Edo ce l'ha)
- REST: `POST https://api.cloudflare.com/client/v4/accounts/<ACCOUNT_ID>/ai/run/<model>` con header `Authorization: Bearer <WORKERS_AI_TOKEN>` (token con permesso Workers AI). Account ID Edo: `[CHIAVE RIMOSSA]`.
- Modelli immagine forti: `@cf/black-forest-labs/flux-2-dev` (FLUX.2, realistico), `@cf/black-forest-labs/flux-2-klein` (**generazione + EDITING/img2img**), `@cf/black-forest-labs/flux-1-schnell` (veloce), `@cf/leonardo/phoenix-1.0` (prompt adherence), SDXL/SDXL-lightning.
- ⭐ `flux-2-klein` fa **image-to-image/editing** → path GRATIS per fedeltà del volto (img2img da foto reale), alternativa a Nano Banana (che invece richiede billing).
- `npx wrangler ai models` elenca tutti i modelli.

## 3. Alternative (terzo motore / fallback)
- HuggingFace Inference API (free tier, serve token gratis): FLUX.1-schnell, SDXL.
- Together AI: FLUX.1-schnell free endpoint (serve key).
- ❌ Google Imagen/Nano Banana via Gemini: free tier ha quota IMMAGINI = 0 → serve BILLING.

## Strategia consigliata
Per velocità + mix qualità: **Pollinations + Cloudflare Workers AI in parallelo** (motori/infra diversi → più throughput e varietà). FLUX.2 è il modello free migliore ora. Per volti fedeli usare EDITING/img2img (Cloudflare flux-2-klein o Nano Banana con billing). Collega a [[project-whycasino]] [[reference-cloudflare-deploy]].
