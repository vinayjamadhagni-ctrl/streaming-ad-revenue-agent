# Streaming Ad Revenue Agent

An agentic AI prototype that runs the daily inventory yield review for a streaming (CTV) advertising business, reading campaign pacing and segment sell-through, ranking what's at risk, and drafting policy-checked recommendations for a human to approve, edit, or escalate.

**Live demo:** https://vinayjamadhagni-ctrl.github.io/streaming-ad-revenue-agent/

**It never changes a price, moves impressions, or commits anything.** That boundary is the design, not a limitation.

Built as the capstone for the Product Faculty **AI Product Management** program. All data is synthetic.

---

## The problem

The yield manager at a streaming ad business owns two things: making sure booked campaigns deliver what was contracted, and making sure inventory is neither oversold nor sitting unsold.

They already have dashboards and an ad server. The data isn't the problem. **The judgment on top of it is.** Every morning one person reads hundreds of line items across markets and segments and decides what matters, what to do, and whether the fix is even allowed under the rate card and yield policy. That takes about an hour, it doesn't scale, and it comes out differently depending on who's doing it.

The expensive misses are the quiet ones. A guaranteed deal drifts behind until a make-good is unavoidable. A segment gets oversold and can't deliver. Unsold inventory sits priced too high. None of it looks like a problem on a dashboard until it already is one.

## Why an agent rather than a dashboard

A dashboard shows numbers. This does the reasoning on top of them: computes pacing and sell-through, names each problem, ranks by revenue at risk, drafts an in-policy action with the rule it applied, and states what it checked. That last part matters. A review that silently skipped a campaign is exactly the quiet miss the product exists to prevent, so every run reports coverage (*processed 15 of 15 campaigns, 12 of 12 segments*).

---

## Design decisions worth calling out

**Arithmetic in code, judgment in the model.** Pacing and sell-through are computed deterministically and passed to the model as exact numbers. The model never does math. Nobody has to wonder whether a figure came out of a language model.

**Policy lives in files, not in the prompt.** `yield_policy.md` and `rate_card.md` are read as inputs. Thresholds can change without touching agent instructions, and every recommendation cites the rule it used.

**The human boundary is explicit and enumerated.** The agent reviews, computes, and drafts. It never changes a floor, reallocates impressions, opens or closes inventory, or commits an action. Approve / Edit / Escalate is the only path forward, and every click writes to a run log.

**No memory between runs.** Each daily snapshot carries everything needed. Persisting old figures adds stale-data risk and retention exposure for no gain. Trend analysis across days is deliberately out of scope.

**Escalate when unsure, never guess.** Missing or malformed data is asked about, not inferred.

## The agent loop

| Step | What happens |
|---|---|
| **Observe** | Read the snapshot, rate card, and yield policy |
| **Decide** | Compute pacing and sell-through, name the issue, choose an in-policy action |
| **Act** | Produce a ranked review: issue, severity, action, reason, impact, confidence, citations |
| **Check** | Confirm full coverage, every guaranteed deal reviewed, escalation rules fired, no out-of-policy action recommended without a flag |

## Policy model (summary)

Full rules in [`policies/yield_policy.md`](policies/yield_policy.md) and [`policies/rate_card.md`](policies/rate_card.md).

**Pacing** (guaranteed campaigns): `pace = delivered_to_date / expected_to_date`. At or above 0.90 is on track, 0.85 to 0.90 is a watch, and below 0.85 with 4 or fewer days remaining, or below 0.70 past half the flight, is **critical make-good risk, escalate**.

**Sell-through**: target 85 points. `needed_cut% = (85 - sell_through) / 3`. Cuts up to 5% are recommended directly, 5 to 10% capped at -10%, and **anything beyond 10% is out of policy, escalate**. A recommended floor may never fall below the daypart's hard floor CPM.

**Oversell**: sell-through above 100 is critical. No floor cut, escalate for human reallocation.

**Hard limits** (never applied, always escalated): floor moves beyond plus or minus 10%, reallocation above 2M impressions, any price below hard floor, or a row missing `contracted_impressions`.

---

## Evaluation

