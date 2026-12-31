# Payments — full reference

Each section says how well it is known: **verified live** (tested in a live or test company, with the month), **documented** (per the reference manual) or **untested**.

## Pick the endpoint

| Money movement | Endpoint |
|---|---|
| Customer pays a sales invoice | `POST /api/v2/sendpayment` |
| You pay a purchase invoice | `POST /api/v2/sendPaymentV` |
| Customer pays a sales offer or prepayment invoice | `POST /api/v2/sendPaymentO` |
| Customer or vendor prepayment, no invoice yet | `POST /api/v2/Banks/{bankId}/PrePayments/ForCustomer/{customerId}` or `.../ForVendor/{vendorId}` |
| Bank fee, interest, tax payment: straight to a GL account | `POST /api/v2/Banks/{bankId}/ExpensePayments` or `.../IncomePayments` |
| Offset a prepayment or credit note against an invoice (no money moves) | `POST /api/v2/sendsettlement` |
| Undo a payment | `POST /api/v2/deletepayment/{paymentId}` |

If the same bank line is also imported from a statement, do not post it here as well: see [bank-statement-import.md](bank-statement-import.md#one-bank-line-one-booking).

None of these calls has an idempotency key. After a timeout or a 5xx, look the payment up (`getpayments`, or `PaidAmount` on the invoice) before sending it again.

`{bankId}` is the `BankId` from `GET /api/v2/banks`, which returns `Name`, `IBANCode`, `Description`, `BankId`, `CurrencyCode` and `AccountCode` (the bank's GL account).

## `sendpayment` — customer pays your sales invoice

```json
POST /api/v2/sendpayment
{
  "CustomerName": "Acme OÜ",
  "InvoiceNo": "2026-0042",
  "PaymentDate": "20260512",
  "Amount": 992.00,
  "IBAN": "EE382200221020145685",
  "CurrencyCode": "EUR",
  "RefNo": "202600428"
}
```

| Field | Type | Notes |
|---|---|---|
| `CustomerName` | string(150) | Exactly as in Merit. An invoice for that customer must exist |
| `InvoiceNo` | string(35) | Existing sales-invoice number |
| `PaymentDate` | date | See [Dates](#dates) |
| `Amount` | decimal(18,2) | See [Partial payments](#partial-payments) |
| `IBAN` | string(50) | **Always send it.** Must match a payment method in Merit. Without an IBAN the payment is booked to the **cash register** (documented). Whether `BankId` alone prevents that is not documented |
| `BankId` | GUID | |
| `RefNo` | string(36) | |
| `CurrencyCode` | string(4) | v2 only. Required if not the local currency |
| `CurrencyRate` | decimal(18,7) | v2 only. Central-bank rate for the date if omitted |

## `sendPaymentV` — you pay a purchase invoice

```json
POST /api/v2/sendPaymentV
{
  "VendorName": "Beispiel Cloud GmbH",
  "BillNo": "VEN-INV-2026-A4321",
  "PaymentDate": "202605121200",
  "Amount": 420.50,
  "IBAN": "EE382200221020145685",
  "CurrencyCode": "EUR"
}
```

Fields: `BankId`, `IBAN`, `VendorName` (string 150), `PaymentDate`, `BillNo` (string 35, the vendor's invoice number as recorded in Merit), `RefNo` (string 36), `Amount`, `CurrencyCode`, `CurrencyRate`. The manual marks only `CurrencyCode` as required, and only for a foreign currency. In practice send `VendorName`, `BillNo`, `PaymentDate`, `Amount` and your own bank's `IBAN` every time.

The name is `sendPaymentV`; `sendpurchasepayment` does not exist.

Verified live (2026-10):

- A call without `BillNo` returns 400 `"Puudub selliste parameetritega tasumata ostuarve."` It cannot create a prepayment.
- Paying a USD invoice from an EUR bank with `CurrencyCode: "USD"` and no rate uses the latest ECB rate. The FX difference goes to Merit's default accounts, 4950 (loss) / 3520 (gain) in the standard chart. Change them in Seadistused → Vaikimisi kontod. Send an explicit `CurrencyRate` when you need the bank's actual rate.

## `sendPaymentO` — payment of a sales offer

Per the reference manual, untested. Exists on v1 and v2. Fields are those of `sendpayment` with `OfferNo` (string 35) in place of `InvoiceNo`. For offers themselves, see [offers-and-recurring.md](../../merit-aktiva-sales/references/offers-and-recurring.md).

```json
POST /api/v2/sendPaymentO
{
  "CustomerName": "Acme OÜ",
  "OfferNo": "PP-2026-007",
  "PaymentDate": "202605121200",
  "Amount": 248.00,
  "IBAN": "EE382200221020145685",
  "CurrencyCode": "EUR"
}
```

## Dates

The manual gives `YYYYmmddHHii` for `PaymentDate` on `sendPaymentV` and `sendPaymentO`, and only "Date" on `sendpayment`. The samples follow that: `YYYYMMDDHHmm` for those two, `YYYYMMDD` for `sendpayment`. Neither form is separately verified live. After the first payment in a company, read `DocumentDate` back with `getpayments`.

The `Banks/{bankId}/...` endpoints take ISO `yyyy-MM-dd` instead.

## Partial payments

- **Sales invoices:** the endpoint page says a payment "can be sent in several parts", while Merit's FAQ says the sum must equal the invoice. A partial receipt has been seen live (2026-11): the invoice stayed `Paid: false` with `PaidAmount` equal to the part. Sending a part through `sendpayment` is untested.
- **Purchase invoices:** the `sendPaymentV` page says nothing about parts. Untested.
- **At entry:** the inline `Payment` object of `sendpurchinvoice` accepts less than the total (documented).

So send the real amount received, then read the invoice back (`getinvoice` / `getpurchorder`) and check that `PaidAmount` rose by exactly that amount. If Merit refuses the part, record it as a prepayment and settle it, as below.

Never send more than `TotalSum - PaidAmount`. Book an overpayment's excess as a prepayment.

## Prepayments

```json
POST /api/v2/Banks/{bankId}/PrePayments/ForVendor/{vendorId}
{ "Description": "Advance", "DocumentNumber": "PF-2", "CurrencyCode": "EUR", "DocumentDate": "2026-10-06", "Amount": 62 }
```

Result: `BatchInfo`, `BatchId`.

- **Vendor, verified live (2026-10):** books D 1350 (Ettemaksed tarnijatele) / C bank. Merit does **not** offset it when the invoice arrives. Offset it with `sendsettlement`.
- **Customer:** same body at `.../PrePayments/ForCustomer/{customerId}`. Per the reference manual, untested.

Give every prepayment a unique `DocumentNumber`: the settlement refers to it.

## Settlements — `sendsettlement`

```json
POST /api/v2/sendsettlement
{
  "DocDate": "20261007",
  "CurrencyCode": "EUR",
  "CustLines": [],
  "VendLines": [
    { "CustVendName": "Vendor OÜ", "CustVendRegNo": "123", "DocNo": "INV-1", "Amount": 62 },
    { "CustVendName": "Vendor OÜ", "CustVendRegNo": "123", "DocNo": "PF-2", "Amount": -62 }
  ]
}
```

- Line fields: `CustVendName`, `CustVendId`, `CustVendRegNo`, `DocNo`, `Amount`. Result: `DocumentId`, `DocumentNo`.
- Signs: sales and purchase invoices **+**, credit invoices and prepayments **−**. The lines must total zero.
- **Always send both arrays**, empty if unused. Omitting `"CustLines": []` returns 500 `NullReferenceException` (verified live, 2026-10).
- Verified live (2026-10) for the vendor case above: D 2110 / C 1350, invoice `Paid: true`.
- Customer lines work the same way per the manual (untested). A sales credit note stays open until it is offset against its invoice, so settle the pair: invoice `+`, credit note `−`, both in `CustLines`.
- Netting a customer balance against a vendor balance: the manual's example has `+6` on both sides, which contradicts its zero-total rule. Try it in a trial company and check both balances first.

## Bank postings without an invoice — `ExpensePayments`, `IncomePayments`

Per the reference manual, untested. Use them for bank fees, interest and tax payments, so that the bank movement and the GL entry are one document.

```json
POST /api/v2/Banks/{bankId}/ExpensePayments
{
  "DocumentDate": "2026-05-11",
  "CurrencyCode": "EUR",
  "DocumentNumber": "FEE-2026-05-11",
  "Description": "Bank fee",
  "Lines": [
    {
      "AccountCode": "4340",
      "Quantity": 1,
      "Price": 2.40,
      "Amount": 2.40,
      "Description": "Monthly account fee",
      "TaxId": "<no-vat-tax-guid>"
    }
  ]
}
```

- `IncomePayments` takes the same body, e.g. bank interest to 6050.
- Header: `DocumentDate`, `CurrencyCode`, `CurrencyRate`, `DocumentNumber`, `Description`, `Lines`.
- Line: `AccountCode`, `Quantity`, `Price`, `Amount`, `Description`, `DeclarationDate`, `TaxId`, `Dimensions` (`[{ "Dimension": int, "ValueCode": ... }]`, not the `DimId` form used elsewhere; the manual types `ValueCode` as a string for expenses and a GUID for income). `DepartmentCode` is listed for expenses only.
- Whether `Amount` is net or gross on a line with VAT is not documented. Until tested, use these calls for lines without VAT and enter anything with VAT as a purchase invoice.
- Result: `BatchInfo`, `BatchId`.

List them with `GET` on the same path and `docDateFrom`/`docDateTo` or `createdFrom`/`createdTo` (ISO dates, max 3 months). Rows carry `Id`, `DocumentDate`, `DocumentNumber`, `Direction`, `CounterPartName`, `Amount`, `CurrencyCode`, `Lines`. Check this list for your `DocumentNumber` before posting, and read the entry back after the first one.

## Listing payments

```json
POST /api/v2/getpayments
{
  "PeriodStart": "20260501",
  "PeriodEnd": "20260512",
  "BankId": "<bank-guid>",
  "DateType": 0
}
```

> Period length max 3 months. `DateType`: 0 = DocumentDate, 1 = ChangedDate. An optional int `PaymentType` is listed in the manual without its values.

The reference manual lists the response as `PIHId` + `PaymAPIDetails`. **The live v2 API does not send those keys** (verified on a real customer receipt, 2026-11). What comes back is a **top-level JSON array** of payments, `[]` when there are none:

```json
[
  {
    "PHId": "<payment-guid>",
    "BankName": "<bank>",
    "CounterPartType": 2,
    "CounterPartName": "...",
    "CurrencyCode": "EUR",
    "CurrencyRate": 1.0,
    "DocumentDate": "2026-11-20T00:00:00",
    "DocumentNo": "1",
    "Direction": 1,
    "Amount": 100.0,
    "Details": [
      {
        "PaymId": "<payment-guid>",
        "DocId": "<sales-invoice-guid>",
        "DocNo": "<invoice-no>",
        "DocAmount": 500.0,
        "PaidAmount": 100.0,
        "CurrencyCode": "EUR",
        "CurrencyRate": 1.0
      }
    ],
    "ChangedDate": "2026-11-20T16:42:06.383"
  }
]
```

- `PHId` is the payment id. That it is the id `deletepayment` expects is implied, not stated, by the manual: check date, amount and invoice before deleting. `Details` are the allocations to documents; `DocId` is the `SIHId` of the sales invoice.
- `Direction`: 1 customers, 2 vendors, 3 other income, 4 other expenses. `CounterPartType`: 2 customer, 3 vendor.
- The sample is a partial receipt: `DocAmount` is the document's gross total, `PaidAmount` the part paid.
- An unallocated bank line has `Details: []` and the undocumented `CounterPartType: 1`; an outgoing one has a negative `Amount` with `Direction: 4`.
- `DocId` can be the zero GUID (`00000000-0000-0000-0000-000000000000`) for an unallocated line; treat that as "no document".

Parse this strictly and fail loudly on any other shape. Reading `resp.PaymAPIDetails ?? []` on this response yields `undefined` → "0 payments" with no error, so a payment poller reports success forever.

A payment deleted (or re-allocated) in Merit simply stops appearing in later `getpayments` windows; there is no tombstone. Three traps when mirroring payments:

- **Deleting a payment does not move the sales invoice's `ChangedDate`**, so `getinvoices` filtered by changed date never surfaces the now-less-paid invoice. Read the invoice itself with `getinvoice` and compare its `PaidAmount` / `Payments` with what you stored.
- **Do not join `getinvoice` and `getpayments` by id.** `Payments[].PaymentId` and `PHId` / `Details[].PaymId` differed in captures of the same receipt, and it is not established whether they are the same identifier. Compare date, amount and `PaidAmount`.
- **Absence alone is not proof.** Remove a mirrored payment only when it is dated inside the window you fetched, its allocation is gone from `getpayments`, no payment with its date and amount is left in the invoice's `Payments`, and the removed rows account for the drop in `PaidAmount` to the cent. Otherwise fail loudly and let a human look.

## `getpaymenttypes`

```json
POST /api/v2/getpaymenttypes
{ "Type": 1 }
```

`Type`: 1 = purchases, 2 = expense reports, 3 = sales.

Response fields: `Id` (GUID), `Name`, `CurrencyCode`, `SourceType` (1 = cash/bank; 2 = reporting entities; 3 = GL account), `BankType`. Cache like taxes and accounts.

## Deleting and correcting a payment

```json
POST /api/v2/deletepayment/{paymentId}
{}
```

- v2 takes the id **in the URL**, with body `{}` (documented). Without the path segment you get a bare 404. The older `POST /api/v1/deletepayment` with `{"Id": "<payment-guid>"}` worked live in Nov 2026.
- Verified live (2026-11, v1): a payment entered by hand and allocated to an invoice was deleted, and the invoice's `PaidAmount` went back to 0.
- Untested: payments confirmed from a bank statement, and payments in a locked period. If Merit refuses, correct it in the web interface.
- The manual's payments overview page lists "delete payment" under both "You can" and "You can not"; the endpoint page above is the newer one.

**To correct a wrong payment, delete it and post the right one.** There is no payment "in the opposite direction": `sendpayment` accepts only a sales `InvoiceNo` and `sendPaymentV` only a vendor's `BillNo`, and neither has a direction field.

Deleting is a write. Show the payment (date, counterparty, amount, invoice), get an explicit "yes", then read the invoice back.

## Payment orders (UI only, there's no API)

Verified live (2026-10):

- Maksed → bank → Maksekorraldused → Uus maksekorraldus lists unpaid invoices in the bank's currency, groups them by vendor and creates orders. There is no approval step; signing happens in the bank.
- **The payee IBAN is taken from the purchase invoice**, not the vendor card.
- Foreign-currency (USD) invoices did not appear, neither on the EUR account nor on a USD bank account with the same IBAN. Expect to pay those directly in the internet bank.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/payments/ (and its sub-pages: create-payment, payment-of-purchase-invoice, create-payment-of-sales-offer, send-prepayments, send-settlement, send-expensepayments, send-incomepayments, list-of-expensepayments, list-of-incomepayments, list-of-payments, list-of-payment-types, delete-payment)
- https://api.merit.ee/connecting-robots/reference-manual/banks-list/
- https://api.merit.ee/faq/ (exact-sum statement)
