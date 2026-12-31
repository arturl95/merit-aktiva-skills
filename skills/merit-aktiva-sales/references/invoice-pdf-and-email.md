# Invoice PDFs and email delivery

## `POST /api/v2/getsalesinvpdf` — fetch an invoice PDF

Request:

```json
{ "Id": "<invoice-guid>" }
```

`Id` is the `InvoiceId` returned by `sendinvoice`, or `SIHId` from `getinvoices`. Optional field: `DelivNote` (bool) — if `true`, returns the invoice without prices (delivery note layout). Looking up by `InvoiceNo` is not documented.

Response:

```json
{ "FileName": "Müügiarve 2026-0042.pdf", "FileContent": "<base64-PDF>" }
```

Decode `FileContent` to get the PDF bytes. The PDF is rendered on demand. `getinvoice` with `AddAttachment: true` is not a substitute: it returns only a file that somebody attached to the invoice.

Typical use cases:

- Forward to the customer outside the e-invoice channel.
- Archive in a document management system.
- Attach to an audit trail.

## `POST /api/v2/sendinvoicebyemail` — email an invoice

```json
{ "Id": "<invoice-guid>", "DelivNote": false }
```

| Field | Type | Req | Notes |
|---|---|---|---|
| `Id` | GUID | yes | One invoice per call |
| `DelivNote` | bool | no | `true` = without prices |

These are the only documented fields. **Do not send a recipient, CC, subject or body**: Merit ignores unknown fields without a warning, so the mail could go to another address than the one you showed the user. The recipient is the `Email` on the customer card. To change it, call `POST /api/v1/updatecustomer` first (see [customers.md](../../merit-aktiva-masters/references/customers.md)); the new address then applies to every later email as well. For a one-off recipient, fetch the PDF with `getsalesinvpdf` and send it from your own mail system.

- Success is `OK`. Anything else is an error message from the mail server, so compare the body, not just the status.
- Before sending, show the user the customer's current `Email`.
- Do not resend after a timeout; check `EmailSent` on the `getinvoices` row first.
- The sender address and mail server depend on the company's own mail settings in Merit (private SMTP or Microsoft 365 are possible).

## Invoice language

`sendinvoice` has no language field for the invoice itself. Set `SalesInvLang` on the customer with `updatecustomer` before creating the PDF or the email.

## Attaching a custom PDF to a new invoice

When the customer expects a PDF you generated yourself (e.g. branded layout from your CRM), attach it via the `PDF` and `FileName` fields on `sendinvoice` (v2):

```json
{
  "PDF": "<base64-encoded-pdf-bytes>",
  "FileName": "Custom-INV-2026-0099.pdf"
}
```

(Add these to a complete `sendinvoice` payload.)

Notes:

- Keep the file small. The manual gives the field type as "String 4K", which looks like a documentation error; the real limit is untested. Check `FileExists` with `getinvoice` afterwards.
- Whether `sendinvoicebyemail` and `getsalesinvpdf` then deliver your PDF instead of Merit's rendering is **untested**. Check with `getsalesinvpdf` before relying on it.

## Pulling all invoices' PDFs in bulk

Common for monthly archival:

```
invoices = POST /api/v2/getinvoices { PeriodStart, PeriodEnd, UnPaid: false }
for inv in invoices:
    pdf = POST /api/v2/getsalesinvpdf { "Id": inv.SIHId }
    save_to_disk(pdf.FileName, base64.decode(pdf.FileContent))
```

Honor the 100/min rate limit — throttle to ~1.5/sec or batch with sleep between requests.

## Source

- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/get-sales-invoice-pdf/
- https://api.merit.ee/connecting-robots/reference-manual/sales-invoices/create-sales-invoice/send-invoice-by-e-mail/
