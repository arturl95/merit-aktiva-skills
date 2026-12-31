# `sendinvoice` v2 — full schema

`POST /api/v2/sendinvoice`. v2 has dimensions, currency rate auto-fill, a payer object, file attachments, and Polish KSeF fields; v1 is planned to be discontinued.

## Root fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `Customer` | CustomerObject | yes | By `Id` (recommended) or fully-specified new customer |
| `InvoiceNo` | string(35) | yes | Unique. No server-side locking. |
| `AccountingDoc` | enum | no | 1=invoice, 2=rachunek (PL), 3=paragon (PL), 4=no doc, **5=credit invoice**, 6=prepayment invoice, 7=finance charge, 8=delivery order, 9=group invoice. The manual states no default; send it explicitly for anything but an ordinary invoice. |
| `DocDate` | YYYYMMDD | no | Defaults to today |
| `DueDate` | YYYYMMDD | no | Defaults to `DocDate + customer.PaymentDeadLine` |
| `TransactionDate` | YYYYMMDD | no | Ledger date; also decides the VAT return period. Defaults to `DocDate` |
| `RefNo` | string(36) | no | Omit it and Merit generates a valid viitenumber: the digits of `InvoiceNo` plus the 7-3-1 check digit (verified live; `2026-0042` → `202600428`). Numbers that differ only in letters would get the same reference. If you send your own, validate the check digit yourself |
| `CurrencyCode` | string(4) | no | ISO; defaults to customer's `CurrencyCode` or company default |
| `CurrencyRate` | decimal(18,7) | no | v2: ECB rate of `DocDate` if omitted |
| `DepartmentCode` | string(20) | no | Must exist |
| `InvoiceRow` | array of InvoiceRowObject | yes | At least one |
| `TaxAmount` | array of TaxObject | yes | Grouped by `TaxId`, summed across rows. Omitting it gives 500 `urn:NullReferenceException` |
| `TotalAmount` | decimal(18,2) | no | **Net** of VAT. Must equal the sum of the rounded rows, else `Ridade summa ei võrdu arve summaga` |
| `RoundingAmount` | decimal(18,2) | no | Rounds the invoice total (`TotalSum`). Does not affect `TotalAmount` |
| `Payment` | PaymentObject | no | Marks invoice paid in one go |
| `Hcomment` | string(4K) | no | Header comment (printed top). If omitted, Merit takes it from the customer card |
| `Fcomment` | string(4K) | no | Footer comment (printed bottom). If omitted, Merit takes it from the customer card |
| `ContractNo` | string(35) | no | Contract number, included in the e-invoice |
| `PDF` | string | no | Base64 of a custom PDF to attach. See [invoice-pdf-and-email.md](invoice-pdf-and-email.md) |
| `FileName` | string(100) | no | v2 — file name for the PDF |
| `Payer` | PayerObject | no | v2 — when payer differs from invoice customer |
| `ReserveItems` | bool | no | v2 — reserve stock immediately |
| `DeliveryType` | bool | no | v2 |
| `Dimensions` | array of DimensionsObject | no | v2. Projects and cost centres go here; `ProjectCode` and `CostCenterCode` are documented on v1 only |
| `ProcCodes` | array of strings | no | PL only: SW, EE, TP, TT_WNT, TT_D, MR_T, MR_UZ, I_42, I_63, B_SPV, B_SPV_DOSTAWA, B_MRV_PROWIZJA, MPP, WSTO_EE, IED |
| `KsefNumber` | string(36) | no | PL only |

There is no invoice-language field: the language comes from the customer's `SalesInvLang`.

## `InvoiceRowObject`

| Field | Type | Req | Notes |
|---|---|---|---|
| `Item` | ItemObject | yes | See below |
| `Quantity` | decimal(18,3) | yes | |
| `Price` | decimal(18,7) | no | If omitted, looked up from the sales price table (see [dimensions-and-prices.md](../../merit-aktiva-masters/references/dimensions-and-prices.md)) |
| `DiscountPct` | decimal(18,2) | no | Whole-number percent (5 = 5%) |
| `DiscountAmount` | decimal(18,2) | no | `Quantity * Price * DiscountPct / 100`, subtracted from the row before row rounding. Merit's examples send it together with `DiscountPct`; do the same. Negative on a credit invoice |
| `TaxId` | GUID | yes | From the tax cache. Required on every row, even 0%; omitting it gives 500 `urn:NullReferenceException`. Merit does not check that the code suits a sale |
| `LocationCode` | string(20) | no | For stock items |
| `DepartmentCode` | string(20) | no | |
| `GLAccountCode` | string(10) | no | Override default sales account |
| `ItemCostAmount` | decimal(18,2) | conditional | **Required for credit-invoice rows of stock items.** See [credit-invoices.md](credit-invoices.md) |
| `VatDate` | YYYYMMDD | no | Tax point if different from invoice date |
| `Dimensions` | array of DimensionsObject | no | v2 |

