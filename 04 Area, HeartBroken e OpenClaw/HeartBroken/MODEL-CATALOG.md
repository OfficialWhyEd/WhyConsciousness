# MASTER MODEL CATALOG - API STUDIO

## Routing & Fallback Logic
L'agente (Heartbroken) utilizzerà questa gerarchia per prevenire `429 Rate Limit`.

### 1. Workhorse (Default)
- **Gemini 3.1 Flash Lite**
  - **TPM:** 250k | **RPD:** 500
  - **Uso:** Interazione generale, chat, comandi rapidi.

### 2. Trincea (Fallback Prioritario)
- **Gemini 2.5 Flash**
  - **TPM:** 250k | **RPD:** 20
  - **Uso:** Backup immediato se il 3.1 satura.

### 3. Riserva Tattica (Stabilità)
- **Gemma 3 (1B/4B/12B/27B)**
  - **RPD:** 14.4k
  - **Uso:** Task di background, elaborazione batch, dove serve alta affidabilità e non serve multimodalità spinta.

### 4. Risorsa Illimitata (Speciale)
- **Gemini 2.5 Flash Native Audio Dialogue**
  - **TPM:** 1M | **RPD:** Illimitato
  - **Uso:** Task vocali o flussi di dialogo a bassa latenza.

---

## Regole Operative
1. **Saturazione:** Se un modello scende sotto il 15% di capacità residua (stimata), switch automatico.
2. **Task Pesanti:** Se la richiesta implica > 50k token, routing diretto su `Gemma 3` (se testuale) o sub-agente.
3. **Monitoraggio:** Utilizzo `model-usage` a ogni ciclo per aggiornare il peso del carico in memoria.
