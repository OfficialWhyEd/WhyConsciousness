# WhyLocalLM: stato reale

Data: 18/10/2026. Sola lettura: nessun file del progetto e' stato modificato.
Metodo: lettura diretta dei file, verifica live di porte e modelli, numeri dai log e dai report.
Autore dello scatto: sessione di analisi su richiesta di Whyed.

---

## 1. Cos'e' WhyLocalLM, in tre righe

Un agente locale personale che gira solo sul PC di Whyed, su 127.0.0.1, senza cloud.
Sotto c'e' un modello Qwen3.6 35B (MoE, 3B attivi) servito da un motore llama.cpp speciale (ik_llama.cpp) con decodifica suffix.
Sopra c'e' una porta OpenAI-compatibile con identita', memoria, diario e scelta automatica del ragionamento.

Obiettivo dichiarato da Whyed (voce #624, #633): rendere Qwen piu veloce, piu libero, con gli strumenti come Claude, con memoria e distillazione verificate. La parola finale e' sempre di Whyed.

---

## 2. Dove sta (percorsi verificati)

| Cosa | Percorso | Stato |
|---|---|---|
| Progetto WhyLocalLM | `E:\Dev\WhyLocalLM` | esiste |
| Progetto AI-LOCALE (specifica) | `C:/Users/[utente]\AI-LOCALE` | esiste |
| WhyObliter (linguaggio `.wo`) | `E:\Dev\WhyObliter` | esiste |
| WhyConsciousness (corpus, studi) | `E:\Dev\WhyConsciousness` | esiste |
| Lista lavori | `E:\Lavori\dati\lavori.json` | esiste (652 voci) |
| Lista in markdown | `E:\Lavori\LAVORI.md` | NON esiste |
| Modelli LM Studio | `E:\.lmstudio\models` | esiste |

---

## 3. Hardware e limiti fisici

- CPU: Ryzen 7 5700X, 8 core Zen 3.
- RAM: 32 GB DDR4-3000, 4 moduli da 8 GB, XMP attivo. Circa 40-48 GB/s di banda.
- GPU: GTX 1050 da 2 GB. Troppo piccola per un modello intero, usata solo per parti piccole.
- Dischi: C 206,4 GB usati / 15,9 liberi. D 0,8 / 2,9. E 725,5 / 206 liberi. F 0 / 0.

Il tetto della macchina e' la banda della RAM. Con 3B attivi in Q4 si leggono circa 1,7 GB per parola. In teoria circa 25 parole al secondo. In pratica si arriva a 15-21: vicino al limite.

---

## 4. Architettura (chi fa cosa)

```
Telegram / Hermes / OpenCode / chat
            |
   PORTA 127.0.0.1:1235  (porta.mjs, OpenAI-compatibile)
   identita + memoria + esempi d'oro + lezioni + ragionamento si/no + diario
            |
   MOTORE 127.0.0.1:8080  (motore.mjs, ik_llama.cpp + Qwen3.6 + suffix)
            |
   SYSTEM ONE 127.0.0.1:8094  (decisore.mjs, Kev-4B) - opzionale
```

- `avvio.mjs`: guardiano. Si accende coi collegamenti Bionic. Finestra Bionic aperta uguale porta 1235 accesa. Bionic nell'orologio uguale motore e porta spenti, RAM libera. Bionic chiuso uguale esce anche il guardiano.
- `motore.mjs`: avvia ik_llama.cpp alla prima richiesta. Si spegne da solo dopo 15 minuti di riposo.
- `porta.mjs`: server 1235. Espone i modelli `why`, `why-veloce`, `why-potente`. Aggiunge memoria, esempi, lezioni. Sceglie il ragionamento. Scrive il diario.
- `memoria.mjs`: fatti, esempi d'oro, lezioni, diario in `dati/`. Ricerca lessicale pesata per rarita (IDF).
- `decisore.mjs`: System One su Kev-4B, porta 8094, endpoint `/v1/systemone`.
- `risorse.mjs`: controllo risorse. MAX_CORPUS 200 KB, RISERVA 3 GiB. NON usato (vedi STATO-PRE-P1).
- `corpus.mjs`: corpus personale, limite 200.000 byte.

---

## 5. Configurazione attiva (`config.json`)

| Campo | Valore |
|---|---|
| porta | 1235 |
| motore.porta | 8080 |
| modello | `E:/.lmstudio/models/lmstudio-community/Qwen3.6-35B-A3B-GGUF/Qwen3.6-35B-A3B-Q4_K_M.gguf` |
| thread / thread_batch | 6 / 8 |
| contesto | 131072 (128K) |
| kv_tipo | q8_0 |
| ctx_checkpoints | 8 |
| cache_ram | 2048 |
| riposo_minuti | 15 |
| suffix | n_max 16, n_min 2, min_match 5, depth 64 |
| ragionamento.min_token_se_acceso | 3000 |
| system_one | attivo, Kev-4B Q4_K_M, porta 8094, thread 4, timeout 4000 ms, ram_minima_gb 4 |

Nota: il contesto e' passato a 128K. I benchmark storici (32K) sono ancora quelli di riferimento.

---

## 6. Numeri misurati

### Velocita', stessa macchina, stesso modello (Q4_K_M)

| Motore | Testo tok/s | Codice tok/s | Fonte |
|---|---|---|---|
| LM Studio (llama.cpp) | 11,4 | - | RESOCONTO 09/10 |
| ik_llama.cpp | 15,5 | 15,8 | RESOCONTO 09/10 |
| ik_llama.cpp + ngram-mod | 14,8 | 13,6 (peggio) | RESOCONTO 09/10 |
| ik_llama.cpp + suffix | 17,2 | 20,9 | RESOCONTO 09/10 |
| ik_llama t6-rtr | 15,9 | - | `strumenti/gara.jsonl` |
| base | 15,49 | 15,75 | `strumenti/gara.jsonl` |
| suffix | 17,24 | 20,88 | `strumenti/gara.jsonl` |
| ngram-mod | 14,75 | 13,64 | `strumenti/gara.jsonl` |

Da 11,4 a 17,2 sul testo: +51%. Sul codice +83%. Stesso modello, stessa qualita'.

### Benchmark LM Studio (09/10)

| Modello | tok/s | Primo token |
|---|---|---|
| GPT-OSS 20B | 15,5 | 0,19 s |
| Qwen3.6 35B A3B | 12,1 | 0,16 s |
| Gemma 4 26B A4B QAT | 12,3 | 0,26 s |
| Gemma 4 12B QAT | 4,5 | 0,69 s |
| Bonsai 27B Q1 | 2,0 | 2,1 s |

I densi (Gemma 12B, Bonsai) sono lenti perche' leggono tutto a ogni parola. I MoE no.

### Qualita'

- Benchmark interno di Codex, 8 prove: 8 su 8 corrette con 3000 token di ragionamento (`valutazione/reports/20261009-142426-qwen3.md`).
- Con 512 token: 3 risposte vuote (tutto speso a ragionare). Da qui la scelta automatica ragionamento si/no.

### Test funzionale 64K del 17/10 (`prova-funzionale-64k-v2.json`)

| Prova | Esito |
|---|---|
| veloce | 50.646 ms, 3 token |
| potente | 74.372 ms, 1000 token |
| tools | 8.046 ms |
| stream | primo token 3.258 ms |
| prefill-lungo | 435.429 ms, 15 token |

### Verifica live di oggi (18/10)

- Porta 1235: LISTENING, PID 8304. Risponde con i 3 modelli.
- Motore 8080: LISTENING, PID 464. Sta lavorando su contesto lungo (checkpoint a 40.960 token).
- System One 8094: NON in ascolto.
- Hub sync 1236: NON in ascolto.
- Diario 18/10: "17 x 3" risposto "51" in 3,22 s. Stima 12,91 tok/s, primo token 3,16 s.

---

## 7. Cosa funziona oggi (verificato)

Porta 1235, motore 8080, suffix decoding, scelta ragionamento, identita ("mi chiamo Why"), memoria (risponde sul PC di Whyed), diario, segnali buono/cattivo, accensione e spegnimento con Bionic.

Stato dichiarato al 15/10 (voce #624): 17,2 tok/s testo e 20,9 codice (dati del 09/10). Strumenti ancora NON collaudati.

---

## 8. Cosa esiste ma non e' usato

- `risorse.mjs`: scritto, non usato.
- `MATERIALE/20261014-configurazione/motore-con-limiti-non-usato.mjs`: versione con limiti, accantonata.
- `dati/corpus-suffix-TROPPO-GRANDE.json`: 6.393.237 byte. Il corpus grande che ha finito la RAM il 09/10. Disattivato.
- `MATERIALE/20261014-configurazione/corpus-199KB-non-validato.json`: 199.005 byte. Corpus piccolo made, non validato.
- `modelli/Qwen3.6-35B-A3B-heretic-Q4_K_M.gguf`: 19,78 GB, scaricato, non e' ancora il motore principale.
- `MATERIALE/20261017-128K/config-q8KV-rotto.json`: prova 128K+KV q8_0 andata male, tenuta come storia.

---

## 9. Cosa manca

Sono le voci dichiarate da Whyed, verificate come NON presenti.

1. Corpus suffix piccolo e sicuro, con RAM misurata.
2. `sogno.mjs`: memoria che cresce, esempi d'oro, lezioni, benchmark prima di promuovere.
3. Telegram e Hermes collegati alla porta 1235.
4. `esempi-oro.jsonl` e `lezioni.md`: dichiarati in `03-STATO.md`, non esistono ancora.
5. Auto-tuning, profilo Valorant, prova MTP, quantizzazioni ik (IQ4_KS, IQ3_K).
6. Strumenti (tool call) collaudati davvero.
7. WhyLocalLM non e' ancora "ad allenamento passivo" come chiede la voce #561.

---

## 10. Addestramento e distillazione: a che punto siamo

Questa e' la parte piu' importante e la meno fatta.

### WhyObliter (`E:\Dev\WhyObliter`)

- Linguaggio dichiarativo `.wo`. Grammatica e registro task in `GRAMMATICA.md`, `wo.js`, `lib/compiti.js`.
- Task nel registro: `generate_dataset`, `distill_model`, `fine_tune`, `benchmark_model`, `evaluate_model`, `test_prompt_injection`, `evaluate_refusals`, `analyze_traces`.
- `FONTI_VIETATE`: regex `/claude|anthropic|codex|openai|chatgpt/i`. Le fonti chiuse sono bloccate per termini d'uso.
- `SOGLIA_RAM_GB = 3`.
- Esperimenti fatti: 3, su Qwen2.5-0.5B e 3B (`RISULTATI.md`, `log/esperimenti.jsonl`, 95 righe).
- `qwen-locale.wo` punta a `Qwen3.6-35B-A3B-heretic-Q4_K_M.gguf`.
- `esperimenti.jsonl`, ultimo evento `fine_tune`: stato SALTATO. Motivo: mancano `peft` e `transformers`, e la VRAM e' 2048 MB mentre per QLoRA su un modello piccolo servono almeno 8000 MB.

### Distillazione vera

- Studiate e catalogate 11 famiglie di metodi in `STUDI/DISTILL-METODI.md` (Magpie, Evol-Instruct, s1, KD, DPO/KTO/ORPO/SimPO, LoRA/DoRA/QLoRA, merge, SAVA, tool-use, EAGLE-3, valutazione).
- Top 10 proposta: 1) set di valutazione privato, 2) DoRA, 3) SFT Magpie, 4) tracce R1, 5) SimPO/ORPO, 6) merge, 7) tokenizer italiano, 8) tool-use, 9) draft, 10) memoria vs RAG.
- Regola fissa: distillare SOLO da modelli aperti, mai da Claude/Codex (termini d'uso). Confermata nella voce #632.

### Esito reale

Nessun training eseguito. Nessun checkpoint. Nessun dataset validato. La strada e' chiara ma non e' ancora iniziata.

### WhyDistil (il ponte)

`MATERIALE/WHY-DISTIL.md`: l'operatore che legge 1.685 sessioni di Whyed (Claude, Codex, Mac, vecchio PC) e distilla metodo e pensiero. Serve come corpus per WhyLocalLM (voci #632, #655). Verificato al 93%, zero fatti inventati (`STUDI/VERIFICA-WHYDISTIL.md`). Manca `COME-PENSA-WHYED.md` e `ANIMA-E-COSCIENZA.md`.

---

## 11. Cosa NON funziona (trappole documentate)

1. Corpus suffix grande sopra il motore: finisce la RAM e blocca il PC (successo il 09/10). Va fatto piccolo, misurando.
2. ngram-mod e' piu' lento di suffix. Scartato.
3. Densi su CPU a 2-4 tok/s. Solo MoE conviene.
4. Draft model Bonsai (27B Q1) su Bionic: 0,32 tok/s con 42,6% di accettazione. Messo `draftSimple=false` (`NOTA-2026-10-18-bionic-draft.md`).
5. Contesto 128K con KV q8_0: prova rotta, poi fix del timeout (`20261017-fix-timeout`). Il timeout di 300 s e' stato tolto da `porta.mjs`.
6. Fine-tune impossibile su questa macchina: 2 GB di VRAM. Serve cloud o un modello piu' piccolo.
7. Quantizzare troppo (sotto Q4) peggiora, soprattutto gli esperti MoE.

---

## 12. Tre scoperte nuove (da questo scatto)

1. Il PC regge DUE processi vivi in parallelo adesso: porta 1235 (PID 8304, node) e motore 8080 (PID 464, ik_llama). Il motore sta elaborando un contesto lungo (checkpoint a 40.960 token) mentre la porta risponde. Il sistema e' piu' stabile di quanto dica la documentazione, che descrive il motore come "spento a riposo".

2. La scelta del contesto e' cambiata DOPO i benchmark. Tutti i numeri di riferimento (17,2 / 20,9 tok/s, 8 su 8) sono a 32K. Poi si e' passati a 128K con KV q8_0, che ha avuto una prova rotta e un fix. I numeri attuali con la config vera non sono stati rimisurati. Il 17,2 e' il vecchio, non il presente.

3. WhyLocalLM e WhyDistil sono due meta' dello stesso lavoro ma non si parlano. WhyLocalLM non legge ancora il corpus di Whyed. WhyDistil (1.685 sessioni, 93% verificato) e' pronto, ma il collegamento (voci #632 e #655) e' "dopo": nella lista lavori non e' attivo.

---

## 13. Fonti

File letti direttamente (sola lettura).

- `E:\Dev\WhyLocalLM\PROGETTO.md`, `RESOCONTO-COMPLETO-2026-10-09.md`, `BRIEF-VIDEO.md`, `SYNC-DISEGNO.md`
- `E:\Dev\WhyLocalLM\config.json`, `config.json.bak-s1`
- `E:\Dev\WhyLocalLM\avvio.mjs`, `motore.mjs`, `porta.mjs`, `memoria.mjs`, `decisore.mjs`, `corpus.mjs`, `risorse.mjs`
- `E:\Dev\WhyLocalLM\motori\info.txt`
- `E:\Dev\WhyLocalLM\strumenti\gara.jsonl`
- `E:\Dev\WhyLocalLM\valutazione\why_benchmark.py`, `reports\20261009-141605-qwen3.*`, `20261009-142426-qwen3.*`
- `E:\Dev\WhyLocalLM\MATERIALE\20261014-configurazione\03-STATO.md`, `04-OBIETTIVO.md`
- `E:\Dev\WhyLocalLM\MATERIALE\20261016-consolidamento\STATO-PRE-P1.md`
- `E:\Dev\WhyLocalLM\MATERIALE\20261017-fix-timeout\NOTA-FORENSE-2026-10-17.md`, `prova-funzionale-64k-v2.json`
- `E:\Dev\WhyLocalLM\MATERIALE\20261016-caratteristiche-llama\CARATTERISTICHE.md`
- `E:\Dev\WhyLocalLM\MATERIALE\20261017-128K\config-128K.json`, `config-q8KV-rotto.json`
- `E:\Dev\WhyLocalLM\MATERIALE\NOTA-2026-10-18-bionic-draft.md`
- `E:\Dev\WhyLocalLM\system-one\AVVIO.md`, `GARE.md`, `sentinella.mjs`
- `E:\Dev\WhyLocalLM\hub-sync\hub.mjs`, `occhio.mjs`
- `E:\Dev\WhyLocalLM\dati\diario\2026-10-*.jsonl`, `dati\motore.log`
- `E:\Dev\WhyObliter\GRAMMATICA.md`, `RISULTATI.md`, `lib\compiti.js`, `wo.js`, `qwen-locale.wo`, `log\esperimenti.jsonl`
- `E:\Dev\WhyConsciousness\MATERIALE\WHY-DISTIL.md`, `STUDI\DISTILL-METODI.md`, `STUDI\VERIFICA-WHYDISTIL.md`
- `C:/Users/[utente]\AI-LOCALE\00-SPECIFICA.md`, `01-STATO-VERIFICATO.md`, `08-FASE-1-SYNC-2026-10-12.md`
- `E:\Lavori\dati\lavori.json` (voci 140, 161, 265, 334, 379, 498, 523, 560, 561, 566, 574, 576, 583, 589, 590, 605, 609, 610, 615, 616, 624, 631, 632, 633, 655, 656, 658)
- Verifica live: `netstat`, `/v1/models` su 1235, coda `dati\motore.log`.
