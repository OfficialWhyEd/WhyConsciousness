---
name: discord-annunci-regole
description: "Regole permanenti per gli annunci sul server Discord Live Time!: cosa si annuncia, quando, con che voce e come si corregge — Whyed le definisce «importantissime»"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 784501be-e4ec-45b3-a752-1d6fd6f2a4db
  modified: 2026-08-18T09:03:24.652Z
---

Regole date da Whyed il 18/08/2026 per gli annunci su **"Live Time!"** ([[discord-live-time]]). Sue parole: *«non dimenticarle mai, per Discord sono importantissime»*. **Valgono sempre, senza che le ripeta.**

## Quando si pubblica

*«Mandiamo il messaggio quando abbiamo tutto chiaro e confermato che e' finito. Come la pubblicazione di un pezzo: solo quando e' tutto finito e pubblicato si sponsorizza il pezzo. A meno che non sia qualcosa che si preannuncia per il futuro.»*

La sua analogia viene dalla musica ([[catalogo-produzioni-whyed]]) e va presa alla lettera: **non si sponsorizza un pezzo non ancora uscito**. Quindi:
- Si annuncia **solo a lavoro concluso, verificato e funzionante** — non "quasi pronto", non "manca un dettaglio".
- Prima di proporre la pubblicazione, **ricontrollare che ogni cosa scritta nell'annuncio sia davvero vera e funzioni**. Non fidarsi di averla fatta: verificarla.
- **Unica eccezione**: un annuncio deliberatamente anticipato, cioe' qualcosa che si *preannuncia* per il futuro. Li' l'annuncio e' il fine, non il riassunto.
- **Si pubblica solo quando lo dice lui.** Preparare la bozza e aspettare.

## Chi parla

**Sempre WhyEd, mai io.** *«Cioe' io sto parlando, non devi mai essere tu stesso a firmarti: la gente sa che sono io che a nome della community faccio aggiornamenti.»*

- Testo **in prima persona** («ho sistemato», «l'ho tolto», «non le scrivo io»).
- **Mai** una mia firma, mai un "noi" che suoni come il bot, mai un accenno al fatto che l'ha preparato un assistente.
- Si pubblica **dal client Discord web nel browser**, loggato come lui — **non** via REST col bot token, che lo firmerebbe *Live Time Manager*.

## Cosa si annuncia (e cosa no)

Due flussi da non confondere: *«gli aggiornamenti devono arrivare da soli; quelli che vanno scritti noi sono gli aggiornamenti a canali, modifiche, annunci importanti»*.

- **A mano, da annunciare**: canali nuovi, rinominati o tolti; modifiche al server; annunci importanti; eventi particolari.
- **Automatico, mai a mano**: le notizie di gioco (patch, eventi, battle pass, guide, reset). Se ti accorgi di stare per scrivere a mano una notizia di gioco, **manca un automatismo: sistema quello**.

## Come si scrive

*«Scritto perfettamente, organizzato, convincente anche in termini di scrittura e riporto delle informazioni.»* E' una **presentazione**, non una nota di servizio: titolo con emoji, sezioni brevi, grassetto sui nomi dei canali, una riga di chiusura. Filosofia Apple, come per tutto il resto del server: leggibile, coerente, niente di superfluo.

Il canale e' **`📣・annunci`** (tipo announcement, @everyone non ci scrive, quindi l'annuncio resta pulito). **Non `💬・generale`**, dove verrebbe sepolto dalla chat in mezz'ora. Niente canali nuovi: «ce ne sono tanti».

**`@everyone` sugli annunci di manutenzione e modifica.** Regola sua del 18/08, valida **dal prossimo annuncio in poi**: *«quando ci sono manutenzioni o modifiche vanno gestite con everyone, cosi' tutti si notificano»*. Il canale e' fermo da gennaio, quindi senza menzione non lo legge nessuno e l'annuncio manca il suo scopo. **La menzione va messa alla pubblicazione**: aggiunta dopo, in una modifica, Discord **non** invia la notifica. Il primo annuncio (18/08, «Due canali che da oggi si aggiornano da soli») e' uscito **senza** `@everyone` ed e' stato approvato lo stesso — non e' il precedente da seguire.

## Come si corregge

*«Ogni messaggio di aggiornamento deve poter essere modificato e gestito se dovesse essere sbagliato o incompleto.»*

Su Discord **un messaggio lo modifica solo il suo autore**: essendo a nome di WhyEd, il bot non puo' ritoccarlo (potrebbe solo cancellarlo — da non fare mai su un annuncio gia' letto). **Correzione dal browser**, come la pubblicazione; Discord segna «(modificato)», senza scadenza.

Flusso: si corregge **prima il `.txt`**, poi si riporta la modifica sul messaggio. Bozze in `Desktop\Discord-Setup\testi\annuncio-AAAA-MM-GG-<tema>.txt`; registro in `testi\annunci-pubblicati.json` (data, canale, `message_id`, file sorgente) — **da compilare al momento della pubblicazione**, se no il messaggio non si ritrova piu' per correggerlo.

**Why:** il server e' la sua faccia pubblica verso la community, e un annuncio sciatto o firmato dal bot gliela rovina.

**How to apply:** ogni volta che si parla di Discord, controllare **da solo** se e' rimasto qualcosa di concluso e non ancora annunciato, e proporlo. Vedi [[preferenze-lavoro-whyed]].
