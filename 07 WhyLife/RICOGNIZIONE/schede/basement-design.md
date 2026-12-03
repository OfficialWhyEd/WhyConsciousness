# basement-design
Stato: PROTOTIPO (estratto da skillui, non creato da Whyed) — prova: 25 file visti, SKILL.md e DESIGN.md letti, nessuna prova che sia mai stato usato in un lavoro.

1. Identita: skill di design system "basement" generata in automatico dallo strumento skillui, che ha fatto ingegneria inversa del sito della agenzia basement (basement.studio). [visto: DESIGN.md dice "reverse-engineered via static analysis by skillui"; il nome del sito originale e una mia deduzione, vedi rischio]

2. Dove sta
- Mac (copia): E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\basement-design [visto]. 25 file, 2,7 MB, data file 18/10/2026 (data di copia).
- Dentro c'e anche basement-design.skill (892 KB), uno zip con 26 voci, date interne 29/05/2026 [visto con unzip -l]. Quindi la skill e stata generata il 29/05/2026.
- Niente git, niente README. GitHub: nessuna repo con "basement" nel nome (gh repo list, 200 repo) [visto].
- Backup Windows E:\05 BACKUP: non cercato.

3. Perche e nato: non scritto. Dalle memorie [dichiarato]: faceva parte di una raccolta di design di siti altrui (linear, vercel, stake, elevenlabs, basement, localhost) usati come skill (memoria alleggerimento-skill-agenti). Una sessione del 22/10 cita Basement tra le agenzie di riferimento (Lusion, Active Theory, Immersive Garden, Cuberto) per la ricerca design WhyCremisi [dichiarato, AGENTI-WHY/sessioni/f21b7591].

4. Problema che risolve: dare a Claude un riferimento (colori, font, spaziature) per costruire UI nello stile di quel sito.

5. Funzioni reali [visto]
- SKILL.md (19 KB): istruzioni con token di colore, tipografia, griglia 4px, componenti, motion.
- DESIGN.md (7 KB) e references/DESIGN.md (7,5 KB): si differenziano un poco (diff li segnala diversi, non letto il dettaglio).
- screenshots/homepage.png (30 KB): una sola schermata, non aperta.
- fonts: Geist (9 pesi), Geist Mono (9 pesi), flauta-Regular.ttf (non citata nel DESIGN.md che ho letto).
- CLAUDE.md (702 byte) manda a leggere file che NON esistono nella copia: references/ANIMATIONS.md, LAYOUT.md, COMPONENTS.md, screens/scroll/. [visto] Estrazione incompleta.

6. Tecnologie: skillui (analisi statica), Geist e Geist Mono (font di Vercel, licenza OFL [dichiarato, da verificare]). Framework: nessuno rilevato.

7. Test e risultati: nessuno.

8. Cosa funziona / cosa no
- I token sono di bassa qualita [visto]: "surface" e rosso #ff4d4d, il fondo e etichettato "tw-ring-offset-color", compaiono variabili di un embed di tweet (--tweet-border) ripetute piu volte. Il tema e dichiarato "light" ma il bordo e #2e2e2e (scuro): incoerente, il sito originale e probabilmente scuro.
- Una sola screenshot, 7 componenti, 6 colori: estrazione povera.

9. Maturita: 1 su 5. E un output automatico grezzo, incompleto e incoerente, mai rifinito.

10. Competenze che dimostra: uso di skillui per estrarre design system, organizzazione di skill. Nessuna competenza di design originale.

11. Personalizzabile per altri: no, e il design di un altro. Serve solo come studio.

12. Settori: nessuno direttamente.

13. Problemi aziendali: nessuno.

14. Lavoro mancante prima di un cliente: non e un prodotto. Se serve come riferimento: rifare l'estrazione completa o usare i token solo come ispirazione, non copiarli.

15. Potenziale commerciale: basso [ipotesi]. Anzi un rischio, non un asset.

16. Assistenza e manutenzione: nessuna sensata.

RISCHIO COPIA DI DESIGN ALTRUI: SI. Ricalca lo stile di un sito/marchio esistente (basement, agenzia citata dalle memorie). Non pubblicare ne vendere come design proprio. I font Geist hanno licenza libera [da verificare], ma colori, layout e marchio no. flauta-Regular.ttf: origine e licenza sconosciute.

Fonti lette: CLAUDE.md, DESIGN.md (primi 70 righe), SKILL.md (primi 60), elenco zip, 01-ELENCO.md, due memorie e una sessione (solo righe con "basement").
Fonti non accessibili o non aperte: homepage.png, references/DESIGN.md (solo diff), E:\05 BACKUP.
Licenze e dipendenze: Geist OFL [dichiarato]; nessuna dipendenza.
Relazioni con altri progetti Why: ricerca design WhyCremisi (agenzie di riferimento); gruppo delle skill di design altrui (linear, vercel, stake, elevenlabs).
