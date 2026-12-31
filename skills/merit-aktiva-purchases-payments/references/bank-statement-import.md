# Bank statement import (camt.053)

Merit Aktiva imports bank statements in **ISO 20022 camt.053** XML, which Estonian banks export from the internet bank. The endpoint is `sendcamt53`. Importing creates **unconfirmed** bank lines; a line becomes a payment only when it is confirmed.

## Where to get the file

| Bank | Path |
|---|---|
| Swedbank | Internetbank → Statements → Format: ISO XML (camt.053) |
| SEB | Online banking → Account statements → ISO XML (camt.053) |
| LHV | Online banking → Statements → ISO XML (camt.053) |
| Luminor | Online banking → Statements → ISO 20022 format |

For daily use, a direct bank connection saves the file handling: see [below](#direct-bank-connection-instead-of-file-import-verified-2026-11).

## The endpoint

```
POST /api/v2/sendcamt53
Content-Type: application/xml (or text/xml)

<?xml version="1.0" encoding="UTF-8"?>
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:camt.053.001.02">
  ...camt.053 XML content...
</Document>
```

The request body is the **raw XML file** — not a JSON wrapper. Supported schema versions: `camt.053.001.02` and `camt.053.001.10`.

> **Important:** The endpoint name is `sendcamt53`, not `sendbankstatement`. The body is raw XML, not a JSON object with a `FileContent` base64 field. The Merit auth signature is still appended to the URL as query parameters (same as all other endpoints).

Response: a plain-text Estonian message such as `Imporditi 22 makserida (ridu kokku 27).` (22 payment rows imported, 27 rows in total). It says nothing about how many lines were matched, and there is no structured JSON with an import id.

Whether importing the same file twice creates duplicate lines is untested. Before importing, read `PaymentImports` and `getpayments` for the statement period and stop if lines are already there.

## From line to payment

1. Import the file (or let the direct connection fetch it).
2. Merit links a line to an open invoice when it recognises it. Only the **viitenumber** (reference number) link is verified; Merit does not document its other rules.
3. Someone presses "Kinnita" in Maksed → Panga väljavõtte import, or automatic confirmation of linked lines is switched on. There is no confirm call in the API.
4. Only now does the payment exist: it appears in `getpayments` and the invoice's `PaidAmount` changes.

## One bank line, one booking

An imported line and a payment posted through the API for the same money are two documents. If the line is later confirmed, the money can be booked twice. For every line pick one route:

- **Default: finish it in Merit.** A person links the line and confirms it. Post nothing through the API.
- **API route:** first have the imported line removed in Merit, unconfirmed. Then check that it is gone from `PaymentImports` **and** that no matching payment is in `getpayments` (a line also leaves `PaymentImports` when it is confirmed). Only then post it with the right call from [payments.md](payments.md#pick-the-endpoint).

If the imported line cannot be removed, do not post through the API.

## Reading imported lines — `PaymentImports`

```
GET /api/v2/PaymentImports?bankId=<bank-guid>&bookingDateFrom=YYYY-MM-DD&bookingDateTo=YYYY-MM-DD&withLines=true
(signature query params appended as usual; signed body is the empty string)
```

- Dates here are ISO `YYYY-MM-DD`, unlike most Merit endpoints.
- Max window is 3 months. Longer returns 400 `Valideerimine ebaõnnestus (PeriodTooLong)`.
- Get `bankId` from `GET /api/v2/banks` (match on `IBANCode`; the field is `BankId`).

Verified response row (live test, 2026-10):

```json
{ "BookingDate": "2026-10-06T00:00:00", "AccServiceRRef": "<bank ref>", "PartName": "<counterparty name>",
  "Amount": 1.00, "CurrencyCode": "EUR", "Document": "", "Description": "<remittance text>" }
```

- `PartName` is returned although the docs don't list it. `RefNo` is added when the bank line carries a structured reference.
- **`PaymentImports` returns only lines that are not yet confirmed.** Once a line is linked and confirmed ("Kinnita") in the UI, it disappears from the response. Linked-but-unconfirmed lines stay and still show `Document: ""`, so the API cannot tell a linked line from an unlinked one. So "unmatched/unconfirmed bank lines" = the `PaymentImports` result, with `BookingDate` older than your SLA.

### Auto-matching in practice (verified)

- An incoming payment carrying the sales invoice's viitenumber (`<CdtrRefInf><Ref>`) was auto-linked (green).
- An outgoing payment with the exact amount, vendor name and "Arve <BillNo>" in the text was **not** auto-linked, not even after "Seo uuesti", when the vendor had several open items. Plan your own matcher for non-reference lines.
- A line marked as prepayment in the Võlgnevused window ("Ettemaksu summa") books D1350 / C bank on confirm.

## Direct bank connection instead of file import (verified 2026-11)

- On the bank account card in Merit (Maksed → Pangad → the account): **"Loo otseühendus pangaga"** makes Merit fetch the statement from the bank itself (LHV via LHV Connect); **"Kinnita automaatselt seotud maksed"** confirms the lines Merit can link to an invoice (by reference number) without a person pressing "Kinnita".
- Cost: Merit's own "Maksed" guide says the automatic statement fetch is free for Merit users, and LHV's business price list lists the Connect agreement and monthly fee as free (one older translated Merit guide still says €5/month; treat it as outdated). Payments *sent* through Connect cost normal transfer fees.
- Fetched lines that are not linked (e.g. a tax payment) sit unconfirmed under Panga väljavõtte import. **Unconfirmed lines do not appear in `getpayments`**: a company can show bank lines in the UI and zero payments over the API. Use `PaymentImports` to see them.
- Wise has no direct connection here. Its statement API returned 403 for an EU business token in our test even though profile and balance reads worked; the reliable route is downloading camt.053 from Wise and importing it (or `sendcamt53`).

## Source

- https://api.merit.ee/connecting-robots/reference-manual/payments/bank-statement-import/
- https://api.merit.ee/connecting-robots/reference-manual/payments/get-payment-imports/
- https://api.merit.ee/connecting-robots/reference-manual/banks-list/
