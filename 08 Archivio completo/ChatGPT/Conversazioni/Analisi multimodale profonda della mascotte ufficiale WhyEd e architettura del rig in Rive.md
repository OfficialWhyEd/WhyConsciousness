# Analisi multimodale profonda della mascotte ufficiale WhyEd e architettura del rig in Rive

_Report di ricerca approfondita di ChatGPT, convertito dal JSON dell'export._

## Il report

# Analisi multimodale profonda della mascotte ufficiale WhyEd e architettura del rig in Rive

## Perimetro delle fonti e affidabilità del corpus

L’analisi parte da **sette immagini fornite direttamente come corpus ufficiale WhyEd**. Ho inoltre verificato la presenza di fonti pubbliche riconducibili in modo inequivocabile a un character guide, model sheet o brand manual della mascotte: le ricerche pubbliche sul termine “WhyEd” risultano fortemente ambigue e restituiscono soprattutto omonimie, profili musicali e risultati non collegabili con certezza a questa specifica mascotte. Di conseguenza, per **geometria, espressività e pose** considero gli allegati la fonte primaria più autorevole disponibile; non attribuisco invece come “ufficiale” alcun colore HEX, naming interno o proporzione non dimostrabile direttamente dalle immagini.

La gerarchia delle fonti visive è importante perché le immagini non hanno tutte lo stesso valore modellistico:

| Fonte allegata | Funzione che emerge dall’analisi | Peso come riferimento |
|---|---|---:|
| `IMG_1408(1).jpeg` | posa neutra frontale, pulita, isolata | **Massimo** |
| `IMG_1383.png` | stessa base con braccia abbassate, aperte e alzate | **Massimo per il rig** |
| `IMG_1384.jpeg` | libreria consolidata di 18 pose finali | **Massimo per pose/animazione** |
| `IMG_1382.jpeg` | griglia finale delle prime 9 espressioni/azioni | Alto |
| `IMG_1378(1).jpeg` | studi rossi delle prime 9 pose | Alto per intenzione e costruzione |
| `IMG_1409(1).jpeg` | studi rossi delle successive 9 pose | Alto per intenzione e costruzione |
| `IMG_1372.jpeg` | close-up della testa fortemente asimmetrico / tre-quarti | Medio, **non** adatto come master frontale |

La base neutra è particolarmente importante perché isola il linguaggio del personaggio senza accessori, deformazioni espressive o prospettiva:

!Silhouette canonica frontale della mascotte WhyEd

Dalla comparazione tra le fonti emerge una distinzione cruciale: **WhyEd non è un personaggio che dovrebbe essere ricostruito “disegnando un gatto nero simile”**. La sua identità dipende da un insieme molto ristretto di invarianti geometriche: rapporto testa-corpo, forma delle orecchie, contorno laterale del cranio, posizione e inclinazione dei due occhi, restringimento del collo, volume del tronco e terminazioni semplici degli arti. Piccole deviazioni su questi elementi hanno un impatto percettivo molto maggiore di variazioni nei dettagli secondari.

Un’altra evidenza importante riguarda i colori. Una misura diretta dei raster mostra che le esportazioni non utilizzano una tavolozza perfettamente uniforme: la base neutra è praticamente **RGB 1/1/1 su 255/255/255**, mentre diverse tavole finali usano un nero vicino a **RGB 19–20/19–20/17–20** e, in alcuni casi, uno sfondo caldo intorno a **RGB 236–237/235/230**. Queste differenze sono compatibili con esportazioni, compressioni e contesti grafici differenti. Pertanto **non sarebbe metodologicamente corretto trasformare uno di questi valori in “colore ufficiale WhyEd” senza un brand master originale**. La geometria è molto più stabile del colore.

Per il lato Rive, le raccomandazioni tecniche di questo rapporto sono basate sulle funzionalità documentate ufficialmente da Rive al momento della ricerca: bones, deformazione vettoriale, mesh, Auto-Weights, Joysticks, Solos, State Machines, Data Binding, IK, Rive Markup Language e CLI. Rive consente ai bones di trasformare elementi rigidi, deformare direttamente path vettoriali e deformare immagini raster tramite mesh; i metodi possono essere combinati nello stesso rig. citeturn20view0

**Conclusione sulla qualità delle fonti:** il corpus è già sufficientemente ricco per costruire un **Character Bible 2D estremamente fedele e un production rig completo**. Ciò che manca per una ricostruzione “matematicamente ufficiale” non sono altre pose, ma eventualmente il file vettoriale sorgente originale e i token colore originali.

## Anatomia visiva e grammatica del personaggio

La mascotte è costruita secondo una grammatica grafica estremamente economica. Questo è un vantaggio estetico, ma rende la fedeltà del rig più delicata: quando un personaggio ha pochi dettagli, **ogni dettaglio porta una quota maggiore dell’identità complessiva**.

### Silhouette e riconoscibilità

L’ordine percettivo del personaggio è sostanzialmente:

**orecchie → massa della testa → occhi → restringimento collo → piccolo corpo → arti.**

La testa è sproporzionatamente grande rispetto al corpo e funziona quasi come un’icona autonoma. Le due orecchie appuntite rompono una massa cranica altrimenti morbida e rotonda; gli occhi costituiscono due grandi regioni negative chiare all’interno della silhouette scura.

Questa combinazione significa che, a piccole dimensioni, WhyEd può essere riconoscibile anche quando:

- mani e piedi diventano quasi illeggibili;
- gli accessori spariscono;
- il tronco si riduce a una forma semplice;
- non è presente una bocca.

La **bocca assente è essa stessa una regola di design**. Nella posa neutra non esiste una bocca convenzionale, e in buona parte delle pose l’emozione viene comunicata attraverso occhi, inclinazione della testa, arti e simboli grafici. Una bocca compare soltanto in contesti espressivi specifici. Per il rig questo significa che la scelta corretta non è costruire una bocca permanente e nasconderla occasionalmente; il modello logico dovrebbe avere **`Mouth = None` come stato canonico**.

### Occhi come sistema emotivo principale

Gli occhi non vanno trattati come due semplici ellissi bianche. Nella base frontale sono forme tondeggianti ma orientate, leggermente almond-like, con inclinazioni speculari. Nelle tavole espressive diventano il principale vocabolario del volto.

Il corpus mostra almeno queste famiglie:

| Famiglia | Funzione |
|---|---|
| `NeutralOpen` | stato identitario di default |
| `Blink/ClosedHappy` | blink e positività |
| `Sad` | tristezza / vulnerabilità |
| `Angry` | direzione e tensione |
| `DizzySpiral` | stordimento |
| `Heart` | affetto / entusiasmo |
| `Sleepy` | stanchezza |
| `Look/Focus` | attenzione a oggetti o task |

Questo indica che il sistema facciale più fedele non dovrebbe tentare di ottenere ogni espressione deformando continuamente due occhi neutri. È meglio combinare **modeste deformazioni parametriche** per gaze/blink con un insieme discreto di forme sostitutive per le espressioni forti.

In Rive i **Solos** sono particolarmente adatti a questo problema: un Solo visualizza un solo figlio alla volta, e la documentazione ne indica l’uso per skin, variazioni e perfino per sostituire rig differenti o realizzare effetti frame-by-frame. citeturn21search0

Quindi:

```text
EyesSolo
├── Eyes_Neutral
├── Eyes_Blink
├── Eyes_HappyClosed
├── Eyes_Sad
├── Eyes_Angry
├── Eyes_Dizzy
├── Eyes_Heart
└── Eyes_Sleepy
```

All’interno di `Eyes_Neutral` si possono poi aggiungere piccoli controlli di `gazeX`, `gazeY`, squash e blink.

### Corpo e arti

Il corpo non presenta un’anatomia umana dettagliata. Le forme sono volontariamente “blob-like”:

- spalle basse e morbide;
- braccia corte;
- mani molto semplificate;
- tronco tondeggiante;
- gambe relativamente corte;
- piedi non geometricamente separati come scarpe.

L’errore più probabile in un rig tradizionale sarebbe quindi **sovra-articolare** il personaggio. Un rig con clavicole complesse, dieci dita articolate, torso segmentato e deformazioni muscolari produrrebbe più libertà tecnica ma meno WhyEd.

La tavola a tre pose delle braccia è quasi un documento di calibrazione del rig:

!Confronto del range delle braccia della mascotte

La testa e il volume centrale rimangono estremamente stabili mentre le braccia percorrono una gamma che va da riposo a apertura laterale fino a elevazione. Questa è una forte indicazione che **le braccia possono essere considerate moduli articolati indipendenti**, mantenendo il cranio e il torso molto più rigidi.

### Mani

Le mani sono normalmente semplici terminali arrotondati, quasi “mitten hands”. Tuttavia, quando interagiscono con un oggetto, compaiono separazioni bianche o suggerimenti di dita.

Questo implica che le dita non devono essere un sottorig anatomico completo. La soluzione più robusta è una libreria di pose discrete:

```text
HandRelaxed
HandOpen
HandWave
HandPoint
HandFist
HandGrip
HandCupGrip
HandKeyboard
HandController
```

Ogni mano può essere un piccolo Solo rigido agganciato all’ultimo bone dell’avambraccio. Questo preserva la pulizia della silhouette e impedisce che dita molto piccole producano rumore nelle animazioni.

### Accessori e simboli

Le tavole mostrano diversi oggetti e FX che appartengono chiaramente al linguaggio del personaggio: laptop, cuffie, tazza, cookie, controller, elemento simile a una spada, superficie verticale da cui sbirciare, punto interrogativo, cuori, lacrime, spirali, note musicali, stelle e simboli del sonno.

Questi non devono essere “incorporati” permanentemente nel corpo. È molto più scalabile considerarli **componenti innestabili su socket**:

```text
socket_hand_L
socket_hand_R
socket_head
socket_face
socket_body
socket_ground
socket_world
```

Un controller, ad esempio, può agganciarsi a due target per le mani; la tazza a una mano; il laptop è ancorato al mondo o al bacino ma fornisce target per entrambi i polsi.

### Libreria consolidata delle pose

La tavola più preziosa per l’animazione è `IMG_1384.jpeg`, perché unifica i concept precedenti in **18 pose finalizzate**:

!Libreria consolidata di pose della mascotte WhyEd

La lettura riga per riga è:

| Riga | Sinistra | Centro | Destra |
|---|---|---|---|
| A | saluto | triste/pianto | arrabbiato/indica |
| B | stordito | neutro | malizioso/con prop |
| C | innamorato | mangia cookie | sbircia |
| D | seduto | laptop | cuffie/musica |
| E | stanco con tazza | pensa | gaming |
| F | dorme rannicchiato | esulta | corsa |

Questa tavola rivela qualcosa di molto importante per la strategia d’animazione: **non tutte le pose sono varianti cinematiche della stessa topologia frontale**. `run` è una vista sostanzialmente laterale; `sleep curled` comprime e sovrappone corpo, arti e testa; `peek` impone un’occlusione specifica; `sit/laptop` modifica fortemente la relazione tra bacino e gambe.

Perciò il requisito “un solo scheletro che faccia tutto” è tecnicamente possibile soltanto al prezzo di deformazioni innaturali. Per la massima fedeltà è preferibile un **meta-rig composto da più topologie controllate da un’interfaccia comune**.

## Proporzioni canoniche ricavate direttamente dagli allegati

Per trasformare la mascotte da immagine a specifica riproducibile, ho utilizzato `IMG_1408(1).jpeg` come riferimento neutro perché è la fonte più pulita, frontale e priva di props.

Nel raster da **390 × 390 px**, la silhouette principale occupa circa:

- `x = 91 … 299`
- `y = 21 … 368`
- larghezza: **209 px**
- altezza: **348 px**
- rapporto complessivo `W/H ≈ 0,601`

Questi pixel non devono diventare dimensioni assolute del file Rive: devono diventare **rapporti normalizzati**.

Assumendo la bounding box del personaggio come sistema:

```text
x = 0.00 … 1.00
y = 0.00 … 1.00
```

si ottiene un contratto geometrico molto più riutilizzabile.

### Misure fondamentali

| Caratteristica | Misura ricavata | Valore normalizzato / interpretazione |
|---|---:|---:|
| rapporto personaggio W/H | 209 / 348 | **0,601** |
| altezza testa circa | 216 px | **62,1%** dell’altezza |
| max larghezza testa | 209 px | riferimento `1,000` |
| larghezza minima collo | 113 px | **54,1%** larghezza testa |
| max larghezza corpo | 181 px | **86,6%** larghezza testa |
| occhio sinistro bbox | circa 68 × 72 px | 32,5% head-W × 33,3% head-H |
| occhio destro bbox | circa 68 × 72 px | quasi identico |
| centro occhio SX | x ≈ 25,9% head-W | y ≈ 69% head-H |
| centro occhio DX | x ≈ 74,0% head-W | y ≈ 69% head-H |
| distanza centri occhi | ≈ 100 px | **47,8%** head-W |
| punta orecchio SX | x ≈ 17,8% head-W | vicino al top |
| punta orecchio DX | x ≈ 81,7% head-W | vicino al top |

L’informazione più interessante è che **la testa costituisce circa tre quinti dell’altezza totale**. Questo è un valore identitario, non un dettaglio. Spostare il rapporto verso 45–50% produrrebbe immediatamente un personaggio più umanoide; salire troppo oltre renderebbe il corpo eccessivamente chibi.

### Profilo verticale della silhouette

La silhouette si allarga rapidamente dall’apice delle orecchie verso la regione degli occhi, raggiunge la larghezza massima intorno alla fascia centrale del volto, poi si restringe bruscamente in corrispondenza del collo e torna ad allargarsi verso il torso.

Alcuni campioni della larghezza, espressi rispetto alla larghezza massima della testa, rendono questa struttura esplicita:

| Posizione verticale approssimativa | Larghezza relativa |
|---|---:|
| 8% della figura | ~78% |
| 23% | ~93% |
| 37% | ~98% |
| 43% | **100%** |
| 54% | ~85% |
| 62% / collo | **54%** |
| 75% / torso | ~82% |
| 84% / torso basso | ~87% |

Il passaggio testa-collo è quindi particolarmente importante. Se la transizione viene arrotondata troppo o il collo viene allargato, la mascotte perde l’effetto “testa sospesa su piccolo corpo” che emerge chiaramente dal master.

### Forma degli occhi

Le due cavità chiare hanno quasi la stessa area e dimensione. La loro geometria però non è quella di due cerchi. Il fit geometrico è più vicino a due ovali/mandorle leggermente ruotati e speculari.

Per una ricostruzione vettoriale consiglio quindi:

1. non usare primitive ellipse come risultato definitivo;
2. partire eventualmente da un’ellisse;
3. convertirla a custom path;
4. regolare quattro-sei Bézier nodes;
5. garantire specularità matematica in neutral pose;
6. effettuare l’ultima rifinitura confrontando la silhouette rasterizzata con il master.

La forma dell’occhio è abbastanza grande da diventare un errore visibile anche con uno scostamento di pochi punti percentuali.

### Simmetria e immagine `IMG_1372`

Il close-up della testa non deve essere utilizzato per “correggere” la simmetria del master. In quella fonte un occhio arriva approssimativamente a **314 × 349 px**, mentre l’altro è vicino a **172 × 191 px**: una differenza troppo grande per rappresentare la neutral front view.

La lettura più coerente con l’intero corpus è che questa immagine rappresenti una variante prospettica, una deformazione grafica, un tre-quarti o una composizione logo-like. Deve diventare eventualmente un **rig alternativo `HEAD_3Q`**, non il riferimento da cui derivare gli occhi neutri.

### Colore e materiali

I valori raster suggeriscono due presentazioni ricorrenti:

```text
Ink / silhouette:
#000000 circa nel master neutro
#131313 – #141414 circa nelle tavole calde

Light / background / eyes:
#FFFFFF nel master neutro
~#EDEBE6 nelle tavole con sfondo caldo
```

Questi valori vanno considerati **campioni tecnici**, non token ufficiali. In produzione conviene creare proprietà semanticamente nominate:

```text
colorInk
colorEye
colorBackground
colorFX
```

e non codificare il valore nero in ogni singolo path. Data Binding può collegare una proprietà dati a colori e ad altre proprietà della scena, mantenendo il modello indipendente dalla gerarchia visiva. citeturn23view1

## Scomposizione del modello e costruzione del rig

### Vector-first, non raster-first

