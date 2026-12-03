# Come si scrive una scheda (per gli agenti)

REGOLE DI SICUREZZA, ASSOLUTE
- SOLA LETTURA. Non modificare, spostare, cancellare nulla. Niente git commit/push/pull/checkout, niente npm install, niente pip install, niente avvio di server.
- Puoi: ls, find (con -maxdepth), cat/head di README e documenti, `git -C <dir> log --oneline | head`, `git -C <dir> log -1 --format=%ci`, `gh repo view OfficialWhyEd/<nome>`, `gh api repos/OfficialWhyEd/<nome>/commits?per_page=5`, contare file. Puoi lanciare i test SOLO se sono gia installati e veloci (es. `node --test`, `npm test` gia pronto) con timeout 60 s; se serve installare, NON farlo e scrivi "test non lanciati".
- Mai copiare chiavi, token, password, email private nelle schede. Se le vedi, scrivi solo "contiene credenziali in <file>".
- Evita node_modules, .git interni, venv, cache. Non leggere file enormi: head -100 al massimo.
- L'unica cosa che scrivi: un file per progetto in E:\Lavori\WHYLIFE\RICOGNIZIONE\schede\<Nome>.md

STATI (uno solo, con la prova)
FATTO VERIFICATO (c'e un test passato, un report con numeri e data, o l'hai fatto girare tu) / IMPLEMENTATO MA NON VERIFICATO (codice c'e, nessuna prova che giri) / PROTOTIPO / IN SVILUPPO / IDEA NON IMPLEMENTATA / IPOTESI COMMERCIALE.
Mai dichiarare cose che non hai visto. Distingui sempre: [visto] dal codice o file, [dichiarato] dal README o memoria, [ipotesi] tua.

FORMATO SCHEDA (italiano, frasi corte, niente trattini lunghi)
# <Nome>
Stato: <STATO> — prova: <una riga>
1. Identita: cos'e in una frase
2. Dove sta: percorsi PC, Mac (copia in E:\Cervello\1 DAL MAC\OPENCLAW-DAL-MAC\home), backup vecchio Windows (E:\05 BACKUP), repo GitHub. Dimensione, numero file, ultima modifica, ultimo commit.
3. Perche e nato (se scritto da qualche parte)
4. Problema che risolve
5. Funzioni reali [visto]
6. Componenti e tecnologie (linguaggi, librerie, modelli, API)
7. Test e risultati (numeri, date, file di report)
8. Cosa funziona / cosa no
9. Maturita (1-5) e perche
10. Competenze che dimostra
11. Personalizzabile per altri? come
12. Settori dove serve
13. Problemi aziendali che risolve
14. Lavoro mancante prima di un cliente (concreto)
15. Potenziale commerciale (basso/medio/alto) [ipotesi], niente prezzi inventati
16. Assistenza e manutenzione possibili
Fonti lette: elenco. Fonti non accessibili: elenco. Licenze e dipendenze: breve. Relazioni con altri progetti Why: breve.

Alla fine rispondi all'orchestratore SOLO con una riga per progetto: Nome | Stato | maturita | potenziale | una frase.
