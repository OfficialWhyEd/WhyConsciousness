# Batteria Guasta Permanentemente

- Data: 25/07/2026 14:27
- ID: 6a64aba6-3534-83ed-9e9d-1121e6414bc3
- Messaggi: 4
- Modello predefinito: auto

## **Edoardo** 14:27

failure: "Permanent Battery Failure"
Fuse Blown · Discharge FET · Cell Imbalance ·
Charge Over-Temperature · Discharge Over-Temperature
CurrentCapacity = 0      (a zero, non "scarica": zero)
CellVoltage = 1914, 351, 160 mV   (dovrebbero stare ~3800 ciascuna)
Cicli: 693 · Condition: Service Recommended

## **GPT** 14:27 (gpt-5-5)

😟 Dai dati che hai riportato, la batteria è praticamente **guasta in modo permanente**.

Analizziamo i valori:

- **Permanent Battery Failure** → il circuito di gestione della batteria (BMS) ha registrato un guasto irreversibile.
- **Fuse Blown** → potrebbe significare che il fusibile interno della batteria è saltato. Se è realmente così, la batteria viene isolata elettricamente e non può funzionare normalmente.
- **Discharge FET** → possibile guasto ai MOSFET che controllano l'erogazione della corrente.
- **Cell Imbalance** → le celle sono estremamente sbilanciate.
- **Charge/Discharge Over-Temperature** → in passato sono stati registrati eventi di temperatura eccessiva.

Il dato più preoccupante è questo:

- **CurrentCapacity = 0**
  - Non significa "scarica".
  - Significa che il controller considera la capacità disponibile pari a **0 mAh**.

Le tensioni delle celle:

- Cella 1: **1914 mV**
- Cella 2: **351 mV**
- Cella 3: **160 mV**

Una batteria Li-ion dovrebbe avere ogni cella intorno a:

- 4200 mV = piena
- 3700–3900 mV = normale
- sotto 3000 mV = già in scarica profonda

Qui invece:

- una cella è a **1,9 V**
- due celle sono praticamente a **0 V**

Questo indica che almeno due celle sono quasi certamente morte.

Infine:

- **693 cicli** non sono pochi, ma da soli non giustificano uno stato così grave. Il problema principale sono le tensioni delle celle e il guasto permanente registrato dal BMS.

### Conclusione

La probabilità che questa batteria sia recuperabile è **estremamente bassa**.

Le cause più probabili sono:

1. celle completamente degradate;
2. fusibile interno aperto;
3. BMS che ha bloccato definitivamente la batteria;
4. possibile guasto elettronico della scheda della batteria.

**Non consiglierei di tentare una ricarica forzata** di celle a 351 mV o 160 mV: sono ben al di sotto della tensione di sicurezza e potrebbero essere instabili.

Se mi dici:
- il modello esatto del **MacBook** (ad esempio MacBook Pro 2015 13", Air M1, ecc.),
- e da quale software hai estratto questi dati (coconutBattery, System Information, Battery Health 2, ecc.),

posso dirti anche se il problema è quasi certamente nella batteria oppure se potrebbe esserci anche un guasto alla scheda logica.

## **Edoardo** 14:29

Perché questo spegne il Mac

Il tuo MacBook Pro 15” (Mid-2015, MacBookPro11,4) sta girando solo sull’alimentatore da 85W, senza buffer. Normalmente la batteria assorbe i picchi di corrente quando la CPU spinge. Ora quel buffer non c’è: appena l’assorbimento supera per un istante quello che l’85W eroga, la tensione crolla e l’SMC taglia tutto → spegnimento istantaneo.

Due conferme che quadrano:

	•	pmset -g therm → nessun allarme termico mai registrato. Escluso il surriscaldamento.
	•	CPU_Speed_Limit = 50 → la CPU è bloccata al 50% proprio adesso. È l’SMC che la limita perché non può garantire l’alimentazione. È anche il motivo per cui il Mac ti sembra lento.

E infatti si spegne quando lavori, non da fermo: ora hai load average 27 con bun al 98% e 4 processi claude attivi.

## **GPT** 14:29 (gpt-5-5)

😌 La spiegazione è coerente con i dati che hai raccolto.

Sul tuo **MacBook Pro 15" Mid 2015**, la batteria non serve solo quando sei scollegato dalla corrente: fa anche da **"condensatore" energetico**. In pratica:

- l'alimentatore MagSafe da **85 W** fornisce la potenza media;
- la batteria interviene per pochi millisecondi quando il sistema richiede più potenza di quella che l'alimentatore riesce a erogare istantaneamente.

Con una batteria sana:

```
Alimentatore (85 W) ──┐
                      ├── Mac
Batteria ─────────────┘ (copre i picchi)
```

Nel tuo caso:

- la batteria ha **CurrentCapacity = 0**;
- il BMS segnala **Permanent Battery Failure**;
- le celle sono a **1,914 V / 0,351 V / 0,160 V**, valori incompatibili con un normale funzionamento.

Di fatto è come se **la batteria non esistesse più**.

Quando esegui carichi pesanti (ad esempio più processi di Claude, `bun` al 98%, load average elevato), la richiesta di potenza può aumentare rapidamente. Se l'alimentatore da solo non riesce a coprire quel picco e la batteria non può intervenire, la tensione può scendere abbastanza da far intervenire l'SMC, che provoca uno **spegnimento immediato**.

Anche l'altro dato che citi è significativo:

- **CPU_Speed_Limit = 50** indica che l'SMC sta limitando la CPU al 50%. Questo è coerente con una modalità di protezione per evitare richieste di potenza troppo elevate. Da qui la sensazione che il Mac sia più lento.

Il fatto che:

- `pmset -g therm` non riporti eventi termici,

rende molto meno probabile che la causa sia il surriscaldamento.

### C'è una precisazione importante

Non è possibile affermare con certezza che **ogni** spegnimento sia dovuto esclusivamente al superamento degli 85 W. Quello che si può dire è che **l'insieme delle evidenze è fortemente compatibile** con un'alimentazione instabile causata dalla batteria guasta:

- batteria dichiarata guasta dal BMS;
- capacità pari a 0;
- celle completamente fuori specifica;
- limitazione della CPU da parte dell'SMC;
- spegnimenti sotto carico;
- assenza di indicazioni di problemi termici.

Questa combinazione rende la **batteria** la principale indiziata.

Se sostituisci la batteria con una funzionante, è molto probabile che:
- sparisca il limite del 50% sulla CPU (se era dovuto solo alla batteria);
- il Mac torni a gestire correttamente i picchi di assorbimento;
- gli spegnimenti sotto carico cessino, a meno che non sia presente anche un altro guasto hardware.
