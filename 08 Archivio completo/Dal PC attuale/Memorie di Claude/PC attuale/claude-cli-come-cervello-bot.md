---
name: claude-cli-come-cervello-bot
description: "Come far ragionare un'applicazione con Claude usando l'abbonamento Pro invece di una API key a consumo"
metadata: 
  node_type: memory
  type: reference
  originSessionId: d6ee3e72-e0e4-4e5f-aa4e-8c73b45bf933
  modified: 2026-08-10T21:25:42.759Z
---

Whyed aveva ragione su questo: **non serve una API key a pagamento** per dare un
cervello Claude a un programma. La CLI di Claude Code in modalita' headless usa
l'autenticazione dell'abbonamento Pro. Verificato funzionante il 10/08/2026 su
`C:/Users/[utente]\.local\bin\claude.exe`.

La ricetta a basso consumo di token, dai flag di `claude --help`:

    claude -p "<prompt>" --model haiku \
      --system-prompt "<il tuo, breve>" \
      --tools "" \
      --output-format json \
      --json-schema '<schema>' \
      --no-session-persistence \
      --disable-slash-commands

Cosa fa risparmiare davvero:
- `--system-prompt` **sostituisce** il system prompt enorme di Claude Code
- `--tools ""` toglie tutte le definizioni dei tool dal contesto
- `--json-schema` da' una risposta strutturata: niente prosa da scartare
- `--no-session-persistence` evita la cronologia che cresce a ogni chiamata

Due trappole trovate sul campo:
1. **Mai usare `--bare`**: forza `ANTHROPIC_API_KEY` e non legge piu' l'OAuth,
   quindi perde proprio l'abbonamento che si voleva usare.
2. Uno schema con gli argomenti come **stringa JSON libera** fa lasciare l'oggetto
   vuoto meta' delle volte (i modelli producevano `attacca{}`). Servono **campi
   piatti e tipizzati** con `enum` sui nomi: cosi' funziona identico anche su
   Gemini (che vuole OpenAPI, senza `additionalProperties`) e su Groq.

Prestazioni: avviare la CLI costa ~10s di sola partenza su un i3-3220. Con un
processo tenuto vivo che riceve i turni su stdin
(`--input-format stream-json --output-format stream-json --verbose`) si scende a
~5s. Per confronto, Gemini via HTTP diretto sta sotto il secondo.

Usato in [[minecraft-bot-e-mappa]].
