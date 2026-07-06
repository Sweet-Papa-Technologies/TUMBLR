# TUMBLER — Requirements & Technical Specification

**Working title:** Tumbler (the daily lock)
**Author:** FoFo (Sweet Papa Technologies) with Claude, incorporating Council of Personalities design review
**Date:** 2026-07-05
**Status:** Draft v0.1 — input for Foreman task planning
**Prime directive:** A sub-3-minute daily safecracking ritual where the waveform is the instrument you solve with — not decoration. Near-zero ops cost. No LLM anywhere in the product.

---

## 1. Vision & Overview

Tumbler is a single-player daily puzzle game. Every day at 00:00 UTC, the entire world gets the same procedurally generated lock: a hidden combination of 3–5 continuous dials (harmonic phases and amplitudes). The player turns dials and watches their own Lissajous-style waveform morph live; the target signature is sealed inside the vault. They get **6 probes**. Each probe overlays an **error ghost** — the visual difference between their wave and the hidden target — which collapses toward stillness as they converge. Crack it in as few probes as possible. Inside the vault: a unique procedurally generated artifact (a "Relic"). The share artifact is a Wordle-style spoiler-free grid.

Hosted on the Internet Computer via PYRE. The canister's jobs are small: publish the daily seed salt, count the world's solves (which drives an ambient "collective hum"), keep streaks/leagues/First Crack honest. The game itself runs entirely client-side.

### 1.1 Design rationale (Council verdict, condensed)

A playtest of the v0 prototype (per-dial directional arrows + hot/cold colors) was diagnosed as "half a game." Council consensus on the flaw: per-dial arrows reduce the game to N independent 1-D binary searches (a chore, not a puzzle), and the vault is empty when opened (no payoff). The adopted synthesis:

1. **Kill the arrows.** The daily game never shows directional arrows. Feedback lives in the error ghost (visual), beat interference (audio), and per-dial lock states — the player learns to *read the instrument*.
2. **Don't make the puzzle harder; make the interaction heavier.** Mechanical detent clicks on dial rotation, weighty unlock animation, audible resonance.
3. **Feedback degrades across the week** (Mon = rich ghost, Sun = aggregate-only), serving casual ritual players early-week and deduction players on weekends — resolving the council's central dispute without picking a side.
4. **Put something in the vault.** A seed-generated SVG Relic, collectible, zero content treadmill.
5. **Dials stay independent in v1.** Cross-dial coupling is a v2 experiment, not MVP.

### 1.2 Design pillars (priority order)

1. **The wave is the instrument.** Every unit of solving information is carried by the waveform, the ghost, or the audio — never by UI arrows or text hints in the daily game.
2. **Sub-3-minute ritual.** Nothing may add friction to open-play-share. Anonymous play by default; identity is opt-in.
3. **Near-zero ops.** Deterministic/procedural everything. No LLM, no content pipeline, no asset store, no moderation surface.
4. **Juice is a requirement, not polish.** Detent clicks, ghost collapse, vault-open animation, and the collective hum are MVP features with acceptance criteria.
5. **Honest social layer.** Friend leagues first; global boards are verified and plausibility-checked, and their integrity is best-effort by design.

### 1.3 Non-goals (v1)

- No WebGL/three.js — flat SVG + CSS transforms only. No SVG filters (feTurbulence/blur tank mobile framerates).
- No real-time or head-to-head multiplayer. All social is asynchronous.
- No written lore, story, or narrative content. The aesthetic is the fiction: precision instrument from another dimension.
- No cosmetics economy, no NFT marketplace, no UGC/custom puzzles.
- No audio files. All sound is synthesized via Web Audio (OscillatorNode/GainNode). Bundle stays microscopic.
- No LLM anywhere — including hints.

---

## 2. Game Design

### 2.1 The lock

