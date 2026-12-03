# Rick Portal Mod

Port su **Fabric / Minecraft 1.21.1** del *Portal Gun Add-On 1.0.1* per Minecraft Bedrock (autore originale: **JhonFX**).

> La versione parallela per Minecraft 26.2 sta in `../RickPortalMod-26.2/`.

---

## Stato attuale

Versione **0.5.2**. Il mod si avvia, non va in crash e le meccaniche rispondono: si
sparano portali, si attraversano, si costruiscono gli oggetti. La resa visiva è in
lavorazione — i modelli si disegnano interi, la posa in mano viene ora dai dati
dell'addon invece che da tarature.

### Cosa funziona

| | |
|---|---|
| **Meccaniche** | 36 item, 11 blocchi, 17 ricette, 24 particelle, 5 modalità di collegamento, teletrasporto fra dimensioni |
| **Modelli** | comprese le `poly_mesh`, che GeckoLib legge e scarta e che su Prime sono 208 facce su 382 |
| **Posa in mano** | rotazione e posizione entrambe ricavate dalle animazioni di presa dell'addon |
| **Interfaccia** | menu principale sulle coordinate dei `menu_form.json` originali |

### Cosa resta aperto

| | |
|---|---|
| **Posa in mano** | vicina ma non ancora giusta su tutte le varianti; regolabile in gioco con `/pgmodel` |
| **Otto schermate** | ricostruite ma non ancora fedeli al riferimento |
| **Taglie** | le armi hanno misure diverse fra loro, come nell'addon: da decidere se pareggiarle |
| **Non portati** | il distillatore di fase e il banco di sintesi: geometria convertita, blocco no |
| **Divergenza nota** | le 4 distillazioni sono ricette da banco, non da alambicco: quello di Java accetta solo pozioni vere |

### Come si è arrivati qui

Il porting non è una traduzione riga per riga: Bedrock e Java differiscono in punti
che si scoprono solo misurando. I casi che hanno richiesto più lavoro:

- **`poly_mesh`** — GeckoLib le legge e le butta. Su questi modelli sono la maggior
  parte della geometria, quindi senza un renderer dedicato le armi appaiono smontate.
- **Normali degenerate** — ogni mesh dell'addon ne dichiara una sola, perché Bedrock
  quel campo lo ignora e se le calcola. Vanno ricalcolate per faccia.
- **`part_visibility`** — Prime base ne nasconde 36 su 39: disegnarle tutte produceva
  un ammasso di pezzi sovrapposti.
- **Emissività nel canale alpha** — in Bedrock alpha parziale significa "luminoso",
  in Java significa "trasparente", e sotto il 10% il pixel viene scartato.
- **Posa in mano** — le rotazioni vivono nello spazio del modello e vanno riprodotte
  come animazione; le posizioni vanno nel `display`, dove annullano il sollevamento
  che l'animazione applica. Separarle era necessario, e non è deducibile dai file.

## Requisiti

Nessuna installazione manuale: Gradle si procura da solo il **JDK 21** tramite il
foojay resolver (è già in cache in `~/.gradle/jdks`).

```bash
./gradlew build          # compila e produce build/libs/
./gradlew runClient      # avvia Minecraft con il mod
```

## Versioni

Tutte verificate sui repository ufficiali il **2026-08-22**.

| Componente | Versione | Note |
|---|---|---|
| Minecraft | 1.21.1 | richiede Java 21 |
| Fabric Loom | 1.17-SNAPSHOT | richiesto da GeckoLib 4.9 |
| Fabric Loader | 0.19.3 | |
| Fabric API | 0.116.15+1.21.1 | qualunque build 1.21.1 dalla 0.116.8 in su va bene: verificato compilando ed eseguendo |
| GeckoLib | 4.9.2 | legge nativamente i modelli Bedrock |
| Mappature | Mojang ufficiali + Parchment | Yarn si ferma a 1.21.11 |
| Gradle | 9.5.1 | richiesto da Loom 1.17 |

### Nota sulla catena di build

Le versioni sono legate fra loro: GeckoLib 4.9 è compilata con Loom 1.17, che a sua
volta richiede Gradle ≥ 9.5. Scendere su uno qualunque dei tre rompe gli altri due.

