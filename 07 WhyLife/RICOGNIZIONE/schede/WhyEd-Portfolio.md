# WhyEd Portfolio
Stato: IMPLEMENTATO MA NON VERIFICATO (online e risponde, ma la copia del Mac e vecchia; la versione nuova non e pubblicata) — prova: curl HEAD su https://whyed-portfolio.vercel.app ha dato HTTP 200 [visto]. Build e test NON lanciati: node_modules assente nella copia Mac.

1. Identita: portfolio personale bilingue di Whyed (sound engineer e sviluppatore audio-tech, poi "AI Systems Builder"). Vetrina per aziende e recruiter: progetti, musica, timeline, contatti.

2. Dove sta
- Copia Mac: E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyEd Portfolio [visto]. 121 file, 11 MB. Next.js 14.2, GSAP, Lenis, Tailwind. Cartella .next presente (build), niente node_modules. Ultimo commit 12/07/2026 03:10 ("rimossi Screenpipe/Raincast (non miei), aggiunti i progetti mancanti, mobile e onesta"). Il git della copia e rovinato: git log da errore su oggetti mancanti (e23a49d), mostra solo l'ultimo commit. git status: 3 file cancellati nel working tree (edoardo-frog.png, icona adobeaftereffects, nintendo-ds-tracker.jpg).
- Evoluzione su PC: E:\Dev\WhyPortfolio-evoluzione [visto]. Git sano, ultimo commit 20/10/2026 "WIP evoluzione portfolio (salvataggio 20/10, non pubblicato)", sopra il commit del Mac. Ha node_modules, out\ (export statico con cv e demo), vercel.json, DESIGN.md, EVOLUZIONE-WHY.md, scripts. Next 15.5.27 [dichiarato dal README]. Altra cartella: E:\Dev\WhyOffice-lavoro (non aperta).
- GitHub: OfficialWhyEd/WhyPortfolio, PUBBLICA, ultimo push 12/07/2026 01:10 UTC, homepage https://whyed-portfolio.vercel.app [visto con gh]. Il vecchio nome whyed-portfolio rimanda alla stessa repo. Origin della copia Mac usa il vecchio nome.
- Sito online: risponde 200 [visto]. Contenuto non aperto nel browser.
- Pacchetto statico e CV: E:\Dev\WhyMail-Recovery\06-PORTFOLIO [dichiarato dalla skill lavoro-portfolio, non aperto].

