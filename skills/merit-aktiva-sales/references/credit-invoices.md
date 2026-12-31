# Credit invoices

An issued sales invoice is corrected with a **credit invoice** (kreeditarve), or by cancelling it, not by editing it. Merit Aktiva has no `updateinvoice` endpoint.

## The pattern

Use `sendinvoice` (v2) with `AccountingDoc: 5`. The rows mirror the original invoice but with **negative quantities**, so the net effect reverses the original posting. Prices stay positive.

`POST /api/v2/sendinvoice`

```json
{
  "Customer": { "Id": "<same-customer-guid-as-original>" },
  "InvoiceNo": "2026-0042-C1",
  "AccountingDoc": 5,
  "DocDate": "20260618",
  "DueDate": "20260618",
  "InvoiceRow": [
    {
      "Item": { "Code": "CONSULT-HR", "Description": "Consulting (May) - credited", "Type": 2 },
      "Quantity": -8,
      "Price": 100.00,
      "TaxId": "<tax-guid-of-the-original-row>"
    }
  ],
  "TaxAmount": [{ "TaxId": "<tax-guid-of-the-original-row>", "Amount": -192.00 }],
  "TotalAmount": -800.00,
  "Hcomment": "Credit invoice for 2026-0042 — service was not delivered."
}
```

Notes:

- **Signs.** Negative `Quantity`, `TotalAmount` and `TaxAmount` together with `AccountingDoc: 5` were accepted in a live company (2026). The manual's own example shows a positive `TaxAmount` on a credit; follow the live-verified form.
- **`AccountingDoc: 5`** is the documented code for a credit invoice. The manual's credit example omits it; whether Merit then still treats the document as a credit is untested, so always send it.
- **Discount.** If the original row had a discount, send `DiscountAmount` as a **negative** value too (`DiscountPct` stays positive).
- **VAT rate.** Credit at the rate of the original invoice, using the original row's `TaxId` (from `getinvoice` → `Lines[].TaxId`). A sale made at 22% or 20% is credited at 22% or 20%, not 24%. If that code is inactive now, stop and ask the user before posting; do not switch to another code.
- **`InvoiceNo`** must still be unique. Convention: append `-C1`, `-C2`, etc. to the original invoice number, OR use a separate credit-invoice number series.
- **`TransactionDate`**: leave it out, so it equals the credit's `DocDate`. It decides both the ledger date and the VAT return, so **do not backdate it** to the original supply date.
- **`Hcomment`** should reference the original invoice number. It is text only: it does not link the documents in Merit.

## Closing the original invoice

A credit invoice sent through the API does not offset its invoice (verified live): both stay open, with `Paid: false` and `PaidAmount: 0`, until they are settled against each other. Offset them with `sendsettlement`, where the sales invoice amount is positive, the credit invoice amount negative, and the lines add up to zero. See [payments.md](../../merit-aktiva-purchases-payments/references/payments.md).

## The stock-item gotcha

For credit invoices of **stock items (`Type: 1`)**, you **must** supply `ItemCostAmount` on each row. Without it, the API returns a misleading "internal error" 500.

```json
{
  "Item": { "Code": "WIDGET-A", "Description": "Widget A", "Type": 1 },
  "Quantity": -3,
  "Price": 50.00,
  "TaxId": "<tax-guid-of-the-original-row>",
  "ItemCostAmount": 28.00,
  "LocationCode": "TLN"
}
```

Take the value from `ItemCostAmount` on the original invoice's row (`POST /api/v2/getinvoice` with `{ "Id": "<invoice-guid>" }`).

The manual does not say whether this is the cost of the whole row or of one unit. Its type (decimal 18.2, an amount, not a price) suggests the **row total**, but this is untested, as is the sign it needs on a credit. So:

- Do not fill it from `getitems.ItemUnitCost` without converting, since that is a unit cost.
- Before relying on it, credit a row with quantity above 1 in a trial company and compare the inventory and cost-of-goods entries with the original sale.

Set `LocationCode` to the warehouse the goods return to when the company has several.

## Partial credits

Credit only part of the original invoice by reducing the quantity on the credit. Example: original 8h consulting, credit 2h:

```json
{
  "Item": { "Code": "CONSULT-HR", "Description": "Consulting (May) - partial credit", "Type": 2 },
  "Quantity": -2,
  "Price": 100.00,
  "TaxId": "<tax-guid-of-the-original-row>"
}
```

## Customer payment already made?

If the original invoice was paid before the credit was issued, the credit invoice leaves the customer with a **credit balance**. Either:

- Offset it against another open invoice of the same customer with `sendsettlement`.
- Refund it from the bank. How to record the outgoing refund against a credit invoice through the API is not documented; the simplest route is to match the bank line in the Merit UI. See `merit-aktiva-purchases-payments`.

## KMD impact

Both seller and buyer report a credit invoice in the return for the period in which it is **issued** (VAT Act § 29 (7), the same in the 2026 and 2027 versions), not in the period of the original sale:

- The base goes down on the line of the **original rate**: line 1 for 24%, 1² for 22%, 1¹ for 20%, line 2 for 9%, 2² for 13%.
- Line 4 (total VAT for all rates) goes down by the credit's VAT.
- The return for the original period stays as filed. A corrected KMD is for actual errors in a return, not for credit invoices.

A credit given because the customer did not pay is outside this rule; bad debts have their own conditions in § 29. Consult `estonian-bookkeeping`.

## When NOT to use a credit invoice

- Pure typo correction with no financial change (e.g. the customer's address): edit the invoice in the Merit UI.
- Wrong `InvoiceNo` or date, noticed before the invoice reached the customer and before the KMD was filed: `deleteinvoice` + `sendinvoice`. Otherwise credit and reissue.
- Merit's UI refuses a credit invoice from a fixed-asset sale; handle those with an accountant.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-credit-invoice/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/get-invoice-details/
- https://support.merit.ee/et/articles/324779-muugiarve-koostamine-merit-aktivas
- https://support.merit.ee/et/articles/367608-laokaubale-kreeditarve-koostamine
- VAT Act: https://www.riigiteataja.ee/akt/130062026129 (until 31 Dec 2026), https://www.riigiteataja.ee/akt/101122026002 (from 1 Jan 2027)
