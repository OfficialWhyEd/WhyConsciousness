# WhyCremisi — Design System

> Osservazioni di design ad alto livello. Questo documento guida ogni decisione visiva del plugin.

---

## Filosofia Visiva

WhyCremisi non è un plugin tradizionale. È un **sistema di controllo industriale per la musica** — come una console di controllo di una centrale nucleare o un terminale militare, ma per l'audio. Ogni elemento visivo deve comunicare:

- **Precisione** → ogni numero deve sembrare importante
- **Potenza latente** → il sistema sa cose che tu non sai ancora
- **Calore industriale** → non è freddo come un DAW generico, ha personalità
- **AI come entità** → la faccia (BotFace) non è una UI element, è un interlocutore

---

## Palette Cromatica

### Colori Fondamentali
| Nome | Hex | Ruolo |
|------|-----|-------|
| **Cremisi** | `#DC143C` | Azione primaria, alert, identità brand |
| **Amber** | `#FFB000` | Dati attivi, telemetria, testo secondario |
| **Bg Dark** | `#0d0d0d` | Background principale |
| **Bg Panel** | `#131313` | Panel, sidebar |
| **Bg Card** | `#1a1a1a` | Card, elementi rialzati |
| **Border** | `#222222` | Separatori, bordi |
| **Text** | `#e5e2e1` | Testo principale (leggermente warm) |
| **Muted** | `#4d4d4d` | Testo secondario, icone inattive |

### Colori Stato (BotFace e alerts)
| Stato | Colore | Significato |
|-------|--------|-------------|
| idle | `#00E5FF` (cyan) | Sistema pronto, neutro |
| listening | `#FFB000` (amber) | Attenzione attiva |
| thinking | `#FFB000` (amber) | Elaborazione |
| typing | `#00E5FF` (cyan) | Output in corso |
| success | `#00FFaa` (verde) | Completato con successo |
| error | `#DC143C` (cremisi) | Errore critico |
| loading | `#00E5FF` (cyan) | Caricamento |
| advisory | `#FFB000` (amber) | Suggerimento AI |
| sad | `#4169E1` (blu) | Stato neutro/basso |

### Osservazione Chiave
Il contrasto cremisi/amber è deliberato: **cremisi = sistema/macchina**, **amber = dati/output**. Non mescolarli nello stesso contesto — cremisi per azioni strutturali, amber per informazioni dinamiche.

---

## Tipografia

- **Font principale:** Space Grotesk (Google Fonts)
  - Carattere tecnico ma caldo, non freddo come Roboto Mono
  - Uppercase + letter-spacing 0.1em per label tecnici
  - Weight: 300 (dati), 400 (testo), 700 (label), 900 (titoli)
- **Font secondario (codice/dati):** `monospace` (system)
  - Per valori numerici, indirizzi OSC, codice

### Gerarchia Tipografica
```
WHYCREMISI            → 20px black uppercase cremisi    (brand)
AI COMMAND CONSOLE    → 10px bold amber tracking-widest (panel header)
AI_TELEMETRY_ENGINE   → 11px bold amber tracking-tighter (messaggio header)
Testo normale         → 14px e5e2e1                    (contenuto)
[--:--:--] STATUS     → 10px mono                      (system log)
SR: 96kHz             → 10px mono amber                (dati tecnici)
```

---

## Layout

### Struttura Griglia
```
┌─────────── HEADER (48px) ──────────────┐
│ Brand | Nav | Telemetria | Status       │
├──────┬──────────────────────┬──────────┤
│      │                      │          │
│SIDE  │  AI CONSOLE (9/12)   │  RACK    │
│BAR   │  ← chat, messaggi →  │ (3/12)   │
│(80px)│                      │          │
│      ├──────────────────────┴──────────┤
│      │   VECTOR SCOPE (full width)     │
└──────┴─────────────────────────────────┘
        FOOTER (40px) — LUFS, PEAK, RMS
```

### Principi Layout
- **Overflow hidden** — niente scrollbar esterne, solo internal scroll dove necessario
- **Griglia 12 colonne** — flessibile ma rigida nelle proporzioni
- **Z-index coerente:** overlay CRT=100, sidebar=40, header=50, main=10
- **Gap minimi** — `1px` tra celle per effetto rack hardware

