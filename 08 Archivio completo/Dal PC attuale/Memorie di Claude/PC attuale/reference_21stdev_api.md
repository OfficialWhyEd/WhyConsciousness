---
name: reference-21stdev-api
description: "API key di 21st.dev di Edoardo — per cercare componenti, SVG/icone e agent templates per ispirazione"
metadata: 
  node_type: memory
  type: reference
  originSessionId: ba71033c-9ff6-4926-8c5c-b4d23f95ca04
---

**21st.dev API key (rigenerata 2026-07-07):** nel Portachiavi macOS, servizio `21stdev-api-key` (`security find-generic-password -s 21stdev-api-key -w`). Già collegata all'MCP magic in `~/.claude.json` (env API_KEY). La vecchia key `95a2ea…` è morta. Edo ha anche il plugin CLI: `/plugin marketplace add 21st-dev/claude-code-plugin` + `/plugin install 21st@21st`.

Serve per **ispirazione**: cercare componenti React, **SVG/icone**, e i tanti **agent templates** disponibili su 21st.dev. Edoardo la usa spesso e me la incolla a mano i componenti — questa key permette di cercarli direttamente.

**Uso:** API/Magic di 21st.dev (search componenti & icone). La key va SOLO qui in memoria / in file gitignored, MAI nel repo pubblico di WhyChat o altri progetti.

Per pubblicare componenti (non cercarli) c'è invece la CLI: `npx @21st-dev/registry publish ./file.tsx`. Vedi [[reference-cloudflare-deploy]] per il pattern delle key riusabili.
