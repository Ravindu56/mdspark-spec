# Known gaps

Differences between this spec and the implementation. They were found at commit `3394649`;
fixes are in `dev` (`4fa0cd1`, `872db2f`, merged by PR #107). When a gap is
closed, update the requirement status, and move the entry to the end with the closing commit.

**Basis** says how the gap was established. *Reproduced* means it was run on 2026-12-28 in
an isolated copy, with 3000 synthetic rows. *Code* means it was found by reading the source
and has not been run. *Documented* means the implementation repository already records it.

| Gap | Summary | Priority | Basis |
|---|---|---|---|
| [GAP-04](#gap-04) | Coordinated path writes partitions outside shared storage | High | Code |
| [GAP-07](#gap-07) | Losing a rank can block the job | High | Documented |
| [GAP-08](#gap-08) | Package metadata omits required libraries | Medium | Code |
| [GAP-10](#gap-10) | Logistic regression modes use different objectives; queue FedAvg restarts each round | High | Code |
| [GAP-12](#gap-12) | Cell B workers survive a change to Cell A | Medium | Documented |
| [GAP-13](#gap-13) | SSH private key is built into the image | High | Code |
| [GAP-15](#gap-15) | Result files lack run identity and dropped-row counts | Medium | Code |
| [GAP-16](#gap-16) | Predictor upper bounds are not validated under limits | High | Documented |
| [GAP-17](#gap-17) | Predictor does not cover the Swarm cells | High | Code |
| [GAP-18](#gap-18) | Documented commands do not work | Low | Code |
| [GAP-19](#gap-19) | Cells A and B do not have equal total compute | High | Code |

## GAP-04

**The coordinated path writes partitions outside shared storage.** Affects MDS-EXE-005.

**Status:** Fixed at `872db2f`: both paths use `MPJ_SHARED_STORAGE`. It stays open until a coordinated run across containers confirms it.

`run_root_mpi` partitions into the package's `data` folder, which is `/app/data` in the image.
The container mounts share only `/data`. Workers in other containers should therefore be
unable to read their partitions. This was not tested in containers. The Swarm grid uses the
symmetric path, which writes to `MPJ_SHARED_STORAGE`, and is not affected.

**Close when:** both paths use `MPJ_SHARED_STORAGE`, checked by a run across containers.

## GAP-07

**Losing a rank can block the job.** Affects MDS-EXE-012 and MDS-EXE-013.

**Status:** Mostly fixed at `a3df8c7` and `872db2f`: on one host, a killed rank ended the job in 10 s and a failed Spark session in 6 s, including start-up. Still open: a rank lost with its host or container was not tested, and there is no configurable limit.

A killed rank can leave the others waiting in a collective until the campaign runner's
90-minute timeout. A related case, found by reading the code: a worker whose Spark session
fails to start reports the error but skips the `Split` that every other rank must join.

**Close when:** killing one rank, and failing one Spark session, both end the job within the
configured limit.

## GAP-08

**Package metadata omits required libraries.** Affects MDS-EXE-015.

**Status:** The missing libraries are declared since `872db2f`. It stays open until a clean `pip install .` is run.

`pyproject.toml` does not list `scipy`, `scikit-learn` or `joblib`, which the package imports.
`requirements.txt` covers them, so the Docker image is not affected, but `pip install .` is.

**Close when:** a clean `pip install .` can import every module.

## GAP-10

**Logistic regression modes use different objectives.** Affects MDS-SYN-014 and MDS-WKL-027.

**Status:** Reduced at `872db2f`: `none` and `ps_sync_fedavg_queue` now use the same objective, solver and warm start as the other coordinated modes. Only `allreduce_mpi` still differs (second table row). Compare it with other modes only with that caveat. The text below describes the state before the fix.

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

## GAP-12

**Cell B workers survive a change to Cell A.** Affects MDS-DEP-008.

**Status:** Fixed at `9f975c2` (PR #106): `bootstrap_stack.sh` prunes old services, checks that
exactly the cell's services exist, and waits for the update to finish. It was tested only against
a simulated cluster, so it stays open until it is run on the Swarm.

Workers 3 and 4 keep running and must be removed by hand. The placement check can also fail
just after a redeployment, and passes when run again.

**Close when:** a B-to-A change leaves exactly three ranks and passes the check first time.

## GAP-13

**The SSH private key is built into the image.** Affects MDS-DEP-010.

**Status:** Reduced at `872db2f`: Compose publishes SSH on localhost only. The key is still in the image. The fix changes the deployment scripts, which the allocator work (#49) is also changing, so it follows that work.

The Dockerfile generates `/root/.ssh/id_rsa` during the build and disables host-key checking.
Anyone with the image can log in as root to any container built from it that they can reach.
The Compose file also publishes the root container's SSH on host port 2222. Do not push the
image to a public registry.

**Close when:** keys are supplied at deployment, and SSH is not published by default.

## GAP-15

**Result files lack run identity and dropped-row counts.** Affects MDS-OBS-005 and
MDS-OBS-008.

**Status:** Mostly fixed at `872db2f`: each run writes `run_manifest.json` with commit, mode, parameters, dataset checksum and dropped rows. Still open: the per-rank `throughput` field has no label.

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

**Status:** The README was corrected at `872db2f`, but not every command has been run. `sweep_phase2.sh` and `run_tests.sh` still call the removed `main.py`.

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

# Closed gaps

Evidence is unit tests in the implementation plus live runs on one host with small data.

## GAP-01

**K-Means Allreduce measures shift over two iterations.** Closed at `4fa0cd1`: the shift is taken between consecutive sets; a test with known centroid sets confirms it.

## GAP-02

**Three K-Means sync modes run the wrong algorithm on part of the data, then crash.** Closed at `872db2f`: `none` trains independent K-Means drivers, `allreduce_mpi` uses all rows, and `ps_sync_fedavg_queue` is rejected before training; run live with two workers.

## GAP-03

**Older `--gossip` flag crashes.** Closed at `872db2f`: `--gossip` means `--sync-mode gossip`; the other older flags are removed.

## GAP-05

**Concurrent runs overwrite partitions.** Closed at `4fa0cd1`: each run partitions into its own folder; two runs on one storage at the same time both succeeded.

## GAP-06

**K-Means data and empty-cluster reseeding are not reproducible.** Closed at `4fa0cd1`: the generator honours `--seed`, and reseeding uses the run seed. Files generated earlier still cannot be recreated from their seed.

## GAP-09

**WCSS is not comparable between modes.** Closed at `872db2f`: the root scores the one final model over all rows, outside the timed section.

## GAP-11

**K-Means results are saved under `logreg_` names.** Closed at `872db2f`: file names contain the workload, and K-Means hybrid records both channel times.

## GAP-14

**Load time is always about zero on the coordinated path.** Closed at `872db2f`: loading is timed in the loaders. WordCount reads inside its job, so its load time is 0.

## GAP-20

**Correct core binding depends on the launching script.** Closed at `872db2f`: each driver compares its allowed CPUs with its core budget at start-up and warns.
