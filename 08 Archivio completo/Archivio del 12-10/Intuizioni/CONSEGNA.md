# CONSEGNA: Aphelios (Aphi) in 3D

Questo file e' il contesto che Claude passa a Codex (gpt-6-astra) all'inizio di ogni
conversazione. Chi lo legge NON deve riesplorare il progetto: qui c'e' tutto. Se manca
qualcosa, lo chiede a Claude nel messaggio di risposta invece di cercare in giro.

## Chi e' Aphi
La mascotte di WhyEd. Un frammento di buco nero che si comporta come una goccia
d'inchiostro: massa **nera piena, opaca, senza contorno**, con due **occhi bianchi**
tagliati in negativo. **Dispettosa, non tenera.** Vispo, osserva, predatorino.
Si esprime **SOLO con gli occhi** (forma e grandezza), mai con la bocca: non ha bocca.

## REGOLA NUMERO UNO
**Gli occhi non hanno MAI pupille.** Ogni occhio e' una sola forma bianca piena.
Dentro: niente. Ne' iride, ne' punto luce, ne' ciglia. L'espressione la fa la forma:
larghi = sveglio/curioso; stretti e inclinati = furbo/diffidente/arrabbiato; incurvati
in su = contento; due fessure = dorme. Se un render ha una pupilla, e' sbagliato.

## I riferimenti (cartella `riferimenti/`, guardali prima di fare qualsiasi cosa)
- `03-base-cella-centro-6x.png`: **LA POSA BASE APPROVATA, e' la verita'.** Vista
  frontale. Il modello 3D visto da davanti in ortografica deve dare questa sagoma.
- `02-vettori-a.jpg`: foglio 3x3 delle pose (saluta, mazza, biscotto, indica, base,
  piange, stordito, innamorato, sbircia). Stesso personaggio, stesse proporzioni.
- `04-vettori-quotidiano-a.jpg`: seduto, laptop, cuffie, caffe', pensa, gioca, dorme,
  esulta, corre. Serve per capire come si piega il corpo.
- `05-camminata-a.png`: 6 fotogrammi di camminata + 3 di corsa, di profilo. E' l'unica
  vista laterale approvata: dice quanto e' profonda la testa e come sono le gambe.
- `06-intere-a.png`: pose a figura intera (saluta, piange, innamorato, boh, salta,
  scocciato, indica, pollice, fiero).
- `07-sbircia-prospettiva.jpg`: la testa a tre quarti. Dice come si comportano gli
  occhi con la rotazione: **l'occhio vicino cresce, quello lontano rimpicciolisce e
  scende**. E' il comportamento che Whyed ha approvato.
- `01-mascotte-preferita.png`: il volto "logo", tratto affilato.
- `00-disegno-whyed.jpg`: il suo schizzo a matita. E' l'idea, NON un modello.

## Misure della posa base (dal file 03, 1170x1830 px; sagoma x 74..1103, y 71..1763)
- Altezza totale sagoma: 1692. Testa (punte orecchie -> mento) circa 0,62 dell'altezza.
- Larghezza massima testa 1029 (a y 800, cioe' all'altezza degli occhi). Testa piu'
  larga che alta nella parte bassa: guance piene, mento largo e arrotondato.
- Orecchie: triangolari, grandi, **fuse alla testa**: il bordo esterno dell'orecchio e'
  la continuazione del fianco della testa, senza tacca. Unica rientranza: la V al centro.
  Punte a y 71, larghezza alla base circa 0,38 della testa ciascuna.
- Occhi: due gocce inclinate, punte che convergono verso il centro-alto.
  Occhio sx: x 187..509, y 625..963 (322 x 338), centro (341, 799).
  Occhio dx: x 667..987, y 625..963 (320 x 338), centro (834, 799).
  Stanno nella **meta' bassa** della testa: sopra c'e' una grande fronte nera.
  Distanza fra i centri: 493 = 0,48 della larghezza testa.
- Collo: strettissimo (larghezza circa 612 a y 1100), la testa e' appoggiata sul busto.
- Busto: y 1100..1600 circa, largo 700 sotto le spalle, a botte.
- Braccia: corte e tozze, due cilindri arrotondati attaccati ai fianchi, larghezza
  circa 0,20 della testa, arrivano a meta' busto. Niente mani, niente dita.
