---
name: valorant-paper-specifica
description: "Come Whyed vuole i paper di analisi Valorant - flusso di lavoro, naming e specifica di design vincolante"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: fe035d53-b623-4395-a581-c393f1a4f553
  modified: 2026-08-15T18:37:32.196Z
---

Whyed vuole che le analisi delle sue partite Valorant diventino **paper**,
secondo una specifica precisa che ha dettato il 15/08/2026.

**CONSEGNA IN PDF, NON IN ARTIFACT.** Si è arrabbiato vedendo la sua roba
finire online: «che le mie cose vadano online così ma siete matti». Gli
artifact sono privati di default e gliel'ho detto, ma la preferenza resta
sua e vale. Genera il PDF **in locale** e mandaglielo con SendUserFile.

```powershell
Start-Process "C:\Program Files\Google\Chrome\Application\chrome.exe" -Wait -NoNewWindow `
  -ArgumentList '--headless','--disable-gpu','--no-sandbox',"--user-data-dir=$prof",
    '--no-pdf-header-footer','--virtual-time-budget=20000',
    "--print-to-pdf=$out", "file:///$($in -replace '\\','/')"
```
Trappole viste: `--headless=new` fallisce con **exit 13**, serve
`--headless` semplice più `-NoNewWindow`; il `--user-data-dir` separato
evita il conflitto col Chrome aperto; e **il nome del file di output non
deve contenere spazi**, altrimenti l'argomento si spezza e non produce
nulla senza dare errore. I PDF finiti stanno in `E:\ValorantStats\paper\`.

**Serve un `@media print`, altrimenti il PDF è inguardabile** e Whyed si
arrabbia (giustamente): il fondo color carta non riempie il foglio e
lascia una **cornice bianca**, le tabelle si spezzano fra le pagine, le
colonne strette mandano a capo i valori, e gli spazi da schermo sprecano
metà foglio. Il blocco pronto è in
`scratchpad/patch-stampa.ps1` e va iniettato in fondo all'HTML:
`--washi:#FFFFFF`, `@page{size:A4;margin:15mm 17mm}`,
`html,body{background:#fff!important;print-color-adjust:exact}`,
corpo a **10,4 pt** con interlinea 1.52, `break-inside:avoid` su tabelle
/ righe / blocchi immagine, `thead{display:table-header-group}`.
Il `:root` del print deve elencare anche `:root:not([data-theme="light"])`
e `:root[data-theme="dark"]`, altrimenti la tavolozza scura vince per
specificità.

**Guardare sempre il PDF prima di mandarlo**: renderizzarlo in PNG con
`scratchpad/pdf-immagini.ps1` (usa il renderer WinRT di Windows) e
leggerne un paio di pagine. Mandarlo senza guardarlo è già costato una
figuraccia.

**Flusso:** lui dice quando ha giocato nuove partite → si scarica
l'archivio aggiornato ([[valorant-archivio-locale]]) → **prima l'analisi
insieme a lui**, poi il paper. Il paper non si fa di slancio: va chiesto
se lo vuole esplicitamente. Ha anche detto che mi darà una sua lista di
regole/cose da fare — se non l'ha ancora data, chiedergliela.

**FIRMA OBBLIGATORIA:** ogni paper porta **WhyEd Ft. Vally**, in apertura
sotto i numeri principali e in chiusura prima del colophon. **Vally** e'
l'agente personale di Whyed addestrato per Valorant, definito in
`.claude/agents/vally.md`. Non chiamarlo mai "valorant": si e' arrabbiato.

**Naming:** ogni paper ha un argomento preciso e un titolo che lo
distingue dagli altri della galleria. Es. uno generale sull'intero
archivio, uno dettagliato solo sulle ultime partite. Mai titoli
intercambiabili.

**Design (vincolante):**
- minimale e semplice, **niente fronzoli**
- font in stile Apple ma personalizzato, leggibilità massima
- **prevalenza agli spazi**, occupati bene — non densità
- **tutto simmetrico**
- grafici con **esagoni** dove servono rappresentazioni (radar esagonali)
- statistiche e schemi grafici **molto precisi**, "grafici fatti davvero
  bene con le librerie migliori"

**Why:** vuole che il risultato sembri un documento professionale, non un
report generato. La precisione dei numeri conta quanto l'estetica.

**How to apply:** la CSP degli Artifact **blocca le librerie da CDN**, va
detto e aggirato — o si incorpora la libreria inline, o si disegnano i
grafici a mano in SVG/Canvas (spesso più pulito e più leggero). Per i
radar esagonali normalizzare **contro la media dei 10 giocatori della
lobby**, che è ricavabile dai dati scaricati: è più difendibile di
benchmark inventati per il rango.

Vedi [[valorant-account-whyed]] per Riot ID e PUUID.

