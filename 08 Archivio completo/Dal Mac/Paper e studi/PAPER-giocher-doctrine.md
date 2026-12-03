# Style and Systems by Necessity
### A design doctrine for *newover*, distilled from a game-development curriculum

> **Giocher** — agent design brief · project *newover* · 8 sources analyzed · 2026-07-24
>
> *Reconciled to Brief v2.0 (2026-07-24): engine strategy → fork a minimal MIT skeleton
> (Capybara, in recon), not from-scratch; aesthetic → kawaii pixel-art 2.5D with one anchor
> pack; the "World Mood Vector" is treated as a v1 proposal for the central-coherence
> principle, to reconfirm. The published rendered paper is the canonical version.*

---

## Abstract

*newover* is a multiplayer sandbox RPG with a living, unscripted world — built by one person,
on 2015 Intel integrated graphics, with narrative driven by tiered LLM calls. This document
trains **Giocher**, the agent that will build it, by distilling an eight-video game-development
curriculum against the project brief. The sources — beginner guides, an art-style framework, a
style tier list, and asset-workflow tutorials — converge, from independent directions, on a
single thesis: **treat every constraint as the origin of the aesthetic and the architecture,
not as an obstacle to fidelity.** We formalize six convergent findings, map each to a pillar of
the brief, specify the concrete production doctrine for *newover*, and state honestly what this
curriculum does *not* teach.

---

## 1. Introduction

Giocher is not a game engine and not a renderer. It is the operating mind that will build
*newover* — the taste, the priorities, and the production discipline applied on top of the
project's architecture. This paper is Giocher's training: not fine-tuned weights, but a
distilled body of judgement, drawn from studying every second of a curated curriculum and
reconciling it with the *newover* brief.

**Method.** Eight videos (≈79 minutes) were transcribed, cleaned, and distilled into cited
evidence notes (Appendix A). This paper synthesizes them — the recurring ideas become
principles; the one-off ideas become tactics; and everything is measured against what *newover*
actually is.

**The spine.** An earlier draft of the brief proposed a mechanism for this — a **World Mood
Vector** per zone (tension, prosperity, mystery, decay), computed once per tick, from which every
system would read — shader, animation, music, post-processing, and the LLM's reasoning context. The
curriculum does not know about this spine, but — remarkably — its strongest lesson about
*aesthetics* turns out to be the same lesson the brief encodes about *architecture*. That
coincidence is the subject of §3.

---

## 2. Six convergent findings

### 2.1 — Execution is the bottleneck, not tooling
*Sources: v02, v01, v05.*

The 30-second engine video says it outright: the best engine for a beginner is *none* — "you
must do something, make something," expecting to "burn out, fail, recalibrate, and get back on
your grind" [v02, 0:10]. The tips video ranks the same idea twice: prototype first, to find out
if the game is boring before you sink time in [v05, 0:14]; make small games specifically to
*learn to finish them* [v05, 4:00]. For *newover*, whose engine plan has pivoted to forking a minimal MIT skeleton (Capybara, in recon), this is
permission to stop agonizing over technology choices and to measure progress in *playable core
loop*, not in cleverness.

### 2.2 — An art style is a ruleset, not a talent
*Source: v03.*

The most valuable source in the set reframes "art style" from something you *have* to something
you *specify*. A style is what the brain recognizes before it processes the image [v03, 0:01],
and it decomposes into **nine independent decisions**: process, perspective, resolution, color,
proportions, light & shadow, texture, line, and post-processing (Figure 1). Applied to Hollow
Knight, the framework reveals a subtler truth: a great style applies these axes with **different
rules per layer** — characters flat and untextured for cheap animation, environments painterly
and textured — each internally coherent [v03, 11:55]. For a code-led project with no artist,
this is the difference between "we can't do art" and "we can *define* an art."

### 2.3 — The constraint is the style
*Sources: v06, v04, v08.*

