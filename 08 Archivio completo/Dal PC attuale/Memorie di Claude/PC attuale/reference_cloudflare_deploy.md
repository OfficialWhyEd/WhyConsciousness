---
name: reference-cloudflare-deploy
description: Token Cloudflare riusabile (nel Portachiavi) per deployare Worker da CLI su altri siti
metadata: 
  node_type: memory
  type: reference
  originSessionId: 1c621dae-2b50-4965-a702-8c04044343be
---

Per pubblicare **Cloudflare Workers** da terminale (utile per ogni sito che ha bisogno di un proxy AI o backend serverless) senza il login OAuth interattivo, c'è un **API token riusabile**.

- **Dove sta:** Portachiavi macOS (cifrato), NON in chiaro. Servizio `cloudflare-workers-deploy-token`, account `officialwhyed`.
- **Recuperarlo:** `security find-generic-password -s cloudflare-workers-deploy-token -w`
- **Usarlo con wrangler (non-interattivo):**
  ```bash
  export CLOUDFLARE_API_TOKEN=$(security find-generic-password -s cloudflare-workers-deploy-token -w)
  npx --yes wrangler deploy
  printf '%s' 'IL_SEGRETO' | npx --yes wrangler secret put NOME_SECRET
  ```
- **Permessi del token:** Account → Workers Scripts: Edit (+ Account Settings: Read).
- **Account Cloudflare:** id `[CHIAVE RIMOSSA]`, sottodominio workers.dev = `officialwhyed` → i Worker stanno su `https://<nome>.officialwhyed.workers.dev`.
- **macOS 12 (Monterey):** wrangler dà un warning "unsupported", ma il **deploy funziona** lo stesso (è solo upload via API). Il `wrangler login` OAuth invece NON funziona da ambiente non-interattivo → usare sempre il token.

Mai mettere il token nelle repo. Primo uso: [[project-wavescheck]] (proxy Groq `wavescheck-ai`). Vedi anche [[project_screenpipe]] per il contesto visivo.
