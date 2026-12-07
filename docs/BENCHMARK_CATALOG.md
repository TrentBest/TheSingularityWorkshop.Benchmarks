# Benchmark catalog and evidence contract

This is the cross-repository registry for measurable performance behavior in The Singularity Workshop. **Registered** means a harness/workload is known; it does not imply complete coverage, a current baseline, or an active regression gate.

## 1. Permanent identities

Use stable semantic IDs, not method names or parameter values. Recommended prefixes: FSM (runtime), COS (composition/orchestration), SER (serialization), GUI, REN (Renderer), VIS (Visualization), DW (DataWarehouse), PHY (Physics), GES (Gestures), HAI (HeadlessAi), MBD (MicroBundleDomain), NN (NeuralNetworks), and SYS (cross-domain). Never reuse an ID for a different operation. Preserve IDs across implementation refactors when semantics remain equivalent. Retire explicitly with a reason; retain history. Parameter dimensions belong in result metadata.

## 2. Required run provenance

Record:
- Benchmark ID, semantic description, timed-region definition, workload parameters and fixture/input distribution.
- Harness repository + exact commit; catalog revision; source repository + exact commit, or package ID/version.
- Explicit lane: `published-package`, `development-source`, or another named build mode.
- Runner/BenchmarkDotNet version, SDK, target framework, runtime, configuration and command/filter.
- OS, architecture, CPU model, core/thread count and relevant virtualization/power constraints when available.
- Mean and distribution statistics (standard deviation and percentiles when available), throughput, allocated bytes/op and GC counts where applicable.
- Immutable raw reports, logs and artifact links.

Missing essential provenance is **unverified historical data**, not a baseline. Never infer missing hardware, source SHA, package version or runtime.

## 3. Measurement classes

**Operation:** narrow timed operation; keep setup, fixture construction and correctness assertions outside timing unless they are the subject.
**Component:** realistic subsystem path; state included boundaries and host/runtime overhead.
**Composite:** end-to-end consumer path across components; keep it visible beside internal diagnostics.
**Stress/capacity:** controlled scale/workload sweep; record latency, allocation, throughput and correctness boundaries. Do not present stress numbers as microbenchmarks.

## 4. Comparison and regression

Compare only equivalent semantics and compatible lanes. Published-package and source-project results remain separate. Append evidence; never overwrite history. Begin report-only, characterize noise, then stage gates: evidence validity, correctness, calibrated performance regression. Missing artifacts, mismatched SHAs, failed correctness, empty reports or incompatible environments are inconclusive (fail closed). Explain slowdowns, including security/validation/correctness costs; do not remove safeguards to improve scores.

## 5. Initial registry

