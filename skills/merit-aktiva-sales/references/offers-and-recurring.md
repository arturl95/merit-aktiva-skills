# Offers, orders, recurring invoices and other invoice inputs

Everything in this file is **per the reference manual, untested**. Try each write in a trial company first and read the result back. The write rules of the skill apply: show the payload, get a confirmation, never blindly resend.

## Offers and orders

Quotes, sales orders and prepayment invoices are one document type with different `DocType` values.

| `DocType` | Meaning | | `DocStatus` | Meaning |
|---|---|---|---|---|
| 1 | Quote | | 1 | Created (unsent) |
| 2 | Sales order | | 2 | Sent |
| 3 | Prepayment invoice | | 3 | Approved |
| | | | 4 | Rejected |
| | | | 5 | Comment received |
| | | | 6 | Invoice created |
| | | | 7 | Cancelled |

| Call | Purpose |
|---|---|
| `POST /api/v2/sendoffer` | Create |
| `POST /api/v2/getoffers` | List |
| `POST /api/v2/getoffer` | Details, `{ "Id": "<offer-guid>" }` |
| `POST /api/v2/updateoffer` | Change a few header fields |
| `POST /api/v2/setofferstatus` | Change status |
| `POST /api/v2/offer2inv` | Create a sales invoice from the offer |
| `POST /api/v2/sendPaymentO` | Record a payment of an offer — see [payments.md](../../merit-aktiva-purchases-payments/references/payments.md) |

### `sendoffer`

```json
{
  "Customer": { "Id": "<customer-guid>" },
  "DocDate": "20260602",
  "ExpireDate": "20260616",
  "DeliveryDate": "20260620",
  "DocType": 1,
  "DocStatus": 1,
  "OfferNo": "P-2026-001",
  "CurrencyCode": "EUR",
  "OfferRow": [
    {
      "Item": { "Code": "CONSULT-HR", "Description": "Consulting", "Type": 2 },
      "Quantity": 10,
      "Price": 100.00,
      "TaxId": "<24pct-tax-guid>"
    }
  ],
  "TaxAmount": [{ "TaxId": "<24pct-tax-guid>", "Amount": 240.00 }],
  "TotalAmount": 1000.00
}
```

Rows, items, taxes, dimensions, payment and payer work as in [sendinvoice-schema.md](sendinvoice-schema.md). What differs from `sendinvoice`:

| Field | Type | Notes |
|---|---|---|
| `OfferNo` | string(35) | Required; replaces `InvoiceNo` |
| `OfferRow` | array | Replaces `InvoiceRow`. `Item` also takes `EANCode` (string(20)) |
| `DocType`, `DocStatus` | int | Tables above |
| `ExpireDate` | date | For `DocType` 2 and 3 this is the due date |
| `DeliveryDate` | date | |
| `ContactInfo` | string(4K) | |
| `ReserveItems` | bool | Reserve stock |
| `PrepaymPct` | decimal(18,2) | Prepayment percentage |

`TaxAmount` is required. There is no `CurrencyRate`, `TransactionDate`, `PDF` or `ContractNo` field.

The manual lists the response as `CustomerId`, `InvoiceId`, `InvoiceNo`, `RefNo`, `NewCustomer`, `EInvReceiver`. `InvoiceId` is presumably the id of the offer; confirm it with `getoffer` before using it.

### `getoffers`

```json
{ "PeriodStart": "20260401", "PeriodEnd": "20260601", "DateType": 0, "UnPaid": false }
```

