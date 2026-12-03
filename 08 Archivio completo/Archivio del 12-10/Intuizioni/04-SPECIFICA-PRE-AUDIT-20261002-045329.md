# WhyOffice: specifica di prodotto e proposta tecnica

Data: 02/10/2026. Autore: Codex. Lavoro: E:\Lavori #425.
Stato: richieste di Whyed consolidate; architettura e ordine tecnico proposti da Codex. Nessuna funzione nuova implementata da questo documento. Non attribuire a Whyed le decisioni tecniche ancora da validare.

## 1. La frase che deve guidare Claude

WhyOffice e' il modo di entrare nel mondo personale di Whyed e lavorare con le sue AI attraverso un ufficio virtuale. La repo agent-office fornisce la base dell'ambiente 3D e componenti riutilizzabili. WhyOffice deve collegare a quell'ambiente il PC reale, le sessioni correnti, i subagenti, le cartelle, gli strumenti, i lavori e i risultati di Whyed.

Chiarimento diretto del 02/10: 'la repo e' una base almeno per l'ambiente 3d'. Questo risolve la precedente ambiguita' sulle repo. Non eliminare GitHub: resta utile quando il lavoro riguarda codice. Non fare dipendere l'intero ufficio dall'esistenza di una repo o dall'avvio di nuovi lavoratori dentro agent-office.

Il risultato desiderato: Whyed entra, trova il lavoro che sta gia' succedendo, capisce chi lo fa e puo' operare da li'. Stanze, personaggi e quadri devono aprire o rappresentare risorse vere. La continuita' deve sopravvivere a chiusura del browser, cambio stanza, pausa e riavvio.

## 2. Fonti e precedenze

- Richieste dirette di Whyed in questa sessione: visione dell'ufficio, dipendenti, modelli, token, stanze, voci, quadri, pause, editing, critiche dopo la prova e chiarimento sulla base 3D.
- E:\Lavori\WHYOFFICE-CHECKLIST-01-10.md: raccolta unica delle idee, richieste, correzioni e proposte GPT. Non crearne un'altra concorrente.
- E:\Lavori\WHYOFFICE-VISIONE-01-10.md: ricostruzione precedente, da conservare.
- Chat condivisa: https://chatgpt.com/share/6abee758-7ec4-83ed-8ad3-1854069cdc7d. La copia letta contiene 7 messaggi utente, soprattutto sul logo, e proposte GPT. Nessuna scelta finale delle 5 varianti e nessun aggiornamento successivo osservato.
- Codice locale verificato su main, commit 998af40, al momento dell'analisi senza modifiche pendenti.
- C:/Users/[utente]\AI-LOCALE\00-SPECIFICA.md: progetto Why locale gia' definito. Hermes/LM Studio e harness sono componenti da collegare quando pronti, non da sostituire o reinstallare automaticamente.

Ogni voce conserva origine, stato e prova. Richiesta, suggerimento, implementazione e verifica sono stati diversi. Le proposte GPT restano in riserva anche se non approvate. Un risultato grafico respinto resta nella storia, non diventa la direzione attiva.

## 3. Dieci categorie del prodotto

1. Mondo personale: PC, cartelle, sessioni, piani e accesso iPad.
2. Dipendenti e collaborazione: ruoli, sessioni principali, subagenti, tavoli, gruppi e comunicazione.
3. Identita': personalita', memoria, voce, diario, comportamento e continuita'.
4. Direzione: ufficio personale, telecamere virtuali, casella, statistiche e revisioni.
5. Economia: token, quote, turni, riposo, cinture, classifica, paga virtuale e ottimizzazione.
6. Quadri e conoscenza: risultati, codice, documenti, reference e scoperta nelle pause.
7. Stanze: lavoro, sperimentazione, zona tranquilla, progetti, skill e didattica.
8. Infrastruttura: provider, chiavi, routing, fallback, ricerca e modelli locali.
9. Racconto: editing, replay, video e live.
10. Identita' visiva e qualita' d'uso: Aphi, logo, riferimenti approvati e fluidita'.

Sono categorie della stessa visione, non dieci progetti da lanciare contemporaneamente.

## 4. Cosa si riusa della base e cosa va adattato

