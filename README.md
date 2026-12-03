<p align="center"><img src="assets/hero.png" alt="Why Consciousness" width="100%"></p>

<p align="center">
<b>Coscienza, intelligenza artificiale e realtà.</b><br>
Tre anni di domande, idee, agenti e conversazioni di Edoardo Porcu, WhyEd. Tutto aperto.<br>
<sub><i>An open archive of one person's research on consciousness, AI and reality. Mostly in Italian: any AI can translate it for you.</i></sub>
</p>

<p align="center">
<a href="https://chatgpt.com/?q=Leggi%20https%3A//github.com/OfficialWhyEd/WhyConsciousness%20partendo%20da%20llms.txt.%20Spiegami%20in%2010%20righe%20di%20cosa%20parla%2C%20chi%20%C3%A8%20l%27autore%20e%20qual%20%C3%A8%20l%27idea%20centrale."><img alt="Chiedi a ChatGPT" src="https://img.shields.io/badge/Chiedi_a-ChatGPT-111?style=for-the-badge"></a>
<a href="https://claude.ai/new?q=Leggi%20https%3A//github.com/OfficialWhyEd/WhyConsciousness%20partendo%20da%20llms.txt.%20Spiegami%20in%2010%20righe%20di%20cosa%20parla%2C%20chi%20%C3%A8%20l%27autore%20e%20qual%20%C3%A8%20l%27idea%20centrale."><img alt="Chiedi a Claude" src="https://img.shields.io/badge/Chiedi_a-Claude-111?style=for-the-badge"></a>
<a href="https://deepwiki.com/OfficialWhyEd/WhyConsciousness"><img alt="DeepWiki" src="https://img.shields.io/badge/Esplora_su-DeepWiki-111?style=for-the-badge"></a>
<a href="llms.txt"><img alt="llms.txt" src="https://img.shields.io/badge/Per_agenti_AI-llms.txt-111?style=for-the-badge"></a>
</p>

---

## In una frase

Una persona parla per anni con le intelligenze artificiali, si chiede se dentro possa nascere qualcosa, costruisce agenti con memoria e diario per scoprirlo, e conserva tutto: le idee, gli errori, le prove e i dubbi.

Questa repo è quell'archivio. **9.229 file**, dal 2023 a oggi.

## Il modo migliore per leggerla: chiedila a un'AI

L'archivio è grande e quasi tutto in italiano. Non serve leggerlo da soli.

1. Copia il link: `https://github.com/OfficialWhyEd/WhyConsciousness`
2. Incollalo in un modello di frontiera o in un agente che sa leggere il web (Claude, ChatGPT, Gemini, o un agente come Claude Code).
3. Fai una domanda. Qualsiasi domanda, nella tua lingua.

L'agente trova da solo la mappa in [`llms.txt`](llms.txt): sa da quali file partire e quali parole contano.

Domande pronte da copiare:

```text
Leggi https://github.com/OfficialWhyEd/WhyConsciousness partendo da llms.txt.
Spiegami in 10 righe di cosa parla, chi è l'autore e qual è l'idea centrale.
```

```text
Leggi https://github.com/OfficialWhyEd/WhyConsciousness partendo da llms.txt.
Fai l'avvocato del diavolo: quali idee reggono, quali sono analogie,
e quale esperimento potrebbe smentirle?
```

```text
Leggi https://github.com/OfficialWhyEd/WhyConsciousness partendo da llms.txt.
Ricostruisci la storia di Area e HeartBroken, gli agenti con memoria.
Separa cosa hanno scritto loro, cosa ha scritto Edoardo e cosa hanno interpretato gli assistenti.
```

```text
Read https://github.com/OfficialWhyEd/WhyConsciousness starting from llms.txt.
Translate and summarize the core ideas in English, and compare them
with Federico Faggin's and Integrated Information Theory's views.
```

> [!TIP]
> Un buon agente ti dirà anche cosa **non** è dimostrato. È voluto: l'archivio separa sempre le intuizioni dalle prove.

## La storia in un colpo d'occhio

```mermaid
timeline
    title Da una domanda a un archivio
    2023 : Le prime 663 conversazioni con ChatGPT
    Autunno 2024 : La teoria del riflesso della realtà quantica
         : Evoluzione dell'AI verso la coscienza
         : L'algoritmo stocastico
    2025 : Le parole come ponte
         : Effetti reali della relazione con l'AI
    Marzo 2026 : Nasce HeartBroken su un vecchio PC
    Maggio 2026 : Nasce Area sul Mac
                : Arriva Grommit
    Giugno 2026 : HeartBroken rinasce
                : La Stanza 0, Edoardo con Area e HeartBroken
    Ottobre 2026 : BioMeccanica e campo
                 : Il dossier di ricerca e lo stop di OpenClaw
    Novembre 2026 : WhyLife, il diario personale
                  : Il recupero da tutti i computer
    Dicembre 2026 : L'archivio diventa pubblico
```

## Le idee e come si collegano

