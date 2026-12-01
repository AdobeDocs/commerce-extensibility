---
title: Record tax for invoices and refunds
description: Demonstrate how to connect checkout tax calculations to saved orders, invoices, and refunds using a provider-neutral App Builder action.
keywords:
  - App Builder
  - Events
  - Extensibility
---

# Record tax for invoices and refunds

The tax calculation webhook returns the tax that Commerce uses during checkout.
Recording a sale with an external tax provider is a separate step. The provider needs a sales document with amounts, lines, and references that it can retain for reconciliation and tax reporting.

The checkout starter kit demonstrates this second step with a license-free recording stub.
The stub does not calculate jurisdiction tax, contact a tax provider, or file returns.
Replace its provider adapter to connect a real service.

## What connects the calculation to the order?

Commerce applies the webhook response to the quote and copies the resulting tax to the order when the customer purchases.
The integration later reads the saved invoice or credit memo and its order. It sends a new provider document based on those saved amounts and quantities.
The provider does not have to find an earlier cart calculation.

For example:

1. A cart contains two shirts at USD 100 each. The calculation response sets USD 16.20 tax.
1. Commerce saves order `000000100`. Its order line `501` has quantity 2 and USD 16.20 tax.
1. Invoice `000000011` invoices one shirt. The reporting action sends a document for this invoice, referencing order `000000100` and line `501`, with quantity 1 and USD 8.10 tax.
1. A second invoice for the remaining shirt gets its own document code. It can reference the same order and order line without replacing the first invoice.
1. A credit memo for half a shirt references the order and, when available, the original invoice. Its Commerce tax amount is USD 4.05. The provider adapter expresses this as a return using its API's sign and document-type conventions.

An order can therefore relate to several provider documents. An invoice's line quantities and amounts, rather than the whole order, determine what that document records.
SKUs describe products but are not unique line identifiers.

### Commerce tax records

Commerce stores the order's tax amounts on `sales_order_item`, tax rates and labels on `sales_order_tax`, and the links between rates and order lines on `sales_order_tax_item`.
The latter table's `item_id` is an order item ID. An order item also retains its `quote_item_id`.
Invoices and credit memos have their own tax amounts and refer to order items through `order_item_id`.
The standard invoice tax collector allocates the saved order tax to the invoiced quantities and handles remaining amounts and rounding. It does not need to retrieve an earlier provider estimate.

The `code` that identifies an item in `oopQuote` is a calculation correlation key.
It is different from a tax rate's `code` in `tax_breakdown` and from a provider's document code.
Order tax rate relationships are retained even though the calculation item code is not an external transaction reference.

An App Builder app reads these sales entities through Commerce APIs. It does not need database access.

## Estimates and recorded transactions

