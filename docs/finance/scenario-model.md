# Financial scenario model specification

This file defines a model to build from quotations and measured evidence. It
does not provide an investment forecast.

## Inputs

- Capital: building control, design, permitting, remediation, renovation,
  equipment, installation, network, contingency, escalation.
- Operating: staffing by role, benefits, consumables, replacements, power,
  water, maintenance, insurance, waste, software, communications, audit, and
  administration.
- Funding: award amount, eligible share, match, reimbursement lag, restrictions,
  award dates, bridge source, and closeout reserve.
- Service: capacity, available weeks, usable units, price unit, occupancy,
  maintenance downtime, bad debt, cancellations, and support cost.

## Required scenarios

| Case | Funding | Demand and availability | Decision use |
|---|---|---|---|
| Downside | Delayed or partial award | Low demand, higher downtime and cost | Demonstrate ability to pause or close without unfunded liability |
| Base | Only confirmed and reasonably evidenced sources | Independently supported operating assumptions | Evaluate limited pilot viability |
| Upside | Additional awards and stronger demand, both evidenced | Higher utilization only after capacity evidence | Inform expansion; never justify initial commitments |

## Model controls

- Put assumptions in an input sheet with source, date, owner, and confidence.
- Keep gross revenue distinct from contribution margin and net cash.
- Include all staffing, overhead, replacement, and closure obligations.
- Reconcile totals to the planning budget and funding pipeline.
- Add sensitivity analysis for price, utilization, service life, power cost,
  grant timing, and construction overrun.
- Have an independent reviewer check formulas before a gate decision.
