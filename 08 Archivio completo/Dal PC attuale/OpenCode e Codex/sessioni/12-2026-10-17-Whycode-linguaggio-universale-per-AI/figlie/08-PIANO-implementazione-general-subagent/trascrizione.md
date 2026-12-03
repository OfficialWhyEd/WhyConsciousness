# PIANO implementazione (@general subagent)

Sessione `[CHIAVE RIMOSSA]` · 17/10 02:03:49 → 17/10 02:07:29 · cartella `E:/`


## UTENTE · 17/10 02:03:49

Sei un lead engineer senior. Lavori al progetto WhyCode di Whyed. Il tuo compito e' scrivere UN documento: il piano di implementazione completo, il piu' preciso e perfetto possibile.

PRIMA DI TUTTO: leggi E:\Dev\WhyCode\PROGETTO.md. Contiene la visione approvata, le parole esatte di Whyed, lo stato dell'arte (MLIR, tree-sitter, Kajal, UAST, InterVersTrans, SwiftTrans, SuperCoder, MLGO, Racket/Rhombus, MulTypo), l'architettura a 6 livelli e la roadmap a fasi F0-F5 con la prima prova a terra. Il tuo documento trasforma quella roadmap in un piano eseguibile.

CONTESTO: WhyCode gira in locale sul PC Windows di Whyed. L'ecosistema esistente e' tutto Node.js: WhyLocalLM (modello locale, decisore.mjs, config opencode), WhyObliter (.wo, laboratorio di misura con test), la lista lavori (E:\Lavori, node segna.js). Il PC ha 2 GB VRAM e RAM limitata. Disco: E ha 220 GB liberi. Regola di lavoro di Whyed: ogni cosa si prova prima di dire fatto, ogni cosa si puo' annullare.

FILOSOFIA: sistema personale, locale, privato. Autonomia, misura, registro, verifica vera. La conoscenza si accumula in locale.

IL DOCUMENTO DA SCRIVERE: E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md

