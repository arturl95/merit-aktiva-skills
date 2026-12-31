# Estonian filing deadlines — 2026 and 2027

## Monthly cycle

| Day | Return | What |
|---|---|---|
| **10th** | **TSD** | PIT withheld, social tax, unemployment insurance, II pillar, fringe benefits (annex 4), gifts and representation (annex 5), dividends (annex 7) |
| **14th** | **Intrastat** | **Dispatches** of goods to other member states only, if over the annual threshold (€325,000 in 2026; the 2027 value was not verified, see [stat.ee](https://www.stat.ee/en/intrastat)) |
| **20th** | **KMD** + **KMD INF** | VAT return + invoice data for partners whose invoices total €1,000 or more excl. VAT in the period |
| **20th** | **VD / VDP** | Intra-EU supplies of goods and services. A separate report for periods up to 12/2026, part of the VAT return for periods from 1/2027 |

All for the previous calendar month. Payment is due on the same day as the return.

If a tax deadline falls on a weekend or public holiday, it moves to the next working day.

| Moved dates | 2026 | 2027 |
|---|---|---|
| TSD (10th) | 12 Jan, 11 May, 12 Oct | 11 Jan, 12 Apr, 12 Jul, 11 Oct |
| KMD (20th) | 22 Jun, 21 Aug, 21 Sep, 21 Dec | 22 Feb, 22 Mar, 21 Jun, 23 Aug, 22 Nov |

From April 2027 VAT data is filed in a new, data-based way. The due day stays the 20th. See [vat-rates.md](vat-rates.md#data-based-filing-from-april-2027).

## Other periods

| Period | Return | Deadline |
|---|---|---|
| Quarterly | **OSS** — distance sales of goods and other B2C services in other member states | End of the month after the quarter |
| Monthly | **IOSS** — distance sales of imported goods, consignments up to €150, for sellers in the scheme | End of the next month |
| Annual (financial year) | **Majandusaasta aruanne** (annual report) | **6 months** after year-end (30 June for a calendar year) |
| Annual | **Form A**, natural persons | 30 April |
| Annual | **Form E**, FIE and other business income of individuals | 30 April |

## Public holidays

1 Jan, 24 Feb, Good Friday, Easter Sunday, 1 May, Pentecost, 23 Jun, 24 Jun, 20 Aug, 24–26 Dec.

| Moving holiday | 2026 | 2027 |
|---|---|---|
| Good Friday | 3 Apr | 26 Mar |
| Easter Sunday | 5 Apr | 28 Mar |
| Pentecost | 24 May | 16 May |

## Late filing and payment

- Late payment: interest of 0.06% per day (about 21.9% a year) from the original due date.
- Late filing: EMTA can set a penalty payment to enforce the return. File a late return at once instead of waiting for a reminder.

## Excise

Periodic returns are due on the **20th** of the following month; an occasional consignee has a shorter deadline (5th day). Only relevant to businesses that deal in excise goods.

| Goods | 2026 | 2027 |
|---|---|---|
| Alcohol, tobacco | +10% on 1 Jan 2026 | +5% on 1 Jan 2027 |
| Petrol, per 1,000 l | €591 | €652 from 1 May 2027 (planned) |
| Diesel, per 1,000 l | €428 | €493 from 1 May 2027 (planned) |
| Electricity, per MWh | €2.10 | €4.47 from 1 May 2027 (planned) |

The fuel and electricity increase planned for May 2026 was cancelled. EMTA describes the May 2027 increase as planned, so check it again in April 2027.

## Recommended monthly workflow

For a typical small Estonian OÜ:

1. **By month-end** — all invoices and bank statements are in Merit Aktiva.
2. **By the 5th** — reconcile bank, payroll and open documents.
3. **By the 9th** — finalise TSD figures (PIT, social tax, UI, II pillar, fringe benefits).
4. **10th** — file the TSD in e-MTA and pay.
5. **By the 19th** — reconcile VAT and INF.
6. **20th** — file the KMD and pay. It can be sent from Merit's user interface or entered in e-MTA; Merit's API has no KMD endpoint. For periods up to 12/2026, file the VD as well.
7. **Within 6 months of year-end** — file the annual report in the business register.

## Sources

- https://emta.ee/ariklient/maksud-ja-tasumine/kaibemaks/kaibedeklaratsiooni-ja-aruannete-esitamine
- https://emta.ee/ariklient/maksud-ja-tasumine/kaibemaks/e-kaubanduse-ja-teenuste-erikorrad
- https://emta.ee/ariklient/maksud-ja-tasumine/aktsiisid/aktsiisideklaratsioonide-esitamine
- https://emta.ee/uudised/maksumuudatused-2027-aastal
- https://www.stat.ee/en/intrastat
