# WhatsAppInvio
Stato: IMPLEMENTATO MA NON VERIFICATO DA ME (usato davvero da Whyed secondo la memoria) — prova: codice presente e letto, nessuno script lanciato da me. La memoria dichiara invio testo, invio file, ascolto e 182 gruppi provati il 05/09/2026.

1. Identita: ponte WhatsApp da riga di comando con la libreria Baileys. Manda testo e file, ascolta i messaggi, elenca i gruppi, trascrive i vocali in locale. Niente browser. [visto nel codice, dichiarato nel LEGGIMI]

2. Dove sta
- E:\Dev\WhatsAppInvio: 2,6 MB senza node_modules e auth. Nessun .git locale [visto].
- Repo GitHub privata: OfficialWhyEd/WhyWhatsApp, ultimo push 24/09/2026 [visto]. Contiene solo codice e documenti (.gitignore, CLAUDE.md, CONSEGNA.md, README.md, .cmd, script .js, package.json, trascrivi-vocale.py). Nell elenco root NON ci sono auth ne CONVERSAZIONI.md ne log [visto con gh api]. Non ho letto il contenuto del .gitignore.
- Copia vecchia in E:\05 BACKUP\BACKUP WHYED da C\Dev\WhatsAppInvio: stessi script. Differenze: CONVERSAZIONI.md diverso, e solo nella copia attuale ci sono ascolta-otp.log, messaggi-ricevuti.log e 52 vocali .ogg [visto con diff -q].
- Cartelle sessione: auth (2706 file) e auth-scaduta-20260928-005347 (2890 file). NON aperte.
- Mac: non cercato.

3. Perche e nato: la notte del 27/08/2026 WhatsApp Web scartava gli allegati automatizzati, quattro tentativi col browser falliti. Allora si e passati al protocollo diretto [dichiarato nel LEGGIMI]. Regola di Whyed 05/09: mai piu il browser per WhatsApp [dichiarato in memoria whatsapp-baileys-uso].

4. Problema: mandare file (zip, pdf, audio) e leggere risposte su WhatsApp senza passare dal browser e senza mani.

5. Funzioni reali [visto nel codice]
- invia.js: file come documento, tipo dedotto dall estensione, modo --collega per il QR.
- manda.js e manda-testo.js: messaggio di testo a numero o gruppo.
- ascolta.js: ascolta N secondi, scrive su file di log, opzione --sveglia, scarica i vocali e li trascrive con faster-whisper locale (Python in E:\AcapellaLab).
- gruppi.js e descrizione-gruppo.js: elenco gruppi, lettura e cambio descrizione.
- leggi-chat.js: storico chat. La memoria dice che NON funziona oltre il primo collegamento.
- Due file .cmd per collegare e vedere i gruppi (letti, non lanciati).

6. Tecnologie: Node.js (moduli ES), baileys 7 rc14, qrcode-terminal, @hapi/boom, Python e faster-whisper per i vocali. Nel package.json c e anche @whiskeysockets/baileys 6.7, che la memoria dice dare errore 405: ridondante.

7. Test: nessun test automatico (npm test e solo un segnaposto). Prove manuali dichiarate in memoria, 05/09. Io non ho lanciato nulla.

8. Cosa funziona / no
- Dichiarato funzionante: testo, file, ascolto, gruppi, descrizione gruppo.
- Non funziona: storico chat.
- La sessione e scaduta: esiste una cartella auth-scaduta del 28/09, poi auth nuova al 13/10 [visto dalle date]. Oggi la sessione attuale puo essere valida o no, non verificato.
- Il file ascolta-otp.log (1274 righe, 18/09) fa pensare a un uso per leggere codici di verifica: [ipotesi], non letto.

9. Maturita: 2 su 5. Utile e provato a mano, ma senza test, senza gestione errori formale, sessione scaduta una volta, dipende da una libreria non ufficiale.