Merit ignores unknown row fields without a warning. A unit sent on the row as `UnitofMeasureName` was dropped (verified live); it belongs in `Item.UOMName`.

## `ItemObject` (within row)

| Field | Type | Req | Notes |
|---|---|---|---|
| `Code` | string(20) | yes | Looked up by code; if not found and other fields supplied, created on the fly. A created item keeps this row's VAT code as its default |
| `Description` | string(150) | yes | Truncated if longer |
| `Type` | enum | yes when adding | 1=stock, 2=service, 3=item |
| `UOMName` | string(64) | no | Unit of measure. The only place to send the unit |
| `DefLocationCode` | string(20) | conditional | Required for stock items in multi-stock companies |
| `GTUCode` | enum | no | PL-only (1–13) |
| `SalesAccCode`, `PuchaseAccCode`, `InventoryAccCode`, `CostAccCode` | string(10) | no | v2. Used only when this row creates a new **stock** item. To change the account of a row, use the row's `GLAccountCode` |

The manual spells `PuchaseAccCode` without the first "r" on this page and `PurchaseAccCode` on the item page. Which one works here is untested; create stock items with `senditems` instead.

## `CustomerObject` (within invoice)

Three cases, per the manual:

- **`Id` found** → that customer is used and the other fields are ignored. Recommended.
- **No `Id` (or not found), `Name` exists in Merit** → the existing customer is used, and its stored data wins over your payload. Matching is by **name**, not by registry code.
- **Neither matches** → a new customer is created from the other fields. Required then: `Name`, `NotTDCustomer`, `CountryCode`; send `City` too when the country is not `EE`, because `sendcustomer` requires it there. Same fields as `sendcustomer` in [customers.md](../../merit-aktiva-masters/references/customers.md).

## `TaxObject` (within `TaxAmount`)

| Field | Type | Req |
|---|---|---|
| `TaxId` | GUID | yes |
| `Amount` | decimal(18,2) | yes |