- **GD-001** A lock is defined by a target parameter vector `T` of `D` dials: phase dials in [0°, 360°) and amplitude/overtone dials in [0, 100]. `D` ramps across the week: Mon–Tue 3, Wed–Thu 4, Fri–Sun 5.
- **GD-002** The composed waveform is `x(t) = Σ Aᵢ·sin(aᵢt + φᵢ)`, `y(t) = Σ Bᵢ·sin(bᵢt + ψᵢ)` with fixed small-integer frequency ratios per day (from seed) and player-controlled phases/amplitudes, normalized to unit box.
- **GD-003** Target parameters derive deterministically from the daily seed (see §3.2). Tolerance per dial: phases ±12° (Mon) tightening to ±8° (Sun); amplitudes ±6 tightening to ±4. Exact ramp values are tuning parameters in a versioned config, not code constants.
- **GD-004** Dials are independent in v1 (no coupling matrix). Coupling is reserved as a v2 difficulty experiment behind a config flag.

### 2.2 The turn-and-probe loop

- **GD-010** Dials turn freely and continuously; the player's waveform re-renders live at 60fps. Turning dials produces **detent clicks** (synthesized, every 10° / 5 units) — uniform, purely tactile, carrying no solving information.
- **GD-011** Between probes, the player receives **no** solving information. No proximity meter, no live resonance, no color change. The daily game is probe-gated by design; otherwise the puzzle is trivially scrubbed.
- **GD-012** A **probe** snapshots the current dial state and returns feedback per the day's feedback policy (§2.3), plus a 3-second **probe echo**: the error ghost renders (per policy) and the error is sonified as beat interference — fast harsh beating when far, slowing toward a pure chord as error shrinks.
- **GD-013** 6 probes maximum. The lock opens when a probe lands all dials within tolerance. After probe 6 without a solve, the lock holds: the target waveform is revealed as a ghost, the combination is shown, and the day is recorded as unsolved (streak-safe rules in §2.6).
- **GD-014** Solve fidelity: the Relic (§2.5) renders at 4 fidelity tiers by probes used (1–2 pristine, 3–4 fine, 5 worn, 6 cracked). Fidelity is cosmetic only.

### 2.3 Feedback policy — the weekly ramp

The information returned per probe degrades across the week. This is the difficulty ramp; dial count and tolerance are secondary.

| Days | Ghost | Per-dial info | Aggregate |
|---|---|---|---|
| Mon–Wed | Full error ghost, persistent until next dial move | Lock state per dial (locked / not locked) | Resonance % |
| Thu–Fri | Error ghost shown for 2s then fades (memory element) | Lock state per dial | Resonance % |
| Sat | No ghost | Count of locked dials only (not which) | Resonance % |
| Sun | No ghost | None | Resonance % only |

