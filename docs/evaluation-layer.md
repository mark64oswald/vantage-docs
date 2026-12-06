# Evaluation Layer: forecasts of record, actuals, scoring, odds, attribution, calibration

Why it exists: a model that prices a vendor deal, an ACO track or a Stars investment is
only worth trusting if someone can later check what it said against what happened. The
Evaluation Layer makes that check routine. A forecast is frozen before the period starts,
aggregate actuals come in as they are reported, and the forecast is scored, its guarantee
odds are updated, the gap is explained by driver, and when the record shows the bands are
too narrow or too wide a correction is proposed for an actuary to sign off.

Everything is aggregate. Actuals are cells (a metric for a subject over a period, with a
count), never member rows; intake rejects anything that looks like an identifier.

## Hello, world (public data, no customer needed)

```bash
uv run vantage aco-loop --backfill          # replay the protocol on past MSSP years
uv run vantage scorecard --include-backfilled
```

The public ACO loop forecasts every MSSP ACO's savings rate and P(earns shared savings)
two years ahead (CMS publishes a performance year late in the following year), freezes
the forecasts, loads CMS's results when they are published and scores them. Back-filled
forecasts are labeled as such and never count in the published record; a real prospective
forecast must be frozen before Jan 1 of its year (`vantage aco-loop --freeze 2027`).

## The lifecycle

```text
 run (any module) ──freeze──▶ forecast of record ──▶ actuals arrive ──▶ score
      seed, spec,             append-only,            bitemporal,        PIT, P10-P90 band,
      weights release         content-hashed          validated          error vs naive baselines,
                              frozen before period                      Brier vs base rate
                                       │                     │
                                       ▼                     ▼
                              guarantee odds          variance attribution
                              (at signing, then       (Shapley over driver groups,
                               conditioned on          exact to the gap, each part
                               year-to-date actuals)   labeled measured / estimated / assumed)
                                       │
                                       ▼
                        recalibration proposal ──▶ actuary sign-off ──▶ applied to new forecasts
                        pilot weights release  ──▶ actuary sign-off ──▶ used by new runs
```

| Phase | What | Gate |
|---|---|---|
| 0 | Forecast registry: freeze, verify (content hash), replay from the spec | **G0**: a replay reproduces P10/P50/P90 exactly |
| 1 | Actuals intake, scorer, scorecard, public ACO loop | **G1**: beats both naive baselines on error and the base rate on Brier |
| 2 | Guarantee odds, variance attribution | **G2**: components plus residual equal the gap exactly |
| 3 | Recalibration: variance inflation + isotonic map, held-out check, sign-off | reviewer is not the proposer; only approved proposals apply |
| 4 | Pilot evidence into a weights release: effect sizes learned from finished deals, capped per deal | reviewer is not the proposer; a pending or rejected release cannot be pinned, made the default or used |

## Forecasts of record

- A forecast is a frozen copy of a run's quantiles (and draws) for one subject: an MA
  contract, a group contract, an ACO, a vendor deal, a program cohort.
- Purposes: `pricing`, `signing`, `prospective_public` (all frozen before the period
  starts, enforced in code and by the schema) and `mid_year_reforecast` (tracked, never
  in the published record).
- Records are append-only. A forecast can be superseded once, by a forecast about the
  same subject. A forecast frozen with an explicit past timestamp is marked `backfilled`.

## Actuals

Intake rejects and never repairs: unknown metrics or subjects, identifier-like columns,
count-based cells under 11, duplicates, a suppressed cell that carries a value, a bad
period or completion factor. A rejected batch is kept with its report and no values.
Batches are bitemporal (`received_at`), and a later batch can explicitly supersede one.

## Scoring

- **PIT** (where the actual fell in the forecast distribution), whether it is inside
  P10-P90, absolute error of the median, and the same error for two naive forecasts
  (last value, recent-window mean).
- Yes/no outcomes (met a guarantee, earned shared savings) get a Brier score against the
  base rate, and calibration by decile.
- Whole periods only; a year-to-date view is shown with a maturity warning for dollar
  metrics under six months or a completion factor under 0.95.

On public MSSP data (two-step-ahead, back-filled, PY2022-PY2025): savings-rate error
0.0281 against 0.0294 (last year) and 0.0341 (window mean), P10-P90 coverage 84.7%,
Brier for earning shared savings 0.163 against 0.214 for the base rate. G1 passes pooled;
PY2024 alone loses narrowly to last year's value. About a fifth of forecast ACOs leave
the program before their result is published (attrition is reported, not hidden).

## Guarantee odds

For a frozen vendor forecast with `vendor_guarantee` terms: P(meet) and expected
shortfall per guarantee at signing, then conditioned on year-to-date actuals by
reweighting the frozen draws (each observation's sampling error from its count, plus the
variability still to come in the rest of the period). Draws are joint, so low enrollment
moves the odds of the clinical guarantee too. When too few draws carry the weight the
engine re-runs with the observed funnel held, and says so. A guarantee whose whole period
is reported and mature is settled.

## Landing odds without guarantees

A subject with no vendor guarantees is judged on one outcome, with the same reweighting:

| Subject | Outcome | Tracked on |
|---|---|---|
| Group contract (percent of premium) | ends the year in surplus (group settlement at or above zero) | quarterly cost trend, then the settlement |
| ACCESS participant | clears the outcome attainment threshold (50% in the current CMS terms) | year-to-date attainment |

ACCESS program ROI runs store draw-level attainment, payments and margin, so they freeze
like any other run. A complete, mature actual settles the outcome.

## A vendor's book

Each subject can name its counterparty (a generic label for the vendor or client). The
watchlist then reads a vendor's deals across clients together: fee at risk, expected
refund, deals off track and the weakest odds.

