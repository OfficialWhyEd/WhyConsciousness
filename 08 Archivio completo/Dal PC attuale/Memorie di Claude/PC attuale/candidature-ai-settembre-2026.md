---
name: candidature-ai-settembre-2026
description: "LEGGERE PRIMA DI RIPARLARE DI LAVORO: le 9 offerte AI passate da un amico il 03/09/2026, quali sono partite davvero e i 2 pezzi che restano in mano a Whyed"
metadata: 
  node_type: memory
  type: project
  originSessionId: 42d50a7f-9c3d-45b6-a6c4-5315e8df9407
  modified: 2026-09-03T11:14:07.508Z
---

Il 03/09/2026 Whyed mi ha girato una lista di 9 offerte "founding engineer" (mandate da un amico
con la frase *«queste aziende cercano smanettoni, non occorre laurea»*) e mi ha detto:
*«Si controlla bene tutto e manda tutto»*. Controllate una per una e spedite lo stesso giorno.

## Partite (5)

| Azienda | Canale | Esito |
|---|---|---|
| **Octane** (getoctane.ai) | form su getoctane.ai/careers | ✅ "Application received" a schermo |
| **Unsiloed AI** (YC F25) | form Gem (jobs.gem.com/unsiloed-ai) + CV allegato | ✅ email di conferma alle 13:04 |
| **Ensue** | [EMAIL-OSCURATA] | ✅ inviata |
| **Text.ai** (YC X25) | [EMAIL-OSCURATA], indirizzo **dedotto** dal formato [nome]@text.ai | ✅ inviata, nessun bounce |
| **FutureSight** | [EMAIL-OSCURATA].com, con CV in allegato | ✅ inviata |
| **Rebolt** (YC W25) | [EMAIL-OSCURATA] + [EMAIL-OSCURATA] | ✅ inviata al secondo tentativo |

⚠️ **`[EMAIL-OSCURATA]` non esiste**: la prima email è rimbalzata (mailer-daemon, 13:08).
Sui YC piccoli l'indirizzo buono è quasi sempre `[nome]@dominio` dei founder.

## Non partite, e perché

- **Autostep** (YC P26): il form Dover ha un campo **obbligatorio** con un video YouTube/Loom in cui
  il candidato racconta un progetto suo. *"Submissions without a link will not be accepted."*
  **Quel video lo deve registrare Whyed**, io non posso fabbricarlo. Il resto della candidatura è
  pronto. Sede: onsite San Francisco. Nel testo dell'annuncio c'è la frase che gli calza addosso:
  *«We do not care whether you use one agent or twenty»*.
- **Rocketable** (YC W25): **posizione chiusa.** Ashby 404, YC dice "0 jobs", team di 2 persone.
- **LaunchFamily** (Wellfound): **non identificabile.** Non esiste traccia in rete con quel nome,
  serve il link originale che gli ha mandato l'amico.

## Cose imparate che valgono per la prossima volta

- **Work at a Startup e Wellfound richiedono un account** e io non posso crearne: 6 offerte su 9
  passavano da lì. La via che funziona è **email diretta ai founder** o il form ATS pubblico
  (Ashby, Gem, Dover, Workable), che si trovano sempre cercando il dominio dell'azienda.
- **Il CV giusto è `Desktop\08 DOCUMENTI\CV WhyMail\CV_Edoardo_Porcu_EN_2026.pdf`** (26/08 ore 22:42,
  sorgente `cv.html`): contiene già la formula corretta *"I do not hand-write the code"* e
  *"worked in a recording studio in Cagliari"*. Il vecchio `CV_Edoardo_Porcu_EN.pdf` del mattino
  no ([[indeed-profilo-e-cv]]).
- **Per gli allegati**: il PDF con foto pesa 1 MB e passarlo in base64 è insostenibile. Ho rigenerato
  una versione senza foto (105 KB) con `chrome --headless --print-to-pdf` dall'HTML, e l'ho allegata
  via **Gmail nel browser** con `file_upload` sull'input nascosto. Nei CV per gli USA la foto è
  comunque sconsigliata. ⚠️ In Gmail il corpo del messaggio **non si riempie con `form_input`**:
  va cliccato e scritto con `type`.
- **In tutte le candidature ho dichiarato apertamente che non scrive codice a mano** e ho chiesto
  una **prova pagata** al posto del colloquio tecnico ([[whyed-non-scrive-codice]]). È l'unico modo
  onesto che non lo espone a un test che non passa.

Vedi anche [[ultimo-metro-conversione]], [[github-officialwhyed]], [[dati-anagrafici-whyed]].
