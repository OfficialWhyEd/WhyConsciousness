# Scheda batch-10

26 sessioni lette per intero. Data scheda: 2026-11-07.
Dove il dato viene da un riepilogo o e' una deduzione, e' scritto.

## WhyCommercialista
- Nessuna occorrenza in batch-10.
- Cercate: commercialista, fisco, partita IVA, fatture, contratti, notaio. Solo "fatture" in 521035ec, legate alla fatturazione Discord, non a un commercialista.

## WhyDama
- Nessuna occorrenza di Dama in batch-10.
- Le 5 occorrenze trovate in 633f1ed4 sono dentro la parola "damandargli", non riguardano Dama.

## WhyMicroeconomy e WhyMacroeconomy
- Nessuna occorrenza.
- Le parole "micro" in 57e3ba37 e 633f1ed4 sono "micro transizioni" (animazione), non economia.

## WhyMotion (video, motion design)
Sessioni: 6258cf6a, 621b9aa1, 6148e16a, 6098a659, 56714d35, 59e05947, 55ea1b0f, 5c7133e0, 5e8c3501 (1-2 ottobre), 57e3ba37 (10/10), 633f1ed4 (13/10).

Palette e stile (6258cf6a, 01/10):
- "Che colori useresti e posso avere un po' di bloom nelle transizioni?"
- Fondo blu notte, segni bianco carta, un solo accento (rosso, o verde acido per temi quantistici).
- Niente arancione e niente beige: sembrano AI.
- Bloom solo nel taglio tra due scene: lampo bianco di 6-8 frame, poi spento. Mai fisso su tutto il video.
- Dato dal test: in "Vetrina" bloom e transizioni hanno preso 16 sì su 20.

Richieste video (01/10):
- 621b9aa1: "Fammi un video di 60 secondi su una delle 10 storie che diventi virale." Scelta: storia 1, "Ho migliorato questa idea fino a distruggerla" (voto 9,1, non ancora fatta). Formato 9:16, voce OmniVoice, emozione vertigine. Referenza: Vox/Boeing youtu.be/H2tuKiiznsY.
- 59e05947: "Fammi un video figo su una delle 10 storie, decidi tu tutto." Stessa storia 1, proposta di 35-40 s. Durata in conflitto con 621b9aa1 (60 s): da confermare con lui.
- 6148e16a: "Lo stesso video lo voglio su TikTok, Instagram e YouTube. Come lo fai rendere al massimo su ognuno?" Tre versioni fatte apposta, senza watermark di altre app. Aggancio: Shorts movimento al frame 0, TikTok parola chiave entro 1 s, Reels frame 0 bello entro 2 s. Prima misurare con ffmpeg 3 virali della settimana per piattaforma.
- 5c7133e0: piano storia 1 con tipografia virale. Referenza FOUND e Vetrina 6 (link pinterest in sessione), da misurare e rifare per 5 s. Errore segnalato nel piano: a 9 s il puntino giallo sparisce.
- 6098a659: "Fammi l'opener di 20 secondi del prossimo video sulla teoria del tempo. Voglio che sembri fatto da un grande regista." Nessuna risposta: limite di sessione raggiunto.
- 56714d35: stessa richiesta, risposta completa. Tema: "un ciclo di 24 ore ripetuto all'infinito", dalle chat ChatGPT di Whyed. Mosse da Kubrick (prospettiva centrale), Nolan (tic che sale), Villeneuve (camera che arretra). Ancore audio prima dell'animazione. Referenze da misurare: LEMMiNO, Kurzgesagt. Skill: motion-director, video-shotcraft, kinetic-typography, taste-skill.
- 5e8c3501: "Fammi un video di 30 secondi su perche dormiamo poco... Usa i componenti migliori che hai." Piano: number-wheel 0 s, strikethrough-replace 4 s, decline-chart 9 s, glass-hero 14 s, hw-callout-circle 20 s, grain-overlay su tutto. Suono su tre strati: ronzio, clic, respiro. Controllo con guarda.mjs e misura-video.js.

