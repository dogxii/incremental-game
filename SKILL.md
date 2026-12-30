---
name: incremental-game
description: "Ideate, build, balance, or audit active indie incremental, upgrade-loop, and active-automation games (Nodebuster, Digseum, Gnorp) in 2D/3D: tactile feel, explosive progression, economy math, game-native UI. Not AFK/idle clickers. 独立增量/解压采集/升级爆发/主动自动化，非挂机放置。"
metadata:
  ohmygame-categories: genres feel levels
  ohmygame-title: Indie Incremental Game
  ohmygame-title-zh-CN: 独立增量游戏设计
  ohmygame-description: "Ideate, build, balance, and polish active indie incremental games in any 2D/3D engine—never passive AFK/idle clickers."
  ohmygame-description-zh-CN: "跨引擎打造高质量独立增量游戏（非挂机放置）：扎实手感、爆发式成长、分支构筑与阶段跃迁、倒推数值曲线及游戏原生界面。"
---

# Indie Incremental Game Design

Engine-agnostic craft and engineering guardrails for **active indie incremental games** (*Nodebuster*, *Digseum*, *The Gnorp Apologue*, *A Game About Digging a Hole*, *Dome Keeper*, *To the Core*).

**Core boundaries:**
- **Incremental ≠ Idle (增量不是挂机):** Build hands-on, actively played indie games with explosive progression—not passive AFK/offline clickers. Support light offline/hybrid mechanics only when explicitly requested.
- **Incremental ≠ Roguelite Draft (不做廉价肉鸽套壳):** Keep progression permanent and player-directed (branching upgrade webs, placeable contraptions, interlocking loops, or world expansion). Unless explicitly requested, do not add randomized limited-choice perk drafts—even as supplementary or between-run popups—or run-wipe templates.

## Instruction Hierarchy

When guidance competes, apply in order:
1. **User intent, scope & continuity:** Honor the requested fantasy, engine, art style, and deliverable size. Across follow-up turns, preserve established design and architecture unless asked to redesign or evidence proves a defect.
2. **Correctness & player trust:** Protect math integrity, reachable progression, durable earned state, accessibility, and honest feedback.
3. **Fit-to-game craft:** Use only techniques that elevate *this* game; never pad node counts or bolt on filler just to hit a quota.
4. **Adaptive examples:** Treat named games, timing windows, and layouts as starting points, not rigid templates.
5. **Proportional verification:** Match verification depth to scope and state clearly what was verified versus unverified.

## Route by Scope

| Scope | Authorized Work | Load Reference If Needed |
| --- | --- | --- |
| **Ideation** | Diverge orthogonal pitches, lock the loop & escalation promise; stop at design deliverable | [ideation-and-psychology.md](references/ideation-and-psychology.md) |
| **Targeted fix / iteration** | Diagnose the issue, edit the smallest surface, run focused regression checks; keep unrelated systems intact | Relevant single reference |
| **Playable prototype** | Prove tactile core action, one qualitative upgrade shift, cohesive UI; verify live play | Needed subset of references |
| **Complete / release game** | Lock a 1-page **Depth Blueprint** (chosen depth architecture & systemic interactions, including a second loop where applicable, phase shifts, visible world escalation), prove gameplay depth and reverse-derive the economy in lightweight placeholders first, then graduate into final art/audio matching the art direction (using available asset/UI skills or tools when appropriate), harden saves, and run live playtests | All three references |
| **Audit / redesign** | Inspect code/play evidence first, isolate root causes, propose or apply prioritized fixes | [economy-and-pacing.md](references/economy-and-pacing.md) / [game-ui-and-craft.md](references/game-ui-and-craft.md) |

## Six Core Principles

1. **Active agency across the full arc.** Make direct interaction crisp and fun from second 0. In action/harvest/burst games, manual mastery stays decisively stronger than passive helpers; in physical automation toyboxes, completed machines run solved base labor while player agency ascends to clearing bottlenecks, redesigning flows, and triggering surges.
2. **Structural escalation, not a 3-slider treadmill.** Cutting bloat never means collapsing a complete indie game into 1 currency, 3–4 vertical stat sliders, and palette-swapped HP tiers. Start modestly, then escalate through **genuine structural shifts**—branching skill webs, world-placed contraptions/units, interlocking second loops, or irreversible world expansion—so mid/late play looks and plays unmistakably differently even with numbers hidden.
3. **Permanent agency + world-native surprise.** Ground progression in clear, player-steered cause-and-effect rather than random roguelite card drafts or copy-paste 0→100% Fever bars. Layer world-native surprises (rare veins, spatial discoveries, systemic chain synergies, or optional push-your-luck stakes) with strict anti-gambling-slop guardrails.
4. **Reverse-derived economy with genuine build agency.** Price backwards from active playtime beats using real resource flow (multipliers, parallel sum, or bottlenecks). Guarantee a snappy early hook and ordinary-player solvability while calibrating archetype-matched resistance so skilled play cannot collapse the arc—without zone-locking every row into one forced purchase order or padding thin content with inflated HP. Ship **one seamless baseline** with no unrequested difficulty menus or internal calibration labels in player UI.
5. **Game-native GUI: neither bloated nor bare.** Size HUD density to live monitoring needs, keep the playfield dominant, and craft every visible element to match the art direction. Show actionable resources and immediate next goals (even at `0`), hide dormant future systems, drop redundant desktop chrome, use tabbed/spatial/windowed layouts when engine UI budgets are tight (never collapsing progression into 3 rows), and verify rendered pixels rather than guessing from code.
6. **Clean simulation & honest verification.** Drive gameplay, UI previews, and checks from authoritative base state and shared rules, bound asymptotes and repeatable conversion cycles, keep durable saves versioned and non-destructive, and keep internal craft jargon (*"Core Loop"*, *"Retention"*, *"Hell Difficulty"*, *"Dopamine"*) out of player text.

## Verification Bar by Scope

- **Targeted fix:** Root cause resolved, unrelated behavior untouched, affected state visually or behaviorally confirmed.
- **Playable prototype:** Responsive non-idle opening, first qualitative upgrade works cleanly, cohesive UI, zero runtime errors in live play.
- **Complete game:** Structural phase shifts and mid-arc build divergence verified directly against live config/formulas across ordinary, optimal, and distinct-priority play; no softlocks/arbitrage/`NaN`; placeholders graduated into cohesive final art/audio matching the target art direction (no leftover graybox—richly crafted stylized procedural/geometric visuals and synth audio count when intentional); live mid-progress save-reload verified without state/physics glitches; and opening, sequential motion, representative mid/late phase, shop, pause (plus endgame when finite), and compact-viewport (on resizable targets) pixels verified (via OhMyGame `play` or native playtest).
