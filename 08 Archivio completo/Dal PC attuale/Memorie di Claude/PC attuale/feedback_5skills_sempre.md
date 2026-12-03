---
name: 5 skill UI in parallelo — sempre
description: Edoardo vuole che vengano usate TUTTE le skill UI in parallelo per ogni task di design/UI — dal 2026-07-18 l'arsenale è salito a 10 (vedi designo)
type: feedback
originSessionId: 2d4606fd-cd56-4bab-8a2e-968440ac4027
modified: 2026-07-18T21:03:47.823Z
---
Quando si lavora su qualsiasi task di design o UI per Edoardo, usare SEMPRE tutte e 5 le skill seguenti in parallelo (leggere i loro SKILL.md e applicarne le regole contemporaneamente):

1. **Impeccable** — `~/.claude/skills/impeccable/` — design system universale, craft/bolder/audit/animate
2. **Taste Skill** — `~/.claude/skills/taste-skill/` — anti-slop framework, DESIGN_VARIANCE:8, AI Tells da evitare
3. **Awesome DESIGN.md** — `~/.claude/skills/awesome-design-md/` — 73 DESIGN.md curati (Cursor, Linear, Apple, Tesla…)
4. **SkillUI** — `~/.claude/skills/skillui/` — reverse-engineer design system da URL/repo
5. **UI UX Pro Max** — `~/.claude/skills/banner-design/`, `brand/`, `design-system/` — token system, color palettes, font pairings

**Why:** Edoardo ha detto esplicitamente "ricordati sempre che devi usare sempre tutte queste skill in parallelo" e "devi usarne una per ogni repository". Non usarle tutte è considerato un errore grave.

**How to apply:** Leggere tutti i SKILL.md pertinenti prima di iniziare qualsiasi lavoro UI. Applicare le regole di ogni skill contemporaneamente al design. Non è opzionale, è obbligatorio su ogni progetto UI.

**AGGIORNAMENTO 2026-07-18:** l'arsenale è salito da 5 a **10 skill** con le 5 nuove installate (richiesta esplicita di Edo): **GSAP** ufficiale (gsap-core/scrolltrigger/timeline/react/plugins/performance/utils), **Three.js** (threejs-*), **design-dna** (clona il gusto di un sito di riferimento), **motion-design** (LottieFiles ufficiale), **Genjutsu** plugin (`/genjutsu:cast` + `/genjutsu:paint`, ex creative-excellence). Le 10 sono cablate nelle fasi dell'agente [[project-designo-agent]] (`~/.claude/agents/designo.md`): design-dna in ingesta, motion-design+GSAP nella fase animate, threejs-* per il 3D, genjutsu nel quality loop finale.
