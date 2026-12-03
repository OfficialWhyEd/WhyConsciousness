---
name: godot-aphi
description: "LEGGERE PRIMA DI TOCCARE IL RIG DI APHI: dal 17/09/2026 notte il rig professionale e' in Godot 4.7.2 (E:/Dev/Mascotte/godot): mesh unica dal disegno approvato + scheletro con pesi fusi, niente pezzi tagliati; come si rigenera, si prova e si guarda"
metadata:
  type: project
---

Deciso il 17/09/2026 notte. Sue parole: *"voglio qualcosa di veramente professionale che si muova
in uno spazio e che funzioni davvero, la pelle che si muove sopra come i personaggi di Brawl Stars,
e deve poter essere comandato: quella sara' la parte 2"* e poi *"fai tutto cio' che serve senza
chiedermi piu' nulla"*. Ho scelto Godot (gratis, MIT, motore vero, esporta anche per il web).
Rive e' a pagamento ([[rive-mcp-aphi]]), Brawl Stars in realta' e' 3D (glielo ho detto).

## Dove sta
- Godot 4.7.2 portatile: `E:\Programmi\Godot\Godot_v4.7.2-stable_win64.exe` (+ `_console.exe`
  per vedere i log). SHA512 verificato con SHA512-SUMS.txt ufficiale.
- Progetto: `E:\Dev\Mascotte\godot\progetto\` (project.godot, aphi.tscn, aphi.gd, meta.json, tex/).
- Generatore: `python E:\Dev\Mascotte\godot\costruisci-godot.py` (da E:\Dev\Mascotte): riscrive
  aphi.tscn e le texture; poi `Godot --headless --path progetto --import`.
- Screen di controllo: `godot\screen\stati.png` (un fotogramma per stato), `_verifica-mesh.png`
  (mesh + pesi colorati). Salvati anche in `out\rig-screens\2026-09-17-godot-*.png`.

## Com'e' fatto (NON tornare ai pezzi tagliati: bocciati due volte, 14/09 e 17/09)
- UNA mesh sola per tutta la sagoma (`rig/pose/base.png`, 2x, con margine trasparente): contorno
  allargato di 3 px + griglia interna a 7 px, Delaunay, via i triangoli fuori sagoma (cosi' i solchi
  fra braccia e busto restano separati). ~7000 vertici.
- Ossa: root(anche), spine, neck, head(mento), earL/R, upperL/R, foreL/R, legL/R.
- Pesi: etichetta dai pezzi vecchi (solo per sapere dove sta cosa), poi 7 passate di fusione
  sull'adiacenza della mesh: collo, spalle, anche, gomiti, base delle orecchie sono sfumature.
  Il collo che ruota fino a 6 gradi e' continuo: verificato con lo screen `collo-petting.png`.
- Occhi: Sprite2D figli del Polygon2D con `clip_children = 2` (disegna e ritaglia), posizionati
  dallo script con la prospettiva a sfera approvata; espressioni da `rig/pezzi/occhio-*.png`.
- Texture con `mipmaps/generate=true` nei .import (senza: bordi seghettati). MSAA 2D attivo.
- Stati in `aphi.gd` (Tween sui parametri `S`): idle (respiro, sguardo casuale, palpebre, scatto
  di un orecchio), petting (cuori, dondolio), look (sbircia), wow, angry, sleep (dopo 45 s),
  hi (salto con squash & stretch: NIENTE braccio alzato, sulla mesh e' brutto). Orecchie con molla.
- Tasti 1-7 per gli stati; mouse sopra = petting, clic = wow, destro = angry.
- Catture deterministiche: `Godot_console --path progetto -- --shots=<cartella> --state=<nome>`
  salva 5 PNG e chiude (con --shots il mouse e' ignorato).

## Da fare (parte 2, in lista: "Aphi: rig professionale con strumento vero")
- Comandabile da fuori (server locale / argomenti), finestra trasparente sul desktop, pose
  disegnate (saluto con la mano ecc.) come sprite dentro Godot, export web per widget e sito,
  cervello stocastico come in `rig/aphi-core.js`.
- Sua nota del 17/09: *"non ha le dita comunque"* (la base approvata ha le mani a moncherino).

## 17/09 02:40, sue parole: "prima della prossima versione voglio vedere se funziona anche da telefono e non dimenticare che per i movimenti e la personalita' ti avevo scritto delle API"
- Export web di Godot + link raggiungibile dal telefono: OBBLIGATORIO prima di andare avanti.
- La personalita' guida i movimenti: il cervello stocastico `AphiBrain` (pesi, umore, energia,
  ora, softmax a temperatura) e il gancio `AphiChat`/`decide()` per Groq o Gemini stanno in
  `rig/aphi-core.js` e nella memoria [[mascotte-whyed-personaggio]]; le chiavi in E:\Chiavi
  ([[chiavi-e-segreti]]). Vanno portati dentro Godot (GDScript + HTTPRequest), non riscritti da zero.

## Sul web e sul telefono (17/09 03:50)
- Link: **https://aphi.officialwhyed.workers.dev** (Cloudflare Workers con asset statici, account
  officialwhyed, token in `E:\Chiavi\dal-mac\sistema\cloudflare_token.txt`, verificato attivo).
- Si ripubblica con `bash E:/Dev/Mascotte/godot/pubblica.sh` (export web senza thread, wasm
  compresso in .gz perche' il limite e' 25 MB per file, worker che lo serve con Content-Encoding).
- Template di export Godot: solo quelli web, in `%APPDATA%\Godot\export_templates\4.7.2.stable`
  (il .tpz intero da 1,28 GB sta in E:\Programmi\Godot\templates).
