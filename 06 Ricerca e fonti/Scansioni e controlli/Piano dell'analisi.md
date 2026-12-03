# Piano: analisi scientifica del materiale WhyConsciousness

> Per chi esegue: superpowers:executing-plans, un compito alla volta, caselle `- [ ]`.

**Obiettivo:** trasformare circa 30.000 file (repo + MATERIALE/RECUPERO-28-11) in un corpus ordinato e consultabile, con lo stesso metodo delle grandi ricerche.

**Architettura:** prima un catalogo unico di tutti i file, poi strati costruiti sopra: cronologia, codifica dei temi, registro delle tesi con le prove, confronto con la letteratura, esperimenti preregistrati. Ogni strato cita i file del catalogo per ID, così ogni frase si può ricontrollare alla fonte.

**Strumenti:** Python 3 (`python -I`, `nice -n 10`), CSV e Markdown, PyMuPDF per i PDF. Agenti Haiku solo per la codifica (Compito 4), a gruppi piccoli.

**Ispirazione, cosa prendiamo da chi:**
- PRISMA 2020 (revisioni sistematiche): diagramma di flusso con quanti file entrano, quanti escono e perché.
- Principi FAIR (Wilkinson 2016): ogni file ha un ID stabile, metadati e provenienza.
- Analisi tematica riflessiva (Braun e Clarke 2006, 2019): codici, poi temi, poi revisione, con un codebook scritto.
- Grounded theory (Glaser e Strauss): i concetti nascono dai dati, non da una lista decisa prima.
- Neurofenomenologia (Varela 1996) e microfenomenologia (Petitmengin): l'esperienza in prima persona trattata come dato, con il suo metodo.
- Butlin, Long e altri 2023, "Consciousness in Artificial Intelligence": tabella di indicatori presi dalle teorie (GWT, IIT, ordine superiore, schema attentivo).
- Collaborazione avversariale Cogitate (Nature 2025, IIT contro GWT): previsioni scritte prima, che possono essere smentite.
- Preregistrazione stile OSF: ipotesi, metodo e criterio di smentita scritti prima dell'esperimento.

## Vincoli globali
- Gli originali non si toccano. Si legge, si copia e si scrive solo dentro E:\Dev\WhyConsciousness.
- MATERIALE/ resta privato (.gitignore). Tutto quello che nasce dall'analisi va in `09 ANALISI/`, che resta privato finché lui non dà l'ok. Niente commit pubblici senza il suo via.
- Dati di terzi (Dama, famiglia, amici, Goya, clienti): nel livello pubblico si tolgono. Nell'analisi privata si tengono, ma con l'etichetta `terzi`.
- Mai saturare RAM o CPU: un processo pesante alla volta, `nice -n 10`.
- Ogni affermazione nell'analisi porta almeno un ID del catalogo come fonte. Se non ha una fonte, non si scrive.

## Punti delicati da controllare
1. Lo stesso testo in tre formati (json, md, txt): conta una volta sola come fonte e gli altri sono copie collegate.
2. Date sbagliate: la data di modifica del file non è la data del pensiero. Si usa prima la data scritta nel nome o nel testo, poi quella del file, e si segna da dove viene.
3. Rumore tecnico (cargo, pnpm, Steam, Waves, estensioni): resta nel catalogo con livello `rumore`, mai nell'analisi.
4. Voci diverse: lui, Claude, ChatGPT, Gemini, Area. Ogni frase citata dice chi parla. Una tesi sua non va confusa con una frase di un'AI.
5. Intuizione e prova: il registro distingue sempre "lo sento", "lo dice una fonte" e "si può misurare".

---

### Compito 1: Catalogo unico
**File:** crea `09 ANALISI/catalogo.csv`, `09 ANALISI/FLUSSO-PRISMA.md` e lo script `09 ANALISI/strumenti/catalogo.py`.
**Produce:** colonne `id,percorso,origine,formato,parole,data,fonte_data,voce,livello,copia_di,terzi`.
- `livello` può essere: paper, intuizione, diario, conversazione, sessione-agente, dossier, fonte-esterna, registro, rumore.
- `copia_di` contiene l'id del file con le stesse impronte, se la sovrapposizione è almeno del 90%.
- [ ] Scrivere lo script, che riusa le impronte di simile.py.
- [ ] Eseguirlo. Controllo: il numero di righe è uguale al numero di file nella repo, senza .git, più quelli di RECUPERO.
- [ ] Scrivere FLUSSO-PRISMA.md con i numeri: trovati, doppi, rumore, inclusi.

### Compito 2: Cronologia
**File:** crea `09 ANALISI/CRONOLOGIA.md`, ordinata per mese, con una riga per evento o idea e l'id della fonte.
- [ ] Per ogni file incluso: data, titolo e prima frase significativa.
- [ ] Mettere in evidenza le svolte: prima apparizione di riflesso, BioMeccanica, Area, campo e Faggin.
- [ ] Controllo: ogni riga ha un id che esiste nel catalogo.

### Compito 3: Codebook
**File:** crea `09 ANALISI/CODEBOOK.md`.
- [ ] Leggere a mano un campione di 40 file, divisi per livello e per periodo, e far nascere i codici da lì (grounded theory).
- [ ] Per ogni codice scrivere: nome, definizione, quando si usa, quando non si usa, un esempio con id.

### Compito 4: Codifica
**File:** crea `09 ANALISI/codifica.csv` con le colonne `id,passo,codice,voce,citazione_breve`.
- [ ] Agenti Haiku, al massimo 5 insieme, ciascuno su un lotto, con il codebook.
- [ ] Ricontrollo: 10% del lotto ricodificato da un secondo agente. Se l'accordo è sotto il 70%, si rivede il codebook (Braun e Clarke: revisione dei temi).

### Compito 5: Registro delle tesi
**File:** crea `09 ANALISI/TESI.md`.
- [ ] Una scheda per ogni tesi: enunciato con le sue parole, prima data, prove (id), stato (intuizione, sostenuta da fonti, misurabile), come si potrebbe smentire, teorie vicine e lontane.
- [ ] Controllo: nessuna scheda è senza prove e senza criterio di smentita.

### Compito 6: Confronto con la letteratura
**File:** crea `09 ANALISI/LETTERATURA.md` e riusa `06 FONTI ESTERNE` e `08 DOSSIER RICERCA`.
- [ ] Tabella: le tesi sulle righe; Faggin (QIP), IIT, GWT, ordine superiore, Penrose-Hameroff, McFadden e gli indicatori di Butlin 2023 sulle colonne. In ogni casella: accordo, contrasto o silenzio, con la citazione.
- [ ] Fonti vere soltanto: paper con DOI o link, controllati.

### Compito 7: Glossario ed esperimenti
**File:** crea `09 ANALISI/GLOSSARIO.md` e `09 ANALISI/ESPERIMENTI.md`.
- [ ] Glossario: ogni termine suo (riflesso, BioMeccanica, Area, campo...) con la definizione presa dalle sue parole, la prima data e gli id.
- [ ] Esperimenti in formato preregistrato: ipotesi, metodo, misura, risultato che la smentirebbe.

### Compito 8: Indice e guida
**File:** crea `09 ANALISI/INDICE.md` e aggiorna `00 GUIDA`.
- [ ] Una pagina per entrare nel materiale: da dove partire, i percorsi per tema, i numeri del flusso.
- [ ] PDF leggibile da telefono con il quadro d'insieme (taste-skill + impeccable).
- [ ] Controllo finale: link e id tutti validi (script). Aggiornare STATO.md.
