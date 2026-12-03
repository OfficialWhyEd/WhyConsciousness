# STILI

Tutti gli stili trovati in manuale, paper e referenze. Non solo Kurzgesagt.
Per ogni stile: quando usarlo, referenza con percorso, mosse, ritmo, componenti adatti.
Sigle: M = E:\Dev\WhyMotion-Kit\manuale\<n>; PAPER = E:\Dev\WhyMotion-Kit\PAPER-WHYMOTION.md; OPUS = E:\Dev\Opus55-riferimenti; REFG = E:\Referenze\generali; THR = E:\Cervello\VIDEO\00 DIREZIONE\05 REFERENZE DA THREADS.
Componenti: numeri tipo 01..25 = pacchetti in COMPONENTI.md. Voti [VOTO] = di Whyed.
Regola di Whyed: stile e modo della referenza, contenuto nostro [VOTO video 18]. Dopo ogni test, segnare lo stile qui sotto "Esiti".

## Parte 1. Stili da video intero (M8 e referenze)

### S01. Collage di carta a mezzatinta, blu notte con un solo rosso
- Quando: storie personali, ricordi, filosofia. Ha alzato il livello. [VOTO video 8] (M1, M2)
- Referenza: video 8 (galleria E:\Dev\Vetrina\galleria.json); mosse in M3.
- Mosse: ritagli con bordo, retino, rosso solo sulla cosa che conta, carta a ogni scritta (suono).
- Ritmo: un cambio per beat, 3-5 s a frase.
- Componenti: 23 noise-texture, 01 text-effect, 17 highlighter. Da adattare.

### S02. Vox: mappa e ricostruzione (REF-006 A)
- Quando: inchiesta, "come funziona", cronaca spiegata.
- Referenza: OPUS\01_VIDEO_ORIGINALI\REF-006\A_H2tuKiiznsY.mp4 (Vox Boeing, 24 fps). Analisi: OPUS\02_ANALISI\REF-006_ANALISI.md.
- Mosse: mappa che si anima, documento evidenziato, grafico che si costruisce, camera che spinge piano.
- Ritmo: Vox misura 21,65 di movimento nei primi 1,5 s (soglia ricetta).
- Esito: video 7 "scarno, molto slop" [VOTO]; video 16 rifatto "quasi identico" [VOTO].
- Componenti: 14 animated-beam, 17 highlighter, 06 animated-number, 11 image-comparison.

### S03. Kurzgesagt (REF-006 B)
- Quando: scala cosmica, idee grandi, "e se". Il materiale di Whyed (tempo, coscienza) ci sta bene.
- Referenza: OPUS\01_VIDEO_ORIGINALI\REF-006\B_QW_jlUn4gA8.mp4 (60 fps, "Godlike Civilization").
- Mosse: fondo pieno per capitolo, oggetto che cresce e diventa la scena dopo, cartellini a tinta unita, entrata 0,25-0,4 s con back-out.
- Ritmo: 5,4 tagli/10 s intero, 7,7-8 nel primo minuto. Max fermo 2,5 s.
- Palette: viola, ciano, teal, blu notte, giallo caldo. Niente arancione o beige: è il look di default di Claude, "si vede che è fatto con AI". I colori vengono dalle sue referenze.
- Unica referenza oggi in ricetta.json. Rischio: tutto uguale. Vedi PANDORA.
- Componenti: 08 animated-group, 06 animated-number, 16 marquee, 10 morphing-dialog.

### S04. Corto tipografico su canvas (M8)
- Quando: corti 15-30 s, frasi forti, loop.
- Referenza: corti 2, 3, 4, 6 nel registro M2. Esiti: 2 e 3 "fa pena", 6 "molto meglio, tempi strani" [VOTO].
- Mosse: parola grande che arriva, una parola in corsivo serif, loop sul frame 0.
- Ritmo: evento ogni 1-1,5 s. Componenti: 01, 18, 03, 02.

### S05. K3 + L3: rullo mono a pillole e tipografia a scatto (stile centrale n.1)
- Quando: stile base di Whyed. Mai provato come video intero. [VOTO] (M7, M8, PAPER App. C e E)
- Referenza: REFG\INDICE.md (K3 e L3, 94 immagini U..J4). Skill: kinetic-typography.
- Mosse: pillole in rullo, testo a scatto, parole che cambiano sul beat.
- Componenti: 18 kinetic-text, 04 text-roll, 05 text-loop, 12 infinite-slider.

