# VAT (käibemaks) — 2026 and 2027

Statute: VAT Act (KMS), [version in force until 31 Dec 2026](https://www.riigiteataja.ee/akt/130062026129) and [version from 1 Jan 2027](https://www.riigiteataja.ee/akt/101122026002). Rates, thresholds and KMD line numbers below are the same in both years unless a row says otherwise.

## Rates

| Rate | Scope | Effective from |
|---|---|---|
| **24% standard** | Default for almost all domestic goods and services | 1 Jul 2025 |
| **13% reduced** | Accommodation (with or without breakfast) | 1 Jan 2025 |
| **9% reduced** | Books and study literature, press publications (physical and electronic); listed medicines and sanitary products; medical devices and aids for disabled persons | Press: 1 Jan 2025; books and medicines earlier |
| **0%** | Export of goods, intra-EU supply of goods (B2B), international transport, services whose place of supply is outside Estonia (e.g. B2B services to other member states), certain ships and aircraft | |
| **Exempt** | Financial services, insurance, healthcare, education, certain real-estate transactions (with option to tax) | |

Older rates (22%, 20%, 5%) appear only on credit notes and corrections of older supplies.

## Timeline

- 20% → 22%: 1 Jan 2024
- 22% → 24%: 1 Jul 2025
- Accommodation 9% → 13%: 1 Jan 2025
- Press 5% → 9%: 1 Jan 2025
- Cash-basis payers could apply the old 9% (accommodation) or 5% (press) to supplies invoiced and performed before 1 Jan 2025: ended 31 Dec 2026 (§ 46 (26), (27))

## VAT registration

- **Threshold**: €40,000 of turnover with place of supply in Estonia, counted **from 1 January of the calendar year** (§ 19 (1)). It is not a rolling 12-month test.
- No duty to register if the whole turnover is exempt or 0%-rated. Intra-EU supply of goods is the exception: it counts.
- Apply within **3 working days** of crossing the threshold. Voluntary registration is allowed at any turnover.

**Limited VAT liability** (piiratud maksukohustuslane, § 21), for a business that is not VAT-registered:

- **Services**: receiving a service under § 10 (5) from a foreign business (typically SaaS or advertising) triggers registration **from the first service. There is no threshold.**
- **Goods**: intra-EU acquisitions above €10,000 in the calendar year.
- Apply within 3 working days. Suppliers whose number ends in `EX` (EU small-business scheme) do not trigger it.

## Reverse charge (the recipient self-assesses VAT)

1. **Intra-EU acquisitions of goods** (B2B).
2. **Services from a foreign business** that is not registered in Estonia, under the general B2B rule.
3. **Domestic reverse charge** between Estonian VAT payers (§ 41¹):
   - immovables, where the seller has opted to tax;
   - scrap metal;
   - investment gold, where the seller has opted to tax;
   - precious metal and material containing it;
   - metal products with the CN codes listed in § 41¹ (2) p 5.

The recipient books output VAT (Cr 2310) and, as far as deductible, input VAT (Dr 2314) on the same transaction. For a vendor with an EU country code and a VAT number, Merit does this automatically with the ordinary 24% code (verified live). For non-EU services and § 41¹ goods the posting through the API is untested: check the GL entry after the first one.

## KMD line legend

Lines are the same on the form for periods up to 12/2026 ([form](https://emta.ee/sites/default/files/documents/2025-07/vorm_kmd_2025_07.pdf)) and from 1/2027 ([regulation 19 of 28 Sep 2026](https://www.riigiteataja.ee/akt/102102026019), [form](https://www.riigiteataja.ee/aktilisa/1021/0202/6019/RAM_28092026_m19_lisa1.pdf)).

| Line | Meaning |
|---|---|
| 1 / 1¹ / 1² | Taxable at 24% / 20% / 22% (base). 1¹ and 1² carry credit notes and changes at the old rates |
| 2 / 2¹ / 2² | Taxable at **9% / 5% / 13%** (base) |
| 3 | Taxable at 0%, total |
| 3.1 / 3.1.1 | Intra-EU supply of goods plus services to taxable persons of another member state / of which goods |
| 3.2 / 3.2.1 | Export of goods / of which sold to travellers with VAT refund |
| 4 | **Total VAT, all rates together** |
| 4¹ | **Import VAT payable**, only for companies that EMTA allows to declare import VAT on the KMD |
| 5 | Deductible input VAT, total |
| 5.1 | of which on imports |
| 5.2 | of which on fixed assets |
| 5.3 / 5.4 | of which for cars used 100% for business / partly for business (also enter the number of cars) |
| 6 / 6.1 | Intra-EU acquisition of goods **and services received from taxable persons of another member state**, total / of which goods |
| 7 / 7.1 | Other acquisitions taxed at the recipient (non-EU services, installed goods, triangular purchases, § 41¹ goods) / of which § 41¹ |
| 8 | Exempt supply |
| 9 | Seller's supply under domestic reverse charge (§ 41¹), and goods installed or assembled in another member state |
| 10 / 11 | Adjustments + / adjustments − |
| 12 / 13 | Payable / overpaid = 4 + 4¹ − 5 + 10 − 11 |

- Lines 6 and 7 are informational. The same base **also** goes on line 1, 2 or 2², so that line 4 includes the self-assessed VAT.
- There is no VAT line per rate. The seller's § 41¹ supply goes on line 9, not on line 1.

Example: €500 of services from an EU business gives line 1 +500, line 4 +120, line 5 +120, line 6 +500.

## KMD, KMD INF and VD

- **KMD**: due on the **20th of the following month**. The tax period is the calendar month. Longer periods on request were abolished from 1 Jan 2027.
- **KMD INF**: invoice data per partner, when the partner's invoices in the period total **€1,000 or more excluding VAT**. Sales and purchases are tested separately. Private persons are left out, and so are invoices with only 0% or exempt supply. Same deadline.
- **VD** (intra-EU supplies of goods and services): 20th. Until the end of 2026 a separate report (§ 28); for periods from 1 Jan 2027 the data is part of the VAT return (§ 27 (1⁵)).

### Data-based filing from April 2027

According to [EMTA](https://emta.ee/ariklient/maksud-ja-tasumine/kaibemaks/kaibedeklaratsiooni-ja-aruannete-esitamine), companies then submit transaction data instead of a finished form. EMTA builds the return and the company signs it.

- Four parts replace INF A and B: sales, reverse-charge acquisitions, notional entries, purchases. Invoices under €1,000 per partner and invoices to private persons are still sent as totals.
- Machine-to-machine data is XML (XBRL GL) only; the old XML format stops working. A new-structure CSV can be uploaded in e-MTA during a transition period, and manual entry remains.
- File upload can be tested from March 2027. Confirm the start date and first period at EMTA before relying on them.

## Other VAT changes from 1 January 2027

- Advertising gifts are outside VAT up to **€21** excl. VAT (previously €10), § 4 (2) p 6.
- A seller using OSS taxes at the customer's member state regardless of the €10,000 rule. OSS also covers gas, electricity, heat and cooling supplied through networks.
- A new healthcare exemption was added (§ 16 (1) p 2²): services not already covered by p 2 that a person with relevant higher education or a professional qualification provides to prevent, diagnose or treat an illness, injury or poisoning. Some services that were taxable in 2026 become exempt, so check § 16 for a healthcare client.

Later:

- **1 Jul 2028 (enacted)**: invoices for intra-EU supplies taxed at the buyer must be issued by the 15th of the month after the supply ([§ 37 (2¹)](https://www.riigiteataja.ee/akt/101122026003)).
- **1 Jul 2030 (EU rules)**: mandatory e-invoices and near-real-time reporting for cross-border B2B, per EMTA.
- **Proposed only, not in the 2027 or 2028 Act**: mandatory e-invoicing for all domestic B2B, and removal of the €1,000 INF threshold.

## E-invoicing

[Accounting Act § 7¹](https://www.riigiteataja.ee/akt/111072026150), since 1 Jul 2025:

- A buyer that is marked as an e-invoice recipient in the business register (äriregister) may demand an e-invoice from the seller. This applies to private and public buyers alike.
- The default standard is **EN 16931-1**. Another standard, such as the Estonian EVS 923610, needs the parties' agreement.
- Otherwise the parties agree on the format.
- § 7¹ no longer contains a separate duty for sales to the public sector. Whether procurement rules or the contract require one was not verified: check for each public buyer.

## Passenger cars — the 50% rule

If a car is not used exclusively for business, only **50% of input VAT** is deductible on **buying or leasing the car** and on fuel, repairs and other costs (§ 30 (3)). Report it on lines 5 and 5.4 with the number of cars. Full deduction (line 5.3) requires one of the cases in § 30 (4), such as exclusive business use, taxi or driving school.

Fuel purchase of €120 including 24% VAT:

- Net fuel €96.77; VAT €23.23.
- Deductible: €11.62. Not deductible: €11.61, which becomes part of the cost.
- Dr 4430 car fuel €108.38; Dr 2311 input VAT €11.62; Cr 2110 suppliers €120.00.

## Representation and staff catering

Input VAT on **receiving guests** and on **feeding or accommodating own employees** is **not deductible** (§ 30 (1)). Accommodation on a business trip is the exception (§ 30 (2)). Post the gross amount to the cost account (guests: 4980) and nothing on line 5. The income-tax side is in [corporate-tax.md](corporate-tax.md#representation-costs).

## Cash-basis VAT

See [small-business-schemes.md](small-business-schemes.md#cash-basis-vat-kassapõhine-käibemaksuarvestus).

## Sources

- VAT Act: links at the top of this page
- https://emta.ee/ariklient/maksud-ja-tasumine/kaibemaks/kaibedeklaratsiooni-ja-aruannete-esitamine
- https://emta.ee/uudised/maksumuudatused-2027-aastal
