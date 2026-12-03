# CHKDSK e riavvio sistema

- Data: 12/01/2026 18:12
- ID: 69652b5c-6be8-8329-8b4c-5817cb7ef94a
- Messaggi: 2
- Modello predefinito: auto

## **Edoardo** 18:11

C:\WINDOWS\system32>CHKDSK /f /r
Il file system è di tipo NTFS.
Impossibile bloccare l'unità corrente.

Impossibile eseguire Chkdsk. Il volume è in uso da
un altro processo. Programmare il controllo di questo volume
al riavvio successivo del sistema? (S/N)

## **GPT** 18:12 (gpt-5-mini)

😐 Ah, Edoardo, questo è esattamente il comportamento normale di **CHKDSK** quando cerchi di eseguirlo sull’unità di sistema (di solito C:) mentre Windows è in uso.  

Quello che ti sta dicendo è: **non può bloccare l’unità perché Windows la sta usando attivamente**. Perciò ti propone di eseguire il controllo al **prossimo riavvio**, prima che il sistema operativo carichi i file di sistema.  

Ecco cosa fare:  

1. Digita **S** e premi **Invio**.  
2. Riavvia il computer normalmente.  
3. Al riavvio, Windows eseguirà automaticamente **CHKDSK** sull’unità prima di caricare il sistema.  
4. Il controllo può richiedere parecchio tempo, specialmente se usi `/r` (che controlla anche i settori danneggiati).

⚠️ Nota: Non spegnere il PC durante l’esecuzione di CHKDSK o potresti danneggiare il file system.  

Se vuoi, posso spiegarti **un metodo alternativo per eseguire CHKDSK senza dover riavviare** usando il prompt dei comandi in modalità provvisoria o strumenti PowerShell più avanzati.  

Vuoi che ti mostri anche quello?
