---
name: merit-aktiva-purchases-payments
description: Use when entering supplier bills or expense claims in Merit Aktiva, sending purchase invoices for approval, recording, correcting or deleting payments of sales or purchase invoices, booking prepayments, settling prepayments or credit notes against invoices, booking bank fees, interest or tax payments straight from the bank, or importing camt.053 bank statements and reconciling bank lines.
metadata:
  last-verified: "2026-12-31"
---

# merit-aktiva-purchases-payments

The AP side of Merit Aktiva — purchase invoices, expense claims, payments, and bank reconciliation.

## When to use

- "Enter this supplier invoice", "post a bill from X".
- "Submit an expense claim", "reimburse employee".
- "Pay invoice X", "record this bank transfer".
- "Book this advance payment", "offset the credit note", "delete that payment".
- "Book the bank fee / interest / tax payment".
- "Import last week's bank statement", "reconcile the bank".

## Pre-flight (every call)

1. Confirm `MERIT_API_ID` / `MERIT_API_KEY` are loaded — see `merit-aktiva-core`.
2. Initialize the per-session caches via `merit-aktiva-masters` (taxes and accounts).
3. Resolve the vendor's `Id` via `getvendors` (or create via `sendvendor`).
4. Give every row an `Item` with `Code` and `Description` (resolve codes via `getitems`), and put the expense account in `GLAccountCode`. Rows without `Item` are untested.
5. Pick the right `TaxId`. For an EU vendor whose card has the `CountryCode` and `VatRegNo`, use the ordinary 24% code: Merit applies the reverse charge itself (verified live, 2026-10). For services from outside the EU no behaviour is verified; check the entries in a trial company first. See `estonian-bookkeeping/references/vat-rates.md` for which purchases are reverse-charged.
6. **Show the payload, wait for user confirmation, then POST.**

## `sendpurchinvoice` happy path

```json
POST /api/v2/sendpurchinvoice
{
  "Vendor": { "Id": "<vendor-guid>" },
  "BillNo": "VEN-INV-2026-A4321",
  "DocDate": "20260508",
  "TransactionDate": "20260508",
  "DueDate": "20260522",
  "CurrencyCode": "EUR",
  "InvoiceRow": [
    {
      "Item": { "Code": "HOSTING", "Description": "Cloud hosting May 2026", "Type": 2 },
      "Quantity": 1,
      "Price": 420.50,
      "GLAccountCode": "4320",
      "TaxId": "<24pct-tax-guid>"
    }
  ],
  "TaxAmount": [{ "TaxId": "<24pct-tax-guid>", "Amount": 100.92 }],
  "TotalAmount": 420.50
}
```

Notes:

