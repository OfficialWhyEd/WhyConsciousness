Verdetto provvisorio: INTERROTTA. La pubblicazione su YouTube non è mai stata eseguita; loghi, copertina e titolo sono rimasti a metà e l'ultima risposta (16/10 20:21) non ha avuto seguito.

# Dossier 07: Pubblicare video su YouTube come Codex

Fonti: 07-p01 (15/10 20:16-22:03) e 07-p02 (15/10 22:03 - 16/10 20:21). Sessione: ses_ebf3890b9ffeQXeeLGTjWXg74n. Nei mini-dossier "[...]" indica un testo accorciato.

## 1. Cosa voleva Whyed
- 15/10 20:16:14: "riusciresti a pubbliccare un video per me esattamente come ha fatto codex a suo tempo pubblicandoli su youtube perfavore"
- 15/10 20:56:06: "voglio sapere se ce la fai pria di tutto non ti sto chiedendo di farlo"; 20:57:40: "riesci a copiare los tesso prcessoio solo se sei sicuro"
- 15/10 20:58:51: "senti fai cosi' analizza il video e dammi la descrizione e cosa devo scrivere deve essere ufuale agli altri identicoi e serve anchje il prmnt per la copertina"
- 15/10 21:26:40: "fare una roba migliore? ce piu da youtube cavolo deve essere virale"
- 15/10 21:42:47: "dammi tutti i dettagli precisi del video e dammi subito la lista di tutti i modelli usati"
- 15/10 21:56:01: "puoi darmi un prmnt perche cosi'0 chatgpt capisce cazzo come deve fare lo stile [...] ma deve essere setremamenter professionale come i font dei video"
- 15/10 21:57:25: "il titolo deve esserea ssolutamente clickbait ora devo fare cosi ma molto anche"
- 15/10 21:59:22: "mimchia ma mi cerchi i loghi oi link di tutti i loghi [...] non roiesce a terovare i loghi dei modelli"
- 15/10 22:00:19: "servono quelloi della gara non tutti cazzo quelloi della gararifallo precisisismo"
- 15/10 22:01:44: "ma anmche se non e' il logo vcero si mette wquello piu conoisciuto dell'azuienda cavbolo ma cosa devoi andare io a cercarmeli uno per uno cazzo"
- 15/10 22:03:26: "direi di fargli fare la base fatta molto bene con il titolo e poi tutti i loghi intorno tutto insieme cosi'0 non ce la fa"
- 15/10 22:05:38: "MANDAMI ANCHE DEI FRAME ... CON SCRITTE VERDI"
- 16/10 12:09:49: "riusciresti a pubbliccare un video per me esattamente come ha fatto codex"
- 16/10 15:24:37: "mi serve il titoplo perfetto ... senbza errori neanche uno"
- 16/10 19:36:41: "fanne ciurca 5 per tutto il video" (quiz)
- 16/10 20:21:53: "le tag che mi avevi datpo prima perfavcvore"
- Il messaggio UTENTE in inglese delle 21:44:34 è automatico, non suo.

## 2. Cosa è stato fatto, in ordine
- 15/10 20:28-20:57: lette skill Codex e schede YouTube; proposte due strade (Studio via Playwright, API con OAuth) e chiesto quale. Chrome aperto (22 processi).
- 15/10 20:58-21:02: letti brief copertina, audit, sceneggiatura, parole.json; ffprobe (212.951 s); 42 fotogrammi estratti in Temp; titolo, descrizione e prompt dati in chat.
- 15/10 21:26: seconda versione con gancio.
- 15/10 21:43-21:44: letti classifica, router, file .gguf; lista di 12 modelli.
- 15/10 21:45-21:46: scritti 3 file, verificati con Get-Item.
- 15/10 21:56-21:57: letti DESIGN.md e REGIA-VIDEO.md; prompt copertina; 12 titoli.
- 15/10 21:59-22:02: 7 websearch sui loghi; tabella di 8 modelli; HEAD sui CDN; scritto loghi.mjs alle 22:02:54.
- 15/10 22:03-22:09: loghi.mjs con errore ESM, poi corretto; loghi scaricati; Mapika 404; monogrammi W J M S R; frame estratti con ffmpeg.
- 15/10 23:14: loghi nuovi aggiunti (riccio, esagono, banner).
- 15/10 23:32: JEV = StartLux (trovato in startlux_decision).
- 16/10 12:09-15:29: lettura classifica e risultati; Qwen3.6-35B con "fetch failed".
- 16/10 16:14-16:18: gliner-crop.mjs per ritaglio wordmark, fallito.
- 16/10 19:52-19:56: quiz scritto in 10-quiz-system-one.json (5 domande + 1 bonus).
- 16/10 20:21: ultima risposta sui tag, nessun seguito.

## 3. File e cartelle prodotti
- E:\02 VIDEO\01 WhyEd Archives\02 TESTI\09-system-one.json: titolo, descrizione, capitoli (3735 byte)
- E:\02 VIDEO\01 WhyEd Archives\04 COPERTINE\12-prompt-system-one-gpt.json: prompt copertina (2299 byte)
- E:\Dev\WhyLocalLM\system-one\SCHEDA-VIDEO-E-MODELLI.md: scheda video e 12 modelli (4334 byte)
- E:\02 VIDEO\01 WhyEd Archives\04 COPERTINE\loghi-model-gara\: loghi e monogrammi per copertina
- E:\02 VIDEO\01 WhyEd Archives\04 COPERTINE\frame-riferimento\: frame con scritte verdi
- E:\02 VIDEO\01 WhyEd Archives\02 TESTI\10-quiz-system-one.json: quiz del video (5 domande + 1 bonus)
- C:/Users/[utente]\AppData\Local\Temp\opencode\loghi.mjs: script loghi, corretto dopo errore ESM
- C:/Users/[utente]\AppData\Local\Temp\opencode\logo-proc.mjs: script elaborazione loghi
- C:/Users/[utente]\AppData\Local\Temp\opencode\gliner-crop.mjs: ritaglio wordmark, fallito
- C:/Users/[utente]\AppData\Local\Temp\opencode\so-frames\ e so-odd\: cartelle temp di frame, svuotate prima della nuova estrazione

