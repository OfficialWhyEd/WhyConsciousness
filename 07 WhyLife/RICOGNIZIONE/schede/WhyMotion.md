# WhyMotion
Stato: IMPLEMENTATO MA NON VERIFICATO come servizio, FATTO VERIFICATO come metodo e libreria di pezzi — prova: 399 componenti renderizzati e votati da Whyed [visto: voti.json, 403 voci, 399 con voto]; 920 mp4 nel kit [visto]; video interi esistono ma i voti di Whyed sono bassi o medi [dichiarato: manuale 2]. Nessun test automatico lanciato da me.

1. Identita: il sistema di motion design e video di Whyed. Un kit (manuale, 399 componenti votati, strumenti di controllo, voce clonata), un agente (whymotion) e una skill (whymotion-kit). Il video si scrive a codice (HyperFrames, GSAP, Remotion, Blender per il 3D).

2. Dove sta: E:\Dev\WhyMotion-Kit, 3,5 GB, circa 11.700 file (3.091 png, 2.264 json, 1.826 html, 920 mp4, 567 py), repo git locale con UN solo commit (20/10, "Primo salvataggio locale"), nessun GitHub [visto]. Ultima modifica cartelle: strumenti 14/10, manuale 13/10. Pesi: componenti 566 MB, lavori 1,9 GB, prove-video 712 MB, asset 165 MB. Mac: Remotion in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Remotion (01-intro-edoardo, 06-neural-identity-edoardo, cornettino-facts, whycremisi-promo, _template) [visto elenco]. Agente: C:/Users/[utente]\.claude\agents\whymotion.md (opus). Skill: C:/Users/[utente]\.claude\skills\whymotion-kit\SKILL.md. Backup E:\05: non cercato.

3. Perche e nato: 29/09/2026 Whyed chiede un agente per tutto il motion; i video servono a "farsi conoscere e aprirmi le porte al mondo" [dichiarato, memoria whymotion-agente]. Riordinato il 01/10 dopo che i video di Claude erano "slop" [dichiarato, ricerca-perche-video-slop].

4. Problema che risolve: fare video motion virali, in stile Vox, Kurzgesagt o spot Apple, partendo da una referenza misurata col codice invece che a occhio.

5. Funzioni reali [visto]
- manuale\ (17 capitoli: gusto, voti, mosse, voce, strumenti, storia, referenze, regia dei maestri, attenzione, racconto, viralita) con molti .bak.
- componenti\: 399 pezzi HyperFrames con voto di Whyed, PROVATI.md, migliori.png, banco.mjs (rende i pezzi), Vetrina per votare (porta 4181).
- strumenti\: finisci.mjs (check, draft, render), prova.cjs (fotogrammi), guarda.mjs (foglio di frame e onda), blender_why.py, pipeline voce (voce-whyed-genera, pulisci DeepFilterNet, monta), importa-nullmotion, sezioni.
- allenamento\CASI.md (106 righe di casi veri), misura-video.js, dataset-preferenze.jsonl.
- AGENTS.md e MOTION_PIPELINE.md: tabella "che strumento per che shot".
- PAPER-WHYMOTION (md 288 KB e pdf 2,6 MB, 01/10).

6. Componenti e tecnologie: HyperFrames (registry Apache-2.0) e GSAP di base, Remotion permesso dal 30/09, Three.js, Blender 5.2, ffmpeg, Whisper large-v3, voce clonata OmniVoice con DeepFilterNet, ElevenLabs, Gemini per immagini, DaVinci/After Effects solo citati. 33 skill motion installate (SkillMotion\INSTALLATE.txt, sorgenti da repo di altri).

7. Test e risultati [visto/dichiarato]
- Voti di Whyed (manuale 2, dichiarati): vecchi video 3,5 e 5; il 16 "rifaccio Vox" riuscito come metodo; il 17 "meglio del solito"; il 18 Kurzgesagt "fatto molto molto bene" (07/10). Ma anche: "ancora mai un wow pieno" e 01/10 "andando sul sicuro, non era quello che volevo".
- Allenamento circa 75% con punto debole noto (memoria 02/10).
- Ti ricordi (videoclip, 08/10): il video completo in prove-video\ti-ricordi-clip e RIFIUTATO [visto: 00-AVVIO-CANONICO]; chiusa solo una prova tecnica da 12 s; revisione-02 in corso al 09/10, nessun esito finale trovato.
- 14/10 System One: scena da 7 s costata ore (Blender 58 s a fotogramma su GTX 1050), "il video lo finiremo fra anni", da rifare [dichiarato, feedback-video-veloce-una-linea]. Non ho trovato il file finale di System One.

8. Cosa funziona / cosa no
Funziona: libreria di pezzi, controllo a fotogrammi, metodo "1 referenza misurata", voce sua pulita. Non funziona ancora: tempi (ore per pochi secondi con 3D), costanza della qualita (il "wow" non e mai stato dato), tanta burocrazia di regole (17 regole, processo a 4 passi, molti .bak). I voti dati da agenti sono sempre stati troppo alti di circa 3 punti.

9. Maturita: 3 su 5. Kit ricco e metodo provato, ma i video finiti sono prove sue o voti medi, e produrre un video intero e lento e fragile.

10. Competenze: motion design a codice, regia e narrazione breve, analisi di referenze (ffmpeg, misure), audio e voce clonata, 3D con Blender, orchestrazione di agenti, cura del gusto con voti.

