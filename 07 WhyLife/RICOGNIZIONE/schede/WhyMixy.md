# WhyMixy
Stato: PROTOTIPO come server di strumenti (WhyMixy MCP). FATTO VERIFICATO come metodo di lavoro audio per un cliente reale (Goya). Prova: 1 commit locale 22/10 [visto]; "17 tool provati sul filo, stems e master non provati" [dichiarato, E:\Lavori\STATO.md]; mix per Goya consegnati con esito misto [dichiarato, memorie]. Test non lanciati da me.

1. Identita: WhyMixy e il pacchetto di strumenti audio di Mixy (agente tecnico del suono) esposto come server MCP con tool why_* per usarli dentro WhyCremisi. Intorno c'e il lavoro vero: Mixy fa mix, mastering, stem e ricostruzione beat.

2. Dove sta
- Codice: E:\Dev\WhyMixy, circa 600 KB, 9 file visibili piu .git [visto]: whymixy_mcp.py (16 KB), comune.py, LICENZE.md (scritto LICENZE, con la E), moduli\ (analisi_brano.py, base.py, extra.py, mastering.py 589 righe, voce_campioni.py 788 righe; circa 3.200 righe in totale).
- Git: UN commit, 22/10/2026, "WhyMixy: server MCP con 64 tool why_*". Nessun remote, nessuna repo GitHub trovata (gh: "no git remotes found") [visto].
- Agente: C:/Users/[utente]\.claude\agents\mixy.md (351 righe, 36 KB, ultima modifica 07/11, modello opus) [visto]. Skill: C:/Users/[utente]\.claude\skills\audio-mixy\SKILL.md (22/10) [visto].
- Toolchain: E:\AcapellaLab (ffmpeg, venv_mix, audio-separator) [visto elenco cartella]; script di analisi in E:\Goya\analisi e E:\Goya\stem [visto elenco]. Mac e backup E:\05: non cercati.
- Percorsi fissi: il codice punta a E:\AcapellaLab (cambiabile con la variabile WHYMIXY_HOME).

3. Perche e nato: 22/10 Whyed vuole che WhyCremisi (plugin sul master) abbia dentro le capacita di Mixy. Prima 19 tool, poi 64 [dichiarato, STATO.md]. Il metodo nasce dal lavoro per Goya e dall'errore del 07/11 "tutto il lavoro solo il limiter" [dichiarato, memoria].

4. Problema che risolve: misurare un brano con numeri veri (LUFS, true peak, bande, fase, BPM, tonalita), separare stem e acapella, fare mastering, senza aprire una DAW a mano.

5. Funzioni reali [visto dal codice, non eseguite]
- Server MCP su stdin/stdout, JSON-RPC, libreria standard piu venv.
- Funzioni di misura: LUFS, true peak oversampled, bande (10 fasce 20 Hz-20 kHz), BPM, tonalita.
- Moduli per analisi del brano, mastering (matchering, catena, normalizza), voce e campioni, extra.
- I nomi dei tool non sono scritti come def why_ nel codice (conteggio 0): sono registrati in dizionari TOOLS. Il numero 64 e [dichiarato], non l'ho contato.
- Agente mixy.md [visto]: principio "misura, non tirare a indovinare", ricette ffmpeg ebur128, regole sul cliente.

6. Componenti e tecnologie: Python, librosa, pyloudnorm, soundfile, scipy, noisereduce, matchering 2.0.6, pedalboard 0.9.24, audio-separator (modelli Kim FT2, Mel-Band Roformer, BS-Roformer, htdemucs 6s, MDX23C DrumSep), basic-pitch, ffmpeg 8.1.2, Rubber Band R3 via pedalboard. Altro generatore AI usato per la chitarra (nome non scritto qui).

7. Test e risultati
- 22/10: 17 tool su 19 provati sul filo con un file vero; stems e master NON provati; BPM inaffidabile su stem singoli (basso: 12,4 BPM) [dichiarato, STATO.md].
- Mix master 20MB LIVE, v5: soft clip 4x prima del limiter, GR max 1,4-1,8 dB, contro compressione sopra 3 dB per il 55% del brano con solo limiter su -10 LUFS [dichiarato, ricerca-mastering-pro-07-11].
- Misura vs orecchio: la misura non basta, decide l'orecchio di Whyed [dichiarato].

