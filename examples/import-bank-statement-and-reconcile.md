# Example — Import a bank statement and reconcile

**Scenario**: It's the start of a new week. Download last week's camt.053 from Swedbank and import it to Merit. 27 transactions; expect most to be linked via viitenumber, then handle the rest one by one.

**Skills used**: `merit-aktiva-core`, `merit-aktiva-purchases-payments`, `merit-aktiva-masters`.

**The rule that shapes every step**: one bank line gets one booking. A line is either finished in Merit (linked and confirmed), or removed from the import and posted through the API. Never both.

---

## Step 1 — Get the file and the bank

User exports from Swedbank Internetbank → Statements → Format: ISO XML (camt.053) for **2026-05-05 to 2026-05-11**. Save as `stmt-2026-05-w19.xml`.

Read the IBAN, period, line count and closing balance from the XML. Then find the bank in Merit:

```
GET /api/v2/banks
```

Take the `BankId` of the row whose `IBANCode` and `CurrencyCode` match the file. No match, or more than one: stop and ask.

## Step 2 — Check that the period is not in Merit already

```
GET  /api/v2/PaymentImports?bankId=<bank-guid>&bookingDateFrom=2026-05-05&bookingDateTo=2026-05-11&withLines=true
POST /api/v2/getpayments      { "PeriodStart": "20260505", "PeriodEnd": "20260511", "BankId": "<bank-guid>", "DateType": 0 }
```

The first call shows unconfirmed bank lines, the second confirmed and hand-entered payments. If either returns lines that are also in the file, stop and show them to the user. Whether Merit skips duplicates on a second import is untested.

## Step 3 — Show the summary before posting

> About to import bank statement **stmt-2026-05-w19.xml** for account `EE382200221020145685`, period 2026-05-05 to 2026-05-11, 27 lines. Nothing from this period is in Merit yet. Confirm import?

Wait for "yes".

## Step 4 — POST

Send the raw camt.053 XML as the request body (`Content-Type: application/xml`):

```
POST /api/v2/sendcamt53
<body: raw contents of stmt-2026-05-w19.xml>
```

Response is a plain-text Estonian string:

```
Imporditi 27 makserida (ridu kokku 27).
```

This counts imported rows. It does **not** say how many were matched, and nothing is booked yet: all 27 lines are unconfirmed.

After a timeout, do not send the file again. Repeat the `PaymentImports` call from step 2 to see whether the lines arrived.

## Step 5 — Confirm the linked lines in Merit

Confirming is a step in the web interface; the API has no call for it. Ask the user to open Maksed → Panga väljavõtte import, check the linked (green) lines and press "Kinnita". If "Kinnita automaatselt seotud maksed" is on for this bank, linked lines are confirmed without this.

## Step 6 — List what is left

Repeat the `PaymentImports` call from step 2. Confirmed lines have disappeared, so the result is the open list. Here 21 lines were confirmed and 6 remain:

| # | Date | Direction | Amount | Counterparty | Description |
|---|---|---|---|---|---|
| 1 | 2026-05-06 | CRDT | 100.00 | John Doe | "Advance for June work" |
| 2 | 2026-05-08 | CRDT | 992.00 | Acme OÜ | "Inv 2026-0042" — forgot viitenumber |
| 3 | 2026-05-09 | DBIT | 75.50 | OÜ Logistika Pluss | "Transport invoice" |
| 4 | 2026-05-10 | DBIT | 50.00 | (employee) | Reimbursement |
| 5 | 2026-05-11 | DBIT | 2.40 | Swedbank | Monthly account fee |
| 6 | 2026-05-11 | CRDT | 12.50 | (unknown) | (empty) |

Take the direction from the XML (`CdtDbtInd`). Keep `AccServiceRRef` for each line: it is the bank's own reference and identifies the line in later steps.

## Step 7 — Propose matches

Read the open documents, in windows of at most 3 months:

```
POST /api/v2/getinvoices      { "PeriodStart": "20260301", "PeriodEnd": "20260511", "UnPaid": true, "DateType": 0 }
POST /api/v2/getpurchorders   { "PeriodStart": "20260301", "PeriodEnd": "20260511", "UnPaid": true, "DateType": 0 }
```

Repeat with earlier windows if older invoices can be open. Compare the bank amount with `TotalSum - PaidAmount`, and the counterparty with the document's name.

| # | Match | Proposed booking |
|---|---|---|
| 1 | No open invoice; John Doe is a customer | Customer prepayment, settled when the invoice exists |
| 2 | Invoice 2026-0042, open 992.00 | Payment of the sales invoice |
| 3 | Purchase invoice LP-456, open 75.50 | Payment of the purchase invoice |
| 4 | No document | Get the receipts, enter an expense claim, then pay it |
| 5 | No document needed | Bank expense, account 4340 |
| 6 | Unknown | Leave unconfirmed until someone identifies it |

