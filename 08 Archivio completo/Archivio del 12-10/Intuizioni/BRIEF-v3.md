# BRIEF — Gioco RPG Sandbox AI-Native
## v3.0 — Edizione Evoluta

**Autore:** Edo (WhyEd)
**Cosa cambia da v2:** combattimento riscritto da zero (era troppo semplice), ricerca completa GitHub + Hugging Face, sette nuovi sottosistemi, vantaggio competitivo identificato.
**Nota Giocher:** supersede `giocher/BRIEF-v2.md`. Va letto insieme a `doc5-postilla-mondo-adattivo.md` e `doc6-telefono-social-npc.md`. ⚠️ Manca il "Documento 4" (economia/matchmaking/ladder/thread narrativi), citato ma non ancora fornito.

---

# PARTE I — CORREZIONE: IL COMBATTIMENTO

## Cosa era sbagliato in v2
"Combattimento a dadi stile Baldur's Gate, non complesso" descriveva il **metodo di risoluzione**, non il **sistema**. Il dado è il **substrato di risoluzione**. Il sistema sono i *layer* che decidono cosa il dado sta risolvendo, quando, e con quali conseguenze. Un tiro senza layer sopra è una slot machine.

## Il combattimento vero: 8 layer sovrapposti
1. **Economia delle azioni** — punti azione per turno; attaccare/riposizionarsi/supportare scelte realmente concorrenti.
2. **Velocità come costo** — ogni azione ha una sua velocità; scegli fra agire *presto* o *forte*. L'iniziativa non è un tiro unico iniziale.
3. **Momentum / risonanza** — le azioni concatenate accumulano momentum. Twist: anche i fallimenti generano momentum, i critici possono costarlo. Ogni turno resta interessante.
4. **Ferite a soglie, non pool di HP** — fasce (lieve/grave/critica) con penalità proprie → ritirata e triage diventano mosse valide.
5. **Posizione e spazio** — fiancheggiamento, altura, copertura, distanza. Anche a zone, ma deve esistere: senza spazio non c'è manovra.
6. **Reazioni e interruzioni** — qualcosa da fare anche fuori dal proprio turno (contrattacchi, parate, follow-up). Da limitare per non creare paralisi.
7. **Telegraph → counterplay** — ogni pre-attacco è informazione leggibile. L'animazione È il canale che comunica la finestra di risposta. Qui estetica = meccanica.
8. **Obiettivi oltre gli HP** — pressione temporale, obiettivi ambientali, minions. Antidoto a stallo difensivo e boss-spugna.

## Integrazione col resto del gioco
- **Famigli/creature** = combo partner (chain effect giocatore↔creatura); le gare Palworld sono un secondo dialetto delle stesse regole.
- **Creazione oggetti (Scribblenauts)**: l'oggetto AI entra in combattimento con proprietà derivate semanticamente (pesante→lento ma stagger alto; affilato→ignora armatura). Qui la creatività diventa potenza tattica — cosa che nessun RPG classico fa.
- **Evoluzione**: non "+2 danno" ma **nuovi verbi** (reazioni, manovre momentum, soglie).

## Anti-pattern
| Sintomo | Causa | Rimedio |
|---|---|---|
| Il combattimento trascina | Troppe opzioni | Sfoltire, azioni di default |
| Turni lenti | Aritmetica a più passaggi | Target number unico, modificatori precalcolati |
| Stallo difensivo | Solo HP come obiettivo | Obiettivi + pressione temporale |
| Saturazione difensiva | Difesa scala troppo | Le parate non annullano mai del tutto |

---

# PARTE II — IL VANTAGGIO COMPETITIVO: MUSICA ADATTIVA GENERATIVA
Edo è **audio engineer/producer (London School of Sound)**. In v2 la musica mancava — l'errore più grande. Modello: **No Man's Sky** (centinaia di frammenti piccoli isolati, ricombinati per regole legate agli eventi, scelte stocastiche). È la visione di mondo stocastico applicata all'audio, con competenze che Edo ha già.

**Perché è il fossato:** ogni altro indie AI-native mette musica di stock; Edo produce **stem originali** + il sistema di ricombinazione (nessuna licenza, suono suo). La musica reattiva si sente al primo secondo (gli NPC intelligenti dopo 10 min). Con un LLM come direttore d'orchestra → oltre lo stato dell'arte.

