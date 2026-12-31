# Example — Post an EU acquisition with reverse charge

**Scenario**: Post a purchase invoice from a German cloud provider (Beispiel Cloud GmbH, a fictional VAT-registered company) for €500 of cloud hosting. Intra-EU B2B service → reverse charge applies.

**Skills used**: `merit-aktiva-core`, `merit-aktiva-masters`, `merit-aktiva-purchases-payments`, `estonian-bookkeeping`.

---

## Step 1 — Pre-flight

Env vars set. Tax list and chart of accounts loaded through `merit-aktiva-masters`.

- **Company is VAT-registered.** If it is not, Merit adds the VAT to the cost. A company without VAT registration that buys such a service must register as a limited VAT payer from the first service, so stop and tell the user.
- **Tax code**: the ordinary active, local 24% row. Merit applies the reverse charge by itself when the vendor has an EU `CountryCode` and a `VatRegNo` (verified live). Select it by name, rate, `NonActive = false` and `CountryId = 0`. If zero or several rows fit, ask. Cache as `vat24_id`.
- **Accounts**: 4320 (IT teenused, arvutitarvikud) for hosting. Confirm that the company's chart has it.
- **Item**: a service item that exists in the company database, here `HOSTING`. The manual marks `Item.Code` and `Item.Description` as required.

## Step 2 — Resolve vendor

```
POST /api/v1/getvendors    body: {"VatRegNo": "DE123456789"}
```

The id is in `VendorId`. Check that the card has `CountryCode: "DE"` and the VAT number: without them the reverse charge will not work.

If not found, create:

```json
POST /api/v2/sendvendor
{
  "Name": "Beispiel Cloud GmbH",
  "RegNo": "HRB 12345",
  "VatRegNo": "DE123456789",
  "VatAccountable": true,
  "VendorType": 1,
  "CountryCode": "DE",
  "Address": "Musterstr. 1",
  "City": "Berlin",
  "PostalCode": "10115",
  "Email": "billing@example.com",
  "CurrencyCode": "EUR",
  "PaymentDeadLine": 14,
  "BankAccount": "DE89370400440532013000",
  "SWIFT_BIC": "COBADEFFXXX"
}
```

Take the bank account from the vendor's invoice and confirm it with the user before the POST. The response gives `Id` and `Name`.

## Step 3 — Build the purchase invoice payload

```json
{
  "Vendor": { "Id": "<vendor-guid>" },
  "BillNo": "DE-2026-INV-7788",
  "DocDate": "20260508",
  "TransactionDate": "20260508",
  "DueDate": "20260522",
  "CurrencyCode": "EUR",
  "InvoiceRow": [
    {
      "Item": { "Code": "HOSTING", "Description": "Cloud hosting May 2026", "Type": 2 },
      "Quantity": 1,
      "Price": 500.00,
      "GLAccountCode": "4320",
      "TaxId": "<vat24_id>"
    }
  ],
  "TaxAmount": [
    { "TaxId": "<vat24_id>", "Amount": 120.00 }
  ],
  "TotalAmount": 500.00
}
```

Notes:

- `BillNo` is the **vendor's** invoice number, not your own counter.
- The row description goes inside `Item`. There is no `Description` field on the row itself.
- If the item has a unit of measure in Merit, add `Item.UOMName`.
- `Price` and `TotalAmount` are net. The vendor charges no VAT, and the invoice should say "Reverse charge".
- `TaxAmount` is required. €120.00 is the self-assessed 24% on €500. The manual does not say what to send for a reverse charge, so this value is untested: step 6 checks the result.

## Step 4 — Show payload, confirm

> Will post purchase invoice **DE-2026-INV-7788** from **Beispiel Cloud GmbH** (DE123456789) dated **2026-05-08**, due **2026-05-22**.
> Cloud hosting €500.00 net, account 4320.
> EU reverse charge: €120.00 output VAT and €120.00 input VAT (net VAT = 0).
> **Payable to vendor: €500.00.**

