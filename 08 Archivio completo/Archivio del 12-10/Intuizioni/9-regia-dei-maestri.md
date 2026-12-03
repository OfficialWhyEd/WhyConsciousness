# Manuale 9. La regia dei maestri

Scritto il 01/10/2026. Fonte di tutto: `ricerca-maestri-grezza.md` (circa 95 URL, ogni frase ha la fonte).
Più OpenMontage (`E:/Dev/SkillMotion/sorgenti/calesthio_OpenMontage/skills/creative/`).

Non sono regole. È la cassetta degli attrezzi di chi fa questo lavoro al livello più alto.
Si apre al passo 1 (risultato) e al passo 5 (storyboard). Si sceglie la mossa giusta per il momento.
Il gusto di Whyed resta sopra: prima persona, niente sottotitoli sotto (le parole diventano tipografia cinetica), minimale giapponese, movimento pulito.

---

## 1. Le sette idee madri

Tutti i maestri, messi insieme, dicono sette cose.

**1. L'emozione vince su tutto.** Murch dà un peso a ogni ragione per tagliare:
Emozione 51%, Storia 23%, Ritmo 10%, Direzione dello sguardo 7%, Piano 2D 5%, Spazio 3D 4%.
Se devi sacrificare qualcosa, sacrifichi dal basso. Mai l'emozione.
I numeri sono un'opinione di mestiere di Murch, non scienza. La base vera: si sbatte le palpebre nei punti di pausa e lì l'attenzione si rilascia (Nakano 2013, manuale 10).
Prima di ogni scena: *cosa deve sentire chi guarda qui?* Se non lo sai, la scena non serve.

**2. Il tempo lo comanda il suono.** Kurzgesagt registra la voce prima e anima sopra.
Baby Driver sceglie i "punti di ancoraggio" nella musica e costruisce il montaggio attorno.
Per noi: voce e musica prima, poi 5-10 ancore segnate col timecode, poi l'animazione.

**3. Dare meno di quanto il pubblico vuole.** Villeneuve in Arrival "affama" lo spettatore di informazioni.
Joss Fong (Vox) mostra *perché è difficile* prima del risultato.
La curiosità è un vuoto. Lo apri, lo tieni aperto, lo chiudi tardi.

**4. Una sola cosa magica.** 3Blue1Brown non inizia un video se manca "la cosa magica che lega tutta la storia".
Glazer regge un minuto intero con una metafora sola (onde uguale cavalli).
Saul Bass: "simbolizza e riassumi". Un'idea visiva forte batte dieci idee carine.

**5. Contrasto di ritmo, non velocità costante.** Miyazaki chiama *ma* il vuoto voluto:
"se hai solo azione senza respiro, è solo agitazione". Ozu mette "pillow shots", 1-2 secondi di respiro tra le scene.
Menke e Schoonmaker alternano veloce e lento. Il veloce colpisce solo se c'è il lento accanto.
Questo è il cuore del minimale giapponese che piace a Whyed: pulizia, scatto, pausa.

**6. Un oggetto che si trasforma, non schermate nuove.** 3Blue1Brown fa diventare ogni idea una trasformazione continua dello stesso oggetto.
Spielberg sostituisce tre tagli con un solo movimento lungo.
Per noi: morph, match cut, un elemento che resta e cambia forma. Il filo visivo tiene l'attenzione più del taglio.

**7. Il dettaglio artigiano.** Kyle Cooper graffia le scritte a mano e tiene gli incidenti.
Ordinary Folk: "il bello sta nei dettagli". Kurzgesagt fa circa 200 asset unici per 10 minuti.
È la differenza tra "si vede che è AI" e "chi l'ha fatto?". Texture vere, grana, imperfezione scelta.

---

## 2. Le mosse dei maestri, tradotte in codice

