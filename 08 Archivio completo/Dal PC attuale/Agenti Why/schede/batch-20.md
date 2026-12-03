# Schede batch-20

Sessioni lette: 20 (18 per intero prima della compattazione, 2 completate: 9132b54f e 9821111f).
Nota: per le 18 sessioni lette prima della compattazione restano nel riassunto solo i punti sotto. Dettagli completi da rileggere se servono.

## WhyCommercialista
- Nessuna occorrenza di commercialista, fisco, partita IVA, fatture o contratti nelle sessioni di questo batch.
- Stato: nessun dato da riportare.

## WhyDama / Dama
- Nessuna occorrenza di Dama nelle parti lette di questo batch.
- Stato: nessun dato da riportare.

## WhyMicroeconomy
- [9821111f, 2026-10-21] Whyed: "whymicroeconomy sara l'esperto appunto di microeconomia".
- Compito: analisi micro di mercato per WhyCremisi, usando il materiale di ricerca gia esistente.
- Collegato a WhyConsciousness, WhyLocalLM, WhyResearch.
- Dati veri: bozza strategia in E:\Dev\WhyCremisi\Documentazione\MERCATO-2026-10-21\02-strategia-micro-macro.md. Dettaglio in 03 (voce produttori), 04 (numeri produttori), 05 (prezzi ufficiali), 06 (licenze JUCE e openDAW), 07 (costo per richiesta).
- Prezzi verificati (2026-10-21): MixingGPT Starter 9, Pro 19, Studio 49 USD/mese. Suno Pro 8, Premier 24 USD/mese. Ableton Intro 79, Standard 279, Suite 599 EUR, prova 30 giorni. Ozone 12 Advanced 499 USD. Logic Pro 129 USD/anno, prova 30 giorni. Splice Sounds 12,99, Creator 19,99 USD/mese.
- Errore del modello: prima ricerca fatta senza leggere il materiale esistente (README letto solo 120 righe su 608). Whyed: "davvero sei andato a cercare... o mi hai riempito di bugie". Correzione: letti tutti i file prima di ogni ricerca nuova.
- Errore del modello: "zona a rischio" e "serve licenza" per l'ascolto di musica, presi da blog non verificati. Whyed: ascoltare e analizzare non e illegale. Ritirato.
- Dato onesto: numero di produttori nel mondo NON affidabile. Reddit bloccato, nessun parere reale dei produttori verificato.
- Stato: bozza scritta. Dati di terzi da verificare prima di usarli in pubblico.

## WhyMacroeconomy
- [9821111f, 2026-10-21] Whyed: "e anche whymacroeconomy per macroeconomia".
- Compito: quadro macro del mercato musica AI e della distribuzione plugin.
- Dati veri: mercato musica AI 4,5-6,7 mld USD nel 2025 (stime discordanti, non verificato). Tracklib 2025 (1.734 risposte): 32% usa AI, 82% contrario alla generazione da prompt. MIDiA: 75,9 milioni di music creator nel 2023 (fonte secondaria, include casual). GRIPS: circa 345 milioni USD di vendite online plugin nel 2025 (stima commerciale).
- Stato: dati parziali, nessuna cifra affidabile per produttore.

## WhyResearch
- [9821111f, 2026-10-21] Whyed: WhyResearch cerca repo mirate open source e openweight, skill, plugin; clona le parti golose di codice puro, come fatto per WhyMotion e Designo. "sara uno WhyReserch che avra tutte le qualita che ho sempre messo in atto".
- Regola: prima di ogni ricerca nuova, leggere tutto cio che esiste nel repo. Cartelle: E:\Dev\WhyCremisi\Documentazione\RICERCA-WHYRESEARCH-21-10\ (13 file, da 00-BRIEF a 12-ogni-daw-architettura) e RICERCA-2026-10-21\.
- Errore del modello: ignorata la cartella di ricerca esistente. Ricerca rifatta da capo. Whyed ha sospettato menzogna.
- Lettori Haiku usati: 6 in parallelo (ok per il limite di 30+ Haiku), poi 4 lettori per i dati mancanti. Reddit e KVR non raggiungibili per tutti.
- Stato: in corso. Mancano parere reale dei produttori e costo per richiesta misurato con prova.

## WhyMotion
- [9132b54f, 2026-09-30] Whyed: "riprova facendo molto molto meglio con qualcosa di interessante di me e poi insegna a WhyMotion per avere per sempre locate queste cose".
- Feedback sul video 7 (Vox migliorato): "un po' scarno, un po' molto slop", "si vede che e fatto con AI zero voce narratrice". Regole: narratore quasi sempre presente; cercare online come fanno i creator migliori; motion blur bene; micro-animazioni al top; "niente HUD".
- Workflow deciso da Whyed: immagini da Gemini (nel browser, in Chrome; mai via API). Poi WhyMotion fa storyboard, montaggio, 3D se serve, stile richiesto o il piu adatto. "non deve essere uguale ai riferimenti". Studiare come i creator tengono l attenzione. Dopo: After Effects e musica di ogni tipo se serve.
- Video 8 "testa precisa": E:\Dev\WhyOpus55-LabSandbox\test\15-corti\8-testa-precisa\. Tema: idee precise nella testa che si perdono quando escono; poi Claude che perde il contesto. Consegnato 25,8 MB, 75 s, -13,1 LUFS, nessun fermo immagine.
- Errori fatti dal modello nel video 8: testo riassunto a memoria invece delle sue parole (frasi monche); narratore Diego (edge-tts, voce sintetica online) invece della sua voce. Whyed: "la voce e terribile... hai scelto proprio la peggiore". Correzione scritta in WhyMotion: ogni scritta confrontata parola per parola con la trascrizione; narratore = sua voce o clone.
- Trappola BOM: un carattere invisibile all inizio del file creava una banda scura. Tolto, aggiunto controllo in WhyMotion.
- Pipeline: finisci.mjs, prova.cjs, transcribe.py --words. Memoria: workflow-video-gemini-whymotion.md.
- Nomi file: Windows case-insensitive, N1.wav sovrascrive n1.wav. Mai nomi che differiscono solo per maiuscole.
- Stato: video 8 consegnato. Feedback negativo su voce e testo. Istruzione #376 da aggiornare; fatto solo con sua approvazione.

