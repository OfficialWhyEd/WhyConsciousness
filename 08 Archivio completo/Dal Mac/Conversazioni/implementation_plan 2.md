# Analysis of Differences: heartbroken-claude vs master

This plan outlines the steps to analyze and document the differences between the current branch (`heartbroken-claude`) and the `master` branch in the `WhyCremisi` repository.

## User Review Required

> [!NOTE]
> The analysis will focus on both the C++ backend (JUCE/VST) and the React frontend.

## Proposed Steps

### 0. Setup & Onboarding (PRIORITY #1)
- **Design & Implement "Setup Screen"**: A premium initial window for API Key input and Model Selection (Cloud vs Local).
- **Auto-Config Logic**: Implementation of secure storage for keys and automatic connectivity testing.

### 1. Backend Analysis (C++)
- Compare `src/bridge/OscBridge.cpp` and `.h` to understand the new OSC communication layer.
- Compare `src/core/PluginProcessor.cpp` and `.h` to see how the OSC bridge is integrated and what new parameters or processing logic has been added.
- Review `CMakeLists.txt` for new dependencies or build flags.

### 2. Frontend Analysis (React)
- Compare `webview-ui/src/App.jsx` to identify major UI flow changes.
- Analyze the new component `webview-ui/src/components/SessionPanel.jsx`.
- Check for changes in state management or communication with the backend.

### 3. Summary Report & Pro Testing
- Create a comprehensive report (walkthrough) detailing the new features.
- **Implement Pro Test Suite**: Integration of `pluginval` and AI stress-testing (Latency, Network Resilience).

## Verification Plan

### Manual Verification
- Verify that the diffs align with the "heartbroken-claude" theme or feature set.
- Check if all new files are properly included in the build system.
