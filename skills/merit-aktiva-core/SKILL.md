---
name: merit-aktiva-core
description: Authenticate and call the Merit Aktiva REST API — HMAC-SHA256 query-string signing with a test vector, v1 vs v2 endpoints, request conventions, rate limits, error shapes, safe retries, and checking whether an accounting period is open. Use before any other Merit skill in this plugin, and whenever a Merit call returns 400, 401, 404, 429, 500 or an unexpected body.
metadata:
  last-verified: "2026-12-31"
---

# merit-aktiva-core

The foundation skill for every Merit Aktiva interaction. Load this whenever you are about to talk to `aktiva.merit.ee/api/*`.

## When to use

- Before any other `merit-aktiva-*` skill in this plugin runs its first API call.
- Any time you see a 400, 401, 404, 429, 500, or a 200 with a body that looks like an error.
- After a timeout on a write, before deciding whether to send it again.
- When the user asks about Merit auth, signing, or rate limits.

## Credentials

Read from environment:

- `MERIT_API_ID` — GUID from the Merit UI: **Seadistused → Ettevõtte andmed → API seadistus** (Settings → Company data → API settings).
- `MERIT_API_KEY` — the HMAC secret created together with that ID.

Only the main user (*peakasutaja*) can create them, and Merit requires a separate ID and key for each integrated software. The API needs a Pro or Premium licence.

If either is unset, **stop and ask the user**. Never hard-code, never write to a file, never echo into shell history.

**Before any first write call in a session**, confirm the connected company is a trial company unless the user has already said "production". Merit has no separate sandbox; the trial company shares the same hostname, and a trial licence allows up to 100 documents.

## Base URLs and versions

- v2: `https://aktiva.merit.ee/api/v2/`
- v1: `https://aktiva.merit.ee/api/v1/`

Merit's change log says v1 "is planned to be discontinued in the future" (no date) and recommends v2 for all new integrations. Use v2 wherever it exists:

| Data | Documented call | Notes |
|---|---|---|
| Taxes | `GET /api/v2/taxes` | Older form `POST /api/v1/gettaxes` with `{}` still answered in a live company in Dec 2026, but may disappear |
| Accounts | `GET /api/v2/accounts` | Older form `POST /api/v1/getaccounts`; not retested |
| Departments, units, banks | `GET /api/v2/departments`, `/units`, `/banks` | |
| Customers, vendors, items (lists) | `POST /api/v1/getcustomers`, `getvendors`, `getitems` | Documented on v1 only |
| Customer and item updates | `POST /api/v1/updatecustomer`, `updateitem` | Documented on v1 only |
| Deletes | `POST /api/v2/deleteinvoice/{id}`, `/deletepayment/{id}`, `/deletepurchinvoice/{id}` with body `{}` | The v2 path without the id gives a bare 404 |

The skills use "the `gettaxes` cache" and "the `getaccounts` cache" as names for the tax and account lists, whichever call filled them.

## Signing recipe (4 lines)

```
timestamp  = UTC now formatted yyyyMMddHHmmss
dataToSign = utf8(apiId + timestamp + httpBody)
signature  = base64(hmac_sha256(apiKey, dataToSign))
url        = base + endpoint + "?apiId=" + apiId + "&timestamp=" + timestamp + "&signature=" + urlencode(signature)
```

Critical:

- **HMAC-SHA256**, not plain SHA-256. The key is used as ASCII text, not base64-decoded.
- Concatenation: `apiId + timestamp + body`. No separators. A plain GET signs an empty body (per the signing rule in the manual, untested live).
- Timestamp is **UTC**, not Tallinn local, and new for every attempt.
- Standard base64 alphabet (`+ / =`), then **URL-encode** before appending — `+` becomes a space otherwise.
- All three params (`apiId`, `timestamp`, `signature`) live in the **query string**, never in headers.
- Sign the exact bytes you POST. Re-serializing later (whitespace, key order, unicode escapes) breaks the signature.

See [authentication.md](references/authentication.md) for Merit's published test vector, cross-library notes, and a curl script.

## Request envelope

- HTTP `POST` with a JSON body, except the `GET` lists in the table above.
- `Content-Type: application/json; charset=utf-8`.
- For POST endpoints that take no parameters, send `{}` (not an empty string).

## Reading errors

Key on the **message in the body**, not on the status alone: the same cause has been seen under different statuses.

| Status | Body | Meaning | What to do |
|---|---|---|---|
| 200 | contains `at System.` or `Microsoft.AspNet` | Payload Merit could not process | Fix the payload. Treat as failed, never as success. |
| 400 | `{"Message": "..."}` or plain text | Validation error; the text names it | Fix the payload. Do not resend unchanged. |
| 401 | `api-wronglicense`, `invalidSignature`, `api-missingurlparam`, or empty | Licence, signing or credentials | Not a payload problem. Fix the cause named in the body. |
| 404 | often empty | Wrong path, version or method, missing query parameter, or missing id in the URL | Fix the URL. |
| 429 | `Retry-After` header | Rate limited | Wait, then resend with a new timestamp and signature. |
| 500 | problem JSON with `type`, e.g. `urn:NullReferenceException` | Often a missing required field (row `TaxId`, `TaxAmount`) | Read `type`. For a write, look the document up before resending. |

**Never blindly resend a write.** There is no idempotency key. After a timeout, a 5xx, or a 200 without the expected id, a `send*` or `delete*` call may or may not have been booked: look the document up first, and resend only when it is proven absent. Reads and 429 may be retried.

See [error-playbook.md](references/error-playbook.md) for the full taxonomy, a response reader, the lookup to use per document type, and the known gotchas.

## Rate limits

100 requests per minute. On 429, response headers include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (unix), `Retry-After` (seconds). Honor `Retry-After`.

## When to read each reference

- [authentication.md](references/authentication.md) — before the first call in a fresh integration, or on any persistent 401.
- [conventions.md](references/conventions.md) — when serializing decimals/dates, rounding, syncing changes incrementally, or sending attachments.
- [error-playbook.md](references/error-playbook.md) — on any unexpected response, before resending a write, and to check that the period is open (`getaccperiods`).

## Guardrails

- All write operations (any endpoint starting with `send*`, `update*`, `set*` or `delete*`, and `offer2inv`) require **explicit user confirmation**: show the full payload, summarise the effect (e.g., "Will create invoice 2026-0123 for €1,240.00 including 24% VAT, charged to customer Acme OÜ"), and wait for an explicit "yes" / "go" before posting.
- For batch operations, show a summary table of every planned write and require a single explicit confirmation, or per-row review if the user asks for it.
- Never invent values — TaxId GUIDs come from the tax list, account codes from the company's own chart, customer/vendor/item identifiers from the relevant `get*` endpoints.
- Merit ignores unknown fields without a warning. After the first write of a new kind, read the document back and compare the fields that matter.

## Cross-references

- For master data (customers, vendors, items, taxes, accounts, dimensions, prices): `merit-aktiva-masters`.
- For sales invoicing, offers, recurring invoices and e-invoicing: `merit-aktiva-sales`.
- For purchase invoices, payments, bank statement import: `merit-aktiva-purchases-payments`.
- For GL journals, reports, fixed assets and inventory movements: `merit-aktiva-ledger-reports`.
- For Estonian VAT codes, account mapping, tax rules: `estonian-bookkeeping`.
