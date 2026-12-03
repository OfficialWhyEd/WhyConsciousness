# Verifica 05. OpenCode dall'iPad, 20/10

| Cosa | Comando | Esito |
|---|---|---|
| Avvio dal PC | lettura `E:\Lavori\OPENCODE IPAD.cmd` | ESISTE. Avvia il server OpenCode sulla porta 4096 (utente `opencode`) e `E:\Lavori\SESSIONI-IPAD.js` sulla porta 4097. Imposta USERPROFILE, HOME, XDG_CONFIG_HOME e XDG_DATA_HOME. Contiene una password locale: NON copiata in nessun altro file. |
| Server attivo | controllo porta 4096 | NON in ascolto adesso. Normale: OpenCode non e acceso. |
| Indirizzo del PC | ipconfig | 192.168.1.8, uguale alla nota del piano. |
| Prova dal tablet | non fatta | Serve OpenCode acceso e l'iPad nella stessa rete. |

VERDETTO: FINITA, NON PROVABILE da qui senza avviare OpenCode (regola del piano: durante la copia del DB non si avvia).
Primo passo per riprendere: quando il DB e al sicuro (copia in `00-COPIA-DB` gia fatta), lanciare `OPENCODE IPAD.cmd`, aprire dall'iPad `http://192.168.1.8:4096` e `:4097` e vedere se le sessioni si aprono. Un controllo di 2 minuti.
