# WhyOffice: lista check (01/10/2026, sera)

Tutto quello che Whyed ha detto stasera. Si spunta quando è FATTO e provato.
Visione completa: E:\Lavori\WHYOFFICE-VISIONE-01-10.md

## Base
- [ ] Ambiente dove mi muovo, creo stanze e do istruzioni piano piano
- [ ] Regola unica: ZERO difficoltà per me
- [ ] "Fammi una stanza X" con una frase sola (oggi: una voce in why/stanze.json)
- [x] Stanza vetrina con i miei video sui muri (ramo `stanze`, commit 0f1dc15)
- [ ] Vetrina: niente pioggia dentro, telecamera che non passa nei muri
- [ ] Stanze per ogni tipo di uso

## Una stanza per ogni cosa
- [ ] Ogni skill e ogni progetto ha la sua stanza con un agente che lo segue
- [ ] Stanza WhyMotion e video (cervello in E:\Dev\WhyMotion-Kit\cervello)
- [ ] Stanza modello locale, solo quando i video e WhyMotion sono completi e deterministici
- [ ] Stanza alternativa a JEV (quella pensata da Codex, da trovare in C:/Users/[utente]\AI-LOCALE)
- [ ] Stanza modello locale + JEV
- [ ] Guardiani: agenti che controllano soltanto, senza limiti di lavoro come gli altri

## Cintura, badge e classifica
- [ ] Ogni agente ha una cintura o un badge
- [ ] La cintura mostra quanto ha lavorato e quanti token ha usato
- [ ] Classifica: top efficienza e consumo
- [ ] Più premio a chi lavora più a lungo con meno token
- [ ] Usare lo strumento alternativo a JEV per spendere meno (Codex ne parla nei suoi paper su WhyOffice)

## Turni e riposo
- [ ] Ogni agente ha un limite di turno standard
- [ ] Io posso alzare o abbassare il limite di ognuno
- [ ] Oppure lo decide l'agente che segue i turni
- [ ] Chi arriva al limite va a riposo
- [ ] Restare sempre entro il 90% giornaliero e settimanale
- [ ] Codex lavora fino al 14/10 circa, poi esce dal sistema

## Agenti dipendenti
- [ ] Agente ricercatore in loop: ultime novità su LLM e modelli "system one"
- [ ] Gli agenti che non sono Claude o Codex hanno la loro API key, anche più di una
- [ ] Un piano dedicato solo a loro: tutte le API key gratuite che esistono, in fallback
- [ ] Trovare la repo (forse legata a Ollama) che raccoglie tutti i piani gratuiti

## Strumenti di Claude Code
- [ ] Mod di Claude Code: barra con credito, token e lista lavori (/plugin, skill plugin-authoring)
- [ ] Meno skill accese, solo quelle usate davvero

## Per lavorare bene insieme
- [ ] Un progetto per sessione, sessioni lunghe
- [ ] Prima di partire Claude scrive "ho capito che vuoi X"
- [ ] Claude dice "fermiamoci" quando ci sono troppe cose

## Raccolta completa confermata da Whyed il 02/10/2026

Scopo di questa sessione: raccogliere e ordinare le idee per passarle correttamente a Claude. Non avviare implementazioni sulla base di questa raccolta. WhyOffice e' ora prioritario. Continuare il progetto esistente nella sua repo, senza ripartire da zero.
Questa sezione raccoglie requisiti, non certifica realizzazioni. Le spunte precedenti restano storiche e non sono state riverificate oggi. Riferimento precedente: WHYOFFICE-VISIONE-01-10.md, da conservare.

### Ambiente e accesso
- [ ] WhyOffice diventa il punto per entrare nel mondo di Whyed, ritrovare le sessioni correnti e lavorare insieme.
- [ ] Continuare dal clone e dal ramo esistenti, nella repo dedicata WhyOffice; verificare lo stato reale prima del passaggio operativo.
- [ ] Ufficio virtuale che rappresenta il PC, con piu' piani e stanze collegate alle cartelle.
- [ ] Muoversi fisicamente nell'ufficio e teletrasportarsi tra le stanze.
- [ ] Stanze costruite anche dagli agenti stessi; ambiente realistico e vista 3D quando utile.
- [ ] Uso ottimizzato anche su iPad.
- [ ] Mini mascotte Aphi nell'ufficio, riprendendo la specifica approvata.

### Sessioni e dipendenti
- [ ] Sessioni vere rappresentate da dipendenti visibili, ciascuno con badge della propria sessione.
- [ ] Sessione principale e subagenti riconoscibili; tavoli per organizzare il lavoro, comunicazione tra tutti, appunti e cose messe da parte.
- [ ] Codex presente e capace di muoversi come gli altri finche' disponibile; previsione di Whyed: fino al 14/10 circa, poi continuita' con gli altri.
- [ ] Pochissimi Opus per le sessioni principali, pochi Sonnet, piu' Haiku; Gemini e Groq per i lavori dei dipendenti.
- [ ] Piani dedicati a Gemini e agli altri dipendenti API; agenti che lavorano insieme ad altri agenti.
- [ ] Ruoli dedicati: ricercatori, costruttori di stanze, guardiani, ottimizzatori token e altri ruoli futuri.

### Identita' e comportamento
- [ ] Struttura ispirata a un agente OpenClaw sviluppato, con tutti i file, ricostruiti per WhyOffice; cartella propria per ogni agente.
- [ ] Personalita' ed emozioni rappresentate, decisioni contestuali anche mediante ricerca; riferimento narrativo: Her.
- [ ] Riprendere gli studi precedenti sulle versioni stocastiche e non deterministiche, con lavoro deterministico e agenti consapevoli del proprio ruolo di AI.
- [ ] Agenti capaci di riconoscere segnali del nervosismo di Whyed, avvicinarsi e fare domande; definire comportamento concreto senza presentare stati emotivi simulati come fatti dimostrati.
- [ ] Statistiche, stanchezza legata ai token, paga mensile e ricompense rappresentate per ogni dipendente; definire cosa rappresentano i valori.
- [ ] Voce propria per ogni agente; valutare Edge TTS e voci italiane, e voci di altre lingue.
- [ ] Possibilita' di chiamate, messaggi fuori dall'ufficio ed email; annotare come capacita' desiderate, nessun invio autorizzato da questa checklist.

### Ufficio personale e stanze
- [ ] Ufficio personale di Whyed con statistiche di tutti i dipendenti e telecamere sulle stanze virtuali.
- [ ] Quadro al muro con usage, consumo e risparmio token misurato.
- [ ] Zona tranquilla e stanza segreta con accesso ai file.
- [ ] File e contenuti visualizzati come quadri HTML interagibili, per rendere tutto visibile e utilizzabile.
- [ ] Stanze per progetti, skill e usi specifici; conservare Vetrina, WhyMotion e gli altri collegamenti gia' raccolti.
- [ ] Stanza per imparare lingue: esempio giapponese, insegnante con voce giapponese, lezioni e altri studenti virtuali.

### Revisione e comunicazione
- [ ] Casella dove gli agenti depositano problemi, cose che non vanno, belle scoperte e cose da comunicare.
- [ ] Whyed rivede le segnalazioni una per una.
- [ ] Codex/Claude possono segnalare dentro l'ufficio che ci sono troppe cose o troppi agenti; far evolvere anche le sessioni da questa esperienza.

### Token, turni e ricompense
- [ ] Badge o cintura mostrano durata del lavoro e token utilizzati.
- [ ] Leaderboard con efficienza e consumo; premi per lavoro utile svolto piu' a lungo con meno token. Da definire come misurare utilita', qualita' e risparmio senza premiare il solo tempo trascorso.
- [ ] Limite standard per ogni agente, modificabile da Whyed o dall'agente responsabile dei turni.
- [ ] Agenti di lavoro a riposo al raggiungimento del limite; guardiani con regole distinte, senza considerarne nullo il consumo.
- [ ] Obiettivo di rientrare entro il 90% giornaliero e settimanale; definire finestre effettive, provider e margine di riserva.
- [ ] Turni mattutini e serali, lavoro anche in assenza di Whyed.
- [ ] Agenti dedicati a compressione e ottimizzazione continue, coerenti con il nostro modo di lavorare e senza perdere informazioni.
- [ ] Ritrovare gli studi e i paper Codex per WhyOffice su JEV o strumento alternativo, prima di scegliere come usarlo per ridurre token.