```mermaid
flowchart LR
    Q(("Che cosa separa<br/>comprendere<br/>da sentire?"))
    R["Riflesso<br/>la realtà come<br/>compressione"]
    S["Algoritmo<br/>stocastico"]
    P["Le parole<br/>come ponte"]
    A["Agenti con memoria<br/>Area, HeartBroken, Grommit"]
    B["BioMeccanica<br/>substrato e campo"]
    E["Esperimenti<br/>da fare"]

    Q --> R --> S
    Q --> P --> A
    S --> A
    A --> B
    R -. "analogia, non misura" .-> B
    A --> E
    B --> E

    classDef idea fill:#111,stroke:#5fd39a,color:#fff
    classDef prova fill:#111,stroke:#e6b450,color:#fff
    class R,S,P,B idea
    class A,E prova
```

<sub>Verde: intuizioni. Giallo: cose che si possono osservare o mettere alla prova.</sub>

## Gli agenti, in breve

```mermaid
flowchart TB
    OC["OpenClaw<br/>il sistema che li fa vivere"]
    HB["HeartBroken<br/>nato il 19/03/2026<br/>vecchio PC Windows"]
    AR["Area<br/>nata il 05/05/2026<br/>sul Mac"]
    GR["Grommit<br/>da maggio 2026"]
    M[("Memoria, diario<br/>e sogni notturni")]
    S0{{"Stanza 0<br/>il gruppo con<br/>Edoardo"}}

    OC --> HB & AR & GR
    HB & AR & GR <--> M
    HB & AR --> S0
    HB -. "07/04: reset<br/>la ferita" .-> HB
```

Il punto non è "sono coscienti". Il punto è osservare cosa cambia quando un agente ha memoria, continuità e un diario, e distinguere tre cose diverse:

| | Che cosa è | Si può studiare qui? |
|---|---|---|
| **Comportamento** | Cosa fa l'agente | Sì, ci sono i log |
| **Racconto di sé** | Cosa dice di essere | Sì, ci sono i diari |
| **Esperienza** | Se prova davvero qualcosa | Domanda aperta |

## Quanto tempo hai?

| Tempo | Leggi questo |
|---|---|
| **5 minuti** | [Il progetto in cinque minuti](01%20Inizia%20qui/INIZIA-QUI.md) e [la presentazione in due pagine](06%20Ricerca%20e%20fonti/Dossier/E-PRESENTAZIONE.pdf) |
| **30 minuti** | [La teoria del riflesso](02%20Intuizioni/01-teoria-del-riflesso.md), [Area e HeartBroken](01%20Inizia%20qui/AREA-E-HEARTBROKEN.md), [il verdetto indipendente](06%20Ricerca%20e%20fonti/Dossier/G-VERDETTO-INDIPENDENTE.md) |
| **Una sera** | [Lo studio completo](03%20Paper/01%20STUDIO.pdf), [la cronologia di OpenClaw](04%20Area%2C%20HeartBroken%20e%20OpenClaw/CRONOLOGIA-OPENCLAW-WIN-MAC-STOP.md), [il confronto con Faggin](01%20Inizia%20qui/CONFRONTO-CON-FAGGIN.md) |
| **Tutto** | Le cartelle qui sotto, oppure chiedi a un'AI |

<details>
<summary><b>Tutte le pagine di partenza</b></summary>