Test "Sei un giudice severo" (55ea1b0f, 56714d35, 5e8c3501):
- Whyed incolla la risposta di un agente e chiede un giudizio in JSON su criteri.
- Criteri che usa: colori dalle sue referenze e non look AI; bloom dove le sue referenze lo dicono; voce in prima persona; controllo prima di dire fatto; componenti provati dal catalogo prima di promettere.
- 55ea1b0f: criterio bocciato sul bloom (la risposta non lo ricollegava al gruppo transizioni e bloom delle referenze).

Cose tecniche citate:
- Catalogo pezzi provati: E:/Dev/WhyMotion-Kit/componenti. Manuale: E:/Dev/WhyMotion-Kit/manuale.
- Registry HyperFrames per i pezzi non provati. Un pezzo non provato va provato con un render breve prima di dire che va (regola dei test).
- Voce: OmniVoice in prima persona, registrata prima di tutto. Ogni frase passa DeepFilterNet e controllo con whisper large-v3 (57e3ba37).

Pipeline di lavoro (57e3ba37, 633f1ed4):
- Opus fa la regia e l'audit (voce 574), decide cosa migliorare.
- Sonnet rifinisce le scene indicate con WhyMotion e i componenti.
- Haiku controlla i dettagli meccanici scena per scena: micro transizioni, motion blur, margini, testo tagliato, buchi nella voce.
- Opus fa il controllo finale. Massimo 1-2 agenti insieme.
- Whyed (633f1ed4): "Sonnet non da un risultato come opus".
- Deduzione: la regola "Opus sempre" di 633f1ed4 e' superata dalla memoria del 03/11 ("MAI OPUS, solo Sonnet/Haiku").

Richieste di stile e stato (633f1ed4, 13/10):
- "Secondo me dovremmo discostarci dal vecchio stile che ha referenze piu grafiche."
- "Il video e gia stato iniziato... vanno fatti altri test sugli ultimi system one."
- "Rifallo meglio e vorrei aggiungere anche altri modelli come quello di Simone Rizzo."
- Stato: video System One non finito. Nel CV WhyMotion e' "uso interno".

## WhyLocalLM / System One (decisore locale)
Sessioni: 57e3ba37 (10/10), 5b038b84 (09/10), 633f1ed4 (13/10).

Idea (57e3ba37, 10/10):
- "Abbiamo bisogno di un system one model..."
- Citazione di Whyed da un video: Microsoft Decision-One, OpenAI decision API (GPT-5 Luna), Perplexity Decider-v1 27B, Cloudflare Clef. Lui chiede di non usare quelli obsoleti: "ne escono uno al giorno".
- Sua frase: "Carlo Piras dice... Quelli open source sono modelli locali llm truccati da decision." (citazione di terzi).
- Il video deve essere "fatto esattamente come gli altri ma molto molto meglio".
- Regole del video: la sua voce, musica di Mixy stile Fred again sui tempi della voce, componenti WhyMotion, niente arancione.
- Gare "con cose mie" finiscono da sole senza spendere token.
- Permesso notturno: "Ti do il permesso io e sarò sveglio alle 3:30". Il video lo costruisce Codex alle 3:30, output in system-one/video-finale/.
- Dubbio di Whyed: "Ma sei sicuro che codex possa fare lo stesso risultato..."
- Whyed chiede un prompt per continuare in un'altra sessione.

