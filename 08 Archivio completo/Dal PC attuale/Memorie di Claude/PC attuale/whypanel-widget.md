---
name: whypanel-widget
description: "Progetto futuro: il pannello di controllo stile Centro di Controllo iPhone, per riprendere sessioni Claude, lanciare agenti e promemoria"
metadata: 
  node_type: memory
  type: project
  originSessionId: d93cab1d-6f0b-48b9-b24a-80408fc9ad3f
  modified: 2026-09-02T01:42:23.089Z
---

Idea di Whyed della notte del **02/09/2026**. Non e' un capriccio: e' il posto da cui
vuole comandare tutto quello che costruiamo.

## Com'e' fatto

Un **widget / pannello** che sta sullo schermo, **come il Centro di Controllo dell'iPhone**,
quello dove tocchi per accendere wifi o bluetooth. Riquadri grandi, tocco singolo,
niente menu dentro menu.

- **stile minimale estremo, ma fatto benissimo**: sue parole *"stile assurdo minimal ma
  fatto benissimo"*. Vale lo stile giapponese piatto di [[stile-visivo-giapponese-minimale]]
- **si adatta perfettamente al suo schermo**, non una finestra di misura fissa
- dentro **ci si mette letteralmente quello che vogliamo**, si aggiungono riquadri nel tempo

## I tasti che ha chiesto per primi

1. **Torna dove ho chiuso Claude Code l'ultima volta** (il tasto piu' importante)
2. **Le ultime 3 sessioni**, da riprendere singolarmente
3. **Attiva un agente in particolare** (ha gia' mixy, vally, whyrig)
4. **Promemoria**

## Appiglio tecnico gia' verificato

Le sessioni sono file `.jsonl` in
`C:/Users/[utente]\.claude\projects\C--Users-Whyed\`, ordinabili per data di modifica:
da li' escono "le ultime 3" con il loro titolo. Claude Code si riprende con
`claude --continue` (l'ultima) e `claude --resume` (sceglie quale).
Gli agenti stanno in `.claude\agents\`.

**Vincolo da rispettare**: vedi Regola 2 delle [[whysoftrules]]. Il pannello non deve
restare acceso a consumare: o e' leggerissimo davvero, o si apre e si chiude a comando.

## Vincolo aggiunto il 04/09/2026: NON deve MAI coprire il desktop

Parole sue: *"qualunque cosa non deve mai coprire il desktop"*. Vale per il pannello e
per **qualsiasi cosa** gli costruisco con una finestra.
Quindi: niente finestra sempre in primo piano al centro, niente overlay che sta sopra a
quello che sta facendo. Il pannello **si chiama, appare, si usa e sparisce** (scorciatoia
da tastiera o icona), oppure sta appoggiato a un bordo senza rubare spazio.
Si sposa con la Regola 2 delle [[whysoftrules]]: non deve stare li' acceso a occupare.

## ✅ 04/09/2026: COSTRUITO e funzionante

Sta **dentro lo stesso programma della lista** ([[lista-lavori-whyed]]), cosi' e' **un solo
processo** e sfrutta l'avvio automatico gia' fatto: `E:\Lavori\server.js` + `pannello.js`,
pagina `web\pannello.html`. Home = pannello, `/lavori` = la lista.

**Come si apre, senza coprire niente:** `WHYPANEL.cmd` apre Chrome in modalita' `--app`
(finestra piccola 560x940, niente barre) e la accende da sola se il server e' spento.
Collegamento **WhyPanel** sul Desktop con scorciatoia **CTRL+ALT+W** (impostata con
`$s.Hotkey`, funziona perche' il .lnk sta sul Desktop). Si chiude con la X.

**I 4 tasti chiesti, tutti fatti:**
1. riquadro rosso grande: `claude --continue` in una finestra cmd nuova
2. le altre 3 sessioni: `claude --resume <id>`
3. i suoi 5 agenti (mixy, vally, whyrig, clack, designo): apre Claude con "usa l'agente X"
4. promemoria con data e ora: avviso a schermo **e messaggio WhatsApp** a lui

**Dettagli tecnici che servono se si tocca:**
- I titoli delle sessioni **non esistono**: nessun `.jsonl` ha `"type":"summary"`. Il titolo
  si ricava dal **primo messaggio suo** (primi 120 KB del file), scartando quelli che
  iniziano con `<` o `Caveat:`.
- Il terminale si apre con `cmd /c start "" cmd /k cd /d <casa> && claude ...`, staccato
  (`detached`, `unref`): il pannello non tiene niente aperto.
- I promemoria scaduti si controllano ogni 30 secondi dentro lo stesso server.

Collegato a [[whysoftrules]], [[occhio-visione-webcam]], [[preferenze-lavoro-whyed]],
[[riferimento-katya-ktnr23]].