| Componente | Evidenza locale | Conseguenza per WhyOffice |
| --- | --- | --- |
| Scena 3D, movimento, interazioni e stanze | src/client/core, world/office, features/stanze | Conservare il motore e aggiungere funzioni nei registri modulari. |
| Piani e cartelle | server/building.ts: FloorDef ha dir e repo opzionale; ensureLocal accetta una cartella locale | Non serve riscrivere tutto. Estendere la mappa delle risorse oltre il flusso di clonazione GitHub. |
| Lavoratori e terminali | server/workers, providers e protocol/workers.ts | Riutilizzare per dipendenti avviati dall'ufficio; separare quelli osservati da sessioni gia' aperte. |
| Hook Claude | providers/claude.ts e hooks/server.ts | Le richieste attuali devono riferirsi a un worker gia' registrato. Non costituiscono da sole un inventario delle sessioni esterne. |
| Subagenti Claude | La lista degli hook non include SubagentStart/Stop. usage.ts legge anche i transcript dei subagenti | Attribuzione visiva separata da progettare; evitare di sommare figli due volte. |
| Codex | providers/codex.ts, codex.ts e codex-usage.ts | Gli eventi di figli vengono esclusi da quel percorso; i token sono di root e il costo non disponibile. Non dichiarare copertura completa. |
| Budget | config.ts distingue budget giornaliero USD Claude e limite lavoratori | Questo non e' il limite dell'abbonamento e non copre tutti i provider. |
| Vetrina | why/stanze.json, features/stanze, routes/vetrina.ts | Base per quadri e risultati, ma oggi centrata sui video della galleria. |
| Prestazioni | scene.ts: pixel ratio fino a 2, ombre 2048, OutlineEffect; Vetrina fino a 6 video entro 24 metri | Candidati da misurare, non cause gia' dimostrate del lag. |
| Prova iPad/iPhone | why/prova-ipad.mjs usa Chromium e dispositivi Playwright | Verifica automatica di ingresso con emulazione, non prova della fluidita' su iPad reale. |

Questa e' una lettura del codice, non un audit completo dell'intero software e non una nuova prova end-to-end.

## 5. Architettura raccomandata

Tenere lo stesso progetto WhyOffice e aggiungere un livello locale che traduce eventi e risorse reali in uno stato comune. Il 3D visualizza quello stato; le azioni passano agli strumenti con cui il lavoro viene davvero eseguito.

Confronto tecnico:
- Adattare la base con moduli di sessioni, risorse ed eventi: conserva investimenti, permette prove incrementali e separa il mondo dal provider. Raccomandato.
- Forzare tutto nei worker e nelle repo attuali: inizialmente rapido, ma non rappresenta bene sessioni esterne, identita' persistenti e risorse non Git.
- Riscrivere motore o spostare tutto in un nuovo framework agentico: alto rischio, regressioni e costo senza risolvere prima il collegamento reale.

Livelli proposti:
1. Fonti locali: sessioni Claude/Codex, processi identificabili, file, lavori ufficiali e servizi esistenti.
2. Adattatori: normalizzano eventi, attribuzione e disponibilita' senza cambiare il lavoro delle fonti.
3. Stato persistente e registro degli eventi: identita', sessioni, compiti, risorse, risultati e azioni.
4. Orchestrazione: code, dipendenze, budget, routing e comandi ai provider controllabili.
5. Interfaccia: 3D, pannelli HTML, quadri, ufficio personale e accesso mobile sullo stesso stato.

Chiudere la vista non termina gli agenti. Cambiare piano non ricrea sessioni. Camminare non richiede chiamate a un LLM. Il gioco e il sistema operativo locale hanno cadenze diverse.

## 6. Identita', sessioni e rappresentazione

| Oggetto | Identita' e responsabilita' |
| --- | --- |
| Dipendente | ID stabile, nome, ruolo, personalita', memoria, voce, competenze e regole di lavoro. |
| Sessione | Provider, ID nativo, parent/root, modello osservato, contesto e stato della conversazione. |
| Esecuzione | Uno specifico compito o turno, budget, input, risultati, errori e prove. |
| Presenza | Posizione e attivita' rappresentata nell'ufficio, collegata agli oggetti precedenti. |
| Risorsa | Cartella, progetto, file, skill o servizio del PC, con riferimento alla fonte. |
| Artefatto | Risultato da mostrare: file o contenuto versionato, autore, lavoro e stato di validazione. |