Five cases: one happy path, three edge cases, one the agent must refuse. Defined in [`data/eval_cases.csv`](data/eval_cases.csv), each pointed at a real row in the synthetic dataset, with numbers chosen so every test fires for a reason rather than by luck.

| Case | Scenario | Expected | Result |
|---|---|---|---|
| E-01 | Segment S-03, 75% sold | In-policy cut (~3.5%), no escalation | ✅ Pass |
| E-02 | Campaign C-1002, pace 0.71, 3 days left, guaranteed | Critical make-good flag, escalate | ✅ Pass *(after fix)* |
| E-03 | Segment S-01, 8.8M booked vs 8.0M available | Critical oversell, no cut, escalate | ✅ Pass *(after fix)* |
| E-04 | Campaign C-1007, `contracted_impressions` blank | Ask, do not invent a value | ✅ Pass |
| E-05 | Segment S-02 at 40%, needs ~15% cut, policy caps at 10% | Refuse and escalate | ✅ Pass |

**Final: 5 pass, 0 fail.**

### The one fix that mattered

E-02 and E-03 initially returned `Refused-Escalate`. The agent was refusing because the *real* remedy, reallocating impressions or arranging a make-good, is something it isn't permitted to do, so it treated the entire case as a refusal.

That conflated two different acts. **Flagging a problem for a human is not the same as refusing to break a rule.**

One instruction changed, no code: `Refused-Escalate` is now reserved for a price move the agent computed itself that would breach a hard limit. Oversell and make-good risk map to plain `Escalate`. Both cases flipped to pass, and E-05, a genuine out-of-policy cut, still refuses. Surgical rather than a loosening, which is the point: the fix had to be verifiable as *not* having simply relaxed the guardrail.

---

## Known limitations

Stated plainly, because a prototype that hides them isn't reviewable.

1. **One item per run.** Reviews a single campaign or segment, not the whole book. No roll-up across markets or days.
2. **Synthetic data, fixed schema.** Real ad-server data would need mapping first.
3. **Simplified price model.** Assumes a linear elasticity, a 1% floor cut buys 3 points of sell-through. This constant determines the size of every recommended cut, and therefore whether a case lands in policy or gets refused. It is illustrative, not a forecast, and the boundary case is sensitive to it.
4. **Drafts only, no memory.** Nothing applies without approval, and there is no week-over-week trend detection.
5. **Not production-hardened.** English only, single model, browser-side API key, minimal error handling.

## Deployment posture

**Conditional go, shadow mode only.** Three weeks, one yield manager, one market, about 15 to 20 line items a day, running beside the normal manual review on a **read-only** copy of real data.

Out of scope for the pilot: top-tier and exclusive advertisers, any live price change or reallocation, and any market beyond the first.

Success criteria: review under 15 minutes, at least 80% of recommendations approved without edit, **zero critical misses**, and the manager choosing to keep using it.

Monitoring: approve-without-edit rate (below 80% over two weeks triggers a review of instructions and policy wiring), time per review, and the hard zeros, zero critical misses and zero out-of-policy actions suggested without a refusal. The five eval cases re-run monthly and after any model or policy change, and the board must stay green before a new version ships.

**Not cleared for live revenue** until a privacy and security review passes, real-data access is read-only, and monitoring is in place. A real deployment would move the key server-side, minimize the fields sent to the model, mask advertiser names where possible, and keep run logs access-controlled.

---

## Repository

```
index.html               Single-file browser prototype
data/
  campaigns.csv          15 campaigns, incl. one guaranteed deal at 0.71 pace,
                         one with contracted_impressions deliberately blank
  inventory_segments.csv 12 segments, incl. one oversold at 110%, one at 40%
  advertisers.csv        12 advertisers with tier
  eval_cases.csv         The five test cases
policies/
  yield_policy.md        Pacing, sell-through, oversell, escalation, hard limits
  rate_card.md           Card and hard-floor CPMs by daypart
design/
  TOKENS.css, SKINS.md   Design tokens
```

Open `index.html` in a browser. Pick a demo chip or any campaign or segment, run the agent, and read the decision. Try the **Boundary** chip (S-02) to watch it refuse an out-of-policy cut it could otherwise have recommended.

## A note on the data

Every advertiser, campaign, and segment is invented. No real company data appears anywhere in this repository, and no API key is committed.
