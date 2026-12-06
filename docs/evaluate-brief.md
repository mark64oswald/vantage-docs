# Vantage Evaluate: value, integration and demo script

A shareable brief for the Programs pack and the Evaluation Layer. It names no customer,
vendor or partner. Technical detail: [evaluation-layer.md](evaluation-layer.md) and [programs-pack.md](programs-pack.md).
The whole product: [product-overview.md](product-overview.md), [features.md](features.md),
[integration.md](integration.md) and [demo-script.md](demo-script.md).

## Why

Health plans and risk-bearing provider groups spend heavily on outside programs (virtual
chronic care, behavioral health, MSK, urgent care, pharmacy management) and sign value-based
contracts whose economics depend on forecasts. Almost nobody checks those forecasts
afterwards in a disciplined way. Vendor guarantees are reconciled in spreadsheets, a year
late, and the question "was the model wrong, or did the program under-deliver, or did the
market move?" goes unanswered. The next deal is priced on the same assumptions.

Vantage closes the loop: every forecast it makes can be frozen as a record, checked against
what actually happened, and explained, and the evidence feeds the next forecast only after a
person signs off.

## What (the value, in one line each)

- **Before signing**: what a program returns for the buyer and the vendor, and the odds each
  guarantee is met, including what audio-only visits and the 2027 telehealth cliff do to it.
- **During the year**: the odds the vendor meets its guarantees now, from year-to-date
  aggregate actuals, and the refund to expect.
- **After the year**: why the result differed from the forecast, split exactly into
  engagement, effect size, cost trend, policy and mix, each labeled measured, estimated or
  assumed.
- **Over time**: a public, scored track record (every MSSP ACO, forecast two years ahead
  and scored when CMS publishes), and stated corrections when the bands are off.

## Messaging

- Headline: **"Forecasts you can hold us to."** Every number is frozen before the period,
  scored against what happened, and explained.
- Proof first: the public MSSP record. Two years ahead, the savings-rate forecast beats both
  simple baselines and the probability of earning shared savings beats the base rate. The
  record includes the years where it does not.
- Honesty is the feature: back-filled years are labeled and never count; bands that were
  too narrow or too wide get a recalibration proposal with its held-out result, signed off
  by an actuary, not tuned quietly. The same holds for new evidence from pilots and
  partners: it proposes a weights release, and a person decides.
- Aggregate only: no member data ever leaves the customer. Actuals are cells of 11 or more,
  and intake rejects anything that looks like an identifier.
- Same engine everywhere: console, REST API, CLI and Claude through MCP all read the same
  stored runs, so a number in a chat, a deck and an API call is the same number.

## Integration

```text
 customer / vendor systems            Vantage                                  people and tools
 ─────────────────────────            ───────                                  ────────────────
 contract terms (YAML)   ──────▶  term sets (vendor_guarantee, MA, ACO)
 aggregate dataset       ──────▶  engines: Programs pack, settlement,  ──▶  console (Evaluate)
                                  Stars, ACO, net risk                  ──▶  REST API, CLI
 aggregate actuals (CSV / API) ─▶ actuals intake (validated)            ──▶  Claude via MCP
 CMS public files        ──────▶  reference data (MSSP results, Stars)
                                  forecast registry, scorer, odds,
                                  attribution, recalibration + sign-off
```

- **Inputs**: an aggregate dataset (enrollment, risk and cost cells), contract terms as
  YAML, and actuals as aggregate rows (`subject_id, metric_key, period_start, period_end,
  value, n_units`) by CSV upload, REST (`POST /api/eval/actuals`) or MCP (`submit_actuals`), or,
  for a program vendor reporting on its own deals, machine to machine with a scoped partner
  key on `/api/partner/v1` ([partner-api-keys.md](partner-api-keys.md)).
- **Learning**: completed pilots and partner-posted results become evidence for a new
  weights release (one observation per deal, each deal's source shown). It goes live only
  after an actuary other than the proposer signs off.
- **Outputs**: stored runs with full provenance, forecasts of record, scorecards, odds and
  attribution, all readable by REST, CLI and MCP; the deal page doubles as the brief.
- **Deployment**: one container (console, API and MCP server), a DuckDB/MotherDuck database
  per organization, sign-in through the organization's identity provider.

## Demo script (16 minutes)

Setup: a local or staging environment seeded with `uv run python scripts/seed_eval_demo.py`
(synthetic Harborview and Bayside data, five vendor deals, two completed pilots and a pending weights proposal, the public MSSP back-test).

1. **The problem (1 min).** "You signed four vendor programs last year with performance
   guarantees. Which are on track, and when they miss, whose fault is it?"
2. **Price a program (3 min).** Program ROI: run the virtual hypertension card with its
   guarantee terms. Show buyer and vendor NPV, the engagement funnel, and P(meet) per
   guarantee. Switch the population to Original Medicare to show the telehealth cliff, and
   shift the visit mix toward audio-only to show the risk-adjustment trade-off.
3. **Freeze it (1 min).** Deals & Forecasts, "Freeze a forecast": the run becomes a record
   that cannot be edited, with a content hash and the seed to reproduce it.
4. **The watchlist (3 min).** Deals & Forecasts home: fee at risk, expected refund, deals
   off track. The hypertension deal sits at the top: enrollment ran low, the odds of meeting
   every guarantee fell from about one in two at signing. Pick the row: actuals against the
   frozen band, and the why-the-gap waterfall.
5. **The story page (4 min).** Open the deal. Read the four questions top to bottom: what we
   signed (hash verified), how it is tracking (odds now vs at signing, odds over time), why it
   differs (engagement measured, effect estimated, residual within noise), what we learn
   (observed engagement vs the assumption, and how that becomes evidence after sign-off).
6. **The public record (2 min).** The MSSP row: every ACO, two years ahead, scored by year
   against two baselines, plus the recalibration proposal and its held-out result.
7. **What we learn (1 min).** Calibration: the pending weights proposal from two
   completed hypertension pilots, each deal's source shown, waiting for an actuary's
   sign-off. Earlier forecasts still replay on the weights they used.
8. **Ask Claude (1 min).** "Which of our vendor deals is least likely to meet its
   guarantees, and why?" The answer comes from the same tools and numbers.

Close: "Every number you saw was frozen first and can be checked by anyone with the run id."
