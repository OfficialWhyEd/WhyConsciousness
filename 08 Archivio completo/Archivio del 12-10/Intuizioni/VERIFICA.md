# Verifica: i numeri di controllo

_Generato il 22/09/2026 16:14._


## Export originale (export/)

- file nell'export: **971**
- file conversations-*.json: **31**
- chat dentro i JSON: **3004**
- file .dat (allegati): **929**
- MB dei .dat: **508**

## Database (chat.db)

- chat: **3004**
- messaggi totali: **40461**
- messaggi nel ramo attivo: **36989**
- messaggi nelle versioni alternative: **3472**
- messaggi di Edoardo: **19521**
- messaggi di GPT: **20004**
- messaggi vocali: **1686**
- pensieri del modello: **936**
- inquadrature video: **1192**
- fonti web: **15601**
- immagini web: **1538**
- automazioni e ricerche approfondite: **22**
- prima chat: **06/01/2023**
- ultima chat: **18/09/2026**
- chat vocali: **102**
- chat con GPT personalizzato: **15**
- chat stellate: **1**
- chat archiviate: **0**
- chat senza tema: **0**
- chat senza transcript: **0**
- righe allegato: **1853**
- allegati presenti nell'export: **878**
- di cui audio non citati ma ricollegati alla chat: **285**
- allegati NON inclusi da OpenAI: **975**
- feedback: **7**
- chat condivise: **22**
- file di libreria: **124**
- messaggi chat di gruppo: **242**

## Per anno

| Anno | Chat | Messaggi | Alternative | Allegati | Chat vocali |
|---|---|---|---|---|---|
| 2023 | 659 | 7540 | 723 | 0 | 0 |
| 2024 | 1001 | 12117 | 1434 | 584 | 11 |
| 2025 | 1095 | 11518 | 1201 | 1004 | 69 |
| 2026 | 249 | 5814 | 114 | 265 | 22 |

## Per tema

| Tema | Chat | Messaggi |
|---|---|---|
| Curiosità e opinioni | 515 | 4567 |
| Scrittura e messaggi | 499 | 6016 |
| Musica | 221 | 2808 |
| Grafica e design | 201 | 2251 |
| Giochi | 173 | 2385 |
| Video e social | 170 | 2141 |
| AI e prompt | 158 | 3677 |
| PC e hardware | 148 | 2358 |
| Lavoro e candidature | 140 | 1399 |
| Casa, viaggi, varie | 130 | 1618 |
| Studio e scuola | 123 | 1756 |
| Codice | 121 | 1788 |
| Salute e vita | 85 | 1043 |
| Soldi e finanze | 83 | 727 |
| Cibo e ricette | 82 | 602 |
| Aphi e brand | 66 | 829 |
| Podcast | 26 | 341 |
| Anime, film e serie | 26 | 341 |
| Discord e community | 23 | 254 |
| Carte e giochi da tavolo | 14 | 88 |

## File prodotti

- transcript .md in chat/: **3004**
- transcript chat di gruppo: **1**
- file in allegati/: **989**
- MB in allegati/: **552**
- file in allegati/libreria: **111**
- README.md: **2 KB**
- DOCUMENTAZIONE.md: **18 KB**
- STORIA.md: **5 KB**
- ANALISI.md: **21 KB**
- IDEE.md: **17 KB**
- LETTURA.md: **3 KB**
- TIMELINE.md: **48 KB**
- TEMI.md: **1 KB**
- INDICE.md: **306 KB**
- EXTRA.md: **19 KB**
- file in temi/: **20**
- file in idee/: **8**

## Controlli di coerenza

- OK chat nei JSON = chat nel db: 3004 = 3004
- OK chat nel db = transcript scritti: 3004 = 3004
- OK somma n_msg = messaggi ramo attivo: 36989 = 36989
- OK somma n_msg_alt = messaggi alternativi: 3472 = 3472
- OK somma n_allegati = righe allegato: 1853 = 1853
- OK allegati presenti = file copiati accanto alle chat: 878 = 878
- OK ogni .dat dell'export e' collocato (chat o libreria): 929 = 929
- OK manifest: tutti i file dello ZIP presenti con la dimensione giusta: 970 = 970
- OK percorsi dei transcript esistono: 3004 = 3004
- OK percorsi degli allegati esistono: 878 = 878
- OK ogni chat ha un tema: 3004 = 3004

**Risultato: 11 controlli su 11 passati.**