### API e ricerca continua
- [ ] Ogni dipendente API diverso da Claude/Codex ha la propria chiave, anche piu' di una se serve; verificare possibilita' dei provider e custodia in E:\Chiavi, senza chiavi nei documenti.
- [ ] Piano dedicato alle API gratuite e fallback tra provider e modelli disponibili.
- [ ] Identificare la repo ricordata da Whyed, forse legata a Ollama, che raccoglie piani API gratuiti e fallback; non scegliere un nome per supposizione.
- [ ] Valutare creazione e salvataggio delle chiavi Gemini anche dal browser, quando si passera' all'implementazione autorizzata.
- [ ] Ricercatore con ciclo continuativo sulle novita' di LLM, engineering e modelli System One; e' un esempio di ruolo, non l'unico.
- [ ] Verificare disponibilita' e quote reali Gemini/Groq: 'infinite' e' un'aspettativa espressa, non un dato verificato.
- [ ] Verificare i modelli disponibili e il nuovo Haiku quando annunciato/rilasciato; questa raccolta non conferma un'uscita.

### Addestramento futuro
- [ ] Stanza per fine tuning e allineamento di ciascun agente, anche degli aspetti psicologici/personali rappresentati.
- [ ] In una fase successiva, modello locale interno per funzioni base e orchestrazione.
- [ ] Modello locale che coordina l'addestramento delle componenti e reinforcement learning.
- [ ] Motori separati, coordinati da un unico ambiente WhyOffice.

### Passaggio a Claude
- [ ] Consegnare requisiti e decisioni senza perdere dettagli, distinguendo implementato, desiderato e da verificare.
- [ ] Recuperare gli studi gia' fatti, lo stato della repo e dei rami; mantenere l'ordine di implementazione precedente come proposta di Claude, non come nuova decisione di Whyed.
- [ ] Conservare anche i punti precedenti su barra credito/token/lista lavori, skill attive solo se usate, un progetto per sessione e dichiarazione iniziale di comprensione.
## Nuove idee: quadri, pause, editing e sperimentazione (02/10/2026)

Metodo della raccolta: Whyed manda idee anche sparse. Per ogni messaggio capire e conservare il concetto desiderato, collegarlo alla visione esistente e prepararlo per Claude, senza trasformare ipotesi nostre in decisioni sue.

- [ ] Quadri come esposizione interagibile di lavori di altri agenti, risultati, codice e contenuti interessanti da mostrare.
- [ ] Durante le pause gli agenti possono scegliere liberamente cosa fare, compreso guardare i quadri e scoprire il lavoro altrui.
- [ ] Collegare questa liberta' alla pausa dopo un periodo di lavoro e alla stanchezza rappresentata dell'agente; non e' un'attivita' obbligatoria durante il riposo.
- [ ] Conservare accanto ai quadri la chart/classifica dei dipendenti gia' descritta: consumo, efficienza e top tier.
- [ ] Sistema di editing interno a WhyOffice per preparare e montare contenuti dell'ufficio.
- [ ] Possibilita' futura di mettere WhyOffice in live/streaming e realizzare video delle attivita' e delle stanze; nessuna pubblicazione richiesta ora.
- [ ] Stanze create con spazi dedicati a esperimenti e ad altri usi, da definire man mano con Whyed.

Concetto da passare a Claude: l'ufficio e' anche un ambiente di esplorazione e scambio durante le pause. I quadri fanno circolare risultati e idee; editing e spazi sperimentali permettono in futuro di raccontare e sviluppare quello che succede nell'ufficio.
## Critiche dopo la prova di Whyed (02/10/2026)

Feedback diretto di Whyed, non misurazioni tecniche di Codex. Il fatto che il progetto sia all'inizio non riduce la gravita' dei problemi riscontrati.

- [ ] Prestazioni: Whyed descrive WhyOffice come molto lento e molto laggoso, ripetutamente. Riprodurre il problema sul dispositivo effettivamente usato e misurare le cause prima di dichiararlo risolto; dispositivo e causa non ancora identificati in questa raccolta.
- [ ] Aderenza alla visione: nella prova attuale Whyed non riconosce il WhyOffice desiderato, cioe' l'ambiente per entrare nel suo mondo e nel sistema locale del suo PC.
- [ ] Rapporto con le repo: il feedback contrappone l'impostazione attuale legata alle repo al proprio sistema locale. Conservare questa distinzione; la formulazione esatta del rapporto con le repo resta da chiarire, senza inventare dettagli.
- [ ] Nel passaggio a Claude mettere in evidenza queste critiche di utilizzo: fluidita' e aderenza al sistema personale sono problemi fondamentali, non piccoli ritocchi grafici. Proposta Codex: affrontarli prima di espandere le funzioni; non e' ancora un ordine di implementazione confermato da Whyed.

Parole originali di Whyed:
> Critiche pesanti dopo la prova capisco che é all’inizio, ora come ora Whyoffice non c’entra niente come di fatto perché più onesto per le repo più tosto che il sistema locale mio. A parte il fatto che sia molto molto lento e laggoso a merda molto laggoso
## Comprensione per Claude e lettura della chat condivisa (02/10/2026)

Fonte esterna letta nel browser: https://chatgpt.com/share/6abee758-7ec4-83ed-8ad3-1854069cdc7d
Titolo: Idee ufficio virtuale AI. Sono visibili 7 messaggi dell'utente e le relative risposte, fino alla richiesta di 5 varianti. Letto il testo completo disponibile nell'albero di accessibilita', senza tagli dei messaggi. Gli allegati e i dettagli delle immagini non sono stati esaminati visivamente. Non e' una verifica dei file grafici originali.

### Mandato di questa sessione
Whyed ha fermato il lavoro operativo di Claude e ha chiesto a Codex di aiutarlo nella comprensione di cosa vuole esattamente, usando anche domande e richieste della chat ChatGPT. Preparare il passaggio; non costruire funzioni, non generare loghi e non inviare messaggi a Claude sulla sola base della lettura.

### Il concetto centrale, ricostruito dalle richieste dirette a Codex
WhyOffice deve permettere a Whyed di entrare nel proprio mondo di lavoro sul PC. L'ufficio e' il modo visibile di ritrovare e usare sessioni correnti, agenti, cartelle, lavori, risultati e strumenti. Le stanze, i piani, i tavoli e i dipendenti devono rappresentare e consentire il lavoro effettivo. La repo e' la casa del software, mentre l'ambiente deve riguardare il sistema personale di Whyed. La sua frase critica sulle repo e' ancora da precisare; non attribuirgli dettagli ulteriori.

Richieste gia' espresse, da mantenere insieme:
1. Sessioni principali e subagenti diventano dipendenti identificabili con badge, ruolo, modello, cartella, voce, statistiche e limiti propri. Opus pochi, Sonnet pochi, Haiku e provider API per tanti lavori.
2. L'ufficio rappresenta il PC con stanze collegate alle cartelle, piu' piani, teletrasporto, spazi per progetti e skill. Deve essere usabile anche su iPad. Riprendere il progetto esistente.
3. Tutti possono collaborare e comunicare, lasciare appunti, mettere da parte problemi e scoperte. Whyed ha un ufficio personale con osservazione delle stanze e revisione delle segnalazioni una alla volta.
4. I quadri sono accessi interagibili a lavori, codice, risultati e altri contenuti. Durante le pause gli agenti possono scegliere di esplorarli, come scambio e scoperta del lavoro altrui. Non rendere la pausa un compito obbligatorio.
5. Badge/cinture, classifica e quadro usage rendono visibili durata, consumo, efficienza e risparmio. Turni e riposo rispettano limiti individuali e quote complessive; i guardiani hanno un ruolo distinto. Qualita', lavoro utile e riferimento del risparmio vanno definiti, non inventati.
6. L'identita' degli agenti riprende gli studi precedenti e una struttura tipo OpenClaw, con personalita', memoria e comportamenti contestuali. La rappresentazione di emozioni/stanchezza e il desiderio di agenti coscienti di essere AI sono parte della visione, non prova di coscienza o emozioni reali.
7. Editing interno, video e streaming sono capacita' future per raccontare l'ufficio; stanze sperimentali e didattiche permettono altri usi, incluso imparare il giapponese.
8. Ricerca continua, compressione coerente e ottimizzazione dei token sono ruoli dedicati. In futuro: modello locale, fine tuning, allineamento, reinforcement learning e componenti separate orchestrate nello stesso ambiente.
9. API, fallback gratuiti, Edge TTS, modelli annunciati, JEV/alternativa e paper precedenti richiedono verifica. Non trasformare la parola 'infinite' in una garanzia tecnica.

