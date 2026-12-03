# Collegamento RGB NZXT MSI

- Data: 31/08/2026 20:56
- ID: 6a95ce37-d1c4-83ed-a62d-a85f8a2d3478
- Messaggi: 22
- Modello predefinito: auto
- Pensieri del modello: 6 (mostrati come 'GPT ragiona')
- Fonti web: 68

## **Edoardo** 20:56

Voglio collegare l'RGB NZXT alla scheda madre MSI, però mi ricordo che il connettore NZXT aveva i pin messi in maniera diversa. Mi sai dire la posizione?

## **GPT ragiona** 20:56

> **Ricerca in 10 siti web**

## **GPT ragiona** 20:56

> Elaborato per un paio di secondi

## **GPT** 20:56 (gpt-5-6-mini)

🧑‍🏫 Sì, e **qui bisogna stare molto attenti**, perché ricordavi bene: alcuni connettori RGB NZXT hanno un pinout diverso dal normale ARGB della MSI.

Se stai parlando della tua **MSI X470**, mandami **una foto del connettore RGB NZXT che hai in mano + una foto della zona RGB della scheda madre**. Ti dico esattamente **quale pin deve andare dove**, senza rischiare di bruciare i LED.

La cosa fondamentale è questa:

- **MSI JRAINBOW = 5 V ARGB, 3 pin** → `5V – DATA – GND` con un pin mancante. citeturn0search0turn0search25
- **MSI JRGB = 12 V, 4 pin** → **NON va usato** con un RGB NZXT 5 V. citeturn0search0
- I connettori **NZXT RGB proprietari a 4 pin** sono basati sul 5 V ARGB ma aggiungono un pin di sincronizzazione/rilevamento, quindi **non sono semplicemente equivalenti al 4-pin 12 V MSI**. citeturn0search6turn0search1
- Alcuni prodotti NZXT, però, vengono forniti con un **adattatore NZXT → 3-pin 5 V ARGB**: in quel caso puoi collegare direttamente l'adattatore al **JRAINBOW**. citeturn0search24

**Quindi non inserirlo “a tentativi”.** ⚠️

📸 Mandami le due foto e ti indico proprio: **“questo lato → questo pin → questo è il 5V”**.

