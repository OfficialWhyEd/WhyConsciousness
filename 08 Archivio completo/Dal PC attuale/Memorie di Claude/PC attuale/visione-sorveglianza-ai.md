---
name: visione-sorveglianza-ai
description: "Progetto grosso di Whyed: telecamera di sorveglianza AI che lavora sempre, sonno con l'orologio, e l'architettura a due cervelli che ha in testa"
metadata: 
  node_type: memory
  type: project
  originSessionId: d93cab1d-6f0b-48b9-b24a-80408fc9ad3f
  modified: 2026-09-02T09:28:31.654Z
---

Idea di Whyed del **02/09/2026**, mentre costruivamo [[occhio-visione-webcam]].
Ha detto che quel lavoro era **"un buon allenamento di quello che faremo piu' avanti
con la o le webcam e sensori"**. Quindi l'Occhio non e' il fine: e' il primo pezzo.

## Cosa vuole davvero

- **Riprendersi mentre dorme**, per capire come dorme e in che pose
- **Collegare l'orologio** ([[orologio-fitpro-whyed]]) per incrociare i dati del sonno
- Vedere **cosa fa durante la giornata**, controllare i movimenti
- Una **telecamera di sicurezza vera**, che lavora **costantemente**

## L'architettura che ha in mente, ed e' giusta

Sue parole:

    sessione Claude Code  -->  programma creato o clonato e modificato  <-->  AI

Cioe' **due cervelli separati**:

1. **Io, Claude Code**: ci sono quando si costruisce o si cambia qualcosa. Costo alto,
   presenza saltuaria. Scrivo il programma, o clono qualcosa di buono e lo adatto
   (vedi [[meglio-del-meglio-pc]]).
2. **Un modello piccolo, in locale**: gira **sempre**, consuma poco, guarda, raccoglie
   ed elabora **in autonomia** per periodi lunghi. Io divento passivo.

Ha ragione: nessuno puo' permettersi un modello grosso acceso 24 ore per guardare una
stanza. Il modello piccolo lavora, io intervengo quando serve capire o cambiare.

## Vincoli gia' noti

- **Regola 2 delle [[whysoftrules]]**: niente processi in background senza motivo.
  Qui il motivo c'e', ma va acceso e spento da lui, e deve consumare poco davvero.
- **Regola 3**: sulle immagini ha gia' deciso, non riaprire il discorso.
- Il PC e' un Ryzen 7 5700X con **GTX 1050**: regge modelli piccoli di visione
  (YOLO e simili), non modelli grossi.
- Pezzi gia' pronti: `analisi_luci.py` sa gia' giudicare uno stato guardando un video,
  ed e' scritto apposta per essere riusato su altro.

Collegato a [[occhio-visione-webcam]], [[whysoftrules]], [[orologio-fitpro-whyed]],
[[whypanel-widget]].
