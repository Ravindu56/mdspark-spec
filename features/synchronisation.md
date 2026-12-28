# SYN: cross-driver synchronisation

Serves objective 1b.

## Modes

| Canonical name | Behaviour | Barrier | Aggregator |
|---|---|---|---|
| `none` | Drivers train alone; models are averaged once at the end | No | Root, after training |
| `allreduce_mpi` | Statistics are combined at every iteration | Every iteration | None (collective) |
| `ps_sync_fedavg_mpi` | Local work, then a row-weighted average | Every round | Worker 0, by gather and broadcast |
| `ps_sync_fedavg_queue` | The same averaging over point-to-point messages; kept as a benchmark condition | Every round | Root |
| `ps_async` | The server applies each update as it arrives | No | Root |
| `hybrid_ps_allreduce` | Dense parameters by Allreduce, scalars through the root | Every round | Collective and root |
| `gossip` | Each driver averages with its ring neighbours | Neighbours only | None |

`ps_sync_fedavg_mpi` is the default on the coordinated path. Accepted aliases are listed in
[contracts/cli.md](../contracts/cli.md#sync-mode-aliases).

## Support matrix

"Yes" means the mode has a runner for that workload.

| Mode | K-Means | Logistic regression |
|---|---|---|
| `none` | **Broken** ([GAP-02](../gaps.md#gap-02)) | Yes, coordinated path |
| `allreduce_mpi` | Symmetric path only; **broken** through `main_mpi` ([GAP-02](../gaps.md#gap-02)) | Symmetric path only; rejected through `main_mpi` |
| `ps_sync_fedavg_mpi` | Yes | Yes |
| `ps_sync_fedavg_queue` | **Broken** ([GAP-02](../gaps.md#gap-02)) | Runs, but each round restarts from zero ([GAP-10](../gaps.md#gap-10)) |
| `ps_async` | Yes | Yes |
| `hybrid_ps_allreduce` | Yes | Yes |
| `gossip` | Yes, by `--sync-mode gossip`; the older `--gossip` flag is **broken** ([GAP-03](../gaps.md#gap-03)) | Yes |

WordCount has no shared model, so the sync mode does not affect it.

## Requirements

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-SYN-001 | The user must be able to select the sync mode without changing code. | Partial | `mpj_spark/core/sync_modes.py`; [GAP-02](../gaps.md#gap-02) |
| MDS-SYN-002 | An unknown mode name must be rejected with the list of valid names. | Implemented | `tests/unit/test_sync_modes.py` |
| MDS-SYN-003 | A known mode that is not supported for the workload or transport must be rejected. It must never fall back to another mode. | Partial | `tests/unit/test_kmeans_unwired_modes.py`; [GAP-02](../gaps.md#gap-02) |
| MDS-SYN-004 | Every synchronous round must leave all participating drivers with the same model. | Implemented | `results/p5-05/lr-grid/summary.csv` for logistic regression Allreduce |
| MDS-SYN-005 | FedAvg must weight each driver's model by its row count. | Implemented | `tests/unit/test_fedavg_mpi_run.py`, `tests/unit/test_kmeans_fedavg_mpi_run.py` |
| MDS-SYN-006 | K-Means models whose cluster labels may differ must be label-aligned (Hungarian matching) before averaging. | Implemented | `tests/unit/test_kmeans_fedavg_mpi_run.py`, `tests/unit/test_kmeans_gossip.py` |
| MDS-SYN-007 | Early stopping in a synchronous mode must use a value that is identical on every rank. | Implemented | `tests/unit/test_kmeans_fedavg_convergence.py`, `tests/unit/test_logreg_fedavg_early_stop.py` |
| MDS-SYN-008 | The async server must blend updates as `g = (1 - a)g + a·w`, with `a = server_lr / (1 + staleness)`. The first update must set the model directly. | Implemented | `mpj_spark/core/async_ps.py`, `tests/unit/test_async_ps.py` |
| MDS-SYN-009 | Staleness must be the number of global versions created since the worker last received the model, and must be recorded for each update. | Implemented | `mpj_spark/core/async_ps.py` |
| MDS-SYN-010 | The async server must never wait for all workers before it replies to one. | Implemented | `mpj_spark/core/async_ps.py` |
| MDS-SYN-011 | Gossip must use no root coordinator and no collective during training rounds. One setup broadcast is allowed. | Implemented | `mpj_spark/core/gossip_protocol.py`, `tests/unit/test_gossip_logreg.py`, `tests/unit/test_kmeans_gossip.py` |
| MDS-SYN-012 | A gossip driver that has converged must keep exchanging, so its neighbours do not block. | Implemented | `mpj_spark/applications/logreg/gossip_run.py`, `mpj_spark/applications/kmeans/gossip_run.py` |
| MDS-SYN-013 | Hybrid mode must exchange dense parameters by Allreduce and scalar values through the root, and must time the two channels separately. | Partial | `tests/unit/test_hybrid_ps_allreduce.py`; K-Means records only the sum ([GAP-11](../gaps.md#gap-11)) |
| MDS-SYN-014 | Changing the sync mode must not change the local solver or objective, so that modes can be compared. | Partial | [GAP-10](../gaps.md#gap-10) |

## Acceptance scenarios

**Unsupported combination.** Given K-Means and `--sync-mode none`, when the job starts, then
it either trains independent drivers and merges them, or stops with an error naming the mode
before any training. It must not run Allreduce.

**Stale update.** Given server learning rate 0.5 and an update built on a model three versions
old, when the server applies it, then the blend factor is 0.125.

**Two-driver gossip.** Given two drivers, when one gossip round finishes, then both hold the
same row-weighted average.
