# 04 OPPORTUNITA del patrimonio di Whyed

Fase E della ricognizione WhyLife. Data: 18/11/2026. Sola lettura.
Fonti lette: direttiva del 17/11, 03-VALORE.md, 02-RELAZIONI.md, sezione 5b di 00-MAPPA.md, e due ricerche web (citate nel punto 3).
Non ho riaperto il codice e non ho aperto le singole schede. Ogni giudizio poggia su 02 e 03.

Legenda:
- [visto] provato da me nelle fasi B o C (test, file letti, curl) e riportato in 02 o 03.
- [dichiarato] viene da memorie, README o parole di Whyed. Non verificato.
- [web] letto in una ricerca web di oggi. Spesso e' testo di venditori: lo segno.

Regole rispettate: niente prezzi, niente margini, niente strategia di acquisizione, niente testi di vendita (sono fase F). Nessun file personale aperto. rick-portal-mod escluso.

---

## 1. Come ho scelto

Una opportunita e' un modo concreto di far pagare qualcuno per una cosa che esiste gia'. Non e' un progetto nuovo.

Criteri, nell ordine in cui pesano:

| Criterio | Domanda |
|---|---|
| Prove | Esiste qualcosa di provato, o e' solo codice e parole? |
| Fattibilita' | Si puo consegnare a un cliente con quello che c'e' gia'? |
| Valore | Il cliente capisce il problema e lo sente suo? |
| Tempi | Quanto manca prima di poterlo mostrare? |
| Risorse | Servono soldi, hardware, licenze o persone che oggi non ci sono? |

Cosa conta come prova, dalla piu forte alla piu debole (stessa scala di 03):
1. Un cliente vero (consegna, acconto). Peso massimo.
2. Test lanciati da me con esito scritto.
3. Sito online che risponde, file finiti con data.
4. Log di uso reale.
5. README e memorie. Solo [dichiarato]. Non alzano la priorita' da soli.

Regole che ho applicato:
- Una opportunita' senza prova di livello 1 a 3 non va tra le "pronte".
- Una licenza non risolta (JUCE, GPL, asset di terzi, condizioni dei modelli) sposta l opportunita' verso "lontana" finche' non e' chiarita.
- Il codice di altri non e' una opportunita' di Whyed. Conta solo la sua parte (integrazione, uso, dati).
- Un servizio fatto da Whyed con i suoi strumenti ha meno ostacoli di un prodotto distribuito, perche' non si distribuisce il codice.
- Una opportunita' non e' un consiglio di vendita. E' un giudizio su cosa regge.

Limite: le valutazioni sono mie, da schede. Whyed puo correggerle.

---

## 2. Mappa delle opportunita'

Quindici schede. Tipi: SERVIZIO, PRODOTTO, COLLABORAZIONE, INSTALLAZIONE (installazione personalizzata).
"Continuativo" dice se puo diventare un rapporto che dura.

### O1. Produzione audio per artisti (stem, acapella, mix, mastering, demo)
- Tipo: servizio.
- Nasce da: WhyMixy, Goya, AcapellaLab, Musica-WhyEd. Mattone: pipeline audio.
- Problema: artisti indipendenti che hanno un provino o una sessione e non riescono a portarlo a un pezzo consegnabile.
- Per chi: artisti, produttori, etichette piccole, DJ. Anche all estero (si lavora a distanza sui file).
- Esiste [visto]: 105 script collaudati su 4 brani, ricette scritte, 3 beat su 6 consegnati a un cliente vero. Acconto incassato [dichiarato in STATO, saldo non provato].
- Manca: un modo semplice di descrivere cosa si consegna; ascolti di esempio utilizzabili (con permesso degli artisti); cartella da ordinare; il saldo Goya da chiarire.
- Rischi: pedalboard e matchering sono GPLv3. Se resta un servizio che consegna file, il problema e' piccolo. Se diventa un programma distribuito, no. Campioni di terzi (KSHMR e simili) non si riusano. Errori gia' successi (durata del provino) vanno tenuti nella procedura.
- Continuativo: si. Un artista ha piu pezzi, singoli, EP. Il lavoro si ripete.
- Distanza dal vendibile: corta.