- Gambe: due cilindri corti (larghezza 439 in due a y 1750), piedi arrotondati,
  senza piedi disegnati. Incavo a V fra le gambe.
- Fluttua leggermente: sotto ha un'ombra a disco, che fa parte del personaggio.

## Come deve essere il 3D
1. **Fedele alla sagoma frontale.** Test di accettazione: render ortografico frontale
   in bianco e nero, confrontato con `03-base-cella-centro-6x.png` scalato alla stessa
   altezza: IoU >= 0,97. Claude misura questo numero, non si discute a occhio.
2. **Materiale**: nero opaco puro (roughness 1, nessun riflesso), gli occhi bianco
   puro emissivo. Visto da davanti deve sembrare il disegno 2D. Rendering flat/toon.
3. **Gli occhi sono superfici bianche incassate a filo nella testa**, mesh separate
   (`Occhio.L`, `Occhio.R`), ognuna con un osso proprio: devono poter **crescere,
   stringersi, inclinarsi, chiudersi** (shape key o scala dell'osso). Quando crescono
   NON escono mai dal nero della testa.
4. **Volumi**: la testa e' una goccia piena tridimensionale, non un disco: di profilo
   (vedi 05) e' profonda circa 0,85 della larghezza. Orecchie: due lame spesse alla
   base, sottili in punta. Corpo: capsule morbide. Tutto **liscio e continuo**, niente
   spigoli, niente pezzi staccati: Pixar, non Minecraft.
5. **Rig** (armatura Blender): root, hips, spine, chest, neck, head, ear.L/R,
   shoulder/upper_arm/forearm L/R, thigh/shin L/R, eye.L/R (scala = espressione).
   Pesi lisci: piegando un braccio non si vedono tagli. Deve poter camminare, correre,
   sedersi, salutare, sbirciare (testa a tre quarti sporta in avanti).
6. **Animazioni** come azioni nel file (nomi in inglese, minuscolo): idle (respiro +
   battito di ciglia ogni 3-6 s + sguardo), walk (ciclo, 24 fps, dai 6 fotogrammi
   del foglio 05), run, sit, wave, peek. Loop puliti.
7. **Uscite**: `modello/aphi.blend` e `modello/aphi.glb` (con armatura e azioni),
   `render/` con i render di controllo (frontale orto, profilo, tre quarti, ogni
   animazione a 3 fotogrammi). Tutto deve rigenerarsi con
   `blender -b -P script/costruisci.py` senza mano umana.

## Strumenti sul PC
- Blender: vedi `LEGGIMI.md` per il percorso. Si usa **headless**: `blender -b -P script.py`.
- Python 3.12 di sistema con numpy, scipy, pillow. Niente GUI: tutto da script.
- GPU GTX 1050 2 GB: render in Eevee o Workbench, non Cycles.

## Regole di lavoro con Claude
- Scrivi solo dentro `E:\Dev\Mascotte\3d`. Le cartelle: `script/` (codice),
  `modello/` (blend, glb), `render/` (immagini di controllo), `materiale/` (prove e
  scarti). **Un solo file per ruolo** nelle cartelle buone; le varianti in `materiale/`.
- Ogni turno: fai il pezzo chiesto, **renderizza**, e nella risposta finale scrivi:
  cosa hai fatto, i file prodotti, cosa hai visto nel render, i dubbi. Claude guarda
  i render e ti risponde con la direzione: e' una conversazione, non un ordine.
- Se una cosa non ti e' chiara, chiedi nella risposta, non indovinare.
- Non toccare nulla fuori da `3d/`. I fogli in `riferimenti/` sono in sola lettura.
- Niente pupille. Niente bocca. Niente contorno. Niente colori: nero e bianco.

## Pezzi gia' separati (cartella `riferimenti/pezzi/`)
Il disegno base tagliato per parti, PNG con trasparenza a 3x (scala 3,2 rispetto al
quadro 1024): `testa.png`, `busto.png`, `braccio-sx/dx.png`, `gamba-sx/dx.png`,
`occhio-neutro-sx/dx.png` (i buchi bianchi degli occhi, come forma). `geometria.json`
dice dove sta ogni pezzo nel quadro 1024x1024 (x, y, w, h), i perni delle spalle
(`meta.pivots`), il mento (`meta.chin`), il collo (`meta.neck`), le anche (`meta.hips`).
Rimontati a riposo danno il disegno identico. Sono la base naturale per un pezzo = un osso.

## Tecnica suggerita (Claude, 15/09): "gonfiare" le sagome
Per avere la sagoma frontale esatta per costruzione: da ogni pezzo ricavare il contorno
2D (soglia sull'alpha, contorno esterno), triangolarlo (bmesh), e dare la profondita'
z con una funzione della distanza dal contorno (stile Teddy: z = D * sqrt(1 - (1 - d/dmax)^2),
specchiata dietro). Testa D = 0,42 della larghezza per lato; busto e arti a capsula.
Poi Subdivision Surface + smooth. Gli occhi: stessa cosa dai buchi, estrusi di poco in
avanti (2-3 mm in scala) con la faccia bianca che segue la curvatura della testa
(shrinkwrap sulla testa + offset). Se hai una tecnica migliore, proponila nel messaggio
e spiega perche'.

## Verificato da Claude il 15/09 sera
Blender 5.2.2 headless renderizza su questo PC: Workbench 4 s, Eevee 20 s (avvio shader)
per un fotogramma 400x400. Il Python di Blender ha numpy 2.3. Prova in `materiale/test-blender/`.

## NON SI PERDE NIENTE DEL LAVORO GIA' FATTO (Whyed, 15/09 notte)
Il 2D esiste ed e' approvato: 27 pose disegnate (`../rig/pose/`), un rig a mesh per
respiro/sguardo/occhi, un cervello stocastico `AphiBrain` e una stanza (cubo in
prospettiva, chat, oggetti) in `../rig/aphi-core.js` + `../rig/pagina-stanza.html`.
Il 3D NON lo sostituisce: diventa un secondo "corpo" dietro la STESSA logica.
Quindi:
- le azioni del 3D si chiamano come gli stati gia' esistenti: idle, hi, petting, dealer,
  slapL, slapR, angry, bat, wow, peek, look, sleep, stretch, music, coffee, think, game,
  shrug, jump, annoyed, thumbs, proud, sit, laptop, walk, run, love, sad. Si parte da
  idle, walk, run, sit, hi (=wave), peek; le altre vengono dopo, una per volta.
- le pose 2D approvate sono il riferimento di OGNI azione 3D: `../rig/pose/<nome>.png`
  (nomi file in italiano: base, seduto, saluta2, cammina1..6, corre1..3, laptop, cuffie,
  caffe, pensa, gioca, dorme, esulta, sbircia, piange2, innamorato2, boh, salta, scocciato,
  indica2, pollice, fiero, mazza, biscotto, stordito). Corrispondenze: sit=seduto,
  hi=saluta2, walk=cammina1..6, run=corre1..3, peek=sbircia, sleep=dorme, sad=piange2,
  love=innamorato2, shrug=boh, jump=salta, annoyed=scocciato, angry=indica2, thumbs=pollice,
  proud=fiero, bat=mazza, dealer=biscotto, slapL/R=stordito, music=cuffie, coffee=caffe,
  think=pensa, game=gioca, wow=esulta. Quando fai
  un'animazione, il fotogramma chiave deve somigliare alla posa disegnata.
- l'API resta `window.Aphi` (play, free, say, state, setDir) e `AphiBrain.decide(ctx)`:
  il visualizzatore 3D (three.js, glb) sara' un modulo che ascolta gli stessi comandi.

## Giudizio di Whyed sul turno 2 (16/09 notte): "un po' tutto deforme"
Visto con le luci (three.js) il modello sembrava gonfio e bitorzoluto. Reso NERO PIENO senza
luci torna vicino al disegno: quindi il render di riferimento e' SEMPRE piatto (Workbench flat
o unlit), e i volumi devono essere puliti e intenzionali, non gonfiati.
Confronto con `07-sbircia-prospettiva.jpg` a tre quarti: nel disegno la testa e' UNA GOCCIA
(l'orecchio vicino diventa la punta in alto, il profilo esterno e' una curva sola continua), le
guance sono piene, l'occhio vicino e' ENORME (circa 0,45 della larghezza testa) e quello
lontano e' una fessura nell'angolo. Il 3D deve arrivare li'. Gli occhi devono restare le forme
disegnate (niente deformazioni strane quando gira).
