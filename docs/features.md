# Vantage: features and functions

What each part of Vantage does, where to find it, and how to call it. As of December 2026.
Every function is reachable from the Console, the REST API, the CLI (`uv run vantage
--help`) and Claude through MCP (34 tools). All four read and write the same stored runs.
Overview and messaging: [product-overview.md](product-overview.md).

## Shared foundations

| Function | What it does |
|---|---|
| Seeded Monte Carlo | Every module draws from the same engine. Results are P10, P50 and P90 with the full distribution. Same inputs and seed give the same answer. |
| Four outcome domains | Risk revenue (CMS-HCC V24/V28 RAF), quality (Stars, HEDIS), medical cost (TCOC, MLR, shared savings) and RADV audit exposure move together in every run. Net risk position = risk revenue change + RADV exposure change. |
| Policy sets | Versioned YAML sets of rules (for example current RADV rules, the proposed audit rule, the 2027 telehealth cliff, reform overlays). A run names its policy set, so a rule change is one switch. |
| Term sets | Versioned contract terms: percent-of-premium, MSSP, LEAD, ACCESS and vendor guarantees. Organizations can upload their own signed terms. |
| Weights releases | Effect weights with a low, central and high value and a source. Releases are content-hashed; one is the default; a new one goes live only after a held-out test and, for evidence-based releases, an actuary's sign-off. |
| Receipts | Each run stores its inputs, policy set, terms, weights release, seed and a fingerprint, so any figure can be reproduced and traced. |
| Aggregate-only data | Datasets are aggregate cells with none under 11. Loaders refuse member-level columns and unsuppressed cells. |

## Modules

| Module (Console view) | Question | MCP tools |
|---|---|---|
| **Scenario Studio** | Pull a lever (coding, care management, PA policy, documentation) and see all four domains move | `scenario_studio` |
| **Program ROI** | What a program returns under a given contract, with a tornado of drivers and the ACCESS vendor view | `program_roi` |
| **Programs pack** (in Program ROI) | Six vendor program cards (virtual hypertension, virtual diabetes, virtual behavioral health, virtual MSK physical therapy, virtual urgent care, pharmacy management): engagement funnel, fees, buyer and vendor NPV, P(meet) per guarantee, and what audio-only visits and the telehealth cliff do | `list_program_cards`, `program_pack` |
| **Forward Settlement** | What a percent-of-premium contract settles at, by year, before signing | `forward_adjudication`, `list_term_sets` |
| **ACO Track Choice** | Shared Savings Program and LEAD track economics, with a public back-test on every MSSP ACO | `list_aco_options`, `aco_settlement`, `aco_backtest` |
| **Multi-contract P&L** | A group's contracts on the same draws, so correlated risk shows up | `multi_contract_pnl` |
| **Net Risk Position** | Risk revenue against RADV exposure, by contract | `net_risk_position` |
| **Audit Sources** | RADV exposure by diagnosis source (encounter, chart review, HRA) under current or proposed rules | `audit_source_exposure` |
| **Stars Outlook** | Where the rating lands, cut points, and the value of a measure point | `stars_forecast`, `stars_value`, `search_star_contracts` |
| **Bid Bridge** | The bid assumption pack at P10, P50 and P90 with sources, county benchmarks | `bid_benchmark`, `bid_assumption_pack`, `search_counties` |
| **Deals & Forecasts** (Evaluation Layer) | Freeze a forecast of record, take in actuals, track odds through the year, explain the gap, score the record | see below |
| **Calibration** | The default weights release, held-out results, recalibration and pilot-weights proposals awaiting sign-off | `list_weights_releases`, `list_recalibrations` |
| **Upload Data** | Validate and load an organization's aggregate dataset | (REST) |
| **Runs & Library** | Every stored run, compare runs, saved proposals | `list_runs`, `get_run`, `compare_runs`, `list_proposals`, `save_proposal` |
| **Brief** | A decision brief built from runs, exportable | (Console, REST exports) |

Exports: CSV, Excel, memo, PDF and PowerPoint from the REST API and the Console.

## Evaluation Layer (forecast to actual)

Detail: [evaluation-layer.md](evaluation-layer.md). Story: [evaluate-brief.md](evaluate-brief.md).

| Step | Function | Interfaces |
|---|---|---|
| Freeze | A run becomes a forecast of record: immutable, content-hashed, with the seed to replay it. Back-filled forecasts are labeled and never count. | `freeze_forecast`, `vantage freeze`, `POST /api/eval/forecasts` |
| Actuals | Aggregate actuals (`subject_id, metric_key, period_start, period_end, value, n_units`) are validated and stored by batch, never repaired; a correction supersedes a batch. | `submit_actuals`, `vantage actuals --csv`, `POST /api/eval/actuals`, partner keys |
| Track | Year-to-date actuals against the frozen band | `track_forecast` |
| Guarantee odds | The odds each vendor guarantee is met now, and the expected refund; landing odds for deals without guarantees; a vendor's book across deals | `guarantee_odds`, `vantage odds` |
| Explain | The gap split exactly into engagement, effect size, cost trend, policy and mix, each labeled measured, estimated or assumed | `explain_variance`, `vantage explain` |
| Score | Scorecards against simple baselines; the public MSSP record forecast two years ahead | `forecast_scorecard`, `vantage scorecard`, `vantage aco-loop` |
| Recalibrate | When bands are too narrow or too wide, a proposal with its held-out result, signed off by an actuary | `list_recalibrations`, `vantage recalibrate` |
| Pilot weights | Evidence from completed pilots and partner-posted results (one observation per deal, capped, with each deal's source shown) proposes a new weights release through a conjugate Normal update, with a leave-one-deal-out check. It goes live only after sign-off by someone other than the proposer. | `vantage pilot-weights`, `/api/eval/weights-proposals` |

## Administration and access

| Function | What it does |
|---|---|
| Organizations | Each organization has its own database. Public reference data, policy sets and public weights releases are one shared copy. |
| Sign-in | Organizations and roles (admin, analyst, viewer) through a hosted identity service, with SSO per organization when needed. The MCP server uses OAuth with the same identities. |
| Saved Claude keys | An organization can store its own Anthropic API key for the Console's chat, encrypted under the server secret. |
| Partner REST keys | An admin issues a scoped key to a partner so it can post aggregate actuals machine to machine, only for its own subjects. Keys expire (90 days by default), rotate with an overlap, and every use is audited. Detail: [partner-api-keys.md](partner-api-keys.md). |
| Term-set upload | An organization uploads its signed contract terms as YAML; they never overwrite a repository set. |
