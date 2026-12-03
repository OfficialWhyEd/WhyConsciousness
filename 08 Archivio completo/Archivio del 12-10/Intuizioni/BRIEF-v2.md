# BRIEF — Gioco RPG Sandbox AI-Native

**Autore:** Edo (WhyEd) · **Versione:** 2.0 — consolidata
**Stato:** ricognizione tecnica conclusa, decisione motore in valutazione
**Nota:** questo file supersede `game-project-brief.md` (v1). La v1 resta come storico.

---

## 1. Visione
RPG sandbox multiplayer con **mondo vivo, non scriptato e stocastico**. Ogni NPC ed evento
persiste e reagisce come nel mondo reale — nessuno script fisso. Riferimenti: *Outer Wilds*
(mondo che vive per conto suo), *Red Dead Redemption* (densità e reattività). Missioni ed
eventi si rigenerano ogni giorno in autonomia. Storia infinita e personalizzata per ogni
giocatore. Mondo infinito, casa e ambiente personalizzabili.
**Scopo attuale:** progetto personale, per sé e per gli amici. **Orizzonte:** ambizione
artistica/commerciale reale → le licenze contano già oggi.

## 2. Pilastri di gioco
| Sistema | Riferimento | Nota |
|---|---|---|
| Combattimento | Baldur's Gate | A dadi, volutamente **non** complesso |
| Famigli / creature | Palworld | Gare e sfide creatura↔creatura e giocatore↔giocatore |
| Creazione oggetti | Scribblenauts | Oggetti evocati dal nulla via AI |
| Economia | — | Monete/skin, sistema molto elaborato e curato |
| Evoluzione | — | Onesta e coerente, ma audace e ambiziosa — mai timida |

Questi cinque sistemi **nessun motore esistente te li regala**. Sono la differenziazione vera:
vanno costruiti, non ereditati.

## 3. NPC vivi — architettura
- **Un file `.md` di identità/"soul" per ogni NPC** (pattern OpenClaw già in uso).
- Missioni, dialoghi e risposte variano **in base al contesto**, mai da script.
- **Tutto è interagibile:** si parla con qualsiasi cosa, non solo con gli NPC principali.
- **Multiplayer:** le risposte degli NPC sono visibili/condivise tra i giocatori presenti.
- **Reasoning:** API WhyChat — minimo 3 chiavi Groq + 2 Gemini.

**Divisione netta:** il motore fornisce il *corpo* (stato, movimento, bark, thought, rendering).
Il *cervello* è roba nostra, sulle nostre chiavi. Nessun LLM cablato dentro l'engine → zero
conflitti architetturali, zero lock-in sul reasoning.

## 4. Estetica e asset
**Direzione:** il più assurdo e d'impatto possibile con il minimo di risorse. Effetti leggeri
ma efficaci. **Kawaii ma serio e curato.** Animazioni: standard alto — telegraph/pre-attacchi,
qualità da gioco professionale. **Regola ferrea:** asset mai da zero, mai grezzi. Si cercano,
poi si rimescolano e si rivedono.

**Fonti verificate:** itch.io (primaria, sorgenti Aseprite/PSD editabili), Kenney.nl (40k+ CC0),
OpenGameArt (riserva), game-icons.net (icone UI/skill), arenahub-gg/arenahub-assets (207 CC0).
**Pack candidati:** Tiny Swords (Pixel Frog, anchor), Tiny RPG Character 01 v2 (Zerie,
telegraph-friendly), Mana Seed Character Base (modulare), Ninja Adventure, Sprout Lands.

**⚠️ Rischio:** "curato come un pro" è in conflitto con il pescare da tante fonti. Mescolare 5
stili = look da asset-flip. **Metodo corretto:** UN pack anchor pro con sorgenti editabili →
piegare tutto il resto a quello (palette Lospec + ripasso Aseprite). **Licenze:** verificare
sempre `commercial`/`resale` prima di legarsi.

## 5. Motore — ricognizione
Costruire da zero fino al baseline di ciò che esiste = mesi di **plumbing indifferenziato**
(render loop, pathfinding, SDK multiplayer, superficie API agent-friendly) senza vantaggio.

- **Capybara 2.5D** (`d-liya/capybara_2d_engine`, MIT, ~161⭐, TS): scheletro, cervelli vuoti.
  Interfaccia in un file (`src/Game.ts`), `.claude/skills`+`CLAUDE.md`+`AGENTS.md`,
  `src/npc-primitives/`, `src/sdk/` (Auth/Multiplayer/Save). *Contro:* giovane, pipeline asset
  legata a servizio hosted (aggirabile: gira standalone).
- **AI Town** (`a16z-infra/ai-town`, MIT, ~10.1k⭐): cervelli già fatti (piano/memoria vectorDB/
  conversazione). *Contro:* è simulazione non gioco; stack vincolante Convex+Pinecone+Clerk.
- **nAIVE** (`naive.dev`): AI-native completo (scene YAML diffabili, JSON-RPC, AI Director).
  *Contro decisivo:* restrizioni commerciali, MIT solo dopo 3 anni.

> **Capybara** = scheletro senza cervello · **AI Town** = cervello senza gioco · **nAIVE** =
> quasi tutto ma licenza scomoda. Nessuno offre gioco + NPC vivi insieme e senza vincoli.
> **È lì che vive il valore del bridge.**

## 6. Ricetta raccomandata
```
Capybara (fork MIT)          →  scheletro: render, movimento, pathfinding, SDK multiplayer
      +  Layer cognitivo su WhyChat   →  loop AI Town (pianifica→agisce→ricorda→conversa), riscritto
      +  Asset rimescolati            →  un anchor style, dentro src/data
      +  Sistemi proprietari          →  dadi, creature, oggetti, economia, evoluzione
```
Capybara non perché faccia di più (fa di meno) ma perché ha la *forma* e i *vincoli* giusti:
minimizza tutto **tranne il ponte**. Da nAIVE solo l'idea (scene YAML), da AI Town solo il loop.

## 7. Rischi e mitigazioni
| Rischio | Mitigazione |
|---|---|
| Capybara abbandonato | MIT → il fork è nostro per sempre |
| Dipendenza servizio asset a pagamento | Engine gira standalone |
| Look da asset-flip | Regola dell'anchor style unico |
| Licenze incompatibili col commerciale | Verifica `commercial`/`resale` |
| Deriva "costruisco tutto da zero" | Energia solo su ciò che differenzia |

## 8. Workflow
- Claude Code aggiunge migliorie **in autonomia**, senza conferma ogni volta (nativo in Capybara
  via `CLAUDE.md`+skills). **GitHub-first:** verificare sempre cosa esiste prima di costruire.

## 9. Primo passo concreto
1. Fork + clone di Capybara. 2. Far leggere a Claude Code `src/Game.ts`, `CLAUDE.md`,
`src/npc-primitives/`. 3. Scrivere il **primo soul-file NPC** che parla via WhyChat. 4. Testare
il ponte sul pezzo più importante **prima** di toccare il resto. Poi: ripresa del bridge avviato.
