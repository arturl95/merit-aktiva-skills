# Purchase invoices — full reference

## `POST /api/v2/sendpurchinvoice`

### Root fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `Vendor` | VendorObject | yes | By `Id` (preferred) or fully-specified new vendor |
| `BillNo` | string(35) | no | The **vendor's** invoice number |
| `DocDate` | YYYYMMDD | no | Issue date on the vendor's invoice |
| `TransactionDate` | YYYYMMDD | no | Date the supply was performed; defaults to `DocDate` |
| `DueDate` | YYYYMMDD | no | Defaults to `DocDate + vendor.PaymentDeadLine` |
| `CurrencyCode` | string(4) | no | ISO; defaults to vendor's currency or company default |
| `CurrencyRate` | decimal(18,7) | no | v2: ECB rate of `DocDate` if omitted |
| `RefNo` | string(36) | no | Vendor's reference number (e.g. their payment reference) |
| `BankAccount` | string(50) | no | Vendor bank account |
| `InvoiceRow` | array of InvoiceRowObject | no | Line items |
| `TaxAmount` | array of TaxObject | yes | `{ TaxId, Amount }`, grouped by `TaxId`, summed |
| `TotalAmount` | decimal(18,2) | no | Net of VAT |
| `RoundingAmount` | decimal(18,2) | no | Rounds the invoice total; does not affect `TotalAmount` |
| `Hcomment`, `Fcomment` | string(4K) | no | Comment before / after the invoice rows |
| `ExpenseClaim` | bool | no | `true` → expense claim semantics |
| `Attachment` | object | no | `{ FileName, FileContent: <base64> }` — e.g. scanned receipt. The manual says PDF |
| `DepartmentCode` | string(20) | no | Must exist in database |
| `Dimensions` | array of DimensionsObjects | no | v2; must exist in database. See [dimensions-and-prices.md](../../merit-aktiva-masters/references/dimensions-and-prices.md) |
| `ProjectCode` | string(20) | no | v1 only |
| `Payment` | PaymentObject | no | Inline payment at time of entry, see below |
| `Receiver` | ReceiverObject | no | v2; same fields as a new vendor |

### Sub-objects

**New vendor** (`Vendor` without a known `Id`): `Name` (150), `VatAccountable` (bool) and `CountryCode` (2) are required; send `City` too when the country is not `EE`, because `sendvendor` requires it there. Optional: `RegNo`, `VatRegNo`, `CurrencyCode`, `PaymentDeadLine`, `OverDueCharge`, `Address`, `City`, `County`, `PostalCode`, `PhoneNo`, `PhoneNo2`, `HomePage`, `Email`. With an `Id` that Merit knows, the other fields are ignored.

**`Payment`:** `PaymentMethod` (150, the name of a payment method in the company, see `getpaymenttypes`), `PaidAmount` (with VAT; the invoice total or less for a partial payment), `PaymDate`.

**`Item`:** `Code` (20, required), `Description` (100, required), `Type` (1 = stock item, 2 = service, 3 = item; required when the item is new), `UOMName` (64, required for stock items), `DefLocationCode` (20, for a new stock item when the company has several stocks).

### `InvoiceRowObject` (purchase side)

A row has no `Description` field of its own; the text goes in `Item.Description`. Send `Item` with `Code` and `Description` on every row, expense rows included, and route the cost with `GLAccountCode`. Whether a row without `Item` is accepted is untested. To find out, post one such row in a trial company and read it back with `getpurchorder`.

