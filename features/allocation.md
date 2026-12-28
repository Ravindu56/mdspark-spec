# ALC: workload-aware allocation

Serves objective 2c. **Status of every requirement here: Planned** (#48, #49). This page is
a proposal built from the predictor handoff notes and the open issues. The team must
approve it before implementation.

## Interface

**Input:** a prediction request, the host's allocatable CPU and memory, and a static
fallback profile.

**Output:** cores, heap and container memory limit per driver; the decision source
(`predicted`, `predicted_out_of_domain` or `static_fallback`); and the reasons.

## Requirements

| ID | Requirement |
|---|---|
| MDS-ALC-001 | The allocator must size memory from the predictor's upper bound plus its own safety margin. |
| MDS-ALC-002 | For an `unsupported` workload, it must use the static fallback and say so. |
| MDS-ALC-003 | The sum of all driver limits on a host must not exceed that host's allocatable resources. If the job does not fit, it must be rejected before launch with the shortfall. |
| MDS-ALC-004 | The chosen CPU and memory limits must be enforced on each container. |
| MDS-ALC-005 | The container memory limit must cover the whole process tree: JVM heap, JVM overhead, the Spark Python worker and the MPI process. |
| MDS-ALC-006 | `SLOTS_OVERRIDE` and `SPARK_DRIVER_MEMORY` must match the container limits. |
| MDS-ALC-007 | Every decision must be saved with the run: input, prediction, model version, margin, final limits and source. |
| MDS-ALC-008 | The same input and model version must give the same allocation. |
| MDS-ALC-009 | All drivers in a job must get equal limits, because partitions are equal in size. |

MDS-ALC-005 matters in practice. In the Phase 5 pilots, a JVM with a 480 MB heap used about
800 MB, and its Python worker about 380 MB more (`CLAUDE.md`, implementation repository).

## Acceptance scenarios

**Fits.** Given an in-range request and a host with room, when allocation runs, then each
container starts with the chosen limits, and the runtime reports those same limits.

**Does not fit.** Given 4 drivers that need 1500 MB each on a host with 3000 MB, when
allocation runs, then the job is rejected before any container starts, and the message
states 6000 MB needed and 3000 MB available.

**Unsupported.** Given WordCount, when allocation runs, then the static profile is used and
the decision source is `static_fallback`.

## Open decisions

1. The size of the safety margin.
2. Whether CPU limits follow p95 or mean demand. A limit at the mean throttles bursts; a
   limit at p95 reserves idle cores.
3. Whether the allocator only sizes a given number of drivers, or also chooses the number.
4. How the predictor will cover the Swarm hosts ([GAP-17](../gaps.md#gap-17)).
