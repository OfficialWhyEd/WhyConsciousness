# Graph Report - .whyemugba  (2026-05-24)

## Corpus Check
- 20 files · ~46,941 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 623 nodes · 690 edges · 56 communities (53 shown, 3 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 8|Community 8]]
- [[_COMMUNITY_Community 9|Community 9]]
- [[_COMMUNITY_Community 10|Community 10]]
- [[_COMMUNITY_Community 11|Community 11]]
- [[_COMMUNITY_Community 12|Community 12]]
- [[_COMMUNITY_Community 13|Community 13]]
- [[_COMMUNITY_Community 14|Community 14]]
- [[_COMMUNITY_Community 15|Community 15]]
- [[_COMMUNITY_Community 16|Community 16]]
- [[_COMMUNITY_Community 17|Community 17]]
- [[_COMMUNITY_Community 18|Community 18]]
- [[_COMMUNITY_Community 19|Community 19]]
- [[_COMMUNITY_Community 20|Community 20]]
- [[_COMMUNITY_Community 21|Community 21]]
- [[_COMMUNITY_Community 22|Community 22]]
- [[_COMMUNITY_Community 24|Community 24]]
- [[_COMMUNITY_Community 25|Community 25]]
- [[_COMMUNITY_Community 26|Community 26]]
- [[_COMMUNITY_Community 27|Community 27]]
- [[_COMMUNITY_Community 28|Community 28]]
- [[_COMMUNITY_Community 29|Community 29]]
- [[_COMMUNITY_Community 30|Community 30]]
- [[_COMMUNITY_Community 31|Community 31]]
- [[_COMMUNITY_Community 32|Community 32]]
- [[_COMMUNITY_Community 33|Community 33]]
- [[_COMMUNITY_Community 34|Community 34]]
- [[_COMMUNITY_Community 35|Community 35]]
- [[_COMMUNITY_Community 36|Community 36]]
- [[_COMMUNITY_Community 37|Community 37]]
- [[_COMMUNITY_Community 38|Community 38]]
- [[_COMMUNITY_Community 39|Community 39]]
- [[_COMMUNITY_Community 40|Community 40]]
- [[_COMMUNITY_Community 41|Community 41]]
- [[_COMMUNITY_Community 42|Community 42]]
- [[_COMMUNITY_Community 43|Community 43]]
- [[_COMMUNITY_Community 44|Community 44]]
- [[_COMMUNITY_Community 45|Community 45]]
- [[_COMMUNITY_Community 46|Community 46]]
- [[_COMMUNITY_Community 47|Community 47]]
- [[_COMMUNITY_Community 48|Community 48]]
- [[_COMMUNITY_Community 49|Community 49]]
- [[_COMMUNITY_Community 50|Community 50]]
- [[_COMMUNITY_Community 51|Community 51]]
- [[_COMMUNITY_Community 52|Community 52]]
- [[_COMMUNITY_Community 53|Community 53]]
- [[_COMMUNITY_Community 54|Community 54]]
- [[_COMMUNITY_Community 55|Community 55]]

## God Nodes (most connected - your core abstractions)
1. `Component Patterns` - 32 edges
2. `handleMessage()` - 20 edges
3. `6. Emulator-Specific Design` - 17 edges
4. `compilerOptions` - 12 edges
5. `WhyEmuGba Design Reference` - 12 edges
6. `WhyEmuGba Design System` - 12 edges
7. `WhyEmuGba` - 11 edges
8. `bootstrap()` - 10 edges
9. `handleBrowserMessage()` - 10 edges
10. `WhyEmuGba — Impeccable Design Audit` - 10 edges

## Surprising Connections (you probably didn't know these)
- `handleBrowserMessage()` --calls--> `saveSessionMeta()`  [EXTRACTED]
  server/src/index.ts → server/src/session-store.ts
- `handleBrowserMessage()` --calls--> `saveGame()`  [EXTRACTED]
  server/src/index.ts → server/src/session-store.ts

## Communities (56 total, 3 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.06
Nodes (40): agents, AgentState, BattleRecord, broadcast(), createImprovementTask(), detectImprovements(), __dirname, flushSessionLog() (+32 more)

### Community 1 - "Community 1"
Cohesion: 0.05
Nodes (43): 10.1 Hard Bans, 10.2 Design Rules, 10. Design Bans & Rules, 11. Token Reference Card, 1.1 Product Identity, 1.2 Personality, 1.3 Anti-References, 1.4 Strategic Principles (+35 more)

