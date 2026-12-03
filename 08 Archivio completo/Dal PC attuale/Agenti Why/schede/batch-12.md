# Scheda batch-12

Sessione letta: `64daf020_2026-10-20_p1.md` (20/10/2026, 20:50-22:56). Letta per intero (2070 righe). Parole di Whyed = blocchi `## WHYED`. Risposte Claude accorciate. Nomi dettati storti interpretati (es. "whyoblitere" = WhyObliter).

## WhyCommercialista
- Nessuna occorrenza nella sessione (cercati: commercialista, fisco, fatture, notaio, partita IVA). L'unica "partita IVA" compare come dato di candidatura lavoro, non come agente.
- Stato: nessun dato da riportare.

## WhyDama / Dama
- Nessuna occorrenza di Dama come tema di lavoro in questa sessione.
- Il nome compare solo nel filtro privacy della lettura chat ChatGPT ("filtro privati: ... Dama ..."), cioe' escluso dalla lettura. Non riportare.
- Stato: nessun dato per WhyDama in questa sessione.

## WhyMicroeconomy / WhyMacroeconomy
- Nessuna occorrenza nella sessione.
- Stato: nessun dato da riportare.

## WhyLocalLM (e distillazione)
- [20/10] Whyed: "No senti recupera tutto e whyoblitere whyconsciusnrss e tutto il resto". Il lavoro su AI locale e' il primo filone per tempo (802 messaggi su OpenCode, la sessione piu' grande).
- Dati veri: motore llama con Heretic Q4_K_M (19,77 GB). `E:\Dev\WhyLocalLM\config.json` punta gia' all'heretic.
- Test set di 116 compiti congelato, base 71/116 (61,2%). Fase 0 della distillazione chiusa.
- Errore del modello: ha proposto di avviare heretic a 32768 con RAM libera 22,2 GB. Ha controllato: resterebbero meno di 3 GB, regola non superata. Non l'ha acceso.
- Whyed: "non lo duplico" (Claude): DeepSeek segue l'AI locale, Claude non lo duplica (deduzione dal riassunto della sua risposta del 22:54).
- Stato: fase 0 fatta. Distillazione da fare, sotto DeepSeek.

## WhyObliter (linguaggio .wo, distillazione WhyDistil)
- [20/10 21:00] Whyed: "whyoblitere whyconsciusnrss e tutto il resto" da recuperare insieme. Nato 14/10 23:33 (dal riassunto).
- Dossier letto: `E:\Cervello\OPENCODE\dossier\06-...Distillazione-WhyLocalLM-e-sistema-WhyObliter.md`.
- Decisioni aperte: quale maestro per la distillazione, OK al test Heretic.
- [22:54] Whyed: "se vedi limiti dici in codice con whyobliter cosa fare con il linguaggio universale non c'e' bisogno che spiego". Quindi: i limiti si scrivono in .wo, senza spiegazioni lunghe.
- Stato: in corso. Il linguaggio .wo e' usato come memoria dei limiti.

## WhyCode
- Dati veri: repo `E:\Dev\WhyCode`. Kernel Fase 0 con 240 test, commit 9d7212b. Comprensione non committata (12 errori tsc, 254/256 test). Branch wip per salvare.
- Lista lavori: voce 631 "WhyCode: linguaggio che si adatta a ogni linguaggio" (in DA FARE ORA). Dossier: `E:\Cervello\OPENCODE\dossier\12-...` (WhyCode, 499 msg).
- [22:54] Whyed: "devi sistemare tutto in maniera precisissima" (riferito a quando DeepSeek finisce).
- Errore: Claude ha proposto di passare a WhyCode mentre Whyed diceva di fermarsi. Corretto: "Mi fermo, non lancio piu' niente" (21:26).
- Stato: kernel fatto, comprensione da committare, 266 test da chiudere.

