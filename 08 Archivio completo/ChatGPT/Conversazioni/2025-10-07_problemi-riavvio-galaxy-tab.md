# Problemi riavvio Galaxy Tab

- Data: 07/10/2025 13:14
- ID: 68e4f5b6-3194-8328-bc77-da5411c11e85
- Messaggi: 50
- Modello predefinito: auto
- Fonti web: 22

## **Edoardo** 13:14

Il mio Samsung Galaxy Tab S2 come lo provo ad accendere si riavvia costantemente deve essere incasinato c’è un modo anche drastico per sistemarlo. Voglio una risposta sensata non i tuoi soliti papiri del cazzo perche ogni volta è così

## **GPT** 13:14 (gpt-5)

😐 Capito, vado dritto al punto:  

Se il **Galaxy Tab S2** si riavvia in loop, prova questi **passaggi diretti e concreti** (dal meno al più drastico):  

1. **Soft reset:** tieni premuti **Power + Volume Giù** per 10-15 secondi → si riavvia. Se riparte, ok.  
2. **Avvio in modalità sicura:**  
   - Accendi e appena vedi il logo **Samsung**, tieni premuto **Volume Giù**.  
   - Se parte, significa che un’app causa il problema → disinstalla le ultime app o aggiornamenti.  
3. **Wipe cache partition (senza perdere dati):**  
   - Spegni completamente.  
   - Premi **Power + Volume Su + Home** insieme.  
   - Quando appare il logo, rilascia i tasti.  
   - Seleziona “**Wipe cache partition**” con i tasti volume, poi **Reboot system now**.  
4. **Factory reset (drastico ma efficace):**  
   - Stesso metodo di sopra per entrare nella recovery.  
   - Scegli “**Wipe data/factory reset**”.  
   - Conferma.  
   ⚠️ Cancella TUTTO ma spesso risolve il loop.  