### Community 2 - "Community 2"
Cohesion: 0.05
Nodes (39): 1. Register Identification, 2.1 OKLCH Spec vs. Actual CSS — MISMATCH, 2.2 `#fff` Usage — Rule Violation, 2.3 `#111` and `#0a0a0a` Usage, 2.4 Blob Colors — Partial OKLCH Usage, 2.5 Contrast Assessment, 2. Color Audit, 3.1 Font Stack (+31 more)

### Community 3 - "Community 3"
Cohesion: 0.06
Nodes (27): activityContent, agentsContent, aiBadge, aiToggle, area, arrow, btnLogToggle, canvas (+19 more)

### Community 4 - "Community 4"
Cohesion: 0.06
Nodes (35): 1. CSS Performance Audit, 2. Component Architecture, 3.1 Minimum Touch Targets (40×40 CSS px), 3.2 Color Contrast Ratios, 3.3 Spacing Consistency (4px Grid), 3.4 Font Size Hierarchy Ratios, 3. Metric-Based Rules, 4. Hardware Acceleration Opportunities (+27 more)

### Community 5 - "Community 5"
Cohesion: 0.06
Nodes (33): 6.10 Log Panel, 6.11 Session Detail Log Entries, 6.12 Toggle Switch, 6.13 Improvement Cards, 6.14 Badge, 6.15 Decision Buttons, 6.16 Game & Session Cards, 6.1 Canvas Rendering (+25 more)