Per WhyEd raccomando con forza una ricostruzione **vettoriale nativa** come asset master.

Rive permette ai bones di deformare direttamente vertici e Bézier handles dei path vettoriali, oltre a poter controllare rigidamente shape, group e altri elementi. citeturn20view0 Questo si adatta molto bene a una mascotte composta da grandi campiture monocromatiche con contorni semplici.

Le mesh raster di Rive sono invece concepite per deformare immagini tramite una superficie triangolata e sono utili per pelle, tessuti, capelli, faux-3D o raster complessi. Rive offre anche **Auto-Trace** per estrarre il contour di una mesh da un’immagine e può aumentarne la complessità generando più vertici. citeturn20view1

Per WhyEd userei quindi:

**raster → riferimento/tracing iniziale → vettore pulito → rig vettoriale**

e non:

**JPEG → mesh deformabile → asset finale**.

La seconda strada funziona per un prototipo, ma introduce triangolazione, deformazione dei pixel e maggiore fragilità su un design che dovrebbe rimanere otticamente nitido.

### Gerarchia scheletrica raccomandata

Il rig frontale principale può essere deliberatamente piccolo:

```text
CHAR_Root
│
├── COG
│   ├── Pelvis
│   │   ├── Leg_L
│   │   │   ├── Thigh_L
│   │   │   └── Foot_L
│   │   └── Leg_R
│   │       ├── Thigh_R
│   │       └── Foot_R
│   │
│   └── Torso
│       ├── Neck
│       │   └── Head
│       │       ├── Ear_L
│       │       ├── Ear_R
│       │       ├── EyeRoot_L
│       │       └── EyeRoot_R
│       │
│       ├── Shoulder_L
│       │   └── UpperArm_L
│       │       └── Forearm_L
│       │           └── HandSocket_L
│       │
│       └── Shoulder_R
│           └── UpperArm_R
│               └── Forearm_R
│                   └── HandSocket_R
```

Non consiglierei vertebre multiple visibili, dita scheletriche individuali o catene eccessivamente lunghe. Per una mascotte di questo tipo meno bones significa anche meno opportunità di “rompere” la silhouette.

Rive supporta esplicitamente sia il parenting rigido sia la deformazione pesata di vettori; le due tecniche possono convivere, ad esempio mano rigida + braccio deformabile. citeturn20view0

### Quali elementi devono deformarsi

**Testa:** quasi rigida. Può avere un minimo squash globale, ma non dovrebbe “gelatinizzarsi” durante i movimenti delle braccia.

**Occhi:** non pesati allo skeleton della testa. Devono essere figli rigidi di `Head`, con controlli interni propri.

**Orecchie:** opzionalmente un piccolo bone ciascuna per secondary motion di pochi gradi. La base dell’orecchio deve rimanere stabile.

**Torso:** deformazione minima. Il corpo può squashare leggermente in celebrate/run, ma il contorno deve restare pieno.

**Braccia:** deformazione vettoriale tra spalla-gomito e gomito-polso.

**Mani:** elementi rigidi o Solo, parentati all’ultimo bone.

**Gambe:** deformazione molto contenuta nel front rig; nella corsa laterale è preferibile un rig dedicato.

Rive assegna automaticamente un’influenza iniziale ai vertici collegati ai bones e fornisce **Auto-Weights** con parametri `Blend` e `Influence`; più alto il Blend, più morbida la regione di transizione, mentre Influence limita quanti bones possono contribuire a un vertice. È inoltre possibile bloccare singoli pesi. citeturn20view0

Per questa mascotte la direzione corretta è **rigidità alta**, quindi suggerisco come filosofia:

```text
Influence massimo: 2 bones per la maggior parte degli arti
Blend: basso o medio-basso
Critical vertices: locked
```

I vertici da proteggere maggiormente sono:

- punte delle orecchie;
- estremità esterne degli occhi;
- curva inferiore della testa;
- restringimento del collo;
- punta delle mani;
- sagoma dei piedi.

### IK e target

Rive dispone di IK Constraint: un target posto all’estremità di una catena può determinare automaticamente le rotazioni dei bones necessarie a raggiungerlo. La documentazione indica esplicitamente usi come far puntare un personaggio verso un oggetto o mantenere i piedi ancorati. citeturn32search0

Per WhyEd è particolarmente utile per:

- mano che raggiunge una tazza;
- mani sul controller;
- mani sulla tastiera;
- indice che punta;
- mano di saluto;
- piedi della posa seduta;
- eventuali interazioni dinamiche con elementi UI.

Un importante vantaggio è che la forza dell’IK può essere animata; quindi una mano può passare progressivamente da FK libero a IK sull’oggetto. citeturn32search0

### Perché servono più topologie

La soluzione robusta è questa:

```text
BodyTopologySolo
├── FRONT_STAND
├── FRONT_SEATED
├── SIDE_RUN
└── CURL_SLEEP
```

Facoltativamente:

```text
HEAD_VIEW
├── FRONT
└── THREE_QUARTER
```

Rive documenta proprio il cambio del rig sottostante mediante Solos come soluzione per animazioni dello stesso personaggio viste da angoli differenti. citeturn21search0

Questa architettura non è un compromesso: è **più vicina a come il corpus stesso è stato disegnato**. La corsa e il sonno rannicchiato sono pose illustrate con una diversa organizzazione spaziale delle masse; forzarle attraverso un’unica mesh frontale produrrebbe inevitabilmente torsioni e schiacciamenti non presenti nel character design.

## Architettura Rive per rig, stati e auto-animazioni

Il progetto dovrebbe essere pensato non come “un file con diciotto animazioni”, ma come un **character runtime system**.

Le State Machines di Rive servono precisamente a collegare animazioni e definire la logica delle transizioni; sono organizzate in Graph, States, Transitions e Layers, mentre gli States possono essere timeline animations. citeturn23view0

### Stratificazione della State Machine

Una struttura adatta a WhyEd sarebbe:

| Layer | Responsabilità | Esempi |
|---|---|---|
| `BaseLocomotion` | topologia e posa generale | idle, sit, run, curl-sleep |
| `UpperBody` | gesto sovrapposto | wave, point, drink, type |
| `Face` | occhi, mouth state, emotion | neutral, sad, angry, love |
| `PropsFX` | accessori e simboli | laptop, mug, hearts, notes |
| `SecondaryMotion` | microanimazioni | breathing, ear movement, head lag |

Separare le responsabilità è importante anche per i controlli parametrici. Rive avverte che i Joysticks assegnano timeline agli assi X/Y e che timeline che tentano di animare la stessa proprietà possono entrare in conflitto; è quindi opportuno assegnare proprietà ben distinte a ciascun controllo. citeturn20view2

### View Model centrale

Data Binding è particolarmente utile per trasformare il character rig in un’API semantica. In Rive i View Models definiscono la struttura dei dati, le instances ne conservano i valori e i bindings collegano tali dati alle proprietà della scena; i dati possono essere aggiornati da runtime, State Machine o scripting. citeturn23view1

Una proposta concreta è:

| Proprietà | Tipo logico | Esempio |
|---|---|---|
| `emotion` | enum | neutral, happy, sad, angry, dizzy, love, sleepy |
| `activity` | enum | idle, wave, type, drink, game, run, sleep |
| `topology` | enum | front, seated, sideRun, curled |
| `gazeX` | number | -1 … +1 |
| `gazeY` | number | -1 … +1 |
| `energy` | number | 0 … 1 |
| `speed` | number | 0 … 1 |
| `blinkEnabled` | boolean | true/false |
| `prop` | enum | none, laptop, mug, cookie, controller… |
| `interactive` | boolean | true/false |
| `inkColor` | color | brand token |
| `eyeColor` | color | brand token |
| `backgroundColor` | color | brand token |
| `react` | trigger/event | one-shot |
| `success` | trigger/event | one-shot |
| `error` | trigger/event | one-shot |

Il grande vantaggio architetturale è che l’applicazione non dovrebbe conoscere `Bone_Arm_R`, `Solo_23` o `Timeline_17`. Il codice esterno dice semplicemente:

```text
emotion = happy
activity = wave
energy = 0.8
```

e il character system traduce questi dati in pose.

Data Binding è concepito proprio per disaccoppiare la struttura dei dati dalla gerarchia visiva, permettendo di riorganizzare elementi senza obbligare il runtime a conoscere la loro posizione nella hierarchy. citeturn23view1

