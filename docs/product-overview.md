# Vantage: product overview, value and messaging

A shareable overview of the whole product as of December 2026. It names no customer,
vendor or partner. Dollar figures come from synthetic demo data (Bayside Senior Health,
Harborview, Cedar Valley ACO); the method transfers, the figures do not.

Related: [features.md](features.md) (every module and function),
[integration.md](integration.md) (how data and systems connect),
[demo-script.md](demo-script.md) (the walkthrough),
[evaluate-brief.md](evaluate-brief.md) (the forecast-to-actual story on its own).

## Why

Medicare risk decisions are priced one domain at a time. A coding program is judged on
risk revenue, while its audit exposure sits with compliance. A Stars initiative is judged on
the bonus, while its cost effect sits with finance. A virtual care vendor is bought on a
savings claim that nobody checks in a disciplined way afterwards. The four domains move
together: risk revenue, audit liability, quality bonus and medical cost. When they are
priced separately, the same intervention is counted as a win in one place and a surprise
in another.

There is a second gap. Forecasts are rarely held to account. Vendor guarantees are
reconciled a year late in spreadsheets, and when a result misses, nobody can say whether
the model was wrong, the program under-delivered or the market moved. The next deal is
priced on the same assumptions.

## What

**Vantage is a decision engine for Medicare risk contracts.** It tells a plan, a
risk-bearing group or an ACO what a decision is worth before they make it, and whether it
paid off afterwards.

- **A range, not a guess.** Every answer runs from P10 to P90 on seeded Monte Carlo draws,
  with risk revenue, RADV recovery, Star Ratings and medical cost moving together.
- **A receipt for every number.** Inputs, rules, weights and seed are stored with each run.
  The same inputs give the same answer, and an actuary can trace any figure.
- **Scored against what happened.** Forecasts are frozen before the period and checked
  after it, misses included. Weights change only when evidence beats the old ones and an
  actuary signs off.

It is an engine first. The Console is one way to use it. Claude and other AI assistants
(through MCP), partner products and a customer's own tools (through REST and the CLI) call
the same engine and get the same answer with the same receipt. Vantage does not run
operations. Coding, chart review, care programs and quality outreach stay with the vendors
who run them today. Vantage owns the strategy layer above them.

### Six kinds of decision

| Decision | The question it answers |
|---|---|
| Audit exposure | What RADV recovery looks like by contract and diagnosis source, under today's audit rules or proposed ones |
| Star Ratings | Where next year's rating lands, and what each measure point is worth |
| Bids | The bid assumption pack at P10, P50 and P90, with a source for every line |
| Programs and vendor ROI | What a care program (virtual care, behavioral health, MSK, urgent care, pharmacy) returns to the buyer and the vendor, and the odds each guarantee is met |
| Provider and ACO contracts | What a percent-of-premium contract or an ACO track settles at, before signing |
| Forecast vs actual | A forecast of record, tracked through the year, with the gap explained |

### Who it is for

- **Medicare Advantage plans**: strategy, actuarial, finance and compliance.
- **Risk-bearing provider groups**: paid a percent of premium and carrying the downside.
- **ACOs**: Shared Savings Program and LEAD track choices.
- **Partners and builders**: analytics vendors and care program vendors who embed the engine
  through MCP or the REST API.

## Value proposition

For the buyer of a decision:

1. **Price the whole balance sheet once.** One run shows the revenue, the audit offset, the
   bonus and the cost effect of a decision, so it is never a win in one place and a surprise
   in another. Net risk position = risk revenue change + RADV exposure change.
2. **Know the odds, not just the median.** Every result is a distribution. A contract that
   settles at a $4.7M median with a 45% chance of a deficit is a different decision from the
   median alone.
3. **Hold forecasts, and vendors, to account.** A forecast frozen before the year, tracked
   against aggregate actuals and explained after it turns vendor guarantees from a year-end
   argument into a monitored position.
4. **Learn without drifting.** Evidence from pilots and partners updates the weights through
   stated Bayesian rules, and a new weights release goes live only after a held-out test and
   an actuary's sign-off.
5. **Start without member data.** Inputs are aggregates with no cell under 11. There is no BAA
   to start, and member-level extracts never leave the customer.

For a partner:

1. **Add a priced decision to your product** without building the actuarial engine. Your
   screens, your data pipeline, our range and receipt.
2. **Show buyers a forecast of your program's value** before they sign, and report actuals
   against it during the year through a scoped partner key.
3. **Build a track record.** Every scored deal adds evidence that the buyer's actuary can
   inspect.

## Messaging

- **Headline**: "Know what a Medicare risk decision is worth before you make it. And whether
  it paid off after."
- **For the evaluation story**: "Forecasts you can hold us to." Every number is frozen
  before the period, scored against what happened, and explained.
- **Positioning**: an engine, not another dashboard. It complements the analytics, care
  programs and AI assistants a customer already runs instead of replacing them.
- **Proof first**: back-tested on years the engine never saw, on public CMS data. About 91%
  of rated contracts land within half a star. A 2.62% average miss on each ACO's savings
  rate over eight held-out years beats reusing last year's rate. The misses are published
  too.
- **Honesty is the feature**: back-filled years are labeled and never count toward the
  record; every parameter is tagged as rule text, CMS practice, literature prior or
  illustrative; a weights release that does no better stays off.
- **Same engine everywhere**: a number in a chat, a deck and an API call is the same number,
  with the same run id.

Words to avoid: "AI-powered" as a claim on its own, "guaranteed savings", "real-time" (the
engine prices decisions; it does not run operations), and any vendor or customer name.

## What is built (December 2026)

| Area | Status |
|---|---|
| Net risk and RADV audit exposure, under current and proposed audit rules | Built |
| Stars outlook, cut-point model and measure value | Built, back-tested |
| Bid Bridge and the bid assumption pack | Built |
| Scenario Studio and Program ROI across the four domains | Built |
| Programs pack: six vendor program cards under performance guarantees | Built |
| Forward settlement for percent-of-premium contracts, multi-contract P&L | Built |
| ACO track choice (Shared Savings Program and LEAD) with a public back-test | Built |
| Evaluation Layer: forecasts of record, actuals intake, scoring, guarantee odds, variance attribution, recalibration with sign-off | Built |
| Pilot and partner evidence into a weights release, gated on actuary sign-off | Built |
| Partner REST keys for posting aggregate actuals machine to machine | Built |
| Separate database per organization, sign-in through the organization's identity provider | Built |
| Hosted MCP server, REST API, CLI, Console and Brief | Live |
| Calibration of program effects on a design partner's outcomes | Next: needs a partner's actuals |
