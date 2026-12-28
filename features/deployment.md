# DEP: deployment

Serves objective 1a.

## Targets

| Target | Purpose | Status |
|---|---|---|
| Local `mpirun` | Development and sync-mode benchmark | Implemented |
| Docker Compose, one host: root + 2 workers | Functional validation | Implemented |
| Docker Swarm, three nodes: Cell A (root + 2) and Cell B (root + 4) | Required evaluation | Implemented |
| Kubernetes | Secondary target | Planned, notes only (#33) |

| Cell | Ranks | Cores per rank | Heap per rank | Placement |
|---|---|---|---|---|
| A | 3 | 2 | 960 MB | Root on the manager, one worker on each worker VM |
| B | 5 | 1 | 480 MB | Root on the manager, two workers on each worker VM |

Both cells give the non-root workers 4 cores and 1920 MB of heap in total. The root rank
also computes on the symmetric path, so the total over all compute ranks is 6 cores and
2880 MB in Cell A, and 5 cores and 2400 MB in Cell B. Reports must state both totals.

## Requirements

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-DEP-001 | All ranks must run the same image, containing Python 3.11, Java 17, Open MPI and the product. | Implemented | `docker/Dockerfile` |
| MDS-DEP-002 | Each MPI rank must run in its own container. | Implemented | `docker/docker-compose.yml`, `docker/swarm/stack-mpj-spark.yml` |
| MDS-DEP-003 | All containers must mount the same shared storage at `/data`. | Implemented | `docker/docker-compose.yml`, `docs/p5-02-nfs-swarm.md` |
| MDS-DEP-004 | The root container must not offer to launch jobs until every worker accepts SSH. If a worker is not ready after 30 attempts, it must exit with an error. | Implemented | `docker/entrypoint.sh` |
| MDS-DEP-005 | Swarm images must carry a version tag and the source commit as a label. | Implemented | `scripts/build_and_distribute_image.sh`, `docker/Dockerfile` |
| MDS-DEP-006 | Swarm deployment must refuse an image whose commit label differs from the current checkout, unless explicitly overridden. | Implemented | `scripts/bootstrap_stack.sh` |
| MDS-DEP-007 | Core and heap settings must reach every rank, not only the root. | Implemented | `scripts/p5_run_cell.sh`, `docker/swarm/stack-mpj-spark.4w.yml` |
| MDS-DEP-008 | Switching from Cell B to Cell A must leave no Cell B workers running. | Partial | `scripts/bootstrap_stack.sh`; fixed, not yet confirmed on the Swarm ([GAP-12](../gaps.md#gap-12)) |
| MDS-DEP-009 | Containers must have enforced CPU and memory limits. | Planned | [MDS-ALC-004](allocation.md); #49 |
| MDS-DEP-010 | SSH private keys must not be stored in the image. | Planned | [GAP-13](../gaps.md#gap-13) |
| MDS-DEP-011 | The root should create workers for each job with a requested count and size. | Planned | #59 |
| MDS-DEP-012 | MPI core binding must be disabled where several ranks share a host, so each rank can use its full core budget. | Partial | Set by `scripts/run_collection.sh`; every driver warns if it is bound below its budget (`mpj_spark/workers/spark_session.py`, [GAP-20](../gaps.md#gap-20)) |

## Acceptance scenarios

**Stale image.** Given a new commit and an image built from the previous one, when the Swarm
stack is deployed without the override, then deployment stops before any service changes.

**Cell change.** Given Cell B is deployed, when Cell A is deployed, then exactly three ranks
are running. (Partial)
