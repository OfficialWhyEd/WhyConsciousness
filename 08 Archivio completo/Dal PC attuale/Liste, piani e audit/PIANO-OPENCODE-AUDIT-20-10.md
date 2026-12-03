# Audit di OpenCode, 12-19 ottobre. Piano

> Per chi esegue: usare superpowers:executing-plans. I passi hanno le caselle `- [ ]`.

**Obiettivo:** salvare al sicuro tutto quello che è stato fatto in OpenCode e dare a ogni sessione un verdetto vero (finita, interrotta, fallita), provato sul campo e non sulle parole del modello.

**Come:** prima si mette in salvo tutto (copia del database ed esportazione sessione per sessione). Poi uno sciame di Haiku legge e riassume. Poi io verifico a mano che i file e i programmi esistano e funzionino. Alla fine un indice unico, la memoria aggiornata e la lista E:\Lavori.

**Strumenti:** Python con sqlite in sola lettura, PowerShell, Haiku in parallelo, `segna.js`.

**Fonte:** `C:/Users/[utente]\.local\share\opencode\opencode.db` (3,3 GB). Dal 12/10: 103 sessioni, 21 principali e 82 figlie. Il testo vero è circa 157 MB. Il resto del database è più vecchio.

## Regole fisse

- Il database si apre sempre con `mode=ro`. Mai scrivere, mai avviare OpenCode durante la copia.
- Python sempre con `PYTHONIOENCODING=utf-8` (è già crollato una volta su una freccia).
- RAM: ora 22 GB liberi. Se scendono sotto 3 GB mi fermo.
- Mai toccare `auth.json`. Le chiavi stanno in `E:\Chiavi`.
- Niente invii: le mail e i moduli restano bozze. Niente Codex in parallelo.
- Un verdetto "finito" vale solo con una prova che ho visto io.

## Dove finisce tutto