```
Stem prodotti da Edo (layer: ritmo / armonia / lead / tensione / ambiente)
  → Regole di ricombinazione legate agli eventi di gioco
  → AI Director (densità, tensione, transizioni per contesto/ritmo narrativo/performance)
  → Crossfade / stinger / quantizzazione al beat
```
Aggancio col combattimento: momentum alto → entra il lead; soglia critica → l'armonia si abbassa. **Meccanica e musica sullo stesso segnale.**

---

# PARTE III — LO STACK COMPLETO

## A. Cognizione NPC — architettura a 3 livelli
Errore da evitare: LLM per ogni decisione (costoso, lento, incoerente).
```
L3 — LLM (WhyChat: Groq+Gemini): dialogo, intenzione, missioni, personalità. Freq bassa, costo alto, qualità unica.
L2 — Planner simbolico (GOAP): "fame→cerco cibo→cucino→mangio". L'LLM fissa gli OBIETTIVI, il planner la SEQUENZA. Deterministico, gratis, debuggabile.
L1 — Behavior Tree / Utility AI: reazioni immediate (schiva, saluta, fugge). Ogni frame, costo zero.
```
Repo: `bitbrain/beehave` (3193⭐ MIT BT), `linkdd/aitoolkit` (524⭐ MIT), `luxkun/ReGoap` (1106⭐ Apache-2 GOAP), `victorb/dogoap` (194⭐ MIT), `active-logic/xgoap` (76⭐ MIT).

## B. Memoria persistente
Senza memoria è un chatbot con un cappello. Reimplementare sopra Capybara ciò che AI Town aveva.
Repo: `LycheeMem/LycheeMem` (1163⭐ Apache-2), `TIMAN-group/PlugMem` (164⭐ Apache-2, ICML 2026), `IAAR-Shanghai/Awesome-AI-Memory` (1101⭐), `TeleAI-UAGI/Awesome-Agent-Memory` (555⭐).
**Design:** soul-file `.md` = identità immutabile; memoria = vissuto mutabile. Due cose separate. Il soul-file non va riscritto dagli eventi — affiancato da ricordi indicizzati.

## C. Generazione del mondo
**Wave Function Collapse** (coerenza locale garantita): `BorisTheBrave/DeBroglie` (518⭐ MIT), `krychu/wfc` (366⭐), `AlexeyBond/godot-constraint-solving` (455⭐ MIT). Anche `AsPJT/DungeonTemplateLibrary` (1448⭐ BSL), `marukrap/ProceduralMapGenerator` (219⭐ MIT), `Valkryst/VNameGenerator` (94⭐). Paper: *PCG in Games: Survey with LLM Integration* (arXiv 2410.15644).
**Divisione:** WFC genera la **struttura** (deterministica, gratis); l'LLM genera il **significato** (perché il villaggio è qui, chi ci vive).

## D. Pipeline asset AI — Hugging Face (genera nello stile dell'anchor, non solo rimescola)
| Modello | Cosa fa | Nota |
|---|---|---|
| `Limbicnation/pixel-art-lora` | LoRA su FLUX.2-klein-4B, sprite pixel, bg trasparente, 4 step | Sorgenti CC0, sicuro commerciale. Il più pulito legalmente |
| `styly-agents/Wan2-2-pixel-animate` | Anima sprite statici (img→video) | Il pezzo mancante per "animazioni pro" |
| `nerijs/pixel-art-xl` | SDXL+LCM, 8 step | Veloce, maturo |
| `prithivMLmods/Qwen-Image-2512-Pixel-Art-LoRA` | Qwen-Image base | Buona resa |
| `UmeAiRT/FLUX.1-dev-LoRA-Modern_Pixel_art` | Pixel art moderna | Vicino al "kawaii ma serio" |
| `gokaygokay/Flux-2D-Game-Assets-LoRA` | Asset 2D generici | Props |
| `Limbicnation/pixel-art-character` (dataset) | 500 sprite | Per addestrare il TUO stile |
**Salto x50:** dataset del proprio anchor style + LoRA proprio → la regola "un solo stile" diventa un **generatore**: ogni asset nasce coerente = mondo infinito senza look da asset-flip.
**Sequenza:** anchor pack (itch.io) → dataset → LoRA custom → generazione → `Wan2-2-pixel-animate` → ripasso Aseprite.