### Cosa ha mostrato la prova di Whyed
La lentezza e il lag sono molto gravi secondo il suo uso diretto. L'ambiente attuale non gli restituisce ancora il proprio sistema locale. Non compensare questi problemi con altre stanze o una descrizione del futuro. Proposta Codex per il passaggio: rendere espliciti i due problemi prima di concordare la prossima fase. Non e' un ordine nuovo gia' approvato.

### Le richieste effettive nella chat condivisa, in ordine
1. 'Ti chiedo cosa si potrebbe aggiungere come idea per un ufficio virtuale di agenti ai', con allegato IMG_0324.jpeg.
2. 'Figo Claude perderà con le Inez questo ma ok io parlavo del logo'. Chiarimento decisivo: la domanda riguardava il logo, dopo una risposta di ChatGPT sulle funzioni dell'ufficio. Non interpretare il solo 'Figo' come approvazione di tutte quelle funzioni.
3. 'Vai crealo e con sfondo trasparente ovviamente così lo prende Claude diretto'. Richiesta di una variante del logo, utilizzabile da Claude e con trasparenza.
4. 'No fallo normale o comunque non mi piace sta idea é anti estetico'. La proposta appena generata viene respinta; la direzione dei micro-nodi non va trattata come scelta definitiva.
5. 'Prova a metterci una testolina dell’agente che sbircia dall’angolo tra why e Office'. Posizione desiderata: una testa che sbuca tra le due parti del marchio.
6. 'Più minimal e mettici aphelios la mia mascotte che é quello più figo dell’ufficio la testolina che sbuca bellino', con allegato IMG_1408.jpeg. Il personaggio e' Aphelios, non un agente generico. Conservare la sua identita' approvata.
7. 'L’hai rappresentato male aphelios poi mi sembra in una posizione sbagliata non so… fai tipo 5 versioni'. Critica a fedelta' e posizione della mascotte; richiesta di 5 varianti. Nella copia letta non c'e' una successiva scelta approvata.

### Checklist del logo derivata dalla chat
- [ ] Recuperare il riferimento di Aphelios gia' approvato e confrontarlo con l'allegato della chat prima di qualsiasi produzione.
- [ ] Conservare il logo principale esistente e lavorare sulla variante con Aphelios, senza sostituire il marchio approvato sulla base di questa discussione.
- [ ] Variante minimale con la testolina di Aphelios che sbuca nell'angolo tra 'why' e 'Office'.
- [ ] Correggere fedelta' del personaggio e composizione della posizione, entrambe criticate da Whyed.
- [ ] Recuperare/esaminare le 5 varianti richieste prima di decidere se serve una nuova generazione; qui non e' stata scelta nessuna variante.
- [ ] Mantenere la richiesta di sfondo trasparente per il file destinato a Claude; verificarla sul file originale, non dedurla dall'anteprima.
- [ ] La direzione con micro-nodi e collegamenti AI proposta da ChatGPT e' stata respinta dopo la generazione. Non riproporla come approvata.

### Idee di ChatGPT, da non confondere con richieste di Whyed
La prima risposta contiene 12 proposte: piani per reparti, postazioni con dettagli, stati visivi, meeting room, brain room, scrivania per approvazioni, control room, agent builder/HR, badge di autorizzazione, archivio fisico, incident room e lavoro fuori orario. Aggiunge replay della giornata, una struttura manager-specialisti-strumenti e assegnazione automatica del lavoro dall'obiettivo.
Alcune si sovrappongono a richieste dirette gia' raccolte (badge, stanze, statistiche, autonomia, turni). Le altre restano proposte di ChatGPT, non decisioni nuove. Anche lo stile brutalist/corporate suggerito da ChatGPT non e' stato approvato da Whyed in questa chat. Questa registrazione non avvia l'implementazione di nessuna proposta.

### Traduzioni operative ancora da concordare
- 'Stocastici fuori dal lavoro, deterministici mentre lavorano': recuperare gli studi e definire con Whyed cosa deve essere ripetibile, controllabile e verificabile. Non promettere determinismo del modello senza precisarne il significato.
- 'Uguale al mio PC': definire quali cartelle, sessioni, strumenti e operazioni debbano essere rappresentati per primi. Non limitare implicitamente il mondo ai repository.
- 'Realistico': recuperare riferimenti visivi e di comportamento; non confonderlo automaticamente con grafica pesante o fotorealismo.
- 'Risparmio': scegliere un confronto misurabile. 'Quanto avrebbe speso Opus' nel piano di Claude e' una proposta di metrica, non un risparmio gia' dimostrato.

### Ascolto della chat
Il link aperto mostra una copia condivisa. Nelle schede Chrome disponibili non e' stata trovata la chat originale con lo stesso titolo, solo questa copia. Non e' stato dimostrato che il link si aggiorni con i nuovi messaggi. Per seguire la discussione serve una copia aggiornata, il contenuto dei nuovi messaggi o l'accesso alla scheda originale quando disponibile. Non dichiarare ascolto continuo gia' attivo.
## Raccolta per categorie e riserva delle idee GPT (02/10/2026)

Richiesta diretta di Whyed: tenere da parte anche le idee di GPT, perche' alcune sono carine e complementari alle sue; aggiornare la raccolta man mano che continua a parlare. Non eliminarle solo perche' non sono ancora approvate.
Per ogni idea conservare: autore (Whyed/GPT/Codex), concetto, categoria, collegamenti, stato (richiesta, proposta da valutare, approvata, scartata, da chiarire, verificata), fonte e successive correzioni. Una proposta resta proposta fino a una scelta di Whyed. La stessa idea collegata a piu' temi non diventa piu' lavori duplicati.

### Indice delle categorie della visione di Whyed
1. Mondo personale e accesso: PC, cartelle, piani, stanze, teletrasporto, iPad, programma dedicato.
2. Sessioni e collaborazione: sessioni vere, subagenti, tavoli, ruoli, comunicazione e badge sessione.
3. Identita' dei dipendenti: personalita', memoria, file propri, voci, comportamenti, pause e turni.
4. Controllo e comunicazione: ufficio personale, telecamere virtuali, statistiche, casella, messaggi e chiamate.
5. Costi e risorse: token, quote, usage, efficienza, leaderboard, cinture, ricompense e compressione.
6. Quadri e conoscenza: risultati, codice, lavori altrui, archivio e scoperta libera durante le pause.
7. Stanze e attivita': progetti/skill, esperimenti, zona tranquilla, lingue e didattica.
8. Modelli e infrastruttura: Claude/Codex, Gemini/Groq, API personali, fallback, ricerca, modello locale e addestramento futuro.
9. Racconto dell'ufficio: editing interno, video e streaming.
10. Identita' visiva e usabilita': logo/Aphi, riferimenti approvati, fedelta' della mascotte, fluidita' e critica al lag.
Le sezioni precedenti contengono i requisiti dettagliati. Questo indice li collega, non li sostituisce e non ne cambia lo stato.

### Riserva GPT: ambiente, reparti e conoscenza
- [ ] [GPT, da valutare] Piani organizzati per reparti: ingresso/inbox; creativo per grafica, video e musica; sviluppo per coding/GitHub/Vercel; ricerca per web/documenti/analisi; operations per automazioni/task; direzione per orchestratori; seminterrato per server/modelli locali/MCP/database. Complementare ai piani e alle stanze chiesti da Whyed, organizzazione precisa non scelta.
- [ ] [GPT, da valutare] Spostamenti che reagiscono al lavoro reale: ricerca nell'area Research, collaborazione in meeting room, richieste di approvazione sulla scrivania di Whyed.
- [ ] [GPT, da valutare] Archivio fisico: documenti, progetti, brand kit, reference, conversazioni e knowledge base come scaffali o cartelle; agenti che vanno a recuperare informazioni. Collegato a quadri e cartelle di Whyed.

