# Programs pack: virtual care, behavioral health, MSK, urgent care and PBM

Why it exists: a plan or a risk-bearing group buys integrated programs from outside
vendors and pays fees that depend on enrollment or engagement, usually against a set of
performance guarantees. The questions are always the same. What does the program return
for the buyer once fees are paid? What does the vendor keep? How likely is each guarantee
to be met, and what refund should the buyer expect? What happens when a policy change
(the Medicare telehealth flexibilities, audio-only visits in risk adjustment) moves the
answer? The Programs pack answers them on the same seeded engine as every other module,
from aggregate data only.

## Hello, world

```bash
uv run vantage programs --dataset demo-harborview-38k --policy pre_crush --seed 42 \
    --cards virtual_htn --guarantee virtual_htn=vg_virtual_htn
```

One program card, one vendor term set: the five-year NPV for the buyer and the vendor,
the engagement funnel by year, and P(meet) for each guarantee.

## What is modeled

```text
eligible ──▶ enrolled ──▶ engaged ──▶ completed          (funnel, by year, drawn)
                │             │
                ▼             ▼
              fees        effects on the four domains   (risk, quality, cost, RADV)
                │             │
                └──────┬──────┘
                       ▼
          buyer NPV · vendor NPV · guarantees settled per draw
```

- **Program cards** (`list_program_cards`, `vantage programs-catalog`): virtual
  hypertension, virtual diabetes, virtual behavioral health, virtual MSK physical
  therapy, virtual urgent care and PBM pharmacy management. Each card states its
  eligible pool, funnel defaults, fee basis (per enrolled member per month, per eligible
  member per month, or per engaged month), visit-modality mix and its effects, each
  with a low, central and high value and a source note. The numbers are illustrative
  assumptions until a customer's own experience replaces them.
- **Engagement funnel**: enrollment, engagement and completion rates are drawn per run
  and can be overridden per card. Fees follow the fee basis, so a vendor paid per
  enrolled member earns on members who never engage.
- **Visit modality**: video, audio-only, in-person and asynchronous shares. Audio-only
  visits never count for risk adjustment; a shift toward audio widens reach (more members
  engaged) but removes diagnoses from the risk-revenue side.
- **The telehealth cliff**: for Original Medicare (`population=ffs`) the telehealth
  flexibilities end after their last covered year (Dec 31, 2027 in `telehealth_2027`);
  from then on fewer visits are covered and engagement falls. The hypothetical overlay
  `telehealth_permanent` makes them permanent, to show what the cliff costs.
- **Bundling**: with more than one card the pack values them together, with overlap
  between eligible pools, and shows the bundle's NPV against the sum of standalone values.
- **Vendor guarantees** (term family `vendor_guarantee`, files `policy/contracts/vg_*.yaml`):
  each term set names up to five guarantees (enrollment, engagement, a clinical outcome
  such as blood-pressure control in percentage points, a savings ROI), each with a target,
  a weight and a shortfall rule, and a share of fees at risk. Every draw is settled, so
  the output has P(meet) per guarantee, P(all met) by year and the expected refund.

## Interfaces

| Where | What |
|---|---|
| CLI | `vantage programs`, `vantage programs-catalog` |
| REST | `GET /api/programs/catalog`, `POST /api/programs` |
| MCP | `list_program_cards`, `program_pack` |

Every run has a `run_id` with the full spec, seed and weights release, so it can be
frozen as a forecast of record (see docs/evaluation-layer.md) and tracked against what
actually happens.