### Community 6 - "Community 6"
Cohesion: 0.07
Nodes (28): Active/Pressed States, AI Control Toggle States, Animations & Keyframes, Anti-Patterns (Banned), Base Unit, Border Radius, code:css (/* Card / surface */), code:css (--ease: cubic-bezier(0.16, 1, 0.3, 1);  /* Custom ease-out —) (+20 more)

### Community 7 - "Community 7"
Cohesion: 0.11
Nodes (18): API Endpoints, Architecture, code:block1 (opencode AI  ←MCP/stdio→  Node.js Server (:9876)  ←WS/HTTP→ ), code:bash (cd ~/.whyemugba/server), code:bash (open ~/.whyemugba/WhyEmuGba.app), code:jsonc (// ~/.whyemugba/opencode.jsonc), Controls, Directory Details (+10 more)

### Community 8 - "Community 8"
Cohesion: 0.11
Nodes (19): Agent Prompt Guide, Build a Button, Build a Card (Game/Session/Agent), Build a Chat Bubble, Build a Decision Overlay, Build a Form/Input, Build a Modal, Build a Page Layout (+11 more)

### Community 9 - "Community 9"
Cohesion: 0.11
Nodes (17): Accent, Avatar/SVG icons, Border Radius, Buttons (btn-primary), Cards (game-card, session-card, imp-card), Chat Messages, Colors, Component Spec (+9 more)

### Community 10 - "Community 10"
Cohesion: 0.12
Nodes (17): Chat Panel, code:css (.panoramic-mode {), code:css (#sidebar-left {), code:css (#panel-splitter {), code:css (#chat-panel {), code:css (.ctrl-groups-row {), code:css (::-webkit-scrollbar { width: 6px; }), code:css (html, body {) (+9 more)

### Community 11 - "Community 11"
Cohesion: 0.12
Nodes (16): 21. Thought Entry, 25. Loading Skeleton, 26. Floating Emulator, 28. Badge / Badge-sm, 29. Toast Notification (JS-created), 30. Voice Indicator, 31. Log Panel (floating, slides in from right), code:html (<div class="thought-entry">) (+8 more)

### Community 12 - "Community 12"
Cohesion: 0.12
Nodes (15): dependencies, @thenick775/mgba-wasm, ws, devDependencies, @types/node, @types/ws, typescript, name (+7 more)

### Community 13 - "Community 13"
Cohesion: 0.16
Nodes (12): BattleRecord, GameMemory, learn(), load(), loadInternal(), memory, MEMORY_PATH, Pattern (+4 more)

### Community 14 - "Community 14"
Cohesion: 0.15
Nodes (16): addChatMessage(), bootstrap(), connectWS(), drawFallbackScreen(), gameLoop(), initEmulator(), initUI(), loadRewindState() (+8 more)

### Community 15 - "Community 15"
Cohesion: 0.19
Nodes (12): apply(), approve(), getAll(), getApproved(), getPending(), Improvement, improvements, ImprovementTask (+4 more)

### Community 16 - "Community 16"
Cohesion: 0.16
Nodes (15): addActivity(), addAgentCard(), addImprovement(), addThought(), captureScreenshot(), clearDecision(), handleMessage(), pokeSpider() (+7 more)

### Community 17 - "Community 17"
Cohesion: 0.14
Nodes (13): compilerOptions, declaration, esModuleInterop, forceConsistentCasingInFileNames, module, moduleResolution, outDir, resolveJsonModule (+5 more)

### Community 18 - "Community 18"
Cohesion: 0.14
Nodes (14): 3.1 Font Families, 3.2 Type Scale, 3.3 Font Weights, 3.4 Line Heights, 3.5 Letter Spacing, 3.6 Typography Presets, 3.7 Usage Guide, 3. Typography (+6 more)

### Community 19 - "Community 19"
Cohesion: 0.14
Nodes (14): 5.1 Border Radius, 5.2 Shadows / Elevation, 5.3 Animation Duration, 5.4 Easing Curves, 5.5 Animation Keyframes, 5.6 Transition Map, 5.7 Z-Index Scale, 5. Component Tokens (+6 more)

### Community 20 - "Community 20"
Cohesion: 0.15
Nodes (13): 6. Anti-Pattern Audit (7 Absolute Bans), Additional Anti-Patterns, Ban 1: No gradient text (`background-clip: text`), Ban 2: No glassmorphism as default, Ban 3: No side-stripe borders on cards, Ban 4: No #000 or #fff — always tinted neutrals, Ban 5: No Inter font — SF Pro only, Ban 6: No emoji in code or markup (user content exempt) (+5 more)

### Community 21 - "Community 21"
Cohesion: 0.15
Nodes (3): agents, AgentType, SubAgent

### Community 22 - "Community 22"
Cohesion: 0.22
Nodes (9): 7.1 Main Layout, 7.2 Sidebar, 7.3 Splitter, 7.4 Chat Panel, 7. Layout Grid, code:css (.panoramic-mode {), code:css (#sidebar-left {), code:css (#panel-splitter {) (+1 more)

### Community 24 - "Community 24"
Cohesion: 0.29
Nodes (7): checkStatus(), copyToClipboard(), requestSavestate(), sendMessage(), sendWS(), toggleAI(), updateAIBadge()

### Community 25 - "Community 25"
Cohesion: 0.40
Nodes (4): Brand, Product Purpose, Users, WhyEmuGba

### Community 26 - "Community 26"
Cohesion: 0.50
Nodes (3): battleHistory, patterns, routes

### Community 27 - "Community 27"
Cohesion: 0.50
Nodes (4): indexRomsWithSaves(), loadPersistedSave(), openDB(), persistSave()

### Community 28 - "Community 28"
Cohesion: 0.50
Nodes (4): loadGamesTab(), showLibraryModal(), showModal(), showSessionNamePrompt()

### Community 29 - "Community 29"
Cohesion: 0.67
Nodes (3): 10. Chat Input Area, code:html (<div class="chat-input-area">), code:css (.chat-input-area {)

### Community 30 - "Community 30"
Cohesion: 0.67
Nodes (3): 11. Manual Indicator, code:html (<div id="manual-indicator" class="manual-indicator hidden">), code:css (.manual-indicator {)

### Community 31 - "Community 31"
Cohesion: 0.67
Nodes (3): 13. Modal, code:html (<div class="modal-overlay" onclick="closeModal(event)">), code:css (.modal-overlay {)

### Community 32 - "Community 32"
Cohesion: 0.67
Nodes (3): 14. Tab Bar (inside modals), code:html (<div class="tab-bar">), code:css (.tab-bar {)

### Community 33 - "Community 33"
Cohesion: 0.67
Nodes (3): 16. Game Card, code:html (<div class="game-card" onclick="loadSessionsForGame('Pokémon), code:css (.game-card {)

### Community 34 - "Community 34"
Cohesion: 0.67
Nodes (3): 18. Improvement Card, code:html (<div class="imp-card imp-high">), code:css (.imp-card {)

### Community 35 - "Community 35"
Cohesion: 0.67
Nodes (3): 19. Toggle Switch, code:html (<div class="toggle on" onclick="toggleTTSSetting(this)"></di), code:css (.toggle {)

### Community 36 - "Community 36"
Cohesion: 0.67
Nodes (3): 1. Icon Button (`btn-icon`), code:html (<button class="btn-icon" title="Tooltip">), code:css (.btn-icon {)

### Community 37 - "Community 37"
Cohesion: 0.67
Nodes (3): 20. Log Panel Entry, code:html (<div class="activity-entry">), code:css (.activity-entry {)

### Community 38 - "Community 38"
Cohesion: 0.67
Nodes (3): 22. Settings Row, code:html (<div class="settings-row">), code:css (.settings-row {)

### Community 39 - "Community 39"
Cohesion: 0.67
Nodes (3): 23. Session Detail Entry (with colored dot), code:html (<div class="session-detail-entry">), code:css (.session-detail-entry {)

### Community 40 - "Community 40"
Cohesion: 0.67
Nodes (3): 27. Empty State, code:html (<div class="empty-state">), code:css (.empty-state {)

### Community 41 - "Community 41"
Cohesion: 0.67
Nodes (3): 2. Primary Button (`btn-primary`), code:html (<button class="btn-primary">Invia</button>), code:css (.btn-primary {)

### Community 42 - "Community 42"
Cohesion: 0.67
Nodes (3): 5. AI Toggle, code:html (<button class="ai-toggle" id="btn-ai-toggle">), code:css (.ai-toggle {)

### Community 43 - "Community 43"
Cohesion: 0.67
Nodes (3): 7. Agent Card, code:html (<div class="agent-card" data-agent="vision">), code:css (.agent-card {)

### Community 44 - "Community 44"
Cohesion: 0.67
Nodes (3): 8. Section Header, code:html (<div class="section-header" onclick="toggleCollapse('agents-), code:css (.section-header {)

### Community 45 - "Community 45"
Cohesion: 0.67
Nodes (3): 4. Rewind Button, code:html (<button class="ctrl-rewind" id="btn-rewind" title="Rewind (S), code:css (.ctrl-rewind {)

### Community 46 - "Community 46"
Cohesion: 0.67
Nodes (3): 6. AI Badge, code:html (<span class="ai-badge" id="ai-badge">), code:css (.ai-badge {)

### Community 47 - "Community 47"
Cohesion: 0.67
Nodes (3): 9. Chat Bubble, code:html (<div class="chat-msg user">), code:css (.chat-msg {)

### Community 48 - "Community 48"
Cohesion: 0.67
Nodes (3): 12. Decision Overlay, code:html (<div class="decision-overlay" data-id="abc123">), code:css (.decision-overlay {)

### Community 49 - "Community 49"
Cohesion: 0.67
Nodes (3): 15. Modal Tabbed Interface (enhanced), code:html (<div class="modal-tabs">), code:css (.modal-tabs {)

### Community 50 - "Community 50"
Cohesion: 0.67
Nodes (3): 17. Session Card, code:html (<div class="session-card" onclick="viewSession('...')">), code:css (.session-card {)

### Community 51 - "Community 51"
Cohesion: 0.67
Nodes (3): 24. Game Canvas, code:html (<div id="game-container">), code:css (#game-container {)

### Community 52 - "Community 52"
Cohesion: 0.67
Nodes (3): 3. Control Button (`ctrl-btn`) — DPAD/AB/System, code:html (<button class="ctrl-btn" data-btn="UP" title="Su (W)">▲</but), code:css (.ctrl-btn {)

## Knowledge Gaps
- **335 isolated node(s):** `patterns`, `routes`, `battleHistory`, `PIXEL`, `ICONS_PIXEL` (+330 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Component Patterns` connect `Community 11` to `Community 6`, `Community 29`, `Community 30`, `Community 31`, `Community 32`, `Community 33`, `Community 34`, `Community 35`, `Community 36`, `Community 37`, `Community 38`, `Community 39`, `Community 40`, `Community 41`, `Community 42`, `Community 43`, `Community 44`, `Community 45`, `Community 46`, `Community 47`, `Community 48`, `Community 49`, `Community 50`, `Community 51`, `Community 52`?**
  _High betweenness centrality (0.048) - this node is a cross-community bridge._
- **Why does `WhyEmuGba Design System` connect `Community 6` to `Community 8`, `Community 10`, `Community 11`?**
  _High betweenness centrality (0.038) - this node is a cross-community bridge._
- **Why does `WhyEmuGba Design Reference` connect `Community 1` to `Community 18`, `Community 19`, `Community 5`, `Community 22`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **What connects `patterns`, `routes`, `battleHistory` to the rest of the system?**
  _335 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.05782312925170068 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.045454545454545456 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.05 - nodes in this community are weakly interconnected._