## 4. Cosa il modello dichiara finito
- 15/10 21:02 "Ho analizzato ... fotogramma per fotogramma": 42 frame ogni 5-10 s; nel testo non si vede cosa dicono. Prova: no.
- 15/10 21:46 "Fatto, in silenzio e senza toccare niente di esistente": prova presente (Get-Item con dimensioni).
- 15/10 21:56 "Ho preso lo stile vero dai tuoi file": letture troncate. Prova: parziale.
- 15/10 22:00 "controllata su Hugging Face e sui siti ufficiali": nel testo solo websearch, nessuna visita. Prova: no.
- 15/10 22:02 "coincide con 212.951 s" (timeline): non verificato nel testo.
- 15/10 22:09 "Fatto. Ecco i frame migliori": file elencati. Prova: parziale.
- 15/10 23:14 "Fatti. Ecco i loghi nuovi": output letto. Prova: presente.
- 16/10 15:29 "Verificato tutto (file per file)": non tutti i file letti. Prova: parziale.
- 16/10 19:56 "Fatti" (quiz): write completato, "Wrote file successfully". Prova: presente.

## 5. Dove si è fermata e perché
- 15/10 22:02:54: scritto loghi.mjs; il pezzo 1 lo chiude non eseguito, il pezzo 2 riporta l'esecuzione 22:03-22:09.
- 15/10 23:40: Whyed scrive "MA SMETTILA LI HO TROVATI TUTTI"; la sessione si ferma dopo (23:42).
- 16/10 12:09-15:29: Qwen3.6-35B con "fetch failed", non ripreso.
- 16/10 16:18: gliner-crop.mjs con errore "extract_area: bad extract area", non ripreso.
- 16/10 20:21: ultima risposta sui tag, nessun seguito.
- Limite 429, timeout o rifiuto: nessuno nei mini-dossier. Il motivo dello stop non è scritto: script non eseguito, ritaglio fallito, copertina non chiusa.

## 6. Reazioni di Whyed
- 15/10 21:26, 21:59, 22:00, 22:01: critiche su roba migliore, loghi, "rifallo", "cercarli io" (testo al punto 1).
- 15/10 21:44, risposta a una domanda via tool: "in maniera molto discreta salvali pure".
- 15/10 22:41: "MA CEL FA FAI A PRENDER EUN PAIO DI LOGHI CAVOLO NCI SEI UN ORA"
- 15/10 22:50: "MA PERCHE CI STAI METTENDO COSI TANTO TEMPO"
- 15/10 23:40: "MA SMETTILA LI HO TROVATI TUTTI"
- 16/10 12:09 (dentro il messaggio lungo): "questa copertina fa schifo al cazzo sincero"
- 16/10 19:37: "ti orego fai veloce ... noin metterci 3 anni come sempre"
- Nei mini-dossier non c'è nessun "ok" o "bene" suo.

## 7. Promesse non mantenute o cose lasciate a metà
- PNG dei loghi: solo loghi.mjs. Il modello offre "PNG bianchi gia' ritagliati" (22:02) senza farli.
- "te lo compongo io in 2 minuti" (16/10 16:50): copertina non montata. Copertina non generata.
- Titolo: 12 proposte (15/10 21:57), nessuna scelta. Salvataggio in 09-system-one.json chiesto ok, non eseguito.
- Video in 01 VIDEO non copiato ("dimmi tu se lo metto").
- Pubblicazione su YouTube: chiesta se fattibile (15/10 20:56, 16/10 12:09), mai eseguita. Nessun upload.
- gliner-crop.mjs e Qwen3.6-35B: lasciati senza ripresa.

## 8. Cose nominate da segnare in lista
- Scegliere il titolo tra le 12 proposte e aggiornare 09-system-one.json. Titolo "perfetto, senza errori" (16/10 15:24).
- PNG dei loghi della gara (OpenAI, Qwen, Cloudflare, Liquid): "servono quelloi della gara" (15/10 22:00). Se manca il logo vero, quello più conosciuto dell'azienda (22:01).
- Copertina: base con titolo e loghi intorno (22:03); frame con scritte verdi (22:05); font SF e italic.
- Video in 01 VIDEO (sarà il 31).
- Tag YouTube: WhyLocalLM, System One, AI locale, ... (16/10 20:21). Lista completa non nel mini-dossier.
- Scelta del metodo: Studio via Playwright oppure API con OAuth. Risposta sua non riportata.
- Pubblicazione YouTube: solo su richiesta esplicita (Chrome aperto blocca il profilo).

## 9. Rischi
- Foto di identità di Whyed (2-Foto-2.jpg, 3-Foto-3.jpg in codex-remote-attachments) usate come ancora nei prompt, con descrizione del volto (p01). Nel pezzo 2 la foto per la copertina è dato personale, non caricata.
- Loghi di terzi previsti in copertina, scaricati da GitHub, Hugging Face, LobeHub: uso da verificare.
- loghi.mjs scarica da CDN; eseguito dopo correzione (p02).
- Nessun upload o invio verso l'esterno, nessun file cancellato. Svuotati so-frames e so-odd (temp, p01).
- Chrome aperto con 22 processi e profilo bloccato (p02).
