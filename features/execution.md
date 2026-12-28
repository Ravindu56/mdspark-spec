# EXE: multi-driver execution

Serves objective 1a.

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-EXE-001 | The product must run N independent Spark drivers, one per compute rank, each with its own JVM and Spark session. | Implemented | `mpj_spark/workers/worker_mpi.py`, `mpj_spark/workers/spark_session.py` |
| MDS-EXE-002 | The partitioner must assign input line `i` to partition `i mod N`, so partition sizes differ by at most one line. | Implemented | `mpj_spark/core/file_manager.py`, `tests/unit/test_file_manager.py` |
| MDS-EXE-003 | Partitioning must stream the input. Memory use must not grow with file size. | Implemented | `mpj_spark/core/file_manager.py` |
| MDS-EXE-004 | An empty input must produce N empty partitions without an error in the partitioner. | Implemented | `tests/unit/test_file_manager_edge.py` |
| MDS-EXE-005 | Partition files must be on storage that every rank can read. | Partial | Fixed, not yet confirmed across containers ([GAP-04](../gaps.md#gap-04)) |
| MDS-EXE-006 | Concurrent runs that share storage must not overwrite each other's partitions. | Implemented | `tests/unit/test_run_partitions.py` |
| MDS-EXE-007 | On the coordinated path, no worker may start processing until every worker has reported ready. | Implemented | `mpj_spark/core/root_mpi.py` |
| MDS-EXE-008 | The core budget must resolve in this order: `SLOTS_OVERRIDE`, explicit argument, computed default. | Implemented | `mpj_spark/workers/spark_session.py`, `tests/unit/test_spark_session.py` |
| MDS-EXE-009 | The heap must resolve in this order: `SPARK_DRIVER_MEMORY`, explicit argument, then 75% of RAM divided by the number of drivers with a 512 MB floor. | Implemented | `mpj_spark/workers/spark_session.py`, `tests/unit/test_spark_session.py` |
| MDS-EXE-010 | An unreadable core or memory value must stop session creation with an error that names the variable. | Implemented | `mpj_spark/workers/spark_session.py` |
| MDS-EXE-011 | Each driver must log its effective core count, heap, and where each value came from. | Implemented | `mpj_spark/workers/spark_session.py` |
| MDS-EXE-012 | If any worker reports an error, the job must exit with a non-zero code. | Implemented | `tests/unit/test_root_mpi_failure_exit.py`, `tests/unit/test_worker_mpi_error_report.py` |
| MDS-EXE-013 | The loss of a rank must end the job within a bounded, configurable time. | Partial | Confirmed on one host; no configurable limit ([GAP-07](../gaps.md#gap-07)) |
| MDS-EXE-014 | A job must need at least two MPI ranks on the coordinated path. | Implemented | `mpj_spark/core/main_mpi.py` |
| MDS-EXE-015 | Installing the package must install every library it imports. | Partial | Declared; a clean install has not been run ([GAP-08](../gaps.md#gap-08)) |

## Acceptance scenarios

**Balanced split.** Given an input of 10 lines and 4 drivers, when the job partitions it,
then the partitions hold 3, 3, 2 and 2 lines, and together contain every input line once.

**Bad memory setting.** Given `SPARK_DRIVER_MEMORY=lots`, when a driver creates its Spark
session, then it fails with an error that contains the variable name and the value.

**Lost rank.** Given a running job, when one rank is killed, then the job exits non-zero
within the configured limit. (Planned)
