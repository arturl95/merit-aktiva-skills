# `sendglbatch` — full reference

## Root fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `DocNo` | string(35) | yes | Your journal entry number; must be unique per period |
| `BatchDate` | YYYYMMDD | yes | Journal entry date |
| `EntryRow` | array of EntryRowObject | yes | At least two rows (one debit, one credit) |
| `Attachment` | object | no | `{ FileName, FileContent }` — supporting document, a PDF in base64 |
| `CurrencyCode` | string(4) | no | ISO; defaults to company default |
| `CurrencyRate` | decimal | no | ECB rate for BatchDate if omitted |

## `EntryRowObject`

| Field | Type | Req | Notes |
|---|---|---|---|
| `AccountCode` | string(8) | yes | Must exist in chart of accounts |
| `DepartmentCode` | string(16) | unclear | Must exist in company database. See [Departments](#departments) |
| `Debit` | decimal(18,2) | conditional | Either `Debit` or `Credit` per row, not both. Without VAT |
| `Credit` | decimal(18,2) | conditional | Without VAT |
| `Memo` | string(150) | no | Row description; printed on the journal |
| `ProjectCode` | string(20) | no | Must exist if supplied |
| `CostCenterCode` | string(20) | no | Must exist if supplied |
| `TaxId` | GUID | no | For VAT-tagged rows. See [VAT on GL rows](#vat-on-gl-rows) |
| `VatAmount` | decimal(18,2) | **mandatory if `TaxId` set** | Forgetting it returns a 500 |

## Rules

1. **Balance**: `sum(row.Debit for row) == sum(row.Credit for row)`. Validated server-side.
2. **`TaxId` ↔ `VatAmount`**: paired. Either both or neither.
3. **AccountCode/DepartmentCode/ProjectCode** must exist where used.
4. **500 rows max** per batch.
5. **No update / no row delete** — to reverse, post a new batch.
6. **Not for invoices.** The manual tells you to use the sales and purchase invoice endpoints instead. A GL batch on 1200 or 2110 is not an invoice document that a payment call could refer to.

## Minimum example

```json
POST /api/v1/sendglbatch
{
  "DocNo": "JV-2026-001",
  "BatchDate": "20260512",
  "EntryRow": [
    { "AccountCode": "1080", "Debit": 100.00, "Memo": "Cash taken to the bank" },
    { "AccountCode": "1000", "Credit": 100.00, "Memo": "Cash taken to the bank" }
  ]
}
```

Account codes in the samples are from the [standard chart](chart-of-accounts.md); check them in the company's own chart.

## Rich example — reclassification with project and attachment

```json
POST /api/v1/sendglbatch
{
  "DocNo": "JV-2026-002",
  "BatchDate": "20260512",
  "CurrencyCode": "EUR",
  "EntryRow": [
    {
      "AccountCode": "4320",
      "Debit": 100.00,
      "Memo": "Reclass from office supplies: keyboards",
      "DepartmentCode": "<department-code>",
      "ProjectCode": "<project-code>"
    },
    {
      "AccountCode": "4330",
      "Credit": 100.00,
      "Memo": "Reclass to IT: keyboards",
      "DepartmentCode": "<department-code>",
      "ProjectCode": "<project-code>"
    }
  ],
  "Attachment": {
    "FileName": "memo.pdf",
    "FileContent": "<base64>"
  }
}
```

## Departments

The manual says `DepartmentCode` "must be found in the company database", without the "if used" it adds for `ProjectCode` and `CostCenterCode`. Whether it can be omitted is **untested**. If the company uses departments, send a code from `GET /api/v2/departments` on every row. If it has none, post one small batch without the field in a trial company before relying on it. For departments and dimensions, see [dimensions-and-prices.md](../../merit-aktiva-masters/references/dimensions-and-prices.md). `sendglbatch` itself has no `Dimensions` field.

## VAT on GL rows

`TaxId` requires `VatAmount`, and `Debit`/`Credit` are "without VAT". The manual does **not** say whether Merit then posts the VAT entry itself. If it does, a separate row on 2311 books the VAT twice; if it does not, leaving that row out loses the VAT.

Check in a trial company before using `TaxId` on a GL row:

1. Post a cost of 100.00 with `TaxId` and `VatAmount` 24.00 and a credit of 124.00, without a VAT row. Note whether it is accepted or refused as unbalanced.
2. Post the same with an explicit 24.00 debit on 2311.
3. Read both back with `getglbatchesfull` and `"WithLines": 1`, and compare the entries on 2311 and the VAT return in Merit.

Until then, enter purchases with VAT through `sendpurchinvoice`, where the VAT posting is handled for you.

## Currency

For a non-EUR batch, set `CurrencyCode` and (optionally) `CurrencyRate`. The system computes the EUR equivalent on each row for reporting. If the rate is omitted, Merit takes the ECB rate for the date.

## Attachments

`Attachment.FileContent` is base64 of the source document (the manual says PDF). Maximum size is undocumented; keep under a few MB.

## Listing GL batches

```json
POST /api/v1/getglbatches
{ "PeriodStart": "20260501", "PeriodEnd": "20260512", "DateType": 0 }
```

| Field | Type | Req | Notes |
|---|---|---|---|
| `PeriodStart` | YYYYMMDD | yes | |
| `PeriodEnd` | YYYYMMDD | yes | **Max period: 3 months** |
| `DateType` | int | no | 0 = document date; 1 = changed date |

Returns headers only (GLBId, BatchCode, No, Document, BatchDate, CurrencyCode, CurrencyRate, TotalAmount, PriceInclVat, FileExists, ChangedDate). The manual spells the file flag `FileExsists` for this list, while `getglbatch` was seen live with `FileExists`; check which one you get. For full details including rows:

```json
POST /api/v1/getglbatch
{ "Id": "<batch-guid>", "AddAttachment": false }
```

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | yes | Batch GUID |
| `AddAttachment` | boolean | no | If true, includes FileName/FileContent in response |

Or fetch a range with rows in one call:

```json
POST /api/v1/getglbatchesfull
{ "PeriodStart": "20260501", "PeriodEnd": "20260512", "WithLines": 1, "DateType": 0 }
```

| Field | Type | Req | Notes |
|---|---|---|---|
| `PeriodStart` | YYYYMMDD | yes | |
| `PeriodEnd` | YYYYMMDD | yes | **Max period: 31 days** |
| `WithLines` | int | no | 1 = include entry rows |
| `WithCostAlloc` | int | no | 1 = include cost allocations |
| `DateType` | int | no | 0 = document date; 1 = changed date |

Returns headers + rows in one call (heavier response; rate-limit accordingly). Headers carry `DocId`, the id of the source document; `Entries` carry `AccountCode`, `DebitAmount`, `CreditAmount`, `DepartmentCode`, `TaxId`, `TaxPct` and `CostAllocLines`. That makes it the best source for VAT reconciliation by account and tax code. Note the tighter 31-day window vs 3 months for `getglbatches`.

## No delete — how to reverse

Post a new batch that mirrors the original with `Debit` / `Credit` swapped:

```json
POST /api/v1/sendglbatch
{
  "DocNo": "JV-2026-002-REV",
  "BatchDate": "20260513",
  "EntryRow": [
    { "AccountCode": "4320", "Credit": 100.00, "Memo": "Reversal of JV-2026-002", "DepartmentCode": "<department-code>", "ProjectCode": "<project-code>" },
    { "AccountCode": "4330", "Debit": 100.00, "Memo": "Reversal of JV-2026-002", "DepartmentCode": "<department-code>", "ProjectCode": "<project-code>" }
  ]
}
```

This is best practice for audit anyway — never edit history.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/general-ledger-transactions/creating-general-ledger-transactions/
- https://api.merit.ee/connecting-robots/reference-manual/general-ledger-transactions/get-list-of-gl-transactions/
- https://api.merit.ee/connecting-robots/reference-manual/general-ledger-transactions/getting-gl-transaction-details/
- https://api.merit.ee/connecting-robots/reference-manual/general-ledger-transactions/getting-gl-transactions-full-details/


## Verified in live tests (2026-10)

- `sendglbatch` accepts `Attachment {FileName, FileContent}`; `getglbatch` then shows `FileExists: true`.
- An unknown account gives 400 `"Puudub PR konto 1351."`. Accounts can't be created via the API; add them in Seadistused → Kontoplaan.
- To check a date before posting, read the open years and the lock range with [`getaccperiods`](../../merit-aktiva-core/references/error-playbook.md#checking-that-the-period-is-open--getaccperiods).
- A date outside open financial years (e.g. a 1 January reversal before the next year exists) gives 400 `"Dokumendi kuupäev ei asu aktiivses majandusaastas või lubatud salvestamisvahemikus."`. Open the year in Seadistused → Majandusaastad. The same screen holds "Salvestamine lubatud perioodis" (Merit's period lock).
- `getbalancerep` (`EndDate`, `PerCount: 1`) returns `Details[].Balance` as a **list** (one value per period), so read `[0]`. An account with zero balance may be absent.
