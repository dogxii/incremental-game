# Game-Native UI, Visceral Feel, Persistence, and Visual QA

Craft an unmistakable indie game—neither a web dashboard, nor desktop mobile-F2P clutter, nor bare floating text.

## 1. Functional Visibility and HUD Density Tiers

Every HUD element must earn its pixels: *"Does the player actively monitor or act on this right now?"*

### Functional Visibility Rule
**Availability and relevance—not the numeral `0`—determine visibility:**
- **Show on live HUD:** Currently usable resources, active cargo/charge gauges, and immediately attainable goals—even when `0` (e.g., `0 / 6` toward first upgrade, or `0` primary currency).
- **Hide until unlocked:** Dormant future currencies, unrecruited unit counts (`Disciples: 0`), and locked ascension meters. Reveal each instrument cleanly when its system activates.
- **Frontier + 1 in Shops & Trees:** Show purchasable nodes plus at most the **immediate next locked tier** with its prerequisite (`Unlock X first`); hide deeper tiers until approached.

### Density Tiers and Persistent HUD Budgets
The budgets below govern **persistent live-gameplay HUD** only—temporarily opened full-screen tech webs, workbenches, and pause overlays are excluded:
- **Minimal Immersive (`<= 5%` viewport)** *(exploration 3D–2D, e.g., Digging a Hole)*: Near-pure world view with 1–2 cohesive diegetic readouts and contextual in-world cues; upgrades live at a hub/workbench.
- **Tactile Instrument HUD (`<= 12–15%`, 2–3 edge clusters, `>= 75%` clear center)** *(action / FPS / harvesters, e.g., Slime Rancher, Dome Keeper)*: Unobstructed center framed by bespoke live instruments (currency medallion, charge/heat/bag gauge, compact loadout); secondary menus and key lists live in Pause/Hub.
- **Single-Screen Arcade / Toybox Dock (`<= 18–22%`, one edge only)** *(single-viewport 2D, e.g., Gnorp)*: Dominant playfield paired with **one** cohesive bottom or side upgrade dock.

## 2. Three-Layer Game Instrument Anatomy

Match ornamentation to art direction—riveted brass instruments and crisp typographic minimalism both work. When real peer screenshots are available to view for a new visual direction, inspect 1–2 frames (not text summaries) for spacing and materiality without copying assets. Every visible cluster should obey three layers:

1. **Cohesive Silhouette & Surface:** Intentional geometry and framing rooted in world lighting and materials (cut corners, brass rims, recessed gauges, or razor-sharp minimalist type lockups)—not default web cards, unstyled engine widgets, or raw JSON dumps.
2. **Data Hierarchy & Shared Identity:** Primary numerals `1.5×–2.2×` larger than labels with stable tabular alignment so growing numbers stay steady. Reuse the **exact same icon and color** per resource across world drops, HUD, floating pops, and shop prices.
3. **Tactile State & Uniform Craft:** Crisp gain pops, gauge fills, and instant non-blocking hover/press motion, keeping all visible clusters at the **same craft tier** (no unstyled button beside a polished gauge).

### Desktop Chrome, Shops, and Onboarding
- **Cut redundant desktop chrome:** Drop clickable action buttons duplicating mouse/keyboard verbs (`[Attack F]`, `[Jump]`, `[Dash]`—touch controls only for active touch input), permanent title watermarks, bottom keybind strips, multi-icon corner bars, and talking-head NPC cards blocking the scene.
- **Preserve usability:** Keep clickable controls for menus/shops/building, keep accessible alternate bindings (`WASD + Arrows`, gamepad, remapping) and visible keyboard/gamepad focus, and keep **Pause ≠ Title** (show live run summary + *Resume* focus; tuck settings and full key lists inside Pause).
- **Shop Topologies:** Match layout to the loop—*Constellation / Branching Web* (permanent upgrade trees with visible prerequisites and keystones), *Master-Detail Workbench* (2D/3D spatial preview + exact `before → after` delta), or *Compact Contraption Strip* (toyboxes).
- **Deep Progression Under Tight UI Budgets:** When an engine or viewport caps UI node count or screen space, preserve multi-layer depth using **tabbed/full-screen management views** (e.g., Tech Web / Contraptions / Hub / Codex), **pooled, recycled, or lazily instantiated controls across pages**, or **in-world interactive stations**—never collapse a complete game's progression into 3 static rows just to save UI nodes.
- **Shop State & Pointer Hygiene:** Derive `Hidden / Teased / Approaching / Affordable / Owned` from live state, keep unaffordable items inspectable with an inline shortfall (`Need 4 more`), block pointer pass-through behind interactive UI panels (keep transparent HUD wrappers click-through), and show local counts (`12 / 100`) whenever macro `%` stalls below `0.1%`.
- **Onboarding & Copy:** Drop swiftly into live play (brief click allowed when required for pointer lock or audio unlock), surface at most one contextual cue at a time and auto-retire it on completion, and keep internal craft jargon out of player text.

