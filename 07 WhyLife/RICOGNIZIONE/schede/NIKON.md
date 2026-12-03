# NIKON (famiglia di due cartelle)
Stato: PROTOTIPO — prova: la copia SD e i video di test esistono sul disco [visto]. Il test di sincronia con l'iPhone e dichiarato riuscito in memoria, non verificato da me. Nessuno script nelle cartelle.

1. Identita: archivio dei file della scheda SD della Nikon D3100 (foto e video) piu 5 video di test per il metodo "video Nikon + voce registrata con l'iPhone".

2. Dove sta [visto]
- E:\Dev\NIKON FOTO E VIDEO ESPORTATI: 3421 file, 15,8 GB, nessuna sottocartella. 3386 JPG, 34 MOV, 1 CSV (_MANIFEST_SD_ORIGINALE.csv, 3420 righe). Data di modifica dei file: 28/10/2026 (tutti, copiati insieme), manifest 30/10.
- E:\Dev\NIKON NUOVI VIDEO: 5 file, 3,3 GB: DSC_0001.MOV (393 MB), DSC_0002.MOV (884 MB), DSC_0003.MOV (356 MB), DSC_0004.MOV (1,03 GB), "Video 4 con audio iPhone.mp4" (638 MB). Date 30/10/2026.
- Mac, backup vecchio Windows, GitHub: non cercati. Nessun git.

3. Perche e nato [dichiarato, lavori.json #780 e #790]
- 28/10: Whyed chiede di salvare le immagini della SD in "NIKON FOTO E VIDEO ESPORTATI" prima di cancellare o riusare la scheda.
- 30/10: la D3100 non ha ingresso microfono, quindi video Nikon + voce iPhone sincronizzata da Claude (#790).

4. Problema che risolve: non perdere i file della scheda; ottenere video con immagine Nikon e audio buono.

5. Funzioni reali [visto]
- Il manifest elenca per ogni file cartella originale, nome, data di scatto, byte, nome copiato. Cartelle SD: 100D3100 (999), 101D3100 (979), 102D3100 (999), 103D3100 (443).
- Date di scatto dal manifest: dic 2019 (1337), gen 2020 (281), set 2020 (19), mag-lug 2021 (1689), 2022 (95 circa). Sono foto vecchie, non lavoro recente.
- 3385 JPG con nome DSC_xxxx, 1 file _DS~xxxx. Alcuni nomi hanno un suffisso esadecimale (es. DSC_0001_29194001.JPG): sono nomi dati dalla copia quando lo stesso numero ricorre in cartelle diverse [ipotesi, coerente con il manifest].
- 34 MOV di vecchi video (DSC_0407...0635), numeri sparsi.

6. Tecnologie: nessun codice. Strumenti dichiarati in memoria: ffmpeg (copia in screenpipe), correlazione audio, Groq whisper per la trascrizione.

7. Test e risultati [dichiarato in memoria nikon-video-audio-iphone-sincronizzato, non riverificato]
- DSC_0004 + audio iPhone: offset costante 83,772 s, nessuna deriva. File prodotto presente: "Video 4 con audio iPhone.mp4" [visto il file, non l'ho aperto].
- Problema aperto: l'autofocus non tiene il viso. Fuoco manuale escluso da lui.
- Non ho aperto ne foto ne video. Non ho fatto ffprobe.

8. Cosa funziona / cosa no
- Funziona [visto]: la copia della SD e completa rispetto al manifest (3420 righe, 3421 file con il manifest stesso).
- Funziona [dichiarato]: sincronia iPhone.
- Non risolto [dichiarato]: AF in video, luce, USB live view impossibile (#779).
- Manca: nessuna nota di tagli nelle cartelle, nessun script salvato qui (gli script erano nello scratchpad delle sessioni).

9. Maturita: 2 su 5. Archivio e un test riuscito, ma non e un prodotto ne un flusso ripetibile salvato.

10. Competenze: sincronizzazione audio/video, workflow di ripresa con iPhone e Nikon, archiviazione sicura con manifest, lettura di manuali.

11. Personalizzabile per altri: il metodo (audio iPhone + video camera, sync per correlazione) si puo offrire ad altri creator [ipotesi].

12. Settori: creator, musicisti, piccoli studi video [ipotesi].

13. Problemi aziendali: camere senza ingresso microfono o con audio scarso.

14. Lavoro mancante prima di un cliente
- Salvare lo script di sincronia in una cartella del progetto (oggi non c'e).
- Dire a cosa servono i video di test e se diventano contenuti pubblicati.
- Decidere se tenere 15,8 GB di foto 2019-2022 o archiviarle altrove.
- Risolvere AF e luce, oppure usare WhyCam con iPhone.

15. Potenziale commerciale: basso come prodotto [ipotesi]. Utile come servizio di post-produzione e come materiale per portfolio.

16. Assistenza e manutenzione: nessuna continua. Solo spazio disco da gestire.

Doppioni [visto]: nessuna sovrapposizione. Le due cartelle non hanno file con le stesse dimensioni. I DSC_0001-0004.MOV dei nuovi video non esistono nella cartella esportata (nomi MOV li: 0407-0635). Attenzione: DSC_0001.JPG esiste nell'esportata, nome simile ma estensione diversa, non e doppione. La numerazione DSC_0001 e stata riusata dalla camera su schede diverse.

Fonti lette: elenchi nomi e dimensioni di entrambe le cartelle, manifest CSV (prime righe e conteggi), memorie nikon-video-audio-iphone-sincronizzato e feedback-errori-nikon-30-10, lavori.json voci 779, 780, 790. Stato di 779/780/790 in lavori.json non letto (campo non trovato).
Fonti non accessibili o non aperte: contenuto di foto e video, Mac, backup vecchio, sessioni originali.
Licenze e dipendenze: nessuna. Contenuto personale (probabilmente persone in foto: privacy da tenere in conto) [ipotesi].
Relazioni con altri progetti Why: WhyRec (registra Scarlett in WAV per l'audio), WhyCam (iPhone via cavo, strada per l'uso quotidiano), CanonA2200Webcam (stessa sonda PTP provata sul Nikon, LIVE_VIEW=NO), WhyLive.