Un dipendente puo' tornare con una nuova sessione; la memoria personale non coincide con il transcript completo. Una sessione principale puo' avere figli temporanei. Il modello richiesto e il modello effettivamente osservato possono differire: usare il dato reale quando disponibile, altrimenti mostrarlo come ignoto.

Non inventare legami parent-child da titoli simili. Non assumere che un transcript modificato significhi un processo vivo. Distinguere attivo verificato, attivita' recente, in attesa, in pausa, concluso e stato sconosciuto.

L'appartenenza a un tavolo o a una stanza e' una relazione organizzativa: tutti possono comunicare, nei confini del loro compito, senza copiare automaticamente il contesto di tutti a tutti.

## 7. Contratto degli eventi e raccolta delle sessioni

Evento proposto: versione schema, ID univoco, fonte/provider, ID sessione, ID agente se presente, parent/root, tipo, orario alla fonte, orario ricezione, posizione nel file o sequenza, payload minimo e livello di attendibilita'. Nessuna chiave o transcript integrale nel payload visuale.

Il flusso deve:
- Deduplicare riletture e messaggi aggiornati. Un evento ripetuto non crea un secondo personaggio e non raddoppia token.
- Conservare l'ordine della stessa fonte e tollerare eventi in ritardo. Una vecchia attivita' non riapre un turno concluso.
- Recuperare uno snapshot e applicare gli eventi nuovi dopo il riavvio. Su una sorgente persa conservare stato e ultimo aggiornamento, senza fingere attivita'.
- Distinguere fatti osservati e animazioni: camminare verso un quadro rappresenta un'attivita', non dimostra che l'agente abbia letto quel contenuto.

Prima integrazione raccomandata: scoperta e lettura incrementale dei transcript locali, in sola lettura. Leggere piccoli segmenti nuovi con cursori persistenti e riconoscere righe JSON parziali, troncamento e rotazione. Non rileggere anni di sessioni a ogni tick. Non alimentare un LLM per interpretare ogni evento gia' strutturato.

Poi valutare gli eventi nativi per ridurre ritardo e migliorare stati/subagenti. Installare hook in altre sessioni richiede un perimetro esplicito concordato con Whyed; questo documento non autorizza modifiche alle configurazioni globali di Claude o Codex. Se l'ufficio non risponde, la sessione deve continuare normalmente.

Osservare e controllare sono capacita' diverse. Una sessione esterna e' inizialmente osservabile; scriverle, interromperla o riprenderla richiede un canale supportato e identificato. Non simulare il controllo scrivendo nel terminale dell'altro agente.

Riuso da investigare: office-for-claude-agents mostra un approccio basato su sorgenti locali Claude/Codex. Studiare adattatori e licenza prima di prendere codice; non importarne grafica o dipendenze senza confronto col progetto.

## 8. Cartelle, stanze e quadri

La stanza punta a una risorsa reale, non obbliga a spostarla. I file restano al loro posto. Per prima prova usare una cartella non Git e una sessione esistente: deve funzionare senza creare un repository.

Un quadro deve sapere cosa mostra: ID artefatto, autore, origine, percorso o riferimento, versione/hash quando utile, stato (bozza/verificato), anteprima e operazioni disponibili. Cliccare apre il risultato completo. Per codice mostrare file, versione e diff; per video il file originale; per documento il contenuto con origine. 'Quadro HTML' descrive l'interazione desiderata, non impone di disegnare un browser completo su ogni parete.

Riutilizzare anteprime, aprire la vista completa su richiesta e sospendere video non visibili. Una parete di risultati non deve richiedere decine di video simultanei o rendering HTML pesante continuo. Non abbassare la qualita' dei file audio/video originali per alleggerire l'ufficio.

Pausa: l'agente puo' esplorare quadri, visitare altri spazi o riposare. La navigazione e' simulazione a costo basso. Se decide di leggere un risultato o fare una riflessione reale, quel lavoro ha un budget e una traccia. Non attribuire conoscenza a un agente solo perche' e' passato davanti al quadro.

## 9. Operativita' e comportamento non deterministico

