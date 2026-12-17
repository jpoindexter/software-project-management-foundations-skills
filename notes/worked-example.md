# Worked example — recover a slipping reporting release

This fictional scenario applies `$fspm-plan-project`, `$fspm-find-critical-path`, `$fspm-track-project-progress` and `$fspm-recover-project` together.

## Plan

A support lead needs to export a filtered queue and open the resulting CSV. At acceptance, the exported row count and fields must match the filtered queue for a representative dataset. Saved filters belong to a later release.

| Activity | Effort and timing assumption | Dependency | Evidence |
|---|---|---|---|
| Data contract | 2 workdays, Days 1–2 | Start | Support confirms fields and provides a representative fixture |
| Export implementation | 3 workdays, Days 3–5 | Data contract | Fixture exports in the agreed format |
| Acceptance run | 2 workdays, Days 6–7 | Export implementation | Export opens and matches expected rows and fields |
| Help article | 2 workdays, Days 3–4 | Data contract | Draft help article reviewed |

The data contract, export, and acceptance form the controlling chain. The acceptance milestone is forecast for Day 7. A support lead verifies the CSV on their usual machine, using evidence from the named dataset.

## Control and recover

At the end of Day 4, the implementation is open. The developer forecasts three workdays remaining because filtering behaves differently on archived records. The help article is complete. With unchanged dependencies and capacity, implementation is now forecast for Day 7 and acceptance for Day 9.

The lead proposes deferring archived-record export if the sponsor verifies that the accepted first release covers active queues only. If that revised scope is approved and the team forecasts one day to finish, implementation ends Day 5 and acceptance ends Day 7. If archived records are required, the Day 9 forecast is the decision baseline.

Record the sponsor’s scope decision on the plan, update the acceptance datasets if it changes, and check the end-to-end export at the revised milestone. Carry the original Day 7 commitment forward in the forecast history.