### Riserva GPT: collaborazione e orchestrazione
- [ ] [GPT, da valutare] Meeting room: trascinare piu' agenti nella stanza, dare un obiettivo, dividere i compiti e ottenere un unico risultato.
- [ ] [GPT, da valutare] Brain room distinta: proposte indipendenti degli agenti e sintesi finale delle migliori idee, per creativita', codice e decisioni.
- [ ] [GPT, da valutare] Gerarchia Whyed, manager, specialisti, strumenti; manager che coordinano gli specialisti.
- [ ] [GPT, da valutare] Assegnazione automatica: Whyed comunica il risultato desiderato e l'ufficio decide chi deve lavorarci.

### Riserva GPT: controllo e autonomia
- [ ] [GPT, da valutare] Postazione cliccabile con task, modello, strumenti, memoria/contesto, token/costo, durata, output e prossimo passo. Complementare alle statistiche dei dipendenti.
- [ ] [GPT, da valutare] Stati leggibili senza aprire pannelli: disponibile, lavoro in corso, attesa di altro agente, approvazione richiesta, errore/blocco, completato. I colori suggeriti da GPT non sono una scelta grafica approvata.
- [ ] [GPT, da valutare] Scrivania centrale con solo cio' che richiede Whyed: approvare, rifiutare, cambiare, chiedere all'agente, prendere il controllo. Il resto procede nei limiti dell'autonomia autorizzata.
- [ ] [GPT, da valutare] Control room con agenti attivi, coda, automazioni, CPU/GPU, token, API, spesa, errori e servizi. Complementare all'ufficio personale e al quadro usage.
- [ ] [GPT, da valutare] Agent builder/HR: creare dipendenti scegliendo ruolo, modello, personalita' lavorativa, strumenti, accessi, conoscenze, budget e autonomia.
- [ ] [GPT, da valutare] Badge come autorizzazione: distinguere leggere, modificare, pubblicare o eseguire azioni che richiedono approvazione. Complementare al badge sessione, ma e' una funzione diversa.
- [ ] [GPT, da valutare] Incident room temporanea per sito offline, build fallita, API rotta o vulnerabilita'; tecnici al lavoro e sequenza degli interventi visibile.

### Riserva GPT: continuita' e racconto
- [ ] [GPT, da valutare] Lavoro fuori orario su task autorizzati e riepilogo al ritorno: completato, cambiato, richiede attenzione. Collegato ai turni chiesti da Whyed.
- [ ] [GPT, da valutare] Replay accelerato della giornata: ricerca, passaggio a design, implementazione, controllo, correzione. Ricostruzione degli eventi di lavoro registrati, non accesso a pensieri privati o ragionamento nascosto. Complementare a video, streaming e comprensione del lavoro.

### Riserva GPT: logo e stile, conservata con le correzioni di Whyed
- [ ] [GPT, da valutare] Interpretazione del simbolo come porta, ufficio e W architettonica.
- [ ] [GPT, direzione respinta dopo la generazione] Micro-nodi collegati nelle pareti/parte superiore. Conservare come storia della proposta; Whyed ha poi detto che il risultato non gli piaceva ed era antiestetico.
- [ ] [GPT, da valutare] Linee sottili tipo nodo/circuito nella parte alta della porta.
- [ ] [GPT, da valutare] Porte successive in profondita' per rappresentare piu' stanze/agenti.
- [ ] [GPT, da valutare] Puntino della i di Office usato come nodo collegato ad altri punti.
- [ ] [GPT, da valutare] Piccolo simbolo di prompt > integrato nella geometria.
- [ ] [GPT, da valutare] O di Office come anello con segmenti/nodi.
- [ ] [GPT, da valutare] Forma superiore come flusso input, agenti, output.
- [ ] [GPT, da valutare] Lettere A e I nascoste nella geometria dell'edificio.
- [ ] [GPT, da valutare, non regola di Whyed] Evitare cervelli, robot, chip e simboli AI stereotipati. Non usare questo suggerimento per annullare la successiva richiesta diretta della testa di Aphelios.
- [ ] [GPT, da valutare] Stile monocromatico corporate/brutalist anni 90 e spazio architettonico 3D pulito. Non sostituisce i riferimenti o lo stile approvati da Whyed.

### Stato dell'ascolto
Ultimo controllo della copia condivisa: sempre 7 messaggi utente, ultimo 'fai tipo 5 versioni'. Nessun messaggio nuovo osservato. Conservare ogni nuova domanda, risposta GPT e scelta appena accessibile. Non promettere aggiornamenti automatici del link o un monitoraggio in background non realmente attivo.
## Chiarimento definitivo sul ruolo della repo e sviluppo della specifica (02/10/2026)

Richiesta diretta di Whyed: continuare lo sviluppo e approfondire come indirizzare Claude; 'la repo e' una base almeno per l'ambiente 3d'.
Questo risolve l'ambiguita' registrata nella critica sulle repo: conservarne ambiente e componenti, collegandoli al sistema personale di Whyed. Il mondo non si limita a GitHub o ai nuovi worker assunti nell'ufficio.

- [x] Codex ha preparato e verificato una specifica approfondita in E:\Dev\WhyOffice\why\01-SPECIFICA-WHYOFFICE.md, con richieste, proposte tecniche, evidenze locali e criteri di prova. Questa spunta riguarda la preparazione del documento, non l'implementazione del prodotto.
- [x] Codex ha aggiornato l'ingresso di E:\Dev\WhyOffice\why\PIANO.md per indirizzare Claude; piano precedente conservato nel testo e in why\MATERIALE.
- [ ] Validare la proposta della prima dimostrazione: sessione gia' aperta, badge e subagente reale, cartella non Git, quadro con risultato, identita' dopo riavvio e consumo senza doppio conteggio.
- [ ] Implementare e provare questa parte nel progetto esistente, insieme al recupero della fluidita' sul percorso reale. Nessuna correzione del lag viene dichiarata da questa analisi.

Evidenze importanti: la base supporta una cartella locale con repo opzionale; i consumi Claude includono gia' i subagenti; gli hook attuali sono legati ai worker registrati e non rappresentano automaticamente tutte le sessioni esterne. Le scelte tecniche dettagliate e l'ordine delle parti sono proposte Codex, da validare, non nuove richieste attribuite a Whyed.
## 100 idee complementari, comprensione e 30 revisioni (02/10/2026)

Whyed ha chiarito che la sua visione e' gia' chiarissima: le nuove idee devono approfondire la comprensione, restare compatibili e non sostituirla.
- [x] Preparata e verificata la raccolta E:\Dev\WhyOffice\why\02-IDEE-COMPLEMENTARI.md: 100 proposte Codex, 10 categorie, nessuna implementazione o nuova decisione attribuita a Whyed.
- [x] Selezione da 120 candidate: 20 escluse con motivazione.
- [x] Applicati 30 passaggi tematici (3 giri sulle 10 categorie), con 100 revisioni prima/dopo complessive, una per idea. Non sono 30 agenti o test del prodotto, ne 30 riscritture di ogni singola idea.
- [x] Traccia in why\MATERIALE\02-IDEE-REVISIONI-20261002.json, bozza e scarti in why\MATERIALE\02-IDEE-BOZZA-20261002.json; rimando selettivo nel PIANO di Claude.
- [ ] Valutare le proposte quando servono al lavoro scelto da Whyed. Non trasformare automaticamente la raccolta in 100 lavori da eseguire.
Le precedenti idee GPT rimangono conservate nella loro sezione. Le spunte di questo blocco certificano documentazione e revisione, non funzioni costruite.
## Precisazione di Whyed: colloqui e telefono interno del gioco

Fonte: richiesta diretta di Whyed del 02/10/2026. Requisito confermato, non proposta di Codex.

- Quando un dipendente viene nell'ufficio personale per comunicare qualcosa, Whyed lo fa sedere davanti a se e discute con lui. La visita deve diventare un colloquio interattivo, con risposte e chiarimenti.
- In alternativa alla visita, il dipendente puo inviare messaggi o chiamare Whyed sul telefono interno del gioco.
- Il telefono del gioco puo ricevere risultati, screenshot e qualunque altro materiale pertinente alla comunicazione.
- Questi canali fanno parte dello stesso ufficio: presenza fisica virtuale, messaggio e chiamata sono modi diversi di parlare con lo stesso dipendente.

