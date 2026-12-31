# Chart of accounts

## Reading it

`GET /api/v2/accounts` is the documented call. The older `POST /api/v1/getaccounts` with body `{ "UsageFilter": 0 }` may still answer (not retested), but v1 is planned to be discontinued. For signing a GET, see `merit-aktiva-core`.

| `UsageFilter` | Meaning |
|---|---|
| 0 or missing | All accounts |
| 1 | Cost accounts (expense side) |
| 2 | Cost contra-accounts |
| 3 | Purchase VAT accounts |

## Response fields

An empty result or an array of account objects:

| Field | Notes |
|---|---|
| `AccountID` | GUID |
| `NonActive` | A **string**, not a boolean. Seen live: `"False"`; the manual's sample shows `"Ei"` / `"Jah"`. `if a["NonActive"]` is therefore always true |
| `Code` | Account code (e.g. `1000`, `3000`) |
| `Name`, `NameEN`, `NameRU` | Local name and translations; some translations are blank |
| `TaxName`, `TaxNameEN`, `TaxNameRU` | Default VAT code linked to this account (if any) |
| `LinkedVendorName` | Vendor linked to the account, e.g. the tax authority |
| `IsParent` | A **string** too: `"Detailne"` marks an ordinary posting account |
| `ReportdescName`, `ReportdescNameEN` | Financial statement line |
| `CashflowName`, `CashflowNameEN` | Cash-flow statement line |
| `DimValues` | Dimension values |

## Caching

Cache per session and index by code. Fail on a flag value you have not seen instead of guessing:

```python
ACTIVE, INACTIVE = {"False", "Ei"}, {"True", "Jah"}

by_code = {}
for a in accounts:
    flag = str(a["NonActive"])
    if flag not in ACTIVE | INACTIVE:
        raise RuntimeError(f"Unknown NonActive value {flag!r} on account {a['Code']}")
    if flag in ACTIVE:
        by_code[a["Code"]] = a
```

Invalidate the cache when an account is added, renamed or deactivated in Merit.

## Merit's standard chart — useful codes

This is the standard Estonian chart as seen in a live company; it agrees with the sample in Merit's manual. Companies can add, rename and deactivate accounts, so **read the company's own chart before posting** and treat this table as a guide to what to look for. Names are Merit's own; a dash means the English name is blank in Merit.

Expenses are in class 4. Class 6 is financial income and costs, class 7 income tax. There is no class 5.

### Assets (1xxx)

| Code | Estonian name | English name | Note |
|---|---|---|---|
| 1000 | Kassa | Cash | |
| 1080 | Raha teel / panga vahekonto | Deposits in transit / intermediary bank account | |
| 1200 | Ostjatelt laekumata arved | Trade receivables | |
| 1208 | Ebatõenäoliselt laekuvad arved | Less provision for doubtful debts | |
| 1210 | Maksude ettemaksukonto | Tax prepayments | Not receivables |
| 1230 | Nõuded aruandvate isikute vastu | Receivables from related parties | Advances to reporting persons (employees). Not input VAT |
| 1240 | Antud laenud | Loan receivables | |
| 1254 | Muud ettemakstud kulud | Other prepaid expenses | |
| 1340 | Müügiks ostetud kaubad | Merchandise | |
| 1350 | Ettemaksed tarnijatele | Advances to suppliers | |
| 1820 / 1821 | Ehitised, rajatised / akumuleeritud kulum | Buildings and structures / accumulated depreciation | |
| 1830 / 1831 | Transpordivahendid / akumul. kulum | Transportation facilities / accumulated depreciation | |
| 1832 / 1833 | Arvutid ja arvutisüsteemid / akumul. kulum | Computers and computer systems / accumulated depreciation | |
| 1834 / 1835 | Muud masinad ja seadmed / akum. kulum | Other machinery and equipment / accumulated depreciation | |
| 1840 / 1841 | Muu materiaalne põhivara / akumul. kulum | Other property, plant and equipment / accumulated depreciation | |

Bank accounts are not in the table because their codes differ by company: read `AccountCode` from `GET /api/v2/banks`.

### Liabilities (2xxx)

| Code | Estonian name | English name | Note |
|---|---|---|---|
| 2110 | Võlad tarnijatele | Trade payables | |
| 2210 | Palgavõlg | Salaries and wages payable | |
| 2280 | Puhkusetasu kohustus | Vacation pay liability | |
| 2320 | Sotsiaalmaksu võlg | Social tax payable | |
| 2330 | Üksikisiku tulumaksu võlg | Personal income tax payable | |
| 2340 | Töötuskindlustusmakse võlg | Unemployment insurance premium payable | |
| 2350 | Kogumispensioni makse võlg | Funded pension payment liabilities | II pillar |
| 2360 | Ettevõtte tulumaksu võlg | Income tax payable | |
| 2370 | Erisoodustuse tulumaksu võlg | — | Income tax on fringe benefits |
| 2380 | Maamaksu võlg | Land tax payable | Not wages |
| 2390 | Maksudelt arvestatud intresside võlg | Interests on taxes payable | Not payroll taxes |
| 2400 | Dividendivõlg | Dividends payable | |
| 2410 | Võlgnevus aruandvatele isikutele | Payables to related parties | Owed to reporting persons (employees) |
| 2450 | Muud kreditoorsed võlad | Other payables | |
| 2500 | Ostjatelt saadud ettemaksed | — | Prepayments received from customers |
| 2510 | Ostjatele esitatud ettemaksuarved | Invoices for prepayments to customers | Not share capital |

