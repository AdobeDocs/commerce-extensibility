---
title: Webhooks
description: Configure webhooks in the app.commerce.config file to receive real-time HTTP callbacks when Commerce events occur, such as order creation.
keywords:
  - App Builder
  - Extensibility
  - App Management
  - Webhooks
---

# Webhooks

The `webhooks` field in your `app.commerce.config` file declares [Adobe Commerce webhook](../../webhooks/index.md) subscriptions for your application and configures the subscriptions in the merchant's Admin. Webhooks allow your app to make calls to third-party systems synchronously.

Use [Events](./events.md) and webhooks when you need both asynchronous event delivery and synchronous hooks inside Commerce processes.

## Responsibilities by role

Webhook configuration spans both the developer who ships the app and the merchant who associates it with Commerce:

* **App developers** declare webhooks in the `webhooks` field of `app.commerce.config`. That manifest is what App Management uses to know which webhook subscriptions belong to your app.
* **Merchants** usually get webhooks from that manifest without extra setup. See [Install and access App Management](https://experienceleague.adobe.com/en/docs/commerce/app-management/install#access-app-management) and [Commerce webhooks and apps](https://experienceleague.adobe.com/en/docs/commerce/app-management/install#commerce-webhooks-and-apps) for more information on how to configure Adobe Commerce.

## Webhook entries

Add a `webhooks` array at the top level of `defineConfig`. When present, it must contain **at least one** entry.

Each entry must use **one** of these patterns (not both):

* **`runtimeAction`**. No `url` inside `webhook`. The runtime action (format `package/action`) supplies the webhook URL at runtime. The optional `requireAdobeAuth` property controls Adobe auth on that resolution path.
* **Explicit `url`**. The nested `webhook` object includes a valid absolute `https` URL. Do not set `runtimeAction` on the entry, or your configuration will be flagged as invalid.

Each webhook entry uses the following properties:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | Yes | Display label in App Management. |
| `description` | string | Yes | Description shown in App Management. |
| `category` | string | No | Used for webhook conflict resolution when multiple apps are using the same webhooks. Possible values are one of `validation`, `append`, or `modification`. |
| `env` | array | No | Restricts the webhook to **PaaS** (`paas`) and/or **SaaS** (`saas`). Omit or specify both to apply to all environments. |
| `runtimeAction` | string | Conditional | Required when not using an explicit `url` in `webhook`. Runtime action that resolves the webhook URL. |
| `requireAdobeAuth` | boolean | No | When using `runtimeAction`, indicates whether Adobe authentication is required. Must match the `require-adobe-auth` setting for that runtime action in `app.config.yaml`. |
| `webhook` | object | Yes | Webhook method, hook identity, HTTP method, and optional fields, rules, headers, timeouts, and either a `url` or no `url` (if `runtimeAction` is set). |

### Webhook category property

Webhooks are divided into three categories, ordered from lowest to highest potential for conflicts with other applications:

* `validation`: Used only for validation purposes; returns only `success` or `validation` operations.
* `append`: Appends data to the result without modifying existing data. For example, adding a shipping method on the checkout page.
* `modification`: Modifies Commerce data with `add`, `replace`, and `remove` operations.

<InlineAlert variant="warning" slots="text"/>

If you're not sure whether to choose `append` or `modification`, use `modification`. Choosing the wrong category doesn't block installation when there are possible conflicts; it only warns the user before install.

### Nested `webhook` object

The `webhook` object contains the following properties:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `webhook_method` | string | Yes | Commerce webhook method (for example, `observer.catalog_product_save_after`). |
| `webhook_type` | string | Yes | Must be `before` or `after`. |
| `batch_name` | string | Yes | Batch identifier. Letters, numbers, and underscores only. |
| `hook_name` | string | Yes | Hook identifier within the batch. Same character rules as `batch_name`. |
| `method` | string | Yes | HTTP method for the outbound request. Must be `POST`, `PUT`, `DELETE`, or `GET`. |
| `url` | string | Conditional | Absolute HTTPS URL. Required when the entry does **not** use `runtimeAction`. Omit when using `runtimeAction`. |
| `batch_order` | number | No | Positive number; order among batches. |
| `priority` | number | No | Positive priority hint. |
| `required` | boolean | No | Indicates whether the hook is required. |
| `soft_timeout` | number | No | Positive soft timeout. |
| `timeout` | number | No | Positive timeout. |
| `fallback_error_message` | string | No | Message if the webhook fails. |
| `ttl` | number | No | Positive TTL for cached responses, when applicable. |
| `fields` | array | No | Payload field mapping. Each item: `name` (required), `source` (optional). |
| `rules` | array | No | Conditional execution. Each item: `field`, `operator`, `value` (all strings). |
| `headers` | array | No | Outbound headers. Each item: `name`, `value`. |

For the full property reference, see [Webhooks API](../../webhooks/api.md).

## Example with explicit URL

```js
import { defineConfig } from "@adobe/aio-commerce-lib-app/config"

export default defineConfig({
  metadata: {
    // ...
  },
  webhooks: [
    {
      label: "Product save notification",
      description: "POST to your endpoint after a product is saved",
      category: "append",
      webhook: {
        webhook_method: "observer.catalog_product_save_after",
        webhook_type: "after",
        batch_name: "product_batch",
        hook_name: "notify_external",
        method: "POST",
        url: "https://my-app.example.com/webhooks/product-save",
        headers: [
          { name: "Authorization", value: "Bearer ${token}" },
        ],
        fields: [
          { name: "sku", source: "product.sku" },
        ],
      },
    },
  ],
});
```

## Example with runtime action

Use this pattern so the webhook can execute a `runtimeAction` in the project.

```js
import { defineConfig } from "@adobe/aio-commerce-lib-app/config"

export default defineConfig({
  metadata: {
    // ...
  },
  webhooks: [
    {
      label: "Cart validation",
      description: "Runtime-resolved endpoint for cart validation",
      category: "validation",
      runtimeAction: "my-package/resolve-webhook-url",
      requireAdobeAuth: true,
      webhook: {
        webhook_method: "observer.checkout_cart_product_add_after",
        webhook_type: "after",
        batch_name: "cart_validation",
        hook_name: "stock_check",
        method: "POST",
        rules: [
          { field: "product.qty", operator: "greaterThan", value: "0" },
        ],
      },
    },
  ],
});
```

After changing `webhooks`, rebuild and deploy your app so the `pre-app-build` hook refreshes generated artifacts. See [Build and deploy](../build-deploy.md) for more information.

## Tune runtime action limits

When a webhook uses a runtime action to process work, configure memory and action/container concurrency on that action in your App Builder `app.config.yaml`. These limits are not configured in the webhook entry in `app.commerce.config`.

The following example raises memory and lowers concurrency for an action:

```yaml
runtimeManifest:
  packages:
    my-package:
      actions:
        handle-webhook:
          function: actions/handle-webhook/index.js
          runtime: nodejs:24
          limits:
            memory: 1024
            concurrency: 20
```

Adobe I/O Runtime defaults to 256 MB of memory and 200 concurrent invocations per action container. Bursty traffic can cause memory exhaustion when an action does not have enough memory for its workload. Increasing memory, lowering concurrency, or both can give each invocation more headroom. The example values are a starting point, not a recommendation for every app. Load-test your actions and adjust the values for your workload.

Use the `memory` and `concurrency` fields supported by the [App Builder configuration reference](https://developer.adobe.com/app-builder/docs/guides/app_builder_guides/configuration/configuration). For supported ranges and Runtime behavior, see [Runtime system settings](https://developer.adobe.com/app-builder/docs/guides/runtime_guides/system-settings) and the [throughput tuning guide](https://adobedocs.github.io/adobeio-runtime/guides/throughput_tuning.html). Review runtime activation logs or the Developer Console Runtime Activations view for memory-exhaustion errors after deployment.

## Handler implementation (optional)

When your runtime action **handles** the HTTP callback from Commerce, you build the response body with [Webhook operations](../../webhooks/responses.md) (success, exception, add, replace, remove). The [`@adobe/aio-commerce-lib-webhooks`](https://github.com/adobe/aio-commerce-sdk/tree/main/packages/aio-commerce-lib-webhooks) package (responses entry point) provides optional helpers for that workflow. Declaring webhooks in `app.commerce.config` does not require installing it.

## Related documentation

* [Install and access App Management](https://experienceleague.adobe.com/en/docs/commerce/app-management/install#access-app-management) (Experience League): user guide for App Management in the Admin.
* [Adobe Commerce Webhooks](../../webhooks/index.md): product concepts and Admin behavior.
* [Webhook responses](../../webhooks/responses.md): operation types for handler actions.