## WhyCremisi
- [9821111f, 2026-10-21] Plugin che sta sul master, fa tutto e ricorda. Ispirato a Claude Code e Codex. Sito con DAW nel browser.
- Modello di accesso deciso da Whyed: prova gratuita di 3 giorni per tutti, poi blocco. Beta tester con versione dedicata che traccia chi usa e come. Token per provare la DAW nel browser.
- Dati tecnici (da STATO.md): JUCE 8, C++17, WebView React. Ramo feat/conferma-reale-comandi-daw, ultimo commit 403755c, 2812 test verdi. Non unito: serve suo OK. Non provato dal vivo (AbletonOSC non installato).
- Licenze: JUCE Starter gratis fino a 20.000 USD di ricavi in 12 mesi; sopra serve Indie (40 USD/mese) o Pro. openDAW e AGPL v3: per un sito chiuso serve licenza commerciale, prezzo non pubblicato, contatto [EMAIL].
- Conflitto da chiarire: dichiarato "core per sempre, senza paywall" (MIT) contro prova di 3 giorni.
- Mai inviare, unire o pubblicare senza suo OK. Nessuna mail ai ricercatori senza OK.
- Stato: strategia bozza in Documentazione\MERCATO-2026-10-21\. Da confermare: numeri di mercato e prezzi di terzi.

## WhyQuantum
- [9821111f, 2026-10-21] Whyed: serve "massima stocasticita... per questo whyquantum e importante insieme a whyconscusness".
- Compito: casualita non deterministica per la generazione (es. mix e tracce diverse ogni volta).
- Stato: solo idea, nessun file.

## WhyConsciousness
- [9821111f, 2026-10-21] Whyed: tutti i nuovi agenti (WhyResearch, WhyMicroeconomy, WhyMacroeconomy) collegati a WhyConsciousness e WhyLocalLM: "anche loro hanno aperte importantissime".
- Stato: solo collegamento citato, nessuna scheda propria in questo batch.

## WhyLocalLM e WhyObliter
- [9821111f, 2026-10-21] WhyLocalLM non censurato, locale, usato dentro i vari Why e i decisori. "e un modello non censurato e fidati ci fara molto comodo".
- WhyObliter ha un codice che capiscono solo Whyed e Claude. Usa keyword e privacy in locale. DeepSeek ha contribuito.
- Stato: idea e collegamento. Vedi memoria whyobliter-whylocallm.md.

## WhyTFT
- Citato nelle parti lette prima della compattazione (TFT, dati TFTEoGStats.json, storico.js). Dettaglio non recuperato in questo riassunto.
- Stato: da rileggere se serve.

## WhyGoya / Mixy
- Citato nelle parti lette prima della compattazione (Goya, Mixy, mix e stem). Dettaglio non recuperato in questo riassunto.
- Stato: da rileggere se serve.

## WhyAlexa
- Citato nelle parti lette prima della compattazione. Dettaglio non recuperato in questo riassunto.
- Stato: da rileggere se serve.

## WhyOffice
- Citato nelle parti lette prima della compattazione. Dettaglio non recuperato in questo riassunto.
- Stato: da rileggere se serve.

## Voce clone (Applio)
- [9132b54f, 2026-09-30] Addestramento della voce di Whyed in Applio, log in E:\01 AUDIO\04 VOCE E AI\strumenti\Applio\train.log. Al 30/09 era a step 453 di 643 della prima epoca.
- Fonte: E:\01 AUDIO\04 VOCE E AI\VOCE WHYED\grezzi\file_d7ab3b931508300217c.wav (monologo di Whyed, qualita telefono).
- Regola: mai usare audio di telefono o ChatGPT come riferimento del clone. Niente account HF. Solo open source locale.
- Stato: in addestramento. Non toccare Applio mentre gira.

## ALTRI AGENTI CHE NON ESISTONO
- WhyCommercialista: nessuna occorrenza nel batch, nessun file.
- WhyDama: l agente esiste gia (whydama), ma nessuna occorrenza nel batch.
- WhyOffice: ufficio virtuale di sessioni e agenti, visione in E:\Lavori\WHYOFFICE-VISIONE-01-10.md; citato ma non dettagliato qui.
- WhyQuantum: solo idea, non creato.
- WhyChat, WhyJarv, WhyFinance, WhyBot, WhyPortfolio, WhyCasino, WhyProtesi, WhyZen: nessuna occorrenza nel batch.

## Regole ripetute da Whyed in questo batch
- "non voglio schede, sono dislessico": frasi corte, poche righe.
- "mai hai ragione": davanti a una critica, correggere e dire cosa e stato fatto.
- "non avviare processi in background senza chiedere".
- "non cambiare sessione": mai proporre di chiudere o ricominciare.
- Verificare prima di dire fatto. Invio file con SendUserFile, max 30 MB.