## Data integration

Everything arrives as aggregates (cells of 11 or more), validated and never repaired.

| Feed | Path |
|---|---|
| Actuals from a customer | CSV in the console (a blank template per forecast: `GET /api/eval/forecasts/{id}/actuals-template`), `POST /api/eval/actuals`, MCP `submit_actuals` |
| Actuals from a partner | today: a partner user invited to the organization posts batches in the console or through MCP `submit_actuals` (signed in as themselves), with `source_type: partner`; example batch in `inputs/actuals-examples/partner_actuals_example.csv`; or, machine to machine, with a partner REST key that reaches only `/api/partner/v1` ([partner-api-keys.md](partner-api-keys.md)) |
| A signed contract's terms | `POST /api/term-sets` with the term set as YAML (vendor_guarantee, ma_pct_premium or ACCESS families); stored in the organization's database, never over a repository set, re-uploads need a higher version; `DELETE /api/term-sets/{id}` removes one |
| Public CMS results | the reference loaders and the refresh workflow (MSSP ACO results yearly, Stars yearly) |

A partner integration, step by step:

1. The organization's admin invites a partner user to the organization (member role).
2. The partner maps its reports to metric keys (`GET /api/eval/metrics`) and the
   organization's subject ids, and checks one batch with a dry run of the CSV in the
   console.
3. Each month the partner posts one batch; the response is its validation report. A
   rejected batch keeps its report and no values; nothing is repaired.
4. A corrected batch names the one it supersedes; history is kept (`received_at`).

## Variance attribution

The gap between actual and forecast median is split over five driver groups (volume and
engagement, effect size, cost trend, policy, mix) by exact Shapley values over 32 replays
of the same draws with each group set to its observed value. The residual makes the sum
exact and is checked against a noise band. Each part says how it was known: **measured**
(observed directly), **estimated** (inferred from observed outcomes) or **assumed**.

## Recalibration and sign-off

When the record shows bands that are too narrow (coverage under 80%) or probabilities
that are off, `vantage recalibrate --propose aco|stars` fits two corrections on every
scored year but the last, and checks them on the last:

1. **Variance inflation k**: every predictive SD times k, so the P10-P90 band covers
   80% on the fit years. For Normal forecasts k has a closed form (the 80th percentile
   of |z| over 1.2816); for Stars ratings, which are simulated and rounded to half stars,
   it is found by running the forecast at a few scales and interpolating.
2. **Isotonic map** for probabilities (P(earns shared savings), P(4+ stars)): a monotone
   step fit to the outcome rates in the fit years.

A proposal is `pending_signoff` until a reviewer other than the proposer records a
decision (`vantage recalibrate --id ... --sign approved|approved_with_notes|rejected`, or
the admin-only REST endpoint). MCP can list proposals but cannot sign them. Only an
approved proposal can be applied (`recalibration_id` on a Stars forecast or a public
ACO freeze), and the run's spec records it, so a replay reproduces it.

## Pilot evidence into a weights release

Variance attribution already estimates, for each finished deal, how large a program's effect
really was: the effect-size scale that makes the replay (with the observed funnel, mix and
policy) match the observed outcome. `vantage pilot-weights --propose` turns that into a
candidate weights release:

1. **Evidence.** Every programs forecast frozen before its period (pricing or signing; not
   back-filled, not a mid-year reforecast, not superseded) with whole-period actuals. Dollar
   outcomes under a 0.95 completion factor are left out. Observed effect = scale x the effect
   the deal assumed.
2. **Capped per deal.** A deal counts once per effect weight (its years averaged), and its
   scale is clipped to [0, 3], so one large or odd deal cannot carry the update. A weight
   needs evidence from 3 or more deals to move.
3. **Bayesian update.** Each weight's Normal prior (the library's low/base/high, or the base
   release's posterior) is updated with the deals' observed effects (conjugate Normal,
   evidence weight capped at 95%). Other parameters carry over from the base release.
4. **Leave-one-deal-out check.** Each deal is predicted from the prior and from the
   posterior fitted without it; the proposal stores both errors.
5. **Sign-off.** The release is recorded with a proposal that is `pending_signoff` until a
   reviewer other than the proposer decides (`vantage pilot-weights --id wp-... --sign
   approved [--make-default]`, or the admin-only REST endpoint). Until then it cannot be
   pinned, made the default or picked up by `calibrated`. MCP lists proposals
   (`list_weights_releases`) but cannot sign them.

An approved release moves each updated effect's draws to the posterior mean and SD (the same
seeded draws, shifted and rescaled), for runs that pin it or use it as the default. A forecast
frozen earlier still replays exactly: the replay pins the weights its run used.

## Interfaces

| Where | What |
|---|---|
| CLI | `freeze`, `forecasts`, `actuals --csv`, `track`, `scorecard`, `aco-loop`, `odds`, `explain`, `recalibrate`, `pilot-weights` |
| REST | `/api/eval/...`: metrics, subjects, forecasts (freeze, get, replay, track, odds, explain), actuals, scorecard, recalibrations and weights-proposals (sign-off needs the settings permission) |
| Partner REST | `/api/partner/v1`: actuals (post, get a batch), metrics, subjects, actuals template; scoped partner keys ([partner-api-keys.md](partner-api-keys.md)) |
| MCP | `freeze_forecast` (programs, forward settlement, ACO and ACCESS program ROI runs), `list_forecasts`, `submit_actuals`, `track_forecast`, `forecast_scorecard`, `guarantee_odds`, `explain_variance`, `list_recalibrations` |

Tables live in the `evaluation` schema, one per organization database.
