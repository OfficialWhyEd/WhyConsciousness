# WhyCommercialist
Stato: IDEA NON IMPLEMENTATA (solo ricerca) — prova: 14 file di ricerca del 07/11/2026 letti in parte [visto]. Nessun agente, nessuna skill, nessun codice. L'agente WhyNegotiation lo cita come "quando esiste".

1. Identita: un futuro agente "commercialista" per Whyed (fisco e regole per vendere servizi in Italia). Oggi esiste solo la ricerca di base, scritta da 12 agenti Haiku e riassunta da Claude.

2. Dove sta [visto]
- E:\Dev\WhyCommercialist\Documentazione\RICERCA-FISCO-07-11: 14 file Markdown (00-BRIEF, 01 a 12, SINTESI), circa 56 KB, tutti creati il 07/11/2026 tra le 01:09 e le 01:13. Nessun repo git, nessun altro file.
- Agente C:/Users/[utente]\.claude\agents\whycommercialist.md: NON esiste. Skill omonima: NON esiste (controllato con ls).
- Mac, backup E:\05, GitHub: non cercati.

3. Perche e nato [visto, 00-BRIEF]: Whyed in Sardegna, nessuna partita IVA, inizia a farsi pagare lezioni sugli agenti AI (prima cliente Renee, 90 euro a lezione). Vuole capire come funziona davvero, come fanno gli altri e come pagare il meno possibile in modo legale.

4. Problema che risolve: non sapere quando serve la partita IVA, cosa dichiarare, quali tasse e contributi, se serve la ricevuta.

5. Funzioni reali [visto]: solo documenti, nessuna funzione. Il brief fissa regole buone: solo strade legali, fonti primarie, ogni fatto con URL e data, marcatura [v] verificato / [?] secondario / [IPOTESI].

Cosa dice la ricerca (per quello che ho letto: SINTESI, BRIEF, file 01, 02, 04, 11, 12). Tutto va riletto da un professionista.
- Occasionale: reddito diverso art. 67 TUIR [?]. Sotto 5.000 euro l'anno niente INPS; sopra, Gestione Separata solo sulla parte oltre 5.000. Fonte INPS (scheda agg. 07/10/2025 e circolare 8 del 03/02/2026) [v, letta da estratto]. L'aliquota 33,72% con riparto 1/3 lavoratore e 2/3 committente NON e stata trovata nel testo letto [?].
- Ritenuta 20%: solo se chi paga e impresa o professionista. Con una privata nessuna ritenuta [?]. Una pagina AdE conferma il 20% a titolo d'acconto per i residenti [v].
- Bollo: ricevuta non obbligatoria tra privati (art. 1199 c.c. [v]); se la ricevuta c'e e supera 77,47 euro, bollo 2 euro [?, soglia non letta nella norma]. Chi lo paga e se si addebita al cliente: non trovato. Dal 2027 il bollo passa nel Testo unico D.Lgs. 123/2025 [?].
- Il guadagno va dichiarato comunque [?]. Non dichiarare: sanzione fino al 120% dell'imposta [?]; ravvedimento entro 90 giorni [v AdE].
- Lezioni regolari non sono occasionali: Risposta AdE 63 del 08/03/2024, 5 o 6 lezioni a settimana = abitualita = partita IVA. Letta solo da commenti [?]. Nessuna soglia fissa. Questo e il punto piu importante.
- Forfettario: fino a 85.000 euro, 15%, oppure 5% per i primi 5 anni se nei 3 anni prima non c'era attivita simile [v AdE]. INPS gestione separata 26,07% [v]. Coefficiente di redditivita: non verificato.
- IRPEF 2026: 23% fino a 28.000, 33% fino a 50.000, 43% oltre [v, Camera, 30/10/2026]. Addizionale Sardegna circa 1,23% [?].
- Simulazioni nel file 04 (es. 900 euro: circa 225 di tasse; 3.000: circa 751) sono [IPOTESI] senza detrazioni verificate, la sintesi stessa le dice "troppo alte" e da non usare.
- Contratto a distanza: recesso 14 giorni per consumatori (artt. 45, 52 Codice del consumo [v]); si evita con richiesta scritta di iniziare subito (art. 59 lett. a [v]). Penale per disdetta tardiva: nessuna norma, solo prassi [?].
- Leve giovane/Sardegna: Resto al Sud 2.0 fino a 40.000 euro a fondo perduto, serve partita IVA [v Invitalia, non riaperto da me]. Rientro giovani Sardegna: avviso non uscito.

