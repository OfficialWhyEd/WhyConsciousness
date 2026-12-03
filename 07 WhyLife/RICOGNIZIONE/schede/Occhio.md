# Occhio (repo WhyOcchio)
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: codice coerente e dati di una sessione reale (visione.json del 06/09 con 1209 catture dichiarate), nessun test, servizio non avviato da me (webcam vietata). Fermo dal 06/09/2026 (codice 02/09).

1. Identita: servizio locale che guarda la webcam, riconosce movimento, volti e colori, capisce lo stato delle luci RGB del case e scrive cio che vede in visione.json, cosi un agente puo "vedere". In piu un motore luci che comanda i LED MSI a tempo di musica. [visto nel codice, dichiarato nel README]

2. Dove sta
- E:\Occhio: 1494 file, 289 MB circa. NON e un repo git (nessuna .git, nessun README locale) [visto]. Quindi niente git log locale e niente confronto con origin.
- Ultimo file locale: visione.json del 06/09/2026. Codice scritto il 02/09/2026. (La richiesta diceva 24/09: e la data del push GitHub, non dei file.)
- GitHub: OfficialWhyEd/WhyOcchio, PUBBLICA, 0 stelle, nessuna licenza, ultimo push 24/09/2026, 25 KB [visto con gh]. Ultimi commit: 24/09 "README riscritto con la struttura comune", 23/09 "Nomi con il prefisso Why e mappa riordinata".
- Locale contro GitHub, per dimensione file: analisi_luci, calibra, guarda, mappa, mystic, occhio, web identici. luci.py differisce (locale 13379 byte, GitHub 13027: probabile versione diversa o a capo diversi, non confrontato riga per riga). I tre .cmd differiscono di pochi byte (probabile CRLF). README e .gitignore esistono solo online.
- Mac e backup E:\05 BACKUP: non cercati.

3. Perche e nato [dichiarato nel README e in memoria occhio-visione-webcam]: le luci RGB del PC non rispondevano e l agente non poteva vederle. Notte del 02/09/2026. Idea: un agente che non vede non puo verificare il lavoro sul mondo fisico.

4. Problema: dare agli agenti una verifica visiva senza chiedere "di che colore sono?" a Whyed.

5. Funzioni reali [visto nel codice, non eseguite]
- occhio.py: cattura webcam, riquadri sul movimento, volti (modello yunet.onnx), colore dominante a parole, mirino a due assi, salvataggio automatico dei momenti importanti, scrittura di visione.json.
- analisi_luci.py: stato delle luci (spente, fisse, respiro, lampeggio con Hz, arcobaleno) con FFT sulla luminosita e giro del colore.
- web.py: server HTTP porta 8099 sulla rete di casa, video dal vivo e cattura schermo (libreria mss) per il telefono.
- guarda.py: legge un fotogramma dal servizio per l agente.
- mystic.py + luci.py: ponte verso la DLL MSI Mystic Light e motore di effetti a caso, a ritmo di audio di sistema (loopback), serve amministratore.
- calibra.py e mappa.py: accendono una zona per volta e misurano dove sta il LED.
- Non esiste: test, requirements.txt (le dipendenze sono solo nel README), calibra scrive zone.json che localmente non c e.

6. Tecnologie: Python 3.12, OpenCV, NumPy, soundcard, mss, ctypes verso MysticLight_SDK_x64.dll (MSI), modello YuNet ONNX. [visto negli import e nei file]

7. Test e risultati: nessun test automatico. Report con numeri: visione.json (ora 06/09 13:58, 20 fps, luci FISSE, 1209 catture). luci_out.txt e mappa_out.txt presenti ma non aperti in dettaglio. Il README dichiara: le 8 zone dell SDK accendono tutte lo stesso punto, quindi niente onde o arcobaleni che scorrono.

8. Cosa funziona / cosa no
- Dichiarato "funzionante" nel README. Non verificato da me.
- Legato a una scheda madre MSI precisa (X470 Gaming Pro Carbon) e a coordinate fisse del suo case (ZONA_CASE, ZONA_STRISCIA scritte nel codice).
- La memoria kraken-rgb-stop dice che il 06/09 Whyed si e stancato delle luci: il tema luci e chiuso, non riproporlo.

9. Maturita: 2 su 5. Idea buona e funzionante per il suo caso, ma un solo giorno di lavoro, nessun test, tarato su un hardware.

10. Competenze: visione artificiale con OpenCV, analisi del segnale (FFT), audio loopback, SDK nativo via ctypes, server locale, agente che legge il mondo fisico tramite un file di stato.

11. Personalizzabile per altri: in parte. Il nucleo webcam, visione.json e web e generico. Zone, colori e SDK MSI vanno resi configurabili.

12. Settori: monitoraggio locale di spie e display (LED, schermi), laboratori e banchi prova hardware, sale server, piccole officine, domotica.

13. Problemi aziendali: controllo visivo automatico di spie e LED senza una persona davanti; test di dispositivi con indicatori luminosi.

14. Lavoro mancante prima di un cliente
- Test automatici e requirements.txt.
- Separare il servizio webcam dal motore luci MSI.
- Zone e parametri in un file di configurazione.
- Privacy: le catture sono 1475 jpg (278 MB, dichiarate "momenti importanti") fuori da git (.gitignore non le elenca: controllare che catture/ non finisca online. Su GitHub risulta assente, quindi ok oggi).
- Licenza e rete: web.py ascolta su rete di casa senza password [dichiarato nel docstring, non verificato].
- Rimuovere la DLL MSI da eventuali pacchetti (licenza del produttore).

15. Potenziale commerciale: basso come prodotto, medio come pezzo di portfolio e come strumento per agenti AI. [ipotesi]

16. Assistenza: leggera. Aggiornare OpenCV, ricalibrare le zone se cambia la camera.

Segnalazioni
- Segreti: grep su nomi file (api key, token, secret, password) nel locale senza risultati. Nessuna chiave trovata.
- Peso: catture\ 278 MB (1475 jpg), sdk 680 KB (2 DLL), yunet.onnx 227 KB, due jpg di calibrazione. Non ho aperto nessuna immagine.
- README online dice "stato: funzionante" ma cita zone.json che non esiste qui.

Fonti lette: README online, elenco e dimensioni repo via gh, intestazioni dei file Python locali, visione.json, memorie luci-rgb-non-funzionanti, kraken-rgb-stop, luci-specifica-whyed, occhio-visione-webcam (solo intestazioni), elenco schede.
Fonti non accessibili: git locale (non esiste), Mac, backup vecchio, contenuto delle catture (per privacy).
Licenze e dipendenze: repo senza licenza. OpenCV (Apache 2), NumPy, soundcard, mss, DLL MSI proprietaria.
Relazioni: nato dal problema luci/Kraken. Citato nelle schede Coucou-WhyNotch, WhyLive, WhyMotion (non lette a fondo). Nessuna repo WhyCam o WhyLive pubblica. Potrebbe servire a WhyAlexa e agli agenti come "occhi". Parte di WhyEcosystem 2023-2026.