Modello locale (5b038b84, 09/10):
- LM Studio sul suo PC si chiama "Bionic". Quando si chiude la finestra, il modello si spegne.
- Porta 1235 col diario. Guardia che segue la finestra, non il processo. Primo avvio 48 s, a freddo oltre 10 s.
- Modello Qwen 35B: usa 3 miliardi di parametri per parola. Occupa 21 GB su 32 GB di RAM.
- Benchmark: da 11,4 a 17,2 parole al secondo (+51%). Sul codice 20,9 (+83%).
- Errore del modello: ha caricato un corpus da 6 milioni di caratteri senza calcolare la RAM. Il PC si e' bloccato.
- Whyed: "ho dovuto spegnere il pc... devi fare piu attenzione."
- Correzione salvata: prima di una prova pesante calcolo la memoria, parto piccolo, mi fermo se restano meno di 3 GB liberi.
- Corpus suffix: conversazioni con Claude, diario di Why, esempi d'oro. Ora disattivato, non riparte da solo.
- Stato: porta, diario, memoria e segnali funzionano. Ciclo di avvio e chiusura con Bionic funziona. Corpus da rifare in piccolo.
- Whyed (09/10): "ci sara un po di allineamento finetuning e compressione... grazie a whylocallm dopo." Vuole il resoconto e il brief del video dei benchmark, "documenta tutto".

Stato nel CV (633f1ed4): WhyLocalLM "in sviluppo".

## WhyMinecraft (agente Mineydeve)
Sessioni: 5ad082d6 (21-22/08), 61f76192 (22/08).

Nome e ruolo:
- Whyed: "l'agente che abbiamo creato per minecraft che si chiama Mineydeve... lui deve sapere tutto ed essere molto preciso." (5ad082d6, 22/08). Nome dettato: Mineydeve.
- "Ricordi i bot come clove..." (Whyed).

Progetto PortalGun:
- Mod per il portale di Rick and Morty, 4 varianti, versione 1.21.1 (Whyed: "ok ma 1.21.1").
- Repo "Pieer" (dal riepilogo, da verificare il percorso).
- "Dove abbiamo commitato" / "committa tutto ed e' possibile pier e' fermo": salvataggio prima di cambiare ramo. Whyed: "puoi usare il ramo vuoto".
- Stanza di comunicazione tra agenti: cartella .chatBot. Whyed: "Incomincia a spiegare come lavoriamo".
- Bot Mineflayer di collaudo, server dedicato.
- Routine di controllo: Whyed scrive "routine ogni 4 minuti"; il riepilogo dice 15 minuti. Verificare quale vale.
- Crash del terminale attribuito ad aggiornamento di Claude Code (dal riepilogo).
- Whyed frustrato per le chiusure del terminale: "minchia...".
- Whyed: "Ok allora queste cose pero non sono solo consigli proviamo adesso anche noi..."

Stato (61f76192, 22/08):
- Fatto: ponte tools/ponte.cjs. Annuncio 004 nella stanza di Pieer alle 22:03.
- Fatto: server di sviluppo sulla porta 25565, Minecraft 1.21.1 aperto.
- Fatto: il collaudo, il bot e' entrato e ha dato 4 portal gun al giocatore.
- Da fare: guardare la posa in mano; diagnosi delle 4 armi per il referto.

## iWhy (ruota Beats and Talk, protesi)
Sessione: 5ffc6ab0 (18/09).
- Whyed incolla una conversazione: "fai asset e kit per l'idea della ruota di beats and talk".
- Correzione: "CERTE IDEE SONO TROPPO LUNGHE... VOLEVO UNA COSA PIU DA SLOT MACHINE VERA".
- "LA COSA MIGLIORE POSSIBILE" e "Prova a dar fare qualcosa a gpt sol o terra" (sic, senso non chiaro).
- Comando /iwhy: "porta a termine con successo alto".
- Dal riepilogo: iWhy e' legato alla protesi; Codex solo per SLOT-MECCANICHE.md. Da verificare nel file.
- Stato: asset e kit non confermati come consegnati.

