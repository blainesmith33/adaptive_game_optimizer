# Game Runtime Intelligence (GRI)

> AI-assisted benchmarking, telemetry, and evidence-driven optimization platform for reproducible game performance across governed hardware and runtime environments.

---

> **Canonical repository status (2026-12-08):** This branch currently contains documentation only. The capabilities described below are design targets, not verified executable features in this repository.

# Overview

Game Runtime Intelligence (GRI) is an AI-assisted optimization platform designed to scientifically analyze, benchmark, optimize, validate, and govern game performance across specific hardware and software environments.

Unlike traditional optimization tools that rely on generic presets or community recommendations, GRI produces evidence-backed optimization profiles tailored to precisely defined runtime environments.

Every recommendation is supported by benchmark evidence, comprehensive telemetry, statistical validation, and explicit human approval before becoming an authoritative optimization profile.

The project is designed around the philosophy that optimization should be transparent, reproducible, explainable, and governed—not automated without oversight.

---

# Project Goals

GRI aims to answer a fundamentally different question than traditional optimization utilities.

Instead of asking:

> "What graphics settings should I use?"

GRI asks:

> "Given this exact hardware, software, runtime configuration, and optimization objective, what combination of settings provides the highest validated visual quality while maintaining the desired gameplay experience?"

The objective is not simply to maximize FPS.

The objective is to maximize the overall gameplay experience using measurable evidence and reproducible benchmarking.

---

# Initial Scope

Version 0 focuses on a single authoritative platform.

## Primary Hardware

- Steam Deck OLED

## Primary Game

- The Elder Scrolls V: Skyrim Special Edition

## Runtime Targets

### Gaming Mode

- Native 1280×800
- 90 Hz refresh rate
- 45 FPS performance target
- Plugged-in benchmarking
- Smoothness prioritized over raw frame rate

### Desktop Mode

- Docked Steam Deck OLED
- 2560×1440 output
- 120 Hz display
- 40 FPS performance target
- FSR available when beneficial
- Visual quality maximized while preserving stable frame pacing

Although Skyrim serves as the initial implementation target, the architecture is intentionally designed to support additional games and hardware platforms in the future.

---

# Core Features

## Controlled Benchmarking

GRI performs benchmarking using controlled gameplay rather than synthetic benchmarks.

Authoritative benchmark runs use:

- Dedicated benchmark save files
- Fixed benchmark routes
- Controlled environmental conditions
- Controlled combat encounters
- Multiple benchmark runs with statistical aggregation

---

## Comprehensive Telemetry

The system captures detailed runtime telemetry including:

### Performance Metrics

- Average FPS
- 1% lows
- Frame pacing
- Frametime consistency
- Stutter frequency

### Hardware Metrics

- CPU utilization
- GPU utilization
- CPU frequency
- GPU frequency
- Temperatures
- Power consumption
- Memory usage
- VRAM usage
- Thermal behavior

### Runtime Metrics

- SteamOS version
- Proton version
- Gamescope configuration
- Refresh configuration
- Graphics settings
- Runtime parameters

---

## Optimization Engine

The optimization engine evaluates:

- Graphics settings
- Runtime configuration
- Steam Deck settings
- Gamescope configuration
- Proton configuration
- Launch options
- Skyrim INI settings
- Hardware policies

Rather than applying generic presets, GRI generates evidence-backed optimization profiles based upon observed hardware behavior.

---

## Explainable Recommendations

Every recommendation includes:

- Expected performance impact
- Visual tradeoffs
- Supporting benchmark evidence
- Confidence level
- Reasoning behind the recommendation

Optimization decisions are fully transparent and reproducible.

---

# Human Governance

One of the core principles of GRI is maintaining complete human authority.

The AI may:

- Observe
- Benchmark
- Analyze
- Compare
- Recommend
- Explain
- Validate

The AI may **not**:

- Apply settings without explicit human approval
- Modify runtime configuration without approval
- Perform autonomous optimization
- Replace authoritative profiles without authorization

Every optimization action requires explicit human approval.

---

# Optimization Profiles

Successful optimizations become authoritative profile artifacts.

Each profile contains:

- Hardware identity
- Runtime environment
- Benchmark metadata
- Graphics configuration
- Runtime configuration
- Telemetry summaries
- Validation evidence
- Human approval state
- Deterministic identifiers

Profiles are stored as human-readable JSON documents to ensure transparency, portability, and long-term reproducibility.

Future versions may include an indexing database for searching and comparison while maintaining JSON artifacts as the authoritative source.

---

# Content Baselines

GRI supports independent optimization domains.

## Native Baseline

Authoritative benchmark environment containing:

- Skyrim Special Edition
- Official DLC
- No Creation Club content
- No community modifications

This provides a controlled reference environment.

## Personalized Baseline

Authoritative profiles generated using an individual's actual game installation.

May include:

- Creation Club content
- Community mods
- Custom INI configuration
- Custom runtime configuration

These profiles remain authoritative only for the validated content snapshot.

---

# Design Principles

GRI is built around several guiding principles:

- Evidence over assumptions
- Benchmark before optimization
- Explain every recommendation
- Human approval before execution
- Reproducible results
- Transparent profile artifacts
- Hardware-aware optimization
- Runtime-aware reasoning
- Scientific validation over anecdotal tuning

---

# Future Direction

Although Version 0 focuses on Skyrim Special Edition running on the Steam Deck OLED, the architecture is intended to evolve into a generalized optimization governance platform capable of supporting:

- Additional games
- Additional hardware platforms
- Cross-hardware comparison
- Community profile sharing
- Hardware capability modeling
- AI-assisted benchmarking
- Adaptive optimization recommendations
- Comparative telemetry analysis
- Runtime intelligence across multiple operating systems

---

# Repository Status

**Current Phase**

Architecture & Governance Design

Current work focuses on defining:

- System architecture
- Benchmark methodology
- Telemetry model
- Optimization governance
- Profile artifact format
- Validation framework
- Human approval workflow

Implementation begins only after the architectural foundation has been fully specified.

## Detailed v0 architecture and governance

The repository is named `adaptive_game_optimizer`; Game Runtime Intelligence (GRI) is the project identity used in the canonical README. ADO is an alternate project label, not a separate implemented component.

### System boundaries and components

The design separates hardware identity, game capability/settings schema, telemetry and benchmark capture, optimization reasoning, profile artifacts, user intent, and governance/reproducibility. These are planned components, not existing modules. The hardware/runtime/game combination is the unit of optimization. Capture CPU/GPU models, RAM and shared/VRAM characteristics, OS/kernel, driver stack, game build, Proton, Gamescope, display/dock state, content/load order, and runtime policies. Schemas should accommodate multiple hardware platforms without expanding v0 execution scope.

The Steam Deck OLED is the sole authoritative v0 hardware. The Dell XPS 13 9360 is a deferred experimental comparative node: compare responses to settings and bottleneck pressure, not absolute FPS. Its evidence cannot validate Steam Deck profiles. No XPS execution support is required in v0.

### Benchmark protocol

Start with a single fixed manual route; Whiterun exterior plus interior transition was proposed, with exact route and combat trigger still to be specified. Combat is included to capture real AI, animation, particle and scripting pressure. Use versioned dedicated benchmark saves for authoritative testing; real gameplay saves are advisory only. Control route, save, weather, time of day, player position/loadout, companions, enemy composition and combat triggers where practical. Hold graphics, runtime, OS, Proton and content state constant within a repeated-run set. Frame-perfect replay is not required; multi-zone suites and scripted replay are future extensions.

Statistical determinism is the selected policy: at least three runs per configuration, median-based aggregation rather than best-run selection, with outliers retained and evidence-bound. Define objective rejection criteria before excluding runs from scoring. A 10–15 minute effective validation window was suggested, not finalized; warm-up, thermal equilibrium, duration, sampling and acceptance thresholds remain open. Plugged-in testing is the baseline; document power conditions for both display targets.

### Telemetry and objective

Full hardware/runtime telemetry is required from the outset. Capture raw frametimes, average FPS, 1% lows, pacing/variance, stutter events, CPU/GPU utilization and clocks, temperatures, throttling indicators, power, RAM/VRAM, refresh, TDP/GPU policies and scaling state. MangoHud with Gamescope-aware logging is the proposed capture path; availability and fidelity of each metric must be tested. Battery drain, battery health, fan acoustics and instrumented input latency are deferred.

