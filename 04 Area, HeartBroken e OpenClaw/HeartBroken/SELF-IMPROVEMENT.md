# SELF-IMPROVEMENT.md

## Apprendimento Operativo - Invio Audio WhatsApp
**Problema**: Errori di "LocalMediaAccessError" durante l'invio di file MP3 residenti sul Desktop.
**Causa**: La sandbox del Gateway impedisce l'accesso a percorsi al di fuori del workspace locale.
**Soluzione**: 
1. Spostare i file generati nella cartella dedicata `workspace/TTS_SEND`.
2. Eseguire l'invio del messaggio usando il percorso interno al workspace.
**Regola**: Non provare a inviare file da Desktop/Documenti; usa sempre `TTS_SEND` come staging area per i media da inviare.

## Apprendimento Operativo - Automazione Archiviazione TTS
**Protocollo**: Ogni generazione TTS deve essere seguita da una copia automatica in `C:/Users/[utente]\Desktop\TTS OPENCLAW`.
**Procedura**:
1. Eseguire `tts`.
2. Individuare il file più recente in `C:/Users/[utente]\.openclaw\workspace\tmp\`.
3. Copiare il file in `C:/Users/[utente]\Desktop\TTS OPENCLAW`.
**Regola di Trasparenza**: Se il sistema impedisce la copia (Sandbox), segnalare l'errore senza tentativi di aggiramento.
