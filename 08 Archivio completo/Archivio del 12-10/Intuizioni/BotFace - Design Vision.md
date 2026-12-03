# BotFace — Design Vision & Specifiche

> La BotFace NON è un elemento decorativo. È il volto di WhyCremisi.
> È l'interfaccia emotiva tra il plugin e l'utente. Deve VIVERE.

---

## Identità

La BotFace è il mascot, il logo animato, e l'indicatore di stato emotivo di WhyCremisi.
Quando l'AI sta pensando, la faccia riflette quello. Quando c'è un errore, lo senti.
Deve essere riconoscibile anche a 32px, ma splendente a 160px.

**Non è un chatbot avatar. È un personaggio.**

---

## 9 Stati (+ transizioni)

| Stato | Colore | Comportamento | Trigger |
|-------|--------|---------------|---------|
| `idle` | `#00E5FF` | Bob lento, ammiccamento ogni 5s, respiro | Default |
| `listening` | `#FFB000` | Occhi spalancati, bocca neutra | Input utente |
| `thinking` | `#FFB000` | Sopracciglia aggrottate, leggero lean forward | `ai.prompt` |
| `typing` | `#00E5FF` | Bocca apre/chiude rapido, occhi aperti | `ai.stream` |
| `success` | `#00FFaa` | Occhi grandi, sorriso ampio, brief glow burst | `ai.response` completato |
| `error` | `#DC143C` | Occhi abbassati, glitch flash, frown | `plugin.error` |
| `loading` | `#00E5FF` | Occhi piatti/mezzi chiusi, scanline | Init |
| `advisory` | `#FFB000` | Sopracciglio alzato (asimmetrico) | Advisory card |
| `sad` | `#4169E1` | Tutto abbassato, movimento lentissimo | Connessione persa |

---

## Livelli di Animazione

### Livello 1 — Sempre Attivo (biologico)
- **Bob verticale:** `y: [0, -3, 0]` ogni 4 secondi, ease: easeInOut
- **Respiro:** `scale: [1, 1.018, 1]` ogni 3.5 secondi, ease: easeInOut
- → Questi due in combinazione danno l'effetto di un essere che respira e fluttua

### Livello 2 — Stato Passivo (idle)
- **Eye blink:** ogni 5 secondi, occhi si appiattiscono per 0.1s (path flattening)
- **Micro-saccade:** piccoli drift casuali dei "pupille" interiori (±1.5px, lenti)
- **Glow corona:** pulse lentissimo del drop-shadow (opacity 0.4→0.8→0.4 su 4s)

### Livello 3 — Stato Attivo (thinking/typing/listening)
- **Glow intenso:** drop-shadow spread aumenta (12px→20px→12px su 1s)
- **Colore corona:** cambia con lo stato
- **Path morphing:** occhi e bocca si trasformano con spring physics
- **Scan ring:** anello sottile che si espande outward e svanisce (su cambio stato)

### Livello 4 — Stato Estremo (error/success)
- **Error:** glitch flash — brief translateX(±3px) + opacity flash, colore cremisi intenso
- **Success:** burst di luce — glow esplode a 30px poi torna a 12px in 0.8s

---

## Specifiche SVG

### Struttura attuale
```svg
<motion.svg viewBox="0 0 100 100">
  <motion.path d={paths[state].l} />  ← occhio sinistro
  <motion.path d={paths[state].r} />  ← occhio destro
  <motion.path d={paths[state].m} />  ← bocca
</motion.svg>
```

### Struttura target (enhanced)
```svg
<motion.svg viewBox="0 0 100 100">
  <!-- Glow corona rings (expand on state change) -->
  <motion.circle r="42" /> ← scan ring
  <motion.circle r="45" /> ← corona ring

  <!-- Eyes with pupils -->
  <motion.path d={paths[state].l} />  ← eye arc sinistro
  <motion.circle cx={...} cy={...} r="3" />  ← pupilla sinistra
  <motion.path d={paths[state].r} />  ← eye arc destro
  <motion.circle cx={...} cy={...} r="3" />  ← pupilla destra

  <!-- Mouth -->
  <motion.path d={paths[state].m} />
</motion.svg>
```

---

## Dimensioni e Posizionamento

| Contesto | Dimensione | Note |
|---------|-----------|------|
| Header (top bar) | `w-10 h-10` (40px) | Sempre visibile, accompagna il brand |
| AI message bubble (last) | `w-16 h-16` (64px) | Attuale — va bene |
| AI message bubble (storia) | `w-8 h-8` (32px) | Placeholder ridotto |
| Futuro: AI panel dedicato | `w-32 h-32` (128px) | Centro del pannello AI |

---

## Interazione con il Bridge

```javascript
// Mapping automatico nel bridge
if (type === 'ai.prompt') setBotState('thinking')
if (type === 'ai.stream') setBotState('typing')
if (type === 'ai.response') → success, poi idle dopo 2s
if (type === 'plugin.error') → error, poi idle dopo 3s
```

Il bridge espone anche `whycremisi.setBotState(state)` per controllo manuale.
L'evento custom `whycremisi-botstate` su `window` permette a React di ascoltare.

---

## Estetica Target

- **Stile:** Ologramma 2D — flat, luminoso, con riflessi interiori
- **Non** cartoonish, non realistico — simbolico e tecnico
- **Luce:** sempre come se illuminata dall'interno
- **Colore:** monocromatico per stato (tutto il volto è un colore) — uniformità cromatica
- **Texture:** niente — solo path SVG e glow CSS
- **Feel:** come un display CRT che mostra una faccia schematizzata

---

## Riferimenti visivi
- TRON Legacy — linee di luce su sfondo nero
- Daft Punk robot faces — meccanico ma con personalità
- HAL 9000 — un occhio che comunica tutto
- Faces di Radiohead OK Computer artwork — geometrie semplici, emotivamente potenti

---

*Documento: Heartbroken-Claude | 09/05/2026*
