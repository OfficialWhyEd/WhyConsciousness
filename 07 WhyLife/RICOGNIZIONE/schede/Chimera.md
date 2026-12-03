# Chimera (famiglia: chimera, chimera-lab, chimera-out)
Stato: IMPLEMENTATO MA NON VERIFICATO (da Whyed) — prova: il motore e di altri e ha i suoi test e report; di Whyed ci sono solo 19 file di prova audio e MIDI, nessun test o report suo.

## 1. Identita
Chimera e un sintetizzatore di voce a modellazione fisica (polmoni, corde vocali, gola, bocca simulati, niente campioni). Non e un progetto di Whyed: sono due cloni di progetti altrui piu una cartella di uscite sue. [visto]

## 2. Dove sta
- E:\Dev\chimera: clone di github.com/jamesondh/chimera-vocal-synth (remote origin). 1 commit, autore Jameson Hodge, 11/11/2026. 86 MB, circa 180 file senza target e .git (le due cartelle insieme: 562 file di sorgente). Licenza MIT. [visto]
- E:\Dev\chimera-lab: clone del fork github.com/Franzlazarus/chimera-lab (remote origin). 1 commit, autore Franzlazarus, 09/11/2026, "Document community fork...". 390 MB con target. Aggiunge crates/chimera-plugin (VST3 per Mac Apple Silicon e Ableton Live). [visto]
- E:\Dev\chimera-out: 19 file, circa 4 MB, tutti del 11/11/2026. NON 580: i 580 file del conteggio erano le due cartelle di codice insieme, chimera-out ne ha 19. [visto]
- Mac, backup E:\05 BACKUP, repo OfficialWhyEd: non controllati. Nessun remote di Whyed nei due cloni.

## 3. Perche e nato
Dichiarato dal README originale: una voce vera fisica nel browser, senza campioni ne audio neurale; app web prima, plugin dopo. Il fork Lab (di Franz, non di Whyed) nasce per usarla in Ableton come VST3. Perche Whyed l'abbia scaricata: non scritto in nessuna fonte. [ipotesi] interesse per sintesi vocale in Ableton, vicina a WhyCremisi e Mixy.

## 4. Problema che risolve
Avere una voce cantata e parlata sintetica espressiva e controllabile (tipo robot "primitivo" ma realistico), suonabile da MIDI con sillabe per nota. [dichiarato]

## 5. Funzioni reali [visto dai README e dal codice]
Upstream: suonare lingua, labbra, mandibola; testo inglese (CMUdict) o IPA in parlato; canto con piano roll e testo per nota; beatbox; bestiario (uccello, foca, alligatore, elefante); CLI Rust per render offline e confronti con cantante e parlanti veri.
Lab: plugin con editor 2D, modalita MIDI syllables (una sillaba per nota), coro polifonico 2/4/6 voci, patch (Classic, Slime chamber, Throat creature, Talking bass).

## 6. Componenti e tecnologie
Rust (workspace crates chimera, chimera-cli, chimera-wasm, chimera-plugin), WebAssembly, React, Vite, Bun, NIH-plug, egui-baseview, MFA e Whisper per i giudici. Nessun modello AI generativo nel suono. Whisper solo come giudice di comprensione.

## 7. Test e risultati
Numeri del progetto upstream [dichiarato dai docs, non rieseguiti da me]:
- Baseline 07/11/2026: punteggio cantante 1.433 (training) e 1.590 (held-out); parlato, errore parole Whisper 38.7 %; costo 18.3 % di un core (docs/hill-climb/log.md). Il log registra poi esperimenti numerati (jitter, chiusura glottide) con costi spettrali che scendono.
- Whisper sbaglia 2.7 % sulle voci vere e circa 37 % sulla sintesi (docs/speech-comparison.md).
Numeri del fork Lab [dichiarato, crates/chimera-plugin/README.md]: workspace test e pluginval strictness 5 passati; Live ha caricato e salvato la 0.4; carico: 32 % di un core con 2 note, 62 % con 4, 94 % con 6. Test browser bloccato (manca la stdlib WASM sul PC dello sviluppatore).
Miei: test NON lanciati (target presente ma nessun comando preparato, istruzioni vietano build). Di Whyed: nessun report. chimera-lab\dist contiene un chimera-plugin-before-focus-fix.dll del 11/11 alle 18:09, quindi Whyed (o un agente) ha compilato una DLL Windows; non e provato che si carichi. [visto il file, resto ipotesi]

