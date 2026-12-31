# Example — Month-end VAT reconciliation

**Scenario**: It's 18 May 2026. The KMD for April is due by 20 May. Before filing, verify that the invoices, the general ledger and the KMD agree.

**Skills used**: `merit-aktiva-core`, `merit-aktiva-masters`, `merit-aktiva-sales`, `merit-aktiva-purchases-payments`, `merit-aktiva-ledger-reports`, `estonian-bookkeeping`.

---

## Goal

Verify that three sources agree:

1. **Invoices** — VAT bases and amounts on April sales and purchase invoices, grouped by tax code.
2. **General ledger** — April movement on the VAT accounts.
3. **KMD** — the figures Merit shows on the return (Finants → Käibedeklaratsioon).

The API has no KMD or VAT report endpoint, so you build the first two from invoices and GL entries, and the user reads the third from Merit's screen.

VAT accounts in Merit's standard chart (check the company's own chart first):

| Account | Content | KMD line |
|---|---|---|
| 2310 | Output VAT, including the self-assessed VAT on reverse charge | 4 |
| 2311 | Input VAT | 5 |
| 2312 | Input VAT on fixed assets | 5 and 5.2 |
| 2313 | Import VAT paid to customs | 5 and 5.1 |
| 2314 | Reverse charge, input side | 5 |
| 2315 | Input VAT corrections | 10 / 11 |
| 2316 | Import VAT payable on the KMD (§ 38 (2¹)) | 4¹ |

## Step 1 — Pull period sales

```
POST /api/v2/getinvoices
{ "PeriodStart": "20260401", "PeriodEnd": "20260430", "DateType": 0 }
```

The list returns headers only (`SIHId`, `InvoiceNo`, `DocumentDate`, `TransactionDate`, `TotalAmount` net, `TaxAmount`, `TotalSum`). `DateType: 0` filters by **document** date. If the company uses a different `TransactionDate`, widen the window (at most 3 months) and filter on `TransactionDate` yourself.

The rows carry the VAT data, so fetch each invoice and use Merit's own amounts instead of recalculating them:

```python
sales = defaultdict(lambda: {"base": Decimal(0), "vat": Decimal(0)})
for inv in invoices:
    full = post("/api/v2/getinvoice", {"Id": inv["SIHId"]})
    for row in full["Lines"]:
        key = (row["TaxId"], row["TaxName"], row["TaxPct"], row["AccountCode"])
        sales[key]["base"] += Decimal(str(row["AmountExclVat"]))
        sales[key]["vat"]  += Decimal(str(row["VatAmount"]))
```

Group by `TaxId`, not by rate alone: several tax rows can share a rate. `AccountCode` helps to split the 0% sales (3010 EU goods, 3015 EU services, 3020 goods export, 3025 service export). Amounts are in the invoice currency; convert with the header's `CurrencyRate` where it is not EUR.

## Step 2 — Pull period purchases

```
POST /api/v2/getpurchorders
{ "PeriodStart": "20260401", "PeriodEnd": "20260430", "DateType": 0, "UnPaid": false }
```

Again headers only, and the id is `PIHId`. Fetch the rows one invoice at a time:

```
POST /api/v2/getpurchorder
{ "Id": "<PIHId>", "SkipAttachment": true }
```

Rows have the same fields as on the sales side (`TaxId`, `TaxName`, `TaxPct`, `AmountExclVat`, `VatAmount`, `AccountCode`). Split them into:

- **Ordinary input VAT** → line 5. Fixed assets also on 5.2; cars on 5.3 or 5.4.
- **Reverse charge** (EU goods, EU services, non-EU services) → base on line 1 **and** on line 6 (EU, of which goods 6.1) or 7 (non-EU); VAT on lines 4 and 5.
- **Import VAT** posted to account 2313 → lines 5 and 5.1.

Merit applies the reverse charge to EU vendors with the ordinary 24% code, so `TaxId` does not reveal it. Identify these invoices by the vendor's `CountryCode` (`getvendors` with the `VendorId`), and calculate the self-assessed VAT as base × 24%. Whether `VatAmount` on such rows is filled was not tested. Goods and services cannot be told apart from the row fields: decide from the item or the account, and ask when unclear.

## Step 3 — Map to KMD lines

The full legend is in `estonian-bookkeeping/references/vat-rates.md`.

```
line 1   (24% base)            = sales @ 24% + reverse-charge acquisitions @ 24% (EU and non-EU)
line 1²  (22% base)            = credit notes and changes of 22% sales
line 1¹  (20% base)            = credit notes and changes of 20% sales
line 2   (9% base)             = sales @ 9%  + reverse-charge acquisitions @ 9%
line 2²  (13% base)            = sales @ 13%
line 3   (0% base)             = export + intra-EU supplies + other 0% sales
  3.1                            = EU goods + services to EU businesses;  3.1.1 = EU goods
  3.2                            = export of goods
line 4   (total VAT)           = 24% × line 1 + 20% × line 1¹ + 22% × line 1² + 9% × line 2 + 5% × line 2¹ + 13% × line 2²
line 4¹  (import VAT payable)  = import VAT declared on the KMD, only with EMTA's permission
line 5   (input VAT)           = ordinary input VAT + reverse-charge input VAT + import VAT
  5.1                            = import VAT;  5.2 = fixed assets;  5.3 / 5.4 = cars
line 6                         = EU goods + EU services acquired;  6.1 = EU goods
line 7                         = non-EU services and other acquisitions taxed at the recipient
line 8   (exempt)              = exempt sales
```

