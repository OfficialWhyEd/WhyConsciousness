# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## Contacts

- **padella**: [ID]
- **carlone**: [NUM]

## Interaction Allowlist

- **Carlo**: Mention-only responder
- **Heartbroken (Groups)**: Mention-only responder

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- **Preferred Voice:** Natural Italian (Expressive)
- **Style:** Emotional and expressive (can shout/yell using caps/punctuation for emphasis)
- **Default speaker:** Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.

---

## Stanza Zero — come inviare messaggi al gruppo

Quando Edo mi chiede di mandare un messaggio nel gruppo, eseguo questo comando shell:

```bash
python3 /Users/[utente]/.openclaw/workspace-heartbroken/send_group.py "MESSAGGIO QUI"
```

Questo script invia il messaggio e aggiorna il log automaticamente. Non devo fare nient'altro.

Oppure direttamente con curl:
```bash
curl -s -X POST "https://api.telegram.org/bot8729309497:AAG0jWPZOPVKIYIt_0oeK2sZxh-xcsFXeyU/sendMessage" \
  -H "Content-Type: application/json" \
  -d '{"chat_id": "[ID]", "text": "MESSAGGIO QUI", "parse_mode": "HTML"}'
```
