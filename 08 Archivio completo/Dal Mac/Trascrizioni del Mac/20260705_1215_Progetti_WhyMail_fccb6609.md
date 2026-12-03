# Sessione 2026-07-05 12:15

| Campo | Valore |
|-------|--------|
| **Progetto** | `-Users-whyed-Documents----Progetti-WhyMail` |
| **Directory** | `/Users/[utente]/Documents/💻 Progetti/WhyMail` |
| **Session ID** | `fccb6609-e9c4-4861-ac13-47dfd827188e` |
| **Messaggi** | 1 turni |
| **Riprendi** | `claude --resume fccb6609-e9c4-4861-ac13-47dfd827188e` |

---

**Edoardo:**

analizza la mia pipeline e spiegami che strategia consigli per aumentare il fit score medio

**Claude:**

Ti aiuto. Per consigliarti una strategia seria devo prima guardare due cose: **come viene calcolato il fit score** (la logica) e **cosa c'è realmente nella tua pipeline** (i dati). Parto da lì.

---

**Claude:**

Ora guardo i dati reali della pipeline: distribuzione dei punteggi, per fonte, e cosa sta abbassando la media.

---

**Claude:**

Ho abbastanza per una diagnosi solida. Guardo un'ultima cosa: come `research.mjs` pesca i job da RemoteOK, che è la fonte che intasa la pipeline.

---

**Claude:**

Ho tutto. Ecco la diagnosi basata sui dati reali del tuo DB, non su ipotesi.

## Fotografia della pipeline

| Metrica | Valore |
|---|---|
| Job totali in DB | 248 |
| Scorati | 66 (gli altri 182 mai valutati) |
| **Media fit (tutti gli scorati)** | **33.7** |
| Media escludendo i non-annunci (fit=0) | 47.3 |
| Non-annunci (fit forzato a 0) | 19 su 66 |

**Distribuzione dei 66 scorati:**
- `0` (non è un annuncio) → **19**
- `1–39` → 17
- `40–59` → 13
- `60–74` → 3
- `75+` → 14

**Per fonte (è qui la storia vera):**

| Fonte | Totali | Scorati | Media | Non-annunci |
|---|---|---|---|---|
| remoteok | 125 | 38 | **25.0** | 11 |
| hn_whoishiring | 93 | 13 | **49.2** | 25 |
| weworkremotely | 29 | 14 | 38.2 | 3 |
| url_paste (tu, a mano) | 1 | 1 | **98.0** | 0 |

## La diagnosi

**Il tuo fit-score medio basso non è un problema di scoring: è un problema di sourcing.** Il modello Groq sta valutando bene — quando gli arriva roba giusta dà 90-98 (Anthropic Fellows, Senior AI Engineer, ecc.), quando gli arriva "VP Paid Media" o "Digital Marketing Specialist" dà 40, ed è corretto.

Il collo di bottiglia è `fetchRemoteOK` in `research.mjs:153`: pesca **l'intero feed** (`json.slice(1)`, nessun filtro per tag/query) e lo riversa dentro. RemoteOK da solo porta 125 job su 248 con media 25 — è il diluente. La fascia 40 è piena di ruoli che non c'entrano nulla col tuo profilo (VP Creative, Junior Data Analyst, Pedagogy Specialist, GoHighLevel Expert).

Nota anche il paradosso di HN: media pi

*[troncato]*

---
