---
name: merit-aktiva-ledger-reports
description: Use when posting general-ledger journal entries in Merit Aktiva (accruals, depreciation, reclassifications, corrections, payroll postings), choosing or checking account codes in the chart of accounts, pulling the income statement, balance sheet, customer debts, customer payments, sales, purchase or stock reports, reading or creating fixed assets, recording inventory movements between warehouses, or reconciling VAT accounts at month-end.
metadata:
  last-verified: "2026-12-31"
---

# merit-aktiva-ledger-reports

The general-ledger and reporting layer. Direct journal entry for adjustments that don't fit an invoice/payment pattern, plus the read-side endpoints that drive monthly close.

## When to use

- Manual journal entry — depreciation, accruals, reclassifications, FX adjustments, payroll postings, year-end true-ups.
- Pulling P&L, balance sheet, customer-debt aging, sales report, purchase report, inventory report.
- Fixed-asset cards, stock movements in, out or between warehouses.
- Reconciling the VAT accounts at month-end.

## GL rules (cast-iron)

1. **EntryRow must balance.** Sum of `Debit` across rows must equal sum of `Credit`. Server validates; unbalanced batch is rejected.
2. **`AccountCode` is required and must be right.** Take it from the company's own chart and check the name: a code with another meaning is accepted silently. `DepartmentCode` must exist in the company (`GET /api/v2/departments`); whether it can be omitted is untested, see [gl-transactions.md](references/gl-transactions.md#departments).
3. **`VatAmount` is mandatory whenever `TaxId` is set on a row.** Forgetting it returns a misleading "internal error" 500. Whether Merit then posts the VAT itself is **untested**, so do not combine `TaxId` with your own VAT row before the [trial-company check](references/gl-transactions.md#vat-on-gl-rows).
4. **500-row cap per `sendglbatch`.** Split large batches.
5. **No GL row deletion.** Reverse with a new batch (swap Debit/Credit on the rows that need to be undone).
6. **Use the documented version.** `sendglbatch`, `getglbatches`, `getglbatch`, `getglbatchesfull` are all **v1**. Report endpoints vary (see [reports.md](references/reports.md)).

## `sendglbatch` happy path

```json
POST /api/v1/sendglbatch
{
  "DocNo": "JV-2026-05-001",
  "BatchDate": "20260512",
  "EntryRow": [
    { "AccountCode": "1080", "Debit": 100.00,  "Memo": "Cash taken to the bank" },
    { "AccountCode": "1000", "Credit": 100.00, "Memo": "Cash taken to the bank" }
  ]
}
```

The manual shows no response body for this call. After posting, find the batch by its document number with `getglbatches` and confirm it is there once.

If a post times out, look it up the same way before sending it again.

## Confirmation guardrail

Before any `sendglbatch`, show:

1. The full payload in a fenced block.
2. A summary line per row (`Dr/Cr | Account name (code) | Amount | Memo`).
3. The balance check: sum of debits = sum of credits.
4. The user-facing effect: "Moves €100 from cash to deposits in transit, dated 2026-05-12."

Wait for explicit "yes" before POST. For batch journals (e.g. monthly depreciation across 30 fixed assets), show a row-count summary and require batch confirmation.

## The four most-used reports

### `getprofitrep` — P&L (income statement)

```json
POST /api/v1/getprofitrep
{ "EndDate": "20260512", "PerCount": 5 }
```

Returns `ErrorMsg` and `Data`, the hierarchical report lines with `RowType` (1=label, 3=account turnover, 4=formula), `Balance` array (one entry per month, descending from `EndDate`), and `Details` per account.

### `getbalancerep` — Financial position (balance sheet)

```json
POST /api/v1/getbalancerep
{ "EndDate": "20260512", "PerCount": 1 }
```

Returns assets / liabilities / equity at a snapshot date. Same structure as `getprofitrep` with `RowType` 2=account balance.

### `getcustdebtrep` — Customer debts (AR aging)

```json
POST /api/v1/getcustdebtrep
{ "CustName": "", "DebtDate": "20260512" }
```

Pass `CustName: ""` to get all customers. Returns one row per outstanding document with `PartnerName`, `DocType`, `DueDate`, `TotalAmount`, `PaidAmount`, `UnPaidAmount`. Age buckets must be computed client-side from `DueDate`.

### `getsalesrep` — Sales report

```json
POST /api/v2/getsalesrep
{ "StartDate": "20260101", "EndDate": "20260512", "ReportType": 2 }
```

`ReportType` values: 1=by invoices, 2=by customers, 3=by articles; the manual is inconsistent above 3. Response shape varies by type.

See [reports.md](references/reports.md) for the full list and response shapes.

## Pre-flight

1. Init caches for taxes and accounts — `merit-aktiva-masters`.
2. Check that the date is in an open year and outside the lock ([`getaccperiods`](../merit-aktiva-core/references/error-playbook.md#checking-that-the-period-is-open--getaccperiods)).
3. For anything with VAT, prefer an invoice endpoint over a GL batch.
4. Build the batch, balance-check locally, then **show + confirm** before POSTing.

## Common GL patterns

Codes are from Merit's [standard chart](references/chart-of-accounts.md). Verify them in the company's chart, and add `DepartmentCode` where the company uses departments.

### Monthly depreciation

If the company keeps its assets in Merit's fixed-asset register, let Merit calculate depreciation there and do not post it by hand: check `LastDeprDate` with `getfixassets` first ([fixed-assets-and-inventory.md](references/fixed-assets-and-inventory.md)). Without the register, debit depreciation expense and credit accumulated depreciation:

```json
POST /api/v1/sendglbatch
{
  "DocNo": "DEP-2026-05",
  "BatchDate": "20260531",
  "EntryRow": [
    { "AccountCode": "4810", "Debit": 333.33, "Memo": "Depreciation - computers May" },
    { "AccountCode": "1833", "Credit": 333.33, "Memo": "Accum. depreciation - computers" },
    { "AccountCode": "4810", "Debit": 250.00, "Memo": "Depreciation - vehicle May" },
    { "AccountCode": "1831", "Credit": 250.00, "Memo": "Accum. depreciation - vehicle" }
  ]
}
```

### Accrued expenses (month-end)

```json
POST /api/v1/sendglbatch
{
  "DocNo": "ACR-2026-05",
  "BatchDate": "20260531",
  "EntryRow": [
    { "AccountCode": "4385", "Debit": 1500.00,  "Memo": "Accrued accounting fees - May (invoice expected June)" },
    { "AccountCode": "2450", "Credit": 1500.00, "Memo": "Accrued accounting fees - May" }
  ]
}
```

Reverse in the following month when the actual invoice posts.

### VAT control reconciliation

Output VAT is on 2310 (and 2316 for import VAT), input VAT on 2311, 2312, 2313 and 2314. Compare the period's entries on them with the invoice lines, leaving out the VAT closing entry Merit books when a KMD is saved. Method: [reports.md](references/reports.md#building-a-vat-reconciliation-client-side). If they don't reconcile, investigate before posting anything; the usual cause is a miscoded transaction.

## When to read each reference

- [gl-transactions.md](references/gl-transactions.md) — full `sendglbatch` schema, VAT on GL rows, departments, attachments, listing, reversal.
- [chart-of-accounts.md](references/chart-of-accounts.md) — reading the chart, and Merit's standard account codes with Estonian and English names.
- [reports.md](references/reports.md) — full list of report endpoints with request payloads, paging (`getmoredata`) and response highlights.
- [fixed-assets-and-inventory.md](references/fixed-assets-and-inventory.md) — fixed-asset cards, locations, responsible persons, stock movements.

## Cross-references

- For auth and conventions: `merit-aktiva-core`.
- For account lookup, departments and dimensions: `merit-aktiva-masters` ([dimensions-and-prices.md](../merit-aktiva-masters/references/dimensions-and-prices.md)).
- For VAT codes and Estonian tax math: `estonian-bookkeeping`.
- For sales / purchase / payment side: respective `merit-aktiva-*` skills.