Show this table and ask the user to approve or correct each line. Do nothing for a line that is not explicitly approved.

## Step 8 — Book the approved lines

**Default route: in Merit.** Lines 1–5 are already in the import, so the simplest safe way is for the user to link each one there (invoice, prepayment, or expense account) and confirm it. Then nothing is posted through the API, and the example continues at step 9.

**API route.** Use this only when the user wants the bookings made through the API. For each approved line:

1. The user removes the line from the import in Merit, **without confirming it**. If it cannot be removed, use the default route.
2. Repeat both calls from step 2. The line's `AccServiceRRef` must be gone from `PaymentImports`, **and** `getpayments` must not show a payment with its date, amount and counterparty. If it does, the line was confirmed, not removed: it is booked, so stop.
3. Show the payload, get "yes", post it once.

Line 2, the customer's payment:

```json
POST /api/v2/sendpayment
{
  "CustomerName": "Acme OÜ",
  "InvoiceNo": "2026-0042",
  "PaymentDate": "20260508",
  "Amount": 992.00,
  "IBAN": "EE382200221020145685",
  "CurrencyCode": "EUR"
}
```

`IBAN` is the company's own account. Without it the payment lands in the cash register.

Line 3, the purchase invoice:

```json
POST /api/v2/sendPaymentV
{
  "VendorName": "OÜ Logistika Pluss",
  "BillNo": "LP-456",
  "PaymentDate": "202605091200",
  "Amount": 75.50,
  "IBAN": "EE382200221020145685",
  "CurrencyCode": "EUR"
}
```

Line 1, the advance (per the reference manual, untested for customers):

```json
POST /api/v2/Banks/{bankId}/PrePayments/ForCustomer/{customerId}
{
  "Description": "Advance for June work",
  "DocumentNumber": "ADV-2026-05-06-1",
  "CurrencyCode": "EUR",
  "DocumentDate": "2026-05-06",
  "Amount": 100.00
}
```

When the invoice is issued, offset the two with `sendsettlement`.

Line 5, the bank fee (per the reference manual, untested):

```json
POST /api/v2/Banks/{bankId}/ExpensePayments
{
  "DocumentDate": "2026-05-11",
  "CurrencyCode": "EUR",
  "DocumentNumber": "FEE-2026-05-11",
  "Description": "Monthly account fee",
  "Lines": [
    {
      "AccountCode": "4340",
      "Quantity": 1,
      "Price": 2.40,
      "Amount": 2.40,
      "Description": "Monthly account fee",
      "TaxId": "<no-vat-tax-guid>"
    }
  ]
}
```

Interest received goes the same way through `IncomePayments`, account 6050. Check both account codes in the company's own chart. Do not use `sendglbatch` for these: it is a journal entry, not a bank document.

Line 4, the reimbursement: collect the receipts, post `sendpurchinvoice` with `ExpenseClaim: true`, and then book the bank line against that claim by either route. Until the receipts arrive, the line stays unconfirmed.

Line 6, the unknown €12.50: leave it unconfirmed and ask the bank or the payer. Do not guess an account.

## Step 9 — Verify the final state

1. `PaymentImports` for the period returns only the lines deliberately left open (here line 6, and line 4 while receipts are missing).
2. `getpayments` for the period and bank shows each booked customer and vendor line **exactly once**. Compare date, amount and counterparty with the XML.
3. For fees booked through the API, `GET /api/v2/Banks/{bankId}/ExpensePayments?docDateFrom=2026-05-05&docDateTo=2026-05-11` shows each `DocumentNumber` once.
4. The paid invoices show the expected `PaidAmount` in `getinvoice` / `getpurchorder`.
5. The bank account's balance in Merit equals the statement's closing balance, adjusted for the open lines. With only line 6 open, Merit is €12.50 lower.

Report the open lines to the user by name. Do not call the week reconciled while any remain.

## Common pitfalls

- **Booking twice**: posting `sendpayment` while the same line waits in the import. When someone confirms the line later, the money is in the books twice.
- **Importing twice**: check step 2 every time, also when a direct bank connection is on, because it fetches the same lines.
- **Reading the import response as a match count**: it only counts rows.
- **Wrong payment posted**: `POST /api/v2/deletepayment/{paymentId}`, then post the right one. There is no opposite-direction payment.

## Cross-references

- Import, confirmation and the one-booking rule → [bank-statement-import.md](../skills/merit-aktiva-purchases-payments/references/bank-statement-import.md).
- Payment endpoints → [payments.md](../skills/merit-aktiva-purchases-payments/references/payments.md).
- Expense claims → [merit-aktiva-purchases-payments](../skills/merit-aktiva-purchases-payments/SKILL.md#expense-claim).
- Customer/vendor lookup → `merit-aktiva-masters`.