- **GD-020** The error ghost is the pointwise difference curve `(target − player)` rendered as a dim overlay. Far = violent tangle; converging = ghost collapses toward a point. Its amplitude is the primary distance read; which lobes calm as which dial moves is the learnable skill.
- **GD-021** Directional arrows exist in exactly one place: the interactive tutorial (practice lock #0). They never appear in a daily lock. Practice mode offers an optional "training wheels" toggle (arrows on), clearly labeled, disabled for dailies.
- **GD-022** Resonance % is `round(100·(1 − mean normalized error))` — identical formula client and canister side.

### 2.4 Audio (synthesized only)

- **GD-030** Detent clicks: short sine bursts (~5ms) via OscillatorNode/GainNode, triggered on 10°/5-unit dial intervals. Haptic pulse on supporting mobile browsers.
- **GD-031** Probe echo sonification: two oscillators (player fundamental vs target fundamental) rendered simultaneously for 3s so beat frequency is audible; beat rate maps to total error. This is the **by-ear mode** foundation — the game must be fully solvable by audio alone on Mon–Fri policies.
- **GD-032** Collective hum: an ambient drone on the title/lock screen whose richness (number of partials, consonance) maps to the fraction of today's players who have solved. Data source: one canister counter (§3.4).
- **GD-033** iOS Safari AudioContext unlock: the game opens on a "grip the handle" splash interaction that both initializes audio and sets the scene. No autoplay assumptions anywhere.
- **GD-034** Full mute toggle, persisted. The game must remain solvable silent on Mon–Fri (ghost carries the signal); Sat–Sun aggregate play is audio-independent by construction.

### 2.5 The Relic (vault payoff)

- **GD-040** On solve, the vault opens (weighty ≥1.5s animation: bolts retract, door swings) revealing the day's Relic: a deterministic, seed-generated SVG artifact (symmetry group, palette, and geometry derived from the seed; fidelity tier per GD-014).
- **GD-041** Relics collect in a local gallery (local storage). Linking Internet Identity syncs the gallery on-chain. On-chain minting and public display beyond sync is v2.
- **GD-042** The Relic generator is pure code — no curated assets, no manual content. Generator quality bar: 30 consecutive seeds produce artifacts a human juror rates "distinct and displayable" ≥90% of the time.

### 2.6 Streaks, share, stats

- **GD-050** Share artifact: header line (`TUMBLER #214 · 3/6 · streak 12`) plus one emoji row per probe. Mon–Fri rows encode per-dial closeness (green/yellow/red squares per dial); Sat–Sun rows encode resonance band (single colored square + count). Copy-to-clipboard, no spoilers.
- **GD-051** Streaks are local-first; linking II merges local history to the identity (union, never loss). An unsolved-but-completed day (all 6 probes used) preserves the streak; a skipped day breaks it. One "lockpick" streak-repair token earned per 7 consecutive solves (config-flagged; cut if it complicates M1).
- **GD-052** Post-solve stats: probes-used percentile vs. today's world (from canister aggregate), personal history sparkline.

### 2.7 Practice mode

- **GD-060** Infinite locks from local seeds, fully offline, any difficulty policy selectable, optional training wheels. No streaks, no share grid, no Relics (practice must not cannibalize the daily's scarcity).

### 2.8 Accessibility (council blind spot — treated as requirements)

- **GD-070** No information is conveyed by color alone: feedback chips pair color with shape (filled/half/empty glyphs); colorblind-safe palette.
- **GD-071** By-ear mode is a first-class alternative channel (GD-031), and the ghost is a first-class visual alternative to audio — either sense alone suffices Mon–Fri.
- **GD-072** Reduced-motion setting: ghost renders statically, vault animation shortens, detents become haptic/visual ticks.
- **GD-073** All controls keyboard-operable; dials adjustable via arrow keys with the same detent feedback.

---

## 3. Architecture

### 3.1 Components

```
┌──────────────────────────────────────────────────────────────┐
│ CLIENT — Quasar (Vue 3) SPA on ICP asset canister             │
│  • Entire game engine: waveform render (SVG), error ghost,   │
│    probe logic, feedback policies, Relic generator,          │
│    Web Audio synth, share grid, local storage                │
│  • Works offline after first load (except daily salt fetch)  │
└──────────────┬───────────────────────────────────────────────┘
               │ @dfinity/agent (query + occasional update)
┌──────────────▼───────────────────────────────────────────────┐
│ GAME CANISTER — PYRE (Python) on ICP                          │
│  • Daily epoch: salt reveal at 00:00 UTC (canister timer)    │
│  • Solve counter + probe-count histogram (the hum, stats)    │
│  • Result submission + transcript verification               │
│  • Streak/gallery sync (II-linked), leagues, First Crack     │
└──────────────────────────────────────────────────────────────┘
```

- **AR-001** There is no LLM, no external API, no third component. The trust and cost story is: static client + one small canister.

### 3.2 Seed & determinism

- **AR-010** Daily seed = `SHA-256(date_utc || daily_salt)`. The `daily_salt` is generated and revealed by the canister at 00:00 UTC via canister timer, preventing precomputation of future locks. Clients fetch `get_epoch()` once at open (day index, salt, solve stats) and can then play the whole day offline.
- **AR-011** Target parameters, frequency ratios, feedback policy, Relic geometry — all derive from the seed through one shared deterministic pipeline.
- **AR-012** **Cross-language parity is a hard requirement**: the JS (client) and Python (canister) implementations of PRNG → target derivation → resonance formula must be bit-identical. Deliverable: a shared test-vector file (≥200 seeds with expected targets, resonance values for sample probes, and Relic geometry hashes) run in both CI suites. Any divergence is a release blocker.
- **AR-013** Trust decision, stated plainly: the client knows the target at runtime (it must, to render the ghost instantly and work offline). A determined user can extract the day's combination. This is accepted. Mitigations are social-layer-side (AR-030), not DRM. Do not spend effort obfuscating the client.

### 3.3 Canister interface (v1)

```
get_epoch() -> { day_index, daily_salt, solves_today, players_today,
                 probe_histogram[6], policy_version }        (query)
probe_ping(day_index, probe_no, dial_state_hash) -> ack      (update; ranked play only)
submit_result(day_index, transcript, ii_or_anon_id) -> {
                 accepted, percentile, verified }             (update)
link_identity(local_history) -> merged_state                  (update; II)
create_league(name) -> league_code                            (update; II)
join_league(code) / get_league(code) -> members' daily results
get_first_crack(day_index) -> { principal_name, time, probes } (query)
```

- **AR-020** A transcript is the ordered list of probe dial-states + client timestamps. The canister recomputes the target from the seed and verifies: (a) every reported feedback is consistent, (b) the final probe is within tolerance, (c) probe count ≤ 6, (d) minimum plausible duration heuristic (config).
- **AR-021** Casual play never calls `probe_ping` — the daily works with zero update calls (submit_result optional, needed only for percentile/streak sync). Sub-3-minute ritual is never gated on chain latency.
- **AR-022** Ranked play (global boards, First Crack) requires: II login, `probe_ping` per probe (giving canister-observed ordering and timing), and a verified transcript. Six update calls at ~1s each, each triggered by a deliberate button press, is acceptable latency by design.

### 3.4 Social layer

- **AR-030** **Leagues first.** A league is a named group joined by short code; the league board shows members' daily grids and streaks. Bots have no incentive in a friends board — this is the primary integrity strategy.
- **AR-031** **First Crack**: the first verified ranked solve after 00:00 UTC gets the day's lock permanently engraved with their chosen handle (Hall of Locks page, query-served). Eligibility: AR-022 requirements + plausibility checks. Global integrity is best-effort; the spec explicitly accepts that a sophisticated actor can win it and chooses not to arms-race.
- **AR-032** The collective hum and percentile stats read only aggregate counters — no PII, anonymous by default. `players_today` increments on first `get_epoch` per anon id per day (client-generated, resettable).

### 3.5 Client engine notes

- **AR-040** Waveform + ghost rendered as two SVG paths, ≤500 points each, updated via requestAnimationFrame; no SVG filters, no shadows. Performance budget: 60fps on a mid-tier 2023 phone; automated perf check in CI via headless trace on throttled profile.
- **AR-041** Bundle budget: ≤150KB gzipped total (no fonts beyond system, no images, no audio files). Relic generator and synth are code.
- **AR-042** All persistent client state (streaks, gallery, settings, anon id) in local storage with a single versioned schema and migration function.
- **AR-043** PWA manifest + service worker so the daily ritual survives flaky connections; the only network-required step is the day's `get_epoch`, cached until UTC midnight.

---

## 4. Non-Functional Requirements

- **NFR-001** Open-to-first-dial-turn ≤2s on repeat visits (PWA cache). Probe feedback renders in ≤100ms (client-local).
- **NFR-002** Ops cost: one canister; cycle budget with alert monitoring; target well under $10/month at 100k DAU (all reads are queries; updates only from ranked players and result submissions).
- **NFR-003** Privacy: anonymous by default; II only for ranked/sync; no analytics beyond the canister's aggregate counters in v1.
- **NFR-004** Availability: a canister outage degrades to practice mode + cached daily, never a broken page.
- **NFR-005** All difficulty/tuning values (dial counts, tolerances, policy table, streak rules) live in a versioned config the canister serves, so tuning never requires a client redeploy.

## 5. Milestones & Acceptance Criteria

**M0 — The Feel Test (go/no-go gate, ~1 day)**
Local-only prototype: dials, live waveform, detent clicks, probe loop with error ghost (Mon policy), win state with placeholder vault animation. No canister, no share, no Relic.
*Accept:* an uncoached playtester solves a 3-dial Mon-policy lock within 6 probes without arrows, and describes the experience positively. If intrinsic feedback fails this test, STOP and re-convene design — do not proceed to M1 by adding arrows back.

**M1 — The Daily (MVP)**
Canister epoch service (salt reveal, counters), full weekly feedback policy table, share grid, local streaks, Relic generator + gallery, practice mode + tutorial, audio splash/unlock, PWA shell, parity test suite (AR-012).
*Accept:* complete daily ritual on a physical mid-tier phone in under 3 minutes including share; same seed produces identical targets and Relics in JS and Python; Sunday policy playtests as solvable-but-spicy.

**M2 — The World**
Collective hum wired to live counters, world percentile, leagues (create/join/board), II linking with history merge.
*Accept:* two devices in one league see each other's grids within 10s of submission; hum audibly differs between low-solve and high-solve states.

**M3 — The Hall**
Ranked play: probe pings, transcript verification, First Crack + Hall of Locks page, plausibility heuristics, streak-repair token (if kept), accessibility audit against §2.8.
*Accept:* a forged transcript (wrong feedback values) is rejected; a legitimate ranked solve lands in the Hall; axe-core a11y scan passes with no critical issues.

**M4 — Polish & v2 experiments (post-launch)**
Relic on-chain minting, coupled-dial config experiment, seasonal palette rotation for Relics, share-image rendering.

## 6. Foreman Epic Seed List

1. **EPIC: Deterministic core** — shared PRNG/target/resonance pipeline in JS + Python, test-vector suite, versioned tuning config (M0–M1).
2. **EPIC: Instrument & juice** — SVG waveform/ghost renderer, dial controls with detents, Web Audio synth (clicks, probe echo, hum), vault animation (M0–M1).
3. **EPIC: Daily loop** — probe state machine, weekly feedback policies, share grid, streaks, tutorial + practice (M1).
4. **EPIC: Relic generator** — seed→SVG artifact pipeline, fidelity tiers, gallery + storage schema (M1).
5. **EPIC: Epoch canister** — PYRE canister with salt timer, counters, config service, PWA/offline behavior (M1).
6. **EPIC: Social** — leagues, II linking + merge, percentile/hum wiring (M2).
7. **EPIC: Ranked integrity** — probe pings, transcript verification, First Crack, Hall of Locks (M3).
8. **EPIC: Accessibility & perf hardening** — §2.8 requirements, 60fps budget enforcement, reduced motion (M1–M3).

## 7. Open Questions

- **OQ-1** Final name: Tumbler vs. alternatives (Lockle, Vault, Resonant). Domain/handle availability check needed.
- **OQ-2** Exact tuning: tolerance ramp, ghost fade time (Thu–Fri), Sunday resonance-only solvability — set via M1 playtests; spec values are starting points.
- **OQ-3** Streak-repair "lockpick" token: keep (retention) or cut (purity/simplicity)?
- **OQ-4** Relic aesthetic direction for the generator (instrument-brass vs. neon-geometric vs. seasonal) — worth a quick moodboard pass before EPIC 4.
- **OQ-5** FRANKLIN branding: is the vault canonically FRANKLIN (ties the SPT universe together) or unnamed? Zero gameplay impact; affects title screen + Hall copy only.
- **OQ-6** Anti-abuse on league names/handles (the only free-text in the product): profanity filter list vs. curated handle parts. Recommend curated parts (adjective+noun picker) to keep the zero-moderation guarantee.

## Appendix A — Council decisions log (for Foreman context)

| Decision | Source | Status |
|---|---|---|
| Delete directional arrows from daily play | Chairman override, Devil's Advocate, Operator | Adopted (GD-021) |
| Error-ghost as primary probe feedback | Visionary (snapshot/error-wave), Claude synthesis | Adopted (GD-020) |
| Weekly feedback degradation ramp | Claude synthesis bridging Domain Expert vs. Devil's Advocate | Adopted (§2.3) |
| Detent clicks / heavy interaction | Operator, Devil's Advocate | Adopted (GD-010, GD-030) |
| Procedural SVG Relic payoff | Operator, Domain Expert (cautionary zone) | Adopted (§2.5) |
| Collective hum from solve counter | Visionary (reduced scope) | Adopted (GD-032) |
| "First Crack picks the day's aesthetic filter" | Visionary | Rejected (griefable, adds config surface) |
| Aggregate-only feedback every day | Domain Expert, Red Team | Rejected for Mon–Fri; adopted for Sat–Sun |
| Cross-dial coupling | Red Team, Domain Expert | Deferred to v2 config experiment (GD-004) |
| On-chain per-interaction validation | Red Team concern | Rejected; probe-gated ranked pings only (AR-021/022) |
| No WebGL / no SVG filters / no MP3s / no lore / no PvP | Unanimous + Chairman blind-spot note | Adopted (§1.3) |
