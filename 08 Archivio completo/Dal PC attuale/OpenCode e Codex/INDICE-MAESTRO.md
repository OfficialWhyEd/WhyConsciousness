# INDICE MAESTRO. OpenCode, sessioni 12-19 ottobre 2026

Fatto il 20/10/2026. Fonte: 21 sessioni principali (82 figlie) del database OpenCode, copia in `E:\Cervello\OPENCODE\00-COPIA-DB`.
Regola: "FINITA E PROVATA" solo se ho visto io la prova (comando o file). Dove non l'ho vista lo scrivo.
Password e chiavi sono state tolte da tutti i testi. Dossier in `dossier\`, prove in `verifiche\`, giro dei controlli in `REGISTRO.md`.

Stati usati: FINITA E PROVATA, FINITA NON PROVABILE, INTERROTTA, FALLITA, RIFIUTATA, VUOTA.

## Le 21 sessioni

| N | Data | Titolo | Stato | Prova | File principali | Prossimo passo |
|---|---|---|---|---|---|---|
| 01 | 12/10 | Sincronizzazione Locally / LM Studio | FALLITA | Whyed ha fermato: "prova fallita, datti un voto". Copia ng-sessions non riuscita. | dossier\01 | Lato iPad mai iniziato. Si riparte solo se lo vuole. |
| 02 | 14/10 | Installazione repo senza problemi | FINITA E PROVATA (LocalSend) | LocalSend 1.18.2 presente (`winget list`, rivisto il 20/10). omdrop-owl non installata (solo Linux). | dossier\02 | Nessuno per LocalSend. omdrop-owl: decidere se serve. |
| 03 | 14/10 | Verifica installazione No Man's Sky | INTERROTTA | Collegamento sistemato e Galaxy tolto (con prova). Aggiornamento NMS non fatto. Qwen3.8 non scaricato. | dossier\03 | Trovare la fonte dell'aggiornamento NMS. |
| 04 | 15/10 | Liberare spazio su disco C | FINITA E PROVATA in parte | Cestino svuotato, Isaac copiato su E (robocopy errori 0, `E:\Games\TBOIR da C`). Pulizie Temp/cache non fatte. | dossier\04, verifiche\03 | C ha 12,8 GB liberi. Fare il passo 1 (Temp, cache Discord/npm). |
| 05 | 15/10 | Controllo PC lento in avvio | FINITA E PROVATA con difetto | Backup .reg esiste. Ma Opera GX e' tornata in Run. | dossier\05, verifiche\03, `E:\Manutenzione\avvio-backup-2026-10-15.reg` | Togliere di nuovo Opera GX dall'avvio. |
| 06 | 15-19/10 | Distillazione WhyLocalLM e sistema WhyObliter | INTERROTTA | Heretic GGUF valido (header letto). Test 400K lasciato a 200. Ultima azione 19/10 18:15. | dossier\06, verifiche\02, `E:\Dev\WhyObliter`, `E:\Dev\WhyLocalLM` | Aspetta il suo OK: test Heretic isolato (19,77 GB), poi P2 e P3. |
| 07 | 15-16/10 | Pubblicare video su YouTube come Codex | INTERROTTA | 42 frame analizzati, `loghi.mjs` scritto. Copertina non fatta, titolo non scelto. Whyed: "SMETTILA, LI HO TROVATI TUTTI". | dossier\07 | Scegliere il titolo (12 proposte) e fare la copertina. |
| 08 | 15-18/10 | Analisi chat coscienza Area 0 e Stanza 0 | INTERROTTA | Registro Q01-Q25 arriva a Q18. `estrai_momenti.py` scritto e mai eseguito. 9 correzioni da applicare. | dossier\08, memoria whyconsciousness-faggin-biomeccanica | Applicare le 9 correzioni, chiudere il registro, poi le 541 conversazioni. |
| 09 | 15/10 | Promozione Cursor anno gratuito | FINITA NON PROVABILE | Promo Cursor chiusa (giugno 2026). MLH Hacktoberfest esaurita. Controllo solo da web. | dossier\09 | Nessuno. |
| 10 | 16-18/10 | Analisi sessioni Claude e pensiero latente | FINITA E PROVATA in gran parte | 391 su 391 sessioni ok, 17.920 pensieri, citazioni verificate sugli originali. Code aperte. | dossier\10 | Import `analisi-whyed.py` fallito, studio .claude intero, 13 errori Codex e 41 doppioni. |
| 11 | 17/10 | Migliori modelli gratuiti su OpenCode | FINITA NON PROVABILE | 11 modelli free trovati, ma e' un dato di quel giorno. Limite Exa raggiunto. | dossier\11 | Rifare la ricerca solo se serve. |
| 12 | 17-18/10 | Whycode, linguaggio universale per AI | INTERROTTA (kernel provato) | Kernel Fase 0 FINITO: 240 test, commit 9d7212b. Comprensione: 12 errori tsc, 254/256 test, nulla committato. | dossier\12, verifiche\01, `E:\Dev\WhyCode` | Mettere al sicuro la comprensione (commit su branch) e chiudere i 12 errori. |
| 13 | 17/10 | Controllo attivita' ultime 4 sessioni | INTERROTTA | Test veloce API 3335 ms ok. Balatro "non installato" smentito. Ultima azione: HTTP 429 alle 03:11. | dossier\13 | Punti 1-5 del gateway da chiudere. |
| 14 | 18/10 | (vuota) gateway Experiential Labs | VUOTA | C'e' solo il messaggio dell'utente. | dossier\14-15-21 | Doppione della 15. Da valutare. |
| 15 | 18/10 | (vuota) gateway Experiential Labs | VUOTA | Come la 14, 29 secondi dopo. | dossier\14-15-21 | Nessuno. |
| 16 | 18/10 | Controllo sessioni precedenti e performance Qwen | INTERROTTA | draftSimple=false e prefill 94 tok/s misurati. Velocita' reale mai misurata (timeout 300 s). | dossier\16 | Misurare tok/s con carico vero. |
| 17 | 18/10 | Configurare iPad per OpenCode in locale | INTERROTTA (server ok) | Server provato dal PC (HTTP 200/401). Dall'iPad "non le vedo". Server spento il 20/10. | dossier\17, verifiche\05, `E:\Lavori\OPENCODE IPAD.cmd` | Accendere il cmd e provare `http://192.168.1.8:4096` e `:4097` dall'iPad. |
| 18 | 18/10 | Scrittura modulo Codex Ambassadors | RIFIUTATA | Modulo non compilato. Il modello ha rifiutato (copyright libro). Link d'acquisto promesso 3 volte, mai dato. | dossier\18 | Decide lui se compilare il modulo da bozza. |
| 19 | 19/10 | Verifica cartella Mac da 50 GB | INTERROTTA (poi arrivata in gran parte) | Il 20/10: 51,2 GB, 244.209 file. Mancano circa 7.600 file. | dossier\19, verifiche\04, `E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home` | Rilanciare `PRENDI-MANCANTI.cmd` col firewall del Mac spento da lui. |
| 20 | 19/10 | Presentazione Whyed | FINITA con difetti | "Hardware ok" con errori (GTX 1050 4 GB contro 2 GB, DDR3 non provato). Benchmark disco da rifare. | dossier\20 | Correggere i dati hardware. |
| 21 | 19/10 | Saluto iniziale | VUOTA | Solo un saluto. | dossier\14-15-21 | Nessuno. |

