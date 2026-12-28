# Product definition

## Problem

Multi-driver Spark removes the single driver as a bottleneck by running several
independent drivers, coordinated through MPI. The reference architecture, MPJ-Spark
(Saleh et al., IEEE Access, 2025,
[DOI 10.1109/ACCESS.2025.3584744](https://doi.org/10.1109/ACCESS.2025.3584744)), is
validated for non-iterative batch jobs on HPC systems. It leaves three things open:

1. Iterative ML needs a global model that all drivers share and update.
2. Containerised clusters need CPU and memory assigned per driver, based on the workload.
3. Synchronisation barriers trade speed against convergence when drivers are unequal, and
   that trade-off is not measured.

## Product statement

mdspark partitions a dataset, runs one independent Spark driver per partition,
synchronises model state between drivers, and returns one global model. It predicts the
CPU and memory each driver needs and will use that prediction to size the driver
containers.

## Objectives

O1 and O2 are fixed by the project supervisor.

| ID | Objective | Specified in |
|---|---|---|
| **O1** | Adopt a state-of-the-art multi-driver architecture for ML workloads | |
| 1a | Move multi-driver Spark from HPC/SLURM to Docker (primary) and Kubernetes (secondary), with NFS in place of Lustre | `EXE`, `DEP` |
| 1b | Synchronise model parameters across drivers during training | `SYN` |
| 1c | Validate on iterative ML (K-Means, logistic regression) and batch (WordCount) | `WKL`, `EVL` |
| **O2** | Develop a resource allocation strategy for big data in a cluster | |
| 2a | Profile CPU and memory across heterogeneous ML workloads | `OBS`, `PRD` |
| 2b | Predict per-driver resource demand with a lightweight model | `PRD` |
| 2c | Assign CPU and memory per driver from the predicted demand | `ALC` |
| 2d | Evaluate against single-driver static allocation and against multi-driver without allocation or synchronisation | `EVL` |

## Users

| User | Needs |
|---|---|
| ML or data engineer | Train a supported model on data that is slow for one driver, without writing MPI code |
| Researcher | Compare sync modes and allocations under controlled, repeatable conditions |
| Cluster operator | Deploy a known image, bound its resource use, and diagnose failed runs |

## Scope

**In scope:** batch training of K-Means and binary logistic regression; WordCount as the
functional check; selectable sync modes; Docker Compose and Docker Swarm deployment;
per-driver demand prediction; workload-aware allocation; reproducible evaluation.

**Out of scope:** new ML algorithms or better model accuracy; stream processing; HPC or
SLURM deployment; a production-grade or multi-tenant cloud service.

**Later:** Kubernetes deployment (#33), root-launched worker containers (#59), a single
`mpjspark` command (#97).

## Constraints

- The required testbed is three KVM virtual machines on one laptop. Required evaluation
  uses 2 and 4 workers. Eight workers is outside the required range.
- Results from this testbed describe co-location on fixed capacity. They must not be
  presented as multi-host scale-out or as networked synchronisation cost.
- Python 3.11 or later, PySpark, `mpi4py` and Open MPI.

## Product status

| Phase | Outcome | Status |
|---|---|---|
| 1 | Multi-driver WordCount | Done, v0.1.0 |
| 2 | Iterative ML with simulated Allreduce | Done, v0.2.0 |
| 3 | Real MPI and the sync-mode set | Done, v0.3.1, with the defects in [gaps.md](gaps.md) |
| 4 | Docker and NFS | Done, v0.3.1 |
| 5 | Docker Swarm evaluation | Partial: logistic regression grid recorded; no K-Means grid results at the baseline commit |
| 6 | Prediction, allocation, comparison | Partial: predictor built; allocator and comparison not started |

## Success criteria

The product meets its objectives when:

1. Every supported workload and sync-mode combination either completes with a correct
   global model or is rejected before work starts.
2. Splitting the same data across 2 or 4 drivers gives the same model as the synchronous
   per-iteration reference, within the stated tolerance.
3. The allocator sets container limits from predictions, and no run at those limits is
   OOM-killed in the retained evaluation grid.
4. The three-way comparison of objective 2d is complete, with at least three measured
   repetitions for each feasible configuration.

mdspark being faster than a baseline is a question the evaluation answers. It is not an
acceptance criterion.
