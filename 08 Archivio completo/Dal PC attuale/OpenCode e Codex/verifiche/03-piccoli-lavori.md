# Verifica 03. Piccoli lavori della sessione 05 (PC lento in avvio) e 08, 20/10

| Cosa | Comando | Esito |
|---|---|---|
| Backup avvio .reg | Get-Item E:\Manutenzione\avvio-backup-2026-10-15.reg | ESISTE, 1926 byte, 15/10 20:34 |
| Opera GX tolta dall'avvio | lettura HKCU Run | RIATTIVATA: "Opera GX Stable" è di nuovo in Run (opera.exe --autostart). Il modello l'aveva previsto. |
| C ha ancora spazio | Get-PSDrive | C: 12,8 GB liberi (era 13). Tiene, ma è poco. E: 104 GB liberi. |
| Isaac spostato su E | find /e -iname "*isaac*" | ESISTE: E:\Games\TBOIR da C\The Binding of Isaac Rebirth. Salvataggi ancora in Documents\My Games (normale). |
| Backup su E | ls E:\05 BACKUP | ESISTONO: ARCHIVIO-UNICO, BACKUP WHYED da C, Backup_da_C, SALVATAGGIO PRIMA DEL REINSTALL, altri. |
| OSSERVA-LIMITE | ls E:\Cervello\3 STRUMENTI | script presenti (.cmd 147 byte, .ps1 3375 byte). Nessun processo attivo ora (il PID 19620 non c'è più). |
| RAM | CIM | 20,9 GB liberi |

VERDETTO: lavoro FINITO E PROVATO, con un difetto: Opera GX si è riattivata da sola in avvio.
Prossimo passo: rimuovere di nuovo la voce Run di Opera GX (backup già pronto), e valutare se spegnere "avvio automatico" dentro Opera. Piccolo, reversibile. Lo segno, non lo faccio senza dirlo.
