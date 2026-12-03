# 03 VALORE del patrimonio di Whyed

Fase D della ricognizione WhyLife. Data: 18/11/2026. Sola lettura.
Fonti: 02-RELAZIONI.md, estratto delle schede (fase B), diario, direttiva del 17/11.
Non ho riaperto il codice. Ogni giudizio poggia su quello che le schede dicono.

Legenda:
- [visto] provato da me nelle fasi B o C (test lanciati, file letti, curl).
- [dichiarato] viene da memorie, README o parole di Whyed. Non l'ho verificato.

Regole rispettate: niente prezzi, niente strategia commerciale (fasi E e F), niente chiavi copiate, rick-portal-mod escluso, nessun file personale aperto.

---

## 1. Come ho valutato

Scala 1-5 per tre assi.

| Punto | Tecnico | Creativo | Commerciale |
|---|---|---|---|
| 1 | Idea o carta, quasi niente codice | Copia o spunto di altri | Nessuna domanda evidente o non vendibile |
| 2 | Prototipo che gira a tratti | Ordinato ma comune | Serve molto lavoro prima di mostrarlo |
| 3 | Funziona, ma non provato bene | Personale e curato | Mostrabile con un po' di lavoro, domanda plausibile |
| 4 | Provato con test o uso reale | Originale, con firma sua | Mostrabile oggi, domanda evidente |
| 5 | Solido, testato e usato da altri | Unico, riconoscibile | Gia usato da un cliente vero |

Cosa conta come prova, dalla piu forte alla piu debole:
1. Un cliente o un utente vero (acconto, consegna). Peso massimo.
2. Test lanciati da me in fase B o C con esito scritto.
3. Sito online che risponde (curl) o file finiti con data.
4. Log di uso reale.
5. README e memorie. Solo [dichiarato]. Non alzano il voto da soli.

Regole di correzione:
- Il codice di altri non conta come valore tecnico di Whyed. Conta solo la parte sua (integrazione, uso, dati).
- Un progetto non provato non supera 3 sul tecnico.
- Il commerciale misura la distanza dalla vendita e la domanda evidente. Non e un prezzo.
- Il progetto e in famiglia dove pesa di piu. Se sta in due, lo ripeto solo dove serve.

Limite dichiarato: i voti sono miei, da schede. Sono stime ragionate, non misure. Whyed puo correggerli.

---

## 2. Valore per famiglia

Sigle: T tecnico, C creativo, Co commerciale. Stato: FV fatto verificato, IMV implementato ma non verificato, PRO prototipo, IDEA idea non implementata.

### A. Musica e audio

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| WhyMixy + Goya (pipeline audio) | 3 | 4 | 4 | FV come metodo per un cliente vero (3 beat su 6); server MCP PRO con 1 commit | Unico lavoro con acconto incassato (212, [dichiarato] in STATO) e 105 script collaudati su 4 brani. Il saldo non e provato. Cartella disordinata. |
| WhyCremisi | 3 | 4 | 3 | IMV: 3324 controlli passati [visto], nel DAW provato solo il volume su Live 11 | Codice grosso e serio (conferma, ripristino, installer). Mai usato da una persona vera. Licenza JUCE da risolvere. |
| Musica-WhyEd | 2 | 4 | 3 | IMV come catalogo: file contati, non ascoltati; album vecchio distribuito [dichiarato] | Materia vera e ordinata. Mancano scelta pezzi, titoli, copertina. |
| WhyGrooveMax | 3 | 3 | 2 | IMV: motore misurato su wav offline, mai dal vivo | Pacchetto pronto, senza prova d uso e senza grafica. |
| BeatCut | 3 | 2 | 2 | FV: 2 video del 23/09 e log [visto], non rilanciato | Fa una cosa sola da solo. Clip stock con diritti di terzi. |
| WhyRec | 2 | 1 | 1 | IMV: un .cmd con ffmpeg | Utensile personale. |
| VST-Projects, Chimera, wavescheck | 1 | 1 | 2 | Copia vuota, codice di altri | wavescheck e in famiglia G. Gli altri due sono spunto. |