La combinazione precedente — Loom 1.13.6, Gradle 8.14, GeckoLib 4.8.4 — funzionava,
ma resta indietro rispetto alla GeckoLib che il mod dichiara.

## Struttura

```
bedrock_src/          addon Bedrock estratto — sorgente della conversione, non toccare
tools/
  convert_assets.py   pipeline asset Bedrock -> Fabric (rieseguibile)
src/main/java/        codice del mod
src/main/resources/
  assets/ram_pg/      generata dalla pipeline: non modificare a mano
```

### Pipeline asset

```bash
python3 tools/convert_assets.py            # converte
python3 tools/convert_assets.py --dry-run  # mostra cosa farebbe
python3 tools/check_assets.py              # verifica coerenza codice <-> risorse
```

`check_assets.py` controlla che ogni item e suono registrato nel codice Java abbia
modello, texture e chiave di lingua corrispondenti, e segnala le risorse non ancora
registrate. Esce con codice 1 se trova problemi. **Va rieseguito dopo ogni aggiunta
di item**: intercetta in un secondo quello che in gioco si vedrebbe come texture
mancante o nome non tradotto.

| Da | A | Esito |
|---|---|---|
| 141 texture PNG | `assets/ram_pg/textures/` | copia diretta |
| 13 suoni OGG + `sound_definitions.json` | `sounds/` + `sounds.json` | riscritto in formato Java |
| 26 modelli `.geo.json` | `assets/ram_pg/geo/` | **letti nativamente da GeckoLib** |
| `uv_anim` dei render controller | `*.png.mcmeta` | 3 texture animate del portale, 40 fotogrammi @ 10 fps |
| 10 animazioni `.animation.json` | `assets/ram_pg/animations/` | **idem** |
| 2 file `.lang` | `lang/en_us.json`, `pt_br.json` | 204 chiavi tradotte |
| 36 `*.item.json` | `models/item/*.json` | modelli generati da `item_texture.json` |
| `pack_icon.png` | `icon.png` | ritagliata e ridotta a 128×128 |

Non passano dalla pipeline:

- **48 `.texture_set.json`** e le **30 mappe PBR** che li accompagnano (`_mer`,
  `_height`): sono il sistema PBR/RTX di Bedrock, che Java vanilla non usa.
  Escluderle toglie 203 KB di peso morto dal jar.
- **Le ricette** — le genererà il datagen Java, così lo schema è sempre corretto per la versione in uso.

### Conversione delle chiavi di lingua

`item.ram_pg:beaker.name` → `item.ram_pg.beaker`, `tile.…` → `block.…`,
`ram_pg:portal_gun_group` → `itemGroup.ram_pg.portal_gun_group`.

I nomi Bedrock contengono righe extra separate da `\n` (trucco per il tooltip).
In Java il nome è una riga sola, quindi le righe successive diventano chiavi
`.desc0`, `.desc1`, … da renderizzare nel tooltip: **64 righe estratte**.

Bedrock permette inoltre a più item di **condividere un nome** tramite
`minecraft:display_name` — le 9 soluzioni lo fanno, tre livelli di riempimento per
un solo nome visibile. In Java il nome deriva dall'id, quindi la pipeline genera
gli **alias** corrispondenti (9 chiavi). Le chiavi che esistono solo lato Java
(es. il nome della scheda creativa) stanno in `EXTRA_LANG` dentro lo script:
**non vanno aggiunte a mano ai file generati**, verrebbero sovrascritte.

### Verifiche fatte sul passo 1

Controllato in modo sistematico prima di proseguire:

| Controllo | Esito |
|---|---|
| I 36 id registrati corrispondono a quelli Bedrock | ✅ nessuno mancante, in più o duplicato |
| Texture item quadrate e potenza di 2 | ✅ 36/36 (19 a 16×16, 17 a 32×32) |
| Ogni item ha modello, texture e nome | ✅ |
| Nessun item punta alla texture sbagliata o condivisa | ✅ |
| Modelli, animazioni e `.ogg` parsabili e validi | ✅ 26 modelli, 54 animazioni, 13 suoni |
| Categorie audio valide in Java | ✅ |
| Chiavi del behavior pack non perse | ✅ conteneva solo `pack.name`/`pack.description` |
| Codici colore validi in Java | ❌ **corretto**, vedi sotto |
| Mappe PBR inutilizzabili | ❌ **escluse**, vedi sopra |

