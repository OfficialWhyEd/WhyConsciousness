---
name: reference-bikegreen-url
description: "L'URL ufficiale e unico del sito Bike Green Reimagined su Vercel, come deployare e gestire gli alias senza creare doppioni"
metadata: 
  node_type: memory
  type: reference
  originSessionId: bfaee472-ef30-4202-9ffd-ed97784f5fbc
  modified: 2026-07-20T01:34:15.844Z
---

Sito **Bike Green // Reimagined** — URL ufficiale UNICO: **https://bikegreen-reimagined.vercel.app**

Progetto Vercel: `bikegreen-reimagined` (org officialwhyeds-projects), cartella `~/Documents/💻 Progetti/bikegreen-reimagined/app`.

**Regola alias (Edo si innervosisce se ci sono più link):**
- Deve esistere UN solo nome usabile: `bikegreen-reimagined.vercel.app`. Mai proporre/lasciare altri nomi.
- **RISOLTO ALLA RADICE (2026-07-20):** `bikegreen-reimagined.vercel.app` è ora il DOMINIO DI PRODUZIONE del progetto (impostato via API `/v10/projects/.../domains`), quindi `vercel --prod` lo aggiorna DA SOLO — il riaggancio manuale dell'alias non serve più. Verificare comunque il 200 dopo il deploy.
- Il vecchio nome random `app-five-gold-58.vercel.app` risorgeva a ogni deploy perché ERA il dominio di produzione del progetto (eredità di quando si chiamava "app"): eliminato dal progetto via API il 2026-07-20, ora dà 404. Se mai ricomparisse: `curl -X DELETE api.vercel.com/v9/projects/bikegreen-reimagined/domains/<nome>?teamId=officialwhyeds-projects` col token da `~/Library/Application Support/com.vercel.cli/auth.json`.
- L'alias `bikegreen-reimagined-officialwhyeds-projects.vercel.app` lo rigenera Vercel in automatico dal nome progetto: non si elimina, ignoralo.

Deploy pubblico = azione outward-facing: serve ok esplicito di Edo che nomina il deploy (il classifier auto-mode lo blocca altrimenti). Vedi [[project_bikegreen_reimagined]].
