---
name: Bibbia Design Skills — 5 Framework AI per Claude Code
description: Piano di integrazione dei 5 framework di design per agenti AI. Sequenza operativa obbligatoria, anti-pattern da evitare, comandi chiave e dials di calibrazione.
type: reference
originSessionId: cbead309-3cca-495c-8afe-70c0bef7a2fc
---
## I 5 Strumenti — Tassonomia

| Strumento | GitHub | Ruolo |
|-----------|--------|-------|
| **Impeccable** | pbakaus/impeccable | Audit, validazione, sviluppo iterativo browser-live. 10k+ stars. |
| **Taste Skill** | Leonxlnx/taste-skill | Vincoli anti-slop via dials numerici (8/6/4 default). |
| **Awesome DESIGN.md** | VoltAgent/awesome-design-md | 55+ sistemi di design reali (Stripe, Vercel, Linear, Notion) in Markdown. |
| **Skill UI** | amaancoderx/npxskillui | CLI estrazione token design da URL/locale, zero API, zero token cost. |
| **UI UX Pro Max** | nextlevelbuilder/ui-ux-pro-max-skill | Database: 67 stili, 161 palette, 57 font pairing, 99 UX guidelines, 25 chart types. |

---

## Piano di Esecuzione — 5 Fasi OBBLIGATORIE (in ordine)

```
FASE 1 → Skill UI          : estrazione token visivi senza API
FASE 2 → Awesome DESIGN.md : definire brand/sistema visivo
FASE 3 → UI UX Pro Max     : stile + palette + checklist stack
FASE 4 → Taste Skill       : vincoli anti-slop + dials
FASE 5 → Impeccable        : sviluppo, audit, validazione live
```

**Regola token**: non attivare tutti simultaneamente — rimuovere dal contesto le fasi precedenti appena acquisita la struttura.

---

## Taste Skill — Dials Default (8 / 6 / 4)

- **DESIGN_VARIANCE = 8** → layout asimmetrici, griglie sovrapposte, no centrato
- **MOTION_INTENSITY = 6** → cubic-bezier fluide, no React state per animazioni continue
- **VISUAL_DENSITY = 4** → layout arioso, spazio generoso

Varianti: `soft-skill` (caldi, spaziosi), `minimalist-ui` (editoriale, bento flat), `industrial-brutalist-ui` (Swiss type, contrasti netti), `full-output-enforcement` (no troncamenti).

---

## Anti-Pattern — Mappatura Direttive (VIETATI)

| Dominio | Vietato | Obbligatorio |
|---------|---------|--------------|
| Tipografia | Arial, Inter, Roboto. Serif italic grandi come H1 | Scale fluide `clamp()`, ratio ≥ 1.25 |
| Colore | `#000000` puro, palette viola/neon, glow esterni | Neutrali tintati verso brand, OKLCH, chroma 0.005–0.01 |
| Layout | 3-column grids uguali, nested cards | Strutture asimmetriche, bento, zig-zag 2col, horizontal scroll |
| Movimento | Bounce/elastic, animare width/height/padding | `transform` + `opacity` solo, curve expo |
| Responsive | `height: 100vh` | `min-height: 100dvh` obbligatorio |

---

## Comandi Operativi

### Skill UI
```bash
skillui --url https://linear.app --output ./design-systems/linear
skillui --path ./src/legacy-app --output ./design-systems/legacy
```

### Awesome DESIGN.md
```bash
curl -O https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<site>/DESIGN.md
# Posizionare DESIGN.md nella radice del progetto
```

### UI UX Pro Max
```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "query progetto" --design-system -p "NomeProgetto"
```

### Taste Skill
```
Carica "design-taste-frontend": DESIGN_VARIANCE=8, MOTION_INTENSITY=6, VISUAL_DENSITY=4
Attiva "full-output-enforcement"
```

### Impeccable
```bash
/impeccable craft "componente"          # pianifica + implementa
/impeccable critique "./componente.tsx" # revisione euristica UX
/impeccable audit "./componente.tsx"    # a11y + mobile + performance
/impeccable polish "./componente.tsx"   # rifinitura finale
/impeccable live                        # modifica real-time browser
/impeccable live status                 # stato sessione
/impeccable live resume                 # ripristino dopo crash
/impeccable live complete               # accetta modifiche
/impeccable pin audit                   # scorciatoia permanente
/impeccable pin polish
```

---

## Installazione

```bash
npm install -g skillui                                    # Skill UI
npm install -g uipro-cli && uipro init --ai claude        # UI UX Pro Max → .claude/skills/ui-ux-pro-max/
npx skills add Leonxlnx/taste-skill --skill "design-taste-frontend"  # Taste Skill
npx skills add pbakaus/impeccable                         # Impeccable → ~/.claude/
```

---

## Principio Chiave

> I 5 framework vanno usati **in sequenza**, non tutti insieme. Ogni fase costruisce sulla precedente. L'ordine non è suggerito — è obbligatorio per non saturare il contesto e prevenire allucinazioni estetiche da direttive contrastanti.
