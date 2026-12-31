# E-invoicing

Creating an invoice and sending it as an e-invoice are two separate calls.

## How it works

1. The company activates sending in the Merit UI: **Seadistused → E-arvete jm integratsioonide seadistus**. Sending between Merit Aktiva users is free; for other receivers the company picks an operator (Telema or Finbite; Apix for Finland).
2. `POST /api/v2/sendinvoice` creates the invoice. The response field `EInvReceiver` (bool) should tell whether the customer can receive e-invoices; the manual lists it without a description.
3. `POST /api/v2/sendinvoiceaseinv` sends the invoice as an e-invoice.
4. Check `EInvSent` and `EInvSentDate` on the `getinvoices` row. `1901-01-01T00:00:00` means not sent.

Do not assume that `sendinvoice` alone delivers an e-invoice: nothing in the manual says so, and in the UI sending is a separate click.

## `POST /api/v2/sendinvoiceaseinv`

```json
{ "Id": "<invoice-guid>" }
```

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | yes | `InvoiceId` from `sendinvoice` = `SIHId` from `getinvoices`. One invoice per call |
| `DelivNote` | bool | no | `true` = without prices |

- Success: `OK`.
- `api-noeinv`: the receiver cannot take e-invoices. Tell the user and offer email or PDF.
- After a timeout, check `EInvSent` before sending again.

Per the reference manual, untested.

## `EInvOperator` — two different code lists

**On the customer card and in invoice payloads (what you write):**

| Value | Meaning per the manual |
|---|---|
| 1 | Does not exist (no e-invoice) |
| 2 | E-invoices to the **bank** through Omniva |
| 3 | Bank, full-extent e-invoice |
| 4 | Bank, limited-extent e-invoice |

Values 2–4 are routes to the customer's internet bank, not business-to-business networks. For a business customer do not set 2 to "turn on" e-invoicing; the operator is a company-level setting and the receiver's capability comes from the register.

**In `getinvoices` and `getinvoice` results (what you read):** 0 none, 1 Omniva/Finbite, 3 Merit, 4 Apix, 5 Telema.

Never copy a value from an invoice result to a customer card.

## Customer-side identifiers

| Field | Use |
|---|---|
| `RegNo` | Identifies an Estonian business receiver; always fill it |
| `GLNCode` | Global Location Number. The manual says string(10) on customers and invoices and string(14) on offers, while a real GLN has 13 digits; which length is accepted is untested. Write it, then read it back with `getcustomers` |
| `PartyCode` | Party code, string(20) |
| `ApixEInv` | E-invoice address of a **Finnish** customer (*verkkolaskuosoite*), used with Apix |
| `BankAccount`, `EInvPaymId` | Bank-channel e-invoices (2–4) |
| `ContractNo` (on the invoice) | Contract number for the e-invoice; some public bodies require it |

## Who may demand an e-invoice

Accounting Act § 7¹, in force since 1 Jul 2025 (https://www.riigiteataja.ee/akt/111072026150):

- A buyer marked as an **e-invoice recipient in the business register** (äriregister) may demand an e-invoice from the seller. This applies to private and public buyers alike.
- An e-invoice is presumed to be in order when it follows the European standard **EN 16931-1**. The parties may agree on another standard, such as the Estonian EVS 923610.
- § 7¹ has no separate duty for sales to the public sector any more. Procurement law and the contract may still require an e-invoice (not checked here), so for a public buyer treat it as required unless they say otherwise.

Whether a company is marked as a recipient can be seen on its card at https://ariregister.rik.ee/.

`sendinvoice` succeeds even when the buyer expects an e-invoice, so check after posting: if the buyer demands one and `sendinvoiceaseinv` answers `api-noeinv`, tell the user.

## Inbound e-invoices

E-invoices received from suppliers land in **Ost → Kinnitamata ostuarved** (unconfirmed purchase invoices) for approval in the UI. The purchase-invoice list `getpurchorders` returns confirmed invoices only; whether the queue can be read through the API is not settled. To push an e-invoice XML into the same queue yourself, use `sendpurchorderxml`. Both are covered in [purchase-invoices.md](../../merit-aktiva-purchases-payments/references/purchase-invoices.md).

To create a **sales** invoice from an e-invoice XML, see `sendinvoicexml` in [offers-and-recurring.md](offers-and-recurring.md#sendinvoicexml--sales-invoice-from-e-invoice-xml).

## Source

- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/send-sales-invoice-by-einvoice/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/get-list-of-invoices/
- https://api.merit.ee/connecting-robots/reference-manual/customers/create-customer/
- https://support.merit.ee/et/articles/367622-e-arvete-jm-integratsioonide-seadistus
- https://support.merit.ee/et/articles/496472-e-arvete-operaator-soomes-finago-apix
- https://support.merit.ee/et/articles/518818-kas-aktivast-saab-saata-ja-vastu-votta-e-arveid