- `BillNo` is the **vendor's** invoice number (the number they printed on it), not your own counter. The field name is `BillNo`, not `DocNo`.
- Row-level descriptions go inside the `Item` sub-object (`Item.Description`). There is no standalone `Description` field on `InvoiceRowObject`.
- `GLAccountCode` on the row routes the expense to the right account; without it, default routing applies. Codes here are from the [standard chart](../merit-aktiva-ledger-reports/references/chart-of-accounts.md); check them against the company's own.
- This is a reverse-charge case (German vendor): Merit books D 2314 / C 2310 by itself. Whether the VAT in `TaxAmount` also raises `TotalSum` is **untested**. After posting, read `TotalSum` back with `getpurchorder`; it must equal the €420.50 owed. The [worked example](references/purchase-invoices.md#reverse-charge-purchase-invoice--worked-example) has the trial-company check.

## Expense claim

Add `ExpenseClaim: true` and supply the employee (using a vendor record representing the employee):

```json
{
  "Vendor": { "Id": "<employee-vendor-guid>" },
  "BillNo": "EXP-2026-05-01",
  "DocDate": "20260512",
  "ExpenseClaim": true,
  "InvoiceRow": [
    { "Item": { "Code": "OFFICE", "Description": "Printer paper", "Type": 3 },
      "Quantity": 1, "Price": 12.00,
      "GLAccountCode": "4330", "TaxId": "<24pct-tax-guid>" },
    { "Item": { "Code": "REPR", "Description": "Coffee with client", "Type": 2 },
      "Quantity": 1, "Price": 8.06,
      "GLAccountCode": "4980", "TaxId": "<no-vat-tax-guid>" }
  ],
  "TaxAmount": [
    { "TaxId": "<24pct-tax-guid>", "Amount": 2.88 },
    { "TaxId": "<no-vat-tax-guid>", "Amount": 0 }
  ],
  "TotalAmount": 20.06
}
```

The second line is entertaining guests (account 4980). Its input VAT is not deductible, so the gross amount is the cost and the row carries the no-VAT code. Income tax applies above the monthly limit, see `estonian-bookkeeping/references/corporate-tax.md`.

## Approval queue — `sendpurchorder`

Same payload, lands in the company's approval queue rather than posting directly to the ledger. Use for workflows where a manager must approve before the invoice books:

```
POST /api/v2/sendpurchorder
{ ...same payload as sendpurchinvoice... }
```

> **Note:** The correct endpoint is `sendpurchorder`, **not** `sendpurchinvoiceforapproval`. The latter does not exist in the Merit API.

Once approved in the Merit UI, the invoice posts automatically. Until approved it doesn't affect P&L or AP balances.

Verified gotchas (details in [purchase-invoices.md](references/purchase-invoices.md#verified-behaviour-live-tests-2026-10)):
- Dates **must** be `YYYYMMDD`. ISO `YYYY-MM-DD` gets 200 OK but the dates are silently dropped.
- `CurrencyRate` is ignored; Merit applies its own rate for the document date.
- Queued invoices can't be read, listed or deleted via the API. Keep your own send log.
- Duplicate vendor + `BillNo` is rejected with 400 "Duplicate invoice number." even in the queue.

## Payments

`sendpayment` records a customer's payment of a sales invoice, `sendPaymentV` your payment of a purchase invoice:

```json
POST /api/v2/sendPaymentV
{
  "VendorName": "Beispiel Cloud GmbH",
  "BillNo": "VEN-INV-2026-A4321",
  "PaymentDate": "202605121200",
  "Amount": 420.50,
  "IBAN": "EE382200221020145685",
  "CurrencyCode": "EUR"
}
```

The invoice field is `BillNo` (`InvoiceNo` on `sendpayment`), and the party is given by name, exactly as in Merit.

**Cast-iron rules** (evidence and details in [payments.md](references/payments.md)):

1. **Always send `IBAN`**, matching a payment method configured in Merit. Per the manual, a sales payment without an IBAN is booked to the cash register.
2. **Read before and after.** Take the open amount (`TotalSum - PaidAmount`) from the invoice, never pay more than that, and check `PaidAmount` afterwards. A part payment is documented for sales invoices but untested through `sendpayment`.
3. **Advances are prepayments:** `Banks/{bankId}/PrePayments/ForCustomer|ForVendor/{id}`. Merit does not offset them by itself.
4. **`sendsettlement` offsets** a prepayment or credit note against an invoice. Lines total zero, and both `CustLines` and `VendLines` are always sent.
5. **Bank fees, interest, taxes:** `Banks/{bankId}/ExpensePayments` or `IncomePayments`, straight to an account.
6. **Correct by deleting:** `POST /api/v2/deletepayment/{paymentId}`, then post the right payment. An opposite-direction payment is not possible.
7. **One bank line, one booking.** Never post a payment for a line that also sits in the statement import.
8. **No blind retries.** After a timeout or 5xx, look the payment up first.

## Bank statement import

```
POST /api/v2/sendcamt53
Content-Type: application/xml (or text/xml)

<?xml version="1.0" encoding="UTF-8"?>
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:camt.053.001.02">
  ...camt.053 XML content...
</Document>
```

> **Note:** The endpoint is `sendcamt53` (not `sendbankstatement`). The body is **raw XML**, not a JSON object. Do not base64-encode or wrap in JSON.

The XML must be **ISO 20022 camt.053** (schema versions 001.02 or 001.10). Download it from the bank's online business banking under "Statements / Pangaväljavõtted".

The import creates **unconfirmed** lines. Merit links a line to an invoice by **viitenumber** (`RefNo`); no other rule is verified. A line becomes a payment only when it is confirmed in Merit ("Kinnita", or automatic confirmation of linked lines). Read the unconfirmed lines with `GET /api/v2/PaymentImports`; confirmed ones appear in `getpayments`.

## Confirmation guardrail

Show the payload, summarise:

> Will post purchase invoice **VEN-INV-2026-A4321** from **Beispiel Cloud GmbH** dated **2026-05-08**, due **2026-05-22**. Cloud hosting €420.50 net, EU reverse-charge VAT 24% €100.92 booked as both output and input VAT. Payable to the vendor: €420.50.

Wait for explicit confirmation before POST.

For bank statement imports, show the count of lines and the date range, then confirm. Every payment posted for a leftover line needs its own confirmation, after the check in [One bank line, one booking](references/bank-statement-import.md#one-bank-line-one-booking).

## When to read each reference

- [purchase-invoices.md](references/purchase-invoices.md) — full `sendpurchinvoice` schema, reverse-charge bookings, approval queue mechanics (`sendpurchorder`).
- [payments.md](references/payments.md) — all payment calls with evidence levels: invoice and offer payments, partial payments, prepayments, settlements, bank income/expense postings, listing, deletion.
- [bank-statement-import.md](references/bank-statement-import.md) — `sendcamt53` raw-XML format, confirming lines, `PaymentImports`, avoiding double booking, direct bank connection.

## Cross-references

- For auth and conventions: `merit-aktiva-core`.
- For resolving vendor / item / TaxId, and for departments and dimensions: `merit-aktiva-masters`.
- For which VAT code applies (reverse charge, etc.): `estonian-bookkeeping`.
- For the purchase report and the balance sheet: `merit-aktiva-ledger-reports`. The API has no vendor-debt aging report; list open bills with `getpurchorders` and `UnPaid: true`.
