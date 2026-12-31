# Small-business schemes — 2026 and 2027

## Cash-basis VAT (kassapõhine käibemaksuarvestus)

VAT Act § 44. Available when taxable turnover in Estonia was **at most €200,000 in the previous calendar year and in the current calendar year to date**. If the limit is crossed, the scheme ends from the first day of the next month.

- **Output VAT** arises when the customer pays, not when the invoice is issued.
- **Input VAT** is deductible when you pay the supplier, for the part paid.
- **Election**: written notice to EMTA no later than the tax period before the one in which you start.
- **Not covered** (§ 44 (11)), always on the normal basis: import of goods; intra-EU supply and acquisition of goods; B2B services to other member states; services received from foreign businesses; sales under the OSS scheme.

It suits small companies whose customers pay slowly. Each invoice's VAT stays open until payment, so the bookkeeping is more involved. How Merit Aktiva handles the scheme was not verified: confirm the company's setup with its bookkeeper or Merit support before posting.

## OÜ vs FIE

### OÜ (osaühing — private limited company)

- **Income tax**: only on distributions (22/78). Retained earnings 0%.
- **Share capital**: practically no minimum (€0.01 since 1 Feb 2023, per secondary sources; not checked in the Commercial Code).
- **Liability**: shareholders are not personally liable beyond their contribution.
- **Reporting**: annual report within 6 months of year-end.

### FIE (füüsilisest isikust ettevõtja — sole proprietor)

- **Taxes**: 33% social tax and 22% PIT on net business income (revenue minus deductible expenses), plus the II pillar if the person has joined.
- **Minimum social tax** for a full year (SMS § 2 (5)): €3,508.56 in 2026, **€3,746.16 in 2027**. Exceptions apply, for example for pensioners, or when an employer already pays social tax for the person.
- **Advance payments**: €877.14 per quarter in 2026, **€936.54 in 2027**.
- **Reporting**: Form E by 30 April.
- **Liability**: unlimited personal liability for business debts.

How the tax is computed (TuMS § 14 (5³), (5⁴)):

```
social_tax = max(net_income / 1.33 * 0.33, yearly_minimum)

if net_income / 1.33 * 0.33 >= yearly_minimum:
    pit_base = net_income / 1.33
else:
    pit_base = net_income - yearly_minimum

pit = max(0, pit_base - basic_exemption) * 0.22
```

The law also caps social tax at high incomes (SMS § 2 (1) p 5); the formula leaves that out.

Full-year FIE, no other income, full €8,400 exemption, not in the II pillar:

| Net business income | Year | Social tax | PIT base | PIT | Left |
|---|---|---|---|---|---|
| €12,000 | 2026 | €3,508.56 (minimum) | €8,491.44 | €20.12 | €8,471.32 |
| €12,000 | 2027 | €3,746.16 (minimum) | €8,253.84 | €0.00 | €8,253.84 |
| €24,000 | 2026 or 2027 | €5,954.89 | €18,045.11 | €2,121.92 | €15,923.19 |

The minimum stops mattering above about €14,141 of net business income in 2026 and €15,098 in 2027.

An OÜ that keeps the same profit pays no income tax until it distributes it.

## Board member fees

PIT 22%, social tax 33%, II pillar if the person has joined, no unemployment insurance and **no minimum social tax**. See [payroll-taxes.md](payroll-taxes.md#board-member-fees-juhatuse-liikme-tasu).

## Entrepreneur account (ettevõtluskonto)

Simplified scheme for natural persons, opened at LHV Pank.

| II pillar status | Tax on gross receipts |
|---|---|
| Not in the II pillar | **20%** |
| 2% | **22%** |
| 4% | **24%** |
| 6% | **26%** |

Same in 2026 and 2027.

- The bank withholds the tax from each receipt. There are **no expense deductions** and no returns to file.
- Limit: €40,000 per calendar year. Above it, continue as a FIE or OÜ and register for VAT.
- **Selling to companies is allowed.** For **services**, the paying company owes 22/78 income tax on the payment: a €100 service costs it €128.21. **Goods** sold to companies carry no such tax.
- **Health insurance** needs receipts of at least €2,436.50 in the month in 2026, **€2,601.50 in 2027**, unless the person is insured on another basis.

Source: [EMTA — ettevõtluskonto](https://emta.ee/eraklient/maksud-ja-tasumine/maksustatavad-tulud/ettevotluskonto).

## Choosing between schemes

A rule of thumb, not a legal test:

1. **Small receipts, mostly from private persons, few expenses** → entrepreneur account.
2. **Below €40,000 a year, with expenses to deduct, and personal liability is acceptable** → FIE. Mind the yearly minimum social tax.
3. **Services mainly to companies, significant expenses, a need for limited liability, or profit kept in the business** → OÜ.

The VAT registration threshold (€40,000 per calendar year) is the same for every legal form.

## Sources

- VAT Act § 44: [2026](https://www.riigiteataja.ee/akt/130062026129), [2027](https://www.riigiteataja.ee/akt/101122026002)
- Income Tax Act § 14: [2026](https://www.riigiteataja.ee/akt/116122026007), [2027](https://www.riigiteataja.ee/akt/116122026008)
- [Social Tax Act § 2](https://www.riigiteataja.ee/akt/121112026039)
- https://emta.ee/uudised/maksumuudatused-2027-aastal
