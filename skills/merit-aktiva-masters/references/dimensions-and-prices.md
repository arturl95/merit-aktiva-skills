# Dimensions, departments, units, prices and discounts

Everything in this file is **per the reference manual, untested**. Merit ignores unknown fields without a warning, so read back what you write.

## Dimensions

Dimensions are the company's own analysis axes, such as project, cost centre or region. Documents on v2 take them in `Dimensions` arrays as `{ DimId, DimValueId, DimCode }`. Look the ids up first; never invent them.

### `POST /api/v2/getdimensions`

```json
{ "AllValues": false }
```

`AllValues: true` also returns expired values. The result is a flat list with one row per **value**:

| Field | Type | Use in a document |
|---|---|---|
| `DimId` | int | `DimId` |
| `DimName` | string | Name of the dimension, e.g. `Projekt` |
| `Id` | GUID | `DimValueId` |
| `Code` | string | `DimCode` |
| `Name` | string | Name of the value |
| `EndDate` | date | Value not valid after this |
| `NonActive` | bool | |
| `DebitPositive` | bool | |

Find the dimension by `DimName`, then the value by `Code` or `Name`. Require exactly one active match, otherwise ask the user.

```json
{ "Dimensions": [{ "DimId": 1, "DimValueId": "<Id-from-getdimensions>", "DimCode": "P-100" }] }
```

### `POST /api/v2/senddimvalues` — add or end a value

```json
{
  "Dimensions": [
    { "DimId": 1, "DimValueId": "<new-guid>", "DimValueCode": "P-101", "DimValueName": "New project", "EndDate": "20271231" }
  ]
}
```

If `DimValueId` does not exist, a new value is created; if it exists, only its `EndDate` is updated. Generate the GUID for a new value yourself. A value cannot be renamed or deleted here. The response is not documented, so confirm with `getdimensions`.

### `POST /api/v2/senddimensions` — add a dimension

Body: `{ "Dimensions": [ ... ] }`.

| Field | Type | Notes |
|---|---|---|
| `Id` | int | |
| `Name` | string(50) | |
| `Type` | int | 1 = detail, 2 = summary |
| `GenId` | int | General dimension id, if not 0 |
| `PosNeg` | bool | `true` = amount is positive in debit |

A new dimension changes the structure of the company's accounting. Leave it to the user in the Merit UI unless they ask for it explicitly.

## Departments

`GET /api/v2/departments` returns `Code` (string(20)), `Name` (string(64)) and `NonActive` (bool). Use `Code` as `DepartmentCode`; it must exist in the company. There is no documented call to create one.

## Units of measure

`GET /api/v2/units` returns `Code` (string(20)) and `Name` (string(64)). The unit goes into `UOMName` on items and invoice rows.

`POST /api/v2/senduom` creates one:

```json
{ "Name": "pakk", "NamePlural": "pakki", "NameEN": "pack", "NamePluralEN": "packs" }
```

`SE`, `FI` and `RU` variants of both fields exist too. Success is a text, `Lisatud Mõõtühik Id` with the id of the new unit. If the unit exists, the answer is `api-uomexsist` (spelled like this).

How to sign a GET is covered in [merit-aktiva-core](../../merit-aktiva-core/SKILL.md#signing-recipe-4-lines).

## Prices and discounts

| Call | Purpose |
|---|---|
| `POST /api/v2/getprice` | The price valid for one customer, item and date |
| `POST /api/v2/getprices` / `getdiscounts` | Whole price list / discount list, body `{}` |
| `POST /api/v2/sendprices` / `senddiscounts` | Add prices / discounts |

### `getprice`

```json
{ "ItemCode": "CONSULT-HR", "CustomerId": "<customer-guid>", "DocDate": "20260602", "CurrencyCode": "EUR" }
```

- `ItemCode` and `DocDate` are required.
- The customer is given by `CustomerId`, or else by `CustName` or `CustRegno`. Prefer the id.
- `CurrencyCode` defaults to the local currency. `UOMName` is optional.

Response: `ItemCode`, `Price`, `DiscountPct`. Call this before showing an invoice for confirmation: if `Price` is left out of an invoice row, Merit takes it from the price table and the user would not see the amount.

### `sendprices`

```json
{
  "Prices": [
    { "TargetGroup": 1, "TargetName": "Acme OÜ", "ItemCode": "CONSULT-HR", "Price": 90.00, "CurrencyCode": "EUR", "DiscountAllowed": false, "StartDate": "20260601", "EndDate": "20261231" }
  ]
}
```

`TargetGroup`: 0 = campaign, 1 = customer, 2 = customer group. The target is given by **name**, so make sure it matches exactly one record. Success is `OK`.

### `senddiscounts`

```json
{
  "Discounts": [
    { "TargetGroup": 2, "TargetName": "Partners", "GroupType": 2, "GroupCode": "SERVICES", "DiscountPrc": 10, "StartDate": "20260601", "EndDate": "20261231" }
  ]
}
```

`TargetGroup`: 1 = customer, 2 = customer group. `GroupType`: 1 = item, 2 = item group; `GroupCode` is the code of that item or group. The field is `DiscountPrc` here, while invoices use `DiscountPct`. Success is `OK`.

### Reading the lists

- `getprices`: `Id`, `ItemId`, `ItemName`, `ItemCode`, `TGroupType`, `TGroupId`, `TGroupName`, `CurrencyId`, `CurrencyCode`, `StartDate`, `EndDate`, `Price0`, `AllowDisc`, `UOMId`, `UOMName`, `UOMNamePlural`.
- `getdiscounts`: `Id`, `GroupType`, `GroupId`, `GroupName`, `GroupCode`, `TGgroupType` (spelled like this), `TGroupId`, `TGroupName`, `StartDate`, `EndDate`, `Discount0`.

The price is in `Price0` and the discount in `Discount0`. An open start or end date is `1901-01-01`, not null, so a plain "today is before `EndDate`" test treats unlimited prices as expired.

No update or delete call is documented for prices and discounts. Whether sending the same target, item and dates again replaces or duplicates the row is unknown; check `getprices` first.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/dimensions/
- https://api.merit.ee/connecting-robots/reference-manual/departments-list/
- https://api.merit.ee/connecting-robots/reference-manual/units-of-measure/
- https://api.merit.ee/connecting-robots/reference-manual/sales-prices-and-discounts/
