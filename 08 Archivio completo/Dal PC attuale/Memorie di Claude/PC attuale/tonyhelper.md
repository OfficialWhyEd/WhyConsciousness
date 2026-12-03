---
name: tonyhelper
description: Report forense per il ban Valorant di Antho (Lino banfi su WhatsApp); stato alla 1.0.1 e cosa resta da fare
metadata: 
  node_type: memory
  type: project
  originSessionId: d949b241-d23b-4653-a891-9d193e4c120a
  modified: 2026-08-27T00:00:06.764Z
---

Strumento READ-ONLY che WhyEd ha scritto per capire perché Antho è stato bannato da Valorant il 23/08/2026. Sorgente in `E:\Dev\TonyHelper\TonyHelper.ps1`, pacchetto consegnabile sul Desktop.

**Consegnata la 1.0.1 il 27/08/2026** (inviata da WhyEd a mano su WhatsApp, contatto "Lino banfi").

Cosa correggeva rispetto alla 1.0.0, che si chiudeva da sola dopo 1/23 moduli:
- `exit` secco al riepilogo che faceva sparire la finestra: sostituito da `Exit-Pulito` + `trap` globale
- domande ridotte da cinque a due (solo le due date); utenti e profondità rilevati da solo
- M8 e UserAssist leggevano `$env:APPDATA` e `HKCU`, cioè il profilo dell'admin che accetta l'UAC: ora enumerano i profili da `ProfileList` e li scorrono tutti
- le junction di compatibilità (`AppData\Local\Application Data`) mandavano in loop il fallback e uccidevano il processo: ora saltate via `ReparsePoint`
- `reg load` montava il NTUSER.DAT originale cambiandogli la data: ora monta una copia in TEMP
- falsi positivi: `aswArPot.sys` è Avast, `cdd.dll` è di Windows, `paxer` e `[EMAIL-OSCURATA]` sono la stessa persona (confronto per SID)
- la data di installazione di Windows non prova più una formattazione senza incrociarla con la timeline

**Ancora da fare (chiesto da WhyEd, non fatto):** salvataggio progressivo dei risultati, così un crash non fa ricominciare da zero. Sarebbe la 1.0.2.

Sul ban: il report non lo spiega. I dati più strani restano 1317 eventi di desktop remoto (WhyEd non si è mai collegato da remoto, è andato di persona una volta sola per installare Ableton) e zero eventi Vanguard in 12 mesi, che punta a una decisione lato server. Serve lo screenshot del messaggio di ban, che dice la categoria. Vedi [[valorant-account-whyed]].

## Hardware del PC di Tony (dal referto del 26/08/2026, ritrovato il 01/09)

Il referto era arrivato **via email** e i dati hardware non erano stati salvati qui:
la sessione e' `d949b241-d23b-4653-a891-9d193e4c120a`. Macchina **PISTOLERO**:

- CPU **Intel Core i5-12400F** di 12a generazione (6 core, 12 thread)
- Scheda madre **MSI B760M GAMING PLUS WIFI** (MS-7D99), socket LGA1700
- **32 GB** di RAM
- Windows 11 Pro build 26200, OS installato il 05/05/2025
- **La GPU non e' nel referto**: TonyHelper e' forense sui ban, non un censimento hardware

Confronto con il PC nuovo di Whyed (Ryzen 7 5700X): in **single core sono pari**, quindi
su Valorant vanno uguale; in **multi core Whyed e' avanti** perche' ha 8 core contro 6, e
questo conta su Ableton e sui render. Tony ha la piattaforma piu' moderna e aggiornabile
(B760 del 2023 contro X470 del 2018). Vedi [[pc-nuovo-passaggio]].
