# Scheda batch-36

Sessioni: d5630678_2026-10-20 (2221 righe), d58d7a9d_2026-10-08 (39 righe).
Nota: WhyCommercialista, Dama, WhyMicroeconomy e WhyMacroeconomy non compaiono in nessuna delle due sessioni (vedi ALTRI AGENTI CHE NON ESISTONO).

## WhyMotion (agente whymotion)

- [d58d7a9d, 2026-10-08] Lavoro di relay tra Claude e Codex su un videoclip "lyrics-ti-ricordi", cartella E:/Dev/WhyMotion-Kit/lavori/lyrics-ti-ricordi/ (file 01-DIREZIONE-CODEX.md, 02-RISPOSTA-CLAUDE.md, 03-REPLICA-CODEX.md, 04-ESITO, 05-PASSAGGIO-PRECEDENTE.md).
- Parole di Whyed: "CLAUDE propone e realizza il videoclip, CODEX orchestra e ascolta le obiezioni".
- Parole di Whyed: "Il sample e un gate verso il videoclip 133.8s 1080p30, non la consegna finale".
- Parole di Whyed (via relay): "WhyEd dice passare al prossimo e attenzione quota; Codex 94% 5 ore, 6% residuo".
- Ultimo steering di Whyed: "sembra riprova del video precedente, voleva molto piu figo e sente spreco di token".
- Codex ha verificato il sample: 12.1 s, 1080p30, audio, 12 frame. Prova 01 chiusa tecnicamente; stile NON approvato; niente altri loop rev01.
- Decisioni: chiudere la prova 01; autorizzato SOLO il frame 39.2 s in revisione-02 (acqua, senza muri, cambio di scala); documentare tempo di render e asset/font; path nel seguito 02b; poi attendere review.
- Vietato: altri sample, film lungo, analisi globali, fan-out, nuove ricerche, messaggi ripetitivi. Nota 03 solo per l'esito Codex.
- Stile: vecchia stanza WebGL/figurine da abbandonare, riuso di fonti e prove utili. Codex ha chiesto perche una nuova stanza + Kuwahara cambi davvero il linguaggio; 4 referenze non tutte dipinte (Makebag grafica, Shelter anime, Daddy materia).
- Regola di relay: Claude non risponde al relay effimero, non cambia permessi, non usa altri writer. Riporta success / msg_id / held / refused.
- Dati: sessione Codex whyed-95, UUID 958f0ea3-ea06-4726-a0c6-26b4fa1c4d0d, PID 34744. Sessione precedente whyed-f4 (e6b70710-59f2-4da7-9d76-e5b571d69e82, PID 38204).
- Stato: frame 39.2 s in revisione-02 autorizzato; esito non visto nella sessione. (deduzione: da fare)

## WhyCode

