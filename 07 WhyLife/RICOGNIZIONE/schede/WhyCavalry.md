# WhyCavalry
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: codice e README presenti, nessun test, nessun report. Solo Mac, non provabile su questo PC Windows. Test non lanciati.

1. Identita: app Electron e server MCP che trasformano una descrizione a parole in codice Cavalry.js, lanciato nella scena aperta di Cavalry con AppleScript. [dichiarato README, codice visto]

2. Dove sta
- Mac (copia): E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\WhyCavalry. 46 file (senza .git), 3,8 MB, file del 18/10 [visto].
- Git locale: remote origin OfficialWhyEd/WhyCavalry. Ultimo commit 07/06/2026 "unique hero visual". Altri 4 commit dal 06/06 [visto].
- Stato git locale: modifiche non committate (WhyCavalry.command, make-icon.sh, daemon.sh) e cartelle docs/ e renderer/ CANCELLATE nella copia [visto]. Cioe l'interfaccia (renderer/index.html, renderer.js, style.css) manca in questa copia ma e nella repo GitHub.
- GitHub: OfficialWhyEd/WhyCavalry, PUBBLICA, JavaScript, creata 06/06/2026, ultimo push 07/06/2026, 3 stelle, NESSUNA licenza [visto con gh]. File: README, app.js, electron-main.js, preload.js, renderer, docs, src, cavalry-scripts, assets [visto].
- Sito dichiarato: officialwhyed.github.io/WhyCavalry (non controllato da me).
- E:\Dev: nessuna cartella cavalry [visto]. Backup vecchio Windows non cercato.
- Memorie: project_whycavalry_mcp.md, github-officialwhyed.md.

3. Perche e nato: Cavalry non ha API HTTP, quindi bridge a file: l'MCP scrive JSON in ~/.whycavalry/cmd/, uno script dentro Cavalry li esegue e scrive il risultato in res/. Riferimento di ispirazione: Scenery.io. [dichiarato in memoria]

4. Problema: oggi si scrive il codice in una chat, si copia, si incolla nello Script Editor di Cavalry. Qui no.

5. Funzioni reali [visto nel codice]
- Server MCP in src/index.ts (802 righe) con tool per scena, livelli, animazione (scene.ts, layers.ts, animation.ts). La memoria dice 17 tool, non contati da me.
- 7 template di movimento: kinetic_text, logo_animation, lower_third, particles, text_reveal, shape_morph, data_viz_bars (motionTemplates.ts, 160 righe).
- Bridge Cavalry-Bridge.js (72 righe) e daemon shell che clicca il menu Scripts di Cavalry con osascript.
- App Electron che chiama la CLI di Claude (`which claude`, claude --print) [visto in electron-main.js; la riga del comando completa non letta].
- Memoria delle conversazioni nella sidebar [dichiarato].

6. Tecnologie: Electron 33, Node, TypeScript, MCP SDK, AppleScript, Claude Code CLI. Nel package.json restano anche @anthropic-ai/sdk e @google/generative-ai, non usati dal README [visto].

7. Test: nessun test. Nessun report. Claim del README "sotto 3 secondi" e "funziona al primo colpo" NON provati.

8. Funziona / no
- Non so se gira: non ho potuto provarlo (Mac, Cavalry, osascript).
- Il bridge richiede ancora un passo manuale: incollare lo script in Cavalry e premere Run [dichiarato in memoria]. Questo contraddice "zero copy-paste" del README. [ipotesi di incoerenza, da verificare]
- Il path di setup nel README e /Applications/WhyCavalry.app, solo Mac.
- Copia locale incompleta (renderer cancellata).

9. Maturita: 2 su 5. Architettura sensata e README curato, ma nessuna prova di funzionamento, nessuna licenza, interfaccia assente in copia.

10. Competenze: MCP, Electron, automazione macOS, bridge verso software chiuso, prompt su API di un tool di nicchia, landing e README.

11. Personalizzabile per altri: si. Stesso schema (bridge a file piu AppleScript) vale per After Effects, Blender, Figma. Template modificabili.

12. Settori: motion design, social video, agenzie creative, broadcast grafico.

13. Problemi aziendali: velocita nella prima bozza di animazione, ripetitivita, chi non sa scrivere script.

14. Lavoro mancante prima di un cliente
- Provarlo su un Mac con Cavalry e registrare un video di 30 secondi che funziona.
- Eliminare il passo manuale del bridge, o dirlo chiaro nel README.
- Ripristinare renderer/ nella copia e committare (serve il suo via).
- Aggiungere licenza.
- Togliere dal README i claim non misurati o misurarli.
- Togliere dipendenze inutili (SDK Anthropic e Google).
- Decidere se serve la CLI di Claude dell'utente (abbonamento Pro) o una chiave: la ToS dell'abbonamento per uso in app di terzi va controllata. [ipotesi]

15. Potenziale commerciale: basso come prodotto, medio come vetrina e contenuto per motion designer [ipotesi]. Cavalry e a pagamento (Scene Group) e solo Mac: pubblico piccolo ma fedele. Ha senso come esca e come pezzo di portfolio.

16. Assistenza e manutenzione: va seguita ad ogni aggiornamento di Cavalry (API script cambiano) e della CLI di Claude. Template nuovi su richiesta.

Rischi
- Chiavi: nessuna chiave API trovata nella copia (scansione pattern AIza, sk-ant, gsk_, sk-) [visto]. Repo GitHub pubblica non scansionata da me, ma e quasi uguale alla copia [non verificato].
- Licenza: nessuna, quindi legalmente tutti i diritti riservati, non riusabile.
- Dipendenza: Cavalry (software di Scene Group, a pagamento) e macOS. Non e affiliato [ipotesi: aggiungere disclaimer].
- README contiene link Discord e Instagram personali pubblici (visto).

Legame con WhyMotion: WhyMotion-Kit e WhyMotion producono video a codice (Remotion, HyperFrames, Blender). WhyCavalry sarebbe un altro motore, per Cavalry. In E:\Dev\WhyMotion-Kit non ho trovato riferimenti a Cavalry [visto, ricerca nei .md di primo livello]. Oggi sono due mondi separati. Utile a un motion designer su Mac: si, se funziona. Su Windows: no.

Fonti lette: README, package.json, .gitignore, WhyCavalry.command, daemon.sh, git log/status, gh repo view e contents, memoria project_whycavalry_mcp.md, github-officialwhyed.md, scansione chiavi. Fonti non accessibili: sito GitHub Pages (non aperto), Cavalry, backup E:\05.
Licenze e dipendenze: nessuna licenza; Electron, MCP SDK, TypeScript; richiede Cavalry e Claude Code CLI.
Relazioni: WhyMotion, WhyMotion-Kit, github-officialwhyed.