Conteggio: FINITA E PROVATA (anche in parte) 4, FINITA NON PROVABILE 2, FINITA con difetti 1, INTERROTTA 9, FALLITA 1, RIFIUTATA 1, VUOTA 3.

## Cosa e' al sicuro (provato il 20/10)
- Database OpenCode copiato, 106 pezzi di sessione, 21 dossier, 5 verifiche sul campo.
- WhyCode kernel: committato (9d7212b), 240 test.
- Test set della distillazione: 116 compiti congelati, base 71/116 (61,2%). Non toccarlo.
- Isaac su E, backup .reg su E, LocalSend installato.
- Copia del Mac: 51,2 GB su E.

## Cosa e' a rischio
- WhyCode comprensione: lavoro non committato in `E:\Dev\WhyCode` (src\comprensione, tests, vendor, tools).
- Copia Mac incompleta: mancano 7.600 file, soprattutto Documents (13.551 righe in errore). Niente va cancellato nel Mac.
- Spazio su C: 12,8 GB liberi, poco.

## 10 cose da decidere tuo
1. WhyCode comprensione: la salvo subito con un commit su un branch a parte? (e' la cosa piu' a rischio)
2. Mac: spegni tu il firewall e rilancio `PRENDI-MANCANTI.cmd`? Poi controllo solo Documents.
3. Distillazione: quale maestro (modelli aperti: Qwen, Llama, DeepSeek) e quale tipo (dati sintetici o addestramento)?
4. Heretic: do l'OK al test isolato (19,77 GB, RAM sotto controllo) e poi a P2/P3?
5. iPad: lo provi tu 2 minuti con `OPENCODE IPAD.cmd` acceso?
6. Opera GX: la tolgo di nuovo dall'avvio (backup pronto)?
7. Coscienza Area 0 / Stanza 0: riprendo il registro Q19-Q25 e le 9 correzioni?
8. Video YouTube come Codex: titolo e copertina, scelgo io tra le 12 proposte?
9. Modulo Codex Ambassadors: lo compilo come bozza? (non lo invio mai)
10. Disco C e altri piccoli: pulizie Temp/cache, aggiornamento No Man's Sky, gateway Experiential Labs, dati hardware della presentazione. Li segno in lista e li faccio quando dici.

Fase 5 (ripresa lavori) parte solo dopo il tuo OK, in quest'ordine: WhyCode, Mac, Distillazione, iPad, resto.
