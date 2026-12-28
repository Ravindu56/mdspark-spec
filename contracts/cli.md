# Command-line contract

## Entry points

| Command (under `mpirun -np P`) | Path | Workloads |
|---|---|---|
| `python -m mpj_spark.core.main_mpi` | Coordinated | WordCount, K-Means, logistic regression |
| `python -m mpj_spark.applications.kmeans.allreduce` | Symmetric | K-Means Allreduce |
| `python -m mpj_spark.applications.logreg.cli` | Symmetric | Logistic regression Allreduce |
| `python scripts/predict_resources.py` (no `mpirun`) | | Demand prediction |

`mpj_spark_mpi.py` is a legacy launcher without `--sync-mode`. The Phase 4 WordCount check
still uses it. `main.py` no longer exists at the repository root, and
`python -m mpj_spark.applications.logreg.allreduce` does nothing because the module has no
command-line entry ([GAP-18](../gaps.md#gap-18)).

A single `mpjspark` command (#97) is a design direction, not a commitment of this version.

## `mpj_spark.core.main_mpi`

| Flag | Default | Notes |
|---|---|---|
| `--app` | `wordcount` | `wordcount`, `kmeans`, `logreg` |
| `--input` | `./test_dataset.txt` | Must be readable by rank 0 |
| `--sync-mode` | `ps_sync_fedavg_mpi` | See the [support matrix](../features/synchronisation.md#support-matrix) |
| `--cores` | Total cores divided by workers, rounded up | Spark `local[N]` per driver |
| `--kmeans-k`, `--kmeans-iter` | 3, 20 | Clusters, maximum rounds |
| `--logreg-iter`, `--logreg-reg-param`, `--logreg-features` | 10, 0.01, 10 | The feature count must match the file |
| `--gossip-fanout` | Unset, which means ring distance 1 | The help text describes a different default |
| `--compare` | Off | Also runs a stock MLlib baseline; not a like-for-like comparison for ML workloads |
| `--results-dir` | `results` | |
| `--gossip`, `--gossip-threshold`, `--gossip-max-rounds`, `--global-seed`, `--reassign` | Off, 0.001, 10, off, off | Older K-Means gossip path; broken ([GAP-03](../gaps.md#gap-03)) |
| `--generate`, `--workers`, `--no-prewarm` | 50, unset, off | Accepted, but they do not generate data, set the worker count or skip the ready barrier |

The worker count is always `P - 1`.

## `mpj_spark.applications.kmeans.allreduce`

`--input` (required), `--k` 5, `--max-iter` 20, `--tol` 1e-4, `--seed` 42,
`--output` `./kmeans_results`, `--log-level` `INFO`.

## `mpj_spark.applications.logreg.cli`

`--input` (required), `--epochs` 30, `--lr` 0.01, `--reg-param` 0.01, `--tol` 1e-4,
`--cores` (automatic), `--output` `./logreg_results`, `--log-level` `INFO`. The feature
count is read from the file.

## Sync-mode aliases

| Canonical | Aliases |
|---|---|
| `none` | `no_sync` |
| `ps_sync_fedavg_queue` | `queue`, `fedavg_queue` |
| `ps_sync_fedavg_mpi` | `mpi_fedavg`, `fedavg_mpi` |
| `allreduce_mpi` | `mpi`, `allreduce` |
| `ps_async` | `async`, `async_ps` |
| `hybrid_ps_allreduce` | `hybrid` |
| `gossip` | `decentralized` |

Names are not case-sensitive.

## Environment variables

| Variable | Effect |
|---|---|
| `SLOTS_OVERRIDE` | Spark cores per driver; overrides flags |
| `SPARK_DRIVER_MEMORY` | Heap per driver: `480m`, `1g`, or a number in MB; overrides everything else |
| `MPJ_SHARED_STORAGE` | Root folder for partitions on the symmetric path (default `./shared_storage`) |
| `MPJ_KMEANS_DATA`, `MPJ_LOGREG_DATA` | Dataset paths used by the generator |
| `OMPI_MCA_hwloc_base_binding_policy` | Set to `none` when several ranks share a host |

`mpirun` must forward the first two with `-x` when ranks run in other containers.

## Exit codes

0 means the run completed. Any other value means failure, and its output must not be used
as a timing sample.
