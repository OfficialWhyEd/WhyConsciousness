# Minecraft (MondoMosche + MoscheVitaWhy)
Stato: IMPLEMENTATO MA NON VERIFICATO (mod compilato e jar presente; prove solo da log del 21/10 notte; nessuna prova in client, voce, Gemini, TLauncher, Aternos) — prova: jar MoscheWhy-1.0.0.jar del 22/10 01:41 [visto], 16 file Java e 1673 righe [visto], test-server7.log con mosca evocata e server fermato senza errori [visto]. Non ho lanciato nulla.

1. Identita: server Minecraft Fabric 1.20.1 con mod "MoscheWhy". Mosche con cervello preso dal connectome reale della mosca della frutta, che giocano al casino, combattono, hanno anima, memoria, sogni e voce. Per Whyed e un amico (Fopix).

2. Dove sta
- E:\Minecraft: 111.052 file ma quasi tutto di terzi (node_modules, build, gioco). Cartelle: MondoMosche (167 MB), mindcraft (clone di Kolby Nottingham, MIT), bot (bot Mineflayer di agosto), mappe (993 MB, mondo Arnis "Elmas"), tools (arnis.exe di terzi). Ultima modifica MondoMosche 22/10/2026. Il 10-11/08 e un lavoro a parte: bot Clove, Gerry e Grack [visto dai nomi dei .bat e da config.json].
- Codice suo in MondoMosche: mod\src\src\main (16 file Java, 1673 righe, resources, texture, ricette), voce\MoscaVoce.py, vita\VitaWhy.py, ricerca\ (4 .md), installer\ (bat, ps1), zip installer 23 MB [visto]. mod\src e un clone di FabricMC/fabric-example-mod, origin ancora quello, 1 solo commit di terzi: il lavoro suo non e in git locale [visto].
- Mod e jar di terzi in mods\ (9 jar su 10): darkcasino, darkspins, YUNG's API e Better Dungeons, Dungeons and Taverns, Fabric API, Cloth Config, GeckoLib, pokermod.
- Mac e backup E:\05: non cercati.
- GitHub: OfficialWhyEd/MoscheVitaWhy, PRIVATA, ultimo push 21/10/2026 22:10, 1 commit "inizio", contiene solo LEGGIMI.md di 44 byte ("Vita delle MoscaWhy: file solo in aggiunta"), disco 0 KB [visto con gh]. Locale e GitHub NON coincidono: la repo e un guscio vuoto, vita\dati locale contiene solo un LEGGIMI.md. Altre repo di OfficialWhyEd per tema (WhyFruitFly, WhyCasino) non aperte.

3. Perche e nato: 21/10/2026, Whyed vuole un server facile da entrare con TLauncher, con casino, dungeon e mosche "senzienti" che provano gioia o frustrazione; i mod visti sui social li trova "troppo base" [dichiarato, memoria progetto-minecraft-mosche-connectome, 26 giorni fa].

4. Problema che risolve: nessuno aziendale. E un progetto di gioco e di ricerca creativa su AI con emozioni e memoria.

