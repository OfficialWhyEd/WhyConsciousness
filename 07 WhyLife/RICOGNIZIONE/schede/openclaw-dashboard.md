# openclaw-dashboard
Stato: PROTOTIPO — prova: letti package.json, PRODUCT.md, server.js (prime 100 righe e grep del resto), make-icon.js. Non lanciato. Manca la cartella public, quindi la pagina non c'e.

1. Identita: piccola dashboard Node/Express per monitorare l'agente OpenClaw sul Mac (proxy, gateway, conversazioni dell'agente "grommit", stima token). [visto]

2. Dove sta
- Mac (copia): E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home\Documents\💻 Progetti\openclaw-dashboard. 19 file, 0,7 MB, data file 18/10 (data di copia) [visto].
- Niente git, niente README, niente node_modules, niente cartella public [visto].
- GitHub: nessuna repo openclaw-dashboard. Nell'elenco compare solo WhyEcosystem-2023-2026 (privata, cita OpenClaw nella descrizione) [visto con gh].
- Backup E:\05 BACKUP: non cercato.

4. Cosa sono i file [visto]
- server.js (6 KB), package.json (express 5, canvas), package-lock.json, make-icon.js (disegna con canvas l'icona: tre graffi verdi su fondo scuro), AppIcon.icns e AppIcon.iconset (12 png). PRODUCT.md (1 KB).
- Non sono pagine salvate da un crawl. Sono file veri di un progetto.

3. Perche e nato: PRODUCT.md [visto]. Per "Edoardo", sviluppatore con Mac Intel e abbonamento Claude Max via OpenClaw/Grommit, che guarda la dashboard quando e in ansia per la quota token o per capire cosa fa l'agente. Stile: terminale, denso, niente effetti. Il nome Edoardo e il profilo corrispondono a Whyed [ipotesi].

5. Funzioni reali [visto nel codice, non eseguite]
- GET /api/status: controlla il proxy locale (porta 8000) e il gateway OpenClaw (porta 18789, usa un token) e lo stato dei servizi launchctl. Conta le righe del log di oggi.
- GET /api/requests: legge le ultime sessioni .trajectory.jsonl dell'agente grommit in ~/.openclaw e stima i token dal testo, perche il proxy risponde 0.
- GET /api/log-tail: ultime 20 righe di log su grommit o errori.
- Un endpoint che lancia launchctl per riavviare il proxy.
- Il log e un percorso fisso con data 26/05/2026: va a mano, si rompe il giorno dopo [visto].
- Contiene credenziali: presente chiave in server.js (token del gateway, costante nel codice).

6. Tecnologie: Node, Express 5, canvas, launchctl (solo macOS). Nessun framework frontend, la pagina doveva stare in public (assente).

7. Test: nessuno ("no test specified").

8. Cosa funziona / cosa no
- Il lato server sembra coerente [visto]. Non provato.
- Senza public non mostra nulla. Forse la pagina e dashboard.html nella home del Mac, accanto a dashboard-server.py [ipotesi, solo elenco visto, non aperti].
- Funziona solo su macOS con OpenClaw acceso. Il Mac e a batteria morta (memoria project_mac_batteria_morta) e OpenClaw non e piu usato di fatto [dichiarato].

9. Maturita: 1 su 5. Server scritto, frontend assente, log fisso, token nel codice.

10. Competenze: monitoraggio di agenti, lettura di sessioni e log, brief di prodotto chiaro (PRODUCT.md), icona generata a codice.

11. Personalizzabile per altri: poco. Legato a OpenClaw, ai suoi percorsi e al Mac.

12. Settori: chi gestisce agenti AI su proprie macchine. Nicchia.

13. Problemi aziendali: vedere se un agente e vivo e quanto consuma. Lo risolvono meglio strumenti piu generali.

14. Lavoro mancante prima di un cliente: ritrovare o rifare la pagina, togliere il token dal codice, log dinamico, supporto non Mac, test, README.

15. Potenziale commerciale: basso [ipotesi]. Come idea e stata superata da WhyOffice, che fa la stessa cosa (stato agenti, token, budget) in modo molto piu grande.

16. Assistenza: non applicabile.

Fonti lette: i file sopra, elenco primo livello di OPENCLAW-DAL-MAC, prime 30 righe della scheda WhyOffice, memoria project_openclaw_gateway, elenco memorie con "openclaw" (20 file: cervello-mac-analisi, project_openclaw whycremisi, project_openclaw_gateway, project_whychat, agente-locale-why-hermes, altre).
Fonti non accessibili: backup E:\05 BACKUP non cercato. dashboard.html e dashboard-server.py del Mac non aperti.
Licenze e dipendenze: ISC (package.json, campo vuoto di default). express, canvas.

Relazioni con altri progetti Why
- Antenato di WhyOffice: SI, ma di idea, non di codice [ipotesi]. WhyOffice parte il 01/10 dal clone di agent-office; questa dashboard e del 18/10 come data di copia, ma e scritta per il periodo maggio 2026 (log del 26/05). Stessa esigenza: vedere agenti, token, salute. Nessun codice condiviso visto.
- Parente di WhyMail (dashboard) per lo stile da cruscotto, e della cartella grommit del Mac.