10. Competenze: reverse protocol WhatsApp via Baileys, Node ESM, pipeline vocali locale con whisper, automazione senza browser, documentazione di consegna.

11. Personalizzabile per altri: tecnicamente si, ogni utente scansiona il suo QR. Ma e un attrezzo per una persona su un PC, non un prodotto.

12. Settori: piccole attivita che mandano file o promemoria ai clienti, studi, freelance. [ipotesi]

13. Problemi aziendali: invio documenti e avvisi senza passare a mano da WhatsApp Web.

14. Lavoro mancante prima di un cliente
- Passare alla WhatsApp Business API ufficiale (Cloud API) invece del client non ufficiale.
- Test automatici, gestione riconnessione, coda messaggi, limiti di invio.
- Rimuovere la libreria doppia dal package.json.
- Separare dati (log, vocali, CONVERSAZIONI) dal codice, cifrare o proteggere la sessione.
- Consenso e informativa privacy GDPR per chi riceve e per chi viene ascoltato.

15. Potenziale commerciale: basso come prodotto [ipotesi]. Un client non ufficiale non si puo vendere a clienti: rischio ban del loro numero e violazione dei termini WhatsApp. Valore alto invece come strumento interno.

16. Assistenza: alta e continua se venduto, perche Baileys si rompe a ogni cambio del protocollo. Per uso interno basta aggiornare la libreria quando rompe.

Rischi
- Sessioni WhatsApp su disco in chiaro: auth e auth-scaduta (circa 5600 file in totale) equivalgono a una password dell account. Sono presenti anche nella copia di backup (auth, non conteggiata). Vanno tenute fuori da cloud e repo. Nella repo GitHub non risultano [visto elenco root].
- Rischio ban: il LEGGIMI stesso dice che WhatsApp puo sospendere gli account con client non ufficiali. Uso con il numero personale, quindi il danno sarebbe sul numero vero. Ascolto di 182 gruppi e invio a gruppi aumentano il rischio.
- Dati personali: CONVERSAZIONI.md (97 righe, 5,5 KB, 13/10), messaggi-ricevuti.log (698 righe, 18/09), ascolta-otp.log (1274 righe, 18/09), collega.log, 52 vocali .ogg di terzi con trascrizioni. NON letti. Contengono messaggi e voci di altre persone. Nel LEGGIMI c e una tabella con un nome e un numero di telefono reale: non riportato qui. Sarebbe da togliere se la repo diventasse pubblica o condivisa.
- Chiavi: nessuna chiave API vista nel grep di ascolta.js, invia.js, manda.js, leggi-chat.js, trascrivi-vocale.py (solo parole come key di Baileys). Non ho letto tutti i file per intero.
- Dipendenza esterna: ascolta.js usa Python in E:\AcapellaLab (sul disco E).

Valore interno: alto in teoria. Puo servire a WhyNegotiation (bozze e risposte) e WhyDama, che oggi lavorano con blocchi da copiare e "niente invii senza il suo via". Va usato solo con quella regola. Per WhyBot non e il canale giusto (e per live). Collegamenti con questi progetti [ipotesi], non verificati nel codice.

Fonti lette: LEGGIMI.md, package.json, i due .cmd, ascolta.js (head 100), invia.js, manda.js, leggi-chat.js (head 40), elenco file, gh repo view e api contents, memoria whatsapp-baileys-uso.md (head 30), diff -q tra le copie.
Fonti non accessibili o non aperte per privacy: cartelle auth*, CONVERSAZIONI.md, tutti i log, vocali, gruppo.txt, descrizione-live-time.txt, contenuto .gitignore e CLAUDE.md della repo.
Licenze: ISC dichiarata nel package.json, vuoto l autore. Baileys e non ufficiale e di terzi.
Relazioni: memorie invio-file-whatsapp e whatsapp-gruppo-live-time; repo WhyWhatsApp; WhyNegotiation, WhyDama [ipotesi].