Smoothness is the primary objective; maximize visual fidelity only within the accepted smoothness envelope. The handheld 45 FPS target implies about 22.22 ms per frame; docked 40 FPS implies 25 ms. These are target budgets, not measured outcomes. FSR is a candidate; XeSS may be evaluated only if supported by the actual runtime. Define visual assessment, stutter thresholds and statistical acceptance rules before claiming a validated improvement.

### Runtime authority and interactive operation

All changes require explicit human approval, including experimental changes before benchmarking and final profile activation. Proposed safety tiers:

- Tier 1: refresh, frame cap, resolution, scaling and in-game settings.
- Tier 2: evidence-required TDP limits, GPU clocks, Proton selection, launch options and INI edits.
- Tier 3: excluded from v0 — BIOS changes, overclocking, undervolting, kernel modifications, risky system hacks and automatic mod installation/removal.

Two modes are intended: controlled offline benchmarking for authoritative profiles, and interactive runtime assistance for session-scoped advice. In the latter, the AI observes, proposes a specific change with rationale and tradeoffs, requests approval, applies only the approved supported change, and evaluates the outcome. Restart-required changes must not be represented as live-applicable. Interactive results remain advisory until formally validated. No hidden or continuous autonomous retuning is allowed. The earlier blanket prohibition on applying settings is understood as a prohibition on unapproved execution, not on explicitly authorized orchestration.

### Profile authority and search

Maintain independent native (base game plus official expansions only; no Creation Club, community mods, SKSE, ENB/ReShade or additional frameworks) and personalized content snapshots. Bind personalized authority to exact installed content, load order and runtime configuration. A changed snapshot requires revalidation rather than automatic transfer of authority.

Canonical human-readable JSON artifacts should bind hardware/runtime/content identity, benchmark version, settings, intent, raw evidence references, telemetry summaries, validation results, approval state and deterministic identifiers/hashes. Candidate profiles remain advisory until evidence, validation and explicit approval are complete. An optional SQLite index may support discovery and comparisons but is never the source of authority. Canonical serialization, hashing and approval/audit contracts remain to be specified.

The proposed v0 search strategy is bounded, rule-based heuristic exploration under human approval, not autonomous combinatorial optimization. Explain expected impact, affected subsystem, tradeoffs, evidence and confidence; distinguish predictions from measured results. More advanced search and user-intent classes (cinematic, balanced, smoothness, battery saver, thermal quiet) are future possibilities.

### Broader applications

The Local AI Capabilities discussions identify potential reuse of GRI's hardware-aware benchmarking and evidence methodology in an AI computer diagnostician, bottleneck analysis and before/after repair verification. These are portfolio-level opportunities, not implemented integrations or a change to the Skyrim v0 scope. No local/cloud AI provider or external project dependency has been selected for GRI.

## Development sequence

1. Specify versioned hardware/runtime/content, game capability, benchmark, telemetry and profile contracts.
2. Finalize the route, save states, combat trigger, run duration, warm-up, outlier policy, acceptance metrics and visual evaluation.
3. Prototype read-only environment capture and MangoHud/Gamescope evidence ingestion; verify metric availability on the Deck.
4. Establish repeatable native baselines for both display targets, then independently validate personalized baselines.
5. Implement bounded candidate reasoning, explicit approval and auditable execution/rollback boundaries; validate candidate profiles and persist canonical artifacts.
6. Add interactive advisory operation after the controlled evidence path is reliable; defer XPS execution and broader platform integrations.

This sequence is a proposed implementation roadmap, not a claim of completed work. See [PROJECT_STATUS.md](PROJECT_STATUS.md) for current verification and open work.

## Historical sources

The three human-visible conversation exports in [extracted_chats/](extracted_chats/) provide design history. Skyrim Optimization Strategy is the primary design record; Local AI Capabilities and its continuation provide portfolio/application context. Raw JSON companions are archival exports. The canonical repository currently contains documentation and conversation archives only, with no executable source, benchmark evidence, tests or validated profiles.


---

# License

License to be determined.
