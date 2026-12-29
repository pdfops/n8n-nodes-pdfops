# Changelog

## 0.8.4

### Fixed

- The search phrases for merge, combine, split, rotate, watermark, protect, unlock, invoice, OCR, HTML to PDF, image to PDF and PDF to text each carry a second spelling, which places PDFops higher in the nodes panel for those searches.
- Searching for "sign pdf" or "signature" finds PDFops: Stamp > Edit draws a signature image on a page. This is not a certificate signature.
- Operations, parameter names and defaults are unchanged.

## 0.8.3

### Fixed

- The credential test no longer follows redirects.
- Split PDF stops with a plain error when the response has a part without PDF data, or when Split By holds a value other than Page Ranges or Chunk Size.
- An unrecognised operation value is reported as an unknown operation.
- Operations, parameter names and defaults are unchanged, and saved workflows with valid values run as before.

### Documentation

- The README has a two-field form fill you can run without a key, the two worked examples from the package repository, the package versions that OCR and Invoice > Parse need, and clearer wording on which operations take a PDF as input.

## 0.8.2

### Fixed

- Searching the nodes panel by task now finds PDFops, for example "merge pdf", "ocr pdf", "extract pdf text" or "invoice to json". The search terms are now part of the node description, and the list covers more phrases. No operations, values or parameter names changed.

## 0.8.1

### Fixed

- Corrected the PDFops node metadata to match the default node version (2.0). Existing workflows using version 1 or 2 continue to work without changes.

## 0.8.0

- **New operation Invoice > Parse** (value `parseInvoice`): reads the text layer of an invoice PDF and returns the API's JSON on the item: vendor, customer, invoice number, dates, currency, line items and totals, plus a `checks` block (`in_text` says a value appears in the document text; `arithmetic` says whether the amounts add up). Neither proves a value is right. Options > Pages (default all pages, which must be 10 or fewer) and Input PDF Password. It needs a PDFops API credential: without one the node stops with an error before sending anything. Counts 2 requests per page read, at most 10 pages per call, at most 50 calls per key per day. A scanned page returns the API's `no_text_layer` error, uncharged. The text of the pages is passed to a third-party AI model provider. Existing operations, values and parameter names are unchanged; Invoice now has two operations. Lint housekeeping (no behaviour change): `required: true` on the always-set choice, switch and output-field-name parameters (Degrees, Split Mode, Text Format, Tables As, Read Scanned Pages, Factur-X E-Invoice, Flatten, Output Binary Field), which clears 9 of the 16 notes n8n's current community-nodes lint prints.

## 0.7.0

- **Read scanned PDFs with OCR.** Text > Extract (with Result Format JSON and Tables As JSON Rows or CSV) and Text > Find (in Options) have a new switch, Read Scanned Pages (OCR), off by default. It sends the API's `ocr=true`, which recognises every selected page (including pages that already have text) and is meant for scans. English only. It needs a PDFops API key (without a credential the call still succeeds and returns the usual result plus a `hint`), each call counts as 5 requests whether or not a page needs it, and one call reads about 12 pages: when `nextPage` in the result is not null, run again with Pages set to `<nextPage>-`. The result adds `pagesOcr`, `pagesUnreadable`, `pagesLowConfidence`, `nextPage` and `hint`; recognised pages carry a confidence. With Plain Text or Excel output the switch is not shown and nothing is sent. Existing workflows are unchanged.
- **Invoice** returns the API's note on how it read a loosely formatted date or filled in a recipient as `warning` on the item (plain text, at most 600 characters), and its field description now states the 200-character description and 1,000-character notes limits.
- The credential's key and documentation links carry tracking parameters (`utm_source=app`), so keys created from the node can be attributed. No data from your workflows is added.
- Dev-only dependency update (release-it 21.2.0). Nothing in the published `dist` changes because of it.
- Internal: the TypeScript build-state file `dist/tsconfig.tsbuildinfo` is no longer packed, so the package bytes do not depend on the build machine.


## 0.6.0

