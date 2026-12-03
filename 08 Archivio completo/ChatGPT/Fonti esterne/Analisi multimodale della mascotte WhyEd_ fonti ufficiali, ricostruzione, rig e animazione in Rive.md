# Analisi multimodale della mascotte WhyEd: fonti ufficiali, ricostruzione, rig e animazione in Rive

_Report di ricerca approfondita di ChatGPT, convertito dal JSON dell'export._

## Il report

# Analisi multimodale della mascotte WhyEd: fonti ufficiali, ricostruzione, rig e animazione in Rive

## Sintesi esecutiva

La prima conclusione importante è terminologica: **nelle fonti pubbliche WhyEd non emerge, allo stato della ricerca del 15 settembre 2026, una singola mascotte universale formalmente definita come “la mascotte ufficiale WhyEd”**. La documentazione primaria del portfolio descrive invece una strategia **“Mascotte come Sistema”**, nella quale ogni applicazione dell’ecosistema può avere una propria mascotte animata; cita esplicitamente **BotFace** per WhyCremisi e **WhySpidey** per WhyCalendar. Per WhyCremisi, il portfolio identifica inoltre BotFace come **“Mascotte SVG · 9 stati emotivi”**; WhyCalendar viene descritto con **WhySpidey come mascotte animata pixel-art GSAP**. citeturn31view0

Perciò, in questo report tratto **BotFace come candidato canonico principale** per la richiesta al singolare: è la mascotte WhyEd meglio documentata pubblicamente, dispone di almeno due immagini ufficiali direttamente servite dal portfolio e possiede una specifica tecnica ufficiale minima — SVG e nove stati emotivi. Questa è però una **scelta metodologica**, non la prova che BotFace sia il personaggio corporate universale di WhyEd. citeturn31view0turn32view3turn32view4

L'asset pubblicato più leggibile mostra una **testa/maschera robotico-aliena frontale, simmetrica nella struttura ma resa con facce poligonali asimmetricamente illuminate**, priva di corpo, capelli, abiti o accessori. La forma è compatta, affusolata verso il mento, con due grandi orbite poligonali scure e una sottile bocca geometrica. Il linguaggio è chiaramente **low-poly/faceted**, in scala di grigi su fondo quasi nero. Una seconda immagine ufficiale mostra lo stesso volto integrato nell'interfaccia WhyCremisi, dimostrando che il design è pensato per rimanere leggibile anche a dimensioni relativamente piccole. citeturn32view3turn32view4

