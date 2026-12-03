# WhyAlexa
Stato: IMPLEMENTATO MA NON VERIFICATO — prova: il registro (registro.jsonl) mostra una prova vocale vera il 04/11 (ora e data chiesti a voce, risposta in 4-6 s). Dopo il 04/11 nessuna voce nel registro e ascolto.py non risulta avviato da nessun task. Gira da solo solo il server con i "sogni" notturni.

1. Identita: assistente vocale sul PC di Whyed. Un microfono ascolta, un modello Claude (Haiku di base, Sonnet per i sogni) fa le cose sul PC, una voce neurale risponde. Memoria e personalita in file MD.

2. Dove sta
- PC: E:\Dev\WhyAlexa. 40 file fuori da node_modules, circa 366 KB. Ultima modifica del codice 04/11 (server.js, ascolto.py). Il 17/11 sono cambiati solo i file generati (registro.jsonl, anima\memoria.md, sogni.md). NON e un repo git. Nessun repo GitHub trovato in E:\Dev ne in memoria. Nel Mac (cartella Progetti) nessuna cartella WhyAlexa.
- E:\Dev\WhyAlexa-anima, citata nell agente: NON esiste.
- Agente: C:/Users/[utente]\.claude\agents\whyalexa.md [visto].
- Altro documento: E:\Lavori\RICERCA-ALEXA-03-11.md (esiste, non aperto).
- Avvio: il task di Windows "WhyAlexa" risulta in esecuzione [visto, Get-ScheduledTask]: avvia server.js (avvia-nascosto.vbs lo rialza dopo 5 s). Il task "WhyAlexaAscolto" per il microfono NON esiste.

3. Perche e nato [dichiarato, memoria 03/11]: "Alexa ascolta bene ma fa schifo a fare". Whyed voleva una protesi mentale: chiedere a che punto sono i lavori, le sessioni aperte, poi risveglio, TV, sonno, luci Nanoleaf.

4. Problema che risolve: avere un assistente che ascolta a voce e agisce davvero sul PC (aprire siti, leggere STATO.md, contare sessioni), con frasi cortissime per dislessia e ADHD.

5. Funzioni reali [visto nel codice]
- ascolto.py (4,7 KB): microfono (device 3 webcam, 1 Focusrite) -> Groq whisper-large-v3-turbo -> parola d attivazione (computer, pc, why alexa, jarvis e storpiature) -> POST /api/ascolta -> risposta letta con edge-tts, voce it-IT-ElsaNeural. 10 s di conversazione dopo una risposta. Filtro anti "sottotitoli/grazie".
- cervello.js (6 KB): lancia `claude -p` con modello haiku, strumenti Bash, PowerShell, Read, Write, Edit, Glob, Grep, WebFetch, WebSearch, accesso a E:\ e C:/Users/[utente] Una frase alla volta, conversazione continua 5 minuti, conferma per azioni irreversibili (scritto nel prompt identity.md).
- Sogni: ogni notte dopo le 3 rilegge il diario e aggiorna memoria.md e sogni.md (Sonnet).
- anima\: identity, soul, memoria, sogni, 9 skill piccole (apri-cose, buongiorno, buonanotte, bentornato, sessioni-attive, stato-lavori...), diario.
- server.js (19 KB) + pannello.html (30 KB): pannello su http://127.0.0.1:3737, legge Echo con alexa-remote2 (cronologia, routine, sveglie, liste), comandi PC con conferma, registro azioni, token nel pannello.
- Luci Nanoleaf, TV, risveglio (Wake-on-LAN): nessuna traccia nel codice (0 occorrenze di nanoleaf/wake/wol in server.js). IDEA NON IMPLEMENTATA. identity.md dice "Nanoleaf non ancora collegate".
- Skill Alexa "guai alexa" (cartella skill\, index.js): inutile, lo dice la memoria stessa. Ascolto Echo spento (serve WHYALEXA_ECHO=1).

6. Componenti: Node.js, alexa-remote2 (unica dipendenza), Python (sounddevice, soundfile, numpy, requests, edge-tts), Groq Whisper, claude CLI (Haiku, Sonnet), Edge TTS. Cookie Amazon in E:\Chiavi\alexa-cookie.json e chiave Groq in E:\Chiavi: contiene riferimenti a credenziali, nessun valore copiato.

7. Test e risultati
- Nessun test automatico (package.json: "no test specified").
- registro.jsonl, 118 righe, 03/11 - 17/11: 25 avvii del server, 18 comandi "parla speak" (Echo), 14 chiamate al cervello con risposta, 5 "voce sentita", 3 "mic pc sentito" tutte il 04/11 (esempi: "che giorno e oggi" -> "Oggi e mercoledi 4 novembre 2026" in 4 s; "che ore sono" -> "Sono le 18 e 50" in 6 s), 3 "voce pc non permesso". Il 17/11 il registro ha solo l avvio server delle 11:54 (nessun uso).
- ascolto.log (04/11): ascolto attivo, microfono 3; una frase in spagnolo trascritta male ("Siento que fui charabas...") = il microfono prende rumore, il filtro non e perfetto.
- sogni.md: una voce per ogni notte dal 03/11 al 17/11 (15 notti), ultima 17/11 03:29. Prova che il server e il ciclo notturno girano da soli. Limite [visto]: il diario ha solo 2 file (03 e 04/11), quindi i sogni rielaborano le stesse due giornate.
- accoppia.log: accoppiamento Amazon riuscito il 03/11.
- Non lanciato nulla da me (niente server, niente microfono).

