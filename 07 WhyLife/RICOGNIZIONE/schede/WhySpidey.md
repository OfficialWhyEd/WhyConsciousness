# WhySpidey
Stato: PROTOTIPO — prova: codice di animazione presente (GSAP, Remotion, terminale), nessun render, nessun test, un solo commit. Non lanciato.

1. Identita: mascotte pixel-art a forma di ragno per il brand Why, con animazioni (respiro, camminata, salto, minaccia, vittoria). NON e uno scraper ne un crawler: "Spidey" e il ragno. [visto]

2. Dove sta
- Copia dal Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhySpidey. 10 file piu .git, circa 25 KB di codice [visto]. Ultimo commit 06/06/2026 15:11, 1 commit solo ("feat: WhySpidey, mascotte pixel-art ragno, Remotion + GSAP").
- git status: 01_forma_base/index.html risulta CANCELLATO in locale (4,8 KB nel commit). Il README lo cita come SVG base, quindi la copia locale manca della forma base [visto].
- 02_animazioni_gsap/demo_animato.html e VUOTO (0 byte) e non e nel commit [visto].
- GitHub OfficialWhyEd/WhySpidey: PRIVATA, JavaScript, 11 KB, ultimo push 06/06/2026 13:11 UTC. Unico commit uguale a quello locale [visto con gh]. Origin coincide.
- E:\Dev: nessuna cartella spidey. Backup E:\05 BACKUP non cercato.
- Memorie: project_whycalendar.md parla di un "WhySpidey mascotte vivente" BLU dentro WhyCalendar (muove tra 7 zone UI, widget, scie). project_documents_riorganizzazione.md lo elenca tra i progetti. [dichiarato] Il colore del README e bianco sporco #f4f4f0, non blu: la visione WhyCalendar non coincide col codice.

3. Perche e nato: mascotte del brand Why, "struttura modulare identica al progetto blindato" [dichiarato nel README]. Il ragno e anche la mascotte del design di WhyPost (pixel art 8-bit con ragno). [ipotesi di collegamento]

4. Problema che risolve: dare al brand Why una mascotte animata riusabile in video, siti e terminale. Non risolve un problema aziendale diretto.

5. Funzioni reali [visto nel codice, non eseguite]
- loops.js (2,8 KB): respiro e blink.
- locomotion.js (4,5 KB): camminata a 8 zampe, salto.
- reazioni.js (3,5 KB): minaccia, vittoria con giro 360, no con la testa, reset.
- sfondo_web.html: sfondo con griglia e fili di ragnatela.
- Root.tsx e WhySpidey.tsx (6 KB): due composizioni Remotion, Idle 1920x1080 a 60 fps (4 s) e Sticker 512x512. Il ragno e disegnato come rettangoli in codice.
- 05_terminal/whyspidey.js (8,4 KB): animazione nel terminale con mezzi blocchi Unicode e colori ANSI, modi idle, walk, jump. Non nel README.
- Il README spiega anche un prompt per riprendere il lavoro con Claude.

6. Componenti: JavaScript, GSAP 3, Remotion (React/TypeScript), SVG, Node.js. Nessun package.json trovato, quindi non si puo installare come e [visto: non presente nell'elenco].

7. Test e risultati: nessun test, nessun render mp4, nessuna immagine. Test non lanciati (nessun package.json, niente installazioni).

8. Cosa funziona / cosa no
- Probabile: le animazioni GSAP e il terminale (codice leggibile, completo). [ipotesi]
- Non verificato: i render Remotion. Manca package.json. Manca la forma base SVG in locale, e le funzioni GSAP cercano gli ID (#zampa-sx-1 ecc.) che stanno proprio in quel file. Il demo HTML e vuoto.
- Incoerenze: il README dice SVG viewBox 100x100, il terminale usa viewBox 200x200, Remotion disegna rettangoli in coordinate diverse. Tre versioni del ragno non allineate. [visto]

9. Maturita: 1 su 5. Un solo commit, tre implementazioni non allineate, manca la base e la configurazione.

10. Competenze che dimostra: animazione a codice (GSAP, Remotion), pixel art, character animation (gait, anticipazione, impatto), arte nel terminale, nome e identita di brand.

11. Personalizzabile per altri: si, come mascotte per un brand (colori, forma, comportamenti), ma e piccolo e senza pacchetto.

12. Settori: branding, video social, siti con mascotte, giochi leggeri [ipotesi].

13. Problemi aziendali che risolve: nessuno diretto. Dare un volto animato a un marchio.

14. Lavoro mancante prima di un cliente
- Recuperare 01_forma_base/index.html (sta su GitHub privato) e unificare le tre versioni del ragno.
- Aggiungere package.json, fare un render di prova e salvare un mp4 o una gif come prova.
- Decidere il colore (bianco o blu) e il rapporto con WhyCalendar e WhyPost.
- Nessun rischio legale visto: nessun dato personale, nessun scraping, nessuna chiave. Attenzione solo al nome "Spidey" (richiama Spider-Man, marchio altrui) se diventasse un prodotto: da valutare.

15. Potenziale commerciale: basso come prodotto a se [ipotesi]. Medio come asset di brand dentro WhyCalendar, WhyPost o altri progetti Why.

16. Assistenza e manutenzione possibili: nuove animazioni, export in gif e video, versioni per sito, aggiornamenti Remotion e GSAP.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyPost, README, .gitignore, intestazioni dei file js e tsx e html (prime 25-30 righe), elenco file, git log, git status, git remote, gh repo view, gh api commit, memorie project_whycalendar e project_documents_riorganizzazione (solo grep).
Fonti non accessibili o non aperte: 01_forma_base (cancellato in locale), demo_animato.html (vuoto), corpo completo dei file oltre le prime righe, backup E:\05 BACKUP.
Licenze e dipendenze: nessuna licenza. Dipendenze dichiarate GSAP 3 e Remotion, senza package.json.
Relazioni con altri progetti Why: collegato a WhyCalendar (mascotte vivente prevista) e al design di WhyPost (ragno pixel art); stessa famiglia grafica Why, stile pixel.