3. Perche e nato: vetrina per trovare lavoro e indipendenza (skill lavoro-portfolio, voce lista #582 ricerca lavoro, #585 claim da provare) [dichiarato]. La voce #708 "portfolio, CV, candidature leggibili in 30 secondi": non trovata con grep su E:\Lavori\STATO.md, cercata solo li.

4. Problema che risolve: far capire in pochi secondi chi e Whyed e cosa sa fare, a chi non lo conosce.

5. Funzioni reali [visto nel codice della copia Mac]
- Sezioni: Preloader, Hero, Marquee, Work (progetti con gallery screenshot), Studio, Ecosystem, Timeline, Lab (terminale), About con contatori, Contact, SideNav.
- Bilingue IT/EN con toggle (lib\i18n.jsx, 78 righe).
- lib\projects.js (215 righe): 17 voci. Software: WhyCremisi, WhyPost, WhyMail, WhyCalendar, WhyEmugba, WhyCavalry, Clack, WhyCasino, WavesCheck, WhyChat, WhyJarv, WhyCremisi V2. Musica: Say I, Ragewings, My Loosing Dreams, Drowning/Liar/Espera, All Over.
- public\projects: screenshot e gallery per molti progetti (hyperframes, ruview, whycalendar, whycasino, whycavalry, whycremisi...).
- Nella versione evoluzione [dichiarato dal README]: nove progetti principali, altri nove espandibili, catalogo strumenti, caso studio WhyMail IT/EN, demo WhyMail con dati finti, CV di ottobre in due versioni (disegnato e ATS). Screenshot WhyMail con candidature reali tolto dalla versione corrente.

6. Tecnologie: Next.js 14.2 (Mac) e 15.5 (evoluzione), React 18, GSAP, Lenis, Tailwind 3, simple-icons. Font Bebas Neue, DM Serif Display, Outfit, JetBrains Mono. Hosting Vercel. Nessun backend.

7. Test e risultati: nessun test nel progetto [visto]. Il README dell'evoluzione dichiara build riuscita, controlli HTTP, cambio lingua, layout mobile, audit npm con segnalazioni [dichiarato]. Non verificato da me.

8. Cosa funziona / cosa no
- Funziona (visto): il sito pubblico risponde 200.
- Non verificato: aspetto, mobile, link, PDF del CV.
- Rischio: la versione online e quella di luglio. La versione di ottobre (piu onesta, con CV e demo) NON e pubblicata. Il portfolio non cita i lavori di oggi: WhyLocalLM, WhyObliter, WhyCode, WhyLive, WhyAlexa, WhyLife [ipotesi da confronto elenco, versione ottobre non letta in dettaglio].
- Dichiarato dalla memoria: 12 progetti su Next 14 (luglio), superata dal README di ottobre.

9. Maturita: 3 su 5. Sito vero e online, design curato, bilingue. Ma vecchio, senza test, copia Mac con git rovinato, evoluzione non pubblicata.

10. Competenze che dimostra: front end creativo (GSAP, Lenis, animazioni), design system, i18n, Next.js statico, presentazione di progetti, onesta nei claim (tolti i progetti non suoi).

11. Personalizzabile per altri: si. Dati in lib\projects.js e Contact.jsx, palette in CSS. Si puo rifare come portfolio per un artista o un tecnico [ipotesi].

12. Settori: freelance creativi, musicisti, sound engineer, sviluppatori [ipotesi].

13. Problemi aziendali: nessuno diretto. Serve a lui per farsi trovare. Come servizio: portfolio su misura per artisti che segue [ipotesi].

14. Lavoro mancante
- DATI PERSONALI nel sito pubblico: email personale, numero di telefono e nome completo sono in components\Contact.jsx e nel README (letti, non copiati). Decidere se tenerli (per candidature va bene, ma e una scelta sua).
- Lo screenshot WhyMail con candidature reali e ancora nella storia git pubblica (dichiarato dal README). Va deciso con lui se riscrivere la storia.
- Pubblicare la versione di ottobre (serve il suo OK), poi aggiornarla con i progetti di oggi e testare IT/EN a 390 px.
- Allineare: una sola cartella viva (E:\Dev\WhyPortfolio-evoluzione), riparare o ignorare il git della copia Mac, rinominare origin.
- Claim da provare (#585), date del CV da confermare con lui [dichiarato dalla skill]. Video WhyLocalLM da allegare.
- Audit npm con segnalazioni: non dire "zero".

15. Potenziale commerciale: alto come arma personale per il lavoro (e il punto della lista #582), basso come prodotto da vendere [ipotesi]. Niente prezzi.

16. Assistenza e manutenzione: aggiornare i progetti ogni mese, aggiornare Next e dipendenze, controllare link e Vercel, tenere CV allineato, tradurre.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyChat, README.md, DESIGN.md (inizio), package.json, elenco cartelle, titoli di lib\projects.js, righe contatti di Contact.jsx (non copiate), git log/status/remote della copia Mac e di WhyPortfolio-evoluzione, gh repo list e view, README di WhyPortfolio-evoluzione, SKILL.md lavoro-portfolio, grep memorie e E:\Lavori (solo nomi), curl HEAD del sito.
Fonti non accessibili: sito aperto nel browser (vietato), voce #708 (non trovata), 06-PORTFOLIO in WhyMail-Recovery (non aperto), memoria project_whyed_portfolio.md (non presente nel grep).
Licenze e dipendenze: tutte open source (Next, React, GSAP con licenza standard gratuita, Lenis, Tailwind); nessuna chiave nel progetto [visto, nessuna cercata a fondo].
Relazioni: vetrina di WhyCremisi, WhyMail, WhyChat, WhyCasino, WhyCavalry, WhyCalendar, WhyJarv. Collegato alla ricerca lavoro (WhyMail, lista #582).
