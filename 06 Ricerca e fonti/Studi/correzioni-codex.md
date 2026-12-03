# Correzioni a STUDIO-CODEX-PROFONDO.md

Da applicare in `E:\Dev\WhyConsciousness\MATERIALE\STUDI\STUDIO-CODEX-PROFONDO.md`.
Formato: RIGA — originale → nuovo — prova.

---

**Riga 18**
- Originale: `- Totale: **609 sessioni**, **43.143 eventi**, **26 giorni** di attività (14/09/2026 al 16/10/2026).`
- Nuovo: `- Totale: **609 sessioni**, **43.143 eventi**, **27 giorni** di attività (26 con nuovi avvii: il 16/09/2026 la sessione 01a0a6fc-5e67, iniziata il 15/09 alle 23:32, produce 638 eventi) (14/09/2026 al 16/10/2026).`
- Prova: INDICE/jsonl; il 16/09/2026 è un giorno con eventi ma senza nuovi avvii.

**Riga 24**
- Originale: `- Prompt scritti da Whyed (senza i messaggi di regole AGENTS.md): **8.048**.`
- Nuovo: `- Prompt umani scritti da Whyed: **≈7.974** (8.523 totali, meno 502 prompt che contengono le regole AGENTS.md e 47 battiti automatici; il valore 8.048 escludeva solo le iniezioni in prima posizione).`
- Prova: ricontati i motivi uno a uno: 512 prompt contengono "# agents.md", 502 contengono "AGENTS.md instructions", 441 iniziano con AGENTS.

**Riga 25**
- Originale: `- Eventi per tipo: risposte 9.748, uso strumenti 10.393, risultati 10.391, prompt 8.523, **pensieri cifrati 12.760**, pensieri in chiaro 3.733, compattazioni 338, frammenti di contesto 95, credenziali oscurate 21, errori 17.`
- Nuovo: stesso testo + in coda: ` (I 7 tipi del tracciato sommano esattamente 43.143. Pensieri cifrati, frammenti di contesto e credenziali oscurate NON fanno parte dei 43.143: stanno nella raccolta ma sono esclusi dal jsonl. La lista intera somma 56.019.)`
- Prova: somma dei meta/estrazione.

