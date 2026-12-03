# Implementation Plan — WhyCalendar Audit, Testing, and Premium Enhancements (Deep Review)

This document is the official implementation plan for the visual, practical, and UI/UX audit of the **WhyCalendar** application. After carefully reading and analyzing the codebase multiple times, we have uncovered critical styling discrepancies, browser compatibility challenges for Tauri APIs, and missing design elements. This plan outlines the exact changes required to bring the application to absolute perfection.

---

## User Review Required

> [!IMPORTANT]
> **1. Border-Radius Discrepancies (Visual Style Guardrail)**
> `DESIGN_BRIEF.md` states: *"Nessun border-radius > 4px — corners quasi sharp, mai card 'pillola'"*. However, our source code audit revealed multiple violations where cards, panels, and buttons use `8px`, `10px`, or even `14px` border radiuses. We will systematically enforce the maximum 4px border-radius standard to preserve the premium, sharp military-sci-fi Marathon aesthetic.
>
> **2. Standard Browser Execution & Mocks**
> When running the app outside of the Tauri desktop wrapper (e.g. during browser-based visual checks via Vite dev server), calling Tauri `invoke` commands or native window APIs causes crashes. We will introduce a robust, non-intrusive environment detection layer that uses high-fidelity offline mocks for Google Calendar and AI responses, keeping the app 100% interactive and crash-free in standard browsers.

---

## Deep Technical Analysis & Discoveries

### A. Style Discrepancies (Rounded Corners)
We mapped all files defining excessive border-radii:
1. **globals.css**:
   - Line 257: `.panel { border-radius: 10px; }` (Violates 4px rule)
   - Line 263: `.panel-elevated { border-radius: 10px; }` (Violates 4px rule)
   - Line 276: `.btn-primary { border-radius: 8px; }` (Violates 4px rule)
2. **TaskCard.tsx**:
   - Line 51: `borderRadius: 8` for the task card itself.
   - Line 81: `borderRadius: 8` for the task checkbox.
3. **PomodoroWidget.tsx**:
   - Line 74: `borderRadius: 14` for the widget container.
   - Line 107: `borderRadius: 6` for the phase tab buttons.
   - Line 209: `borderRadius: 2` for the session tracker indicator dots (acceptable, but will ensure compliance).
   - Lines 228, 245, 260: `borderRadius: 8` for play/pause/reset buttons.
4. **ChatInterface.tsx**:
   - Line 94: `borderRadius: '14px 14px 3px 14px'` for user messages (looks like an iOS pill bubble, violates Marathon rules).
   - Line 153: `borderRadius: 10` for the chat input field.
   - Line 173: `borderRadius: 10` for the send button.
5. **MorningBriefPanel.tsx**:
   - Line 97: `borderRadius: 8` for collapsible question blocks.
   - Line 230: `borderRadius: 8` for the final submit button.
6. **DayStream.tsx**:
   - Line 44: `borderRadius: 10` for day block navigation buttons.
7. **Clock.tsx**:
   - Line 111: `borderRadius: 12` for the hour-change flash backdrop.
   - Line 128: `borderRadius: 8` for outer pulsing border.
   - Line 154: `borderRadius: 6` for inner pulsing border.
8. **App.tsx**:
   - Line 66: `borderRadius: 6` for the Google Calendar toggle button.
   - Line 92: `borderRadius: 6` for the Standby mode trigger button.
   - Line 171: `borderRadius: 8` for the Pomodoro drawer toggle button.

### B. Tauri API Browser compatibility
In **useChat.ts**:
- Line 151: `await invoke<string>('ask_claude', { prompt: fullPrompt })` crashes in web environment since `window.__TAURI_INTERNALS__` does not exist.
- **Solution**: Check `if (window.__TAURI_INTERNALS__)` before calling Tauri. If false, invoke the browser-side Claude client from claude.ts. If no API key is present in local storage, trigger an interactive mock AI handler that parses user text and responds in the correct JSON format (supporting task/event creations dynamically).

