# Fixed assets and inventory movements

Everything here is **per the reference manual, untested**. Try each write in a trial company and read the result back first.

## Fixed assets

| Endpoint (POST) | Body | Returns |
|---|---|---|
| `/api/v2/getfixassets` | `{}` | The asset register |
| `/api/v2/sendfixedassets` | `{ "FixedAssets": [...] }` | `Id`, `InventaryNo`, `Name` |
| `/api/v2/getfalocations` | `{}` | Locations: `Id`, `Name` |
| `/api/v2/getfaresppersons` | `{}` | Responsible persons: `Id`, `Name` |

The names are uneven: `sendfixedassets` in full, `getfixassets` shortened. Field names below are spelled as in the manual, typos included.

### `sendfixedassets`

```json
POST /api/v2/sendfixedassets
{
  "FixedAssets": [
    {
      "InventaryNo": "PV-014",
      "Name": "Laptop",
      "FAFroupName": "<asset group name from getfixassets>",
      "DeprCalcMethod": 1,
      "DeprPct": 33.33,
      "DepartName": "<department name>",
      "RespPersonName": "<name from getfaresppersons>",
      "Loc2name": "<name from getfalocations>",
      "Comment": "Bought May 2026"
    }
  ]
}
```

- `DeprCalcMethod`: 1 = linear, 3 = residual amount (4 = Poland only).
- Also accepted: `SubsidAmount`, `Dimensions` (`DimId`, `DimValueId`, `DimCode`; see [dimensions-and-prices.md](../../merit-aktiva-masters/references/dimensions-and-prices.md)), and `GTUCode` / `GTUCodes`.
- **There is no field for the acquisition amount, acquisition date or depreciation start.** This call alone creates a card, not a depreciating asset. How a purchase invoice is linked to the card through the API is not documented; plan to complete the card in the web interface.

### `getfixassets`

Useful fields: `FAId`, `InventaryNo`, `Name`, `FAFroupName`, `DeprCalcMethod`, `DepPct`, `PerDeprAmount`, `AcqDate`, `AcqAmount`, `DeprStartDate`, `LastDeprDate`, `TotalDeprAmount`, `RemAmount` (residual value), `LiqDate`, `LiqReason`, `LiqAmount`, `LiqProfLoss`, `DepartName`, `RespPersonName`, `Loc2name`, `SubsidyAmount`, `DimAllocation`.

Read this before posting depreciation by hand. If `LastDeprDate` already covers the month, Merit has calculated it, and a manual `sendglbatch` would book it twice.

## Inventory movements

### `SendInvMovement`

Moves stock in, out or between warehouses. v1 and v2; v2 adds `Dimensions` and the row field `GLAccountCode`.

```json
POST /api/v2/SendInvMovement
{
  "DocDate": "20260531",
  "DocNo": "LL-4",
  "Location1Code": "1",
  "Location2Code": "2",
  "Type": 3,
  "Rows": [
    { "ArticleCode": "lamp", "UOMName": "tk", "Quantity": 10 }
  ]
}
```

| Field | Notes |
|---|---|
| `Type` | 1 = in, 2 = out, 3 = between stocks |
| `DocDate`, `DocNo` (35) | |
| `Location1Code` (20) | Stock code, from `POST /api/v2/getlocations` (fields `Code`, `Name`) |
| `Location2Code` (20) | Destination stock, for type 3 |
| `DepartmentCode` (20) | Must exist if used |
| `Rows[].ArticleCode` (20) | Must exist |
| `Rows[].UOMName` (64) | The item's unit |
| `Rows[].Quantity` | decimal(18,2) |
| `Rows[].ItemUnitCost` | decimal(18,3). **Required for type 1** |
| `Rows[].GLAccountCode` (10) | v2 |
| `Dimensions` | v2, on the document and on each row |

The manual shows no response. After posting, find the document by `DocNo` with `getinvmovements`.

### `getinvmovements`

```json
POST /api/v2/getinvmovements
{ "PeriodStart": "20260501", "PeriodEnd": "20260531", "WithLines": true, "Datetype": 0 }
```

`WithLines` is a boolean here (`getglbatchesfull` takes 1/0). `Datetype`: 0 = document date, 1 = changed date. No maximum period is stated.

Returns `DocumentId`, `DocDate`, `DocNo`, `Location1Code`, `Location2Code`, `DepartmentCode`, `Type`, `Comment`, `Dimensions`, `ChangedDate` and `Rows` (`HeaderId`, `LineId`, `ArticleCode`, `UOMName`, `Quantity`, `Amount`, `GLAccountCode`, `Dimensions`).

For balances on a date rather than movements, use [`getinventoryreport`](reports.md#getinventoryreport).

## Source

- https://api.merit.ee/connecting-robots/reference-manual/fixed-asset/ (sub-pages: send-fixed-assets, get-fixed-assets, list-fixed-asset-locations, responsible-employee-list)
- https://api.merit.ee/connecting-robots/reference-manual/inventory-movements1/ (sub-pages: send-invenroty-movements, get-list-of-inventory-movements, get-list-of-locations)
