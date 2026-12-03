---
name: Progetto OpenClaw VST Bridge AI
description: Plugin VST3 con AI multi-provider e bridge OSC/React — repo GitHub, ruoli team, setup macOS
type: project
originSessionId: c94fb960-2cf1-46fb-88d7-c3e7658bab38
---
Progetto VST3 plugin chiamato OpenClaw. Edo = frontend/UI, Carlo (agente Aura, Linux) = backend.

**Repo:** https://github.com/OfficialWhyEd/VST-PlugIn-Ai  
**Clone locale:** ~/Documents/Dev/VST-Projects/OpenClaw  
**SDKs:** ~/Documents/Dev/SDKs/ (JUCE 7.x qui)

**Stack:** JUCE 7 + CMake, VST3 + Standalone (NO VST2, NO AU), React webview-ui, libcurl, nlohmann/json

**Obiettivo:** Plugin VST3 funzionante su macOS Monterey con:
- Build senza errori su macOS 12 Intel
- UI React moderna
- AI multi-provider (Anthropic + Ollama come priorità)
- Bridge OSC per eventi da Ableton/Reaper
- Toolbox modulare: OSC event → C++ → JSON → React widget dinamico
- Test in Standalone senza DAW

**Git rules:** Branch `heartbroken`, commit prefix `HEARTBROKEN:`, mai push su main.

**Note macOS:** No GTK/WebKit (solo Linux). WebSocket interno. Frontend React via WebSocket + WebView bridge JUCE.

**Why:** Progetto principale di Edo, collaborazione con Carlo/Aura su backend Linux.  
**How to apply:** Rispettare divisione ruoli, lavorare sempre su branch heartbroken, priorità toolbox modulare OSC→React.
