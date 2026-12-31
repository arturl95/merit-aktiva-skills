---
name: merit-aktiva-sales
description: Create, list, credit, delete, email and e-invoice sales invoices in Merit Aktiva, and handle quotes, sales orders, prepayment invoices and recurring invoices. Use when issuing customer invoices, posting credit notes, sending an invoice as an e-invoice or PDF, turning an offer into an invoice, setting up contract billing with meter readings, or pulling sales-side data such as unpaid invoices and invoice details.
metadata:
  last-verified: "2026-12-31"
---

# merit-aktiva-sales

The sales side of Merit Aktiva. Covers `sendinvoice` (v2), credit invoices, listing/incremental sync, e-invoicing, PDF retrieval, email delivery, offers and orders, and recurring invoices.

## When to use

- "Post an invoice", "send a sales invoice", "bill the customer".
- "Credit note", "void invoice X" — issue a credit invoice (no direct update).
- "List this month's invoices", "find unpaid invoices".
- "Email the invoice", "get the invoice PDF".
- "Send it as an e-invoice", "can this customer receive e-invoices?".
- "Make a quote", "sales order", "prepayment invoice", "turn the offer into an invoice".
- "Monthly contract invoice", "enter the meter readings".

## Pre-flight (every call)

1. Confirm `MERIT_API_ID` / `MERIT_API_KEY` are loaded — see `merit-aktiva-core`.
2. Initialize the per-session caches via `merit-aktiva-masters` (taxes and accounts).
3. Resolve the customer's `Id` via `getcustomers` (or create new via `sendcustomer`).
4. Resolve each line's item via `getitems` (or create via `senditems`).
5. Resolve the right `TaxId` from the tax cache. If unsure which VAT code applies, consult `estonian-bookkeeping`.
6. Build the payload. Round each row to 2 decimals, half away from zero, and calculate VAT per row, **before** summing `TaxAmount` and `TotalAmount`.
7. **Show the payload to the user and wait for confirmation.** Only then POST.
8. Read the invoice back with `getinvoice` and compare `TaxAmount` and `TotalSum` with what you showed.

## `sendinvoice` happy path (minimal)

`POST /api/v2/sendinvoice`

```json
{
  "Customer": { "Id": "<customer-guid-from-getcustomers>" },
  "InvoiceNo": "2026-0042",
  "DocDate": "20260512",
  "DueDate": "20260526",
  "InvoiceRow": [
    {
      "Item": { "Code": "CONSULT-HR", "Description": "Consulting", "Type": 2 },
      "Quantity": 8,
      "Price": 100.00,
      "TaxId": "<24pct-tax-guid>"
    }
  ],
  "TaxAmount": [{ "TaxId": "<24pct-tax-guid>", "Amount": 192.00 }],
  "TotalAmount": 800.00
}
```

Response:

```json
{ "CustomerId": "<guid>", "InvoiceId": "<guid>", "InvoiceNo": "2026-0042", "RefNo": "202600428", "NewCustomer": false, "EInvReceiver": true }
```

`InvoiceId` is the invoice's id everywhere else, where it is called `SIHId`. `RefNo` and `NewCustomer` may be null.

See [sendinvoice-schema.md](references/sendinvoice-schema.md) for every field and three full examples (minimal, mid, rich).

## The six cast-iron rules

