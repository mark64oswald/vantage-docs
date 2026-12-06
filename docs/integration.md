# Vantage: data and system integration

How data reaches Vantage and how other systems call it. As of December 2026. Shareable: it
names no customer, vendor or partner. Feature list: [features.md](features.md).

## The principle

Vantage takes **aggregates only**. Member-level data stays in the customer's environment; a
provided SQL script rolls it up into cells, suppresses any cell under 11, and the loader
refuses anything that looks like an identifier. Nothing is repaired on the way in: a file
that fails validation is rejected with a report, and the customer fixes it at the source.

```text
 customer, partner and public sources            Vantage engine                     where answers go
 ────────────────────────────────────            ──────────────                     ────────────────
 aggregate dataset (enrollment, HCC support,  ─▶  organization database        ─▶  Console and Brief
   group financials)                              (datasets, runs, forecasts,  ─▶  REST API + exports
 contract terms (YAML)                        ─▶   actuals, terms)             ─▶  Claude via MCP
 outcomes feed (optional, calibration)        ─▶                               ─▶  CLI
 aggregate actuals (CSV, REST, MCP,           ─▶  Evaluation Layer
   partner key)                                   (score, odds, explain)
 public CMS files (rates, Stars, MSSP)        ─▶  shared database
 policy sets (rules, proposed rules)          ─▶   (reference data, policy sets,
                                                    public weights releases)
```

## Inputs

| Feed | Who sends it | Format and path | Used by |
|---|---|---|---|
| Aggregate dataset | Plan or group | Folder of `dataset.yaml`, `contract_enrollment.csv`, `hcc_support.csv`, optional `group_financials.csv`; Console Upload Data or the loader ([loading-datasets.md](loading-datasets.md)) | Every module |
| Contract terms | Plan, group, ACO | Term set YAML (percent-of-premium, ACCESS, vendor guarantee); `POST /api/term-sets` or the Console | Forward Settlement, Program ROI, guarantees |
| ACO profile | ACO | Profile files ([loading-datasets.md](loading-datasets.md)) | ACO Track Choice |
| Outcomes feed | Plan or data partner (optional) | Audit, program and settlement outcomes as aggregates | Calibrated weights releases ([calibration.md](calibration.md)) |
| Actuals from the customer | Plan or group | CSV in the Console (a blank template per forecast), `POST /api/eval/actuals`, MCP `submit_actuals` | Evaluation Layer |
| Actuals from a partner | Program vendor or data partner | Partner REST key on `/api/partner/v1/actuals`, or a partner user invited to the organization | Evaluation Layer, pilot weights (source shown) |
| Public CMS data | Vantage | Scheduled refresh: rate announcement files, Star Ratings, MSSP ACO results | Shared reference data, the public record |
| Policy sets | Vantage | Versioned YAML in the repository, loaded at each deploy | Every module |

Actuals rows have one shape everywhere: `subject_id, metric_key, period_start, period_end,
value, n_units`. Metric keys are listed by `GET /api/eval/metrics`.

## Outputs and ways in

| Surface | For | How |
|---|---|---|
| MCP server | Claude Desktop, claude.ai, Claude Code, any MCP client or agent | `https://mcp.vantage-intelligence.ai/mcp`, OAuth sign-in, 34 tools. Claude Code: `claude mcp add --scope user --transport http vantage https://mcp.vantage-intelligence.ai/mcp` |
| REST API | Partner products, internal apps, notebooks | JSON for every module, CSV, Excel, memo, PDF and PowerPoint exports; OpenAPI at `/docs`. Session sign-in for users; partner keys for the partner routes |
| Console and Brief | Teams that want it ready to use | `app.vantage-intelligence.ai`, sign-in through the organization's identity provider |
| CLI | Analysts and automation | `uv run vantage --help` |

A run started on any surface is visible on the others with the same run id.

## Partner integration, step by step

1. The organization's admin creates a partner key in the Console (Partner keys) or with
   `vantage org partner-key <org> create`, scoped to the partner's own deals. The key is
   shown once.
2. The partner maps its reports to metric keys (`GET /api/partner/v1/metrics`) and the
   deals it reports on (`GET /api/partner/v1/subjects`), and downloads the blank template
   for a deal.
3. Each month it posts one batch with an `Idempotency-Key`. The response is the batch id
   and its validation report. A rejected batch keeps its report and no values.
4. A corrected batch names the one it supersedes; history is kept.
5. The admin sees every use of the key in its audit trail, rotates it with an overlap, and
   revokes it when the deal ends.

Limits: 60 requests a minute per key, 5 MB or 50,000 rows per batch, keys expire after 90
days by default (365 at most). Detail and security review:
[partner-api-keys.md](partner-api-keys.md).

## Deployment options

- **Hosted** (default): one service hosts the Console, the API and the MCP server. Each
  organization has its own database, and public data is one shared copy.
- **Customer environment**: the engine is a Python package with a database interface; a
  customer's own warehouse is a mapping exercise, not a redesign.
- Inputs are structurally aligned with the Da Vinci FHIR implementation guides, so a future
  FHIR feed maps onto the same aggregates.