![BotFace / WhyCremisi, asset ufficiale pubblicato dal portfolio WhyEd](https://whyed-portfolio.vercel.app/projects/whycremisi-2.jpg)

*Asset ufficiale WhyCremisi pubblicato dal sito WhyEd; la fonte primaria è il portfolio stesso. La fotografia/raster pubblicata non equivale tuttavia al master SVG dichiarato nel portfolio.* citeturn32view4

Dal punto di vista tecnico, **BotFace è un caso particolarmente favorevole per Rive**. Non richiede, nella sua forma oggi documentata, un classico rig scheletrico da personaggio umano: la soluzione più efficiente è un **rig vettoriale 2D parametrico** composto da gruppi di faccette, forme oculari, bocca, trasformazioni della testa e deformazioni controllate. Rive permette di importare SVG come grafica vettoriale modificabile, costruire skeleton e pesi quando servono, creare IK, Joystick per occhi/bocca/pose, Blend States, più layer di State Machine e Data Binding tramite View Models. Per i progetti nuovi, Rive raccomanda oggi Data Binding al posto dei vecchi State Machine Inputs. citeturn37search0turn45search2turn40search1turn45search3turn45search1turn45search5

La raccomandazione di produzione è quindi:

**SVG master canonico → Rive vector rig → State Machine multistrato → Data Binding → `.riv` runtime.**

Il rig dovrebbe separare almeno `shell`, `eyes`, `mouth`, `facets`, `highlights` ed eventuali `fx`; utilizzare **morph/deformazioni e Blend States per le emozioni**, `Solo` o forme discrete per blink/visemi, un Joystick XY per sguardo e faux-3D head turn e trasformazioni di gruppo per idle/bob. Le ossa diventano utili solo qualora BotFace acquisisca collo, corpo, appendici o elementi elastici.

La parte che **non può essere ricostruita in modo filologicamente ufficiale dai materiali pubblici disponibili** comprende: nomi dei nove stati emotivi, SVG sorgente, struttura dei layer originari, valori colore specifici del volto, spessori vettoriali canonici, viste laterale/posteriore/¾ ufficiali, materiali 3D, eventuale scheletro originario e licenza dell'artwork. Questi dati devono quindi restare marcati come **non specificati**, evitando di trasformare ipotesi di produzione in presunti standard WhyEd. Il portfolio contiene invece una vera guida di brand con palette, tipografia, motion principles e anti-pattern, che può fungere da vincolo ufficiale per la ricostruzione. citeturn32view0

## Audit delle fonti ufficiali e inventario degli asset

La fonte primaria più importante è il portfolio WhyEd attualmente pubblicato. Oltre a descrivere l'identità professionale WhyEd, documenta esplicitamente il principio “Mascotte come Sistema”, BotFace, WhySpidey e l'integrazione delle mascotte con lo stato interno delle applicazioni. La repository ufficiale del portfolio contiene inoltre `DESIGN.md`, una vera **brand bible sintetica**, con palette cromatica, font, regole di motion e anti-pattern. citeturn31view0turn32view0

### Fonti pubbliche trovate e priorità

| Priorità | Fonte | Natura | Informazioni utili alla mascotte | Valutazione |
|---|---|---|---|---|
| **A — primaria** | Portfolio WhyEd live | Sito ufficiale del progetto/persona | Definisce “Mascotte come Sistema”, BotFace SVG con 9 stati emotivi, WhySpidey, schermate dei progetti | **Fonte canonica principale**. citeturn31view0 |
| **A — primaria** | `DESIGN.md` del repository `OfficialWhyEd/whyed-portfolio` | Brand/styleguide ufficiale | Palette esatta, tipografie, grain, motion intensity, regole e anti-pattern | **Fonte canonica per il brand**, ma non è un character bible dedicato a BotFace. citeturn32view0 |
| **A — primaria** | Asset `whycremisi-2.jpg` servito dal portfolio | Artwork ufficiale pubblicato | Vista frontale ad alta leggibilità del volto BotFace | **Reference visiva principale**. citeturn32view4 |
| **A — primaria** | Asset `whycremisi-live.png` servito dal portfolio | Screenshot ufficiale dell'app | BotFace nella UI reale, utile per verificare leggibilità a scala ridotta e contesto | **Reference di utilizzo reale**. citeturn32view3 |
| **A — primaria** | GitHub `OfficialWhyEd` | Profilo/repository ufficiali | Provenienza dell'ecosistema software e del portfolio | Utile per provenienza e versionamento. citeturn26view0 |
| **A/B — primaria di progetto** | WhyCavalry repository e microsito | Progetto WhyEd pubblico | Conferma la continuità del linguaggio WhyEd verso motion graphics/animazione e l'account `@whyed.music` | Contestuale; non è fonte del character model BotFace. citeturn21view0turn24view0 |
| **A/B — primaria di progetto** | WhyPost repository | Progetto WhyEd pubblico | Ulteriore conferma dell'ecosistema e dei canali social WhyEd | Contestuale. citeturn30view0 |
| **B — canale controllato** | Instagram `@whyed.music` | Social ufficiale collegato dai progetti WhyEd | Possibile materiale visuale/social aggiuntivo | Utile come reference, ma meno affidabile di source files/versionati. citeturn11search1turn21view0 |
| **C — profilo first-party su terzi** | SoundBetter | Profilo professionale | Verifica dell'identità WhyEd/Edoardo e visual identity personale | Non è una character source. citeturn8view2 |
| **C — piattaforme musicali** | Spotify / Apple Music | Canali di distribuzione | Artwork musicali e identità artistica | Bassa rilevanza per il rig della mascotte. citeturn3search3turn3search15 |

Non è emerso pubblicamente, attraverso le fonti indicizzate consultate, **un manuale di character design dedicato a BotFace**, né un file SVG scaricabile e chiaramente identificato come master, né un `.ai`, `.eps`, `.fig`, `.psd`, `.riv`, model sheet o pacchetto di brand assets dedicato alla mascotte. Il fatto che il portfolio la definisca “Mascotte SVG” dimostra che una rappresentazione SVG esiste o è stata usata nel prodotto, ma non dimostra che il master sia pubblicamente distribuito. citeturn31view0

### Inventario delle immagini ad alta risoluzione reperite

| Asset | Risoluzione osservata | Provenienza | Contenuto | Valore per la ricostruzione |
|---|---:|---|---|---|
| `whycremisi-2.jpg` | **768 × 768 px** | Server del portfolio WhyEd | BotFace frontale, grande, isolato su nero dentro cornice arrotondata | **Massimo**: silhouette, faccette, occhi, bocca, rapporti geometrici. citeturn32view4 |
| `whycremisi-live.png` | **1000 × 770 px** | Server del portfolio WhyEd | Interfaccia WhyCremisi con BotFace nel pannello destro | **Molto alto**: prova di resa a piccola scala, contesto UI e contrasto. citeturn32view3 |
| `whycalendar.png` | **1024 × 1024 px** | Server del portfolio WhyEd | Marchio WhyCalendar, non WhySpidey | Solo contesto di sub-brand; **non deve essere confuso con una vista della mascotte**. citeturn32view5turn31view0 |
| Immagini WhyEmuGBA | **1024 × 1024 px circa nelle versioni mostrate** | Server del portfolio WhyEd | Identità grafica di altro progetto | Utili esclusivamente per comprendere quanto l'ecosistema WhyEd consenta sub-brand molto diversi. citeturn32view6turn32view7 |

Una conseguenza importante è che **non bisogna costruire un “average WhyEd style” mescolando casualmente i colori di WhyCalendar o WhyEmuGBA con BotFace**. Il documento di design del portfolio stabilisce la palette corporate WhyEd; i singoli prodotti possono avere identità visive proprie. citeturn32view0turn31view0

### Stato di verifica dei dati richiesti

| Elemento | Stato |
|---|---|
| BotFace è una mascotte WhyEd/WhyCremisi | **Verificato**. citeturn31view0 |
| BotFace nasce/è usato come SVG | **Verificato**. citeturn31view0 |
| Esistono nove stati emotivi | **Verificato**. citeturn31view0 |
| Nomi e disegni dei nove stati | **Non specificati nelle fonti pubbliche trovate** |
| BotFace è *la* mascotte corporate universale WhyEd | **Non verificato**; le fonti parlano di più mascotte. citeturn31view0 |
| WhySpidey è la mascotte WhyCalendar | **Verificato**. citeturn31view0 |
| SVG master BotFace pubblicamente scaricabile | **Non trovato** |
| Character styleguide / turnaround ufficiale | **Non trovato** |
| Vista laterale, posteriore, ¾ ufficiale | **Non trovate** |
| Colori esatti specifici delle faccette BotFace | **Non specificati** |
| Licenza dell'artwork BotFace | **Non specificata nelle fonti esaminate** |

## Analisi visiva, palette e model sheet

L'artwork principale presenta BotFace frontalmente, su asse verticale quasi perfetto. La silhouette complessiva ricorda una **maschera/cranio tecnologico a guscio poligonale**: calotta più ampia nella metà superiore, restringimento nella zona mandibolare e mento appuntito/poligonale. La lettura semantica deriva quasi interamente da tre elementi: calotta, grandi orbite e sottile apertura della bocca. Non sono visibili orecchie, capelli, collo, busto, arti, abiti o accessori. citeturn32view4

La geometria è intenzionalmente **low-poly**. Il volume non è suggerito da sfumature morbide, pittura o texture fotografiche, ma da poligoni contigui con luminanze differenti. Le grandi facce triangolari e quadrangolari costruiscono fronte, tempie, zigomi, naso/centro facciale, mandibola e mento. La topologia visiva presenta una forte linea mediana, ma il valore tonale dei poligoni non è identico tra destra e sinistra, cosa che evita l'aspetto di semplice icona piatta. citeturn32view4

Gli occhi sono volutamente sovradimensionati: ciascuno appare come una cavità poligonale scura racchiusa da uno o più anelli grigio-chiari. La loro geometria è più vicina a un ottagono irregolare che a una forma anatomica. La bocca è invece estremamente ridotta, composta da una sottile linea chiara spezzata/curvata e da una zona mandibolare poligonale. Questa sproporzione **occhi molto informativi / bocca minimale** è ideale per un assistente AI: emozione, ascolto e “attenzione” possono essere comunicati soprattutto dagli occhi. citeturn32view4turn32view3

### Proporzioni ricavabili dall'artwork frontale

Le seguenti misure sono **stime geometriche di ricostruzione**, non quote ufficiali. L'incertezza pratica è circa ±3–5% perché il master vettoriale non è disponibile.

| Landmark | Coordinate normalizzate consigliate, con altezza testa = 100 U | Stato |
|---|---:|---|
| Altezza testa | 100 U | riferimento |
| Larghezza massima testa | **~76–80 U** | osservazione stimata |
| Asse verticale | X = 0 | fortemente supportato dalla simmetria |
| Linea centro occhi | Y ≈ 49–53 U | stima |
| Centro occhio sinistro/destro | X ≈ ±21–23 U | stima |
| Larghezza singola orbita | ≈ 22–26 U | stima |
| Altezza singola orbita | ≈ 20–23 U | stima |
| Linea bocca | Y ≈ 80–83 U | stima |
| Larghezza bocca | ≈ 43–48 U | stima |
| Estremità mento | Y = 100 U | riferimento |
| Inizio forte restringimento mandibolare | Y ≈ 70–74 U | stima |

La **front view** può quindi essere ricostruita con buona fedeltà dal reference 768×768. Le altre viste non possono essere chiamate “ufficiali”: non sono documentate. Per una produzione rigorosa suggerisco di denominare le tavole generate `INTERPRETATION_3Q`, `INTERPRETATION_SIDE` e `INTERPRETATION_BACK` fino all'approvazione formale, anziché inserirle direttamente nel canonical asset pack. citeturn32view4

### Interpretazione 2D/2.5D/3D consigliata

| Vista | Specifica produttiva |
|---|---|
| **Front** | Deve coincidere con il raster ufficiale entro una tolleranza visiva minima. È la vera reference canonica disponibile. |
| **3/4** | Trattare il cranio come guscio convesso low-poly; comprimere l'occhio lontano, spostare linea centrale e faccette verso il lato opposto. Non inventare elementi anatomici nuovi. |
| **Side** | Considerarla una interpretazione: calotta convessa, faccia leggermente inclinata, mento arretrato; l'occhio dovrebbe diventare una cavità laterale stretta. |
| **Back** | **Completamente non specificato**. La scelta più conservativa è un guscio low-poly neutro senza loghi, porte o accessori inventati. |
| **Depth** | Per un modello 2.5D, una profondità equivalente a ~25–32% dell'altezza della testa è sufficiente a produrre un head turn credibile senza trasformare il design in un cranio realistico. |

Per Rive non è necessario costruire fisicamente queste quattro viste. Un **faux-3D turn ±20–25°** ottenuto mediante Joystick, deformazioni e spostamento delle faccette è sufficiente per la maggior parte delle UI. Una vera vista laterale diventa necessaria solo quando il personaggio deve ruotare oltre circa 35–45° o essere usato in scene cinematografiche.

### Palette ufficiale WhyEd

La guida `DESIGN.md` fornisce gli unici colori esatti che possono essere definiti **ufficiali** senza inferenza. citeturn32view0

| Token | HEX | RGB | Funzione ufficiale |
|---|---|---:|---|
| `--void` | `#08090E` | 8, 9, 14 | fondo principale |
| `--void2` | `#0E1018` | 14, 16, 24 | pannelli / fondo secondario |
| `--paper` | `#F0EDE8` | 240, 237, 232 | testo chiaro caldo |
| `--dim` | `#6A6860` | 106, 104, 96 | testo secondario |
| `--faint` | `#2A2C34` | 42, 44, 52 | dettagli e bordi |
| `--signal` | `#C94B25` | 201, 75, 37 | accento rosso primario |
| `--signal2` | `#E8603A` | 232, 96, 58 | rosso più luminoso |

La guida vieta esplicitamente il nero puro `#000000`, preferendo `#08090E`, richiede che il rosso `--signal` sia usato con parsimonia e rigetta glow neon viola/blu. Specifica inoltre un grain overlay nel portfolio. Questi sono ottimi vincoli per una futura versione Rive coerente con il brand. citeturn32view0

Il **volto BotFace**, tuttavia, è reso con una scala di grigi la cui tavolozza vettoriale originale non è pubblicata. Una ricostruzione pratica potrebbe usare la seguente palette **non canonica**, da sostituire appena disponibile l'SVG originale:

| Ruolo | HEX suggerito | RGB | Nota |
|---|---|---:|---|
| Cavità profonda | `#111318` | 17, 19, 24 | occhi / recessi |
| Facet shadow | `#36383D` | 54, 56, 61 | ombre |
| Facet dark-mid | `#55585C` | 85, 88, 92 | volume inferiore |
| Facet mid | `#777A7D` | 119, 122, 125 | massa principale |
| Facet light | `#A2A4A5` | 162, 164, 165 | piani illuminati |
| Facet highlight | `#C7C8C8` | 199, 200, 200 | zone massime |
| Mouth/ring light | `#E5E5E3` | 229, 229, 227 | elementi leggibili |
| Background | **`#08090E`** | 8, 9, 14 | usare il token ufficiale invece del nero puro |

Questi valori devono essere trattati come **reconstruction palette**, non come estrazione certificata. Il JPEG pubblicato incorpora inoltre inevitabilmente compressione e conversione raster, quindi sarebbe metodologicamente sbagliato considerare un eyedropper sul JPEG come prova del colore vettoriale originale.

### Line weight e materiali

Nel reference 768×768 la cornice esterna e la bocca utilizzano segni sufficientemente spessi da sopravvivere al downscaling; l'impressione è nell'ordine di circa **4–7 px a 768 px**, ossia circa **0,5–0,9% della larghezza del canvas**. Gli anelli oculari sono comparabili o leggermente più complessi. È una stima ottica, non una misura del master. citeturn32view4

Il materiale migliore da associare semanticamente al design non è “metallo fotorealistico”, bensì **guscio sintetico sfaccettato / low-poly matte-metallic**. In Rive conviene quindi evitare texture PBR simulate, noise pesante e riflessi complessi: il volume è già trasmesso dalla segmentazione poligonale. Il reference ufficiale supporta questa lettura visiva. citeturn32view4

Gli stati espressivi ufficiali sono nove, ma i loro nomi non risultano pubblicati. citeturn31view0 Una proposta produttiva compatibile, da non confondere con il set ufficiale, sarebbe:

`neutral · happy · sad · angry · surprised · thinking · listening · speaking · alert/error`

L'espressione dovrebbe derivare principalmente da **apertura, inclinazione e luminanza delle orbite**, deformazione minima della bocca, inclinazione della testa e intensità delle faccette. Aggiungere sopracciglia, denti, lingua o pupille tradizionali senza reference cambierebbe invece sostanzialmente l'identità del personaggio.

## Struttura vettoriale, mesh e convenzioni del modello

Per BotFace la priorità dovrebbe essere **preservare il carattere facettato come vera geometria vettoriale**, non rasterizzarlo e poi deformarlo come una foto. Rive importa SVG e converte gli SVG in oggetti vettoriali interni; gli SVG, diversamente dagli asset raster, non vengono poi mantenuti come asset esterni referenziabili nel `.riv`. citeturn37search0turn36search6

Una struttura consigliata è:

```text
BOTFACE_ROOT
├── CTRL
│   ├── CTRL_HEAD
│   ├── CTRL_GAZE
│   ├── CTRL_FACE
│   └── CTRL_MOUTH
│
├── HEAD
│   ├── SHELL
│   │   ├── FACET_FOREHEAD_C
│   │   ├── FACET_FOREHEAD_L_01
│   │   ├── FACET_FOREHEAD_R_01
│   │   ├── FACET_TEMPLE_L
│   │   ├── FACET_TEMPLE_R
│   │   ├── FACET_CHEEK_L_01
│   │   ├── FACET_CHEEK_R_01
│   │   ├── FACET_NOSE_C
│   │   ├── FACET_JAW_L
│   │   ├── FACET_JAW_R
│   │   └── FACET_CHIN
│   │
│   ├── EYES
│   │   ├── EYE_L
│   │   │   ├── SOCKET_L
│   │   │   ├── RING_L
│   │   │   ├── INNER_L
│   │   │   └── GLOW_L
│   │   └── EYE_R
│   │       └── ...
│   │
│   ├── MOUTH
│   │   ├── MOUTH_BASE
│   │   ├── MOUTH_MASK
│   │   └── MOUTH_VISEMES
│   │
│   └── FX
│       ├── SIGNAL
│       ├── ERROR
│       └── LISTENING
│
└── DEBUG
    ├── GUIDES
    ├── PIVOTS
    └── SAFE_BOUNDS
```

La convenzione `L/R/C`, invece di nomi generici come `Path 214`, rende più semplice sia il lavoro umano sia l'automazione. Conviene mantenere nomi semantici stabili perché il contratto runtime deve sopravvivere a revisioni del disegno.

### Anchor point raccomandati

| Controllo | Posizione | Funzione |
|---|---|---|
| `ROOT` | centro della testa / centro canvas | traslazione globale |
| `HEAD_PIVOT` | poco sotto la linea occhi | tilt e head bob più naturale |
| `EYE_L/R` | centro geometrico di ciascuna cavità | gaze, blink, squash |
| `MOUTH` | centro della linea della bocca | visemi e speech amplitude |
| `JAW` | appena sotto la bocca | micro-apertura mandibolare, se introdotta |
| `FACE_TURN` | asse mediano cranio | faux-3D |
| `LIGHT_DIR` | controllo virtuale | modulazione luminanza delle faccette durante il turn |

Per un BotFace puramente frontale, l'uso massiccio di bones sarebbe **sovra-ingegnerizzazione**. Rive supporta comunque skeleton gerarchici, binding e vertex weighting; ogni vertice può essere influenzato da più ossa e la somma dei pesi viene normalizzata al 100%. Questo diventa utile se il personaggio acquisisce collo/corpo o se si desiderano deformazioni morbide del guscio. citeturn45search2

Le mesh di Rive sono particolarmente descritte dalla documentazione come strumento per deformare immagini raster, con contour, triangolazione, auto-trace, forced edges e vertici pilotabili anche da bones. Per un master BotFace già vettoriale è quindi preferibile **non rasterizzare solo per poter usare una mesh**: le faccette vettoriali separate offrono controllo e nitidezza migliori. citeturn40search0

### Zone di deformazione

Il guscio principale dovrebbe essere quasi rigido. Le deformazioni maggiori dovrebbero concentrarsi in:

| Zona | Libertà consigliata |
|---|---|
| Orbite | alta: scala X/Y, apertura, rotazione minima, glow |
| Inner-eye | alta: gaze XY e stato |
| Zigomi | bassa: ±2–4% per emozione |
| Fronte | molto bassa: principalmente shading/facet shift |
| Bocca | alta localmente: visemi |
| Mandibola | bassa-media: 0–6° equivalente |
| Mento | molto bassa |
| Intera testa | traslazione, rotazione ±5–8° idle; faux-turn più ampio tramite rig dedicato |

Una deformazione “rubbery” continua di tutta la testa distruggerebbe il tratto low-poly. La regola dovrebbe essere: **rigidità del guscio, espressività nelle aperture e nei valori luminosi**.

### Costruzione del faux-3D

Il modo più fedele per realizzare il ¾ in Rive è creare una timeline `headTurnX` con pose intermedie a:

`-1.0 / -0.5 / 0 / +0.5 / +1.0`

e assegnarla all'asse X di un Joystick. Rive permette precisamente di associare timeline agli assi X/Y di un Joystick e di usare tali controlli per occhi, bocca, body pose e deformazioni complesse. citeturn45search3

Durante il turn:

- la linea mediana si sposta;
- l'occhio vicino si allarga leggermente;
- quello lontano si comprime;
- le faccette sul lato lontano si sovrappongono/comprimono;
- la mandibola non deve semplicemente essere scalata;
- i valori chiaro/scuro devono ruotare coerentemente con una sorgente luminosa virtuale.

Il risultato è una testa **2.5D**, senza costo e complessità di un vero modello 3D.

## Strategia di rigging, State Machine e sistemi alternativi

### Architettura Rive raccomandata

Rive mette a disposizione Bones, Constraints, IK, Joysticks, Blend States e State Machine Layers; per i file nuovi raccomanda Data Binding/View Models come contratto tra design e runtime anziché i legacy Inputs. citeturn40search1turn45search1turn45search3turn45search5turn45search6

Per BotFace suggerisco **zero ossa nel rig minimo** e il seguente stack:

```mermaid
flowchart TD
    VM["ViewModel BotFace"]
    VM --> E["emotion : enum"]
    VM --> GX["gazeX : number"]
    VM --> GY["gazeY : number"]
    VM --> SP["speechLevel : number"]
    VM --> V["viseme : enum"]
    VM --> B["blink : trigger/bool"]
    VM --> ST["status : enum"]

    E --> L1["Layer Emotion"]
    GX --> L2["Layer Gaze / Head Turn"]
    GY --> L2
    SP --> L3["Layer Speech"]
    V --> L3
    B --> L4["Layer Blink"]
    ST --> L5["Layer Status / FX"]

    L1 --> FACE["BotFace vector hierarchy"]
    L2 --> FACE
    L3 --> FACE
    L4 --> FACE
    L5 --> FACE
```

La separazione in layer è importante perché Rive consente più State Machine Layers per mescolare animazioni indipendenti; se due layer modificano la stessa proprietà, l'ordine dei layer determina la priorità. citeturn45search8

Un possibile View Model runtime:

| Proprietà | Tipo | Range / valori | Destinazione |
|---|---|---|---|
| `emotion` | Enum | neutral, happy, ecc. | Blend/State Emotion |
| `gazeX` | Number | -1…+1 | Joystick eye/head |
| `gazeY` | Number | -1…+1 | Joystick eye |
| `headTurn` | Number | -1…+1 | faux-3D |
| `speechLevel` | Number | 0…1 | ampiezza bocca |
| `viseme` | Enum | REST, A, E, O, U, MBP, FV, L, misc. | Solo/mouth poses |
| `blink` | Trigger/Bool | evento | blink one-shot |
| `isListening` | Bool | true/false | occhi/glow |
| `status` | Enum | idle, thinking, success, warning, error | FX/state logic |
| `reducedMotion` | Bool | true/false | versione motion-safe |

Rive Data Binding supporta numeri, booleani, trigger, stringhe, enum, colori, immagini, liste e altri tipi, e può pilotare sia proprietà visive sia transizioni e Blend States. citeturn45search5turn45search6

### Blendshape/morph target equivalente

Rive non deve essere pensato come un software 3D con “blendshape” nel senso Maya/Blender. Il corrispettivo più utile è:

**timeline di pose + Additive/1D Blend States + deformazioni dei path + Joystick.**

Rive consente Single Animation, 1D Blend e Additive Blend states; gli Additive Blend sono espressamente adatti a mescolare pose e posizioni facciali. citeturn45search4

Una struttura efficiente:

```text
FACE_NEUTRAL       = baseline
EMO_HAPPY          = delta occhi + mouth
EMO_SAD            = delta occhi + tilt
EMO_ANGRY          = delta occhi + facets
EMO_SURPRISE       = delta apertura occhi + mouth

HEAD_LEFT          = delta geometria
HEAD_RIGHT         = delta geometria

VISEME_A
VISEME_E
VISEME_O
...
```

Gli stati emozionali dovrebbero modificare poche proprietà e quindi sommarsi al sistema di speech/blink. Questo evita di creare 9 × 9 visemi × 2 blink come centinaia di asset combinatori.

### IK e FK

**BotFace head-only:** nessun IK necessario.

**BotFace con corpo futuro:** FK per colonna/collo/braccia in movimento libero; IK per mani che puntano/interagiscono e piedi piantati. Rive permette un IK constraint su catene di bones, con `Bone Count`, invert direction e `Strength` animabile; la Strength può essere usata per interpolare tra comportamento FK e IK. citeturn40search1

### State Machine proposta

```mermaid
stateDiagram-v2
    [*] --> Idle

    Idle --> Listening: status=listening
    Idle --> Thinking: status=thinking
    Idle --> Speaking: isSpeaking=true
    Idle --> Alert: status=warning/error

    Listening --> Speaking: isSpeaking=true
    Listening --> Idle: status=idle

    Thinking --> Speaking: isSpeaking=true
    Thinking --> Idle: status=idle

    Speaking --> Idle: isSpeaking=false
    Speaking --> Thinking: status=thinking

    Alert --> Idle: status=idle

    state "Overlay indipendenti" as OV {
        [*] --> EyesOpen
        EyesOpen --> Blink
        Blink --> EyesOpen
    }
```

Le transizioni Rive dispongono di condizioni, durata e interpolazione; una transition duration pari a zero produce uno switch immediato, mentre durate maggiori interpolano le proprietà dei due stati. citeturn45search9

Per BotFace userei:

| Passaggio | Durata proposta |
|---|---:|
| neutral ↔ listening | 120–180 ms |
| neutral ↔ thinking | 180–260 ms |
| neutral ↔ happy/sad | 180–280 ms |
| qualsiasi → alert/error | 60–120 ms |
| speech on/off | 80–140 ms |
| blink close | 55–75 ms |
| blink hold | 20–45 ms |
| blink open | 70–100 ms |

Sono valori **di produzione consigliati**, non valori WhyEd ufficiali.

### FPS

Per la distribuzione `.riv`, non conviene ragionare come se si stesse esportando uno sprite sheet fisso. Rive è un runtime interattivo che interpola le animazioni e il renderer è progettato per rendering ad alta frequenza; il sito Rive pubblicizza il Renderer fino a 120 fps. Il Cloud Renderer consente invece di scegliere esplicitamente l'FPS quando si esportano video, GIF o sequenze di immagini. citeturn36search0turn36search5

La raccomandazione è:

**60 fps come riferimento percettivo di authoring/UI**, runtime libero di adattarsi al refresh effettivo; **30 fps** solo per export video standard o per un look intenzionalmente più “stepped”. Un eventuale WhySpidey pixel-art potrebbe invece beneficiare volontariamente di cadenze inferiori, ma BotFace ha un linguaggio più adatto all'interpolazione fluida.

### Confronto fra sistemi

| Sistema | Master consigliato | Tipo di rig | Automazione | Runtime interattivo | Fit BotFace |
|---|---|---|---|---|---|
| **Rive** | SVG → `.riv` | vettori, bones opzionali, Blend, Joystick, constraints | rig in gran parte configurato nell'editor; ottima parametrizzazione runtime | Web, mobile, desktop, game engine tramite runtime ufficiali | **Eccellente**. SVG viene convertito in oggetti vettoriali e `.riv` è il formato binario runtime. citeturn36search1turn36search3turn36search6 |
| **Adobe Character Animator** | Puppet costruito da artwork stratificato / Characterizer | puppet face/body | molto forte per acquisizione facciale e creazione automatizzata di puppet | migliore per streaming/video che per piccola UI vettoriale embedded | **Buono per performance facciale**, meno elegante come runtime app; Adobe documenta Characterizer per creare puppet da espressioni del volto. citeturn41search0 |
| **Live2D Cubism** | artwork 2D stratificato | deformers + parameters | assistito, ma richiede rig artistico | SDK dedicato | **Molto buono** se BotFace deve avere head turn/deformazioni elaborate; maggiore overhead del necessario per l'attuale volto semplice. Il manuale/SDK ufficiale Cubism rimane il riferimento del workflow. citeturn41search1 |
| **Cartoon Animator** | immagini/character structure | free-bone / G3 | orientato a character rig e motion editing | soprattutto pipeline di animazione/render | **Medio-basso** per BotFace; più utile in caso di futuro corpo completo. Reallusion documenta Free Bone rig e keyframe constraints. citeturn41search2turn41search3 |
| **WhyCavalry/Cavalry** | vettori/scene motion graphics | shape/motion system | nel progetto WhyEd esiste già un bridge AI per controllare Cavalry | non sostituisce un runtime `.riv` embedded | **Ottimo strumento authoring/baking complementare**, soprattutto dato che WhyCavalry è già parte dell'ecosistema WhyEd. citeturn21view0turn24view0 |

Per questo personaggio, **Rive è più appropriato di un auto-rigger umanoide**: non c'è al momento un corpo da inferire automaticamente e la qualità dipende più dal preservare la topologia delle faccette che dall'individuare spalle, gomiti e ginocchia.

## Pipeline completa di ricostruzione, animazione e deployment

La pipeline consigliata separa rigorosamente il **master canonico**, il **rig**, la **logica** e il **runtime**:

```mermaid
flowchart LR
    A["Asset ufficiali\nJPEG/PNG + eventuale SVG"] --> B["Audit e provenance"]
    B --> C["Master SVG canonico\n1024×1024 viewBox"]
    C --> D["Pulizia vettoriale\nfacets / eyes / mouth"]
    D --> E["Import SVG in Rive"]
    E --> F["Rig parametric\nJoystick + paths + groups"]
    F --> G["Emotion / viseme timelines"]
    G --> H["State Machine multistrato"]
    H --> I["ViewModel / Data Binding"]
    I --> J["QA visivo + performance"]
    J --> K["Export .riv"]
    K --> L["Web / React / native / game runtime"]

    C --> M["Character bible\nSVG + PDF/model sheet"]
    H --> N["Video/static renders\nQA/social"]
```

Rive importa SVG, PNG, JPG e PSD tra i suoi asset supportati; gli SVG vengono convertiti in grafica Rive modificabile. Per il deployment interattivo il file finale è `.riv`, formato binario che contiene artboard, shape, animazioni e State Machines. citeturn37search0turn36search1turn36search6

### Preparazione del master

Creare un master `BOTFACE_MASTER.svg` con:

```text
viewBox="0 0 1024 1024"
```

e ricostruire la testa dalla reference ufficiale senza bitmap incorporate. Il canvas da 1024 è una convenzione di lavorazione, non una necessità tecnica; il vantaggio è avere coordinate leggibili.

Le faccette devono rimanere **poligoni chiusi distinti**. Eviterei filtri SVG complessi, blur, drop shadow e maschere annidate se il risultato può essere espresso con geometria semplice. La faccia pubblicata è già coerente con questa strategia visuale. citeturn32view4

Per ogni revisione:

```text
/source
  BOTFACE_MASTER_v001.svg
  BOTFACE_MASTER_v002.svg

/reference
  OFFICIAL_whycremisi-2_768.jpg
  OFFICIAL_whycremisi-live_1000x770.png

/model-sheet
  BOTFACE_front.svg
  BOTFACE_3q_INTERPRETATION.svg
  BOTFACE_side_INTERPRETATION.svg
  BOTFACE_back_INTERPRETATION.svg

/rive
  BOTFACE_DEV.riv
  BOTFACE_RELEASE.riv

/docs
  provenance.md
  palette.md
  state-map.md
  licensing.md
```

### Rig in Rive

Dopo l'import SVG:

1. creare `BOTFACE_ROOT` e sub-group semantici;
2. verificare gli origin;
3. creare `headTurnX` e `headTiltY`;
4. costruire un Joystick XY per gaze/head-turn;
5. creare mouth poses;
6. creare blink;
7. creare timeline emozionali come delta dalla neutral;
8. usare Additive Blend per emozioni combinabili;
9. separare blink, speech e status in layer distinti;
10. creare un View Model esportato verso il runtime.

Joysticks possono pilotare timeline XY per occhi, bocca e altre pose; State Machine Blend States consentono di mescolare più timeline; Data Binding consente di controllare tali proprietà dal codice in maniera più scalabile rispetto ai vecchi Inputs. citeturn45search3turn45search4turn45search5

### Blink automatico

Non serve una sofisticata simulazione. Implementerei un processo pseudo-casuale nel runtime:

```text
intervallo base: 2.8–5.5 s
15% probabilità di double-blink
ritardo double-blink: 90–160 ms
durata totale singolo blink: 150–210 ms
```

Il runtime invia `blink=true`/trigger al View Model; il layer `Blink` esegue una one-shot e torna a `EyesOpen`.

Per un BotFace robotico conviene evitare un blink anatomico con palpebre carnose: è più coerente comprimere la cavità/inner-eye verticalmente oppure spegnere rapidamente la luce interna.

### Idle automatico

Una buona idle non dovrebbe far “galleggiare” eccessivamente il volto:

```text
head Y: ±2–4 px equivalenti
rotation: ±0.5–1.5°
gaze drift: ±0.12
periodo respiratorio/hover: 3.5–5.5 s
micro-saccadi: ogni 1–3 s
```

Aggiungerei raramente una microvariazione delle faccette luminose, non un pulsare uniforme di tutta la testa.

### Lip-sync

Nelle fonti Rive consultate non emerge un sistema nativo documentato che prenda audio arbitrario e calcoli autonomamente i fonemi/visemi. Rive supporta audio, State Machines e Data Binding, quindi l'architettura robusta consiste nel **calcolare i visemi esternamente e inviarli al `.riv`**. Rive documenta asset audio e controllo runtime, mentre Data Binding fornisce enum/numeri/stringhe per pilotare il personaggio. citeturn38view0turn36search4turn45search6

Pipeline:

```mermaid
flowchart LR
    A["TTS / voce"] --> B["Phoneme timestamps"]
    B --> C["Viseme mapper"]
    C --> D["viseme enum"]
    A --> E["RMS / speech envelope"]
    E --> F["speechLevel 0..1"]
    D --> G["Rive ViewModel"]
    F --> G
    G --> H["Mouth Solo / Blend"]
```

Per BotFace è preferibile un set piccolo e grafico:

| Visema | Funzione |
|---|---|
| `REST` | bocca neutra |
| `MBP` | chiusa |
| `FV` | stretta |
| `AE` | medio-aperta larga |
| `E` | larga orizzontale |
| `O` | rotonda |
| `U` | stretta/rotonda |
| `L` | intermedia |
| `OTHER` | fallback |

Non serve imitare una bocca umana dettagliata: bastano deformazioni geometriche del segmento luminoso per conservare il DNA visivo.

### Listening, thinking e risposta AI

Poiché il portfolio definisce le mascotte come elementi che **riflettono lo stato interno dell'applicazione**, la state machine dovrebbe esporre direttamente gli stati applicativi, non limitarsi a essere decorativa. citeturn31view0

Schema consigliato:

```text
IDLE
  occhi 40–60% luminosità
  micro gaze

LISTENING
  occhi più aperti
  leggero focus verso utente
  pulse molto lento

THINKING
  gaze laterale
  facet scan sequenziale
  micro tilt

SPEAKING
  lip-sync
  eye activity ridotta
  head emphasis sui marker prosodici

SUCCESS
  eye brightening
  micro nod

ERROR
  --signal / --signal2
  short shake
  no neon blu/viola
```

Il rosso è coerente con l'accento ufficiale WhyEd, purché usato con parsimonia come richiesto dal brand guide. citeturn32view0

### Export e deploy

L'export runtime produce un `.riv`, utilizzabile con i runtime ufficiali Web, React, Apple, Android, Flutter, React Native, C++, Unity e Unreal, fra gli altri documentati da Rive. citeturn36search2turn36search3

Per una web app WhyEd:

```text
botface.riv
└── Artboard: BotFace
    └── State Machine: BotFaceSM
        └── ViewModel: BotFaceVM
```

Rive raccomanda il proprio Renderer e mantiene runtime open source; il piano annunciato nel 2025 ha spostato l'export runtime sui piani a pagamento mentre i runtime restano open source sotto MIT. La disponibilità commerciale va quindi verificata al momento del deployment, perché pricing e entitlement possono cambiare. citeturn36search2turn42search1

Gli asset raster possono essere embedded, referenced o, su piani compatibili, hosted; Rive raccomanda generalmente WebP per ridurre le dimensioni dei raster. Gli SVG vengono invece convertiti in oggetti vettoriali Rive e non funzionano come asset SVG referenced esterni. citeturn36search6turn36search7

Per BotFace suggerisco quindi **nessun raster embedded nel release build**, salvo effetti deliberati. Il personaggio dovrebbe rimanere vettoriale.

Per QA statico Rive può renderizzare PNG e SVG; per animazione può esportare H.264, GIF, PNG/SVG sequence e WebM, con FPS configurabile nei render preset. citeturn36search5

## Rischi, compatibilità, brand e proprietà intellettuale

Il rischio principale non è tecnico ma **di canonicalità**: la reference frontale è pubblica, ma gran parte dei dati necessari per un character bible completo non lo è. La strategia corretta è distinguere sempre tre categorie:

**Official** = contenuto attestato direttamente da WhyEd;  
**Measured** = misura ricavata dal raster ufficiale;  
**Designed/Proposed** = nuova decisione presa per completare il rig.

Questa distinzione impedisce che una vista posteriore inventata oggi venga accidentalmente trattata fra sei mesi come originale WhyEd.

### Compatibilità e rischi di produzione

| Rischio | Probabilità | Impatto | Mitigazione |
|---|---|---|---|
| SVG master non disponibile | Alta allo stato delle fonti pubbliche | Alto | ricostruire vettorialmente e sostituire con master appena disponibile |
| Facet topology diversa dall'originale | Media | Alta sul brand | tracciare il raster 768×768 e fare overlay difference |
| Side/back inventati | Certo finché non esistono reference | Medio/alto | marcarli `INTERPRETATION` |
| Eccesso di bones | Medio | Medio | preferire shape/blend rig |
| Deformazioni troppo organiche | Medio | Alto esteticamente | mantenere guscio rigido |
| File `.riv` troppo complesso | Basso/medio | Medio | limitare vertex count e timeline duplicate |
| Layer Rive in conflitto | Medio | Medio | ogni layer deve possedere proprietà diverse; ricordare che l'ordine influenza la priorità. citeturn45search8 |
| Uso legacy Inputs | Medio | Medio nel lungo periodo | utilizzare View Models/Data Binding per nuovi file. citeturn45search5 |
| Runtime vecchio con feature nuova | Medio | Medio | aggiornare i runtime; Rive segnala che feature più nuove possono essere ignorate da runtime più vecchi. citeturn36search2 |
| Rasterizzazione prematura | Medio | Alto su scaling/UI | conservare SVG/vector source |
| Head turn eccessivo | Medio | Alto | limitare il faux-3D finché non esistono turnarounds ufficiali |

### Vincoli di brand verificati

Il `DESIGN.md` WhyEd specifica: sfondo `#08090E` invece del nero puro, rosso `#C94B25` usato con parsimonia, grain atmosferico, niente glow neon viola/blu, niente estetica “portfolio futuristico generico”, design asimmetrico e motion basato soprattutto su trasformazione/opacità nel portfolio. Le tipografie indicate sono Bebas Neue, DM Serif Display, Outfit e JetBrains Mono. citeturn32view0

Questo implica che una futura BotFace Rive dovrebbe evitare il cliché “AI assistant = faccia cyan neon”. La soluzione più fedele è **grayscale faceted shell + near-black WhyEd + piccoli segnali crimson**. L'eventuale rosso dovrebbe comunicare stato, informazione o highlight, non trasformare tutto il personaggio in un oggetto luminoso.

### Proprietà intellettuale

**Lo status di licenza della mascotte non è stato specificato dall'utente e non emerge dalle fonti pubbliche esaminate.** Non bisogna inferire che il fatto che un repository WhyEd sia open source o contenga una licenza software comporti automaticamente la stessa licenza per loghi, artwork, mascotte o brand assets.

La legislazione italiana di riferimento per il diritto d'autore resta la **Legge 22 aprile 1941 n. 633 e successive modifiche**, presente nel sistema normativo ufficiale italiano; inoltre un personaggio, un logo o la sua forma possono intersecare anche protezioni di marchio e/o design a seconda delle circostanze e delle eventuali registrazioni. EUIPO mantiene le linee guida ufficiali per marchi e disegni dell'Unione. citeturn43search0turn43search1turn42search0

Prima di qualsiasi distribuzione commerciale del rig occorre quindi verificare almeno:

| Domanda | Perché è necessaria |
|---|---|
| Chi detiene il copyright dell'artwork originario? | La pubblicazione online non equivale a licenza di modifica. |
| WhyEd ha ricevuto tutti i diritti dall'eventuale designer esterno? | Serve distinguere proprietà, commissione e semplice diritto d'uso. |
| È consentito creare opere derivate/turnaround/3D? | Side/back e rig costituiscono elaborazioni del design. |
| È consentita la distribuzione del file sorgente `.svg`/`.riv`? | Distribuire il source è diverso dal distribuire un'app che lo incorpora. |
| Esistono marchi registrati WhyEd/BotFace/WhyCremisi? | Il trademark è distinto dal copyright. |
| Gli asset possono essere caricati su servizi AI/cloud di auto-rig? | Alcuni servizi possono prevedere termini specifici per gli upload. |
| È ammesso l'uso merchandising o advertising? | Può eccedere una semplice licenza software. |

Questa parte è una valutazione di rischio produttivo, **non un parere legale**.

### Specifica finale consigliata

Alla luce delle fonti disponibili, il pacchetto di produzione più robusto sarebbe:

```text
BOTFACE_CANON_v1
│
├── CANONICAL
│   ├── front.svg
│   ├── palette.json
│   └── provenance.md
│
├── INTERPRETATION
│   ├── three_quarter.svg
│   ├── side.svg
│   └── back.svg
│
├── RIG
│   ├── botface.riv
│   ├── state-map.md
│   └── viewmodel.schema.json
│
├── ANIMATION
│   ├── idle
│   ├── blink
│   ├── gaze
│   ├── nine_emotion_slots
│   ├── visemes
│   └── status_fx
│
└── LEGAL
    ├── artwork-license.pdf
    ├── trademark-status.md
    └── third-party-assets.md
```

Il criterio di accettazione dovrebbe essere molto semplice: **a 64–96 px BotFace deve essere immediatamente riconoscibile come l'asset WhyCremisi già pubblicato; a 256–512 px deve rivelare la struttura low-poly senza evidenziare deformazioni o seams del rig**. Il reference in-app dimostra già che la mascotte viene usata a dimensioni ridotte, mentre il render 768×768 fornisce il controllo per la forma grande. citeturn32view3turn32view4

In conclusione, la ricostruzione tecnicamente più corretta non è un classico “auto-rig di personaggio”, ma un **digital-face system vettoriale parametrico**. BotFace ha già le caratteristiche ideali per diventare una mascotte reattiva: geometria semplice, silhouette forte, occhi dominanti, bocca minimale e una dichiarata architettura a stati emotivi. Il salto da artwork statico a Rive richiede soprattutto di formalizzare ciò che le fonti pubbliche non formalizzano ancora: **master SVG, character bible, nomi dei nove stati, turnaround e licenza dell'asset**. Tutto il resto — Joystick, Blend States, Data Binding, state machine multistrato, lip-sync esterno, blink e status animation — può essere implementato direttamente con le capacità attuali di Rive senza alterare il linguaggio visivo documentato di WhyEd. citeturn31view0turn45search3turn45search4turn45search5turn36search1

## Il ragionamento durante la ricerca (89 passi)

- **Planning an Italian mascot reconstruction report**: I’m preparing the response in Italian, matching the requested deep-research structure. I’ll prioritize official sources, document image provenance, analyze the mascot’s visual and structural details, and explain 2D/3D reconstruction, model sheets, rigging, animation, deployment, and automation for Rive or similar tools.

I’ll also include comparisons, diagrams, useful links, legal considerations, 
- **Planning verified research for the report**: I’m preparing a report that separates verified WhyEd sources from recommendations. The public audit confirms the project’s web, software, music, and social presence, but I haven’t found a clearly documented official mascot, canonical artwork, or style guide.

I’ll avoid inventing visual details. I’m checking the portfolio and design materials next, then I’ll ground the Rive, animation, export, and
- **Planned verified research for an Italian mascot reconstruction report**

## Le fonti consultate (197)

- [Mascotte](https://www.mascotte.eu/)
- [What Is a Brand Mascot? Why Brands Use Characters](https://conceptstudio.com/blog/brand-mascots-and-characters-build-emotional-connection/)
- [MASCOT abbigliamento da lavoro e calzature – Tested to work](https://www.mascotworkwear.it/)
- [Misconceptions about brand mascots, and why they are back - Mucho](https://wearemucho.com/insights/misconceptions-about-brand-mascots-and-why-they-are-back)
- [Mascot](https://en.wikipedia.org/)
- [Are brand mascots making a comeback? - YouTube](https://www.youtube.com/watch?v=JHBbOQ0iOrI)
- [FAMOSO MASCOT - EDS ) Molto di più delle caramelle](https://eds-europe.com/)
- [Why brand mascots are back in business | Creative Boom](https://www.creativeboom.com/insight/why-brand-mascots-are-back-in-business/)
- [100+ Famous Brand Mascots You Should Know - LogoDesign.Net](https://www.logodesign.net/blog/100-mascot-logos/)
- [The White Bear Effect: How Mascots Create Unforgettable Brand ...](https://whitebearstudio.com/article/the-white-bear-effect-how-mascots-create-unforgettable-brand-recognition/)
- [Top 25 Brand Mascots That Made a Lasting Impact in Marketing](https://brandmasteracademy.com/brand-mascots/)
- [Mascot Branding | Custom Brand Mascots](https://mascotbranding.com/)
- [The Revenge of the Brand Mascot - Mindful Marketing](https://mindfulmarketingblog.substack.com/p/the-revenge-of-the-brand-mascot)
- [Mascot for a Brand: What It Is and Why It Works - Probytech](https://probytech.com.ua/en/article/maskot-dlya-brendu-sho-ce-take-i-chomu-vin-pracyuye)
- [EduGrowth - Facebook](https://www.facebook.com/people/EduGrowth/100089425577533/)
- [Education Connection: Teachers on the Rise program](https://www.facebook.com/KAMRLOCAL4NEWS/posts/education-connection-teachers-on-the-rise-program-link-in-comments-/1505784831587995/)
- [: Alabama high school students! I want YOU to take part in ...](https://www.facebook.com/KayIveyAL/posts/-alabama-high-school-students-i-want-you-to-take-part-in-us-department-of-educat/1535815411234482/)
- [Uzumaki Naruto - Jiraya (Ero-sennin)](https://www.pinterest.com/)
- [Skip College? These Teens Already Have Their Degrees (#130)](https://opened.co/blog/skip-college-these-teens-already-have-their-degrees-130)
- [Emam Whyed Olama (@emamwhyed)](https://www.instagram.com/)
- [LOG Lot Of Games on Instagram: "Un posto magico per trascorrere ...](https://www.instagram.com/reel/DD6wflvsxUZ/)
- [~Splendella Ref~ . For my Motion Design class we are making 30 ...](https://www.instagram.com/p/Cjoe-84pVnK/)
- [Tutto ciò che devi sapere su LOG Lot Of Games, per goderti appieno ...](https://www.instagram.com/reel/DE4VOv5suLI/?hl=en)
- [Imagine I turn into a mobile game streamer and did it like this Pro ...](https://www.instagram.com/reel/DCPM_wFvhe-/)
- [LOG Lot Of Games on Instagram: "Festeggia il tuo ...](https://www.instagram.com/reel/DP6OwR6jACa/?hl=en)
- [Juan Tavano](https://open.spotify.com/)
- [Young Native Americans Share School Culture ...](https://obamawhitehouse.archives.gov/blog/2015/02/18/young-native-americans-share-school-culture-experiences-secretary-duncan)
- [Make up your own innovative competition | Newschoolers](https://www.newschoolers.com/threads/make-up-your-own-innovative-competition.86731/)
- [Whyed](https://app.chartmetric.com/)
- [Scott Wyckoff - I help students, career changers, and ... - LinkedIn](https://www.linkedin.com/in/scottwyckoff)
- [Why Print is the Most Underrated EdTech in Your Building](https://www.linkedin.com/posts/ahronoddman_5-ways-one-hs-uses-their-poster-maker-ugcPost-7459999882305708032-LnAV)
- [$50M TRIO Grants? ED Gives States Leg Up in Access ...](https://www.insidehighered.com/news/government/state-policy/2026/06/04/50m-trio-grants-ed-gives-states-leg-access-program)
- [What is an actually good character that the internet has ruined ...](https://www.reddit.com/r/videogames/comments/1i1ysqx/what_is_an_actually_good_character_that_the/)
- [Discussion time. Why did one ending work and the other ...](https://www.reddit.com/r/BokuNoHeroAcademia/comments/1ez47s4/discussion_time_why_did_one_ending_work_and_the/)
- [Success on the Highway to Change: Sketches of Restructuring ...](https://files.eric.ed.gov/fulltext/ED460979.pdf)
- [Brand New Day version looks noticeably smoother and rounder by ...](https://www.instagram.com/p/DbytEBTBmxx/)
- [Armaku on Instagram: "Introducing Rock Guitars. The most ...](https://www.instagram.com/reel/DCFrJEzz6jc/)
- [Reel by JB III (@jb.h1m) · October 22, 2025 - Instagram](https://www.instagram.com/p/DQHeNnlDvCG/)
- [Kenya Moore is sharing her side of the story following her fallout on ...](https://www.instagram.com/reel/DInMlFwteM9/)
- [Why Logo Vector Art, Icons, and Graphics for Free Download](https://www.vecteezy.com/)
- [Why Every Successful App Has a Mascot Now [2026 Guide to ...](https://indieradar.app/)
- [What Is a Logo and Why Is It Important For Your Brand](https://www.wix.com/)
- [How I Design, Animate, and Ship Mascot Apps Using ...](https://x.com/)
- [Brought the Roblox dance IRL.. #fyp #trending #biketok ... - Facebook](https://www.facebook.com/61576391416307/posts/brought-the-roblox-dance-irl-fyp-trending-biketok-roblox-dance/122170466636879713/)
- [A Statement From the Company Regarding the Recent Incident](https://www.facebook.com/groups/ek1tuning/posts/2479140429199829/)
- [#rblx #robloxgame #roblox #robloxstory #robloxanimation | Zyvo](https://www.facebook.com/61589034405425/videos/rblx-robloxgame-roblox-robloxstory-robloxanimation/1371910454872171/)
- [Why did we change our logo? | ViDesigns - Webflow Agency](https://videsigns.uk/)
- [Design Me Live: The Power of Mascots in UI and Branding](https://play.google.com/store/apps/details?hl=en&id=com.lizar.mashi)
- [10 Best Company Logos of All Time (and Why They Still ...](https://diginsights.com/)
- [AI Mascot Generator for Apps · Daisy](https://www.daisy.now/)
- [Whats is your most hateful character? Like, you want to kill them so ...](https://www.reddit.com/r/ObjectShows/comments/1gkvg35/whats_is_your_most_hateful_character_like_you/)
- [Corporate Logo Design](https://becauseweb.it/)
- [How we design and animate the mascot for an app](https://animwood.com/)
- [Why logo Images - Free Download on ...](https://www.magnific.com/)
- [Line and its love for snowblades | Newschoolers](https://www.newschoolers.com/threads/line-and-its-love-for-snowblades.87232/)
- [The Contemporary Distribution of Johnson's Rambler - jstor](https://www.jstor.org/stable/2737630)
- [[PDF] A Critique of Tabb on Globalization: An Exchange - SciSpace](https://scispace.com/pdf/a-critique-of-tabb-on-globalization-an-exchange-lba0m5svyn.pdf)
- [WhyEd - Top-tier Producer - Italy - SoundBetter](https://soundbetter.com/profiles/650221-whyed)
- [WhyEd - Top-tier Producer - Italy](https://soundbetter.com/)
- [Why Should I Start a Startup?](https://www.ycombinator.com/)
- [Whyed | Spotify](https://open.spotify.com/artist/2xVtrdUgGovRSRaf7shHou)
- [Why Education Is Important In Our Life](https://mcstaging.leoncycle.fr/)
- [Why in Italy | a journey through excellence](https://whyinitaly.it/)
- [Why Only White](https://digithon.it/)
- [whyed - Wiktionary, the free dictionary](https://en.wiktionary.org/wiki/whyed)
- [Why Not Brand](https://whynotbrand.com/)
- [Italy: Why we're backing Europe's next thriving tech hub](https://foundersfactory.com/)
- [whyed (@whyed.music) • Instagram photos and videos](https://www.instagram.com/whyed.music/)
- [Play Waiting for next Friday by RAGEWINGS ...](https://www.amazon.com/)
- [Whyed | Chartmetric](https://app.chartmetric.com/artist/1788349)
- [Startup incubator - The Way](https://www.thewaystart.it/)
- [Whyed - Apple Music](https://music.apple.com/us/artist/whyed/1423941437)
- [Why in Italian: How to Say and Use It in Conversation](https://italian.joyoflanguages.com/)
- [Why Startups Fail (2026) | Lessons From 200 Founders](https://www.wilburlabs.com/)
- [Whyed Labs Llp - Company, Directors, Charges and Compliance ...](https://www.filesure.in/)
- [Startup Sessions](https://webstarted.com/)
- [Meaning of WHYED and related words - OneLook](https://www.onelook.com/?lang=all&w=whyed)
- [Whyed — Music Credits & Analytics - Muso.AI](https://muso.ai/profile/b893582b-fcb5-42c1-8a10-b4806678764c)
- [whying, n. meanings, etymology and more | Oxford English Dictionary](https://www.oed.com/dictionary/whying_n)
- [WHY?](https://whywithaquestionmark.com/)
- [Esport & Mascot Logo Design - Knight Team (1) | Images](https://www.behance.net/)
- [Custom Bird & Avian Mascot Logo Design by LogoGinni](https://dribbble.com/)
- [Sony Music - Official Website](https://www.sonymusic.com/)
- [DistroKid: Music Distribution Services](https://distrokid.com/)
- [WHY? - YouTube](https://www.youtube.com/%40whywithaquestionmark/about)
- [Norah Jones - Don't Know Why - YouTube](https://www.youtube.com/watch?v=tO4dxvguQDk)
- [Why Thom Yorke is awesome - Mauro Lamanna Official Website](https://www.maurolamanna.it/why-thom-yorke-is-awesome/)
- [Why Music Matters](https://whymusicmatters.com/)
- [Official Website of The Why Store | News, Shows, Music, Videos ...](https://thewhystoreband.com/)
- [Home | Billy Joel Official Site](https://www.billyjoel.com/)
- [Why Music Music download - Beatport](https://www.beatport.com/label/why-music/175282/tracks?page=1&preorders=false&srsltid=AU7gw4XwaZXzxNMhYwoR9fC8wVQoEW4KsssPnpU7b39Ti54NzewO7Bdw)
- [Beats & Talk](https://www.instagram.com/p/Dc65KhKKUce/)
- [Meriton Suites Mascot Central](https://www.tripadvisor.co.uk/Hotel_Review-g552104-d10318760-Reviews-Meriton_Suites_Mascot_Central-Mascot_Greater_Sydney_New_South_Wales.html)
- [What is this bs i landed that whyed it j me out (sorry for ...](https://www.reddit.com/r/Warthunder/comments/13dfvxl/what_is_this_bs_i_landed_that_whyed_it_j_me_out/)
- [So whyed you post it? : r/WildHorseIslands](https://www.reddit.com/r/WildHorseIslands/comments/1uafnaf/so_whyed_you_post_it/)
- [A moment to treasure for our mascot 🥰 | Sunderland AFC](https://www.facebook.com/sunderlandafc/videos/a-moment-to-treasure-for-our-mascot-/1441257414321905/)
- [Poetry Uk](https://www.facebook.com/groups/114448172221968/posts/2760889054244520/)
- [The fire went off on beat and whyed she start dancing ...](https://www.facebook.com/61566417572895/posts/the-fire-went-off-on-beat-and-whyed-she-start-dancing-reels-roblox-fblifestyle/122190466592547252/)
- ['I loved being a dementia football mascot at Wembley'](https://www.alzheimers.org.uk/get-support/publications-and-factsheets/dementia-together/being-dementia-football-mascot-wembley)
- [Ranking EVERY Premier League Club MASCOT from ...](https://www.youtube.com/watch?v=bGQiSW9melk)
- [I Faked Being a Mascot for Free Food](https://www.youtube.com/watch?v=Aj2JZSO_AcA)
- [carol and daryl reuinion whyed you go The Walking Dead ...](https://www.youtube.com/watch?v=HQydsku2zxU)
- [Abandoned BC: Mascot Gold Mine](https://www.youtube.com/watch?v=O8DUFg6krpU)
- [Baselephantom, Chvssma & Tonwy Killa - Vamo a Toa ...](https://www.youtube.com/watch?v=a1k4VXYsu44)
- [Whyed he moan like that #repo](https://www.youtube.com/watch?v=GefIOrVs05k)
- [Day in the life of a mascot!](https://www.youtube.com/watch?v=A0uUBfpevSE)
- [Mascots Do Tush Push During Mascot vs. Kids Halftime ...](https://www.youtube.com/watch?v=uAw9yyS9c7A)
- [SW25093 Whyed Muhammed Gill](https://www.socialworkengland.org.uk/umbraco/surface/searchregister/socialworker/SW25093)
- [Interview with Ali-the-Gator Club Mascot.](https://southgatehc.org.uk/interview-with-ali-the-gator-club-mascot/)
- [Mascotting 101: How to Be A Mascot Performer](https://olympusmascots.com/videos/performing-in-your-mascot-costume/)
- [(@whyed) • Instagram photos and videos](https://www.instagram.com/whyed/)
- [Reel by 𝖜𝖍𝖞𝖊𝖉 (@whyed.music) · October 10, 2024](https://www.instagram.com/reel/DA7_C5ao9wd/)
- [WhyEd Archives](https://www.instagram.com/whyed.archives/)
- [Plug 🔌 Talk](https://www.instagram.com/p/DcxPw21xWK7/)
- [Mike, LSU's Live Mascot (@mikethetiger_lsu)](https://www.instagram.com/mikethetiger_lsu/?hl=en)
- [whyed.archives](https://www.instagram.com/whyed.archives/reels/)
- [Reel by José Castro López (@castrolopez70) · June 3, 2026](https://www.instagram.com/reel/DZI6bAHOkHz/)
- [Giants Mascot Lou Seal | San Francisco Giants](https://www.mlb.com/giants/fans/mascot)
- [Joe Lion Mascot Program](https://www.msj.edu/athletic/joe-lion-mascot-program/)
- [Mascot Party Festival Playlist ► Forza Horizon 6](https://www.youtube.com/watch?v=Otp_fDgxmSQ)
- [He Lost His Bat… and Hit the Mascot! 😂🏏💥 #cricket](https://www.youtube.com/shorts/0e1e74WyShA)
- [Behind the process of the Washington Commanders' unveil ...](https://www.youtube.com/watch?v=cuRpQbff9Y0)
- [The mascot vibrato assistant placed on the football field is ...](https://www.youtube.com/shorts/iZRJmisoe5E)
- [Mascot Legacy | Thomas Lowry](https://www.youtube.com/watch?v=z7ABN90Si2o)
- [nilbuild/page-mascot](https://github.com/nilbuild/page-mascot)
- [Elemental Mascot in Izzet Skred? : r/Pauper](https://www.reddit.com/r/Pauper/comments/1sb67k5/elemental_mascot_in_izzet_skred/)
- [Why My Music Matters – AI vs Handmade 🕹️     Listen to real ...](https://www.instagram.com/reel/DWM6fLbEvDU/)
- [Comment demo below to see fanengine in action - Instagram](https://www.instagram.com/p/DZxhYJMuF8X/)
- [AI just wired my Modular Synth?! (Mind Blow) Stop patching from ...](https://www.instagram.com/reel/DZs1HwXRN19/)
- [WhyEd OfficialWhyEd](https://github.com/)
- [Full text of "Perkins School for the Blind Correspondence, ...](https://archive.org/)
- [Evavic44/portfolio-ideas](https://github.com/evavic44/portfolio-ideas)
- [How to deploy the /public folder #21853](https://github.com/orgs/community/discussions/21853)
- [personal-portfolio · GitHub Topics](https://github.com/topics/personal-portfolio)
- [public-folder](https://github.com/topics/public-folder?l=typescript)
- [Github Pages: issue working with public folder - support](https://discourse.gohugo.io/t/github-pages-issue-working-with-public-folder/51287)
- [3 Ways to Make Your Portfolio Website Live in Internet | Using ...](https://www.youtube.com/watch?v=mUNwRq0mkDY&vl=en)
- [Should I host portfolio website in public GitHub repository?](https://security.stackexchange.com/questions/147300/should-i-host-portfolio-website-in-public-github-repository)
- [Should I make my portfolio website public in Github? ...](https://www.reddit.com/r/PinoyProgrammer/comments/14jp4ng/should_i_make_my_portfolio_website_public_in/)
- [Way to serve a "public" folder in github pages](https://stackoverflow.com/questions/26041155/way-to-serve-a-public-folder-in-github-pages)
- [Free Transparent Background Remover | Adobe Firefly](https://www.adobe.com/)
- [Photoshop: Make an Exact-Size Transparent PNG (Select ...](https://www.youtube.com/)
- [WhyCavalry — Describe motion in words. It runs in Cavalry.](https://officialwhyed.github.io/WhyCavalry)
- [FORMATO EUROPEO PER IL CURRICULUM VITAE](https://amministrazioneaperta.regione.sardegna.it/)
- [Nome Porcu Edoardo](https://sitod.regione.sardegna.it/)
- [LOG Lot Of Games on Instagram](https://www.instagram.com/reel/C_KgIkPMIRe/)
- [PORCU, Edoardo](https://www.sardegnaricerche.it/)
- [Whyed — Music Credits & Analytics](https://muso.ai/)
- [Spaccio droga a scuola e armi, arrestato - Notizie](https://www.ansa.it/)
- [Dalla droga alle armi clandestine, spaccio in una scuola di ...](https://www.unionesarda.it/)
- [Blitz antidroga, sgominata banda di spacciatori in Trexenta](https://tg24.sky.it/)
- [Carriera di Porcu Edoardo](https://www.romagnasport.com/)
- [WhyEd — Ingegnere del Suono & Costruttore AI](https://whyed-portfolio.vercel.app/)
- [whyed-portfolio/DESIGN.md at main · OfficialWhyEd/whyed-portfolio · GitHub](https://github.com/OfficialWhyEd/whyed-portfolio/blob/main/DESIGN.md)
- [Create puppet using Characterizer | Character Animator](https://helpx.adobe.com/)
- [What to Check When the Editor/Viewer Does Not Start ...](https://docs.live2d.com/)
- [Cartoon Animator 4 Online Manual - Creating Custom Rig GUI](https://manual.reallusion.com/Cartoon_Animator_4/ENU/Pipeline/Content/Resources/4.0/08_Animation/Motion_Key_Editor/Creating_Custom_Rig_GUI.htm)
- [Setting Motion Keys for G3, G3 360 and Free Bone Characters](https://manual.reallusion.com/Cartoon_Animator_4/ENU/Pipeline/Content/Resources/4.0/08_Animation/Motion_Key_Editor/Using_Motion_Key_Editor_for_G3_Character.htm)
- [EUIPO Guidelines](https://guidelines.euipo.europa.eu/)
- [Rive's new $9/mo plan](https://rive.app/)
- [RECENT EUROPEAN CASE-LAW ON THE INFRINGEMENT ...](https://euipo.europa.eu/)
- [Rive's new $9/mo plan](https://community.rive.app/)
- [DECRETO LEGISLATIVO 24 gennaio 2006, n. 36](https://www.normattiva.it/)
- [Nuova determinazione delle tariffe per la riproduzione di ...](https://www.gazzettaufficiale.it/)
- [State Machine Overview - Rive](https://rive.app/docs/editor/state-machine/state-machine)
- [Bones - Rive](https://rive.app/docs/editor/manipulating-shapes/bones)
- [Joysticks - Rive](https://rive.app/docs/editor/manipulating-shapes/joysticks)
- [States - Rive](https://rive.app/docs/editor/state-machine/states)
- [Migration Guide - Rive](https://rive.app/docs/editor/data-binding/migration-guide)
- [Data Binding Overview - Rive](https://rive.app/docs/editor/data-binding/overview)
- [Manipulating Shapes Overview - Rive](https://rive.app/docs/editor/manipulating-shapes/manipulating-shapes)
- [Layers - Rive](https://rive.app/docs/editor/state-machine/layers)
- [Transitions - Rive](https://rive.app/docs/editor/state-machine/transitions)
- [WhyEd OfficialWhyEd - GitHub](https://github.com/OfficialWhyEd)
- [Pull requests · OfficialWhyEd/WhyCavalry · GitHub](https://github.com/OfficialWhyEd/WhyCavalry/pulls)
- [OfficialWhyEd/WhyCavalry: Describe motion in plain text → Claude ...](https://github.com/OfficialWhyEd/WhyCavalry)
- [GitHub - rennosuke-haresu/desktop-mascot-mcp: MCP server that brings a 3D VRM character to your desktop with voice and animation · GitHub](https://github.com/rennosuke-haresu/desktop-mascot-mcp)
- [GitHub - theGoodB0rg/VideoMascot: Modular, AI-ready 2.5D layered mascot & puppet animation engine for automated video pipelines, faceless channels, 9-viseme lip-sync, and in-memory FFmpeg alpha video overlay. · GitHub](https://github.com/theGoodB0rg/VideoMascot/)
- [GitHub - moheith/desktop-ai-companion: This my desktop mate which has AI memory · GitHub](https://github.com/moheith/desktop-ai-companion)
- [GitHub - realfishsam/agent-notch: The open-source alternative to vibe-island · GitHub](https://github.com/realfishsam/agent-notch)
- [GitHub - yichenzhu1337/rspack-plugin-svg-sprite: Rspack loader and plugin for creating SVG sprites - drop-in replacement for svg-sprite-loader · GitHub](https://github.com/yichenzhu1337/rspack-plugin-svg-sprite)
- [GitHub - tk256ailab/AIMascotKit: A toolkit for creating AI desktop mascots. · GitHub](https://github.com/tk256ailab/AIMascotKit)
- [GitHub - pivanov/vite-plugin-svg-sprite · GitHub](https://github.com/pivanov/vite-plugin-svg-sprite)
- [GitHub - georgeharker/svg-mcp · GitHub](https://github.com/georgeharker/svg-mcp)
- [GitHub - spyderweb47/Desktop-Virtual-buddy: AI-powered desktop mascot with Shimeji behaviors, wall/ceiling climbing, window-platform detection, and a detachable LLM brain. Built with Electron + TypeScript, zero runtime dependencies. · GitHub](https://github.com/spyderweb47/Desktop-Virtual-buddy)
- [GitHub - yw0nam/YUI: DesktopPet with custom VRM support and compatible with Openai Response api. · GitHub](https://github.com/yw0nam/YUI)
- [GitHub - cyyynthia/vite-plugin-magical-svg: An all-in-one Vite plugin that magically makes working with SVGs and bundling them a breeze. · GitHub](https://github.com/cyyynthia/vite-plugin-magical-svg)
- [GitHub - marcusrein/why: A human judgment registry for AI-assisted development. Claude Code skill that captures the reasoning behind technical decisions. · GitHub](https://github.com/marcusrein/why)
- [Getting Started with the Rive Runtimes](https://rive.app/docs/runtimes/getting-started)
- [Rive Parameters](https://rive.app/docs/runtimes/web/rive-parameters)
- [Loading Assets - Rive](https://rive.app/docs/runtimes/android/loading-assets)
- [Sharing & Embedding - Rive](https://rive.app/docs/editor/embed-urls/overview)
- [Loading Assets - Rive](https://rive.app/docs/game-runtimes/unity/loading-assets)
- [Toolbar - Rive](https://rive.app/docs/editor/interface-overview/toolbar)
- [Cannot find bone weighting option](https://rive.app/community/forums/support/fsnLLkXUaA62/cannot-find-bone-weighting-option/ftCkherUC9be)
- [Fundamentals Overview - Rive](https://rive.app/docs/editor/fundamentals/overview)
- [SVG export - Rive - Build interactive animations that run anywhere](https://rive.app/changelog/svg-export)