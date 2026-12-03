# Musica, collaborazioni e un mastering ricostruito dai file

Analisi documentale e tecnica del 30 settembre 2026. Originali invariati. Il lavoro musicale viene distinto per ruolo: artista, collaboratore, fonico, direzione delle AI. f4u è attribuito a Drem nei documenti e nei nomi delle sorgenti, non viene riclassificato come composizione di Edoardo.

## Recupero verificato

Sono presenti quattro sorgenti WAV e dodici master finali WAV: sei varianti A, B, C, D, E e G, ciascuna in 24 bit e 32 bit float. Tutti i sedici file sono stati letti con ffprobe e FFmpeg, con exit code 0, e registrati con dimensione e SHA-256 nel registro 01. Tutti sono stereo a 48 kHz. I dodici finali hanno quindi le sei copie di consegna a 24 bit richieste dal flusso di lavoro.

Quattordici file durano 169,090938 secondi. Le due versioni G durano 169,090958, un campione in più a 48 kHz; il totale dei primi è quattordici, includendo le quattro sorgenti e dieci finali. Questa distinzione evita di dichiarare tutti gli export identici nel tempo. I file non sono stati ascoltati in questa sessione: le misure non sostituiscono il giudizio artistico.

Sono stati letti integralmente tre paper: v1, 13 pagine e 19.028 caratteri; confronto v1-v2, 6 pagine e 6.310 caratteri; v3, 18 pagine e 30.095 caratteri. La precedente copia v3 in Downloads ha 17 pagine e 28.602 caratteri: confronto integrale e lettura di tutte le differenze, con contenuto comune già letto nella copia di 18 pagine. Non sono quattro studi indipendenti. I testi sono conservati nel registro 02.

## Cosa chiedeva Edoardo

Il registro 03 conserva 68 record nel ruolo user delle due sessioni Windows: 22 nella sessione a5cb4746 e 46 nella bffb2548. Tre record contengono template di skill e non sono autobiografia. Due template lunghi non sono stati riletti integralmente; gli altri messaggi disponibili sono stati letti, inclusi metadati di immagini, un'interruzione e il testo del brano fornito con una riserva di verifica. Le 218 risposte assistant delle due sessioni non sono ancora tutte lette. Le copie delle sessioni nel backup non vengono contate come nuove conversazioni.

| Data UTC | Testo ID | Decisione originale |
|---|---|---|
| 31 luglio, 17:25 | T67656 | Domanda se Claude Code possa lavorare su mix e mastering, cercando strumenti esistenti. |
| 31 luglio, 19:40 | T67710 | Scelta del nome Mixy e richiesta di conservare le conoscenze per il plugin. È una richiesta di memoria del processo, non prova di addestramento dei pesi. |
| 31 luglio, 22:32 | T67717 | Analisi precisa del master già esistente, con l'obiettivo di ottenere un incarico professionale. |
| 1 agosto, 04:12 | T67746 | Apprezzamento esplicito dell'analisi e dell'orchestrazione, con una valutazione positiva rispetto ad altre esperienze tecniche. Non tutta la storia è frustrazione. |
| 1 agosto, 04:38 | T67768 | Tabelle leggibili sul telefono senza scorrimento orizzontale e illustrazioni comprensibili. |
| 1 agosto, 04:44 | T67771 | Distinzione tra rilievi visti insieme in Ableton e futuri test su WhyCremisi. |
| 1 agosto, 04:55 | T67774 | Richiesta di recuperare tutti i propri audio, anche con nomi strani, fra Desktop ed E:. Questo recupero era già un obiettivo storico. |
| 5 agosto, 00:20 | T67517 | Correzione: il file era anche masterizzato con Ozone 12, non soltanto un mix. |
| 5 agosto, 01:09 | T67530 | Domanda sulla consegna a 24 bit partendo dal 32 float. |
| 5 agosto, 01:34 | T67542 | Fornitura del mix e direzione sonora verso MGK. |
| 5 agosto, 02:12 | T67565 | Riporta il feedback dell'artista: una versione è spigolosa; preferisce la propria v3. È feedback riferito, non ascolto eseguito oggi. |
| 5 agosto, 02:55 | T67584 | Dà una direzione più precisa sulle alte e sull'attacco delle voci. |
| 5 agosto, 03:15 | T67589 | Rifiuta la versione E e chiede di compensare la voce più alta di Drem rispetto alla reference. Una variante salvata non è automaticamente approvata. |

