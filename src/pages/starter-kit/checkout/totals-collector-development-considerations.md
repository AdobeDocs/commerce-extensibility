---
title: Totals collector development considerations
description: Learn about important considerations when implementing out-of-process discount, custom fee, and item pricing integrations in the checkout starter kit.
keywords:
  - App Builder
  - Extensibility
---

# Totals collector development considerations

When implementing out-of-process totals collector integrations, consider response model constraints, discount composition behavior, and failure handling. These considerations help keep totals collection predictable and checkout performance reliable. The [Identify cart items](#identify-cart-items) and [Quote data](#quote-data) sections apply to the discount, custom fees, and item prices webhooks. The other sections focus on the discount webhook. For custom fee considerations, see [Custom fees use cases](totals-collector-fees.md), and for item pricing considerations, see [Item pricing use cases](totals-collector-item-prices.md).

## Identify cart items

Read item data from `shippingAssignment.items`. It lists every item in the current calculation, including the child items of bundle and configurable products and the items added in the current request, with their current quantities and amounts. Don't read item data from `quote.items`. Its content depends on how Commerce loaded the cart in that request: it can be empty, it can list only the visible items that were loaded with the cart, or it can hold quantities from before the current change. It has no child items, and it can leave out the items added in the current request until the cart is saved and loaded again.

In the request that adds a product to the cart, Commerce collects totals before it saves the new items. In those calls, a new item has no `item_id`, and its child items have no `parent_item_id`. To identify items in every call, each item in `shippingAssignment.items` has these fields:

- `line_key` identifies the item within the cart, for example `item-2`. Treat it as an opaque string.
- `parent_line_key` is the `line_key` of the parent item, such as the bundle or configurable product that a child item belongs to. It is `null` for top-level items.

`shippingAssignment.items` lists only products, including virtual, downloadable, and gift card products, so every item has a `line_key`. Shipping and fees are not items and have no `line_key`. To find the child items of a parent item, select the items whose `parent_line_key` equals the parent's `line_key`. The `qty` of a child item is the quantity for one unit of its parent, so multiply it by the parent's `qty` to get the total quantity.

Within one request, an item keeps the same `line_key` in every shipping, totals, and tax webhook call, including the calls that run before and after the cart is saved. The keys are assigned for each request from the order of the items in the cart. An unchanged cart usually gets the same keys in the next request, so Commerce can reuse cached responses, but this isn't guaranteed. When items are added or removed, the keys of other items can change in the next request, so don't store a `line_key` or use it across requests. Use `item_id` when you need a reference that outlasts the request.

Use `line_key` to refer to an item in a response:

- In the item prices webhook, set `line_key` in a `price_updates` entry. See [Item price use cases](totals-collector-item-prices.md#price-update-object-fields).
- In the discount webhook, list the item's `line_key` in `discount_item_id_array`. See [Totals collector use cases](totals-collector-use-cases.md#result-object-discount-handler).

The [shipping webhook](shipping-use-cases.md#identify-cart-items) sends the same `line_key` and `parent_line_key` on `rateRequest.all_items`, and the [tax webhook](tax-use-cases.md#identify-cart-items) sends the same `line_key` for each product item in `oopQuote.items`.

## Quote data

Use the `quote` object for cart-level data, such as `customer_id` or `coupon_code`, and read item data from `shippingAssignment.items`. If your app doesn't use the `quote` object, leave it out of the hook fields, or select only the `quote` fields that your app reads.

Some `quote` values change type between the calls of one request, because they are set in memory before the cart is saved and read from the database after it is loaded. For example, `store_id` can be `1` in one call and `"1"` in the next, and `customer_group_id`, `customer_is_guest`, and `is_virtual` can be `null` before the cart is saved and `"0"` after it is loaded. Convert these values before you compare them.

Commerce reuses a webhook response for a later call with the same URL, body, and headers. It does this within the same request even when the webhook has no cache TTL, and across requests when it has one. See the `ttl` attribute in [Webhook XML schema](../../webhooks/xml-schema.md#hook-element). If a value that changes type is in the request body, the body of the next call is different, so Commerce calls your app again.

## External discount engine

Use an external service (such as a promotion engine, loyalty platform, or headless discount API) to decide discount rules. Your App Builder action receives the quote/totals payload, calls the external API, and returns the JSON Patch with a `result` object and optional item-level patches. Commerce applies the changes and the discount appears in cart and checkout.

## Conditional discounts

Implement logic in your action based on cart content, customer group, or other quote/address data from the payload. Return `base_discount: 0` or omit a `result` replace to apply no discount. You can still return other patch operations if needed.

## Multiple or stacked discounts

The webhook supports a single `result` object per invocation. To model multiple discount lines, include several entries in `discount_description_array` and `discount_rule_id_array`; the handler adds them to the address extension attributes and GraphQL discount list. Alternatively, aggregate multiple rules in your external service and return one combined result.

## No discount (fallback)

If your endpoint fails or times out, the webhook framework uses the configured `fallbackErrorMessage` and no out-of-process modifications are applied. Ensure your endpoint is fast and resilient so totals collection remains reliable.
