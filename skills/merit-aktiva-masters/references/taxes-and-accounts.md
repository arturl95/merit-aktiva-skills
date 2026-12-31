# Taxes and accounts — the per-session caches

Every transactional Merit endpoint requires GUIDs and codes that are unique per company. Resolve them once per session via the two lists below, cache the results, and reuse for every subsequent call.

## Taxes — `GET /api/v2/taxes`

The older form is `POST /api/v1/gettaxes` with body `{}`. Which form to use, and how a GET is signed, is covered in [merit-aktiva-core](../../merit-aktiva-core/SKILL.md#base-urls-and-versions). The manual also lists a filter `NonActive` (0 all, 1 active only, 2 inactive only); filter the full list yourself instead.

### Response shape

```json
[
  { "Id": "11111111-...", "Code": "24%", "Name": "24% käibemaks", "NameEN": "24% VAT", "NameRU": "24% НДС", "TaxPct": 24.0, "NonActive": false, "CountryId": 0 },
  { "Id": "22222222-...", "Code": "9%", "Name": "9% käibemaks", "NameEN": "9% VAT", "NameRU": "9% НДС", "TaxPct": 9.0, "NonActive": false, "CountryId": 0 }
]
```

(Illustrative values.)

| Field | Notes |
|---|---|
| `Id` | GUID, unique per company. This is the `TaxId` everywhere else |
| `Code` | Short label, e.g. `24%`, `9%`, `0%`, `-`, `(maksuvaba)`, `50% auto (24%)`, `PV KM 24%`. **Not unique** |
| `Name`, `NameEN`, `NameRU` | Tell what the code is for. The name is printed on the invoice |
| `TaxPct` | Rate |
| `NonActive` | Real boolean here |
| `CountryId` | 0 = local. Anything else is a foreign code (e.g. OSS) |
| `CountryCode` | Filled only when `CountryId` is not 0 |

### Choosing a tax code

A company's list easily has 30 or more rows, and several **active** rows can share the same code and rate: ordinary VAT, OSS sales, margin scheme, a foreign establishment, input-VAT codes. Taking "the first 24%" books the wrong kind of VAT, and **Merit does not object**: it has accepted an input-VAT code on a sales line without any error (verified live, 2026).

1. Keep rows with `NonActive: false` and `CountryId: 0`. Merit is reported to refuse inactive codes.
2. Keep rows with the wanted `TaxPct`.
3. Match the `Name` (or `NameEN`) for the purpose. For 0% this decides between EU supply, export, exempt and "not turnover" (*Ei ole käive*).
4. **Exactly one row left** → use it. **None or several** → stop, show the candidates to the user and ask. Store the confirmed `Id` for this company.

Never fall back to a special-scheme or input-VAT code. This also applies to old rates: if the ordinary 20% or 22% code is inactive, stop and ask.

```python
from decimal import Decimal

def pick_tax(taxes: list[dict], name: str, pct: Decimal) -> str:
    hits = [t for t in taxes
            if t["NonActive"] is False and t["CountryId"] == 0
            and Decimal(str(t["TaxPct"])) == pct
            and t["Name"].strip() == name]
    if len(hits) != 1:
        raise LookupError(f"{len(hits)} active local tax codes named {name!r} at {pct}%: ask the user")
    return hits[0]["Id"]
```

Which treatment a transaction needs is decided in `estonian-bookkeeping`, not here.

### When to refresh

Once per session is enough. Invalidate the cache only when:

- The user changed a VAT code in the Merit UI mid-session.
- A new VAT rate took effect (e.g. annual EU rate changes).
- A document is rejected although its `TaxId` is in your cache.

## Accounts — `GET /api/v2/accounts`

The older form is `POST /api/v1/getaccounts` with `{ "UsageFilter": 0 }`. Filter values:

| `UsageFilter` | Returns |
|---|---|
| 0 or missing | All accounts |
| 1 | Cost accounts (expenses) |
| 2 | Cost contra-accounts |
| 3 | Purchase VAT accounts |

### Response shape

```json
[
  {
    "AccountID": "<guid>",
    "NonActive": "False",
    "Code": "1000",
    "Name": "Kassa",
    "NameEN": "Cash",
    "NameRU": null,
    "TaxName": "Ei ole käive",
    "TaxNameEN": null,
    "TaxNameRU": null,
    "LinkedVendorName": null,
    "IsParent": "Detailne",
    "ReportdescName": "...",
    "ReportdescNameEN": "...",
    "CashflowName": "...",
    "CashflowNameEN": "...",
    "DimValues": null
  }
]
```

(Illustrative values.)

**`NonActive` and `IsParent` are strings here**, unlike in the tax list. Live values were `"False"` and `"Detailne"` (a detail account you can post to); the manual's sample shows `"Ei"`/`"Jah"` for `NonActive`. A truthiness test is wrong, because every non-empty string is true. Compare the text and fail on anything unknown:

```python
def is_active(account: dict) -> bool:
    value = account["NonActive"]
    if value in ("False", "Ei"):
        return True
    if value in ("True", "Jah"):
        return False
    raise ValueError(f"unknown NonActive value {value!r} on account {account['Code']}")
```

### Standard chart

These codes are in Merit's standard Estonian chart. A company can add, rename or deactivate accounts, so **read the company's own list before posting** and fail loudly when a code is missing or inactive.

| Code | Name | Use |
|---|---|---|
| 1000 | Kassa | Cash on hand |
| 1200 | Ostjatelt laekumata arved | Accounts receivable |
| 1210 | Maksude ettemaksukonto | Tax prepayment account |
| 1340 | Müügiks ostetud kaubad | Goods for resale |
| 1350 | Ettemaksed tarnijatele | Prepayments to suppliers |
| 2110 | Võlad tarnijatele | Accounts payable |
| 2310 | Müügi käibemaks | Output VAT |
| 2311 | Sisendkäibemaks | Input VAT |
| 2314 | Pöördkäibemaks | Reverse-charge VAT |
| 2317 | Tasumisele kuuluv käibemaks | VAT payable |
| 2500 | Ostjatelt saadud ettemaksed | Prepayments received |
| 3000 | Kauba, teenuse müük Eestis 24% | Domestic sales 24% |
| 3010 / 3015 | Kauba / teenuse müük Eur.Liitu 0% | Sales of goods / services to the EU |
| 3020 / 3025 | Kauba / teenuse eksport | Export of goods / services |
| 3040 | Müügitulu 9% | Sales 9% |
| 3060 | Maksuvaba müügitulu | Exempt sales |
| 4000 | Müüdud kaubad soetushinnas | Cost of goods sold |

Expense, payroll, tax and FX accounts are in [chart-of-accounts.md](../../merit-aktiva-ledger-reports/references/chart-of-accounts.md). Bank accounts differ per company; take them from `GET /api/v2/banks` (`AccountCode`).

### Cache structure

```
accounts_by_code = { a.Code: a for a in accounts }
```

When another skill names an account (e.g. "credit account 3000"), look up `accounts_by_code["3000"]` and fail loudly if missing rather than guessing.

## `POST /api/v2/sendtax`

Create a new tax rate. Only for OSS (One-Stop-Shop) sales to other EU countries. In practice this is rare — most companies use the pre-configured Merit VAT codes.

### Fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `Code` | string(16) | recommended | Short code shown in dropdowns |
| `CodeEN` | string(16) | no | English code |
| `CodeSE` | string(16) | no | Swedish code |
| `CodeRU` | string(16) | no | Russian code |
| `Name` | string(40) | recommended | Display name |
| `NameEN` | string(150) | no | English name |
| `NameSE` | string(150) | no | Swedish name |
| `NameRU` | string(150) | no | Russian name |
| `TaxPct` | decimal(18,2) | recommended | Rate, e.g. `24.00` |
| `TaxType` | int | yes | Only documented value: 12 = OSS sale to the EU |
| `CountryCode` | string(2) | yes | ISO country code |

The manual marks only `TaxType` and `CountryCode` as required, but a code without a name or rate is useless; always send them.

### Response

```json
{ "CreatedTaxId": "<guid>" }
```

Invalidate the tax cache after calling this endpoint.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/tax-list/
- https://api.merit.ee/connecting-robots/reference-manual/send-tax/
- https://api.merit.ee/connecting-robots/reference-manual/accounts-list/
- https://api.merit.ee/connecting-robots/reference-manual/banks-list/
