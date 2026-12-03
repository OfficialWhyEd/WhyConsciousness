# Dossier 05: Controllo stato PC lento in avvio
Sessione [CHIAVE RIMOSSA] · 15/10 19:21 → 20:34 · cartella E:/ · pezzo 1/1, solo sezione PRINCIPALE (nessuna FIGLIA)

## 1. Cosa voleva Whyed
- 19:21 "ho visto che il pc faceva un po di fatica aprendosi controlliamo che sia tutto apposto analizziamo un polo stato del pc"
- 19:28 "secondo me su e dobbiamo liberare spazio ovvupato imprpriamente sul disco e e spostare cose inutilizzate o cose che possono stare tranuillamente nel disco E"
- 20:15 "no la muscia e dopwnloiadd lòasciali dove sono sincero"
- 20:28 "17 app partono da sole quali perche molti mi setrvono tipo lo sfondo e ttante altre cdose ma cos'altro aprte dimmi un po"
- Risposte alle domande del modello: 20:16 "alora spiderman sicuro rv there yet ... kingdome ... elimina sia gioco che installer" (testo troncato, Hearthstone non visibile); 20:33 "Opera GX (consigliato)".

## 2. Cosa e' stato fatto, in ordine
- 19:21 Lettura base: Windows 10 Home 2009, Ryzen 7 5700X, RAM 32 GB (24,8 GB liberi su 33,5 GB visibili). C: 19 GB liberi su 239. E: 85 GB liberi su 1000.
- 19:21 Top 15 processi per RAM letti. Contatori CPU/RAM live: errore "Impossibile trovare l'oggetto", non misurati.
- 19:21 Dischi Kingston 224 GB e Samsung 870 EVO 932 GB: stato Healthy. Log di sistema: errori DistributedCOM 10016 (permessi).
- 19:21-19:23 Comandi su C:\ e su cestino/Temp chiusi per timeout a 120 s, senza risultato.
- 19:26 Il modello conclude "Il PC sta bene" con 2 problemi: C pieno (17 GB su 222) e 17 app all'avvio.
- 19:29 Scritto Temp\opencode\scan-size.js ed eseguito su E:\: Download 210,68 GB, Dev 95,81, SteamLibrary 88,07, Riot Games 85,33, 01 AUDIO 66,38, 05 BACKUP 59,81.
- 19:31 Scritto scan-detail.js ed eseguito: dettaglio Download, Manutenzione, Cervello, AppData, file sopra 100 MB (Spider-man fg-01.bin 31,86 GB; Qwen3.6 heretic 19,78 GB; Qwen LM Studio 19,71 GB).
- 19:32-19:34 Doppioni: whisper large-v3 e OmniVoice in due copie con stessa dimensione in byte (nel testo solo le dimensioni, nessun hash).
- 19:37 Pulizia cache su E: E da 79,0 a 101,2 GB. Pulizia Temp utente di C (escluso opencode) e npm-cache: C da 17,5 a 20,7 GB.
- 19:38 Il file 64l91yj-c74m914.rar.crdownload risulta "non esiste piu'". Causa non scritta.
- 20:16 Ricerca Kingdom/Spider/Marvel in poche cartelle: nessun risultato.
- 20:26 Rimossi con Remove-Item -Recurse -Force: Kingdom Come, Spider-Man, RV There Yet, Hearthstone. E da 101,3 a 220,6 GB.
- 20:33 Backup voci avvio in E:\Manutenzione\avvio-backup-2026-10-15.reg ("Operazione completata"). Rimosse da HKCU Run: Opera GX Stable e Opera GX Browser Assistant. Conteggio letto: 15 voci.
- 20:34 Chiusura.

## 3. File e cartelle prodotti
- C:/Users/[utente]\AppData\Local\Temp\opencode\scan-size.js: script misura cartelle E
- C:/Users/[utente]\AppData\Local\Temp\opencode\scan-detail.js: script dettaglio e file grossi
- E:\Manutenzione\avvio-backup-2026-10-15.reg: backup voci avvio, annullabile con doppio clic

## 4. Cosa il modello dichiara finito
- 19:26 "Il PC sta bene" e "Errori gravi? No": prova in parte (output hardware letto, log troncato).
- 19:34 Doppioni "identici al byte": nel testo solo le dimensioni, hash non visto.
- 19:36 "La cache HF in C e' un link a quella su E": nessuna prova nel testo.
- 20:16 "Confermato: ne' Kingdom Come ne' Spider-Man sono installati": prova solo su poche cartelle.
- 20:27 "E: da 79 a 220 GB liberi": prova nell'output, 101,3 a 220,6 GB.
- 20:34 "Da 17 a 15 voci d'avvio": prova nell'output ("15"). Il ritorno al backup non e' stato provato.

## 5. Dove si e' fermata e perche'
Nessun errore finale. Ultima azione 20:33 (rimozione voci Opera GX). Chiude 20:34 con una domanda aperta: "Se Opera lo riattiva da sola ... dimmelo e lo chiudo li'". Limiti incontrati: timeout 120 s su C:\, errore di parser sul carattere &, Get-Counter non disponibile.

## 6. Reazioni di Whyed
- Su Musica e Downloads: "no ... lasciali dove sono sincero" (20:15). Spostamento annullato.
- Sulle 17 app chiede cosa serve: "molti mi setrvono tipo lo sfondo". Sceglie "Opera GX (consigliato)".
- Nessun voto, nessun "bene" o "ok" nel testo.

## 7. Promesse non mantenute o cose lasciate a meta
- 19:26 "Pulisci Download. Ci sono 4 GB": il dato 4 GB non e' verificato nel testo.
- 19:26 "Togli 5 o 6 app dall'avvio": tolte 2. Restano Medal, Claude, Riot Vanguard (candidati, non tolti).
- Uso live di CPU e RAM mai misurato (Get-Counter fallito).
- E:\Download: 02 Sample pack (50 GB), 01 Installer programmi (18,8 GB), 03 Giochi (12,3 GB) non trattati.
- Doppioni whisper e OmniVoice: dal testo non si vede se sono stati rimossi (comando troncato).

## 8. Cose nominate da segnare in lista
- Riot Vanguard: togliere dall'avvio se Valorant non si gioca piu'.
- Medal e Claude: candidati dall'avvio, non decisi.
- Opera GX: se si riattiva da solo nelle impostazioni, chiuderlo (dichiarato dal modello).
- No Man's Sky, 2XKO, demo Steam, installer Adobe: lasciati, non confermati da Whyed.

## 9. Rischi
- Cancellazioni definitive (Remove-Item -Force, senza cestino): Kingdom Come 58 GB, Spider-Man 47 GB, RV There Yet 2 GB, Hearthstone 12 GB; cache su E; Temp di C tranne opencode.
- Hearthstone: la risposta di Whyed e' troncata, la sua conferma non si vede nel testo.
- Opera GX Browser Assistant rimosso: la risposta di Whyed dice solo "Opera GX (consigliato)".
- Registro HKCU Run modificato: backup presente su E:\Manutenzione.
- File .rar.crdownload sparito senza spiegazione. Nessuna azione verso l'esterno (mail, upload). Chiavi non aperte: E:\Chiavi compare solo nel listato.
