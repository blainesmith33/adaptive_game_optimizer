# Game Runtime Intelligence (GRI)

> Human-governed computational performance intelligence for game execution environments.

**Repository:** Adaptive Game Optimizer (ADO) · **Phase:** Architecture and governance design · **Reviewed:** 2026-12-08

GRI is a proposed AI-assisted, hardware-aware platform for observing, characterizing, diagnosing and optimizing game performance through controlled experimentation, comprehensive telemetry, explainable reasoning and reproducible evidence-bound artifacts.

**Implementation status:** This repository contains design documentation and historical conversations, not executable software. No benchmark results, validated profiles or performance improvements have been demonstrated. See [PROJECT_STATUS.md](PROJECT_STATUS.md).

## Mission

Rather than asking which graphics preset is best, GRI asks:

> Given this exact hardware, game, content, runtime and user objective, what is the highest-quality gameplay experience that can be achieved and reproducibly validated?

Generic presets obscure differences in drivers, compatibility layers, content, thermal state and display configuration. Average FPS alone can conceal stutter and poor frame delivery. GRI treats optimization as an experimental engineering problem, not a settings recommendation exercise.

Skyrim is the initial reference workload, not the architectural boundary. The Steam Deck OLED is the first authoritative platform, not the permanent hardware limit.

## Architectural identity

Four complementary responsibilities define the system:

| Responsibility | Purpose |
| --- | --- |
| Scientific instrument | Controlled workloads, measurement, repeated experiments and statistical validation |
| Diagnostic intelligence | Interpret observations, characterize resource pressure and generate competing bottleneck hypotheses |
| Optimization engine | Propose bounded interventions, explain tradeoffs and evaluate results against user intent |
| Governance platform | Enforce human authority, evidence provenance, applicability and canonical artifact lifecycle |

Optimization spans the entire hardware/runtime/game envelope: physical CPU/GPU/memory/power/thermals, OS and drivers, Proton and launch options, Gamescope/display/scaling/frame caps, game configuration and installed content.

The conceptual architecture has a generalizable foundation (environment identity, telemetry, diagnosis, experimentation, validation, governance and artifacts) and a game-specific application layer (capability models, gameplay routes, content identity, visual objectives and interactive assistance). This is a proposed logical separation, not an approved module layout or a commitment to build a separate product.

## Architectural invariants

- Explicit human approval is required for every optimization action, including experimental changes and profile activation.
- Predictions and hypotheses must remain distinguishable from observations and measured results.
- Authoritative conclusions require controlled validation; human approval alone cannot establish scientific validity.
- Evidence must be traceable to the environment, configuration and protocol that produced it.
- Profile authority does not automatically transfer across changed hardware, runtime or content environments.
- Preserve raw evidence, unsuccessful experiments and outliers; exclusions require predefined objective rules.
- Canonical human-readable artifacts, not AI conversations or database indexes, are the source of profile authority.
- Interactive observations remain advisory until formally validated.
- Unsupported or excluded changes must not be executed; no hidden or autonomous retuning.
- Initial execution scope is narrow while identity and capability schemas must accommodate future hardware and games.

These consolidate established design principles; exact enforcement contracts remain to be specified.

## Evidence and authority

Technical knowledge informs hypotheses. Observations may support or challenge them. Controlled experiments produce evidence; defined acceptance criteria determine validation; explicit human approval establishes authorized profile status. These are distinct stages, not interchangeable confidence labels.

```mermaid
flowchart TD
    K[Technical knowledge and observations] --> H[Hypothesis and proposed experiment]
    H --> A{Human authorizes experiment?}
    A -->|No| R[Retain proposal without execution]
    A -->|Yes| E[Controlled experiment and raw evidence]
    E --> V{Acceptance criteria met?}
    V -->|No| F[Retain failed evidence and reconsider]
    V -->|Yes| P{Human approves profile?}
    P -->|Yes| C[Canonical validated profile]
    P -->|No| D[Retain validated candidate without authority]
    C --> X[Separate approval for activation]
```

The proposed architecture separates AI reasoning from deterministic enforcement. AI interprets observations, generates hypotheses, prioritizes experiments and explains tradeoffs. Deterministic components should verify evidence integrity, schema validity, authorization, execution boundaries, acceptance criteria and audit records. The AI must not authorize its own actions. This separation is a design refinement; concrete interfaces and implementation remain open.

## Initial authoritative scope (v0)

