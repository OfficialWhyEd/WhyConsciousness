---
name: whyed-non-legge-email
description: "LEGGERE PRIMA DI MANDARGLI QUALSIASI COSA: le email a Whyed sono un buco nero (23.242 non lette). Usare calendario, Discord o Telegram. Include la procedura per programmare un invio in Gmail dal browser"
metadata: 
  node_type: memory
  type: user
  originSessionId: 983a3276-2b1e-464b-9b1e-06172270f612
  modified: 2026-08-21T00:49:21.083Z
---

⚠️ **Non mandare mai nulla a Whyed via email aspettandoti che lo legga.** Sue parole del
21/08/2026: *«per email è completamente inutile, non le leggo quasi mai le email, me ne arrivano
troppe»*. Verificato con i miei occhi sulla sua Gmail quella notte:

| | |
|---|---|
| Posta in arrivo non letta | **23.242** |
| Bozze mai spedite | **117** |
| Aggiornamenti / Promozioni | 32.263 / 31.235 |

**Canali che invece funzionano, in ordine:**
1. **Google Calendar.** Ha il connettore collegato e le notifiche gli arrivano sul telefono.
   È la strada che ho usato per il promemoria settimanale ([[ultimo-metro-conversione]]).
2. **WhatsApp o Telegram**, che ha chiesto lui esplicitamente. Si fanno con **Channels** di
   Claude Code, non ancora configurato: è la voce 2 dell'elenco delle cose da attivare.
3. **Discord**, dove passa le serate ([[discord-mai-chiudere]]). Il connettore Discord esiste
   in locale ma **non è fra i connettori claude.ai**, quindi una routine cloud non può scrivergli lì.

**Email in uscita verso terzi (clienti, uffici): quelle vanno benissimo.** Il problema è solo
la posta diretta a lui.

## Come programmare un invio Gmail dal browser (procedura verificata)

L'API Gmail via MCP **non espone l'invio programmato**: esiste solo nell'interfaccia web.
Passaggi che funzionano, fatti il 21/08/2026:

1. **Chrome deve essere aperto**, altrimenti `tabs_context_mcp` risponde *«Browser extension is
   not connected»* e sembra che l'estensione manchi. ⚠️ **L'estensione Claude c'è**, è nel profilo
   `Default` (id `fcoeoabgfenejglbffodgkkbkcdhcgfn`): è il browser chiuso il problema.
   Si apre con `Start-Process chrome --profile-directory=Default`.
2. Navigare a `https://mail.google.com/mail/u/0/#drafts` e cliccare la bozza.
   ⚠️ **Si apre ridotta a icona in basso a destra**: va cliccato il titolo per espanderla.
3. Freccia accanto al pulsante **Invia** → **Programma l'invio** → **Scegli data e ora**.
4. Nel calendario, i giorni del mese successivo sono nell'ultima riga in grigio e **sono cliccabili**.
5. Ora: `triple_click` sul campo per selezionare tutto, poi scrivere `10:00`.
6. Conferma con **Programma l'invio**. Verifica: compare la voce **In programma** nella barra
   laterale e le bozze calano di uno.

⚠️ **Su questo PC `Page.captureScreenshot` va in timeout dopo 30 s con Gmail aperto** (i3-3220 e
Chrome che occupa quasi 2 GB). Non è un errore dell'estensione: aspettare 5-6 secondi con
`wait` e ripetere lo screenshot funziona.

⚠️ **Se un invio è già programmato in Gmail, spegnere le routine che fanno la stessa cosa**,
altrimenti l'email parte due volte.
