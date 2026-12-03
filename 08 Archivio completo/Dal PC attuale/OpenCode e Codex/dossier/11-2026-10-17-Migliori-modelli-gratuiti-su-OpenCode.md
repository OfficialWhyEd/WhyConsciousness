# Dossier 11 - Migliori modelli gratuiti su OpenCode

Sessione `[CHIAVE RIMOSSA]` · 17/10 01:03:02 → 01:03:50 · cartella `E:/` · pezzo 1/1
Fonte: E:\Cervello\OPENCODE\pezzi\11-p01.md. Nel pezzo non ci sono sezioni FIGLIA: tutto e' sessione PRINCIPALE.

## 1. Cosa voleva Whyed
Un solo messaggio UTENTE, 17/10 01:03:02:
"conrolla tutti i modelli gratuiti disponibili ora su opencode e dimmi quali sono i migliori"

## 2. Cosa e' stato fatto, in ordine
- 17/10 01:03:02 - `read` di E:\: elenco cartelle della radice.
- 17/10 01:03:05 - `opencode models list | head`: fallito, `head` non riconosciuto in PowerShell.
- 17/10 01:03:08 - `Get-Command opencode` e `opencode --help`: comandi elencati.
- 17/10 01:03:11 - `opencode models`: lista dei modelli (troncata nel testo).
- 17/10 01:03:15 - filtro su "free": 13 righe. `opencode providers list`: 1 credenziale (Vercel AI Gateway).
- 17/10 01:03:21 - 5 chiamate `websearch`: 2 con errore, 1 con limite gratuito Exa raggiunto, 2 con dati su Nemotron e MiMo.
- 17/10 01:03:28 - `websearch` su GLM-5.3-Flash.
- 17/10 01:03:32 - `websearch` su LongCat 2.5, Muse Spark 1.3, pagina modelli di OpenCode.
- 17/10 01:03:38 - risposta finale: lista di 11 modelli "free unici" e classifica per codice.

## 3. File e cartelle prodotti
Nessuno. Il modello non ha scritto ne' creato file.

## 4. Cosa il modello dichiara finito
- "Trovati 11 modelli free unici" (01:03:21) e "Su OpenCode ora ci sono 11 free unici" (01:03:38). Prova nel testo: sì, output di `opencode models` e del filtro "free" (13 righe). Ma 13 righe e 11 modelli non sono spiegati: la lista non cita `vercel/nvidia/nemotron-3.5-lightning-free` ne' `vercel/reflection/beam-free`.
- "I migliori per codice" (01:03:38). Prova nel testo: parziale. Le snippet web sono troncate. I numeri di benchmark della risposta (es. Terminal-Bench 90.6 e DeepSWE 74.2 per deepseek; SWE-bench 71.9% per nemotron-3-ultra) non compaiono nel testo visibile: non verificabili.
- Frasi senza prova nel testo: "Tutti a tempo limitato"; beam-free "non va in Cina, Russia e altri"; space-bunny "zero retention, output fino a 524k"; "Stai gia usando uno dei migliori" e "Quello che usi ora" (muse-spark).

## 5. Dove si e' fermata e perche'
Ultima risposta 17/10 01:03:38. Sessione chiusa alle 01:03:50, senza errore finale nel testo. Errori intermedi: `head` (01:03:05), 2 `websearch` con errore e limite di frequenza Exa (01:03:21).

## 6. Reazioni di Whyed
Nessuna. Il pezzo contiene un solo messaggio suo, senza seguito.

## 7. Promesse non mantenute o cose lasciate a meta'
- "Ora vedo quali valgono davvero" (01:03:21): la verifica si e' basata su snippet troncate, non su pagine complete.
- Exa: il limite gratuito e' stato raggiunto. Il testo suggerisce una chiave propria. La risposta finale non ne parla.
- Differenza 13 righe / 11 modelli: non spiegata.

## 8. Cose nominate da segnare in lista
Nessuna cosa nominata da Whyed. Nel testo il modello suggerisce di provare beam-free (nota del modello, non provata).

## 9. Rischi
- Credenziali: `opencode providers list` mostra 1 credenziale Vercel AI Gateway e il percorso del file auth. Nessuna chiave compare nel testo.
- Nel testo l'URL MCP di Exa contiene un parametro chiave gia' mascherato. Non riportato.
- Nessun upload, nessuna mail, nessun file cancellato.
- Le ricerche web hanno inviato query a servizi esterni.
- Il listing di E:\ mostra nomi di cartelle (non contenuti).
