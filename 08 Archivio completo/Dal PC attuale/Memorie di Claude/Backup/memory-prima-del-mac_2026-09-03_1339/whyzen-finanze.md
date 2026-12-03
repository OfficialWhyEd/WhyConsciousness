---
name: whyzen-finanze
description: "WhyZen, il programma browser per entrate/uscite: stato al 28/08/2026 sera, dov'e' il codice, cosa manca e da dove riprendere"
metadata:
  type: project
---

Il 28/08/2026 Whyed ha chiesto un "piccolo os su browser" per controllare entrate e uscite.
Nomi proposti da lui: WhyZen o WhyFinance. **Scelto WhyZen** (禅), perche' combacia con
[[stile-visivo-giapponese-minimale]] e WhyFinance e' solo la categoria.

**Cosa vuole, parole sue:** registro entrate/uscite anche a mano, aiuto nei conti, un
**terminale a fianco fatto a chat** che si veda "perfettamente come da terminale normale",
con il **contesto che si svuota da solo**, connettori (banca, email) ognuno con la **propria
sessione**, notifiche, tool creabili al momento, e piu' avanti la repo su GitHub.
Design: giapponese minimale futuristico, vettoriale flat, icone e hero animati.
Vuole usare la skill **/design** (esiste in questa sessione, va invocata quando si parte).

## I due limiti detti subito, prima di costruire

1. **"Collegare la banca a Claude" non esiste come bottone.** Serve un intermediario PSD2:
   GoCardless Bank Account Data (ex Nordigen) ha piano gratuito e copre le banche italiane.
   Consenso via app della banca, dura 90 giorni, sola lettura. Per questo la fase 1 parte
   senza banca, con inserimento manuale + import CSV dell'estratto conto.
2. **Non puo' essere un Artifact.** Il terminale vuole un processo vero (node-pty + xterm.js),
   una pagina pubblicata non ne ha. Gira in locale su `E:\Dev\WhyZen`, aperto nel browser.

## Fasi decise

- **Fase 1** (settimana 2 di settembre): registro locale + design. Niente banca, niente terminale.
- **Fase 2**: import CSV, poi banca; terminale dentro la pagina.
- **Fase 3** (ottobre): sessioni separate per connettore, notifiche, tool al volo.

⚠️ **Vincolo che ho messo io e lui ha accettato aprendo il piano:** WhyZen non si apre finche'
il totale di Goya non e' partito ([[goya-6-beat-ricostruzione]], [[ultimo-metro-conversione]]).

**Il contesto economico:** vuole GTA 6 (**19 novembre 2026**, PS5) e una PS5, possibilmente Pro.
Il cugino gli ha chiesto **lezioni di produzione** e potrebbe pagarlo in console o in contanti:
e' la trattativa nuova del 28/08. Lettura del conto: l'anticipo di Goya (210-300 euro) paga il
gioco, non la console.

**Il piano completo** (recap agosto + calendario settembre + spec) e' l'artifact
**Ottantatre Giorni**: https://claude.ai/code/artifact/f1ddd8f7-85cf-45d6-8b97-45a7b8da0612

**Why:** e' il progetto numero 21 e il rischio e' che finisca come gli altri 20. La difesa e'
che WhyZen serve a lui tutti i giorni e che la fase 1 e' piccola abbastanza da finire.

**How to apply:** partire dalla fase 1 e non allargare. Il terminale e' la parte piu' bella e
la piu' rimandabile: se si comincia da li' il registro non esiste mai.

## ✅ FASE 1 COSTRUITA E FUNZIONANTE (28/08/2026)

Sta in **`E:\Dev\WhyZen`**. Si avvia con **doppio clic su `avvia.bat`** (c'e' anche il
collegamento **WhyZen** sul Desktop), apre `http://localhost:4174`.
**Zero dipendenze:** solo Node 24 gia' installato, nessun `npm install`, nessun database.
Git inizializzato, primo commit `ca944dd`. Nessun remoto: GitHub quando lui lo dice.

**File:** `server.js` (http nativo + JSON atomico), `web/index.html`, `web/app.js`
(blocchi e grafici canvas scritti a mano, nessuna libreria), `web/stile.css`.
Archivio in `dati/whyzen.json`, **escluso da git**: i suoi movimenti non finiscono mai
in un repository. Cancellandolo riparte dai valori iniziali.

**Cosa funziona, verificato con screenshot headless e chiamate API reali:**
10 blocchi (saldo, andamento, due serie a confronto, categorie, elenco, obiettivi,
lavori, scadenze, salute PC, terminale segnaposto), «Aggiungi blocco» che monta la
coppia blocco+fonte e salva la disposizione, import CSV che riconosce da solo le
colonne e i duplicati (provato con `;` italiano e con dare/avere inglese), tema
chiaro/scuro, salute PC con dati veri (RAM, dischi C: ed E:).

