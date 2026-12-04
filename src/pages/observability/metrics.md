---
title: Metrics reference
description: Learn which webhook and event metrics Adobe Commerce exports and what they measure.
keywords:
  - Extensibility
  - Observability
  - OpenTelemetry
  - Webhooks
  - Events
---

# Metrics reference

The Adobe Commerce observability module exports OpenTelemetry metrics for webhooks and events. Use these metrics to monitor delivery volume, successful deliveries, rate limiting, and latency.

To receive these metrics, [configure an observability subscription](configuration.md) with the **Type** set to `metrics` and select the **Webhooks** or **Eventing** component, or both. For Adobe Commerce on-premises and Cloud infrastructure (PaaS) projects, also [set up the message queue](installation.md#set-up-the-message-queue) to process metrics.

**Counter** metrics count occurrences, such as delivery attempts or successful deliveries. **Histogram** metrics record a distribution of measurements, such as response times. All time measurements listed below are in milliseconds.

## Webhooks

| Metric | Type | Description |
| --- | --- | --- |
| `webhook_delivery_count` | Counter | Counts each webhook delivery attempt, immediately before the HTTP request is sent. An attempt does not indicate a successful delivery. |
| `webhook_delivery_success_count` | Counter | Counts successful webhook deliveries. |
| `webhook_delivery_429_count` | Counter | Counts webhook deliveries rejected with HTTP 429 (Too Many Requests). Use this metric to identify rate limiting by the destination. |
| `webhook_response_time_ms` | Histogram | Records the HTTP transfer time for a webhook request, in milliseconds. |

## Events

| Metric | Type | Description |
| --- | --- | --- |
| `event_delivery_count` | Counter | Counts events written to Commerce event storage and queued for delivery. It does not count delivery attempts or confirm successful delivery. |
| `event_delivery_success_count` | Counter | Counts individual events acknowledged as successfully delivered from Commerce in a batch, not the number of batches. |
| `event_acknowledge_time_ms` | Histogram | Records the elapsed time, in milliseconds, between an event's creation and its delivery acknowledgment. This includes the time spent waiting in Commerce before delivery. |

<InlineAlert variant="info" slots="text"/>

For event metrics, delivery acknowledgment confirms delivery from Commerce to the eventing infrastructure. It does not confirm delivery to an App Builder or Adobe I/O Events registration, or completion of downstream event processing.
