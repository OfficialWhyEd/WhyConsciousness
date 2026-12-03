# Simulazioni open source reservoir

- Data: 12/07/2025 13:17
- ID: 6872444c-fddc-8010-9b93-a9583d3775e7
- Messaggi: 7
- Modello predefinito: auto
- Pensieri del modello: 3 (mostrati come 'GPT ragiona')
- Fonti web: 39

## **Edoardo** 13:17

Esiste qualche simulazione open source su Internet si questo argomento?  https://www.linkedin.com/posts/reservoir-solutions_wettability-reservoirengineering-petrophysics-activity-7349135334334509056-bFzY?utm_source=share&utm_medium=member_android&rcm=ACoAAE5SnEABhGlCyaibUZlGKeqYAywMEpRkdpQ

## **GPT ragiona** 13:17

> **Cercando simulazioni open source**
> L'utente chiede se esistono simulazioni open source su un argomento legato a wetting, ingegneria di reservoir e petrofisica. Mi sembra che vogliono trovare qualcos’altro online che possa essere utile per questi temi. Farò una ricerca per trovare simulazioni open source in questo campo, mi concentrerò sui risultati rilevanti. Dovrei cercare su piattaforme che offrono progetti di simulazione scientifica accessibili gratuitamente.

## **GPT ragiona** 13:17

> Ragionato per un paio di secondi

## **GPT** 13:17 (gpt-4o)

Ecco alcune delle simulazioni open-source disponibili per studiare fenomeni di **bagnabilità (wettability)**, **flussi in mezzi porosi** e **reservoir engineering/petrophysics**:

---

### 1. **Open Porous Media (OPM Flow)**
- È un simulatore completamente open‑source (GPL3+) per flussi in reservoir secondo il modello black‑oil, con supporto a CO₂, solventi, polimeri, miscele e simulazioni termiche citeturn0search0turn0search3turn0search4.
- Include anche moduli specifici per l’**upscaling** di permeabilità relativa e curve di capillarità: utile per studiare la bagnabilità su curve relative. citeturn0search4

---

### 2. **MATLAB Reservoir Simulation Toolbox (MRST)**
- Toolbox open‑source in MATLAB/GNU Octave, ideale per prototipazione rapida; include modelli black‑oil, composizionali, effetti termici, reattivi e moduli di upscaling citeturn0search0turn0search2.
- Presente una comunità attiva e la versione più recente (2025a, rilasciata 9 maggio 2025) citeturn0search2.

---

### 3. **DuMuX**
- Simulatore C++ (sfrutta DUNE) per flussi multifase e trasporto in mezzi porosi; modulare e usato anche nel settore oil&gas citeturn0search0turn0academia29.

---

### 4. **PorePy**
- Libreria Python/C++ orientata a simulazioni multifisiche in rocce fratturate (flusso, trasporto, deformazione). Ottima per studiare fenomeni su capillarità e bagnabilità citeturn0academia26turn0academia28.

---

### 5. **JutulDarcy.jl**
- Simulatore in Julia, ad alte prestazioni, per modelli black‑oil, composizionali e sistemi geotermici citeturn0search10.

---

### 6. **Open‑DARTS**
- Framework C++/Python focalizzato su **flow composizionale termico** e **geo‑meccanica**, utile anche per sequenze di interazioni bagnabilità‑geomeccanica nella transizione energetica citeturn0search17.

---

### 7. **PyReSim**
- Simulatore di reservoir in Python (multi‑fase), anche se ancora in fase embrionale (~40% completo) citeturn0search5.

---

### 🧭 Confronto rapido

| Strumento         | Linguaggio         | Modelli supportati                          | Aggiornato |
|------------------|--------------------|---------------------------------------------|------------|
| **OPM Flow**      | C++                | Black-oil, CO₂, polimeri, termico          | Sì, 2025 citeturn0search4 |
| **MRST**          | MATLAB / Octave     | Black-oil, composizionale, termico, upscaling | Versione 2025a citeturn0search2 |
| **DuMuX**         | C++ (DUNE)         | Flussi multifase, trasporto                 | Sì |
| **PorePy**        | Python/C++         | Flussi+deformazioni in fratture            | Sì |
| **JutulDarcy.jl** | Julia              | Black-oil, composizionale, geotermia       | Sì |
| **open‑DARTS**    | C++/Python         | Termico, composizionale, geo‑meccanica     | Sì |
| **PyReSim**       | Python             | Multi‑fase (in sviluppo)                   | In progresso |

---

### 💡 Suggerimenti
1. Se usi **MATLAB/Octave**, MRST offre il miglior compromesso tra facilità d’uso e ricchezza dei modelli.
2. Se preferisci strumenti in **linguaggi open** e performance, considera **OPM Flow**, **DuMuX** o **JutulDarcy**.
3. Per studi con **fratture e interazioni fisico‑geomeccaniche**, **PorePy** e **open‑DARTS** sono eccellenti.
4. **PyReSim** può essere interessante se vuoi contribuire a un progetto simile a MRST ma completamente Python–based.

---

### Prossimo passo?
Vuoi che ti guidi a installare o configurare uno di questi strumenti? Oppure ti interessa un esempio concreto (e.g. script MRST che studia bagnabilità)? 😊

