---
name: memoria-unificata-mac-windows
description: "PROGETTO PRIORITARIO deciso il 29/08/2026: unire la memoria di Claude Code su Windows e su Mac in un repo GitHub privato"
metadata:
  node_type: memory
  type: project
---

Deciso da Whyed la sera del **29/08/2026**, da fare **entro il 31/08 o 01/09**.
Sue parole: *"questo deve essere il passo più importante"*.

**Il problema:** ci sono due Claude Code che non si conoscono. Su Windows c'e' questa memoria
(61 file), sul **Mac** ce n'e' un'altra con roba che qui non esiste, fra cui **un paper di
analisi su Area** (il bot Telegram) che su Windows non c'e' mai stato. Chi lavora da una
parte non sa cosa e' successo dall'altra.

**Il metodo scelto: repository GitHub PRIVATO.** Account **OfficialWhyEd**
([[github-officialwhyed]]). Su Windows **Git e GitHub CLI sono gia' installati**.

Struttura:
- `condivise/` — chi e' Whyed, clienti, progetti, regole di lavoro. **E' il 90% di quello
  che conta** e vale su entrambe le macchine
- `windows/` — hardware, percorsi, cose solo di questo PC ([[pc-hardware-whyed]])
- `mac/` — l'equivalente dall'altra parte, incluso il paper su Area

Flusso: `git pull` a inizio sessione, `git push` a fine sessione. Con Git si torna indietro
se una memoria viene sovrascritta per sbaglio: e' il motivo per cui **batte Drive o Dropbox**.

⚠️ **DA FARE PRIMA DEL PRIMO PUSH, senza eccezioni:** dentro le memorie ci sono
**dati anagrafici e telefono** ([[dati-anagrafici-whyed]]), dati di clienti e almeno una
**chiave API** (HenrikDev, in [[valorant-archivio-locale]]). Anche in un repo privato quella
roba non ci va: si estrae in un file locale non versionato (`.gitignore`) e nelle memorie
resta solo il riferimento. Dieci minuti, si fa una volta sola.

Collegato a: il PC nuovo in arrivo ([[pc-hardware-whyed]]) e al pacchetto portatile
`E:\Backup_29-08-2026\_CERVELLO_CLAUDE_29-08-2026.zip` (1,29 MB, 61 memorie + 181 skill
+ 3 agenti), che e' la fotografia da cui partire.

## Stato al 03/09/2026: la macchina e' pronta, manca solo lo zip

Whyed ha chiesto di prendere **l'intera cartella `.claude` del Mac**, non solo le sessioni,
"anche per fare in modo che la memoria influenzi". Costruito tutto in `E:\Cervello`:

```
E:\Cervello\
  1 DAL MAC       ci va lo zip preso dal Mac
  2 TIMELINE      LINEA-TEMPORALE.md, tutte le sessioni in ordine di data
  3 STRUMENTI     PRENDI-DAL-MAC.command, UNISCI-TIMELINE.ps1, REINTEGRA-DAL-MAC.ps1
  4 DA DECIDERE   memorie presenti su entrambe le macchine ma diverse
  5 BACKUP        copia della memoria Windows prima di ogni reintegro
  REINTEGRA IL MAC.cmd / AGGIORNA LA TIMELINE.cmd   (doppio clic)
```

**Il fatto che risolve il problema della linea temporale:** ogni riga dei `.jsonl` porta il
suo `"timestamp"` ISO. Le sessioni del Mac non vanno datate a mano, si ordinano da sole
insieme a quelle di Windows. Gia' provato: **91 sessioni Windows dal 04/08 al 03/09/2026**
in `E:\Cervello\2 TIMELINE\LINEA-TEMPORALE.md`.

Comando da incollare nel Terminale del Mac (MacBook Pro Retina 15" Mid 2015, Monterey):
`cd ~ && zip -r -q ~/Desktop/CERVELLO-MAC.zip .claude && echo FATTO`

Il reintegro e' conservativo: backup prima, memorie nuove copiate e aggiunte a `MEMORY.md`
con l'etichetta `[DAL MAC]`, skill e agenti mancanti copiati, conflitti messi da parte
invece che sovrascritti. **Resta in piedi la pulizia dei dati sensibili prima del push su
GitHub**, vedi sopra.
