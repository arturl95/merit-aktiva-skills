---
name: merit-aktiva-masters
description: Look up and create Merit Aktiva master data — customers, vendors, items, tax codes, chart of accounts, dimensions (projects, cost centres), departments, units of measure, price lists and discounts. Use to resolve names to GUIDs before posting transactions, to pick the right TaxId for a company, to find DimId and DimValueId, to check a customer's valid price, or to onboard new master data.
metadata:
  last-verified: "2026-12-31"
---

# merit-aktiva-masters

Resolve human-readable names to the GUIDs every transactional Merit endpoint needs, and onboard new master data when something doesn't exist yet.

## When to use

- Before any `sendinvoice`, `sendpurchinvoice`, `sendpayment`, `sendglbatch` call — to resolve customer/vendor/item/account/tax/dimension identifiers.
- When the user asks to "add a new customer", "create a service item", "list our suppliers", etc.
- When a document needs a project, cost centre or department, or a customer-specific price.
- At the start of a session, to populate the per-session caches described below.

## Cache-once-per-session rule

Two lists hold per-company configuration. Fetch each once at the start of a session and cache the result:

- **Taxes** — `GET /api/v2/taxes` (older form: `POST /api/v1/gettaxes` with `{}`). Returns `{ Id (GUID), Code, Name, NameEN, NameRU, TaxPct, NonActive, CountryId, CountryCode }`. **TaxId GUIDs are unique per company; never hard-code them across tenants.** `Code` and `TaxPct` are not unique: several active rows can share both. Select by `Name` + `TaxPct` + `NonActive: false` + `CountryId: 0`, store the chosen `Id` for the company, and **stop and ask when none or several rows fit**.
- **Accounts** — `GET /api/v2/accounts` (older form: `POST /api/v1/getaccounts` with `{ "UsageFilter": 0 }`). Returns the chart of accounts.

Why the v2 forms, and how a GET is signed: see the version table in [merit-aktiva-core](../merit-aktiva-core/SKILL.md#base-urls-and-versions). The selection rules and field traps are in [taxes-and-accounts.md](references/taxes-and-accounts.md).

These responses are stable across a session. Invalidate the cache only when a tax rate is changed in the Merit UI or a new account is added.

## Flags you must know

### Customers — `NotTDCustomer`

Required boolean on `sendcustomer`:

- `false` — normal Estonian B2B customer with an äriregister code.
- `true` — physical person, foreign company, or anyone who shouldn't appear on "tax declaration customer" reports.

Defaults differ across Merit editions; always set it explicitly.

### Vendors — `VatAccountable`

Required boolean on `sendvendor`:

- `true` — VAT-registered supplier; their VAT can be claimed as input VAT.
- `false` — non-VAT-registered supplier (e.g. a small business). For non-EU suppliers see [vendors.md](references/vendors.md#when-the-vendor-is-a-non-eu-supplier).

Pair with `VatRegNo` for VAT-registered EU suppliers (format `EE123456789` for Estonia, country code prefix for others).

### Foreign counterparties — `City` and `CountryCode`

- `City` is **required** in Estonian companies when `CountryCode` is not `EE`, for `sendcustomer`, `updatecustomer`, `sendvendor` and `updatevendor`.
- Country codes are ISO 3166-1 alpha-2, except **Greece, which is `EL`**. `GR` fails with `Puudub riik koodiga GR`.

## Broad-search gotcha

Unfiltered `getcustomers` / `getvendors` calls can return an ASP.NET stack trace when the result set is too large. Pass a filter whenever you can:

- `Id` (GUID) for exact match — preferred when you have it.
- `RegNo` or `VatRegNo` for exact match by registry/VAT number.
- `Name` for broad match (case-insensitive substring).
- `ChangedDate` as a high-water-mark cursor for incremental sync.

Filter `getitems` by `Code`, `Description`, or `LocationCode` as well; it has no change-date filter.

## Minimum examples

### Create a customer

`POST /api/v2/sendcustomer`

```json
{
  "Name": "Acme OÜ",
  "RegNo": "12345678",
  "NotTDCustomer": false,
  "CountryCode": "EE",
  "VatRegNo": "EE123456789",
  "Email": "billing@acme.ee",
  "CurrencyCode": "EUR",
  "PaymentDeadLine": 14,
  "SalesInvLang": "ET",
  "EInvOperator": 1
}
```

Response: `{ "Id": "<guid>", "Name": "Acme OÜ" }`. Names must be unique.

### Create a vendor

`POST /api/v2/sendvendor`

```json
{
  "Name": "Beispiel Cloud GmbH",
  "RegNo": "HRB 12345",
  "VatAccountable": true,
  "VatRegNo": "DE123456789",
  "CountryCode": "DE",
  "City": "Berlin",
  "VendorType": 1,
  "CurrencyCode": "EUR",
  "Email": "billing@example.com",
  "BankAccount": "DE89 3704 0044 0532 0130 00",
  "SWIFT_BIC": "COBADEFFXXX"
}
```

### Create a service item

`POST /api/v2/senditems`

```json
{
  "Items": [
    {
      "Code": "CONSULT-HR",
      "Description": "Consulting (hourly)",
      "Type": 2,
      "Usage": 1,
      "UOMName": "h",
      "TaxId": "<24%-tax-guid-from-gettaxes-cache>",
      "SalesAccCode": "3000"
    }
  ]
}
```

`Type`: 1 = stock, 2 = service, 3 = item. `Usage`: 1 = sales, 2 = purchases, 3 = both.

## Guardrails

Master-data writes (`sendcustomer`, `updatecustomer`, `sendvendor`, `updatevendor`, `senditems`, `updateitem`, `sendtax`, `senddimensions`, `senddimvalues`, `senduom`, `sendprices`, `senddiscounts`) are state-changing. Show the payload to the user before posting and wait for confirmation. Most onboarding mistakes (wrong RegNo, wrong `NotTDCustomer`, wrong default account) propagate into every later transaction, so the confirmation step is especially valuable here.

There is no delete call for customers, vendors or items. A wrong record has to be removed in the Merit UI, after its documents.

## When to read each reference

- [customers.md](references/customers.md) — full `sendcustomer` and `getcustomers` schemas, EInvOperator enum, language codes, resolving a customer before posting.
- [vendors.md](references/vendors.md) — vendor specifics: `VatAccountable`, `VendorType`, bank fields.
- [items.md](references/items.md) — `Type` and `Usage` enums, multi-location stock, per-language descriptions, GL account override fields.
- [taxes-and-accounts.md](references/taxes-and-accounts.md) — building the per-session caches, choosing a tax code, the standard chart.
- [dimensions-and-prices.md](references/dimensions-and-prices.md) — dimensions and their values, departments, units of measure, price lists, discounts, `getprice`.

## Cross-references

- For the auth recipe: `merit-aktiva-core`.
- For "which VAT code is right for this transaction": `estonian-bookkeeping`.
- For sales/purchase/payment writes that consume these GUIDs: the corresponding `merit-aktiva-*` skill.
