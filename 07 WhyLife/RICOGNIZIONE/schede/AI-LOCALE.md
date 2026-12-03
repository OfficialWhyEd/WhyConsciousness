# AI-LOCALE
Stato: PROTOTIPO (documenti e prove, non un prodotto) — prova: 9 documenti con date (28/09 al 12/10) e un benchmark con 1 test file. Hermes mai installato, Telegram mai configurato [dichiarato in 01-STATO-VERIFICATO.md e in memoria].

1. Identita: cartella di specifica, ricerche e prove per "Why", l'agente locale personale (Hermes come corpo, LM Studio per i modelli, CLM-8B come cervello rapido). E il fascicolo di progetto, non un programma. [visto]

2. Dove sta
- C:/Users/[utente]\AI-LOCALE: 23 file, 2,1 MB [visto], ultimo file 12/10/2026. Nessun .git, quindi nessun commit [visto].
- GitHub: gh repo list con filtro locale/hermes/jev non da nulla [visto].
- Cartella collegata: E:\Dev\Open-Jev (esiste, clone di Zefan-Cai/Open-Jev [dichiarato in memoria], non aperta da me).
- Mac e backup E:\05 BACKUP: non controllati.

3. Perche e nato [dichiarato, 00-SPECIFICA.md]: avere Why, un agente accessibile da Windows, iPhone e Telegram, con strumenti, memoria, anima e apprendimento continuo. Voce lista 265. Decisione con Codex il 28/09/2026.

4. Problema che risolve: un assistente personale locale che non riparte da zero, usabile da telefono, senza dipendere dal cloud.

5. Funzioni reali [visto]
- 00-SPECIFICA: architettura approvata, identita del modello (nome Why attaccato al modello base), regole anti injection (le pagine esterne sono dati non fidati), corpus candidato.
- 01-STATO-VERIFICATO: elenco onesto di cosa non c e (Hermes, Telegram, SOUL, LoRA, avvio automatico).
- 02 e 03: ricerca su CLM-8B e modelli candidati (Qwen, Gemma, Ornith). Letti solo i titoli e l inizio dei file principali.
- 04 e 05: verifica finale e prova locale del 04/10.
- 06 e 07: LM Studio sistemato, passaggio a WhyLocalLM (09/10).
- 08: Fase 1 sincronizzazione chat Locally/Bionic, 12/10. Analisi fatta, sincronizzazione NON realizzata.
- benchmark\why_benchmark.py: harness in Python puro, solo 127.0.0.1:1234, 8 casi fissi, report JSON e Markdown. Ha un test (test_benchmark.py). Non lanciato da me.
- sessione-2026-10-09-lmstudio: script .mjs di prova velocita e trascrizione.jsonl da 1,8 MB (non aperta, e il file piu pesante).

6. Tecnologie: Markdown, Python standard library, Node .mjs, LM Studio/Bionic, modelli Qwen3.6 35B A3B, GPT-OSS 20B, Gemma 4 [dichiarato]. Hermes Desktop 0.21.5 solo pianificato.

7. Test e risultati [dichiarato, non rifatti da me]
- Baseline Qwen3.6 35B Q4_K_M misurata il 28/09 (01-STATO).
- 09/10, da memoria e 06: veloce GPT-OSS 20B 15,5 tok/s, potente Qwen 35B 12 tok/s, Gemma 4 26B 12,3 tok/s.
- Nessun test lanciato da me.

8. Cosa funziona / no
- Funziona: come memoria storica e specifica. Il benchmark e pensato per girare offline.
- No: Hermes, Telegram, SOUL unificata, corpus indicizzato, LoRA, avvio con Valorant, sincronizzazione iPad. Tutto dichiarato non fatto in 01 e 08.
- Nota: la specifica dice Ornith e Qwen3.8 da provare. Dopo il 12/10 il lavoro e passato a WhyLocalLM e OpenCode [dichiarato in memoria].

9. Maturita: 1 su 5 come software, 3 su 5 come documentazione. Onesta e datata, ma e solo carta e misure sparse.

10. Competenze: architettura di agenti locali, valutazione modelli con harness ripetibile, ricerca con fonti, onesta sugli stati, attenzione alla sicurezza (injection, privacy).

11. Personalizzabile per altri: la specifica no (e su misura di Whyed e di una GTX 1050). Il benchmark si, e generico per qualsiasi modello su LM Studio.

12. Settori: PMI e studi professionali con dati sensibili che vogliono un assistente locale [ipotesi].

13. Problemi aziendali: assistente senza invio dei dati fuori sede [ipotesi]. Non ancora risolto qui.

14. Lavoro mancante prima di un cliente
- Tutto il resto: scegliere harness (Hermes mai provato), costruire l agente, test reali.
- Aggiornare: le versioni (Hermes 0.21.5, Bionic 1.1.8) sono del 28/09 e 12/10.
- Dare una sola casa al progetto (vedi relazioni) e metterlo su Git.

15. Potenziale commerciale: basso come cartella [ipotesi]. Il valore e nel metodo e nel benchmark riusabile, non nel fascicolo.

16. Assistenza: nessuna necessaria. Se si recupera il benchmark, poca manutenzione.

Relazione con WhyLocalLM [verificato leggendo la scheda e la memoria]
AI-LOCALE e un ANTENATO e in parte un DOPPIONE. E la fase di progetto (28/09 al 12/10) da cui nasce WhyLocalLM (09/10, E:\Dev\WhyLocalLM), che ha preso il pezzo "modello locale + porta 1235 + memoria". Cio che AI-LOCALE ha e WhyLocalLM no: la specifica del corpo Hermes (gateway, Telegram), CLM-8B, il benchmark, la sincronizzazione Locally. Quindi non e solo storia: e il piano dell agente completo, di cui WhyLocalLM e il motore. Da tenere come archivio di specifica, non da sviluppare in parallelo.

Rischi
- Chiavi: grep di parole come token, key, secret ha trovato corrispondenze in 00-SPECIFICA, 02, 03, 05, 06, 07, nel benchmark, in 01-MIGRAZIONE-HF.json e negli script .mjs. Non ho controllato una per una: quasi certamente sono parole normali ("token" per tok/s) ma NON verificato. Da controllare prima di condividere: 01-MIGRAZIONE-HF.json e prova-ragionamento.mjs.
- Dati personali: trascrizione.jsonl (1,8 MB) e una sessione di chat, non aperta. Puo contenere conversazioni personali.
- Modelli pesanti: nessuno dentro la cartella (solo log e json). I modelli stanno in E:\.lmstudio\models [dichiarato].
- Licenza: nessun file LICENSE. Dipendenze: nessuna da installare.
- Nota 08: logSensitiveData di LM Studio attivo, da disattivare prima di usare documenti personali [dichiarato].

Fonti lette: ISTRUZIONI-SCHEDA, schede WhyJapan e WhyLocalLM (prime 40 righe), elenco file con dimensioni, head di 00, 01, 08 e benchmark/README, memorie agente-locale-why-hermes e system-one-in-why, grep nomi memoria.
Fonti non accessibili o non lette: 02-07 (solo citati da memoria), trascrizione.jsonl, MATERIALE, why_benchmark.py, test, Open-Jev, Mac, backup.
Licenze e dipendenze: nessuna dichiarata.
Relazioni: WhyLocalLM (erede), Open-Jev, WhyChat e iWhy (fonti di SOUL, dichiarato), OpenCode (interfaccia scelta il 20/10), WhyObliter indiretta.