### Live Visual Self-Audit (Six Pixel Checks)
After building or editing visuals/UI, inspect live rendered frames at legible resolution proportional to scope:
- **Targeted fixes:** Affected states plus nearby regressions.
- **Prototypes:** Implemented playable states.
- **Complete games:** Cover **(a) opening + sequential action frames** (movement, impact, burst—not idle stills alone), **(b) at least one representative mid/late phase or zone** (reached via play progression or a dev/test-only, non-persistent state hook isolated from real saves and excluded from shipped UI and player controls), **(c) management/shop, Pause, and Endgame (when finite)**, plus **(d) at least one compact/narrow viewport** on resizable targets.

Evaluate every inspected set against **six pixel checks**:
1. **Focal clarity:** Center playfield unobstructed; primary target and reticle/cursor instantly readable.
2. **Footprint & noise:** Within density budget; zero redundant desktop verb buttons, watermarks, or keybind strips.
3. **Exact alignment & responsive fit:** Centered modal elements, clean margins, no clipped/overlapping text, off-center icons, or clipped shop actions on compact viewports.
4. **Uniform craft & identity:** Consistent material tier across clusters; world drop, HUD, and shop share icon + color.
5. **Functional visibility:** Active resources/goals clear; zero dormant spoilers; Frontier+1 shortfall legible.
6. **Motion, burst & state clarity:** Sequential frames show clean animation, physics, and camera alignment (no clipping, stuck HUD gauges/states, or jitter), bounded burst FX, and Pause/Endgame unmistakably distinct from Title.

## 3. Visceral Feel Craft and Two-Stage Settlement

- **Two-Stage Settlement Sync:** Acknowledge input immediately (recoil/wind-up), trigger impact FX on physical contact, and fire gain pops + bank chimes on the exact collect/deposit commit frame.
- **Frequency-Scaled Hitstop:** Use brief hitstop (`20–50 ms`) with refractory cooldown on heavy breaks/crits; keep rapid micro-hits at `0 ms` so high speed never stutters.
- **Harmonic Pitch-Climbing Chains:** Step consecutive combo/harvest SFX up a musical interval with a soft ceiling and reset window rather than harsh random pitch jitter; keep micro-SFX light and save deep weight for tier jumps, cash-ins, and rare reveals.
- **Staggered Domino AoE (`25–60 ms`):** Cascade multi-target clears slightly along spatial distance so chain reactions read clearly to eye and ear.
- **Anti-RSI Ergonomics:** Support hold-to-repeat or pointer hover-sweep for frequent actions rather than endless click-mashing.
- **Late-Game Auto-Compression & Accessibility:** Pool/cap particles, aggregate rapid ticks, cap SFX polyphony, and smoothly demote base-hit noise at high speeds so crits/breakthroughs shine. Include persistent mute and **Reduced Motion / Low Flash**.
- **Spatial Action Polish *(When Applicable)*:** Match acceleration/braking to the fantasy, buffer timing-sensitive inputs (clearing stale buffers and requiring release-to-rearm held inputs across menu transitions), keep target labels off centered reticles, outline bright crosshairs, and ship a usable drag/cursor fallback when Web Pointer Lock fails.

## 4. Cross-Engine UI & Save Portability

- **Web / HTML5:** Scope selection/context-menu/scroll suppression to the play surface; use `tabular-nums`; when using DOM UI, update live currency, affordability, and shortfall values in place on stable nodes rather than replacing `innerHTML` on interactive upgrade docks or open modals during game ticks; pause or throttle heavy background canvas/3D rendering behind opaque full-screen modals; guard concurrent tabs against overwriting newer saves.
- **Godot:** Use `Control` anchor presets with `canvas_items` stretch, `NinePatchRect` / `StyleBoxTexture` for framed instruments, `Theme` overrides for uniform craft, and explicit `process_mode` separation for Pause.
- **Unity:** Use `CanvasScaler` (`Scale With Screen Size`), 9-sliced `Image` sprites with `TextMeshPro` `<mspace>` or tabular-figure fonts, and atomic file saves (`write temp → flush → atomic replace`).

## 5. Persistence and Live Playtest QA (Scale to Scope)

- **Durable Saves *(Complete / persistent builds)*:** Store integer `schemaVersion` + **authoritative source state only** (no cached derived stats). Validate before mutating state, commit atomically, and preserve corrupt, unknown, or newer-version saves intact without autosave overwriting them. Define a clean recovery point so mid-action/mid-delivery reloads neither lose haul nor double-pay; add sequential migrations when schemas actually evolve.
- **Live Verification:** Confirm affected states and nearby regressions for targeted fixes; for prototypes and complete builds, test target viewports/inputs on **active gameplay** (held input, bursts, purchases, pause—not only idle frames) from a blank start. For complete builds, also run a **mid-progress reload check**: earn and unlock real state (e.g., upgrades, world changes, or placed contraptions), save, reload the app/page, and play actively for several seconds to confirm clean state and scene/physics restoration with zero glitches, lost haul, or double payouts. Separate cold-load/shader spikes from steady frame cost, and report honestly what was verified versus unverified.