- Hardware: Steam Deck OLED only.
- Game: The Elder Scrolls V: Skyrim Special Edition.
- Power: plugged-in benchmarking; record actual conditions for both targets.

| Target | Mode | Output | Refresh | FPS objective | Frame budget |
| --- | --- | --- | --- | --- | --- |
| A | Handheld Gaming Mode | Native 1280×800 | 90 Hz | 45 | 22.22 ms |
| B | Docked Desktop Mode | 2560×1440 | 120 Hz | 40 | 25 ms |

These are objectives, not measured outcomes. Ideal fixed-refresh cadence is two refresh intervals per frame for A and three for B; actual delivery must be measured. FSR is a candidate for docked scaling; XeSS only if supported by the actual runtime.

Smoothness, consistent frametimes, pacing, stutter and 1% lows take precedence over visual fidelity. Maximize visual quality within the accepted smoothness envelope, not average FPS indiscriminately. Exact objective function, thresholds and visual evaluation remain open.

### Independent content domains

Native baseline: Skyrim SE plus official expansions only; exclude Creation Club, community mods, SKSE, ENB/ReShade and additional frameworks.

Personalized baseline: actual installed content, Creation Club, mods, load order, INI and runtime configuration. Authority is limited to the exact validated snapshot; changes require revalidation.

The two display targets and two content baselines form four independent validation domains. Evidence in one does not automatically validate another.

## Logical subsystems

These are responsibilities, not existing executable modules.

| Subsystem | Intended contract |
| --- | --- |
| Environment identity | Capture hardware, runtime and content identity and distinguish static characteristics, configured policies and dynamic observations |
| Game capability model | Describe supported settings, valid values, dependencies, affected subsystems, application mechanisms and restart requirements |
| Benchmark orchestration | Execute approved controlled workloads with versioned saves, routes and protocol metadata |
| Telemetry and evidence | Preserve raw logs, normalize measurements, aggregate runs and maintain provenance |
| Optimization reasoning | Diagnose plausible bottlenecks, generate bounded candidates and explain uncertainty |
| User intent | Represent objectives and tradeoffs as measurable constraints |
| Governance and reproducibility | Enforce approval, applicability, validation, audit and recovery boundaries |
| Profile artifacts | Persist evidence-bound configurations and authority state |

Environment identity should capture CPU/GPU models, RAM/shared memory/VRAM, storage where relevant, OS/kernel/drivers, game build, Proton, Gamescope, display/dock state, power and clock policies, content/load order and configuration. Exact fingerprints and equivalence rules remain open.

## Scientific benchmark methodology

Start with a fixed manual route; Whiterun exterior plus an interior transition is proposed, not finalized. Include combat to expose AI, animation, scripting and particle workloads. Use dedicated versioned benchmark saves for authoritative experiments; real gameplay saves provide advisory evidence only.

Control starting save, route, weather, time of day, player position/loadout, companions, enemy composition and combat triggers where practical. Hold graphics, runtime, OS, Proton and content constant within each repeated-run set except the explicitly tested intervention. Record power and thermal conditions.

Statistical determinism is the selected policy: at least three runs per configuration, median-based aggregation, retained outliers and predefined rejection criteria. Frame-perfect replay is not required. Three runs are a minimum, not proof of sufficient confidence. A 10–15 minute effective validation window was suggested but not finalized. Warm-up, thermal equilibrium, route duration, sampling, variance and acceptance rules remain open. Scripted replay and multi-zone suites are future extensions.

## Telemetry and evidence

Full hardware/runtime telemetry is required from the outset.

| Domain | Intended measurements |
| --- | --- |
| Performance | Raw frametimes, average FPS, 1% lows, pacing, variance and stutter events |
| Hardware | CPU/GPU utilization and clocks, temperatures, throttling indicators, power, RAM and VRAM |
| Runtime | OS/driver/Proton/Gamescope versions, settings, refresh, frame caps, TDP/GPU policies and scaling |

MangoHud with Gamescope-aware logging is the proposed capture path. Verify metric availability, sampling, synchronization and fidelity on actual hardware in both modes. Standardize 1% lows and stutter definitions before comparing results. Preserve raw logs alongside derived summaries. Battery drain, battery health, fan acoustics and instrumented input latency are deferred.

## Diagnostic and optimization intelligence

Resource utilization is evidence, not a complete diagnosis. A saturated GPU may suggest graphics pressure; low aggregate CPU utilization does not rule out a saturated critical thread. Memory, bandwidth, power, thermals, runtime overhead and engine constraints can coexist. Relieving one bottleneck may expose another.