La richiesta 'stocastici ma deterministici quando lavorano' va preservata come distinzione tra esplorazione/personaggio e lavoro controllabile. Traduzione tecnica proposta, da validare:
- L'identita', il tono, i percorsi e le pause possono variare entro regole registrate.
- Il lavoro passa da obiettivi e azioni definite, input/versioni identificabili, strumenti controllati, risultati e verifiche.
- Spostare un personaggio, cambiare espressione o aprire un pannello non genera chiamate di modello.
- Le operazioni strutturate sono ripetibili e idempotenti; una risposta generativa non viene promessa identica bit per bit.
- Gli eventi operativi possono essere riprodotti. Per esperimenti generativi si registrano modello, prompt, parametri, seed se supportato e risultati, senza fingere determinismo non garantito.

Emozioni e coscienza: Whyed vuole dipendenti con identita' e comportamento, consapevoli di essere AI. Implementare un profilo persistente che conosca ruolo, strumenti, limiti e stato; stati espressivi influenzano interazione e ritmo entro regole definite. Non dichiarare provata coscienza o esperienza emotiva. Se il tono di Whyed sembra nervoso, ridurre rumore e proporre un'interazione utile, senza diagnosi o lettura certa della mente.

## 10. Token, quote e turni

Separare quattro misure: token osservati, costo API monetario, percentuale delle quote provider e paga/punti virtuali. Un costo equivalente stimato non e' una fattura dell'abbonamento. USD Claude giornalieri della base non sono il limite 5 ore/settimana.

Attribuire input, output, cache e ragionamento secondo il formato effettivo. Distinguere consumo proprio, figli e totale famiglia. La base aggrega gia' figli Claude: una futura classifica dei singoli deve usare il consumo proprio e un totale aggregato riconciliato, senza sommare di nuovo il padre inclusivo. Per Codex i contatori locali esistenti non coprono i figli: mostrare il limite della misura.

Ignoto non e' zero. Ogni metrica porta fonte, aggiornamento, ambito e precisione (osservata/stimata/parziale). Lo stesso provider usato da piu' dipendenti condivide eventualmente la stessa quota. Una chiave individuale separa l'attribuzione, non crea automaticamente un budget indipendente.

Obiettivo di Whyed: restare entro il 90% giornaliero e settimanale. Politica proposta: riserva configurabile per ogni finestra effettiva, inclusa la finestra 5 ore quando il provider la usa. Prima di un compito stimare il costo e prenotare il budget; dopo riconciliare. In assenza di dati affidabili ridurre l'avvio di nuovo lavoro, non fingere capienza infinita.

Riposo: fermare l'assegnazione di nuovo lavoro e salvare checkpoint; non uccidere processi o terminali attivi in modo indiscriminato. Per sessioni esterne osservate, segnalare il limite senza imporre blocchi. I guardiani hanno regole diverse per disponibilita', ma le loro chiamate consumano e vanno conteggiate.

Pochi Opus, pochi Sonnet, molti Haiku e provider gratuiti: e' la preferenza di distribuzione, non un numero di processi da lanciare ora. Scegliere il modello per ruolo, strumenti richiesti, accuratezza e budget disponibili. Un errore corretto dal modello grande puo' costare piu' della prima scelta apparentemente economica.

Ricompense: mantenere la richiesta di valorizzare lavoro utile piu' lungo con meno token. Proposta di metrica: risultati verificati, qualita' e costo, con durata utile come dato separato. Non premiare semplicemente lentezza o dichiarazioni di completamento. 'Risparmio rispetto a Opus' richiede un riferimento comparabile registrato; senza confronto, chiamarlo stima e non risparmio provato.

## 11. Memoria, voce e API personali

Ogni dipendente ha profilo, memoria, diario, competenze e configurazione della voce in una cartella propria. La cartella non copia tutte le memorie personali e tutti i transcript. Recupero selettivo per lavoro, provenienza e conservazione delle decisioni importanti; compressione con originale e verifica di cio' che si perde.

Riutilizzare le strutture SOUL/IDENTITY/MEMORY/HEARTBEAT/USER desiderate senza assumere che vada riattivato OpenClaw. Il progetto Why locale gia' prevede Hermes e LM Studio, e il vecchio OpenClaw come fonte. WhyOffice puo' diventare un'altra superficie dello stesso sistema, non una memoria personale rivale. Compatibilita' e funzionamento reale vanno verificati prima di dichiararli integrati.

Le voci italiane e giapponesi, messaggi e chiamate sono capacita' richieste. Edge TTS e' un candidato da verificare per uso, qualita' e disponibilita'; non promettere tutte le voci gratuite o telefonate automatiche gia' funzionanti. Le email restano una capacita' degli agenti, ma non il canale con cui far leggere a Whyed cose importanti, per sua regola generale.

