# MPI protocol

Applies to the coordinated path unless stated. Lower-case operations send pickled Python
objects; upper-case operations send `float64` buffers.

## Communicators

| Communicator | Members | Used for |
|---|---|---|
| `COMM_WORLD` | Root (0) and workers (1 to N) | Configuration, results, root-served parameters |
| Worker communicator | Workers only, renumbered 0 to N-1 | FedAvg, dense Allreduce, gossip, seed broadcast |

Every rank in `COMM_WORLD`, including the root, must call `Split` once after the go signal.

## Tags

| Tag | Name | Direction | Content |
|---|---|---|---|
| 10 | `TAG_CONFIG` | Root to worker | Job configuration |
| 20 | `TAG_RESULT` | Worker to root | `worker_id`, `status`, `result`, and `error` on failure |
| 21 | `TAG_TIMING` | Worker to root | `worker_id`, `init_time`, `load_time`, `processing_time`, `total_time` |
| 30 | `TAG_ALLREDUCE_UP` | Worker to root | Model update |
| 31 | `TAG_ALLREDUCE_DOWN` | Root to worker | New global state |
| 35 | `TAG_GOSSIP_EXCHANGE` | Worker to worker | Neighbour state |
| 40, 41 | `TAG_REASSIGN_BCAST`, `TAG_REASSIGN_STATS` | Both | Older K-Means reassignment; no worker code answers it |
| 50 | `TAG_READY` | Worker to root | Session ready |
| 60 | `TAG_GO` | Root to worker | Start |

Each worker must send exactly one result and then exactly one timing message, also when it
fails. The root waits for both.

## Order

`CONFIG`, `READY`, `GO`, `Split`, synchronisation rounds, `RESULT`, `TIMING`.

## Synchronisation messages

**FedAvg** (`gather`, then `bcast`, on the worker communicator)
- K-Means up: `centroids`, `row_count`, `cluster_counts`, `local_wcss`. Down: `centroids`,
  `global_wcss`, `iteration`.
- Logistic regression up: `weights`, `intercept`, `row_count`, `rank`, `loss_start`. Down:
  `weights`, `intercept`, `iteration`, `global_loss`.

**Async parameter server** (tags 30 and 31)
- Up: `weights`, `intercept`, `row_count`, `rank` (world rank), `worker_round`,
  `base_version`.
- Down: `weights`, `intercept`, `global_version`, `staleness`.
- K-Means sends its centroid matrix as `weights` and 0.0 as `intercept`.

**Hybrid**
- Dense channel: `Allreduce(SUM)` of `(rows_i / total_rows) × parameters_i`.
- Scalar channel, up: `intercept`, `row_count`, `rank`, `worker_round`. Down: `intercept`
  (row-weighted mean), `iteration`, `type`.
- For K-Means, `intercept` carries WCSS per row.
- The root serves exactly the configured number of rounds, so workers must not stop early.

**Gossip** (tag 35, paired `sendrecv`)
- Logistic regression: `weights`, `intercept`, `row_count`, `rank`, `worker_round`.
- K-Means: `centroids`, `row_count`, `rank`.
- At fan-out `f`, a driver contacts ring distances 1 to `min(f, N/2)` in both directions.

**Per-iteration Allreduce** (symmetric path, `COMM_WORLD`)
- K-Means: sums (`k × d`), counts (`k`), then WCSS (1). Rank 0 broadcasts the stop flag.
- Logistic regression: gradient (`d`), then loss (1). Rank 0 broadcasts the stop flag.

## Compatibility

All ranks run the same image, so messages carry no version number. Any change to a tag,
field or order is a breaking change and must be made on every rank at once.
