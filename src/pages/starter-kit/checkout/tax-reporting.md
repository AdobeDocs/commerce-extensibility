---
title: Record tax for invoices and refunds
description: Record invoices and credit memos with a tax provider using the checkout starter kit's tax reporting demo.
keywords:
  - App Builder
  - Events
  - Extensibility
---

# Record tax for invoices and refunds

The [`collect_taxes` webhook](tax-use-cases.md#collect-taxes) calculates tax while the customer shops. Tax providers also need a saved document for each invoice and refund, because merchants file their tax returns from those documents.

The `tax-integration` app includes a demo action, `record-tax-document`, that records paid invoices and refunded credit memos. It sends them to a stub instead of a tax provider, so you can try it without a provider account and replace the stub with your provider's API later.

## How it works

1. Commerce applies the tax returned by the calculation webhook to the cart and copies it to the order when the customer places the order.
1. When an invoice or credit memo is saved, Commerce sends an event with its `entity_id`.
1. The action reads the saved invoice or credit memo and its order through the Commerce REST API.
1. The action builds a tax document from the saved amounts and sends it to the provider.
1. The action compares the tax returned by the provider with the tax that Commerce charged.

The action doesn't use anything from the calculation request. The cart can change many times before the order is placed, and the order already has the tax that Commerce charged.

Each invoice and credit memo becomes its own provider document. For example, if an order for two shirts is invoiced one shirt at a time, the provider receives two invoice documents with half of the order's tax each. A refund of one shirt then becomes a return document that references its invoice.

Most providers keep estimates apart from saved transactions. In [AvaTax](https://developer.avalara.com/sales-tax-integration-guide/dfa6257671773960/), for example, a `SalesOrder` is an estimate that isn't saved, and a `SalesInvoice` is a saved transaction. The calculation webhook gets estimates, and this action creates the saved transactions.

The action uses events instead of a webhook, so a slow or unavailable provider doesn't block invoice creation, and failed deliveries are retried. Agree with the merchant and the provider on when a sale is recorded. This demo records invoices when they are paid, while some providers expect the sale when the order is placed or shipped. Make sure that each sale is recorded only once.

## Where Commerce stores tax

Commerce saves the tax that it charged, so the action doesn't calculate it again:

- `sales_order_item` has the tax of each order line.
- `sales_order_tax` has the tax rates of the order, and `sales_order_tax_item` links them to order lines.
- Invoice and credit memo items have their own tax amounts and refer to the order line through `order_item_id`.

You can use these amounts to reconcile with the provider, or send them to the provider as a tax override.

## Run the demo locally

Use Node.js 24 and run these commands from `apps/tax-integration` in the [checkout starter kit](https://github.com/adobe/commerce-checkout-starter-kit/tree/main/apps/tax-integration):

```bash
npm ci
npm run demo:tax-reporting
```

The script calculates tax for a sample cart with the app's `collect-taxes` action. It then records two partial invoices, a second delivery of the first invoice, and a credit memo, using the same processor as the Runtime action. It doesn't connect to Commerce or a tax provider.

The output shows `calculatedCartTax: 16.2` and three recorded documents. Each invoice has 8.10 tax, and the credit memo has 4.05. The repeated invoice returns `duplicate: true` with the same provider ID.

## Enable the demo in your app

The demo is off by default, so the app doesn't subscribe to any events when you only use it for tax calculation. To turn it on, add this line to the `.env` file in `apps/tax-integration`:

```env
ENABLE_TAX_REPORTING_DEMO=true
```

Then regenerate the app configuration and deploy the app:

```bash
npm run postinstall
aio app deploy
```

When you [install the app](../../app-management/installation/index.md), App Management creates the **Checkout Tax Reporting** event provider and subscribes the `tax-integration/record-tax-document` action to these events:

- `observer.sales_order_invoice_save_after`
- `observer.sales_order_creditmemo_save_after`

Both events send only `entity_id`, and App Management adds the app ID to the event type:

```json
{
  "type": "com.adobe.commerce.checkout_tax_integration.observer.sales_order_invoice_save_after",
  "data": {
    "value": {
      "entity_id": 11
    }
  }
}
```

The action calls the Commerce REST API with the app's `AIO_COMMERCE_AUTH_IMS_*` credentials. It records only paid invoices and refunded credit memos, which both have state `2`, and skips the others.

Commerce sends `save_after` events before it commits the database transaction. This is why the action reads the invoice or credit memo through REST instead of using data from the event. If the read fails, the action returns an error, and the event is delivered again.

## Retries

I/O Events delivers an event again when the action returns `429` or a `5xx` status, for up to 24 hours. See the [retry policy](https://developer.adobe.com/events/docs/common/retry-doc). The action returns these statuses:

- `200` when the document is recorded, was already recorded, or is skipped.
- `500` when a later delivery can succeed, for example when the invoice isn't visible through REST yet, a Commerce or provider request fails, or the provider doesn't respond within 20 seconds.
- `400` when the invoice or credit memo data is invalid.
- `409` when a different document already uses the same code.

I/O Events doesn't retry `400` and `409`, so look for "Tax document rejected" in the action logs. If at least 80 percent of 10 or more deliveries fail within 24 hours, I/O Events disables the registration, so also monitor the `checkout.record_tax_document.events_total` metric.

If you change the action, return the response helpers from `@adobe/aio-commerce-sdk/core/responses`. I/O Events can't read a status code from a thrown error.

## Tax document

The action sends this document to the provider:

| Field | Description |
|---|---|
| `type` | `invoice` or `creditmemo`. |
| `code` | The invoice or credit memo number (`increment_id`). |
| `invoiceNumber` | For a credit memo, the number of its invoice, or `null` if it has none. |
| `orderNumber` | The order number. |
| `orderDate` | The date the order was placed. |
| `date` | The date of the invoice or credit memo. |
| `currency` | The order currency. All amounts are in this currency. |
| `storeId` | The store of the order. |
| `lines` | One line per order item, with `number` set to the order item ID. A credit memo that refunds only shipping or an adjustment has no lines. |
| `shippingAmount`, `shippingTaxAmount` | The shipping and its tax. |
| `adjustmentFee`, `adjustmentRefund` | The credit memo adjustments. |
| `taxAmount` | The tax that Commerce charged or refunded. |

Commerce doesn't calculate totals for a configurable product's child or a dynamic bundle's parent, so the document leaves those lines out. A configurable product is recorded on its parent line, and a dynamic bundle on its child lines. Each line has `parentOrderItemId` and `productType`.

Dates are the UTC date of `created_at`. Convert them to the store's timezone if the provider expects a local date.

## Replace the demo provider

The demo provider in `demo-provider.js` saves each document in App Builder State for seven days and returns a receipt. It doesn't calculate tax. If the same event is delivered again, it returns the same receipt, and if a different document has the same code, the action returns `409`.

To connect a tax provider, replace its `record()` method. The action calls it like this:

```javascript
const receipt = await provider.record(document, {
  invoice,
  order,
  salesDocument,
  signal,
});
```

The second argument has the order, the invoice or credit memo, and the original invoice of a credit memo. Use them for addresses, exemptions, tax classes, and `base_*` amounts if the provider needs the base currency. Pass `signal` to your HTTP client, because the action stops waiting for the provider after 20 seconds.

Return `{ id, totalTax }`, and add `duplicate: true` if the provider already had the document. `totalTax` must use the same currency and sign as the Commerce document. If it differs from the Commerce tax, the action returns `status: "mismatch"` and logs a warning. Use it to reconcile with the provider, not to change the order.

Before you use a real provider:

- Keep document codes unique for each document type, because invoice and credit memo numbers can be equal. If several stores or environments use the same provider account, add a prefix.
- After a timeout, look up the document by its code before sending it again, because the provider may have saved it.
- Convert refund amounts to negative values if the provider requires them.
- Handle cancellations and corrections, and don't overwrite a recorded document when the same invoice is saved again.

## Test with a provider sandbox

Use a test Commerce instance and the provider's sandbox account. Make sure that only one app records each sale.

1. Place an order for two units of a product.
1. Invoice one unit, then the other. Check that the provider has two documents with the right quantity and tax.
1. Save the first invoice again. Check that the provider still has one document for it.
1. Refund part of an invoice. Check that the provider has a return document that references the invoice.
1. Compare the tax that Commerce charged and refunded with the totals in the provider.