⚠️ **Obiettivi a cascata, decisione di merito da non rompere:** il saldo si distribuisce
sugli obiettivi in ordine di scadenza, perche' gli stessi soldi non coprono due cose
insieme. La prima versione diceva «fatto» su tre obiettivi contemporaneamente con
530 euro in cassa: era falso ed e' stato corretto.

**Seed iniziale gia' dentro:** obiettivi RAM 100 / PS5 500 / GTA 6 80, e i 4 lavori
veri (Goya 510, Bike Green 600, lezioni al cugino, TonyHelper 1.0.2).

**Trappola trovata sul suo PC:** Chrome headless per gli screenshot **vuole un
`--user-data-dir` nuovo a ogni esecuzione**, altrimenti dalla seconda volta non
produce nulla in silenzio (il profilo resta bloccato da un processo appeso).
L'estensione Claude in Chrome non era collegata, quindi la verifica visiva si fa cosi'.


---

# 🔗 RIPRESA, aggiornato 28/08/2026 sera

**Le due sessioni da collegare:**
- `26a627d9-e384-4263-81b8-5229190b85a0` → dove WhyZen e' nato ed e' stato costruito (28/08, fino alle 13:29)
- `b4bd9810-8add-4c4c-aef1-23be59b92c0e` → questa: Goya, Drem, skill [[skill-whatsed]], corso Alessandro, e l'aggiornamento dati qui sotto

## Il progetto e' andato avanti oltre quello scritto sopra

Tre commit in `E:\Dev\WhyZen`:
- `ca944dd` fase 1: registro, blocchi componibili, obiettivi a cascata
- `9989e03` semplificato: schermata unica con viste, look da foglio, adattato al telefono
- `87733f8` **SQLite + cervello AI: gli scrivi una frase e la registra**

Quindi **l'archivio non e' piu' un JSON**: e' `dati/whyzen.db` (SQLite, tramite `node:sqlite`
integrato in Node 24, nessuna dipendenza). Il vecchio JSON e' rimasto come
`dati/whyzen.json.migrato`. File nuovi rispetto a prima: `archivio.js`, `cervello.js`
(la parte che interpreta la frase scritta a mano), `mascotte/` con `genera.js`, `prompt.md`
e **`whyzen-mascotte-nero-rosso.jpg`** gia' generata.

Tabelle: `eventi`, `obiettivi`, `lavori`, `misure_pc`, `viste`.

## Cosa ho messo dentro io il 28/08 sera

**Obiettivi** (erano a zero, spariti nella semplificazione, non persi dalla migrazione:
erano gia' vuoti nel `.migrato`):
RAM 8 GB **100**, GTA 6 **80** entro 19/11/2026, PS5 anche usata **500**.

**Lavori aggiornati ai fatti di oggi:**
| Cliente | Lavoro | Atteso | Stato |
|---|---|---|---|
| Goya | 6 beat | **425** | in corso, totale 525 chiuso, Funky congelata, acconto 212 da incassare |
| Bike Green | il sito | 600 | in attesa, scadenza 15/09 |
| Drem (Andre) | mix + master prossimo pezzo | 80 | in attesa, messaggio mandato |
| Cugino Alessandro | corso beatmaking | 0 | da definire, pagamento in PS5 + forse GTA 6 |
| Antho | TonyHelper 1.0.2 | 0 | quasi fatto |

## ⚠️ Da fare, e la prima e' importante

1. **`eventi` e' vuoto: zero movimenti registrati.** Finche' non c'e' un saldo vero,
   il blocco saldo e gli obiettivi a cascata non dicono niente di utile. Serve che Whyed
   metta la situazione reale (a mano o con l'import CSV, che gia' funziona).
   **Chiederglielo, non inventarli: sono soldi veri.**
2. Provare il **cervello** (`cervello.js`) con frasi vere sue e vedere se registra giusto.
3. Fase 2: import banca via GoCardless PSD2, poi il terminale. **Il terminale resta
   l'ultima cosa**, e' la piu' bella e la piu' rimandabile.

## Il vincolo iniziale e' superato

Era: "WhyZen non si apre finche' il totale di Goya non e' partito". **Il totale e' partito**
il 27/08 alle 23:05 (525) e la fase 1 e' costruita. Vincolo chiuso.

## Ordine dei lavori deciso da lui il 28/08 sera

**Stasera WhyZen. Domani solo i beat di Goya.** Poi il sito del corso
([[corso-beatmaking-alessandro]]). Vedi anche [[goya-6-beat-ricostruzione]] e
[[f4u-mastering-drem]].