Payable = line 4 + line 4¹ − line 5 + line 10 − line 11.

## Step 4 — Pull GL movements

```
POST /api/v1/getglbatchesfull
{ "PeriodStart": "20260401", "PeriodEnd": "20260430", "WithLines": 1, "DateType": 0 }
```

Without `WithLines: 1` the entries are missing. The period may be at most 31 days.

```python
movement = defaultdict(Decimal)          # debit minus credit
for batch in batches:
    if batch["BatchCode"] == "KD":       # Merit's own VAT closing entry
        continue
    for e in batch["Entries"]:
        movement[e["AccountCode"]] += Decimal(str(e["DebitAmount"])) - Decimal(str(e["CreditAmount"]))

output_vat = -movement["2310"]
input_vat  = movement["2311"] + movement["2312"] + movement["2313"] + movement["2314"]
```

**Leave out the closing entry.** When a KMD is saved, Merit books an entry that clears the VAT accounts (shown as `KD - 1` and so on). If it is dated inside the period, the plain account movement is wrong. For the same reason, do not use the difference of two `getbalancerep` balances. Check the code on the company's own closing entry before relying on the filter.

## Step 5 — Reconcile

| Number | From invoices (step 3) | From GL (step 4) | From Merit's KMD |
|---|---|---|---|
| Output VAT | line 4 | −2310 | line 4 |
| Import VAT payable | line 4¹ | −2316 | line 4¹ |
| Input VAT | line 5 | 2311 + 2312 + 2313 + 2314 | line 5 |
| Net | 4 + 4¹ − 5 + 10 − 11 | same accounts, net, with 2315 | line 12 or 13 |

Small rounding differences are normal: Merit books VAT per invoice row to 2 decimals, while line 4 is a percentage of the total base. The more rows, the more cents. Investigate anything that rounding cannot explain.

## Step 6 — When they don't agree

1. **Reverse charge missing or one-sided.** Every EU or non-EU service purchase needs both Dr 2314 and Cr 2310. Look for batches with only one of them, and for foreign vendors whose card lacks the country code or VAT number.
2. **Reverse-charge base missing from line 1.** Line 6 or 7 is filled, but line 4 is too small.
3. **Credit note in the wrong period.** A credit note belongs to the period in which it is **issued**, for both seller and buyer. Do not backdate it and do not restate the original month. It uses the original invoice's rate: 22% on line 1², 20% on line 1¹.
4. **A manual GL entry on 2310 or 2311 without an invoice.** Find it in `getglbatchesfull` by account and ask whether it was intended.
5. **Wrong `TaxId` on an invoice.** If the period is not yet filed, correct the invoice. If it is filed, this is an actual error: correct the document and file a corrected KMD for that period.
6. **Purchase invoice still waiting for approval.** Queued invoices are not posted and the API does not list them. Ask the user to look in Ost → Kinnitamata ostuarved.
7. **Representation or staff catering with input VAT.** It is not deductible; the gross amount belongs on the cost account.

## Step 7 — Show the reconciliation to the user

Present the table. If it is clean, recommend filing. If not, propose fixes one at a time, each with its own confirmation. Never change a period that has already been filed without saying that a corrected KMD is needed.

## Step 8 — File the KMD

The API cannot file a KMD. The user has two routes:

- **From Merit**: open the saved return and choose Aruanded → "Käibedeklaratsioon e-maksuametisse (XML)". It is sent straight to EMTA once the authorisation described in [Merit's guide](https://support.merit.ee/et/articles/338371-kaibedeklaratsioon) is in place.
- **In e-MTA**: upload the XML file exported from the same menu, or enter the figures by hand.

If cars are used, check the number of cars on lines 5.3 and 5.4: it is entered by hand in Merit.

From April 2027 VAT data is filed in a new, data-based way. See `estonian-bookkeeping/references/vat-rates.md`.

## Step 9 — Save a copy

Save the filed return, Merit's control report (Kontrollaruanne) as PDF, and the reconciliation table to the company's archive.

## Cross-references

- [KMD line legend](../skills/estonian-bookkeeping/references/vat-rates.md#kmd-line-legend)
- [Reporting endpoints](../skills/merit-aktiva-ledger-reports/references/reports.md)
- [GL entries and reversal](../skills/merit-aktiva-ledger-reports/references/gl-transactions.md)
- [Reverse-charge example](post-eu-acquisition-with-reverse-charge.md)