- **Two new operations under Form**: Detect Fields (JSON only) and Make Fillable (Detect Fields),
  for flat PDFs that have no form fields yet. They detect fields drawn as lines, boxes, underscores
  and checkboxes; review the result. Operation values are `detectFields` and `makeFillable`.
  Existing operations, values and parameter names are unchanged; Form now has five operations
  (n8n's `resource-operation-pattern` lint rule only fires above five operations with no
  resources; the per-list cap of five is this repo's own test, `tests/n8n-node-operations.test.ts`).
- **Detect Fields** returns the API's JSON: `count`, `truncated`, `nextPages` and `fields[]`, each
  entry valid input for Add Fields. **Make Fillable** returns the fillable PDF as binary data and
  `fields_count`, `field_names`, `truncated`, `truncated_by`, `next_pages`, `pages_skipped` and
  `warning` on the item JSON. Both take Pages and a Detection Options collection (Max Pages, Min
  Confidence). Detect Fields returns one call's answer; when `truncated` is true, add the fields and
  run again with Pages set to `nextPages`. **Make Fillable finishes the job itself**: it sends the
  result back with the pages not done, up to 25 calls per item, continues past `no_fields` while
  pages are left, keeps the first XFA `warning` and collects `pages_skipped`. When the loop ends
  early you get a partial result (the PDF so far with `truncated` true, `next_pages`, `stopped_by`
  = `{code, message}` and a `message`; code is `stalled`, `max_rounds` or the API error code of the
  failed call) only if at least one field was added; otherwise the item fails with an error that
  carries the stop code, the pages left and the too_complex pages skipped.

## 0.5.0

- **Eight new operations**, grouped under resources so no operation list has more than five
  options (the scanner rule behind the 0.3.x rejection): Form → Add Fields, Stamp → Edit,
  Attachment → Attach, Text → Extract and Find, Convert → HTML to PDF, Images to PDF and Text to
  PDF. Operation values are `addFields`, `edit`, `attach`, `extractText`, `findText`, `htmlToPdf`,
  `imageToPdf` and `textToPdf`. Existing operations, values and parameter names are unchanged.
- **Extract Text** reads the text layer as JSON, as plain text (`{ text, truncated }`), or, with
  Tables As set to Excel Workbook (`tables_format=xlsx`), as binary data with the `.xlsx` mime type
  and the file name you choose. Tables As CSV adds a `csv` string to each table. When a workbook is
  cut short the item JSON carries `truncated`, `truncated_by` and `cells_truncated`.
- **Generate Invoice gains Factur-X E-Invoice**: a switch that sends `e_invoice: "factur-x"`, plus an
  E-Invoice Options collection (IBAN, Payment Terms, Tax Category, Tax Exemption Reason). The
  structured `from` and `to` addresses (country, street, postcode, city, vat_id) and the item
  `unit` go in the Invoice JSON, whose description now lists them.
- **Images to PDF** merges the images from all incoming items into one PDF, like Merge does for
  PDFs. **Attach Files** returns `attachment_keys` on the item JSON.
- **Hardening**: requests never follow redirects (the credential header would otherwise travel to
  another origin); Factur-X no longer writes into the Invoice object it was given; the Factur-X
  switch is version 2 only, so version 1 stays as n8n verified it; an empty binary file name falls
  back to the binary field name instead of dropping the file part; Edit rejects duplicate, empty and
  odd Image File names (allowed: 1-64 of letters, digits, `_`, `.`, `-`) before any request; Images
  to PDF honours Continue On Fail for parameter errors and pairs its error item with every input.
- Response details are surfaced more carefully: `attachment_keys` only on Attach (always an array of
  `{ name, key }`), truncation fields only on Extract, a non-workbook body on the workbook path is an
  error, Add Fields returns `warning`, HTML to PDF returns `pages` and `blocked_requests`. Protect's
  password help now says 1-32 characters (the API limit), and the Find Text and Factur-X help were
  corrected.
- Search aliases in the codex file for every new operation.
- The mock harness (`harness/edgesuite.json`, `harness/edgesuite.py`) exercises the new operations,
  including the binary outputs, in n8n against a mock of the API.

## 0.4.0

- **Operations are grouped by resource** (node version 2): Form (Fill, Inspect Fields), Document
  (Delete Pages, Extract Pages, Merge, Rotate Pages, Split PDF), Stamp (Add Page Numbers, Add
  Watermark), Security (Protect, Unlock), Metadata (Get, Set), Invoice (Generate) and Account (Get
  Usage). n8n's verification scanner requires resources once a node has more than five operations,
  so 0.3.0 and 0.3.1 never passed n8n's review. Operation values and parameter names are unchanged.
- **Workflows from 0.2.x keep working**: nodes saved on version 1 keep its five operations (Fill
  Form, Inspect Fields, Merge, Generate Invoice, Get Usage). A version-1 node from 0.3.x that uses one
  of the ten operations added in 0.3.0 needs replacing with a new PDFops node.

## 0.3.1

- **Input PDF Password on Fill Form, Inspect Fields and Merge PDFs.** The optional password
  parameter already offered on the page and document operations now applies to the three original
  operations too. Owner-locked PDFs (empty user password, common for government blanks) open
  without it; a user-password PDF needs it. For Merge PDFs the password from the first item is
  applied to every input.
- Package description now names every operation (fill, merge, split, rotate, watermark, page
  numbers, protect, unlock, metadata, inspect, invoices).

## 0.3.0

- **Ten new operations**: Extract Pages, Delete Pages, Rotate Pages, Split PDF, Add Watermark,
  Add Page Numbers, Unlock PDF, Protect PDF, Get Metadata, Set Metadata. Existing operations and
  parameter names are unchanged.
- **Split PDF emits one item per part**, each with its own PDF binary and JSON
  `{ pages, page_count, part }`.
- **Fill Form returns `field_map`** on the item JSON when the API matched any field name
  non-exactly (`x-pdfops-field-map`). Unlock PDF returns `note` when the input was not encrypted.
- New operations share the existing error handling: the API's own message is shown, and
  Continue on Fail yields `{ error, message }` items.
- Discovery: the node description now says what it does and that it works without an API key;
  the codex file gains search aliases for every operation; README rewritten as a full listing.

## 0.2.2

- **Show the API's real error when a credential is set.** Keyed requests fail as a
  NodeApiError, which hides the response body, so users saw "Bad request" instead of
  the field the API named. Merge errors are decoded the same way now.
- **Continue on Fail keeps earlier items.** A bad item (missing binary, bad JSON) no
  longer throws out of the node and loses the items already processed.
- **A selected credential that fails to load now errors** instead of silently running
  keyless.
- **Error items are `{ error, message }`** rather than `{ error, details }`, the shape
  every n8n version routes to the error output.

## 0.2.1

- Surface the API's `{ error, details }` on failed calls instead of a bare "Bad request".
- Send the `X-Pdfops-Client-Version` header.

## 0.2.0

- **Fill Form: add "Flatten" option.** When enabled, the filled values are baked
  into the page so the fields are no longer interactive — useful for locking a
  form before sending or archiving. Off by default (output stays an editable
  AcroForm). Maps to the API's `flatten=true`.

## 0.1.1

- Fix the codex `node` identifier to `n8n-nodes-pdfops.pdfops` (verified-badge review).

## 0.1.0

- Initial release: Inspect Fields, Fill Form, Merge, Generate Invoice, Get Usage.
  Published with npm provenance.
