# Ricerca: dai video Opus 5.5 ai video di WhyEd

Verifica web del 30 settembre 2026. Le proposte di adattamento sono nostre decisioni editoriali. Separiamo documentazione Anthropic, metodi dei creator e metriche pubbliche.

## Cosa dice davvero Anthropic

La pagina di lancio descrive Opus 5.5 e le sue capacita. Il modello puo dirigere strumenti e scrivere codice; non e una garanzia che ogni video attribuito a Opus sia stato generato senza altre AI o lavoro umano. [Lancio ufficiale](https://www.anthropic.com/claude-opus-5-5).

Anthropic ha studiato la separazione fra generatore e valutatore per design frontend e sviluppo di applicazioni. I criteri includono coerenza, originalita, esecuzione e usabilita. L autore riferisce cicli di 5-15 iterazioni e casi in cui una versione intermedia era preferibile all ultima. Gli esperimenti discussi coinvolgono Opus 4.5/4.6: **non sono una ricetta ufficiale per video con Opus 5.5**. [Esperimento primario](https://www.anthropic.com/engineering/harness-design-long-running-apps).

Le best practice di Claude Code suggeriscono criteri di verifica concreti e uso delle immagini quando il risultato e visivo. [Documentazione ufficiale](https://code.claude.com/docs/en/best-practices).

Adattamento nostro: prima fissare fonti e significato, poi storyboard, poi render verificabile. Nel presente dossier Codex ha svolto 30 passaggi editoriali; non abbiamo simulato un secondo valutatore indipendente. Nella produzione, la valutazione deve controllare anche il movimento e l uso sul telefono.

## Cosa insegnano i creator

La raccolta Skillry ora espone 389 lavori: 223 motion graphics, 47 explainers, 51 scene 3D e 68 giochi. E una raccolta commerciale e curatoriale, non uno standard Anthropic. [Catalogo verificato](https://skillry.dev/ai-videos/opus-5-5).

L archivio locale di Claude contiene gia le 389 pagine e distingue molti prompt parziali da quelli identici e generici. Non ripetiamo la raccolta in una seconda copia. Fonte locale: E:\Dev\Opus55-riferimenti\03_RICERCHE\2026-09-29-skillry-opus55.md.

Il lavoro twoclipping di 14 secondi usa una forma che passa attraverso stati di interfaccia, con ritmo e continuita. Il prompt archiviato richiede seek deterministico. Il dettaglio web ha restituito errore nella ricontrollata di questa fase: per l analisi del prompt fa fede la copia locale con URL e data, non una nuova verifica del filmato. [Scheda](https://skillry.dev/ai-videos/opus-5-5/twoclipping-402193), [post originale](https://x.com/twoclipping/status/2103273003555402193).

Adattamento nostro: nel video A una piccola frase diventa un filo, poi una rete di reperti. Nel video F un segno diventa madre e tre agenti. Copiamo il principio di continuita, non il loro soggetto, la palette o la sequenza letterale. Non imponiamo 120 BPM a tutti i racconti.

Il tutorial locale REF-004 di Lukas Margerie propone di estrarre reference, analizzare ritmo e stati e verificare frame intermedi. E un metodo del creator, non di Anthropic. Abbiamo esaminato il contact sheet e l analisi temporale gia archiviata, senza dichiarare una nuova visione integrale del tutorial.

## Strumenti esistenti da considerare

La raccolta X-RayLuan segnala Session Story di Jake Moran, una skill basata su HyperFrames che anima la cronologia Claude Code. Il prompt non e pubblicato nella scheda; i link al codice e al post hanno restituito errore in questa verifica. E una pista da ispezionare prima di riscrivere la parte di lettura sessioni, non un componente gia installato o approvato. La stessa raccolta distingue spesso prompt assenti da prompt originali. [Raccolta e Session Story](https://github.com/X-RayLuan/awesome-opus-5-5-video-prompts#session-story-animates-claude-code-history).

Il film di Kevin Ngo mostra che una domanda personale puo essere il centro di un racconto breve; il curatore riferisce JavaScript/Canvas e Web Audio. Il prompt originale non e condiviso nella scheda. Non chiamiamo prompt originale una nostra ricostruzione. [Raccolta](https://github.com/X-RayLuan/awesome-opus-5-5-video-prompts#what-do-you-love--claude-short-film).

La direzione gia scelta qui resta HyperFrames con GSAP 2D, FFmpeg per esportazione e Resolve/Fusion se serve rifinitura. Remotion e escluso dalle regole di Edoardo. Nessun tool nuovo installato per questa ricerca.

## Viralita: cosa sappiamo e cosa no

La classifica locale del 29 settembre contiene uno snapshot del dataset X del 28 settembre: anabology circa 16,85 milioni di visualizzazioni, stephanlivera circa 1,88 milioni, twoclipping circa 961 mila. Sono dati del dossier precedente, **non contatori ricontrollati oggi sui post originali**. Il primo usa anche altri strumenti ed e una scena lunga: non dimostra che un reel minimalista abbia le stesse probabilita. [Dataset e metodologia](https://github.com/zhuyansen/awesome-opus-5.5-video).

Visualizzazioni X, like Instagram, punti Reddit e stelle GitHub non sono un unica classifica. I repost, il pubblico preesistente e la novita del modello sono fattori non isolati. Non abbiamo un confronto controllato che attribuisca i risultati al prompt o alle animazioni.

TikTok Creative Codes propone struttura, suono e linguaggio nativo della piattaforma nel contesto pubblicitario. Lo usiamo come spunto, non come prova sperimentale della viralita organica dei nostri video. [Fonte TikTok](https://ads.tiktok.com/business/en/creative-codes).

YouTube offre metriche per capire il comportamento del pubblico e la retention. Dopo la pubblicazione osservare permanenza, abbandoni e punti di interesse del singolo episodio, con la metrica pertinente al formato; non confrontare ciecamente numeri tra piattaforme. [Guida YouTube](https://support.google.com/youtube/answer/12942217?hl=en), [retention](https://support.google.com/youtube/answer/9314415?hl=en).

## Le decisioni per WhyEd

1. Un bisogno vero nei primi secondi: qualcuno che non perde il filo di me.
2. Un solo oggetto guida la trasformazione. La motion spiega un idea, non dimostra quanto movimento sappiamo aggiungere.
3. Un reperto autentico e leggibile per episodio: frase, richiesta, correzione o progetto realmente provato.
4. Le parole nuove del narratore sono dichiarate adattamenti; le citazioni sono rintracciabili.
5. Il musicista resta nella firma sonora. Usare un tuo master scelto e controllato, non un loop generico soltanto per imitare i demo.
6. Tenere una pausa quando il soggetto la richiede. Il corto del sogno deve poter respirare.
7. Versione migliore conservata separatamente. Trenta modifiche non garantiscono trenta miglioramenti.

## Controllo delle teorie

Il Riflesso si presenta come domanda e metafora personale. Una connessione con temi scientifici non rende dimostrata la teoria. Se si introduce la meccanica quantistica, serve un testo scientifico accurato distinto dalla poesia. [Rovelli, Relational Quantum Mechanics](https://arxiv.org/abs/quant-ph/9609002). Il riferimento non prova le specifiche conclusioni delle chat di Edoardo.
