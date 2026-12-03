# WhyOpus55-LabSandbox
Stato: PROTOTIPO (laboratorio di video sperimentali) — prova: 13 cartelle di test con 76 mp4 presenti [visto]. Nessun test automatico, nessuna prova che la pipeline giri oggi.

1. Identita: laboratorio dove Whyed prova cosa sa fare Claude Opus 5.5 nel creare video e animazioni a codice. Ogni esperimento sta in test/NN-nome. [visto nel README]

2. Dove sta
- E:\Dev\WhyOpus55-LabSandbox: 4,8 GB, 3.642 file, 4 commit (24/09, 29/09 due, 20/10 "WIP salvataggio 20/10 (non pubblicato)") [visto]. Working tree pulito. 3.606 file sono tracciati in git, quindi i video pesanti sono nel repo locale.
- Remote: github.com/OfficialWhyEd/WhyOpus5.5-LabSandbox, PRIVATA, nessuna licenza, ultimo push 24/09/2026 [visto con gh]. Quindi i commit del 29/09 e 20/10 NON sono su GitHub (dedotto dal pushedAt, non verificato con confronto dei commit). Il repo remoto pesa circa 49 MB, il locale 4,8 GB.
- Mac e backup vecchio: non cercati.

3. Perche e nato: dal video di g russ "Claude Opus 5.5 Killed Video Editing" (23/09/2026) e da un post Instagram con demo di Opus 5.5. [dichiarato nel README]

4. Problema: capire cosa riesce davvero a fare Opus 5.5 su video, 3D e giochi e costruire un metodo ripetibile, con regole di stile Why.

5. Funzioni reali [visto]
- Metodo a 3 giri (solo audio, riferimento fotogramma per fotogramma, "10 volte meglio").
- Tabella di 9 esperimenti nel README, tutti marcati "da fare" (il README e fermo al 24/09, indietro rispetto al lavoro).
- Cartelle test/10 a test/22: 13 esperimenti reali di video (Why assurdo, la creatura, sogno neve, ricordo dalla fine, corti, rifaccio Vox, riflesso, github recap, lm studio...). 76 mp4, 549 tra wav e blend.
- Strumenti: strumenti/contact_sheet.py, blender/shot.py con shots (1 file ciascuno), .agent-office con hook per vari agenti.
- CLAUDE.md con pipeline (brief, DESIGN, shot spec, codice, contact sheet, render deterministico) e regole (HyperFrames + GSAP, Blender headless, Remotion bannato).
- DESIGN.md e una bozza con quasi tutte le voci vuote "da referenze" [visto].

6. Tecnologie: HTML, Canvas, Three.js, HyperFrames, GSAP, Blender 5.2 headless, FFmpeg, Python, Node (node_modules presenti in test/13). Il repo GitHub risulta "JavaScript".

7. Test e risultati
- Nessun test automatico. Giudizi di Whyed in memoria: sul video 14 "carino ma autoconclusivo, non profondo, manca ancora molto" [dichiarato, letta una memoria]. Video moscerino e test Blender del 29/09 eliminati da lui perche brutti [dichiarato in CLAUDE.md].
- Non ho aperto ne guardato nessun video. Qualita visiva NON verificata.

8. Funziona / no
- Funziona: archivio ordinato di esperimenti con COPIONE e master audio (es. test/20-riflesso) [visto elenco].
- No/non provato: pipeline non rilanciata, README non aggiornato, DESIGN non approvato, landing in docs/ vuota (docs ha 0 file) e cartella video vuota [visto].

9. Maturita: 2 su 5. Molto materiale prodotto e metodo scritto, ma e un laboratorio personale, senza consegna, senza giudizio di qualita finale.

10. Competenze: motion design a codice, regia con agenti AI, pipeline deterministica (frame = f(t)), 3D headless, audio 24 bit/48 kHz, uso di riferimenti, documentazione di metodo.

11. Personalizzabile per altri: il metodo si. I video no, sono tematici (Aphelios, mondo Whyed). Serve riscrivere DESIGN per un cliente.

12. Settori: agenzie video, social media, formazione, musica (videoclip, lyrics, recap).

13. Problemi aziendali: produrre video brevi a basso costo e ripetibili senza montaggio manuale.

14. Lavoro mancante prima di un cliente
- Scegliere 2 o 3 video migliori e farne un portfolio guardato e approvato da lui.
- Pulire: eliminare file temporanei (_p*.png, _muto.mp4), spostare i video fuori da git (4,8 GB).
- Aggiornare README e tabella, chiudere DESIGN.md.
- Decidere il nome (vedi rischi) e la licenza.
- Pubblicare o fare backup dei commit del 29/09 e 20/10.

15. Potenziale commerciale: medio come portfolio e metodo di produzione video, basso come prodotto [ipotesi]. Il valore sta nei video migliori, non nel codice.

16. Assistenza: possibile come servizio di produzione video, non come software. Manutenzione bassa (aggiornare HyperFrames e Blender).

Rischi
- Chiavi: grep di pattern sk-, AIza, gsk_ in js/json/html/md fuori da node_modules: nessuna trovata in test/. Controllo solo di test/, non di .agent-office ne dei file binari.
- Peso: 4,8 GB, file oltre 100 MB presenti (mp4 in test/15-corti, tracce.npz in test/21). Rischio per GitHub (limite 100 MB per file) se si pubblica. Per questo il push potrebbe essere stato fermato.
- Nome: "Opus 5.5" e il nome di un modello Anthropic usato nel nome del progetto e del repo. Solo segnalato, da valutare prima di renderlo pubblico o commerciale.
- Materiale terzi: riferimenti/ contiene 8 screen Instagram, trascrizione di un video altrui e demo di altri autori (15 MB). Diritti non verificati. test/21-github-recap/assets/repos contiene copie di altri repo Whyed.
- Licenza: nessuna sul repo.
- Regola "mai scritte giapponesi": scritta anche in CLAUDE.md del progetto. Non ho verificato i video.
- Duplicati: tutto pesa quanto un archivio, probabili versioni ripetute (15-corti 1,1 GB, 21-github-recap 0,8 GB, 22-lm-studio 0,7 GB, 16-rifaccio-vox 0,5 GB, 13-sogno-neve 0,4 GB con node_modules).

Fonti lette: ISTRUZIONI-SCHEDA, scheda WhyJapan, README, CLAUDE.md, CONSEGNA.md, DESIGN.md, .gitignore (testa), git log e status, gh repo view, du per cartella, elenchi cartelle, righe delle memorie galleria-video e feedback-video14.
Fonti non accessibili o non aperte: i video, COPIONE.md, riferimenti/*, .agent-office (solo elenco), blender/shot.py, Mac e E:\05 BACKUP. Test non lanciati (nessun test presente).
Licenze e dipendenze: nessuna licenza. Dipendenze open source (GSAP, Three.js, Blender GPL, FFmpeg) non auditate.
Relazioni: parente stretto di WhyMotion (stesse regole e skill), usa lo stile Why e le referenze di E:\Dev\Opus55-riferimenti (archivio di Codex, non schedato qui). Il test 21 e un recap di repo Whyed, il 22 tocca LM Studio (vicino a WhyLocalLM). La galleria video lo legge da sola.
