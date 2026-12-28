# PRD: resource prediction

Serves objectives 2a and 2b. The model card in the implementation repository
(`docs/p6-model-card.md`) is the authority for model choice and accuracy figures.

## Interface

**Input, known before launch:** workload, dataset size in MB, number of drivers, cores per
driver, planned iterations, number of features, and `k` for K-Means.

**Output, for each driver:** CPU p95 and mean in cores; memory p95 and peak of the largest
driver in MB; an upper bound for each; status; reasons; the source of each number; and the
model version.

| Status | Meaning | What the consumer must do |
|---|---|---|
| `ok` | Inside the measured range | Use the upper bound, with the allocator's margin |
| `out_of_domain` | Outside the measured range | Use the upper bound, never the point estimate |
| `unsupported` | No training data for this workload | Use the static fallback |

## Requirements

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| MDS-PRD-001 | The predictor must use only inputs known before launch. | Implemented | `mpj_spark/resource_prediction/predictor.py` |
| MDS-PRD-002 | A missing or invalid required input must be rejected with every problem listed. | Implemented | `tests/unit/test_predictor.py` |
| MDS-PRD-003 | A request outside the measured range must be flagged with the reason, including when only the data per driver is out of range. | Implemented | `tests/unit/test_predictor.py` |
| MDS-PRD-004 | A workload without training data must return `unsupported` and no numbers. | Implemented | `tests/unit/test_predictor.py` |
| MDS-PRD-005 | Every prediction must include an upper bound intended to cover 90% of real use. | Partial | K-Means CPU p95 covers 75% on the test split ([GAP-16](../gaps.md#gap-16)) |
| MDS-PRD-006 | Training and test data must be split by configuration, never by row, and existing test configurations must stay in the test set. | Implemented | `config/phase6_splits.json`, `tests/unit/test_local_data.py` |
| MDS-PRD-007 | Data collected before the Open MPI binding fix must not be used. | Implemented | `mpj_spark/resource_prediction/local_data.py`, `docs/predictor_handoff.md` |
| MDS-PRD-008 | Memory upper bounds must be validated under enforced container limits. | Planned | [GAP-16](../gaps.md#gap-16); #95 |
| MDS-PRD-009 | Training data must record the sync mode of each run. | Planned | #95 |

## Validity

Predictions apply only to the host they were measured on, with one job at a time, 1 to 3
drivers, a heap of 3072 MB per K-Means driver and 6144 MB per logistic-regression driver,
and a thread cap equal to the core count.

**The Swarm cells are outside this range.** They use 480 MB and 960 MB heaps, other hosts,
and, in Cell B, more than 3 drivers. The predictor flags the driver count, but its default
feature set does not include the heap, so it cannot flag that difference. See
[GAP-17](../gaps.md#gap-17).