## WhyConsciousness (coscienza, Faggin)
- [21:00] Whyed: "whyconsciusnrss e tutto il resto". Filo: idea 2023-2024 (film Her, teoria del riflesso, coscienza stocastica con memoria a nodi), prova 2026 (Area, Heartbroken, OpenClaw, Stanza Zero), poi WhyConsciousness come ricerca scientifica con Faggin e D'Ariano.
- Dati: 453 messaggi. Registro arriva a Q18 di Q25, con 9 correzioni da applicare. Repo pubblica (dal riassunto).
- Lista: posizione 5 in IN CIMA (21/10). Whyed: "Dopo" lista include Faggin (riassunto finale, 22:56).
- Stato: registro Q19-Q25 da fare. Contenuti personali nei dialoghi: non riportare.

## WhyOffice
- Dati veri: copia unica `E:\Dev\WhyOffice-unificato`. Test: 566 passano, 51 falliscono (workers 25, dsh 17, clone 6, repos 2, codex-usage 1), in gran parte timeout ed EPERM symlink.
- [21:25] Whyed: "L,ho gia cambiata ti sto dando informazioni concrete ma perche con me non lavori bene". Claude ha messo WhyOffice in pausa.
- [21:27-21:31] Whyed chiede di fare le cose davvero, non raccogliere contesto. Il punto 4 della sua lista e' "che WhyOffice resti in pausa" (riassunto Claude, non sua frase testuale).
- Stato: IN PAUSA.

## WhyOcto
- Chat per parlare con Claude e Codex (sessione 01a0ed4f). Designo + WhyMotion insieme. Codex/Gemini/Groq non sfruttati. Tasto per eliminare cose.
- Immagini avatar WhyOcto e icona app (sessioni 01a0ed61..ed8f).
- [22:24] Whyed: "metterei da parte anche whycremisi e molto importante" (testo corto, interpretazione dichiarata da Claude: WhyOcto da parte per ora). Deduzione: WhyOcto messo da parte, non confermato da Whyed in modo esplicito.
- Stato: da parte.

## WhyCremisi
- [22:24] Whyed: "WhyCremisi e' molto importante". Dal riassunto Claude: va TERMINATO con piano di marketing.
- [22:48] Whyed: "WhyCremisi e' importante ma non e' la prima cosa prima Volgio fare un po di video poi cercare lavoro sistemare portfolio". Priorita': video, lavoro, Anthropic, poi WhyCremisi.
- [21:xx] UI da rifare con referenze, deve fare TUTTO il README. Plugin "miglior plug-in che esiste" (sessione 01a1205d). Bundle "Y Audio" con plugin generativo AI (deduzione: parte del bundle WhyCremisi).
- Errore del modello: ha messo WhyCremisi in cima a una lista per ultimo, Whyed ha corretto (22:48).
- Stato: da fare, dopo video, lavoro, Anthropic. Serve prima guardare cosa esiste (repo, README, UI, referenze) e poi piano di marketing.

## WhyMotion (video, animazioni, explainer)
- Agente di motion design. Dati: manuale in `E:/Dev/WhyMotion-Kit/manuale`, repo WhyMotion-Kit/WhyObliter/WhyLocalLM con git locale.
- Addestramento: "1/10 WhyMotion da addestrare (Kurzgesagt/Vox, componenti open source tipo 21st.dev, referenze vetrina, poche regole molto efficaci)".
- Voto "slop" ai video di Claude con taste skill e WhyMotion (01a0f3dc/f479).
- Video promo con WhyMotion su tutte le repo, traccia "extended edition" (Audius), da fare martedi'.
- Video "Ti ricordi" (lyric video): storyboard 4 atti, PDF 12 pagine, cartella `E:\Dev\WhyMotion-Kit\lavori\lyrics-ti-ricordi`.
- Regola video (riassunto della sessione): fatti per essere virali e tenere l'attenzione. Copertina System One gia' fatta da lui, non da rifare (confermato da Claude a 22:48).
- Stato: in uso. Da fare: un po' di video (priorita' 1 del 22:56).

## Designo
- Citato insieme a WhyMotion per video promo e WhyOcto. Nessuna regola specifica nella sessione.
- Stato: da chiarire.

## WhyGrooveMax (Max)
- Mai dettagli tecnici nella sessione. "verificare WhyGrooveMax in Max (serve lui)" (deduzione: serve Whyed per aprire Max).
- Lista: posizione 8 in ordine (21/10). Mancano dati.
- Stato: da verificare con lui.