Generate testable hypotheses and use controlled interventions to distinguish explanations. Prefer bounded rule-based heuristic exploration initially rather than exhaustive combinatorial search; the exact search strategy is proposed, not finalized.

Each candidate should explain the proposed change, affected subsystem, rationale, expected impact, visual tradeoff, available evidence, confidence and validation plan. Estimated gains must never be presented as measured improvements. Preserve negative results for future reasoning.

## Human governance and execution

All tiers require explicit approval. Proposed execution boundaries:

| Tier | Scope |
| --- | --- |
| 1 — ordinary | Refresh, frame cap, resolution, scaling and in-game settings |
| 2 — controlled | Evidence-required TDP limits, manual GPU clocks, Proton selection, launch options and INI edits |
| 3 — excluded from v0 | BIOS changes, overclocking, undervolting, kernel modifications, risky system hacks and automatic mod installation/removal |

Approval must be specific to the proposed action. Supported execution, restart requirements, audit records and rollback behavior must be specified before implementation. No autonomous optimization or invisible configuration changes.

### Two operational modes

**Authoritative offline benchmarking:** controlled saves, routes, repeated experiments and defined acceptance criteria produce candidates for authoritative profiles.

**Interactive runtime assistance:** observe actual gameplay, identify an opportunity, explain a specific change and its tradeoffs, request approval, apply only the supported approved change and evaluate the outcome. Restart-required changes must not be represented as live-applicable. Session results remain advisory until formally validated.

The system may be adaptive without being autonomous.

## Canonical optimization artifacts

Profiles are human-readable JSON documents binding:

- Hardware, runtime and content identities and applicability boundaries.
- User intent, benchmark protocol/version, save and route identity.
- Tested configuration and raw evidence references, telemetry summaries and validation results.
- Human approval state and deterministic identifiers/hashes.

Candidate status, experimental authorization, validation, profile approval and activation are distinct concepts. Exact lifecycle transitions, canonical serialization, hash algorithms, field inclusion, audit and recovery contracts remain to be specified. A deterministic identifier does not itself establish validity or authorization.

An optional SQLite index may support search, comparison and analysis, but must remain derived and non-authoritative. Changed environments require revalidation; historical profiles may still be useful as advisory evidence.

## Cross-hardware intelligence and future direction

The Dell XPS 13 9360 is a deferred experimental comparative node, not an authoritative v0 platform. Compare responses to interventions and bottleneck pressure rather than absolute FPS. Its evidence cannot validate Steam Deck profiles. Multi-hardware schemas are required from the outset, but XPS execution is deferred.

Future directions include additional games and operating systems, hardware capability modeling, comparative telemetry, regression analysis, community profile discovery and additional intent classes (cinematic, balanced, smoothness, battery saver and thermal quiet). Each requires its own evidence and validation rules.

The Local AI Capabilities discussions identify potential reuse of the generalizable foundation in computer diagnostics, bottleneck analysis and before/after repair verification. These are opportunities, not implemented integrations or a change to v0 scope. Knowledge retrieval could eventually inform reasoning, but no RAG architecture, AI provider or external project dependency has been selected.

## Proposed development sequence

1. Specify versioned identity, game capability, benchmark, telemetry, governance and profile contracts.
2. Finalize route, save, combat, duration, warm-up, outlier rules, acceptance metrics and visual evaluation.
3. Prototype read-only environment capture and telemetry ingestion; verify metric availability.
4. Establish repeatable native baselines for both targets, then independently validate personalized baselines.
5. Implement bounded reasoning, approval enforcement, auditable execution and rollback; validate candidates and persist artifacts.
6. Add interactive advisory operation after the controlled evidence path is reliable.
7. Defer XPS execution, additional games and diagnostic integrations until the foundation is validated.

This is a proposed roadmap, not completed work or a locked implementation schedule.

## Documentation and provenance

- [PROJECT_STATUS.md](PROJECT_STATUS.md): current maturity, established decisions and unresolved specifications.
- [extracted_chats/](extracted_chats/): historical design provenance. Skyrim Optimization Strategy is the primary design record; Local AI Capabilities and its continuation supply broader application context. Raw JSON companions are archival exports.

As formal specifications mature, dedicated architecture, governance, benchmark, telemetry, artifact, design-decision and roadmap documents may be introduced under `docs/`. They do not yet exist; this README remains the architectural overview.

The repository currently contains no executable source, tests, benchmark evidence or validated profiles.

## License

License to be determined.