### Joystick per gaze e posing

Rive descrive i Joysticks come controlli capaci di pilotare pose del corpo, occhi, bocca e mani tramite due assi che scorrono timeline assegnate. Il joystick può inoltre prendere la posizione da un altro oggetto, inclusa una sorgente che segue il mouse. citeturn20view2

Per WhyEd imposterei soltanto pochi joystick di alto valore:

```text
JOY_Gaze
X -> LookLeft / LookRight
Y -> LookUp / LookDown

JOY_HeadLean
X -> tilt left/right
Y -> micro nod up/down

JOY_BodyLean
X -> body lean
Y -> squash/stretch very small
```

Non userei un joystick “universale” per tutte le braccia. Le pose chiave del corpus sono troppo specifiche e sarebbe facile generare in-between che non appartengono al linguaggio del personaggio.

### Auto-animazioni: cosa automatizzare davvero

Il principio più importante è distinguere **pose di brand** e **secondary procedural motion**.

Le 18 pose fornite devono essere considerate **key poses curate**. Non dovrebbero essere reinventate proceduralmente a ogni esecuzione.

Il sistema automatico dovrebbe invece produrre:

- blink;
- respirazione;
- micro movimento della testa;
- gaze;
- ear secondary;
- anticipazione e overshoot;
- variazioni del tempo;
- randomizzazione controllata dell’idle;
- transizioni;
- piccole reazioni contestuali.

Questo garantisce che la mascotte sembri viva senza cessare di assomigliare ai disegni ufficiali.

Una base temporale ragionevole per il tuning iniziale — da considerare **specifica di produzione proposta**, non un valore ufficiale Rive — è:

| Movimento | Range iniziale |
|---|---:|
| idle completo | 3–5 s |
| blink | 150–220 ms |
| intervallo blink | 2,5–6 s randomizzato |
| wave | 0,8–1,2 s |
| thinking loop | 2–4 s |
| celebrate | 0,6–1,0 s |
| run loop | 0,55–0,80 s |
| sleep breathing | 4–8 s |

L’idle dovrebbe essere **asimmetrico temporalmente ma non geometricamente**: il personaggio non deve continuamente deformare la sua silhouette. Una scala verticale del torso nell’ordine di circa **0,5–1,5%** è sufficiente per far percepire respirazione senza creare un effetto gommoso.

### Sistema facciale procedurale

Il volto può essere modellato come combinazione:

```text
ExpressionShape
+
Gaze X/Y
+
Blink
+
Head transform
+
FX
```

Esempio:

```text
emotion = sad
→ EyesSolo = Sad
→ Head rotation = +4° circa
→ optional tear FX = on
→ shoulders/arms = low-energy pose
```

oppure:

```text
emotion = love
→ EyesSolo = Heart
→ mouth = None
→ Head scale pulse very small
→ heart FX emission
```

Questo rispetta una caratteristica fondamentale del corpus: l’emozione viene comunicata **prima dagli occhi**, poi dalla postura e soltanto infine da dettagli aggiuntivi.

### Sistema delle mani e props

Per le interazioni il rig deve essere “prop-aware”.

Nel caso laptop:

```text
Laptop
├── target_wrist_L
└── target_wrist_R
```

Durante `activity = type`:

```text
Hand_L = Keyboard
Hand_R = Keyboard
IK_L -> laptop.target_wrist_L
IK_R -> laptop.target_wrist_R
```

Nel caso controller:

```text
Controller
├── target_grip_L
└── target_grip_R
```

Nel caso tazza:

```text
Mug
└── target_handle
```

La possibilità di usare IK target sulle catene delle braccia rende questo tipo di sistema molto più riutilizzabile rispetto a codificare una posizione assoluta delle mani dentro ogni singola animazione. citeturn32search0

### Draw order dinamico

Le pose con oggetti davanti/dietro, mani che passano davanti al volto o il personaggio che sbircia possono richiedere variazioni dell’ordine di rendering. Rive consente di animare **Draw Order Rules** senza dover distruggere la struttura gerarchica originale; l’ordine può essere commutato tramite key discrete. citeturn21search10

Questo evita duplicazioni come “braccio davanti” e “braccio dietro” per ogni possibile animazione.

## Pipeline di auto-rig e generazione automatica

La parte più importante della richiesta riguarda la possibilità di costruire un sistema dove la mascotte possa essere **auto-riggata e auto-animata**.

La risposta tecnica è: **sì, ma l’architettura corretta non è un one-click rig generico da PNG**.

Nella documentazione ufficiale Rive consultata non emerge una funzione equivalente a “carica immagine → riconosci automaticamente il personaggio → genera lo skeleton finale”. Esistono invece diversi blocchi di automazione molto potenti:

- Auto-Trace per contour di mesh raster; citeturn20view1
- assegnazione automatica iniziale dei bone weights e Auto-Weights; citeturn20view0
- IK; citeturn32search0
- RML per descrivere un intero file Rive come testo; citeturn24search0
- CLI per costruire, verificare, ispezionare, renderizzare e testare file senza lavorare esclusivamente nell’Editor. citeturn24search2

La soluzione migliore è quindi un **WhyEd-specific auto-rig**, non un generic-character auto-rig.

### Fase di normalizzazione

Il sistema riceve il master vettoriale e lo normalizza a un coordinate space comune, ad esempio:

```text
Character Space
width  = 1000 units
height = 1664 units circa
```

oppure, più elegantemente:

```text
x: 0.0 … 1.0
y: 0.0 … 1.0
```

con landmark semanticamente definiti:

```text
head_top
ear_L_tip
ear_R_tip
eye_L_center
eye_R_center
neck_L
neck_R
shoulder_L
shoulder_R
elbow_L
elbow_R
wrist_L
wrist_R
pelvis
knee_L
knee_R
foot_L
foot_R
```

Non tutti questi landmark devono essere rilevati automaticamente a ogni import. Per un brand character singolo, la procedura più affidabile è **annotare il canonical master una volta** e far sì che tutte le future varianti rispettino lo stesso schema.

### Generazione vettoriale

Il master dovrebbe essere scomposto almeno in:

```text
HeadSilhouette
Eye_L
Eye_R
Torso
Arm_L
Arm_R
Hand_L
Hand_R
Leg_L
Leg_R
```

più i Solo per occhi e mani.

La silhouette finale deve essere progettata in modo che le sovrapposizioni tra parti nascondano le giunzioni. È spesso preferibile che un braccio entri per alcuni pixel “dentro” il torso piuttosto che terminare esattamente sul bordo: in questo modo piccole rotazioni non aprono fessure bianche.

### Generazione dello skeleton

Le posizioni dei bones possono essere derivate dai landmark normalizzati.

Esempio concettuale:

```text
shoulder_L = head/body silhouette estimate
elbow_L    = interpolated along resting arm axis
wrist_L    = hand attachment
```

La generazione automatica deve tuttavia rispettare una regola: **il bone non va collocato dove geometricamente sembra esserci l’articolazione umana, ma dove produce la deformazione corretta della silhouette WhyEd**.

Sono due cose diverse.

In una mano blob-like, per esempio, il pivot del polso potrebbe dover trovarsi visivamente più all’interno della massa del braccio per evitare un “hinge” artificiale.

### Auto-Weights con correzioni deterministiche

Dopo il binding, Rive può assegnare pesi iniziali automaticamente e il tool Auto-Weights può ridefinirli sulla base della distanza dai bones. citeturn20view0

Per renderlo davvero un auto-rig affidabile, il generatore dovrebbe quindi avere un secondo passaggio WhyEd-specific:

```text
AutoWeights
→ limit Influence
→ clamp joint blend
→ lock identity vertices
→ enforce left/right symmetry
→ validate key poses
```

Non affiderei il risultato finale esclusivamente al nearest-bone weighting.

### Generazione dei controlli

Il generatore crea automaticamente:

```text
IK_Wrist_L
IK_Wrist_R
IK_Foot_L
IK_Foot_R

JOY_Gaze
JOY_Head
JOY_Body

Solo_Eyes
Solo_Hands_L
Solo_Hands_R
Solo_Topology
Solo_Props
```

Dopo di che crea la State Machine e il View Model.

### RML come formato sorgente del sistema

