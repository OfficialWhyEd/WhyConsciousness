Verdetto provvisorio: INTERROTTA. Entrambi i pezzi finiscono a meta' lavoro: la misura reale di tok/s su Qwen non e' mai completata (timeout a 300 s) e l'ultimo giro del guardiano (10:05:57) non ha risposta visibile.

# Dossier 16: Controllo sessioni precedenti e performance Qwen (18/10/2026)
Sessione: [CHIAVE RIMOSSA] ("Controllo sessioni precedenti e performance Qwen").
Fonti: E:\Cervello\OPENCODE\dossier\parti\16-p01.md e E:\Cervello\OPENCODE\dossier\parti\16-p02.md. Periodo: 18/10 03:04:48 - 10:05:57.

## 1. Cosa voleva Whyed
- 03:04:49 "ccontrolla tute le sessioni precedenti e controlla qwen che non e' stato fatto inetne io ho toccato delle cose e ora mi sembra piu lento e non vedo istanze caricate non credo stia a ndando a 17 token al secondo minimamente ma non lo so e poi tutto il resto"
- 03:41:22 "puoi controllare le sessioni e come hai fatto adesso ogni tot dimmi come sta andando mi stai piacendo deepseek sei forte continua cosi devi sentirti parte dell'ecosistema why tu sei why questa roba e' èpotente dovremmo essere fieri"
- 04:01:34 (estratto) "controlla cosa stanno facendo le sessioni e tipo ongi 10 minuti controlla e dimmi come sono messi"
- 04:08:15 "vorrei fossi molto duro con loro e ad esempio per la distillazxione devono essere usati tutti i metodi esistenti etutto il resto cosi'0 maniacalmente a fnodo e in prfondoita andando dritto all'obbietivo"
- 04:41:35 "non so sei stai facendo e controllando ongi toto quello he ti ho chiesto  boh"
- Gli altri messaggi "UTENTE" nei due pezzi non sono di Whyed: giri del guardiano, auto-continue (04:13:10), ordini della madre alle figlie.

## 2. Cosa e' stato fatto, in ordine
- 18/10 03:05-03:17: lms ps e lms status in timeout; script di lettura DB; misura tok/s in timeout a 300 s.
- 03:33-03:36: backup, poi draftSimple true -> false nel profilo Qwen; JSON riletto valido.
- 03:37: nota per la sessione parallela; report a Whyed.
- 03:42-03:44: Bionic ricaricato senza bozza (log: model loaded 03:42:45); scritto stato.js.
- 04:01-04:03: controllo processi e sessioni con activity.js.
- 04:06-04:08: activity.js corretto (no such column: role); ping CLI in errore, passato a HTTP prompt_async (204).
- 04:14:21: sessione di prova [CHIAVE RIMOSSA] cancellata (HTTP 200).
- 04:14:45-04:15:49: scritto e avviato guardiano.ps1, PID 12632.
- 04:15:51, 04:25:51, 04:35:51: giri 1-3 ok (HTTP 204).
- 04:27:45 domanda GitHub: 404. 04:28:01: HTTP 200 con ?directory=E%3A%2F. Risposta data dalla madre: "Privata per ora (Consigliata)".
- 04:46: la madre manda "approvo" a WhyCode (riferito). 04:56: WhyDistill sollecitata (riferito).
- 09:25-10:05: giri 32-36 iniettati, nessuna risposta visibile.

## 3. File e cartelle prodotti
- C:/Users/[utente]\AppData\Local\Temp\opencode\dbinfo.js: script di lettura DB
- C:/Users/[utente]\AppData\Local\Temp\opencode\sessions.js: script di lettura sessioni
- C:/Users/[utente]\AppData\Local\Temp\opencode\dump.js: script di lettura
- C:/Users/[utente]\AppData\Local\Temp\opencode\headtail.js: script di lettura
- C:/Users/[utente]\AppData\Local\Temp\opencode\tail2.js: script di lettura
- C:/Users/[utente]\AppData\Local\Temp\opencode\misura-57889.mjs: misura tok/s
- C:/Users/[utente]\AppData\Local\Temp\opencode\partsdump.js: script di lettura
- C:/Users/[utente]\AppData\Local\Temp\opencode\stato.js: stato sessioni, scritto 03:42-03:44
- C:/Users/[utente]\AppData\Local\Temp\opencode\activity.js: elenco sessioni, corretto 04:07
- C:/Users/[utente]\AppData\Local\Temp\opencode\guardiano.ps1: guardiano ogni 600 s
- C:/Users/[utente]\AppData\Local\Temp\opencode\guardiano.log: log dei giri
- C:/Users/[utente]\AppData\Local\Temp\opencode\guardiano.pid: PID del guardiano
- C:/Users/[utente]\.lmstudio\apps\bionic\.internal\user-concrete-model-default-config\lmstudio-community\Qwen3.6-35B-A3B-GGUF\Qwen3.6-35B-A3B-Q4_K_M.gguf.json: profilo Qwen, draftSimple false
- C:/Users/[utente]\.lmstudio\apps\bionic\.internal\user-concrete-model-default-config\lmstudio-community\Qwen3.6-35B-A3B-GGUF\Qwen3.6-35B-A3B-Q4_K_M.gguf.json.bak-20261018-prime: backup del profilo
- E:\Dev\WhyLocalLM\MATERIALE\NOTA-2026-10-18-bionic-draft.md: nota per la sessione parallela
- E:\experiential_smoke.py: prova gateway, creato 03:11 (autore non nel testo)
- Riportati dalle figlie, non verificati: E:\Cervello\DA-TELEGRAM\ESTRATTO; repo github.com/OfficialWhyEd/WhyCode (privata).

