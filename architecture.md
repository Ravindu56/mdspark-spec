# Architecture

## Components

```mermaid
flowchart TB
    CLI[mpirun entry point] --> ROOT[Root coordinator, rank 0]
    ROOT -->|partition files| NFS[(Shared storage)]
    ROOT -->|config, go signal| W1[Driver 1: Spark local N]
    ROOT -->|config, go signal| W2[Driver N: Spark local N]
    NFS --> W1
    NFS --> W2
    W1 <-->|model sync over MPI| W2
    W1 -->|result, timing| ROOT
    W2 -->|result, timing| ROOT
    PRED[Resource predictor] -.planned.-> ALLOC[Allocator]
    ALLOC -.planned: CPU and memory limits.-> W1
    ALLOC -.planned.-> W2
```

| Component | Responsibility | Code |
|---|---|---|
| Root coordinator | Partition, dispatch, collect, aggregate, report | `mpj_spark/core/root_mpi.py` |
| Worker | Own one Spark session, run one workload on one partition | `mpj_spark/workers/worker_mpi.py`, `mpj_spark/workers/worker_process.py` |
| Partitioner | Stream the input into one file per driver | `mpj_spark/core/file_manager.py` |
| Session factory | Turn a core and memory budget into a Spark session | `mpj_spark/workers/spark_session.py` |
| Sync registry | Name, normalise and describe sync modes | `mpj_spark/core/sync_modes.py` |
| Sync engines | Exchange and combine model state | `mpj_spark/core/async_ps.py`, `mpj_spark/core/hybrid_ps.py`, `mpj_spark/core/gossip_protocol.py`, and the runners under `mpj_spark/applications/` |
| Predictor | Estimate per-driver demand before launch | `mpj_spark/resource_prediction/predictor.py` |
| Allocator | Turn demand into container limits | Planned |

## Two execution paths

The implementation has two paths with different rank roles. Every result must say which
one produced it.

| | Coordinated path | Symmetric path |
|---|---|---|
| Entry point | `mpj_spark.core.main_mpi` | `mpj_spark.applications.kmeans.allreduce`, `mpj_spark.applications.logreg.cli` |
| Rank 0 | Coordinates only, no Spark session | Partitions, then trains on its own shard |
| Partitions for `P` ranks | `P - 1` | `P` |
| Sync modes | FedAvg, async PS, hybrid, gossip, none | Per-iteration Allreduce |
| Used by | Sync-mode benchmark, predictor data collection | Phase 5 Swarm grid |

In the Phase 5 cells, "2 workers" therefore means 3 compute ranks and "4 workers" means 5.

## Coordinated run

1. Rank 0 splits the input into one partition per worker.
2. Rank 0 sends each worker its configuration.
3. Each worker starts its Spark session and reports ready.
4. After every worker is ready, rank 0 sends the go signal. Processing time starts here,
   so JVM start-up is excluded from it.
5. All ranks take part in one `comm.Split`. Workers get a worker-only communicator.
6. Workers train and synchronise. For async PS, hybrid and queue FedAvg, rank 0 also
   serves parameters from a background thread.
7. Workers send a result and a timing record. Rank 0 aggregates and writes the metrics.

## Symmetric run

1. Rank 0 splits the input into one partition per rank and scatters the metadata.
2. Each rank starts its Spark session and loads its shard.
3. Rank 0 broadcasts the starting state: K-Means seed centroids, or the global feature
   mean and standard deviation for logistic regression.
4. Every iteration computes local statistics in Spark, combines them with Allreduce, and
   broadcasts the stop decision from rank 0.
5. Each rank writes its own metrics files.

## Design rules

- **Data stays on shared storage.** MPI carries paths, configuration, model state and
  results. It never carries training rows.
- **One driver, one JVM, one partition.** Drivers never share a Spark session.
- **Every rank must make the same stop decision.** A rank that leaves a collective loop
  early blocks the others.
- **No silent substitution.** A mode that cannot run on a workload or transport must fail
  with its name in the error.
- **Prediction and allocation are separate.** The predictor reports demand. The allocator
  owns safety margins, host totals and fallbacks.

## Failure model

| Failure | Required behaviour | Today |
|---|---|---|
| Spark session fails to start | Worker reports the error; the job exits non-zero | Error is reported, but the worker skips the collective split, so other ranks can block ([GAP-07](gaps.md#gap-07)) |
| Worker raises an exception | Worker reports the error; the job exits non-zero | Met when no other rank is waiting in a collective |
| Rank is killed (for example, out of memory) | The job ends within a bounded time | Not met: the job can block until an external timeout ([GAP-07](gaps.md#gap-07)) |
| Async PS makes no progress | Server times out | 900 s total limit in the server loop |

There is no checkpointing or automatic retry. A failed run is started again from the
beginning.
