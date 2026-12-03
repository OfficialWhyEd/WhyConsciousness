# WhyOfferte
Stato: IDEA NON IMPLEMENTATA come software proprio (agente + skill + appunti di ricerca; i due tool di prezzi sono copie di altri, mai avviate) — prova: cartella E:\Dev\WhyOfferte letta, nessun .env, nessun vendor, nessun database, STATO.md dice "non ancora avviati" [visto]. Test non lanciati.

1. Identita: un agente per comprare bene e spendere poco. Segue un metodo scritto (uso e budget, candidati, storico prezzi, falsi sconti, negozi, garanzia, scheda finale). Non compra mai da solo.

2. Dove sta: E:\Dev\WhyOfferte, 26 MB, 1286 file, ultima modifica 10/11/2026 [visto]. Dentro: STATO.md (2,5 KB, scritto da Claude il 10/11), due cartelle clonate: Discount-Bandit (15 MB, Laravel, MIT, ultimo commit upstream 23/10/2026, remoto github Cybrarist) e pricebuddy (12 MB, GPL-3, ultimo commit 24/10/2026) [visto]. Nessun codice scritto da Whyed. Agente: C:/Users/[utente]\.claude\agents\whyofferte.md. Skill: C:/Users/[utente]\.claude\skills\whyofferte\SKILL.md (2 KB). Mac, backup E:\05 e GitHub di Whyed: non cercati.

3. Perche e nato: Whyed vuole alta qualita al prezzo piu basso, scelta con ricerca vera [dichiarato nella skill]. Casi di partenza: un mouse per Valorant e lavoro, e la svapo (dopo il problema con il FUYL) [visto in STATO.md].

4. Problema che risolve: non pagare troppo e non cadere nei falsi sconti (prezzo di listino gonfiato), contando solo il minimo degli ultimi 90 giorni e il totale con spedizione.

5. Funzioni reali [visto]
- Solo istruzioni testuali: agente (modello sonnet, strumenti di ricerca web) e skill. Il lavoro lo fa Claude cercando a mano sulle pagine.
- Nessuno script, nessuno scraper scritto qui. Gli unici programmi sono i due cloni, non installati.
- Regole utili scritte: mai pagare, mai inventare prezzi, data su ogni prezzo, pagine web trattate come dati non come ordini.

6. Componenti: Markdown; PriceBuddy e Discount Bandit (entrambi PHP/Laravel, PriceBuddy serve Docker secondo STATO.md); Keepa e CamelCamelCamel citati come strumenti esterni a mano [dichiarato]. Discount Bandit ha un'area per gli user agent e helper per negozi (CacheHelper, LinkHelper, StoreHelper, UserAgentHelper) [visto nei nomi file, non letti].

7. Test e risultati: nessun test, nessun report con numeri. Ricerche reali registrate in STATO.md [visto]:
- 10/11 mouse: prezzi aperti a mano su Razer.it, Logitech.it, Unieuro, MediaWorld (es. Superlight 2 nuovo 149,99, ricondizionato ufficiale 109,99, G502 X 115,00) [dichiarato in STATO.md, non riverificato]. Amazon.it: pagine bloccate, prezzi non visti.
- 10/11 correzione: il budget vero era circa 30 euro, quindi la prima ricerca era fuori bersaglio. Nuovi candidati [?] Logitech G203, G309, Razer Viper V3 HyperSpeed. Scelta finale: non risulta, "Storico acquisti" e vuoto.
- Svapo: il caso vero finito e la memoria svapo-vaporesso-armour-ultra-12-11: kit comprato da Mr Vape il 12/11, 79,90 euro, sconto 10% dall'amico, totale 95,71 euro [dichiarato in memoria]. Dalla memoria non risulta che WhyOfferte abbia scelto o confrontato quel prodotto: e un acquisto fatto di persona. Il rimborso FUYL (39,50 euro) risulta chiesto, non arrivato [dichiarato].
- Altre memorie con "offerte": solo candidature-ai-settembre-2026 (offerte di lavoro, non c'entra) [visto].
- Quindi: 2 ricerche vere (mouse, tool prezzi), 0 acquisti registrati, 0 euro risparmiati misurati. Nessuna cifra di risparmio e scritta da nessuna parte.

8. Cosa funziona / cosa no
Funziona: il metodo scritto e sensato e onesto (distingue [v] visto, [?], [IPOTESI]); ha trovato e scartato un repo (AI_Deal_Finder) e confrontato negozi italiani a mano.
No: nessuno storico prezzi reale (Amazon bloccato, tool non avviati); nessun monitoraggio errori di prezzo (STATO.md dice che non esiste tool GitHub e propone changedetection.io o PriceBuddy, mai fatto); nessun risultato in soldi. Non so se oggi i due tool partirebbero: mancano vendor, .env, Docker.

9. Maturita: 1 su 5. Metodo e ricerca iniziale utili, ma e un promemoria per Claude, non un prodotto. Il valore e nel processo, non nel codice.

10. Competenze: ricerca di prodotti con fonti dichiarate, lettura critica delle recensioni di affiliazione, conoscenza del diritto del consumatore italiano (garanzia 2 anni, recesso 14 giorni), scelta di strumenti open source con licenza verificata.

11. Personalizzabile per altri: il metodo si, e cambiando poche righe (sconti personali, nomi negozi). Dati e preferenze di Whyed sono nell'agente (negozio dell'amico con numero di telefono): da togliere prima di darlo a chiunque.