## E. Voce degli NPC
| Modello | Licenza | Perché |
|---|---|---|
| **Kokoro-82M** | Apache-2 | Gira su CPU, 54 voci/8 lingue, > real-time. Il default. Non clona |
| **Chatterbox** | MIT | Clona da ~5s, controllo emotivo, batte ElevenLabs in blind test. Per protagonisti |
| **Qwen3-TTS** | — | Direzione in linguaggio naturale, 97ms, serve GPU NVIDIA ≥6GB |
| Piper | GPL | CPU-only estremo, NPC di sfondo |
⚠️ Trappole: Voxtral CC-BY-NC (non commerciale); Fish Audio S2 Pro commerciale a pagamento. **Leggere la licenza, non la landing page.**
Architettura: Kokoro 90% del mondo + Chatterbox per chi conta. Ogni soul-file dichiara la sua voce.

## F. Architettura tecnica
**ECS** (l'ereditarietà OO collassa entro il primo mese): `hmans/miniplex` (1036⭐ MIT TS), `esengine/esengine` (896⭐ MIT TS), `pmndrs/koota` (704⭐ ISC), `fritzy/ape-ecs` (313⭐ MIT).
**Motore:** Capybara (MIT, agent-native) base; `Erodenn/godot-mcp-runtime` percorso alternativo.

---

# PARTE IV — ARCHITETTURA COMPLETA
```
PRESENTAZIONE: Capybara 2.5D · sprite da LoRA custom + Wan2.2 · musica adattiva a stem (di Edo) · voce Kokoro+Chatterbox
GIOCO: combattimento 8 layer · creature=combo partner · oggetti evocati con proprietà semantiche · economia/skin/evoluzione come nuovi verbi · ECS (miniplex)
COGNIZIONE: L3 LLM WhyChat · L2 GOAP · L1 BT/utility · memoria persistente · soul-file=identità, memoria=vissuto
MONDO: WFC→struttura, LLM→significato · AI Director → tensione/ritmo/musica/eventi · SDK multiplayer Capybara
```
**L'AI Director unifica tutto:** legge lo stato di mondo e partita e regola insieme difficoltà, densità eventi, layer musicali, tono NPC. Un cervello, quattro uscite. È perché il gioco sembrerà *diretto* e non *casuale* — la differenza fra stocastico e sciatto.

---

# PARTE V — RISCHI
| Rischio | Gravità | Mitigazione |
|---|---|---|
| Chiamare l'LLM per tutto | Alta | Architettura 3 livelli |
| Combattimento profondo ma lento | Alta | Target number unico, azioni default, limite reazioni |
| Look da asset-flip | Media | LoRA su anchor unico |
| Licenze TTS non commerciali | Media | Solo Apache/MIT: Kokoro, Chatterbox |
| Capybara abbandonato | Bassa | MIT, fork proprio |
| Scope infinito | **Molto alta** | Ordine di costruzione |
**Il rischio vero è lo scope.** Questo doc descrive 4-5 giochi. Difesa = **ordine di costruzione**: una verticale sottile e completa (un NPC, uno scontro, una traccia adattiva, un asset generato) prima di allargare. Se la verticale non emoziona, allargarla non la salva.

---

# PARTE VI — ORDINE DI COSTRUZIONE
1. Fork Capybara — gira? leggere `src/Game.ts` + `npc-primitives`
2. Un NPC vivo — soul-file + WhyChat + Kokoro. *Test: parlarci è interessante?*
3. Memoria — l'NPC ricorda l'incontro. *Test: il mondo persiste?*
4. Musica adattiva — 5 stem + regole su eventi. *Test: il mondo respira?*
5. Combattimento verticale — uno scontro con tutti gli 8 layer. *Test: si rigioca?*
6. Pipeline asset — anchor → LoRA → primo sprite generato+animato
7. GOAP — l'NPC persegue obiettivi mentre nessuno guarda
8. WFC — il mondo si estende
9. AI Director — tensione/musica/eventi su un unico segnale
10. Creature, oggetti evocati, economia — solo ora
11. Multiplayer — per ultimo
I passi 2-5 sono la verticale. Se funzionano, il resto è esecuzione. *Il bridge già avviato si aggancia al punto 2.*