---

## Effetti Visivi

### CRT Overlay
```css
background: linear-gradient(rgba(18,16,16,0) 50%, rgba(0,0,0,0.1) 50%),
            linear-gradient(90deg, rgba(255,0,0,0.02), rgba(0,255,0,0.01), rgba(0,0,255,0.02));
background-size: 100% 3px, 3px 100%;
pointer-events: none; z-index: 100;
```
Effetto scanline CRT — dà profondità e senso di "schermo fisico". Deve essere sottile, non kitsch.

### LED Glow
- Red active: `box-shadow: 0 0 8px #DC143C, 0 0 2px #DC143C inset`
- Amber active: `box-shadow: 0 0 8px #FFB000, 0 0 2px #FFB000 inset`

### Advisory Card (breathe)
Il card advisory "respira" — `border-color` e `box-shadow` oscillano tra opaco e vivido ogni 3 secondi. Questo indica un'urgenza soft: l'AI sta aspettando la tua risposta.

### Terminal Cursor
Cursore `8px × 14px` amber con `blink 1s step-end infinite` — reminiscenza dei terminali anni '80 ma contestualizzato nel design moderno.

### Glitch Animation
`digital-glitch` — micro-spostamento orizzontale ±2px su hover. Per elementi interattivi che "reagiscono" al tocco.

---

## Linguaggio Visivo dei Dati

### Valori Numerici
- I numeri devono sembrare **letti da sensori**, non impostati dall'utente
- Formato: `72.5` non `72.5%` — l'unità va vicino, separata (`DRIVE`)
- Sempre uppercase per le label: `GAIN`, `DRIVE`, `LUFS`

### Barre / Meter
- Background `#1a1a1a`, fill con gradiente o colore piatto
- Transizione `ease-out` su 1 secondo per valori live
- Peak indicators: cambiano colore (amber→cremisi) quando oltrepassano soglia

### Advisory Format
Il pannello advisory è il pezzo più complesso visivamente:
- Bordo cremisi che respira (breathe animation)
- Hex codes decorativi (`0x45`, `0xFF`) come rumore visivo — danno senso di profondità tecnica
- Mini bar chart nell'angolo (decorativa, non funzionale)
- Pulsante azione principale: cremisi pieno → su hover diventa **bianco con testo cremisi** (inversione)

---

## Interazione

### Hover States
- Elementi interattivi: `transition-colors 150ms` (niente jank)
- Scale: `whileHover={{ scale: 1.02-1.05 }}` — sottile, non esagerato
- Tap: `whileTap={{ scale: 0.95 }}` — feedback immediato

### Disabled States
- `opacity: 0.5` + `cursor-not-allowed`
- Input terminale: disabilitato durante thinking/typing — placeholder dice "PROCESSING..."

### Connection Status
- Tre stati: CONNECTED (verde + glow), CONNECTING (amber + pulse), DISCONNECTED (cremisi + glow)
- Mostrato sia in header che in footer (ridondanza intenzionale — è info critica)

---

## Cosa NON Fare

- ❌ Non usare rounded corners — questo è hardware industriale
- ❌ Non usare shadow morbide (box-shadow diffuso) — solo glow LED netti
- ❌ Non mescolare font — solo Space Grotesk + monospace
- ❌ Non usare colori pastello o grigi medi — contrasto alto sempre
- ❌ Non animare tutto — solo quello che ha senso funzionale
- ❌ Non usare emoji nell'UI
- ❌ Non mettere testo lowercase in label tecniche

---

## Ispirazione di Riferimento

- **FabFilter Pro-Q 3** — analizzatore EQ interattivo, clean ma potente
- **iZotope RX** — UI densa di informazioni, mai caotica
- **Max/MSP** — estetica patch cable, tecnicità visibile
- **Console militari anni '80** — tasti fisici, LED, monospace
- **Bloomberg Terminal** — densità di dati, no decoration inutile

---

*Documento: Heartbroken-Claude | 09/05/2026*