**I due problemi trovati e risolti:**

1. **Codici colore solo-Bedrock.** `§u` (Amethyst, 60 occorrenze) e `§g` (Minecoin
   Gold, 2) non esistono in Java: sarebbero comparsi come testo letterale nei nomi
   degli item. La pipeline ora rimappa tutti i colori "materiale" Bedrock (`§g`–`§v`)
   sull'equivalente Java più vicino.
2. **Mappe PBR.** 30 texture `_mer`/`_height` venivano copiate senza poter mai
   essere usate.

**Un falso allarme, verificato e scartato:** 9 modelli dichiarano un `format_version`
che GeckoLib non elenca (1.16.0, 1.19.0, 1.21.20, 1.21.110). Sembrava un problema, ma
ispezionando il bytecode di GeckoLib 4.8.4 il campo risulta deserializzato e **mai
letto** — Gson restituisce `null` per i valori sconosciuti senza sollevare eccezioni,
e la scelta del formato UV dipende dalla struttura del JSON, non dalla versione.
Nessuno dei 9 usa funzionalità esotiche (`poly_mesh`, `texture_meshes`, `locators`).
I file restano intatti; `check_assets.py` lo segnala come nota, così se si aggiorna
GeckoLib la cosa va riverificata.

---

## Specifica funzionale da implementare

Ricavata leggendo tutti gli 11 script (4.556 righe) dell'addon originale.

### 5 Portal Gun

Standard, Prototype (verde), Prototype (blu), Evil Morty, Prime.
Ognuna ha: **base** + **tubo** → assemblaggio, una **versione scarica**, colore
di proiettile e portale, texture UI dedicate.

Assemblaggio: base in mano + tubo nell'offhand → click. Tubo carico → arma carica;
tubo vuoto → arma scarica. Le proprietà dinamiche si trasferiscono al nuovo item.

### Carica

100 unità, costo per sparo = `scala × 2`. A 0 l'arma si trasforma nella variante
scarica **mantenendo tutte le proprietà**. La Prototype blu (interspaziale) non può
sparare in modalità CUSTOM se la destinazione è in un'altra dimensione.

### 5 modalità di collegamento — il cuore del mod

| Modalità | Comportamento |
|---|---|
| `FIFO` | max 2 portali attivi, il più vecchio si chiude |
| `LIFO` | il più recente viene rimpiazzato |
| `Multi-Pair` | fino a 10 portali, accoppiati a due a due |
| `Root` | un portale radice a cui tutti gli altri si collegano (`childList`) |
| `CUSTOM` | teletrasporto a coordinate salvate, anche cross-dimensione |

`MAX_PORTALS = 10`. Superato il limite, tutti i portali vengono chiusi.

### Piazzamento

Il proiettile colpisce un blocco → il portale nasce sulla faccia colpita.
`orientation`: 0 = parete, 1 = soffitto, 2 = pavimento. `rotation`: 0–3, derivata
dallo yaw del giocatore per le facce orizzontali.

**Safe placement** (opzionale, default attivo): se la destinazione è dentro un blocco
cerca aria nel raggio di 10; in mancanza scansiona verso l'alto fino a +80 blocchi.
Avvisa il giocatore se c'è lava sotto.

### Teletrasporto

- Cooldown su scoreboard (`ram_pg:cooldownTime`), 20 tick base, 18 per i giocatori.
- Tag anti-rientro `ram_pg:teleported`, rimosso quando l'entità si allontana
  (1,5 blocchi, 3 se il portale è ingrandito).
- Regola d'ingresso: parete/soffitto proteggono sempre; il pavimento protegge solo
  se la destinazione è in un'altra dimensione.
- Durante l'animazione (8 tick): movimento e salto bloccati, camera fade del colore
  del portale, camera libera in ease 3s.
- In uscita da un portale a pavimento: impulso verso l'alto di 0,7 dopo 2 tick.
- I fulmini non si teletrasportano: ne viene generato uno nuovo a destinazione.
- Entità in sella escluse. Portali piccoli (scala 0,5): solo item, cuccioli, minecart,
  `lightweight`, pesci, TNT e giocatori.