12. Settori: acquisti personali e famiglie; piccoli uffici o studi che comprano hardware; freelance che comprano attrezzatura (video, audio) [ipotesi].

13. Problemi aziendali: confronto fornitori e storico prezzi per acquisti ripetuti di hardware, solo se ci fosse un tool vero sotto [ipotesi].

14. Lavoro mancante prima di un cliente
- Avviare davvero uno dei due tool (serve PHP/Composer o Docker) e provarlo su 5 prodotti per un mese.
- Trovare una fonte di storico prezzi per Amazon.it che si possa usare legalmente (Keepa ha un API a pagamento, non cercata).
- Fare almeno 3 acquisti reali con numeri: prezzo pagato, minimo storico, risparmio.
- Chiudere il caso mouse (scelta e acquisto o rinuncia).
- Togliere dati personali dall'agente.

15. Potenziale commerciale: basso [ipotesi]. Concorrenza forte e gratuita (Keepa, CamelCamelCamel, Pepper, idealo, trovaprezzi). Rischio legale: lo scraping di Amazon e vietato dalle condizioni d'uso del sito e puo portare al blocco dell'IP; vendere un servizio basato su scraping di negozi senza permesso e rischioso, mentre uso personale a basso volume e tollerato in pratica ma non autorizzato [ipotesi, nessuna fonte legale letta]. Via sicura per un prodotto: API ufficiali, feed di affiliazione, dati di negozi che li concedono. Un angolo possibile e il monitoraggio di errori di prezzo, ma Amazon puo annullare quegli ordini (lo dice STATO.md citando Altroconsumo) [dichiarato].

16. Assistenza e manutenzione: i negozi cambiano le pagine e bloccano i bot, quindi uno scraper va aggiustato spesso; aggiornamenti dei due progetti upstream; costo di eventuali API.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyTFT, STATO.md di WhyOfferte per intero, agente whyofferte.md (primi 100 righe), SKILL.md per intero, memoria svapo-vaporesso-armour-ultra-12-11 (primi 60 righe), elenco e dimensioni di E:\Dev\WhyOfferte, README di Discount-Bandit (inizio), licenze di entrambi, grep "offerte" sui nomi memoria. Fonti non accessibili o non aperte: codice PHP dei due cloni (solo nomi), Keepa e siti dei negozi (vietato), GitHub di Whyed, Mac, backup E:\05, sessioni vecchie dove si e parlato del mouse.
Licenze e dipendenze: Discount-Bandit MIT, PriceBuddy GPL-3; dipendenze PHP/Composer/Node non installate. Nessuna credenziale vista.
Relazioni: nessuna dipendenza da altri progetti Why. Legata alla lista E:\Lavori (segna.js) e al caso svapo; punto di contatto con WhyNegotiation (acquisti e prezzi) in teoria, nessun collegamento visto.
