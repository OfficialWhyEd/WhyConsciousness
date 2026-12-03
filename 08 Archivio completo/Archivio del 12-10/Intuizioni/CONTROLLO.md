# Controllo di completezza: tutto quello che c'è nello ZIP, uno per uno

_Fatto da Claude il 22/09/2026 su richiesta di Edoardo: "leggi per completezza tutto ciò che c'è nello zip e controlla
bene ciò che non hai analizzato". Per ogni pezzo dell'export: cosa è, se è stato estratto, dove sta, e cosa resta._

Livelli: **ESTRATTO** = sta nel database e nei file prodotti. **LETTO** = letto da Claude con i suoi occhi.
**VERIFICATO** = controllato con uno script, senza leggere. **NON ANALIZZATO** = detto chiaramente.

---

## 1. Integrità dello ZIP

| Controllo | Esito |
|---|---|
| File elencati in `export_manifest.json` | 970, **tutti presenti su disco con la dimensione giusta** (VERIFICATO, controllo 11 di VERIFICA.md) |
| File su disco non nel manifest | solo `export_manifest.json` stesso e la cartella vuota `sites/` |
| Chat in `chat.html` = chat nei JSON | 3.004 = 3.004, stessi id (VERIFICATO). `chat.html` è ridondante, non serve leggerlo |

## 2. I file, uno per uno

| File | Cosa contiene | Stato | Dove sta |
|---|---|---|---|
| `conversations-000..030.json` | 3.004 chat, 40.461 messaggi in tutti i rami | **ESTRATTO** al 100%, vedi capitolo 3 | `chat.db`, `chat/` |
| `file-*.dat`, `file_*.dat` (929) | allegati: 570 wav, 299 jpg, 39 png, 11 pdf, 4 json, 2 webp, 2 mp4, 1 svg, 1 md | **ESTRATTO**: 929 su 929 collocati (878 nelle cartelle delle chat, 107 in libreria, alcuni in entrambe) | `allegati/` |
| `conversation_asset_file_names.json` | nome originale di ogni .dat | **ESTRATTO** (usato per i nomi e per ricollegare i 285 audio) | `chat.db` tabella allegato |
| `group_chats.json` | 1 chat di gruppo "F & E", 242 messaggi, 24/02-03/03/2026 | **ESTRATTO** + **LETTO** a digest: chat di gruppo con amici, provocazioni a GPT, domande sparse (SPQR, 100 milioni) | `chat/gruppi/F e E.md`, EXTRA.md |
| `shared_conversations.json` | 22 link pubblici | **ESTRATTO**, titoli letti | EXTRA.md |
| `message_feedback.json` | 7 voti (6 pollice giù, 1 su); contenuto: vuoto tranne un tag "bad-transcription" | **ESTRATTO** + **LETTO** | EXTRA.md |
| `library_files.json` | 124 elementi: 107 presenti nell'export (foto, png generati, 11 pdf del paper WhyEd, 4 report deep research, WhySpidey.md, logo svg), 17 assenti | **ESTRATTO**; i 4 report JSON convertiti in .md leggibili | `allegati/libreria/`, EXTRA.md |
| `user.json` | id, email, telefono, anno di nascita, Plus | **LETTO**, non copiato altrove (dati personali) | resta solo in export/ |
| `user_settings.json` | 20 impostazioni: modello predefinito gpt-5-6-thinking, voce "glimmer" modalità avanzata, tema blu, **training_allowed = true** (i dati vengono usati per addestrare) | **LETTO** ed estratto | EXTRA.md, sezione Profilo |
| `ads.json` | vuoto (nessuna pubblicità nascosta o segnalata) | **LETTO** | EXTRA.md |
| `export_manifest.json` | elenco file e dimensioni | **VERIFICATO** | VERIFICA.md |
| `chat.html` | le stesse 3.004 chat in HTML | **VERIFICATO** ridondante | nessuno |
| `sites/` | cartella vuota | - | - |

## 3. Dentro le chat: ogni tipo di contenuto

