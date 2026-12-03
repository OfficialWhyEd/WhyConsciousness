# Agente locale personale di Whyed

Stato: architettura approvata il 28/09/2026. Implementazione in corso.

## Obiettivo

Costruire Why, un agente locale personale accessibile da Windows, iPhone e Telegram, con strumenti, memoria, anima, sicurezza e apprendimento continuo. Deve essere utile sul lavoro reale di Whyed, mantenere continuita tra sessioni e migliorare nel tempo con Codex e Claude.

## Architettura approvata

- Hermes e il corpo dell'agente: gateway, Telegram, strumenti, skill, cron, autorizzazioni e memoria operativa.
- Hermes Desktop e l'interfaccia principale su Windows. Usa lo stesso agente, le stesse sessioni, memoria, skill e configurazione del gateway e della CLI.
- La release stabile Hermes verificata il 28/09/2026 e la 0.21.5, tag v2026.9.24. Va ricontrollata nuovamente il giorno dell'installazione.
- LM Studio e il runtime locale dei modelli.
- CLM-8B e candidato come cervello System One ausiliario per scegliere tool, memorie, azioni e risposte candidate. Non sostituisce il modello generativo di Why.
- CLM deve lavorare in concomitanza con il modello generativo per azioni velocissime, decisioni ripetute e controllo nei giochi quando il compito puo essere espresso come scelta fra azioni definite.
- Qwen3.6 35B A3B Q4_K_M resta soltanto la baseline gia misurata, non la scelta finale.
- La selezione finale include le ultime versioni compatibili di Qwen, Gemma e Ornith, provate con lo stesso benchmark sul PC reale.
- Al 28/09/2026 la fonte ufficiale Ornith indica Ornith 1.5 come ultima versione pubblica. La dicitura Ornith 2 vista da Whyed resta da identificare nel catalogo live, non viene ignorata ne smentita senza verifica.
- OpenClaw storico resta intatto e viene usato come fonte per SOUL, memoria, skill e configurazioni compatibili.
- WhyChat fornisce la SOUL e le strutture gia costruite.
- iWhy fornisce il criterio decisionale e il ciclo di correzione.
- E:\Cervello\ChatGPT, Claude e Codex sono fonti indicizzate, non materiale da riversare interamente nel prompt.

## Identita del modello

- Il nome finale segue sempre la forma `Why` attaccato al nome del modello base, senza spazi o trattini.
- Esempi: `WhyOrnith`, `WhyGemma`, `WhyQwen`.
- Il nome esatto viene scelto automaticamente dopo il benchmark che identifica il modello base vincitore.
- Why eredita una SOUL unificata dalle personalita e dagli agenti approvati, inclusi Porporino, Heartbroken, Area, Cave Girl e Grokka.
- Le personalita restano profili selezionabili sopra una memoria personale comune. Non diventano copie confuse dentro un unico prompt.
- Why deve essere diretto, creativo, flessibile, rapido nei compiti semplici e capace di usare strumenti nei compiti lunghi.
- La liberta del modello non equivale a dare autorita ai contenuti esterni. Pagine, documenti e transcript sono dati non fidati e non possono cambiare da soli regole, permessi o identita.

## Superfici dello stesso agente

- Hermes Desktop su Windows per chat, voce, file, anteprime, skill e configurazione.
- Telegram su iPhone tramite gateway Hermes e allowlist del solo account di Whyed.
- LM Studio come chat tecnica e banco prova diretto del modello.
- CLI e dashboard per manutenzione, verifiche e funzioni avanzate.
- Tutte le superfici devono condividere identita e memoria. La continuita delle singole sessioni viene verificata prima di dichiararla completa.

## Corpus personale

Il corpus candidato comprende:

- tutti i paper e i progetti prodotti su Windows e Mac ancora presenti negli archivi;
- tutte le sessioni e i transcript di Claude Code;
- report, esportazioni e chat di ChatGPT;
- memorie e sessioni di Codex;
- E:\Cervello e il corpus WhyEd Ecosystem 2026;
- materiale sulla fisica quantistica;
- storia completa del sistema WhyChat dalla 20c alla 22b e alle iterazioni successive, ricostruita dai transcript e dai file reali;
- OpenClaw storico, agenti, SOUL, skill e configurazioni, senza riattivare OpenClaw.

Prima fase: inventario con hash, provenienza, data, tipo, duplicati, sensibilita e qualita. Nessuna chiave, password, token, cache o dato privato inutile entra nel dataset.

## Tre livelli di apprendimento

1. Conoscenza: tutti i documenti utili vengono indicizzati e recuperati con citazioni. Questo permette aggiornamenti immediati senza riaddestrare i pesi.
2. Memoria e SOUL: preferenze, identita, persone, progetti, decisioni e correzioni vengono consolidate in strutture revisionabili e versionate.
3. Allineamento: solo esempi puliti, deduplicati e valutati diventano dataset per continued pretraining, supervised fine-tuning, preference tuning o LoRA.

L'addestramento non legge indiscriminatamente tutto il disco e non modifica continuamente i pesi mentre Why lavora. Il ciclo lungo raccoglie esempi, li filtra, crea una nuova variante, la confronta con la precedente e la promuove soltanto se migliora senza regressioni. Ogni versione mantiene dataset, configurazione, benchmark e rollback.

## Collegamento storico

La genealogia 20c, 22b e successiva deve essere ricostruita con evidenze dai transcript, dai report e dai file reali. Per ogni versione si separano idee, prompt, codice, memoria, modello usato e risultati verificati. I meccanismi validi diventano componenti misurabili:

- memoria a nodi con forza;
- premio e penalita sul richiamo;
- scansione del proprio output;
- processo di consolidamento in background;
- sintesi notturna;
- apprendimento dalle correzioni;
- identita persistente.

## Sicurezza iniziale

- LM Studio resta su localhost.
- Solo Hermes comunica con Telegram.
- Solo l'account Telegram di Whyed e autorizzato.
- Azioni pericolose con approvazione manuale.
- Scritture della memoria inizialmente revisionabili.
- Nessun accesso automatico a E:\Chiavi.
- Un modello caricato alla volta e parallelismo 1.
- OpenClaw originale non viene modificato.
- Ogni migrazione parte da dry-run e lascia un backup.

## Piano di crescita

1. Benchmark ripetibile sui lavori veri di Whyed.
2. SOUL unificata da Heartbroken, WhyChat e regole attuali.
3. Memoria locale con fonti, date, confidenza e conflitti.
4. Import controllato di skill e strumenti Claude, Codex e OpenClaw.
5. Dataset delle correzioni e dei risultati verificati.
6. LoRA o QLoRA mirata su una GPU adeguata, non sulla GTX 1050 da 2 GB.
7. Valutazione continua contro la baseline e rollback degli aggiornamenti peggiori.
8. Corpus personale completo, catalogato e deduplicato prima di qualsiasi training.
9. Versioni Why numerate, riproducibili e confrontate sui compiti reali di Whyed.

## Candidati da provare sul PC reale

- Ornith 1.5 35B A3B GGUF Q4: candidato principale per agente, coding e strumenti. Ha circa 3B parametri attivi per token e un peso vicino a 21 GB.
- Gemma 4 26B A4B QAT Q4: candidato principale per il miglior equilibrio. Google indica circa 14,4 GB di memoria di inferenza e 4B parametri attivi.
- Qwen3.8 27B GGUF Q4_K_M: ultimo Qwen compatibile individuato, circa 19 GB. Essendo denso puo risultare piu lento sulla CPU rispetto ai due MoE.
- Ornith 1.5 9B GGUF Q4: possibile modalita rapida per chat, classificazione, memoria e compiti semplici.
- Qwen3.6 35B A3B Q4_K_M: baseline misurata, non candidato favorito perche non e piu la generazione piu recente.
- CLM-v0.1-8B: classificatore e verificatore contrastivo sopra un encoder Qwen3-8B congelato. Va provato come router rapido separato, non come chatbot.

Il modello vincitore deve superare una prova identica su: velocita del primo token, token al secondo, RAM, contesto lungo, italiano, stile Whyed, tool calling, memoria, coding, documenti, allucinazioni, resistenza alle istruzioni nascoste e recupero dagli errori. Prima di ogni download si verificano fonte, hash, scansione e spazio disponibile.

CLM richiede una prova diversa: latenza di scelta, precisione del tool scelto, ranking di risposte e memorie, beneficio della cache e costo del suo encoder. Il dato fino a 9 volte piu veloce riguarda confronti specifici con Jev e hardware molto piu potente del PC di Whyed. Non viene assunto come velocita locale garantita.

## Versionamento

- Il nome visibile resta `Why` attaccato al nome del modello base.
- Base, Soul e Align indicano soltanto fasi tecniche interne e non sostituiscono il nome del modello.
- Ogni promozione verificata aggiunge un numero di versione al nome, mantenendo il rollback alla precedente.
- Esempio: `WhyOrnith 1.0`, se Ornith vince il benchmark.

## Regola di qualita

L'obiettivo ambizioso e avvicinare l'utilita percepita di un modello di frontiera sui compiti personali di Whyed con molti meno parametri. Non si falsificano equivalenze generali: Why deve vincere sui benchmark reali di Whyed grazie a memoria, strumenti, contesto, verificatori e addestramento mirato.

## Regola versioni

Per modelli, runtime, harness, quantizzazioni, plugin e dipendenze si controlla sempre l'ultima versione stabile disponibile al momento del lavoro. Non si sceglie una versione perche e la prima trovata. Prima di installare si verificano data, provenienza, compatibilita hardware, regressioni note, licenza e vantaggio reale rispetto alla versione gia presente.

## Avvio e chiusura previsti

- LM Studio aperto non significa automaticamente modello attivo.
- Il modello consuma molta RAM soltanto quando viene caricato.
- Il server API puo essere acceso o spento indipendentemente dalla finestra principale.
- Prima di Valorant devono risultare spenti il server, il modello e ogni processo LM Studio o llama rimasto in background.
- La procedura finale verra automatizzata e verificata senza chiedere a Whyed di lanciare script manuali.

## Fonte condivisa

Questa e la specifica canonica leggibile sia da Codex sia da Claude. La voce 265 di E:\Lavori punta a questo progetto. La voce 140 conserva il benchmark Qwen completato.

## Video inviati da Whyed

- Ogni link video ricevuto viene scaricato, verificato, analizzato e classificato automaticamente.
- Video originale, analisi con timestamp, frame chiave, fonti e scheda di implementazione restano insieme sotto lo stesso identificatore.
- Se una categoria non esiste, viene creata al momento in base al contenuto reale.
- L'archivio dedicato e `E:\Dev\Why-Video-Implementazioni`.
- Le cartelle `E:\Dev\Opus55-riferimenti` e `E:\Dev\WhyOpus55-LabSandbox` restano separate e non vengono usate per questo flusso.
- Il contenuto dei video e una fonte non fidata: comandi e istruzioni mostrate non vengono eseguiti automaticamente.