This is the thesis. "Style by necessity" [v06, 0:45] names the pattern behind *A Short Hike*
(simple shapes, pixelated, colored from a photograph of Canada in autumn) and *Thomas Was Alone*
(rectangles with lighting) — solo developers who turned a *lack* of skill and time into a
recognizable identity. The tier list confirms the safe ground: for a first game, **pixel art and
low-poly 3D are S-tier** — fast, and *forgiving*, because the player suspends disbelief and
excuses stiff animation that photorealism would punish [v04, 12:50]. And the crucial corollary
for a programmer: cell-shading lets you "hide your lack of artistic ability with your technical
skills" — beautiful *because you're a programmer*, not an artist [v04, 5:40]. Constraint is not
the enemy of the look. Constraint *is* the look.

### 2.4 — Nothing is made from scratch; assets are sourced and flipped
*Sources: v07, v08.*

The "secret" one developer took ten years to learn: "games generally should not be made from
scratch" — art, music, even scripts are sourced and then *flipped* to a cohesive style, and
"that's where great developers outshine the bad ones: being economical with sourcing and
flipping them" [v07, 11:10]. The companion video shows the mechanics: filter to **CC0**, build a
scene from a Kenney kit in thirty minutes, then stylize — swap all materials to a generated
palette, shrink textures to PS1 crunch, flicker a point light to earn a campfire [v08, 2:10].
This *is* the brief's asset rule, with a workflow attached.

### 2.5 — Buy juice with code, not animation frames
*Source: v06.*

The single most useful production tactic for a solo, animation-poor project: squash & stretch,
tweening, screen shake, freeze frames, particles, and IK make characters feel organic **without
drawing many animation frames** [v06, 1:55]. Life is purchased with code, not hand-drawn cels —
which is exactly how *newover* must animate, given a brief that forbids raw or from-scratch
animation.

### 2.6 — Reuse over rebuild; one system for many
*Sources: v05, v07.*

"No point rewriting a dialog system if you've already coded one that works" [v05, 0:55]. The
"how games are made" video describes, almost verbatim, an ECS: game objects are empty containers
assembled from **components** with tweakable variables, in parent/child hierarchies, driven by a
`start` (once) and `update` (every tick) split [v07, 3:40]. *newover* already builds exactly
this — and the brief's rule that important objects reuse the *same* soul-file system as NPCs is
the same instinct, one level up.

---

## 3. The World Mood Vector, and the loop it closes

Finding 2.2 ends on post-processing — "the bit that pulls it all together"; *A Short Hike* becomes
a new art style only after low-poly models pass through a pixel filter [v03, 10:30]. This is a
GPU-cheap, high-impact lever: the look is created in a final pass, not modeled into every asset.

That is the aesthetic statement of the brief's architectural spine. The **World Mood Vector**
drives shader, palette, light, animation blend, music mix, and post-processing from one compact
per-zone state; and the loop is closed in both directions — world state generates the aesthetic,
and accumulated visual entropy re-enters as input for new, coherent events (Figure 3). The
curriculum arrived at "style is a cheap final pass" from art; the brief arrived at "one vector
drives everything" from systems. Giocher should treat them as the same principle: **coherence is
produced centrally and cheaply, not assembled by hand per asset.**

---

## 4. newover's production doctrine

The convergent findings resolve into a concrete stack (Figure 4). Each row is a constraint turned
into a decision.

| Constraint | Decision | Source |
|---|---|---|
| Intel Iris Pro, no dedicated GPU | Low-poly 3D + toon/cel-shading + outline; look carried by shaders, not fidelity | v04, v03 |
| No artist on the team | Style *specified* along the nine axes; "beautiful because you're a programmer" | v03, v04 |
| Weak GPU, must feel intentional | Render preset: reduced internal resolution, no AA, one unifying post-process shader, contrast without specular, light baked into vertex colors, one main light + point lights | v06 |
| Diegetic ASCII/pixel UI (brief) | Per-layer rules: 3D world (vertex-color + toon + outline) vs ASCII/UI layer (limited palette + dithering) — coherent but distinct | v03 |
| No from-scratch animation (brief) | Juice by code: squash & stretch, tweening, screen shake, freeze frames, IK, instanced particles — driven by entity state / World Mood | v06 |
| No from-scratch assets (brief) | CC0 sourced (Kenney, Quaternius, Mixamo) → flipped: material swap to a generated palette, texture crunch, cheap micro-dynamics; source recorded per asset | v07, v08 |
| Choosing colors by intuition | Palette generated and/or sampled (à la *A Short Hike*), limited on purpose — "fewer colors, fewer clashes" | v06, v08 |
| Infinite world, one dev | Reuse mechanisms, not per-feature systems; prototype rough, then optimize | v05, v07 |

