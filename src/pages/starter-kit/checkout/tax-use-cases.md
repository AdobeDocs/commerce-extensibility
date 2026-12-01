---
title: Tax use cases
description: Learn about how you can use the Adobe Commerce checkout starter kit for tax integrations.
keywords:
  - App Builder
  - Extensibility
---

# Tax use cases

This page explores different use cases and scenarios for implementing tax integrations using the Adobe Commerce checkout starter kit.

For more general use cases, refer to [use-cases](use-cases.md).

## Collect taxes

You can calculate and apply taxes on shopping carts during checkout by using the `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` webhook. See [webhooks](../../webhooks/index.md) to learn how to set up a webhook.

To enable this webhook, set [`active`](tax-reference.md#create-or-modify-a-new-oope-tax-integration) to `true` in the tax integration configuration.

When the quote is recalculated, such as during a cart update or at checkout, a synchronous call is dispatched to the App Builder application that handles tax calculation. The response is returned through the `oopQuote` object, which includes the calculated tax fields. This webhook is triggered only when a shipping destination address is set, to avoid unnecessary calls during early cart interactions.

Refer to [`actions/collect-taxes.js`](https://github.com/adobe/commerce-checkout-starter-kit/blob/main/apps/tax-integration/src/commerce-extensibility-1/actions/collect-taxes/index.js) for an example of how to process the request and return the tax calculation to the commerce instance. This file can serve as a template to implement custom tax calculations.

[PaaS Only](https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions) To register a webhook, you need to create a `webhooks.xml` [configuration file](../../webhooks/xml-schema.md) in your module or in the root `app/etc` directory.

```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_AdobeCommerceWebhooks:etc/webhooks.xsd">
    <method name="plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes" type="before">
        <hooks>
            <batch name="collect_taxes">
                <hook
                    name="collect_taxes"
                    url="https://<your_app_builder>.runtime.adobe.io/api/v1/web/tax-integration/collect-taxes"
                    method="POST" timeout="10000" softTimeout="2000" priority="100" required="true"
                    fallbackErrorMessage="Tax calculation failed. Please try again later."
                >
                </hook>
            </batch>
        </hooks>
    </method>
</config>
```

[SaaS Only](https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions) SaaS webhooks have slightly different naming conventions. For this example, use the `plugin.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` method.

### Payload

The Appbuilder application receives the following payload as an `oopQuote` object that contains the necessary data for the tax calculation. Once the calculation is processed, the response will populate the `tax` and `tax_breakdown` fields under the `items` array and provide the response to the commerce instance.

```json
{
  "oopQuote": {
    "customer_tax_class": "string",
    "items": [
      {
        "code": "sequence-1",
        "type": "product",
        "tax_class": "tax-1",
        "unit_price": 60,
        "quantity": 2,
        "is_virtual": true,
        "is_tax_included": false,
        "discount_amount": 0,
        "custom_attributes": [],
        "sku": "SKU-1",
        "name": "Product Name 01",
        "parent_code": null,
        "tax": null,
        "tax_breakdown": []
      },
      {
        "code": "shipping",
        "type": "shipping",
        "tax_class": "Shipping Tax",
        "unit_price": 60,
        "quantity": 1,
        "is_virtual": false,
        "is_tax_included": false,
        "discount_amount": 0,
        "custom_attributes": [],
        "sku": null,
        "name": null,
        "parent_code": null,
        "tax": null,
        "tax_breakdown": []
      }
    ],
    "ship_from_address": {
      "street": [],
      "city": "City1",
      "region": "Alhabama",
      "region_code": "AL",
      "country": "US",
      "postcode": "12345"
    },
    "ship_to_address": {
      "street": ["address 1", "address 2"],
      "city": "City1",
      "region": "California",
      "region_code": "CA",
      "country": "US",
      "postcode": "12345"
    },
    "billing_address": {
      "street": ["address 1", "address 2"],
      "city": "City1",
      "region": "California",
      "region_code": "CA",
      "country": "US",
      "postcode": "12345"
    },
    "shipping": {
      "shipping_method": "FREE",
      "shipping_description": "FREE"
    },
    "custom_attributes": [],
    "quote_id": 1234,
    "customer": {
      "entity_id": 123,
      "website_id": 1,
      "group_id": 1,
      "email": "customer@example.com",
      "firstname": "John",
      "middlename": "",
      "lastname": "Doe"
    }
  }
}
```

The `is_virtual` field indicates whether a product requires shipping. It is `true` for virtual, non-shippable products and `false` for physical products. Non-product lines, such as shipping, are also `false`.

Responses to commerce webhooks are expected to modify the original request body in various ways (see [`Webhook responses and logging`](../../webhooks/responses.md)). The following response example uses the `replace` operation to set the tax field and the `add` operation to add different taxes to the `tax_breakdown` array.

The key points for constructing the response are:

- The `amount` in the `tax` object represents the actual tax applied to each line item.
- The `rate` in both the `tax` and `tax_breakdown` objects is included for reference to indicate which tax rate was applied.
- The `discount_compensation_amount` corresponds to the [`hidden tax`](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/taxes/hidden-tax-calculation), which accounts for the portion of tax adjusted by discounts.
- The `customer` field will not be sent in the request payload for guest users.

```json
[
  {
    "op": "add",
    "path": "oopQuote/items/0/tax_breakdown",
    "value": {
      "data": {
        "code": "state_tax",
        "rate": 4.5,
        "amount": 5.4,
        "title": "State Tax",
        "tax_rate_key": "state_tax-4.5"
      }
    },
    "instance": "Magento\\OutOfProcessTaxManagement\\Api\\Data\\OopQuoteItemTaxBreakdownInterface"
  },
  {
    "op": "add",
    "path": "oopQuote/items/0/tax_breakdown",
    "value": {
      "data": {
        "code": "county_tax",
        "rate": 3.6,
        "amount": 4.32,
        "title": "County Tax",
        "tax_rate_key": "county_tax-3.6"
      }
    },
    "instance": "Magento\\OutOfProcessTaxManagement\\Api\\Data\\OopQuoteItemTaxBreakdownInterface"
  },
  {
    "op": "replace",
    "path": "oopQuote/items/0/tax",
    "value": {
      "data": {
        "rate": 8.1,
        "amount": 9.72,
        "discount_compensation_amount": 0
      }
    },
    "instance": "Magento\\OutOfProcessTaxManagement\\Api\\Data\\OopQuoteItemTaxInterface"
  }
]
```

### Bundle products

When a cart contains a bundle product with dynamic price, `oopQuote.items` contains one item for the bundle and one item for each product in the bundle. The `parent_code` of each product in the bundle is set to the `code` of the bundle item.

This applies only to bundle products with dynamic price. In comparison, configurable products and bundle products with fixed price are sent as a single item with a `parent_code` of `null`.

Commerce calculates the tax of the bundle item as the sum of the tax of its products and ignores any tax returned for the bundle item. Return the tax for each product in the bundle instead.

The `quantity` of a product in a bundle is its quantity in a single bundle, while its `discount_amount` applies to all bundles in the cart. Calculate the taxable amount of the product as follows:

```text
unit_price * quantity * (quantity of the parent_code item) - discount_amount
```

In the following example, the cart contains two bundles. Each bundle contains one `CHILD-A` and two `CHILD-B`.

```json
[
  { "code": "sequence-1", "sku": "BUNDLE-1", "quantity": 2, "unit_price": 436.4, "discount_amount": 0, "parent_code": null },
  { "code": "sequence-2", "sku": "CHILD-A", "quantity": 1, "unit_price": 195, "discount_amount": 39, "parent_code": "sequence-1" },
  { "code": "sequence-3", "sku": "CHILD-B", "quantity": 2, "unit_price": 120.7, "discount_amount": 0, "parent_code": "sequence-1" }
]
```

The taxable amount of `CHILD-A` is `195 * 1 * 2 - 39 = 351`, and the taxable amount of `CHILD-B` is `120.7 * 2 * 2 - 0 = 482.8`. Commerce sets the tax of `BUNDLE-1` to the sum of the tax returned for `CHILD-A` and `CHILD-B`.

## Collect adjustment taxes for credit memo

You can calculate and apply taxes to the adjustment amount of a credit memo during a refund by using the `plugin.magento.out_of_process_tax_management.api.oop_credit_memo_tax_collection.collect_taxes` webhook.

To enable this webhook, activate the [`credit_memo_tax_enabled`](tax-reference.md#create-or-modify-a-new-oope-tax-integration) setting in the active tax integration configuration.

When the credit memo amount is recalculated, a synchronous call is dispatched to the App Builder application that handles tax calculation. The response includes the calculated adjustment tax fields. This webhook is triggered only when an adjustment refund or fee amount exists, to avoid unnecessary calls.

Refer to [`actions/collect-adjustment-taxes.js`](https://github.com/adobe/commerce-checkout-starter-kit/blob/main/apps/tax-integration/src/commerce-extensibility-1/actions/collect-adjustment-taxes/index.js) for an example of how to process the request and return the tax calculation to the commerce instance. This file can serve as a template for implementing custom tax calculations.

[PaaS Only](https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions) To register a webhook, create a `webhooks.xml` [configuration file](../../webhooks/xml-schema.md) file in your module or in the root `app/etc` directory.

```xml
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_AdobeCommerceWebhooks:etc/webhooks.xsd">
    <method name="plugin.magento.out_of_process_tax_management.api.oop_credit_memo_tax_collection.collect_taxes" type="before">
        <hooks>
            <batch name="collect_taxes">
                <hook
                    name="collect_taxes"
                    url="https://<your_app_builder>.runtime.adobe.io/api/v1/web/tax-integration/collect-adjustment-taxes"
                    method="POST" timeout="10000" softTimeout="2000" priority="100" required="true"
                    fallbackErrorMessage="Adjustment tax calculation failed. Please try again later."
                >
                </hook>
            </batch>
        </hooks>
    </method>
</config>
```

[SaaS Only](https://experienceleague.adobe.com/en/docs/commerce/user-guides/product-solutions) SaaS webhooks have slightly different naming conventions. For this example, use the `plugin.out_of_process_tax_management.api.oop_credit_memo_tax_collection.collect_taxes` method.

### Payload

The App Builder application receives the following payload as an `oopCreditMemo` object, which contains the necessary data for the adjustment tax calculation. When action calculates the taxes, the response populates the `refund_tax` and `fee_tax` fields under the `adjustment` object and returns the result to the commerce instance.

```json
{
  "order_id": 25,
  "adjustment": {
    "refund": 5,
    "refund_tax": null,
    "fee": 10,
    "fee_tax": null
  },
  "items": [
    {
      "type": "simple",
      "unit_price": 38,
      "quantity": 1,
      "discount_amount": 0,
      "is_tax_included": false,
      "tax_class": "Taxable Goods",
      "custom_attributes": [],
      "sku": "24-MB03",
      "name": "Crown Summit Backpack"
    }
  ],
  "ship_from_address": {
    "street": [
      "test1",
      "test2"
    ],
    "city": "test",
    "region": "California",
    "region_code": "CA",
    "country": "US",
    "postcode": "90034"
  },
  "ship_to_address": {
    "street": [
      "6146 Honey Bluff Parkway"
    ],
    "city": "Calder",
    "region": "Michigan",
    "region_code": "MI",
    "country": "US",
    "postcode": "49628-7978"
  },
  "billing_address": {
    "street": [
      "6146 Honey Bluff Parkway"
    ],
    "city": "Calder",
    "region": "Michigan",
    "region_code": "MI",
    "country": "US",
    "postcode": "49628-7978"
  },
  "shipping": {
    "shipping_method": "flatrate_flatrate",
    "shipping_description": "Flat Rate - Fixed"
  },
  "custom_attributes": [],
  "customer_tax_class": "Retail Customer",
  "customer": {
    "entity_id": 1,
    "website_id": 1,
    "group_id": 3,
    "email": "roni_cost@example.com",
    "firstname": "Veronica",
    "middlename": "",
    "lastname": "Costello"
  }
}
```

The adjustment refund and fee amounts are tax-exclusive, and the action can simply return the calculated taxes for each item:

```json
[
  {
    "op": "replace",
    "path": "oopCreditMemo/adjustment/refund_tax",
    "value": 0.41
  },
  {
    "op": "replace",
    "path": "oopCreditMemo/adjustment/fee_tax",
    "value": 0.81
  }
]
```

## Record tax for invoices and credit memos

You can record each paid invoice and refunded credit memo with a tax provider by subscribing to the `observer.sales_order_invoice_save_after` and `observer.sales_order_creditmemo_save_after` events. The `collect_taxes` webhook only calculates an estimate while the customer shops, but tax providers also need a saved document for each invoice and refund, because merchants file their tax returns from those documents.

Commerce sends these events asynchronously, so a slow or unavailable provider doesn't delay invoice or refund creation, and I/O Events delivers a failed event again.

When you [install the app](tax-install.md#install), App Management creates the **Checkout Tax Reporting** event provider and subscribes the `record-tax-document` action to both events. The action reads Commerce through the REST API with the app's `AIO_COMMERCE_AUTH_IMS_*` credentials.

Refer to [`actions/record-tax-document/index.js`](https://github.com/adobe/commerce-checkout-starter-kit/blob/main/apps/tax-integration/src/commerce-extensibility-1/actions/record-tax-document/index.js) for an example of how to record the documents. The example saves each document in App Builder State for seven days instead of sending it to a tax provider. To connect a tax provider, replace the `recordWithProvider` function with a call to the provider's API.

### Payload

Both events send only the `entity_id` of the invoice or credit memo, and App Management adds the app ID to the event type:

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

Commerce sends `save_after` events before it commits the database transaction, so the action reads the invoice or credit memo and its order through the REST API instead of using the event data. It records only paid invoices and refunded credit memos, which both have state `2`, and skips the others.

### Tax document

The action builds the tax document from the amounts that Commerce saved, so it doesn't calculate the tax again. Each invoice and credit memo becomes its own document. For example, if an order for two shirts is invoiced one shirt at a time, the provider receives two invoice documents with half of the order's tax each.

```json
{
  "type": "invoice",
  "code": "000000011",
  "invoiceNumber": null,
  "orderNumber": "000000100",
  "orderDate": "2026-01-15",
  "date": "2026-01-16",
  "currency": "USD",
  "storeId": 1,
  "lines": [
    {
      "number": "501",
      "sku": "SHIRT",
      "productType": "simple",
      "parentOrderItemId": null,
      "quantity": 1,
      "rowTotal": 100,
      "rowTotalIncludingTax": 108.1,
      "discountAmount": 0,
      "discountTaxCompensationAmount": 0,
      "taxAmount": 8.1
    }
  ],
  "shippingAmount": 0,
  "shippingTaxAmount": 0,
  "adjustmentFee": 0,
  "adjustmentRefund": 0,
  "taxAmount": 8.1
}
```

The `number` of a line is the order item ID. Commerce doesn't calculate totals for a configurable product's child or a dynamic bundle's parent, so the document leaves those lines out. A configurable product is recorded on its parent line, and a dynamic bundle on its child lines.

For a credit memo, `invoiceNumber` is the number of its invoice. A credit memo that refunds only shipping or an adjustment has no lines. All amounts are in the order currency, and dates are the UTC date of `created_at`.

### Connect a tax provider

The `recordWithProvider` function receives the tax document and an object with the `order`, the invoice or credit memo as `salesDocument`, the original `invoice` of a credit memo, and a `signal`. Use them for the customer, addresses, exemptions, tax classes, and `base_*` amounts if the provider needs them. Pass `signal` to your HTTP client, so the request stops after 20 seconds.

Return `{ id, totalTax, duplicate }`, with `duplicate: true` if the provider already had the document. Return `totalTax` as a positive amount for credit memos too, because the action compares it with the tax that Commerce saved. If the two differ, the action returns `status: "mismatch"` and logs a warning, so you can reconcile with the provider without changing the order.

Before you use a real provider:

- Agree with the merchant and the provider on when a sale is recorded. This example records invoices when they are paid, while some providers expect the sale when the order is placed or shipped.
- Decide whether the provider calculates the tax again or records the tax that Commerce collected. Some providers support both, and a new calculation can differ from what the customer paid.
- Make sure that only one app records each sale.
- Keep document codes unique for each document type, because invoice and credit memo numbers can be equal. If several stores or environments use the same provider account, add a prefix.
- After a timeout, look up the document by its code and type before sending it again, because the provider may have saved it.
- Convert `date` and `orderDate` to the store's time zone if the provider expects a local date.
- For a credit memo, the provider may need the date of the original sale. Read it from `invoice.created_at`.
- Convert refund amounts to negative values if the provider requires them.

### Retries

I/O Events [delivers an event again](https://developer.adobe.com/events/docs/common/retry-doc) when the action returns `429` or a `5xx` status. The action returns these statuses:

- `200` when the document is recorded, was already recorded, or is skipped.
- `500` when a later delivery can succeed, for example when the invoice isn't visible through REST yet or the provider request fails.
- `400` when the invoice or credit memo data is invalid.
- `409` when a different document already uses the same code.

I/O Events doesn't retry `400` and `409`, so look for "Tax document rejected" in the action logs. I/O Events also disables the registration when most deliveries fail, so monitor the `checkout.record_tax_document.events_total` metric.

## Tax inclusive vs tax exclusive pricing

Adobe Commerce supports two pricing models for tax calculation: tax-inclusive and tax-exclusive pricing. The `is_tax_included` flag in the webhook payload indicates the model used for each line item:

- Tax-Inclusive Pricing (`is_tax_included: true`)
  - The line item's `unit_price` already includes the full tax amount.
  - The out-of-process tax module will not add the tax amount again to the row total or grand total.
  - The App Builder webhook must still set the tax amount correctly so it appears properly in the order summary.
- Tax-Exclusive Pricing (`is_tax_included: false`)
  - The line item's `unit_price` does not include tax.
  - The out-of-process tax module will add the tax amount to the row total and grand total.
  - The App Builder webhook must calculate and set the tax amount.

### Configure tax-inclusive pricing in Adobe Commerce

This configuration is set in the Adobe Commerce Admin under **Stores** > **Configuration** > **Sales** > **Tax** > **Calculation Settings**

![System > Sales > Tax > Calculation Settings](../../images/system-sales-tax-calculation-settings.png)

### Calculation examples

The following examples illustrate how tax should be calculated in both pricing models:

- Example (inclusive): Gross price 120.00, tax rate 20% → Net = 120 / 1.2 = 100.00, Tax = 20.00
- Example (exclusive): Net price 100.00, tax rate 20% → Tax = 20.00, Gross = 120.00

In the [Adobe Commerce checkout starter kit](https://github.com/adobe/commerce-checkout-starter-kit/blob/main/apps/tax-integration/src/commerce-extensibility-1/actions/collect-taxes/index.js) you can find an implementation of both pricing models.

## Update custom attributes on tax classes via Admin UI

The out-of-process tax module allows you to add custom attributes to tax classes. These attributes are useful when integrating with third-party tax systems that require standardized identifiers or additional metadata.  
For the relevant endpoints to update tax class custom attributes, see the [Tax API reference](tax-reference.md).

To simplify management, the `tax-integration` app includes a Tax Management admin UI. This single-page application, located in [`commerce-backend-ui-2`](https://github.com/adobe/commerce-checkout-starter-kit/tree/main/apps/tax-integration/src/commerce-backend-ui-2), retrieves tax classes and lets you add or edit their custom attributes directly from the UI.

![Tax Management UI](../../images/starterkit/tax-management-ui.png)

The Admin calls a Commerce REST proxy runtime action, authenticated with the logged-in admin's own IMS token, to read and update tax classes on your Commerce instance. [Admin UI SDK configuration](../../app-management/installation/admin-ui-sdk.md) describes the configuration.

Once custom attributes are assigned to tax classes, they are included in webhook requests during tax calculation.
Here's an example payload showing how the custom attributes from tax classes appear in the webhook request:

```json
{
  "oopQuote": {
    "customer_tax_class": "Retail Customer",
    "custom_attributes": {
      "tax_code": "005",
      "tax_label": "Retail"
    },
    ...
    "items": [
      {
        "tax_class": "Taxable Goods",
        "custom_attributes": {
          "tax_code": "001",
          "tax_label": "Textbook"
        },
        ...
      }
    ]
  }
}
```

## Propagate custom attributes of tax classes

The out-of-process tax module introduces support for assigning serialized custom attributes to tax classes. These attributes are then automatically associated with shopping cart data during cart creation and product addition. This allows for tax-related metadata to be included early in the checkout process and carried forward into subsequent operations:

- **Customer Tax Class > Quote**:  
  When a customer creates a shopping cart, any serialized custom attributes associated with the customer's tax class are copied to the `Quote` entity.

- **Product Tax Class > Quote Item**:  
  When a product is added to the cart, serialized custom attributes from the product's tax class are copied to the corresponding `Quote Item`.

This ensures that both the `Quote` and each `Quote Item` contain tax-relevant custom data for further processing or integration.

### Quote to Order propagation

Once the customer places an order, all serialized custom attributes already present in the `Quote` and `Quote Item` entities are automatically propagated to the `Order` and `Order Item` entities, respectively.

This propagation ensures that tax class metadata—initially attached by customer and product associations—is consistently preserved throughout the entire checkout lifecycle. This allows external systems (such as tax calculation services) to access the tax class and its serialized custom attributes using:

- REST APIs
- GraphQL queries
- Event-driven integrations using Adobe Commerce Eventing

This consistency is critical for third-party integrations that rely on tax classification metadata for compliance, reporting, or invoicing purposes.