| Maestro | La mossa | Come la facciamo (HyperFrames, GSAP, Remotion, Blender) | Quando |
|---|---|---|---|
| Kubrick | Prospettiva a un punto, tutto converge al centro | Punto di fuga centrale, simmetria perfetta, camera che avanza lenta | Momento di verità, rivelazione, tensione fredda |
| Wes Anderson | Composizione frontale centrata, whip pan secco | Inquadrature piatte, pan laterale veloce con motion blur tra due "quadri" | Elenchi, confronti, ironia |
| Wes Anderson | Animatic prima di tutto | Animatic con voce, tavole e suoni prima della grafica finale | Sempre, passo 5 |
| Edgar Wright | Taglio a corrispondenza, suono a tempo con l'azione | Ogni ingresso ha il suo colpo audio, match cut tra forme uguali | Corti, ritmo comico, energia |
| Baby Driver | Ancore nella musica | Segnare i battiti forti, mettere lì i cambi grandi | Video a tempo di musica |
| Kurosawa | Il meteo muove il quadro fermo | Particelle, nebbia, vento, polvere su un piano statico | Ogni piano che durerebbe "morto" |
| Kurosawa | La camera segue e si ferma col soggetto | La camera virtuale si muove solo se si muove qualcosa | Sempre. Camera che vaga senza motivo si nota |
| Ozu | Pillow shot | 1-2 s di immagine calma senza informazione tra due blocchi | Dopo un concetto pesante |
| Miyazaki | *Ma*, il vuoto voluto | Mezzo secondo fermo e silenzio dopo il picco | Dopo ogni climax, prima della rivelazione |
| Wong Kar-wai | Frame rate misto nello stesso quadro | Soggetto nitido e lento, sfondo a scia (step printing) | Ricordo, solitudine, tempo che scorre |
| Nolan | Battito costante sotto tutto | Un pulse o ticchettio che non cambia mentre le immagini corrono | Tensione che sale, conto alla rovescia |
| Villeneuve | Scala con silenzio e sproporzione | Oggetto enorme, figura minuscola, suono basso quasi infrasuono | Concetti cosmici, quantistici |
| Glazer | Una metafora regge tutto | Un'immagine madre che torna e si evolve | Spot, opener, corti da 30 s |
| Gondry | Tempo su griglia | Timeline scritta frame per frame prima di animare | Sincronie complesse |
| Spider-Verse | Frame rate come attore | Animare "a due" (12 fps) per goffo e pop, "a uno" per sicuro | Scelta di carattere, non di default |
| Arcane | 3D che sembra dipinto | Texture dipinte, luce scelta a mano, contorni | Personaggi e mondi in Blender |
| Ken Burns | Ogni foto si muove verso il dettaglio che la voce nomina | Zoom e pan lenti su immagini Gemini a livelli, con parallasse | Ricordi e storie vere di Whyed |
| Adam Curtis | La musica decide il significato | Stessa immagine, musica diversa, senso diverso | Ironia, inquietudine |
| Errol Morris | Sguardo dritto in camera | Il soggetto guarda chi guarda | Confessione, verità |
| 3Blue1Brown | Prima l'immagine, poi il significato | Mostrare la trasformazione, poi la voce la nomina | Teorie, fisica, matematica |
| Joss Fong | Frasi per l'orecchio | "Guarda questo." "Esatto." come pause mentali | Dopo un passaggio difficile |
| Saul Bass | Un simbolo, pochi elementi | Una forma grafica forte che contiene la storia | Titoli, aperture |
| Kyle Cooper | Incidenti analogici | Grana, graffi, tremolio di pellicola, scansioni vere | Dare anima, togliere "AI" |
| Disney | Anticipazione, slow in e slow out | Ogni movimento ha un piccolo contro-movimento prima; easing sempre | Sempre |
| Murch | Tagliare dove finisce il pensiero | Il taglio cade alla fine della frase, come un battito di ciglia | Sempre |
| Hitchcock | Oggetto, punto di vista, reazione | Mostrare la cosa, chi la guarda, cosa prova | Costruire suspense |
| Kuleshov | Due immagini fanno una terza idea | Accostare due immagini che da sole non dicono niente | Intuizioni, "non ci avevo mai pensato" |

---

## 3. Il ritmo in numeri

Numeri con fonte segnati (F). Gli altri sono scelte di lavoro da misurare sui nostri video.

**Corto (30-90 s, Instagram, TikTok, Shorts)**
- Aggancio nei primi 1,7-3 s. Obiettivo: oltre il 60% ancora lì a 3 s. (F, benchmark Opus)
- Cambio di inquadratura o di layout ogni 2-4 s. (F: durata media dei piani nel cinema di oggi)
- Dentro lo stesso piano, un evento visivo nuovo ogni 1-1,5 s (microanimazione, ingresso, cambio colore).
- Parole: 15 s = 35-40, 30 s = 70-80, 60 s = 125-150. Velocità 180-200 parole al minuto. (OpenMontage)
- Una pausa vera (*ma*) almeno una volta: 0,5-1 s dopo il colpo più forte.
- Finale secco. Niente coda. (MrBeast)

**Lungo (5-10 min, YouTube)**
- Il primo minuto è il più importante. Obiettivo: oltre il 60% a 30 s. (MrBeast, benchmark)
- Cambio ogni 4-8 s, con alcune tenute lunghe volute.
- Un concetto ogni 30-45 s. Velocità 150-160 parole al minuto. (OpenMontage)
- Musica che cambia o varia circa ogni 20 s. Inizio e fine del brano sono segnali di attenzione. (F, Joss Fong)
- Rilancio ogni 2-3 minuti: nuova domanda, nuovo mondo visivo, nuova musica. (MrBeast riportato, da verificare)
- Ritenzione buona per 5-10 min: 40-55%. (F, benchmark)

**Dentro ogni taglio**
- Si taglia alla fine del pensiero, non a metà frase. (Murch)
- Pause di respiro naturali tra frasi: 0,3-0,8 s. Silenzi morti oltre 1,5 s si accorciano a 0,5. (OpenMontage)
- J-cut: il suono della scena dopo arriva 0,25-0,5 s prima dell'immagine. L-cut al contrario.

---

## 4. Il suono come regista

Ordinary Folk: "l'unione di movimento e suono è magica". Per noi il suono è metà del video.

