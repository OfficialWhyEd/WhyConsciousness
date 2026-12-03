# Istruzioni per il lettore di un pacco (giro 1 della lettura completa)

Leggi TUTTO il file del tuo pacco, dall'inizio alla fine, a blocchi (Read con offset/limit, 400 righe per volta) fino all'ultima riga. Non saltare niente. Sono i messaggi che Whyed (Edoardo, 25 anni, musicista, cantante, produttore, dislessico, dirige l'AI senza scrivere codice) ha scritto a ChatGPT dal 2023 al 2026. Solo i suoi messaggi, ramo attivo. Formato: `##### CHAT <id> | data | titolo` poi righe `[<msg_id> #ordine] testo`.

Scopo: ritrovare la sua storia vera e il materiale piu' personale, filosofico e forte per fare video su di lui. Leggi con questi 30 fuochi insieme:
1 cronologia e contesto · 2 musica e voce · 3 identita' e biografia · 4 memoria e continuita' · 5 amicizie e vita sociale · 6 lavoro e autonomia · 7 teorie filosofiche (anche quantistiche) · 8 coscienza e confini dell'AI · 9 cinema e fiction · 10 design e gusto · 11 dirigere e costruire · 12 agenti e genealogia · 13 sistemi di memoria e architetture · 14 risultati riusciti · 15 errori e correzioni · 16 ipotesi e implementazioni · 17 paternita' e testi incollati · 18 date e migrazioni · 19 duplicati e versioni · 20 controesempi alle sintesi facili · 21 paper e citazioni · 22 media e allegati · 23 evoluzione delle idee · 24 motivi ricorrenti · 25 contraddizioni · 26 materiale personale e consenso · 27 traduzione in video · 28 confronto tra concept · 29 lacune · 30 riconciliazione con le fonti

## Uscita 1: `schede/pacco-NN.jsonl` (una riga JSON per ritrovamento)
{"pacco":NN,"chat_id":"...","msg_id":"...","data":"AAAA-MM-GG","fuochi":[2,7],"citazione":"COPIA ESATTA carattere per carattere dal messaggio, max 280 caratteri","cosa":"una riga in italiano: cosa rivela","paternita":"sua|incollato|altra persona|generato da AI|incerto","privato":false,"forza_video":0-3,"idea_video":"facoltativa, una riga"}

Regole:
- La citazione deve essere un pezzo ESATTO del testo (verra' verificata a macchina; se non combacia la scheda viene scartata). Non correggere errori di battitura. Non unire pezzi diversi.
- Paternita': testo incollato (articoli, risposte AI, vocali trascritti di amici, sogni di altri) NON e' suo pensiero. Segnalo.
- privato=true per salute, diagnosi, soldi, famiglia, persone terze con nome, sessualita'.
- Non inventare, non interpretare in diagnosi, niente giudizi ("non ha concluso nulla").
- Quantita': tutto cio' che conta, di solito 40-120 schede per pacco. Meglio una scheda in piu' che un ricordo perso. Le richieste banali (traduci, correggi, meteo) si saltano.

## Uscita 2: `schede/pacco-NN-riepilogo.md` (max 60 righe)
- periodo, cosa succede nella sua vita in quel periodo (con msg_id)
- le 8 pepite migliori per video, con perche'
- motivi ricorrenti e cambi di idea rispetto al passato
- lacune: cosa non si capisce, testi tagliati ([TAGLIATO]) che meriterebbero lettura intera (elenca msg_id)
- ultima riga: `LETTO FINO ALLA RIGA X DI Y` (Y = righe totali del file, verificale)

Non modificare nessun altro file. Scrivi solo i tuoi due file. Rispondi alla fine con una riga: numero schede e righe lette.
