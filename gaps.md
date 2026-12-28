# Known gaps

Differences between this spec and the implementation at commit `3394649`. When a gap is
closed, update the requirement status, and move the entry to the end with the closing commit.

**Basis** says how the gap was established. *Reproduced* means it was run on 2026-12-28 in
an isolated copy, with 3000 synthetic rows. *Code* means it was found by reading the source
and has not been run. *Documented* means the implementation repository already records it.

| Gap | Summary | Priority | Basis |
|---|---|---|---|
| [GAP-01](#gap-01) | K-Means Allreduce measures shift over two iterations | High | Reproduced |
| [GAP-02](#gap-02) | Three K-Means sync modes run the wrong algorithm on part of the data, then crash | High | Reproduced |
| [GAP-03](#gap-03) | Older `--gossip` flag crashes | Medium | Reproduced |
| [GAP-04](#gap-04) | Coordinated path writes partitions outside shared storage | High | Code |
| [GAP-05](#gap-05) | Concurrent runs overwrite partitions | Medium | Code |
| [GAP-06](#gap-06) | K-Means data and empty-cluster reseeding are not reproducible | High | Code |
| [GAP-07](#gap-07) | Losing a rank can block the job | High | Documented |
| [GAP-08](#gap-08) | Package metadata omits required libraries | Medium | Code |
| [GAP-09](#gap-09) | WCSS is not comparable between modes | Medium | Documented |
| [GAP-10](#gap-10) | Logistic regression modes use different objectives; queue FedAvg restarts each round | High | Code |
| [GAP-11](#gap-11) | K-Means results are saved under `logreg_` names | Low | Code |
| [GAP-12](#gap-12) | Cell B workers survive a change to Cell A | Medium | Documented |
| [GAP-13](#gap-13) | SSH private key is built into the image | High | Code |
| [GAP-14](#gap-14) | Load time is always about zero on the coordinated path | Medium | Code |
| [GAP-15](#gap-15) | Result files lack run identity and dropped-row counts | Medium | Code |
| [GAP-16](#gap-16) | Predictor upper bounds are not validated under limits | High | Documented |
| [GAP-17](#gap-17) | Predictor does not cover the Swarm cells | High | Code |
| [GAP-18](#gap-18) | Documented commands do not work | Low | Code |
| [GAP-19](#gap-19) | Cells A and B do not have equal total compute | High | Code |
| [GAP-20](#gap-20) | Correct core binding depends on the launching script | Medium | Documented |

## GAP-01

**K-Means Allreduce measures shift over two iterations.** Affects MDS-WKL-012.

`run_kmeans_allreduce` compares the new centroids with `prev_centroids`, which holds the set
from two updates earlier. In an 8-iteration run, the recorded shift matched `‖C(n) - C(n-2)‖`
at every iteration from the second onward. At iteration 8 it recorded 0.99857, while the real
one-step shift was 0.36488. Iteration 1 is compared with zeros.

The centroids themselves are correct. The recorded shift is wrong, and the stop test can fire
late, which adds iterations and run time. Fix this before the Phase 5 K-Means grid.

**Close when:** a test with three known centroid sets confirms the one-step shift.

## GAP-02

**Three K-Means sync modes run the wrong algorithm on part of the data, then crash.**
Affects MDS-SYN-001 and MDS-SYN-003.

With `main_mpi --app kmeans`, the modes `none`, `allreduce_mpi` and `ps_sync_fedavg_queue` all
reach the Allreduce runner. That runner splits its input again, but its input is already one
worker's partition. With two workers and 3000 rows, only 1500 rows were used. The root then
fails with `KeyError: 'row_count'`, because the result has different field names. `none` and
`allreduce_mpi` were reproduced; `ps_sync_fedavg_queue` takes the same branch.

This blocks the K-Means part of Baseline 2 (#51), which needs a real no-synchronisation mode.

**Close when:** `none` trains independent K-Means drivers, and the other two either work on
all rows or are rejected before training.

## GAP-03

**The older `--gossip` flag crashes.** Affects the CLI contract.

`--app kmeans --gossip` trains with FedAvg and then fails while creating `GossipAggregator`,
because the fan-out is unset. Setting a fan-out is not expected to help: the code shows that
no worker sends the messages the root would wait for, and none answers `--reassign`.

**Close when:** the older flags are removed, or map to `--sync-mode gossip`.

## GAP-04

**The coordinated path writes partitions outside shared storage.** Affects MDS-EXE-005.

`run_root_mpi` partitions into the package's `data` folder, which is `/app/data` in the image.
The container mounts share only `/data`. Workers in other containers should therefore be
unable to read their partitions. This was not tested in containers. The Swarm grid uses the
symmetric path, which writes to `MPJ_SHARED_STORAGE`, and is not affected.

**Close when:** both paths use `MPJ_SHARED_STORAGE`, checked by a run across containers.

## GAP-05

**Concurrent runs overwrite partitions.** Affects MDS-EXE-006.

Partition names contain only an index, so two jobs on the same storage write the same files.

**Close when:** each run partitions into its own folder.

## GAP-06

**K-Means data and empty-cluster reseeding are not reproducible.** Affects MDS-WKL-013.

1. The K-Means dataset generator accepts `--seed` but never uses it. `stage_datasets.sh`
   records `seed=42` for files that cannot be regenerated from that seed. The recorded MD5
   values still identify the existing files, so keep those files.
2. When a cluster is empty, Allreduce picks its replacement using the system clock.

**Close when:** two generations with one seed have equal checksums, and reseeding uses the run
seed.

## GAP-07

**Losing a rank can block the job.** Affects MDS-EXE-012 and MDS-EXE-013.

A killed rank can leave the others waiting in a collective until the campaign runner's
90-minute timeout. A related case, found by reading the code: a worker whose Spark session
fails to start reports the error but skips the `Split` that every other rank must join.

**Close when:** killing one rank, and failing one Spark session, both end the job within the
configured limit.

## GAP-08

**Package metadata omits required libraries.** Affects MDS-EXE-015.

`pyproject.toml` does not list `scipy`, `scikit-learn` or `joblib`, which the package imports.
`requirements.txt` covers them, so the Docker image is not affected, but `pip install .` is.

**Close when:** a clean `pip install .` can import every module.

## GAP-09

**WCSS is not comparable between modes.** Affects MDS-WKL-014.

Gossip sums the scores of different local models. Async is approximate. Allreduce reports WCSS
for the centroids that entered the last iteration, not the ones it returns.

**Close when:** every mode scores one final model over all rows.

## GAP-10

**Logistic regression modes use different objectives.** Affects MDS-SYN-014 and MDS-WKL-027.

| Mode | Solver | Standardised | Intercept |
|---|---|---|---|
| `allreduce_mpi` | Gradient descent, cosine decay | Yes, global | None, returns 0.0 |
| `ps_sync_fedavg_mpi`, `ps_async`, `hybrid_ps_allreduce`, `gossip` | Warm-started L-BFGS-B | No | Yes |
| `none`, `ps_sync_fedavg_queue` | Spark MLlib | Yes, per partition | Yes |

In `ps_sync_fedavg_queue`, the warm start calls a method that Spark does not have, and the
error is ignored. Each round therefore starts from zero, and extra rounds do not improve the
model. The other modes had the same defect until October 2026.

Differences between these three groups cannot be attributed to synchronisation alone.

**Close when:** all modes share one objective and local solver, or reports compare only
within a group.

## GAP-11

**K-Means results are saved under `logreg_` names.** Affects MDS-OBS-009 and MDS-SYN-013.

The async and hybrid servers write `logreg_async_ps_staleness.csv` and
`logreg_hybrid_scalar_ps.csv` for K-Means too, so runs that share a folder overwrite each
other. K-Means hybrid also records only the sum of its two channel times.

**Close when:** file names contain the workload, and both channel times are recorded.

## GAP-12

**Cell B workers survive a change to Cell A.** Affects MDS-DEP-008.

Workers 3 and 4 keep running and must be removed by hand. The placement check can also fail
just after a redeployment, and passes when run again.

**Close when:** a B-to-A change leaves exactly three ranks and passes the check first time.

## GAP-13

**The SSH private key is built into the image.** Affects MDS-DEP-010.

The Dockerfile generates `/root/.ssh/id_rsa` during the build and disables host-key checking.
Anyone with the image can log in as root to any container built from it that they can reach.
The Compose file also publishes the root container's SSH on host port 2222. Do not push the
image to a public registry.

**Close when:** keys are supplied at deployment, and SSH is not published by default.

## GAP-14

**Load time is always about zero on the coordinated path.** Affects MDS-OBS-004.

`run_worker_core` starts and stops the load timer with nothing between. Loading is counted as
processing time.

**Close when:** the load timer covers reading and caching the partition.

## GAP-15

**Result files lack run identity and dropped-row counts.** Affects MDS-OBS-005 and
MDS-OBS-008.

Per-rank files do not record the sync mode (K-Means), dataset, checksum or commit. Dropped
input rows are not counted. The K-Means `throughput` field is per rank but is not labelled so. The Phase 5 runner adds commit and plan at campaign level only.

**Close when:** every run writes one manifest with these fields.

## GAP-16

**Predictor upper bounds are not validated under limits.** Affects MDS-PRD-005 and
MDS-PRD-008.

No memory limit was enforced while the training data was collected. On the test split, 7% to
10% of runs used more memory than the upper bound. For K-Means CPU p95, the bound covers 75%
against a 90% target. Beyond the measured range, evidence rests on 3 configurations.

**Close when:** the criteria in #95 are met.

## GAP-17

**The predictor does not cover the Swarm cells.** Affects objective 2c.

Its training data comes from one 22-CPU host with 3072 MB and 6144 MB heaps and up to 3
drivers. Heap is not one of the default features, so a request for a 480 MB heap is accepted
without a warning. The allocator would be used on hosts the model has never seen.

**Close when:** the predictor is measured on the Swarm VMs, or allocation is evaluated on the
host where the training data was collected.

## GAP-18

**Documented commands do not work.** Affects the CLI contract.

The implementation README tells users to run `main.py`, which is no longer at the root;
`python -m mpj_spark.applications.logreg.allreduce`, which does nothing; and K-Means Allreduce
without the required `--input`. `mpj_spark_mpi.py` imports a deleted module when it has to
generate data.

**Close when:** every README command runs as written.

## GAP-19

**Cells A and B do not have equal total compute.** Affects MDS-EVL-003.

The experiment design fixes the budget of the non-root workers at 4 cores and 1920 MB. The
grid uses the symmetric path, where rank 0 also trains. Cell A therefore computes with 6
cores and 2880 MB, and Cell B with 5 cores and 2400 MB. This favours Cell A in the recorded
logistic-regression comparison.

**Close when:** total compute budgets match, or every report of the comparison states the
difference.

## GAP-20

**Correct core binding depends on the launching script.** Affects MDS-DEP-012.

With two ranks on one host, Open MPI can bind each rank to a single core, whatever `--cores`
says. The collection and validation scripts disable this, but a direct `mpirun` does not.

**Close when:** each driver checks its visible CPUs at start-up and fails, or warns, if there
are fewer than its core budget.
