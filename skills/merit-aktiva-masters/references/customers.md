# Customers — full reference

## `POST /api/v2/sendcustomer`

Create a customer. **Not for updates**: sending the `Id` of an existing customer returned 500 `DbUpdateException` (verified live, 2026-05). Use `updatecustomer` for changes.

### Fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | no | Listed in the manual without explanation; leave it out |
| `Name` | string(150) | yes (create) | Unique |
| `RegNo` | string(30) | recommended | 8-digit Estonian äriregister code |
| `VatRegNo` | string(30) | optional | `EE` + 9 digits for Estonia; country prefix + national number for EU |
| `NotTDCustomer` | bool | yes (create) | `true` for physical persons / foreign companies |
| `CountryCode` | string(2) | yes (create) | ISO 3166-1 alpha-2, e.g. `EE`. Exception: Greece is `EL`; `GR` fails with `Puudub riik koodiga GR` |
| `Address` | string | no | |
| `City` | string(30) | conditional | **Required in Estonian companies when `CountryCode` is not `EE`** |
| `County` | string | no | |
| `PostalCode` | string | no | |
| `PhoneNo`, `PhoneNo2` | string | no | |
| `HomePage` | string | no | |
| `Email` | string | no | The recipient of `sendinvoicebyemail` |
| `CurrencyCode` | string(4) | no | Default `EUR` |
| `PaymentDeadLine` | int | no | Days (e.g. 14) |
| `OverDueCharge` | decimal(5,2) | no | % per year |
| `RefNoBase` | string(36) | no | Base for auto-generated payment reference numbers |
| `SalesInvLang` | enum | no | `ET`, `EN`, `RU`, `FI` (EE); `PL`, `EN`, `RU` (PL). Sets the invoice language; there is no per-invoice field. `getcustomers` returns it in mixed case (`et`, `EN`), so compare case-insensitively |
| `Contact` | string(50) | no | Primary contact name |
| `EInvPaymId` | string(20) | no | E-invoice payment identifier |
| `EInvOperator` | enum | no | See below |
| `BankAccount` | string(50) | no | IBAN |
| `ApixEInv` | string(20) | no | E-invoice address of a Finnish customer (Apix) |
| `GroupInv` | bool | no | Aggregate invoices in group billing |

### v2-only additions

| Field | Type | Notes |
|---|---|---|
| `GLNCode` | string(10) | Global Location Number for e-invoicing. A real GLN has 13 digits; whether the server accepts them is untested |
| `PartyCode` | string(20) | Network party code |
| `PayerReceiverName` | string(150) | When payer differs from receiver |
| `Dimensions` | array of `{ DimId, DimCode, DimValueId }` | `DimId` is Int. Look the ids up with `getdimensions`; see [dimensions-and-prices.md](dimensions-and-prices.md) |
| `CustGrCode` / `CustGrId` | string(20) / GUID | Customer group |
| `ShowBalance` | bool | Show running balance on invoices |
| `BankOnSalesInvoice` | GUID | Specific bank account to show on invoices |
| `Comments` | array of `{ Comment, CommDate }` | |

### `EInvOperator` enum

| Value | Meaning |
|---|---|
| 1 | Does not exist (no e-invoice) |
| 2 | E-invoices to the bank through Omniva |
| 3 | Bank, full-extent e-invoice |
| 4 | Bank, limited-extent e-invoice |

