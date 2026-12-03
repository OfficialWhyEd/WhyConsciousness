---
name: project-mac-batteria-morta
description: "Il MacBook Pro di Edo si spegne da solo per batteria in Permanent Battery Failure; CPU limitata al 50%, evitare carichi pesanti finché non la sostituisce"
metadata: 
  node_type: memory
  type: project
  originSessionId: 7677ee4b-770b-4e33-82ef-f565eb710218
  modified: 2026-07-25T13:17:19.348Z
---

Diagnosi del 2026-07-25 sul MacBook Pro di Edo (MacBookPro11,4, 15" 2015, i7 2.2GHz, 16GB, macOS 12.7.6 Monterey).

**Il Mac si spegne di colpo perché la batteria è elettricamente morta**, non solo vecchia:
- `Condition: Service Recommended`, `failure: "Permanent Battery Failure"`
- Guasti registrati: **Fuse Blown**, Discharge FET, Cell Imbalance, Open Thermistor, Permanent AFE Comms
- `CurrentCapacity: 0`, `Voltage: 2425 mV` (nominale ~11.000), celle a (1914, 351, 160) mV
- 693 cicli, capacità 4570 di 8755 mAh originali

**Meccanismo**: il Mac gira solo sull'alimentatore 85W. Senza la batteria a fare da cuscinetto per i picchi, quando la CPU spinge l'assorbimento supera l'erogazione → tensione crolla → l'SMC taglia tutto. Nei log: **13 spegnimenti con `SMC shutdown cause: -128`** tra il 18 e il 25 luglio 2026 (il codice `5` invece è lo spegnimento software normale).

**Conseguenza operativa importante**: `pmset -g therm` mostra `CPU_Speed_Limit = 50` in permanenza — macOS tiene la CPU **al 50%** perché l'alimentazione non è affidabile. Edo ha metà processore.

**Come lavorare finché non sostituisce la batteria** (A1618, ~90-130€ terzi / ~200€ Apple):
- NON lanciare agenti pesanti in parallelo: i picchi di CPU sono ciò che innesca lo spegnimento. Vedi [[feedback_haiku_loop_pattern]] — vale ancora di più qui.
- Preferire lavoro cloud/browser al locale pesante, come già per [[project_video_ai_generation]]
- Il Mac si spegne **quando lavora**, non quando è fermo: se una sessione è lunga, deployare spesso ([[feedback_deploy_entro_90]]) perché il lavoro non salvato può sparire da un momento all'altro

**Causa secondaria — il moltiplicatore**: ciclo vizioso spegnimento sporco → Spotlight reindicizza (fino al 460% di CPU) → picco di corrente → nuovo spegnimento. **Risolto il 2026-07-25**: Edo ha lanciato `sudo mdutil -a -i off && sudo mdutil -a -E` → indicizzazione disattivata (perde la ricerca file con Cmd+Space, riattivabile con `sudo mdutil -a -i on`).

**Terzo colpevole trovato**: il LaunchAgent `ai.openclaw.gateway` (installato il 12 giugno 2026) girava al **100% di CPU fisso** dall'avvio, sempre. Disattivato e archiviato — se Edo lavora su OpenClaw va riavviato a mano. Vedi [[project_openclaw whycremisi]].

**Andamento reale dei riavvii** (per rispondere a "è colpa di quello che sto facendo?"): maggio 41, giugno 30, luglio 66. Il picco di spegnimenti `-128` è stato il **21 luglio (5)**, non i giorni successivi. Il peggioramento è partito verso il 18-19 luglio ed è indipendente dal lavoro in corso.

**Chiarimento utile per Edo**: il modello (Sonnet/Opus/Haiku) NON consuma la CPU del Mac — l'inferenza è sui server Anthropic. A pesare sono i *tool*: scansioni di cartelle (`du` su 34GB), `log show` lunghi, build, `npm install`, agenti in parallelo. Quindi su questo Mac vanno limitati i comandi pesanti, non scelto un modello più piccolo.

**Edo ha deciso il 2026-07-25 di NON sostituire la batteria** ("ormai è vecchio"). Quindi la strategia è: ridurre i picchi + proteggere i dati, non riparare. Non riproporgli la sostituzione.

**Situazione backup (critica)**: nessun Time Machine configurato, nessun disco esterno, **iCloud Drive pieno** (127 byte liberi). Il codice è quasi tutto su GitHub, ma `📄 Personale` (206MB, dossier+CV+referti) e `SecondBrain` (42MB) esistevano solo sul Mac. Creato lo script **`backup-critico`** (in `~/bin`, già nel PATH) che rigenera uno zip dei due sul Desktop, da caricare a mano su Google Drive. Da rilanciare ogni tanto. Restano senza backup 24GB di 🎵 Audio e 📸 Foto (servirebbe un disco esterno).

**Fatto il 2026-07-25**: rimosso Screenpipe (non lo usava, crashava a ogni boot, era MCP in 3 config) → archiviato in `~/Documents/Archivio Disattivati/screenpipe-2026-07-25/`, 519MB, con backup delle config. Liberati 3GB di cache. Vedi [[project_screenpipe]] che è ora obsoleta.