5. Funzioni reali [dal codice e dai file, non provate in gioco salvo dove indicato]
- FlyEntity (350 righe): mosca addomesticabile con zucchero, attacca i nemici.
- FlyBrain (60 righe): rete LIF sul sottografo FlyWire v630 (246 neuroni, 5426 sinapsi) in data\connectome\fly_subgraph.json [dichiarato dalla memoria; il json non l'ho ricontato].
- FlyMind, MoscaSoul (269 righe): anima, umore, dialogo; usa Gemini con chiave messa da lui in config. MoscaVita: diario, memoria, sogni, mai sovrascritti. Voce.java + MoscaVoce.exe: voce Edge per mosca.
- CasinoWhy, SlotBlock, CasinoTableBlock: tavolo e slot; usa Poker Mod di terzi.
- Squadra (max 6), SferaWhyItem (richiama o libera), BiosferaBlock (cupola di vetro dove vivono libere), MostroWhy (mostri con anima).
- VitaWhy.py: le fa sognare a server spento (serve chiave).
- config\moschewhy.json: apiKey vuota [visto]. Nessuna chiave letta da me. VitaWhy.py nomina "apikey" ma non contiene chiavi tipo AIza [visto con grep].

6. Componenti: Java, Fabric 1.20.1, Gradle, GeckoLib, connectome FlyWire, Gemini (gemini-2.5-flash in config), Python + Edge TTS (MoscaVoce.exe con PyInstaller), TLauncher, Aternos (non confermato).

7. Test e risultati
- test-server.log fino a test-server7.log (21/10), live-server.log, live-client.log. Letti solo test-server7 e le code.
- test-server7: mosca evocata, zombie evocato, server fermato, 0 righe con error o exception.
- La memoria dice [dichiarato]: tavolo 10 mani, 8 vinte, fiche 10 a 17; uccide zombie, +10 XP. Nei log letti non c'e il dato delle mani.
- live-client.log finisce con BUILD FAILED dopo 3 min 9 s (21/10 23:50). Il jar del 22/10 01:41 mostra che poi e stato risolto [ipotesi].
- Test unitari: nessuno.

8. Cosa funziona / cosa no
Funziona [dichiarato, in parte visto]: compilazione, test server con mosca e zombie. NON provato: audio, fumetto a schermo, Gemini, TLauncher, Aternos, conversazione di MostroWhy [dichiarato dalla memoria]. Mancano: modello mosca migliore, reclute nel dungeon, cooldown creazione, installer provato dall'amico, caricamento su Aternos (login suo). Aternos potrebbe non accettare jar propri [dichiarato, ricerca 04, pagina 403 non letta].

9. Maturita: 2 su 5. Molto codice originale in una notte e idea forte, ma nessuna prova in un client reale e il lavoro e fermo al 22/10.

10. Competenze: modding Fabric/Java, reti neurali spiking su dati scientifici veri, agenti LLM con memoria e personalita, voce sintetica, installer per non tecnici, ricerca prima di costruire.

11. Personalizzabile per altri: lo zip con bat e pensato per un amico. Le chiavi Gemini le mettono loro. Cambiare mondo e nomi e facile; il casino dipende da mod di terzi.

12. Settori: gioco e community Minecraft, divulgazione scientifica (connectome), ricerca su agenti con emozioni e memoria, scuole e musei di scienza [ipotesi].

13. Problemi aziendali: nessuno diretto. Per creator e server community: personaggi non giocanti con memoria e voce [ipotesi].

14. Lavoro mancante prima di un cliente
- Provare tutto in un client vero con TLauncher e un secondo giocatore.
- Rendere reale la repo: MoscheVitaWhy e vuota, mod\src ha ancora origin di terzi. Serve un git suo, senza chiavi, senza run\ e logs.
- Decidere dove gira il server (Aternos non confermato; tunnel bloccato per scelta).
- Pulire la cartella (jar, build, run con logs e mondo di prova).
- README, licenza scelta, credits per i mod di terzi.
- Controllo costi e limiti di Gemini gratis per ogni mosca.

15. Potenziale commerciale: basso come prodotto diretto [ipotesi]. Medio come portfolio, demo di agenti con memoria e contenuto video.

16. Assistenza e manutenzione: ogni nuova versione di Minecraft e Fabric rompe i mod; Gemini cambia limiti e modelli; i mod di terzi vanno aggiornati.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyTFT, memoria progetto-minecraft-mosche-connectome.md, ls e conteggi di E:\Minecraft e MondoMosche, elenco dei file Java con righe, fabric.mod.json (licenza), LICENSE di mod\src (CC0 del template), ricerca\04 (inizio), test-server7.log e code dei log, moschewhy.json (chiave vuota), config.json del bot (inizio, senza segreti), gh repo view e albero di MoscheVitaWhy. La ricerca "737" su lavori.json e finita in background e non l'ho letta.
Fonti non aperte: ricerche 01-03, sorgenti Java (solo elenco e righe), fly_subgraph.json, E:\Dev\FruitFly, resto di mindcraft, mappe, bot\src, MoscaVoce.py, WhyFruitFly e WhyCasino su GitHub, voce lavori #737, Mac e E:\05.
Licenze e dipendenze: mod suo MIT (dichiarato in fabric.mod.json); template CC0. Mod di terzi (darkcasino, darkspins, pokermod, GeckoLib, Cloth Config, Dungeons and Taverns): licenze non lette. YUNG's LGPL e Alex's Mobs GPL [dichiarato, ricerca 21/10]. Dati connectome FlyWire: di solito CC-BY 4.0 con obbligo di citazione [mia conoscenza, non verificato nei file]. Mindcraft MIT. Edge TTS usa un servizio Microsoft non ufficiale, rischio sui termini [ipotesi]. Riferimenti a chiavi in config e VitaWhy.py, vuoti o non letti.
Relazioni: usa il connectome di WhyFruitFly (E:\Dev\FruitFly), anima e sogni affini a WhyAlexa e WhyLocalLM, voce come WhyAlexa, casino vicino a WhyCasino. Fermo dal 22/10.
