## SecondBrain di Edoardo — Struttura

```
🧠 Claude Memory/
├── *.md                   # 35 memorie strutturate (profilo, feedback, progetti)
├── MEMORY.md              # indice memorie (sempre in context)
├── graphify-out/          # knowledge graph delle memorie (143 nodi, 12 comunità)
│   ├── graph.json
│   ├── graph.html         # visualizzazione interattiva
│   ├── GRAPH_REPORT.md    # report audit
│   └── wiki/index.md      # wiki navigabile da agenti
└── transcripts/           # 360+ sessioni Claude Code dal 2026-05-08
    ├── index.json         # indice rapido (data, progetto, anteprima, resume cmd)
    └── YYYYMMDD_HHMM_project_sessionid.md
```

## Navigare le memorie con graphify

Il grafo copre i 35 file memoria (profilo, feedback, progetti).

```bash
# Da qualsiasi directory:
cd ~/Documents/SecondBrain/🧠\ Claude\ Memory

graphify query "WhyPost"           # trova tutto sul progetto
graphify path "Edoardo" "CLACK"    # relazione tra due concetti
graphify explain "BotFace"         # spiegazione approfondita
```

- Per overview broad: leggi `graphify-out/wiki/index.md`
- Dopo aver salvato nuove memorie: `graphify update .` (nessun costo API)

## Cercare nelle sessioni passate

```bash
# Indice veloce (JSON, 360 sessioni):
python3 -c "
import json
from pathlib import Path
idx = json.loads(Path('$HOME/Documents/SecondBrain/🧠 Claude Memory/transcripts/index.json').read_text())
results = [(v['date'], v['project'], v['preview'], v['resume']) for v in idx.values() if 'KEYWORD' in v['preview'].lower()]
for d,p,prev,cmd in sorted(results)[-10:]:
    print(f'[{d}] {p}: {prev[:60]}')
    print(f'  → {cmd}')
"

# Grep full text:
grep -r "remotion fix" ~/Documents/SecondBrain/🧠\ Claude\ Memory/transcripts/ -l

# Riprendere una sessione specifica:
claude --resume SESSION_ID
```

## Sync automatico

- **Stop hook attivo**: ogni sessione viene salvata automaticamente alla fine
- Sync manuale: `python3 ~/.claude/scripts/sync_transcripts.py`
- Backfill tutto: `python3 ~/.claude/scripts/sync_transcripts.py --all`