Questa è probabilmente la parte più interessante per un progetto WhyEd industrializzato.

Rive Markup Language è una rappresentazione **XML testuale di un file Rive completo**. Un singolo `.rml` può descrivere artboard, shapes, animazioni, State Machines e le relazioni del file; la CLI lo compila in `.riv` per i runtime oppure `.rev` per continuare il lavoro nell’Editor. citeturn24search0

Questo consente di avere:

```text
whyed-character/
├── rive.yaml
├── mascot.rml
├── assets/
├── poses/
├── tests/
└── reference/
```

in version control.

La CLI ufficiale permette inoltre di creare e visualizzare progetti RML, generare `.riv`/`.rev`, ispezionare la scena, renderizzare senza finestra e pilotare scene con input e dati simulati. citeturn24search2

Per il controllo qualità, la documentazione RML stessa consiglia tre classi distinte di verifica:

```text
rive <dir> --verify
rive inspect <dir> --json
rive <dir> --screenshot=out.png
```

perché una scena che compila correttamente non è necessariamente una scena che appare o si comporta correttamente. citeturn24search0

Questa separazione è perfetta per un sistema di auto-rig.

### Pipeline proposta completa

Il sistema WhyEd potrebbe funzionare così:

```text
REFERENCE IMAGES
        ↓
CANONICAL VECTOR MASTER
        ↓
LANDMARK + TOPOLOGY DATA
        ↓
WHYED RIG GENERATOR
        ↓
RML
        ↓
RIVE CLI VERIFY
        ↓
.RIV / .REV
        ↓
HEADLESS SCREENSHOTS
        ↓
VISUAL REGRESSION
        ↓
HUMAN APPROVAL
```

Il vero vantaggio non è generare il personaggio una volta: è poter **rigenerare deterministicamente il rig dopo una modifica al master**.

### Visual regression automatica

Le immagini fornite possono diventare il dataset di test.

Per la posa neutra, il renderer produce un PNG e un test confronta:

**Silhouette IoU**

\[
IoU = \frac{Area(Render \cap Reference)}
{Area(Render \cup Reference)}
\]

Target proposto:

**IoU ≥ 0,97** sulla silhouette neutra.

Altri controlli:

| Metrica | Target di produzione proposto |
|---|---:|
| errore aspect ratio totale | < 1% |
| errore centro occhi | < 1,5% head width |
| errore area degli occhi | < 3–5% |
| errore punte orecchie | < 2% head height |
| asimmetria neutral non intenzionale | < 1–2% |
| errore socket mano-prop | < 1% character height |
| gap visibili nelle articolazioni | zero |
| pop nelle transizioni Solo | zero frame indesiderati |

Per le 18 pose, invece di pretendere un IoU perfetto durante tutto il movimento, si confrontano soprattutto **keyframe canonici**.

Questo permette una distinzione sana:

- **key pose fidelity**: molto alta;
- **in-between fidelity**: deve rispettare silhouette e timing;
- **secondary motion**: può essere più generativa.

### Human-in-the-loop

L’auto-rig può arrivare molto vicino al determinismo, ma l’approvazione finale dovrebbe rimanere visiva.

Il motivo non è una limitazione specifica di Rive: è il fatto che un personaggio grafico minimale possiede molte proprietà percettive che una metrica geometrica non cattura perfettamente. Un braccio può avere un IoU alto ma sembrare comunque troppo “meccanico”; un blink può essere geometricamente corretto ma durare troppo e cambiare la personalità.

Pertanto la pipeline ideale è:

```text
automatic generation
→ automatic checks
→ automatic renders
→ visual sign-off
```

non:

```text
automatic generation
→ blind deployment
```

## Specifica di produzione per ricreare WhyEd con altissima fedeltà

La ricostruzione definitiva dovrebbe essere organizzata come un piccolo **character platform**, non come un singolo asset.

### Character master

La prima deliverable deve essere un **canonical vector master**, costruito dalla silhouette neutra. Tutti gli altri file devono dipendere da esso.

Il master deve bloccare:

| Proprietà | Stato |
|---|---|
| rapporto testa/corpo | locked |
| punte orecchie | locked |
| contorno cranio | locked |
| neutral eyes | locked |
| eye spacing | locked |
| collo | locked |
| torso base | locked |
| default limb thickness | locked |
| default hand mass | locked |

Le modifiche future a questi elementi devono essere considerate modifiche al **character model**, non semplici modifiche all’animazione.

### Rig variants

Il pacchetto production dovrebbe avere almeno:

```text
WHYED_FRONT
WHYED_SEATED
WHYED_SIDE_RUN
WHYED_CURL_SLEEP
```

e, solo se effettivamente utile:

```text
WHYED_HEAD_3Q
```

Il rig frontale dovrebbe coprire:

- neutral;
- wave;
- sad;
- angry point;
- dizzy;
- mischievous;
- love;
- cookie;
- celebrate;
- thinking;
- coffee;
- headphones.

`SEATED` può occuparsi di:

- sit;
- laptop;
- gaming;

mentre `SIDE_RUN` e `CURL_SLEEP` rimangono specializzati.

### Facial library

La faccia dovrebbe essere formalizzata come asset library:

```text
EYE_NEUTRAL
EYE_BLINK
EYE_HAPPY
EYE_SAD
EYE_ANGRY
EYE_DIZZY
EYE_HEART
EYE_SLEEPY

MOUTH_NONE
MOUTH_SMIRK
MOUTH_ACTION
```

Il vincolo più importante è:

**`MOUTH_NONE` deve rimanere il default.**

Aggiungere bocca, naso o sopracciglia permanenti cambierebbe significativamente il linguaggio del modello osservato.

### Hand library

```text
HAND_RELAXED
HAND_OPEN
HAND_WAVE
HAND_POINT
HAND_FIST
HAND_GRIP
HAND_CUP
HAND_KEYBOARD
HAND_CONTROLLER
```

Le mani devono mantenere la stessa massa visiva anche cambiando configurazione. Una `HAND_POINT`, per esempio, non dovrebbe diventare improvvisamente una mano realistica con cinque dita leggibili.

### Prop library

```text
PROP_COOKIE
PROP_MUG
PROP_LAPTOP
PROP_HEADPHONES
PROP_CONTROLLER
PROP_SWORDLIKE
PROP_PEEK_EDGE

FX_TEAR
FX_HEART
FX_STAR
FX_NOTE
FX_QUESTION
FX_SLEEP
```

Il nome `PROP_SWORDLIKE` è volutamente prudente: la fonte mostra una forma compatibile con un oggetto affilato/stilizzato, ma un character bible definitivo dovrebbe usare il naming stabilito dall’illustratore o dal brand.

### Naming convention

Per evitare il caos tipico di rig complessi:

```text
CHR_      character nodes
BNE_      bones
CTL_      animator controls
IK_       IK targets
SCK_      sockets
SOL_      solos
GFX_      graphic shapes
PROP_     props
FX_       effects
ANM_      timelines
SM_       state machines
VM_       view models
```

Esempio:

```text
BNE_UpperArm_L
IK_Wrist_L
SCK_Hand_R
SOL_Eyes
PROP_Mug
ANM_Wave
VM_WhyEdCharacter
SM_WhyEdController
```

### Definition of done

La mascotte può essere considerata realmente “ricreata”, e non semplicemente imitata, soltanto quando supera contemporaneamente quattro livelli.

**Fedeltà statica:** la posa neutra sovrapposta al master presenta praticamente la stessa silhouette, posizione degli occhi, massa della testa e rapporto testa-corpo.

**Fedeltà del posing:** le 18 pose della tavola finale sono riproducibili senza che il personaggio assuma anatomie estranee al design.

**Fedeltà dinamica:** transizioni e secondary motion preservano la silhouette; il rig non rivela giunti, stretching eccessivo, clipping o differenze di spessore.

**Fedeltà sistemica:** l’applicazione può comandare la mascotte semanticamente mediante proprietà come `emotion`, `activity`, `gaze` e `prop`, senza dipendere dalla struttura interna del rig.

Rive è adatto a quest’ultimo livello perché le State Machines possono formalizzare stati e transizioni, mentre Data Binding collega View Models e proprietà della scena. citeturn23view0turn23view1

Per la produzione e l’automazione, RML e CLI consentono inoltre di spostare una parte significativa del character system da operazioni manuali nell’Editor a un progetto testabile e versionabile come codice. citeturn24search0turn24search2

