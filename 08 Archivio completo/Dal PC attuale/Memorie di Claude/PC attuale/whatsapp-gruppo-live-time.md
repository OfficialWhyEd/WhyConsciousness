---
name: whatsapp-gruppo-live-time
description: "Gruppo WhatsApp Live Time: le regole scritte il 04/09/2026 e il ponte che fa scrivere il gruppo da solo quando si apre una stanza vocale su Discord"
metadata:
  node_type: memory
  type: project
---

Gruppo WhatsApp legato al server Discord **Live Time!** ([[discord-live-time]]).
Serve a sapere **quando si sale in vocale**, non a chattare: le chiacchiere stanno su
Discord, su WhatsApp solo eventi e avvisi. Il Discord e' aperto a chiunque, **il gruppo
si entra su invito**.

## Cosa vuole Whyed da questo gruppo (parole sue, 04/09/2026)

Tutti giocano con tutti, **nessuno escluso**, niente fazioni, niente tossicita' gratuita.
Se si gioca si gioca **nel suo Discord**, cosi' chi non ha accesso a server esterni ha
sempre una stanza da chiamare casa. *«Non allungare le distanze.»*
Il problema che vuole risolvere: **gente che se ne va senza motivo**.

⚠️ **Il primo giro di regole che gli ho dato era un regolamento da copia-incolla, sei
divieti.** Sua risposta: *«dopo tutto quello che ti ho detto questo e' il tuo massimo ok...»*
Aveva ragione: gli serviva un patto che fa entrare la gente, non minacce che la allontanano.
La v2 (`Desktop\Discord-Setup\testi\whatsapp-regole-gruppo.txt`) e' scritta al positivo:
si entra sempre, chi c'e' accoglie, si gioca con tutti, qui si sta bene, non si sparisce.

## Il ponte Discord -> WhatsApp (costruito il 04/09/2026)

**La scoperta che regge tutto**, dai dati veri di `sessioni-vocali.csv` del 01/09:
i tre di Thrones and Liberty sono entrati **a catena** (13:09, 13:16, 13:51, poi 2 ore
insieme) e Whyed e' entrato in Valorant **48 secondi** dopo alecasu. Nessuno si era
organizzato: sono entrati perche' hanno **visto** che c'era qualcuno. Chi non lo vede,
chiude e la volta dopo non riapre. **Quindi il gruppo deve avvisare da solo.**

Pezzi, tutti gia' scritti e con la sintassi verificata:

| File | Cosa fa |
|---|---|
| `E:\Dev\WhatsAppInvio\manda-gruppo.js` | manda un testo a un gruppo e **si chiude subito** (niente processo fisso, WhySoftRule 2) |
| `E:\Dev\WhatsAppInvio\gruppi.js` | elenca i gruppi col loro JID `...@g.us` |
| `E:\Dev\WhatsAppInvio\gruppo.txt` | **da creare**: il JID del gruppo Live Time |
| `COLLEGA WHATSAPP.cmd` / `VEDI GRUPPI.cmd` | i due tasti, invece dei comandi |
| `...\05 SVILUPPO\Discord-Setup\voice-logger\avvisa-whatsapp.js` | le regole antispam |
| `logger.js` | agganciato dentro `VoiceStateUpdate`; backup in `logger.js.prima-del-ponte-whatsapp.bak` |

Regole del ponte: avvisa **solo all'apertura** della stanza (primo umano, `contaUmani`),
poi **90 minuti di silenzio** su quel canale, **niente notifiche fra l'1 e le 10**, e se
WhatsApp non e' collegato **non fa nulla e non rompe il logger** (provato).

**L'unica cosa che manca e' sua:** inquadrare il QR una volta
(`COLLEGA WHATSAPP.cmd`), poi `VEDI GRUPPI.cmd` per il JID. Vedi [[invio-file-whatsapp]].
Manca anche il **link d'invito del Discord** per i tre segnaposto nelle regole.

**Why:** il gruppo senza il ponte torna a dipendere da qualcuno che scrive «c'e' qualcuno?»,
ed e' esattamente il punto in cui la gente si stufa e sparisce.

**How to apply:** le regole si pubblicano solo col suo ok e **a nome di WhyEd**
([[discord-annunci-regole]]).
