# Riferimenti video e adattamento a WhyEd

Verifica del 30 settembre 2026. Sono state lette le descrizioni degli autori e la documentazione; non abbiamo effettuato una nuova analisi completa dei filmati o misurato la loro viralita. Prosegue la ricerca gia presente in 03 RICERCA/RICERCA-VERIFICATA.md.

## Fonte ufficiale Anthropic

Le best practice chiedono di rendere verificabile il risultato con controlli concreti e, per lavori visivi, confronto di screenshot. Propongono esplorazione, piano e implementazione con verifica. [Documentazione ufficiale](https://code.claude.com/docs/en/best-practices).

La pagina di lancio Opus 5.5 e stata ricontrollata. Descrive capacita e risultati, ma in quella pagina non abbiamo trovato una procedura specifica per motion graphics. Non attribuiamo ad Anthropic le ricette dei creator. [Lancio](https://www.anthropic.com/claude-opus-5-5).

## Due descrizioni di creator da cui prendere principi

**Daydream:** l'autore dichiara esperienza nell'editing e di essere cofondatore dello strumento. Il lavoro usa Opus 5.5 con Daydream; menziona microanimazioni e iterazioni. Nei commenti riconosce che il ritmo puo essere troppo veloce. Non e un benchmark indipendente. [Post originale](https://www.reddit.com/r/ClaudeAI/comments/1wo7gsh/i_made_this_launch_video_with_opus_55/).

**Maintra:** l'autore descrive un promo verticale di 34 secondi realizzato a partire da screenshot, con direzione e modifiche in conversazione. Nei commenti presenta un prompt di riferimento con rendering deterministico, sincronizzazione sonora, una funzionalita per scena e ritorno al nero per il loop. Il prompt proposto nei commenti non e certificato come prompt iniziale identico. [Post originale](https://www.reddit.com/r/Anthropic/comments/1wo6dse/opus_55_turned_a_few_app_screenshots_into_this/).

## Adattamento nostro alle storie recuperate

1. **La prova entra presto.** FruitFly: prima il reperto della richiesta, poi il grafico vero. QUANTA: prima la decisione originale, poi le immagini astratte.
2. **Ogni trasformazione significa qualcosa.** La compressione raccoglie molti segni in un'immagine. La genealogia apre tre rami. La memoria ricongiunge due date.
3. **Il suono nasce dalla tua identita.** Una traccia autentica e verificata, non audio generico. Prima associare i file alla loro provenienza; conservare 24 bit e 48 kHz nella lavorazione audio.
4. **Ritmo comprensibile.** Una citazione deve essere leggibile; controllare playback reale e pause, non soltanto contact sheet. I cambi di scena possono seguire il suono senza imporre lo stesso BPM a ogni storia.
5. **Montaggio 2D nello stile gia scelto.** Schermate autentiche e forme piatte, con HyperFrames/GSAP e verifica FFmpeg se e quando si realizza il video. Le ricette 3D dei creator non diventano il nostro stile. Nessun nuovo editor installato in questa fase.
6. **Versioni confrontabili.** Conservare un render precedente e giudicare chiarezza, fedelta alle prove e movimento. Trenta iterazioni non garantiscono un miglioramento: il criterio e l'esito osservato.

Questi sei punti sono la nostra applicazione editoriale delle fonti, non regole ufficiali Anthropic specifiche per video e non una promessa di viralita.

## Fonte scientifica per FruitFly

Shiu e collaboratori presentano un modello computazionale del cervello di Drosophila basato sul connectome per studiare trasformazioni sensorimotorie. Questo e il contesto del modello locale: va citato nei video, senza attribuire a WhyEd la scoperta o il mapping originale del cervello. [Articolo primario](https://www.nature.com/articles/s41586-024-07763-9).