| Harness | ID family | Known coverage | Qualification / gaps |
|---|---|---|---|
| [FSM_API_Benchmark](https://github.com/TrentBest/FSM_API_Benchmark) | FSM-* | Single-FSM and processing-group update entry points; matched application/integer/string execution, integer runtime scaling, sparse identities, and fixed-population scheduler fan-out (PR #14; Dry CI passed; source semantics checked against pinned FSM_API SHA `f296d4f`) | PR remains open; Dry smoke is not a baseline; matched calibrated baselines and broad 2.0 coverage remain incomplete |
| [FSM_COS_Benchmarks](https://github.com/TrentBest/FSM_COS_Benchmarks) | COS-* | Catalog/manifest validation, composition, dependency graph shapes, failure paths, load callbacks, and runtime lookup | 101 cases / 15 reports passed in run #42167035105; exploratory ShortRun on virtualized Windows 11/Hyper-V, not a stable baseline |
| [FSM_Serialization_Benchmarks](https://github.com/TrentBest/FSM_Serialization_Benchmarks) | SER-* | Stream/buffer strategies, fixed-width vs ULEB128 encode/decode; Experience Brotli codec family (PR #9; correctness-gated Dry smoke passed) | PR remains open; five repeated Release samples are not yet verified; keep package/source lanes separate; definition codecs, integer round-trip, property tests, adapters and cross-repo dispatch remain incomplete |
| [Renderer.Benchmarks](https://github.com/TrentBest/TheSingularityWorkshop.Renderer.Benchmarks) | REN-* | .NET 10 published-package harness: observer-relative math, Event Horizon selection (4–256 horizons), Renderer FSM population, synthetic population scaling (1k–10M), temporal responsibility (1k–1M), and compact logical-agent workload (1M–100M) | Build-only CI #84 passed for Renderer `development` commit `1370e0f`; the extreme-world fixture now caps high-frequency/observable/event evaluations at 1k/10k/128 while still scanning every logical identity (code `236a7e2`, docs/README/matrix aligned through `593b5dd`). Build #85/#87 validation for this correction is pending. The provenance-backed manual runner remains staged and is not dispatchable until owner-approved default-branch promotion. No current population BenchmarkDotNet run is verified. Historical math results are Renderer alpha.1 / .NET 8.0.31; current package lane is alpha.2 / .NET 10. Semantic anchors, indexed event routing, horizon transitions, resident-memory scaling, real order/FSM propagation, full rendering and GPU evidence remain unimplemented. |
| [Benchmarks.Physics](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.Physics) | PHY-* | Vector3d SoA/AoS, sweep-and-prune broadphase, deterministic Newtonian N-body CPU reference | Dry smoke on PR/push; full profile is manually selected; no GPU claim |
| [Benchmarks.GUI](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.GUI) | GUI-* | WPF semantic/native lifecycle and Blazor semantic/native render-tree/browser comparison | WPF uses an STA lifecycle harness; Blazor browser capture is static-rendering only; Dry runs are not baselines |
| [Benchmarks.DataWarehouse](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.DataWarehouse) | DW-* | Reads/writes, allocation/reclamation, shared-lake pages, capacity growth, handle state, dirty tracking/enumeration | Reports are retained; no calibrated regression thresholds or automatic cross-run comparability |
| [Benchmarks.Gestures](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.Gestures) | GES-* | Incremental hierarchy evaluation and shared-pose versus per-agent crowd evaluation up to one million agents | CPU reference only; does not measure random sampling, Physics integration, rigging, or rendering |
| [HeadlessAi.Benchmarks](https://github.com/TrentBest/TheSingularityWorkshop.HeadlessAi.Benchmarks) | HAI-* | Local HeadlessAi invocation overhead through an in-memory HTTP handler | Excludes provider/network/model inference; no live provider calls |
| [MicroBundleDomain_Benchmarks](https://github.com/TrentBest/MicroBundleDomain_Benchmarks) | MBD-* | Descriptor construction, validation and materialization across dependency/provider counts | Initial published-package baseline exists; this is the domain descriptor contract, not FSM_COS composition |
| [Benchmarks.NeuralNetworks](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.NeuralNetworks) | NN-* | Benchmark contract and acceptance-fixture plan | No executable neural-network implementation is currently available; no timing or GPU baseline is claimed |
| This repository | SYS-* | Cross-repository catalog/policy | No composite execution or aggregated result history claimed |

Visualization and cross-domain end-to-end experiences remain candidates for registration after executable workloads and ownership boundaries are verified. A contract-only repository is listed for visibility, not represented as an executed benchmark.

## 6. Domain priorities

### FSM_API

Measure string- and integer-backed paths without presuming a winner: update/step, transitions, state/definition cardinality, live-instance scaling, processing-group lookup, scheduler rates, lifecycle, timers, errors and mutation. Sweep meaningful scales; record latency distributions, throughput, allocations/GC, crossover and failure boundaries. Keep the public consumer path beside internal diagnostics. Include fixed-total-population experiments that vary scheduler fan-out independently from population.

### FSM_COS

Measure manifest parsing/validation, dependency resolution, microbundle graph composition, unresolved dependencies, repeated composition, caching and execution handoff. Define graph shape/size. A hash microbenchmark is useful only as a separately labeled primitive.

### FSM_COS evidence note

The `development` harness is materially ahead of the `master` branch: it includes stable-ID catalog lookup, manifest construction/staged validation, empty and multi-root composition, dependency chains/fan-out/shared dependencies, duplicate requests, missing/conflicting-version failures, stateful load callbacks, and RuntimeAssembly lookup comparisons. The development README/catalog documents a successful 101-case run (15 CSV reports) in [workflow run #42167035105](https://github.com/TrentBest/FSM_COS_Benchmarks/actions/runs/42167035105), with raw evidence retained in artifact `fsm-cos-benchmark-42167035105-1-ffe495925401ea19e8d9e0fc7d456656402f5ec5`.

That run used BenchmarkDotNet 0.15.2 and a three-iteration ShortRunJob on a virtualized Windows 11 / Hyper-V runner. It demonstrates that the configured workloads executed and reports were retained; it does not establish publication-quality baselines or calibrated regression thresholds. The measured harness commit was `ffe495925401ea19e8d9e0fc7d456656402f5ec5` and the FSM_COS source commit was `207b417a7958134bbc138374a5d077b707e1faf3`. The current `master` branch still has the separate SHA-256 primitive benchmark; do not confuse branch states or compare the primitive to composition workloads.

### Serialization

Separate published NuGet and development-source lanes. Measure encode, decode and round-trip independently; include FSM definition/experience semantics, buffer ownership/copying/pooling, compression ratio and correctness at boundaries. Report bytes saved alongside CPU and allocation costs. Codec-level compression results must not be mistaken for complete experience streaming-writer results.

### Renderer

Test the observer-relative computation hypothesis with explicit population, observable population, representation cost, evaluation frequency, semantic importance, event-driven work, scheduling cost, and memory dimensions. Measure selection and scheduling overhead rather than hiding it. Keep backend-independent math separate from complete rendering, draw/dispatch, GPU frame time, streaming, and memory residency. A CPU-only result does not establish GPU performance.

### Physics

Keep deterministic CPU reference workloads and correctness oracles. Measure vector layout/kernel costs, broadphase candidate density and output equivalence, and N-body scaling. Expand only when the package exposes the corresponding algorithms. CPU measurements do not imply GPU acceleration.

### GUI

Measure user-facing adapter paths before internal GUI.Core microbenchmarks. Separate startup, semantic manifestation, native construction, updates, interaction dispatch, teardown, browser render-tree work, and actual browser layout/paint. Do not label static rendering as interaction latency or a non-visible WPF lifecycle harness as user-perceived latency.

### DataWarehouse

Separate reads, writes, allocation/reclamation, growth, dirty tracking, enumeration, cache behavior and memory pressure. Use lower-bound controls only as controls; do not claim semantic equivalence where handle validation or dirty-state work differs.

### Gestures

Measure full versus incremental hierarchy evaluation and shared pose versus per-agent variation at controlled crowd sizes. Keep deterministic fixture preparation outside timed methods. Do not infer full animation, rigging, Physics or rendering performance from evaluator-only measurements.

### HeadlessAi

Keep local invocation overhead separate from network, provider queues, inference, token generation, billing and end-to-end agent planning. Record prompt/response sizes and distinguish cold-start, allocation and steady-state paths. Do not call live providers from benchmark CI.

### MicroBundleDomain

Measure descriptor construction and validation/materialization as a domain contract. Keep it distinct from downstream FSM_COS composition so dependency-graph orchestration costs are not double-counted or attributed to the wrong layer.

### NeuralNetworks

Do not create substitute tensor loops or mock backends. Wait for executable source and correctness fixtures. When available, measure CPU reference inference first, then explicitly account for device transfer, dispatch, synchronization, allocation, precision and backend identity. A silent CPU fallback must never be reported as GPU execution.

## 7. Automation status

This is an inventory/policy document, not a running regression service. Cross-repository dispatch, artifact ingestion, trend visualization, baseline calibration and automated interpretation remain future work until workflows and successful artifacts prove otherwise.

Detailed measured results for the FSM_COS exploratory run are recorded in [the FSM_COS performance snapshot](evidence/FSM_COS_RUN_42167035105.md). Highlights include flat catalog lookup (~4.4 ns across 1–1,000 entries), RuntimeAssembly ID lookup scaling to ~4.14 μs at 1,000 entries, and allocation-heavy composition workloads. The snapshot preserves mean, standard deviation, allocation/GC data, derived throughput, provenance, and explicit limitations; it is not a calibrated baseline.