### S06. Gavin Herman: sistema a 3 colori su parlato (REF-007)
- Quando: video con la sua voce o faccia, parlato che deve sembrare montato bene.
- Referenza: OPUS\01_VIDEO_ORIGINALI\REF-007\C_954L0eVIdaE.mkv (3840x2160, 63 tagli). Analisi: OPUS\02_ANALISI\REF-007*.
- Mosse: verde, corallo, bianco soltanto; testo sul volto; mappa concettuale; sound design prima degli effetti.
- Nota (02/10, verificato): il corallo ha tinta 16°, misura-video lo conta già come arancione. Al suo posto il rosso carta del video 8 (tinta sotto 10°).
- Componenti: 01, 17 highlighter, 14.

### S07. Kallaway: cartellini viola e amo 3D (REF-008)
- Quando: video che insegna, struttura a capitoli, aggancio forte.
- Referenza: OPUS\01_VIDEO_ORIGINALI\REF-008\D_2byPP_9F0-Q.mkv. Analisi: REF-008_ANALISI.
- Mosse: cartellini viola, amo 3D come indice capitolo, blur sulla domanda, split volto e lista.
- Componenti: 15 animated-list, 09 transition-panel, 21 file-tree.

### S08. EXPLORE (Guijaune): oggetto che diventa scritta (REF-003)
- Quando: aperture e transizioni.
- Referenza: OPUS\01_VIDEO_ORIGINALI\REF-003_instagram_DdT4Q6Vs7HN.mp4 (1280x384).
- Mosse: shape morph, burst radiale, zoom infinito, object-to-type.
- Componenti: 02 text-morph, 19 hyper-text, 24 confetti (picco).

### S09. Stile Why (inchiostro e silhouette)
- Quando: identità propria. Nero su bianco o bianco su nero, silhouette con occhi bianchi, soli con faccia a raggi, cono di luce. [VOTO sì] (M1, PAPER App. C riga 1129, OPUS\STILE-WHY.md)
- Mosse: modello/why.js (WHY.rng, noise, boil, ink). Famiglie video (Storytelling, Emozionante, Divertente, Fa pensare): tabella VUOTA in STILE-WHY.md.
- Componenti: 23 noise-texture, kit modello/why.js.

### S10. Cartoon anni 30 (rubber hose)
- Quando: umorismo, personaggi. [VOTO sì] (M1)
- Mosse: guanti, occhi a spicchio, boil a 12 fps, walk cycle.
- Skill: motion-cartoon. Progetto: E:\Dev\Mascotte (rig, godot, 3d). Da adattare.

### S11. Minimale giapponese futuristico
- Quando: video puliti e freddi. [VOTO "fighissimo"] (M1)
- Vettoriale, flat, affilato ma leggibile. SENZA scritte giapponesi [VOTO].
- Componenti: 16 marquee, 25 scroll-progress, 20 circular-progress.

### S12. ASCII e dither
- Quando: stile tecnico, aperture e transizioni. 13 sì 0 no in Vetrina [VOTO]. "Fondamentale in tutto" (M7).
- Referenza: REFG U3..A4. Skill: ascii-art, ascii-video, motion-pixel. 21st preferiti: Hero ASCII, Hero ASCII one.
- Componenti: 19 hyper-text, 03 text-scramble.

## Parte 2. Profili Instagram (REFG, PAPER App. F)

### S13. fenrir.dsgn
- Tratto tra "matt and messy" e vettoriale preciso, 8 tratti (M1 "fenrir 8 tratti"). [VOTO]
- Referenza: E:\Referenze\profili\fenrir.dsgn\ANALISI.md.

### S14. ktnr.23
- Referenza: E:\Referenze\profili\ktnr.23\ANALISI.md. Tratti: leggere il file (non riletto, da verificare).

### S15. maxxarka
- Referenza: E:\Referenze\profili\maxxarka\ANALISI.md. Idem, da verificare.
- Promessa non fatta: 10 post per profilo (da verificare). Vedi PANDORA.

