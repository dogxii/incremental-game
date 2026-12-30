# Indie Incremental Game (`incremental-game`)

![Indie Incremental Game Cover](./cover.webp)

**Cross-engine craft and engineering guardrails for active indie incremental games** (*Nodebuster*, *Digseum*, *The Gnorp Apologue*, *A Game About Digging a Hole*, *Dome Keeper*, *To the Core*) in any 2D or 3D engine.

> **Core boundaries:** Hands-on, actively played indie incremental games with tactile feel and permanent, player-steered structural escalation — **not** passive AFK/idle clickers, and **not** generic roguelite 3-choice perk-draft templates.

---

## What Problem Does It Solve?

Out of the box, coding agents building incremental games tend to hit six recurring failure modes:

| Common AI Failure Mode | How `incremental-game` Fixes It |
| --- | --- |
| **Polished mini-game ceiling (3 sliders + recolored tiers)** | Enforces structural depth for complete games: a 1-page Depth Blueprint proved in lightweight placeholders *before* heavy sculpting, then graduated into cohesive final art/audio; genuine incremental topologies (branching skill webs, world-placed contraptions, interlocking dual loops, or persistent world expansion); and the **Mask-the-Numbers** phase-shift test. |
| **Idle-clicker & roguelite-draft drift** | Keeps core verbs active from second 0 and anchors growth in permanent player-directed choices instead of passive AFK loops, roguelite 2/3-choice perk popups, or copy-paste Fever bars. |
| **Shop bought out in 3 minutes or fake lockstep caps** | Reverse-derives pricing from active playtime beats using real resource flow (multipliers, parallel sum, or bottlenecks), avoids zone-locked lockstep caps, and checks real **build divergence** across playstyles. |
| **AI softness bias or unfair grind** | Pairs a snappy 15–30 s first hook with archetype-matched resistance (Burst / Tactile Pushback / Logistics Toybox) under one seamless baseline — no unrequested difficulty menus or leaked jargon. |
| **UI pendulum: F2P clutter ↔ bare text** | Enforces Functional Visibility (*Frontier + 1*), viewport density budgets, 3-layer game instrument anatomy, stable DOM tick updates, tabbed/spatial deep UI under tight engine limits, and a 6-point live visual/motion self-audit covering opening, mid/late phases, pause/endgame, and compact viewports. |
| **Drifted math & fragile saves** | Drives gameplay, UI previews, and headless checks from live config/formulas, prevents conversion arbitrage and `NaN`/int32 overflows across JS/Godot/Unity, and verifies live mid-progress save-reload safety. |

---

## Quick Usage

### Natural Triggers (No `@mention` Needed)
Enable the Skill in OhMyGame (`on-demand` mode = **0 idle tokens**) and ask naturally:

- *"Design and build an active 2D/3D indie incremental game with a branching upgrade constellation and visible world expansion."*
- *"My excavation incremental feels like a 10-minute 3-slider mini-game — redesign its progression depth and rebalance the economy."*
- *"Strip out the mobile-F2P HUD clutter and craft a cohesive game-native workbench UI for my upgrade loop."*

### Direct Invocation
```text
@incremental-game Build a playable 2D physical automation toybox prototype with tactile bursts and reverse-derived pacing.
```

### When Not to Use
Skip this Skill for pure passive/AFK/offline clickers (unless you explicitly request a light hybrid), roguelite run-draft games without a permanent incremental spine, or unrelated genres.

---

## Package Structure (Progressive Disclosure)

Designed for minimal always-on context cost (~80 tokens/turn in metadata; references loaded strictly on demand):

| File | Loaded When | Focus |
| --- | --- | --- |
| [SKILL.md](./SKILL.md) | Triggered (~1,618 tokens) | Core boundaries, instruction hierarchy, scope routing, 6 principles, verification bar |
| [references/ideation-and-psychology.md](./references/ideation-and-psychology.md) | Ideation, loop & depth architecture | Concept pillars, 4 active archetypes, 4 structural depth architectures, two-stage Depth-Before-Chrome graduation, world-native surprise & anti-gambling-slop |
| [references/economy-and-pacing.md](./references/economy-and-pacing.md) | Economy & balance tuning | Reverse-derived pricing, compounding & pipeline math, anti-treadmill sawtooth waves, single-source-of-truth parity, build divergence & cross-engine precision |
| [references/game-ui-and-craft.md](./references/game-ui-and-craft.md) | UI, game feel, saves & QA | Functional visibility, HUD density budgets, deep UI under tight budgets, 3-layer instruments, 6-point live visual/motion audit, Web/Godot/Unity portability & reload QA |

*`README*.md` and `cover.webp` are human storefront files stripped automatically during agent staging (0 tokens).*

---

## Compatibility & Install

- **Engines:** Engine-agnostic (HTML5/Canvas/WebGL/Three.js/Phaser/PixiJS, Godot 4, Unity, Koma, and custom 2D/3D engines).
- **Standard:** [Agent Skills](https://agentskills.io) compatible (OhMyGame, Codex, Claude, Gemini).
- **Install in OhMyGame:**
  ```bash
  omg skill add dogxii/incremental-game
  ```
