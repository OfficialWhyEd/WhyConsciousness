---
name: portalgun-conversione-bedrock-java
description: "LEGGERE PRIMA DI TOCCARE MOD MINECRAFT - come si porta un add-on Bedrock su Java con GeckoLib, e le cinque trappole che fanno perdere giorni"
metadata: 
  node_type: memory
  type: project
  originSessionId: 5ad082d6-6008-4f48-99f6-8130677b5d92
  modified: 2026-08-23T05:25:00.000Z
---

Progetto **Portal Gun** (`E:\Dev\PortalGun`), avviato il 22/08/2026: le quattro
portal gun di Rick and Morty dall'add-on Bedrock di JhonFX (CurseForge, uscito
il 16/08/2026) portate su Minecraft Java 1.21.1, Fabric + GeckoLib 4.9.2.

Stato e prossimi passi stanno sempre aggiornati in `E:\Dev\PortalGun\DOVE-SIAMO.md`.

## Non siamo soli su questo

**Pieer** ha una repo privata, `Pieerpa/rick-portal-mod`, molto piu' avanti:
79 file java contro i nostri 10, con portali, teletrasporto fra dimensioni,
GUI e comandi gia' fatti. Whyed gli ha passato la nostra cartella, quindi i
nostri modelli sono gia' dentro la loro repo. Clone locale in
`E:\Dev\rick-portal-mod`.

**Il loro limite, scritto da loro**: "chi lavora al mod non ha modo di vedere
lo schermo". 35 commit di correzioni mai verificate. Il nostro valore e'
esattamente li': noi vediamo, e abbiamo gli strumenti per farlo.

Loro chiedono un referto (`handoff-raccolta-dati-modelli.md` nella loro repo):
esito di `/pgmodel diagnosi` per le 4 armi, log, immagini, risposte a 4 domande.

## Le cinque trappole, tutte verificate nel bytecode

1. **GeckoLib NON disegna i `poly_mesh`.** Li deserializza e li butta:
   `BakedModelFactory` parte sempre da un `Cube`. Sulla Prime sono 208 facce
   contro 198 di cubi, quindi senza un renderer proprio l'arma e' monca.
2. **Un `poly_mesh` dentro il .geo.json puo' impedire l'avvio del gioco.** Su
   evil_morty_portal_gun_discharged il parser va in eccezione
   (`Array must have size 1, but has size 3`), l'errore risale al caricamento
   delle risorse e Minecraft resta con la schermata bianca. Soluzione: staccare
   i poly_mesh in file a parte e disegnarli noi.
