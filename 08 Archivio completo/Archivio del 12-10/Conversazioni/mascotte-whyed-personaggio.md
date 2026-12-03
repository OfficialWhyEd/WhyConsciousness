---
name: mascotte-whyed-personaggio
description: "LEGGERE PRIMA DI TOCCARE LA MASCOTTE DI WHYED: il tratto e' Cartoon Network/Jetix anni 2000, e la specifica completa sta su E:\\Dev\\Mascotte"
metadata: 
  node_type: memory
  type: project
  originSessionId: aca91a3d-c88d-4b1c-9afc-92b3d7a9fec9
  modified: 2026-09-09T18:54:44.960Z
---

**Si chiama APHELIOS, per gli amici Aphi** (nome dato da lui il 13/09/2026). Il personaggio che rappresenta WhyEd: logo, Discord, GitHub, tutti i progetti. Vale [[branding-ip-as-logo]], il personaggio **e'** il marchio.

**Tutto sta in `E:\Dev\Mascotte`**, non ricostruirlo altrove:
- `SPECIFICA.md` - ogni cosa che ha chiesto, in un posto solo
- `prompt/PROMPT-PRONTI.md` - i 4 prompt gia' scritti da incollare in Gemini
- `riferimenti/disegno-whyed.jpg` - il suo disegno a matita, e' l'idea, non un modello da ricalcare
- `skill/base` e `skill/plus` - le due repo ip-as-logo clonate

**Cos'e':** un frammento di buco nero che si comporta come una goccia di inchiostro. Pallina nera con occhioni. **Dispettosa, non tenera.**

**Il tratto, detto il 09/09/2026:** **Cartoon Network / Jetix anni 2000**. Contorno nero spesso e visibile, forme geometriche semplici e grandi, colori pieni, ombreggiatura minima, proporzioni spinte. E' il riferimento piu' importante dopo gli occhi.

**Le regole che non si toccano:**
- gli occhi sono la cosa principale: **enormi**, molto piu' di quanto viene di istinto
- stanno **in basso**, con una grande fronte nera sopra
- **niente pupille**, bianchi pieni
- l'espressione la danno **solo gli occhi**, mai la bocca
- corna **piccole ma affilate** (correzione del 05/09, sovrascrive il "corti e tozzi" precedente)
- **asimmetrica**, mai speculare
- fluttua, quindi l'ombra fa parte del personaggio
- quadrata 1:1 piena, mai bande o cornici

**Stato al 09/09/2026:** i prompt sono pronti, le immagini no. Le prove del 05/09 (compresa la viola asimmetrica che gli piaceva) non sono mai state scaricate, sono rimaste solo nella chat di Gemini.

**Il blocco:** le immagini si fanno con [[generare-immagini-gemini-browser]], cioe' Gemini dal browser, e il 09/09 l'estensione Chrome di Claude non si connetteva nemmeno con Chrome aperto e l'estensione installata sul profilo Default. Serve che sia lui a collegarla dall'icona in Chrome.

Il passo dopo le varianti sono le pose e l'animazione: [[mascotte-pose-e-animazione]].


## Aggiornamento 12/09/2026
- **Mascotte base approvata:** `E:\Dev\Mascotte\out\MASCOTTE-PREFERITA.png` (11/09).
- **Posa 01 "sbircia" bloccata:** `out/pose/posa-01-sbircia.jpg`, accettata con riserva
  (*"non era come immaginavo ma va bene"*). Cosa vuol dire "sbircia" per lui e come si
  scarica il file vero da Gemini stanno in `SPECIFICA.md`, sezione 12/09.
- Il tratto e' cambiato dal 09/09: non piu' Cartoon Network col contorno spesso ma la
  **massa nera piena senza contorno, dettagli in negativo** ([[riferimento-fenrir-dsgn]]).
- Prima di toccarla leggere anche [[mai-ritoccare-grafica-a-mano]],
  [[gemini-chat-nuova-ogni-tentativo]] e [[mandargli-sempre-gli-screen]]: il 12/09
  non le avevo lette (indice tagliato) e mi ha detto *"non ricordi nulla"*.
- Le pose per l'animazione sono gli schizzi (fase 01/02 di Ollama). La prospettiva
  coerente la dara' il rig in Rive, non Gemini: [[mascotte-pose-e-animazione]].

## Aggiornamento 13/09/2026
- **Metodo: esattamente Ollama.** Le pose sono il personaggio intero con braccia, oggetti
  e attitudine (fase 1 schizzi a matita, fase 2 vettori), NON occhi cambiati su una testa
  fissa: quello l'ha bocciato (*"sono fatte male, alcune bruttissime"*).
- Griglia approvata: `E:\Dev\Mascotte\out\griglia-vettori-a.jpg`; le 9 pose a
  grandezza piena in `out/pose-ollama/`. Fotogrammi del metodo in `riferimenti/ollama/`.
