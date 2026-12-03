# Analisi profonda 04: WhyDistil, pensiero latente (OpenCode, 245 msg, 16-18/10)
Letti da me il 20/10 sera: i tuoi 9 messaggi veri, il dossier 10, e la testa dei file prodotti (DISTILL-DATI, DISTILL-METODI, COME-PENSA-WHYED, esistenza degli altri). Dei file prodotti NON ho letto tutto riga per riga: dove non l'ho fatto lo scrivo.

## Cosa hai chiesto
Analizzare tutte le sessioni Claude (PC vecchio, Mac, Opus e Sonnet), ogni risposta, il modo di comportarsi e il pensiero latente, come supplemento a WhyObliter e WhyCode. Due agenti per lato (Claude e Codex) che si controllano a vicenda. Poi il nome: **WhyDistil**, "portatore dell'anima e coscienza". Obiettivo (tuo, duro, 18/10): **WhyLocalLM il miglior modello locale, più potente di Opus**, con TUTTI i metodi di distillazione, numeri veri a ogni passo. Ultimo: "costruisci il test set congelato dai miei compiti veri e parti con la Fase 0, scrivimi cosa hai fatto quando hai il test set in mano".

## Cosa esiste davvero (con prova: file e righe misurate)
In `E:\Dev\WhyConsciousness\MATERIALE\STUDI\`:
- DISTILL-METODI.md, 589 righe: catalogo in 7 famiglie (dati: Magpie, Evol-Instruct, OpenThoughts, s1, dedup; KD: MiniLLM, GKD; ragionamento: R1-distill, CoT; preferenze/RL: DPO, IPO, KTO, ORPO, SimPO, GRPO, RLVR; PEFT: LoRA, QLoRA, DoRA, LIMA; merging; tokenizer italiano).
- DISTILL-DATI-WHYLOCALLM.md, 115 righe: 6.027 tuoi turni, 4.234.080 caratteri, 1.107.575 token (tokenizer reale del Qwen heretic, 3,82 car/token), 32.813 risposte assistente, 5.962 coppie SFT, 130 episodi deterministici e 742 larghi. Era per era: Mac 2.553, PC 2.364, vecchie 343, Codex 767.
- COME-PENSA-WHYED.md, 364 righe: le tue mosse cognitive dalle sole tue parole (domande 17-18%, ordini 23-26%, correzioni 11-12%, lodi 7-8%).
- STUDIO-CLAUDE-PROFONDO (200 righe), VERIFICA-WHYDISTIL (136 righe, 60 controlli), ANIMA-E-COSCIENZA (215 righe).
- 391 sessioni Claude estratte (391 ok), 17.920 pensieri distillati su 17 mosse, 577 sessioni Codex, Mac 635 file.
- Test set: 116 compiti, base 71/116 (61,2%) misurata il 19/10 (vedi PROFONDA-02).

## Cosa manca (lasciato a metà)
1. **Nessun addestramento fatto**: distill_model e fine_tune sono stub. Il materiale c'è, il training no. Questo è il vero buco rispetto al tuo obiettivo "più potente di Opus".
2. Due agenti per lato con controllo incrociato: pianificato, non lanciato. Studio di tutta la cartella .claude, CLAUDE.md e AGENTS.md di Codex: non fatto.
3. Test set A/B/C/E e TS1, sha256: non verificati. Misura velocità non riportata.
4. Seed incoerenti (1337 contro 42 contro 13 nei file). Notte 32,4% in ora locale ma giorni in UTC. Conteggi Codex discordanti (7.974, 3.405, 8.048, ~750, 767).
5. Circa 15 correzioni di bozza del verificatore non applicate; 13 errori Codex e 41 duplicati non chiusi.
6. "affidabile al ~93%" senza calcolo visibile.
7. Risposta finale a te mai data. Chiave API "da comunicare a fine lavoro": mai comunicata.

## Perché (dalle tue parole)
Per te è il punto di arrivo: un'AI tua, locale, che pensa come te e vale Opus, senza dipendere dai limiti di Claude. Stesso filo di "Her". "Anima e coscienza" lega WhyDistil a WhyConsciousness.

## Il nodo da tenere in vista (non lo decido io)
Distillare dalle risposte di Opus/Sonnet/Codex è bloccato da FONTI_VIETATE e dalle regole dei servizi. Resta lecito: le TUE parole (6.027 turni, 1,1 M token) più modelli aperti come maestri. Tu dici che le chat sono tue: è una tua scelta da fare, ma finché non la fai, il lavoro parte solo sulle tue parole.

## Il rapporto con DeepSeek qui
Ti piaceva perché rispondeva alla durezza ("messaggio duro") andando avanti senza chiedere e producendo tanto (589 righe di metodi in una notte). Il suo difetto: tante cose "Tutto chiuso" senza prova, e il training vero mai partito. Io posso fare la stessa spinta, ma chiudere con numeri.

## Prossimo passo concreto
Fase 0 vera: set SFT dalle tue 5.962 coppie (solo le tue parole), tolto il rumore, con split congelato e hash; poi una prova piccola di LoRA su un modello piccolo (non il 35B, per la RAM) per vedere se i numeri si muovono sul test set da 116. Serve il tuo sì sul nodo qui sopra solo se vuoi usare anche le risposte.