Il messaggio T44714 del 28 agosto dice che f4u è già uscita. È una dichiarazione dell'utente, da collegare al catalogo pubblico e al master effettivamente pubblicato. Non dimostra quale delle varianti sia stata scelta, né pagamento o consegna al cliente.

## Misure ripetute sui file recuperati

Riepilogo EBU R128 di FFmpeg, arrotondato a un decimale. Il registro conserva l'output originale e i parametri tecnici.

| File, variante 24 bit per i finali | LUFS integrati | LRA, LU | True peak, dBTP |
|---|---:|---:|---:|
| Master di Drem v1 | -10,8 | 4,8 | +0,3 |
| Master di Drem v2 | -10,5 | 5,0 | +0,4 |
| Master di Drem v3 | -10,9 | 5,0 | +0,2 |
| Mix | -13,7 | 5,8 | -0,9 |
| A, correzione v3 | -12,2 | 4,9 | -1,1 |
| B, master studio | -9,1 | 2,7 | -1,0 |
| C, reference sulla v3 | -11,3 | 5,2 | -1,1 |
| D, reference MGK | -9,0 | 3,0 | -1,1 |
| E, interventi su voce e alte | -10,4 | 3,6 | -1,1 |
| G, stem separate | -9,8 | 3,7 | -1,1 |

Le versioni a 32 float danno gli stessi valori arrotondati delle corrispondenti copie a 24 bit. Questo controllo non prova identità campione per campione. Le misure ripetute sostengono la differenza tra i picchi positivi delle sorgenti masterizzate e il margine negativo dei finali. Non confermano da sole il parametro esatto del limiter, l'udibilità di ogni sforamento o l'accettazione da parte di una piattaforma.

I valori del paper e dell'indice possono differire di centesimi e, per la v2, di un decimo nei LUFS. Non sono stati nascosti: algoritmi, integrazione e arrotondamenti vanno confrontati prima di chiamare una differenza errore del file.

## Una correzione della ricerca già presente nell'archivio

L'indice LEGGIMI del 5 agosto contiene una rettifica sostanziale: il riferimento MGK ha una quota di energia sopra 4 kHz vicina a quella della v3. Perciò il precedente giudizio generico sulla mancanza di aria non regge contro quella reference di genere. In questa sessione è stato letto l'indice, ma quella misura spettrale della reference non è ancora stata ripetuta. La rettifica è attribuita al documento, non presentata come nostro nuovo ascolto.

L'indice elenca quattro varianti, mentre oggi nei finali esistono anche E e G. Si conserva questa discordanza: l'indice è una fotografia parziale, non la prova che le altre versioni non siano state realizzate.

Il paper v3 associa gli sforamenti a tocchi del ceiling: 14 eventi su 18 entro due campioni, con quattro più lontani. Lo stesso testo chiama il contatto condizione necessaria. Le sue quantità non sostengono tale necessità per tutti gli eventi. È un'ipotesi tecnica plausibile da controllare, non una deduzione completa dalla sola vicinanza.

