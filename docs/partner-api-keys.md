# Partner REST keys

Status: built (Dec 2026), after the security review below. Code: `vantage_services/partner_keys.py`,
the `/api/partner/v1` routes and the admin routes in `vantage_api/app.py`, the Partner keys dialog
in the console, and `vantage org partner-key`.

## Why

A partner (a program vendor, a PBM, a care-management firm) reports aggregate results every
month. Today a person from the partner is invited into the customer's organization and posts
each batch in the console or through MCP, signed in as themselves. That works for a pilot but
not for a monthly feed from the partner's own systems: nobody should have to sign in by hand
to send a file, and a person account carries far more access than a feed needs.

A partner key lets a partner's system post actuals to one organization and do nothing else.

## What a key can do

One key belongs to one organization and one partner (the same generic label the organization
already uses as a deal's counterparty). It carries scopes, and the first build has only these:

| Scope | Allows | Route |
|---|---|---|
| `actuals:write` | Post a batch of aggregate actuals. `source_type` is forced to `partner` and `source_name` to the key's partner label | `POST /api/partner/v1/actuals` |
| `actuals:read` | Read the validation report of a batch this key posted | `GET /api/partner/v1/actuals/{batch_id}` |
| `metrics:read` | Read the metric dictionary and the subjects whose counterparty is this partner, with their forecast ids | `GET /api/partner/v1/metrics`, `GET /api/partner/v1/subjects` |
| `template:read` | Download the blank actuals template for one of those forecasts | `GET /api/partner/v1/forecasts/{id}/actuals-template` |

A key never reaches runs, forecasts, odds, attribution, datasets, uploads, settings, the
console or `/mcp`: the `/api/partner/v1` routes are the only ones that read a key, and every
other route still needs a signed-in session. A batch that names a subject whose counterparty is
not the key's partner is refused whole (422, nothing stored), and a batch can supersede only a
batch the same key posted.

## The key

- Format: `vpk_<key_id>_<secret>`, where `key_id` is 12 random base32 characters and `secret`
  is 32 random bytes in base62. The organization is not in the key, so a leaked key does not
  name the customer.
- Shown once, when it is created. Vantage stores only an HMAC-SHA256 of the secret under a
  server key derived from `VANTAGE_SECRET_KEY`, plus the last four characters for display.
  Comparison is constant-time.
- Expiry: 90 days by default, 365 at most. Rotation lets two keys for the same partner be
  active together for up to 14 days.

## Where it is stored

| Table | Database | Holds |
|---|---|---|
| `settings.partner_key` | the organization's own | key_id, partner label, scopes, HMAC, last4, created_by, created_at, expires_at, revoked_at, last_used_at, optional allowed IP ranges |
| `settings.partner_key_audit` | the organization's own | one row per use: key_id, route, batch_id, HTTP status, client IP, time |
| `tenant.partner_key_index` | shared | key_id to organization slug only, so a request can be routed; no secret, no partner label |

The organization's keys and audit sit with its own data, as the bring-your-own Claude keys do,
and `org export` does not copy them.

## Request path

```text
partner system ──Bearer vpk_…──▶ AuthMiddleware
                                   │  route on the partner allowlist?  no ──▶ 401
                                   │  key_id ─▶ shared index ─▶ org slug
                                   │  HMAC check, not revoked, not expired, IP allowed?  no ──▶ 401
                                   │  per-key rate limit  ──▶ 429
                                   ▼
                       OrgContext(slug, role="partner", partner=label, scopes)
                                   │  tenancy.require(scope)
                                   ▼
                       actuals intake (aggregate checks, counterparty check)
                                   │
                                   ▼
                       batch + validation report  ──▶ audit row
```

The middleware lets `/api/partner/` through without a session and with no organization set;
the route itself checks the key and then sets the key's organization, with the role `partner`,
which no existing permission grants anything. A request with both a session cookie and a key is
refused (400). Every failure of the key check returns the same 401.

## Limits

- 60 requests a minute per key, and 20 failed key checks a minute per client IP.
- A batch is at most 5 MB and 50,000 rows.
- An `Idempotency-Key` header makes a retried post return the first batch instead of a second.
- All the existing intake rules hold: no identifier-like columns, no count cells under 11,
  unknown metrics or subjects rejected.

## Who manages keys

An admin (the `settings` permission) creates, rotates and revokes keys in the console under
Settings, or with `vantage org partner-key`. Revoking takes effect on the next request. The
console shows each key's partner, scopes, last use and expiry, and the audit trail.

## Threats and answers

| Threat | Answer |
|---|---|
| A key leaks | Narrow scopes, expiry, instant revoke, optional IP ranges, audit of every use |
| A key reaches another organization | The key is bound to one organization through the index; the store is that organization's; subjects outside the partner's counterparty are refused |
| A partner poisons the record or the weights | Batches are validated and never repaired; superseding is explicit and kept; recalibration and pilot weights releases apply only after an actuary signs off, and the proposal shows each deal's source |
| Member-level data is sent | The intake rejects identifier-like columns and small cells, as it does for every source |
| Brute force | 256-bit secrets, a failed-check limit per IP, keys not guessable from the organization |
| Replay of a captured request | TLS only; an idempotency key makes a repeated post harmless |

## Security review (Dec 2026)

| Question | Decision |
|---|---|
| HMAC key | A key of its own, HMAC-derived from `VANTAGE_SECRET_KEY` with a fixed label, so partner-key hashes and the encrypted Claude keys never share key material. Rotating `VANTAGE_SECRET_KEY` invalidates every partner key (they must be re-issued) |
| Partner batches in pilot weights | Counted (Mark's decision); each deal in a weights proposal lists where its outcomes came from (customer, partner, synthetic), and the actuary signs off with that in view |
| IP ranges | Optional per key |
| Default expiry | 90 days, 365 at most; rotation keeps the old key for up to 14 days |
| Audit retention | 400 days, trimmed on each use |

Also checked: secrets are 256-bit and compared in constant time; an unknown key id costs the same
HMAC as a known one; failed checks are limited per client IP; a key never appears in logs, API
responses (after creation) or `org export`; aggregate-only intake rules apply unchanged.

Per-process limits: the rate windows live in each server process, so with several replicas the
effective limit is the per-process limit times the replica count.

## Using a key

```bash
curl -X POST https://app.vantage-intelligence.ai/api/partner/v1/actuals \
  -H "Authorization: Bearer vpk_..." -H "Idempotency-Key: 2027-01" \
  -H "Content-Type: application/json" \
  -d '{"rows": [{"subject_id": "...", "metric_key": "enrollment_rate", "period_start": "2027-01-01",
                 "period_end": "2027-01-31", "value": 0.31, "n_units": 600}]}'
```

The response is the batch id and its validation report. `GET /api/partner/v1/subjects` lists the
deals the key reports on; the template route gives a blank CSV with the right columns.
