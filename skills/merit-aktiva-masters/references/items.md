# Items — full reference

Items represent both physical stock and services in Merit Aktiva. The `Type` and `Usage` enums determine how the item behaves on invoices, in inventory, and in VAT declarations.

## `POST /api/v2/senditems` (batch)

The endpoint name is plural — it accepts a batch in `{ "Items": [ ... ] }`.

### Item object fields

| Field | Type | Req (create) | Notes |
|---|---|---|---|
| `Code` | string(20) | yes | Unique per company. **Different VAT rates require different codes, and goods and services must not share one**, or the VAT declaration is wrong. Merit does not enforce this. |
| `Description` | string(100) | yes | Primary description. Truncated if too long. |
| `Type` | enum | yes | 1 = stock, 2 = service, 3 = item (non-stock physical) |
| `Usage` | enum | yes | 1 = sales, 2 = purchases, 3 = both |
| `UOMName` | string(64) | yes for stock | Unit of measure (`tk`, `h`, `kg`, …). Must exist or be added via `senduom`; see [dimensions-and-prices.md](dimensions-and-prices.md#units-of-measure). |
| `EANCode` | string | no | Barcode |
| `DefLocationCode` | string(20) | required if multi-stock company | Default warehouse |
| `DescriptionEN`, `DescriptionRU`, `DescriptionFI` | string(100) | no | Translations |
| `TaxId` | GUID | recommended | Default VAT code from the tax cache |
| `ItemGrCode` | string | no | Item group code; must exist in the database |
| `GTUCode` | enum | no | PL-only sales tag (1–13) |
| `SalesAccCode` | string(10) | no | GL account override for sales (default from chart of accounts) |
| `PurchaseAccCode` | string(10) | no | GL account override for purchases |
| `InventoryAccCode` | string(10) | no | Stock asset account |
| `CostAccCode` | string(10) | no | Cost-of-goods-sold account |

### Response

```json
[
  { "ItemId": "guid", "Code": "CONSULT-HR" },
  { "ItemId": "guid", "Code": "WIDGET-A" }
]
```

## `POST /api/v1/updateitem`

Update an existing item. `Id` is required; all other fields are optional.

**Important:** field names differ from `senditems` — the update endpoint uses the same names as the `getitems` response.

| Field | Type | Notes |
|---|---|---|
| `Id` | GUID | Required |
| `Code` | string(20) | |
| `Description` | string(100) | |
| `SalesPrice` | decimal(18,2) | |
| `ItemGrCode` | string | Must exist in the database |
| `DiscountPct` | decimal(18,2) | |
| `EANCode` | string(13) | |
| `NameEN` | string(100) | English name (note: `DescriptionEN` in senditems) |
| `LastPurchasePrice` | decimal(18,2) | |
| `SalesAccountCode` | string(10) | Note: `SalesAccCode` in senditems |
| `InventoryAccountCode` | string(10) | Note: `InventoryAccCode` in senditems |
| `ItemCostAccountCode` | string(10) | Note: `CostAccCode` in senditems |
| `TaxId` | GUID | |
| `GTUCode` | int | Poland only, values 1–13 |

Response: not documented; judge by the HTTP status and the error text, and read the item back.

## `POST /api/v1/getitems`

Filter fields:

| Field | Type | Notes |
|---|---|---|
| `Id` | GUID | Exclusive |
| `Code` | string | Broad case-insensitive substring |
| `Description` | string | Broad |
| `LocationCode` | string | When set, returns current on-hand qty for that location |
| `Usage` | int | 1/2/3 |
| `Type` | int | 1/2/3 |

Response object fields: `ItemId`, `Code`, `Name`, `NameEN`, `NameFI`, `NameRU`, `UnitofMeasureName`, `Type0` (numeric), `Type` (text), `SalesPrice`, `InventoryQty`, `ReservedQty`, `VatTaxName`, `Usage0`, `Usage`, `SalesAccountCode`, `PurchaseAccountCode`, `InventoryAccountCode`, `ItemCostAccountCode`, `DiscountPct`, `LastPurchasePrice`, `ItemUnitCost`, `InventoryCost`, `ItemGroupName`, `DefLoc_Name`, `EANCode`, `GTUCodes`.

- There is no change-date filter and no `ChangedDate` in the result, so an incremental sync has to compare the full list.
- The unit is called `UnitofMeasureName` here but `UOMName` when you send it. Sending `UnitofMeasureName` is ignored without a warning.
- There is no API call to delete an item.
- Customer-specific prices are not here; see `getprice` in [dimensions-and-prices.md](dimensions-and-prices.md#prices-and-discounts).

## `POST /api/v2/getitemgroups`

Returns all item groups. Body: `{}`. Response: array of `{ Id, Code, Name }`.

## `POST /api/v2/senditemgroups`

Create item groups. Body: `{ "ItemGroups": [ { "Code": "...", "Name": "..." } ] }`. Response: array of `{ Code, Id }`.

## When to use each `Type`

- **`Type: 1` (stock)** — physical goods with inventory tracking. Requires `UOMName`, `InventoryAccCode`, and (in multi-stock companies) `DefLocationCode`. The system tracks quantity and weighted-average / FIFO cost.
- **`Type: 2` (service)** — labour, consulting, subscriptions. No inventory. Use this for the vast majority of B2B SaaS line items.
- **`Type: 3` (item)** — non-stock physical (e.g. one-off resale where you don't want stock tracking).

## When to use each `Usage`

- **`Usage: 1` (sales only)** — appears in sales-invoice item pickers, hidden from purchase pickers.
- **`Usage: 2` (purchases only)** — purchase pickers only. Useful for cost-side items (e.g. specific expense categories).
- **`Usage: 3` (both)** — appears everywhere. Default for most services.

## Item code naming for VAT

Because **different VAT rates require different item codes**, name items so the VAT rate is implicit, e.g.:

- `CONSULT-HR` — consulting hourly @ 24%
- `BOOK` — books @ 9%
- `HOTEL` — accommodation @ 13%
- `EXPORT-CONSULT-HR` — consulting hourly @ 0% (export of services)
- `EU-CONSULT-HR` — consulting hourly @ 0% (intra-EU B2B)

Merit does not block reuse of a code at another rate. An item created on the fly by `sendinvoice` keeps the VAT code of the row that created it, so a reused code ends up with a wrong default. Enforce the rule in your own code.

## Multi-location stock

If the company has multiple warehouses (`Settings → Locations`), every stock item (`Type: 1`) must declare a `DefLocationCode`. Fetch the list via `POST /api/v2/getlocations`; see [fixed-assets-and-inventory.md](../../merit-aktiva-ledger-reports/references/fixed-assets-and-inventory.md).

## Rich example

`POST /api/v2/senditems`

```json
{
  "Items": [
    {
      "Code": "CONSULT-HR",
      "Description": "Consulting (hourly)",
      "DescriptionEN": "Consulting (hourly)",
      "DescriptionRU": "Консультации (почасово)",
      "Type": 2,
      "Usage": 1,
      "UOMName": "h",
      "TaxId": "24pct-tax-guid",
      "ItemGrCode": "SERVICES",
      "SalesAccCode": "3000"
    },
    {
      "Code": "WIDGET-A",
      "Description": "Widget A",
      "EANCode": "4751111111110",
      "Type": 1,
      "Usage": 3,
      "UOMName": "tk",
      "DefLocationCode": "TLN",
      "TaxId": "24pct-tax-guid",
      "ItemGrCode": "GOODS",
      "SalesAccCode": "3000",
      "InventoryAccCode": "1340",
      "CostAccCode": "4000"
    }
  ]
}
```

The account codes are from the standard chart; check them against the company's own.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/items/add-items/
- https://api.merit.ee/connecting-robots/reference-manual/items/items-list/


## Verified in live tests (2026-10)

- Create items with `POST /api/v2/senditems` `{ "Items": [ { "Type": 1, "Usage": 3, "Code": "...", "Description": "...", "UOMName": "tk" } ] }` (v1 returned 404).
- **An item's type can't be changed after stock transactions**: "Artikliga on tehtud lao tehinguid. Ei saa muuta artikli liiki." To stop stock accounting in Merit, create new Kaup/Teenus items and set the old ones inactive.
- **A Laokaup item on a sales invoice auto-books COGS** (D 4000 / C inventory account). If stock is kept in another system and Merit only gets a monthly stock-value entry, use Kaup/Teenus items on sales, or COGS gets double-counted.