11. Personalizzabile per altri: si per stile e contenuti (palette, font, voce, testi); i pezzi sono riusabili. Dipende da percorsi E:\ fissi, GPU debole e voce sua.

12. Settori: spot per plugin e prodotti digitali, lyric video e videoclip musicali, intro e promo per creator, explainer, social corti.

13. Problemi aziendali: chi non ha un montatore motion e vuole uno spot o un promo di 20-40 s a tempo di musica con grafica pulita.

14. Lavoro mancante prima di un cliente
- Un campione finito e approvato da Whyed (il suo voto, non il mio) per tipo: spot verticale 30 s, lyric video, explainer.
- Misurare tempo reale di produzione di un video corto con il metodo veloce, senza 3D pesante.
- Pacchetto di consegna fisso (formati 9:16 e 16:9, file sotto 30 MB, revisioni).
- Un portfolio di 3-5 video con data, durata, musica con licenza.
- Chiarire licenze di musica, font e pezzi del registry usati.
- Mettere il kit su GitHub (oggi un solo commit locale) e pulire i .bak.

15. Potenziale commerciale: medio [ipotesi]. Spot e promo di 20-40 s sono vendibili come servizio a 150-300 euro SOLO se il tempo reale per video scende a poche ore e il risultato regge il confronto con un montatore. Oggi non e dimostrato. Lo SpotNightpunk (Blood Vibe, 36 s verticale, 24/09) e il caso piu vicino a un lavoro per cliente.

16. Assistenza e manutenzione: aggiornare HyperFrames (versioni pinnate 0.8.98 e 0.8.140), Blender, font e voce; ogni video richiede ritocchi su richiesta; il kit va tenuto pulito.

## Video finiti: cosa esiste davvero
ffprobe non c'e sul PC, quindi niente durate misurate [visto: non installato]. Date e pesi dai file. Conto: nel kit 920 mp4, ma 858 sono prove dei componenti (429 vetrina + 429 lavoro), 52 sono nel lavoro Ti ricordi (quasi tutte referenze e prove). Nel LabSandbox ci sono 76 mp4, con molte copie "muto" e versioni telefono.
Primi 20 per data (finali, non muti):
1. 24/09 SpotNightpunk "Spot Blood Vibe x Nightpunk" (44 MB, 36 s dichiarati) e v2 telefono (24 MB)
2. 30/09 LabSandbox 10 prova 20 s Why (3,6 MB)
3. 30/09 11 Why assurdo (73 MB)
4. 30/09 13 sogno neve e v2 (59 MB) voto 3,5 dichiarato
5. 30/09 14 ricordo dalla fine (21 MB) voto 5
6. 30/09 15 corti: 1 senza cancellarmi, 2 capire capire, 3 sole pensa troppo, 4 riflesso compresso, 6 in base a cosa, 7 vox migliorato (circa 1 e 150 MB, bocciati o "scarni")
7. 01/10 15 corti 8 testa precisa (199 MB, 26 MB invio)
8. 01/10 16 rifaccio Vox (v1 a v4, 33 MB) prova del metodo
9. 01/10 18 versione compressa Kurzgesagt (27 MB) il piu apprezzato
10. 07/10 20 riflesso (38 MB, versione telefono 13 MB)
11. 08/10 Ti ricordi videoclip v2 (325 MB) e versione telefono (27 MB): RIFIUTATO
12. 09/10 21 Whyed GitHub recap (finale.mp4 27 MB)
13. 18/10 Mac Remotion: 01-intro-edoardo (27 MB), 06-neural-identity-edoardo (20 MB), cornettino-facts (24 e 32 MB)
Totale titoli distinti finiti e mostrati a Whyed: circa 20. I "finiti e approvati da lui con entusiasmo": nessuno trovato scritto; il migliore e il 18.
Il kit oggi produce un video intero o solo pezzi? Entrambi: ha prodotto video interi (come sopra), ma ogni video e un lavoro a mano, con agenti e ore. Come catena automatica "brief in, video fuori" NON esiste: esistono pezzi, controlli e procedura.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyCam.md, agents\whymotion.md (inizio), skill whymotion-kit (inizio), memorie whymotion-agente, ricerca-perche-video-slop, regole-whyed-14-10 (prime 60 righe), feedback-video-veloce-una-linea; nel kit AGENTS.md, MOTION_PIPELINE.md, manuale\2-lezioni-voti.md (inizio), componenti\LEGGIMI.md (inizio), allenamento\CASI.md (inizio), lavori\...\00-AVVIO-CANONICO.md e HANDOFF (inizio), voti.json (conteggio), elenchi cartelle e mp4; SpotNightpunk README e CONSEGNA; LabSandbox README; elenco Mac Remotion.
Fonti non accessibili o non aperte: ffprobe (assente, quindi durate non misurate), contenuto dei video (non guardati), manuali 1 e 3-17, PAPER, GitHub, backup E:\05, whycremisi-promo e _template su Mac, file finale System One. Non ho lanciato test ne render.
Licenze e dipendenze: componenti da registry HyperFrames (Apache-2.0); skill da repo di terzi (licenze non verificate); musica e font dei video non verificati.
Relazioni: SkillMotion (skill installate), Why-Video-Implementazioni (archivio video referenza da analizzare, 0 mp4 dentro), SpotNightpunk (spot Blood Vibe, HyperFrames), WhyOpus55-LabSandbox (esperimenti 10-22), Remotion dal Mac (4 video di ottobre), WhyCremisi (promo), WhyBeatCut (clip nel recap), voce OmniVoice di Whyed.
