# Economy Design, Active Pacing, and Proportional Verification

Model real resource flow and experienced pacing. Scale verification depth to the deliverable (spot checks for fixes/prototypes; full-arc checks for complete games).

## 1. Time-First Reverse Derivation and Flow Modeling

Avoid inventing round prices first (`15, 80, 350, 1500...`) and hoping playtime works. Derive prices backwards from active playtime beats:

1. **Match Runtime to Real Content Density:** Place major phase shifts, zones, or contraption unlocks across a runtime earned by **real new mechanics and world shifts**—never stretch a 10-minute single-loop skeleton to 45 minutes by multiplying HP/costs, and never compress a multi-act indie arc into 8 minutes of flat sliders.
2. **Select the Matching Resource-Flow Model:** Trace flow from action to spendable currency:
   - **Independent Multipliers:** Multiply distinct buckets (`power × cadence × chain × value × (1 + bonusEV)`, where `bonusEV` is expected random upside as a fraction of baseline), keeping same-family boosts additive.
     - *Compounding Trap:* Three independent `+50%` upgrades plus a `2×` boost equal `1.5³ × 2 = 6.75×` (turning a 120 s tier into ~18 s); stacked additively inside one bucket before `2×`, `(1 + 3×0.5) × 2 = 5.0×` (~24 s). Include crit/rare/pity **EV**, and avoid double-counting factors already reflected in empirical hit rate.
   - **Parallel Production:** Sum independent producers (`playerRate + helperRate`).
   - **Constrained Pipelines (Toyboxes / Logistics):** Express every stage in equivalent final-output units (accounting for recipe ratios, e.g., `raw / 3` for a 3:1 smelter); sustainable spendable rate is bounded by the narrowest stage: `min(playerExtract + workerExtract, processing, delivery)`. Boosting extraction past a choked processor yields `0` extra banked income until the jam is solved—model the bottleneck explicitly.
3. **Price from Real Window Yield:** Include travel, cash-in, and shopping downtime, price each tier as a deliberate fraction of window earnings, then round cleanly (`12, 45, 180, 1.4K`).
4. **Keep Balance Accessible:** Store costs, outputs, curves, and gates in readable data tables/config separate from core logic so tuning sweeps require no rewrites.

## 2. Sawtooth Pacing, Anti-Treadmill, and Archetype Resistance

### Sawtooth Tension–Release Wave (Not a Stat Treadmill)
Alternate four organically varied beats: **Climb** (time-to-afford stretches) → **Breakthrough** (qualitative jump spikes output and melts prior walls) → **Victory Lap** (rapid follow-up unlocks) → **Fresh Horizon** (new layer, hazard, or constraint raises resistance).
- **Avoid Canceling Treadmills:** Do not scale zone HP (`1 → 5 → 16 → 52 → 179`) in lockstep with linear tool damage (`1 → 5 → 16 → 49 → 154`) so hits-to-break never changes; let breakthroughs genuinely obliterate earlier material while new horizons introduce *different* geometry, densities, mechanics, or processing constraints.

### Countering AI Softness Bias Without Unfair Grind
AI agents chronically under-price upgrades and under-tune resistance, letting engaged players buy out an entire shop in minutes. Combine **three universal guards** with **archetype-matched friction**:

- **Rapid Early Hook:** Land an unmistakable first upgrade or power jump fast (`~15–30 s` continuous, or end of Run 1 in burst games).
- **Ordinary-Player Solvability:** Target the planned completion arc for an engaged ordinary player making reasonable, imperfect choices, with clear recovery paths and zero softlocks.
- **Optimal-Play Anti-Collapse:** Verify skilled play cannot clear a disproportionate share of the authored arc in minutes—reward mastery with faster breakthroughs and synergy, not economy collapse.
- **Three Archetype Friction Profiles:**
  1. **Cathartic Burst** (*Nodebuster*, *Digseum*, *Digging a Hole*): Generous flow and juicy power spikes; resistance comes from escalating costs, routing efficiency, and target priority rather than lethal punishment.
  2. **Tactile Pushback** (*Dome Keeper*, action harvesters): Mechanical resistance (weak points, heat/overdraw, regenerating shields, volatile hazards) where mindless mashing stalls and skilled play + builds smash through with catharsis.
  3. **Logistics / Bottleneck Toybox** (*The Gnorp Apologue*, factory chains): Resistance is physical congestion, starved processors, and delivery jams—solved by layout redesign, clearing pileups, and timed surges.
- **Silent Single Baseline:** Ship one tuned baseline without unrequested difficulty selectors, and keep internal calibration terms (*"Hell Difficulty"*, *"Hardcore"*, *"Brutal"*) out of player UI (discuss balance candidly with the developer).

## 3. Pricing, Multi-Currency, and Real Build Agency

