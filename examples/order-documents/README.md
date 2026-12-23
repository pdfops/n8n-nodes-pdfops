# Would you send this packing slip to the warehouse?

The invoice is €271.92. The packing slip hides every price. Both still say **Net 30**.

Open the two PDFs below. The same order went through the same n8n webhook twice. Only the `layout` field changed. In both requests, `delivery` is explicitly set to `download` so you can inspect the result before anyone receives it.

| Send this fictional order | Open the result | Check the document |
| --- | --- | --- |
| [invoice.json](invoice.json) | [Invoice PDF](invoice.pdf) | Three seal kits at €22 and 2.5 hours at €65 give €228.50 before tax. With 19% tax rounded to €43.42, the total is €271.92. |
| [packing-slip.json](packing-slip.json) | [Packing slip PDF](packing-slip.pdf) | Two lines, quantities 3 and 2.5, two checkboxes. No unit prices, tax or invoice total. The notes still appear underneath. |

**Check the notes field.** If your order system puts discounts, payment terms or special rates there, give the warehouse its own notes. For this order, replace `Net 30.` with `Pack the three seal kits together.` in the packing slip request. Open the PDF again and check the line below the table. The example also includes service hours, so count physical goods separately.

## Try it on a test webhook

1. Install [PDFops for n8n](../../README.md#installation) version 0.5.0 or later. In a new workflow, use **Import from URL** with the [workflow JSON](https://pdfops.dev/guides/n8n-html-to-pdf-webhook.n8n.json). Leave the workflow inactive.
2. Connect your PDFops credential on both render nodes. Connect Slack on **Alert in Slack**. In **Set Document Options**, change `alertChannel` from `#ops-alerts` to your private test channel. Set a Header Auth credential on **Order Webhook** with the header name `X-Order-Secret` and your own random secret. Keep your PDFops key in its separate credential.
3. Save both JSON files from the table in a fresh folder to avoid overwriting a previous test. In **Order Webhook**, choose **Listen for test event**. Copy the Test URL. In Bash, run the following from the folder containing the files. Only use your own local or HTTPS test endpoint.

```bash
read -r -p 'Test URL: ' TEST_URL
read -r -s -p 'Webhook secret: ' ORDER_SECRET
printf '\n'
render_order() {
  printf 'X-Order-Secret: %s\n' "$ORDER_SECRET" |
    curl --fail --silent --show-error --header @- \
      --header 'Content-Type: application/json' \
      --data-binary "@$1.json" --output "my-$1.pdf" "$TEST_URL"
}
render_order invoice
```

4. Open `my-invoice.pdf`. Check the order number and totals in the table. The date can differ. Choose **Listen for test event** again before the next request.

```bash
render_order packing-slip
unset ORDER_SECRET
```

5. Open `my-packing-slip.pdf` and compare both rows and the note. Each successful render uses five PDFops quota units. The two requests use ten in total.

## What happens if a step fails?

- Set the first quantity to `-1` in a copy of the input. Expect HTTP 400 before rendering. Restore the quantity instead of retrying the same input.
- Keep `delivery` explicit. **Omitting it selects link delivery**, which uses Google Drive and Gmail. Only configure that route once you've verified the folder and recipient. Even download mode requires a valid email format in the order.
- In link mode, inspect the JSON body even when HTTP returns 200. A `stored_not_emailed` response means the file already exists. Check the returned link and resolve delivery before posting the order again. The workflow does not deduplicate order IDs.

[Setup guide and sample order](https://pdfops.dev/guides/n8n-html-to-pdf-webhook)
