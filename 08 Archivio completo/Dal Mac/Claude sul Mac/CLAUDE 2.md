# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, invoke the Skill tool with `skill: "graphify"` before doing anything else.

# SecondBrain — Memoria & Transcript

Il SecondBrain è in `~/Documents/SecondBrain/🧠 Claude Memory/`.
- **Memorie**: file `.md` nella root — profilo, feedback, progetti
- **Transcript**: `transcripts/` — tutte le conversazioni Claude Code passate, formato `YYYYMMDD_HHMM_project_id.md`
- **Grafo**: `graphify-out/graph.json` — knowledge graph queryabile

## Uso del grafo nelle sessioni
- Se `graphify-out/graph.json` esiste nella cwd del progetto corrente, usa `graphify query "<domanda>"` prima di rispondere a domande sulla codebase
- Per cercare conversazioni passate su un argomento: `graphify query "<argomento>" ` eseguito da `~/Documents/SecondBrain/🧠 Claude Memory/`
- Dopo aver salvato nuove memorie: `graphify update .` dalla directory del SecondBrain (AST-only, nessun costo API)

## Sync automatico
- I transcript vengono sincronizzati automaticamente a fine sessione via Stop hook
- Per sync manuale: `python3 ~/.claude/scripts/sync_transcripts.py`
- Per rifornire tutto: `python3 ~/.claude/scripts/sync_transcripts.py --all`