`DateType`: 0 = document date, 1 = changed date. Maximum 3 months. Rows look like the `getinvoices` rows in [SKILL.md](../SKILL.md#list-row): the id is `SIHId`, `TotalAmount` is net and `TotalSum` gross. They add `OfferNo`, `DocType`, `DocStatus` and `DeliveryDate`.

### `getoffer`

Returns a flat object: `OfferId`, `CustomerId`, `CustomerName`, `PayerId`, `PayerName`, `DocDate`, `ExpireDate`, `DeliveryDate`, `OfferNo`, `DocType`, `DocStatus`, `ContactInfo`, `RefNo`, `CurrencyCode`, `CurrencyRate`, `DepartmentCode`, `Dimensions`, `OfferRow`, `TotalAmount`, `RoundingAmount`, `TaxAmount`, `HComment`, `FComment`, `ReserveItems`, `PrepaymPct`.

Row fields: `SILId`, `ArticleCode`, `Description`, `Quantity`, `Price`, `AmountExclVat`, `AmountInclVat`, `VatAmount`, `TaxId`, `LocationCode`, `DepartmentCode`, `GLAccountCode`, `Dimensions`.

### `updateoffer`

Documented fields: `OfferNo`, `DeriveryDate`, `HComment`, `FComment`. Two traps:

- The date field is printed as `DeriveryDate`, probably a typo. Merit ignores unknown fields, so read the offer back to see whether it changed.
- There is no `Id`; the offer is apparently found by `OfferNo`. Rows and amounts cannot be changed.

### `setofferstatus`

```json
{ "Id": "<offer-guid>", "NewStatus": 5, "Comment": "Customer asks for a later delivery date" }
```

`NewStatus`: 1, 2, 3, 4, 5 or 7. `Comment` is required when it is 5. Status 6 is not accepted here; it is presumably set by `offer2inv`.

### `offer2inv`

```json
{ "Id": "<offer-guid>" }
```

Creates a real sales invoice. Response: `CustomerId`, `InvoiceId`, `InvoiceNo`, `RefNo`, `NewCustomer`, `EInvReceiver`. There is no field for the invoice number or date, so tell the user that Merit assigns them, and read the invoice back with `getinvoice`. After a timeout, look for an invoice with this `OfferId` in `getinvoices` before calling again.

## Recurring invoices

A recurring invoice (*perioodiline arve*) is a contract from which Merit makes invoices on a cycle.

| Call | Purpose |
|---|---|
| `POST /api/v2/sendperinvoice` | Create |
| `POST /api/v2/getperinvoices` | List |
| `POST /api/v2/getperinvoice` | Details, `{ "Id": "<guid>" }` |
| `POST /api/v2/getpershaddress` | Contracts that have not ended, with addresses, `{}` |
| `POST /api/v1/sendindvalues` | Enter meter readings or quantities (documented on v1 only) |

No update or delete call is documented; change contracts in the Merit UI.

### `sendperinvoice`

`Customer`, `InvoiceRow`, `TaxAmount`, `Payer`, `Dimensions`, `TotalAmount`, `RoundingAmount`, `HComment` and `FComment` work as in `sendinvoice`. Contract fields:

| Field | Type | Notes |
|---|---|---|
| `InvoiceNo` | string(35) | Contract number |
| `Code` | string | No description in the manual |
| `StartDate`, `EndDate`, `NextDate` | date | `NextDate` = date of the next invoice |
| `Cycle` | int | 1 month, 2 quarter, 3 year, 4 week |
| `Period` | int | 2 current period, 3 next period, 4 for the next period, 5 for the previous period, 6 current period, less number of cycles |
| `PerLen` | int | No description; presumably the number of cycles per invoice |
| `PaymentDay`, `PaymentMonth` | int | Due-date rule |
| `CurrencyCode`, `CurrencyId`, `CurrencyRate` | string(4), int, decimal(18,7) | |
| `ReferenceNo` | string | |
| `PriceInclVat` | bool | |
| `RoundingPrec` | int | |
| `TotalSum` | decimal(18,2) | Gross |
| `DepartmentCode` | string(20) | |

The manual marks no contract field as required and shows no response. The safest way to learn the values is to create one contract in the UI and read it with `getperinvoice`.

### `getperinvoices`

```json
{ "PeriodStart": "20260601", "PeriodEnd": "20260831", "DateType": 0 }
```

`DateType`: 0 = date of the next invoice, 1 = changed date. Range up to 180 days. Row fields: `SIHId`, `InvoiceNo`, `StartDate`, `EndDate`, `NextDate`, `CustomerId`, `CustomerName`, `CurrencyCode`, `CurrencyRate`, `Cycle`, `Period`, `PerLen`, `ContrEnded`, `VATLiability`, `TaxAmount`, `RoundingAmount`, `TotalAmount`, `TotalSum`, `Dimension1Code` … `Dimension7Code`, `ChangedDate`.

`getperinvoice` returns the `sendperinvoice` fields with `Lines`. Each line adds `SILID`, `ItemCode`, `StartIndVal`, `EndIndVal` and `UnitofMeasure`. Invoices made from a contract carry its id in `PerSHId` and its number in `PerSHNo` in the `getinvoices` list.

### `sendindvalues` — meter readings

```json
{
  "ArtCode": "WATER",
  "IndValue": [
    { "CustomerId": "<customer-guid>", "EndValue": 1250.5 },
    { "Address": "Pärnu mnt 100-5", "Quantity": 12 }
  ]
}
```

- `ArtCode` (string(100)): the item to add values to.
- `CustomerId` or `Address`: the address is used when no customer id is given. Take the exact address from `getpershaddress`.
- `EndValue` is the new meter reading. `Quantity` sets the quantity directly, and `EndValue` is then ignored.

Success is a sentence, not an object: `Näidud kanti üle x lepingu x reale ja kogused ning summad arvutati uuesti.` It gives the number of contracts and rows changed. Compare both with what you sent: fewer means some readings found no contract.

## `sendinvoicexml` — sales invoice from e-invoice XML

`POST /api/v2/sendinvoicexml` creates a sales invoice from an XML file in the Estonian e-invoice standard, version 1.2. The body is the XML itself. Every row must have an `EAN` or `SellerProductID`.

Response: `CustomerId`, `InvoiceId`, `InvoiceNo`, `RefNo`, `ErrMsg`, `EInvReceiver`. Check `ErrMsg` as well as the status, and treat a missing `InvoiceId` as a failure. The content type to send is not documented. Sign the exact XML string you post.

This creates an invoice in Merit. To send one to a customer, use `sendinvoiceaseinv` ([e-invoicing.md](e-invoicing.md)).

## `sendinvoice2` — several payments on one invoice

`POST /api/v1/sendinvoice2` takes the `sendinvoice` payload with a `Payments` array instead of the single `Payment` object, for example part cash and part card:

```json
{
  "Payments": [
    { "PaymentMethod": "Cash", "PaidAmount": 100.00, "PaymDate": "202606021430" },
    { "PaymentMethod": "Card", "PaidAmount": 148.00, "PaymDate": "202606021430" }
  ]
}
```

(Add this to a complete payload. Each `PaymentMethod` must exist in the company.)

It is documented on v1 only, and v1 is planned to be discontinued. It has no `CurrencyRate`, `PDF`, `Payer` or `AccountingDoc` field, and `Item.Description` is limited to 100 characters.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/sales-offers/
- https://api.merit.ee/connecting-robots/reference-manual/recurring-invoices/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/create-sales-invoice-of-estonian-e-invoice-standard-1-2/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/create-sales-invoice-with-multiple-payments/