### C. WhySpidey Integration & Eye Tracking
In **WhySpidey.tsx**:
- The spider crawls across 7 coordinate zones (home, clock, topleft, timeline, timeline2, dayview, chat).
- The eyes dynamically focus on the coordinates of the mouse cursor relative to the screen.
- We will verify that in browser mode, mouse hover and tracking coordinate math translates correctly without offset bugs, and ensure the speech bubbles align perfectly with UI layouts.

---

## Proposed Changes

We will modify the styling and logical flows across the project to align with the core visual brief.

### Core Style Framework & Layout

#### [MODIFY] globals.css
- Reduce border-radii for `.panel` and `.panel-elevated` to `4px`.
- Reduce `.btn-primary` border-radius to `4px`.
- Enhance the biomechanical timeline visuals.

#### [MODIFY] TaskCard.tsx
- Set container `borderRadius: 4`.
- Set checkbox `borderRadius: 3` (retaining slight corner softness but fitting the high-tech terminal theme).

#### [MODIFY] PomodoroWidget.tsx
- Set container `borderRadius: 4`.
- Set tabs and controls `borderRadius: 4`.

#### [MODIFY] ChatInterface.tsx
- Set user message bubbles to `borderRadius: '4px 4px 0px 4px'`.
- Set input field and buttons to `borderRadius: 4`.

#### [MODIFY] MorningBriefPanel.tsx
- Set question panels and button to `borderRadius: 4`.

#### [MODIFY] DayStream.tsx
- Set `DayBlock` buttons to `borderRadius: 4`.

#### [MODIFY] Clock.tsx
- Align all pulsing rings and backdrop flashes to `borderRadius: 4` or `borderRadius: 2`.

#### [MODIFY] App.tsx
- Adjust Google Calendar, Standby, and Pomodoro top-bar controls to `borderRadius: 4`.

### AI Engine & Tauri Mocks

#### [MODIFY] useChat.ts
- Add env detection: `if (window.__TAURI_INTERNALS__)` -> invoke `ask_claude`.
- Fallback: call direct Anthropic Client, or use a high-fidelity interactive offline AI mock.
- The mock parses commands like *"crea appuntamento alle 15"* or *"cancella..."* using Italian NLP patterns and returns structured JSON actions (`create_event`, `delete_event`) to trigger visual state changes, allowing full functional auditing without external dependencies.

#### [MODIFY] WindowControls.tsx
- Add safety checks to only access Tauri window functions if inside a Tauri environment.

### Custom Cursor Implementation

#### [NEW] Cursor.tsx
- Implement custom sci-fi crosshair cursor that follows the mouse with framer-motion `useSpring` logic (stiffness: 150, damping: 15).
- Crosshair composed of 4 segments (8px length, 1px width, 4px gap) + 2x2px center dot.
- Spring scale-down on mouse click (`scale: 0.8`).
- Colore `#00e5ff` with a glow effect.

#### [MODIFY] App.tsx
- Mount the new `<Cursor />` overlay at the root to hide standard system cursore and activate crosshair tracking.

---

## Verification Plan

### 1. Visual Verification using Browser Subagent
We will start the dev server and use our subagent to load `http://localhost:5173`. We will:
- Record a high-quality video of the app walkthrough.
- Check standard grid transitions, scrollbars, and fonts.
- Observe **WhySpidey** crawling across screen zones, tracking the cursor, and rendering notification widgets.
- Complete the **Morning Brief** accordion to verify layout shift smoothness.
- Add a new event using the AI Chat input (triggering the offline parser/mock action) and verify the calendar timeline updates.
- Toggle the **Pomodoro** timer and click start/skip to check animations.
- Enter and exit **Standby Mode** to inspect the scrambler digital clock.

### 2. Manual & Build Checks
- Run `npm run build` locally to guarantee all TypeScript interfaces and Vite asset compiling complete with zero warnings or errors.
