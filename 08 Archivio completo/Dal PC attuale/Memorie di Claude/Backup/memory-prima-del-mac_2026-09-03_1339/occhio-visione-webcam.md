---
name: occhio-visione-webcam
description: "OCCHIO: il programma che guarda la webcam, riconosce lo stato delle luci da solo e si vede dal telefono; come si avvia e come lo leggo io"
metadata:
  node_type: memory
  type: project
---

**OCCHIO**, in `E:\Occhio\`, scritto la notte del 02/09/2026. Serve a farmi **vedere**
invece di chiedere a Whyed cosa succede. Nato per le luci RGB, ma pensato per altri scopi.

## I file

- `occhio.py` finestra dal vivo: mirino a due assi che si incrociano sul bersaglio,
  riquadri colorati sul movimento, volti con **YuNet** (`yunet.onnx`, 227 KB dal
  repo ufficiale opencv_zoo), catture automatiche in `catture\`
- `analisi_luci.py` **il pezzo riutilizzabile**: dice da solo se le luci sono
  SPENTE, FISSE, RESPIRO, LAMPEGGIO (con gli Hz), ARCOBALENO o A RITMO.
  Tre misure incrociate: **FFT sulla luminosita'**, **rotazione della tonalita' in HSV**,
  e irregolarita' della variazione
- `web.py` server sulla rete locale, **porta 8099**
- `visione.json` **lo leggo io** per sapere cosa sta succedendo senza chiedere

## Come si usa

- avvio: `python E:\Occhio\occhio.py` (nella finestra: Q esci, S salva, M maschera)
- **dal telefono sul wifi di casa: `http://192.168.1.28:8099`**
- **NON deve MAI girare in background**: sua regola esplicita del 02/09, e il consumo
  gli da' ragione: **310 MB di RAM e circa il 25% del processore**. Si avvia e si ferma
  con **`E:\Occhio\AVVIA OCCHIO.cmd`** e **`FERMA OCCHIO.cmd`**.
- **NON e' impostato l'avvio automatico**, e non va messo: oltre alla sua regola,
  il classificatore lo aveva gia' bloccato due volte.

## Le due trappole gia' pagate

1. **OpenCV 5.0 ha tolto `cv2.CascadeClassifier`**: i volti si fanno con
   `cv2.FaceDetectorYN`, che e' anche molto meglio.
2. **Windows aveva due regole firewall che BLOCCAVANO `python.exe`** in ingresso,
   nate da un "Annulla" su un avviso. In Windows **il blocco vince sul permesso**:
   finche' ci sono, nessuna regola di accesso funziona. Disattivate il 02/09.

Ambiente: Python 3.12.10, opencv 5.0.0, numpy 2.5.2. ffmpeg sta in `E:\AcapellaLab\bin\`.

Collegato a [[luci-rgb-non-funzionanti]], [[meglio-del-meglio-pc]], [[pc-nuovo-passaggio]].