## Parte 3. Referenze Threads (THR)
Ogni cartella ha mp4 e foglio. Metodo bozze NullMotion (M3).
- S16. Apple, urdesignbro: scorrimento stile prodotto. Frame stile Apple dallo scroll: promessa non fatta.
- S17. AGI lyric, yanji: testo da canzone, tipografia sul ritmo.
- S18. Pocketsflow, ox8erlin: halftone, grottesco enorme più UNA parola in serif (M3).
- S19. Twig, dannystuart: da verificare.
- S20. Whop, ox8erlin: da verificare.
- S21. Infinite, nullmotion: loop infinito, metodo bozze.
- S22. codebless (motion designer): da verificare.
Componenti: 01, 02, 04, 12, 16 per tutte.

## Parte 4. Le 11 stanze della Vetrina (E:\Dev\Vetrina\categorie.json)
Voti [VOTO]: 211 sì in totale, ASCII 13 sì 0 no, bloom e transizioni 16 sì su 20. Stanze 04, 06, 08, 09 da mischiare (M1).
- W01 Bestiario Tagliente. W02 Alfabeto Emotivo. W03 Segnaletica Orbitale. W04 Corpo a Scatti. W05 Bocca Ritmica (lipsync). W06 Rumore che Pensa. W07 Ponti di Forma. W08 Luce di Soglia. W09 Tipo Vivo. W10 Bio-Tech Totem. W11 Manuale del Movimento.
- Stanze 01-09: mascotte, silhouette occhi, icone loader, HUD Y2K, espressioni, UI minimale tipografia, bocche lipsync, ASCII dither, transizioni morph bloom.
- Quando: ogni stanza è un ingrediente da mischiare dentro S09 o S05. Non stile di video intero.
- Esito: la mappa stanza, componente e video non esiste. Vedi PANDORA.
- Componenti: 03 text-scramble, 19 hyper-text, 10 morphing-dialog, 24 confetti, 23 noise-texture.

## Parte 5. Mosse dei maestri (M9 sez. 2, in sintesi)
Fonte: M9, tabella maestri. Ogni mossa ha la ricetta in codice dentro M9.
- Kubrick: simmetria e zoom lento. Anderson: piano frontale e colori a blocchi. Wright: taglio sul suono. Kurosawa: vento e movimento nel fondo. Ozu: pillow shot (stacco su un luogo, respiro). Miyazaki: il "ma", pausa di 1 s. Wong Kar-wai: mosso e colore. Nolan: battito sotto la tensione. Villeneuve: scala enorme e silenzio. Glazer, Gondry: da verificare in M9. Spider-Verse: pochi fotogrammi (on twos). Arcane: pittura sul 3D. Ken Burns: foto con movimento lento. Curtis: montaggio di archivio sul suono. Morris: ricostruzione. 3Blue1Brown: costruire un'idea pezzo per pezzo. Fong, Bass, Cooper (titoli di testa), Disney (12 principi), Murch (taglio all'emozione), Hitchcock (informazione al pubblico), Kuleshov (due immagini = senso).
- Questa sintesi è mia dalla tabella: per la ricetta esatta aprire M9.

## Parte 6. Stili in ricerca (OPUS 03_RICERCHE)
- Skillry Opus 5.5: 389 voci (223 motion graphics, 68 interattivo, 47 spiegazione, 51 3D), circa 120 uguali (showreel 15 s). Video non scaricati. Non è uno stile: è un archivio da guardare.
- REF-005 serie, 124 allegati, categorie W01-W11 e W99, scala A/B/C/D: collega alle stanze Vetrina.
- Mancano: "Oltre Vox" (Johnny Harris, LEMMiNO, Polymatter, Wendover, 3Blue1Brown, Zack D. Films, Buck, Ordinary Folk, ManvsMachine, Oddfellows, Giant Ant) (M7 "MANCA").

## Esiti (da riempire dopo ogni test)
Formato: stile, video, voto di Whyed, cosa tenere.
- S01 video 8: non malissimo [VOTO]; video 17 (carta, blu, un rosso): "meglio del solito, direzione buona" [VOTO], è la base attuale. S02 video 7: scarno [VOTO], video 16: riuscito [VOTO]. S03 video 18: 5, "stile non mi ha fatto impazzire" [VOTO]. S04 corti 2, 3: pena [VOTO]. Video 19 (storia 1): voto non ancora dato. Altri: mai provati. Dopo ogni video: una riga qui, stile + video + voto + cosa tenere.

## Totale
22 stili da video o profilo (S01..S22), 11 stanze Vetrina (W01..W11), 24 maestri in M9. Totale catalogato: 33 stili (22 + 11), più la lista maestri.