### B. Video e motion

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| WhyMotion (kit) | 3 | 4 | 4 | FV come libreria: 399 componenti votati su 403 [visto]; servizio IMV | La cosa piu ricca di materiale. Ma produrre un video intero e lento e a mano, e nessuno ha il wow pieno. |
| SpotNightpunk | 3 | 4 | 4 | Implementato: v2 renderizzata (36 s) per un marchio vero | Il lavoro piu vicino a un cliente. La v3 e solo consegnata al cloud. |
| WhyOpus55-LabSandbox | 2 | 3 | 2 | PRO: 76 mp4 in 13 cartelle | Laboratorio. Spunti, non consegna. |
| Remotion-Mac | 2 | 3 | 3 | IMV: 4 mp4 presenti, non guardati | Antenato di WhyMotion. Repo vuota. Licenza Remotion da rivedere. |
| WhyPost | 2 | 2 | 3 | IMV: 19 moduli, nessun contenuto mai pubblicato | Pipeline ampia ma mai chiusa. Rischio piattaforme. |
| Coucou-WhyNotch | 2 | 3 | 1 | IMV: exe compilato 03/10 | Asset riservati di terzi. Non vendibile. |
| WhySpidey, WhyCavalry, ypost, basement-design | 1 | 2 | 1 | PRO | Spunti. basement-design e design altrui (rischio copia). |
| HyperFrame | n.v. | n.v. | n.v. | Codice di HeyGen | Non e suo. Lo usa. |

### C. Agenti e memoria

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| Agenti-Why | 3 | 4 | 3 | IMV: 33 agenti, 4 hook registrati [visto], 3 STATO aggiornati il 17/11 | Schema ripetuto e vivo (agente, skill, hook, STATO). Meta squadra senza prove d uso. Va ripulito dai dati personali. |
| Lista E:\Lavori + segna.js | 3 | 3 | 2 | Usata ogni giorno [dichiarato] | Metodo vero. Come prodotto e personale. |
| WhyNegotiation | 2 | 3 | 2 | IMV: hook provato [visto], un solo caso, zero incassi | Impianto solido, un solo test reale. |
| WhyConsciousness | 2 | 4 | 2 | PRO: dossier fatti, esperimenti non eseguiti | Contenuto originale. Zero risultati. Repo pubblica con file personali (chiesto a Whyed). |
| WhyOffice | 2 | 3 | 2 | IMV: 38/38 test su copia [visto]; suite completa non certificata; in pausa dal 20/10 | Quasi tutto codice upstream. La parte sua e solo in parte certificata. 14 cartelle da unire. |
| Octo | 2 | 2 | 2 | IMV: 793 righe, usato fino al 05/10 | Piccolo e pulito. Senza git e README. |
| WhyWidget | 3 | 2 | 2 | IMV: exe presente, MIT | Tre versioni da chiarire. |
| WhyCode | 4 | 4 | 2 | In sviluppo: 283/283 test [visto] | Il nucleo e il migliore per disciplina. La promessa grande non esiste ancora. |
| WhyCommercialist, WhyOfferte | 1 | 1 | 2 | IDEA | Solo ricerca e promemoria. Zero codice. |
| Paper | 4 | 3 | 2 | FV: PDF finiti | Documenti finiti, valore di ricerca e di portfolio. Qualche chiave nei dossier (8 file). |
| SecondBrain | 2 | 3 | 1 | IMV: copia Mac del 19/10 | 98% e memoria di Claude. Dati personali. |

### D. Modello locale e misura

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| WhyObliter | 4 | 3 | 3 | FV: 18/18 test [visto] | Il mattone piu pulito: piccolo, zero dipendenze npm, misure con numeri. Manca README. |
| WhyLocalLM | 3 | 4 | 3 | IMV, pezzi FV (WhyQwen 0,5B con numeri) | Architettura vera, usata da 4 progetti. Qualita finale e training 35B mancano. Nessun backup remoto. |
| AI-LOCALE | 1 | 2 | 1 | PRO: carta e misure | Archivio. Erede e WhyLocalLM. |
| Open-Jev, dsh-superagent | 2 | 2 | 2 | Codice di altri, provati in locale (Open-Jev 21/22 test [visto]) | Il valore di Whyed e il piano e le prove, non il codice. |
| WhyJapan | 3 | 3 | 3 | FV: 7 test [visto], MVP testo, MIT | Pulito e onesto. Voce e microfono non verificati. |

