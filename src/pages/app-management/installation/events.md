---
title: Events
description: Configure event subscriptions for your App Builder application
keywords:
  - App Builder
  - Extensibility
  - App Management
  - Events
---

# Events

The `eventing` field in your `app.commerce.config` file allows you to configure event sources for your application. There are two types of event sources:

* **commerce** (for Adobe Commerce events).
* **external** (for third-party events).

## Commerce events

Commerce events are triggered by actions within Adobe Commerce, such as order placement or catalog updates.

```js
import { defineConfig } from "@adobe/aio-commerce-lib-app/config"

export default defineConfig({
  metadata: {
    // ...
  },
  eventing: {
    commerce: [
      {
        provider: {
          label: "My Commerce Events",
          description: "Events from Adobe Commerce",
        },
        events: [
          {
            name: "plugin.order_placed",
            label: "Order Placed",
            fields: [
              { name: "order_id" },
              { name: "customer_id" },
            ],
            runtimeActions: ["my-package/handle-order"],
            description: "Triggered when an order is placed",
          },
          {
            name: "observer.catalog_product_save_after",
            label: "Product Price Updated",
            fields: [
              { name: "price" },
              { name: "sku" },
            ],
            rules: [
              {
                field: "price",
                operator: "lessThan",
                value: "300.00",
              },
            ],
            runtimeActions: ["my-package/handle-product"],
            description: "Triggered when a product is saved with price filter",
          },
        ],
      },
    ],
  },
});
```

### Commerce event properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Event name. Must start with `plugin.` or `observer.` followed by lowercase letters and underscores. |
| `label` | string | Yes | Display name for the event. Maximum 100 characters. |
| `description` | string | Yes | Description of the event. Maximum 255 characters. |
| `fields` | array | Yes | Array of field objects with `name` (required) and `source` (optional) properties. |
| `rules` | array | No | Array of filtering rules. See [Event rules](#event-rules). |
| `runtimeActions` | array | Yes | Array of runtime actions to invoke (format: `package/action`). |
| `destination` | string | No | Destination for the event. Must be a valid destination name. |
| `env` | array | No | Restricts the event to **PaaS** (`paas`) and/or **SaaS** (`saas`). Omit or specify both to apply to all environments. |
| `hipaa_audit_required` | boolean | No | Indicates whether the event requires HIPAA audit. |
| `priority` | boolean | No | Indicates whether the event is high priority. |
| `force` | boolean | No | Indicates whether the event should be forced. |

### Event rules

Rules filter events before they reach your runtime actions:

| Property | Type | Description |
|----------|------|-------------|
| `field` | string | The field name to filter on. |
| `operator` | string | Comparison operator: `greaterThan`, `lessThan`, `equal`, `regex`, `in`, `onChange`. |
| `value` | string | The value to compare against. |

## Tune runtime action limits

Event subscriptions identify the runtime actions to invoke. Configure memory and action/container concurrency on each action in your App Builder `app.config.yaml`, not in the event definition in `app.commerce.config`.

The following example raises memory and lowers concurrency for an event handler:

```yaml
runtimeManifest:
  packages:
    my-package:
      actions:
        handle-order:
          function: actions/handle-order/index.js
          runtime: nodejs:24
          limits:
            memory: 1024
            concurrency: 20
```

Adobe I/O Runtime defaults to 256 MB of memory and 200 concurrent invocations per action container. Sudden increases in event traffic and retries can cause memory exhaustion when an action does not have enough memory for its workload. Increasing memory, lowering concurrency, or both can give each invocation more headroom. The example values are a starting point, not a recommendation for every app. Load-test your actions and adjust the values for your workload.

Use the `memory` and `concurrency` fields supported by the [App Builder configuration reference](https://developer.adobe.com/app-builder/docs/guides/app_builder_guides/configuration/configuration). For supported ranges and Runtime behavior, see [Runtime system settings](https://developer.adobe.com/app-builder/docs/guides/runtime_guides/system-settings) and the [throughput tuning guide](https://adobedocs.github.io/adobeio-runtime/guides/throughput_tuning.html). Review runtime activation logs or the Developer Console Runtime Activations view for memory-exhaustion errors after deployment.

## External events

External events are triggered by third-party services outside Adobe Commerce.

```js
eventing: {
  external: [
    {
      provider: {
        label: "External Events Provider",
        description: "Events from third-party services",
      },
      events: [
        {
          name: "webhook_received",
          label: "Webhook Received",
          description: "Triggered when a webhook is received",
          runtimeActions: ["my-package/handle-webhook"],
        },
      ],
    },
  ],
}
```

### External event properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `name` | string | Yes | Event name. Word characters, hyphens, underscores, and dots allowed. |
| `label` | string | Yes | Display name for the event. Maximum 100 characters. |
| `description` | string | Yes | Description of the event. Maximum 255 characters. |
| `runtimeActions` | array | Yes | Array of runtime actions to invoke. |
| `env` | array | No | Restricts the event to **PaaS** (`paas`) and/or **SaaS** (`saas`). Omit or specify both to apply to all environments. |
| `hipaa_audit_required` | boolean | No | Indicates whether the event requires HIPAA audit. |

## Provider configuration

Both commerce and external event sources require a provider configuration:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `label` | string | Yes | Display name for the provider. Maximum 100 characters. |
| `description` | string | Yes | Description of the provider. Maximum 255 characters. |
| `key` | string | No | Optional unique key for the provider. Maximum 50 characters, alphanumeric with hyphens. |

## Related topics

[Webhooks](webhooks.md): Learn how to declare Commerce webhook subscriptions in `app.commerce.config` for App Management
