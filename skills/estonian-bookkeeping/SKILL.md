---
name: estonian-bookkeeping
description: Estonian tax and bookkeeping rules with 2026 and 2027 values. Use for any Estonian bookkeeping decision, with or without Merit Aktiva - choosing a VAT (käibemaks) rate or tax code, mapping a transaction to accounts and KMD lines, reverse charge on EU or non-EU purchases, credit notes, dividends and 22/78 income tax, fringe benefits, representation costs, payroll taxes and minimum wage, board member fees, FIE or entrepreneur account (ettevõtluskonto), VAT registration, and KMD, TSD or annual report deadlines.
metadata:
  last-verified: "2026-12-31"
---

# estonian-bookkeeping

The domain-knowledge layer for any decision that involves Estonian tax. Independent of Merit Aktiva — usable whenever you need the right rate, the right account, or the right VAT code.

## When to use

- Choosing the VAT code for an invoice or purchase.
- Computing income tax on a dividend distribution or fringe benefit.
- Mapping a transaction to KMD lines.
- Answering "what's the rate of X in Estonia" for 2026 or 2027.
- Reviewing a month-end payroll calculation.

## Pick the year first

Decide which period the transaction belongs to, then read the matching column.

- **VAT**: the tax period in which the supply arises.
- **Payroll and distributions**: the month of **payment**. December 2026 wages paid in January 2027 use the 2027 tax values.
- **Minimum wage**: the period in which the work is done.
- For a period after 2027, do not extrapolate. Look the value up at [emta.ee](https://emta.ee/ariklient/maksud-ja-tasumine/tulumaks-ja-sotsiaalmaks/maksumaarad).

## Rate cheatsheet

Checked 2026-12-31 against the statutes and EMTA. Context and citations: [vat-rates.md](references/vat-rates.md), [corporate-tax.md](references/corporate-tax.md), [payroll-taxes.md](references/payroll-taxes.md).

### Values that change on 1 January 2027

| Item | 2026 | From 1 Jan 2027 |
|---|---|---|
| Social tax minimum monthly base | €886 | **€946** |
| Minimum social tax per month (employees and officials only) | €292.38 | **€312.18** |
| Minimum wage, full time | €946/month, €5.67/hour (from 1 Apr 2026) | **€997/month, €5.93/hour** |
| FIE quarterly social tax advance | €877.14 | **€936.54** |
| Entrepreneur account: monthly receipts needed for health insurance | €2,436.50 | **€2,601.50** |
| VAT-free advertising gift (value excl. VAT) | up to €10 | **up to €21** |
| VD (intra-EU supply report) | Separate form | Legally part of the VAT return |

### Values that are the same in 2026 and 2027

| Tax | Rate | Notes |
|---|---|---|
| **VAT standard** | **24%** | Since 1 Jul 2025 |
| VAT reduced (accommodation) | 13% | Since 1 Jan 2025 |
| VAT reduced (books, press, listed medicines) | 9% | Press since 1 Jan 2025 |
| VAT zero | 0% | Exports, intra-EU supply (B2B), international transport |
| VAT exempt | — | Financial, insurance, healthcare, education, some real estate |
| VAT registration threshold | €40,000 | Turnover counted from 1 January of the calendar year |
| **Income tax on distributions** | **22/78 of net** | The lower 14/86 rate ended 1 Jan 2025 |
| **Personal income tax** | **22%** | |
| Basic exemption (general) | **€700/month** | Flat; at source only on written application |
| Basic exemption (pension age) | €776/month | An employer also needs a written application |
| **Social tax** | **33%** | On gross remuneration, employer pays |
| Unemployment insurance | 1.6% employee, 0.8% employer | Not on board member fees |
| II pillar | 2%, 4% or 6% | Check the person at Pensionikeskus |
| Fringe benefit — company car | €1.96 × kW / month; €1.47 if over 5 years old | |
| Representation, income-tax-free | €50/month + 2% of payroll | Input VAT is not deductible |

## Security tax (julgeolekumaks)

**Not in force.** The repeal was adopted on 18 June 2025 ([RT I, 08.07.2025, 1](https://www.riigiteataja.ee/akt/108072025001)), before the tax took effect. Do not add it to VAT, payroll or profit calculations.

## Transaction → account → KMD line cheatsheet

Accounts are those of Merit's standard chart. Companies edit their charts: **read the company's own chart** (`merit-aktiva-masters`) and stop if the account is missing or has another name.

The tax-code column shows how codes look in Merit (`24%`, `9%`, `0%`, `-`, `(maksuvaba)`). Several active rows can share a code and rate, so select by name as described in `merit-aktiva-masters`, and ask when zero or several rows fit.

KMD line numbers are explained in the [KMD line legend](references/vat-rates.md#kmd-line-legend). They are the same in 2026 and 2027.

| # | Bookkeeping case | Debit / Credit | Merit tax code | KMD lines |
|---|---|---|---|---|
| 1 | Domestic sale 24% | Dr 1200 / Cr 3000, Cr 2310 | `24%` | 1, 4 |
| 2 | Domestic purchase 24%, fully deductible | Dr 4xxx cost, Dr 2311 / Cr 2110 | `24%` | 5 |
| 3 | Intra-EU acquisition of goods (reverse charge) | Dr 1340 or cost / Cr 2110; self-assessed VAT Dr 2314 / Cr 2310 | `24%` on a vendor with EU country and VAT number | 1, 4, 5, 6, 6.1 |
| 4 | Services from an EU business (reverse charge) | Dr 4xxx / Cr 2110; Dr 2314 / Cr 2310 | as row 3 | 1, 4, 5, **6** (not 6.1) |
| 5 | Services from a non-EU business (reverse charge) | as row 4 | Untested through the API: post one, then check that the GL entry has Dr 2314 / Cr 2310 | 1, 4, 5, 7 |
| 6 | Export of goods (non-EU) | Dr 1200 / Cr 3020 | `0%` | 3, 3.2 |
| 7 | Intra-EU supply of goods (B2B) | Dr 1200 / Cr 3010 | `0%` | 3, 3.1, 3.1.1; VD data |
| 8 | Services to an EU business | Dr 1200 / Cr 3015 | `0%` | 3, 3.1; VD data |
| 9 | Fuel for a passenger car in mixed use | Dr 4430 (net + half of VAT), Dr 2311 (half of VAT) / Cr 2110 | `50% auto (24%)` | 5, 5.4 with number of cars |
| 10 | Representation (entertaining guests) | Dr 4980 **gross** / Cr 2110 | `-` (no input VAT) | none; TSD annex 5 |
| 11 | Private use of a company car | Income tax Dr 4670 / Cr 2370; social tax Dr 4680 / Cr 2320 | n/a | none; TSD annex 4 |
| 12 | VAT-exempt sale | Dr 1200 / Cr 3060 | `(maksuvaba)` | 8 |
| 13 | Services to a non-EU business | Dr 1200 / Cr 3025 | `0%` | 3 |
| 14 | Domestic sale 9% | Dr 1200 / Cr 3040, Cr 2310 | `9%` | 2, 4 |
| 15 | Domestic sale 13% (accommodation) | Dr 1200 / Cr the company's 13% sales account, Cr 2310 | `13%` | 2², 4 |
| 16 | Fixed asset purchase | Dr 18xx, Dr 2312 / Cr 2110 | `PV KM 24%` | 5, 5.2 |
| 17 | Import VAT paid to customs | Dr 2313 / Cr 2110 | `-` | 5, 5.1 |
| 18 | Dividend | Dr 2970 / Cr 2400; income tax Dr 7000 / Cr 2360 | n/a | none; TSD annex 7 and INF 1 |

Rows 3–5: line 5 applies only as far as the purchase serves taxable supplies.

## Credit notes

- Report a credit note in the period in which it is **issued**, on both the seller's and the buyer's side, once the original return has been filed (VAT Act § 29 (7)). Do not backdate it and do not restate the original return.
- Credit at the **original rate**. A credit of a 22% sale goes on line 1², a 20% sale on line 1¹.
- A corrected KMD is for actual errors, not for credit notes.
- § 29 (7) does not apply to a credit note given because the customer did not pay.

## Verify-before-filing rule

`last-verified` is the last check against the statutes and EMTA. Before submitting any KMD, TSD, INF or annual report, **re-verify the rates and forms at emta.ee**. If the filing period is later than the periods covered here, treat every number as unverified.

## When to read each reference

- [vat-rates.md](references/vat-rates.md) — VAT scope by category, registration, reverse charge, KMD line legend, 2027 VAT changes, e-invoicing.
- [corporate-tax.md](references/corporate-tax.md) — 22/78 math with worked examples, fringe-benefit gross-up, representation, gifts and donations.
- [payroll-taxes.md](references/payroll-taxes.md) — PIT, social tax and its minimum, UI, II pillar, basic exemption, worked payroll example, board member fees.
- [deadlines.md](references/deadlines.md) — TSD (10th), KMD/INF/VD (20th), annual report, Intrastat, OSS/IOSS, moved dates, excise.
- [small-business-schemes.md](references/small-business-schemes.md) — cash-basis VAT, OÜ vs FIE, entrepreneur account (ettevõtluskonto).

## Cross-references

- Merit tax-code and account lookup: `merit-aktiva-masters`.
- Posting transactions that use these mappings: `merit-aktiva-sales`, `merit-aktiva-purchases-payments`, `merit-aktiva-ledger-reports`.