## 8. Cosa funziona / cosa no
Funziona (dichiarato da altri): motore, CLI, plugin su Mac. Per Whyed: provato solo a produrre WAV e MIDI di prova. Il Lab e un VST3 solo Mac arm64, non notarizzato, alpha 0.4. Su Windows non e supportato.

## 9. Maturita
2 su 5 per Whyed (materiale di studio e 5 file di prova). Il codice upstream e ben curato (3 su 5), ma non e suo.

## 10. Competenze che dimostra (di Whyed)
Saper trovare, scaricare e far girare strumenti open source; preparare MIDI e testi sillabati da usare in Ableton (LEGGIMI.txt in italiano, conteggio sillabe). Il codice Rust non e suo.

## 11. Personalizzabile per altri?
Non come prodotto suo. Il motore si puo adattare, ma e di Jameson Hodge.

## 12. Settori
Produzione musicale, sound design, giochi (voci di creature), ricerca su voce.

## 13. Problemi aziendali che risolve
Nessuno diretto per Whyed. Contenuti vocali senza diritti di voce.

## 14. Lavoro mancante prima di un cliente
Non e vendibile cosi: e software altrui. Per usarlo: build Windows verificata, test in Ableton su PC, decisione su licenza (vedi sotto), un accordo o contributo con gli autori.

## 15. Potenziale commerciale
Basso come prodotto di Whyed [ipotesi]. Medio come ispirazione o componente per WhyCremisi e Mixy (voce sintetica), da chiarire sulla licenza.

## 16. Assistenza e manutenzione
Senza basi per offrirla: dipenderebbe da upstream. Eventuale: setup e uso in sessione per artisti.

## Contenuto di chimera-out [visto, elenco]
- Radice: live-male.wav, made-of-air-male.wav, testo.wav, twinkle-twinkle-male.wav (render voce maschile).
- midi/: 3 .mid (test 4 note, "we are made of air", "i can sing anything"), 2 json, 2 anteprime wav, LEGGIMI.txt.
- bloxmon/: hook "blox monn built by fo-pix mee-chee and sneak-so catch them all", 128 bpm, mid, 2 json, p.wav, prova1, prova2, preview. Sembra una prova di brano cantato dal sintetizzatore. Non ho ascoltato nessun audio, quindi non so la qualita. Nomi "fo-pix" e "sneak-so" probabilmente per pronuncia: [ipotesi].

## Rapporto tra le 3 cartelle
chimera = motore e web app originale (upstream). chimera-lab = fork di Franz che aggiunge il plugin VST3. chimera-out = uscite di Whyed generate con questi strumenti, create il 11/11/2026 tra 17:16 e 18:00. Stessa data dei cloni: una sola sessione di lavoro. [visto dalle date]

## Fonti lette
README.md, AGENTS.md, LICENSE di chimera; README.md, LICENSES.md, README-upstream.md (inizio) e plugin README (solo righe 76-97 per i test) di chimera-lab; docs/csd-comparison.md e speech-comparison.md (prime 60 righe), docs/hill-climb/log.md (prime 40 righe); chimera-out/midi/LEGGIMI.txt e bloxmon-hook.json; elenchi cartelle, git log, remote.
## Fonti non accessibili o non aperte
Memoria Claude e E:\Lavori\STATO.md: grep, nessuna menzione di Chimera. Mac, E:\05 BACKUP, GitHub OfficialWhyEd: non controllati. Audio non ascoltati. Codice Rust non letto. Test non lanciati.

## Licenze e dipendenze
- Motore e web app: MIT (Jameson Hodge).
- Adattatore plugin Lab: GPL-3.0-or-later (per via dei binding VST3). Un plugin compilato va distribuito con i sorgenti: attenzione a usarlo dentro un prodotto chiuso.
- NIH-plug ISC, egui-baseview MIT; CMUdict e font con propri avvisi.
- Dati di valutazione (non nel git): Children's Song Dataset CC BY-NC-SA 4.0 (solo ricerca, non usabile commercialmente, non distribuirne audio); TSP speech database licenza BSD semplificata (Kabal, McGill). Whyed non risulta averli scaricati (nessuna cartella ~/datasets controllata, [ipotesi]).
- Nessun modello AI col suo peso: Whisper e MFA solo come giudici negli strumenti.

## Relazioni con altri progetti Why
Nessun legame con WhyLocalLM, WhyQwen o WhyObliter, quindi niente relazione. Legame possibile con WhyCremisi e Mixy (voce in Ableton), WhyMotion (voci di creature) [ipotesi, non scritto]. Regola di Whyed: non toccare repo di altre persone, vale qui (come rick-portal-mod).