8. Cosa funziona / cosa no
Funziona: misure LUFS e true peak, stem con Kim FT2 ("sembra registrata in studio"), allineamento BPM, metodo di misura prima di parlare.
No: stem e master via MCP mai provati; collegamento "dal vivo" in WhyCremisi non verificato; chitarra a tempo: errori ripetuti il 06/11 (13 errori elencati da Whyed e Mixy), "ultima opportunita" dato da Whyed; durata sbagliata (72 battute invece di 96): Whyed ha dovuto correggere in Ableton [dichiarato].
Licenze: matchering e pedalboard sono GPLv3, vanno sostituiti prima di distribuire [visto: LICENZE.md].

9. Maturita: 2 su 5 come prodotto (un commit, mai provato su tutto, dipendenze GPL, percorsi fissi). 3 su 5 come servizio fatto a mano: Mixy produce master e stem veri, ma con errori che costano fiducia.

10. Competenze: analisi del segnale e loudness, mastering (clip morbido oversampled piu limiter, catene trap), separazione stem, allineamento a tempo, MCP, Python audio, ricerca di tecniche dei professionisti (Pretolesi, Lord-Alge).

11. Personalizzabile per altri: si, i parametri (target LUFS, true peak, riferimento) cambiano per cliente. Il server funziona solo con i percorsi di E:\AcapellaLab.

12. Settori: musicisti indipendenti, rapper e producer, podcast e voce, video che servono audio pulito.

13. Problemi aziendali: artista senza tecnico che deve ricostruire un beat, avere stem puliti o un master a livello streaming; controllo qualita audio con numeri.

14. Lavoro mancante prima di un cliente
- Provare stems e master dentro il server su file veri e salvare un report con data.
- Sostituire matchering e pedalboard (GPLv3) o dichiarare la licenza GPL.
- Procedura fissa: misurare durata del provino PRIMA, mai dire "fatto" senza ascolto, consegna con waveform a confronto.
- Un caso consegnato e approvato da Whyed da mostrare (prima/dopo con numeri).
- Mettere il codice su GitHub e sistemare il nome LICENZE.md.
- Togliere i percorsi E:\ fissi.

15. Potenziale commerciale: medio [ipotesi]. Il valore e nel servizio (ricostruzione beat, stem, master) e come funzione di WhyCremisi. Come software venduto a parte e basso. Non invento prezzi.

16. Assistenza: aggiornare i modelli di separazione, gestire ogni revisione richiesta dal cliente, ritaratura per genere, manutenzione venv.

## Lavori audio veri consegnati (Goya)
- Cliente: Goya, artista sardo, 12 pezzi previsti [dichiarato, memoria 28/08]. Prezzo dato per i primi 6: 525 totali, acconto 212 incassato in contanti il 29/08 [dichiarato]. Resto 212 allo scatto del saldo: nessuna prova trovata che sia stato incassato.
- NGDO: beat approvato da Goya il 05/09 [dichiarato]; acapella da scegliere.
- SOLO: pacchetto stem e master morbido V10 inviati il 31/10; il tecnico di Goya (Gabri) dice che le voci non tornano perche registrate sul provino con altro arrangiamento; mandata demo di allineamento [dichiarato]. Esito finale: non trovato.
- La mia notte: in valutazione da Goya [dichiarato STATO.md 31/10]; nota skill 15/10: "bocciata", melodia troppo diversa.
- 20MB LIVE: consegnato il 06/11 con durata sbagliata; Whyed ha rifatto in Ableton; prezzo ancora in dubbio (85 o 100) [dichiarato].
- Torno tra poco e Funky: non fatti / congelata.
- Sintesi: 3 o 4 pezzi consegnati, 1 acconto incassato (212), nessuna prova di saldo, qualita non sempre accettata. Lavoro senza compenso a Ste (05/11): rifiutato [dichiarato].

Fonti lette: ISTRUZIONI-SCHEDA.md, WhyMotion.md, codice E:\Dev\WhyMixy (comune.py, LICENZE.md, inizio di whymixy_mcp.py), git log, mixy.md (prime 40 righe), SKILL.md audio-mixy, 5 memorie richieste piu goya-6-beat-ricostruzione, STATO.md (grep), elenchi cartelle E:\Goya e E:\AcapellaLab.
Fonti non accessibili: lavori.json (non esiste in E:\Lavori), conversazioni WhatsApp, file audio (non ascoltati per regola), repo GitHub (nessuna), Mac e E:\05 BACKUP.
Dipendenze e licenze: vedi punto 8. Relazioni: parte di WhyCremisi (collegato in mcp.json), usato da WhyAlbum e dal lavoro Goya, collegato a WhyGrooveMax.
