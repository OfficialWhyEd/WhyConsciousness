---
name: WhyCremisi BotFace — Design Vision & Implementation
description: BotFace is the animated logo/mascot of WhyCremisi — must be highly advanced, the face must LIVE. Design notes and enhancement plan.
type: project
originSessionId: c94fb960-2cf1-46fb-88d7-c3e7658bab38
---
## Identity
BotFace IS the face of WhyCremisi — the visual mascot shown in the UI. User explicitly said: "la faccia deve vivere e sarà la faccia di whycremisi".

## Current Implementation (BotFace.jsx)
- SVG face with 3 framer-motion paths: left eye (l), right eye (r), mouth (m)
- Floating bob animation: `y: [0, -3, 0]` every 4 seconds, ease: easeInOut
- Eye blink in idle: path briefly flattens every 5 seconds
- Mouth animations: typing = rapid open/close (0.6s repeat), listening = horizontal expand, loading = same as listening
- State-driven color changes + path morphing with spring physics

## 9 States
| State | Color | Behavior |
|-------|-------|---------|
| idle | #00E5FF (cyan) | Eyes blink every 5s, gentle bob |
| listening | #FFB000 (amber) | Eyes wide open, mouth horizontal |
| thinking | #FFB000 (amber) | Eyebrows furrowed (path compressed) |
| typing | #00E5FF (cyan) | Mouth opens/closes rapidly |
| error | #DC143C (crimson) | Eyes drooped downward, frown |
| success | #00FFaa (green) | Eyes very wide, big smile |
| loading | #00E5FF (cyan) | Straight eyes and mouth (flat/sleepy) |
| advisory | #FFB000 (amber) | Slightly raised eyebrow look |
| sad | #4169E1 (blue) | Eyes and mouth drooped significantly |

## Enhancement Plan (NOT YET IMPLEMENTED — priority high)
The face must be substantially more alive. Key improvements:

### 1. Glow Corona
- Animated radial glow/aura around the face that pulses with the bot state
- Use `drop-shadow` CSS filter with animated spread
- Color matches state color

### 2. Scan-line / Glitch on Transitions
- When switching states, briefly show a digital glitch: slight horizontal displacement, opacity flash
- CSS `digital-glitch` keyframe already exists in index.css — apply on state change

### 3. Pupils / Gaze
- Add inner circle elements for pupils that slowly drift/look around in idle
- Look toward user input area when in listening mode
- Look upward when thinking

### 4. Breathing
- Constant subtle scale: `scale: [1, 1.015, 1]` on ~3-4s loop even in idle
- Gives organic feeling

### 5. Reactive Rings
- 1-3 concentric ring elements that pulse outward when receiving messages
- Like a sonar ping when `ai.response` received

### 6. More States
- `excited`: rapid bounce + wide smile + fast blink
- `processing`: rotating eye animation
- `focus`: pupils narrow (compressed paths), minimal animation

### 7. Size & Prominence
- Currently w-16 h-16 (64px) in top bar
- Should also appear larger in the AI chat panel (128-160px)
- The face should be THE visual anchor of the layout

## File
`webview-ui/src/components/BotFace.jsx`

## Why important
User said this must be "molto avanzato e fatto bene" — it's not just decoration, it's the brand identity and the emotional interface between user and AI.
