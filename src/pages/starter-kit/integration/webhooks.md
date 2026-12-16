---
title: Realtime integrations
description: Something
keywords:
 - Extensibility
 - App Builder
 - API Mesh
 - Events
 - REST
 - Starter Kit
 - Tools
---

# Real-time integrations

The following sections demonstrate all the real-time integrations that Adobe Commerce Extensibility Integration Kit has to offer, including the synchronous webhook action and an example implementation of a webhook.

## Synchronous webhook action

<Fragment src="/_includes/actions.md" />

The contents of the `./actions/webhook` directory expose a webhook that can be invoked synchronously from Commerce to affect the behavior of a particular business flow.

The `./actions/webhook/check-stock` folder provides a [reference implementation](#webhooks-example) of a synchronous webhook action.

To get the URL of the webhook, run the following command:

```bash
aio runtime action get webhook/check-stock --url
```

## Tune runtime action limits

If a synchronous webhook action handles sudden increases in traffic or memory-intensive work, configure its memory and action/container concurrency in the action's `actions.config.yaml` file. Adobe I/O Runtime defaults to 256 MB of memory and 200 concurrent invocations per action container.

For example, add `limits` to the action declaration:

```yaml
check-stock:
  function: check-stock/index.js
  web: 'yes'
  runtime: nodejs:16
  limits:
    memory: 1024
    concurrency: 20
```

Increasing memory, lowering concurrency, or both can give each invocation more headroom. The example values are a starting point, not a recommendation for every integration. Load-test your action and adjust the values for your workload. Configure the values in your project source so they are retained when you deploy.

Use the `memory` and `concurrency` fields supported by the [App Builder configuration reference](https://developer.adobe.com/app-builder/docs/guides/app_builder_guides/configuration/configuration). For supported ranges and Runtime behavior, see [Runtime system settings](https://developer.adobe.com/app-builder/docs/guides/runtime_guides/system-settings) and the [throughput tuning guide](https://adobedocs.github.io/adobeio-runtime/guides/throughput_tuning.html). Review runtime activation logs or the Developer Console Runtime Activations view for memory-exhaustion errors after deployment.

By default, `synchronous webhook` actions have the following response:

<CodeBlock slots="heading, code" repeat="2" languages="javascript, javascript" />

### Success

```js
// ./actions/responses.js#webhookSuccessResponse
return {
  statusCode: 200,
  body: {
    op: 'success'
  }
}
```

### Failure

```js
// ./actions/responses.js#webhookSuccessResponse
return {
  error: {
    statusCode: 200,
    body : {
      op: 'exception'
      message: 'YOUR ERROR MESSAGE'
    }
  }
}
```

## Webhooks example

The Adobe Commerce integration starter kit can use the [Adobe Commerce webhook module](../../webhooks/index.md) to allow intercepting flows in Adobe Commerce.

This reference implementation makes a real-time query to a third-party system to determine whether the product a shopper placed in their cart is in stock.

<InlineAlert variant="info" slots="text"/>

If you do not want to implement webhooks, comment out the `webhook` section of the starter kit's `app.config.yaml` file before running `aio app deploy`.

Webhooks are enabled by default. If you initially disabled webhooks, you can reenable them by uncommenting the `webhook` section of the `app.config.yaml` file. Additionally, you will need to redeploy the project and repeat the [onboarding process](create-integration.md#onboarding).

The runtime action included is in the starter kit package in the following location:

- `actions/webhook/check-stock/index.js`

<InlineAlert variant="info" slots="text"/>

You must implement the stock-checking logic on an external service.

### Configure webhook

<InlineAlert variant="info" slots="text"/>

Creating a webhook in the Admin configuration is temporarily disabled, due to changes in [Webhooks](../../webhooks/release-notes.md#version-150). Instead, [create a webhook from an `xml` file](../../webhooks/hooks.md).

Follow admin configuration to modify your webhook and define the connection between Adobe Commerce and your backoffice system using the `observer.checkout_cart_product_add_before` method.

```json
{
  "data": {
    "cart_id": "cart id",
    "items": [
      {
        "item_id": 1,
        "sku": "Product-SKU",
        "qty": "Cart item qty"
      }
    ]
  }
}
```

### Validation

The following parameters are required:

- `data`
- `data.cart_id`
- `data.items`

Sample validation logic is provided in the following location in the starter kit package.

- `webhook\check-stock\validator.js`

You can modify this file to add more validations to the `validateData` method, if necessary.

#### Business logic

The example runtime action `webhook\check-stock\index.js` references the `checkAvailableStock()` method in the `webhook\check-stock\stock.js` file. You must add custom business logic to the `params` in the `stock.js` file to test authentication with your third-party backoffice system.

You can also add custom responses.

### Modify `.env` parameters

You can access any environment parameters from `params`. Add any required parameters to the `actions/webhook/check-stock/actions.config.yaml` under `check-stock -> inputs`:

```yaml
check-stock:
  function: check-stock/index.js
  web: 'yes'
  runtime: nodejs:16
  inputs:
    LOG_LEVEL: debug
    
    HERE_YOUR_PARAM: $YOUR_CUSTOM_PARAMETER
    
  annotations:
    require-adobe-auth: false
    final: true
```

### Responses

Error response:

```javascript
return {   
  statusCode: 200,
  body: {
    op: 'exception',
    message: 'Error message'
  }
}
```

Success response:

```javascript
return {
  statusCode: 200,
  body: {
    op: 'success'
  }
}
```

<InlineAlert variant="info" slots="text"/>

These responses are defined in `webhook\check-stock\index.js` and are adapted from the [Commerce webhook responses](../../webhooks/responses.md#responses). You can modify the response implementation in your code as needed.
