# Vendors — full reference

Vendors mirror customers, with three key differences: the VAT flag is `VatAccountable` instead of `NotTDCustomer`, `sendvendor` has no `EInvOperator` or `SalesInvLang`, and bank details (`BankAccount`, `SWIFT_BIC`) are first-class fields.

## `POST /api/v2/sendvendor`

### Fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | no | Listed in the manual without explanation; leave it out and use `updatevendor` for changes |
| `Name` | string(150) | yes (create) | Unique |
| `RegNo` | string(30) | recommended | Estonian äriregister code for EE; national registry number elsewhere |
| `VatRegNo` | string(30) | optional | `EE` + 9 digits or country prefix + national number |
| `VatAccountable` | bool | yes (create) | `true` for VAT-registered suppliers whose input VAT can be claimed |
| `VendorType` | enum | recommended | 1 = vendor, 3 = reporting entity (used for statutory bodies) |
| `CountryCode` | string(2) | yes (create) | ISO 3166-1 alpha-2; Greece is `EL` |
| `City` | string(30) | conditional | **Required in Estonian companies when `CountryCode` is not `EE`** |
| `Address`, `County`, `PostalCode` | strings | no | |
| `PhoneNo` | string(50) | no | |
| `PhoneNo2` | string(50) | no | |
| `HomePage` | string(80) | no | |
| `Email` | string(80) | no | |
| `CurrencyCode` | string(4) | no | Default `EUR` |
| `PaymentDeadLine` | int | no | Days |
| `OverDueCharge` | decimal(5,2) | no | |
| `RefNoBase` | string(36) | no | |
| `BankAccount` | string(50) | no | The vendor's IBAN. Payment orders take the payee IBAN from the purchase invoice, not from here |
| `SWIFT_BIC` | string(30) | no | BIC code |
| `ReceiverName` | string(150) | no | When payee differs from vendor name |

### v2-only additions

| Field | Type | Notes |
|---|---|---|
| `Dimensions` | array of `{ DimId, DimCode, DimValueId }` | `DimId` is Int. See [dimensions-and-prices.md](dimensions-and-prices.md) |
| `VendGrCode` / `VendGrId` | string(20) / GUID | Vendor group |

### Response

```json
{ "Id": "guid", "Name": "Beispiel Cloud GmbH" }
```

## `POST /api/v1/getvendors`

### Filter fields

| Field | Type | Notes |
|---|---|---|
| `Id` | GUID | If present, others ignored |
| `RegNo`, `VatRegNo` | string | Exact |
| `Name` | string | Broad |
| `WithComments` | bool | Include `Comments[]` in each row |
| `CommentsFrom` | date | Comments from this date onward |
| `ChangedDate` | YYYYMMDD | Incremental cursor |

### Response

`VendorId`, `VendorType`, `Name`, `RegNo`, `VatRegNo`, `Contact`, `PhoneNo`, `PhoneNo2`, `FaxNo`, `Address`, `City`, `County`, `PostalCode`, `CountryName`, `CountryCode`, `Email`, `HomePage`, `CurrencyCode`, `VendorGroupId`, `VendorGroupName`, `PaymentDeadLine`, `OverdueCharge`, `VatAccountable`, `BankAccount`, `ReferenceNo`, `ChangedDate`, `Dimensions[]`.

Note: the API response field for bank reference is `ReferenceNo` (not `RefNoBase`). `SWIFT_BIC` and `ReceiverName` are send-only fields not returned in getvendors. `Comments[]` should come with `WithComments: true`, but the manual does not list it among the response fields.

## `POST /api/v1/updatevendor` (also available as v2)

Update an existing vendor. `Id` is required; all other fields are optional.

| Field | Type | Notes |
|---|---|---|
| `Id` | GUID | Required — identifies the vendor |
| `Name` | string(150) | |
| `CountryCode` | string(2) | |
| `Address` | string(100) | |
| `City` | string(30) | Required in Estonian companies when `CountryCode` is not `EE` |
| `PostalCode` | string(15) | |
| `PhoneNo` | string(50) | |
| `PhoneNo2` | string(50) | |
| `Email` | string | |
| `RegNo` | string(30) | |
| `VatRegNo` | string(30) | |
| `VatAccountable` | bool | |
| `SalesInvLang` | string(2) | EE, FI, PL |
| `BankAccount` | string(50) | |
| `SWIFT_BIC` | string(30) | v1 only |
| `ReferenceNo` | string(36) | |
| `VendGrCode` | string(20) | |
| `VendGrId` | GUID | |
| `PayerReceiverName` | string(150) | v2 only |
| `Dimensions` | array | v2 only; `{ DimId, DimValueId, DimCode }` |

`County` and `HomePage` can be set on create but are not in either `updatevendor` table. Merit ignores unknown fields without a warning, so change those two in the UI.

Response: not documented; judge by the HTTP status and the error text, and read the vendor back. There is no API call to delete a vendor.

## `POST /api/v2/sendvendorgroup` / `POST /api/v2/getvendorgroups`

Vendor groups mirror customer groups. `sendvendorgroup` fields: `Id` (GUID, optional), `Name` (string(64), required), `Code` (string(20), required). Response: `{ Id, Name, Code }`.
`getvendorgroups` body: `{}`. Response: array of `{ Id, Name, Code }`.

## When the vendor is an EU supplier

Set `VatAccountable: true` and supply the EU VAT number in `VatRegNo` with the country prefix (`DE`, `FR`, `FI`, etc.). With both set, a purchase invoice posted with the ordinary 24% `TaxId` gets the reverse charge automatically (verified live); see the posting notes in [purchase-invoices.md](../../merit-aktiva-purchases-payments/references/purchase-invoices.md). For the VAT treatment, see the transaction cheatsheet in [estonian-bookkeeping](../../estonian-bookkeeping/SKILL.md).

## When the vendor is a non-EU supplier

The manual gives no rule for `VatAccountable` here. Set `true` if the supplier is registered for VAT or an equivalent tax in its own country, otherwise `false`. Services from outside the EU are also under reverse charge, but the automatic booking above is verified for EU vendors only. Choose the `TaxId` by its `Name` in the company's tax list as described in [taxes-and-accounts.md](taxes-and-accounts.md#choosing-a-tax-code), and check the booked VAT afterwards.

## Rich example

`POST /api/v2/sendvendor`

```json
{
  "Name": "Beispiel Cloud GmbH",
  "RegNo": "HRB 12345",
  "VatRegNo": "DE123456789",
  "VatAccountable": true,
  "VendorType": 1,
  "CountryCode": "DE",
  "Address": "Musterstr. 1",
  "City": "Berlin",
  "PostalCode": "10115",
  "Email": "billing@example.com",
  "HomePage": "https://example.com",
  "CurrencyCode": "EUR",
  "PaymentDeadLine": 14,
  "BankAccount": "DE89 3704 0044 0532 0130 00",
  "SWIFT_BIC": "COBADEFFXXX",
  "Dimensions": [
    { "DimId": 2, "DimCode": "IT", "DimValueId": "<cost-centre-value-guid>" }
  ]
}
```

## Source

- https://api.merit.ee/connecting-robots/reference-manual/vendors/create-vendor/
- https://api.merit.ee/connecting-robots/reference-manual/vendors/update-vendor/
- https://api.merit.ee/connecting-robots/reference-manual/vendors/get-vendor-list/
