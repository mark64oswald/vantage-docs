# Partner REST keys: design for review

Status: design only. Nothing here is built. It needs a security review before any code is written.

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
| `actuals:write` | Post a batch of aggregate actuals. `source_type` is forced to `partner` and `source_name` to the key's partner label | `POST /api/eval/actuals` |
| `actuals:read` | Read the validation report of a batch this key posted | `GET /api/eval/actuals/{batch_id}` (new) |
| `metrics:read` | Read the metric dictionary and the subjects whose counterparty is this partner | `GET /api/eval/metrics`, `GET /api/eval/subjects?mine=1` (new filter) |
| `template:read` | Download the blank actuals template for those subjects | `GET /api/eval/forecasts/{id}/actuals-template` |

A key never reaches runs, forecasts, odds, attribution, datasets, uploads, settings, the
console or `/mcp`. A batch that names a subject whose counterparty is not the key's partner
is rejected whole, with its report and no values (the intake rule: reject, never repair).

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
| `tenancy.partner_key_index` | shared | key_id to organization slug only, so a request can be routed; no secret, no partner label |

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

The key branch runs before the WorkOS session check and only for the allowlisted routes. A
request with both a session cookie and a key is refused. A new role, `partner`, has only the
key's scopes; no existing permission grants it anything.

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

## Questions for the security review

1. HMAC under a key derived from `VANTAGE_SECRET_KEY`, or a separate pepper with its own rotation?
2. Should pilot weights proposals exclude partner-sourced batches unless the customer confirms them?
3. Do IP ranges start optional or required?
4. Is 90 days the right default expiry for a monthly feed?
5. Does the audit table need a retention limit?

## Build outline, after the review

1. Tables, key creation and verification, with tests for format, HMAC, expiry and revoke.
2. Middleware branch and the `partner` role, with tests that every other route refuses a key.
3. Counterparty check on intake, rate and size limits, idempotency.
4. Console Settings page and CLI.
5. Docs for partners: the request, a sample batch, the validation report.