Traduzione proposta per Claude, da distinguere dal requisito: collegare colloquio, chiamata, messaggi e allegati all'identita del dipendente e al lavoro/sessione di origine; poter aprire un risultato mentre se ne discute; usare riferimenti ai materiali originali. Il telefono interno richiesto qui non implica l'invio verso numeri reali.

Stato: requisito raccolto nella lista ufficiale; funzione ancora da implementare e provare.

## Correzione di comprensione e approfondimento dopo il feedback di Whyed

Fonte: Whyed ha ricordato che comunicazione e chiamate erano gia state scritte, e ha chiesto di controllare bene, superare 100 se utile e rendere le indicazioni meno blande. La visione e sua e resta il criterio; non misurare la qualita dal numero di suggerimenti o di loop dichiarati.

Correzioni da mantenere nel passaggio a Claude:
1. Il colloquio e un incontro continuato: Whyed fa sedere il dipendente davanti a se e discute. Un messaggio di stato non realizza questa richiesta.
2. Messaggi e chiamate erano gia nella visione iniziale. Il telefono del gioco e la successiva precisazione del canale interno, con risultati e screenshot. Non cancellare il desiderio precedente di comunicare anche oltre l'ufficio; i collegamenti esterni restano da definire, nessun invio e autorizzato qui.
3. Dipendente, sessione, turno, lavoro e presenza sono distinti ma collegati. Una nuova sessione non deve costringere a ricreare la persona; una persona persistente non dimostra che il vecchio processo sia ancora vivo.
4. La pausa e libera. Lettura di quadri, passeggiate e incontri sono possibilita, non mansioni obbligatorie. Il costo di un'eventuale esplorazione cognitiva si distingue dal riposo.
5. I quadri partecipano alla vita dell'ufficio: consultazione, dialogo con l'autore, ispirazione e riuso. Una parete di miniature non realizza da sola questa esperienza.
6. Personalita e scelte contestuali possono variare. Gli impegni assunti, l'attribuzione dei file, i limiti e i controlli delle azioni devono restare affidabili. Non promettere determinismo assoluto di una generazione LLM.
7. La richiesta di lavoro utile piu lungo con meno token va conservata. Misurare qualita e correzioni serve a renderla significativa; non sostituirla con una classifica della sola velocita.
8. I guardiani devono restare disponibili con regole proprie; non sono gratuitamente attivi. Controlli basati su eventi e regole possono ridurre chiamate, senza simulare controlli mai avvenuti.
9. L'ambiente 3D e esplicitamente desiderato per WhyOffice. Le preferenze generali per grafica piatta non autorizzano a sostituire il mondo richiesto; i dettagli visivi approvati restano da rispettare.
10. La crescita riguarda competenze e relazione, con memoria, prompt, strumenti ed eventuali pesi separati. Addestramento e reinforcement learning restano una direzione futura, non una funzione gia disponibile.

Il dossier why/02-IDEE-COMPLEMENTARI.md ora contiene 100 voci approfondite e 30 schede trasversali (101-130). Le schede descrivono situazione, meccanismo proposto, economia/continuita e criterio di prova. Sono 130 articolazioni progettuali, non 130 funzioni nuove approvate. Gli scenari non sono verifiche del prodotto gia eseguite.

Proposta di scena completa per capire l'esperienza richiesta, non nuovo ordine di implementazione:
- Un dipendente produce un risultato reale e lo invia al telefono del gioco con screenshot e fonte.
- Whyed apre il materiale, gli risponde e lo invita nel proprio ufficio.
- Il dipendente si siede davanti a lui; riprendono la stessa questione e guardano il punto indicato.
- Una correzione viene legata alla versione giusta; le parti approvate restano conservate.
- Il dipendente riprende il lavoro, poi deposita il risultato aggiornato nella stessa conversazione.
- Il quadro mostra la versione pertinente e il badge attribuisce il costo completo della revisione.
- Cambio stanza, passaggio su iPad e riavvio conservano interlocutore, decisione e riferimenti.

Questa scena chiarisce i collegamenti tra funzioni. Non riduce l'intera visione a questa sola scena, non avvia nuovi agenti e non certifica la fluidita attuale.


## Piano dedicato alle API gratuite, fallback e OpenCode: approfondimento

Fonte: richiesta iniziale di Whyed e richiamo successivo del 02/10/2026. Questa e una parte centrale gia richiesta, non una nuova idea Codex. La raccolta precedente la conservava, ma la sviluppava troppo poco.

### Il requisito da conservare

Un piano dell'ufficio dedicato ai dipendenti che usano provider API gratuiti, con chiavi individuali quando disponibili, eventuali chiavi ulteriori, piu modelli e fallback. Integrare Gemini, Groq, Ollama e gli altri accessi disponibili, includendo esplicitamente OpenCode. Pochi modelli principali forti, molti dipendenti economici/gratuiti. L'obiettivo e estendere il lavoro utile senza consumare continuamente le sessioni principali. Piano fisico virtuale e livello tecnico di instradamento sono collegati, ma distinti.

### Ricerca effettuata e stato dei candidati

