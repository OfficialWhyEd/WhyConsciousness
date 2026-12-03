---
name: token-controllo-sempre
description: "REGOLA SEMPRE ATTIVA: controllare il consumo token con ccusage e riportare la percentuale giornaliera e settimanale, senza che lui lo chieda"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: f218a6f1-5e3c-4382-86aa-d95c0030cd57
  modified: 2026-09-01T16:19:14.347Z
---

**I token si controllano da soli, senza che me lo chieda.** Il 01/09/2026 mi ha ripreso
piu' volte: *«quante volte te l'ho detto di controllare i token della sessione, sono stanco
di romperti le stesse cose»*.

## Come la pensa lui

Parole sue: *«i token vanno controllati come il cibo che ti rimarrebbe se avessi 3 euro e
nient'altro per giorni e giorni»*. Non e' un dato curioso di fine sessione: e' una
**razione**, e deve **bastare fino alla settimana prossima**.

Quindi la cosa che gli serve non e' quanto ho speso, ma **quanto resta e per quanto dura**.

## Cosa controllare, e quando

Lo strumento e' **`ccusage`**, via `npx -y ccusage@latest`. Non serve installarlo.

| Comando | Cosa dice |
|---|---|
| `ccusage blocks --active` | la finestra in corso, il **burn rate** al minuto e la proiezione |
| `ccusage daily` | quanto e' andato **oggi** |
| `ccusage weekly` | quanto e' andato **questa settimana** |

**Quando controllare, senza aspettare che lo chieda:**
- quando una sessione si allunga e sto rifacendo la stessa cosa piu' volte
- prima di partire con un lavoro lungo (tanti giri di prova, immagini, ricerche)
- quando lui chiede "a che punto siamo"

**Come riportarlo:** giornaliero e settimanale, in percentuale, e soprattutto **se basta
fino alla settimana prossima**. Il numero in dollari da solo non gli dice niente.

## La lezione dietro la ripresa

Il consumo alto del 01/09 non e' venuto dalla complessita' del lavoro: e' venuto dal
**rifare la stessa cosa quattro volte** (le zone LED del wallpaper) perche' non guardavo il
risultato prima di consegnarlo. Il modo vero di risparmiare token e' quello di
[[meglio-del-meglio-pc]]: **verificare col proprio occhio al primo giro**, e prendere
quello che gia' esiste invece di riscriverlo.

Collegato a [[meglio-del-meglio-pc]], [[come-scrivere-a-whyed-dsa]].