1. **Prima la voce, poi la musica, poi le ancore, poi l'animazione.**
2. **Strati:** al massimo circa 2,5 suoni nello stesso registro. Fino a 5 se divisi tra voce, musica, effetti. (Murch)
3. **Nel momento chiave si toglie.** Murch toglie tutta la musica sulla frase decisiva. Il silenzio colpisce più del boom.
4. **Tre silenzi:** di luogo (solo ambiente), psicologico (si svuota piano piano), metaforico (lo riempie chi guarda).
5. **Ogni suono importante è fatto di due:** un tono più una texture, mescolati. (Ben Burtt, la spada laser)
6. **Il whoosh parte 10-20 ms prima dell'immagine.** Il cervello sente prima di vedere. Durata 400-500 ms. (OpenMontage)
7. **Livelli:** voce in primo piano, musica 15-18 dB sotto la voce mentre parla (misurata in LUFS), effetti tra le due. Master a -14 LUFS, picco sotto -1,5 dBTP.
8. **Un battito costante** sotto i momenti di tensione (Nolan). Una variazione di musica circa ogni 20 s nei lunghi (Fong).

Per la voce sintetica: passa-alto a 80-100 Hz, più presenza a 2-5 kHz, compressione 3:1. Dettagli: OpenMontage `sound-design.md`, e l'agente **mixy** per misurare.

---

## 5. Scrivere come i maestri

- **Il finale prima del mezzo.** (Pixar 7) Sai dove arrivi, poi costruisci la strada.
- **Scheletro Pixar:** C'era... Ogni giorno... Un giorno... Per questo... Per questo... Finché alla fine...
- **Ma e quindi, mai "e poi".** Ogni frase è legata alla prossima da un "ma" o da un "quindi". (OpenMontage, Trey Parker e Matt Stone)
- **Scarta le prime cinque idee.** Le ovvie le hanno già fatte tutti. (Pixar 12)
- **Parti da zero come chi guarda.** (Fong) Nessuna parola che lui non capirebbe senza spiegazione.
- **Prima l'errore comune, poi la verità.** Chi guarda crede una cosa, tu la smonti. (OpenMontage, Muller 2008)
- **Molte bozze.** Kurzgesagt ne fa circa dodici. Noi almeno tre, lette ad alta voce.
- **Emozione vera.** Curtis: "i fatti sono veri, l'argomento è mio, l'emozione è vera". Le storie di Whyed sono vere: è la nostra forza.
- **La frase che resta.** Nike non vende scarpe, vende una frase di identità. Ogni video di Whyed ha una frase che si ricorda e si condivide.

---

## 6. Come lavorano, passo per passo (e come lo facciamo noi)

| Loro | Noi |
|---|---|
| Kurzgesagt: ricerca, 12 bozze, voce, illustrazioni, animazione | Ricerca 10-15 min, 3 bozze lette ad alta voce, voce, asset Gemini, animazione |
| Wes Anderson: animatic completo prima di girare | Animatic con voce, tavole e suoni al passo 5 |
| Miyazaki: la storia nasce disegnando l'ekonte | Lo storyboard può cambiare il copione. Va bene |
| Fincher e Baxter: tante prove, si sceglie la migliore | Per la scena chiave 2-3 versioni, si tiene la migliore guardando il render |
| Villeneuve e Walker: si monta prima senza musica | La prima passata funziona senza musica. Se non regge muta, non regge |
| Nolan e Lee Smith: il film si riguarda intero ogni settimana | Si guarda il render intero dall'inizio, non solo le scene nuove |
| Ash Thorp: se si legge in miniatura, funziona | Ogni frame chiave guardato a 160 px. Se non si capisce, è troppo |
| Kubrick: scegliere il take vale dieci volte il taglio | Il tempo va nella scelta, non nella quantità |

---

## 7. Il controllo del regista (prima di dire "fatto")

Dieci domande. Si guarda il render vero, dall'inizio.

1. Cosa sento alla fine? È quello che volevo? (Emozione 51%)
2. Nei primi 2 secondi c'è qualcosa che ferma il pollice?
3. C'è una sola idea magica, chiara, che lega tutto?
4. C'è un vuoto di curiosità aperto che si chiude tardi?
5. Il ritmo cambia? C'è almeno un *ma*, una pausa vera?
6. Un oggetto o un filo visivo attraversa il video, o sono schermate staccate?
7. Ogni taglio cade alla fine di un pensiero?
8. Nel momento più importante il suono si toglie o si apre?
9. Ogni frame chiave si legge in miniatura?
10. C'è un dettaglio artigiano che fa dire "chi l'ha fatto?" e non "è AI"?

Se una risposta è no, si torna indietro. Voto onesto: ricordati che siamo stati circa 3 punti sopra Whyed.

---

## 8. Lacune (si colmano col tempo)

Trascrizioni di Every Frame a Painting, il PDF originale MrBeast, curve di easing dei film Apple misurate frame per frame, interviste lunghe di Buck e Giant Ant.
Elenco completo in fondo a `ricerca-maestri-grezza.md`. Quando ne colmi una, aggiungi una riga qui.
