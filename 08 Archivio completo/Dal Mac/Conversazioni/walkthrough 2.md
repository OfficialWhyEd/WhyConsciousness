# Comparison: heartbroken-claude vs master

This document summarizes the major architectural and visual changes in the `heartbroken-claude` branch compared to the `master` branch.

## 🚀 Key Features

### 1. Bidirectional OSC-WebSocket Bridge
- **Centralized Logic**: The new `OscBridge` class acts as the "nervous system" of the plugin.
- **DAW Connectivity**: Receives UDP OSC from the DAW (e.g., Reaper, Live) and broadcasts it as JSON via WebSockets.
- **UI Interaction**: Allows the React frontend to send commands (transport, parameter changes) back to the DAW via the bridge.

### 2. High-Aesthetic UI Redesign
- **Neural/Cyberpunk Theme**: Modern dark aesthetic using `Space Grotesk` typography, CRT overlays, and vibrant amber/crimson accents.
- **Dynamic Animations**: Extensive use of `framer-motion` for smooth transitions, layout changes, and "breathing" UI elements.
- **Bot Persona**: Added `BotFace` to give the AI a visual identity that reacts to its state (idle, thinking, typing, success).

### 3. AI Command Console & Telemetry
- **Streaming Responses**: AI feedback is now streamed token-by-token for a more interactive experience.
- **In-Chat Telemetry**: The AI can now embed mini-charts and data visualizations (e.g., L/R balance, side content) directly in its messages.
- **Mastering Advisory**: A new system that suggests specific mixing/mastering actions based on spectral analysis.

### 4. "Flight Recorder" Session Logging
- **Persistent Event Log**: Every transport change, OSC message, and AI interaction is logged.
- **Session Panel**: A dedicated view to inspect the history of the current session, filterable by event type.

---

## 🛠 Technical Changes

### Backend (C++)
| File | Change Type | Description |
| :--- | :--- | :--- |
| `src/bridge/OscBridge.h/cpp` | [NEW] | Implements the core OSC-to-WS translation layer. |
| `src/core/PluginProcessor.cpp/h` | [MODIFY] | Integrated `OscBridge`, meter tracking, and AI configuration. |
| `CMakeLists.txt` | [MODIFY] | Added `OscBridge` and `SessionManager` to the build system. |

### Frontend (React)
| File | Change Type | Description |
| :--- | :--- | :--- |
| `webview-ui/src/App.jsx` | [MODIFY] | Complete overhaul of the main UI layout and bridge integration. |
| `webview-ui/src/components/SessionPanel.jsx` | [NEW] | Component for the "Flight Recorder" history view. |
| `webview-ui/src/components/BotFace.jsx` | [NEW] | Animated AI persona component. |

## 📊 Summary of Diff
- **Total Additions**: ~636 lines
- **Total Deletions**: ~71 lines
- **Primary Focus**: Connectivity, User Experience, and Data Visibility.
