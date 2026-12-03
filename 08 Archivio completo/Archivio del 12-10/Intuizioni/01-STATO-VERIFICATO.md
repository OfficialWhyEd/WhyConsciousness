# Stato verificato del progetto Why

Data verifica: 28/09/2026.

## Completato

- Specifica canonica creata in `C:/Users/[utente]\AI-LOCALE\00-SPECIFICA.md`.
- Progetto registrato nella lista condivisa come voce 265.
- Benchmark locale della baseline Qwen3.6 35B A3B Q4_K_M completato.
- Architettura scelta: Hermes, Hermes Desktop, Telegram e LM Studio.
- Corpus candidato e strategia di apprendimento definiti.
- Regola nome corretta: `Why` attaccato al nome del modello base, per esempio `WhyOrnith`. Base, Soul e Align sono soltanto fasi tecniche interne.
- Shortlist aggiornata: Ornith 1.5 35B A3B, Gemma 4 26B A4B, Qwen3.8 27B e Ornith 1.5 9B.
- LM Studio, Bionic, lms, llama e llmster verificati spenti al termine del controllo.

## Non completato

- Hermes 0.21.5 e Hermes Desktop non sono installati.
- Telegram non e configurato e non e stato provato da iPhone.
- Ornith, Gemma 4 e Qwen3.8 non sono scaricati ne benchmarkati sul PC.
- La dicitura Ornith 2 non e stata identificata nel catalogo live. Le fonti ufficiali indicano Ornith 1.5 come ultima release pubblica.
- Il corpus del PC non e ancora inventariato, deduplicato o indicizzato.
- I transcript Claude Code e le chat ChatGPT non sono ancora trasformati in dataset.
- La genealogia 20c, 22b e successiva non e ancora ricostruita con evidenze complete.
- SOUL, memoria condivisa e profili Porporino, Heartbroken, Area, Cave Girl e Grokka non sono ancora costruiti in Hermes.
- Nessun LoRA, QLoRA, continued pretraining o preference tuning di Why e stato eseguito.
- Gli strumenti Claude, Codex e OpenClaw non sono ancora importati o verificati in Hermes.
- Avvio e spegnimento automatici non sono ancora costruiti e provati con Valorant.
- La continuita tra Hermes Desktop, Telegram, LM Studio e telefono non e ancora provata.

## Problemi trovati

- La versione Hermes annotata in precedenza, 0.21.3, era superata. La stabile corrente verificata e 0.21.5.
- La configurazione LM Studio ha `logSensitiveData` attivo. Va disattivato mediante impostazione supportata prima di usare documenti personali.
- Aprire LM Studio non avvia automaticamente il server, perche `autoStartOnLaunch` e falso. Il caricamento JIT e attivo.
- Chiudere soltanto la finestra puo non essere una prova sufficiente di spegnimento. La verifica finale deve controllare processi, server e modello.

## Verdetto

Il progetto e stato progettato e registrato, ma l'ambiente operativo Why non e ancora costruito. Non va dichiarato finito.
