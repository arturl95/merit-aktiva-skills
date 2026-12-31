# Error playbook

Merit's status codes are loose: the same cause can come with different statuses, and a 200 can contain an ASP.NET stack trace. Read the status **and** the body, and key on the message.

**Rule of thumb:** any body containing `at System.` or `Microsoft.AspNet` is an error regardless of status code.

## Error shapes

All of these occur; an error reader must handle each one and always report the status.

| Shape | Seen with | Example |
|---|---|---|
| JSON with `Message` | 400 | `{"Message": "Sellise id-ga dokument puudub."}` (unknown invoice id) |
| Plain text or bare code | 400, 401 | `Id is required.`, `api-wronglicense` |
| Problem JSON | 400, 500 | `{"timestamp", "status", "detail": "Midagi läks valesti.", "type": "urn:NullReferenceException", "correlationId", "companyId", "method", "request"}` |
| Empty body | 401, 404 | |
| ASP.NET stack trace | 200, 5xx | text with `at System.` |

In problem JSON the useful part is `type`; `detail` is generic. **`request` repeats the URL with your API ID and signature — remove it before logging or sharing.**

```python
import json

class MeritError(Exception):
    pass

def read_response(status: int, text: str):
    """Return the parsed body, or raise MeritError with status and message."""
    if "at System." in text or "Microsoft.AspNet" in text:
        raise MeritError(f"HTTP {status}: stack trace: {text[:200]}")
    try:
        body = json.loads(text)
    except ValueError:
        body = text                      # plain text such as OK or an error code
    if 200 <= status < 300:
        return body
    if isinstance(body, dict):
        parts = [str(body[k]) for k in ("Message", "type", "detail") if body.get(k)]
        message = " | ".join(parts) or "fields: " + ", ".join(body)
    else:
        message = str(body).strip() or "(empty body)"
    raise MeritError(f"HTTP {status}: {message}")
```

## Status taxonomy

| Status | Typical cause | Resend? |
|---|---|---|
| 200 with the expected id | Success | n/a |
| 200 with a stack trace | Payload Merit could not process, e.g. an invoice without rows | Not unchanged |
| 200 without the expected id | Outcome unknown | Look the document up first |
| 400 | Validation error in the payload; the manual also lists a wrong API ID here | Not unchanged |
| 401 | Licence, signature or credentials | After fixing the cause |
| 404 | Wrong path, version or method, missing query parameter, missing id in the URL | After fixing the URL |
| 429 | Rate limit | Yes, after `Retry-After` |
| 500 | Often a missing required field (`urn:NullReferenceException`), otherwise server side | Reads: yes. Writes: look the document up first |
| Timeout, network error, 502–504 | Outcome unknown | Reads: yes. Writes: look the document up first |

## Retry policy

- **Reads (`get*`, GET lists) and 429:** up to 3 attempts. Wait `Retry-After` on 429, otherwise 1 s, 2 s, 4 s. Create a new timestamp and signature for each attempt.
- **Writes (`send*`, `update*`, `delete*`, `offer2inv`):** no automatic resend after a timeout, a network error, a 5xx, or a 200 without the expected id. There is no idempotency key, so the document may already be booked. Look it up, and resend only when it is proven absent:

| Write | Look up with |
|---|---|
| `sendinvoice` | `POST /api/v2/getinvoices2` `{"InvNo": "<no>"}` |
| `sendoffer` | `getoffers` for the document date, match `OfferNo` |
| `sendpurchinvoice` | `getpurchorders` for the period, match vendor and `BillNo` |
| `sendpurchorder` | Own send log and the approval queue; see gotcha 19 |
| `sendpayment` and other payments | `getpayments` for the date, and the invoice's `PaidAmount` |
| `sendglbatch` | The GL transaction list for the date |
| `sendcustomer`, `sendvendor`, `senditems` | `getcustomers`, `getvendors`, `getitems` |
| `deleteinvoice` | `getinvoice` by id |
| `sendinvoicebyemail`, `sendinvoiceaseinv` | `EmailSent`, `EInvSent` on the `getinvoices` row |

- If the lookup itself fails, stop and tell the user. Do not assume either way.
- Never resend unchanged on 400, 401 or 404.
- Timeout for a single request: 30 seconds.
- Log the status and the message for every error, without the URL's `apiId` and `signature`.

## Recovery patterns by status

### 400 — validation

- Read the message; most name the field or rule, often in Estonian.
- Unknown `Code` for a master-data reference (item, unit, country, account).
- Date in the wrong format (ISO `2026-05-12` instead of `20260512` in a body field).
- If the body is empty or mentions no field, check the credentials for whitespace (the manual lists a wrong API ID as 400) and continue with the 401 list.

A missing row `TaxId` or a missing `TaxAmount` is **not** a 400: it gave 500 `urn:NullReferenceException` (verified live, 2026-05).

