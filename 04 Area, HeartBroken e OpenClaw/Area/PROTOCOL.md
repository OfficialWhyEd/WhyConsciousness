# SESSION ARCHIVAL PROTOCOL

Edo ha richiesto la persistenza automatica stile "Ubuntu/Windows".
- Ogni sessione, quando si chiude o si compatta, deve preservare il contenuto.
- Abilitare il salvataggio automatico in Archivio/.

## Regole
1. Se la sessione sta per essere compattata, salva tutto in memoria.
2. Crea un log giornaliero in memory/YYYY-MM-DD.md.
3. Se apro una nuova sessione, questa deve leggere i file precedenti.