- **Active-Rate Metrics:** Pace upgrades by remaining **Time-to-Afford** (`0` if `Balance >= Cost`; `∞` if unaffordable and `NetRate <= 0`; else `(Cost - Balance) / NetRate`). Use **Payback (`Cost / ΔRate`)** for sustained-income upgrades—not unlocks, capacity buffers, movement upgrades, or non-bottleneck/prep upgrades whose immediate `ΔRate` is `0`.
- **Finite-Pool Stages:** Ensure cumulative supply clears every gate before stage exhaustion, keep late sinks meaningful so currency doesn't idle uselessly, and leave room to save for preferred builds.
- **Multi-Currency & Cycle Anti-Arbitrage:** Introduce a second currency/resource when a second interlocking layer or late-phase transformation genuinely needs distinct acquisition and spending domains (not as cosmetic clutter). Across **every repeatable zero-cost or automated conversion cycle**—pairwise (`A ↔ B`) or multi-step (`A → B → C → A`)—verify `cycleYield <= 1.0` under all active modifiers and rounding rules (distinct from legitimate production spending time, labor, or finite energy).
- **No Forced Lockstep Caps:** Avoid zone-capping every upgrade row (`Lv.2` in Zone 1, `Lv.4` in Zone 2) so tightly that every player must buy all rows in lockstep. Offer asymmetric specialization branches, contraption combos, or keystone choices so deliberately specializing in one axis (e.g., chain-burst vs. contraption-flow vs. high-value precision) plays and paces differently from blind cheapest-first buying while keeping beginner routes viable.

## 4. Math Integrity, Optional Resets, and Cross-Engine Precision

- **Authoritative Recompute & Single Source of Truth:** Rebuild derived stats cleanly from base state in documented order (`(Base + Flat) * (1 + AdditiveSum) * DistinctMultBuckets`) instead of mutating cached totals in place (`*=`, `/=`). Drive runtime effects, shared flow invariants (such as capacity caps and phase gates), and displayed upgrade previews (`before → after`) from the same config and formula helpers so active abilities, helpers, and UI copy stay aligned with live math.
- **Bounded Stats:** Prevent negative loops or divide-by-zero on cooldowns, chances, and mitigation via monotonic asymptotes (`Base / (1 + Haste)`, `Max * x / (x + K)`) or explicit safe hard caps where intentional 100% milestones fit.
- **Bulk-Buy & Engine Number Traps:** Share one rounding rule for preview and spend; for unconstrained `Max`, enforce `cost(n) <= balance < cost(n+1)` and show `×1` cost when `Max (0)` is disabled. Use the simplest accurate solver (exact loop for modest `n`, piecewise closed-form for huge `n`).
  - Guard against `NaN`, `Infinity`, and negative balances. In **JS/Web** (and **Godot GDScript** JSON saves, where `JSON.parse_string()` yields 64-bit `float`), the maximum consecutive safe integer is `2^53 - 1` (`Number.MAX_SAFE_INTEGER`, `~9e15`; GDScript runtime `int` is already 64-bit). In **Unity/C#** and **Godot C#**, avoid 32-bit `int` overflow (`2.14e9`) and `float` precision loss (`~1.67e7`) on currencies/totals—use `long`/`double` or BigNumber past millions.
- **Optional Meta-Resets:** Many indie incrementals shine with continuous phase escalation rather than wipes. Where prestige resets genuinely fit: keep `preview == commit`, show progress to next point, block accidental zero-gain resets, guarantee post-reset earning from zero cash, and count meta progress strictly from newly earned delta beyond starting shortcuts.
- **Time & Pause Hygiene:** Distinguish app suspension, backgrounding, or hidden tabs from slow frames. Pause active loops cleanly when hidden so background time neither breaks physics nor grants unintended AFK windfalls; use fixed-step or bounded substeps. *(If light offline catch-up is explicitly requested: use one authoritative wall-clock timestamp owner—monotonic clocks cannot span reloads—clamp negative jumps and max duration, and advance strictly from steady-state helpers without extrapolating temporary buffs.)*

## 5. Proportional Verification

- **Fix / Prototype:** Deterministic spot checks on the affected window (first upgrade timing, compounding math, `NaN`/negative guards, conversion cycle check), plus live play for prototypes or behavior-changing fixes.
- **Complete Game (Headless Multi-Policy & Divergence Checks):** Test representative policies—*Naive* (catches softlocks/unclear gates), *Ordinary Human-Bounded* (protects normal pacing & catches droughts), *Optimal* (catches premature buyouts), *Unattended* (confirms idle play cannot bypass intended active milestones), and **Build-Divergence policies** (e.g., *Cheapest-First* vs. *Branch/Synergy Focus*). Require observable **mid-arc divergence** in behavior, bottlenecks, routing, or resource allocation (eventual convergence when a player buys out the full tree at endgame is fine; identical trajectories throughout progression mean choices are fake).
- **Runtime Parity & Regressions:** Execute verification checks directly against the game's actual config and formula code/data (e.g., shared module import, headless engine script, or unit test harness) rather than hand-copied approximations, and spot-check that displayed upgrade deltas and unlock gates match live runtime behavior. Prevent **silent unintended** upgrade regressions (communicated trade-offs and visible logistics jams are valid).
- **RNG Tail Metrics & QA Hygiene:** When RNG materially affects pacing, inspect `P90/P95` worst waits and `P10` low-luck income, reporting sample size and unfinished runs. Keep debug speed-ups and QA hooks out of shipped UI and player controls, and confirm scripts with real play.
