# OBS: metrics and results

Serves objectives 2a and 2d. File schemas are in
[contracts/data-formats.md](../contracts/data-formats.md).

## Definitions

| Metric | Definition |
|---|---|
| Wall time | Launch to exit, including MPI, JVM and Spark start-up |
| Application time | Time inside the runner, including partitioning and Spark start-up on the symmetric path |
| Iteration time | One training iteration or round |
| Spark time | Local computation in one iteration |
| Sync time | Time in MPI exchange, **including waiting for slower ranks**. It is not network latency. |
| Sync overhead | Sync time divided by iteration time, as a percentage |
| Aggregate throughput | Total rows across all partitions divided by wall time |
| Staleness | Global versions created since a worker last received the model |

## Requirements

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-OBS-001 | Each compute rank must write per-iteration timing and convergence records. | Implemented | `mpj_spark/applications/kmeans/metrics.py`, `mpj_spark/applications/logreg/metrics.py` |
| MDS-OBS-002 | Sync time must contain no Spark computation. | Implemented | `tests/unit/test_logreg_sync_timing.py`; holds for logistic-regression Allreduce from commit `f663536` |
| MDS-OBS-003 | Waiting before a collective should be measured separately from the collective itself. | Planned | #31 |
| MDS-OBS-004 | Load time must measure data loading on every path. | Implemented | `mpj_spark/utils/load_timer.py`, `tests/unit/test_coordinated_path.py` |
| MDS-OBS-005 | Each result must record its workload, sync mode, rank count, dataset size, settings and code commit. | Implemented | `mpj_spark/utils/run_manifest.py`, `tests/unit/test_coordinated_path.py` |
| MDS-OBS-006 | CPU and memory use must be sampled for each rank's full process tree. | Implemented | `mpj_spark/resource_prediction/rank_monitor.py`, `tests/unit/test_rank_monitor.py` |
| MDS-OBS-007 | Evaluation runs must record host and VM memory, CPU and I/O pressure once per second. | Implemented | `scripts/p5_run_cell.sh` |
| MDS-OBS-008 | Reports must use aggregate throughput. Per-rank throughput must be labelled as such. | Partial | The `throughput` field in K-Means run files is per rank and carries no label ([GAP-15](../gaps.md#gap-15)) |
| MDS-OBS-009 | A result file must be named after the workload that produced it. | Implemented | `mpj_spark/core/async_ps.py`, `mpj_spark/core/hybrid_ps.py` |
