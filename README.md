# mdspark product specification

mdspark is an ML-aware, multi-driver Apache Spark framework for training iterative
machine-learning models in containerised clusters. This repository is the main
specification of the product: what it must do, the contracts it exposes, and where the
current implementation falls short.

| | |
|---|---|
| Spec version | 0.1.0 (draft, not yet reviewed by the team) |
| Implementation | [`Multi-diver-spark-architecture-prototype`](https://github.com/Ravindu56/Multi-diver-spark-architecture-prototype), package `mpj_spark` 0.4.0 |
| Baseline commit | `3394649` on branch `run/p5-04-pilots` (2026-12-28) |
| Gap fixes | `872db2f`, merged into `dev` by PR #107 (2026-12-28) |
| Origin | EC6070 research project, University of Jaffna |

Paths such as `mpj_spark/core/root_mpi.py` refer to the implementation repository at the
gap-fix commit. `#48` refers to an issue in that repository.

## Contents

| Document | Answers |
|---|---|
| [product.md](product.md) | Why the product exists, who uses it, what is in and out of scope |
| [architecture.md](architecture.md) | Components, execution flow, rank roles, failure model |
| [features/execution.md](features/execution.md) | `EXE`: partitioning, drivers, lifecycle |
| [features/synchronisation.md](features/synchronisation.md) | `SYN`: cross-driver sync modes |
| [features/workloads.md](features/workloads.md) | `WKL`: WordCount, K-Means, logistic regression |
| [features/deployment.md](features/deployment.md) | `DEP`: Docker, Swarm, storage, image identity |
| [features/observability.md](features/observability.md) | `OBS`: metrics and result files |
| [features/prediction.md](features/prediction.md) | `PRD`: per-driver resource prediction |
| [features/allocation.md](features/allocation.md) | `ALC`: workload-aware allocation (planned) |
| [features/evaluation.md](features/evaluation.md) | `EVL`: experiment design and validity rules |
| [contracts/cli.md](contracts/cli.md) | Entry points, flags, environment variables |
| [contracts/mpi-protocol.md](contracts/mpi-protocol.md) | Ranks, communicators, tags, message fields |
| [contracts/data-formats.md](contracts/data-formats.md) | Input files and output schemas |
| [gaps.md](gaps.md) | Known differences between this spec and the implementation |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to change the spec |

## How to read a requirement

Requirements have stable IDs in the form `MDS-<AREA>-<NNN>`. "Must" is mandatory,
"should" is a strong default that needs a stated reason to break, and "may" is optional.

| Status | Meaning |
|---|---|
| Implemented | The behaviour exists in the code at the baseline commit |
| Partial | Some of the behaviour exists; the linked gap says what is missing |
| Planned | Not built yet |

The Evidence column names the code, tests or recorded results behind a status. Tests were
matched to requirements by subject; their assertions have not been audited one by one.
At the baseline commit, `pytest tests/unit` passed with 505 tests. The MPI tests in
`tests/phase3` and `tests/logreg` were not run for this version of the spec.