### E. Live, stream e camere

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| WhyLive | 3 | 3 | 3 | IMV: parti provate in OBS vero, mai una diretta | Infrastruttura solida dopo molti incidenti. Manca la prova finale. Bot solo in codice. |
| WhyCam | 2 | 2 | 2 | IMV: provato a mano il 01/11 [dichiarato] | Passi manuali, non plug and play. |
| Occhio | 2 | 2 | 1 | IMV, fermo dal 06/09 | Un giorno di lavoro, tarato su un hardware. |
| CanonA2200Webcam | 2 | 1 | 1 | PRO: la via principale non funziona [visto in STATO] | Ricerca onesta, obiettivo non raggiunto. |
| NIKON | 1 | 2 | 1 | Archivio piu 5 video di test | Contiene persone: fuori da ogni pacchetto. |

### F. Assistenti vocali e chat

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| WhyChat (+ Core) | 3 | 4 | 3 | IMV: dichiarato live, test non lanciati; modifiche non committate | Gemello digitale con memoria e sogni, sicurezza lavorata. |
| WhyAlexa | 2 | 4 | 2 | IMV: prova vocale vera il 04/11, poi ferma | Catena completa scritta. Meta delle funzioni non esiste. Cookie Amazon scadono. |
| WhyJarv | 2 | 2 | 1 | IMV: fork di ethanplusai/jarvis, solo Mac | Fork da chiarire. Git corrotto. |
| WhatsAppInvio | 2 | 1 | 2 | IMV: usato a mano il 05/09 [dichiarato] | Libreria non ufficiale (Baileys). Rischio ban. |
| WhyEmuGBA | 2 | 3 | 1 | IMV: 1900 righe, un log | Idea forte, solo Mac, nessun test. |

### G. Lavoro, candidature e vetrina

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| WhyEd-Portfolio | 3 | 4 | 4 | IMV: online, HTTP 200 [visto] | Arma gia in piedi. La versione nuova (ottobre) e solo locale. |
| wavescheck | 3 | 3 | 3 | FV come sito: HTTP 200 [visto] | Guida a 233 plugin con chat. Marchio e immagini di Waves da verificare. Niente limiti d uso. |
| WhyMail | 3 | 3 | 3 | IMV, 14 test sui gate [visto il report] | Motore e database solidi. Gmail scollegato, dati fermi a luglio. |
| bikegreen-reimagined | 2 | 4 | 3 | PRO: online secondo i documenti, codice assente | Pitch fatto per un cliente reale. Non verificabile. Modello GLB riservato. |
| franco-portfolio | 1 | 2 | 2 | Una pagina HTML | Spunto: siti vetrina per freelance. |
| WhyCasino | 2 | 3 | 1 | IMV: vetrina con 50 giochi finti, nessun motore | Demo UI. Copia rotta e indietro rispetto a GitHub. |

### H. Giochi, mondi e creature

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| newover | 4 | 4 | 2 | In sviluppo: 95/95 test [visto] | Motore RPG con NPC con anima. Nessun client. |
| Minecraft (mosche) | 2 | 4 | 2 | IMV: jar 22/10, mai provato in client | Idea forte, 1673 righe. Repo GitHub vuota. |
| FruitFly | 2 | 3 | 1 | PRO | Il cuore (cervello guida il corpo) manca. Senza licenza. |
| WhyTFT | 2 | 2 | 1 | PRO: 6 partite vere su 39 file | Valore nei report manuali. Sicuro, niente botting. |
| Test-Ai | 2 | 2 | 2 | PRO: 1439 righe | Buon esempio per lezioni. |

### I. PC, hardware e ricerca personale

| Progetto | T | C | Co | Stato reale | Perche |
|---|---|---|---|---|---|
| Paper (diagnosi PC) | 4 | 3 | 3 | FV: PDF finiti | Diagnosi hardware come servizio: domanda evidente tra amici e gamer. |
| WhyZen | 2 | 2 | 1 | IMV, fermo dal 28/08 | Un giorno di lavoro. |
| Podcast | 1 | 2 | 1 | PRO solo carta (la slot e a parte) | Fermo per decisione di Whyed. |
| RuView, EdenNX2 | n.v. | n.v. | n.v. | Codice di altri | Non suoi. |