> fonti web (24): [5V ARGB vs 12V RGB: Differences and Header Guide | NZXT](https://nzxt.com/blogs/news/5v-argb-vs-12v-rgb?utm_source=chatgpt.com) · [How do I control 5V ARGB and 12V RGB devices on my NZXT moth](https://support.nzxt.com/hc/en-us/articles/11120893363099-How-do-I-control-5V-ARGB-and-12V-RGB-devices-on-my-NZXT-motherboard?utm_source=chatgpt.com) · [Como controlar dispositivos 5V ARGB e 12V RGB na minha placa](https://support.nzxt.com/hc/pt/articles/41418175580187-Como-controlar-dispositivos-5V-ARGB-e-12V-RGB-na-minha-placa-m%C3%A3e-NZXT?utm_source=chatgpt.com) · [¿Cómo controlo dispositivos 5V ARGB y 12V RGB en mi placa ba](https://support.nzxt.com/hc/es-es/articles/11120893363099--C%C3%B3mo-controlo-dispositivos-5V-ARGB-y-12V-RGB-en-mi-placa-base-NZXT?utm_source=chatgpt.com) · [Installing the RGB & Fan Controller – NZXT Support Center](https://support.nzxt.com/hc/en-us/articles/360044718514-Installing-the-RGB-Fan-Controller?utm_source=chatgpt.com) · [What Are the Functions of Motherboard Ports and Headers](https://it.msi.com/blog/what-are-the-functions-of-motherboard-ports-and-headers?utm_source=chatgpt.com) · [MSI Italy | MSI Italy](https://it.msi.com/faq/3476?utm_source=chatgpt.com) · [MSI 마더보드 JRGB, JRAINBOW 커넥터 설치 방법](https://kr.msi.com/support/technical_details/MB_SPEC_RGB?utm_source=chatgpt.com) · ...

## **Edoardo** 21:01

Sulla scheda madre ho 4 pin 5g g r b mentre sul next ho 4 bin di cui uno segnato con scritte

## **GPT** 21:01 (gpt-5-6-mini)

🧑‍🏫 Sì, adesso è più chiaro. Se sulla MSI c’è scritto **`5V G R B`**, quello **non è ARGB 3-pin**: è un header **RGB 12 V a 4 pin**.

Se invece il connettore NZXT ha **4 pin ma uno è contrassegnato/scritto diversamente**, **non collegarlo ancora**: il pinout NZXT potrebbe essere diverso e bisogna identificare esattamente quale pin è alimentazione e quale è segnale.

📸 Mandami una foto ravvicinata del **connettore NZXT**, facendo vedere le scritte sui 4 pin, e una della scritta **`5V G R B`** sulla MSI. Ti dico la posizione precisa.

## **Edoardo** 21:12

Allora, sull NZXT vediamo che c'è un cavo che dovrebbe collegarsi. Quattro cavi, un cavo da quattro pin che si dovrebbe collegare alla scheda madre per accendere il dissipatore dell NZXT. Però, come noi lo colleghiamo, il LED dell NZXT. No, lo capisci. Adesso stiamo cercando di capire esattamente dove deve essere messo, ma non lo capiamo. Il mio amico dice che serve un adattatore, però a me sembra strano perché il tipo, va bene che si è dimenticato l'evento, okay, però lui quando mi ha mandato i video era acceso. Mi sembra strano che serva un adattatore per il LED, però alle mi dice così. Dimmi esattamente che cosa dobbiamo fare.

## **GPT ragiona** 21:12

> **Ricerca in support.nzxt.com**

## **GPT ragiona** 21:12

> Elaborato per un paio di secondi

## **GPT** 21:12 (gpt-5-6-mini)

🧑‍🏫 Ora ho capito perfettamente cosa state guardando. E **il tuo dubbio è fondato**: il fatto che il dissipatore fosse acceso quando te l’ha mostrato non significa che quel cavo NZXT a 4 pin fosse collegato direttamente alla tua MSI.

La cosa importante è questa:

### ⚠️ NON collegare il 4-pin NZXT alla presa MSI `5V G R B`

Quel `5V G R B` che vedete sulla MSI è un **header RGB standard a 4 pin**, mentre il connettore NZXT a 4 pin è **proprietario**. NZXT conferma che il suo 4-pin RGB è basato su 5 V ARGB ma possiede un **pin aggiuntivo di sincronizzazione**. citeturn0search1

Quindi:

**NZXT 4-pin → ❌ MSI `5V G R B` direttamente**

Non fatelo "provando le posizioni": NZXT avverte che collegare connessioni RGB al tipo di header sbagliato può danneggiare ventola/scheda madre. citeturn0search1turn0search4

### 🔌 Cosa vi serve

Se il dissipatore ha **solo quel connettore NZXT RGB proprietario a 4 pin**, avete sostanzialmente due possibilità:

**1. Adattatore NZXT RGB 4-pin → 5V ARGB 3-pin**  
→ è probabilmente quello che vi sta dicendo il tuo amico.  
→ dall'adattatore esce il classico **3-pin 5V ARGB**.  
→ quello va nell'header **5V ARGB/JRAINBOW** della MSI, se la tua X470 ne possiede uno.

**2. Controller RGB NZXT compatibile**  
→ il 4-pin NZXT entra nel controller.  
→ il controller viene alimentato e gestito secondo il modello. NZXT indica proprio i suoi controller come destinazione del connettore proprietario a 4 pin. citeturn0search2turn0search11

### 🧐 E perché allora nel video del venditore era illuminato?

Perché **potrebbe averlo collegato a un controller NZXT oppure tramite l'adattatore**. Non è affatto strano.

Anzi, NZXT documenta esplicitamente che alcuni dei suoi dissipatori, come il Kraken 120, possono usare **il 4-pin NZXT direttamente con un controller**, oppure **l'adattatore incluso verso 3-pin 5V ARGB** per collegarsi alla scheda madre. citeturn0search9

---

**Però c'è una cosa che voglio verificare prima di dirvi "comprate questo adattatore".**

📸 Mandami **una foto del dissipatore NZXT e soprattutto del cavo RGB a 4 pin**, con le scritte visibili.

Se mi dici anche **il modello esatto del dissipatore** (es. Kraken 120, T120 RGB, Kraken X, ecc.), posso dirti **esattamente quale cavo/adattatore serve e dove va inserito sulla tua MSI X470**.

> fonti web (24): [How do I control 5V ARGB and 12V RGB devices on my NZXT moth](https://support.nzxt.com/hc/en-us/articles/11120893363099-How-do-I-control-5V-ARGB-and-12V-RGB-devices-on-my-NZXT-motherboard?utm_source=chatgpt.com) · [Domande frequenti sui dissipatori ad aria per CPU serie T120](https://support.nzxt.com/hc/it/articles/17369660453019-Domande-frequenti-sui-dissipatori-ad-aria-per-CPU-serie-T120?utm_source=chatgpt.com) · [Come posso controllare la ventola RGB inclusa con l'H5 Flow ](https://support.nzxt.com/hc/it/articles/40425207645595-Come-posso-controllare-la-ventola-RGB-inclusa-con-l-H5-Flow-RGB?utm_source=chatgpt.com) · [NZXT RGB e Fan Controller FAQ – NZXT Support Center](https://support.nzxt.com/hc/it/articles/1260801557709-NZXT-RGB-e-Fan-Controller-FAQ?utm_source=chatgpt.com) · [La mia scheda madre non supporta 5V ARGB, posso usare invece](https://support.nzxt.com/hc/it/articles/41094970481435-La-mia-scheda-madre-non-supporta-5V-ARGB-posso-usare-invece-un-connettore-12V-RGB?utm_source=chatgpt.com) · [Installazione del Kraken Core - Collegamento del Radiatore e](https://support.nzxt.com/hc/it/articles/41139338590235-Installazione-del-Kraken-Core-Collegamento-del-Radiatore-e-della-Ventola?utm_source=chatgpt.com) · [How to Connect NZXT RGB Fans – NZXT Support Center](https://support.nzxt.com/hc/en-us/articles/45096323024155-How-to-Connect-NZXT-RGB-Fans?utm_source=chatgpt.com) · [NZXT RGB & Fan Controller FAQ – NZXT Support Center](https://support.nzxt.com/hc/en-us/articles/1260801557709-NZXT-RGB-Fan-Controller-FAQ?utm_source=chatgpt.com) · ...

## **Edoardo** 21:14

Il connettore ha NZX a quattro pin, non cinque, quindi è impossibile.

## **GPT** 21:14 (gpt-5-6-mini)

🧑‍🏫 Sì: **4 pin NZXT è corretto**. Il punto è che **4 pin NZXT ≠ 4 pin MSI RGB**: il numero di pin da solo non basta.

Se sulla MSI vedete scritto **`5V G R B`**, attenzione: quella sigla indica normalmente un **header RGB a 5 V con 4 contatti**, mentre bisogna verificare **il modello preciso della X470** e soprattutto il pinout del dispositivo NZXT.

👉 **Non collegatelo ancora.** Se mi mandi una foto nitida del connettore NZXT, dove si vedono **tutti e 4 i pin e le eventuali scritte**, posso confrontarlo con l'header della MSI e dirti esattamente **se va collegato, in quale orientamento, oppure quale adattatore serve**.

## **Edoardo** 21:16

Non stai capendo nulla però non sappiamo dove collegarlo e non si accende

## **GPT** 21:16 (gpt-5-6-mini)

🧑‍🏫 Ok, fermiamoci un attimo: **il problema è che non sappiamo ancora quale cavo NZXT avete e quale modello di dissipatore è**. Non voglio farti rischiare di collegare un RGB proprietario a un header sbagliato.

Facciamo così, in 30 secondi:

1. 📸 **Foto del connettore NZXT a 4 pin** — presa da vicino, con eventuali scritte visibili.
2. 📸 **Foto della scheda madre MSI** nella zona dove ci sono `5V G R B` e gli altri connettori.
3. Se possibile, dimmi **il modello esatto del dissipatore NZXT** (es. Kraken, T120, ecc.).

Con queste informazioni ti indico **fisicamente quale connettore usare e l'orientamento**, e soprattutto se **quel cavo serve davvero per accendere il LED**.

⚠️ Per ora **non infilate il 4-pin NZXT nel `5V G R B`** e non provate combinazioni di pin.

## **Edoardo** 21:17

Nzxt il radiatore non si accende

## **GPT** 21:17 (gpt-5-6-mini)

🧑‍🏫 Capito: **il problema è che il radiatore/dissipatore NZXT funziona, ma l’illuminazione LED non si accende**. Quindi dobbiamo distinguere **alimentazione del dissipatore** e **alimentazione RGB**.

Se è il tuo **NZXT con cavo RGB proprietario a 4 pin**, quel cavo **non va automaticamente nel `5V G R B` della MSI**. Il `5V G R B` è un header specifico e il pinout deve combaciare.

Per dirti **esattamente dove collegarlo**, mi serve solo una cosa:

📸 **fotografami il connettore NZXT a 4 pin e la zona della MSI dove c'è scritto `5V G R B`**.

Appena vedo le due prese, ti dico: **“questo cavo → questo connettore → questo verso”**. Non facciamo tentativi.

## **Edoardo** 21:18

Non posso fare foto

## **GPT** 21:18 (gpt-5-6-mini)

🧑‍🏫 Va bene, facciamolo senza foto. Però mi serve **il modello esatto del dissipatore NZXT**: è scritto sull'etichetta della pompa/radiatore o sulla confezione, ad esempio **Kraken 120, Kraken X53/X63, Kraken 240, T120 RGB**, ecc.

Nel frattempo **non collegare il 4-pin NZXT al `5V G R B` della MSI**.

Se mi scrivi **il modello NZXT** e, se riesci, **cosa c'è scritto accanto ai 4 pin del cavo** (anche una cosa tipo `+5V`, `D`, `GND`), ti dico precisamente dove va e cosa serve per far accendere il LED.

## **Edoardo** 21:18

Kraken 120

## **GPT ragiona** 21:18

> **Ricerca in 3 siti web**

## **GPT ragiona** 21:18

> Elaborato per un paio di secondi

## **GPT** 21:18 (gpt-5-6-mini)

🧑‍🏫 **Perfetto: Kraken 120. Adesso abbiamo la risposta precisa.** Ho controllato direttamente le istruzioni NZXT.

Il tuo amico **ha ragione sul fatto che serve un adattatore**, ma non perché il Kraken abbia “5 pin”: **il connettore NZXT è proprio a 4 pin**.

### 🔌 Nel vostro caso dovete fare così

Il **Kraken 120** ha due possibilità per l'RGB:

**Opzione A — avete un controller NZXT**
- Il cavo **NZXT RGB 4-pin** del Kraken → direttamente nel controller NZXT.
- Il LED si accende e può essere gestito da CAM. citeturn0search1

**Opzione B — lo collegate direttamente alla MSI**
- **Cavo NZXT RGB 4-pin del Kraken**
  ↓
- **Adattatore NZXT 4-pin → ARGB 3-pin 5 V**
  ↓
- **Header ARGB 3-pin 5 V della MSI**, normalmente indicato come **JRAINBOW**.

NZXT conferma che **l'adattatore 4-pin NZXT → 3-pin 5V ARGB è incluso nella confezione del Kraken 120**. citeturn0search1turn0search2

### 🚨 Quindi il vostro `5V G R B`?

**NON collegatelo lì.**

Se quello che vedete sulla MSI è veramente un connettore **`5V G R B` a 4 pin**, non è il collegamento che state cercando per il Kraken.

Il Kraken vuole:

**NZXT 4-pin → ADATTATORE → MSI 3-pin 5V ARGB**

e il 3-pin deve avere il **5V** allineato con il **5V/freccia dell'adattatore**. NZXT specifica espressamente di allineare la freccia al pin 5V. citeturn0search1

⚠️ **Non provate a inserire il Kraken nel 4-pin `5V G R B` a tentativi.** NZXT avverte di non collegare RGB ai connettori con tensione/tipo sbagliato perché si possono danneggiare scheda madre o Kraken. citeturn0search1

### La cosa importante adesso

Se avete comprato/ricevuto il **Kraken 120 usato**, è molto possibile che **l'adattatore sia stato perso**. NZXT lo elenca tra gli accessori originali. citeturn0search2

Quindi **non vi serve necessariamente un controller NZXT**: vi basta procurare **l'adattatore specifico NZXT RGB 4-pin → 5V ARGB 3-pin**.

Se mi dici **il modello esatto della tua MSI X470** (es. *X470 Gaming Plus, X470 Gaming Pro, X470 Gaming M7 AC...*), ti dico anche **dove si trova fisicamente il JRAINBOW sulla tua scheda madre**.

> fonti web (20): [Connecting RGB power for the Kraken 120 – NZXT Support Cente](https://support.nzxt.com/hc/en-us/articles/4769269258907-Connecting-RGB-power-for-the-Kraken-120?utm_source=chatgpt.com) · [Kraken 120 | Dissipatore ad aria AIO del processore | NZXT](https://nzxt.com/it-intl/products/kraken-120?utm_source=chatgpt.com) · [How do I control 5V ARGB and 12V RGB devices on my NZXT moth](https://support.nzxt.com/hc/en-us/articles/11120893363099-How-do-I-control-5V-ARGB-and-12V-RGB-devices-on-my-NZXT-motherboard?utm_source=chatgpt.com) · [5V ARGB vs 12V RGB: Differences and Header Guide | NZXT](https://nzxt.com/blogs/news/5v-argb-vs-12v-rgb?utm_source=chatgpt.com) · [Why does my Kraken 120 not appear in the NZXT CAM software? ](https://support.nzxt.com/hc/en-us/articles/39472627697947-Why-does-my-Kraken-120-not-appear-in-the-NZXT-CAM-software?utm_source=chatgpt.com) · [NZXT CAM è necessario per il Kraken 120? – NZXT Support Cent](https://support.nzxt.com/hc/it/articles/39473325420827-NZXT-CAM-%C3%A8-necessario-per-il-Kraken-120?utm_source=chatgpt.com) · [Is NZXT CAM required for the Kraken 120? – NZXT Support Cent](https://support.nzxt.com/hc/en-us/articles/39473325420827-Is-NZXT-CAM-required-for-the-Kraken-120?utm_source=chatgpt.com) · [Perché il mio Kraken 120 non appare nel software NZXT CAM? –](https://support.nzxt.com/hc/it/articles/39472627697947-Perch%C3%A9-il-mio-Kraken-120-non-appare-nel-software-NZXT-CAM?utm_source=chatgpt.com) · ...