- Acqua e lava attraversano il portale (`setblock` sul portale gemello).
- Il portale è ancorato: se deriva, viene riportato alla posizione salvata.

### Impostazioni (7 toggle + slider)

`autoClose`, `highPressure` (proiettile più veloce e piatto), `safePlacement`,
`fastLocationChange`, `tracker` (waypoint sull'arma a terra), `chargeBar` (HUD),
e **scala portale** 0,5 / 1 / 1,5 / 2.

### GUI — 13 form annidati

Menu principale → Località salvate (salva / elimina / cerca), Imposta coordinate,
Seleziona modalità, Impostazioni → Comportamento, Cronologia (30 voci), Reset,
Come si usa, **Terminale**.

Il terminale accetta 10 comandi testuali:
`gunconfig`|`gc`, `help`, `clear`, `coords`, `exit`, `reset`,
`save <nome>`, `showlocs`, `delloc <nome>`, `delloc -all`.

### Crafting

13 ricette da banco + 4 da alambicco:

```
Beaker --(ametista)--> Quantum Isotope R-426 --(phase matter)--> Interspatial
   --(occhio di ender)--> Interdimensional --(oro grezzo)--> Extradimensional
```

Blocchi Beaker con 3 livelli (`full` / `mid` / `low`): click con un tubo vuoto
riempie il tubo e abbassa il livello; a `low` esaurito il blocco torna Beaker vuoto.
Un tubo si può ricaricare solo se la carica è ≤ 20 e il colore corrisponde.

### Cosmetici

3 capelli Rick (C-137, Homesteader, Memory) ciclabili colpendo un blocco, camice, benda.

---

## Cosa non ha equivalente diretto in Java

Va scritto a mano, principalmente client-side:

- `InputPermissionCategory` — blocco di movimento e salto durante il teletrasporto.
- Il comando `camera` di Bedrock — fade colorato e camera libera in terza persona.
- `locatorBar` / `EntityWaypoint` — indicatore dell'arma caduta a terra.
- La charge bar via `setTitle` con font custom — va rifatta come overlay HUD.
- Le **81 texture JSON-UI** — i menu vanno ricostruiti come `Screen` Java
  (scelta confermata: screen custom fedeli all'originale).
- Le **25 particelle** `.particle.json` — vanno riscritte come `ParticleType`.
- Gli **attachables** (28) — in Java diventano modelli in mano renderizzati da GeckoLib.

## Contenuti morti nell'addon originale

Definiti ma **mai registrati né richiamati da alcuno script**. Non portati:

- `ram_pg:phase_distiller` — entità completa, con modello e 2 particelle.
- `geometry.ram_pg.synthesis_bench` — modello di blocco senza blocco corrispondente.

## Versionamento

Schema a due cifre (`x.y`), verificato: il parser di Fabric accetta versioni a due
componenti. **Versione attuale: 1.0.3.**

Ogni passo della roadmap fa avanzare la minor; la `1.0` arriva quando il mod è
completo e testato.

| Versione | Contenuto |
|---|---|
| 0.1 | scaffold, pipeline asset, registry item/suoni/scheda creativa |
| 0.2 | stato dell'arma su NBT, assemblaggio base + tubo |
| 0.3 | entità portale e rendering GeckoLib |
| 0.4 | proiettili, piazzamento, teletrasporto |
| 0.5 | le 5 modalità di collegamento |
| 0.6 | ricette e blocchi Beaker |
| 0.7 | schermate |
| 0.8 | HUD, cosmetici, modelli in mano |
| 0.9 | particelle |
| **1.0.3** | parità funzionale, correzioni del collaudo ← *siamo qui* |
| 1.0 | completo e testato |

Si cambia in un punto solo: `mod_version` in `gradle.properties`.

## Roadmap

Obiettivo: **parità funzionale con l'addon Bedrock**. Niente aggiunte, niente
reinterpretazioni — quelle si valutano dopo la 1.0.

### ✅ 0.1 — Fondamenta *(fatto)*
Progetto Gradle, pipeline asset, 36 item, 13 suoni, scheda creativa, verificatore.

### ✅ 0.2 — Stato dell'arma e assemblaggio *(fatto)*
- Classe `PortalGunItem` con lo stato su NBT: carica 0–100, modalità, id univoco,
  lista portali attivi, 30 località salvate, 30 di cronologia, località corrente
  e suo indice, ultimo utilizzatore, 7 impostazioni di comportamento.
- **Assemblaggio**: base in mano + tubo nell'offhand → click. Tubo carico produce
  l'arma carica, tubo vuoto quella scarica; il tubo viene consumato e lo stato
  trasferito. Suono `portal_gun_plug`.
- **Scarica**: a carica 0 l'arma si trasforma nella variante scarica *mantenendo
  tutto lo stato*.
- Cooldown item di 1 tick; blocco della rottura blocchi con l'arma in mano in creativa.
- Eventi coperti: `itemUse`, `playerBreakBlock`.

*Rischio: basso.* **Testabile**: assemblaggio, carica nel tooltip, trasformazione a 0.

### ✅ 0.3 — Entità portale e rendering *(fatto)*
- Entità portale nei 3 colori, con stato sincronizzato al client: `isLinked`,
  `orientation` (parete/soffitto/pavimento), `rotation` (0–3), `close`, `scale` (0,5–2).
- Renderer GeckoLib + le **10 animazioni** del portale (`open`, `close`, `close_up`,
  `close_down`, `pass`, `rotation`, `scale`, `up`, `down`, `default`) e il layer di glow.
- Hitbox custom 1,5×1,9 senza collisione; ancoraggio (il portale non deriva).
- Immune a effetti e fuoco; l'amo da pesca non lo aggancia.
- Eventi coperti: `effectAdd`, parte di `projectileHitEntity`.

*Rischio: medio* — è il primo uso serio di GeckoLib. **Testabile**: evocare un portale e vederlo animarsi.

### ✅ 0.4 — Proiettili e teletrasporto *(fatto)* ⚠️
- **6 proiettili** (3 colori × normale/alta pressione), balistica dell'originale
  (gravità 0,02 / 0,012, inerzia 1,0 / 1,1).
- Sparo: origine alla testa, direzione di sguardo, costo `scala × 2`.
- **Impatto su blocco** → calcolo piazzamento: faccia colpita → orientamento,
  yaw del giocatore → rotazione. Poi nascita del portale.
- **Impatto su entità** → veleno letale e lentezza (ampl. 5, 300 tick), particelle,
  suono `fluid_burn`.
- **Teletrasporto**: cooldown su scoreboard, tag anti-rientro con regole diverse per
  orientamento, raggio calcolato da scala e orientamento, esclusione delle entità in
  sella, filtro entità leggere sui portali piccoli, caso speciale fulmine, passaggio
  di acqua e lava, annullamento del danno da caduta vicino a un portale collegato.
- **Sequenza giocatore**: blocco di movimento e salto, 12 animazioni, fade colorato,
  camera libera in ease 3s, ritardo 8 tick, impulso verso l'alto in uscita dal pavimento.
- Eventi coperti: `projectileHitBlock`, `projectileHitEntity`, `entityHurt`.

*Rischio: **alto**.* È dove si concentrano i casi limite dell'originale.
**Testabile**: il ciclo completo — spari, si apre, ci passi.

**Rimandato dalla 0.4**, perché richiede pacchetti verso il client e conviene farlo
insieme al resto della grafica: gli 8 tick di animazione d'ingresso, il blocco di
movimento e salto, la dissolvenza colorata e la camera libera. Alla 0.4 il salto è
immediato. Sono già implementati invece: cooldown, anti-rientro, filtri entità,
spinta in uscita dal pavimento, danno da caduta annullato e animazione di passaggio.

Anche le modalità **Root** e **Custom** non sono qui: alla 0.4 ricadono su FIFO,
mentre FIFO, LIFO e Multi-Pair funzionano.

### ✅ 0.5 — Modalità Root e Custom *(fatto)*
- `FIFO`, `LIFO` e `Multi-Pair` sono già fatte alla 0.4. Restano `Root` (portale
  radice con lista figli) e `CUSTOM` (coordinate salvate, anche cross-dimensione).
- Limite di 10 portali; caricamento chunk a destinazione; **safe placement**
  (ricerca aria nel raggio 10, scansione verso l'alto fino a +80, avviso lava).
- Chiusura portale colpendolo con l'arma, con la logica radice/figli.
- `autoClose` dopo il passaggio.

*Rischio: medio-alto* — la contabilità radice/figli è la parte delicata.
**Testabile**: una modalità alla volta.

Sono inclusi anche i **comandi** `/portalgun`, che coprono le stesse funzioni del
terminale dell'addon (`save`, `list`, `delete`, `select`, `mode`, `charge`, `info`).
Servono a usare la modalità Custom prima che esista il menu, e alla 0.7 saranno il
motore che l'interfaccia richiama.

### ✅ 0.6 — Blocchi e crafting *(fatto)*
- Blocco **Beaker**, **isotopo quantico** e le **9 soluzioni** (3 tipi × pieno/medio/basso),
  orientabili. Sono 11 in tutto: nell'addon i loro item avevano il componente
  `minecraft:block_placer`, che in Java è un `BlockItem`.
- Modelli custom da `.geo.json` (beaker, travel_solution ×3).
- Interazione: click con tubo vuoto o quasi scarico → riempie il tubo e abbassa il
  livello; a livello basso il blocco torna Beaker vuoto. Controllo di compatibilità colore.
- **13 ricette da banco** convertite dalla pipeline, **4 da alambicco** registrate da
  codice: in Java il brewing non è data-driven.
- Evento coperto: `playerInteractWithBlock`.

*Rischio: medio* — l'alambicco in Java richiede la registrazione di ricette di brewing custom.
**Testabile**: la progressione completa, dal vetro al tubo carico.

I modelli dei blocchi **non** sono convertiti: li disegna un renderer GeckoLib a
partire dai `.geo.json` originali. La conversione in modelli Java era possibile ma
richiedeva di cuocere nella geometria le rotazioni di -90°, e un errore di
specchiatura lì sarebbe verificabile solo a occhio.

### ✅ 0.7 — Interfaccia *(fatto)*
- **13 schermate** ricostruite come `Screen` Java con le 81 texture UI originali:
  menu principale, località salvate (salva/elimina/cerca), imposta coordinate,
  selezione modalità, impostazioni, comportamento (7 toggle + slider scala),
  cronologia, reset, come si usa, **terminale con i 10 comandi**.
- Rete client↔server: ogni modifica di stato deve passare dal server.

*Rischio: basso ma è la parte più lunga.* **Testabile**: tutto.

Le schermate sono 8 e coprono tutte le funzioni dell'originale. La rete è fatta di
due soli messaggi: uno porta una riga di comando, l'altro le impostazioni di
comportamento. I pulsanti del menu, il terminale e i comandi `/portalgun` finiscono
quindi tutti nello stesso motore lato server (`GunActions`), senza duplicazioni.

## Guasti trovati al primo collaudo (1.0.1 e 1.0.2)

Nessuna riga di codice era mai stata eseguita fino al primo avvio reale. Sono emersi
tre difetti, tutti invisibili staticamente e tutti ora coperti dal verificatore.

### 1.0.1 — texture nella cartella sbagliata

L'atlante dei blocchi di Minecraft raccoglie le texture solo da `block/` e `item/`,
al **singolare**. La pipeline aveva conservato i nomi Bedrock (`blocks/`, `items/`),
quindi 94 modelli non trovavano nulla. Corretto anche un percorso scritto a mano in
`BeakerModel`, e aggiunta la risoluzione via `terrain_texture.json`, che Bedrock usa
per indirizzare le texture dei blocchi per nome logico.

### 1.0.2 — mesh poligonali illeggibili *(era il blocco all'avvio)*

Sei modelli usano `poly_mesh`. GeckoLib dichiara `positions`, `normals` e `uvs` come
array **piatti** di numeri; Bedrock li scrive **annidati** come vettori. Gson prova a
leggere `[-0.48, 8.83, 0.26]` come singolo numero e solleva
`Array must have size 1, but has size 3`.

L'eccezione avviene dentro il caricamento risorse, dentro una `CompletableFuture`:
la conseguenza non è un modello sbagliato, è **il client che resta bloccato sulla
schermata di caricamento senza mostrare alcun errore**. Minecraft reagisce anche
disattivando i resource pack del giocatore, che è un sintomo fuorviante: sembra un
problema dell'installazione.

La pipeline ora appiattisce quegli array. Verificato eseguendo il parser di GeckoLib
su tutti e 26 i modelli: 26 su 26.

### Il `format_version` non era innocuo

Alla 0.6 avevo concluso, sbagliando, che GeckoLib non leggesse il campo
`format_version`. La verifica era una ricerca binaria sui `.class` fatta mentre `grep`
era rotto nell'ambiente: zero risultati letti come "nessun riferimento". GeckoLib lo
controlla e avvisa che i modelli potrebbero non apparire come previsto. Resta da
sistemare.

### 1.0.3 — ricetta rifiutata e crash alla creazione del mondo

**Chiave inutilizzata.** La ricetta Bedrock della base Prototype definisce il simbolo
`i` senza usarlo nel pattern. Bedrock lo tollera, Java rifiuta l'intera ricetta. La
pipeline ora scarta i simboli non usati.

**L'alambicco non può funzionare come in Bedrock.** In Minecraft Java 1.21.1 sia
`addContainer` sia `registerItemRecipe` chiamano `expectPotion`, che richiede
`item instanceof PotionItem`. I beaker sono `BlockItem` perché si piazzano, e un item
non può essere entrambe le cose: registrarli faceva **crashare la creazione del mondo**.

Non è un limite aggirabile senza un mixin nella logica dell'alambicco. Le 4
distillazioni sono quindi diventate **ricette da banco a due ingredienti**, con la
stessa catena e gli stessi reagenti:

```
Beaker + ametista            -> Isotopo Quantico
Isotopo + materia di fase    -> Interspaziale
Interspaziale + occhio ender -> Interdimensionale
Interdimensionale + oro grezzo -> Extradimensionale
```

È l'unica **divergenza funzionale** dall'addon originale: si distilla al banco da
lavoro invece che all'alambicco.

## Da rivedere dopo la 1.0

Pierpaolo ha scelto le **schermate custom fedeli** come obiettivo, ma per non
allungare la 0.7 queste partono con widget vanilla su un pannello scuro. Le 81
texture UI originali sono già nel jar, pronte da usare.

| Schermata | Stato |
|---|---|
| Menu principale | 🟡 avatar e barra di carica originali, resto vanilla |
| Selezione modalità | 🔴 vanilla — esistono le 4 icone originali dei modi |
| Località salvate | 🔴 vanilla — esistono le icone per dimensione |
| Imposta coordinate | 🔴 vanilla |
| Impostazioni | 🔴 vanilla — esistono le icone dei pulsanti |
| Comportamento | 🔴 vanilla |
| Cronologia | 🔴 vanilla |
| Terminale | 🟡 estetica da terminale, ma non le texture originali |
| Come si usa | 🔴 vanilla |

Mancano ancora, rispetto all'addon: la ricerca fra le località e i filtri.

**Altre due cose per la stessa passata:**

- Le **icone delle armi nell'inventario** sono diventate tridimensionali. Bedrock
  mostrava l'icona piatta nell'inventario e il modello solo in mano, ma GeckoLib non
  distingue i contesti: `isPerspectiveAware` è a false e il renderer disegna lo stesso
  modello ovunque. Per separarli servirebbe sovrascrivere `renderByItem`.
- Gli **8 tick di animazione** del teletrasporto, con blocco dei comandi, dissolvenza
  colorata e camera libera, rimandati dalla 0.4: ora che la rete esiste sono fattibili.
- L'**interpolazione del colore** delle particelle lungo la loro vita.
- Il **`format_version`** dei modelli, che GeckoLib segnala come non supportato.
- L'**alambicco**: riportare la distillazione dove stava, con un mixin o con un
  blocco distillatore dedicato.

### ✅ 0.8 — Rifiniture *(fatto, tranne le particelle)*
- **Charge bar** nell'HUD (su Bedrock era un titolo con font custom → qui overlay).
- Le **25 particelle**.
- **Cosmetici**: 3 capelli che si scambiano colpendo un blocco, camice, benda.
- **Modelli in mano** delle armi (i 28 attachable) con le loro 6 animazioni.
- Waypoint sull'arma caduta a terra (`locatorBar` non esiste in Java: da rifare o da togliere).
- Eventi coperti: `entityHitBlock`, `entityItemDrop`, `playerHotbarSelectedSlotChange`,
  `playerInventoryItemChange`.

*Rischio: basso.* **Testabile**: estetica.

Fatti: charge bar nell'HUD con le texture originali, cosmetici indossabili con il
ciclo dei capelli, modelli tridimensionali delle armi in mano.

Il waypoint sull'arma caduta (`locatorBar`) non ha equivalente in Java: va deciso
se reimplementarlo o toglierlo.

### ✅ 0.9 — Particelle *(fatto)*

**24 particelle convertite, 111 sprite ritagliati.** È il punto in cui i due giochi
divergono di più: Bedrock anima scorrendo le UV su un'unica striscia, Java vuole ogni
fotogramma come file separato. La pipeline taglia le strisce usando la geometria
dichiarata dal flipbook (`base_UV`, `size_UV`, `step_UV`), non un formato assunto —
diverse particelle dichiarano più fotogrammi di quanti l'immagine ne contenga.

Colore e durata finiscono in `particles_meta.json`, che il provider Java legge: una
sola classe di particella copre tutte e 24.

Una particella dell'addon non è convertibile, `distiller_break`: la sua texture
appartiene al `phase_distiller`, uno dei due contenuti morti del pack.

**Resta un'approssimazione**: Bedrock interpola il colore lungo la vita della
particella, qui la tinta è fissa. Si prende la più luminosa del gradiente, perché
diversi gradienti partono dal nero per fare una dissolvenza in entrata e prendere
la prima renderebbe la particella invisibile.

### ✅ 1.0 — Parità funzionale

Tutto quello che l'addon faceva è implementato. Prima di stampare la versione è stato
fatto un **audit del codice**, perché nessuna riga era mai stata eseguita: sono emersi
cinque errori, tutti corretti.

| # | Errore | Conseguenza |
|---|---|---|
| 1 | `PortalBreaker` controllava il lato prima dell'oggetto in mano | sul client ogni colpo verso un portale veniva consumato, anche a mani nude |
| 2 | L'id delle località usava `hashCode()`, e `ResourceKey` non lo ridefinisce | l'identità cambia a ogni riavvio: i gruppi Custom non si sarebbero più riconosciuti |
| 3 | Eliminare una località passava da `reset()` | azzerava anche modalità, cronologia e portali attivi, che restavano aperti e non più chiudibili |
| 4 | `PortalGunCommand` duplicava la logica invece di usare `GunActions` | comandi e menu potevano divergere, e il bug 3 era presente in due copie |
| 5 | Lo sparo leggeva la mano principale invece dell'arma usata | con l'arma nella mano secondaria sparava del colore sbagliato |

Il quarto era anche un'affermazione sbagliata fatta alla 0.7: le tre interfacce
*non* condividevano il motore. Ora lo condividono davvero, e il comando è passato
da 204 righe a 97.

**Quello che resta è il collaudo in gioco**, che è la parte che non si può fare
staticamente. Le voci qui sotto sono migliorie note, non difetti bloccanti.

---

**Stima: 10–14 sessioni.** Ma già alla **0.5** il mod è pienamente giocabile —
spari, si aprono portali, ci passi attraverso, in tutte le modalità. Sono 5–8
sessioni. Le 0.6–0.8 completano la parità.

### Cose senza equivalente in Java, da decidere quando ci arriviamo

| Elemento Bedrock | Situazione |
|---|---|
| `InputPermissionCategory` | blocco movimento/salto: fattibile lato server |
| comando `camera` (fade + libera) | va rifatto client-side |
| `locatorBar` / `EntityWaypoint` | nessun equivalente: da reimplementare o togliere |
| charge bar via `setTitle` + font | diventa un overlay HUD |
| JSON-UI | diventano `Screen` Java (81 texture riusabili) |
| attachable | diventano modelli in mano GeckoLib |
| `.particle.json` | diventano `ParticleType` |
| texture PBR (`_mer`) | escluse: Java vanilla non le usa |

## Licenza

L'addon originale è di **JhonFX** e non include un file di licenza.
Per uso personale non ci sono problemi; **prima di distribuire** questo port
conviene chiedergli il permesso, soprattutto per texture, modelli e suoni,
che sono ripresi tali e quali.