| Field | Type | Req | Notes |
|---|---|---|---|
| `Item` | ItemObject | send it | See above |
| `Quantity` | decimal(18,3) | no | |
| `Price` | decimal(18,7) | no | |
| `TaxId` | GUID | yes | From the tax list, see [taxes-and-accounts.md](../../merit-aktiva-masters/references/taxes-and-accounts.md) |
| `GLAccountCode` | string(10) | no | Expense account; without it, default routing applies |
| `LocationCode` | string(20) | no | For stock items when there are several stocks |
| `DepartmentCode` | string(20) | no | Must exist in database |
| `Dimensions` | array of DimensionsObjects | no | v2 |
| `VatDate` | string(20) | no | v2 |
| `SalesAccCode` | string(10) | no | v2 |
| `PurchaseAccCode` | string(10) | no | v2; ignored if `GLAccountCode` supplied |
| `InventoryAccCode` | string(10) | no | v2 |
| `CostAccCode` | string(10) | no | v2 |
| `ProjectCode`, `CostCenterCode` | string(20) | no | v1, and `sendpurchorder` v2 |

### Response

```json
{ "VendorId": "...", "BillId": "...", "BillNo": "...", "RefNo": "...", "BatcInfo": {} }
```

### Verified posting behaviour (live tests, 2026-10)

