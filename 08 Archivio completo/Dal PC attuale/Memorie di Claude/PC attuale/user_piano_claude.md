---
name: user-piano-claude
description: Edoardo non ha API key Anthropic — usa solo il piano Claude Pro tramite Claude Code
metadata: 
  node_type: memory
  type: user
  originSessionId: 4f52f89f-8b21-4d56-a13c-7bc137eea85e
---

Edoardo usa **Claude Pro** tramite **Claude Code CLI** — non ha API key Anthropic separata e non vuole pagarla.

**Why:** Il piano Pro include Claude Code CLI. Tutto deve girare intorno a quello, usando MCP per estendere le capacità.

**How to apply:** La strategia corretta è sempre: Claude Code CLI come cervello AI + MCP servers per tool/contesto. NON suggerire mai `anthropic` SDK, API key, o Ollama come alternativa AI — Claude Code CLI IS the AI. Per progetti come Jarvis, WhyPost ecc: voce/interfaccia → Claude Code CLI (via subprocess o MCP) → risposta.