**Riga 29**
- Originale: `...4 sessioni il 15/10 e 3 il 16/10, solo automazioni.`
- Nuovo: `...4 sessioni il 15/10 e 3 il 16/10, quasi tutte automazioni: il 16/10 alle 17:36 parte anche una sessione gpt-6-luna (01a1455b-e8f4) che resta vuota (2 domande, 0 risposte, 0 strumenti).`
- Prova: meta della sessione 01a1455b-e8f4 (parent vuoto, non è un'automazione).

**Riga 43**
- Originale: `nata l'08/10 alle 15:24 come controllo ogni 5 minuti`
- Nuovo: `nata l'08/10 alle 15:25 come controllo ogni 5 minuti`
- Prova: created_at del TOML = 15:25:11 (differenza di 1 minuto).

**Riga 44**
- Originale: `- \`pubblica-recap-e-programma-whylocallm\`: creata il 10/10 alle 19:00 per pubblicare su YouTube, in pausa.`
- Nuovo: `- \`pubblica-recap-e-programma-whylocallm\`: creata il 10/10 alle 01:39 per pubblicare su YouTube (la pubblicazione è programmata ogni giorno alle 19:00), in pausa.`
- Prova: creation time del file; le 19:00 sono la rrule, non l'ora di creazione.

**Riga 48**
- Originale: `E 01a11b95-5056, 08/10, "La quota Codex è ora al 2% sulle 5 ore".`
- Nuovo: `E 01a11d19-4da3, 08/10 22:01, "La quota Codex è ora al 2% sulle 5 ore".`
- Prova: la frase è nel raw di 01a11d19-4da3; in 01a11b95-5056 non esiste.

**Riga 58**
- Originale: `"WhyLocalLM System One 15-second proof"`
- Nuovo: `"WhyLocalLM System One 15-second HyperFrames proof"`
- Prova: titolo esatto del Task Group in MEMORY.md.

**Riga 60**
- Originale: `voce #539 (repertorio social WhyMotion), #558 (archivio YouTube), #380 (lyrics). ... Prova: 01a11759-043e, 07/10.`
- Nuovo: `voce #539 (repertorio social WhyMotion), #558 (archivio YouTube), #380 (lyrics). ... Prova: #539, #537 e #380 in 01a11759-043e (07/10); #558 in 01a12057-5f02 (09/10).`
- Prova: ricerca "segna.js" e "#558" nelle sessioni.

**Riga 64**
- Originale: `Prova: sessioni auto-review del 23-29/09 e config.toml.`
- Nuovo: `Prova: config.toml (approvals_reviewer = "auto_review") e la prima sessione auto-review, del 14/09/2026 (primo giorno dell'archivio).`
- Prova: la prima sessione codex-auto-review è del 14/09; la finestra 23-29/09 è solo un esempio.

**Riga 76**
- Originale: `In ott 11-17, 15 sessioni su 20 sono di sola revisione. Nel set, 12 su 20.`
- Nuovo: `In ott 11-17, 18 sessioni su 20 sono di sola revisione. Nel set, 13 su 20 (ott 1-10: 14 su 20).`
- Prova: riclassificazione delle 60 sessioni del campione, meta del campione_1337.

**Riga 80**
- Originale: `5. **Trucco del wrapper "SOLO AGENTS/PLUGINS"**: sessioni di audit veloci dove si carica solo il contesto delle regole. Prova: 01a125f3-89d0 (10/10), 01a124ff-110f (10/10).`
- Nuovo: `5. **Sessioni di audit con solo le regole**: audit veloci in sola lettura con AGENTS.md e i plugin nel contesto. Prova: 01a125f3-89d0 (10/10, "Audit completato in sola lettura. Ho inviato al task principale i riferimenti riga per riga", figlia di 01a12057-5f02) e 01a124ff-110f (10/10, ricerca opzioni AbletonOSC, figlia di 01a1205d-2d02).`
- Prova: la frase tra virgolette non esiste in nessun file; il fenomeno sì.

**Riga 104**
- Originale: `Codex fa l'audit in sola lettura: trova 20 prove vecchie, nessun render completo;`
- Nuovo: `Codex fa l'audit in sola lettura: trova 20 prove brevi, nessuna scena del videoclip completo;`
- Prova: raw: "nella cartella ho trovato **20 prove brevi**, ma finora nessuna scena del videoclip completo".

**Riga 107**
- Originale: `Alle 10:29: "minchia non ci siamo per nulla... ma che cazzo state facendo".`
- Nuovo: `Alle 10:29: "minchia non ci siamo per nulla... ma che cavolo state facendo".`
- Prova: raw di 01a11d19-4da3 (10:29, 09/10): "che cavolo".

**Riga 130**
- Originale: `Numeri del flusso: **3.434 prompt** di Whyed citano Claude, quota o crediti (set 997, ott 1-10 1.987, ott 11-17 450). Dopo il 14/10 il tema sparisce.`
- Nuovo: `Numeri del flusso: **3.405 prompt** di Whyed citano Claude, quota o crediti (la somma per periodo 997+1.987+450=3.434 conta ~29 re-iniezioni delle regole AGENTS.md). Dopo il 14/10 spariscono i prompt umani; i battiti automatici nominano ancora Claude fino al 16/10.`
- Prova: ricontato escludendo ogni iniezione AGENTS.md: 3.405.

**Riga 148**
- Originale: `- **14/10**: ultimo giorno di lavoro reale (16 sessioni). Dopo restano solo i battiti: 15/10 e 16/10 solo automazioni.`
- Nuovo: `- **14/10**: ultimo giorno di lavoro reale (16 sessioni, confermate al numero). Dopo restano quasi solo i battiti: 15/10 e 16/10 a prevalenza automazioni (il 16/10 una sessione luna resta vuota).`
- Prova: 16 sessioni iniziate il 14/10 esatte; 01a1455b-e8f4 senza risposte.

**Riga 156**
- Originale: `**AGENTS.md** (105 righe, 10 sezioni).`
- Nuovo: `**AGENTS.md** (105 righe di contenuto, 11 sezioni numerate da 0 a 10).`
- Prova: intestazioni "## " = 11 (0..10).

**Riga 174**
- Originale: `Sandbox: \`workspace-write\`, su Windows "unelevated". 30+ cartelle di progetto dichiarate "trusted".`
- Nuovo: `Sandbox: \`workspace-write\`, su Windows "unelevated". 23 cartelle di progetto dichiarate "trusted".`
- Prova: blocchi [projects.'...'] in config.toml = 23.

**Riga 194**
- Originale: `- **Sessioni guscio vuoto**: circa un quarto del campione ott 11-17 non contiene nulla oltre una compattazione. La sessione esiste, il contenuto no.`
- Nuovo: `- **Sessioni guscio vuoto**: la metà del campione ott 11-17 (10 su 20) non contiene nulla oltre una compattazione. La sessione esiste, il contenuto no.`
- Prova: 10 su 20, gli stessi 10 ID citati alla riga 77.

**Riga 198**
- Originale: `- **Dopo il 14/10 Codex sparisce dall'uso**: il periodo si chiude con l'ultimo giorno di lavoro reale; restano solo i battiti delle automazioni fino al 16/10.`
- Nuovo: `- **Dopo il 14/10 Codex sparisce dall'uso**: il periodo si chiude con l'ultimo giorno di lavoro reale; restano quasi solo i battiti delle automazioni fino al 16/10 (più una sessione luna, vuota, il 16/10).`
- Prova: vedi riga 29.

**Riga 205**
- Originale: `Tre settimane di lavoro: 609 sessioni, 8.048 prompt, 26 giorni,`
- Nuovo: `Tre settimane di lavoro: 609 sessioni, ≈7.974 prompt umani, 27 giorni,`
- Prova: vedi righe 18 e 24.