| Cosa | Quanti | Stato prima (22/09) | Stato ora (23/09) |
|---|---|---|---|
| Messaggi di Edoardo | 19.521 | estratti | estratti |
| Messaggi di GPT | 20.004 | estratti | estratti |
| **Pensieri del modello** (`thoughts`, `reasoning_recap`) | 936 in 140 chat, 110.000 caratteri | **dati per vuoti, saltati** (errore mio) | **ESTRATTI**: ruolo `pensiero`, nei transcript come "GPT ragiona" |
| Versioni alternative (rami non attivi) | 3.472 | estratte | estratte |
| Trascrizioni vocali (`audio_transcription`) | 4.070 parti | estratte come testo | estratte |
| Messaggi vocali | 1.686 | segnati "voce" | segnati "voce", con il nome della voce (juniper 99 chat, glimmer 3) |
| **Inquadrature video** (`real_time_user_audio_video_asset_pointer`) | 1.192 | etichetta grezza | **etichetta "video xN"**, conteggio per chat |
| Allegati citati nei messaggi | 1.568 (593 presenti, 975 non inclusi da OpenAI) | estratti | estratti |
| **Audio con l'id della chat nel nome, non citati** | 285 (10 chat) | lasciati in `orfani/` | **ricollegati alla loro chat**, elencati in fondo al transcript |
| **Ricerche web** (`search_result_groups`) | 788 messaggi | **NON ESTRATTE** | **ESTRATTE**: 15.601 fonti in tabella `fonte_web`, nei transcript sotto il messaggio |
| **Citazioni** (`content_references` con url) | dentro le 15.601 sopra | non estratte | estratte (tipo `citazione:*`) |
| **Immagini trovate sul web** (`image_results`) | 1.538 (325 messaggi) | non estratte | estratte: tabella `immagine_web` |
| **Automazioni programmate** (`automation_title`) | 11 messaggi, 3 automazioni (Email Monitor, Lavori per Edoardo, Invia candidatura Inferentia) | non estratte | estratte: tabella `attivita`, EXTRA.md |
| **Ricerche approfondite** (`async_task_title`) | 11 (Deliveroo, casa a Cagliari, SSD, Cagliari vs Bologna, lavori tech...) | non estratte | estratte: tabella `attivita`, EXTRA.md |
| GPT personalizzati | 15 chat, 6 GPT (solo id) | estratti | estratti |
| Chat stellata / pinnata | 1 / 1 | estratta | estratta |
| Immagini generate da DALL-E dentro le chat | 0 (nessun puntatore immagine nei messaggi di GPT) | - | verificato: le immagini generate stanno solo in libreria (32 png "image") |
| Codice (`code_blocks`) | 199 messaggi con metadata; il codice è nel testo | nel testo | nel testo |
| Istruzioni personalizzate / Memoria di ChatGPT | 0 (OpenAI non le esporta) | - | verificato: assenti |
| Messaggi di sistema / tool | 0 | - | verificato: assenti |

## 4. Cosa NON è stato analizzato (dichiarato)

1. **Il contenuto dei 570 audio wav** (285 citati + 285 ricollegati): sono file, non testo. Le chat vocali hanno già la
   trascrizione nei messaggi. Se serve, si possono trascrivere con Whisper in locale.
2. **Le 3.004 chat lette per intero**: no. 27 chat per intero (IDEE.md), 157 a digest (ANALISI.md), il resto dal titolo.
   Il piano sta in LETTURA.md.
3. **Le 15.601 fonti web**: estratte e linkate, non lette.
4. **I 107 file di libreria**: copiati e nominati, non guardati uno per uno (sono foto, png generati, i pdf del paper
   WhyEd che ha caricato lui, i 4 report convertiti).
5. **Le 936 righe di pensiero**: estratte, non lette. Sono il ragionamento dei modelli "thinking" (gpt-5-6-thinking).

## 5. Numeri finali (22/09/2026)

- 3.004 chat, 40.461 messaggi (36.989 nel filo principale, di cui 936 pensieri; 3.472 alternativi)
- 878 allegati salvati + 107 file di libreria = 929 .dat, tutti collocati
- 15.601 fonti web, 1.538 immagini web, 22 attività (automazioni e ricerche approfondite)
- 11 controlli di coerenza su 11 passati (VERIFICA.md)