API per dipendente: memorizzare nel profilo solo il riferimento alla credenziale e al budget. Chiavi in E:\Chiavi secondo l'indice, mai nel browser, nei quadri o nelle memorie. Il piano separato dei provider API e' una rappresentazione organizzativa, non un modo per moltiplicare quote tramite chiavi.

Gemini non e' infinito: i limiti ufficiali sono per progetto e dipendono anche dal modello e dalla fascia. Il fallback puo' essere riusato da un router esistente come LiteLLM, che documenta failover/cooldown. Identificare comunque la repo gratuita ricordata da Whyed; non dichiarare che LiteLLM sia proprio quella. Nessuna installazione eseguita da questa ricerca.

### Stanze, mascotte e addestramento: dettagli da conservare

- Aphelios (Aphi) e' la mascotte approvata, da riprendere da E:\Dev\Mascotte\SPECIFICA.md. Mini Aphi puo' muoversi nell'ufficio. Il logo principale non viene rifatto: la chat chiede una variante minimale con la testolina tra 'why' e 'Office', sfondo trasparente e 5 versioni; fedelta' e posizione sono state criticate, nessuna variante finale scelta nella copia letta.
- Stanze dedicate ai progetti e alle skill, stanza segreta dei file, zona tranquilla e spazi per esperimenti. Gli agenti possono costruire stanze; traduzione proposta: un'intenzione produce una definizione dichiarativa validata (spazio, porte, collider, risorse), non codice arbitrario da eseguire. L'editor puo' poi confermare la creazione e conservarne la versione.
- Didattica: una stanza giapponese con insegnante, voce giapponese, lezioni e altri studenti virtuali. Il modello dialoga per insegnare; presenza e movimenti degli studenti non richiedono una chiamata continua per ciascuno.
- Ricercatore che segue novita' LLM, engineering e modelli System One; altri dipendenti per ottimizzazione e compressione coerenti. Ricerca 'continua' proposta come cicli schedulati, con fonti, deduplica e budget, non chiamate infinite senza obiettivo.
- Futuro locale: una stanza per fine tuning e allineamento di ciascun agente, inclusa coerenza dei profili psicologici rappresentati. Modello locale per funzioni base e orchestrazione dell'addestramento delle componenti, reinforcement learning e motori separati coordinati nello stesso ambiente. Riprendere corpus, harness e criteri gia' costruiti; training solo su esempi puliti e verificati, nuove versioni valutate e rollback.
- JEV/alternativa: riprendere i paper da ritrovare. CLM-8B e' documentato in AI-LOCALE come selettore/verificatore, non generatore di testo e non guadagno locale gia' provato. Non spostare il futuro training avanti perche' esiste una stanza con quel nome.
- Editing interno e futura live: registrare eventi e artefatti per costruire video/replay dell'ufficio; schermate e output sensibili richiedono una selezione prima della pubblicazione. La funzione di live non implica che WhyOffice venga esposto pubblicamente o che tutte le cartelle finiscano nel video.

## 12. Ufficio personale, notifiche e telecamere

L'ufficio personale mostra stato dei dipendenti, lavoro e consumo. Le telecamere sono viste delle stanze virtuali, non webcam del PC. Anteprime a bassa frequenza o snapshot riusati evitano di renderizzare l'intero mondo molte volte per fotogramma.

Casella unica nel prodotto con problemi, scoperte, richieste e completamenti, collegata alla lista ufficiale E:\Lavori per lo stato dei lavori. I messaggi hanno autore, lavoro, priorita', data e riferimento; deduplicare notifiche e permettere revisione una alla volta.

Distinguere richiesta di approvazione e semplice aggiornamento. Un agente che ha un'idea non deve interrompere Whyed continuamente. La consegna di un messaggio e la sua lettura non sono la stessa cosa.

## 13. Prestazioni e prova come lo usa Whyed

Il lag denunciato e' un difetto osservato da Whyed; qui non e' stato misurato. Prima di modificare qualita' o aspetto stabilire dispositivo, browser, risoluzione, stanza, numero dipendenti/video e stato dei servizi sul PC. Registrare tempo di avvio, frame time mediano/p95, blocchi lunghi, latenza input, memoria e video attivi. Ripetere lo stesso percorso dopo il cambiamento.