Invoice lists return an `EInvOperator` with **different** codes. See [e-invoicing.md](../../merit-aktiva-sales/references/e-invoicing.md#einvoperator--two-different-code-lists).

### Response

```json
{ "Id": "8a3b...-...", "Name": "Acme OÜ" }
```

## `POST /api/v1/getcustomers`

Filter the customer list. Filter whenever you can: the manual warns that a large unfiltered list answers with an ASP.NET stack trace. An unfiltered call has also worked live for a few thousand customers, so if you need the full list, try it and check the body.

### Filter fields

| Field | Type | Notes |
|---|---|---|
| `Id` | GUID | If present, others ignored |
| `RegNo` | string | Exact match |
| `VatRegNo` | string | Exact match |
| `Name` | string | Broad case-insensitive substring |
| `WithComments` | bool | Include `Comments[]` in each row |
| `CommentsFrom` | date | Comments from this date onward |
| `ChangedDate` | YYYYMMDD | Incremental cursor — returns customers modified on or after this date |

### Response object fields

`CustomerId`, `Name`, `RegNo`, `VatRegNo`, `Contact`, `PhoneNo`, `PhoneNo2`, `FaxNo`, `Address`, `City`, `County`, `PostalCode`, `CountryName`, `CountryCode`, `Email`, `HomePage`, `CurrencyCode`, `CustomerGroupId`, `CustomerGroupName`, `PaymentDeadLine`, `OverdueCharge`, `NotTDCustomer`, `BankName`, `BankAccount`, `SalesInvLang`, `RefNoBase`, `GLNCode`, `PartyCode`, `TelemaEdi`, `InvSendPref`, `ChangedDate`, `Comments[]`, `Dimensions[]`.

`Dimensions` array objects: `{ Id, DimId, DimValueId, DimCode }`.

## `POST /api/v1/updatecustomer`

Update an existing customer. `Id` is required; all other fields are optional and only the supplied fields are changed.

### Fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | yes | Identifies the customer to update |
| `Name` | string(150) | no | |
| `CountryCode` | string(2) | no | |
| `Address` | string(100) | no | |
| `City` | string(30) | conditional | Required in Estonian companies when `CountryCode` is not `EE` |
| `County` | string(100) | no | |
| `PostalCode` | string(15) | no | |
| `PhoneNo` | string(50) | no | |
| `PhoneNo2` | string(50) | no | |
| `Email` | string(80) | no | |
| `RegNo` | string(30) | no | |
| `VatRegNo` | string(30) | no | |
| `SalesInvLang` | string(2) | no | |
| `RefNoBase` | string(36) | no | |
| `EInvPaymId` | string(20) | no | |
| `EInvOperator` | int | no | Enum above |
| `BankAccount` | string(50) | no | |
| `CustGrCode` | string(20) | no | |
| `CustGrId` | GUID | no | |
| `Contact` | string(50) | no | |
| `ApixEInv` | string(20) | no | |
| `GroupInv` | bool | no | |
| `PaymentDeadLine` | int | no | |
| `OverDueCharge` | decimal(5,2) | no | |
| `NotTDCustomer` | bool | no | |
| `PayerReceiverName` | string(150) | no | |
| `CurrencyCode` | string(4) | no | |
| `HomePage` | string(80) | no | |
| `GLNCode` | string(10) | no | |
| `PartyCode` | string(20) | no | |
| `ShowBalance` | bool | no | |
| `BankOnSalesInvoice` | GUID | no | |
| `Dimensions` | array | no | `{ DimId, DimValueId, DimCode }` |
| `Comments` | array | no | `{ Comment, CommDate }` |

Response: not documented. Do not parse it as an object; judge by the HTTP status and the error text, and read the customer back.

## Deleting a customer

There is no API call: `deletecustomer` gives 404, and the manual has none for customers, vendors or items. Delete them in the Merit UI, after their documents.

## `POST /api/v2/sendcustomergroup`

Create or update a customer group.

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | no | If present, updates existing |
| `Name` | string(64) | yes | |
| `Code` | string(20) | yes | |

Response: `{ Id, Name, Code }`.

## `POST /api/v2/getcustomergroups`

Returns all customer groups. Body: `{}`. Response: array of `{ Id, Name, Code }` (all string/GUID fields).

## Incremental sync pattern

```
high_water = read_last_sync_date()                # YYYYMMDD or null
filter     = { "ChangedDate": high_water }
results    = POST /api/v1/getcustomers (filter)
upsert_local(results)
if results: write_last_sync_date(max(r.ChangedDate for r in results) - 1 day)
```

Subtracting 1 day on write protects against clock skew between Merit and your system.

## Rich example

`POST /api/v2/sendcustomer`

```json
{
  "Name": "Acme Logistics OÜ",
  "RegNo": "11223344",
  "VatRegNo": "EE100200300",
  "NotTDCustomer": false,
  "CountryCode": "EE",
  "Address": "Pärnu mnt 100",
  "City": "Tallinn",
  "County": "Harju maakond",
  "PostalCode": "10115",
  "PhoneNo": "+372 5555 1234",
  "Email": "billing@acme-logistics.ee",
  "HomePage": "https://acme-logistics.ee",
  "CurrencyCode": "EUR",
  "PaymentDeadLine": 14,
  "OverDueCharge": 12.0,
  "SalesInvLang": "ET",
  "Contact": "Mari Maasikas",
  "EInvOperator": 1,
  "Dimensions": [
    { "DimId": 1, "DimCode": "NORTH", "DimValueId": "<region-value-guid>" }
  ],
  "Comments": [
    { "Comment": "Annual rebate 5% on >€50k turnover", "CommDate": "20260101" }
  ]
}
```

## Resolving a customer before posting (verified live, 2026-11)

1. `getcustomers` by `RegNo`; if empty, by `VatRegNo`.
2. More than one match → stop. Posting to any one of them books on an arbitrary duplicate; get them merged in Merit first.
3. Exactly one → use its `CustomerId`.
4. None → `sendcustomer`. If it fails with `custexists` (`api-custexists`), a same-`Name` customer exists without registry/VAT numbers: look it up by `Name`, accept only a single exact (trimmed) match, otherwise fail and ask a human.

Never fall back to fuzzy name matching or "take the first row".

## Source

- https://api.merit.ee/connecting-robots/reference-manual/customers/create-customer/
- https://api.merit.ee/connecting-robots/reference-manual/customers/get-customer-list/
- https://api.merit.ee/connecting-robots/reference-manual/customers/update-customer/