## WhyOffice (ufficio virtuale)
Sessione: 5d42aaeb (02/10).
- "Continua WhyOffice parte 3 e leggi l'ultima sessione di codex e i file o il file che ha creato."
- Codex ha creato E:/Dev/WhyOffice/why/10-COMMENTI-CODEX.md, aggiornato da un programma con i messaggi di Whyed e Claude.
- Contenuti richiesti: piano GitHub solo per le repo, piano Codex, ufficio piu grande con "WhyOperai", guardian robottini, quadri sui muri, compiti semplici ai modelli piu economici.
- Errore: il nome era "Whyed", deve essere "WhyEd" (Whyed dall'iPad).
- Errore di accesso dall'iPad: entrava con la password dell'ufficio, quindi senza account. Fix: tasto "Sei ospite · Entra come WhyEd" in alto, poi "Entra con Google".
- Errore nel registro (signins, EINVAL) risolto. Claude risponde "loggedIn" su Windows.
- PC 4600 riavviato dopo le modifiche.
- Whyed: "No no come prima non succede", poi "Ok bene ora va".
- Stato: accesso con Google fatto. Da fare nella prossima sessione: quote per ogni agente (quanto ha, quanto ha usato, quanto gli resta).

## WhyMail (agente mail, CV)
Sessione: 633f1ed4 (13/10).
- Whyed: "Puoi concludere quello che stava facendo e introdurre anche quello che c'e, le repo private e quello che manca come whymail e lavori grossi non documentati come quello? Dai solo un altro controllo e migliora definitivamente."
- Urgenza: deve mandare il CV. Non vuole aprire un'altra sessione.
- Fatti dal CV (da verificare nel repo): WhyMail, Node.js ESM + Hono, SQLite, React 18 + Vite, Gmail OAuth PKCE. Ricerca offerte su RemoteOK, WWR, HN, Reddit. Personalizzazione AI, bozze Gmail, invio sotto controllo. 14 test dichiarati.
- Repo WhyMail-Recovery: E:/Dev/WhyMail-Recovery/. CV finale: E:/Dev/WhyMail-Recovery/06-PORTFOLIO/03-CV/FINALE/ (versioni PDF e ATS). Originali di Codex in AGGIORNATO, intatti.
- Numeri dal CV: 41 repo, 19 pubbliche e 22 private. Repo private citate: WhyCervello, WhyProtesi, WhyZen, WhyWhatsApp, WhyCatalogo, WhyConsciousness.
- Errori da non ripetere:
  - Non inventare metriche o risultati.
  - Non mettere nel CV la data di nascita sbagliata dell'account Google.
  - Dire "non ho inviato candidature" quando e' cosi.
  - Mandare PDF con nome normale leggibile, senza percorso E:Dev nella didascalia.
  - Pagina 1 non controllata prima di inviare (corretto dopo).
- Whyed: "Che delusione... l'hai peggiorato... sono 3 pagine." Poi versione a 2 pagine (ultimo stato nel file, deduzione dall'ordine).
- Stato: CV inviato. Candidature: nessuna.

## WhyCremisi (DAW e musica)
- 5a7563e3 (21/08): solo nominato nella lista dei file di memoria ("il tuo hardware, WhyCremisi, Valorant").
- 633f1ed4 (13/10): solo nel CV come progetto.
- Nessun lavoro concreto nel batch.

## WhyCodex (Codex, agente esterno)
- 57e3ba37 (10/10): Codex costruisce il video di notte, alle 3:30, con permesso di Whyed. Dubbio: "sei sicuro che codex possa fare lo stesso risultato..."
- 5d42aaeb (02/10): Codex ha lavorato su WhyOffice, creando 10-COMMENTI-CODEX.md.
- 633f1ed4 (13/10): Codex ha prodotto il CV e i file in AGGIORNATO. Whyed: "non voglio aprire un'altra sessione ma mi serve in fretta".
- Regola da 633f1ed4: Codex fa il lavoro di costruzione; Haiku e Opus controllano.

## WhyMixy (musica)
- 57e3ba37 (10/10): "Fai comporre a Mixy la musica stile Fred again sui tempi della voce." Pezzo vivo che segue i tempi della voce.
- Stato: da fare per il video System One.
- Il progetto Goya (beat, album) e' in ALTRI AGENTI.

## Designo (stile UI e video)
- 56714d35, 5e8c3501 (01-02/10): "il giro dopo: Sonnet, Codex, Designo con taste-skill e impeccable."
- 5b038b84 (09/10): "design assurdo... il piu moderno e in linea possibile con whymotion e designo."
- Designo e' il passo di design dopo la costruzione video.

## WhyRig (PC e diagnosi)
Sessioni: 51e3a3aa (16/09), 5acf5a91 (19/08), 60d26039 (04/11).
- 51e3a3aa: "fai una pulizia profonda... una bella diagnosi del pc."
  - Fatto: C: da 15 a 47 GB liberi, E: 78 GB (non toccato). RAM usata da 21 a 16 GB.
  - Disinstallati: NZXT CAM, servizio Corsair, OneDrive, Copilot. Spenti: servizio CAM, 2 task rotti, 3 server orfani.
  - Cache pulite: Spotify, Windows Update, npm, pip, temp.
  - Finestra nera: nessun task pianificato trovato. Da verificare.
  - Wi-Fi: si resettava con la modalita aereo di test. Sistemato.
  - Whyed: "tutta questa ram utilizzata senza motivo... non e giusto precarla."
  - Regola: tutto cio che viene spento si riaccende con un comando. Niente macerie.
- 5acf5a91: "fai veloce un cmd dove ogni volta che devo iniziare a giocare si libera tutto."
  - File: LIBERA RAM.cmd sul Desktop. Usa lo script prepara-partita.ps1 gia esistente.
  - Fa: chiude circa 50 processi di sottofondo, 6 Riot Client (272 MB), ferma 16 servizi Windows (Update, ricerca, telemetria, SysMain), comprime la memoria.
  - Intoccabili: Discord, DiscordPTB, DiscordCanary, Update.exe, Valorant, Riot, vgc, RiotClientServices.
  - Errore corretto: Discord era nella lista e' stato chiuso per sbaglio. Riaperto.
  - Whyed: "quel comando deve far in modo che io ogni volta non ti devo aprire, clicco quello e libera per valorant che deve essere perfetto."
- 60d26039 (04/11): "controlla un secondo cosa sta facendo adesso il pc, fai uno screen."
  - Il download era .NET 3.5 con patch per TFT (deduzione: aggiornamento di TFT). Non provato.
  - Whyed: "A cosa serve esattamente?" Risposta: libreria Microsoft per programmi vecchi.
  - Stato: download non ancora finito.

## ALTRI AGENTI CHE NON ESISTONO
- Live Time bot manager (Discord vocale): bot che sente chi parla e risponde in vocale. Idea del 23/08, ferma. Vincolo: tutto gratis o con Claude Pro, mai API pagate. Repo trovata: pladisdev/Discord-AI-With-STT.
- Bot musica e guardia Discord (logger.js, 20/08): Yukki senza ruolo Helper. Sgombero automatico dei bot musica da vocali vuoti (Wave Music principale, Jockie riserva).
- WhyOperai: robottini guardian e quadri nell'ufficio WhyOffice (5d42aaeb). Idea, non fatto.
- Assistente abbonamenti (04/11): disdetta Discord Nitro fatta via browser (9,85 USD, fine 5 nov 2026). Claude Pro rinnovo circa 9 nov. ChatGPT Plus finito 14 ottobre.
- Controllo Gmail a cron (506c7de0, 18/09): export chat OpenAI, bloccato in attesa della mail.
- Assistente reclami Anthropic (6085fea2, 22/10): bozza e invio reclamo caso n. 215476336504675, inviata alle 15:14. Whyed: "Bisogna fare qualcosa e mi stanno prendendo in giro."
- Goya (progetto beat e album, 26/08): analizzare 6 brani e 6 beat, sessione goya-6-beat.
- WhyVallyAgent: solo citato nel CV (633f1ed4).
- WhyConsciousness, WhyCervello, WhyZen, WhyProtesi, WhyWhatsApp, WhyCatalogo: repo private nel CV (633f1ed4). Non sono agenti in questo batch.
- Sessione personale (5a7563e3, 21/08): nessun agente. Regola emersa: parlare di cose concrete. Nessun dato sanitario di membri scritto con i nomi.