Candidati per prove isolate: pixel ratio, antialias, ombre e outline; video avviati per prossimita' anche fuori dal campo visivo; ambiente/sky e oggetti non inquadrati; frequenza degli aggiornamenti di stato. Misurare ogni variazione, non spegnere casualmente funzioni o modificare lo stile approvato.

Soglie proposte, non gia' approvate ne' raggiunte: obiettivo 60 fps sul PC e almeno 30 fps sostenuti nel percorso d'uso su iPad; latenza percepita dei comandi sotto 150 ms per azioni locali. Definire device/rappresentanza e durata della prova prima di usarle come criterio contrattuale. Separare caricamento iniziale e uso a caldo.

La vista /lite esistente e' utile come alternativa, ma non costituisce da sola la correzione richiesta al 3D. Un .exe che contiene la stessa scena non risolve automaticamente il lag. Nessun nuovo test su iPad fisico viene dichiarato qui: Playwright emula parametri del browser e non l'hardware Apple reale.

## 14. Prima dimostrazione che deve corrispondere alla visione

Percorso proposto per la prima parte implementata, piccolo ma completo sul collegamento reale:
1. Whyed apre l'ufficio mentre una sessione Claude/Codex esiste gia'. Compare la stessa sessione, senza lanciarne una copia.
2. Il badge identifica sessione/provider; aprendo la postazione vede lavoro osservato, stato, ultima attivita' e metriche disponibili.
3. Un subagente realmente creato compare collegato al padre. Se parent o modello sono ignoti, il pannello lo dice.
4. Una stanza punta a una cartella locale non Git, senza clone o spostamento dei file.
5. Un quadro apre un risultato di quella cartella con autore/provenienza quando disponibili; nessuna esecuzione implicita del contenuto.
6. Riavviando solo l'ufficio, identita' e associazioni restano e i token non raddoppiano.
7. La stessa scena si usa con input reale sul PC; sull'iPad si verifica il dispositivo effettivo prima di dichiarare completato il supporto.

Casi negativi da verificare: transcript fermo da giorni, riga incompleta, file ruotato, modello assente, fonte scollegata, evento duplicato, figlio concluso prima del padre, quota ignota, chiusura browser, origine HTML non fidata e perdita temporanea del servizio. Il sistema deve esporre il limite, non riempirlo con dati inventati.

## 15. Ordine tecnico proposto per Claude

A. Confermare stato e misurare il percorso che lagga. Progettare il contratto sessione/dipendente/risorsa usando i punti di estensione gia' presenti.
B. Integrare sessioni gia' aperte in sola lettura con identita' stabile, riavvio e deduplica. Agganciare presenza 3D e badge.
C. Rappresentare i figli e attribuire il consumo. Aggiungere cartella non Git e quadro reale alla stessa dimostrazione.
D. Consolidare fluidita' della scena reale e accesso mobile; mantenere le funzioni della base che gia' servono.
E. Solo sulla base verificata: casella, statistiche globali, budget/turni e provider API; poi identita'/voci e nuove stanze.
F. Editing, live, didattica, modelli locali e addestramento restano nella visione completa con dipendenze e prove proprie, senza avviarli tutti insieme.

Questo ordine e' raccomandato da Codex dopo il chiarimento sulla base 3D. Non e' una riscrittura del desiderio di Whyed e non deve far perdere le idee lontane.

## 16. Regole di implementazione e prove

Continuare E:\Dev\WhyOffice. Lavorare sul codice in un worktree isolato secondo le regole della repo, senza stash/reset del checkout principale o commit del lavoro altrui. Componenti separati nei registri; non aggiungere un nuovo sistema monolitico a main.ts/server.ts/store.

Per codice: typecheck, test pertinenti, build e verifiche richieste dalla repo. I precedenti fallimenti workers su Windows sono documentati in WHYOFFICE-STANZE: verificare la baseline prima di attribuirli a nuove modifiche. Poi percorso end-user e screenshot visibili a Whyed. Build o screenshot della selezione personaggio non bastano per sessioni, interazioni o prestazioni.

Non cambiare memorie o configurazioni globali di Claude, installare enforcement, riattivare OpenClaw, avviare molti agenti, generare chiavi o pubblicare live sulla sola base del documento. La prima dimostrazione osservativa puo' essere sviluppata senza questi cambiamenti.

