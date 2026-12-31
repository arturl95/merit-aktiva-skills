# Wire-format conventions

## HTTP

- Use `POST` with a JSON body; for endpoints that take no parameters send `{}`.
- Exception: the taxes, accounts, departments, units and banks lists are documented as `GET` on v2. See the table in [SKILL.md](../SKILL.md#base-urls-and-versions). Some of them also list filter fields, but how a GET should carry and sign them is not documented: request the full list and filter it yourself.
- `Content-Type: application/json; charset=utf-8`.
- All authentication is in the query string (see [authentication.md](authentication.md)).

## Dates and timestamps

| Field | Format | Timezone |
|---|---|---|
| Body date fields (DocDate, DueDate, BatchDate, …) | `YYYYMMDD` (compact 8-digit) | Business date, local |
| Body date-time fields (PaymDate occasionally) | `YYYYMMDDHHmm` | Local |
| **Signing** `timestamp` query param | `yyyyMMddHHmmss` (14 digits) | **UTC** |
| Response date fields (since 2024-02-08) | ISO-like `YYYY-MM-DDTHH:mm:ss` | Local |

The signing timestamp is the only one that must be UTC. Body dates are local business dates.

## Decimals

- Use `.` as the separator, locale-neutral.
- Send as JSON numbers, not strings.
- Documented precisions per schemas:
  - Amounts: 18.2
  - Quantities: 18.3
  - Prices: 18.7
  - Currency / VAT rates: 18.7
- Percentages are whole numbers (`5` = 5%).

### Rounding invoice totals

- **`TotalAmount` (net) is validated.** It must equal the sum of the row amounts, each rounded to 2 decimals. Otherwise Merit refuses the invoice: `Ridade summa ei võrdu arve summaga`.
- **`TaxAmount` is replaced, not rejected.** Merit books VAT per row, rounded to 2 decimals, and stores the sum of the rows. A submitted amount that was one cent off was accepted and silently overwritten (verified live, 2026), so your total and Merit's then differ. Calculate VAT per row, not once per rate, and read the invoice back with `getinvoice` to compare `TaxAmount` and `TotalSum`.
- **Round half away from zero, in exact decimal.** Binary floats and banker's rounding give a cent less on half-cent products.

```python
from decimal import Decimal, ROUND_HALF_UP

def r2(x: Decimal) -> Decimal:
    return x.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

net = r2(Decimal("1.5") * Decimal("0.35"))      # 0.525 -> 0.53
vat = r2(net * Decimal("24") / Decimal("100"))  # 0.1272 -> 0.13
```

## Booleans, nulls, strings

- Booleans: lowercase `true` / `false`.
- Null: lowercase `null`.
- Strings: UTF-8. No length checks beyond the per-field documented maxima.
- Languages used in language-aware fields (`SalesInvLang`, `NameEN`/`NameRU`/`NameFI`/`NameET`, etc.): `ET`, `EN`, `FI`, `PL`, `RU`.

## Currency

- Default is `EUR` (EE/FI) or `PLN` (PL).
- For non-default currency on v2 endpoints, `CurrencyRate` defaults to the ECB rate of the document date if you omit it. v1 `sendinvoice` has no `CurrencyRate` field; use v2 for foreign currency.

## Rate limits

- 100 requests per minute.
- On 429 the response carries:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset` (unix timestamp)
  - `Retry-After` (seconds)
- Pattern: honor `Retry-After`, then back off exponentially if 429 returns again. Sign every attempt with a new timestamp.

## Payload size

- **Maximum 500 rows per submission** for orders/invoices/offers/GL transactions. Split larger batches.
- Attachments (PDF on sales invoice, files on GL batch and purchase invoice) are sent as inline base64 strings. The manual types the sales `PDF` field as "String 4K", which is too small for a real PDF and probably a documentation error. The real limit is untested; keep files small and read the document back (`FileExists`).

## Pagination / incremental sync

There is no cursor pagination. Two patterns:

1. **Date-window filter** — pass `PeriodStart`/`PeriodEnd` and split big ranges into smaller windows. The maximum is 3 months for invoices, offers and payments; a longer window fails with `Periood liiga pikk(max 3 kuud)`. Recurring invoices allow 180 days.
2. **High-water mark** — store the highest `ChangedDate` seen and start the next window there, overlapping by a day:
   - Documents (invoices, offers, payments, GL transactions): `DateType: 1` makes `PeriodStart`/`PeriodEnd` filter by change time.
   - Customers and vendors: the `ChangedDate` filter.
   - Items: no change filter and no `ChangedDate` in the result. Compare the full list instead.

**With `DateType: 1`, `PeriodEnd` is exclusive** (verified live for `getinvoices`, 2026-10): an invoice changed on the `PeriodEnd` day is missing. End the window on tomorrow's date.

There is no tombstone for a deleted payment; it stops appearing (verified live). Assume the same for other documents and compare against a full window when deletions matter.

Large unfiltered customer and vendor lists can return an ASP.NET stack trace (the manual says so), although an unfiltered `getcustomers` has also worked live for a few thousand customers. Filter where you can, and check the body when you cannot.

## Concurrency

- The API does not lock for writes. The manual states this explicitly: "We never lock for writing to allow our partners to write faster."
- Consequence: the client must guarantee uniqueness of `InvoiceNo` and avoid races. There is **no endpoint to fetch the next invoice number** — keep a server-side counter or use a UUID-derived numbering scheme.

## Immutability

- Invoices have **no update endpoint** — delete and recreate, or credit.
- GL rows have **no delete endpoint** — reverse with a new batch.
- Payments can be deleted, also when allocated to an invoice. See [payments.md](../../merit-aktiva-purchases-payments/references/payments.md).
- Customers, vendors and items have **no delete endpoint** — delete them in the web interface, after their documents.

## Response shape

- Older endpoints returned a JSON-encoded string (`"\"{...}\""`). Since 2024-02-08, most return plain JSON objects.
- Some successful calls return a plain string, not an object: `deleteinvoice` answers `"Müügiarve <no> <date> kustutatud."`, `sendinvoicebyemail` and `sendinvoiceaseinv` answer `OK`. Any other text from those two is an error message.
- Date fields can hold `1901-01-01T00:00:00` meaning "never" or "not set" (`EInvSentDate`, `EmailSent`, price periods, `SaveFrom`/`SaveTo`). Do not test them for null.
- Unknown request fields are ignored without a warning. Read back what matters.
- Errors come as `{"Message": "..."}`, plain text, problem JSON, an empty body, or an ASP.NET stack trace with status 200. See [error-playbook.md](error-playbook.md).