Fuori valutazione: rick-portal-mod e PortalGun (di un'altra persona), WhyLife, WhyDama, WhyAnalysis (personali, regola).

---

## 3. Valore dei componenti fondamentali

Valore = in quanti progetti sta (riuso) + se si vende da solo. Voto 1-5.

| Mattone | Riuso | Vendibile da solo | Voto | Nota |
|---|---|---|---|---|
| Pipeline audio (stem, acapella, BPM, stretch, mastering) | 5 progetti [visto] | Si, come servizio per artisti | 5 | Nata da un lavoro cliente vero. Pedalboard e matchering sono GPLv3. |
| Render video a codice (HyperFrames, GSAP) + voce clonata | 5 progetti [visto] | Si, come servizio | 5 | HyperFrames Apache 2.0. Musica e font da verificare. La voce e di Whyed: per clienti serve una voce loro. |
| Proxy locale porta 1235 | 4 clienti [visto] | Come architettura, si. Cosi com'e, no | 4 | Serve PC potente. Licenze dei modelli non lette. |
| Schema agente, skill, hook, STATO.md | Tutti gli agenti [visto cartelle] | Si, come kit dopo pulizia | 4 | Il filo che tiene insieme tutto. |
| Anima, memoria in MD, sogni notturni | WhyAlexa, WhyChat, Minecraft, newover [dichiarato] | Si | 4 | Competenza piu originale. Contiene dati personali. |
| Metodo di misura .wo | 2 [visto parziale] | Si | 4 | Piccolo, testato, zero dipendenze. |
| Coppia Groq + Gemini con fallback | circa 8 progetti [visto 5] | Come modulo | 3 | Facile da rifare. Chiavi mai copiate. |
| Trascrizione whisper | 5 progetti [visto] | Strumento interno | 3 | Standard. |
| Lista E:\Lavori + segna.js | Tutte le sessioni | Come metodo | 3 | Metodo, non prodotto. |
| Mascotte Aphi | 4 progetti [dichiarato] | Si, come marchio | 3 | Asset suo. Da proteggere. |
| Connectome FlyWire e Shiu | 2 [dichiarato] | Divulgazione | 2 | Citazioni obbligatorie. |
| Voce neurale edge-tts | 4 progetti | No | 2 | Servizio online non ufficiale. |
| ffmpeg | 10 progetti | No | 2 | Infrastruttura. Licenza della build da controllare. |
| JUCE 8 | 1 (WhyCremisi) | No | 2 | Costo di licenza se il codice e chiuso. Costo da verificare. |
| Remotion | 4 progetti, nelle copie Mac [dichiarato] | No | 2 | Licenza propria. |
| E:\Chiavi | Tutto | Mai | n.a. | Cassaforte. Un cliente ha le sue chiavi. Presente chiave in E:\Chiavi. |
| Skill di design (designo, impeccable, taste) | 5 progetti [dichiarato] | Come metodo | 2 | Alcune sono di terzi. |

Lettura: i mattoni di valore alto sono tre: audio, video, agenti con memoria. Sono quelli che i clienti possono capire.

---

## 4. Competenze dimostrate

Separo cio che ho visto da cio che e solo detto.

### [visto]
| Competenza | Progetto che la prova |
|---|---|
| Disciplina di test (scrivere e far passare suite) | WhyCode 283/283, WhyCremisi 3324 controlli, newover 95/95, WhyObliter 18/18, WhyJapan 7/7 |
| Architettura di sistemi AI locali (proxy, memoria, misure) | WhyLocalLM, WhyObliter |
| Misurare un modello con numeri e correggere | WhyObliter (RISULTATI.md con date) |
| Orchestrare agenti con hook e memoria su file | Agenti-Why (4 hook registrati, STATO aggiornati) |
| Produzione audio per cliente (stem, acapella, master) | Goya e WhyMixy (ricette e 105 script) |
| Motion design a codice con metodo e libreria votata | WhyMotion (399 componenti votati), SpotNightpunk |
| Pubblicare siti | WhyEd-Portfolio e wavescheck online |
| Sicurezza applicativa di base | WhyChat (IDOR chiuso, CORS, IP hashato; letto in scheda) |
| Gate di sicurezza e controllo della qualita | WhyMail (14 test gate) |
| Ricerca scritta e documentazione | Paper (PDF finiti), WhyConsciousness (dossier) |
| Pipeline video automatica | BeatCut (2 video del 23/09, log) |
| Onesta tecnica: documenta i fallimenti | CanonA2200 (la via principale non funziona, scritto) |

### [dichiarato]
| Competenza | Da dove viene |
|---|---|
| Produzione musicale con Ableton, album distribuito | Memorie, Musica-WhyEd (file non ascoltati da me) |
| Plugin VST3 in C++ con JUCE | WhyCremisi (provato solo il volume su Live 11) |
| Regia di dirette con OBS, audio e chat unica | WhyLive (nessuna diretta vera) |
| Assistenti vocali e bot con anima | WhyAlexa (una sera di prova), WhyChat (live dichiarato) |
| Lezioni AI e lavoro con artisti (freelance) | Memoria del 08/11 |
| Mix e mastering a livello professionale | Memorie e ricerca di mastering. Il saldo del cliente non e provato |
| Pitch per clienti reali | bikegreen-reimagined (online secondo i documenti, codice non visto) |
| Hardware e diagnosi PC | Paper (PDF visti come file, non letti per intero) |
| Venditore di lunga data | Memoria del 03/11. Non e un progetto |

Un fatto utile: le competenze con test numerici sono tutte di ingegneria del software. Quelle creative (musica, video) hanno prove come file e voti, non come clienti.

---

## 5. Manutenzione ricorrente

Regola: se un costo non e scritto da qualche parte, scrivo "costo da verificare".

| Pezzo | Cosa serve per tenerlo vivo | Fragilita | Costo |
|---|---|---|---|
| Chiavi API (Groq, Gemini, YouTube, Twitch, Gmail) | Presente chiave in E:\Chiavi. Servono rinnovi, limiti e controllo quote | Tutto ruota su E:\Chiavi. Se E: manca, nulla gira. Chiavi in 8 file dei dossier Paper (da togliere). Token nel codice di openclaw-dashboard | Costo da verificare (piani gratuiti o a pagamento non letti) |
| Abbonamento Claude CLI | Serve a WhyZen, WhyMail, WhyAlexa, WhyPost | Un cliente non puo usarlo cosi. Il controllo quota esiste in WhyMail | Costo da verificare |
| Cookie Amazon di WhyAlexa | Rinnovo periodico (alexa-cookie.json) | Scadono. Ascolto non parte col PC | Tempo di rinnovo, costo da verificare |
| Modelli locali (Qwen, Gemma, heretic, Kev-4B) | Disco, RAM, VRAM, llama.cpp aggiornato | Training 35B bloccato. Nessun backup remoto di WhyLocalLM. Condizioni dei modelli non lette. Regola RAM: mai saturare | Costo da verificare (hardware, corrente) |
| Disco E: | Backup | Un solo disco con quasi tutto. Molti progetti senza git o senza remote | Costo da verificare |
| JUCE 8 | Licenza commerciale se il plugin e chiuso | README dice MIT, non basta (da 02-RELAZIONI) | Costo da verificare sul sito JUCE |
| Remotion | Licenza Company per aziende grandi | Soglia da riverificare | Costo da verificare |
| GPLv3 (pedalboard, matchering, CHDK, Eden, obs-web-base) | Sostituire o rilasciare con sorgente se si distribuisce | Blocca la vendita chiusa | Tempo di sostituzione, costo da verificare |
| OBS + plugin (multi-rtmp, Vertical Canvas) | Aggiornare dopo ogni riavvio e misurare le barre audio | TikTok senza chiave RTMP diretta; chiave mancante | Costo da verificare |
| Servizi online non ufficiali (edge-tts, Baileys) | Controllo se smettono di funzionare | Rischio rottura o ban senza preavviso | Gratis oggi, rischio da verificare |
| Cloudflare (Workers, Pages) e Vercel | Account e limiti dei piani gratuiti | Siti online: portfolio, wavescheck, WhyChat, slot. Chat AI senza limiti d uso in wavescheck: il consumo non e controllato | Costo da verificare |
| Dipendenze npm e Python | Reinstallare e aggiornare | WhyCasino, WhyChat, WhyEd-Portfolio, newover, WhyJapan senza node_modules nella copia letta. pytest assente in alcune venv. dsh-superagent: 48 test falliti per dipendenze POSIX | Tempo, non soldi |
| Copie Mac | Recupero dei sorgenti mancanti | Grommit vuoto; public, web, app, frontend mancanti. Il Mac non e sempre raggiungibile | Tempo |
| Doppioni da unire | WhyCremisi (5 posti), WhyOffice (circa 14), WhyMail (3) | Rischio di lavorare sulla versione sbagliata | Tempo |
| Asset di terzi (campioni, font, musica, modelli GLB, marchi) | Verificare i diritti prima di mostrare ai clienti | Coucou, Waves, KSHMR e simili, clip YouTube | Costo da verificare |
| Repo senza licenza (quasi tutte le pubbliche) | Aggiungere una licenza | Per legge nessuno puo riusarle. WhyOffice e WhyConsciousness pubbliche con file personali | Tempo |

Manutenzione leggera (poco da fare): WhyObliter, WhyJapan, newover, WhyCode (zero o poche dipendenze, testati).
Manutenzione pesante: WhyLive, WhyAlexa, WhyMail, WhyPost, WhyChat (chiavi, cookie, quote, piattaforme che cambiano).

---

## 6. Classifica

### I 10 asset di maggior valore oggi, cosi come sono

Criterio: prova reale + vicinanza alla vendita. Non il potenziale.

| # | Asset | Perche oggi |
|---|---|---|
| 1 | Pipeline audio WhyMixy + Goya | Unica con cliente vero e acconto. 105 script collaudati. |
| 2 | WhyMotion kit (con SpotNightpunk) | 399 componenti votati, uno spot per un marchio vero. |
| 3 | WhyObliter | Nucleo testato 18/18, pulito, zero dipendenze. |
| 4 | WhyLocalLM | Architettura vera usata da 4 progetti. |
| 5 | WhyCremisi | 3324 controlli e installer. Non usato da nessuno. |
| 6 | Agenti-Why (schema agente, skill, hook, STATO) | Vivo ogni giorno, riusabile. |
| 7 | WhyEd-Portfolio e wavescheck | Online. Vetrina pronta. |
| 8 | WhyCode (nucleo) | 283/283 test. |
| 9 | WhyMail (motore) | Gate provati. Da ricollegare. |
| 10 | Musica-WhyEd | Album uscito e volume pronto [dichiarato]. |

Quasi dentro: WhyChat, Paper, newover, WhyJapan.

### I 5 con piu potenziale se finiti

| # | Asset | Cosa manca (solo fatti) |
|---|---|---|
| 1 | WhyCremisi | Prova in piu DAW con persone vere, unire le 5 copie, licenza JUCE, Mac e Linux. |
| 2 | WhyLocalLM + WhyObliter come infrastruttura AI locale | Qualita del modello finale, backup remoto, licenze dei modelli, README. |
| 3 | Anima, memoria e sogni (WhyChat, WhyAlexa, newover, Minecraft) | Una demo unica che si veda, pulizia dei dati personali. |
| 4 | WhyLive (con WhyCam) | Una diretta vera su piu piattaforme, chiave TikTok, bot provati. |
| 5 | WhyMotion come servizio di video | Un flusso veloce e ripetibile, voce del cliente, diritti di musica e font. |

Il potenziale e un giudizio sulla direzione, non una promessa.

---

## 7. Dubbi per Whyed

1. Il saldo di Goya e stato incassato? Serve per sapere se la pipeline audio e davvero la prima prova di valore.
2. WhyOffice e WhyConsciousness su GitHub sono pubblici. Volevi privati? Contengono file personali.
3. La versione vera di WhyCremisi: WhyCremisi-prova (DeepSeek) o quella su GitHub?
4. Il WhyWidget vivo e in E:\Dev\WhyWidget o in E:\Lavori\widget?
5. Il portfolio di ottobre (WhyPortfolio-evoluzione) e da pubblicare al posto di quello di luglio?
6. SpotNightpunk per Doc Beats: e stato consegnato e pagato? Serve a capire se e un cliente.
7. E:\Chiavi e tutta su E: o c'e altro sul Mac?
8. Il Mac e raggiungibile? Mancano i sorgenti di bikegreen, WhyJarv, WhyEmuGBA, openclaw-dashboard.
9. Quali abbonamenti e servizi paghi oggi davvero (Claude, Groq, Gemini, Cloudflare, JUCE)? Senza questi non posso scrivere costi.
10. La voce clonata: va usata solo per te o anche per clienti?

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
