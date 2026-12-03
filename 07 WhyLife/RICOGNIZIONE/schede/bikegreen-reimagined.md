# bikegreen-reimagined
Stato: PROTOTIPO (sito costruito e messo online secondo i documenti, ma il codice NON e nella copia che ho letto e non ho potuto verificare nulla) — prova: letti BRIEF, REQUISITI, SITEMAP, CONTINUATION, MESSAGGI_EDO e due memorie Mac [visto]. Non ho aperto il sito online, non ho lanciato nulla.

1. Identita: redesign "d'autore" del sito bikegreen.eu (Bike Green Group, noleggio, vendita e tour in bici in Sardegna, 5 negozi). Stessi contenuti, esperienza nuova: dark cinematico, verde #61a229 come luce, bici 3D che scende, si scompone (exploded view) e si riassembla con lo scroll.

2. Dove sta
- Mac, copia in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\bikegreen-reimagined [visto]: solo 12 file di documenti (BRIEF, BRIEF-PASSATA-LARGA, REQUISITI, SITEMAP, CONTINUATION, MESSAGGI_EDO, 2 loghi in PER-EDO-logo, home.html e loghi in _reference). Ultima modifica file 18-19/10/2026 (copia).
- La cartella app/ (Vite + React) NON c'e in questa copia [visto]. Non l'ho trovata altrove: grep nome file su E:\Cervello\1 DAL MAC (profondita 6), E:\Dev e E:\Lavori (profondita 2) non da altro che la cartella e le memorie. Esiste solo una cartella di sessioni Claude (bridge-pointer.json) in estratto\CERVELLO-MAC.
- GitHub: nessuna repo con "bike" nel nome tra quelle elencate da gh repo list (200) [visto]. Il codice risulta committato (hash a884410 e altri citati in CONTINUATION) ma solo in locale sul Mac o su Vercel [dichiarato].
- Online: bikegreen-reimagined.vercel.app [dichiarato in CONTINUATION e nella memoria Mac, non verificato].
- E:\05 BACKUP: non cercato.

3. Perche e nato [dichiarato, MESSAGGI_EDO 13/07/2026]: Edo scrive "una sfida incredibile... potrebbe portare anche un po di danaro". Brief: pitch premium che stupisce e vende.

4. Problema che risolve: dimostrare a un negozio di bici come potrebbe essere un sito di livello Apple, per proporglielo [ipotesi: l'obiettivo e vendere il redesign].

5. Funzioni reali [dichiarato nei documenti, non verificato sul codice]
- Hero 3D con modello GLB vero (da un configuratore Needle) e exploded view con etichette.
- Sito multi pagina: Negozi, Noleggio, Vendita, Tours, Mappa GPX, Manutenzione, News, Team, Contatti, 6 categorie bici, 9 schede bici, menu laterale, lingue IT/EN/DE.
- Transizione di pagina a tema (bici che attraversa lo schermo), 32 immagini vere dal sito originale.
- Script di controllo citati: sweep-hero, check-hscroll, audit-overflow, check-poster-swap, check-single-descend.

6. Tecnologie [dichiarato]: Vite (rolldown), React 19, TypeScript, three.js con react-three-fiber e drei, GSAP ScrollTrigger, deploy Vercel. Agente designo e cinque skill UI.

7. Test e risultati: audit del 17/07 voto 3/10 su mobile (bici 3D non renderizzava, vuoto nero, menu morti) [dichiarato in memoria Mac]. Sessioni di fine luglio: difetti hero corretti, misure in produzione (bordi 1.35 a 0.85) [dichiarato in CONTINUATION]. Verifiche headless limitate, serve un device vero [dichiarato]. Voto 9/10, richiesto come soglia, non risulta raggiunto in nessun file letto.

8. Cosa funziona / cosa no
Dichiarato: online, hero sistemato su desktop e mobile, scroll laterale risolto.
Aperti secondo CONTINUATION (27/07): esploso solo nella meta alta, linee guida diagonali, ruota posteriore troppo lontana. Mappe tour con percorso animato volute, non confermate fatte.

9. Maturita: 3 su 5. Costruito e online, con molte correzioni, ma il codice qui non c'e, il voto di qualita non e chiuso e non c'e prova di consegna.

10. Competenze: React Three Fiber con modello GLB, animazioni scroll con GSAP, performance mobile, test automatici su scroll e overflow, redesign fedele nei contenuti, uso di agenti e skill UI in parallelo.

11. Personalizzabile per altri: la struttura (hero 3D di prodotto, pagine, categorie, form) si puo riusare per altri negozi di bici o prodotti. L'hero 3D dipende dal GLB (licenza da verificare).

12. Settori: noleggio e vendita bici, turismo sportivo, negozi con prodotto fotogenico, hotel e resort.

13. Problemi aziendali: sito vecchio stile WordPress poco memorabile, poco impatto su mobile, poca emozione. Serve un sito che faccia desiderare il noleggio.

14. Lavoro mancante prima di un cliente
- Ritrovare il codice app/ (Mac originale o Vercel) e metterlo in una repo privata.
- Chiudere i 3 difetti aperti e fare un test su device vero.
- Verificare licenza del modello GLB e delle immagini copiate dal sito originale.
- Capire se Bike Green ha mai visto il lavoro. Nei documenti letti non c'e nessun contatto con il cliente, ne preventivo, ne risposta [visto: assenza].
- Pagamento e contratto: non risulta nulla.

15. Potenziale commerciale: medio [ipotesi]. Come esempio vetrina per "sito premium per piccola attivita" e forte visivamente. Come vendita a Bike Green non c'e prova che sia stato proposto. Niente prezzi inventati.

16. Assistenza e manutenzione possibili: hosting e dominio, aggiornamento prezzi e bici, nuove schede, traduzioni, correzioni di performance su mobile.

Chi e Edo: nei messaggi "Edo" scrive in prima persona il lavoro, quindi e quasi certamente Whyed stesso (nome di battesimo) [ipotesi]. Il cliente (Bike Green Group) e un terzo che non ha commissionato niente per quello che ho letto: lavoro a rischio proprio, proposta. Nei file ci sono indirizzi e telefoni dei negozi nel sorgente home.html: non copiati qui.

Fonti lette: BRIEF.md, REQUISITI.md, SITEMAP.md, CONTINUATION.md, MESSAGGI_EDO.md (prime righe), lista di PER-EDO-logo e _reference; memorie Mac project_bikegreen_reimagined e reference_bikegreen_url; righe di feedback sulle memorie PC.
Fonti non accessibili: app/ (assente), sito online (non aperto), E:\05 BACKUP (non cercato), BRIEF-PASSATA-LARGA e home.html (non aperti).
Licenze e dipendenze: tutto open source lato codice [dichiarato]; modello GLB da configuratore Needle e immagini del sito originale hanno diritti da chiarire.
Relazioni con altri progetti Why: usa designo, le cinque skill UI, impeccable e taste-skill. Stessa dottrina "immagini vere" e "riusare, non rifare" della memoria.