- **Item with a unit of measure:** if the item has a unit (e.g. `tk`), you must send `Item.UOMName` with it, otherwise 400 `"Item with code mat has unit tk in the program."`
- **Company not VAT-registered** (Ettevõtte andmed → KM kohustuslane ≠ Jah): Merit silently adds the VAT into the row cost (price 10 + 24% booked as 12.40 with tax "-"). Check the company setting before blaming the payload.
- **EU vendor (CountryCode in EU + VatRegNo) with a normal "24%" TaxId:** Merit applies the reverse charge automatically (D 2314 / C 2310). No special tax code needed. What to send in `TaxAmount` is a separate question, see the [worked example](#reverse-charge-purchase-invoice--worked-example). This is not verified for vendors outside the EU.
- **Foreign currency:** `CurrencyRate` omitted gives the ECB rate of `DocDate` (verified against the ECB API). GL batch date = `TransactionDate`.
- **Import VAT** (forwarder/customs invoice): the "toll" TaxId is ignored via the API (the base went to the row account). What works is a row with `GLAccountCode` 2313 (Impordilt tasutud km), the VAT amount as price, and tax "-". It lands on KMD line 5.1.
- **The invoice `BankAccount` is not written to the vendor card and not returned by `getpurchorder`**, but Merit's payment-order screen uses it as the payee IBAN. If you need an IBAN-change check, keep your own history.
- Duplicate vendor + `BillNo` → 400 "Duplicate invoice number."; the same `BillNo` for a different vendor is accepted.


## Reverse-charge purchase invoice — worked example

Buying €100 of consulting from a German supplier (intra-EU service, Art. 44 reverse charge). The vendor charges no VAT; you self-account for 24% Estonian VAT as both output and input VAT, so with full deduction right the net VAT is zero.

The vendor card must have the EU `CountryCode` and the `VatRegNo`; the row then carries the ordinary 24% `TaxId`.

```json
POST /api/v2/sendpurchinvoice
{
  "Vendor": { "Id": "<DE-vendor-guid>" },
  "BillNo": "DE-2026-INV-7788",
  "DocDate": "20260508",
  "DueDate": "20260522",
  "CurrencyCode": "EUR",
  "InvoiceRow": [
    {
      "Item": { "Code": "CONSULT", "Description": "Consulting (Berlin team) — May", "Type": 2 },
      "Quantity": 1,
      "Price": 100.00,
      "GLAccountCode": "4370",
      "TaxId": "<24pct-tax-guid>"
    }
  ],
  "TaxAmount": [
    { "TaxId": "<24pct-tax-guid>", "Amount": 24.00 }
  ],
  "TotalAmount": 100.00
}
```

Expected entries:

- Dr 4370 Consultations €100
- Dr 2314 Reverse-charge VAT €24
- Cr 2110 Trade payables €100
- Cr 2310 Output VAT €24

You owe the vendor €100. KMD: base on line 1, VAT on lines 4 and 5, and the base again on line 6. For intra-EU **goods** it is also on line 6.1. Services from **outside** the EU go on line 7 instead of 6. See [vat-rates.md](../../estonian-bookkeeping/references/vat-rates.md).

**Untested: does the reverse-charge `TaxAmount` raise the payable?** The manual does not say whether Merit adds the 24.00 to `TotalSum`. Before relying on this payload, post it in a trial company and read it back with `getpurchorder`:

- `TotalSum` 100.00 and both VAT entries present: the payload is right as shown.
- `TotalSum` 124.00: the vendor would be overpaid. Delete it, resend with `"Amount": 0`, and check the VAT entries again.

In a live company, compare `TotalSum` with the vendor's invoice after every reverse-charge post and before paying.

## Approval queue — `sendpurchorder`

Same payload shape as `sendpurchinvoice`, v1 and v2. The invoice lands in **Ost → Kinnitamata ostuarved** (unconfirmed purchase invoices) instead of posting. Approvers confirm it in the Merit UI or mobile app; on confirmation it posts normally. The API has no approve call.

Use cases:
- 4-eyes principle (finance must approve invoices over €X).
- AI/OCR pipelines: the machine prepares, the bookkeeper confirms against the original.

> **Note:** The endpoint is `sendpurchorder`, not `sendpurchinvoiceforapproval`. Using the wrong name will result in a 404.

### Verified behaviour (live tests, 2026-10)

| Field / behaviour | Result |
|---|---|
| `DocDate`, `DueDate`, `TransactionDate` as `YYYYMMDD` | Kept (Kuupäev, Maksetähtpäev, Kande kuupäev filled) |
| Same dates as ISO `YYYY-MM-DD` | **Silently dropped.** 200 OK, but all three dates are empty in the UI and the rate is 0 |
| `CurrencyCode` (e.g. `USD`) | Kept |
| `CurrencyRate` | **Ignored** in v1 and v2. Merit sets its own rate for the document date (sent 0.9, UI showed 1.1269000 for USD). If no valid date arrives, the rate stays 0.0000000 |
| `BankAccount` | Kept (Pangakonto) |
| Per-row `GLAccountCode` | Kept, so different accounts per row work (e.g. materials row → 1310, other row → 4050) |
| `Vendor` given as new vendor (Name/RegNo) | Vendor card is **not** created; the response `VendorId` is `00000000-0000-0000-0000-000000000000`. The UI shows the name as text, and the vendor is created or matched on approval |
| Same `BillNo` + same vendor sent twice | **Rejected**: 400 `{"Message":"Duplicate invoice number."}`, already at queue level |
| `TransactionDate` (booking/"Kande kuupäev") ≠ `DocDate` | **v2 keeps it; v1 ignores it** (booking date = DocDate). Rate is still ECB of `DocDate`. Use v2 when posting date must differ (e.g. non-EU goods booked at receipt date). The manual's v2 field list for `sendpurchorder` omits both `TransactionDate` and `CurrencyRate` |
| Existing vendor (matched by name/RegNo) | `VendorId` returned |

### Approving a queued invoice (UI) — what the approver must do

- **Every row needs a Merit item (Artikkel) before "Salvesta ostuarvena"**, otherwise you get "Artikkel on kohustuslik". The API's `Item.Code` lands only in "Algdok. artikkel" (source item); the Artikkel column starts empty, even when the code exists in Merit.
- **Choosing an Artikkel overwrites the row account with that item's purchase account** (e.g. 1310 → 4002). Design items as one per target account (Merit's own rule) and send those codes, so the mapped item and your `GLAccountCode` agree.
- After the first mapping, **later invoices from the same vendor with the same source codes are auto-mapped**, with accounts intact. Mapping is **per vendor**: a new vendor with the same codes is not auto-mapped.
- With kinnitusring on (Ettevõtte andmed → "Ettevõttes on kasutusel kinnitusring"), "Salvesta ostuarvena" stays disabled until an approver confirms: Lisa kinnitaja → Saada kinnitamisele (emails the approver) → Kinnita.
- `sendpurchinvoice` posts directly even when kinnitusring is on. Only the queue goes through approval.

