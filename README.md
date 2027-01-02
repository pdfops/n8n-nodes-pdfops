# n8n-nodes-pdfops

n8n community node for the [PDFops](https://pdfops.dev) API: fill PDF forms,
merge, split, rotate, watermark, number, protect and unlock PDFs, add form
fields, stamp text, images and barcodes, extract and find text, attach files,
convert HTML, text and images to PDF, read and set metadata, and generate
invoice PDFs (including Factur-X e-invoices). Parse supplier invoices into JSON
and check the totals before posting. The hosted API handles the PDFs, so there is
no native dependency to install.

Try operations such as Merge and Fill without a key (100 requests per IP per month).
**Invoice → Parse, OCR and Account → Get Usage need a key.**
[Get a free PDFops key](https://pdfops.dev/docs/signup#n8n) for 250 quota units per month. No card required.

The node is also usable as a tool by n8n's AI Agent; every operation and
parameter carries a description written for that.

## Installation

**n8n Cloud** · Search for **PDFops** in the canvas node picker. If it is missing,
ask an instance owner or admin to enable and [install verified community nodes](https://docs.n8n.io/integrations/community-nodes/installation-and-management/install-verified-community-nodes/).

**Self-hosted n8n** · Install `n8n-nodes-pdfops` under **Settings → Community Nodes → Install**.

## Fill a sample form without a key

1. In an empty workflow, open **… → Import → From URL**. Paste
   `https://pdfops.dev/n8n/fill-two-fields.n8n.json` and click **Import**.
   For a file import, [download the workflow](https://pdfops.dev/n8n/fill-two-fields.n8n.json)
   and choose **From file** or **Import JSON**, depending on your version.
2. If n8n picked a saved credential, check which account it selected.
   No key is required for this sample. Click **Execute workflow** to send the
   blank application and two fictional values to PDFops. One run uses one
   quota unit and sends no email.
3. Open **Fill name and email** → **Binary** and download `data`. In
   `filled-application.pdf`, check for **Maya Okafor** under Full name
   and **maya.okafor@example.com** under Email.

[Watch the walkthrough and compare the finished PDF](https://pdfops.dev/pdf-api-for-n8n?utm_source=n8n&utm_medium=package&utm_campaign=n8n-two-field-form-fill&utm_content=readme#first-fill).

### Build the same workflow by hand

1. Connect **Manual Trigger** to **HTTP Request**. Use **GET** with
   `https://pdfops.dev/application-form.pdf`. Set **Response Format** to **File**
   and put the file in `data`.
2. Connect **HTTP Request** directly to **PDFops**. Choose **Form → Fill**.
   Leave **Input Binary Field** and **Output Binary Field** as `data`.
   Turn on **Flatten** and paste this JSON into **Fields**.

   ```json
   {
     "applicant_name": "Maya Okafor",
     "email_addr": "maya.okafor@example.com"
   }
   ```

3. Run the workflow. Open **Binary** in the Fill output and download `data`.
   Open the PDF and check the name and email. The values should be visible
   and the fields should no longer be editable.

**Using your own blank?** Run **Form → Inspect Fields** on the original PDF
to find its field names. Feed the original PDF into **Fill** on a separate
branch. If you save the result to a folder, reopen that copy and check each
value against the printed label before connecting live records.

## Which invoice is £11 out?

In a new n8n workflow choose **Import from URL**. Copy the link to
[the workflow JSON](https://raw.githubusercontent.com/pdfops/n8n-nodes-pdfops/main/examples/invoice-review.json)
and paste it into the dialog. Select a **PDFops API** credential in **Parse invoice**
and click **Execute workflow**. Use package 0.8.0 or newer. The two fictional invoices
use four quota units in total. No mailbox, local files or accounting connection required.

| Open the original | Check the result |
| --- | --- |
| [INV-2024-007](https://pdfops.dev/examples/parse-invoice-to-json-sample.pdf) | **Totals match** · €291.00 + €55.29 = €346.29 |
| [NB-2026-118](https://pdfops.dev/examples/parse-invoice-to-json-sample-mismatch.pdf) | **Review totals** · £204.00 + £40.80 = £244.80. The printed total is £255.80. |

Only an explicit `true` in `checks.arithmetic.total_consistent` reaches **Totals match**.
Missing amounts go to review. The workflow stops there. Check the supplier, invoice number
and date separately before posting. [See the full JSON and checks](https://pdfops.dev/guides/parse-invoice-to-json#checks).

## How do you ship half a seal kit?

The [invoice](examples/order-documents/invoice.pdf) shows €271.92.
The [packing slip](examples/order-documents/packing-slip.pdf) hides every price.
It also adds 2.5 hours of labor to 3 kits and asks the warehouse to pack 5.5 units.
The [corrected slip](examples/order-documents/warehouse.pdf) lists three kits and a shipping instruction.

[Run the mixed order in n8n](https://github.com/pdfops/n8n-nodes-pdfops/blob/main/examples/order-documents/README.md#run-the-order-without-credentials) using only built-in nodes. Change the hours and see which document changes.
[Watch the three-minute walkthrough](https://www.youtube.com/watch?v=UGWoDUL7fLs) to see the PDFs and how to recover if email fails after storage.

## Did the client get zero leads, or is the row missing?

Two clients have the same name. Their ad and CRM exports arrive in opposite orders.
[Try the monthly report in n8n](https://github.com/pdfops/n8n-nodes-pdfops/tree/main/examples/client-reports) with built-in nodes, then render two drafts.
[One account](examples/client-reports/C0120-2026-11-r1.pdf) has 20 leads at $42.10 each.
[The other](examples/client-reports/C0145-2026-11-r1.pdf) has zero. Delete its row and both drafts stop before rendering.

## Operations

Operations are grouped by resource: **Form** (Add Fields, Detect Fields, Fill, Inspect Fields, Make Fillable), **Document**
(Delete Pages, Extract Pages, Merge, Rotate Pages, Split PDF), **Stamp** (Add Page Numbers, Add
Watermark, Edit), **Text** (Extract, Find), **Attachment** (Attach), **Convert** (HTML to PDF,
Images to PDF, Text to PDF), **Security** (Protect, Unlock), **Metadata** (Get, Set), **Invoice**
(Generate, Parse) and **Account** (Get Usage). Workflows built on 0.2.x keep their original five
operations.

For an existing PDF, the input binary field defaults to `data`. Operations
that produce a PDF write it to an output binary field (default `data`) and set
`fileName` on the item JSON. Invoice → Generate takes JSON. HTML to PDF and
Text to PDF take text. Images to PDF combines the images from the incoming items.

| Resource → Operation | What it does | Key parameters |
| --- | --- | --- |
| **Form → Inspect Fields** | Lists a PDF's AcroForm fields (names, types, options, current values, optional `label`) plus a paste-ready fill template. Use it first on unfamiliar PDFs. | Input Binary Field, Input PDF Password |
| **Form → Fill** | Fills AcroForm fields and outputs the filled PDF. Field names are matched forgivingly; when a key was not an exact match, the item JSON carries `field_map` (`{ "what you sent": "field it resolved to" }`). | Fields (JSON object), Flatten, Input PDF Password |
| **Document → Merge** | Merges the PDFs from **all incoming items** (in item order) into one PDF. The Input PDF Password applies to every input. | Input Binary Field, Input PDF Password |
| **Invoice → Generate** | Turns structured JSON (from, to, items, tax, currency…) into a US-Letter invoice PDF, no template needed. With **Factur-X E-Invoice** on it produces a PDF/A-3 with the invoice data embedded as `factur-x.xml` (EN 16931 profile). That mode needs invoice_number, date, currency, due or payment_terms, `from`/`to` country, the seller's vat_id, and a unit code on every item; put street, postcode, city and vat_id in the party objects of the Invoice JSON. Tested with the Mustang validator; not a statement of legal compliance, and XRechnung and Peppol output are not produced. | Invoice (JSON), Factur-X E-Invoice, E-Invoice Options (IBAN, Payment Terms, Tax Category, Tax Exemption Reason) |
| **Invoice → Parse** | Reads the text layer of an invoice PDF and returns JSON: vendor, customer, invoice number, dates, currency, line items and totals; a field the document does not state is `null`. The item also carries a `checks` block: `in_text` says a value appears in the document text, and `arithmetic` (`lines_consistent`, `subtotal_consistent`, `total_consistent`) says whether the amounts add up. Neither proves a value is right; use them to decide which invoices a person should look at (an invoice whose prices include tax reports `subtotal_consistent: false`). **Needs a PDFops API credential** (the node stops before sending anything without one). Counts 2 requests per page read, at most 10 pages per call (use Options > Pages for a longer document), at most 50 calls per key per day. A scanned page returns the API's `no_text_layer` error before anything is charged: read it with Text → Extract and Read Scanned Pages (OCR) first. The text of the pages is passed to a third-party AI model provider. | Options > Pages, e.g. `1-3`; Input PDF Password |
| **Document → Extract Pages** | Keeps only the listed pages, in the order given (also reorders or duplicates pages). | Pages, e.g. `1-3,5,8-` |
| **Document → Delete Pages** | Removes the listed pages; the rest stay in order. Deleting every page is an error. | Pages to Delete, e.g. `2,4-6,9-` |
| **Document → Rotate Pages** | Rotates all or selected pages. | Degrees (90, 180, 270, -90), Pages (empty = all) |
| **Document → Split PDF** | Splits a PDF into parts. Emits **one item per part**, each with its own PDF binary and JSON `{ pages, page_count, part }`. | Split By: Page Ranges (`1-2,3-5`) or Chunk Size (pages per part); Output File Name is the part-name prefix |
| **Stamp → Add Watermark** | Stamps text over the pages. | Watermark Text; options: Opacity (0.05-1, default 0.15), Size, Color, Rotation (default 45), Position (center/top/bottom); Pages |
| **Stamp → Add Page Numbers** | Stamps page numbers. | Options: Format (default `{n} / {total}`), Position (six corners/edges), Size, Start Number, Margin; Pages |
| **Security → Unlock** | Saves a PDF without encryption and without print/copy/modify restrictions. It does not crack passwords: it opens files you can already open (give the Input PDF Password if opening needs one). `note` is set on the item when the input was not encrypted. | Input PDF Password |
| **Security → Protect** | Encrypts a PDF with an open password and/or an owner password, optionally limiting what viewers may do. Output is not byte-stable between calls (encryption is salted). | Open Password, Owner Password (at least one), Allowed Permissions (print, copy, modify, annotate, fill forms) |
| **Metadata → Get** | Returns JSON: page count, page sizes and rotation, title, author, subject, keywords, creator, producer, dates, `encrypted`, `has_form`, `form_field_count`. | Input PDF Password |
| **Metadata → Set** | Sets title, author, subject, keywords or creator and outputs the updated PDF. | Metadata fields (at least one) |
| **Account → Get Usage** | Returns tier, quota, used, remaining and reset date for your API key (needs a credential). | - |
| **Form → Add Fields** | Creates fillable AcroForm fields (text, multiline, checkbox, radio group, dropdown, signature box) at exact positions. The signature type is an empty field for a signing tool; nothing is signed. | Fields to Add (JSON array: type, name, page, x, y, width, height, options...), Input PDF Password |
| **Form → Detect Fields** | Suggests text and checkbox fields for a flat PDF (no form fields yet) and returns them as JSON: `count`, `truncated`, `nextPages` and `fields` (type, name from the nearest printed label, page, x, y, width, height, label, confidence). Detects fields drawn as lines, boxes, underscores and checkboxes; review the result. The PDF is not changed. | Pages; options: Max Pages (default 40), Min Confidence (default 0.4), Input PDF Password |
| **Form → Make Fillable (Detect Fields)** | Detects the fields and adds them in one call: outputs the fillable PDF as binary data, and the item JSON carries `fields_count`, `field_names`, `truncated`, `next_pages`, `pages_skipped` and `warning` when they apply. Nothing found is the error `no_fields`. Long documents are handled for you: the node sends the result back with the pages not done (up to 25 calls per item), continues past `no_fields` while pages are left, and reports `pages_skipped` and the first `warning`. When the loop ends early you get a partial result (the PDF so far with `truncated` true, `next_pages`, `stopped_by` = `{code, message}` and a `message`; code is `stalled`, `max_rounds` or the API error code of the failed call) only if at least one field was added, so you can resume; otherwise the item fails with an error that carries the stop code and the pages left. Review the result. | Pages; options: Max Pages, Min Confidence; Input PDF Password, Output Binary Field, Output File Name |
| **Stamp → Edit** | Draws text, images (a logo, a signature picture), QR codes and barcodes at exact positions. x and y are PDF points from the bottom-left of the page as displayed. | Items (JSON array), Image Files (binary field plus the name Items refer to), Input PDF Password |
| **Text → Extract** | Reads the text layer of a PDF; scanned pages have none and are listed in `pagesWithoutText`. Turn on Read Scanned Pages (OCR) to read them (JSON output with Tables As JSON Rows or CSV; English only; needs an API key; each call counts as 5 requests whether or not a page needs it, and reads about 12 pages, so when `nextPage` is not null run again with Pages set to `<nextPage>-`; without a credential the normal result comes back plus a `hint`). JSON with per-page text, positioned lines and tables; Plain Text returns `{ text, truncated }`; Tables As Excel Workbook returns an `.xlsx` as binary data with its own mime type (one sheet per table) and fails with `no_tables` when the pages hold none. | Result Format (JSON, Plain Text), Tables As (JSON Rows, CSV, Excel Workbook), Pages, Output Binary Field and Output File Name (workbook) |
| **Text → Find** | Searches the text layer (or, with Read Scanned Pages (OCR) in the options, scanned pages: English only, API key, 5 requests per call, about 12 pages per call) for a word, phrase or regex and returns each hit with its page and box in the same coordinates Stamp → Edit uses. When `truncated` is true and `nextPage` is set, run again with Pages set to `<nextPage>-`. | Query; options: Case Sensitive, Max Hits (default 100), Read Scanned Pages (OCR), Regex, Whole Word; Pages |
| **Attachment → Attach** | Embeds files (for example an XML invoice) in a PDF with a name, MIME type, description and PDF/A-3 relationship. Up to 10 files, 3 MB combined. `attachment_keys` is set on the item. | Files to Attach (binary field, Name, MIME Type, Description, Relationship), Input PDF Password |
| **Convert → HTML to PDF** | Renders an HTML string with a headless browser (CSS, images and web fonts as in a browser print). HTML text only, no URL input, JavaScript off. Each call counts as 5 requests against your quota. | HTML; options: Page Size, Landscape, Margin, Print Background, Scale |
| **Convert → Images to PDF** | Turns the JPG or PNG images from **all incoming items** (in item order) into one PDF, one image per page. | Input Binary Field; options: Page Size (Fit to Image, A4, Letter), Orientation, Margin |
| **Convert → Text to PDF** | Turns Markdown, plain text or CSV into a PDF with built-in fonts, no template. Latin (WinAnsi) characters only. | Content; options: Format, Page Size, Margin, Font Size, Title, Page Numbers, Monospace |

Page specs are 1-based: comma-separated pages and ranges, `8-` meaning page 8
to the end. All operations that read a PDF accept an **Input PDF Password** for inputs that need one to open.
Output is deterministic (the same input gives a byte-identical PDF) for every PDF-producing
operation except Security → Protect (salted encryption) and Convert → HTML to PDF (rendered by a
browser, so two renders can differ in bytes). Extract Text, Find Text and Detect Fields only read.

Errors carry the API's own message (for example which AcroForm field name was
wrong). With **Continue on Fail** a failing item becomes `{ error, message }`
and the other items still complete.

## Scanned PDFs (OCR)

Turn on Read Scanned Pages (OCR) in Text → Extract or Text → Find to read pages with no text layer (English only, API key, 5 requests per call, about 12 pages per call). Watch the 3-minute walkthrough on a real scanned invoice, OCR off and then on, in the n8n node, the MCP server and the Zapier action, with captions and a transcript: https://pdfops.dev/guides/ocr-scanned-pdfs

## Credentials

Create a **PDFops API** credential with your API key (sent as `X-API-Key`).
Select it for **Invoice → Parse**, **Read Scanned Pages (OCR)** and **Account → Get Usage**.
For keyless operations, requests without a credential share the per-IP quota (100/month).
OCR needs package 0.7.0 or newer and Invoice → Parse needs 0.8.0 or newer.
Check your installed version if an option is missing.

## Example: invoice on every Stripe payment

1. **Stripe Trigger** (`payment_intent.succeeded`)
2. **PDFops**: Invoice → Generate, mapping customer and line items into the invoice JSON
3. Save or email the PDF from the output binary field. Reopen the saved copy or the attachment to check it.

More workflows and recipes: [pdfops.dev/pdf-api-for-n8n](https://pdfops.dev/pdf-api-for-n8n).

## Resources

- [PDF API for n8n](https://pdfops.dev/pdf-api-for-n8n)
- [Read scanned PDFs with OCR (3-minute walkthrough)](https://pdfops.dev/guides/ocr-scanned-pdfs)
- [API documentation](https://pdfops.dev/docs)
- [OpenAPI 3.1 spec](https://pdfops.dev/openapi.json)
- [n8n community nodes docs](https://docs.n8n.io/integrations/community-nodes/)

## License

MIT
