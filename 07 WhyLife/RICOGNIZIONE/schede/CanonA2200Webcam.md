# CanonA2200Webcam
Stato: PROTOTIPO (la via principale e stata provata sul hardware vero e NON funziona, LIVE_VIEW=NO) — prova: docs\probe_out.txt e sezione 7 di docs\STATO.md del 28/10/2026 [visto].

1. Identita: tentativo di usare una vecchia Canon PowerShot A2200 come webcam per Windows, passando da OBS Virtual Camera.

2. Dove sta
- E:\Dev\CanonA2200Webcam: 269 file, 16 MB, ultima modifica 30/10/2026. Nessun git, nessun README (c'e docs\STATO.md) [visto].
- GitHub: OfficialWhyEd/CanonA2200Webcam non esiste (gh risponde "could not resolve") [visto].
- Mac e backup vecchio Windows: non cercati.

3. Perche e nato: Whyed aveva una A2200 e voleva una webcam migliore per i live [dichiarato, digest TRANSCRIPT-LIVE d-00 e STATO.md]. Lavoro del 27-28/10, partito da sessioni OpenCode.

4. Problema che risolve: dare una seconda camera al PC senza comprarne una. La A2200 parla solo PTP, non UVC [visto in STATO.md].

5. Funzioni reali [visto]
- Client PTP grezzo scritto da lui (ptp_canon.py) e sonda (ptp_probe.py): legge modello, firmware, 53 opcode dichiarati. Ha girato sulla camera vera.
- ptp_webcam.py: mirino PTP verso OBS Virtual Camera. Mai arrivato a girare sulla camera, perche il mirino non esiste su questa unita.
- canon_webcam.py: legge PPM da chdkptp e li pubblica su OBS Virtual Camera. Catena provata senza camera, con 45 frame finti, e rosso pieno riletto da DirectShow [dichiarato in STATO.md, codice visto].
- Script per Nikon D3100 (nikon_probe, nikon_copia_sd): stessa sonda, esito LIVE_VIEW=NO [visto in docs\nikon_probe_out.txt].
- Script WPD, prepara_sd.ps1, installa_driver.bat, avvia_webcam.ps1.

6. Componenti e tecnologie: Python (pyusb, numpy, pyvirtualcam), PowerShell, OBS Virtual Camera, Zadig (driver WinUSB), chdkptp r1528 (Lua), CHDK 1.6.1 build per firmware 100b/100c/100d, ffmpeg dshow. Circa 27 script, 111 file .flt e 84 .lua dentro i kit di terzi.

7. Test e risultati
- Sonda reale 28/10: mirino PC (0x9018, 0x900B, 0x901D) NON dichiarato. AskAboutPcEvf = 0x2005 OperationNotSupported. Scatto in memoria: timeout. Esito: LIVE_VIEW=NO [visto in probe_out.txt].
- selftest_ptp.py esiste. L'ho lanciato su copia no: l'ho lanciato in place con python -I e fallisce per import (No module named ptp_canon, dipende dalla cartella). Non lo conto come test passato. Nessuna scrittura fatta.

8. Cosa funziona / cosa no
- Funziona [dichiarato]: identificazione della camera, driver WinUSB, uscita OBS Virtual Camera.
- Non funziona: nessun video dalla camera via USB. CHDK non si puo caricare via PTP (nessuna SD nella camera, nessun lettore sul PC).
- Strade rimaste dichiarate: CHDK su SD (serve scheda e lettore), oppure uscita A/V con acquisitore da 15-25 euro. Nessuna provata.
- Effetto collaterale: il driver WinUSB toglie la camera da Esplora risorse finche non si disinstalla.

9. Maturita: 1 su 5. Ricerca solida e onesta, ma l'obiettivo (webcam) non e raggiunto.

10. Competenze: reverse engineering di protocolli (PTP), USB/WinUSB, Python, sonde che separano "dichiarato" da "funzionante", ricerca documentale (wiki CHDK, libgphoto2), disciplina sulle prove.

11. Personalizzabile per altri: la sonda PTP riusabile su altre fotocamere (l'ha gia fatto con Nikon). Il resto e specifico di un modello.

12. Settori: streamer e piccoli studi con vecchie fotocamere; poco altro [ipotesi].

13. Problemi aziendali: nessuno diretto. Riciclo hardware vecchio per videochiamate.

14. Lavoro mancante prima di un cliente
- Decidere la strada: scheda SD con CHDK o acquisitore A/V.
- Provare la strada scelta e misurare qualita e fps.
- README, test senza hardware, pulizia di __pycache__.
- Tenere conto che le webcam moderne a 20-40 euro fanno meglio di una A2200 a 320x240 [ipotesi].

15. Potenziale commerciale: basso [ipotesi]. Valore come studio tecnico e portfolio, non come prodotto.

16. Assistenza e manutenzione: nulla di continuo. Dipende da driver, OBS e firmware della camera.

Fonti lette: docs\STATO.md (primi 100 e righe 100-205), docs\probe_out.txt (righe), nikon_probe_out.txt (30 righe), testa di canon_webcam.py e ptp_webcam.py, elenco cartelle, kit\100d\readme.txt (30 righe), digest d-00 (grep), memorie (grep, nessun file dedicato), lavori.json e STATO.md (grep, nessuna voce A2200), gh repo view.
Fonti non accessibili o non aperte: Mac, backup vecchio, sorgenti ptp_canon.py riga per riga, i file .lua e .flt, sessioni OpenCode originali. Non ho acceso la camera ne usato USB.
Licenze e dipendenze: CHDK e chdkptp sono GPL (COPYING e readme nel kit, visto). libusb-win32 e Zadig di terzi (Zadig GPL, dichiarato). Codice proprio: gli script in scripts\ (circa 27). Il resto (bin, kit, downloads) e di terzi.
Relazioni con altri progetti Why: i digest dicono che il lavoro del 27-28/10 e precedente alla parte live (dal 31/10) e non parla di WhyCam o WhyLive [dichiarato]. Collegamento solo di scopo: serve una camera per i live. WhyCam usa iPhone, non la Canon. Il Nikon D3100 ha avuto la stessa sonda.
