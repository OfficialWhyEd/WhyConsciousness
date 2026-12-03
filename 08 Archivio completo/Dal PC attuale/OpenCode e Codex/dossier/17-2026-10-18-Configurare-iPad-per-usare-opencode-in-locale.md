# 17 · Configurare iPad per usare opencode in locale

Sessione [CHIAVE RIMOSSA] · 18/10 04:47 → 05:02 · cartella E:\ · pezzo 1/1 (solo PRINCIPALE, nessuna sezione FIGLIA)

## 1. Cosa voleva Whyed
- 18/10 04:47: "confifgguriamo l'ìipad per usare opencode in locale cosi' se vado a fumare giuposso continuare a lavorare"
- 18/10 04:50: "ok ora mi collego pero deve funionare alla perefezione rporio bemissimo io mi collego da ipad ma devce essere porio il sitemea ufficiale fatto bene che posso usare sempre ogni volta che aori e chiudo opencode devo avero attivo ora miconnetto su ioad"
- 18/10 04:51: "devo poter vedere tutte le sessioni che lavorano dal pc e interagirci"
- 18/10 04:54: "io sono connesso da ipad aspetto che le sessioni e quello che vedo da pclo veda ache su ipad grazie"
- 18/10 05:02: "non l.e vedo"

## 2. Cosa e' stato fatto, in ordine
- 04:47: letta versione opencode (1.18.34) e IP LAN 192.168.1.8.
- 04:48: porta 4096 libera; regola firewall "OpenCode" gia' presente (profilo Any, porta 4096). Letti server.js e SOLO SERVER.cmd, solo lettura.
- 04:48: avviato il launcher; dal PC HTTP 200 con password, 401 senza password.
- 04:51: creato collegamento in Avvio automatico (verificato: Esiste True); riavvio di prova HTTP 200.
- 04:52: API /session: 100 sessioni visibili, 2 progetti; per cartella 96 in E:\ e 4 in Default Project.
- 04:53: due processi: opencode npm 1.18.34 (porta 0.0.0.0:4096) e app desktop OpenCode 1.19.3 (127.0.0.1:58357).
- 04:55: tentativi di capire come l'app desktop usa il server (scansione app.asar con errori PowerShell); sessione di test in E:\Lavori, lo script stampa "Test ripulito".
- 04:55-04:56: test invio messaggi; prima risposta vuota, poi errore "AI Gateway authentication failed: Invalid API key" con modello google/gemini-3-pro-image; poi risposta "bene".
- 04:57: riavvio con 1.18.34; 04:58 upgrade npm: "changed 3 packages in 29s", health 1.19.3.
- 04:59: modificato C:/Users/[utente]\.config\opencode\opencode.jsonc ("Edit applied successfully"; contenuto del cambio non visibile nel testo).
- 05:00: riavvio e test nuova sessione: risposta "ok" con deepseek-v4.1-flash-free; 100 sessioni visibili dal server.
- 05:02: dopo "non l.e vedo" il turno del modello e' vuoto.

## 3. File e cartelle prodotti
- E:\Lavori\OPENCODE IPAD.cmd - launcher del server con riavvio automatico (scritto due volte)
- C:/Users/[utente]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\OpenCode iPad.lnk - avvio automatico all'accesso
- C:/Users/[utente]\.config\opencode\opencode.jsonc - modello di default cambiato
- C:/Users/[utente]\AppData\Roaming\npm\node_modules\opencode-ai - upgrade da 1.18.34 a 1.19.3
- C:/Users/[utente]\AppData\Local\Temp\opencode\asar-list.txt - elenco file dell'app desktop

## 4. Cosa il modello dichiara finito
- 04:49 "Fatto, tutto pronto e testato." Prova: HTTP 200 e 401 dal PC, non dall'iPad. Parziale.
- 04:50 "lo rendo sistema ufficiale: parte da solo". Prova: collegamento presente, riavvio dello script HTTP 200 (non riavvio del PC). Parziale.
- 04:53 "Il PC non va mai in sospensione". Prova: powercfg legge indice 0x00000000, nessun test.
- 05:00 "Fatto e testato... tutto verificato io". Prova: lista 100 sessioni via API, test messaggi "ok" e "bene". Nessuna prova da iPad; "vedi TUTTE le sessioni" smentito dal 05:02.

## 5. Dove si e' fermata e perche'
- Ultimo messaggio del modello: 05:00:46 riepilogo. Ultimo messaggio di Whyed: 05:02:31 "non l.e vedo", turno del modello vuoto, il pezzo finisce qui.
- Motivo: le sessioni del PC non si vedono dall'iPad. Nel testo non c'e' un'indagine su questo punto.
- Errori lungo il percorso: scansione app.asar fallita (04:55), chiave AI Gateway non valida (04:56), webfetch della doc desktop in errore (04:59).

## 6. Reazioni di Whyed
- 04:50 "ok ora mi collego" e richieste: funzionare alla perfezione, sistema ufficiale, sempre disponibile.
- 04:54 "io sono connesso da ipad aspetto..."
- 05:02 "non l.e vedo": unica critica del pezzo, vedi sezione 1.

## 7. Promesse non mantenute o cose lasciate a meta'
- Sessioni del PC viste dall'iPad (richiesta 04:51): non chiusa, "non l.e vedo" a 05:02.
- Sincronizzazione live app desktop e server: non ottenuta. Il modello scrive che l'app ha "un suo motore interno separato dal server" (05:00).
- "Provo a unificare tutto" (05:00): solo proposta, non fatta.
- Prova dall'iPad: nel testo non risulta nessuna richiesta fatta dall'iPad.
- Sessione test [CHIAVE RIMOSSA]: nel testo non risulta cancellata.

## 8. Cose nominate da segnare in lista
- Sessioni del PC visibili su iPad, app desktop incluse (04:51, 05:02): APERTA.
- Collegare app desktop al server condiviso (proposta 05:00): da decidere "quando torni dentro".
- Modello di default per sessioni nuove (errore gemini-3-pro-image, 04:56): da verificare.
- Safari: Condividi, Aggiungi a schermata Home (consiglio 05:00).
- Durante le fumate: aprire il PC da browser su localhost:4096 per il live (consiglio 05:00, non testato).

## 9. Rischi
- Password del server: compare in chiaro nei comandi della sessione (nel pezzo e' [SEGRETO]); va cambiata se il testo circola.
- Porta 4096 in LAN con regola firewall profilo Any; server su 0.0.0.0 protetto solo da Basic Auth.
- Modifiche di sistema senza conferma nel testo: upgrade npm globale, opencode.jsonc, collegamento in Avvio, stop di processi (cmd "OPENCODE IPAD" e processo sulla porta 4096).
- Download: npx --yes scarica @electron/asar da npm; npm view e webfetch sono solo letture.
- Azioni verso l'esterno: nessuna mail o upload; nessun file cancellato nel testo.
