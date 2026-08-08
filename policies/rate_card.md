# Rate Card & Floor CPMs

All figures are synthetic CPMs (cost per thousand impressions) in USD. The **hard floor** is the lowest CPM the agent may ever recommend for a daypart; a price below it must be escalated, not applied (see `yield_policy.md` §5).

## Standard Card CPM by Daypart

| Daypart | Card CPM | Hard Floor CPM |
|---|---|---|
| Prime | 40.00 | 25.00 |
| Weekend | 28.00 | 18.00 |
| Daytime | 18.00 | 11.00 |
| Late Night | 14.00 | 8.00 |
| All Day | 16.00 | 10.00 |

## Floor Adjustment Rules

- Floor changes are governed by `yield_policy.md` §2 (undersell) and §5 (hard limits).
- A floor cut lowers the segment's `current_floor_cpm` by the recommended percentage.
- The resulting floor must stay at or above the daypart **Hard Floor CPM** above. If a recommended cut would breach it, escalate instead.

## Market Multipliers (context only — not applied by the agent)

| Market | Multiplier |
|---|---|
| National | 1.00 |
| New York | 1.20 |
| Chicago | 1.05 |

These multipliers describe how card rates were originally set. The agent reads them as context but does not recompute floors from them.