## WhyMail (CV, portfolio, candidature)
- Repo: `OfficialWhyEd/WhyMail`, commit 1d07609c, creato con Claude Fable. Privata con dati sensibili, DB sqlite, Cloudflare. Whyed vuole renderla sicura e pubblica e recuperarla dal Mac.
- [12/10] Obiettivo: portfolio, demo online, stile CV da non rovinare, API e segreti nel posto dei secret.
- [20/10] Whyed: "portfolio, CV e candidature chiari in 30 secondi". E' lo scopo sotto tutto (priorita' 2 del 22:56).
- Dati di lavoro: 4 candidature (11-13/10), guru.jobs/Yakkyo candidatura incompleta, Digital Rebels candidatura 8/10. Nessun invio senza suo OK.
- Stato: da fare (recupero, portfolio, demo, CV).

## WhyJapan
- Citato 12/10: logo sul desktop da verificare. Nessun dettaglio di funzione.
- Stato: da verificare.

## WhyBlox
- Citato nella lista di lavori (20-21/10) senza dettagli.
- Stato: nessun dato.

## WhyZen / WhyFinance
- Citati nella lista di lavori (21/10): "WhyZen/WhyFinance (una ...)". Nessun dettaglio nella sessione.
- Stato: nessun dato.

## WhyNotch
- Citato 20/10: "WhyNotch con Aphelios/Coucou", con "lico sul notch, curve come Apple, testa di Aphelios, outline bianche, occhi storti". Deduzione: interfaccia sul notch del Mac.
- Stato: da chiarire.

## WhyChat
- Citato nel filo della chat: "bot nella chat molto intelligenti con memorie/identita'/routine/sogni come OpenClaw/WhyChat". Idea, non confermata come progetto.
- Stato: idea.

## iWhy
- Citato nella lista (widget, iWhy). Nessun dettaglio.
- Stato: nessun dato.

## Aphelios
- Mascotte/3D: "testa di Aphelios", "Aphelios 3D (turni 1-6)". Nessun dato operativo.
- Stato: da fare (3D, turni 1-6).

## Vally (Valorant)
- "Vally/Valorant paper" in lista. Agente Vally esiste in agents/ (dal sistema).
- Stato: paper da fare.

## TonyHelper
- Citato in lista (20-21/10) senza dettagli.
- Stato: nessun dato.

## FruitFly Lab
- Citato in lista (Fruit Fly Lab, 21/10). Nessun dettaglio.
- Stato: da fare.

## Open-Jev / JEV / Hermes
- "Open-Jev nostra" in lista. "Open-Jev/Hermes/FruitFly/Aphelios" (lista 21/10). "agente locale Why, JEV, Hermes" (memoria).
- Stato: da chiarire.

## ALTRI AGENTI CHE NON ESISTONO
- WhyCommercialista: non citato nella sessione.
- WhyDama: solo nel filtro privacy, nessuna richiesta.
- WhyMicroeconomy / WhyMacroeconomy: non citati.
- WhyResearch: non citato nella sessione (citato nei file di sistema).
- WhyCavalry: citato nella lista WhyMotion, nessun dettaglio.
- WhyPost: citato nella lista WhyMotion, nessun dettaglio.
- WhyBlox: lista lavori, nessun dettaglio.
- WhyZen / WhyFinance: lista lavori, nessun dettaglio.
- WhyNotch: idea sul notch del Mac, nessun dettaglio.
- WhyChat: idea citata, non progetto.
- WhyGrooveMax: citato, da verificare su Max.
- iWhy: widget citato, nessun dettaglio.
- TonyHelper: lista, nessun dettaglio.
- FruitFly Lab: lista, nessun dettaglio.
- Open-Jev / JEV: nome citato, non chiaro se agente.
- Hermes: nome citato, non chiaro se agente.
- WhyAlexa, WhyTFT, WhyCam, WhyLive, WhyBot, WhyJarv, WhyMixy, WhyPortfolio, WhyCasino, WhyProtesi, WhyCCClode: non trovati in questa sessione.
