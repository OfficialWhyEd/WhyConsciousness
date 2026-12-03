# Coucou / WhyNotch
Stato: IMPLEMENTATO MA NON VERIFICATO (da me) — prova: exe release compilato il 03/10 20:01 [visto], 40 file di screenshot e un report CPU nel repo [visto, non aperti]. Non l ho avviato (regola di sola lettura). Nessun test lanciato da me.

1. Identita: fork del progetto open source Coucou (Louis-CFM/coucou, Swift e Tauri 2, MIT). Compagno nel notch del Mac e in cima allo schermo su Windows, controlla le sessioni degli agenti AI. Whyed lo ha trasformato in WhyNotch sostituendo la mascotte Mochi con Aphi (Aphelios). [visto + dichiarato]

2. Dove sta
- E:\Dev\Coucou, branch `whynotch` (il branch `main` segue il remoto originale). Ultimo commit 03/10/2026 20:01. 33 commit in tutto.
- Remote: solo origin = https://github.com/Louis-CFM/coucou.git [visto]. Nessun fork di Whyed: `gh repo list` non mostra nulla con "notch" o "coucou" [visto].
- Non versionati: MATERIALE/ (31 MB, backup e QA di riferimento), WHYNOTCH-SPEC.md, WHYNOTCH-CORREZIONI.md, WHYNOTCH-CURVE-SIRI.md, windows/screenshots (115 MB in totale) [visto da git status e du].
- Build: windows/target/release/coucou.exe (12,9 MB) e coucou-hook.exe (0,2 MB), datati 03/10 [visto]. Nessuna cartella bundle e nessun installer. Esistono solo build intermedie debug.
- Mac e backup vecchio: non cercati.

3. Perche e nato: Whyed (03/10) ha detto "finisci di sistemare Coucou, c e gia il rig di Aphelios". Voleva il notch con la sua mascotte. Voce WhyNotch in lista. [dichiarato in WHYNOTCH-SPEC.md]

4. Problema: vedere a colpo d occhio cosa fanno gli agenti (permessi, lavoro, fine, errore) senza cambiare finestra. In piu, il piacere estetico di Aphi che si sveglia e guarda il cursore.

