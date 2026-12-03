# Aggiornamento richiesto: agente locale personale

Il 28/09/2026 Whyed ha approvato l'architettura Hermes + LM Studio per costruire un agente locale personale con Telegram/iPhone, SOUL, memoria, strumenti, sicurezza e miglioramento continuo tramite Codex e Claude.

Baseline attuale: Qwen3.6 35B A3B Q4_K_M. Candidato da valutare con lo stesso benchmark: Ornith 1.5 35B A3B Q4_K_M.

Fonti da integrare senza modificarle: vecchio OpenClaw Heartbroken, WhyChat, iWhy, archivio ChatGPT, memorie Claude e Codex. La presunta 22b non era una versione reale; la continuita concreta parte dalla 20c e trasforma memoria a nodi, reward del richiamo, scansione dell'output, subconscio e sintesi notturna in componenti verificabili.

La specifica canonica condivisa e in `C:/Users/[utente]\AI-LOCALE\00-SPECIFICA.md`. La voce 140 di E:\Lavori tiene lo stato condiviso con Claude.

Sicurezza iniziale: LM Studio su localhost, un modello e una richiesta alla volta, Telegram autorizzato solo per Whyed, approvazione manuale per azioni pericolose, nessun accesso automatico alle chiavi, ogni importazione prima in dry-run e con backup.