La strategia tecnicamente più solida per WhyEd è quindi **ibrida**:

**design canonico manualmente validato + rig parametrico + più topologie controllate da Solo + IK per interazioni + State Machine/Data Binding come API + RML/CLI per generazione e regression testing**.

Non tenterei di ottenere tutto attraverso una singola mesh elastica. Rive stesso distingue il parenting rigido, la deformazione vettoriale pesata e la deformazione raster, consentendo di combinare questi meccanismi nello stesso rig; per un personaggio minimale come WhyEd, la combinazione di **parti rigide, piccoli segmenti vettoriali pesati e sostituzioni discrete** è molto più coerente con il corpus rispetto a una deformazione uniforme. citeturn20view0turn20view1

La conseguenza più importante dell’analisi multimodale è questa: **l’auto-rig non deve “capire ogni volta chi è WhyEd”. Deve conoscere già il modello WhyEd.** Una volta codificate le proporzioni canoniche, i landmark, le topologie, le librerie di occhi/mani e le 18 key pose, l’automazione non è più un tentativo probabilistico di inventare un rig: diventa la ricostruzione deterministica di un character system con tolleranze misurabili. È questa impostazione che permette di arrivare a una mascotte realmente scalabile, animabile automaticamente e allo stesso tempo molto fedele ai disegni ufficiali forniti.

## Il ragionamento durante la ricerca (80 passi)

- **Analizzando immagini e fonti per il report**: Sto preparando il report in italiano e sto esaminando con attenzione le immagini allegate, inclusi colori, composizione e dettagli tecnici. Per spiegare meglio il rigging in Rive, verificherò concetti come ossa, vincoli, mesh, pesi, artboard nidificate e state machine. Cercherò inoltre fonti attendibili sulla mascotte ufficiale e sull’identità visiva di WhyEd, distinguendo chiaramente ciò che è os
- **Analizzato immagini e fonti per il report**
- **Valutando palette, fonti e strategia di rigging**: Le immagini mostrano variazioni tra bianco/nero puro e toni leggermente caldi, quindi non posso ricavare codici colore ufficiali da soli file esportati. La geometria appare più affidabile. Le ricerche pubbliche non hanno verificato un manuale WhyEd o l’ufficialità degli allegati, che tratto quindi come corpus primario dichiarato. Per Rive, sto raccogliendo riferimenti su vettori, ossa, mesh, vinco
- **Valutato palette, font e strategia di rigging**

## Le fonti consultate (190)

