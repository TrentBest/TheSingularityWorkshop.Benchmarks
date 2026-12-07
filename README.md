<!-- The Singularity Workshop moniker -->
<p align="center"><a href="https://raw.githubusercontent.com/TrentBest/FSM_COS/master/Documentation/Branding/TheSingularityWorkshop.png"><img src="https://raw.githubusercontent.com/TrentBest/FSM_COS/master/Documentation/Branding/TheSingularityWorkshop.png" alt="The Singularity Workshop" width="720" /></a></p>

# The Singularity Workshop — Benchmarks

[![Sith Policy](https://img.shields.io/badge/branches-master%20%2B%20development-blueviolet)](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks/branches)

## Purpose
This repository is the index and governance contract for performance evidence across The Singularity Workshop. Domain repositories own executable workloads, fixtures, correctness checks, and raw profiler artifacts; this repository defines stable identities, evidence requirements, interpretation rules, and cross-repository reporting. The objective is to measure the computational operating envelope of the FSM ecosystem—not merely collect attractive timing numbers.

## Architecture
- **Operation benchmarks** isolate a defined operation and timed region.
- **Component benchmarks** measure a subsystem with realistic fixtures and explicit boundaries.
- **Composite benchmarks** measure consumer-visible paths across multiple components.
- **Stress/capacity tests** establish scaling limits and failure boundaries; never silently mix them with microbenchmark results.

Renderer and Visualization are consumed as MicroBundles. Their benchmarks must measure composition and execution in that consumption model, not assume NuGet package boundaries.

## Registered benchmark domains

| Domain | Harness | Evidence status |
|---|---|---|
| FSM runtime | [FSM_API_Benchmark](https://github.com/TrentBest/FSM_API_Benchmark) | Scheduler fan-out PR #14 passes Dry CI and is source-backed; calibrated baselines still in progress |
| Compute OS | [FSM_COS_Benchmarks](https://github.com/TrentBest/FSM_COS_Benchmarks) | 101-case / 15-report exploratory run; not a calibrated baseline |
| Serialization | [FSM_Serialization_Benchmarks](https://github.com/TrentBest/FSM_Serialization_Benchmarks) | Experience Brotli codec smoke passes; repeated Release measurements pending; published/source lanes remain separate |
| Renderer | [Renderer.Benchmarks](https://github.com/TrentBest/TheSingularityWorkshop.Renderer.Benchmarks) | .NET 10 published-package harness; synthetic math, selection, FSM, temporal and 1M–100M compact-agent workloads; event evaluation capped at 128 but identity discovery still scans the full population; build validation pending for this correction; runner staged pending default-branch approval; no new population measurements; full rendering/GPU evidence remains future work |
| Physics | [Benchmarks.Physics](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.Physics) | Vector layout, broadphase and deterministic N-body CPU experiments |
| GUI | [Benchmarks.GUI](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.GUI) | WPF lifecycle and Blazor render/browser adapter comparisons; measurement boundaries documented |
| DataWarehouse | [Benchmarks.DataWarehouse](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.DataWarehouse) | Access, lifecycle, growth, handle and dirty-tracking workloads |
| Gestures | [Benchmarks.Gestures](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.Gestures) | Incremental hierarchy and crowd pose-evaluation workloads |
| Headless AI | [HeadlessAi.Benchmarks](https://github.com/TrentBest/TheSingularityWorkshop.HeadlessAi.Benchmarks) | Local invocation overhead through deterministic in-memory HTTP; excludes model inference/network |
| MicroBundle domain | [MicroBundleDomain_Benchmarks](https://github.com/TrentBest/MicroBundleDomain_Benchmarks) | Descriptor construction/validation/materialization; distinct from FSM_COS composition |
| Neural networks | [Benchmarks.NeuralNetworks](https://github.com/TrentBest/TheSingularityWorkshop.Benchmarks.NeuralNetworks) | Contract only; no executable implementation or timing baseline yet |
| Cross-ecosystem index | This repository | Catalog and evidence contract established; no composite execution or aggregated result history claimed |

Visualization and genuinely cross-domain composite workloads remain candidates for registration after executable harnesses and ownership boundaries are verified. A proposed domain is not evidence that a benchmark exists or has run. See [the benchmark catalog](docs/BENCHMARK_CATALOG.md) for permanent IDs, methodology, provenance requirements, current coverage, and gaps.

## Evidence model
Every comparable result identifies benchmark ID, source and harness commits, package/version or source lane, workload parameters, runtime, OS/CPU, configuration, and dependency versions. Preserve raw artifacts immutably. Correctness checks are independent of timed operations wherever practical. Report distributions, throughput, allocations, and GC behavior where relevant; disclose setup, copying, pooling, ownership, security, validation, and instrumentation costs.

Regression policy starts **report-only**. Gates require repeatable baselines, controlled environments, noise characterization, and reviewed thresholds. Missing or invalid evidence is inconclusive, never a performance pass.

## Contributing and safety
Add workloads in the owning domain repository, then register permanent IDs and coverage status here. Keep published-package consumer baselines separate from development-source measurements. This repository does not authorize package publishing, merging domain PRs, deployment, or branch deletion; those actions require the owner's explicit approval.