> fonti web (20): [FoamScience/OpenRSR: Open Reservoir Simulation ... - GitHub](https://github.com/FoamScience/OpenRSR?utm_source=chatgpt.com) · [OPM Flow and experimental simulators, including ... - GitHub](https://github.com/OPM/opm-simulators?utm_source=chatgpt.com) · [mralbu/awesome-reservoir-engineering - GitHub](https://github.com/mralbu/awesome-reservoir-engineering?utm_source=chatgpt.com) · [One/Two-dimensional Reservoir Simulator - GitHub](https://github.com/mashadab/Reservoir-Simulator?utm_source=chatgpt.com) · [SINTEF-AppliedCompSci/MRST: Official GitHub repository for M](https://github.com/SINTEF-AppliedCompSci/MRST?utm_source=chatgpt.com) · [GEOPHIRES v2.0: a free and open-source geothermal ... - GitH](https://github.com/NREL/GEOPHIRES-v2?utm_source=chatgpt.com) · [OPM/ResInsight: 3D viewer and post processing of reservoir m](https://github.com/OPM/ResInsight?utm_source=chatgpt.com) · [OpenResSim - Reservoir Simulation Directory](https://openressim.com/?utm_source=chatgpt.com) · ...

## **Edoardo** 13:48

Che che sfruttino l’ai?

## **GPT ragiona** 13:48

> Ragionato per alcuni secondi

## **GPT** 13:48 (gpt-4o)

😎 Ecco una panoramica delle soluzioni **open source** che integrano l’**intelligenza artificiale (AI)** o **machine learning (ML)** nel contesto di simulazioni di reservoir, bagnabilità e ingegneria dei giacimenti:

---

### 🧠 1. Proxy Models con Deep Learning
- **“Cell-level deep learning as proxy model for reservoir simulation”**: un approccio pubblicato di recente (maggio 2025) che usa **reti neurali profonde** per accelerare simulazioni campo a cella, con precisione fino al 99,9% citeturn0search1.
- **Speeding up reservoir simulation**: utilizzo di modelli lineari in tempo reale per accelerare il solutore Newton‑Raphson, riducendo iterazioni del 30% e tempi del 20% citeturn0search16.

---

### 📊 2. Applicazioni ML per curve di permeabilità relativa
- **AI Coreflooding Simulator**: propone modelli ML (gradient boosting, random forest, deep neural network) per stimare curve di permeabilità relativa da sperimentazioni in core citeturn0search12.

---

### 🔧 3. Toolkit + ML (in prototipazione)
- **MRST + PyTorch**: repository GitHub fornisce dataset (Volve, PUNQS3) utilizzabili con PyTorch per sperimentare l’integrazione ML — es. generazione di tensori GPU per accelerare modelli MRST citeturn0search14turn0search9.
- **MathWorks / MRST**: esempi al MATLAB Energy Symposium illustrano applicazioni ML a modellazione di reservoir geotermici e oil&gas citeturn0search11.

---

### 🧪 4. Frameworks e librerie GitHub
- **FlowNet by Equinor**: repository Python/C++ per *data-driven reservoir predictions*.
- **DeepField (Skoltech)**: framework C++ per simulazione reservoir con ML.
- Numerosi Jupyter notebook su GitHub includono modelli ML applicati a caratterizzazione petrofisica (es. stime di permeabilità da NMR con k‑NN, regressione da well log) citeturn0search8.

---

### 🗺️ 5. Workshop e applicazioni industriali
- Workshop AAPG “Decision Based Integrated Reservoir Modeling” (Marzo 2025) include AI sensoriali avanzate, reti neurali fisico-informate, per modellazione integrata del reservoir (inclusi scenari per stoccaggio CO₂) citeturn0search13.

---

### ✅ Riepilogo
| Categoria                                | Esempi & Note                                                                 |
|------------------------------------------|--------------------------------------------------------------------------------|
| **Proxy Models con DL**                  | Studi recenti che accelerano la simulazione tramite DNN citeturn0search1turn0search16 |
| **Curve Kr/Pc con ML**                   | Toolkit AI per permeabilità relativa citeturn0search12                        |
| **Toolkit prototipali con ML**          | MRST + PyTorch per prototipi ML citeturn0search14turn0search9              |
| **Repo ML su GitHub**                    | FlowNet, DeepField, notebook ML citeturn0search8                             |
| **Eventi / Workshop**                    | Workshop AAPG su AI & model integrati citeturn0search13                       |

---

### 🚀 Prossimi passi
1. **Quale ambito ti interessa di più?** (es. proxy simulation, Kr/Pc estimation, integrazione con toolkit esistenti)
2. Vuoi link diretti o guide per installare/avviare uno di questi strumenti?
3. Preferisci esempi Python, Matlab o C++?

Fammi sapere e continuo in italiano con uno script o istruzioni! 😊

> fonti web (19): [Top 7 Open-Source Simulators in Petroleum Engineering - SPE ](https://jpt.spe.org/twa/top-7-open-source-simulators-in-petroleum-engineering-a-good-start-for-students-and-young-professionals?utm_source=chatgpt.com) · [Machine Learning in Reservoir Engineering: A Review - MDPI](https://www.mdpi.com/2227-9717/12/6/1219?utm_source=chatgpt.com) · [MRST - SINTEF](https://www.sintef.no/projectweb/mrst/?utm_source=chatgpt.com) · [[PDF] An Introduction to Reservoir Simulation Using MATLAB -](https://www.sintef.no/contentassets/[CHIAVE RIMOSSA]/mrst-book-2016.pdf?utm_source=chatgpt.com) · [Artificial Intelligence for Reservoir Modeling and Property ](https://www.sciencedirect.com/science/article/abs/pii/S1474706525001652?utm_source=chatgpt.com) · [An artificial intelligence method for improving upscaling in](https://www.sciencedirect.com/science/article/abs/pii/S092041052101679X?utm_source=chatgpt.com) · [f0nzie/volve_eclipse_reservoir: Volve dataset. Reservoir mod](https://github.com/f0nzie/volve_eclipse_reservoir?utm_source=chatgpt.com) · [reservoir simulation | Alfonso R Reyes - Oil Gains Analytics](https://blog.oilgainsanalytics.com/categories/reservoir-simulation/?utm_source=chatgpt.com) · ...
