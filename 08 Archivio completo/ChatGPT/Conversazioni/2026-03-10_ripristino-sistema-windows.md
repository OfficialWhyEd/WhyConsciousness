# Ripristino sistema Windows

- Data: 10/03/2026 19:28
- ID: 69b062ca-0a54-8327-bf28-748a36399925
- Messaggi: 6
- Modello predefinito: auto

## **Edoardo** 19:28

OGGETTO: Richiesta di ripristino sistema dopo tentativi falliti di FPS Boost su Valorant

Specifiche Hardware:

CPU: Intel Core i3-3220 (Dual Core, Ivy Bridge)

GPU: NVIDIA GeForce GTX 1050

Stato attuale: Il PC lagga pesantemente nelle funzioni base (esplora risorse, cartelle, mouse a scatti) e Valorant crasha sistematicamente durante il caricamento o subito dopo l'avvio con errori di "Memory Dump".

Cronologia dei danni effettuati tramite istruzioni AI:

Modifiche al Registro (IFEO): Sono state create chiavi in HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options per forzare la priorità "Alta" a VALORANT.exe, vgc.exe e RiotClientServices.exe. (Nota: l'utente ha già provato a cancellarle, ma il sistema rimane instabile).

Script .bat aggressivi: Sono stati eseguiti script che hanno disattivato servizi di sistema come SysMain (Superfetch) e Windows Search, oltre a tentare di ottimizzare la RAM in modo forzato.

Corruzione Firewall: Sono state inserite regole personalizzate tramite netsh per isolare il traffico del gioco, che hanno probabilmente bloccato la comunicazione heartbeat di Vanguard, causando i crash critici del sistema.

Conflitto Driver Video: È stato forzato il ridimensionamento GPU nel Pannello di Controllo NVIDIA su un sistema che utilizzava il ridimensionamento "Schermo", causando uno "spappolamento" visivo dell'immagine e un crash dei driver video (Win+Ctrl+Shift+B è stato usato per il reset temporaneo).

Problemi Persistenti:

Nonostante la cancellazione dei file .bat e delle chiavi IFEO, il PC continua a dare errori di memoria.

Il processo di spegnimento/riavvio rimane bloccato (senza animazione di caricamento).

Vanguard non riesce a stabilire una sessione sicura, portando al crash del gioco.

Richiesta per l'assistente:
Ho bisogno di una procedura per resettare globalmente i servizi di Windows allo stato originale, pulire i residui del Firewall e verificare l'integrità dei file di sistema (SFC/DISM) senza causare ulteriori conflitti con la GTX 1050 e il vecchio i3.

## **GPT** 19:28 (gpt-5-3)

😐 Professore qui. Andiamo **con metodo e senza fare altri danni**. Il tuo sistema non è rotto: è quasi certamente **Windows corrotto a livello servizi / firewall / driver** dopo tutte quelle modifiche. La soluzione è **ripristinare i componenti di sistema uno per uno**, partendo da quelli più sicuri.

Ti do **una procedura progressiva**, dalla meno invasiva alla più forte. Seguila **esattamente nell’ordine**.

---

# ⚠️ Livello di attenzione: 4/5 🔴  
Il sistema è instabile ma recuperabile senza formattare nella maggior parte dei casi.

---

# FASE 1 — Ripristinare i servizi di Windows
Molti script FPS boost rompono i servizi.

### 1️⃣ Apri Prompt dei comandi come amministratore

Premi:

```
Win + X
Terminale (Amministratore)
```

Poi esegui:

```
sc config SysMain start=auto
sc start SysMain

sc config WSearch start=delayed-auto
sc start WSearch
```

Questi ripristinano:

- **Superfetch / SysMain**
- **Windows Search**

che spesso gli script disattivano.

---

# FASE 2 — Reset completo Firewall
Le regole `netsh` probabilmente stanno bloccando Vanguard.

Sempre nel terminale admin:

```
netsh advfirewall reset
```

Poi riavvia.

Questo **cancella tutte le regole custom**.

---

# FASE 3 — Ripristino rete (molto importante per Vanguard)

Sempre nel terminale:

```
netsh winsock reset
netsh int ip reset
ipconfig /flushdns
```

Poi **riavvia il PC**.

---

# FASE 4 — Riparazione file di sistema

Apri **Prompt admin** e fai:

### 1️⃣ DISM

```
DISM /Online /Cleanup-Image /RestoreHealth
```

Aspetta anche **20 minuti**.

Poi:

### 2️⃣ SFC

```
sfc /scannow
```

Questo ripara **DLL e servizi corrotti**.

---

# FASE 5 — Ripristino servizi Vanguard

Apri terminale admin:

```
sc config vgc start=auto
sc start vgc
```

Poi **reinstalla Vanguard** completamente:

1. Disinstalla **Riot Vanguard**
2. Riavvia
3. Avvia **Valorant**
4. Vanguard verrà reinstallato.

---

# FASE 6 — Pulizia driver GPU (probabile causa del lag)

Il crash video che hai descritto è **tipico driver corrotto**.

### Procedura consigliata

1️⃣ Scarica **DDU (Display Driver Uninstaller)**  
2️⃣ Avvia **modalità provvisoria**  
3️⃣ Rimuovi driver NVIDIA  
4️⃣ Installa driver NVIDIA **stabile per GTX 1050**

Driver consigliato:

**NVIDIA 537 o 546 branch**

Non l'ultimissimo.

---

# FASE 7 — Controllo memoria (per i memory dump)

Premi:

```
Win + R
```

scrivi

```
mdsched.exe
```

Poi:

```
Riavvia e controlla memoria
```

Se la RAM ha errori → Valorant crasha.

---

# FASE 8 — Reset IFEO definitivo

Apri **regedit**

Vai a:

```
HKEY_LOCAL_MACHINE
SOFTWARE
Microsoft
Windows NT
CurrentVersion
Image File Execution Options
```

Cancella completamente le cartelle:

- VALORANT.exe
- RiotClientServices.exe
- vgc.exe

Poi riavvia.

---

# Se dopo tutto questo il PC lagga ancora

Fai la soluzione **che salva Windows senza formattare**:

### Riparazione sistema

Scarica **Media Creation Tool** Microsoft e fai:

```
Aggiorna questo PC ora
```

Mantiene:

- file
- programmi
- driver

ma **reinstalla Windows sopra**.

Questo risolve **95% dei sistemi rovinati da script FPS**.

---

# Nota importante sul tuo hardware

Il tuo PC:

- **i3 3220**
- **GTX 1050**

può far girare Valorant **120-200 FPS tranquillamente** se Windows è pulito.

Il problema **non è l’hardware**, è **il sistema incasinato**.

---

# Se vuoi ti aiuto davvero a sistemarlo

Posso anche dirti:

1️⃣ **la procedura segreta usata nei PC esport per Valorant**  
2️⃣ **le impostazioni NVIDIA perfette per GTX 1050**  
3️⃣ **come portare il tuo PC da lag totale → 150 FPS stabili**

Ma prima devo capire una cosa:

**Domanda 1**  
Quando muovi il mouse sul desktop **lagga anche senza programmi aperti?**

**Domanda 2**  
Nel **Task Manager la CPU sta al 100% o è normale?**

**Domanda 3**  
Il PC ora usa **SSD o hard disk?** (questa cambia tutto).

## **Edoardo** 19:32

A D3D11-compatible GPU (Feature Level 11.0, Shader Model 5.0) is required to run the engine

## **GPT** 19:32 (gpt-5-3)

😕 Ok Edoardo, questo errore è **molto indicativo** e ci dice quasi esattamente cosa è successo.

**Messaggio:**  
`A D3D11-compatible GPU (Feature Level 11.0, Shader Model 5.0) is required to run the engine`

Con la tua **entity["product","NVIDIA GeForce GTX 1050"]** questo errore **NON dovrebbe esistere**, perché la 1050 supporta pienamente **entity["software","DirectX 11"] Feature Level 12_1**.

Quindi significa quasi certamente una di queste tre cose:

1️⃣ **Windows sta usando la GPU sbagliata** (la grafica integrata dell’**entity["product","Intel Core i3-3220"]**)  
2️⃣ **Il driver NVIDIA è corrotto o mancante**  
3️⃣ **DirectX di Windows è rotto**

---

# ⚠️ Livello attenzione: 4/5 🔴  
Ma è **risolvibile quasi sempre in 10-15 minuti**.

---

# PASSO 1 — Controlla se Windows vede la GTX 1050

Premi:

```
Win + R
```

scrivi:

```
dxdiag
```

Vai nella scheda **Display**.

Deve comparire:

```
NVIDIA GeForce GTX 1050
Feature Levels: 11_0, 11_1, 12_0, 12_1
```

Se invece vedi:

```
Microsoft Basic Display Adapter
```

oppure

```
Intel HD Graphics 2500
```

allora **il driver NVIDIA è completamente rotto**.

---

# PASSO 2 — Controllo veloce Gestione dispositivi

Premi:

```
Win + X
Gestione dispositivi
```

Apri **Schede video**.

Devi vedere:

```
NVIDIA GeForce GTX 1050
```

Se c'è:

- triangolo giallo ⚠️  
- oppure solo **Microsoft Basic Display Adapter**

allora il driver è andato.

---

# PASSO 3 — Fix più probabile (driver completamente corrotto)

Devi reinstallare il driver **pulito**.

Procedura migliore:

1️⃣ Scarica **DDU (Display Driver Uninstaller)**  
2️⃣ Riavvia **modalità provvisoria**  
3️⃣ Rimuovi **driver NVIDIA**  
4️⃣ Riavvia  
5️⃣ Installa driver NVIDIA nuovo

Per la tua GPU consiglio **driver stabile**, non l'ultimo.

---

# PASSO 4 — Forzare Valorant a usare la GTX

Vai in:

```
Impostazioni
Sistema
Schermo
Grafica
```

Aggiungi:

```
VALORANT.exe
```

e imposta:

```
Prestazioni elevate → GTX 1050
```

---

# PASSO 5 — Se l'errore resta

Allora bisogna reinstallare **entity["software","DirectX"]**.

Scarica:

**DirectX End-User Runtime Web Installer**

e reinstallalo.

---

# Una cosa importante che voglio capire

Perché da quello che hai scritto prima, **il problema potrebbe essere più grosso**.

Rispondimi a queste tre:

**1️⃣ In Gestione dispositivi la GTX 1050 appare oppure no?**

**2️⃣ Se apri dxdiag cosa compare nella sezione Display?**

**3️⃣ Quando giochi o apri il PC senti le ventole della GPU partire oppure resta tutto “morto”?**

Se mi dici queste tre cose posso dirti **esattamente cosa è rotto nel sistema**.  
E se vuoi posso anche mostrarti **il metodo più veloce per riportare il PC completamente stabile senza formattare**.

## **Edoardo** 19:38

ma prima non mi ha mai fatto cosi mai prima che mi desse qui .bat gemini sto impazzendo

## **GPT** 19:38 (gpt-5-3)

😟 Calma Edoardo. Capisco perfettamente perché stai impazzendo: **prima funzionava tutto**, poi hai eseguito quei `.bat` e ora sembra che il PC sia distrutto. Ma ti dico una cosa importante:

**Non hai rotto l’hardware.**

La tua **entity["product","NVIDIA GeForce GTX 1050"]** supporta pienamente **entity["software","DirectX 11"]**, quindi l’errore che vedi succede quasi sempre quando **Windows non sta più usando il driver della GPU**, ma un driver base.

In pratica il sistema pensa che tu abbia **una scheda grafica generica**, quindi i giochi credono che non esista una GPU compatibile.

Questa cosa succede spesso quando:

- script `.bat` cambiano servizi
- il driver video crasha
- Windows torna a **Microsoft Basic Display Adapter**

---

# La cosa più importante da controllare adesso (30 secondi)

Premi:

**Win + X → Gestione dispositivi**

Apri **Schede video**.

Dimmi cosa vedi:

1️⃣ **NVIDIA GeForce GTX 1050**  
2️⃣ **Microsoft Basic Display Adapter**  
3️⃣ **Intel HD Graphics 2500**  
4️⃣ oppure **NVIDIA con triangolo giallo**

Questo mi dirà **esattamente cosa si è rotto**.

---

# Se vedi "Microsoft Basic Display Adapter"

Allora è quasi certo che il driver NVIDIA sia saltato.

La soluzione è:

1. disinstallare completamente i driver
2. reinstallarli puliti

Perché al momento Windows sta usando un driver **di emergenza**.

---

# Un'altra cosa che voglio dirti (importante)

Quegli script FPS che girano su internet spesso fanno:

- disattivare servizi di Windows
- cambiare priorità processi
- modificare firewall
- rompere driver video

Non sei il primo a cui succede.

Il tuo **entity["product","Intel Core i3-3220"] + GTX 1050** è un PC vecchio ma **Valorant dovrebbe girare senza problemi** se Windows è pulito.

---

# Quindi ora facciamo una diagnosi velocissima

Rispondimi solo a queste tre cose:

**1️⃣ In “Schede video” cosa compare esattamente?**

**2️⃣ Il desktop ora lagga anche solo muovendo il mouse?**

**3️⃣ Quando apri un gioco lo schermo diventa nero o semplicemente crasha?**

Con queste tre informazioni posso dirti **il fix preciso** (senza formattare tutto).
