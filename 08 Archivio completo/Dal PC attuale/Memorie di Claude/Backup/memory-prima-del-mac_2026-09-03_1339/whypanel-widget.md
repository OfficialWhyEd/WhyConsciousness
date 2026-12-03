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

Collegato a [[whysoftrules]], [[occhio-visione-webcam]], [[preferenze-lavoro-whyed]],
[[riferimento-katya-ktnr23]].
