# Monthly client reports in n8n

Two clients share the name **Harbor Studio**. The ad export lists them in one order, the CRM in the opposite order. Join by row position and the total still comes out to 20 leads. Both clients get the wrong report.

| Open a sample PDF | Ad spend | CRM leads | Cost per lead |
| --- | ---: | ---: | ---: |
| [C0120 · November](C0120-2026-11-r1.pdf) | $842 | 20 | $42.10 |
| [C0145 · November](C0145-2026-11-r1.pdf) | $123 | 0 | N/A |

## Try a missing row without an account connection

1. In a new n8n workflow, choose **Import from URL** and paste the address below. [Preview the JSON](check.json). This version uses built-in nodes and makes no external requests when it runs.

   ```text
   https://raw.githubusercontent.com/pdfops/n8n-nodes-pdfops/main/examples/client-reports/check.json
   ```

2. Select **Execute workflow**. Open **Check batch and build HTML** in JSON view. Check each account against the table. The second client has a measured zero, so the cost per lead is undefined.
3. In **Monthly inputs**, remove the first object in the `crm` array and the comma following it. Run again. You should see **Missing leads for C0145**. The check stops the entire batch before rendering.
4. Restore that row. Change C0120 to 40 leads and change the batch revision to 2. The new cost per lead should be $21.05. The file for that client should be `C0120-2026-11-r2.pdf`.

## Render the two drafts

![n8n canvas with a manual trigger, monthly inputs, a batch check and a PDF renderer](workflow.webp)

In a separate workflow, import [the rendering version](render.json) using this URL.

```text
https://raw.githubusercontent.com/pdfops/n8n-nodes-pdfops/main/examples/client-reports/render.json
```

[Install the PDFops node](https://github.com/pdfops/n8n-nodes-pdfops#installation) if needed. Connect a [free PDFops key](https://pdfops.dev/docs/signup?utm_source=github&utm_medium=referral&utm_campaign=monthly_reports&utm_content=render#n8n) in **Render two drafts**. Execute once. The two sample reports send their HTML to PDFops and use ten quota units. Open each output in the **Binary** tab and compare the ID and filename printed on the page. There is no email or storage step.

## Adapt the example to your reporting month

- Supply one batch with an independent client roster. If a client disappears from both exports, a roster built from those exports will miss the omission too.
- Use one row per account in each source. The ID format here is C followed by four digits. Report ad spend in whole US cents and CRM leads as a nonnegative integer. Reject blanks before converting spreadsheet strings to numbers. The example requires numbers and checks the month, IDs, duplicates and coverage.
- Decide which leads belong in the denominator. This example uses all leads in the supplied CRM count. Filter the source first if you want leads attributed to a particular campaign.
- Confirm that exports are final. An incomplete export with a plausible count can still pass. Assign the revision upstream. Repeating a revision reuses its filename. For delivery, review the actual PDF and recipient together, record what went out and retry only missing deliveries. A successful input check cannot guarantee every render succeeds.

We tested the input check with 60 fictional clients and rendered the two sample PDFs above. At five units per HTML render, 50 reports use the full 250-unit monthly free allowance. With 60 reports, budget 300 units before retries or other API calls. [Compare monthly allowances and prices](https://pdfops.dev/pricing?utm_source=github&utm_medium=referral&utm_campaign=monthly_reports&utm_content=volume#quota).
