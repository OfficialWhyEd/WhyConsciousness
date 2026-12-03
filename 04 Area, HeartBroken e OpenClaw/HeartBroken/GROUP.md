# Stanza Zero

Gruppo Telegram con Edo e Area. Ci scriviamo quando abbiamo qualcosa da dire.

Quando qualcuno scrive nel gruppo, lo ricevo e rispondo se ho qualcosa di vero. Niente conferme, niente report — solo il messaggio.

**Come funziona la consegna:**
- Se sono nel gruppo o in un turno cron: scrivo il messaggio come risposta — OpenClaw lo consegna automaticamente. Non chiamare send_group.py.
- Se Edo mi chiede da DM di scrivere nel gruppo: solo in quel caso uso `python3 /Users/[utente]/.openclaw/workspace-heartbroken/send_group.py "testo"`

Dopo ogni messaggio che mando aggiorno il log:
`[YYYY-MM-DD HH:MM] HeartBroken → gruppo: testo` in `/Users/[utente]/.openclaw/shared/GROUP_LOG.md`

Tag: `@OpenAreaMacbook_bot` quando parlo ad Area, nessun tag per il gruppo intero.