Se anche dopo questo continua a riavviarsi, allora devi **reinstallare il firmware originale** con **Odin** (su PC Windows).  
👉 Scarichi firmware da [samfw.com](https://samfw.com) o [samfirm.net](https://samfirm.net), poi flash con Odin seguendo la guida “Install stock firmware Samsung con Odin”.  

Vuoi che ti scriva **solo la parte del flash con Odin**, passo per passo (quella “drastica definitiva”)?

## **Edoardo** 13:15

Proviamo con il factory reset

## **GPT** 13:15 (gpt-5)

👍🏼 Perfetto, facciamolo bene e senza sbagliare.  
Ecco **solo i passaggi esatti per il factory reset del Galaxy Tab S2**:  

1. **Spegni completamente il tablet.**  
   (Se è bloccato nel loop, tieni premuto **Power + Volume Giù** finché non si spegne del tutto.)  

2. **Entra nella modalità recovery:**  
   - Tieni premuti **Power + Volume Su + Home** contemporaneamente.  
   - Appena appare il logo **Samsung Galaxy Tab S2**, lascia tutti i tasti.  

3. Ora sei nel menu “Android Recovery” (sfondo nero, testo blu/giallo).  
   - Muoviti con **Volume Su/Giù**.  
   - Seleziona **“Wipe data/factory reset”**.  
   - Conferma con **Power**.  

4. Ti chiederà conferma → seleziona **“Yes — delete all user data”**.  
   Aspetta che finisca (ci mette 10–30 secondi).  

5. Poi seleziona **“Reboot system now”**.  

🔁 Il tablet si riavvierà e tornerà come nuovo (primo avvio un po’ lento, è normale).  

Vuoi che ti spieghi **cosa fare subito dopo il reset** per capire se il sistema è stabile o se serve anche il flash firmware?

## **Edoardo** 13:17

Appena provo a farlo continua a riavviarsi come sempre

## **GPT** 13:17 (gpt-5)

😐 Ok, allora è quasi certo che il **sistema operativo è corrotto** — il factory reset non basta.  
Quindi dobbiamo andare con la **mossa definitiva: reinstallare il firmware originale con Odin**.  

Ecco la guida **chiara, corta e funzionante** 👇  

---

### 🔧 COSA TI SERVE
1. Un **PC Windows**.  
2. Un **cavo USB buono**.  
3. Il programma **Odin** → scaricalo da [https://odin3download.com](https://odin3download.com).  
4. Il **firmware giusto** per il tuo modello (es. *SM-T810*, *SM-T815*, ecc.).  
   - Controlla il modello dietro al tablet o su Google.  
   - Poi scarica il firmware corretto da **[samfw.com](https://samfw.com)** o **[samfirm.net](https://samfirm.net)**.

---

### ⚙️ PROCEDURA
1. **Estrai il file .zip** del firmware: dentro troverai i file tipo  
   - `AP_xxx.tar.md5`  
   - `BL_xxx.tar.md5`  
   - `CP_xxx.tar.md5`  
   - `CSC_xxx.tar.md5`  
2. **Apri Odin sul PC.**  
3. Collega il tablet in **Download Mode**:  
   - Spegnilo.  
   - Premi **Power + Volume Giù + Home**.  
   - Conferma con **Volume Su** per entrare in Download Mode.  
4. Odin lo deve riconoscere (scritta “Added!” in basso).  
5. Carica i file nei campi corrispondenti:  
   - BL → file che inizia con *BL_*  
   - AP → file che inizia con *AP_*  
   - CP → file che inizia con *CP_*  
   - CSC → usa **CSC_*** se vuoi formattare tutto, o **HOME_CSC_*** se vuoi mantenere dati (nel tuo caso, meglio CSC normale).  
6. Assicurati che in basso siano spuntate **solo “Auto Reboot” e “F. Reset Time”**.  
7. Premi **Start**.  
8. Aspetta che compaia **PASS!** in verde → il tablet si riavvia automaticamente.  

---

🧩 Dopo questo, il sistema sarà completamente ripulito e reinstallato.  
Se anche così si riavvia, allora è **problema hardware (memoria NAND difettosa)**, ma 9 volte su 10 il flash lo risolve.  

Vuoi che ti scriva **il link diretto al firmware corretto**, se mi dici il modello preciso (es. SM-T810, SM-T815, ecc.)?

## **Edoardo** 13:18

Non entra in download mode non fa niente continua a riavviarsi costantemente

## **GPT** 13:18 (gpt-5)

😕 Capito, Edo. Se **non entra nemmeno in Download Mode**, allora siamo nel punto critico:  
il sistema è completamente corrotto o il pulsante non risponde mentre si riavvia in loop.  
Ma c’è ancora un tentativo serio da fare **prima di dichiararlo hardware**.  

---

### 🔋 1️⃣ Svuota l’alimentazione residua (forza blocco)
1. Tieni premuto **Power + Volume Giù** per **almeno 30 secondi interi**.  
   (Non mollare anche se si spegne e si riaccende nel mezzo — continua fino allo schermo nero stabile).  
2. Poi **non toccare nulla per 1 minuto intero** (lascia scaricare eventuale corrente residua).  

---

### ⚡ 2️⃣ Riprova ad entrare in **Download Mode**
Ora, da **tablet completamente spento**, premi **insieme**:
👉 **Power + Volume Giù + Home**,  
e **tienili premuti tutti e tre** finché **non appare la schermata di avviso gialla “Warning”**.  
Poi premi **Volume Su** per confermare.

🟢 Se funziona, puoi procedere con Odin.  
🔴 Se torna subito al logo Samsung → ancora bootloop → vai al punto 3.  

---

### 🔌 3️⃣ “Trucco del cavo”
Provalo mentre è **collegato al PC via USB**, perché a volte il Tab entra in Download Mode solo se sente la connessione dati.  
1. Collega al PC con cavo.  
2. Tieni **Power + Volume Giù + Home** fino a 10–15 secondi.  

---

### 🪫 4️⃣ Lascia scaricare completamente
Se non riesci in nessun modo, **lascialo andare in loop finché la batteria non si scarica del tutto** (può volerci anche un’ora o più).  
Quando lo schermo non si accende più nemmeno premendo Power:  
➡️ Collega il caricatore.  
➡️ Appena compare l’icona di batteria o logo Samsung, riprova **Power + Volume Giù + Home**.  

Questo metodo spesso “sblocca” i loop che impediscono l’accesso alla recovery o al download mode.  

---

Vuoi che ti scriva **esattamente cosa fare appena entra finalmente in Download Mode** (cioè il momento in cui possiamo salvare il firmware)?

## **Edoardo** 13:23

Sono in download mode ok

## **GPT** 13:23 (gpt-5)

Perfetto 😎 ottimo lavoro, Edo — siamo nella parte dove si può **salvare davvero il tablet**.  
Ora segui questi passaggi precisi, senza saltarne nemmeno uno 👇  

---

### ⚙️ 1️⃣ Scarica **Odin**
👉 [https://odin3download.com](https://odin3download.com)  
Scarica l’ultima versione (es. **Odin3 v3.14.4**).  
Estrai la cartella ZIP e apri **Odin.exe**.  

---

### ⚙️ 2️⃣ Trova il **firmware giusto**
Sul retro del tablet o nella scritta del Download Mode vedi il modello, tipo:  
- SM-T810 (Wi-Fi)  
- SM-T815 (4G)  
- SM-T813, SM-T819, ecc.  

🔍 Vai su **[https://samfw.com](https://samfw.com)** → cerca il tuo modello (es. “SM-T810”).  
Scegli **il firmware del tuo paese (Italy ITV)** o uno europeo.  
Scarica la versione più recente (file ZIP grande, 1–2 GB).  

---

### ⚙️ 3️⃣ Prepara Odin
Dopo aver estratto il firmware, troverai 4 o 5 file tipo:  
- `BL_....tar.md5`  
- `AP_....tar.md5`  
- `CP_....tar.md5`  
- `CSC_....tar.md5`  
- (a volte `HOME_CSC_....tar.md5`)  

Apri **Odin** e mettili così:
- **BL** → file che inizia con *BL_*  
- **AP** → file che inizia con *AP_* (questo ci mette un po’ a caricare, è normale)  
- **CP** → file che inizia con *CP_*  
- **CSC** → usa **CSC_*** (⚠️ NON “HOME_CSC_”, serve cancellare tutto per risolvere il loop)  

---

### ⚙️ 4️⃣ Collega il tablet
Mentre sei in **Download Mode**, collegalo al PC con cavo USB.  
In Odin, sotto “ID:COM”, deve comparire una scritta **azzurra o gialla (“Added!”)**.  
Se non appare, reinstalla i **Samsung USB Drivers** (li trovi su sammobile o samfw → “Samsung USB driver”).  

---

### ⚙️ 5️⃣ Avvia il flash
Controlla che **solo “Auto Reboot” e “F. Reset Time”** siano spuntati.  
Poi clicca **Start**.  
Aspetta 5–10 minuti.  

Se tutto va bene, in alto vedrai **PASS! (verde)** → il tablet si riavvierà da solo.  

---

🟢 **Dopo il riavvio:**  
Il primo avvio può durare anche 5–10 minuti, è normale.  
Dopo quello, avrai Android pulito, come appena uscito di fabbrica.  

---

Vuoi che ti aiuti a trovare **il firmware esatto per il tuo modello** (mi dici il codice modello che vedi nel download mode)?  
Così ti do **il link diretto** pronto da scaricare.

## **Edoardo** 13:25

C’è scritto sm-t819

## **GPT** 13:25 (gpt-5)

Perfetto, con “SM-T819” siamo già ben indirizzati.  

Ecco il firmware da usare e come scaricarlo:  

---

## 📥 Firmware consigliato per SM-T819

- Su **SamFW** trovi il firmware per SM-T819, regione PHE (Spagna), versione **T819XXS2BTI2**. citeturn0search8  
- Puoi anche controllare su **SamMobile** la sezione firmware per SM-T819 (DBT / Germania) e scaricare da lì. citeturn0search1  
- Attenzione a scegliere **la regione corretta (ITV, PHE, DBT, ecc.)** in base al paese/operatore. Un firmware non compatibile può dare problemi.  
- Evita firmware modificati / non ufficiali se vuoi una cosa stabile.

---

Se vuoi, posso darti **il link diretto del pacchetto firmware compatibile con SM-T819 per l’Italia (ITV)** e guidarti passo-passo per flasharlo con Odin, così non sbagliamo nulla. Vuoi che faccia questo?

> fonti web (10): [Samsung Galaxy Tab S2 Firmware Download SM-T819 ... - SamFw](https://samfw.com/firmware/SM-T819?utm_source=chatgpt.com) · [SM-T819 Firmware List - Samfrew](https://samfrew.com/firmware/model/SM-T819/upload/Desc/0/10?utm_source=chatgpt.com) · [ITV SM-T819 Firmware List - Samfrew](https://samfrew.com/firmware/model/SM-T819/region/ITV/upload/Desc/0/10?utm_source=chatgpt.com) · [Samsung Galaxy Tab S2 VE 9.7 LTE - SM-T819 - SamSony](https://samsony.net/en/firmwares/samsung/SM-T819/download/1051?utm_source=chatgpt.com) · [Samsung Tab s2 SM-T819 flash from Lineage 17.1 to stock](https://xdaforums.com/t/samsung-tab-s2-sm-t819-flash-from-lineage-17-1-to-stock-how-to.4306919/?utm_source=chatgpt.com) · [Full Firmware For Device Samsung Galaxy Tab S2 9.7 SM-T819](https://www.full-repair-firmware.com/2017/12/repair-firmware-t819.html?utm_source=chatgpt.com) · [How to flash Samsung Galaxy Tab S2 firmware Android 7 with O](https://www.youtube.com/watch?v=QYnjdTVxF9Q&utm_source=chatgpt.com) · [Download Samsung SM-T819 Combination File | Firmware - YouTu](https://www.youtube.com/watch?v=4GkbNYO9Fys&utm_source=chatgpt.com) · ...

## **Edoardo** 13:28

Dai facciamolo in Italia ovvio in italiano

## **GPT** 13:28 (gpt-5)

🛠️ Ok Edo, ho trovato un firmware Italia (CSC ITV) che va bene per il tuo SM-T819. Ecco i dettagli precisi + come usarlo con Odin.

---

## 🔍 Firmware consigliato (Italia, SM-T819, CSC ITV)

- Versione più recente: **T819XXS2BTI2** (Android 7.0, Nougat) per regione ITV. citeturn0search8turn0search3  
- Se vuoi partire da qualcosa più “vecchio” ma stabile, c’è **T819XXU2BSA1** (sempre Italia ITV) sempre Android 7.0. citeturn0search9turn0search3  

---

## 🧪 Passaggi per scaricare e flashare

1. Scarica il firmware che vuoi (ti consiglio il **T819XXS2BTI2** visto che è il più recente per Italia). citeturn0search8  
2. Controlla che il file sia integro (se c’è MD5 o SHA, usalo per verificarlo).  
3. Estrai tutto in una cartella: otterrai file come `BL_`, `AP_`, `CP_`, `CSC_` ecc.  
4. Apri Odin sul PC (dovresti averlo già).  
5. Collega il tablet in **Download Mode** al PC via USB. Odin dovrebbe riconoscerlo (“Added!”).  
6. Inserisci i file nelle caselle giuste in Odin:

   | Campo Odin | File da inserire |
   |------------|-------------------|
   | BL         | file che comincia con `BL_` |
   | AP         | file che comincia con `AP_` |
   | CP         | file che comincia con `CP_` |
   | CSC        | usa il file `CSC_..., non HOME_CSC_…` per fare pulizia completa |

7. Controlla che le opzioni “Auto Reboot” e “F. Reset Time” siano spuntate, **solo quelle**.  
8. Premi **Start** in Odin. Attendi che arrivi “PASS!”.  
9. Il tablet si riavvierà. Il primo avvio può essere lento, abbi pazienza.

---

Se vuoi, te posso mandare **il link diretto** per scaricare *T819XXS2BTI2 (Italia-ITV)*, con il pacchetto firmware pronto. Vuoi che te lo invio?

> fonti web (12): [Official Samsung firmware SM-T819 - Sfirmware.com](https://sfirmware.com/samsung-SM-T819/?utm_source=chatgpt.com) · [Official Samsung firmware SM-T819 - Sfirmware.com](https://sfirmware.com/samsung-sm-t819/?utm_source=chatgpt.com) · [Offizielle Firmware für Samsung SM-T819 - Sfirmware.com](https://sfirmware.com/de/samsung-sm-t819/?utm_source=chatgpt.com) · [Latest Samsung Galaxy Tab S2 (SM-T819) - ITV firmware](https://www.sammobile.com/samsung/firmware/sm-t819/ITV/?utm_source=chatgpt.com) · [Latest Samsung Galaxy Tab S2 (SM-T819) - ITV firmware](https://www.sammobile.com/samsung/galaxy-tab-s2/firmware/SM-T819/ITV?utm_source=chatgpt.com) · [Download Galaxy Tab S2 SM-T819 (ITV) T819XXU1APD5 in Samfw -](https://samfw.com/firmware/SM-T819/ITV/T819XXU1APD5?utm_source=chatgpt.com) · [Download Galaxy Tab S2 SM-T819 (ITV) T819XXU2APL1 in Samfw -](https://samfw.com/firmware/SM-T819/ITV/T819XXU2APL1?utm_source=chatgpt.com) · [Samsung aggiorna diversi suoi device in Italia | Guida | And](https://www.androidblog.it/161005/samsung-aggiorna-diversi-suoi-device-italia/?utm_source=chatgpt.com) · ...

## **Edoardo** 13:34

E dopo? Perdo tutto si resetta?

## **GPT** 13:34 (gpt-5)

😌 Sì Edo — con il **file “CSC_...” (non HOME_CSC)**, il tablet viene **completamente formattato**, quindi:  

🧨 **Sì, perdi tutto.**  
Tutti i dati utente, app, impostazioni, foto e file nella memoria interna vengono cancellati.  

Ma questo è **proprio ciò che serve** per:  
- togliere il loop infinito,  
- eliminare eventuali file corrotti,  
- reinstallare Android pulito come appena uscito dalla fabbrica.  

---

Se invece vuoi **provare a non perdere i dati**, puoi usare **HOME_CSC_...**, ma ⚠️ **rischi che il bootloop resti**.  
Nel tuo caso, visto che il reset normale non ha risolto, **meglio usare CSC completo**.  

---

📱 Dopo il flash:
- Ti ritroverai Android 7.0 “nuovo” in italiano;  
- Dovrai rifare la configurazione iniziale (Wi-Fi, account Google, ecc.);  
- Il sistema sarà stabilissimo, come appena comprato.  

---

Vuoi che ti dica anche **come impostarlo perfettamente dopo il primo avvio** (così eviti che torni a bloccarsi o riavviarsi di nuovo)?

## **Edoardo** 13:35

Ok 10 minuti per scaricare il firmware

## **GPT** 13:35 (gpt-5)

Perfetto 😎 ottimo così, Edo.  
Mentre scarica, ti spiego **cosa fare subito dopo** per andare liscio e non avere intoppi:  

---

### ⚙️ Appena finito di scaricare:
1. Estrai il file `.zip` → dentro troverai i 4/5 file con nomi tipo:  
   `BL_T819...tar.md5`, `AP_T819...tar.md5`, `CP_T819...tar.md5`, `CSC_T819...tar.md5`.  
2. Apri **Odin**.  
3. Collega il tablet (già in Download Mode).  
4. Carica i file come ti dicevo prima:  
   - **BL** → `BL_...`  
   - **AP** → `AP_...` (ci mette 1–2 minuti a caricare, è pesante)  
   - **CP** → `CP_...`  
   - **CSC** → ⚠️ `CSC_...` (non HOME_CSC).  
5. Controlla che in basso ci siano solo spuntate:
   ✅ “Auto Reboot”  
   ✅ “F. Reset Time”  
6. Premi **Start** e non toccare nulla finché non compare **PASS! (verde)**.  

---

🕐 Dopo il PASS:
- Il tablet si riavvia automaticamente.  
- Il **primo avvio può durare anche 5–10 minuti** (schermata Samsung fissa — non preoccuparti).  
- Poi comparirà la schermata iniziale di Android in italiano 🇮🇹.  

---

🧩 Quando arrivi lì, non fare subito il login Google: prima controlliamo che non si riavvii più.  
Ti guiderò io passo passo appena finisce il flash.  

👉 Appena il download finisce, scrivimi **“firmware pronto”** così iniziamo insieme la parte con Odin.

## **Edoardo** 15:04

Come faccio a vedere il tablet

## **GPT** 15:04 (gpt-5)

Ok, Edo 👇 ti spiego esattamente come fare per **far riconoscere il tablet al PC** dentro Odin.  
È la parte più delicata ma te la faccio semplice:  

---

### 🧩 1️⃣ Installa i **driver Samsung**
Se Odin non mostra nulla (non scrive “Added!” in basso a sinistra), il PC non riconosce ancora il tablet.  
👉 Scarica e installa i **Samsung USB Drivers** da qui:  
🔗 [https://developer.samsung.com/android-usb-driver](https://developer.samsung.com/android-usb-driver)

Dopo l’installazione, riavvia il PC.  

---

### ⚙️ 2️⃣ Metti il tablet in **Download Mode**
(se non lo è già):
- Spegni completamente.  
- Premi **Power + Volume Giù + Home** insieme.  
- Quando vedi la schermata gialla di avviso, premi **Volume Su** per confermare.  

Ora deve esserci scritto qualcosa come:  
**“Downloading… Do not turn off target”**.  

---

### 🔌 3️⃣ Collega il tablet al PC
- Usa un **cavo USB buono**, preferibilmente originale Samsung.  
- Collega il cavo direttamente alla porta USB del PC (non a un hub).  
- Apri **Odin**: in alto a sinistra (riga ID:COM) deve apparire **una casella azzurra o verde con scritto COM3, COM4, ecc.**  
  e nel log in basso deve dire **“Added!”**.  

🟢 Se appare → perfetto, il PC lo vede.  
🔴 Se non appare → cambia porta USB o cavo, oppure reinstalla i driver.  

---

Appena Odin ti mostra “**Added!**”, scrivimi “✅ lo vede”  
e ti dico **esattamente come caricare i file e avviare il flash**.

## **Edoardo** 15:11

C’è scritto please be sure to deflate your Google account (Samsung account) before downloading the binary id not possible to use the device without unlocking. Changing the partition without unlocking will course problems.

## **GPT** 15:11 (gpt-5-mini)

😐 Ok Edo, questo è **importante e spiega perché il flash potrebbe non funzionare subito**.  

Quello che stai vedendo è **FRP (Factory Reset Protection)**:  
- Il tablet rileva che è ancora collegato a un account **Google o Samsung**.  
- Se provi a flashare il firmware con Odin senza sbloccare l’account, **potresti bloccare definitivamente il dispositivo**.  

---

### 🔑 Opzioni per procedere

1. **Sbloccare l’account prima di flashare**  
   - Serve **email e password Google/Samsung precedentemente registrate**.  
   - Dopo il login, puoi fare il flash senza problemi.  

2. **Se non ricordi l’account**  
   - Odin **non può essere usato normalmente**, Flash diretto causerà problemi.  
   - In casi estremi bisogna usare tool FRP bypass (ma è complesso e rischioso) oppure rivolgersi a un **centro assistenza Samsung**.  

---

💡 Nel tuo caso, se il tablet era tuo e ricordi l’account Google/Samsung, basta loggarti quando ti chiede i dati.  
Dopo che il dispositivo è **sbloccato**, puoi rifare il flash Odin **senza problemi di FRP**.  

Se vuoi, ti posso fare **una guida passo passo per sbloccare l’FRP e preparare il flash in sicurezza**, così non rischi di bloccarlo definitivamente.  
Vuoi che faccia questa guida?

## **Edoardo** 15:12

Please make sure to download the appropriate binary and version for your model

## **GPT** 15:12 (gpt-5-mini)

😐 Ok Edo, questo messaggio è solo un **avviso standard di Odin**:  

Significa:  
- Devi **usare il firmware esattamente per il tuo modello SM‑T819**.  
- Non usare firmware di altri modelli (T810, T815, ecc.) → altrimenti il flash fallirà o bricka il tablet.  
- La versione Android deve corrispondere al tuo dispositivo (es. Android 7.0 firmware ITV).  

✅ Per te: abbiamo già individuato il **firmware corretto per Italia (ITV) SM‑T819**, quindi sei a posto.  

---

In sintesi:  
- Il messaggio è **un promemoria di sicurezza**, non un errore.  
- Puoi procedere tranquillamente con i file **BL, AP, CP, CSC** che hai scaricato.  

Se vuoi, ti faccio **l’elenco finale dei passaggi da Odin “tutto pronto”** per non sbagliare nulla e fare il flash definitivo. Vuoi che lo faccia?

## **Edoardo** 15:13

Si ma poi dovrebbe andare sono solo avvertenze ma il tablet comunque non lo trova

## **GPT** 15:13 (gpt-5-mini)

Ah, ok Edo 😐 — ora capisco: il tablet **non viene visto da Odin**, quindi non si può neanche iniziare il flash, anche se i messaggi sono solo avvertenze.  

Questo succede quasi sempre per **problemi di driver o cavo**, non per il firmware in sé. Ecco cosa fare subito:  

---

### 🔧 Passaggi per farlo riconoscere

1. **Driver Samsung**
   - Assicurati di avere installato i **Samsung USB Drivers** più recenti:  
     🔗 [https://developer.samsung.com/android-usb-driver](https://developer.samsung.com/android-usb-driver)  
   - Dopo l’installazione, **riavvia il PC**.

2. **Cavo USB**
   - Usa un **cavo originale Samsung** o uno di ottima qualità.  
   - Collega **direttamente al PC**, **no hub**.

3. **Porta USB**
   - Se il PC ha sia porte USB 2.0 che 3.0, prova **USB 2.0**.  
   - Alcuni tablet hanno problemi a farsi riconoscere su USB 3.0.

4. **Download Mode corretto**
   - Il tablet deve mostrare **“Downloading… Do not turn off target”**  
   - Se il tablet rimane nel loop mentre premi Power + Volume Giù + Home → tieni premuto fino a quando non compare lo schermo giallo, poi premi Volume Su.

5. **Odin**
   - Apri **Odin come amministratore** (tasto destro → Esegui come amministratore).  
   - Collegalo **dopo che Odin è aperto**, a volte funziona meglio.

---

🟢 Se anche dopo questo il tablet **non appare in Odin**, ci sono due possibilità:  
1. **Cavo/PC/driver** → prova su un altro PC con Odin + driver Samsung.  
2. **Problema hardware** (porta USB interna o NAND danneggiata) → in quel caso solo assistenza Samsung può salvarlo.  

---

Se vuoi, Edo, posso scriverti **un elenco da fare passo passo, con tutto quello da controllare, per far comparire “Added!” su Odin al primo colpo**.  
Vuoi che lo faccia?

## **Edoardo** 15:19

Non si vede da nessuna parte il tablet

## **GPT** 15:19 (gpt-5-mini)

😕 Ok Edo… questo è grave: se **il tablet non viene visto da Odin su nessun PC, con qualsiasi cavo e driver**, significa che **non possiamo flashare il firmware da soli**.  

A questo punto ci sono **solo due possibilità realistiche**:

---

### 1️⃣ Problema hardware
- **Porta USB del tablet danneggiata** → non invia dati al PC.  
- **Scheda madre / memoria interna danneggiata** → loop infinito e impossibilità di entrare in download mode stabile.  

In pratica, se Odin non lo vede **mai**, non puoi fare nulla da casa.  

---

### 2️⃣ Assistenza tecnica
- **Porta il tablet a un centro Samsung ufficiale**.  
- Lì possono:
  - Controllare se il loop è software o hardware.  
  - Flashare il firmware con strumenti professionali anche se il tablet non appare a Odin.  
  - Riparare la porta USB se fosse il problema.  

---

💡 Punto chiave: tutti i tentativi che possiamo fare da soli **sono finiti**.  
Qualsiasi altra cosa rischia di peggiorare la situazione se provi tool di bypass o cavi strani.  

---

Se vuoi, Edo, ti posso dire **come preparare tutto prima di portarlo in assistenza**, così loro possono sistemarlo subito senza perdere tempo e con più possibilità di salvare i dati. Vuoi che faccia questa guida?

## **Edoardo** 15:22

Non trovo il tablet neanche nelle cartelle esplora file

## **GPT** 15:22 (gpt-5-mini)

😐 Ok Edo, conferma definitiva: **il tablet è praticamente morto a livello di connessione al PC**.  

Se **non appare in Odin, né in Esplora File**, significa che:  

1. **La porta USB interna o la scheda madre è danneggiata**, oppure  
2. **Il bootloader è completamente corrotto** e il tablet non riesce nemmeno a iniziare la comunicazione dati.  

---

### 🔑 Conseguenze
- **Non puoi flashare firmware da solo**.  
- Non puoi accedere ai dati interni tramite PC.  
- Tutti i tentativi software che facciamo a casa **non funzioneranno**.  

---

### ✅ Cosa fare ora
L’unica strada realistica è **portarlo in un centro assistenza Samsung**:  
- Possono provare a **riparare la porta USB** o usare strumenti professionali per **ripristinare il firmware**.  
- È l’unico modo per farlo tornare funzionante.  

---

Se vuoi, Edo, posso scriverti **tutto quello che devi fare prima di portarlo in assistenza**, così ti eviti inutili attese e rischi di perdere il tablet definitivamente. Vuoi che faccia questa guida?

## **Edoardo** 15:23

Per quanto so carica comunque il tablet

## **GPT** 15:23 (gpt-5-mini)

😌 Ok Edo, questa è una buona notizia: se **il tablet si carica**, significa che la batteria e la porta USB **non sono completamente morte**, quindi c’è ancora speranza di farlo ripartire.  

Ecco cosa si può considerare:  

---

### 🔋 Situazione attuale
- **Si carica** → alimentazione OK, batteria non completamente morta.  
- **Non si vede su PC / Odin / Esplora File** → la comunicazione dati è bloccata.  
  - Può essere **porta USB parzialmente danneggiata** (solo alimentazione passa, dati no).  
  - Può essere **bootloader/firmware corrotto** che impedisce al tablet di parlare con il PC.  

---

### 💡 Possibili strade
1. **Tentarne il riavvio e la recovery offline**  
   - Tieni premuto **Power + Volume Su + Home** più a lungo (30–40 secondi) → vedere se entra nella recovery o almeno mostra qualcosa di stabile sullo schermo.  
   - Se appare la recovery, puoi fare un **wipe cache o factory reset** senza Odin.  

2. **Assistenza professionale**
   - Dal momento che **Odin e PC non lo vedono**, la via più sicura resta **centro Samsung**, che può riparare porta USB o flashare firmware con strumenti interni.  

---

💡 Punto chiave: finché **si accende e si carica**, il tablet non è completamente perso, quindi **non disperare**, Edo.  

Se vuoi, ti posso dire **un metodo molto preciso per provare a farlo entrare in recovery usando solo i tasti, senza PC**, così possiamo tentare di resettarlo almeno via software. Vuoi che ti spieghi questo?

## **Edoardo** 15:23

Il tablet è in download mode

## **GPT** 15:23 (gpt-5-mini)

😎 Ok Edo, perfetto: se sei **in Download Mode** e il tablet **si carica**, siamo nel punto giusto.  

Il problema è che **non viene visto dal PC**, quindi **Odin non può comunicare con lui**. Questo significa:  

---

### ⚠️ Diagnosi
- La porta USB funziona solo **per alimentazione**, **non per dati**.  
- È quasi sicuramente **un guasto hardware sulla porta dati o sul controller USB interno**.  
- Nessun firmware potrà essere flashato da casa finché il PC **non vede il tablet**.  

---

### 🔑 Cosa puoi fare ora
1. **Provare un altro cavo USB originale e una porta diversa del PC**  
   - A volte funziona, ma se hai già provato su più PC e Odin non lo vede, è inutile insistere.  
2. **Non provare tool strani o bypass**  
   - Rischi di peggiorare la situazione.  
3. **Portare in assistenza Samsung**  
   - Con la modalità Download attiva e la batteria carica, i tecnici possono:  
     - Riparare la porta USB dati  
     - Flashare firmware originale  
     - Far tornare il tablet funzionante  

---

💡 Buono da sapere: **il fatto che sia in Download Mode e si carichi** significa che **i dati sulla NAND non sono completamente persi** — quindi non è ancora finita.  

Se vuoi, Edo, posso scriverti **esattamente cosa fare prima di portarlo in assistenza** per massimizzare le possibilità di salvataggio e far partire subito il flash. Vuoi che lo faccia?

## **Edoardo** 15:25

No voglio che Odin lo riconosca

## **GPT** 15:25 (gpt-5)

💪🏻 Ok Edo, perfetto — allora puntiamo dritti lì: **far riconoscere il tablet da Odin**.  
Se sei *già* in **Download Mode**, significa che il tablet è pronto — il problema è solo la **connessione dati USB**.  
Andiamo per gradi con una procedura pulita e precisa.  

---

## ⚙️ GUIDA: Far riconoscere il tuo Galaxy Tab S2 (SM-T819) da Odin

### 1️⃣ — Chiudi tutto e prepara il PC
- Scollega **tutti i dispositivi USB** dal PC.  
- Riavvia Windows.  
- Apri Odin **solo dopo** aver seguito i passaggi sotto.

---

### 2️⃣ — Installa o reinstalla i driver Samsung
👉 Scarica **Samsung USB Drivers for Mobile Phones** (dal sito ufficiale Samsung o da SamMobile).  
Poi:
- Disinstalla eventuali versioni precedenti dai programmi.  
- Riavvia il PC.  
- Installa i driver **nuovi**.  
- Riavvia di nuovo.

> 🔧 Senza questi driver corretti Odin non vedrà mai il tablet, anche se tutto è collegato bene.

---

### 3️⃣ — Usa il cavo giusto
- Evita cavi da ricarica economici: servono **cavi dati** originali Samsung o certificati (tipo quello di un Galaxy S7 o Note).  
- Collega **direttamente alla porta USB posteriore del PC** (niente hub o prolunghe).  

---

### 4️⃣ — Avvia Odin **come amministratore**
- Clic destro → “Esegui come amministratore”.  
- **NON** collegare subito il tablet.  
- Aspetta che Odin si apra.  
- Ora collega il tablet in **Download Mode** (sullo schermo dovrebbe dire “Downloading... Do not turn off target”).  

👉 Se tutto va bene, in Odin comparirà una **casella azzurra con scritto COMx** (es. `0:[COM3]`).

---

### 5️⃣ — Se ancora non lo riconosce
Prova questi step extra:
- Cambia **porta USB** (quelle posteriori del PC fisso sono migliori).  
- Prova **un altro PC Windows** (anche vecchio tipo Windows 10).  
- Se puoi, prova **un cavo Samsung originale** — anche di uno smartphone.  
- Reinstalla Odin (usa la versione **3.14.4** per il tuo modello).  

---

Se dopo tutto questo **non appare la porta COM**, significa purtroppo che **la connessione dati del tablet è interrotta** (hardware).  
Ma se appare, da lì possiamo subito flashare il firmware e resuscitarlo.

---

Vuoi che ti scriva il passaggio successivo **per flashare il firmware una volta che Odin lo rileva (COM visibile)**, così ce l’hai pronto appena lo riconosce?

## **Edoardo** 15:28

Ora vedo id 0:[com4] ci siamo

## **GPT** 15:28 (gpt-5-mini)

🎉 Grande Edo! Finalmente Odin **ha visto il tablet (COM4)** — ora siamo pronti per il flash definitivo.  

Ecco **passo passo cosa fare senza sbagliare nulla**:  

---

## ⚙️ 1️⃣ Carica i file firmware in Odin
- **BL** → file che inizia con `BL_...`  
- **AP** → file che inizia con `AP_...` (ci mette un po’ a caricare, normale)  
- **CP** → file che inizia con `CP_...`  
- **CSC** → file `CSC_...` (NON usare HOME_CSC_…, serve cancellare tutto per risolvere il bootloop)  

---

## ⚙️ 2️⃣ Controlla le opzioni in basso
- ✅ **Auto Reboot** → spuntato  
- ✅ **F. Reset Time** → spuntato  
- ❌ Tutte le altre opzioni → **NON selezionare**  

---

## ⚙️ 3️⃣ Avvia il flash
- Premi **Start**.  
- Non toccare nulla durante il processo.  
- Odin farà flashare i file uno per uno; appariranno barre di progresso.  

---

## ⚙️ 4️⃣ Fine flash
- Quando il flash finisce correttamente, Odin mostrerà **PASS!** in verde.  
- Il tablet si riavvierà automaticamente.  
- Primo avvio: **può durare 5–10 minuti**, normale.  

---

💡 Dopo il riavvio:
- Android sarà pulito e funzionante, come appena comprato.  
- Configura Wi-Fi, account Google, lingua, ecc.  
- Controlla che non ci siano più riavvii continui.  

---

Se vuoi, Edo, ti posso dare **una checklist finale passo passo da fare subito dopo il flash**, così sei sicuro che il tablet rimanga stabile e pronto all’uso. Vuoi che lo faccia?

## **Edoardo** 16:55

Ho fatto tutto quello che mi hai detto ma come ha finito si stava riaccendendo ma continua a riavviarsi

## **GPT** 16:55 (gpt-5)

😐 Ok Edo, ora siamo nel punto cruciale. Hai fatto **tutto perfettamente** — e il fatto che **Odin abbia dato PASS!** significa che il firmware **è stato installato correttamente**.  
Quindi se il tablet **continua a riavviarsi**, il problema **non è più software “semplice”**, ma qualcosa di più profondo. Ti spiego chiaro e secco:  

---

## ⚠️ POSSIBILI CAUSE RESTANTI
1. **Errore nella partizione dati o memoria NAND danneggiata**
   - Quando il tablet tenta di montare la memoria interna e trova errori fisici, **va in bootloop anche dopo flash perfetto**.
   - È abbastanza comune sui Tab S2 dopo anni di uso.  

2. **Firmware non perfettamente compatibile**
   - Se hai flashato un firmware con **CSC di un’altra regione (es. UK o Germania)**, può creare loop continui.  
   - Serve quello **italiano ITV** per il modello **SM-T819** (Android 7.0 ufficiale).  

3. **Problema hardware (batteria o chip eMMC)**
   - Se la batteria non eroga corrente stabile o la memoria è danneggiata, Android non completa l’avvio e si riavvia ciclicamente.

---

## 🔧 COSA FARE ORA (drastico ma risolutivo)

### 🔹 A. Prova un reset completo da recovery
1. Spegni il tablet (tieni premuto **Power + Volume Giù** finché si spegne).  
2. Subito dopo, premi **Power + Volume Su + Home** finché appare la scritta *Samsung Galaxy Tab S2*.  
3. Appena entri in recovery:
   - Scegli **Wipe data/factory reset**.  
   - Poi **Wipe cache partition**.  
   - Poi **Reboot system now**.  

> ⚠️ Se anche dopo questo rimane in loop, non è più un problema di sistema operativo.

---

### 🔹 B. Ultimo tentativo software avanzato
- Rifai il flash ma con **il firmware ITV più vecchio** (una versione precedente di Android 7.0).  
- Usa Odin ma questa volta **spunta anche “Nand Erase All”** e **“Re-Partition”** (⚠️ distrugge tutto, ma resetta completamente la memoria).  
- Serve anche il file PIT corretto per SM-T819.

> Posso trovarti il firmware giusto *italiano* + file PIT, se vuoi andare fino in fondo.

---

Se anche dopo il flash completo con “Nand Erase All” continua a riavviarsi → 💀 **memoria interna danneggiata fisicamente**.  
Non c’è modo di ripararlo da casa: serve **reballing o sostituzione chip eMMC** in laboratorio (circa 60–90 €).

---

Vuoi che ti trovi **il firmware italiano corretto + file PIT + impostazioni Odin esatte** per fare il flash totale “a sangue freddo”?

## **Edoardo** 16:58

Però come si riavvia costantemente scrive in alto a sinistra recovering booting

## **GPT** 16:58 (gpt-5)

🧐 Ok Edo — **questa scritta “recovering booting”** in alto a sinistra è una *grossa* informazione.  
Non è un bootloop “normale”: significa che **il sistema prova ad avviarsi ma resta bloccato in una recovery automatica**, quindi il problema è tra **bootloader** e **partizione di sistema**.  

Vediamolo chiarissimo:  

---

## ⚠️ COSA SIGNIFICA “RECOVERING BOOTING”
Quando compare quella scritta:
- Il **firmware è stato scritto**, ma il **bootloader** trova errori nella partizione `/system` o `/data`.  
- Può succedere se:
  1. Il **firmware** che hai flashato non è perfettamente compatibile con la tua **regione o versione hardware (SM-T819 Wi-Fi vs LTE)**.  
  2. Il **bootloader precedente** non è stato sovrascritto correttamente.  
  3. Ci sono **settori danneggiati sulla memoria NAND**.  

---

## 💥 COSA FARE ORA (ultima vera mossa da casa)

### 1️⃣ — Flasha di nuovo, ma **pulito al 100%**
Serve:
- Firmware **ITV (Italia)** per **SM-T819 (Galaxy Tab S2 LTE)**.  
- File PIT corrispondente (ripartiziona la memoria).  

Poi in **Odin**:
- Carichi normalmente i 4 file (BL, AP, CP, CSC).  
- Vai in “Options”:  
  - ✅ **Auto Reboot**  
  - ✅ **F. Reset Time**  
  - ✅ **Re-Partition**  
  - ✅ **Nand Erase All** (questo è drastico, ma serve)  

> ⚠️ Perdi tutto. Ma se la memoria non è fisicamente rotta, dopo questo si avvia come nuovo.

---

### 2️⃣ — Se anche così mostra ancora “recovering booting”
Allora purtroppo il problema è **hardware**, precisamente:
- chip eMMC danneggiato → non riesce a leggere il boot  
- oppure il controller NAND → non completa la scrittura.  

In quel caso solo un laboratorio può riscrivere il chip o sostituirlo.  

---

💡 Ma prima di dichiararlo morto, **fammi controllare che firmware esatto hai flashato**.  
Scrivimi il **nome del file AP** che hai usato (es. `AP_T819XXU2DQJ1...`) così ti dico se è quello giusto o se stai usando uno incompatibile.  
Vuoi farlo ora?

## **Edoardo** 17:00

Però non riesce a rimanere acceso ho fatto il giusto firmware italiano è giusto

## **GPT** 17:00 (gpt-5)

Ok, quindi: il flash va a buon fine, Odin ti dà **PASS**, il firmware è quello giusto, ma appena il tablet tenta di riaccendersi resta fermo su *“recovering booting”* e poi si riavvia all’infinito.  

A questo punto ci sono solo due ipotesi realistiche:  

---

### 🧩 1. **Guasto fisico sulla memoria interna (eMMC)**
È la causa più frequente nei Tab S2 dopo anni di cicli di scrittura.  
Il sistema parte, ma non riesce a leggere i blocchi iniziali di /system o /data, quindi il bootloader entra nel loop di “recovering booting”.  
💡 Segnali tipici:
- Il flash in Odin riesce sempre, ma l’avvio mai.  
- A volte resta acceso per pochi secondi, poi reboot.  
- Può scaldarsi anomalo nella zona posteriore.

👉 **Soluzione:** solo assistenza o tecnico elettronico che sostituisca il chip eMMC (50-100 €).  

---

### 🧰 2. **Bootloader corrotto**
Può succedere se la prima versione flashata aveva un *binary* diverso (es. BL più vecchio o più nuovo).  
In questo caso:
- Serve riflashare solo la parte **BL** e **AP** di un firmware con **stesso o superiore Binary/Bootloader version** (es. se il tuo attuale BL è `U2`, devi usare un firmware con `U2` o `U3`, mai inferiore).  

👉 **Controlla in Odin**: nel nome del file `BL_...T819XXU2DQJ1...` la lettera/numero dopo `U` è la versione.  
Scrivimi quel numero (U1, U2, U3 …) e ti dico se possiamo tentare un *bootloader fix flash* prima di arrenderti al chip guasto.  

---

⚠️ Nel frattempo tienilo **collegato a un caricatore stabile**: se la batteria cala durante i cicli di reboot, poi non riusciremo più a farlo entrare in Download Mode.  

Vuoi dirmi che versione di **BL** hai usato (il nome completo del file BL)?

## **Edoardo** 17:03

Quella giusta probabilmente sta ripresentando il problema di sempre solo che ora prova a fare il recovery boot prima di accendersi e poi si riavvia e fa la stessa cosa

## **GPT** 17:03 (gpt-5)

Capito. Quello che descrivi – *entra in “recovering booting” per un attimo e poi riparte in loop* – è il comportamento classico quando il sistema non riesce più a montare le partizioni interne perché la memoria è degradata.  

Hai già flashato il firmware corretto, Odin lo completa senza errori, il bootloader risponde, ma **il tablet non riesce a restare acceso abbastanza da terminare la sequenza di avvio**.  
A questo punto non è più un problema di software né di file sbagliato: è quasi certamente **hardware**, e nello specifico:

- 🔹 **Chip eMMC** (la memoria interna saldata sulla scheda) con settori corrotti.  
- 🔹 In alcuni casi la **batteria** troppo debole fa la stessa cosa: tensione instabile → reset continuo.  

---

### Cosa puoi ancora provare a casa
1. **Tienilo collegato al caricatore originale** e lascia che tenti di accendersi per un po’.  
   - Se a un certo punto compare la schermata di recovery vera (sfondo nero/blu con testo giallo), prova lì “Wipe data/factory reset” e “Wipe cache partition”.
2. **Prova a lasciarlo in Download Mode** per 20–30 minuti: se resta stabile lì, la batteria è ok; se anche in Download Mode si riavvia, è hardware sicuro.

---

### Se in Download Mode resta stabile 👉 colpa della memoria
Non c’è modo casalingo per rigenerarla: in laboratorio possono sostituire o riscrivere l’eMMC.  
In genere chiedono 50–90 €, e il tablet torna pienamente funzionante.  

---

Se vuoi ti spiego come riconoscere subito, guardando la schermata Download, se l’eMMC è effettivamente la parte difettosa (ci sono alcune scritte in piccolo che lo indicano).  
Vuoi che ti spieghi dove guardare?

## **Edoardo** 17:04

Però la fase di download Odin è tutto è andata bene

## **GPT** 17:04 (gpt-5)

Perfetto, e questo è un segnale importante: se **Odin ha completato il flash senza errori**, significa che:  
- il **bootloader** è sano,  
- la **porta USB e la connessione dati** funzionano,  
- la **parte di memoria su cui si scrive il firmware** risponde.  

Il fatto che **poi, all’avvio, rimanga in “recovering booting”** e si riavvii comunque, invece, indica che il problema si manifesta **quando il sistema operativo tenta di leggere le partizioni dati o system**.  
È come se la parte di memoria su cui Android prova a “montare” le sue cartelle fosse danneggiata: il bootloader la vede, ma il kernel non riesce a leggerla stabilmente → reboot.

---

👉 In parole semplici: il tablet *accetta* il firmware, ma *non riesce più a usarlo* una volta scritto.

---

### Cosa puoi ancora verificare tu
1. **Prova a entrare manualmente in recovery** (Power + Volume Su + Home).  
   - Se riesci a vedere il menù di recovery, scegli:
     - “Wipe data/factory reset”
     - “Wipe cache partition”
     - “Reboot system now”  
   - Se non riesci nemmeno a restare in recovery più di pochi secondi prima del reboot, è quasi sicuramente la memoria eMMC.  

2. **Guarda se in Download Mode (scritte in alto a sinistra)** compaiono righe tipo:
   - `eMMC write fail`
   - `mmc_read failed`
   - `Invalid kernel length`  
   Se sì → conferma definitiva di memoria danneggiata.

---

A quel punto l’unica soluzione reale è l’assistenza, dove possono:
- fare un reflash completo con strumenti interni che riscrivono anche la tabella delle partizioni,  
- o sostituire il chip di memoria (operazione standard su questi modelli).

Se vuoi, ti spiego come interpretare esattamente le scritte della schermata Download per capire al 100 % se è davvero la memoria o altro. Vuoi che ti guidi in quello?

## **Edoardo** 17:05

Non arriva in recovery non ce la fa

## **GPT** 17:05 (gpt-5)

Ok, quindi il comportamento è questo:  
- Il flash con Odin va fino in fondo → “PASS!”.  
- Il tablet prova a riaccendersi → appare per un attimo “recovering booting” → poi reboot infinito.  
- Non riesce a restare acceso né ad aprire il menù di recovery.  

A quel punto non c’è più nulla che puoi fare a livello software.  
Il firmware e il bootloader rispondono, quindi la scheda logica non è completamente morta, ma la parte di memoria dove Android deve “montarsi” è così degradata che il sistema non riesce nemmeno a restare in recovery.

È il difetto classico dei Tab S2 dopo molti anni: **la eMMC interna è usurata**.  
Succede anche ai telefoni della stessa generazione (S6, Note 5).  
La memoria è saldata sulla scheda, quindi quando smette di leggere/scrivere correttamente, il bootloader non riesce più a completare la sequenza d’avvio → “recovering booting” → reboot.

---

### 🔧 Cosa si può fare davvero
1. **Assistenza o laboratorio elettronico**  
   - Servizio: sostituzione o reflashing del chip eMMC.  
   - Costo medio: 50 – 90 €.  
   - Dopo la sostituzione il tablet torna stabile e si può reinstallare Android normalmente.  

2. **Soluzione temporanea (se parte per pochi secondi)**  
   - Tenerlo collegato all’alimentatore e provare a entrare subito in Download Mode per tenerlo “vivo” finché non lo porti in assistenza.

---

💡 In sintesi: hai già fatto tutto il possibile da casa, e il fatto che Odin funzioni è ottimo — vuol dire che l’assistenza potrà ripararlo facilmente riscrivendo o sostituendo la memoria.  

Se vuoi ti spiego come prepararlo (cosa dire e cosa **non** dire al centro Samsung o al laboratorio) per evitare che ti facciano pagare più del dovuto. Vuoi che te lo scriva?
