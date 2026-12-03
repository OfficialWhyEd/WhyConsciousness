# Separare tracce audio MKV

- Data: 08/08/2024 02:41
- ID: 2e2c8c82-df7c-441d-8d0f-127dbc7ac011
- Messaggi: 4
- Modello predefinito: auto
- Allegati: 1

## **Edoardo** 02:41

[immagine]
 Ho un file mkv con 6 tracce su reaper che voglio separare in stems

> allegato: E1E90BD2-5102-4910-BA5E-EBB07A08FE65.jpeg (immagine 1536x1152, 470 KB)

## **GPT** 02:42 (gpt-4o)

Per separare le tracce audio di un file MKV in stems utilizzando REAPER, puoi seguire questi passaggi:

1. **Importa il File MKV in REAPER:**
   - Vai su `Insert` > `Media File...` e seleziona il tuo file MKV. REAPER dovrebbe automaticamente importare tutte le tracce audio disponibili.

2. **Esamina le Tracce:**
   - Una volta importato il file, vedrai tutte le tracce audio visualizzate nel progetto. Ogni traccia rappresenta un canale del file MKV.

3. **Separazione delle Tracce (Stems):**
   - Seleziona tutte le tracce che desideri esportare come stems.
   - Vai su `File` > `Render...` (o premere `Ctrl+Alt+R`).
   - Nella finestra di rendering, seleziona `Stems (Selected Tracks)` nel menu a tendina `Source`.
   - Scegli il formato di output desiderato (ad esempio WAV) e specifica la directory di destinazione.

4. **Impostazioni di Rendering:**
   - Controlla le impostazioni di rendering per assicurarti che siano configurate secondo le tue esigenze (ad esempio, sample rate, bit depth).
   - Fai clic su `Render 1 file...` (o `Render all` se hai più tracce selezionate).

5. **Verifica:**
   - Una volta completato il rendering, vai nella cartella di destinazione per verificare che ogni traccia sia stata esportata correttamente come file separato.

Se hai problemi a importare il file MKV in REAPER o se le tracce non si separano correttamente, potrebbe essere utile utilizzare un software come FFmpeg per prima estrarre le tracce audio dal file MKV e poi importarle in REAPER.

Fammi sapere se hai bisogno di ulteriori dettagli su uno qualsiasi di questi passaggi!

## **Edoardo** 02:43

No ma guarda l’immagine non mi stai dicendo quello che voglio lo vedi che tutte le tracce sono nello stesso file mi devi dire come dividerle cazzo

## **GPT** 02:43 (gpt-4o)

Capisco, mi scuso per la confusione. Vediamo come possiamo separare le tracce audio in un file multitraccia MKV utilizzando REAPER. Dato che hai già il file caricato in REAPER, vediamo come possiamo dividerle in tracce separate:

1. **Apri il Progetto in REAPER:**
   - Dalla tua immagine, vedo che hai già aperto il file MKV in REAPER.

2. **Separazione delle Tracce Audio:**
   - Clicca con il tasto destro sulla traccia audio (che contiene tutte le tracce) nel mixer o nella timeline.
   - Seleziona `Item Processing` > `Explode Multichannel Audio or MIDI items to new one-channel items`. Questo separerà ogni canale audio in una nuova traccia mono.

3. **Verifica le Tracce Separate:**
   - Ora dovresti vedere ogni canale audio separato come traccia individuale nella tua timeline di REAPER. Ogni traccia avrà solo un canale del file MKV originale.

4. **Salvataggio delle Tracce Separate:**
   - Se desideri esportare ogni traccia come un file audio separato, seleziona tutte le nuove tracce.
   - Vai su `File` > `Render...` (o premi `Ctrl+Alt+R`).
   - Nella finestra di rendering, scegli `Stems (Selected Tracks)` dal menu `Source`.
   - Scegli il formato di output desiderato (ad esempio WAV) e specifica la directory di destinazione.
   - Fai clic su `Render 1 file...` (o `Render all` se hai più tracce selezionate).

Ecco un riepilogo visivo di come fare:

1. **Clicca con il tasto destro sulla traccia multicanale:**
   ![Right-click on track](https://reaperblog.net/wp-content/uploads/2021/05/explode_mono.jpg)
2. **Seleziona `Item Processing` > `Explode Multichannel Audio or MIDI items to new one-channel items`:**
   ![Explode multichannel](https://reaperblog.net/wp-content/uploads/2021/05/explode_mono_menu.jpg)

Dopo aver fatto questo, le tue tracce dovrebbero essere separate correttamente. Se riscontri ulteriori problemi, fammelo sapere!