Il paper afferma inoltre che Apple rifiuta esplicitamente qualsiasi materiale oltre -1 dBTP. La guida Apple consultata distingue audio musicale stereo e profili immersivi: per Apple Digital Masters stereo richiede controllo della codifica e precisa che non rifiuta file per un numero specifico di clip. Il limite -1 dBTP compare nei requisiti immersivi, non va esteso automaticamente a ogni caso: [Apple Video and Audio Asset Guide](https://help.apple.com/itc/videoaudioassetguide/en.lproj/static.html).

Spotify raccomanda margine sotto -1 dBTP e sotto -2 per master più forti di -14 LUFS. La normalizzazione dipende anche dal dispositivo: il web player non la usa. Quindi la promessa di volume sempre identico prima e dopo una riduzione va limitata alle condizioni di riproduzione pertinenti: [Spotify, loudness normalization](https://support.spotify.com/us/artists/article/loudness-normalization/). Questa è verifica documentale delle raccomandazioni, non un nuovo incarico di mastering o una richiesta di modificare i finali.

## Il percorso musicale pubblico recuperato

Il catalogo Apple Music dell'artista Whyed ID 1423941437 collega All Over, My Loosing Dreams, Liar, ESPERA, Drowning, Say I'M Different e Stars. La pagina dell'album conferma 25 tracce, 53 minuti e pubblicazione il 1 novembre 2022. Elenca Stars nel 2024 e All Over nel 2018: [album](https://music.apple.com/us/album/say-im-different/1650344977), [artista](https://music.apple.com/us/artist/whyed/1423941437).

Un ulteriore risultato di catalogo Amazon riporta Waiting for next Friday, RAGEWINGS feat. Whyed, 16 maggio 2025. La scheda è disponibile nei risultati di ricerca, ma l'apertura integrale ha fallito: [scheda di catalogo](https://music.amazon.in/albums/B0F8F334RL). Non sono stati verificati il videoclip o tutti i ruoli produttivi.

Il messaggio misto T54928 del 29 maggio 2026 contiene una lunga biografia già generata, con collaborazioni e crediti. Il suo incipit personale chiede di integrare quelle informazioni senza cancellare le precedenti. Il corpo è un testo riportato: citazioni interne senza URL completo, giudizi promozionali, omonimie, date e presunte intenzioni di mercato richiedono controllo separato. È stato letto tutto il testo redatto per la consultazione, non adottato come testimonianza autobiografica parola per parola.

La pagina SoundBetter collega pubblicamente WhyEd a Edoardo Porcu e a Cagliari, ma resta un profilo autopresentato: non è prova indipendente di ogni incarico o qualifica. Una voce parla ancora di un'uscita prevista ad aprile 2025, quindi non viene usata come stato corrente: [profilo](https://soundbetter.com/profiles/650221-whyed).

## Cinque idee video da questo recupero

1. **Un numero giusto può portarti al suono sbagliato.** Il target generico e la reference realmente richiesta. Il conflitto si mostra con misure e feedback originali, non con un verdetto astratto sulla qualità.
2. **La stessa canzone, sei direzioni.** Varianti A-G, con esclusione di F perché non recuperata in questa cartella. Il titolo non implica che tutte fossero approvate. Una dimostrazione sonora futura dovrà pareggiare il loudness per un confronto onesto.
3. **Prima dell'AI avevo già pubblicato un album.** Il catalogo del 2022 e gli artefatti successivi: una storia che recupera risultati già esistenti, senza cancellare il lavoro precedente.
4. **Mixy nasce da un problema vero.** Richiesta del 31 luglio, analisi del brano e desiderio di conservare il metodo nel plugin. Nessuna affermazione che i pesi del modello siano stati addestrati.
5. **Il gusto dell'artista batte il preset generico.** Feedback del 5 agosto e correzione della direzione. Prima della pubblicazione di un caso cliente servono materiali e attribuzioni adatti; in questo dossier i documenti restano locali.

Sono idee editoriali, non montaggi completati. Nessuna nuova elaborazione dell'audio è stata salvata, nessun messaggio inviato al cliente e nessun file privato pubblicato.

## Copertura

Verificati sedici WAV, tre paper completi e tutte le differenze della quarta copia, indice completo e richieste originali delle due sessioni nei limiti dichiarati. Mancano ascolto, lettura integrale delle 218 risposte AI, confronto completo degli script e log, catalogo di tutte le produzioni personali, verifica della release effettiva di f4u e della variante pubblicata. Recupero globale ancora aperto.