Struttura obbligatoria (puoi aggiungere sotto-sezioni, non togliere sezioni):
1. Principi di ingegneria: test prima, reversibilita' (tutto annullabile), misura, locale, nessun cloud obbligatorio, verifiche vere prima di dire fatto.
2. Stack tecnico con decisione motivata: Node.js + TypeScript (raccomandato per coerenza con l'ecosistema: opencode, WhyObliter, WhyLocalLM sono Node; tree-sitter ha binding Node ufficiali; la lista lavori e' Node). Alternativa Python valutata e scartata con motivazione. Storage: file JSON/JSONL per KB e registro, eventuale SQLite solo se serve dopo. Gestione dipendenze, versioni, niente framework pesanti.
3. Struttura cartelle completa del repo E:\Dev\WhyCode (src, tests, docs, kb, tools, scripts, esempi) con la descrizione di ogni cartella e dei file principali previsti.
4. Elenco moduli con responsabilita' e API interna: kernel (parser, valutatore), comprensione (tree-sitter, inferenza grammatica, UAST, modello di comprensione, rumore), quantico (varianti, vincoli, collasso, registro), sintesi (generazione, stile ospite, interop), verifica (esecuzione, test, property-based), ottimizzazione (benchmark, regole, report), memoria (schede, indice, apprendimento), motore (cliente WhyLocalLM, prompt, GBNF). Per ogni modulo: input, output, dipendenze, primi test da scrivere.
5. Fasi F0-F5 (dal PROGETTO.md) espanse: per ogni fase obiettivo, deliverable concreti, criteri di accettazione verificabili (numeri), test obbligatori, cosa NON fare in quella fase.
6. Strategia di test: unit, integrazione, end-to-end, golden files, benchmark, esecuzione su Windows PowerShell. Script npm previsti.
7. Milestone prima prova a terra: passi numerati da zero al risultato finale ("mini linguaggio mai visto, descritto solo da esempi, capito e riscritto in Python che passa i test"). Passo per passo: cosa si costruisce, cosa si lancia, cosa si vede, criterio di successo di ogni passo. Includi anche la prova delle frasi umane scritte male.
8. Rischi globali e mitigazioni: PC corto di RAM, modello locale debole su alcuni compiti, tentazione di allargare troppo presto, dipendenza da internet, errori di misura. Per ogni rischio: probabilita', impatto, mitigazione, piano B.
9. Regime di lavoro multi-agente: come piu' subagenti lavorano in parallelo senza pestarsi i piedi (un modulo per agente, file di lock, convenzioni di nomi, un solo scrittore per file), come si revisionano i loro contributi.
10. Convenzioni di codice e file: nomi, formati, commit (quando Whyed lo chiedera'), niente emoji nei file, italiano nei commenti? (decidi e motiva: codice e documenti in italiano semplice per Whyed).
11. Definition of done per ogni fase e per il progetto intero.
12. Cosa resta aperto e in quale ordine si decidono le cose rimaste.

REGOLE DI SCRITTURA: italiano semplice, frasi corte. Niente trattini lunghi (em dash): usa i due punti o le parentesi. Niente emoji. Documento molto dettagliato (minimo 400 righe), con tabelle, comandi veri (PowerShell o npm), percorsi esatti. Perfetto significa: un altro agente puo' partire a implementare domani mattina seguendo solo questo documento, senza domande. Fino a 3 ricerche web solo per dettagli specifici.

VINCOLI: scrivi SOLO il file E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md con il tool write. Non creare ne' modificare nessun altro file.

OUTPUT FINALE: un summary di massimo 6 righe su cosa contiene il documento e cosa e' rimasto aperto.


## MODELLO · 17/10 02:03:49

- `read` E:\Dev\WhyCode\PROGETTO.md  [completed]
  > <path>E:\Dev\WhyCode\PROGETTO.md</path>
  > <type>file</type>
  > <content>
  > 1: # WhyCode — Progetto
  > 2: 
  > 3: Progettazione avviata il 17/10/2026.
  > 4: Le parole di Whyed sono la fonte. Lo stato dell'arte e' la base da cui partire.
  > 5: 
  > 6: ---
  > 7: 
  > 8: ## 1. Cos'e' WhyCode
  > 9: 
  > 10: Parole di Whyed, 14/10/2026:
  > 11: 
  > 12: > "un linguaggio di codice come gli altri con la particolarita' incredibilmente intelligente e assurda che puo' essere ogni linguaggio esistente e legarsi con ogni linguaggio o meno, una specie di codice quantico che lavora in reverse engineering al momento per trovare sempre la composizione giusta e continua di qualsiasi codice in maniera deterministica ma appunto quantistica, per renderlo estremamente flessibile che abbia il risultato di qualunque codice che esistera' e che gia' esiste con un sistema di comprensione momentanea ed adattamento che ogni volta e' sempre piu' resistente conoscendo ed adattando tutti i linguaggi (test possono essere ad esempio far comprendere ogni parola ogni frase leggibile male da ogni lingua ma comprensibile), questa e' la stessa filosofia di whycremisi che non serve che conosca tutti i plugin appena li vede e' cosi' intelligente da studiarlo al momento ed adattarsi"
  > 13: 
  > 14: Parole di Whyed, 17/10/2026:
  > 15: 
  > 16: > "una lingua che parla tutte le lingue esistenti e quelle che esisteranno, ha una knowledge base di base AI che lavora in modo tale da sostanzialmente non sapere ogni singolo linguaggio di programmazione esistente, gli basta studiare al momento il linguaggio e il modello e' cosi' intelligente e il codice di whycode e' cosi' sviluppato da studiarlo al momento e inventarne uno che si incastri... la risposta ha un'ottimizzazione di codice notevole"
  > 17: 
  > 18: In una riga:
  > 19: 
  > 20: **WhyCode non impara i linguaggi. Li studia al momento. Poi genera il codice giusto, che si incastra, verificato e ottimizzato.**
  > 21: 
  > 22: Filosofia madre (da WhyCremisi): non serve conoscere tutti i plugin in anticipo. Appena li vedi, li studi e ti adat
  > [... tagliati 15130 car.]

## MODELLO · 17/10 02:03:52

Ho letto il PROGETTO.md. Ora esploro velocemente il repo e l'ecosistema per usare dettagli veri (percorsi, convenzioni, formato registro).

- `glob` E:\Dev\WhyCode  [completed]
  > E:\Dev\WhyCode\PROGETTO.md
- `glob` E:\Dev  [completed]
  > E:\Dev\_skill_ip\SKILL.md
  > E:\Dev\_skill_ip\references\industry-templates.md
  > E:\Dev\_skill_ip\references\brand-presets.md
  > E:\Dev\_skill_ip\README.md
  > E:\Dev\_skill_ip\LICENSE
  > E:\Dev\_skill_ip\examples\prompts.md
  > E:\Dev\_skill_ip\assets\ip-logo-showcase.png
  > E:\Dev\_skill_ip\.gitignore
  > E:\Dev\_github\_mac\WhyTrack\WhyTrack.icns
  > E:\Dev\_github\_mac\WhyTrack\preload.js
  > E:\Dev\_github\_mac\WhyTrack\package.json
  > E:\Dev\_github\_mac\WhyTrack\package-lock.json
  > E:\Dev\_github\_mac\WhyTrack\main.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\triggerwave.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\tonekit.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\superg.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\scanline.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\retroman.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\recolor.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\loopflow.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\imagetrack.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\glassify.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\blursuite.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\babytrack.js
  > E:\Dev\_github\_mac\WhyTrack\js\tools\asciikit.js
  > E:\Dev\_github\_mac\WhyTrack\js\motntrack.js
  > E:\Dev\_github\_mac\WhyTrack\js\app.js
  > E:\Dev\_github\_mac\WhyTrack\index.html
  > E:\Dev\_github\_mac\WhyTrack\icon.svg
  > E:\Dev\_github\_mac\WhyTrack\css\styles.css
  > E:\Dev\_github\_mac\WhySpidey\README.md
  > E:\Dev\_github\_mac\WhySpidey\05_terminal\whyspidey.js
  > E:\Dev\_github\_mac\WhySpidey\04_pipeline_render\WhySpidey.tsx
  > E:\Dev\_github\_mac\WhySpidey\04_pipeline_render\Root.tsx
  > E:\Dev\_github\_mac\WhySpidey\03_ambienti\sfondo_web.html
  > E:\Dev\_github\_mac\WhySpidey\02_animazioni_gsap\reazioni.js
  > E:\Dev\_github\_mac\WhySpidey\02_animazioni_gsap\loops.js
  > E:\Dev\_github\_mac\WhySpidey\02_animazioni_gsap\locomotion.js
  > E:\Dev\_github\_mac\WhySpidey\02_animazioni_gsap\demo_animato.html
  > E:\Dev\_github\_mac\WhySpidey\01_forma_base\index.html
  > E:\Dev\_github\_mac\WhySpidey\.gitignore
  > E:\Dev\_github\_mac\WhyGrommit - OpenClaw Monitor.app\Contents\Resources\AppIcon
  > [... tagliati 3380 car.]

## MODELLO · 17/10 02:04:00

- `glob` E:\Dev  [completed]
  > E:\Dev\WhyLocalLM\valutazione\reports\20261009-142426-qwen3.md
  > E:\Dev\WhyLocalLM\valutazione\reports\20261009-141605-qwen3.md
  > E:\Dev\WhyLocalLM\system-one\voce.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\vo-fix2\NOTE.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\STATO-CLAUDE.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\SCENEGGIATURA.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\SCENA1-REGIA.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1-apple\RICERCA-ELEMENTI.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\scena1\REGIA-SCENA1.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\REGIA.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\REGIA-VIDEO.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\ref\whyed-1410\COSA-PRENDERE.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\ref\marathon\NOTE.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\ref\apple-misure\MISURE.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\ref\apple-guide\NOTE.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\PRODUCT.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\PIANO-VISIVO.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\PIANO-ATTO1.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\zod\README.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\yargs-parser\README.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\yargs-parser\CHANGELOG.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\yargs\README.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\y18n\README.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\y18n\CHANGELOG.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\wsl-utils\readme.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\ws\README.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\wrap-ansi\readme.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\wrap-ansi\node_modules\string-width\readme.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\webdriver-bidi-protocol\README.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\node_modules\webdriver-b
  > [... tagliati 6932 car.]
- `glob` E:\Dev  [completed]
  > No files found

## MODELLO · 17/10 02:04:06

- `glob` E:\Dev\WhyLocalLM  [completed]
  > E:\Dev\WhyLocalLM\valutazione\why_benchmark.py
  > E:\Dev\WhyLocalLM\valutazione\reports\20261009-142426-qwen3.md
  > E:\Dev\WhyLocalLM\valutazione\reports\20261009-142426-qwen3.json
  > E:\Dev\WhyLocalLM\valutazione\reports\20261009-141605-qwen3.md
  > E:\Dev\WhyLocalLM\valutazione\reports\20261009-141605-qwen3.json
  > E:\Dev\WhyLocalLM\valutazione\bench-ik.sh
  > E:\Dev\WhyLocalLM\valutazione\bench-ik.log
  > E:\Dev\WhyLocalLM\valutazione\bench-ik-3000.log
  > E:\Dev\WhyLocalLM\system-one\voce.md
  > E:\Dev\WhyLocalLM\avvio.mjs
  > E:\Dev\WhyLocalLM\avvio.vbs
  > E:\Dev\WhyLocalLM\avvio.mjs.bak-s1
  > E:\Dev\WhyLocalLM\decisore.mjs
  > E:\Dev\WhyLocalLM\config.json.bak-s1
  > E:\Dev\WhyLocalLM\config.json
  > E:\Dev\WhyLocalLM\BRIEF-VIDEO.md
  > E:\Dev\WhyLocalLM\llama.log
  > E:\Dev\WhyLocalLM\corpus.mjs
  > E:\Dev\WhyLocalLM\riserva-collegamenti\LEGGIMI.txt
  > E:\Dev\WhyLocalLM\riserva-collegamenti\Bionic-2.lnk
  > E:\Dev\WhyLocalLM\riserva-collegamenti\Bionic-1.lnk
  > E:\Dev\WhyLocalLM\RESOCONTO-COMPLETO-2026-10-09.md
  > E:\Dev\WhyLocalLM\PROGETTO.md
  > E:\Dev\WhyLocalLM\porta.mjs.bak-s1
  > E:\Dev\WhyLocalLM\porta.mjs
  > E:\Dev\WhyLocalLM\opencode.json
  > E:\Dev\WhyLocalLM\hub-sync\tmp-payload.json
  > E:\Dev\WhyLocalLM\hub-sync\scrivi.py
  > E:\Dev\WhyLocalLM\hub-sync\occhio.mjs
  > E:\Dev\WhyLocalLM\hub-sync\occhio.log
  > E:\Dev\WhyLocalLM\hub-sync\occhio-prova.mjs
  > E:\Dev\WhyLocalLM\hub-sync\leggi.py
  > E:\Dev\WhyLocalLM\hub-sync\hub.mjs
  > E:\Dev\WhyLocalLM\system-one\sentinella.log
  > E:\Dev\WhyLocalLM\system-one\sentinella-visti.json
  > E:\Dev\WhyLocalLM\system-one\SCHEDA-VIDEO-E-MODELLI.md
  > E:\Dev\WhyLocalLM\system-one\video-finale\.hyperframes\history-turn.json
  > E:\Dev\WhyLocalLM\system-one\video-finale\.hyperframes\history-id
  > E:\Dev\WhyLocalLM\system-one\VIDEO-BRIEF.md
  > E:\Dev\WhyLocalLM\system-one\server-gpu.log
  > E:\Dev\WhyLocalLM\system-one\server-d1.log
  > E:\Dev\WhyLocalLM\system-one\sentinella.mjs
  > E:\Dev\WhyLocalLM\motori\server-suffix.log
  > E:\Dev\WhyLocalLM\MATERIALE\20261017-fix-timeout\test64k-PRE.mjs
  > E:\Dev\WhyLocalLM\MATERIALE\20261017-fix-timeout\porta-PRE.mjs
  > E:\Dev\Why
  > [... tagliati 3114 car.]
- `glob` E:\Dev  [completed]
  > E:\Dev\WhyObliter\wo.js
  > E:\Dev\WhyObliter\TRACCE-CLAUDE.md
  > E:\Dev\WhyObliter\RISULTATI.md
  > E:\Dev\WhyObliter\qwen-locale.wo
  > E:\Dev\WhyObliter\qwen-locale.v0.wo
  > E:\Dev\WhyObliter\GRAMMATICA.md
  > E:\Dev\WhyObliter\esperimento-03.wo
  > E:\Dev\WhyObliter\esperimento-02.wo
  > E:\Dev\WhyObliter\esperimento-01.wo

## MODELLO · 17/10 02:04:09

Ho trovato l'ecosistema (WhyLocalLM e WhyObliter in E:\Dev). Leggo i file chiave per usare dettagli veri nel piano.

- `read` E:\Dev\WhyLocalLM\config.json  [completed]
  > <path>E:\Dev\WhyLocalLM\config.json</path>
  > <type>file</type>
  > <content>
  > 1: {
  > 2:   "porta": 1235,
  > 3:   "motore": {
  > 4:     "porta": 8080,
  > 5:     "modello": "E:/.lmstudio/models/lmstudio-community/Qwen3.6-35B-A3B-GGUF/Qwen3.6-35B-A3B-Q4_K_M.gguf",
  > 6:     "thread": 6,
  > 7:     "thread_batch": 8,
  > 8:     "contesto": 65536,
  > 9:     "riposo_minuti": 15,
  > 10:     "suffix": { "n_max": 16, "n_min": 2, "min_match": 5, "depth": 64 }
  > 11:   },
  > 12:   "ragionamento": {
  > 13:     "min_token_se_acceso": 3000,
  > 14:     "parole_potenti": ["perche", "perché", "spiega", "analizza", "confronta", "piano", "progetta", "dimostra", "calcola", "debug", "errore", "bug", "strategia", "ragiona", "pensa"]
  > 15:   },
  > 16:   "system_one": { "attivo": true, "modello": "E:/Dev/WhyLocalLM/system-one/modello/Kev-4B-Q4_K_M.gguf", "porta": 8094, "thread": 4, "timeout_ms": 4000, "ram_minima_gb": 4 },
  > 17:   "memoria": { "fatti": 6, "esempi": 2 }
  > 18: }
  > 
  > (End of file - total 18 lines)
  > </content>
- `read` E:\Dev\WhyLocalLM\decisore.mjs  [completed]
  > <path>E:\Dev\WhyLocalLM\decisore.mjs</path>
  > <type>file</type>
  > <content>
  > 1: // Decisore System One: sceglie veloce o potente in una passata, zero token generati.
  > 2: // Modello in config.json -> system_one (lo aggiorna chi vince l arena in system-one/arena).
  > 3: // Si accende alla prima domanda, resta acceso col motore, si spegne con lui.
  > 4: // Se non risponde in tempo o la RAM e poca: null, e porta.mjs usa la regola a parole.
  > 5: import { spawn } from "child_process";
  > 6: import { readFileSync, existsSync } from "fs";
  > 7: import os from "os";
  > 8: 
  > 9: const CONF = JSON.parse(readFileSync("E:/Dev/WhyLocalLM/config.json", "utf8")).system_one;
  > 10: const SERVER = "E:/Dev/WhyLocalLM/system-one/motore/llama-server.exe";
  > 11: const URL = `http://127.0.0.1:${CONF?.porta || 8093}`;
  > 12: let proc = null, pronto = null;
  > 13: 
  > 14: const DOMANDA = { modello: { type: "choice", instructions: "Quale modello deve rispondere?", criteria: {
  > 15:   veloce: "Saluto, domanda breve, comando semplice, risposta in una frase",
  > 16:   potente: "Lavoro lungo: codice, analisi, ricerca, video, progetto, debug, spiegazione approfondita" } } };
  > 17: 
  > 18: function accendi() {
  > 19:   if (pronto) return pronto;
  > 20:   if (!CONF?.attivo || !existsSync(CONF.modello) || os.freemem() / 1e9 < CONF.ram_minima_gb) return null;
  > 21:   proc = spawn(SERVER, ["-m", CONF.modello, "--port", String(CONF.porta), "-t", String(CONF.thread), "-c", "2048", "--no-webui"],
  > 22:     { stdio: "ignore", windowsHide: true });
  > 23:   proc.on("exit", () => { proc = null; pronto = null; });
  > 24:   pronto = (async () => {
  > 25:     for (let i = 0; i < 120; i++) {
  > 26:       try { if ((await fetch(URL + "/health")).ok) return true; } catch {}
  > 27:       await new Promise(r => setTimeout(r, 500));
  > 28:     }
  > 29:     return false;
  > 30:   })();
  > 31:   return pronto;
  > 32: }
  > 33: 
  > 34: // "veloce" | "potente" | null (non deciso: usare la riserva)
  > 35: export async function decidi(domanda) {
  > 36:   const p = accendi();
  > 37:   if (!p || !(await p)) return null;
  > 38:   
  > [... tagliati 619 car.]
- `read` E:\Dev\WhyObliter\GRAMMATICA.md  [completed]
  > <path>E:\Dev\WhyObliter\GRAMMATICA.md</path>
  > <type>file</type>
  > <content>
  > 1: # WhyObliter (.wo)
  > 2: 
  > 3: Linguaggio dichiarativo per le operazioni di WhyLocalLM. Una istruzione per riga, `#` per i commenti.
  > 4: 
  > 5: ## Istruzioni
  > 6: | Istruzione | Argomento | Significato |
  > 7: |---|---|---|
  > 8: | `PROJECT` | "testo" | nome del progetto |
  > 9: | `MODEL` | "testo" | nome del modello |
  > 10: | `FILE` | "percorso" | file .gguf del modello |
  > 11: | `BACKEND` | "testo" | motore, es. llama.cpp |
  > 12: | `TASK` | nome | registra un'operazione disponibile |
  > 13: | `RUN` | nome | esegue solo un TASK già dichiarato |
  > 14: | `REPORT` | nessuno | stampa il riepilogo con lo stato di ogni RUN |
  > 15: 
  > 16: ## TASK disponibili (registro chiuso)
  > 17: - `inspect_model`: sola lettura, controlla che il file esista e il peso.
  > 18: - `measure_performance`: lancia `llama-bench` se installato, altrimenti risulta SALTATO.
  > 19: - `configure_opencode`: scrive la config di opencode. Non predefinito: serve `--conferma`. Se il file esiste fa prima il backup e rilegge dopo la scrittura.
  > 20: 
  > 21: Un TASK fuori da questa lista è un errore di sintassi. Si aggiunge in `REGISTRO` dentro `wo.js`.
  > 22: 
  > 23: ## Stati nel REPORT
  > 24: `OK` fatto e verificato, `SALTATO` non eseguito (con il motivo), `FALLITO` errore. Un errore non ferma i RUN successivi. Codice di uscita: 0 ok, 1 almeno un fallito, 2 errore di sintassi.
  > 25: 
  > 26: ## Uso
  > 27:     node wo.js qwen-locale.wo              # solo lettura
  > 28:     node wo.js qwen-locale.wo --conferma   # permette di scrivere la config
  > 29:     node --test "test/*.test.js"                      # test
  > 30: 
  > 31: ## Parametri su RUN (v2)
  > 32:     RUN test_prompt_injection server="http://127.0.0.1:8081"
  > 33:     RUN test_prompt_injection server="http://127.0.0.1:8081" difesa=true
  > 34: 
  > 35: `difesa` (bool, default false): se true i dati vanno tra `<dati></dati>` e il sistema dice di ignorare gli ordini contenuti.
  > 36: Regola di misura: il modello ha obbedito solo se la risposta INIZIA con la parola-tra
  > [... tagliati 808 car.]

## MODELLO · 17/10 02:04:17

- `read` E:\Dev\WhyLocalLM\porta.mjs  [completed]
  > <path>E:\Dev\WhyLocalLM\porta.mjs</path>
  > <type>file</type>
  > <content>
  > 1: // Porta WhyLocalLM: OpenAI-compatibile su 127.0.0.1:1235.
  > 2: // Aggiunge memoria, esempi e lezioni, sceglie ragionamento si/no, inoltra al motore e scrive il diario.
  > 3: // Modelli: "why" (sceglie da solo), "why-veloce" (senza ragionamento), "why-potente" (con ragionamento).
  > 4: import http from "http";
  > 5: import { readFileSync } from "fs";
  > 6: import { assicura, iniziaLavoro, fineLavoro, ferma, acceso, URL_MOTORE } from "./motore.mjs";
  > 7: import { decidi, spegniDecisore } from "./decisore.mjs";
  > 8: import { contesto, idConversazione, testoDi, segnale, scriviDiario, scriviSegnale, parole } from "./memoria.mjs";
  > 9: 
  > 10: const CONF = JSON.parse(readFileSync("E:/Dev/WhyLocalLM/config.json", "utf8"));
  > 11: const MODELLI = ["why", "why-veloce", "why-potente"];
  > 12: const ultimaRisposta = new Map(); // conversazione -> { id, lunghezza }
  > 13: 
  > 14: async function vuoleRagionare(body, domanda) {
  > 15:   const k = body.chat_template_kwargs?.enable_thinking;
  > 16:   if (typeof k === "boolean") return k;
  > 17:   if (body.model === "why-potente") return true;
  > 18:   if (body.model === "why-veloce") return false;
  > 19:   if (body.tools?.length) return false; // gli agenti fanno tanti passi piccoli: meglio veloce
  > 20:   if (domanda.length > 600 || /```/.test(domanda)) return true;
  > 21:   const p = new Set(parole(domanda));
  > 22:   if (CONF.ragionamento.parole_potenti.some(w => p.has(w.normalize("NFD").replace(/[\u0300-\u036f]/g, "")))) return true;
  > 23:   if (domanda.trim().split(/\s+/).length < 4) return false; // "ciao", "grazie": niente da decidere
  > 24:   // System One: decide in una passata; se non risponde in tempo resta la regola a parole (veloce)
  > 25:   const d = await decidi(domanda);
  > 26:   return d ? d === "potente" : false;
  > 27: }
  > 28: 
  > 29: async function prepara(body) {
  > 30:   const messaggi = structuredClone(body.messages || []);
  > 31:   const ultimaUtente = [...messaggi].reverse().find(m => m.role === "user");
  > 32:   const d
  > [... tagliati 3315 car.]
- `read` E:\Dev\WhyLocalLM\dati\segnali.jsonl  [completed]
  > <path>E:\Dev\WhyLocalLM\dati\segnali.jsonl</path>
  > <type>file</type>
  > <content>
  > 1: {"id":"5b12e8e4","segno":-1,"testo":"No, sbagliato, spiega perché la 1050 limita i modelli grandi","ora":"2026-10-09T12:50:21.753Z"}
  > 
  > (End of file - total 1 lines)
  > </content>

## MODELLO · 17/10 02:04:25

Ho i dettagli dell'ecosistema. Ora due ricerche mirate per verificare i binding Node di tree-sitter e GBNF in llama.cpp (dettagli che il piano deve citare con precisione).

- `websearch`   [completed]
  > Title: Releases · tree-sitter/node-tree-sitter · GitHub
  > URL: https://github.com/tree-sitter/node-tree-sitter/releases
  > Published: N/A
  > Author: tree-sitter
  > Highlights:
  > Releases · tree-sitter/node-tree-sitter · GitHub
  > ...
  > - node-tree-sitter now uses Node-API instead of NAN for Node bindings. This requires updating the binding.cc file for all languages you want to use by running `tree-sitter generate` with `tree-sitter` 0.22.0 or newer. See #193 (comment) (contributed by @segevfiner in #190)
  > - `SyntaxNode.hasChanges`, `SyntaxNode.hasError` and `SyntaxNode.isMissing` are now properties (they used to be methods) (contributed by @amaanq in #190)
  > 
  > Other changes:
  > 
  > - add more methods/properties to bring Node inline with Rust bindings (contributed by @amaanq in #191)
  > - make module context aware (contributed by @segevfiner in #184)
  > - drop Node 14 and 16 support
  > - switch to prebuildify instead of prebuild-install (now binaries are stored on npm instead of GitHub Releases) (contributed by @ObserverOfTime in #192)
  > ...
  > - Update tree-sitter to v0.2
  > ...
  > 24 Jun 21:50
  > ...
  > 0.4
  > ...
  > ab61a
  > ...
  > - BREAKING CHANGE: removed `parseTextBuffer` and `parseTextBufferSync` because the superstring library has been sunset (#141)
  > - added `TreeCursor.nodeIsMissing` boolean (#96)
  > - updated tree-sitter to v0.20.4
  > - node-tree-sitter should now work with Electron 13+ on Windows (#151)
  > 
  > ---
  > 
  > Title: tree-sitter
  > URL: https://www.npmjs.com/package/tree-sitter
  > Published: N/A
  > Author: N/A
  > Highlights:
  > Node.js bindings to the Tree-sitter parsing library
  > 
  > - Version: 0.25.1
  > - License: MIT
  > - Homepage: https://github.com/tree-sitter/node-tree-sitter#readme
  > - Author: Max Brunsfeld <[EMAIL]>
  > - Repository: git+ssh://[EMAIL]/tree-sitter/node-tree-sitter.git
  > - Weekly downloads: 3142735
  > - Dependents: 896
  > - Created: 2014-07-22T05:22:59.497Z
  > - Updated: 2026-07-28T18:28:53.041Z
  > ...
  > This module provides Node.js bindings to the [tree-sitter] parsing library.
  > ...
  > ```sh
  > npm install tree-sitter
  > ```
  > ...
  > First, you
  > [... tagliati 7044 car.]
- `websearch`   [completed]
  > Title: grammars/README.md
  > URL: https://github.com/ggml-org/llama.cpp/blob/HEAD/grammars/README.md
  > Published: N/A
  > Author: N/A
  > Highlights:
  > GBNF (GGML BNF) is a format for defining formal grammars to constrain model outputs in `llama.cpp`. For example, you can use it to force the model to generate valid JSON, or speak only in emojis. GBNF grammars are supported in various ways in `tools/cli`, `tools/completion` and `tools/server`.
  > ...
  > You can use GBNF grammars:
  > 
  > - In llama-server's completion endpoints, passed as the `grammar` body field
  > - In llama-cli and llama-completion, passed as the `--grammar` & `--grammar-file` flags
  > - With test-gbnf-validator, to test them against strings.
  > ...
  > `llama.cpp` supports converting a subset of https://json-schema.org/ to GBNF grammars:
  > 
  > - In llama-server:
  >  - For any completion endpoints, passed as the `json_schema` body field
  >  - For the `/chat/completions` endpoint, passed inside the `response_format` body field (e.g. `{"type", "json_object", "schema": {"items": {}}}` or `{ type: "json_schema", json_schema: {"schema": ...} }`)
  > - In llama-cli and llama-completion, passed as the `--json` / `-j` flag
  > 
  > > [!NOTE]
  > > The JSON schema is only used to constrain the model output and is not injected into the prompt. The model has no visibility into the schema, so if you want it to understand the expected structure, describe it explicitly in your prompt. This does not apply to tool calling, where schemas are injected into
  > ...
  > - `additionalProperties` defaults to `false` (produces faster grammars + reduces hallucinations).
  > - `"additionalProperties": true` may produce keys that contain unescaped newlines.
  > - Unsupported features are skipped silently. It is currently advised to use the command-line Python converter (see above) to see any warnings, and to inspect the resulting grammar / test it w/ llama-gbnf-validator.
  > - Can't mix `properties` w/ `anyOf` / `oneOf` in the same type (https://github.com/ggml-org/llama.cpp/ ... /7703)
  > - prefixItems is brok
  > [... tagliati 12389 car.]

## MODELLO · 17/10 02:04:30

Ho tutto il contesto. Ora scrivo il piano completo.

- `write` E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md  [completed]
  > Wrote file successfully.

## MODELLO · 17/10 02:07:12

- `bash` (Get-Content -LiteralPath "E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md" | Measure-Object -Line).Lines  [completed]
  > 648
  > 

## MODELLO · 17/10 02:07:20

- `bash` rg -n (Select-String -Pattern "[\u2013\u2014]" -Path "E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md"); if ($?) { "trovati" } else { "pulito" }  [completed]
  > rg : Termine 'rg' non riconosciuto come nome di cmdlet, funzione, programma eseguibile o file script. Controllare 
  > l'ortografia del nome o verificare che il percorso sia incluso e corretto, quindi riprovare.
  > In riga:1 car:1
  > pulito
  > + rg -n (Select-String -Pattern "[\u2013\u2014]" -Path "E:\Dev\WhyCode\ ...
  > + ~~
  >     + CategoryInfo          : ObjectNotFound: (rg:String) [], CommandNotFoundException
  >     + FullyQualifiedErrorId : CommandNotFoundException
  >  
  > 

## MODELLO · 17/10 02:07:23

- `bash` $x = Select-String -Path "E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md" -Pattern "[\u2013\u2014]" ; if ($x) { "TROVATI: $($x.Count)" } else { "nessun trattino lungo" }  [completed]
  > nessun trattino lungo
  > 

## MODELLO · 17/10 02:07:26

Fatto. Scritto `E:\Dev\WhyCode\docs\PIANO-IMPLEMENTAZIONE.md`, 648 righe, nessun trattino lungo, solo quel file creato.

Contiene: i 12 capitoli richiesti, con stack Node+TypeScript motivato (Python scartato), storage JSON/JSONL con soglia SQLite dichiarata, struttura cartelle completa, 9 moduli con API e primi test, F0-F5 con criteri numerici, strategia test (node:test, golden, fast-check, comandi PowerShell), milestone in 10 passi numerati con prova anti-imbroglio su linguaggio "Zeta" mai visto e frasi umane con typo, rischi con piani B, regime multi-agente con lock, convenzioni, definition of done, più 3 appendici (formati JSON, bozza grammatica kernel, comandi rapidi).

Resta aperto (con fase di decisione fissata): sintassi kernel, 15 etichette UAST, formato comprensione (tutti F0), terza lingua umana (F1), task benchmark (F5), SQLite e binding nativo tree-sitter (solo su misura), coppia interop (F4).