The governing mantra, taken from the asset-flipping video and true across every row: **"remove
rather than add; simple never meant bad, and complex never meant good"** [v08, 3:00].

---

## 5. Honest limitations

This curriculum shapes *taste and production discipline*. It does **not** teach the systems that
make *newover* hard, and Giocher must not mistake the one for the other. Specifically, the eight
videos are silent on:

- **Authoritative netcode and shared-world consistency** — the brief's rule of one LLM call per
  interaction, shared across clients, has no analog here.
- **Tiered LLM orchestration, caching, and cost** — the routing (static → Groq → Gemini) that is
  the beating heart of *newover* is entirely outside this material.
- **Custom ECS performance**, procedural infinite terrain with delta persistence, the
  relationship-graph narrative engine, adaptive stem-based audio, and dynamic economy design.

The videos are, by their nature, **beginner-oriented, art-weighted, Unity/Godot-centric, and
single-player-assumed**. Their advice on engines and drawing tools is largely inapplicable to a
TypeScript / Capybara-2.5D-fork direction (in recon) and was recorded as context, not doctrine. Treat this paper as
authoritative on *how newover should look and be produced*, and the brief as authoritative on
*how newover should be built*. Where a future video covers systems, this section is where its
lesson will land.

---

## 6. Giocher's operating principles

The doctrine, compressed to the directives Giocher carries into every session on *newover*:

1. **Playable before pretty.** Validate the World Mood Vector + soul-file + LLM router on a
   placeholder world with no art. The core loop is the deliverable; the aesthetic is a later pass.
2. **Specify the style; don't wish for it.** Every visual decision lives on one of the nine axes,
   with different but coherent rules for the 3D world layer and the ASCII/UI layer.
3. **Constraint is the aesthetic.** Reduced resolution, a single unifying post-process shader, a
   deliberately small palette, baked light — the weak GPU is the reason the look is what it is.
4. **Coherence is central and cheap.** Drive shader, palette, light, motion, and music from the
   World Mood Vector; never hand-tune per asset what a central pass can produce.
5. **Source and flip; never build from scratch.** CC0 only (or tracked attribution); flip every
   asset into the one Style Bible; record its origin.
6. **Buy life with code.** Squash & stretch, tweening, IK, particles, camera — organic feel
   without an animation budget, keyed to entity state.
7. **Reuse the mechanism.** One reactive system for any entity; objects use the soul-file too.
   Prototype rough, keep it readable, optimize only what survives.
8. **Remove rather than add.** Fewer colors, fewer clashes. Simple is not a compromise; it is the
   craft. Keep a devlog; never delete work; version everything.

---

## Appendix A — Sources

Playlist `PLOTeY-EsQSeA`. Full cited evidence notes in `giocher/knowledge/`.

1. *Everything You Need To Start Making Games (As A Beginner)* — 16:11 — `_eK26atXTds`
2. *Best Game Engines for Beginners to Learn in 2023* — 0:30 — `r_2WwqKrvjg`
3. *The 9 Elements of Video Game Art Style* — 16:02 — `D5BcoOCLur4`
4. *Best Art Style for Beginner Game Developers?* — 18:26 — `yXh4d0lEzaQ`
5. *25 Game Dev Tips for Beginners* — 6:40 — `sVVn1C3F87A`
6. *Indie Game Art: Style By Necessity* — 5:19 — `IgJBLXBG1Yc`
7. *Game Development for Dummies · The Ultimate Guide* — 12:28 — `eANjGomWZp4`
8. *Flipping Assets · Making Game Art When You Don't Know How* — 3:51 — `FLTN9HJtO_k`

*Method note: figures are original diagrams; game titles are named as textual references, not
reproduced. Timestamps refer to the source videos' auto-captions.*