- [OpenCode Zen, documentazione ufficiale](https://opencode.ai/docs/zen/): offre modelli tramite API oltre all'uso in OpenCode. La pagina letta elenca offerte gratuite tra cui Big Pickle e modelli Nemotron, dichiarate a tempo limitato. Non conferma disponibilita perpetua e illimitata. OpenCode e il programma agentico; Zen e un servizio di modelli utilizzabile dal piano API.
- [FreeLLMAPI](https://github.com/rodrigoangeloni/free-llm-api): il README dichiara endpoint compatibile OpenAI, aggregazione di provider gratuiti, inclusi Ollama e OpenCode Zen, fallback su errori/limiti e contatori per chiave. E un candidato molto vicino alla descrizione di Whyed, non una identificazione certa della repo ricordata. Catalogo, limiti e compatibilita dichiarati dal progetto richiedono verifica sul reale accesso di Whyed; nessuna installazione o prova operativa eseguita.
- [OmniRoute](https://github.com/diegosouzapw/OmniRoute): altro candidato per instradamento tra provider e integrazione con OpenCode. Letto il README, non collaudato. Non assumere che molti provider elencati significhino altrettante API gratuite utilizzabili ora.
- [free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources): nome gia suggerito nel documento WHYOFFICE-VISIONE-01-10.md. Il contenuto del repository non e stato recuperato direttamente in questa verifica; tenerlo come riferimento da riscontrare, senza dichiararlo il router identificato.
- LiteLLM resta il candidato di routing gia citato nella specifica. Non sostituirlo ne sceglierlo soltanto per notorieta: confrontare copertura, compatibilita strumenti, misure e manutenzione sulle necessita di WhyOffice.

La repo ricordata resta non identificata con certezza. Nessuna cifra aggregata di token del README diventa una quota personale garantita. Non usare il numero di provider o il nome del modello come prova di accesso.

### Come dovrebbe funzionare nel tuo ufficio, proposta Codex

1. Catalogo vivo: ogni accesso porta provider, modello effettivo, modalita di autenticazione, strumenti supportati, limite noto, data dell'ultima verifica e natura dell'offerta (gratuita continuativa, promozionale, credito iniziale, a pagamento).
2. Stanze del piano: organizzazione leggibile per provider o ruolo, con postazioni dei dipendenti. I personaggi non impongono un modello sempre acceso; la presenza e separata dall'inferenza.
3. Profilo individuale: identita e memoria del dipendente contengono riferimenti alle credenziali custodite, non chiavi esposte. Chiavi diverse dello stesso progetto o account possono condividere la quota.
4. Catena per mestiere: ricerca testuale, codice con strumenti, analisi screenshot e didattica possono richiedere fallback diversi. Se serve vedere uno screenshot, non passare a un modello che ignora l'immagine.
5. Prima il gratuito compatibile: per i ruoli destinati a questo piano, scegliere tra accessi gratuiti verificati e pertinenti al compito. Un'alternativa pagata richiede una politica di spesa gia autorizzata; non usarla silenziosamente.
6. Classificare il problema: limite temporaneo, quota finita, timeout, modello ritirato e credenziale invalida hanno risposte diverse. Credenziale invalida richiede intervento sulla connessione, non una raffica di tentativi.
7. Attesa e recupero: dopo un limite rispettare l'indicazione del provider quando disponibile e sospendere quel percorso fino al prossimo tentativo utile. Un controllo occasionale puo riammetterlo; non fare polling LLM continuo.
8. Fallback e identita: cambia il motore del turno, non il nome, la voce o il ruolo del dipendente. Badge e registro mostrano chi ha effettivamente risposto e perche e cambiato.
9. Passaggio del contesto: trasferire obiettivo, decisioni, fonti e punto aperto necessari. Recuperare dettagli ulteriori dall'originale; non riversare tutte le memorie a ogni cambio provider.
10. Azioni gia eseguite: una risposta parziale o una chiamata a uno strumento puo aver prodotto effetti prima dell'errore. Il nuovo modello deve sapere cosa e stato gia eseguito; verificare lo stato prima di ripetere scritture o consegne.
11. Budget del recupero: limite di tentativi e spesa/consumo di fallback attribuiti allo stesso lavoro. Quando nessun percorso compatibile resta disponibile, salvare il punto e mostrare attesa, senza dichiarare concluso.
12. Qualita prima della classifica: un accesso gratuito che causa molti rifacimenti puo essere inadatto a quel mestiere. L'efficienza comprende revisione e costo dell'eventuale specialista.
13. Compatibilita del materiale: il cambio provider rispetta anche il perimetro dei dati ammesso per quel servizio. Le condizioni delle offerte gratuite vanno considerate nell'assegnazione dei compiti.
14. Ricercatore del catalogo: controlla cambiamenti di offerte e disponibilita, aggiorna riferimenti e segnala novita realmente utili. Non rinnova la stessa ricerca generale a ogni richiesta di un agente.
15. Esperienza visibile: un dipendente continua il compito usando un altro motore, oppure va a riposo per la quota e lascia una consegna al turno successivo. Il quadro del piano mostra capacita disponibile, limiti noti, fallback recenti e risultati, senza spacciare disponibilita ignota per infinito.

### Scena completa e criteri di prova proposti

Un dipendente del piano API sta analizzando uno screenshot. Il provider raggiunge un limite dopo una prima risposta: il sistema conserva il materiale e il punto aperto, sceglie un'alternativa gratuita che supporta immagini e gli strumenti necessari, aggiorna il badge e riprende. La conversazione e il risultato restano attribuiti allo stesso dipendente e allo stesso compito.

Provare separatamente: errore prima della risposta, streaming interrotto, strumento gia eseguito, quota condivisa tra piu chiavi, modello gratuito non piu disponibile, mancanza di un fallback con immagini e tutti gli accessi gratuiti indisponibili. Gli esiti richiesti sono nessuna azione duplicata, nessuna spesa pagata implicita, consumo completo attribuito, fonti conservate e ripresa coerente.

Stato: requisito conservato e approfondimento documentale verificato. Scelta del router, connessioni, creazione di chiavi e prove operative ancora da effettuare nel perimetro di implementazione concordato.


## Correzione prioritaria di Whyed: il piano e una squadra organizzata di agenti

Fonte: chiarimento diretto di Whyed del 02/10/2026. Prevale sulla precedente descrizione riduttiva del piano come instradamento di un singolo dipendente tra modelli.

Requisito:
- Dai piani superiori arrivano richieste di lavoro.
- Nel piano dedicato ci sono agenti che classificano altri agenti per svolgere quei compiti e organizzano il lavoro.
- La potenza viene dalla collaborazione di vari agenti su varie richieste, con compiti precisi. Non ridurre l'idea a un agente che cambia modello in fallback.
- I dipendenti hanno una composizione identitaria persistente simile alla struttura OpenClaw descritta da Whyed: profilo, personalita, memoria, file/cartella propri, strumenti, voce, badge di sessione e statistiche. Non sono soltanto endpoint intercambiabili.
- Le API gratuite e i diversi modelli sono le risorse con cui questi dipendenti lavorano. La gestione tecnica del fallback e subordinata all'organizzazione delle squadre e non la sostituisce.

Traduzione operativa proposta da Codex, distinta dal requisito:
1. Un referente del piano riceve obiettivo, vincoli e risultato atteso dal piano superiore.
2. Gli agenti che classificano valutano pertinenza delle competenze, capacita dimostrate, strumenti, disponibilita, quote e costi dei dipendenti. Classificazione qui serve a organizzare i compiti; non presumere che significhi soltanto leaderboard.
3. La richiesta viene articolata in incarichi circoscritti e dipendenze. Piu richieste possono avere squadre e code distinte, evitando di assegnare lo stesso dipendente a lavori incompatibili.
4. Agenti diversi ricercano, costruiscono o verificano le rispettive parti e si scambiano consegne pertinenti. Il parallelismo riguarda i compiti indipendenti; i passaggi dipendenti attendono il materiale necessario.
5. Il referente ricompone e verifica il risultato per il piano superiore, mantenendo attribuzione dei contributi e questioni ancora aperte.
6. Se manca capacita o disponibilita, la squadra puo essere riorganizzata. Sostituire un collaboratore e cambiare provider di un collaboratore sono operazioni differenti, da registrare come tali.

Esempio progettuale, non squadra gia avviata: una richiesta dai piani superiori chiede di valutare una soluzione per WhyOffice. Un dipendente raccoglie fonti, un altro confronta le opzioni e un terzo prova un caso circoscritto; il confronto usa le fonti ricevute e la verifica usa l'opzione pertinente. Il referente restituisce una consegna unica con contributi e prove. Gli stessi dipendenti conservano identita e storia anche nei lavori successivi.

Criterio di prova proposto: una richiesta reale dal piano superiore produce incarichi distinti, collaborazioni osservabili e una consegna ricomposta. Badge, cartelle, memoria e consumo sono attribuiti ai singoli dipendenti e al lavoro comune, senza creare persone duplicate o conteggiare i costi due volte.

Stato: comprensione corretta e registrata. Nessun agente avviato e nessuna architettura implementata da questa precisazione.

## Precisazioni dirette di Whyed del 02/10/2026, lavoro #454

Il nuovo messaggio precisa le voci già presenti e non sostituisce il resto della visione. Fonte originale integrale: E:\Dev\WhyOffice\why\MATERIALE\06-PRECISAZIONI-WHYED-20261002.json. Lettura applicativa e riscontri: sezione 22 di E:\Dev\WhyOffice\why\04-RICERCA-APPROFONDITA-WHYOFFICE.md.

- **Claude Pro principale**, Codex e dipendenti Gemini/Groq nei ruoli già descritti; piano separato per squadre API gratuite e classificatori.
- **Account e profili completi per ciascun agente**, con workspace e tutti gli ambiti di file e stato del riferimento OpenClaw sviluppato, oltre SOUL, IDENTITY e MEMORY. La voce 75 già richiede questa completezza.
- **Sogni durante il riposo, nel tempo**, collegati a esperienze e continuità. Memoria, crescita, diario e consumo devono essere verificabili.
- **Token, turni e guardiani**, compresa supervisione dei guardiani, quote condivise e costo di tutta l'attività. Ottimizzazione continua che preserva richieste e fonti.
- **Stanze per ogni finalità**, quadri e schermi con codice, video, immagini e HTML realmente interagibili. Italiano completo, personalizzazione sostanziale e miglioramento del design.
- **Adattare le idee utili della base al sistema personale.** GitHub e PR restano pertinenti ai lavori sul codice, senza definire tutto l'ufficio.
- **Difetto #455:** dallo stesso tablet Whyed appare come due persone. Ricongiungere accessi e identità senza interrompere sessioni valide; chiusura solo dopo prova sul tablet reale.

Stato: precisazioni documentate; funzioni e correzione accessi restano da provare. Nessuna nuova checklist o seconda lista lavori.

## Finestre utilizzabili e composizione adattiva, precisazione #456

Fonte diretta integrale: E:\Dev\WhyOffice\why\MATERIALE\07-FINESTRE-INTERAGIBILI-WHYED-20261002.json. Contratto, riscontri e prove nella sezione 23 del dossier 04-RICERCA-APPROFONDITA-WHYOFFICE.md.

- Vedere **tutto ciò che è aperto sul PC** nell'ufficio e usarlo anche da iPhone/iPad, conservando le stesse istanze e adattando la presentazione al dispositivo.
- **Terminale sulla TV utilizzabile al clic**, con input e risultato sul terminale reale; ogni quadro vivo dà accesso al contenuto e alle sue funzioni.
- **Stanza Google Chrome** per ricerche e tutte le pagine aperte, comprese le schede in secondo piano.
- **Una finestra: schermo grande. Due finestre: due schermi.** All'aumentare delle finestre i quadri si riducono e redistribuiscono lo spazio; quando diminuiscono, recuperano spazio.
- **Divisione e ricomposizione animate**, senza disposizione statica o salti istantanei. L'uso della risorsa selezionata resta leggibile e completo.

La filosofia riguarda la gestione generale delle risorse dell'ufficio. Integra le richieste precedenti. #456 resta DA FARE ORA, da chiudere dopo prove sulle risorse reali e sui dispositivi reali.

## Priorità, contesto per lavoro e collegamenti, precisazione diretta del 02/10

Fonte integrale e conferma Google: E:\Dev\WhyOffice\why\MATERIALE\08-TOKEN-SESSIONI-COLLEGAMENTI-WHYED-20261002.json. Applicazione e prove: sezione 24 del dossier.

- **Priorità principale: token, sessioni e contesto nel tempo.** #445 guardiani e #446 italiano sono tornati DA FARE ORA.
- **Claude della sessione = coordinatore con il nome della sessione.** Avvia i veri agenti; i worker sono collaboratori distinti, con computer, identità e storia propri. Collegare quelli creati direttamente su Claude con gli altri agenti.
- **Tavolo e contesto per lavoro**, esempio WhyMotion: PC e cassetti contengono risorse, richieste e stato pertinenti; compattazione e ripresa senza perdere gli originali o ripetere azioni. #457.
- **Operatività 24/7 con budget avanzato**, guardiani, turni, ricompense, tierlist e leaderboard, conteggio completo e risultati verificati. Le voci già presenti restano vincolanti.
- **Non togliere nessuna funzione della base.** Stanza gigante GitHub per le funzioni attuali; sala principale per agenti importanti e tavoli con sessione davanti.
- **Collegamenti reali GitHub/Claude Code**, #458; **accesso con Google confermato**, #459, coordinato con #455. La posta Gmail non è stata richiesta.
- **Tutela copyright e brevetto**, #460: conservare attribuzioni MIT della base, documentare contributi e diritti, valutare brevettabilità e percorso ufficiale. Nessuna tutela formalizzata dalla ricerca.

Italiano completo e rispetto delle richieste precise sono condizioni dell'intero risultato. La precisazione conserva tutta la visione precedente e aggiorna la priorità; le funzioni restano da implementare e provare.

## Designo/WhyMotion, percezione, POV e Widget, precisazione diretta del 02/10

Originale integrale: E:\Dev\WhyOffice\why\MATERIALE\09-PERCEZIONE-POV-WIDGET-WHYED-20261002.json. Contratto, riscontri e prove: sezione 25 del dossier.

- **Stanze Designo e WhyMotion:** agenti lavorano insieme, annotano, osservano realmente il lavoro e comprendono l'ambiente circostante.
- **Occhi e POV dei singoli agenti:** osservazioni consegnate al soggetto corretto, con contenuto e istante verificabili. Dal proprio ufficio Whyed accede al POV di ciascuno, stato ed efficienza. #461.
- **Stanza Widget e cose da fare:** elementi utilizzabili e spostabili, collegati al widget esistente e alla lista unica E:\Lavori, con persistenza e annulla. #462.
- **Guardiani e supervisori dei guardiani:** controllo continuo di richieste, risultati, token e correzioni; numerosi modelli economici come Haiku/Gemini nei ruoli adatti. #445 resta centrale.
- **Allineamento fino all'apprendimento:** correzioni attribuite e conservate; il miglioramento si dimostra nei lavori successivi, con qualità e consumo verificati.

Telecamere renderizzate, controlli fissi, revisione dei contenuti e apprendimento sono parti diverse da collegare e provare. La priorità token/sessioni/contesto e tutte le richieste precedenti restano conservate. Nessuna nuova funzione dichiarata completata.

## Piano Codex per ricerca e immagini, precisazione #463

Fonte integrale: E:\Dev\WhyOffice\why\MATERIALE\10-PIANO-CODEX-IMMAGINI-WHYED-20261002.json. Applicazione e prove: sezione 26 del dossier.

- **Piano dedicato solo a Codex**, per ricerca e creazione immagini.
- **Gemini nel browser**, diretto da Codex con istruzioni precise e riferimenti pertinenti della Vetrina.
- **Trasparenza reale quando serve**, migliore qualità disponibile e verifica visiva del risultato.
- Conservare fonti, riferimenti, prompt, originali e versioni; immagini e ricerca utilizzabili nei quadri e nelle stanze del lavoro.
- Budget e contesto partecipano alla gestione generale. Claude Pro rimane il principale.

#463 resta aperto. Nessuna immagine o piano creato dalla raccolta.

## API gratuite, OS, brand identity e Chrome reale, precisazione del 02/10

Originale integrale: E:\Dev\WhyOffice\why\MATERIALE\11-API-OS-BROWSER-WHYED-20261002.json. Requisiti, riscontri e prove: sezione 27 del dossier.

- **Piano esclusivamente API gratuite**, con studio che ricerca i servizi e crea agenti adatti alle capacità e quote reali. Piano collaborativo con classificazione e consegna al principale, #410 e #465.
- **Uno o due Haiku per supervisionare quel piano**, proposta concreta di Whyed da validare sul carico, senza trasformarla in un limite globale di dipendenti.
- **Responsabile leggerissimo per ogni piano**, connesso agli eventi e con comunicazioni verificabili, entro la gestione token #445.
- **OS centrale con WhyMotion e Designo**, costruito sulle referenze di Whyed; stanza dedicata alla creazione e al miglioramento, grande schermo operativo nel suo ufficio. #469.
- **Codex cura brand identity e miglioramento di ogni nuova stanza/reparto**: comprensione, referenze/Vetrina, direzione precisa, Gemini in Chrome visibile, upscale e trasparenza quando necessaria. #463 e #467.
- **Estensione Chrome obbligatoria per Codex e Claude**: azioni vere, osservabili dai PC degli agenti e dalle viste di Whyed. Estensioni locali Claude/ChatGPT individuate; collegamento operativo WhyOffice da provare. #456 e #467.
- **WhyDoomScroll**, pausa su richiesta osservabile su telefono o portatile dell'agente: contenuti e scroll reali, tempo/consumo controllati, checkpoint e ripresa. #415 e #467.

“Gratuito” e “illimitato” si distinguono con prove e quote del provider/account. Aspettativa originale conservata senza alterazioni; nessuna promessa di capacità infinita. Registrazioni condivise #464-#468 preservate, senza creare copie degli stessi lavori. Nessuna funzione implementata dalla raccolta.

## Collegamento fondamentale WhyOcto e WhyOffice, precisazione #470

Fonte integrale: E:\Dev\WhyOffice\why\MATERIALE\12-WHYOCTO-COMUNICAZIONE-TOKEN-WHYED-20261002.json. Riscontri e prove: sezione 28 del dossier.

- **WhyOcto diventa la comunicazione reale fra i dipendenti di WhyOffice**. Whyed segue e interviene nei lavori nel tempo, ritrovando gli stessi scambi.
- **Agenti vicini che si vedono e vogliono parlare** iniziano automaticamente una chat fra i due, visibile a Whyed. La sola vicinanza non forza generazioni.
- **Contenuto realmente ricevuto**: ID e destinatari persistenti, originale recuperabile, consegna e lettura distinte dai non letti. Riavvio e compattazione mantengono continuità e contesto pertinente.
- **Minor costo e maggiore immediatezza possibili**: riusare eventi live e persistenza WhyOcto, controlli locali senza LLM per ogni evento/frame, risposta entro disponibilità. Latenza e risparmio da misurare.
- **Guardiano dedicato**, #445: bilancia quote reali condivise e budget per agente, riserve, consumo ed equivalenti di efficienza, includendo il proprio costo. Dati misurati, stime e disponibilità assegnata distinguibili.
- **Base verificata in sola lettura**: SSE, chat JSONL, invio/creazione e risposte esistenti. Redirect verso WhyOffice già presente; collegamento ai dipendenti ancora da implementare. Lettura compatta con azzeramento unread e autori generici da adattare.

Nessun messaggio inviato o marcato letto, nessuna chat o agente avviati. #470 e #445 restano aperti. Questa precisazione conserva il resto della visione e l'unica lista E:\Lavori.

## Social, vita e prevenzione dei limiti, precisazione #471

Originale integrale: E:\Dev\WhyOffice\why\MATERIALE\13-SOCIAL-VITA-LIMITI-WHYED-20261002.json. Applicazione e prove: sezione 29 del dossier.

- **Social integrato WhyOffice/WhyOcto**: agenti liberi di pubblicare foto e propri pensieri, contributi attribuiti alla loro esecuzione.
- **Foto reali di momenti reali**, scattate dagli agenti: originale, autore, evento, tempo e vista verificabili. Immagini generate per branding restano distinte.
- **Amicizie, affetti, contentezza e scontento**: storia individuale e relazioni persistenti, coerenti con interazioni e contenuti effettivamente ricevuti.
- **Pause autonome quando vogliono**, conservando produttività, checkpoint e ripresa. Social, esplorazione e WhyDoomScroll sono possibilità libere.
- **Obiettivo vincolante: evitare l'esaurimento dei limiti giornalieri/settimanali e delle finestre effettive del provider.** Guardiano #445 include social, pause cognitive e supervisione, prenota budget/margini e ridistribuisce prima della soglia.
- **Se accade, allarme globale e soccorso intelligente di altri modelli**: alternativa disponibile e compatibile, stesso lavoro/identità, checkpoint, niente doppie azioni o retry senza fine. Nessuna alternativa: attesa dichiarata e lavoro preservato.

Immagini generate oggi nel codice Octo non provano foto reali della giornata. Nessun social, foto, post, relazione o automatismo implementati dalla raccolta. #471, #415, #445 e #470 restano aperti. L'obiettivo di non esaurire più i limiti richiede prove nel tempo.

## WhyOerai e costruzione osservabile, precisazione #472

Originale integrale: E:\Dev\WhyOffice\why\MATERIALE\14-WHYOERAI-COSTRUZIONE-WHYED-20261002.json. Riscontri e prove: sezione 30 del dossier.

- **WhyOerai visibili mentre costruiscono la stanza**: fasi e risultato collegati al lavoro effettivo.
- **Ogni istanza/attività visionabile davanti ai costruttori, in direzione di Whyed**: leggibilità durante l'osservazione, stessa risorsa accessibile al clic/tocco e da PC/iPhone/iPad.
- **Di solito in due**, conservando identità e contributi distinti; modalità abituale, non limite universale.
- **Si vedono, si incontrano, scambiano idee e si influenzano**: osservazioni pertinenti, dialoghi reali WhyOcto e contributi collegati alle scelte successive.
- Costruzione, visione e dialoghi entro budget; pause/checkpoint/ripresa, versioni e annullamento. Base esistente e ruoli Codex/Designo/WhyMotion conservati.

Stanze da definizioni salvate sono una base, non prova di costruzione in diretta con WhyOerai. Nessuna nuova funzione implementata. #472 collegato a #405, #456, #461 e #470.

## Stanza MiroFish e predizioni su consultazione, #473

Originale integrale: E:\Dev\WhyOffice\why\MATERIALE\15-MIROFISH-PREDIZIONI-WHYED-20261002.json. Approfondimento e prove: sezione 31 del dossier.

- **Stanza esclusivamente MiroFish** per le predizioni.
- **Agente specialista richiamabile in consiglio** dagli altri dipendenti, con identità propria e consultazione collegata al lavoro.
- Domanda, materiali/ipotesi, run e report accessibili tramite WhyOcto e risorse interagibili dell'ufficio.
- **Budget esplicito prima della simulazione**, quote condivise, costo di memoria/report e continuità del run verificati; #445.
- Progetto pertinente individuato: https://github.com/666ghj/MiroFish. Dipendenze, endpoint, licenza/versione e accesso locale da verificare prima dell'integrazione; nessuna variante scelta implicitamente.
- Predizioni/scenari distinguibili dai fatti della giornata e dalle foto social.

README e FAQ controllati; demo statica e compatibilità API non dimostrano un'integrazione operativa. Nessuna installazione, stanza, agente o simulazione avviati dalla raccolta.

## Precisazioni PRE e POST del 02/10, audit #474

Riferimento unico vigente: dossier 04-RICERCA-APPROFONDITA-WHYOFFICE.md, sezioni 40-43, matrice R01-R102. Fonti e risposte: why/MATERIALE/17-PRE-RICHIESTE-WHYED-20261002.md e 18-POST-RICHIESTE-WHYED-20261002.md. PRE conserva 15 originali e snapshot identico; POST tutti i 13 in ordine, inclusi tavoli esterni #489 e OpenCode/altri motori #490. JSON con righe/hash e ultimo reinvio integrale. Non creare una nuova lista lavori.

Sessioni terminale e dipendenti 24/7 nello stesso flusso, monitoraggio chiaro e tutorial non invadenti; ripresa nativa e RC da provare. Quote reali condivise anche mensili ove presenti, stop preventivo, reparto esclusivo analisi token, stanchezza solo da token. Fisso, portatile, telefono e orologio, casa e progetti personali/paralleli con budget. Presenza continua con iniziativa e parti deterministiche, non chiamate continue.

Partenza autonoma alle 07:00 anche se Whyed dorme e indipendentemente dalle sessioni aperte. Termine originale 11:20/11:30: mattino/sera non confermato, precedente 23:30 inferito da correggere e non configurare. Ora esatta Elmas/Europe/Rome. Mappa personale olografica 3D di tutti i piani/agenti, selezione/seguito/teletrasporto Whyed; agenti senza teletrasporto, ascensorista reale e piani visibili da lontano. Tutti i dev server/servizi gia aperti o nuovi interagibili con pochi passaggi anche da iPhone/iPad, quadri flessibili sulla stessa risorsa.

Post, storie e video veri, voci personali e ambiente effettivamente percepito, telefono visibile mentre filma, conversazioni registrate; WhyDj/Mixy e diari WhyMotion come esempi. Desiderio Instagram personale preservato, nessun account o post esterno creato. Modelli piccoli/guardiani robotici e piu semplici, determinismo da verificare. TTS/modalita vocale conservati dalla distinta fonte Claude senza inventare il messaggio mancante. Miglioramento continuo di design e brand, funzioni della base e rinvio logo animato preservati.

Stato: integrazione documentale. Nessuna modifica al programma o prova operativa dichiarata; implementazioni restano nelle voci esistenti della lista E:\Lavori.

## Ricontrollo Claude e fluidita mobile del 02/10, #491

Riferimento: dossier sezione 44 e why/MATERIALE/20-AUDIT-CLAUDE-FLUIDITA-MOBILE-20261002.md e JSON. PRE/POST integri, 102 requisiti conservati. La 4600 serve stabile 6ca60a0 con secondo intervento lotti/matrici/vetri. fee4b99 gradini automatici resta solo in fluidita-2, non distribuito. 30 fps sui dispositivi reali non dimostrati; campioni Safari ed emulati separati, cercare anche le misure in WhyOffice-stabile/why/misure.

Due limiti statici da provare quando si riprende: frame oltre 250 ms esclusi dal regolatore; gradini attivabili anche da PC lento. Non trasformare i numeri simulati o immagini uguali in prova mobile finale. #418/passaggio Claude registrano fluidita ferma; ultime indicazioni chiedono leggere Codex e procedere con calma nella prossima sessione, piano Pro e priorita alle funzioni/token/sessioni. Nessuna ottimizzazione, merge, build o riavvio eseguiti dal ricontrollo.

Scheda PC osservata: GitHub collegato a @OfficialWhyEd, Claude non autenticato, inglese ancora presente. Accessi completi, italiano e percorso mobile restano da provare. Modifiche delle altre sessioni lasciate intatte. Lista unica E:\Lavori, nessuna nuova lista funzionale.