`E:\Cervello\OPENCODE\`
- `00-COPIA-DB\` copia del database
- `sessioni\NN-data-titolo\` trascrizione, file toccati, figlie
- `dossier\NN-titolo.md` riassunto di Haiku
- `verifiche\` prove sul campo
- `INDICE-MAESTRO.md` una tabella, una riga per sessione, con il verdetto

## Cose da controllare per non sbagliare

1. Database in modalità WAL: se l'app OpenCode si apre durante la copia, la copia è sporca. Uso l'API `backup` di sqlite e controllo che nessun processo `opencode` giri.
2. La sessione YouTube pesa 93 MB (schermate in base64). L'esportazione deve togliere i blob, sennò l'Haiku si riempie e sbaglia.
3. Il modello scrive "Fatto" anche quando non lo è. Il verdetto viene dalla verifica sul campo, mai dall'ultima frase.
4. Le trascrizioni contengono password e chiavi (es. la password iPad, la sessione con errore 429). Le tolgo con un filtro prima di dare il testo agli Haiku e non le metto mai su GitHub o in mail.
5. Le sessioni figlie (82) senza la madre non si capiscono. Ogni figlia resta dentro la cartella della madre.
6. Una sessione ha scritto dentro la memoria di Claude (`whyobliter-whylocallm.md`, `MEMORY.md`, 15/10). Va controllato che sia scritta giusta.

---

### Fase 0: Mettere in salvo

- [ ] **0.1** Controllare che non giri OpenCode: `Get-Process opencode`. Atteso: nessun processo.
- [ ] **0.2** Creare le cartelle in `E:\Cervello\OPENCODE\`. Atteso: E ha 107 GB liberi, la copia ne usa 4.
- [ ] **0.3** Copiare il database con l'API backup di sqlite in `00-COPIA-DB\opencode.db`. Poi copiare `tool-output` (117 MB), `opencode.jsonc` e le `skills`. Atteso: stesso numero di righe nelle tabelle `session`, `message`, `part` tra originale e copia.
- [ ] **0.4** Scrivere `E:\Cervello\3 STRUMENTI\esporta-opencode.py` con firma `esporta(db, da_data, cartella_out)`. Per ogni sessione principale scrive `trascrizione.md` (ruolo, ora, testo; le chiamate agli strumenti in una riga ciascuna; output oltre 2 KB tagliati con rimando), `file-toccati.txt` e la cartella `figlie\`. Toglie i blob base64 e i segreti. Il ragionamento interno del modello va in un file a parte.
- [ ] **0.5** Eseguire sulle 21 sessioni. Atteso: 21 cartelle, nessun errore di codifica, il totale dei messaggi esportati uguale a quello del database. Misurare la dimensione del testo per decidere i pezzi degli Haiku.

### Fase 1: Dossier di ogni sessione (sciame di Haiku)

Taglio: massimo circa 150 KB per Haiku. Le 4 sessioni enormi si dividono a pezzi in ordine di tempo: Distillazione (3645 parti, 17 figlie), Coscienza (2384 parti, 41 figlie), WhyCode (1903 parti, 9 figlie), Analisi Claude (1002 parti, 15 figlie). Le altre 17 sono una sessione per Haiku. Si va a ondate da 25.

- [ ] **1.1** Scrivere il modello del dossier: *cosa voleva Whyed (sue parole) · cosa è stato fatto in ordine · file creati con percorso · cosa il modello dice di aver finito · dove e perché si è fermata · reazioni di Whyed (voti, critiche) · promesse non mantenute · cose nominate da segnare in lista*.
- [ ] **1.2** Lanciare le ondate. Ogni Haiku scrive solo il suo file in `dossier\`. Non scrive altrove.
- [ ] **1.3** Un Haiku unisce i pezzi delle 4 sessioni grandi in un solo dossier ciascuna.
- [ ] **1.4** Controllo a campione: aprire 5 dossier e confrontarli con la trascrizione. Se mancano file o frasi di Whyed, rifare quel dossier.

### Fase 2: Verifica sul campo (la faccio io)

Per ogni file che un dossier dichiara come prodotto: esiste, quanto pesa, quando è stato modificato. Poi:

- [ ] **2.1 WhyCode:** `E:\Dev\WhyCode` build e test. Atteso: lo dico io, passa o no, con l'elenco dei test che falliscono. Il difetto noto è il crash di `process.exit` con WASM.
- [ ] **2.2 Distillazione / WhyDistill:** esiste il test set congelato? Dove? Quanti compiti? La Fase 0 è partita davvero (log, file, data)?
- [ ] **2.3 Mac 50 GB:** peso di `E:\Cervello\1 DAL MAC` e `repo` contro quello che doveva arrivare. Elenco di cosa manca (WhyMail, musica, programmi). Serve il firewall del Mac spento da te.
- [ ] **2.4 iPad:** il server sulla porta 4096 ora è spento. Verificare che `E:\Lavori\OPENCODE IPAD.cmd` lo accenda e che le sessioni si vedano da `192.168.1.8`.
- [ ] **2.5 Piccoli lavori:** backup `.reg` di Opera esiste; C ha ancora 13 GB; Isaac e backup sono davvero su E; finestra OSSERVA-LIMITE esiste.
- [ ] **2.6 Memoria di Claude:** rileggere le due righe/file scritti da OpenCode il 15/10 e correggere se sbagliati.
- [ ] **2.7** Scrivere ogni risultato in `verifiche\NN-titolo.md`: comando, output, esito.

### Fase 3: Verdetto di ogni sessione

Cinque stati, uno solo per sessione:
- **FINITA E PROVATA**
- **FINITA, NON PROVABILE** (per esempio una domanda con risposta)
- **INTERROTTA** (scrivo cosa manca e il primo passo per riprendere)
- **FALLITA** (scrivo perché)
- **RIFIUTATA** (libro coperto da copyright)

- [ ] **3.1** Compilare `INDICE-MAESTRO.md`: 21 righe con data, titolo, verdetto, prova, file principali, prossimo passo.
- [ ] **3.2** Aggiungere in fondo 10 righe "cose da decidere tuo" (per esempio: tenere o buttare la finestra Osservatore, comprare il libro, il modulo Codex Ambassadors).

### Fase 4: Salvare sul serio

- [ ] **4.1** Memoria di Claude: una nuova memoria `opencode-sessioni-12-19-10.md` (indice, verdetti, dove sono i dossier) più una riga in `MEMORY.md` e in `indice-archivio.md`. Collegata a `whyobliter-whylocallm`, `whyconsciousness-faggin-biomeccanica`, `agente-locale-why-hermes`.
- [ ] **4.2** Lista: ogni INTERROTTA diventa una voce con `segna.js nuovo ... dopo`. Niente nelle 3 voci di ORA senza che lo decida io con un criterio chiaro.
- [ ] **4.3** Copia di sicurezza dell'indice e dei dossier anche su Google Drive (solo se me lo dici tu, i testi hanno dati privati).
- [ ] **4.4** Mandarti l'indice come file leggibile con `SendUserFile`.

### Fase 5: Ripresa (solo dopo il tuo ok)

Ordine proposto, uno alla volta:
1. WhyCode (build e test, poi il comando `capisci`).
2. Mac: serve solo il tuo firewall spento, il resto lo faccio io.
3. Distillazione e test set congelato, con RAM sotto controllo.
4. Server iPad.
5. Il resto dalla lista.

**Tempo previsto:** circa un'ora e mezza di lavoro. Fase 0 e 1 sono automatiche. Servi tu solo per il firewall del Mac.