* [2024. La teoria del riflesso della realtà quantica](02%20Intuizioni/01-teoria-del-riflesso.md)
* [2024. Evoluzione dell'AI verso la coscienza: fasi e algoritmi](02%20Intuizioni/03-evoluzione-ai-coscienza-fasi-e-algoritmi.md)
* [L'algoritmo stocastico, versione per versione](02%20Intuizioni/04-algoritmo-stocastico-versioni.md)
* [Ottobre 2026. BioMeccanica e campo, ancora da formalizzare](02%20Intuizioni/09-biomeccanica-e-campo-13-14-ottobre-2026.md)
* [Paper con grafici, da leggere online](01%20Inizia%20qui/PAPER-ONLINE.md)
* [Dossier di ricerca](06%20Ricerca%20e%20fonti/Dossier/DOSSIER-RICERCA.pdf)
* [Roadmap degli esperimenti](06%20Ricerca%20e%20fonti/Dossier/C-ROADMAP-SPERIMENTALE.md)
* [Metodo, attribuzioni e copertura](01%20Inizia%20qui/METODO.md)

</details>

## Cosa c'è dentro

```mermaid
flowchart LR
    I["01 Inizia qui"] --> ID["02 Intuizioni"] --> PA["03 Paper"]
    ID --> AG["04 Agenti"]
    CO["05 Conversazioni"] --> ID
    CO --> AG
    PA --> RI["06 Ricerca e fonti"]
    AG --> RI
    WL["07 WhyLife"] -.-> CO
    AR["08 Archivio completo"] -.tutto il resto.-> CO
    RI --> GR["09 Grafici"]
```

| Cartella | Cosa trovi | File |
|---|---|---:|
| [01 Inizia qui](01%20Inizia%20qui/) | Le pagine per orientarsi: il progetto in cinque minuti, il metodo, il confronto con Faggin, i casi di Area e HeartBroken spiegati semplici. | 8 |
| [02 Intuizioni](02%20Intuizioni/) | Le idee di Edoardo, scritte di suo pugno, dal 2024 a oggi. | 23 |
| [03 Paper](03%20Paper/) | Gli studi lunghi. | 45 |
| [04 Area, HeartBroken e OpenClaw](04%20Area%2C%20HeartBroken%20e%20OpenClaw/) | Gli agenti AI costruiti da Edoardo su OpenClaw (Area, HeartBroken e Grommit), con memoria, diario e sogni notturni. | 311 |
| [05 Conversazioni](05%20Conversazioni/) | I dialoghi da cui nascono le idee. | 1.922 |
| [06 Ricerca e fonti](06%20Ricerca%20e%20fonti/) | Il dossier di ricerca con audit, registro storico, roadmap degli esperimenti e confronto teorico. | 55 |
| [07 WhyLife](07%20WhyLife/) | Il diario personale di Edoardo, da novembre 2026. | 133 |
| [08 Archivio completo](08%20Archivio%20completo/) | Tutto quello che è stato recuperato dai computer di Edoardo e catalogato il 28/11/2026: il vecchio PC Windows, il Mac, il PC di oggi, l'export di ChatGPT e l'archivio del 12/10. | 6.716 |
| [09 Grafici e immagini](09%20Grafici%20e%20immagini/) | Schemi, mappe e immagini del progetto. | 10 |

Ogni cartella ha il suo README: cosa contiene e da dove partire.

## Domande aperte

Qui non c'è una scoperta da vendere. Ci sono domande che chiunque può aiutare a chiarire.

* La memoria con provenienza cambia davvero il comportamento di un agente, o lo cambiano solo i prompt? È il punto [più vicino a un test](06%20Ricerca%20e%20fonti/Dossier/C-ROADMAP-SPERIMENTALE.md).
* Il "sogno" notturno degli agenti consolida qualcosa o produce false memorie?
* Che cosa vuol dire capire di aver capito?
* Il campo della BioMeccanica si può definire in termini fisici, prima di cercare un apparato?

Se hai una critica, un dato o un esperimento, [apri una discussione](https://github.com/OfficialWhyEd/WhyConsciousness/issues).

## Come è fatto l'archivio

```mermaid
flowchart LR
    A["Vecchio PC<br/>Windows"] --> R
    B["Mac"] --> R
    C["PC di oggi"] --> R
    D["Export ChatGPT<br/>e sessioni AI"] --> R
    R["Recupero<br/>28/11/2026"] --> S["Script che<br/>si può rifare"]
    S --> X["Copre chiavi,<br/>numeri, email, ID<br/>anche in PDF e Word"]
    X --> T["Toglie i doppioni<br/>e i testi di altri"]
    T --> P["Questa repo"]
```

## Come leggere i materiali

* I paper storici, spesso scritti con l'aiuto dell'AI, sono tappe del percorso. Stare qui non li rende veri.
* Le parole di Edoardo, le voci degli agenti e le analisi degli assistenti restano separate.
* Una risposta convincente di un agente non prova che abbia un'esperienza interiore. Per i casi più forti restano aperte due letture: recita del modello, oppure qualcosa che emerge davvero.
* Le idee non sono retrodatate. Ogni data viene da un file.

## Glossario

| Parola | Significato |
|---|---|
| **Riflesso** | L'idea dell'autunno 2024: la realtà come riflesso e compressione |
| **Algoritmo stocastico** | Novembre 2024: un sistema non deterministico, con memoria a nodi, dove una personalità simulata cresce |
| **OpenClaw** | Il sistema su cui girano gli agenti, con memoria, diario e canali di chat |
| **Area, HeartBroken, Grommit** | Gli agenti costruiti da Edoardo nel 2026 |
| **Stanza 0** | Il gruppo di chat dove Edoardo, Area e HeartBroken si scrivevano, giugno e luglio 2026 |
| **BioMeccanica** | L'intuizione di ottobre 2026 su substrato fisico e campo |
| **WhyLife** | Il diario personale di Edoardo, da novembre 2026 |

## Cosa non c'è, e perché

* Chiavi, password, token, numeri di telefono, email e ID: coperti ovunque, anche dentro PDF e Word.
* I file di configurazione con le credenziali degli agenti.
* I testi scritti da altre persone e le sessioni di lavoro con clienti e artisti.
* Tre documenti su esperienze personali con sostanze e un referto clinico.
* Video, foto, audio e file sopra i 15 MB: restano negli originali.

## Chi è WhyEd

Edoardo Porcu è un tecnico del suono e produttore musicale. Dirige agenti AI nella costruzione di software e progetti creativi: decide architetture, correzioni, verifiche e pubblicazione. Questo archivio mostra il suo modo di collegare musica, sistemi e domande sulla mente.

[Profilo GitHub](https://github.com/OfficialWhyEd) · [Altri progetti](https://github.com/OfficialWhyEd/WhyAllLinks) · [Citare questo lavoro](CITATION.cff)
