# Would you send this packing slip to the warehouse?

The order includes three seal kits and two and a half hours of fitting. The invoice is right. The first packing slip says **5.5 units** and still shows **Net 30**. How many kits would you put in the box?

Open the three PDFs below without an account. The first two requests differ only in `layout`. In all three, `delivery` is explicitly set to `download` so you can inspect the result before anyone receives it.

| Send this fictional order | Open the result | Check the document |
| --- | --- | --- |
| [invoice.json](invoice.json) | [Invoice PDF](invoice.pdf) | Three seal kits at €22 and 2.5 hours at €65 give €228.50 before tax. With 19% tax rounded to €43.42, the total is €271.92. |
| [packing-slip.json](packing-slip.json) | [Packing slip PDF](packing-slip.pdf) | Two lines, quantities 3 and 2.5, two checkboxes. No unit prices, tax or invoice total. The notes still appear underneath. |
| [warehouse.json](warehouse.json) | [Corrected slip PDF](warehouse.pdf) | One line, 3 units, and “Pack the three seal kits together.” |

[Watch the three-minute walkthrough with captions](https://www.youtube.com/watch?v=UGWoDUL7fLs) · [Skip to the fix at 2:06](https://youtu.be/UGWoDUL7fLs?t=126) · [Watch on PDFops](https://pdfops.dev/guides/n8n-html-to-pdf-webhook#tutorial)

## Run the order without credentials

Already have n8n? This short exercise uses built-in nodes. It prepares two JSON requests without calling a service, sending mail or using PDFops quota.

1. In a new n8n workflow, choose **Import from URL** and paste this link. Click **Execute workflow**.

   ```text
   https://raw.githubusercontent.com/pdfops/n8n-nodes-pdfops/main/examples/order-documents/prepare-order.json
   ```

2. Open **Prepare both requests** in JSON view. The first item bills for kits and fitting. The second requests a packing slip for three kits, with no rates or payment terms.
3. In **Mixed order**, change the fitting quantity from `2.5` to `4` and the billing note to `Prepaid.` Run again. The invoice request should change. The packing request should stay identical.

Try removing a `ship` flag. The workflow stops for review. It also stops for a service-only order or mixed shipping units, since adding kits to metres would give a meaningless total. This example assumes one complete shipment and a shared customer address. Put units such as metres in the description so they print on the slip. For partial shipments use the actual shipment quantities, destination and a distinct shipment reference to avoid duplicate filenames.

The [PDF exercise below](#try-it-on-a-test-webhook) uses a [separate workflow](workflow.webp) and three fixed inputs so you can reproduce the original mistake as well as the fix.

## Split the order before you render

A packing slip layout hides prices. It cannot tell which rows represent labor or whether a billing note is safe to share. **Keep the original order for invoicing.** For the warehouse request, use your catalog’s shipping flag to select physical goods and supply a separate shipping note. The corrected sample keeps the same order ID and omits the fitting line.

Do that filtering in the caller. The template expects an already prepared list of items. If your system has no reliable shipping flag, stop for review. A weight of 2.5 kg could be legitimate. Dropping every fractional quantity would silently lose goods.

## Try it on a test webhook

Each successful HTML render uses five PDFops quota units. Budget fifteen for the complete test.

1. Install [PDFops for n8n](../../README.md#installation) version 0.5.0 or later. In a new workflow, use **Import from URL** with the [workflow JSON](https://raw.githubusercontent.com/pdfops/n8n-nodes-pdfops/main/examples/order-documents/html-to-pdf-webhook.json). Leave the workflow inactive. We tested the sample orders in self-hosted n8n 2.39.7 with PDFops 0.6.0.
2. Connect your PDFops credential on both render nodes. Connect Slack on **Alert in Slack**. In **Set Document Options**, change `alertChannel` from `#ops-alerts` to your private test channel. Set a Header Auth credential on **Order Webhook** with the header name `X-Order-Secret` and your own random secret. Keep your PDFops key in its separate credential.
3. Save all three JSON files from the table in a fresh folder to avoid overwriting a previous test. In **Order Webhook**, choose **Listen for test event**. Copy the Test URL. In Bash, run the following from the folder containing the files. Only use your own local or HTTPS test endpoint.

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
```

5. Open `my-packing-slip.pdf`. Check both rows and the note. Select **Listen for test event** once more, then run the corrected request.

```bash
render_order warehouse
unset ORDER_SECRET
```

6. Open `my-warehouse.pdf`. Look for `Total units: 3.` and the new shipping note. Confirm that the original invoice still shows €271.92.

![The n8n workflow validates the order, chooses a layout and returns a download or sends a stored copy](workflow.webp)

## What happens if a step fails?

- Set the first quantity to `-1` in a copy of the input. Expect HTTP 400 before rendering. Restore the quantity instead of retrying the same input.
- Keep `delivery` explicit. **Omitting it selects link delivery**, which uses Google Drive and Gmail. Only configure that route once you've verified the folder and recipient. Even download mode requires a valid email format in the order.
- In link mode, inspect the JSON body even when HTTP returns 200. A `stored_not_emailed` response means the file already exists. Check the returned link and resolve delivery before posting the order again. The workflow does not deduplicate order IDs.

[Setup guide and sample order](https://pdfops.dev/guides/n8n-html-to-pdf-webhook)
