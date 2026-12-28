# Data formats

## Inputs

| Workload | Format |
|---|---|
| WordCount | UTF-8 text, one record per line |
| K-Means | CSV, no header, numeric columns only |
| Logistic regression | CSV, numeric feature columns, then a 0 or 1 label as the last column. A header row is tolerated. |

Rows that cannot be parsed, or that have the wrong number of columns, are dropped. The
number dropped should be reported; it is not today ([GAP-15](../gaps.md#gap-15)).

For K-Means, the first line of each partition sets the expected column count. A malformed
first line therefore causes the valid rows in that partition to be dropped.

## Partitions

`<root>/partitions/partition_<i>.txt`, with `i` from 0 to N-1. `<root>` is
`MPJ_SHARED_STORAGE` on the symmetric path and the package's `data` folder on the
coordinated path ([GAP-04](../gaps.md#gap-04)).

## K-Means outputs

`<r>` is the communicator rank for Allreduce, FedAvg and gossip (from 0), and the world rank
for async and hybrid (from 1).

| File | Columns or keys |
|---|---|
| `kmeans_metrics_rank<r>.csv` | `iteration`, `spark_time_s`, `sync_time_s`, `iter_time_s`, `centroid_shift`, `global_wcss`, `sync_overhead_pct` |
| `kmeans_metrics_rank<r>.json` | `run`, `iterations`, `derived` |
| `kmeans_metrics_aggregated.csv` | Mean, maximum and minimum across ranks for each iteration (Allreduce only) |

`run` holds `rank`, `total_time_s`, `iterations_run`, `converged`, `k`, `dataset_size` (rows
on this rank), `num_ranks`, `throughput` (this rank only).

For gossip and async, `global_wcss` is the local value, because no global view exists.

## Logistic regression outputs

| File | Written by | Columns or keys |
|---|---|---|
| `logreg_rank<r>_epochs.csv` | Allreduce | `epoch`, `spark_time_s`, `sync_time_s`, `epoch_time_s`, `grad_norm`, `global_loss`, `weight_norm`, `loss_time_s` |
| `logreg_rank<r>_run.json` | Allreduce | `rank`, `total_time_s`, `epochs_run`, `converged`, `dataset_size`, `num_ranks`, `learning_rate`, `tol` |
| `worker_<r>_fedavg_mpi_metrics.csv` | FedAvg | Common columns, `global_loss` |
| `worker_<r>_hybrid_metrics.csv` | Hybrid | Common columns, `allreduce_time_s`, `ps_time_s` |
| `worker_<r>_gossip_metrics.csv` | Gossip | Common columns, `gossip_time_s`, `peers_contacted`, `frozen` |
| `worker_<r>_async_ps_metrics.csv` | Async | Common columns, `staleness`, `global_version` |
| `worker_<r>_logreg_iter_metrics.csv` | Queue FedAvg | Per-round records |
| `worker_<r>_nosync_logreg_metrics.csv` | None | `worker_id`, `iteration`, `iter_time_s`, `weight_norm`, `weight_delta`, `intercept`, `row_count` |
| `logreg_iter_metrics.csv` | Root, all coordinated modes | `run_id`, `num_workers`, `sync_mode`, `reg_param`, `num_features`, `worker_id`, `iteration`, `iter_time_s`, `weight_norm`, `weight_delta`, `local_weight_norm`, `intercept`, `row_count` |

Common columns: `worker_id`, `sync_mode`, `iteration`, `iter_time_s`, `weight_norm`,
`weight_delta`, `local_weight_norm`, `intercept`, `row_count`, `loss_start`, `loss_end`,
`n_eval`, `solver`.

`logreg_iter_metrics.csv` is appended to on every run. Use `run_id` to separate runs. All
other files are overwritten, so each run needs its own output folder.

An epoch file without `loss_time_s` was written before commit `f663536`. Its `sync_time_s`
includes Spark work and must not be reported as sync overhead.

## Root-server outputs

| File | Columns |
|---|---|
| `logreg_async_ps_staleness.csv` | `global_version`, `worker_rank`, `worker_round`, `row_count`, `staleness`, `alpha_eff`, `weight_norm`, `elapsed_s` |
| `logreg_hybrid_scalar_ps.csv` | `iteration`, `intercept`, `elapsed_s` |

Both names are also used for K-Means runs ([GAP-11](../gaps.md#gap-11)).

## Compatibility

New columns are added at the end. Renaming, removing or redefining a column is a breaking
change and must be recorded here.