1. **Round each row to 2 decimals before summing.** `TotalAmount` must equal the sum of the rounded rows, or Merit rejects the invoice (`Ridade summa ei võrdu arve summaga`). `TaxAmount` is not checked this way: Merit books VAT per row and silently replaces your figure. Details: [conventions.md](../merit-aktiva-core/references/conventions.md#rounding-invoice-totals).
2. **`TaxId` is required on every row, and Merit does not check that it fits.** Even 0% lines need one. An input-VAT code on a sales line is accepted without an error, so pick the code as described in [taxes-and-accounts.md](../merit-aktiva-masters/references/taxes-and-accounts.md) and stop when none or several fit.
3. **Different VAT rates need different item codes, and so do goods and services.** The VAT declaration depends on it, but the API does not enforce it. If you have one item being sold under both domestic 24% and intra-EU 0%, register two `Code`s (e.g. `CONSULT-HR` and `EU-CONSULT-HR`).
4. **No invoice update.** Delete and recreate, or issue a credit invoice.
5. **`InvoiceNo` must be unique.** There is no server-side locking and no "next number" endpoint. Track your own counter. For high-concurrency, use a UUID-prefixed scheme (e.g. `INV-2026-<short-uuid>`).
6. **Never blindly resend `sendinvoice`.** After a timeout, a 5xx or a 200 without `InvoiceId`, look the number up with `getinvoices2` (`InvNo`) first. See the [retry policy](../merit-aktiva-core/references/error-playbook.md#retry-policy).

## Deleting an invoice

`POST /api/v2/deleteinvoice/{invoiceId}` with body `{}`.

- The id goes in the URL; without it the v2 path gives a bare 404. The older `POST /api/v1/deleteinvoice` with `{ "Id": "<invoice-guid>" }` worked live in December 2026, also for credit invoices.
- Success is 200 with a JSON string such as `"Müügiarve <no> <date> kustutatud."`, not an object (seen on v1).
- A paid invoice cannot be deleted until its payment is removed. An invoice that has a stock credit invoice, or that belongs to the opening balances, cannot be deleted either.
- Prefer a credit invoice once the customer has received the original.

## Confirmation guardrail

Before any `sendinvoice` / `sendinvoicebyemail` / `sendinvoiceaseinv` / `deleteinvoice` / offer or recurring-invoice write:

1. Show the full JSON payload in a fenced block.
2. Summarise the effect in plain English:
   > Will create invoice **2026-0042** dated **2026-05-12**, due **2026-05-26**, for customer **Acme OÜ**: 8h of consulting @ €100/h. Net €800.00, VAT 24% €192.00, **Total €992.00**.
3. Wait for explicit "yes" / "go" / "post it" / equivalent before POSTing.

For batch jobs (e.g. posting 30 monthly retainers), show a summary table of all rows and require a single batch confirmation, OR let the user request per-row review.

## Credit invoices

Use `sendinvoice` with `AccountingDoc: 5`, negative quantities and negative totals, dated in the period you issue it. Supply `ItemCostAmount` on each row that is a stock item (`Type: 1`). A credit invoice does not close the original invoice by itself. See [credit-invoices.md](references/credit-invoices.md) for the full pattern.

## E-invoicing

Two steps: `sendinvoice` creates the invoice, then `POST /api/v2/sendinvoiceaseinv` with `{ "Id": "<invoice-guid>" }` sends it as an e-invoice. The answer is `OK`, or `api-noeinv` when the receiver cannot take e-invoices. See [e-invoicing.md](references/e-invoicing.md) for operators, identifiers and who may demand an e-invoice.

## PDFs and email

`POST /api/v2/getsalesinvpdf` with `{ "Id": "<invoice-guid>" }` returns `{ "FileName": "...", "FileContent": "<base64-pdf>" }`.

`POST /api/v2/sendinvoicebyemail` with `{ "Id": "<invoice-guid>" }` emails the invoice to the address on the customer card and answers `OK` or the mail server's error.

Both take an optional `"DelivNote": true`, which leaves out the prices (delivery note layout). See [invoice-pdf-and-email.md](references/invoice-pdf-and-email.md).

## Listing and incremental sync

`POST /api/v2/getinvoices`

```json
{ "PeriodStart": "20260401", "PeriodEnd": "20260601", "UnPaid": false, "DateType": 0 }
```

- `DateType`: 0 = filter by document date (default), 1 = filter by changed date.
- With `DateType: 1`, `PeriodEnd` is exclusive: end the window on tomorrow's date, or today's changes are missed.
- The period cannot exceed 3 months.
- `BankId` (GUID) is an optional filter.
- `POST /api/v2/getinvoices2` filters by `InvNo`, `CustName` or `CustId` instead of a period.
- Deleting a payment does not move the invoice's `ChangedDate`; see [payments.md](../merit-aktiva-purchases-payments/references/payments.md).

### List row

| Field | Notes |
|---|---|
| `SIHId` | Invoice id. Use it as `Id` in `getinvoice`, `getsalesinvpdf`, `sendinvoicebyemail`. There is no `InvoiceId` here |
| `InvoiceNo`, `AccountingDoc`, `ReferenceNo`, `ContractNo` | `AccountingDoc` 5 = credit invoice |
| `DocumentDate`, `TransactionDate`, `DueDate`, `ChangedDate` | `YYYY-MM-DDTHH:mm:ss` |
| `CustomerId`, `CustomerName`, `CustomerRegNo`, `VatRegNo`, `Contact` | |
| `TotalAmount` | **Net**, without VAT |
| `TaxAmount`, `RoundingAmount` | |
| `TotalSum` | **Gross**, what the customer pays |
| `PaidAmount`, `Paid` | A part-paid invoice has `Paid: false` and `PaidAmount` = the part |
| `CurrencyCode`, `CurrencyRate`, `PriceInclVat`, `ProfitAmount` | |
| `EInvSent`, `EInvSentDate`, `EmailSent` | The dates hold `1901-01-01T00:00:00` when nothing was sent; do not test for null |
| `EInvOperator` | 0 none, 1 Omniva/Finbite, 3 Merit, 4 Apix, 5 Telema. **Not** the same codes as on the customer card |
| `OfferId`, `OfferDocType`, `OfferNo`, `PerSHId`, `PerSHNo` | Source offer or recurring invoice |
| `FileExists`, `BatchInfo`, `UserName`, `HComment`, `FComment` | `BatchInfo` = GL batch code |
| `DepartmentCode`, `DepartmentName`, `Dimension1Code` … `Dimension7Code` | |

`getinvoices2` rows are documented with fewer fields: no `EInvSentDate`, `EInvOperator`, offer, contract, contact or `FileExists` fields.

## Invoice detail lookup

`POST /api/v2/getinvoice` with `{ "Id": "<invoice-guid>" }`. Returns four parts:

```json
{
  "Header": { "SIHId": "<guid>", "InvoiceNo": "2026-0042", "TotalAmount": 800.00, "TaxAmount": 192.00, "TotalSum": 992.00, "PaidAmount": 0.00, "Paid": false, "FileExists": false },
  "Lines": [
    { "SILId": "<guid>", "ArticleCode": "CONSULT-HR", "Description": "Consulting", "Quantity": 8.0, "Price": 100.00, "TaxId": "<guid>", "TaxName": "24% käibemaks", "TaxPct": 24.0, "AmountExclVat": 800.00, "VatAmount": 192.00, "AmountInclVat": 992.00, "AccountCode": "3000" }
  ],
  "Payments": [
    { "PaymDate": "2026-05-26T00:00:00", "Amount": 992.00, "PaymentMethod": "<bank>", "PaymentId": "<guid>" }
  ],
  "Attachment": null
}
```

(Shortened, with illustrative values.)

- **Header** has the list-row fields plus `Dimensions` (`DimId`, `DimValueId`, `DimCode`), but **no `ChangedDate`**. An unknown id gives 400 `Sellise id-ga dokument puudub.`
- **Lines** also have `LocationCode`, `DiscountPct`, `DiscountAmount`, `UOMName`, `ItemCostAmount`, `ProfitAmount`, `DepartmentCode`, `FixAsset`, `StorLifeDate`, `BatchNo` and `DimAllocation` (`DimId`, `Code`, `AllocPct`, `AllocAmount`).
- **Payments**: do not match `PaymentId` to `PHId` from `getpayments`; the two have differed for what looked like the same payment. Compare amount, date and `PaidAmount`.
- **Attachment** (`Filename`, `FileContent`) comes with `"AddAttachment": true` and holds only a file somebody attached, not Merit's rendered PDF. Use `getsalesinvpdf` for that.

## When to read each reference

- [sendinvoice-schema.md](references/sendinvoice-schema.md) — full v2 schema, every field, three examples.
- [credit-invoices.md](references/credit-invoices.md) — credit-note pattern, VAT period, offsetting, stock items.
- [e-invoicing.md](references/e-invoicing.md) — `sendinvoiceaseinv`, operator codes, identifiers, legal position.
- [invoice-pdf-and-email.md](references/invoice-pdf-and-email.md) — `getsalesinvpdf`, `sendinvoicebyemail`, attaching custom PDFs.
- [offers-and-recurring.md](references/offers-and-recurring.md) — quotes, sales orders, prepayment invoices, recurring invoices and meter readings, `sendinvoicexml`, `sendinvoice2`.

## Cross-references

- For auth, conventions and errors: `merit-aktiva-core`.
- For resolving customer / item / TaxId / dimensions, and price lists: `merit-aktiva-masters`.
- For which VAT code applies: `estonian-bookkeeping`.
- For recording the payment that closes the invoice, or a settlement: `merit-aktiva-purchases-payments`.