Wait for "yes".

## Step 5 — POST

```
POST /api/v2/sendpurchinvoice    body: <payload above>
```

Response:

```json
{ "VendorId": "<guid>", "BillId": "<guid>", "BillNo": "DE-2026-INV-7788", "RefNo": "...", "BatcInfo": {} }
```

If the call times out, look the invoice up with `getpurchorders` before sending again.

## Step 6 — Check what Merit posted

Expected GL entry:

| Account | Debit | Credit |
|---|---|---|
| 4320 IT teenused, arvutitarvikud | €500.00 | |
| 2314 Pöördkäibemaks (input side) | €120.00 | |
| 2110 Võlad tarnijatele | | €500.00 |
| 2310 Müügi käibemaks (output side) | | €120.00 |

Verify both:

1. `POST /api/v2/getpurchorder {"Id": "<BillId>", "SkipAttachment": true}` → `TotalSum` must be **500.00**. If it is 620.00, the VAT was added to the debt: tell the user, and after their confirmation delete the invoice, resend it with `"Amount": 0` in `TaxAmount` and check again. Do not pay before this is right.
2. `POST /api/v1/getglbatchesfull {"PeriodStart": "20260508", "PeriodEnd": "20260508", "WithLines": 1}` → the invoice's entry has Dr 2314 and Cr 2310.

## Step 7 — Pay the vendor (later)

When the bank transfer goes out:

```json
POST /api/v2/sendPaymentV
{
  "BankId": "<bank-guid>",
  "IBAN": "<the company's own IBAN>",
  "VendorName": "Beispiel Cloud GmbH",
  "BillNo": "DE-2026-INV-7788",
  "PaymentDate": "202605201200",
  "Amount": 500.00,
  "CurrencyCode": "EUR"
}
```

- `BankId` and `IBAN` identify the **company's** bank account, from Merit's bank list.
- `PaymentDate` is documented as `YYYYmmddHHii` for `sendPaymentV`. See [Dates](../skills/merit-aktiva-purchases-payments/references/payments.md#dates).
- If the company imports bank statements, do not also post the payment here, or it may be booked twice.

Confirm the payload, then post.

## KMD impact (May 2026)

| Line | Change |
|---|---|
| 1 — taxable at 24% (base) | +€500.00 |
| 4 — total VAT | +€120.00 |
| 5 — input VAT | +€120.00 |
| 6 — EU acquisitions, goods and services | +€500.00 |

Line 6.1 is for goods only, so it stays unchanged. Net VAT payable: €0, provided that the service is used fully for taxable supplies. Otherwise only the deductible part goes on line 5. The lines are the same in 2027.

## Common variations

### Intra-EU goods purchase (not services)

Same tax code and entry; the debit goes to 1340 (goods for resale) or a cost account. The base goes on lines 1, 6 **and 6.1**. When goods and a related service are on the same invoice, Merit declares the service together with the goods.

### Non-EU services (e.g. from a US supplier)

The base goes on lines 1 and **7** instead of 6. Whether Merit applies the reverse charge automatically to a non-EU vendor through the API is untested. Post the first invoice only after the user has confirmed the tax code, and check the GL entry as in step 6.

### Vendor charged VAT by mistake

If the EU vendor charged its own country's VAT on a service that falls under reverse charge, ask for a credit note and a new invoice. Foreign VAT is never input VAT on the KMD. Do not post it to 2311.

## Cross-references

- [Transaction cheatsheet](../skills/estonian-bookkeeping/SKILL.md#transaction--account--kmd-line-cheatsheet), rows 3 (goods), 4 (EU services) and 5 (non-EU services)
- [KMD line legend](../skills/estonian-bookkeeping/references/vat-rates.md#kmd-line-legend)
- [Purchase invoice schema](../skills/merit-aktiva-purchases-payments/references/purchase-invoices.md)
- [Vendor schema](../skills/merit-aktiva-masters/references/vendors.md)
