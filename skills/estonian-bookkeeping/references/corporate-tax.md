# Corporate income tax — 2026 and 2027

Statute: Income Tax Act (TuMS), [until 31 Dec 2026](https://www.riigiteataja.ee/akt/116122026007) and [from 1 Jan 2027](https://www.riigiteataja.ee/akt/116122026008). **Every rate and limit on this page is the same in 2026 and 2027.**

## The distribution-based system

Estonia taxes corporate income only when **profit is distributed** (or deemed distributed). Retained earnings are taxed at 0% for as long as they stay in the company. Triggers:

1. Dividend distribution (cash or in kind).
2. Fringe benefits to employees and board members.
3. Gifts and donations (except to listed non-profits within limits).
4. Non-business expenses.
5. Excessive interest, royalties, or related-party adjustments.
6. Hidden profit distributions.

## Rate on distributions

**22% of the gross distribution = 22/78 of the net amount paid out.**

```
gross_profit  = net_distribution / 0.78
cit_amount    = gross_profit - net_distribution  = net_distribution * 22 / 78
```

| Net distribution | Gross profit consumed | Income tax |
|---|---|---|
| €78 | €100 | €22 |
| €1,000 | €1,282.05 | €282.05 |
| €10,000 | €12,820.51 | €2,820.51 |

Declare dividends on **TSD annex 7**, with the recipients on **INF 1**, by the 10th of the month after payment.

## The former 14/86 rate

The lower rate for regular dividends ended on 1 Jan 2025. Ordinary retained earnings are taxed at 22/78 **whatever year they were earned in**.

One transitional rule remains (§ 61 (68)): when a company passes on dividends whose underlying profit was taxed at 14/86 by 31 Dec 2024, the pass-on is free of corporate income tax under the conditions of § 50 (1¹), but 7% is withheld from a payment to a natural person.

## Fringe benefits (erisoodustus)

The employer pays income tax and social tax on a grossed-up basis. For a benefit of value `B`:

```
cit_on_benefit          = B * 22/78
gross_benefit           = B + cit_on_benefit
social_tax_on_benefit   = gross_benefit * 0.33
total_employer_cost     = gross_benefit + social_tax_on_benefit
```

Worked example for a €100 fringe benefit:

- Income tax: 100 × 22/78 = €28.21 (Dr 4670 / Cr 2370)
- Gross: 100 + 28.21 = €128.21
- Social tax: 128.21 × 0.33 = €42.31 (Dr 4680 / Cr 2320)
- Total employer cost: €170.52

Declared on **TSD annex 4**, due by the 10th of the following month.

### Company car

| Vehicle age | Benefit per kW per month |
|---|---|
| Up to 5 years | €1.96 |
| Over 5 years | €1.47 |

The benefit value is `kW × rate`; apply the gross-up above to it. The value itself is not a cost entry, only the taxes are booked.

A 150 kW, 3-year-old car: benefit 150 × 1.96 = €294/month. Income tax €82.92, social tax €124.38, so **€207.30 of tax per month**.

### Health and sport

Up to €400 per employee per year is tax-free for the uses listed in § 48 (5⁵), **only if the employer offers it to all employees**. Above this, it is a fringe benefit.

## Representation costs

Income-tax-free limit (§ 49 (4)): **€50 per calendar month + 2% of that month's payments subject to personalised social tax** (wages, board fees and similar).

- The unused part carries forward **within the same calendar year**: recalculate cumulatively from January (§ 49 (5)).
- On the excess, pay 22/78 via **TSD annex 5**.
- Input VAT on receiving guests is not deductible, so the cost is the gross amount. See [vat-rates.md](vat-rates.md#representation-and-staff-catering).

## Gifts and donations

- To organisations on EMTA's list of income-tax-incentive non-profits: tax-free within the calendar year up to **3% of the same year's payments subject to personalised social tax**, OR **10% of the profit of the last financial year ended by 1 January**. The taxpayer picks one limit.
- Advertising gifts with a value up to **€21 excluding VAT**: no income tax. The VAT limit was €10 until the end of 2026, see [vat-rates.md](vat-rates.md#other-vat-changes-from-1-january-2027).
- Other gifts: 22/78 via TSD annex 5.

## Advance payments

None in the standard regime. Tax on distributions is due by the 10th of the month after the distribution, with the **TSD**. Credit institutions pay advance income tax of 18% on quarterly profit; this does not concern an ordinary OÜ.

## Sources

- Income Tax Act: links at the top of this page
- https://www.emta.ee/en/business-client/taxes-and-payment/income-and-social-taxes/taxation-dividends
- https://www.emta.ee/en/business-client/taxes-and-payment/income-and-social-taxes/fringe-benefits
- https://emta.ee/uudised/maksumuudatused-2027-aastal
