# WKL: workloads

Serves objective 1c.

## WordCount

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-WKL-001 | WordCount must lower-case the text, split it on whitespace, and return the total count of each word across all partitions. | Implemented | `mpj_spark/applications/wordcount.py`, `tests/unit/test_key_value.py` |
| MDS-WKL-002 | The multi-driver counts must equal the single-driver Spark counts exactly. | Implemented | `tests/phase3/test_wordcount_mpi_vs_baseline.py` (not run for this version) |

## K-Means

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-WKL-010 | All drivers must start from the same seed centroids, chosen by k-means++ on a sample of one partition and broadcast. | Implemented | `mpj_spark/applications/kmeans/local_iteration.py` |
| MDS-WKL-011 | With Allreduce, new centroids must be the global coordinate sum divided by the global count for each cluster. | Implemented | `mpj_spark/applications/kmeans/allreduce.py`, `tests/phase3/test_kmeans_allreduce.py` |
| MDS-WKL-012 | Training must stop when the Frobenius norm of the change between **consecutive** global centroid sets is below `tol`, or at the iteration limit. | Partial | Met by FedAvg; Allreduce compares against the wrong iteration ([GAP-01](../gaps.md#gap-01)) |
| MDS-WKL-013 | The same data, seed, rank count and settings must give the same centroids. | Partial | Clock-based reseeding of empty clusters ([GAP-06](../gaps.md#gap-06)) |
| MDS-WKL-014 | Reported total WCSS must be the sum over all rows once, using the returned centroids. | Partial | `tests/unit/test_kmeans_fedavg_wcss.py`; approximate for gossip and async, and measured before the last update for Allreduce ([GAP-09](../gaps.md#gap-09)) |
| MDS-WKL-015 | Local modes must run 5 Lloyd iterations per round by default. An empty cluster must keep its position. | Implemented | `mpj_spark/applications/kmeans/common.py`, `tests/unit/test_kmeans_common.py` |

## Logistic regression

Labels are binary (0 or 1).

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-WKL-020 | With Allreduce, features must be standardised with the global mean and standard deviation, not per-partition values. | Implemented | `mpj_spark/applications/logreg/local_gradient.py`, `tests/logreg/test_local_gradient.py` |
| MDS-WKL-021 | The Allreduce update must be `w = w - lr_t (g + reg·w)`, with `g` the mean of the ranks' gradients and `lr_t` following cosine decay. | Implemented | `mpj_spark/applications/logreg/allreduce.py`, `tests/logreg/test_allreduce.py` |
| MDS-WKL-022 | Allreduce training must stop when the global loss changes by less than `tol` between epochs, or at the epoch limit. | Implemented | `mpj_spark/applications/logreg/allreduce.py` |
| MDS-WKL-023 | FedAvg, async, hybrid and gossip must continue each round from the current shared model, using the same L-BFGS-B solver and the objective: mean log-loss + `0.5·reg·‖w‖²`, with an unregularised intercept. | Implemented | `mpj_spark/core/warm_start_lr.py`, `tests/unit/test_warm_start_lr.py`, `tests/unit/test_logreg_warm_modes.py` |
| MDS-WKL-024 | FedAvg must stop when the relative change in global loss is at most `loss_tol` (default `1e-4`). A value of 0 or less must disable early stopping. | Implemented | `tests/unit/test_logreg_fedavg_early_stop.py` |
| MDS-WKL-025 | FedAvg, async, hybrid and gossip must return final loss and training accuracy for the returned model on each driver's partition. | Implemented | `tests/unit/test_logreg_fedavg_final_loss.py`, `tests/unit/test_logreg_warm_modes.py` |
| MDS-WKL-026 | An empty partition after cleaning must raise an error that names the partition. | Implemented | `mpj_spark/applications/logreg/warm_common.py` for the four modes in 023 |
| MDS-WKL-027 | Every logistic-regression mode must fit an intercept. | Partial | Allreduce always returns 0.0 ([GAP-10](../gaps.md#gap-10)) |

## Acceptance scenarios

**K-Means stop rule.** Given centroid sets `C0`, `C1`, `C2` from successive iterations, when
the second iteration ends, then the recorded shift is `‖C2 - C1‖`, not `‖C2 - C0‖`.

**Same model at any split.** Given the same dataset and settings, when logistic regression
runs with Allreduce on 3 and on 5 ranks, then the final global loss agrees to 6 decimal
places.