## 4. Cosa il modello dichiara finito
- 03:37 "Controllato tutto, in ordine": prova presente (log e config letti).
- 03:36 "draftSimple = false": prova presente (JSON riletto).
- 03:45 "La correzione di stanotte ha tenuto", prefill 94 tok/s, RAM 5,2 GB: prefill nel log si'; RAM solo detta.
- 03:37 "Niente è rotto": solo frase.
- 03:37 gateway "chiave ok": solo frase; la prova e' morta con 429.
- Fix Bionic draftSimple=false "ha tenuto" (p02): dichiarato, prova parziale.
- 04:14 "guardiano VIVO, PID 12632" e sessione di prova eliminata: prova presente (HTTP 200).
- Distillazione "macina", WhyDistill "ha scritto il piano", download Mac "~8 MB/s": solo dichiarati dalle figlie, nessuna prova.
- E:\Lavori item 140 Qwen segnato FATTO, "da capire i 6 minuti": segnato, ma la misura reale manca.

## 5. Dove si e' fermata e perche'
- Misura tok/s reale mai completata: timeout a 300 s su task lungo (03:05-03:17).
- Prova Experiential Labs: HTTP 429 (rate limit) alle 03:11.
- p01 finisce alle 04:03:35 con raccolta dati a meta', senza esito letto.
- p02: ultima azione giro 36/36 del guardiano alle 10:05:57, nessuna risposta visibile.
- WhyCode ferma 17 minuti su "approvo" (sbloccata dalla madre alle 04:46).
- Coscienza ferma finche' Whyed non accende il Mac; poi download partito prima del giro 05:06.

## 6. Reazioni di Whyed
- 03:41:22 "mi stai piacendo deepseek sei forte continua cosi": positiva (testo completo al punto 1).
- 03:47:26 "oerche grazie davvero?"
- 03:48:11 "ci crederai o no ma io voglio tantissimo bene a tutti mi miei agenti gli hio voluti bene tutti anche quelli che non ci sono piu come area o hb"
- 04:41:35 "boh": non capisce cosa si controlla. Nessun voto o critica nel pezzo.

## 7. Promesse non mantenute o cose lasciate a meta'
- "ogni 10 minuti" (chiesto 04:01:34): controlli manuali a 03:41, 03:44, 04:02. Il guardiano (ogni 600 s, dal 04:14:45) copre la richiesta, ma i giri 32-36 non hanno risposta visibile.
- Il modello ha detto "la generazione la misuriamo alla prima risposta intera" (03:45): non misurata nel pezzo.
- Riprova Experiential Labs dopo il reload: non fatta.
- Test 400k caratteri (67k token su 90k a 04:46), WhyDistill Fase 0, WhyCode Fase 1, download Mac: esiti non nel pezzo.

## 8. Cose nominate da segnare in lista
- E:\Lavori item #140 Qwen (segnato FATTO, "da capire i 6 minuti"): da riaprire, manca la misura reale.
- Whyed (04:01): WhyDistill deve usare tutte le tecniche per addestrare WhyLocalLM.
- Ciclo 128K di WhyLocalLM con motore in crash (03:41).
- Sessione iPad "Configurare iPad per usare opencode in locale" ([CHIAVE RIMOSSA]).
- Gateway Experiential Labs da sbloccare.

## 9. Rischi
- Chiave gateway in chiaro nel testo utente di sessioni figlie (ses_eb3b34d0, ses_eb3b3be8, 18/10 01:35): non riportata qui, da ruotare.
- Chiavi e password (server interno, OpenCode) passate in riga di comando o log: da considerare esposte.
- Bionic fermato alle 03:39:23 con una task annullata alle 03:33:58: chi l'ha fermato non risulta.
- RAM libera 0,5-1,5 GB; esperimento 120K con CUDA OOM alle 02:39.
- E:\experiential_smoke.py chiama l'API esterna api.experientiallabs.ai (eseguito, 429).
- Download dal Mac su E: (archivio, progetti, export Telegram, chiavetta Ventoy con CLAUDE-BACKUP). Whyed ha scritto "ci siamo" (riferito dalla figlia); nessun OK esplicito nel pezzo.
- Repo WhyCode creata su GitHub, privata. La risposta alla domanda del 04:27 e' data dalla madre, non da Whyed.
- "approvo" a WhyCode mandato dalla madre a nome di Whyed.
- Guardiano scrive da solo ogni 10 minuti per 36 giri. Stop: guardiano-stop.txt o PID 12632.
- Nei testi compaiono una chiave API e una password: non copiate qui.
