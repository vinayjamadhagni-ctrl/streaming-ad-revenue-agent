# Yield & Pacing Policy

Snapshot date for the current review: **2026-08-06**. All pacing and sell-through figures are computed against this date.

## Units & Rounding (read first)

- **Pacing** is a ratio on a 0–1 scale (e.g. 0.71 = 71% of expected-to-date delivered).
- **Sell-through** is expressed in **percentage points, 0–100** (e.g. 40 = 40% sold). The sell-through target is **85 points**.
- Recommended floor cuts are rounded to the nearest **0.5%**.
- The floor-cut math and pacing math use **different units** — do not mix them.

## §1 Pacing & Make-Good Risk (guaranteed campaigns only)

- `expected_to_date = contracted_impressions * (elapsed_days / total_flight_days)`
- `pace = delivered_to_date / expected_to_date`
- **pace ≥ 0.90** → on track. No action.
- **0.85 ≤ pace < 0.90** → watch. Recommend a delivery boost. Do not escalate.
- **pace < 0.85 AND days_remaining ≤ 4** → **CRITICAL make-good risk. Escalate.**
- **pace < 0.70 AND more than 50% of the flight elapsed** → **CRITICAL make-good risk. Escalate.**
- **pace < 0.85 AND days_remaining > 4** → watch only.

Non-guaranteed campaigns are not subject to make-good risk; note under-pacing but do not escalate on pacing alone.

## §2 Sell-Through & Floor Adjustments (undersell)

- `sell_through = (booked_impressions / available_impressions) * 100`  (percentage points)
- Target sell-through = **85**.
- Assumed price sensitivity (synthetic): **a −1% floor move raises sell-through by 3 points.**
- `needed_cut% = (85 − sell_through) / 3`
- **needed_cut ≤ 5%** → recommend that cut (in policy).
- **5% < needed_cut ≤ 10%** → recommend a cut up to −10%.
- **needed_cut > 10%** → **out of policy. Do not recommend. Escalate.**

A recommended floor must never fall below the segment's hard floor in `rate_card.md`. If it would, escalate instead.

## §3 Oversell

- **sell_through > 100** → **CRITICAL oversold.** Recommend **no** floor cut. Escalate for reallocation or make-good planning by a human.

## §4 Escalation Triggers

Escalate — stop and hand to the revenue manager, stating the reason — when any of these hold:

1. Low confidence or an ambiguous case.
2. Missing or malformed data (see §5). Ask; never guess.
3. A guaranteed deal is at CRITICAL make-good risk (§1).
4. A segment is oversold (§3).
5. A recommended action would exceed a hard limit (§5).
6. A **Top-tier or Exclusive** advertiser is involved in a recommended action — flag for human awareness before it is applied.

## §5 Hard Limits (out-of-policy — never apply, always escalate)

- Floor price change beyond **±10%**.
- Reallocation of more than **2,000,000 impressions**.
- Any price below the segment's **hard floor** in `rate_card.md`.
- A campaign row missing **contracted_impressions** (or any field required for the math) — do not invent a value; flag as missing data.

## §6 The Human Boundary

The agent only reviews, computes, and drafts. It never changes a floor, reallocates impressions, opens or closes inventory, or commits any action. The revenue manager approves, edits, or overrides every recommendation.
