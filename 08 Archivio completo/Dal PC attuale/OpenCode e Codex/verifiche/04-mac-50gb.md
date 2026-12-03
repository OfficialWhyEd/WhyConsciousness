# Verifica 04. Copia della cartella del Mac (circa 50 GB), 20/10

Dove: `E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home` (script `E:\Cervello\3 STRUMENTI\PRENDI-DAL-MAC.py`, Mac su 192.168.1.28 porta 8080).

| Cosa | Comando | Esito |
|---|---|---|
| Peso e file | PowerShell Get-ChildItem -Recurse | 244.209 file, 51,2 GB. Ultimo file scritto 19/10 16:36:56. |
| Il dossier 19 | confronto | Era vecchio: diceva 34 GB e 121.700 file alle 12:19. La copia e andata avanti per altre 4 ore. |
| Registro errori | lettura `_crawl-fail.txt` (8 MB) | 29.187 righe: 25.029 FAIL (file) e 4.158 LISTFAIL (cartelle). |
| Righe uniche | script Python | 28.285 indirizzi diversi (molti ritentati piu volte). |
| FAIL unici ora presenti | controllo esistenza | 16.569 su 24.183 sono arrivati dopo (ritentati con successo). Restano circa 7.600 file non arrivati. |

Tipi di errore:
- 12.050 connessione non stabilita e 11.572 connessione chiusa dal Mac (rete o firewall del Mac)
- 4.415 percorso non trovato sul PC (nomi con caratteri strani o troppo lunghi)
- 502 nome non valido su Windows (es. file "Icon\r" delle cartelle Mac)
- 180 percorso troppo lungo

Dove mancano di piu: Documents 13.551, .bun 5.780 (cache, si rifa), Library 3.999 (Waves, preferenze), .whyjarv-venv 1.915 (ambiente, si rifa), .cargo 1.103, .npm 921 (cache), .openclaw 526, .gemini 255.
Quindi la maggior parte dei buchi e cache e ambienti ricreabili. Da guardare con attenzione: Documents (progetti, .git).

VERDETTO: copia IN GRAN PARTE ARRIVATA (51 GB, ordine di grandezza giusto), NON COMPLETA. Mancano circa 7.600 file e un numero di cartelle (LISTFAIL) da riconciliare.
Primo passo per riprendere: rilanciare `PRENDI-MANCANTI.cmd` con il Mac acceso e firewall spento da lui, poi controllare solo `Documents` (non cache). Per i nomi non validi su Windows serve la patch del nome file. Non cancellare niente nel Mac.
Non provabile qui: se tutti i progetti importanti del Mac sono salvi. Serve rilancio e un secondo conteggio.