6. Componenti: nessuna. Idee di costruzione dal file 11: ondata/normattiva_2_md (MIT) per le norme in Markdown, API Normattiva OpenData (licenza da verificare), php-e-invoice-it solo come spunto (GPL-3). Nessun agente commercialista italiano trovato [dichiarato]. Prezzi di mercato (Fiscozen circa 499 euro l'anno, commercialista 900-1500) [?].

7. Test e risultati: nessuno. Nessun test, nessun uso reale.

8. Cosa funziona / cosa no
Funziona: ricerca ordinata, onesta sui propri limiti, con elenco "non verificato" e una regola chiara (cita fonte e data, dire "non so" se incerto).
No: le fonti sono citate con URL e data di apertura, ma molte sono blog (Fiscozen, Money.it) marcati [?]; i testi di legge primari (TUIR art. 67, DL 269/2003 art. 44, DPR 642 art. 13) NON sono stati letti perche Normattiva si apriva troncato. Molte pagine AdE davano 404 o PDF illeggibili. E un lavoro di una notte con agenti Haiku: nessun professionista l'ha controllato.

9. Maturita: 1 su 5. Ricerca preliminare utile, nessun prodotto.

10. Competenze: ricerca guidata da fonti primarie, metodo di marcatura della certezza, attenzione a legalita (elusione vs evasione), progettare un agente prudente che dice "non so".

11. Personalizzabile per altri: la ricerca e di base generale (occasionale, bollo, forfettario) ma riferita a Sardegna e al caso Whyed. Un agente futuro sarebbe riusabile da freelance italiani, ma e rischioso: consulenza fiscale errata ha costi reali [ipotesi].

12. Settori: freelance, artisti, formatori, piccoli creator.

13. Problemi aziendali che risolve: capire il regime giusto prima di fatturare, evitare ricevute o bolli sbagliati, preparare le domande per il commercialista.

14. Lavoro mancante

E PRONTA PER VENDERE DOMANI lezioni, video e mix? NO, non come guida fiscale da seguire senza controllo. Motivi:
- Lezioni: l'occasionale vale per poche lezioni sparse. Se diventano regolari (e Whyed dice di parlarne "tutti i santi giorni" come lavoro, memoria 08/11) il rischio abitualita e reale e la partita IVA potrebbe servire. La ricerca non da una soglia.
- Video e mix: la ricerca parla quasi solo di lezioni. Non copre video, produzione musicale, mix per artisti, ne diritti d'autore o cessione di opera. Il PLAYBOOK di WhyNegotiation ha prezzi solo per lezioni. [visto: SINTESI e file letti non li trattano]
- Il rischio "5% forfettario": se prima si lavora come occasionale e poi si apre la partita IVA, non e chiaro se l'occasionale conti come attivita precedente. La sintesi dice di chiederlo PRIMA.
- Dati scaduti o instabili: riforma TUIR e bollo dal 2027, soglie e aliquote a cavallo d'anno.

Da controllare con un commercialista (domande, tutte dal materiale letto):
- Con la frequenza attuale delle lezioni serve gia la partita IVA?
- Soglia 5.000 euro: annua o per committente? Chi paga i 2/3 INPS se la cliente e privata?
- Bollo su ricevuta da 90 euro, addebito al cliente, cambio 2027.
- Forfettario con 5%: effetto di un periodo come occasionale, coefficiente ATECO per lezioni, video e musica.
- Detrazioni, addizionale comunale, calcolo vero delle tasse.
- Clausola di recesso, penali, privacy delle registrazioni.
Per costruire l'agente: leggere i testi primari su Normattiva, scaricare davvero le circolari INPS e AdE, ampliare a video e musica (cessione diritti, IVA), poi scrivere agente + skill con regola dura "non e consulenza, cita fonte e data, rimanda al professionista".

15. Potenziale commerciale: basso come prodotto [ipotesi] (responsabilita alta, i commercialisti online esistono); medio come strumento interno per Whyed, utile soprattutto per preparare domande al professionista e per pulire i numeri del playbook di WhyNegotiation. Niente prezzi inventati.

16. Assistenza e manutenzione: aggiornare a ogni legge di bilancio (aliquote, soglie, bollo, Testo unico dal 2027), rileggere le fonti primarie, far rivedere da un professionista ogni anno.

Fonti lette: ISTRUZIONI-SCHEDA.md, scheda WhyNegotiation.md, SINTESI.md, 00-BRIEF.md, 01-prestazione-occasionale.md, 02-ricevuta-e-bollo.md (per intero), 04-quanto-si-paga.md (prime 40 righe), 11-tool-e-ai-esistenti.md (prime 25), 12-condizioni-e-mini-contratto.md (prime 30), memoria feedback-lavoro-attuale-freelance-lezioni-ai-artisti.md (prime righe), elenco file con date e dimensioni.
Fonti non aperte: file 03, 05, 06, 07, 08, 09, 10 (solo riassunti dalla SINTESI [dichiarato]), le pagine web citate (non riaperte, niente web), l'agente e la skill (non esistono).
Licenze e dipendenze: nessun codice. Candidati citati: normattiva_2_md (MIT), php-e-invoice-it (GPL-3, solo spunto). Nessun dato personale sensibile nella scheda.
Relazioni: WhyNegotiation (il PLAYBOOK rimanda al commercialista per fisco e bollo; i valori "non verificato" dei due progetti coincidono: recesso 14 giorni, bollo 2 euro, soglia 77,47), WhyMail e lavoro freelance (memoria 08/11), WhyResearch (stesso stile di ricerca con schede e verdetti).