### VAT accounts (23xx)

| Code | Estonian name | English name |
|---|---|---|
| 2310 | Müügi käibemaks | VAT on sales |
| 2311 | Sisendkäibemaks | Input value added tax |
| 2312 | Põhivara soetamiselt tasutud käibemaks | VAT on the acquisition of fixed assets |
| 2313 | Impordilt tasutud käibemaks | Value added tax paid on an import at customs |
| 2314 | Pöördkäibemaks | Reverse charge on VAT |
| 2315 | Sisendkäibemaksu ümberarvestus, korrigeerimine | Recalculation of input VAT, corrections |
| 2316 | Impordilt tasumisele kuuluv käibemaks KMS §38,2 | Value added tax payable on imports, KMS §38,2 |
| 2317 | Tasumisele kuuluv käibemaks | Value added tax payable |
| 2319 | Proportsionaaselt arvestatud sisendkäibemaks | Proportionally calculated input VAT |

2305–2307 are for a permanent establishment abroad, 2308–2309 for OSS sales.

### Equity (29xx)

| Code | Estonian name | English name |
|---|---|---|
| 2910 | Osakapital nimiväärtuses | Issued capital |
| 2950 | Kohustuslik reservkapital | Statutory reserve capital |
| 2970 | Eelmiste perioodide jaotamata kasum | Retained earnings |
| 2980 | Aruandeaasta kasum | Profit for the year |

### Revenue (3xxx)

| Code | Estonian name | English name | Note |
|---|---|---|---|
| 3000 | Kauba, teenuse müük Eestis 24% | Sales of goods, services in Estonia 24% | |
| 3010 | Kauba müük Eur.Liitu 0% | Sales of goods to the EU 0% | Not export |
| 3015 | Teenuse müük Eur.Liitu 0% | Sales of services to the EU 0% | |
| 3020 | Kauba eksport | Export of goods | Outside the EU |
| 3025 | Teenuse eksport | Service exports | Outside the EU |
| 3040 | Müügitulu 9% | Net sales 9% | |
| 3060 | Maksuvaba müügitulu | Turnover exempt from VAT | |
| 3099 | Ümardused | Roundings | |
| 3520 | Realiseeritud kasum valuutakursist (H,K) | Realised gain on currency exchange rates | |
| 3560 | Muud äritulud (ei ole käive) | Other income | |

### Costs (4xxx)

| Code | Estonian name | English name | Note |
|---|---|---|---|
| 4000 | Müüdud kaubad soetushinnas | Goods sold at cost price | |
| 4002 | Materjalid kuluks | Materials expensed | |
| 4004 | Väheväärtuslik põhivara | Low value assets | |
| 4008 | Ostetud teenused edasimüügiks | Services purchased for resale | |
| 4009 | Alltöövõtutööd | Subcontracted work | |
| 4210 | Ruumide rent | Room rental | |
| 4230 | Ruumide kommunaalkulud | Utilities for rooms | |
| 4300 | Reklaamikulud | Advertising expenses | |
| 4310 | Telefon, internet | Telephone, Internet | |
| 4320 | IT teenused, arvutitarvikud | IT services, computer accessories | |
| 4330 | Kontoritarbed, postikulud | Office supplies, postal expenses | |
| 4340 | Pangateenus | Banking services | |
| 4360 | Riigilõiv | State fees | |
| 4370 | Konsultatioonid, koolitused | Consultations, trainings | |
| 4385 | Raamatupidamisteenus | Accounting services | |
| 4395 | Muud tegevuskulud | Other operating expenses | |
| 4430 | Autode kütus | Car fuel | |
| 4440 | Autode remont, hooldus | Repair and maintenance of cars | |
| 4510 | Töölähetuse kulud | Travel expenses | |
| 4610 | Töötajatele tehtud erisoodustused | Fringe benefits to employees | |
| 4670 / 4680 | Erisoodustuselt arvest. tulumaks / sotsmaks | Income tax / social tax on fringe benefits | |
| 4710 | Palgakulu | Wages and salaries | |
| 4720 | Sotsiaalmaksukulu | Social security costs | |
| 4810 | Põhivarade amortisatsioonikulu | Depreciation of non-current assets | |
| 4950 | Realiseeritud kahjum val.kursi muutusest (H,K) | Realised loss on currency exchange rates | |
| 4980 | Vastuvõtukulud | Costs of entertaining guests | Input VAT not deductible |
| 4990 | Muud ärikulud | Other operating charges | |

### Financial items and income tax (6xxx, 7xxx)

| Code | Estonian name | English name |
|---|---|---|
| 6040 | Kasum (kahjum) valuutakursi ümberhindamisest | Gain (loss) on foreign currency translations |
| 6050 | Intressitulud | Interest income |
| 6060 | Intressikulu laenudelt | Interest expense on loans |
| 7000 | Tulumaks | Income tax |

## Looking up an account by purpose

When a skill says "post to account 3000", check it exists **and** that its name means what you expect:

```python
acc = by_code.get("3000")
if acc is None:
    raise RuntimeError("Account 3000 is not active in this company")
```

If it is missing or its name differs, show the user the candidates with their `Name` and `ReportdescName` and let them choose. Do not pick a substitute yourself: a code that exists with another meaning accepts the posting without any error.

## Adding a new account

Accounts can't be created via the API. Add them in Merit: Seadistused → Kontoplaan.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/accounts-list/
- https://api.merit.ee/connecting-robots/reference-manual/accounts-list/result-example-of-getaccounts/
- https://api.merit.ee/connecting-robots/reference-manual/banks-list/
