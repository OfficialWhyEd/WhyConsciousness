# TTS Configuration Reference

Reference material for OpenClaw TTS configuration. 

**DO NOT ACTIVATE UNTIL REQUESTED BY USER.**

## Fields Overview
- `auto`: TTS mode (off, always, inbound, tagged).
- `mode`: "final" (default) or "all" (includes tool/block replies).
- `provider`: Speech provider id ("elevenlabs", "microsoft", "openai").
- `summaryModel`: Optional model for auto-summary.
- `modelOverrides`: Allow model to emit TTS directives.
- `allowProvider`: Defaults false.

## Microsoft/Edge Provider
- `providers.microsoft.enabled`: Allow MS speech (default true).
- `providers.microsoft.voice`: Voice name (e.g., it-IT-DiegoNeural).
- `providers.microsoft.lang`: Language code (e.g., it-IT).
- `providers.microsoft.outputFormat`: Audio format.
- `providers.microsoft.rate` / `pitch` / `volume`: Adjustments (e.g., +10%).

## Resolution Order
messages.tts.providers.<id>.baseUrl -> ENV_VAR -> Default Endpoint.