### O2. Video motion a codice per marchi, artisti, locali
- Tipo: servizio.
- Nasce da: WhyMotion (kit), SpotNightpunk, HyperFrames, voce clonata. Mattone: render video a codice.
- Problema: contenuti video curati per social, lancio di un pezzo, un locale o un marchio, senza girare niente.
- Per chi: musicisti, marchi di piccole dimensioni, locali, startup. Mercato anche fuori Sardegna.
- Esiste [visto]: 399 componenti votati su 403, spot v2 da 36 secondi per un marchio vero. BeatCut ha fatto 2 video il 23/09 con log.
- Manca: un flusso veloce e ripetibile (oggi e' lento e a mano), 2 o 3 esempi finiti che si possono mostrare, diritti di musica e font chiariti. SpotNightpunk: non so se e' stato consegnato e pagato (dubbio in 5b).
- Rischi: HyperFrames e' Apache 2.0 (ok con avviso). Remotion ha licenza propria, da riverificare. La voce e' di Whyed: per un cliente serve la voce del cliente, con consenso. Clip stock di BeatCut (328 MB) con diritti di terzi: da non usare.
- Continuativo: si, se il cliente ha una serie di uscite o contenuti. Una tantum se e' un solo spot.
- Distanza: corta, dopo aver scelto gli esempi.

### O3. Lezioni e accompagnamento sull AI per artisti e piccole attivita'
- Tipo: servizio (formazione e consulenza).
- Nasce da: lavoro freelance con artisti e lezioni AI [dichiarato, memoria 08/11], Agenti-Why, Paper, WhyMixy.
- Problema: persone creative o piccoli imprenditori che non sanno usare l AI nel loro lavoro.
- Per chi: artisti, produttori, locali, professionisti. Anche a distanza.
- Esiste: l attivita' in corso [dichiarato]. Le competenze di test e di agenti sono [visto] (WhyCode 283/283, Agenti-Why 33 agenti e 4 hook).
- Manca: un programma scritto, esempi che non contengano dati personali, e la parte fiscale (la ricerca copre le lezioni, non il rischio di abitualita': 5b).
- Rischi: fisco prima di incassare con continuita' (partita IVA). Non promettere risultati che non si possono provare.
- Continuativo: si, per natura (lezioni ripetute, aggiornamenti).
- Distanza: cortissima. E' gia' in corso.

### O4. Siti vetrina con assistente AI per piccole attivita'
- Tipo: servizio.
- Nasce da: WhyEd-Portfolio, wavescheck, WhyChat, bikegreen-reimagined, skill di design.
- Problema: una piccola attivita' ha un sito vecchio o nessuno, e non risponde alle domande dei clienti fuori orario.
- Per chi: locali, hotel piccoli, negozi, professionisti.
- Esiste [visto]: portfolio online (HTTP 200), wavescheck online (HTTP 200, guida a 233 plugin con chat). bikegreen e' un pitch per un cliente reale, online secondo i documenti [dichiarato], codice assente.
- Manca: un esempio di sito con assistente che sia suo al cento per cento (wavescheck usa marchio Waves e 229 anteprime di origine non verificata); controllo del consumo della chat (oggi senza limiti d uso, quota Groq esposta); versione nuova del portfolio solo in locale.
- Rischi: quote delle chiavi, abuso della chat, marchi di terzi, dati dei clienti (privacy).
- Continuativo: si (hosting, aggiornamenti, contenuti), ma servono costi veri, da verificare.
- Distanza: media. L idea e' semplice, manca un esempio pulito.

### O5. Assistente AI con anima e memoria su misura (gemello digitale, concierge)
- Tipo: servizio e installazione personalizzata.
- Nasce da: WhyChat (+Core), WhyAlexa, Agenti-Why, newover. Mattone: anima, memoria in MD, sogni notturni.
- Problema: un assistente che ricorda persone, preferenze e storia, non un chatbot che riparte da zero ogni volta.
- Per chi: hotel, resort, locali, brand, artisti con una comunita'. Anche all estero.
- Esiste: architettura e sicurezza di WhyChat lette in scheda (IDOR chiuso, CORS, IP hashato). Dichiarato live, test non lanciati da me. WhyAlexa: una prova vocale il 04/11, poi ferma.
- Manca: una demo unica che si veda senza dati personali; test lanciati; pulizia di memoria e identita' dai file (la repo pubblica di WhyChat contiene email e ID account: 5b alta priorita'); versione per un cliente, non per Whyed.
- Rischi: dati personali, GDPR, chiavi Groq e Gemini (piani gratuiti con limiti), Claude CLI non usabile da un cliente, cookie Amazon che scadono in WhyAlexa.
- Continuativo: si, forte. Memoria da aggiornare, modelli che cambiano, chiavi da ruotare.
- Distanza: lunga. E' il pezzo piu originale, ma il meno pulito.

### O6. Infrastruttura AI locale per aziende (privacy)
- Tipo: installazione personalizzata.
- Nasce da: WhyLocalLM, WhyObliter. Mattone: proxy porta 1235.
- Problema: aziende che non vogliono mandare dati a servizi esterni.
- Per chi: studi professionali, aziende con dati sensibili, startup. Anche all estero.
- Esiste [visto]: architettura vera, usata da 4 progetti. WhyQwen 0,5B con numeri.
- Manca: qualita' del modello finale, training 35B bloccato, nessun backup remoto, condizioni dei modelli (Gemma, Qwen, heretic, Kev-4B) non lette. Serve un PC potente: regola della RAM sempre da rispettare.
- Rischi: licenze dei modelli di terzi, hardware del cliente, costi di corrente e macchine (da verificare), concorrenza di strumenti gia' pronti.
- Continuativo: si (manutenzione, aggiornamenti dei modelli).
- Distanza: lunga.

### O7. Misura e valutazione di modelli AI
- Tipo: servizio (consulenza) e strumento.
- Nasce da: WhyObliter, WhyLocalLM.
- Problema: sapere quanto un modello rifiuta cose lecite, o segue istruzioni nascoste.
- Per chi: aziende che scelgono un modello, ricerca, sviluppatori.
- Esiste [visto]: 18/18 test, zero dipendenze npm, RISULTATI.md con date.
- Manca: README, un caso di misura reale su un modello del cliente, e verifica che esista domanda. Non ho cercato la domanda su questo tema: [da verificare].
- Rischi: e' un laboratorio di misura, non un jailbreak: va detto bene. Dati e modelli di terzi con condizioni diverse.
- Continuativo: forse (nuove misure a ogni modello nuovo). Non provato.
- Distanza: media per il nucleo, lunga come servizio.

### O8. Kit agenti e memoria (schema agente, skill, hook, STATO.md) e automazioni su misura
- Tipo: servizio (progettazione) e prodotto-kit.
- Nasce da: Agenti-Why, Lista E:\Lavori e segna.js, WhyNegotiation, WhyOffice (parte sua), Octo.
- Problema: organizzare il lavoro di un team o di una persona con agenti AI che ricordano.
- Per chi: freelance, piccoli studi, startup.
- Esiste [visto]: 33 agenti, 4 hook registrati, 3 STATO aggiornati il 17/11. Schema ripetuto in modo uguale.
- Manca: pulizia dai dati personali, una versione generica, esempi. Meta' degli agenti senza STATO. Quasi tutto WhyOffice e' codice altrui.
- Rischi: dati personali dentro agenti e memorie; skill di terzi; l abbonamento Claude non e' cedibile.
- Continuativo: si (miglioramenti, nuovi agenti).
- Distanza: media.

### O9. Plugin sul master con chat AI (WhyCremisi)
- Tipo: prodotto.
- Nasce da: WhyCremisi, WhyMixy, WhyGrooveMax, WhyMacroeconomy e WhyMicroeconomy (ricerca).
- Problema: produttori che vogliono aiuto, memoria e mastering dentro la DAW.
- Per chi: produttori e studi. Mercato mondiale, ma molto affollato.
- Esiste [visto]: 3324 controlli passati, installer, sicurezza (conferma, ripristino). Nel DAW provato solo il volume su Live 11.
- Manca: prova in piu DAW con persone vere, unire 5 copie, Mac e Linux, licenza JUCE.
- Rischi: JUCE 8 e' AGPLv3 o commerciale: per chiuderlo serve licenza (costo da verificare). Il MIT del README non basta. Consumo delle chiavi per ogni utente. Concorrenza forte di plugin affermati.
- Continuativo: si, come abbonamento, ma servono utenti e supporto.
- Distanza: lunga. La piu rischiosa come investimento di tempo. Non e' una scelta da fare ora.

### O10. Regia di dirette e registrazioni (WhyLive, WhyCam)
- Tipo: servizio e installazione personalizzata.
- Nasce da: WhyLive, WhyCam, WhyRec, Traktor e OBS [dichiarato].
- Problema: artisti, DJ e locali che vogliono trasmettere bene con poca tecnica.
- Per chi: artisti, locali, eventi.
- Esiste: infrastruttura provata a pezzi in OBS vero [dichiarato in 03 come IMV]. Nessuna diretta intera mai fatta. Chiave TikTok RTMP assente. Bot solo in codice.
- Manca: una diretta vera su piu piattaforme, test dei casi sporchi (cavo, riavvii), WhyCam non plug and play.
- Rischi: regole delle piattaforme, plugin OBS da aggiornare, audio muto dopo riavvio (gia' successo), manutenzione pesante.
- Continuativo: si, per eventi ripetuti. Ma e' lavoro di presenza.
- Distanza: media. Una sola diretta vera cambierebbe il giudizio.

### O11. Esperienza audiovisiva per locali e hotel: musica, visual, interazione
- Tipo: installazione personalizzata.
- Nasce da: O1 (audio), O2 (video), O10 (live), Aphi (mascotte), esperienza DJ e Traktor [dichiarato].
- Problema: un locale o hotel vuole un ambiente che lo distingua (serata, lobby, bar), non musica di sottofondo uguale a tutti.
- Per chi: lounge bar, hotel, resort, eventi. Anche all estero.
- Esiste: solo i pezzi. Non esiste una installazione. Non ho visto nessun visual reattivo alla musica in funzione in un locale. [da verificare]
- Manca: un prototipo (anche piccolo) e un caso reale. Vedi punto 3.
- Rischi: diritti musicali in pubblico (SIAE o equivalenti all estero), hardware del locale, presenza fisica, supporto in orari serali.
- Continuativo: forse. Contenuti stagionali e aggiornamenti, ma dipende dal cliente.
- Distanza: lunga. E' l ipotesi della direttiva, ancora senza prove.

### O12. Musica originale e catalogo per locali e contenuti (sync, colonna sonora)
- Tipo: prodotto o licenza.
- Nasce da: Musica-WhyEd, produzione con Ableton, album distribuito [dichiarato].
- Problema: contenuti e locali con musica che non ha problemi di diritti.
- Per chi: locali, hotel, video maker, marchi.
- Esiste: file di musica contati e ordinati. Non ascoltati da me [visto la conta, non il contenuto].
- Manca: scelta dei pezzi, titoli, copertine, chiarimento dei diritti (distributore, eventuale SIAE, campioni di terzi nei pezzi, tracce con parti AI). Nel mondo servizi ci sono gia' molti fornitori di musica per locali [web].
- Rischi: sample di terzi dentro i pezzi; accordi con il distributore (Amuse); problema Meta/Instagram [dichiarato]. Non scrivo qui quale servizio di musica AI e' stato usato: e' regola di Whyed.
- Continuativo: si, se diventa un catalogo con rinnovi. Non provato.
- Distanza: media. Il materiale c'e', mancano diritti e scelta.

### O13. Diagnosi hardware e ottimizzazione PC (Paper, WhyRig)
- Tipo: servizio.
- Nasce da: Paper (3 paper PC finiti), agente WhyRig, TonyHelper.
- Problema: gamer e persone con un PC che va male e non sanno perche'.
- Per chi: privati, gamer, piccoli studi. Piu B2C che aziende.
- Esiste [visto]: PDF finiti. Non letti per intero da me.
- Manca: un formato standard, privacy dei dati del PC del cliente (TonyHelper legge dati forensi: serve consenso scritto, 5b), chiavi in 8 file dei dossier da togliere.
- Rischi: responsabilita' se si consiglia un overclock sbagliato. Fuori dal target aziende della direttiva.
- Continuativo: poco.
- Distanza: corta, ma e' fuori dal focus.

### O14. Mondi con NPC che hanno anima (giochi indie, esperienze)
- Tipo: collaborazione.
- Nasce da: newover, Minecraft (mosche), FruitFly, anima e memoria.
- Problema: giochi e mondi in cui i personaggi ricordano e cambiano.
- Per chi: studi indie, creator di mondi, modder.
- Esiste [visto]: newover 95/95 test, nessun client. Minecraft: jar del 22/10 mai provato in client, repo GitHub vuota.
- Manca: un client giocabile, un video che mostri la differenza.
- Rischi: connectome FlyWire e Shiu da citare; FruitFly senza licenza, storia git divergente; Minecraft solo su questo disco, senza backup.
- Continuativo: dipende dalla collaborazione.
- Distanza: lunga.

### O15. Ricerca su coscienza e AI (WhyConsciousness)
- Tipo: collaborazione (ricerca). Non ricavi diretti oggi.
- Nasce da: WhyConsciousness, WhyCode, WhyObliter.
- Problema: contributo di ricerca originale. Le mail a ricercatori sono bozze mai inviate [dichiarato].
- Esiste: dossier di fatti, esperimenti non eseguiti. Zero risultati.
- Manca: esperimenti eseguiti. Repo pubblica con file di nome psicologico o di salute: va risolto prima di qualsiasi contatto (5b URGENTE).
- Rischi: reputazione, privacy. Valore economico non visibile.
- Continuativo: non come reddito.
- Distanza: lunga. Va tenuta come identita' e portfolio, non come fonte di ricavo.

---

## 3. Ipotesi hotel, lounge bar, strutture ricettive

Stato: ipotesi da esplorare, non decisa (direttiva, parte 6). Qui dico cosa potrebbe servire e cosa no.

### Cosa del patrimonio potrebbe servire davvero
1. Contenuti video e motion (O2). E' la cosa con piu prove: libreria votata e uno spot per un marchio vero. Un hotel o un lounge bar ha sempre bisogno di video per social, schermi e promozione. Una fonte web di un venditore dice che gli hotel cercano spesso musica e video per la promozione ma non hanno budget o ufficio licenze [web, Sonilo: https://sonilo.com/blog/industry/ai-music-for-restaurant-hospitality-marketing, testo di un venditore].
2. Sito e assistente per gli ospiti (O4, O5). Le catene grandi hanno gia' un concierge AI (Accor ALL Concierge). I piccoli e gli indipendenti sono indietro, secondo un report HVS di gennaio 2026, e il 32,4% degli indipendenti non compare nelle risposte AI contro il 4% delle catene (studio citato in un articolo di Hospitality-on) [web: https://hospitality-on.com/en/hospitality/hotel-ai-faces-customer-battle-played-out-booking e https://www.hvs.com/article/10321-AI-and-the-Next-Wave-of-Hotel-Technology]. Quindi la domanda esiste. Ma esistono gia' prodotti per indipendenti (roommaster Concierge, Visito, Asksuite) [web: https://hoteltechreport.com/news/roommaster-launches-ai-powered-concierge-solution-to-address-independent-hotel-operational-challenges].
3. Musica originale e serate con DJ (O1, O12, O11). E' la competenza piu personale. Ma la domanda reale e' per un servizio gia' organizzato: ci sono fornitori di musica per locali, anche con musica AI (Rightsify, VibeBeats, Stingray) [web: https://techedgeai.com/vibebeats-launches-ai-powered-licensed-music-streaming-platform-for-businesses-worldwide/]. Una proposta di Whyed ha senso se porta qualcosa che loro non hanno: musica sua, dal vivo, con visual su misura.
4. Visual dal vivo e regia (O10, O11). Possibile per eventi. Manca una prova.

### Cosa non regge (onesta')
- Non c'e' nessuna installazione audiovisiva fatta e funzionante. Le parti esistono separate. Non posso dire che "abbiamo gia' sviluppato una parte della tecnologia" di una installazione: possiamo dirlo del video, dell audio, della chat, non del tutto insieme. [visto: nessuna prova in 02 o 03]
- Non ci sono prove di nessun hotel o lounge bar come cliente. Nemmeno un contatto. La direttiva chiede che ogni frase sia supportata: oggi non lo sarebbe.
- WhyAlexa, Nanoleaf e TV sono scritti ma non esistono nel codice [visto in 02, fili interrotti n. 11]. Non usarli come prova per le strutture ricettive.
- Le automazioni per strutture ricettive (prenotazioni, PMS, channel manager): non esiste nessun lavoro in questo campo nel patrimonio. Sarebbe un progetto nuovo.
- Un assistente per ospiti ha bisogno di dati veri dell hotel (orari, regole, prezzi), di lingue multiple e di GDPR. WhyChat e' fatto per un caso personale.
- Un hotel di solito vuole poco rischio e un fornitore stabile. Un fornitore singolo con chiavi e abbonamenti personali e' un rischio per lui. Va risolto con una configurazione che usi i servizi del cliente.
- Il mercato dei concierge AI e' occupato da prodotti con molti soldi [web, testo di venditori]. Non c'e' un buco ovvio per un prodotto uguale. Uno spazio c'e' solo per la personalizzazione, la musica e il video.
- Una ricerca web dice che l AI music per hotel ha avuto reazioni miste: i giovani apprezzano, altri vogliono suoni familiari [web: https://dmd2.com/en/?p=18950]. Non e' una prova di domanda.

Conclusione onesta: l ospitalita' e' un settore plausibile per O2 (video), O4 (sito con assistente) e, con prototipo, O11. Non e' una porta aperta. Per aprirla serve un caso dimostrabile e una persona vera con cui parlarne.

---

## 4. Servizi possibili subito con le competenze gia' provate

Senza prezzi. Sono servizi che Whyed puo erogare oggi, perche' hanno una prova di livello 1 a 3 o competenze [visto].

| Servizio | Prova | Per chi |
|---|---|---|
| Stem, acapella, mix e mastering di un pezzo | Goya, 105 script, 4 brani [visto] | Artisti e produttori |
| Allineare una demo (voce, stem, durata) | Demo Goya [dichiarato] | Artisti |
| Video motion e spot brevi a codice | WhyMotion, SpotNightpunk [visto] | Musicisti, marchi, locali |
| Video lyric e per social di un pezzo | BeatCut, 2 video [visto] | Musicisti |
| Lezioni e accompagnamento AI | Attivita' in corso [dichiarato] | Artisti, piccole attivita' |
| Siti vetrina online | Portfolio, wavescheck [visto HTTP 200] | Professionisti, locali |
| Impostare agenti con memoria per una persona o un team | Agenti-Why [visto] | Freelance, studi |
| Diagnosi PC con paper finale | Paper, PDF finiti [visto il file] | Privati, gamer |
| Ricerca scritta e documentazione | Paper, dossier [visto] | Chi serve un documento tecnico |
| Test numerici di un modello AI su richiesta | WhyObliter [visto 18/18] | Sviluppatori, aziende |

Avvertenze comuni: prima di incassare con continuita' va chiarita la parte fiscale (5b). I pezzi con asset di terzi non si mostrano ai clienti.

---

## 5. Priorita'

Ordine per evidenza (quanto e' provato) e distanza dal vendibile.

### Pronte o quasi

| # | Opportunita' | Motivo |
|---|---|---|
| 1 | O1 Audio per artisti | Unico lavoro con un cliente vero. Pipeline collaudata. Si consegna file, quindi poca licenza. |
| 2 | O3 Lezioni AI per artisti e attivita' | E' gia' in corso. Competenza provata con test. Il rischio principale e' fiscale, non tecnico. |
| 3 | O2 Video motion a codice | Libreria ricca e uno spot per un marchio vero. Manca un flusso veloce e esempi finiti. |
| 4 | O4 Siti vetrina con assistente | Due siti online. Manca un esempio pulito e il controllo dei consumi. |
| 5 | O8 Kit agenti e automazioni su misura | Sistema vivo. Manca la pulizia dei dati personali. |
| 6 | O12 Musica originale e catalogo | Materia vera. Mancano diritti e scelta. |
| 7 | O13 Diagnosi PC | Pronta, ma fuori dal focus aziende. |

### Promettenti ma lontane

| # | Opportunita' | Motivo |
|---|---|---|
| 8 | O5 Assistente con anima e memoria | Piu originale di tutti, ma dati personali, test non lanciati, demo che non esiste. |
| 9 | O10 Regia dirette | Parti provate, nessuna diretta vera. |
| 10 | O7 Misura modelli AI | Nucleo pulito, ma domanda non verificata. |
| 11 | O6 AI locale per aziende | Architettura vera, ma licenze dei modelli, qualita' e hardware. |
| 12 | O11 Audiovisivo per locali e hotel | Ipotesi della direttiva, senza prototipo ne' cliente. |
| 13 | O9 Plugin WhyCremisi | Grande lavoro, ma JUCE, nessun utente, mercato affollato. |
| 14 | O14 NPC con anima | Forte idea, mai giocata davvero. |
| 15 | O15 Ricerca coscienza | Identita' e portfolio, non ricavi. |

Le tre in cima: O1, O3, O2. Sono le sole con una prova di livello alto e con poche licenze da risolvere. Sono anche i mattoni che i clienti capiscono (audio, video, aiuto con l AI).

Nota: 1, 2 e 3 sono per artisti e piccoli marchi, piu che per hotel. La direttiva vuole aziende con opportunita' concrete. La strada piu corta verso le aziende e' O2 (video) e O4 (sito con assistente). Nella fase F sara' una scelta di Whyed.

Collegamenti tra le opportunita': O1 + O2 insieme danno un pacchetto "pezzo finito con video" per artisti. O1 + O2 + O10 sono la base di O11. O5 e O8 condividono il mattone anima e memoria.

---

## 6. Lacune che bloccano la fase F

Da verificare o chiedere a Whyed prima di preparare demo e offerte.

1. Il saldo di Goya e' stato incassato? Senza questo, O1 non e' provata come cliente completo.
2. SpotNightpunk per Doc Beats: consegnato e pagato? Se no, O2 ha un esempio ma non un cliente.
3. Diritti dell esempio: musica Nightpunk, video Veo, font. Senza, non si puo mostrare.
4. Fisco: serve il parere di un commercialista prima di incassare con continuita' (5b). Blocca O3 e tutte le altre.
5. Repo pubbliche con dati personali (WhyConsciousness, WhyChat, WhyOffice, WhyCasino, WhyCode senza licenza). Prima di mostrare il lavoro a un cliente va deciso cosa e' pubblico. Un cliente cerchera il nome.
6. Versione vera di WhyCremisi, WhyOffice, WhyWidget. Senza, non so quale mostrare.
7. Un esempio mostrabile senza dati personali per O5 (assistente) e per O4 (sito con chat).
8. Licenze da leggere: condizioni dei modelli (Gemma, Qwen, heretic, Kev-4B), JUCE, Remotion, GPL di pedalboard e matchering se si distribuisce.
9. Costi veri di esercizio: abbonamenti e servizi che Whyed paga oggi. Senza, nessun costo di erogazione.
10. Il Mac e raggiungibile? Mancano sorgenti di bikegreen, WhyJarv, WhyEmuGBA, openclaw-dashboard.
11. Nessuna ricerca di domanda fatta per O7 (misura modelli), O6 (AI locale) e O14 (NPC con anima). Le ho solo nominate. Servono ricerche (WhyResearch) prima di dire che c'e' mercato.
12. Per l ospitalita': nessun hotel o locale e' stato verificato come cliente. Prima va deciso con Whyed se e' una strada o solo una ipotesi.
13. Serve una prova per O10: una diretta vera. Cambia il giudizio.
14. Nomi dei clienti e degli artisti negli esempi: serve il loro permesso.
15. Mercato fuori dalla Sardegna: lingua, fuso orario, fatturazione e pagamenti esteri non sono stati analizzati (la direttiva li nomina). Da fare in fase F con le persone giuste.

Per la direttiva (non passare di fase con lacune importanti): le lacune 1 a 5 sono le piu pesanti.

---

## 7. Dubbi per Whyed

1. Il saldo di Goya e' stato pagato? E SpotNightpunk, consegnato e pagato?
2. Vuoi che l ospitalita' resti una ipotesi da provare con un prototipo, o la tolgo dalle priorita'?
3. Le lezioni AI: continuano come attivita' vera? Posso contarle come servizio gia' in corso?
4. Quali esempi di lavoro puoi mostrare con il permesso delle persone coinvolte?
5. La voce clonata: solo tua, o anche per clienti con una loro voce?
6. Quali abbonamenti e servizi paghi oggi davvero (Claude, Groq, Gemini, Cloudflare, JUCE)? Servono per i costi.
7. Le repo pubbliche con dati personali: le rendi private prima della fase F?
8. WhyCremisi: e' una priorita' di tempo adesso, o resta in pausa mentre vendiamo il resto?
9. Vuoi un pacchetto "pezzo finito con video" (audio piu video) come primo esempio?

---

Fonti web usate (testi di venditori, non dati indipendenti):
- https://sonilo.com/blog/industry/ai-music-for-restaurant-hospitality-marketing
- https://techedgeai.com/vibebeats-launches-ai-powered-licensed-music-streaming-platform-for-businesses-worldwide/
- https://dmd2.com/en/?p=18950
- https://www.hvs.com/article/10321-AI-and-the-Next-Wave-of-Hotel-Technology
- https://hospitality-on.com/en/hospitality/hotel-ai-faces-customer-battle-played-out-booking
- https://hoteltechreport.com/news/roommaster-launches-ai-powered-concierge-solution-to-address-independent-hotel-operational-challenges
- https://www.asianhospitality.com/accor-s-all-concierge-furthers-trend-toward-ai/

Limiti di questa fase: non ho riaperto il codice ne' le schede, non ho verificato la domanda per O6, O7, O14. Le ricerche web mostrano offerta e opinioni di venditori, non domanda misurata. Ho scritto solo questo file.

## Correzioni dalle risposte di Whyed (18/11, file Risposte-dubbi-18-11.md)
[dichiarato] da Whyed, valgono sopra quanto scritto sopra:
- Goya: saldo non chiuso, mancano 212 euro e un beat da finire (D9).
- Spot Blood Vibe per Doc Beats: non era un lavoro pagato, non conta come cliente (D10).
- Lezioni AI: mai iniziate davvero, solo gratis a un'amica (D11). Nessun incasso da lezioni.
- Servizi a pagamento: nessuno di quelli elencati (D12). Costi fissi quasi zero.
- Tasse: le seguo io (Claude), niente partita IVA per un bel po' (D13). Vendite solo occasionali.
- Permessi: tutti i lavori fatti si possono mostrare (D14). Voce clonata usabile anche per clienti (D15).
- Esempi da mostrare: su YouTube WhyEd Archive (D19). Clienti Italia ed estero (D21).
- Hotel e lounge bar: "Boh", resta ipotesi (D17). Ricerca di mercato e Volume 1: con calma (D20, D22). WhyCremisi in pausa, ci pensa lui (D18).
- Mac vecchio: quasi andato, il grosso e su GitHub (D27). grommit era un suo agente OpenClaw (D30).