**Important**: group rows by `TaxId`, sum the per-row VAT (the row's net amount rounded to 2dp, times `TaxPct / 100`, rounded to 2dp again), then build one `TaxAmount` entry per distinct `TaxId`. Do not calculate VAT once on the group total: Merit books it per row and silently replaces a differing amount. See [conventions.md](../../merit-aktiva-core/references/conventions.md#rounding-invoice-totals).

## `DimensionsObject` (v2 — used in header and row `Dimensions` arrays)

| Field | Type | Notes |
|---|---|---|
| `DimId` | int | Dimension identifier |
| `DimValueId` | GUID | Dimension value identifier |
| `DimCode` | string | Dimension value code |

Fetch the ids with `getdimensions`; see [dimensions-and-prices.md](../../merit-aktiva-masters/references/dimensions-and-prices.md).

## `PayerObject` (v2)

Used when somebody other than the invoice customer pays. It works like the customer object: `Id` if the payer exists, otherwise `Name`, `NotTDCustomer` and `CountryCode` are required and the payer is created. Other fields: `RegNo`, `VatRegNo`, `CurrencyCode`, `PaymentDeadLine`, `OverDueCharge`, `RefNoBase`, `Address`, `City`, `County`, `PostalCode`, `PhoneNo`, `PhoneNo2`, `HomePage`, `Email`, `SalesInvLang`, `Contact` (string(35)), `GLNCode`, `PartyCode`, `EInvOperator`, `EInvPaymId`, `BankAccount`, `Dimensions`, `CustGrCode`, `ShowBalance`. Per the reference manual, untested.

## `PaymentObject` (optional, marks invoice paid)

| Field | Type | Req | Notes |
|---|---|---|---|
| `PaymentMethod` | string(150) | yes | Must match a method configured in Merit (e.g. `Bank`, `Cash`) |
| `PaidAmount` | decimal(18,2) | yes | Including VAT. Not more than the invoice total; less for a partial payment |
| `PaymDate` | YYYYMMDD or YYYYMMDDHHmm | yes | |

## Response

```json
{
  "CustomerId": "<guid>",
  "InvoiceId":  "<guid>",
  "InvoiceNo":  "2026-0042",
  "RefNo":      "202600428",
  "NewCustomer": false,
  "EInvReceiver": true
}
```

`RefNo` and `NewCustomer` may be null. `EInvReceiver` is listed without a description; by its name it tells whether the customer can receive e-invoices. A 200 without `InvoiceId` is not a success: look the invoice up before doing anything else.

## Example 1 — minimal viable

```json
{
  "Customer": { "Name": "Acme OÜ", "RegNo": "12345678", "NotTDCustomer": false, "CountryCode": "EE" },
  "InvoiceNo": "2026-0001",
  "DocDate": "20260512",
  "DueDate": "20260612",
  "InvoiceRow": [
    {
      "Item": { "Code": "CONSULT-HR", "Description": "Consulting", "Type": 2 },
      "Quantity": 1,
      "Price": 100.00,
      "TaxId": "<24pct-tax-guid>"
    }
  ],
  "TaxAmount": [{ "TaxId": "<24pct-tax-guid>", "Amount": 24.00 }],
  "TotalAmount": 100.00
}
```

## Example 2 — paid invoice with header/footer comments

```json
{
  "Customer": { "Id": "8a3b...-..." },
  "InvoiceNo": "2026-0042",
  "DocDate": "20260512",
  "DueDate": "20260526",
  "InvoiceRow": [
    {
      "Item": { "Code": "CONSULT-HR", "Description": "Consulting (May)", "Type": 2 },
      "Quantity": 8,
      "Price": 100.00,
      "TaxId": "<24pct-tax-guid>"
    }
  ],
  "TaxAmount": [{ "TaxId": "<24pct-tax-guid>", "Amount": 192.00 }],
  "TotalAmount": 800.00,
  "Payment": { "PaymentMethod": "Bank", "PaidAmount": 992.00, "PaymDate": "20260512" },
  "Hcomment": "Thank you for your business.",
  "Fcomment": "Reference: contract 2025-04. Payment within 14 days."
}
```

## Example 3 — rich: multi-row, multi-VAT, dimensions, custom PDF

```json
{
  "Customer": { "Id": "8a3b...-..." },
  "InvoiceNo": "2026-0123",
  "DocDate": "20260512",
  "DueDate": "20260526",
  "TransactionDate": "20260512",
  "CurrencyCode": "EUR",
  "CurrencyRate": 1.0,
  "DepartmentCode": "MAIN",
  "InvoiceRow": [
    {
      "Item": { "Code": "CONSULT-HR", "Description": "Consulting (hourly)", "Type": 2 },
      "Quantity": 12, "Price": 150.0, "DiscountPct": 10, "DiscountAmount": 180.00,
      "TaxId": "<24pct-tax-guid>",
      "GLAccountCode": "3000",
      "Dimensions": [{ "DimId": 1, "DimCode": "NORTH", "DimValueId": "<region-value-guid>" }]
    },
    {
      "Item": { "Code": "BOOK", "Description": "Book sale (reduced VAT)", "Type": 3 },
      "Quantity": 5, "Price": 30.0,
      "TaxId": "<9pct-tax-guid>"
    }
  ],
  "TaxAmount": [
    { "TaxId": "<24pct-tax-guid>", "Amount": 388.80 },
    { "TaxId": "<9pct-tax-guid>",  "Amount":  13.50 }
  ],
  "TotalAmount": 1770.00,
  "Hcomment": "Q2 services + book stock",
  "PDF": "<base64-encoded-pdf>",
  "FileName": "INV-2026-0123.pdf"
}
```

VAT math for the rich example:
- Row 1: 12 × 150 × 0.9 = 1,620.00 net × 24% = 388.80 VAT.
- Row 2: 5 × 30 = 150.00 net × 9% = 13.50 VAT.
- TotalAmount (net) = 1,620 + 150 = 1,770.00. Grand total incl VAT = 2,172.30.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/get-invoice-details/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/get-list-of-invoices/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/delete-invoice/
