# Vetrina
Stato: IMPLEMENTATO MA NON VERIFICATO (e un'app interna che ha girato e raccolto voti veri, ma oggi il server e fermo o rotto e non e una vetrina commerciale) — prova: codice letto, decisioni.json e galleria.json contati da me, vetrina.log letto in coda [visto]. Non ho lanciato nulla, nessun test.

1. Identita: NON e il portfolio per vendere. E la "Vetrina" delle referenze visive di Whyed: un server locale che mostra come griglia di card le immagini, gif e video salvati in E:\Referenze (soprattutto Pinterest), con anteprime, voto si/no/forse, categorie di stile, galleria dei suoi video fatti, libreria e pagina /banco. Serve a lui per scegliere lo stile, non ai clienti.

2. Dove sta [visto]: E:\Dev\Vetrina. 850 MB, circa 10.800 file (cache 828 MB con circa 3.970 anteprime webp/mp4, backup 3,4 MB, public 7,3 MB, smista 11 MB). Nessun repo git. Ultima modifica cartella 12/11/2026; il codice principale e fermo al 10/10 (server.js), la galleria al 15/10, la cache al 12/11. Repo GitHub: nessuna con questo nome tra le 47 di OfficialWhyEd (gh repo list, sola lettura). La repo WhyPortfolio (Next.js 14, GSAP, Lenis, sound engineer e audio dev, luglio 2026) e il vero portfolio e non c'entra con questa cartella [dichiarato dalla descrizione GitHub, non aperta]. Mac e backup E:\05: non cercati.

3. Perche e nato [visto nel commento di server.js, dichiarato in memoria]: "backend delle referenze visive di Whyed". Dalla memoria (feedback-niente-particelle-3d-generiche, feedback-mix-componenti-mai-da-zero, feedback-video13-3-su-10): i "si" della Vetrina sono il suo gusto, grafica piatta bianco e nero, e servono come punto di partenza per i video WhyMotion. Aperta da iPad via WhyOcto in home (feedback-barra-alta-app-in-home, 02/10).

4. Problema che risolve: non perdere e non rivedere a caso centinaia di referenze; dare ai video un gusto misurato dai suoi voti invece di un'estetica generica da AI.

5. Funzioni reali [visto nel codice]
- server.js (33 KB, porta 4181 http, 4182 https, zero dipendenze, ffmpeg nel PATH): scansiona E:\Referenze in sola lettura, crea anteprime in cache\, manda eventi live (SSE), API /api/items, /api/decidi, /api/categorie, /api/nota-stile, /api/stato, /api/ping. Legge anche le chat di Octo (E:\Dev\Octo\data\chats). Mostra il link Pinterest originale di ogni pin.
- avvia.js: avvia in background e stampa link PC e LAN con chiave in ?k=.
- public: index.html (griglia), video.html (galleria video con voto), libreria.html, hero-gl.js, cartella seq. index-provvisoria.html di prova.
- galleria.js (21 KB): galleria dei video prodotti dal vivo, cartelle in galleria-cartelle.json (spot nightpunk, aphi mascotte, beatcut, fruitfly, lyrics ti ricordi e altre).
- categorie.json: 26 voci, tra cui 12 stili con nomi propri (Bestiario Tagliente, Alfabeto Emotivo, Segnaletica Orbitale, Tipo Vivo, Bio-Tech Totem...) e gruppi tipo Mascotte, UI minimale, ASCII dither motion, Transizioni e morph.
- codici.js/json: codici corti (A1, B1...) che puntano a una referenza e al suo stile.
- Certificato proprio (cert\) per aprire la pagina in https da iPhone.

6. Componenti: Node puro (http, fs, crypto, zlib), ffmpeg, HTML/JS a mano, JSON come database. Nessuna AI dentro.

7. Test e risultati: nessun test. Numeri miei [visto]:
- decisioni.json: 624 referenze con voto: 211 si, 371 no, 40 forse, 2 senza voto. Date dal 29/09 al 02/10.
- galleria.json: 462 voti ai video (voto mio e taste, anche da Codex).
- vetrina.log (275 KB, ultimo 12/11 14:41): 196 righe "spawn ffmpeg ENOENT" all'ultimo avvio, cioe ffmpeg non trovato nel PATH, quindi niente nuove anteprime; il resto del log mostra https su 4182 e scansione di E:\Referenze. vetrina.pid esiste ma non ho verificato se il processo gira.

8. Cosa funziona / cosa no
Funziona [visto nei dati]: ha raccolto 624 decisioni vere e 462 voti, e la cache ha circa 3.970 anteprime gia fatte. Gli appunti di stile sono usati davvero nei video [dichiarato, memoria].
No: all'ultimo avvio ffmpeg mancava dal PATH; nessun README; nessuna pagina di servizi, prezzi, contatti o portfolio pubblico; solo uso locale su rete di casa.

9. Maturita: 3 su 5 come strumento personale (usato, con dati reali, ma senza documentazione e con l'errore ffmpeg), 1 su 5 come vetrina per clienti.

10. Competenze: curatela di referenze visive, sistema di voto e gusto misurabile, backend Node senza dipendenze, anteprime video con ffmpeg, PWA/https locale per iPad e iPhone.

11. Personalizzabile per altri: in teoria come "moodboard con voti" per un creativo, ma i percorsi E:\Referenze e Octo sono fissi nel codice.

12. Settori: motion design, direzione creativa, agenzie video che devono allineare il gusto con un cliente.

13. Problemi aziendali: scegliere lo stile con un cliente guardando e votando referenze invece di descriverlo a parole [ipotesi].

14. Lavoro mancante per usarla domani per vendere
- Non e fatta per vendere: serve un'altra cosa. Il portfolio vero e il repo WhyPortfolio (non letto qui) o il materiale del lavoro-portfolio.
- Dalla Vetrina si potrebbe estrarre solo una pagina "il mio gusto / il mio metodo" con i "si" migliori, ma sono immagini di altri su Pinterest: copyright, non mostrabili al pubblico.
- Se invece serve come strumento: rimettere ffmpeg nel PATH, scrivere un README, git, togliere le referenze di altri prima di ogni condivisione.

15. Potenziale commerciale: basso come prodotto o vetrina [ipotesi]. Medio-basso come strumento di brief creativo con clienti, solo con un'altra veste e con immagini proprie.

16. Assistenza e manutenzione: pulire cache e backup (850 MB), riavvio del server, ffmpeg. Nessun costo se resta personale.

Dati privati e rischi [visto]: in cert\ ci sono chiave privata e CA del certificato (ca-chiave.pem, chiave.pem) e anche una copia vecchia in backup\cert-0710-vecchio; chiave.txt contiene la chiave d'accesso (12 caratteri, non copiata qui). L'avvio stampa l'IP della LAN di casa. Le referenze sono contenuti di altri (Pinterest). Niente di tutto questo va pubblicato o messo in una repo. Nessuna credenziale di servizi esterni vista.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyTFT, elenco cartella, package.json, avvia.js (inizio), server.js (prime 30 righe e grep di rotte, porte e certificato), decisioni.json, galleria.json, categorie.json, galleria-cartelle.json, codici.json (conteggi e inizio), coda di vetrina.log, titoli HTML di public, grep "vetrina" nei nomi e righe della memoria (banco-video-efficienza, feedback-barra-alta-app-in-home, feedback-mix-componenti-mai-da-zero, feedback-niente-particelle-3d-generiche, feedback-video13-3-su-10, feedback-stati-con-la-w, solo le righe con la parola), grep in E:\Lavori\STATO.md (zero risultati), gh repo list.
Fonti non accessibili o non aperte: contenuto delle pagine HTML oltre il titolo, galleria.js, E:\Referenze, Mac, E:\05, repo WhyPortfolio, i file backup, i PEM (volutamente non aperti).
Licenze e dipendenze: nessuna dipendenza, nessuna licenza. Non risulta online: nessun CNAME, nessuna config di deploy, nessuna URL pubblica nei file guardati (grep tailscale/ngrok/vercel/netlify/cloudflare: nulla); solo LAN.
Relazioni: alimenta WhyMotion e WhyMotion-Kit (pagina /banco, banco-video-efficienza); legge le chat di Octo/WhyOcto; la galleria mostra video di SpotNightpunk, Mascotte/Aphelios, BeatCut, FruitFly.
