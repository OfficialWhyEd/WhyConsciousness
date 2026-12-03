# Implementation Plan - Testing and Robustness of WhyChat

We will focus on testing **WhyChat** thoroughly to ensure it is robust, bug-free, and handles all edge cases gracefully. This includes setting up an automated testing framework for the backend/frontend logic and performing a detailed manual usability and responsive UI audit.

## User Review Required

> [!IMPORTANT]
> Since WhyChat currently has no automated test suite, we propose installing **Vitest** to write unit and integration tests for the Cloudflare Worker API endpoints (`/api/chat`, `/api/think`, `/api/group`, etc.) and the frontend state helpers.
> Let us know if you prefer another testing library (e.g., Jest) or if you want us to focus purely on manual testing and repairing any UI/functional bugs.

> [!WARNING]
> Testing the Cloudflare Worker requires mocking external API calls (Groq & Gemini APIs) and the Cloudflare KV storage (`env.MEMORY`) to avoid hitting rate limits or spending quota during testing. We will implement mock environments for these tests.

## Proposed Changes

### Backend (Cloudflare Worker)

We will verify:
- CORS validation and origin blocking.
- Input validation (message structure, length constraints, number of messages).
- Fallback chain mechanisms (Groq key fallback, Groq-to-Gemini fallback, Gemini key fallback).
- API Routing (checking paths like `/api/chat`, `/api/think`, `/api/group`, `/api/group/predict`, `/api/dreams`, `/api/vault`, `/api/flights`).
- Rate limiting and log logging TTL using KV.

#### [NEW] [worker.test.ts](file:///Users/[utente]/Documents/💻 Progetti/WhyChat/worker/worker.test.ts)
Contains unit and integration tests for the Cloudflare Worker endpoints and functions (mocking fetch and KV storage).

### Frontend (React Application)

We will verify:
- Chat state management, serialization/deserialization to LocalStorage (`src/lib/chats.ts`).
- Streaming parsing logic (SSE decoder) and recovery from transient errors (502/503/504).
- OnlyType canvas serialization and multi-agent prediction session storage.
- Responsiveness of layout: navigation panel, sidebar toggle, model selector, main chat window on mobile and desktop viewports.

#### [NEW] [chats.test.ts](file:///Users/[utente]/Documents/💻 Progetti/WhyChat/src/lib/chats.test.ts)
Unit tests for chat storage utility functions and metadata parsing.

#### [MODIFY] [package.json](file:///Users/[utente]/Documents/💻 Progetti/WhyChat/package.json)
Add `vitest` dependency and test script command.

---

## Verification Plan

### Automated Tests
- Run `npm install -D vitest` to add Vitest.
- Run `npx vitest run` to run all created backend/frontend unit tests.
- Verify that test coverage is high for core logic (routing, SSE parsing, state storage).

### Manual Verification
1. **Developer Environment Startup**:
   - Run `npm run dev` and `npm run worker:dev`.
   - Verify local accessibility at `http://localhost:5173`.
2. **Feature Coverage Checklist**:
   - **Standard Chat Mode**: Test normal message streaming, stop-generation button, and markdown XSS escaping.
   - **Deep Thinking Mode**: Send a complex query in deep thinking mode, verify the native thinking panel streams properly, and check thoughts persistence.
   - **Group Prediction Mode**: Start a group prediction, verify the Director chooses the next agent, verify the chosen agent responds, check simulated delays, and test the final PDF/markdown prediction generation.
   - **OnlyType (Sheet) Mode**: Create a document, verify persistence on page reload, verify delete chat functionality removes sheet data.
   - **WhyEarth & WhyEntropy**: Check flight plotting on WhyEarth (mocking ADSB.lol if down) and entropy rendering.
   - **Sidebar**: Check persistency of collapsible state and delete operations.
3. **Mobile Responsive Audit**:
   - Resize viewport to iPhone 12/14 dimensions (e.g. 390px width).
   - Check sidebar overlay behavior, close-on-click, inputs positioning, text truncation, and touch targets.
   - Fix any styling bugs or overlaps encountered.
