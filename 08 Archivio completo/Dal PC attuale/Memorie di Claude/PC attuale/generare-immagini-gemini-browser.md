---
name: generare-immagini-gemini-browser
description: "METODO FISSO PER GENERARE IMMAGINI - Gemini dal browser Chrome sul suo account, non API, non disegno a mano"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 29d624db-0632-4ac2-8a3f-4225ef7f1e4c
  modified: 2026-08-25T18:01:12.475Z
---

**Per generare qualsiasi immagine si usa Gemini dal browser, sul suo account.** Deciso da lui il 25/08/2026: "ricordati che faremo sempre così che gemini è assurdo".

**Come:**
1. `mcp__claude-in-chrome__tabs_context_mcp` con `createIfEmpty: true`
2. `navigate` su `https://gemini.google.com/app` (è già loggato come Edoardo)
3. click sulla barra, `type` del prompt **su una riga sola** (i ritorni a capo non mandano il messaggio)
4. Invio NON manda: bisogna cliccare la freccia blu del pulsante invio
5. la generazione richiede 20-30 secondi, poi l'immagine ha i pulsanti condividi / copia / scarica in alto a destra

**Perché non le altre strade:**
- non ci sono tool di generazione immagini in Claude Code
- Weave (Figma) e Canva ci sono ma vogliono un login che non ha fatto
- le chiavi API Gemini non le ho trovate sul disco, e comunque il free tier non genera immagini
- **mai disegnare a mano con System.Drawing o SVG**: vedi [[branding-ip-as-logo]]

**Il prompt va scritto seguendo `SKILL.md` di ip-as-logo** più lo stile di [[stile-visivo-giapponese-minimale]]. La prima prova con quel prompt ha dato subito il risultato giusto: sfondo verde smeraldo pieno, personaggio magenta e nero, creste dell'impronta a fare la testa.

Da correggere nei prompt successivi: chiedere **meno creste e più spesse** (troppe righe sottili non si leggono a 16px) e insistere sull'angolo in basso a sinistra, che tende a centrare il soggetto.

**Watermark: mai, categoricamente.** Regola sua, 25/08/2026.
- nel prompt ci va sempre `no text, no watermark`
- se l'immagine torna con il marchietto visibile di Gemini in un angolo, va tolto ritagliando o ricoprendo prima di consegnare l'asset
- il watermark invisibile SynthID resta dentro il file: non e' rimovibile e non si tocca, ma non si vede e non finisce mai su un logo o un'icona