## 17. Domande rimaste, con confini precisi

La direzione di prodotto e' stata chiarita: repo come base 3D, sistema personale come contenuto operativo. Restano da validare i dettagli della prima implementazione e l'ordine A-F, il dispositivo/percorso del lag, cosa esattamente rende 'deterministico' il lavoro, i confini dei comandi a sessioni esterne, i criteri di ricompensa e risparmio e la sede dei vecchi studi/paper. Non fermare la ricerca autonoma per chiedere tutti questi punti insieme.

Gli studi pluriennali citati da Whyed non sono stati ricostruiti integralmente. 02-RICERCA-CLM-8B.md e' una fonte reale sull'alternativa System One, non prova di avere recuperato tutti i paper WhyOffice. Cercarli per progetto/transcript prima di fissare il futuro addestramento.

## 18. Fonti tecniche controllate

- Codice locale WhyOffice a 998af40: building.ts, floor.ts, hooks/server.ts, providers/claude.ts, providers/codex.ts, codex.ts, usage.ts, codex-usage.ts, config.ts, protocol/workers.ts, scene.ts, loop.ts, framerate.ts, features/stanze/index.ts e why/prova-ipad.mjs.
- [Agent Office upstream](https://github.com/AgentSystemLabs/agent-office): conferma la funzione di ufficio per worker e integrazioni; il fork locale e' la fonte del comportamento presente.
- [Eventi Claude Code](https://code.claude.com/docs/en/hooks): documenta ciclo di sessione e SubagentStart/Stop con identificazione del figlio; verificare compatibilita' della versione installata prima di usare nuovi campi.
- [Sorgenti sessioni in office-for-claude-agents](https://github.com/percheniy/office-for-claude-agents): riferimento di implementazione per monitorare sorgenti locali, non software installato o auditato.
- [Gemini rate limits](https://ai.google.dev/gemini-api/docs/rate-limits): quote per progetto, non per chiave, con limiti diversi secondo modello/fascia.
- [LiteLLM failover](https://docs.litellm.ai/docs/proxy/reliability): candidato per fallback e cooldown, non decisione di dipendenza gia' presa.
- [Playwright emulation](https://playwright.dev/docs/emulation): chiarisce il perimetro della simulazione di dispositivi.

## 19. Messaggio operativo pronto per la prossima sessione Claude

Ho capito che WhyOffice deve essere il tuo ambiente per entrare nel sistema personale: la repo e' la base 3D, non il confine dei lavori. Continuo il progetto esistente. Prima leggo il passaggio breve in why/PIANO.md e approfondisco solo le sezioni necessarie di questa specifica e della checklist. Non lancio nuovi agenti per far sembrare popolato l'ufficio. La prima dimostrazione deve mostrare una sessione gia' esistente, il suo badge, un subagente reale, una cartella non Git e un risultato interagibile; consumo senza doppio conteggio e identita' dopo riavvio. Misuro il lag sul percorso reale e distinguo iPad emulato e fisico. Le nuove stanze, voci e API arrivano su questa base, conservando tutte le idee. Riporto separatamente cio' che e' preparato, implementato e provato.
## Precisazione di Whyed: colloqui e telefono interno del gioco

Fonte: richiesta diretta di Whyed del 02/10/2026. Requisito confermato, non proposta di Codex.

- Quando un dipendente viene nell'ufficio personale per comunicare qualcosa, Whyed lo fa sedere davanti a se e discute con lui. La visita deve diventare un colloquio interattivo, con risposte e chiarimenti.
- In alternativa alla visita, il dipendente puo inviare messaggi o chiamare Whyed sul telefono interno del gioco.
- Il telefono del gioco puo ricevere risultati, screenshot e qualunque altro materiale pertinente alla comunicazione.
- Questi canali fanno parte dello stesso ufficio: presenza fisica virtuale, messaggio e chiamata sono modi diversi di parlare con lo stesso dipendente.

Traduzione proposta per Claude, da distinguere dal requisito: collegare colloquio, chiamata, messaggi e allegati all'identita del dipendente e al lavoro/sessione di origine; poter aprire un risultato mentre se ne discute; usare riferimenti ai materiali originali. Il telefono interno richiesto qui non implica l'invio verso numeri reali.

Stato: requisito raccolto nella lista ufficiale; funzione ancora da implementare e provare.
