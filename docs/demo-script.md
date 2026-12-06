# Vantage demo script

A 25-minute walkthrough of the whole product, with a 10-minute cut. As of December 2026.
Every figure on screen comes from synthetic data: Bayside Senior Health (an MA plan),
Harborview (a 36K-member risk-bearing group), Cedar Valley ACO, and the public CMS record.
Say so once at the start. Name no customer, vendor or partner.

The forecast-to-actual segment on its own is in [evaluate-brief.md](evaluate-brief.md).

## Setup

- Sign in to the Console with an account in the demo organization. It is seeded with five
  vendor deals, two completed hypertension pilots, a pending weights proposal and the
  public MSSP record (the "Seed Evaluate demo" workflow, or locally
  `uv run python scripts/seed_eval_demo.py --org demo`).
- Have Claude open with the Vantage MCP connector added.
- Open the Brief in a second tab.

## The story in one line

"Know what a Medicare risk decision is worth before you make it, and whether it paid off
after. One engine, every answer a range with a receipt."

## Full walkthrough (25 minutes)

1. **The problem (2 min).** "Your coding program is judged on revenue, its audit exposure
   sits with compliance, the Stars bonus with quality, the cost effect with finance. And
   the vendor who promised savings is reconciled a year late in a spreadsheet." Vantage
   prices all four domains in one run and holds the forecast to account.

2. **Net risk and the audit rule (3 min).** Net Risk Position on Bayside: risk revenue
   against RADV exposure, by contract. Switch the policy set from current audit rules to the
   proposed rule. Open Audit Sources: exposure by diagnosis source, chart review and HRA
   carrying most of it. Point at the receipt: policy set, weights release, seed.

3. **Stars (2 min).** Stars Outlook: where next year's rating lands as a distribution, and
   what one point on a measure is worth. "91% of rated contracts land within half a star on
   years the model never saw."

4. **One lever, four domains (3 min).** Scenario Studio: add a care management program.
   Risk revenue, quality bonus, medical cost avoided and RADV exposure move together. The
   net is the number that matters.

5. **Buying a program (4 min).** Program ROI, Programs pack: the virtual hypertension card
   with its vendor guarantee terms. Buyer NPV and vendor NPV, the engagement funnel, P(meet)
   for each guarantee. Switch the population to Original Medicare to show the 2027
   telehealth cliff. Shift the visit mix toward audio-only to show the risk-adjustment
   trade-off.

6. **The contract (3 min).** Forward Settlement on Harborview: the percent-of-premium
   contract's settlement in 2029, $4.7M median with a 45% chance of a deficit. Then
   Multi-contract P&L: the group's contracts on the same draws. For an ACO audience, show
   ACO Track Choice instead.

7. **Hold it to account (5 min).** Deals & Forecasts.
   - Freeze the hypertension forecast: immutable, hashed, replayable.
   - The watchlist: fee at risk, expected refund, deals off track. The hypertension deal is
     at the top because enrollment ran low; the odds of meeting every guarantee fell from
     about one in two at signing.
   - Open the deal: actuals against the frozen band, then the why-the-gap waterfall.
     Engagement is measured, effect size estimated, the residual within noise.
   - The public MSSP record: every ACO, two years ahead, scored against two baselines.

8. **Learning, with a person in the loop (2 min).** Calibration: the pending weights
   proposal built from two completed hypertension pilots. Each deal's source is shown,
   so an actuary can tell results the plan measured from results a program vendor posted
   through its partner key. The proposal
   cannot go live until an actuary other than the proposer signs off, and a forecast frozen
   earlier still replays on the weights it used.

9. **Same engine, anywhere (1 min).** In Claude: "Which of our vendor deals is least likely
   to meet its guarantees, and why?" The answer cites the same run ids. Mention the REST API
   and partner keys for partners who embed it.

Close: "Every number you saw has a receipt, and every forecast is scored against what
happened, including the misses."

## Ten-minute cut

Steps 1, 2 (net risk only), 5, 7 (watchlist and deal page) and 9.

## By audience

| Audience | Lead with | Spend less time on |
|---|---|---|
| MA plan strategy and finance | Net risk, Stars, Bid Bridge | ACO Track Choice |
| Actuarial | Receipts, back-tests, the public record, sign-off on weights | Scenario Studio |
| Risk-bearing group or ACO | Forward Settlement, Multi-contract P&L, ACO Track Choice | Bid Bridge |
| Program or analytics vendor (partner) | Programs pack, guarantee odds, partner keys, MCP and REST | Stars |

## Questions to expect

- **"Is this our data?"** Not in the demo. A scoped analysis runs on your aggregates, with no
  member data and no BAA to start.
- **"Where do the weights come from?"** Literature priors with sources, updated only by
  stated rules on evidence, and only after a held-out test and an actuary's sign-off.
- **"What if the forecast is wrong?"** It is scored either way, and the misses are published.
  Bands that run too narrow get a recalibration proposal.