- [thatExplainsAlot : r/ProgrammerHumor](https://www.reddit.com/r/ProgrammerHumor/comments/1cq9it5/thatexplainsalot/)
- [What is this bs i landed that whyed it j me out (sorry for ...](https://www.reddit.com/r/Warthunder/comments/13dfvxl/what_is_this_bs_i_landed_that_whyed_it_j_me_out/)
- [So whyed you post it? : r/WildHorseIslands](https://www.reddit.com/r/WildHorseIslands/comments/1uafnaf/so_whyed_you_post_it/)
- [Why do u think people stoped watching the mcu after ...](https://www.reddit.com/r/Marvel/comments/15bygy1/why_do_u_think_people_stoped_watching_the_mcu/)
- [Why Education on Brand Mascots is Essential for Modern ...](https://www.linkedin.com/posts/kathytamthecostumeenthusiast_why-education-on-brand-mascots-is-essential-activity-7204022019649146880-Ye7q)
- [No. The C++ mascot is not a diseased rat named Keith.](https://lunduke.locals.com/post/5111104/no-the-c-mascot-is-not-a-diseased-rat-named-keith)
- [Why Does Every School Have the Same Mascot?](https://www.youtube.com/watch?v=dRUvjBS9zNI)
- [carol and daryl reuinion whyed you go The Walking Dead ...](https://www.youtube.com/watch?v=HQydsku2zxU)
- [Whyed he moan like that #repo](https://www.youtube.com/watch?v=GefIOrVs05k)
- [Beats & Talk](https://www.instagram.com/p/Dc65KhKKUce/)
- [Mascot](https://en.wikipedia.org/wiki/Mascot)
- [Do Your eLearning Courses Need a Learning Mascot? | Maestro](https://maestrolearning.com/blogs/do-your-elearning-courses-need-a-learning-mascot/)
- ["The official mascot for C++ is an obese, diseased rat ...](https://news.ycombinator.com/item?id=38426417)
- [Misconceptions about brand mascots, and why they are back](https://wearemucho.com/insights/misconceptions-about-brand-mascots-and-why-they-are-back)
- [Poetry Uk](https://www.facebook.com/groups/114448172221968/posts/2760889054244520/)
- [Meet Keith: The Unofficial C++ Mascot](https://programmerhumor.io/cpp-memes/meet-keith-the-unofficial-c-mascot-g308)
- [What Is a School Mascot? Purpose, Benefits & Examples](https://schoolbranding.agency/blog/role-of-a-school-mascot)
- [EdTech Branding Basics: A Beginner's Guide](https://embacy.io/stories/branding-for-edtechs-101)
- [SW25093 Whyed Muhammed Gill](https://www.socialworkengland.org.uk/umbraco/surface/searchregister/socialworker/SW25093)
- [No. The C++ Mascot is not a "diseased rat named Keith ...](https://lunduke.substack.com/p/no-the-c-mascot-is-not-a-diseased)
- [Why Your School's Logo and Mascot Matter More Than ...](https://www.schoolwebmasters.com/why-your-schools-logo-and-mascot-matter-more-than-you-think)
- [The White Bear Effect: How Mascots Create Unforgettable ...](https://whitebearstudio.com/article/the-white-bear-effect-how-mascots-create-unforgettable-brand-recognition/)
- [Changing Your School Brand and Other Misfortunes](https://www.skyward.com/blogs/ak12/2023/december/changing-your-school-brand-and-other-misfortunes)
- [Ik Kudi from the Voice Notes Concert❤️ Full song on my ...](https://www.instagram.com/reel/DC3X_cboS4M/?hl=en)
- [State Machine Overview](https://rive.app/docs/editor/state-machine/state-machine)
- [How to Use Layers in Rhino](https://www.youtube.com/watch?v=XkzBjziWc0Y)
- [4-Hole Japanese Bookbinding Tutorial](https://www.youtube.com/watch?v=j-r6c_trSxY)
- [How to Setup Arm IK Rigging (Blender Tutorial)](https://www.youtube.com/watch?v=Rbl080ZfAgA)
- [Exploring Brick Layers in OrcaSlicer](https://www.youtube.com/watch?v=dDgA51zdfLc&vl=en)
- [How to Set Up a Fast Inverse Kinematics (IK) Rig in Blender](https://www.youtube.com/watch?v=d-HrPRof2tY)
- [How I Use Layers in Krita](https://www.youtube.com/watch?v=_LsHQSJZnsk)
- [Loose-Leaf Adhesive Binding - Easy No-Sew 'Double Fan' ...](https://www.youtube.com/watch?v=zCNJjFGTTy8)
- [Ultimate Headphone Upgrade? IK Multimedia ARC On-Ear ...](https://www.youtube.com/watch?v=CW9g2rWIWjY)
- [How to Duplicate Layers in Illustrator](https://www.youtube.com/watch?v=oUgyNHduxNM)
- [Crisscross Binding Popular Variation aka Secret Belgian ...](https://www.youtube.com/watch?v=GaRJpENL3Ss)
- [Advanced IK + FK Animation - Blending / Switching](https://www.youtube.com/watch?v=qqJZqyV8yjc)
- [100 Layers of STYROFOAM vs CARDBOARD!](https://www.youtube.com/watch?v=JPcqJDMdSPs)
- [How To Cut A Short BOB Haircut With PERFECT Layers](https://www.youtube.com/watch?v=bOwD7JVpNaU)
- [Binding Squirrel Nutkin using the Sewn-Board ...](https://www.youtube.com/watch?v=jHB-43Pi8ZY)
- [Binding](https://www.youtube.com/watch?v=c85voeoj50Y)
- [How to Use the Takes to Layers Workflow in Fender Studio ...](https://www.youtube.com/watch?v=6eAYE9CosBE)
- [Can SOY MILK make The Guillotine good?](https://www.youtube.com/watch?v=z1hhYOrpJqE)
- [How to BIND OFF in Pattern for Knitting](https://www.youtube.com/watch?v=STj68QWX0do)
- [glaive - ik (Official Video)](https://www.youtube.com/watch?v=3op2HFgqYp0)
- [Illustrator for iPad - Using Layers Part 2](https://www.youtube.com/watch?v=V_PcBzjWy6E)
- [Rive for Flutter Animations](https://medium.com/%40RotenKiwi/rive-for-flutter-animations-a99bfdd8f6cc)
- [Rive Login Animation. What is Rive](https://medium.com/%40abubakarsaddqiuekhan/rive-login-animation-d98fe37ca967)
- [Summon Celestial + Planar Binding question : r/dndnext](https://www.reddit.com/r/dndnext/comments/qmkcw8/summon_celestial_planar_binding_question/)
- [Planar binding summoning : r/3d6](https://www.reddit.com/r/3d6/comments/rrfq9k/planar_binding_summoning/)
- [FlutterNinjas 2024 に参加してきました🥷✨](https://zenn.dev/kuno/articles/33f74a4293030f)
- [The Binding by Bridget Collins](https://www.goodreads.com/en/book/show/39964740-the-binding)
- [IK Products](https://www.iksprayers.com/en/products.html)
- [Mick Priest - Sporting Director at IK Start](https://uk.linkedin.com/in/mick-priest-56800310)
- [Layers Bakery](https://www.layersbakery.com.au/)
- [Products](https://www.ikmultimedia.com/products/?srsltid=AU7gw4W5ZWZkr0ALX5idNf-TWjuMcxOkrXtVhfq1jfytV9fkXDhst-4B)
- [IK Partners invests in Domek Group - Press Releases](https://ikpartners.com/press-releases/ik-partners-invests-in-domek-group/)
- [Remapping layers in QGIS project to other folders?](https://gis.stackexchange.com/questions/268058/remapping-layers-in-qgis-project-to-other-folders)
- [Solos - Rive](https://rive.app/docs/editor/manipulating-shapes/solos)
- [Components](https://rive.app/)
- [The Effortless Way to Hit a High Draw Off the Tee](https://www.youtube.com/)
- [What is the official rule on stowing/drawing a weapon ...](https://www.reddit.com/)
- [How I draw](https://quentinblake.com/)
- [#DrawWithRob — Rob Biddulph](https://www.robbiddulph.com/)
- [Draw, NRL Scores, Results, 2026 Telstra Premiership | Sharks](https://www.sharks.com.au/)
- [Your True Education Partner! - TrueTec Systems](https://ed.truetec.in/)
- [Why Ed-tech Startups Don't Scale](https://giansegato.com/)
- [WhyEd - Top-tier Producer - Italy](https://soundbetter.com/)
- [#EDOL European Day of Languages event for primary and our ...](https://www.facebook.com/)
- [Play Waiting for next Friday by RAGEWINGS ...](https://www.amazon.com/)
- [Why Education Startups Do Not Succeed - Avichal Garg](https://avichal.com/)
- [Метод IPrintCoreHelperUni::WhyConstrained (prcomoem.h)](https://learn.microsoft.com/)
- [Make up your own innovative competition](https://www.newschoolers.com/)
- [Build the next generation of education.](https://www.edtechaccess.org/)
- [You're Still The Best Dad In The Whole Whyed World!!! And ...](https://www.instagram.com/)
- [Education Tech & Admissions](https://www.extraaedge.com/)
- [10 EdTech Startup Ideas for Education Entrepreneurs in 2025](https://easternpeak.com/)
- [Scott Wyckoff's Post](https://www.linkedin.com/)
- [Does more education lead to better startup funding ...](https://www.tandfonline.com/)
- [Sensa - Mental Coach - App Store](https://apps.apple.com/)
- [THE DEVELOPMENT OF LANGUAGE IN THE DEAF CHILD](https://www.jstor.org/)
- [whyed labs llp - ACW-0726](https://www.indiafilings.com/)
- [Rive AI Avatar Tutorial](https://www.youtube.com/watch?v=3MXQPXCiJu8)
- [Adding Terrain Detail Meshes - Terrain Shaders - Episode 12](https://www.youtube.com/watch?v=cDs0vgtGjeA)
- [The Best Home Coffee Brewing Machine](https://www.youtube.com/watch?v=t8eYs2vxT-8)
- [Must-know Rive Technique: Controlling the Joystick with ...](https://www.youtube.com/watch?v=6Sco4nWuVBM)
- [Meshes of the Afternoon (1943) - Maya Deren (Original Music by ...](https://www.youtube.com/watch?v=JoETYvwI7I0)
- [Let's animate a bell icon with Rive](https://www.youtube.com/watch?v=TSECl4Hi0VM)
- [Remesh 3D Model to Quads Tutorial - Instant Meshes - YouTube](https://www.youtube.com/watch?v=9s7woWfZ84U)
- [The Best Bean To Cup](https://www.youtube.com/watch?v=iZEM1cC86t8&vl=en-GB)
- [How to use Rive Files in UNITY 👾](https://www.youtube.com/watch?v=FrzJYkSr5kM)
- [Unreal Fest Chicago 2026 - Introducing Mesh Terrain - YouTube](https://www.youtube.com/watch?v=QJwTTmNez3k)
- [UE5: Combining Imported Meshes - YouTube](https://www.youtube.com/shorts/DV9YDuqaxno)
- [The Swiss Watch Of Lever Espresso Machines](https://www.youtube.com/watch?v=aHz2rU_xK3g)
- [Spline Meshes - Unreal Engine 4 Tutorial - YouTube](https://www.youtube.com/watch?v=eKIiWa19EMI)
- [This Machine will Change my Life - Full Build](https://www.youtube.com/watch?v=2LrBaOmRzn4)
- [Responsive Text in Rive: Scale Font Size with Range Map](https://www.youtube.com/watch?v=eL_L23OWHs0)
- [Instant meshes - Free retopology solution - YouTube](https://www.youtube.com/watch?v=ISgdREmFO7w)
- [Rive 101 - Any State](https://www.youtube.com/watch?v=P6Z3oeAJWqY)
- [Meshes in 5 minutes - YouTube](https://www.youtube.com/watch?v=wt6ixobELxQ)
- [Dog Days Are Over (2010 Version) (Official Music Video)](https://www.youtube.com/watch?v=iWOyfLBYtuU)
- [Getting started with Rive and React](https://www.youtube.com/watch?v=5hvhOb9zLeg)
- [Repair Geometry and Import Meshes (OBJ, FBX, ...) - Blender Tutorial](https://www.youtube.com/watch?v=h-_GhIbGuh8)
- [Steam Machine Teardown - My Grandma is Confused...](https://www.youtube.com/watch?v=lIOTxSlkuBc)
- [First Look: Stateful Components in Rive](https://www.youtube.com/watch?v=unMfjqrKjNc)
- ["Modeling" with PrusaSlicer? Modifier meshes tutorial - YouTube](https://www.youtube.com/watch?v=6PVeh43Or-g)
- [Florence + The Machine (@florenceandthemachine)](https://www.facebook.com/florenceandthemachine/)
- [Machine Gun Kelly (@machinegunkellymusic)](https://www.facebook.com/machinegunkellymusic/)
- [(@theladymachine) • Instagram photos and videos](https://www.instagram.com/theladymachine/?hl=en)
- [Using Rive in Storyline - States | E-Learning Heroes](https://community.articulate.com/discussions/discuss/using-rive-in-storyline---states/1206877)
- [About us](https://www.rive-investment.com/en/about-us/)
- [r/MachineLearning](https://www.reddit.com/r/MachineLearning/)
- [Constraints Overview - Rive](https://rive.app/docs/editor/constraints/constraints-overview)
- [Transform Constraint - Rive](https://rive.app/docs/editor/constraints/transform-constraint)
- [Data Binding Overview - Rive](https://rive.app/docs/editor/data-binding/overview)
- [Follow Path Constraint - Rive](https://rive.app/docs/editor/constraints/follow-path-constraint)
- [Constraints<!-- --> by <!-- -->TeamRive<!-- --> - made with Rive](https://rive.app/community/files/28081-53040-constraints/)
- [Inspector - Rive](https://rive.app/docs/editor/interface-overview/inspector)
- [[Experiment] Layout + Translation Constraint<!-- --> by <!-- -->jhuisang<!-- --> - made with Rive](https://rive.app/community/files/17205-32277-experiment-layout-translation-constraint/)
- [Keyboard Shortcuts - Rive](https://rive.app/docs/editor/keyboard-shortcuts)
- [Migration Guide - Rive](https://rive.app/docs/editor/data-binding/migration-guide)
- [Scroll Constraints - Rive](https://rive.app/docs/editor/constraints/scroll-constraint)
- [Toolbar - Rive](https://rive.app/docs/editor/interface-overview/toolbar)
- [Constraint Experimentation<!-- --> by <!-- -->ShigeoPP<!-- --> - made with Rive](https://www.rive.app/marketplace/17464-32748-constraint-experimentation/)
- [6 Reasons Why You Should Buy A Custom Mascot Costume](https://olympusmascots.com/blog/6-reasons-to-buy-a-custom-mascot-costume/)
- [Faiza and Noah have been learning with MyEdSpace since ...](https://www.facebook.com/MyEdSpace/videos/faiza-and-noah-have-been-learning-with-myedspace-since-september-listen-to-whyed/2110213929824371/)
- [you crazy girl, whyed you go and leave me here!!!!!!!! safe flight ...](https://www.facebook.com/groups/78030086503/posts/10150516003116504/)
- [My loosing dreams (Prod.FIFexclamation & Rekoj) [BASS BOOSTED]](https://www.youtube.com/watch?v=0xs88rTPOog)
- [Whyed](https://open.spotify.com/)
- [Whyed Radio | Spotify Playlist](https://open.spotify.com/playlist/37i9dQZF1E4qemBzTo1FNY)
- [WhyEd - Top-tier Producer - Italy - SoundBetter](https://soundbetter.com/profiles/650221-whyed)
- [Play Waiting for next Friday by RAGEWINGS feat. Whyed on ...](https://www.amazon.com/Waiting-next-Friday-RAGEWINGS/dp/B0F8F334RL)
- [(@whyed) • Instagram photos and videos](https://www.instagram.com/whyed/)
- [WhyEd](https://soundcloud.com/)
- [WHYED Scrabble® Word Finder](https://scrabble.merriam.com/finder/whyed)
- [WHYED Scrabble® Word Finder](https://scrabble.merriam.com/)
- [Mascot | Sports and Leisure | Research Starters - EBSCO](https://www.ebsco.com/research-starters/sports-and-leisure/mascot)
- [Details of WHYED LABS LLP](https://www.planetexim.net/)
- [The Difference Between FIFA World Cup Mascots and Team Mascots](https://mascothalloffame.com/news/the-difference-between-fifa-world-cup-mascots-and-team-mascots/)
- [Whyed Labs Llp - Company, Directors, Charges and Compliance ...](https://www.filesure.in/)
- [Whyed Labs Llp - Company, Directors, Charges and Compliance ...](https://www.filesure.in/company/whyed-labs-llp/ACW-0726)
- [[PDF] Why Education Is Important In Our Life - Leon Cycle](https://mcstaging.leoncycle.fr/jwelcomev/rexpandl/xcontainz/why_education_is-important-in__our__life)
- [Whyed | Chartmetric](https://app.chartmetric.com/artist/1788349)
- [Why Tufts Has the Best Mascot · Jumbo Talk | Tufts Admissions](https://admissions.tufts.edu/blogs/jumbo-talk/post/why-tufts-has-the-best-mascot/)
- [WhyCremisi/PHILOSOPHY.md at master](https://github.com/)
- [Whyed - Shazam](https://www.shazam.com/artist/whyed/1423941437)
- [What is the Purpose of a University Mascot?](https://internationalmascot.com/general/what-is-the-purpose-of-a-university-mascot/)
- [Why are we the Spiders? - University of Richmond](https://www.richmond.edu/about/spiders.html)
- [Clipper Phone Holder Clip](https://www.gqproducts.com/)
- [#knowledge #learning #love #atddetroit | Scott Wyckoff - LinkedIn](https://www.linkedin.com/posts/scottwyckoff_knowledge-learning-love-activity-7293368921347215361-klR8)
- [Why Do Brands Need a Mascot?](https://marketinq.az/en/xeber/why-do-brands-need-a-mascot)
- [Philosophy cosmetica ed ispirazione dagli Stati Uniti | MLife](https://www.marionnaud.it/)
- [philosophy.md](https://philosophy.md/)
- [Why Philosophy? : Malpas, Jeffery Edward, Bubbio, Paolo ...](https://www.amazon.it/)
- [Philosophy - GitHub Gist](https://gist.github.com/stormwild/[CHIAVE RIMOSSA])
- [Philosophy](https://histomer.com/)
- [What is philosophy? - GitHub](https://github.com/reuixiy/philosophy)
- [philosophy-of-physics · GitHub Topics](https://github.com/topics/philosophy-of-physics)
- [philosophy · GitHub Topics](https://github.com/topics/philosophy?l=css&o=asc&s=updated)
- [Nesvilab/philosopher: PeptideProphet, PTMProphet, ProteinProphet ...](https://github.com/Nesvilab/philosopher)
- [philosophy · GitHub Topics](https://github.com/topics/philosophy?l=astro&o=desc&s=forks)
- [Why Philosophy? - Libro - Gruyter, Walter de GmbH](https://www.libreriauniversitaria.it/)
- [Philosophy | Anna H Chacon, MD FAAD](https://shopmy.us/)
- [Philosophy - mybooker shop](https://www.mybookershop.it/)
- [La Filosofia M&D Pharmacy](https://medpharmacy.it/)
- [Why Philosophy?](https://unifind.unito.it/)
- [The philosophy of Git - by Amir Ebrahimi Fard - Medium](https://medium.com/data-management-for-researchers/the-philosophy-of-git-8e00f3ab61ef)
- [git philosophy — graham lopez documentation](https://grahamlopez.org/git/git_philosophy.html)
- [Philo-dev by OpenGreekAndLatin](https://opengreekandlatin.github.io/philo-dev/)
- [Yufei Yang (@rainbow.illustrator)](https://www.instagram.com/rainbow.illustrator/)
- [Artist & Illustrator (@os.illustration) - Ollie Smither](https://www.instagram.com/os.illustration/?hl=en)
- [Cosmo Danchin-Hamard 🎱 (@cosmoillustrator)](https://www.instagram.com/cosmoillustrator/?hl=en)
- [Laura K Sayers, Illustrator (@lauraksayers)](https://www.instagram.com/lauraksayers/?hl=en)
- [How to Change Shortcut Keys in Illustrator](https://www.youtube.com/watch?v=P9ocOuYbA-U)
- [How to Cut a Shape in Illustrator](https://www.youtube.com/watch?v=1_0bamCJPGE)
- [How to Vectorize Images in Illustrator](https://www.youtube.com/watch?v=2xGJf8tf4oM)
- [r/Illustration](https://www.reddit.com/r/Illustration/)
- [Jane Porter, illustrator](https://janeporter.co.uk/)
- [IK Constraint - Rive](https://rive.app/docs/editor/constraints/ik-constraint)
- [Joysticks - Rive](https://rive.app/docs/editor/manipulating-shapes/joysticks)
- [Manipulating Shapes Overview - Rive](https://rive.app/docs/editor/manipulating-shapes/manipulating-shapes)
- [Meshes - Rive](https://rive.app/docs/editor/manipulating-shapes/meshes)
- [AI Agent - Rive](https://rive.app/docs/editor/ai-agent/ai-agent)
- [Getting Started - Rive](https://rive.app/docs/scripting/getting-started)
- [Transform Spaces - Rive](https://rive.app/docs/editor/fundamentals/transform-spaces)
- [Rive Runtime Demos & Starters](https://rive.app/docs/runtimes/demos)
- [Groups - Rive](https://rive.app/docs/editor/fundamentals/groups)
- [Best Practices - Rive](https://rive.app/docs/getting-started/best-practices)
- [Feature Support - Rive](https://rive.app/docs/feature-support)
- [Freeze and Origin - Rive](https://rive.app/docs/editor/fundamentals/freeze-and-origin)
- [Hierarchy - Rive](https://rive.app/docs/editor/interface-overview/hierarchy)