5. Funzioni reali: cosa e dell autore e cosa e di Whyed
- Originale di Louis [visto in README]: notch/isola, approvazione permessi, sessioni agenti, chat con Claude, Gemini, OpenAI e modelli locali, drop file. Un solo commit di Louis nel log recente (2566843, 03/10, Ollama e LM Studio, #156).
- Aggiunte di Whyed: 32 commit con author "Codex" [visto in git shortlog: Codex 32, Louis 1]. Codex ha lavorato per lui, il git non distingue Whyed da Codex.
  - Rebrand: productName WhyNotch, icone Aphi.
  - Renderer Aphi (windows/src/aphi/renderer.ts) al posto di Mochi. Motore di movimento di Mochi conservato. Pose e occhi PNG copiati da E:\Dev\Mascotte.
  - Apertura per prossimita del cursore con molle. Apertura tenuta dopo circa 3 s, click per aprire e chiudere, ritiro dopo 3 s (8 s se ha cliccato).
  - Teste colorate per i guardiani (sessioni), outline bianca, di base solo la testa e corpo intero nei momenti speciali.
  - Curve concave alla Apple, bagliore Siri e riflesso metallico sul bordo.
  - Sospensione animazioni su sleep di Windows, test CPU nativi, verifica con screenshot.
- Dimensione del cambiamento: 227 file, +4.047 e -1.051 righe rispetto al commit di Louis [visto da git diff --stat].

6. Tecnologie: Tauri 2, Rust, TypeScript, Vite, WebView, canvas. Originale macOS in Swift 6 e SwiftUI.

7. Test e risultati: commit "test(whynotch)" su CPU nativa e stati WebView. build-verifiche.json e verify-whynotch.py citati nei documenti [dichiarato]. Numeri CPU non letti da me. Il file cpu-native-dev-hidden.json esiste, non aperto.

8. Funziona / no
- Dichiarato fatto: il giro del 03/10, fino a curve e Siri.
- Segnali di dubbio: WHYNOTCH-CURVE-SIRI.md dice che la prima versione era "abbozzata, terribile" e fu rifatta (commit a58853c). Le correzioni in 10 punti non risultano tutte chiuse con prova.
- Nessuna attivita dopo il 03/10 nel repo.

9. Maturita: 2 su 5. Prototipo avanzato: compila e l exe esiste. Ma l ultimo lavoro e stato tutto estetico con feedback negativi, nessun installer, nessun uso quotidiano provato.

10. Competenze: Tauri e Rust, animazione a molle, integrazione di un rig di personaggio, misura CPU, lavoro su base open source rispettando i contratti (id, hook).

11. Personalizzabile per altri: si, come skin. Mascotte e colori sono moduli. Ma vedi licenze.

12. Settori: sviluppatori che usano agenti AI, studi di sviluppo, creator.

13. Problemi aziendali: tenere sotto controllo e approvare gli agenti AI senza interrompere il lavoro.

14. Lavoro mancante prima di un cliente
- Togliere tutto cio che e di Louis: suoni, icone, nome Coucou e Mochi (vedi rischi).
- Cambiare il bundle identifier, oggi fr.louisraille.coucou [visto in tauri.conf.json].
- Installer, firma, auto update, prove su altri PC.
- Chiudere le correzioni aperte e rivedere i 40 screenshot.
- Versione Mac con Aphi (oggi Aphi e solo Windows, il Mac e l originale).
- Pulire MATERIALE e screenshot (circa 146 MB) prima di pubblicare.

15. Potenziale commerciale: basso come prodotto venduto [ipotesi]. Come vetrina tecnica (Aphi vivo, animazioni, Tauri) medio.

16. Assistenza: seguire gli aggiornamenti di Louis, merge del fork, compatibilita con nuovi agenti.

RISCHI (la parte importante)
- Licenza asset [visto, LICENSE-ASSETS.md]: il codice e MIT. Restano riservati a Louis Raillé: nome Coucou e Mochi, personaggio Mochi, icone, SUONI (NotchBuddy/Resources/sounds), media in docs/media e design/. Vietato distribuire o vendere un fork con quel nome, icona, personaggio o suoni, e usarli in modo commerciale. Permesso: uso personale, fork, pull request, mostrare screenshot e video.
- Stato del fork: Mochi e stato sostituito da Aphi (bene). Ma i suoni di Louis sono ancora usati: windows/dist/sounds/*.wav e core/sound.ts li carica [visto: annoyed.wav, approval.wav e altri]. Restano nel repo anche icone dell app Mac e docs/media e design/. L identifier e fr.louisraille.coucou. Il nome "coucou" resta in hook e file (contratto voluto da Whyed).
- Conclusione: per uso personale e vetrina va bene. Per distribuire o vendere servono suoni nuovi (o permesso scritto di Louis), nome e identifier nuovi, rimozione di docs/media e design/.
- Aphi e di Whyed, nessun problema di licenza per quell asset. Regole sue sugli stili: vedi memoria [dichiarato].
- README riga 28: "Some studios showed off gorgeous notch companions… and never let anyone use them" [visto]. E una frase di Louis, non nomina un prodotto. Non so a quale prodotto si riferisca [non verificato]. Se Whyed vendesse WhyNotch andrebbe contro lo spirito "open" del manifesto, da tenere presente.
- Chiavi: grep di pattern sk- e AIza su md, json, ts e rs fuori da node_modules e target: nessuna trovata [visto]. Il README dice che i provider cloud usano la chiave dell utente.

Valore: non risulta un uso quotidiano (nessun commit dopo il 03/10, nessuna memoria che lo dica). Le memorie che nominano il notch (claude-code-mods, luci-specifica-whyed) parlano di effetti bocciati il 03/10 e di una mod di Claude Code come alternativa [lette solo poche righe]. Vendibile solo con asset sostituiti.

Fonti lette: git log, remote, status, shortlog, diff --stat, WHYNOTCH.md, SPEC, CORREZIONI, CURVE-SIRI (prime 60 righe), LICENSE-ASSETS.md, README righe 1-30 e grep, tauri.conf.json (grep), elenco exe e cartelle, memorie claude-code-mods e luci-specifica-whyed (grep).
Fonti non aperte: MATERIALE, screenshots, build-verifiche.json, cpu json, CLAUDE.md del repo, sorgenti .ts e .rs (solo grep), Mac e backup vecchio.
Licenze: MIT sul codice. LICENSE-ASSETS riservata a Louis Raillé per nome, Mochi, icone, suoni, media.
Relazioni Why: Aphi viene da E:\Dev\Mascotte. WhyMotion-Kit e Opus55-riferimenti citati per le curve. Lista lavori E:\Lavori (voce WhyNotch). Alternativa possibile: WhyOffice o mod di Claude Code.