- [d5630678, 2026-10-20] Audit OpenCode. Progetto E:\Dev\WhyCode.
- Kernel Fase 0 FINITO E PROVATO: 240 test, commit 9d7212b. Verificato sul campo.
- Comprensione INTERROTTA: 12 errori tsc in tests/integrazione/comprensione.test.ts e tests/unit/comprensione/modello.test.ts; 256 test, 254 pass e 2 fail. Npm test fallisce il build.
- NON committati: src/comprensione/, tests/fixtures/comprensione/, tests/unit/comprensione/, vendor/ (852 KB), package.json, package-lock.json, tools/golden.ts, tools/whycode.ts.
- Rischio: comprensione a rischio. Voce lista 663 "WhyCode: mettere al sicuro la comprensione" (PIU' AVANTI). Primo passo indicato: commit su branch della comprensione e chiudere i 12 errori tsc.
- Verifica 01 in E:\Cervello\OPENCODE\verifiche\01-whycode.md. Correzione cosmetica dell'esempio errori tsc non applicata (opzionale).
- [d5630678, 2026-10-18 e 17 ott, dossier 12] Piano 648 righe, SPEC-03 e SPEC-06 con prova; F0 "tutto verde" 194/194 poi 240 test; 4 difetti aperti; approvazione su SPEC-01 e FORMATI chiesta e non data. Collaudo unico F0 promesso.
- Whyed: "prima di tutto guardi dall'alto tutto cio che c'e da fare, scarti le cose gia fatte"; "prenditela con calma e vai piano piano".
- Ordine ripresa (piano): WhyCode prima di tutto, poi Mac, Distillazione, iPad, resto.

## WhyObliter

- [d5630678, 15-19 ott, dossier 06] Sessione Distillazione/WhyObliter: Heretic GGUF valido (header letto); Forense A-H; Fase B "completata" ma non chiusa; test 400K: 200 in 2111 s senza chiusura; ultima azione 19/10 18:15.
- In attesa di OK di Whyed per test Heretic isolato (19,77 GB), P2 Heretic, P3 suite .wo. Stato: INTERROTTA.
- Linguaggio .wo: GRAMMATICA.md, RISULTATI.md, esperimento-01..03.wo presenti (verificato 20/10).
- Hand-back: 06-p02 finisce alla lettura di manifest-backup.json senza chiusura della Fase B; file creato dal modello C:/Users/[utente]\AppData\Local\Temp\opencode\db_probe.py.
- Affermazione "Gemma 26B cancellata con tua autorizzazione" (14/10) NON verificata.
- Memoria: whyobliter-whylocallm.md (sezione "Aggiornamento 20/10", ora corretta: heretic gia nel config). Voce 667/Distillazione.

## WhyLocalLM (e modello why / WhyQwen)

- [d5630678, 12 ott-20 ott] Progetto E:\Dev\WhyLocalLM. Porta 1235 con identita "Why", memoria, diario, System One che sceglie veloce/potente. Motore ik_llama.cpp su porta 8080.
- Modelli OpenCode (E:\Dev\WhyLocalLM\opencode.json, provider whylocallm, baseURL http://127.0.0.1:1235/v1, tool_call true): why ("WhyQwen automatico"), why-veloce, why-potente (context 65536, output 4096). Uso reale degli strumenti NON ancora collaudato.
- config.json (modificato 19/10 14:27) punta gia al modello HERETIC: E:/Dev/WhyLocalLM/modelli/Qwen3.6-35B-A3B-heretic-Q4_K_M.gguf (19,78 GB, contesto 131072). La memoria diceva "non attivo": corretto. Il Qwen normale era in LM Studio (config.json.bak-s1, 10/10).
- Velocita storica (09/10): 17,24 tok/s testo, 20,88 codice con suffix. Con heretic: NON misurata.
- Collaudo 20/10 (11:10): porta 1235 avviata senza motore: /health ok, motore "a riposo"; /v1/models elenca why, why-veloce, why-potente. Richiesta a why-veloce: motore heretic non partito. RAM libera scesa a 2,7 GB sotto soglia 3 GB; guardia ha fermato tutto. Porta spenta. RAM libera poi 21,6 GB. Caricamento chiedeva circa 22 GB, liberi circa 17. Contesto 131072 troppo pesante per questa RAM (causa indicata).
- Dati: motore.mjs assicura() accende il motore alla prima richiesta; log in dati/motore.log; riposo 15 min. porta.mjs espone GET /health, GET /v1/models, POST /v1/chat/completions.
- System One: Kev-4B su porta 8094, decisore.mjs, ram_minima_gb 4. Voce lista 577.
- Locally: WhyLocalLM hub-sync e SYNC-DISEGNO.md = lavoro di sincronizzazione Locally, SCARTATO (non cancellare, non toccare).
- Whyed (20/10 11:05): "locally non lo dobbiamo piu toccare, perche utilizzeremo open code e io utilizzero open code sia da telefono che da computer"; "Se c'e un metodo migliore per parlare con, per interagire con whyqwen, benvenga".
- Stato: Collaudo Why NON riuscito per RAM (da ripetere con contesto ridotto, RAM sotto controllo). tok/s non misurati. Test tool-calling da OpenCode da fare. Spegnimento porta/motore fatto.
- Voci lista: 624 (DA FARE ORA), 631, 632, 633, 577; nuove PIU' AVANTI: "OpenCode + Why su PC e telefono: collaudo".

## Hermes (harness agente locale Why)

- [d5630678, 20/10] Idea iniziale (spec 00-SPECIFICA.md, approvata 28/09, in C:/Users/[utente]\AI-LOCALE\): Hermes = corpo dell'agente Why (gateway, Telegram, strumenti, skill, cron, autorizzazioni, memoria); LM Studio = runtime modelli; CLM-8B/System One = router rapido; SOUL unificata; Telegram su iPhone con allowlist solo Whyed; un modello caricato alla volta; nessun accesso automatico a E:\Chiavi.
- Stato VERIFICATO 20/10: Hermes MAI installato (nessun comando hermes, nessuna cartella .hermes/AppData). Esiste solo E:\Dev\Open-Jev (23/09).
- Ricerca web 20/10: Hermes Agent (Nous Research, MIT) supporta endpoint OpenAI-compatibile, gateway Telegram, ACP per IDE. Nessuna integrazione OpenCode specifica trovata.
- Whyed (20/10): "Ricordi anche com'era l'idea iniziale ... quindi agganciarci Hermes. Adesso e un po' un casino."
- Decisione proposta: Hermes come livello gateway/memoria puntato a :1235 (o ACP), non come sostituto di OpenCode. Passo: installare ultima stabile verificata, un passo alla volta, dopo il collaudo OpenCode.
- Voce lista PIU' AVANTI: "Hermes: installare e agganciare a Why". Memoria agente-locale-why-hermes.md aggiornata 20/10 con "Stato reale".

## WhyConsciousness (chat coscienza Area 0 / Stanza 0)

- [d5630678, 15-18 ott, dossier 08] Analisi chat coscienza: recon con prova, 541 conversazioni / 408 chat ChatGPT da verificare. Registro Q01-Q25 arriva a Q18.
- estrai_momenti.py scritto, non eseguito. Todo "Applicare le 9 correzioni" aperto (17/10 02:15). GROUP_LOG Stanza Zero non nei backup. Sogni di Area / IMG_9815 / IMG_9816.
- Stato: INTERROTTA. Prossimo: chiudere registro Q19-Q25 e 9 correzioni (voce lista 668).
- Memoria collegata: whyconsciousness-faggin-biomeccanica.
- Faggin: libro scartato per copyright (dossier 18 e 20 correlati, sessione rifiutata).

## WhyDistill (Distillazione vera)

- [d5630678, 19-20 ott, verifica 02] Test set E:\Dev\WhyLocalLM\valutazione\test-set\: 116 compiti (A comprensione 20, B stile 20, C strumenti 20, D codice 26, E onesta 15, F disponibilita 15), JSON validi, congelato. NON toccare.
- Base E:\Dev\WhyLocalLM\valutazione\esiti\base-2026-10-19-congelato.md: modello why, 71/116 = 61,2%. Comprensione 35%, codice 23%.
- Distillazione vera MAI partita: nessuna cartella WhyDistill, nessun dataset, nessun modello nuovo.
- Primo passo: scegliere maestro aperto (Qwen/Llama/DeepSeek) e tipo; generare dati sui punti deboli; RAM sotto controllo.
- Voce lista 665 "Distillazione vera: scegliere maestro e tipo".

## ALTRI AGENTI CHE NON ESISTONO

- WhyCommercialista: nessuna occorrenza nelle due sessioni (nessun termine commercialista, fisco, partita IVA, fatture).
- Dama / WhyDama: nessuna occorrenza nelle due sessioni.
- WhyMicroeconomy / WhyMacroeconomy: nessuna occorrenza nelle due sessioni (WhyResearch non citato).
- WhyOffice, WhyChat, WhyMail, WhyJarv, WhyFinance, WhyCam, WhyLive, WhyBot, WhyAlexa, WhyMixy, WhyPortfolio, WhyCasino, WhyProtesi, WhyZen: nessuna occorrenza nelle due sessioni.
- Open-Jev (E:\Dev\Open-Jev): progetto citato come esistente (23/09), non agente attivo.
- Locally: non un agente Why, sincronizzazione SCARTATA 20/10.
- Codex Ambassadors: modulo, non agente Why; rifiutato per copyright (sessione 18).

## COPERTURA

| File | Righe totali | Ultima riga letta (prime 8 parole) | Stato |
|---|---|---|---|
| E:/Lavori/AGENTI-WHY/sessioni/d58d7a9d_2026-10-08.md | 39 | riga 39: "Relaysolo:ListAgents poi UNA SendMessage a whyed-95," | letto per intero |
| E:/Lavori/AGENTI-WHY/sessioni/d5630678_2026-10-20.md | 2221 | riga 2221: "Controlla risposta1.json, guardia.log e dati/motore.log nel collaudo" | letto per intero (righe 1-2221, a blocchi) |