**Queued invoices are invisible to the API.** `getpurchorder` with the returned `BillId` gives 400 `"Pole sellist arvet."`. `getpurchorders` does not list them, and `GetPOrders` did not either (which filters were used was not recorded; [retest below](#getporders)). `deletepurchinvoice/{BillId}` gives 404 `api-wrongguid`. Consequences:
- Keep your own log of what you sent (BillId, BillNo, vendor, amounts).
- Any check on the booked values (rate, accounts) is possible only after approval, via `getpurchorders` / `getpurchorder`.
- Test invoices must be deleted by hand in the UI.

### E-invoice variant — `sendpurchorderxml`

```
POST /api/v2/sendpurchorderxml
Content-Type: application/xml
<raw Estonian e-invoice 1.2 XML (E_Invoice root)>
```

The body is the raw XML file, signed like any other body. The response is XML (`ArrayOfSendPurchInvoiceResponse` with `BillId`, `BillNo`, `VendorId`). Verified:
- Kept: `InvoiceDate`, `DueDate`, currency, and the seller's IBAN (`AccountInfo`/`PayToAccount`). Merit sets the rate itself.
- **Rows arrive without item and without account.** The row description becomes the item text, and the VAT rate is mapped from `VATRate`. The approver has to set the account per row.
- So for machine-coded invoices (account per row), prefer the JSON `sendpurchorder`.

## Listing purchase invoices — `getpurchorders`

```json
POST /api/v2/getpurchorders
{ "PeriodStart": "20260101", "PeriodEnd": "20260331", "DateType": 1, "UnPaid": false }
```

`DateType`: 0 = DocumentDate, 1 = ChangedDate. For incremental sync, use `DateType: 1` with a ChangedDate high-water-mark. Always send a period of at most 3 months; the manual states that limit for sales invoices and is silent here.

Response fields include: `PIHId`, `BillNo`, `DocumentDate`, `VendorId`, `VendorName`, `DueDate`, `CurrencyCode`, `TaxAmount`, `TotalAmount` (net), `TotalSum` (with VAT), `PaidAmount`, `Paid`, `ReferenceNo`, `FileExists`, `InboundTime`, `Operator`, `Dimension1Code`…`Dimension7Code`, `ChangedDate`. There are no rows and no `TaxId`: read those per invoice with `getpurchorder`.

### `GetPOrders`

`POST /api/v2/GetPOrders` takes `PeriodStart`, `PeriodEnd`, `DateFilter` (0 = off, 1 = document date, 2 = created date), `StatusFilter` (0 = off) and `WithAttachments`. Its result fields (`Status0`, `InbTime`, `UserName`, `ExpVendorName`) look like the approval queue. If you need to read the queue, queue one invoice in a trial company and call this with both filters at 0.

## Get single purchase invoice with rows and attachments — `getpurchorder`

```json
POST /api/v2/getpurchorder
{ "Id": "<purch-invoice-guid>", "SkipAttachment": false }
```

Response includes header (with `BillNo`, `VendorName`, `TotalSum`, `PaidAmount`, etc.), line items (with `ArticleCode`, `Quantity`, `Price`, `TaxId`, `TaxPct`, `AmountExclVat`, `VatAmount`, `AccountCode`, `Description`), payments allocated, and attachment (base64) if `SkipAttachment: false`.

## Delete

```json
POST /api/v2/deletepurchinvoice/{invoiceId}
{}
```

The ID goes in the URL path (per the official reference page); the body is `{}`. Only posted invoices can be deleted this way. Queued (`sendpurchorder`) invoices return 404 `api-wrongguid`.

If a payment is allocated to the invoice, delete the payment first: see [payments.md](payments.md#deleting-and-correcting-a-payment).

## Source

- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/create-purchase-invoice/
- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/create-purchase-order/
- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/create-purchase-invoice-waiting-approval-of-estonian-e-invoice-standard-1-2/
- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/delete-purchase-invoice/
- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/get-list-of-purchase-invoices/
- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/get-list-of-purchase-orders/
- https://api.merit.ee/connecting-robots/reference-manual/purchase-invoices/get-purchase-invoice-details/
- Live tests against a Merit test company, 2026-10 (see "Verified behaviour")