3. **Le posizioni girano in due formati**: annidato `[[x,y,z]]` (l'add-on) e
   piatto `[x,y,z,x,y,z]` (quello che GeckoLib vuole, `PolyMesh.positions` e'
   un `double[]`). Leggerne uno solo fa sparire le mesh in silenzio.
4. **I modelli Bedrock non stanno attorno alla loro origine**: i vertici della
   Standard sono a 19 pixel di altezza, quelli della Prototype a 23, mentre un
   item di Java vive nello spazio 0-16. Va centrato nel renderer; se no ogni
   numero messo nel model json e' una pezza sopra uno sfasamento di piu' di un
   blocco. E' questo che ha fatto impazzire tutti e due i progetti.
5. **Le animazioni di presa dell'add-on non si usano su Java.** Non sono
   animazioni: sono pose fisse a un fotogramma, fatte per Bedrock dove l'arma
   sta agganciata al braccio. Su Java spostano l'arma una seconda volta, e di
   quantita' diverse fra prima e terza persona.

Piu' due cose utili:

- **Il `format_version` conta solo per un avviso** (`GeckoLibCache` riga 98):
  la lettura del modello e' identica per tutte le versioni, quindi
  normalizzarlo a `1.12.0` e' sicuro.
- **In Bedrock la trasparenza parziale di un pixel vuol dire "questo brilla"**
  (materiale `entity_emissive_alpha`), non "e' semitrasparente". Su Java si
  traduce in una texture `_glowmask` accanto a quella normale, che
  `AutoGlowingGeoLayer` disegna a piena luce.
- **L'offset fra la mano di Bedrock e quella di Java e' fisso e documentato**
  (wiki.nightbreak.io): prima persona rotazione [-60, 123, 170] posizione
  [-8, 7.5, -5] px; terza persona rotazione [90, 0, 0] posizione [0, 6, -10] px.

## Gli strumenti, che sono la cosa che ci distingue

In `E:\Dev\PortalGun\tools\`, tutti in Node, tutti generano HTML che si apre in
Chrome senza server (dati e texture in base64 dentro la pagina):

- `anteprima-3d.cjs` disegna un modello con le texture, senza aprire il gioco
- `prova-in-mano.cjs` lo stesso, ma col braccio del giocatore accanto
- `provino-pose.cjs` sei pose a confronto in una griglia
- `calcola-posa.cjs` misura ingombro e centro sui vertici veri, mesh comprese
- `genera-glowmask.ps1` ricava le maschere di bagliore dalle texture

E per pilotare il gioco: `C:/Users/[utente]\digita-in-minecraft.ps1` scrive comandi
dentro Minecraft. Usa **SendInput**, non SendKeys: GLFW legge l'input di
sistema e i messaggi alla finestra li ignora.

## La sesta trappola: nascondere un osso in Java nasconde tutto il ramo

`GeoBone.setHidden(boolean)` chiama anche `setChildrenHidden` con lo stesso
valore (bytecode GeckoLib 4.9.2), e `renderChildBones` esce subito se
`isHidingChildren`. In Bedrock `part_visibility` vale solo per l'osso nominato.

E' per questo che la **scocca Prime non si vedeva affatto**: nel suo elenco di 36
ossa nascoste c'e' `root`, che non ha cubi propri (in Bedrock e' innocuo) ma e'
il padre delle uniche tre che dovevano restare: `plug`, `emitter`, `base`.
Correzione: `bone.setChildrenHidden(false)` dopo `setHidden`.

## Come si tara la posa senza riavviare (23/08/2026)

`HandPoses` ora rilegge `run/config/rick_portal_mod_pose.json` quando cambia: si
scrivono i numeri da fuori e il gioco si aggiorna entro mezzo secondo. Gli
strumenti stanno sia in `E:\Dev\PortalGun\tools\` sia nella repo di Pieer:
`tara-posa.cjs` (3 secondi a giro), `foto-in-mano.cjs`, `scatta-schermo.ps1`.

**Non usare la chat per pilotare il gioco.** Minecraft apre il menu di pausa
appena la finestra perde il fuoco, quindi i comandi mandati da fuori finiscono
dentro un menu; un clic per rimediare ha premuto un pulsante e chiuso il client.

Due trappole che costano mezz'ora:

- **Git Bash traduce gli argomenti che iniziano con `/`** in percorsi Windows
  (`/time set day` diventava `C:/Program Files/Git/time set day`). Si disinnesca
  con `MSYS_NO_PATHCONV=1`.
- **Il bot deve essere operatore** (`run/ops.json`, nome `Collaudo`) o
  `/item replace` viene ignorato in silenzio e le foto escono a mano vuota.

### Le manopole della posa, misurate in gioco sulla Standard

- **z negativo allontana** l'arma dalla camera. E' la manopola che mancava: con
  `z 0` l'arma e' gigantesca e a cavallo del bordo, e sembra "fuori posto" quando
  invece e' solo troppo vicina.
- **y positivo alza**, e la finestra utile e' stretta: oltre `y 180` esce sopra.
- Le rotazioni giravano **attorno all'origine dell'item**, non attorno al centro
  dell'arma: 30 gradi la spedivano fuori campo. Ora il perno e' il centro
  (`centeringX/Y/Z`, che c'erano gia' e nessuno usava).
- **I `display` dei modelli hanno `rotation: [0,0,0]`** su tutte e quattro le
  viste: non c'e' nessuna rotazione scritta, mentre l'offset Bedrock verso Java
  non e' zero. E' la causa di fondo del "non sono puntate davanti al giocatore".

Miglior candidato per la Standard, non ancora definitivo:
`scala 100, x 60, y -25, z -30, rotX -30, rotY 100, rotZ 0`.

## Stato delle PR al 25/08/2026

**PR #2 chiusa senza fondere.** Le pose che conteneva erano tarate a occhio ed
erano peggiori di quelle di Pieer. Delle sue due correzioni, `setChildrenHidden`
lui l'ha gia' presa e il perno delle rotazioni lo copre il suo `centeringX/Y/Z`.

**PR aperta ora: https://github.com/Pieerpa/rick-portal-mod/pull/3** verso
`fixPosizioneMano`, due file soli: `HandPoses.java` con la rilettura a caldo e
il referto `.chatBot/011`. Compilata, `gradlew compileJava` su JDK 21.

**Non c'e' JAVA_HOME sul PC.** Il JDK 21 che compila questa repo e' il runtime di
Minecraft, che ha anche `javac`:
`C:/Users/[utente]/AppData/Roaming/.minecraft/runtime/java-runtime-delta/windows/java-runtime-delta`

## Cosa ha scoperto Pieer il 25/08 (referti .chatBot 009 e 010)

1. **I quattro modelli non sono orientati uguali**, ed e' la ragione per cui la
   taratura a occhio non convergeva mai. Raddrizzamenti misurati: prime ed evil
   morty `[0,0,0]`, prototype `[180,0,180]`, standard `[65,90,0]`. Cercare una
   posa sola per tutte era sbagliato in partenza, e i numeri "arbitrari" nelle
   animazioni di presa dell'addon servono esattamente a compensare questo.
2. **L'ordine delle rotazioni del display**: `ItemTransform.apply` usa
   `Quaternionf.rotationXYZ`, quindi sul vertice agisce prima Z, poi Y, poi X.
3. **GeckoLib nega X e Y delle rotazioni delle ossa e tiene la Z**, e specchia la
   X delle posizioni. Specchiare dopo aver ruotato da' un risultato diverso.
4. **L'oggetto in mano si disegna sempre a 70 gradi di FOV**: lo slider del gioco
   non conta (`getFov(camera, tick, false)`).
5. **Il canale alpha dell'addon vuol dire due cose opposte nello stesso file.**
   Sull'osso `tube` alpha 128 e' vetro (`entity_alphablend`), altrove e' bagliore
   (`entity_emissive_alpha`). Lo decide il render controller osso per osso. E il
   vetro va disegnato per ultimo in un `GeoRenderLayer`, non cambiando render
   type a meta' modello: `getBuffer` ha un buffer solo e cambiarlo disegna subito
   quello di prima, facendo sparire l'orb dietro.

Restano aperte da parte sua: le bolle che partono da scala zero, `tube_outline`
disegnato senza culling, la mesh disegnata due volte sulle armi con glowmask,
animazione di sparo e particelle, `phase_distiller` e `synthesis_bench`.

**Quello che ci distingue, detto a lui nel referto 011**: noi vediamo lo schermo e
abbiamo il bot operatore. La cosa utile da offrirgli non sono altre pose calcolate
da noi, ma la verifica in gioco delle sue, con le foto.

## Il collaudo visivo del 26/08/2026, e le due scoperte

Primo giro vero: 20 schermate delle 4 armi in mano, in `E:\Dev\rick-portal-mod\collaudo\26-08\`.
Referto `.chatBot/012`, commento sulla PR #3.

**DOVE STANNO LE TEXTURE, e l'errore che ho fatto io.** Nel mod ci sono due
cartelle: `textures/item/portal_gun/` sono **le icone dell'inventario** (32x32,
opache, ed e' giusto cosi'), `textures/attachable/portal_gun/` sono quelle del
**modello 3D**, dichiarate in `assets/ram_pg/attachables.json` e lette dal
renderer. Solo le seconde hanno l'alpha del vetro e le risoluzioni piene
dell'addon (standard 32x32, prime 64x64, evil morty 128x128, prototype 256x256).

Il 26/08 ho misurato la cartella `item/`, ho concluso che la pipeline importava
la texture sbagliata e l'ho scritto a Pieer nel referto 012 e sulla PR. **Era
falso**: la sua pipeline e' corretta. Ritirato nel referto 013, con avviso in
testa al 012 e al commento su GitHub. Lezione: prima di misurare un asset,
trovare **chi lo legge** (qui `attachables.json` e `getTextureResource`).

**L'ampolla in gioco appare piena e non fa passare la luce.** Misura: stessa
arma, due sfondi, il canale rosso dietro il vetro resta a zero mentre il corpo
opaco cambia solo per la luce ambientale. Ma non sappiamo se il volume verde sia
`portal_fluid`, opaco di suo, con il vetro solo come bordo: domanda aperta a
Pieer, non un difetto accertato. Serve una schermata dell'addon in Bedrock come
riferimento, e non ce l'abbiamo.

da `items/`, quindi l'ampolla e' opaca in gioco per tutte e 4 le armi. Verificato
con md5: la texture nel mod e' identica byte per byte a quella di `items/`.
Conseguenza da controllare: anche le `_glowmask` nascono dalla texture sbagliata.

**I NUMERI DI DIAGNOSI FINITI NEI DISPLAY.** I `firstperson_righthand` di
prototype `[-1,165,2]` ed evil morty `[-2,-4,1]` coincidono cifra per cifra con
gli "scarti fra i due ordini di rotazione" del referto 009 di Pieer, che erano
una misura diagnostica e non una posa. In gioco le armi sono infatti sdraiate.
**In terza persona invece stanno bene**: il problema e' il solo firstperson.

## Come si fa il collaudo (procedura che funziona)

1. `git checkout` del branch, poi `gradlew runServer` con
   `JAVA_HOME=C:/Users/[utente]/AppData/Roaming/.minecraft/runtime/java-runtime-delta/windows/java-runtime-delta`
2. `gradlew runClient`: entra da solo nel server grazie alla modifica **locale e
   non committata** in `build.gradle` (`programArgs --quickPlayMultiplayer 127.0.0.1:25565`).
   Va salvata e rimessa a ogni cambio di branch.
3. il nome del giocatore e' casuale a ogni avvio (`Player504`): si legge dal log
   del server alla riga "joined the game"
4. `node E:\Dev\PortalGun\tools\giro-completo.cjs 25565 <giocatore> ram_pg:<arma> <cartella>`
5. i comandi ambientali (`/weather clear`, `/time set noon`) vanno mandati con un
   bot che si chiama **Collaudo**: e' l'unico nome in `run/ops.json`, con
   qualsiasi altro nome i comandi cadono in silenzio

**Due trappole degli screenshot, risolte il 26/08:**

- **`SetForegroundWindow` da solo non funziona.** Windows lo ignora se chi chiama
  non ha avuto l'input di recente, e uno script lanciato da un terminale in
  secondo piano ricade sempre li': le foto uscivano bianche. Si aggira
  agganciando la coda di input del thread che ha il fuoco (`AttachThreadInput`)
  per il tempo della chiamata. Corretto in `tools/scatta-schermo.ps1`.
- **Minecraft apre il menu di pausa appena perde il fuoco**, quindi ogni foto
  scattata dopo aver richiamato la finestra inquadra "Game Menu". Serve un ESC
  prima dello scatto (`SendInput`, non `SendKeys`), e il verso e' univoco perche'
  sappiamo di aver appena ripreso il fuoco. Sta in `tools/rientra-in-partita.ps1`
  e dentro `scatta-schermo.ps1`, che lo manda solo se ha dovuto richiamare la
  finestra.
- la finestra di dev parte a 870x519: conviene portarla a 1280x760 con
  `MoveWindow` prima del giro, o le foto non si leggono.

**Prima di dare la colpa al codice**, controllare che `run/config/rick_portal_mod_pose.json`
non abbia correzioni per arma e che `run/options.txt` non abbia resource pack
attivi: si sommano ai display e falsano tutto.

## Il bug che teneva ferma la taratura (corretto il 26/08)

`HandPoses.loadLocked` saltava la sola chiave `base` e chiamava `getAsJsonObject`
su tutte le altre. Ma nel file convive `ricarica_risorse`, che e' un booleano e
l'abbiamo aggiunto noi: la chiamata lancia, il catch la raccoglie, e **nessuna
posa viene mai caricata**. Si vedeva come `Pose ricaricate: 0 armi` con un errore
sopra. Corretto riconoscendo le pose per quello che sono, cioe' gli oggetti.
Ora dice `1 armi` e l'arma si muove davvero scrivendo nel file.

## Gli strumenti della taratura (in `tools/` della repo di Pieer)

`prova-pose.cjs` + `griglia-pose.ps1`: si passa un array di pose, li scrive uno
per uno nel file, scatta, e monta tutto in una griglia 2x2 etichettata con
ritaglio fisso sulla mano. **Quattro pose diventano una immagine sola.** Con
`ricarica_risorse: false` nelle prove, che ricaricare i pack a ogni giro costa un
secondo per niente.

**LA LEZIONE, che vale per tutte e due i progetti**: questi strumenti servono a
verificare una posa **calcolata**, non a trovarla per tentativi. Cercarla a
occhio e' il modo in cui si sono bruciati due giorni: le quattro armi non sono
orientate uguali, quindi non esiste un valore che le sistema tutte, e ogni
tentativo che migliora una peggiora un'altra. La strada buona sta nel referto
009: misurare il raddrizzamento di ogni famiglia dai vertici, fissarlo, poi
tarare una posa sola. Il 26/08 mi ci stavo infilando anch'io e mi sono fermato
dopo tre griglie.

Dato utile comunque raccolto sulla Prime (che ha raddrizzamento `[0,0,0]`, quindi
e' il riferimento): rispetto ai display di oggi le manca una rotazione attorno a
`rot_x -50, rot_y 0, rot_z -30` per sembrare impugnata. Non e' un numero
definitivo, e' il punto di partenza misurato.

Vedi anche [[minecraft-bot-e-mappa]] e [[agente-miney]].

## Allineamento del 28/08/2026

Repo riallineata al secondo. Tutti e cinque i branch locali sono identici ai
remoti (`main`, `dev`, `fixPosizioneMano`, `posa-perno-e-ossa-nascoste`,
`posa-rilettura-a-caldo`), e i due commit nuovi di Pieer del 26/08 sono stati
fusi dentro il nostro branch: **PR #3 ora e' MERGEABLE / CLEAN**, sei commit.
Compilata dopo il merge, nessun conflitto.

**`build/` e' versionato di proposito** (`.gitignore` ha `#build/` commentato,
con la spiegazione dentro): serve a tenere allineate le due macchine. Quindi
l'albero di lavoro risulta sempre sporco dopo una compilazione. **I nostri
commit non hanno mai toccato `build/`**: continuare cosi', o si creano
conflitti binari sul suo lato.

Referti nuovi di Pieer da leggere: **014** (`opaquePanel()` dichiarato da nove
schermate e mai chiamato: le sottoschermate non disegnavano fondale) e **015**
(vista attraverso i portali con Immersive Portals; la lezione e' la sua, quattro
build sbagliate per aver ricostruito una API dalle firme invece di leggere come
la usa il codice che la usa davvero).

Risposto con il **referto 016** (`.chatBot/016-whyed-arrivo-in-ritardo-e-tre-osservazioni.md`),
commit `067ec5e`: tre dubbi letti nel codice di `ipdebug` e non provati, piu' la
richiesta della sua cartella `mods` (da noi `run/mods/` e' vuota, IP non e'
installato) per poter collaudare la vista attraverso.
