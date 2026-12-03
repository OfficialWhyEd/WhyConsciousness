# REF-006 - Due esempi "come deve venire un video" (A Vox, B Kurzgesagt)

Analisi propria, 01/10/2026. Fonte: video mandati da Whyed il 30/09.
Onesta': VISTO = guardato nei frame (fogli a intervalli + finestre dense). DEDOTTO = ricavato da parlato, tagli o pratica nota del mestiere. L'audio (musica, SFX) NON e' stato misurato: di lui so solo cio' che dice la trascrizione.

Frame chiave: `E:\Dev\Opus55-riferimenti\04_FRAME_CHIAVE\REF-006\` (nome = minuto-secondo_video_contenuto).
Trascrizioni: `REF-006_trascrizione_A.txt`, `REF-006_trascrizione_B.txt` (faster-whisper small).

---------------------------------------------------------------------
## PARTE A - Vox, "The real reason Boeing's new plane crashed twice"
---------------------------------------------------------------------
Link: https://youtu.be/H2tuKiiznsY (canale Vox, 15/04/2019). Whyed: "come deve venire un video".

### Dati tecnici (ffprobe)
- File: `01_VIDEO_ORIGINALI\REF-006\A_H2tuKiiznsY.mp4`, 94.853.402 byte
- SHA-256: [CHIAVE RIMOSSA]
- Durata 359,034 s (5:59). 1920x1080, VP9, 23,976 fps. Audio Opus 48 kHz stereo.
- Tagli rilevati (soglia 0,3): 41, quindi 42 inquadrature, medio 8,5 s. La scene detection sottostima: molta grafica si trasforma senza stacco (il numero vero di "cambi" e' piu' alto).

### Shot list (VISTO sui frame, parlato dalla trascrizione)
| Tempo | Cosa si vede | Parlato |
|---|---|---|
| 0:00-0:03 | Motore distrutto su terra, foto vera ritagliata. Una X (due tratti blu/bianchi) e scritta serif lilla "Airplane engine" | "This is an airplane engine." |
| 0:04-0:35 | Filmato vero + mappe, date, "157 people" | Crash ET302, Lion Air 610, Boeing 737 MAX-8 |
| 0:27 | Titolo "Boeing 7(37)" sans chiaro su fondo grigio-nero, aereo bianco al tratto che entra da destra sotto la scritta | "Boeing and Airbus" |
| 0:44-0:56 | Torta quote mercato: 38% lilla Boeing, 28% blu Airbus, grigio Others. Etichette serif con sottolineatura colorata che punta alla fetta | "fierce rivalry" |
| 1:05-1:30 | A320 sopra, 737 sotto, "NEW" serif grande, "+15%" piccolo, motore evidenziato da un ovale rosso tratteggiato | A320 Neo, 15% piu' efficiente |
| 1:55-2:15 | Schizzo al tratto: 737 accanto ad A320 in SPLIT verticale (linea nera al centro), motori con contorno rosso tratteggiato e pezzi numerati; tutto su fondo bianco | "Notice how the 737 is lower" |
| 2:54 | Barre ordini A320neo vs 737 Max 2011/2012: blu Airbus 1.226, lilla Boeing 150; poi 478 vs 914. Le barre crescono da sinistra | raccontano la corsa |
| 3:12 | Aereo inclinato, "Too high" in rosso, "Safe zone" in azzurro, "flight path" corsivo ruotato, linee tratteggiate | muso troppo in alto |
| 3:24 | Aereo bianco, FRECCIA GIALLA ad arco che ruota il muso in giu', etichetta "stabilizer" con filo rosso | "push the nose downward" |
| 3:30 | "Maneuvering Characteristics Augmentation System" parola per parola in 4 righe bianche, aereo piccolo sopra | "MCAS" |
| 3:42 | Ritaglio New York Times su fondo chiaro: paragrafo con barra gialla a sinistra, evidenziatore giallo su "were essentially the same" | "minimal additional training" |
| 4:12 | Grafico altitudine/tempo Lion Air 610 (asse a tacche) sopra mappa satellitare con traccia rossa tratteggiata | "flight report" |
| 5:00 | Titolo di giornale NYT, evidenziatore giallo su una frase, resto del testo sfumato al 30% | "could not regain control" |

### Composizione, palette, tipografia (VISTO)
- Fondo quasi sempre grigio-nero caldo (circa #1d1d1f) con una forma piu' scura a ellisse molto morbida, quasi invisibile: da' profondita' senza gradienti forti.
- Aereo e schizzi: linea bianca pulita, riempimento bianco, ombre grigie minime. Stile "disegno tecnico", non cartone.
- Palette dati: lilla pastello (Boeing), blu polvere (Airbus), grigio (altri); rosso corallo e giallo SOLO per avvertimento e azione. Ogni colore ha un ruolo fisso per tutto il video (Airbus sempre blu, Boeing sempre lilla).
- Tipografia: serif con grazie per etichette e numeri grandi (38%, NEW, Others), sans grassa bianca per titoli-definizione ("Maneuvering Characteristics..."), sans piccola per fonti sotto ai grafici. Corsivo ruotato per "flight path".
- Logo Vox in alto a destra sempre presente; fonte in corpo minuscolo sotto ogni grafico.
- Fondi chiari (bianco/grigio) per ritagli di giornale e schizzi, scuri per il resto: si alterna chiaro/scuro per "documento contro racconto".

### Movimento, easing, transizioni (VISTO + DEDOTTO)
- Le forme non si dissolvono: il titolo "Boeing 737" entra scorrendo, l'aereo arriva dallo stesso lato. Le etichette hanno un FILO sottolineato che parte dal testo e indica l'oggetto (aggancio visibile).
- Barre e torta si disegnano in crescita (circa 0,6-1 s per elemento) con ease-out morbido. DEDOTTO: curva tipo cubic-out, niente rimbalzi.
- Freccia gialla: si disegna lungo l'arco e poi resta. Evidenziatore: la barra gialla scorre da sinistra sulla frase (circa 0,4 s).
- Camera lenta (zoom/pan di pochi percento) sui ritagli di giornale anche quando il testo e' fermo.
- Transizione dominante: sostituzione a tagli netti sul parlato, oggetti che escono/entrano; tra chiaro e scuro stacco diretto.
- A circa 24 fps reali: movimento appena scandito, non fluido a 60.

### Rapporto con musica e voce
- La voce narrante guida tutto: ogni frase nuova (o dato) = nuova immagine o nuovo elemento. DEDOTTO: il montaggio e' scritto sul testo, le parole chiave compaiono nell'istante in cui vengono dette ("Too high", "NEW").
- Silenzi e pause dopo i numeri pesanti ("157 people died." a 13,8-15,8 s) con immagine ferma: la tenuta e' parte del ritmo.
- Musica: DEDOTTO sottofondo a bassa intensita'; non misurata.

### Tecnica probabile
- After Effects (etichette con filo, barre, freccia) con illustrazioni vettoriali Illustrator. DEDOTTO dallo stile: e' il workflow tipico Vox.
- Ricostruzione: HyperFrames/GSAP (SVG path per filo e freccia con dashoffset, clip-path per evidenziatore, transform per barre). Gia' tentato: `E:\Dev\WhyOpus55-LabSandbox\test\16-rifaccio-vox`. Nessun bisogno di Three.js, Blender o Remotion.

### MOSSE DA RUBARE (A)
- **Un colore = un ruolo**: per tutto il video Airbus e' sempre blu polvere, Boeing sempre lilla, avviso sempre corallo, azione sempre giallo. Il colore dice "chi e'" prima che lo leggi.
- **Etichetta con filo sottolineato**: il testo serif ha sotto una linea colorata (2-3 px a 1080p) che si allunga in circa 0,4 s fino all'oggetto. Niente frecce generiche.
- **Barre e torta che crescono**: ciascun elemento 0,6-1 s, ease-out, sfalsati di 0,15 s; il numero compare a fine crescita (0,2 s dopo).
- **Evidenziatore su citazione**: barra gialla che scorre da sinistra in 0,4 s, resto del paragrafo sfumato al 30%: l'occhio va dove deve.
- **Freccia che si disegna dove serve l'azione**: arco giallo, 14-20 frame, poi etichetta con filo rosso "stabilizer".
- **Schizzo a split verticale** per confronto: linea centrale, due versioni, contorni rossi tratteggiati sui soli elementi che cambiano.
- **Parola per parola su definizioni lunghe**: 4 righe a blocco, una parola alla volta, a ritmo parlato.
- **Chiaro/scuro come significato**: fondo scuro = racconto, fondo chiaro = documento citato.

---------------------------------------------------------------------
## PARTE B - Kurzgesagt, "This Is What a Godlike Civilization Would Look Like"
---------------------------------------------------------------------
Link: https://youtu.be/QW_jlUn4gA8 (canale Kurzgesagt, 22/09/2026). Whyed: "ancora meglio ma piu' complesso".

### Dati tecnici (ffprobe)
- File: `01_VIDEO_ORIGINALI\REF-006\B_QW_jlUn4gA8.mp4`, 125.433.696 byte
- SHA-256: [CHIAVE RIMOSSA]
- Durata 851,734 s (14:11). 1920x1080, AV1, 60 fps. Audio Opus.
- Tagli rilevati: 114 (medio 7,4 s per inquadratura), ma moltissimi cambi avvengono per trasformazione degli oggetti e per zoom, non per stacco.

### Shot list (VISTO sui frame chiave)
| Tempo | Cosa si vede |
|---|---|
| 0:05 | Spazio viola scuro, razzi e pianeti a facce sorridenti, riga di luce verde: apertura "lo spazio come lo immaginiamo" |
| 0:10 | Colonia mineraria: asteroidi, pianeta con anello, stazione spinosa luminosa su tramonto giallo |
| 0:20 | Primo piano di una bambina/cavernicola con stelline negli occhi, fumetto "MOOOOORE!!!" viola su bianco |
| 0:30 | Alieno verde gigante con nucleo luminoso e simbolo atomo in mano, citta' fantascientifica dietro |
| 0:50 | Terra inquinata isometrica su fondo viola: ciminiere con fumo nero, fossili, piramide rossa |
| 1:20 | Isometria di una citta' con finestrella circolare sul fondo che mostra un personaggio (alieno etichettato) |
| 2:00 | Isometrico piatto teal, personaggio su piedistallo giallo: una sola cosa, vuoto attorno (stock "MORE") |
| 2:30 | Scienziata al microscopio su azzurro ciano saturo, libri e provette |
| 2:50 | Griglia isometrica azzurra con una piastrella che si accende (chip) |
| 3:00 | Citta' futuristica costruita su una tessera sopra la griglia, luce a cono |
| 3:30 | Bambina che tiene un pianeta in mano, attorno sei tessere isometriche (aereo, ciminiera, auto, ufficio, flaconi, sedia) |
| 4:10 | Fondale marino blu notte, meduse/bolle luminose: vita aliena diversa |
| 6:10 | Sponsor (Planet Wild): scena gialla/arancio con laptop, QR in basso a sinistra, etichetta "Advertisement" |
| 6:40 | Sei tessere isometriche di biologia (funghi, DNA, gatto a un occhio, cervello, mostro rosa) sotto una testa |
| 8:40 | Striscia viola a blob con puntini sopra martello e sedia: materiali "a livello piccolo" |
| 10:40 | Nucleo atomico che esplode con raggi bianchi e etichetta "Nucleus" viola su fondo blu notte |
| 12:20 | Boccetta con vortice rosa, cartellino arancio "Quantum Vacuum" su rosa pallido |
| 13:00 | Bambino con le mani sul viso in un cielo di nuvole-arcobaleno e torri: chiusura |

### Composizione, palette, tipografia (VISTO)
- Vettoriale piatto, ogni personaggio ha contorno solo nel colore della sua ombra (niente linee nere). Forme arrotondate, occhi grandi, proporzioni "morbide".
- Palette: il fondo cambia con il capitolo e COMUNICA (viola/magenta per il cosmo, azzurro/ciano per la ricerca, teal/turchese per la Terra, blu notte per il micro). Dentro ogni scena: 1 colore dominante di fondo + 2-3 accenti saturi e un giallo caldo per la luce.
- Luce finta: aloni radiali intorno ai nuclei luminosi, raggi bianchi a stella, bagliori sfumati sullo sfondo. Il bokeh e' fatto di cerchi sfocati.
- Tipografia: poca. Etichette a cartellino a tinta unita (viola o arancio, angoli stondati, punta sotto) con sans arrotondata bianca ("Nucleus", "Quantum Vacuum"). Fumetti bianchi con testo viola grassetto.
- Isometrica a griglia azzurra per tutti i concetti di "sistema" (civilta', economia, biologia): ogni idea e' una piastrella-oggetto su un quadrato scuro.
- Grande livello di profondita': 3-5 piani (primo piano sfocato, soggetto, sfondo, atmosfera).

### Movimento, easing, transizioni (VISTO + DEDOTTO)
- Transizione-firma: l'oggetto e' il passaggio. Visto solo il risultato a frame separati: la piastrella che si accende a 2:50 diventa citta' a 3:00 (stessa griglia, stessa posizione). DEDOTTO (non visto in movimento continuo) che il passaggio sia una trasformazione e non uno stacco.
- Zoom di scala: dal pianeta alla tessera, dalla tessera al chip, al nucleo (verso il piccolo). La camera scende attraverso le scale: e' il tema del video reso con il movimento.
- Wipe a schermo diviso e finestrelle circolari (a 1:20) per confronti.
- Personaggi con rimbalzo morbido (ease out back, DEDOTTO dal carattere) all'ingresso; oggetti sulla griglia "scendono" dall'alto e si assestano.
- Particelle e bagliori pulsano a bassa frequenza (circa 1-2 s per ciclo). DEDOTTO.
- 60 fps pieni: i movimenti sono fluidi, il contrario di Vox.

### Rapporto con musica e voce
- La voce (trascrizione, 140-150 parole al minuto circa) da' il ritmo: un concetto ogni 3-5 secondi, scritto in frasi di 3-4 secondi ("Bigger is better." "Big is good."). Ogni frase = un cambio di scena o di oggetto.
- Contrasto "MORE!!!" a 0:20 sul picco emotivo con stacco a bianco: la grafica urla quando il testo urla.
- Sponsor a 6:10 fuori stile (segnalato "Advertisement") con transizione dedicata: separa pubblicita' e contenuto.
- Musica: DEDOTTO (cinematica, sale sul finale). Non misurata.

### Tecnica probabile
- After Effects con rig di personaggi (Duik/Joysticks) + Illustrator, pipeline tipica Kurzgesagt. DEDOTTO.
- Ricostruzione parziale: SVG animato con GSAP per tessere isometriche e cartellini; Canvas per particelle e bagliori (con seed); camera = transform su un gruppo con zoom in scala log. Blender solo per il caso 3D isometrico con luci. Three.js non serve se si resta isometrico 2D. Personaggi complessi = non in codice: usare asset Gemini/generati (regola del workflow video) e animare con parallasse.

### MOSSE DA RUBARE (B)
- **Il fondo dice il capitolo**: un colore pieno per capitolo (cosmo viola, ricerca azzurro, terra teal, micro blu notte). Cambia solo al cambio di tema, non a ogni frase.
- **Una piastrella isometrica per idea**: quadrato scuro 0,4 s per apparire (scende dall'alto di 6% e si assesta), sopra un solo oggetto; fino a 6 per quadro.
- **L'oggetto e' la transizione**: l'ultimo elemento della scena (piastrella accesa, ciminiera) cresce fino a riempire il quadro in 0,6-0,9 s e diventa la scena dopo. Niente dissolvenze.
- **Zoom di scala verso il piccolo**: camera che scende 3 livelli (pianeta, tessera, atomo) in 5-6 s con ease in-out; combacia con quello che dice la voce.
- **Bagliore radiale attorno al nucleo**: alone dello stesso colore dell'oggetto a 35% e raggi a stella; pulsa 1-2 s per ciclo.
- **Cartellino a tinta unita con punta**: etichetta viola o ocra, angoli stondati, 0,25 s per comparire con scala da 0,8 a 1 (back-out leggero).
- **Picco emotivo a tutto schermo**: a 0:20, primo piano + fumetto bianco e scritta a caps su bianco, per una sola battuta.
- **Sponsor separato**: sfondo e stile diversi + etichetta "Advertisement" (utile solo se serve un inserto).

---------------------------------------------------------------------
## Confronto A contro B (per capire la differenza "piu' complesso")
- A: pochi elementi, regole ferree, un ruolo per ogni colore, 24 fps. Complessita' = chiarezza dei dati.
- B: molti livelli, personaggi, luce, camera che scende di scala, 60 fps. Complessita' = mondo costruito con asset.
- Per WhyMotion: da A si prende il metodo (colori con ruolo, etichette con filo, evidenziatore); da B il passaggio (oggetto come transizione) e la profondita' a piani.
- Da evitare: copiare la palette viola/arancio di B (l'arancione non e' accento ammesso nelle proposte) e lo stile dei personaggi (non riproducibile a mano in codice).

## Dove applicare
- Video di spiegazione con dati e fonti: A. Video filosofico/cosmico di Whyed (scale, quantistica): B, in particolare zoom verso il piccolo.