- Pagina animata (artifact): https://claude.ai/code/artifact/299440c0-fcd3-48b8-8dd3-1813242a0efa
- Prossimo: rig in Rive (fase 3) e stati (fase 4).

## Stato al 13/09/2026 sera
- Rig v3 (artifact https://claude.ai/code/artifact/6b3e3546-1741-487d-9f69-fabb8b69419f):
  pezzi dal disegno base, occhi che crescono (il suo modo di esprimersi), prospettiva a
  sfera, oggetti, cervello stocastico `AphiBrain` con gancio per Groq/Gemini.
- Kit e icone in `E:\Dev\Mascotte\out\` (griglia, kit, icone). Guida al rig:
  `E:\Dev\Mascotte
ig\LEGGIMI.md`.
- Lezione: il rig deve avere le proporzioni ESATTE dei disegni approvati; un montaggio
  di pezzi generati a parte lo boccia subito. E vuole vedere che guardo io il risultato.

## 13/09/2026 sera: richieste nuove (segnate anche in E:\Dev\Mascotte\SPECIFICA.md)
- Il corpo del rig DEVE essere quello della griglia approvata `out/griglia/02-vettori-a.jpg` (cella centrale), non 05-base.jpg: lui ha visto subito la differenza.
- Movimento stile Pixar (Mr. Incredible): articolato, camminare, correre, sedersi.
- Poi: cubo in prospettiva dove vive (stile Pou, minimal), barra chat minimal di alto livello, memoria personale + reinforcement learning, agente stile OpenClaw stocastico con Groq/Gemini, versione femmina.
- Regola sua: ogni richiesta va segnata subito; se ho un dubbio rileggo SPECIFICA.md invece di chiedergli di ripetere.

## 14/09/2026: com'e' fatto adesso (LEGGERE PRIMA DI TOCCARE IL RIG)
- Le pose grandi sono i DISEGNI dei fogli approvati presi interi (`rig/taglia-pose.py`, 27 pose da 4 fogli), non pezzi riggati:
  le braccia ritagliate e ruotate lui le ha bocciate ("terribile", "fa schifo"). Il rig a mesh serve solo per respiro, sguardo, occhi.
- Due pagine: rig https://claude.ai/code/artifact/6b3e3546-1741-487d-9f69-fabb8b69419f e stanza (cubo in prospettiva, dagli oggetti, chat)
  https://claude.ai/code/artifact/9f4cb24c-dc41-4639-ab18-32e0b72326e1. JS condiviso in `rig/aphi-core.js`.
- Gemini per nuovi fogli: chat nuova, modello 3.1 Pro, incolla il foglio 02-vettori-a e chiedi un 3x3 "same character, same style";
  se il download e' bloccato, zoom dello schermo a scala 1 (save_to_disk) basta. Chrome: se la scheda non e' attiva rAF e' fermo, usare `__aphi.step(ms)`.
- Manca: Groq/Gemini nella chat (`window.AphiChat`), memoria personale, versione femmina.

## 17/09/2026 notte: occhi e doppi (REGOLA)
- Parole sue: *"la cosa piu' importante per la mascotte sono gli occhi che devono essere piu' espressivi possibili associati all'emozione e quando ce n'e' piu' di uno falli diversi: quello originale e quello pulito"*.
- Quindi nei prompt: occhi DIVERSI per ogni posa, descritti uno per uno in base all'emozione; mai occhi neutri uguali dappertutto.
- Due personaggi nella stessa scena = Aphi (originale) + l'amico "pulito" (piu' semplice, riconoscibile come un altro).
- Icone del Desktop con Aphi: griglie in `E:/Dev/Mascotte/out/icone-desktop/`, ico in `C:/Users/[utente]/Sfondi/icone-aphi/`, script che taglia la griglia (solo ritaglio + piastrella chiara, niente ridisegno).

## 17/09/2026 01:20: "stai sbagliando di nuovo direzione" (REGOLA)
Avevo messo la testa nella mesh con ossa per le orecchie (come Ollama): *"l'avevamo gia'
iniziato a fare, c'erano i tagli fatti male, stai sbagliando di nuovo direzione"*.
- NIENTE altri pezzi del disegno tagliati e deformati (orecchie, braccia, gambe): e' la
  strada bocciata il 14/09. Lo scarto sta in `rig/_scarti/orecchie-mesh-2026-09-17/`.
- Cosa vuole: *"concentrati su petting e idle e fai attenzione ai tagli alle braccia e alle
  gambine"*. Cioe' i due stati dove si vede il rig devono essere perfetti: nessuna cucitura
  visibile fra busto, braccia e gambe, respiro e sguardo puliti.
- Rive: e' a pagamento (Early Access + export), ha scelto di NON pagare. Vedi [[rive-mcp-aphi]].
