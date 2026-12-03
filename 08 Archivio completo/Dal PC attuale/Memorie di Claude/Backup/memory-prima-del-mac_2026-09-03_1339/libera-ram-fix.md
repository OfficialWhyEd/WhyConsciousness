---
name: libera-ram-fix
description: LEGGERE PRIMA DI TOCCARE GLI SCRIPT .cmd DI MANUTENZIONE - i 2 bug che facevano crashare LIBERA RAM e il sorvegliante SYSTEM che ora gira da solo
metadata:
  type: project
---

Sistemato il 28/08/2026 dopo mesi che non funzionava.

**Bug 1, il crash:** tutti i .cmd di manutenzione controllavano i permessi
con `net session`. Il servizio Server (LanmanServer) e' DISABILITATO su questo
PC, quindi quel controllo falliva SEMPRE e il file si rilanciava all'infinito.
Sostituito con `fltmc` in 9 file (Desktop + Manutenzione). Mai piu' `net session`.

**Bug 2, liberava poco:** la struct TOKEN_PRIVILEGES in C# era senza `Pack=1`,
quindi il LUID finiva a offset sbagliato e il privilegio non veniva mai concesso
(errore 0xC0000061 in tutti i log fino al 21/08). Ora la standby list si svuota
davvero: +1093 MB misurati.

**Come funziona adesso:** motore unico `C:/Users/[utente]\Manutenzione\libera-ram.ps1`
piu' due task pianificati che girano come SYSTEM (niente UAC, niente Claude aperto):
- `LIBERA RAM automatico`: ogni 5 min, all'avvio e al login. Interviene solo sotto
  2600 MB liberi. NON chiude nessun programma, comprime e basta.
- `LIBERA RAM adesso`: lanciato dall'icona del desktop. Chiude anche la spazzatura.
Reinstallazione: `Manutenzione\installa-libera-ram.ps1` (elevato).

**Blindati, mai toccati in nessuna modalita':** Discord (sta in vocale, vedi
[[discord-mai-chiudere]]), Valorant, Riot, Vanguard, League. Verificato: 8
processi Discord vivi prima e dopo.

**IL TASTO (e' questo che voleva davvero):** `F9`. Sempre, anche dentro una
partita. `Manutenzione\TastoRAM.exe` (6 KB, 18 MB di RAM) sta in sottofondo,
usa RegisterHotKey come fa OBS: niente hook, niente iniezione, nessuna finestra
e il gioco NON perde il fuoco. Due beep: parte / finito. Riparte a ogni
accensione col task `TASTO RAM F9`. Provato: +332 MB.
Con Valorant aperto NON chiude Spotify (musica in partita).

**Why:** vuole una cosa sola che funzioni sempre da sola, non comandi da rilanciare.
**How to apply:** un solo file sul desktop, non riempirglielo. Vedi anche
[[pc-prestazioni-valorant]] e [[preferenze-lavoro-whyed]].