Provider terminology differs. For example, [AvaTax distinguishes orders from invoices](https://developer.avalara.com/sales-tax-integration-guide/dfa6257671773960/):

* A `SalesOrder` is a temporary estimate. It is not retrievable as a saved transaction. Its response ID is `-1`.
* A `SalesInvoice` is a saved transaction with a positive ID. An uncommitted `SalesInvoice` is still saved and retrievable.
* Committing the invoice marks it for the provider's final reporting workflow. Creating a saved invoice and committing it are distinct operations.

Sending `commit: false` alone does not mean a transaction is temporary. The document type matters.
Creating a `SalesInvoice` from an earlier estimate requires sending its transaction data again. There is no saved `SalesOrder` to retrieve or convert.

Keep calculation diagnostics separate from the accounting ledger. A connector can show calculation request logs, submission status, and errors without recording every cart change as a sale.
The provider's transaction screen and [transaction reports](https://knowledge.avalara.com/bundle/dqa1657870670369_dqa1657870670369/page/cle1650667495958.html) show saved documents. Diagnostic log availability and retention depend on the provider and account.
Successful checkout calculation does not prove that the invoice has been exported or included in returns.

## Run the demonstration

Use Node.js 24 and run these commands from `apps/tax-integration` in the [checkout starter kit](https://github.com/adobe/commerce-checkout-starter-kit/tree/main/apps/tax-integration):

```bash
npm ci
npm run demo:tax-reporting
npm test
```

The script calls the starter kit's existing tax calculation action, then simulates the saved Commerce order, two partial invoices, and a credit memo.
It invokes the same reporting processor used by the Runtime action.
It does not place an order or contact Commerce, Adobe I/O Events, or a tax provider.

The output contains `calculatedCartTax: 16.2` and three recorded documents.
The second delivery of the first invoice has `duplicate: true` and the same provider ID.
Each invoice reports USD 8.10 tax; the credit memo reports USD 4.05 with type `creditmemo`.
The stub preserves Commerce's positive refund amounts. A real provider adapter must convert them if its API requires negative amounts.

The tests also cover concurrent deliveries, a document that is not yet visible through REST, configurable and bundle products, provider failures and timeouts, and differing tax totals.

## Connect Commerce events

When enabled at build time, the app's `eventing.commerce` configuration registers `observer.sales_order_invoice_save_after` and `observer.sales_order_creditmemo_save_after`, selecting only `entity_id`.
Both route to the non-web action `tax-integration/record-tax-document`.
The subscriptions and action are disabled by default, so calculation-only installations do not require an event provider.
To enable the recording stub in a test workspace, set this environment variable when generating, building, and deploying the app:

```bash
export ENABLE_TAX_REPORTING_DEMO=true
npm run postinstall
aio app build
```

The same variable is passed as an input to the Runtime action.
Follow [App Management installation](../../app-management/installation/index.md) to associate and install the app, including its event subscriptions.
Configure its `AIO_COMMERCE_AUTH_IMS_*` action inputs for Commerce API access.
The action uses `getCommerceClient(resolveImsAuthParams(params))` and the stored association rather than a hard-coded Commerce URL.
Eventing setup is separate from activating the calculation webhook.

The incoming event identifies the sales entity:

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

App Management namespaces the event type using the app ID, `checkout-tax-integration`.
If you change that ID, update locally simulated event types accordingly.

The processor reads `invoices/11` and the invoice's order through REST.
For refunds, it reads `creditmemo/{id}`, the related order and, when the credit memo has one, its original invoice.
The example records only paid invoices and refunded credit memos, both represented by state `2`.
Choose the recording and commitment point with the merchant and tax provider. Some integrations recognize the sale when the order is placed, others when it is paid, invoiced, or shipped. Do not export the same sale at both order and invoice stages.

### Transaction boundaries and delivery

The `save_after` observers run before the enclosing Commerce database transaction commits.
They must not be used as synchronous instructions to commit tax from their payload.
The sample uses non-priority asynchronous notifications and reads the saved entity over REST before recording.
If that read fails, the action returns an error so that the event is delivered again; it never falls back to the event's partial or uncommitted snapshot.

Prefer post-commit events when the deployment exposes them. Do not substitute an invoice or credit memo `save_commit_after` name without checking the instance's supported events. These names are not in every event catalog.
A provider adapter should only receive a finalized, persisted sales entity.
Test rollback, read visibility, and payment-state transitions in the target environment.

Use a synchronous webhook only when the external response must allow or prevent the Commerce operation.
Background export normally uses events, with durable processing and reconciliation for failures.
For production, persist pending work before acknowledging delivery, retry transient errors, and expose failed submissions for replay.
The direct Runtime sample does not implement a production queue or guarantee eventual export.
For durable consumption and explicit checkpoints, see [event journaling](../../events/journaling-tutorial/index.md).

The action returns its result through the response helpers in `@adobe/aio-commerce-sdk/core/responses`, and the status code decides whether I/O Events delivers the event again.
I/O Events retries `429` and `5xx` responses for up to 24 hours and does not retry other errors. See [retry policy](https://developer.adobe.com/events/docs/common/retry-doc).

* A failure that a later delivery can fix returns `500`. Examples are a sales document that is not visible yet, a Commerce API or State error, and a provider error or timeout.
* Invalid or incomplete sales data returns `400`, and a different document that already uses the same code returns `409`. Delivering the same event again would give the same result, so these need a review instead of a retry.

A thrown error or a plain object with a top-level `statusCode` is not an SDK error response, so return one of the helpers instead.
I/O Events marks a registration as unstable, and later disables it, when at least 80 percent of 10 or more deliveries fail within 24 hours.
The action logs each outcome and counts it by status in the `checkout.record_tax_document.events_total` metric. Monitor both so that rejected documents and a failing provider are noticed before the registration is disabled.

## Replace the provider stub

The reporting processor builds a provider-neutral document and calls:

```javascript
const receipt = await provider.record(document, {
  invoice,
  order,
  salesDocument,
  signal,
});
```

`document.code` is the invoice or credit memo number (`increment_id`). A credit memo's `invoiceNumber` is the number of its original invoice, or `null` when the credit memo has no invoice.
The document also contains the order number, document date, order date, currency, lines, shipping tax, adjustments, and the tax Commerce recorded.
Line numbers are order item IDs. Parent relationships and product types are retained so the provider adapter can avoid taxing both a parent and its children.
Commerce does not calculate totals on some lines, such as a configurable product's child or a dynamic bundle's parent, so the processor leaves out lines that have neither a row total nor tax. A configurable product is recorded on its parent line, and a dynamic bundle on its child lines.
Amounts stay in order currency. Discount and tax-inclusive fields retain their Commerce meanings. If the provider expects the base currency, read the `base_*` fields from the entities in the second argument.

The second argument supplies the fetched order, sales document and, for a credit memo, its original invoice, for provider-specific address, exemption, tax classification, shipping, and other mapping.
Those additional details are not stored by the demo provider.
It also supplies an `AbortSignal` as `signal`. Pass it to the provider's HTTP client.
The processor stops waiting for the provider after 20 seconds and returns `500`, which leaves time for the Commerce reads within the 60-second delivery timeout of a Runtime action.

The adapter must return `{ id, totalTax }`, and may return `duplicate: true`.
`totalTax` must be numeric, in the same currency and sign convention as the Commerce document.
The processor returns `status: "mismatch"` when that total differs from Commerce's tax. Monitor and reconcile this status; it is not an instruction to change the customer's saved order or payment.
The stub echoes Commerce's tax and cannot validate a provider's independent calculation.

Before using a real provider:

* Enforce uniqueness using the document type and code. Invoice and credit memo numbers come from separate sequences and can be equal. If several stores or Commerce environments record to the same provider company and their numbers can overlap, add a stable prefix in the adapter. Do not use the delivery event ID.
* Handle a timeout after the provider accepted a document by retrieving it with the same code and verifying its content. A generic conflict or locked-document error is not proof that the correct sale was recorded.
* Preserve partial invoice and refund quantities, discounts, shipping, and rounding. Map refund signs and original-invoice references explicitly, including credit memos without an invoice.
* Choose the document date and tax-effective date according to provider and merchant policy. The sample keeps both the sales document date and order date; it does not prescribe one tax date for all providers. Both are the date part of Commerce's UTC `created_at`, so convert them to the store's timezone if the provider expects a local date.
* Reconcile tax totals and, where needed, line and jurisdiction breakdowns. A provider-supported tax override is a deliberate policy choice, not a general way to hide differences.
* Add cancellation, void, correction, and resubmission handling. Do not overwrite an already recorded document merely because the same sales entity was saved again.

The demo provider stores its document and receipt in App Builder State for seven days, using a conditional write.
Identical deliveries reuse the same receipt, including concurrent deliveries.
A different document with the same type and code returns `409` for review instead of replacing the first.
This short-lived demonstration store is not a permanent accounting record or a substitute for provider-side idempotency.

## Validate with a real tax app

Use a test Commerce instance, an App Builder workspace, and the provider's sandbox account.
A third-party account is not needed for the local demonstration above.
Do not enable two tax calculation apps or two exporters for the same sale.

1. Install the provider app, configure its calculation mapping, and select its mode that also submits transactions. Confirm its event subscriptions and credentials independently of the calculation webhook.
1. Add two units of a simple product to a cart. Change the quantity and calculate again. Record the displayed tax and verify that diagnostic calculation requests did not create multiple saved invoice transactions.
1. Place an order. Read its item tax amounts and order number through Commerce REST. These values are the baseline for reconciliation.
1. Invoice one unit and complete the required payment state. Verify submission in the app's queue or processing view, then find the saved document in the provider's transaction screen or API using its configured document code and order reference.
1. Check the recorded quantity, amount, currency, tax date, tax total, and order references. Invoice the remaining unit and verify that it creates a separate document for the remaining quantity.
1. Replay the first invoice event. Verify that only one provider document exists for that invoice. Simulate a provider timeout and repeat the check after recovery.
1. Refund part of an invoiced quantity. If the app supports refund export, verify a separate return document and its original sale reference. Do not treat successful adjustment-tax calculation as proof that the refund was exported.
1. Reconcile Commerce's charged and refunded tax with the provider's saved documents and reporting status. Verify rollback and cancellation cases before using the integration for filing.