8. Cosa funziona / cosa no
Funziona [prova]: server e sogni notturni da soli per 15 giorni; una prova vocale end to end il 04/11.
Dichiarato ma non provato dopo: uso quotidiano, risposte sui lavori, apertura siti.
Non funziona o manca: ascolto non avviato con il PC (serve OK di Whyed al task), latenza circa 7 s (dichiarata, il registro mostra 4-6 s), Nanoleaf, TV, Wake-on-LAN, memoria Alexa+, skill Alexa custom abbandonata, nessuna voce dopo il 04/11. Whyed era furioso il 04/11 (skill che blocca la voce, risposte doppie).

9. Maturita: 2/5. Catena completa scritta e provata una sera, ma abbandonata dopo; metà delle funzioni sognate (TV, luci, risveglio) non esistono.

10. Competenze: pipeline voce completa (VAD semplice, STT, LLM con strumenti, TTS), integrazione Alexa non ufficiale, agente con memoria in file e "sogni" notturni, prompt per utente DSA, gestione dei permessi con conferma, task Windows con rialzo automatico.

11. Personalizzabile per altri: poco. Percorsi E:\, microfono, voce, prompt, lingua e account Amazon sono suoi e cablati. Un cliente richiederebbe config e installer. [ipotesi]

12. Settori: assistenti vocali per persone con difficolta di lettura/scrittura, studi professionali, uffici dove le mani sono occupate (officine, cucine, studi musicali). [ipotesi]

13. Problemi aziendali: accesso a informazioni e file a voce, promemoria, stato dei lavori senza aprire programmi. [ipotesi]

14. Lavoro mancante prima di un cliente
- Task di avvio per ascolto.py (serve il via di Whyed) e prova a voce di una settimana con registro.
- Ridurre la latenza e il rumore (wake word locale invece di trascrivere tutto su Groq).
- Sicurezza: Haiku ha Bash e PowerShell con accesso a tutto E:\ e al profilo, con pochi limiti: serve lista di azioni permesse prima di darlo ad altri.
- Costi: misurarli. Ogni frase sentita (anche rumore) fa una chiamata Groq; ogni risposta lancia claude -p; i sogni notturni usano Sonnet.
- TV, luci Nanoleaf, risveglio (se si vogliono ancora); decidere cosa farne dell Echo.
- Mettere in git, config separata, test.

Costi API [ipotesi, non misurati]: Groq Whisper a pochi centesimi l ora di audio; claude -p via abbonamento di Whyed (non ho visto i conti); Edge TTS gratuito. Nessun dato di consumo in file.

15. Potenziale commerciale: basso come prodotto (Alexa, Google e agenti vocali esistono e Amazon puo cambiare l accesso non ufficiale). Medio come componente/idea (assistente vocale personale per DSA, voce + memoria in MD) dentro altri progetti Why. [ipotesi] Nessun prezzo.

16. Assistenza e manutenzione: rinnovo cookie Amazon, aggiornamento alexa-remote2, controllo chiavi, pulizia registro, monitoraggio costi, revisione permessi del cervello.

Fonti lette: ISTRUZIONI-SCHEDA.md; scheda WhyLive.md; agente whyalexa.md; memorie progetto-whyalexa-cervello-03-11 e feedback-dire-subito-limiti-e-voce-edge-test; E:\Lavori\STATO.md (righe 331-334 da grep); in E:\Dev\WhyAlexa: elenco cartella, package.json, ascolto.py (prime 60 righe), ascolto.log, ascolto.err, cervello.js (prime 50 righe e grep), avvia-nascosto.vbs, accoppia.log (prime righe), registro.jsonl (conteggi, testa e coda), anima\identity.md, memoria.md (inizio), sogni.md (inizio e intestazioni), elenco anima, skill, dati; grep su server.js; Get-ScheduledTask per i task WhyAlexa.
Fonti non lette: server.js per intero, pannello.html, leggi.js, vedi.js, skill\index.js, RICERCA-ALEXA-03-11.md, skill anima dettaglio, STATO.md oltre le righe trovate, E:\05 BACKUP. Non verificato se il server risponde oggi (niente avvii ne controlli di porta).
Licenze e dipendenze: licenza non indicata (ISC nel package.json, vuoto). alexa-remote2 (non ufficiale, uso a rischio sui termini Amazon).
Relazioni: WhyOffice (chiave Groq), WhyCam e WhyLive (ascolto/microfono), WhyLocalLM e Why agente locale (possibile cervello locale al posto di Haiku), WhyLife (voce per messaggi personali), widget (tessera WhyAlexa).
