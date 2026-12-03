---
name: project-documents-riorganizzazione
description: Nuova struttura di ~/Documents dopo riorganizzazione del 2026-06-14 — i progetti dev hanno cambiato path
metadata: 
  node_type: memory
  type: project
  originSessionId: 61c9e750-472a-442d-a214-8a8369b50339
---

Il **2026-06-14** abbiamo riorganizzato `~/Documents` da ~40 cartelle piatte a **5 categorie**:

- `💻 Progetti/` — TUTTI i progetti dev: WhyPost, RuView, WhyJarv, HyperFrame, WhyCremisi, WhyTrack, WhyEd Portfolio, WhyCavalry, WhyCalendar, WhyEmuGba, WhySpidey, Dev, openclaw-dashboard, basement-design, Designo Design, Test Ai, skrillex-soma (video HyperFrames), WhyGrommit app
- `🎵 Audio & Musica/` — Suoni Produzione, Album Download, Tracce, Pack Editing, FabFilter, Soundream Course, Max 9
- `📸 Foto & Media/` — Foto iPhone W, Telescopio BRESSER, whycremisi-video, Blackmagic
- `📄 Personale/` — DOCUMENTAZIONI CV, Analisi Edoardo, Analisi Video Claude, OBBIETTIVI, Promt Eng., Post Download
- `🗄️ Archivio/` — OPENCLAW OLD (WIN), Remotion (tech bandita), WhyJarv-base, Obsidian OpenClaw Area

**IMPORTANTE — path cambiati:** i progetti NON sono più in `~/Documents/<nome>` ma in `~/Documents/💻 Progetti/<nome>`. Le memorie progetto (es. [[project_whypost]], [[project_whyjarv]], [[project_hyperframes]]) citano path vecchi → verificare con `ls` prima di usarli.

**venv rotti:** WhyPost, RuView, WhyJarv avevano il venv DENTRO la cartella (path assoluto) e sono stati spostati senza symlink → i loro venv vanno **ricreati** al prossimo uso (non c'era requirements.txt). [[feedback_iconutil_monterey]]

Restano in root di Documents (non spostati): `SecondBrain` ⛔ (vitale), `venv` (orfano 101M, candidato cancellazione), `Adobe`, `file md dove scrivo`, `MAGDA` (ha Presets dentro).