### 401 — authentication and licence

| Body | Cause | Fix |
|---|---|---|
| `api-wronglicense` | Company is not on Pro or Premium | Not fixable in code; tell the user (below) |
| `invalidSignature` | Wrong signature, or ID and key from different pairs | Run the [test vector](authentication.md#test-vector); replace ID and key together |
| `api-missingurlparam` | `apiId`, `timestamp` or `signature` missing or empty (seen with both 401 and 400) | Check that the credentials are set |
| empty | Invalid API ID, per Merit's FAQ | Check the ID, including spaces from copy-paste |

Then check in order: timestamp is current UTC; signature is standard base64 and **URL-encoded**; the signed bytes are the sent bytes; the key was not base64-decoded.

For `api-wronglicense`, tell the user:
> The connected Merit Aktiva company does not have a Pro or Premium licence, which the API requires. Ask the account admin to upgrade.

### 404

- Confirm version and method against the table in [SKILL.md](../SKILL.md#base-urls-and-versions).
- v2 deletes take the id in the path: `/api/v2/deleteinvoice/{id}`. Without it the answer is a bare 404.
- Confirm all three of `apiId`, `timestamp`, `signature` are in the URL.
- Confirm the endpoint name spelling. There is no `deletecustomer`, `updateinvoice` or "next invoice number" endpoint.

### 429

Honor `Retry-After`; if 429 returns again, double the wait. Sign again before each attempt.

### 200 with ASP.NET trace

- Treat as a rejected payload. The manual gives an invoice without rows as the example.
- Parse the first line of the trace — it usually names the missing or invalid field.

## Checking that the period is open — `getaccperiods`

`POST /api/v2/getaccperiods` with `{}`. Call it before posting to an older date or a new financial year. Shape as returned live (2026-12):

```json
{
  "SaveFrom": "1901-01-01T00:00:00",
  "SaveTo": "1901-01-01T00:00:00",
  "AccPeripods": [
    { "AccPeriodId": "<guid>", "StartDate": "2026-01-01T00:00:00", "EndDate": "2026-12-31T00:00:00", "Active": true }
  ]
}
```

- The key really is spelled `AccPeripods` live; the manual says `AccPeriods`. Fail loudly if neither is present.
- `SaveFrom`/`SaveTo` are the "saving allowed" range. `1901-01-01` means no lock.
- The date must fall inside a period with `Active: true` and, when set, inside `SaveFrom`–`SaveTo`. If it does not, do not post and do not move the date: ask the user to open the period.

## The documented gotchas

Drawn from the official FAQ and per-endpoint pages, with symptom and fix.

### Validation & math

1. **Row totals must be rounded before summing.** Symptom: `Ridade summa ei võrdu arve summaga`. Fix: round each row to 2dp, half away from zero, then build `TotalAmount`. A wrong `TaxAmount` is not rejected but silently replaced. See [conventions.md](conventions.md#rounding-invoice-totals).
2. **TaxId required on every invoice row.** Even 0% lines. Symptom: 500 `urn:NullReferenceException`. Fix: set the right `TaxId` on every row. Merit does not check that the code suits the document; see [taxes-and-accounts.md](../../merit-aktiva-masters/references/taxes-and-accounts.md).
3. **Different VAT rates require different item codes**, and goods and services must not share one. Merit does not block a mix, but the VAT declaration needs the split. An item created by an invoice row also keeps that row's VAT code as its default. Fix: enforce one `Item.Code` per VAT rate in the client.
4. **`ItemCostAmount` required on credit-invoice rows for stock items.** Symptom: misleading "internal error". See [credit-invoices.md](../../merit-aktiva-sales/references/credit-invoices.md).
5. **`VatAmount` mandatory on GL row when `TaxId` is set.** Symptom: ASP.NET trace on `sendglbatch`. Fix: pair every GL row with `TaxId` with an explicit `VatAmount`.

### Auth & transport

6. **URL-encode the signature.** Symptom: `invalidSignature` even though local HMAC matches. Fix: URL-encode after base64.
7. **Timestamp must be UTC, current.** Symptom: rejected with correct signing logic. Fix: NTP-sync, format as `yyyyMMddHHmmss` from UTC now.
8. **License tier matters.** Symptom: 401 + `api-wronglicense`. Fix: not a client bug — user must upgrade plan.

### Immutability & uniqueness

9. **Cannot update invoices.** Fix: `deleteinvoice` + `sendinvoice`, or a credit invoice. A paid invoice cannot be deleted until its payment is removed.
10. **No "next invoice number" endpoint.** Fix: keep your own counter; collisions are not auto-resolved (no write locking).
11. **No write-locking.** Symptom: occasional duplicate `InvoiceNo` 400s under concurrency. Fix: serialize writes per-tenant in the client, or use a UUID-prefixed numbering scheme.
12. **Deleting payments.** `deletepayment` works also on a payment allocated to an invoice (verified live, 2026-11). Bank-confirmed payments and locked periods are untested. See [payments.md](../../merit-aktiva-purchases-payments/references/payments.md).

### Listing & pagination

13. **Unfiltered customer/vendor list may stack-trace.** Symptom: ASP.NET trace on `getcustomers` with an empty filter. It is not universal; the size at which it fails is unknown. Fix: filter by `ChangedDate`, `RegNo`, or `VatRegNo`.

### Response handling

14. **200 with stack trace bodies.** Symptom: parsing succeeds but data is missing. Fix: check for `at System.` / `Microsoft.AspNet` before parsing, as in the reader above.

### Verified in live tests (2026-10)

15. **ISO dates silently dropped on `sendpurchorder`.** Symptom: 200 OK, but the queued invoice has empty Kuupäev/Maksetähtpäev/Kande kuupäev and rate 0. Fix: send dates as `YYYYMMDD`.
16. **`Duplicate invoice number.`** Symptom: 400 on `sendpurchorder` / `sendpurchinvoice`. Cause: same vendor + `BillNo` already exists, including in the approval queue. Fix: treat it as a duplicate and don't retry.
17. **`Document date is not in the active financial year or in range where saving is allowed`** (EE: "Dokumendi kuupäev ei asu aktiivses majandusaastas…"). Symptom: 400 on posting endpoints (`sendpurchinvoice`, `sendglbatch` etc.), while `sendpurchorder` still succeeds. Cause: no open financial year for that date, a lock date ("Salvestamine lubatud perioodis"), or an **expired licence**. Fix: not a payload bug; check with [`getaccperiods`](#checking-that-the-period-is-open--getaccperiods), then the company has to open the period or year.
18. **Period too long.** Symptom: `PeriodTooLong` (400 `urn:AktivaValidationException`) on `PaymentImports`, `Periood liiga pikk(max 3 kuud)` on `getinvoices`. Fix: max 3-month window per call.
19. **Queued purchase invoices are invisible.** Symptom: `getpurchorder` → `"Pole sellist arvet."`, `deletepurchinvoice/{id}` → 404 `api-wrongguid` for a `BillId` returned by `sendpurchorder`. Fix: by design; keep your own send log, and delete in the UI.
20. **`Item with code X has unit tk in the program.`** Fix: send `Item.UOMName` matching the item's unit.
21. **500 `NullReferenceException` on `sendsettlement`.** Fix: include `"CustLines": []` even for vendor-only settlements.
22. **`Puudub PR konto NNNN.`** on `sendglbatch`: the account doesn't exist. Create it in the UI (there's no API for that).
23. **`Artikkel on kohustuslik`** when saving a queued purchase invoice in the UI: every row needs a mapped Merit item. See purchase-invoices.md.

### Verified in live tests (2026-11)

24. **`api-missingurlparam`** on any endpoint. Cause: one of the connection URL parameters (`apiId`, `timestamp`, `signature`) is missing or empty — a config problem (unset API id/key), not the record's data. Seen with 400 and with 401. Fix: check the credentials, don't touch the payload.
25. **`custexists` / `api-custexists` on `sendcustomer`.** Symptom: create rejected although `getcustomers` by `RegNo`/`VatRegNo` found nothing. Cause: a customer with the same `Name` exists but has no registry/VAT number (typically typed in by hand in the UI). Fix: `getcustomers` by `Name`, keep only exact (trimmed) name matches, link if exactly one, otherwise fail and ask a human.
26. **Several customers share one `RegNo`/`VatRegNo`.** Symptom: `getcustomers` returns more than one row. Fix: refuse to post; picking one books the invoice on an arbitrary duplicate. Have the duplicates merged in Merit, then retry.
27. **`getpayments` field names differ from the manual.** See [payments.md](../../merit-aktiva-purchases-payments/references/payments.md#listing-payments): live v2 sends a top-level array with `PHId` + `Details`, not `PIHId` + `PaymAPIDetails`.
28. **`401 invalidSignature` right after rotating the key.** Cause: a new API key belongs to a new API ID; signing with the new key and the old ID fails. Fix: replace the ID and key as a pair. The old pair keeps working until it is deleted in Merit, so switch every consumer first, then delete it.

### Verified in live use (2026)

29. **`Puudub riik koodiga GR`.** Fix: Greece is `EL` in Merit.
30. **500 `DbUpdateException` on `sendcustomer` with an existing `Id`.** Fix: use `updatecustomer` for changes.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/responses/
- https://api.merit.ee/connecting-robots/reference-manual/rate-limiter/
- https://api.merit.ee/connecting-robots/reference-manual/financial-years/
- https://api.merit.ee/faq/
