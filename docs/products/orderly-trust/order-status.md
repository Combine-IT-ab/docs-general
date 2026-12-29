---
title: "Business Central order status: set by your own rules"
description: "Give sales orders in Business Central a status that follows your own order flow. Orderly Trust sets it by rules on the order header and the order lines."
summary: "Orderly Trust by CombineIT gives each sales order in Business Central a status that follows your own order flow. You create the statuses and the rules yourself, with conditions on the sales header and the sales lines. The status can be sent to external systems such as an e-commerce platform."
lang: en
translation_key: orderly-trust-order-status
product: orderly-trust
type: feature
keywords:
  - business central order status
  - business central sales order status
faq:
  - question: "Can I create my own order statuses in Business Central?"
    answer: "Yes, with Orderly Trust. You create the statuses in WCM Order Statuses and decide when each one is set with rules and conditions. No development is needed."
  - question: "Can the order status be sent to a web shop?"
    answer: "Yes. Every status change creates an order status entry in Business Central, and Web Connect can send it to the web shop."
  - question: "Can the order status show returns and refunds?"
    answer: "No. The status belongs to the open sales order. When the order is deleted after invoicing, its status entries are deleted too."
last_reviewed: 2026-12-29
---
# Business Central order status: set by your own rules

Orderly Trust by CombineIT gives each sales order in Business Central a status that follows your own order flow. You create the statuses and the rules yourself, with conditions on the sales header and the sales lines. The status can be sent to external systems such as an e-commerce platform.

## When to use it

The standard status on a sales order shows for example if the order is open or released. It does not show if the order is being picked, partly shipped or waiting for a backorder. With Orderly Trust you define the statuses you need.

An example of an order flow:

| Status | Meaning |
|---|---|
| Processing | The order is released |
| Partly shipped, with backorder | Something is shipped and the rest will be delivered later |
| Partly shipped, no backorder | Something is shipped and the rest will not be delivered |
| Shipped | The whole order is shipped |

## How it works

1. Each status has a code, descriptions in Swedish and English, and a style.
2. Each status has a rule, and each rule has one or more conditions on the sales header or the sales lines.
3. When all conditions of a rule are met, the order gets the status. If several rules are met at the same time, **Status Change Sorting** decides which status wins.
4. Every status change is saved as an order status entry.

## Pages

| Page | Purpose |
|---|---|
| **WCM Order Statuses** | The statuses: code, document type, descriptions, style and sorting. |
| **Order Status Rules** | One rule per status: trigger and whether the rule is enabled. |
| **Order Status Conditions** | The conditions of each rule. |

To set them up, follow [How to create or edit an order status and its conditions](../../how-to/orderly-trust/create-or-edit-order-status.md).

## When the status is updated

| Trigger | When the condition is checked | Use it for |
|---|---|---|
| **On Modify** | When the order is modified | Fields that are stored on the order |
| **On Schedule** | When the job queue runs codeunit **12096920 WCM Update Order Status** | Calculated fields (FlowFields), such as a WMS status, that change without the order being modified |

## Send the order status to a web shop

[Web Connect](../web-connect/README.md) can send the status to an external system. Use an [outgoing sync trigger](../web-connect/general/outgoing-mapping/outgoing-sync-triggers.md) on the table **WCM Order Status Entry**, so that a message is sent each time a new entry is created. A trigger on the sales order is not enough, because the order itself is not always modified when the status changes.

For an example, see [Business Central to Norce Commerce: order status](../web-connect/integrations/norce/flows/order-status.md).

> ⚠️ A status that is sent to an external system can trigger emails to your customers. Test new statuses and rules in a test environment first.

## Limitations

- The status belongs to the open sales order. When the order is deleted, for example after invoicing, its status entries are deleted too.
- Returns and refunds are therefore not covered.

## Frequently asked questions

### Can I create my own order statuses in Business Central?

Yes, with Orderly Trust. You create the statuses in WCM Order Statuses and decide when each one is set with rules and conditions. No development is needed.

### Can the order status be sent to a web shop?

Yes. Every status change creates an order status entry in Business Central, and Web Connect can send it to the web shop.

### Can the order status show returns and refunds?

No. The status belongs to the open sales order. When the order is deleted after invoicing, its status entries are deleted too.

## Related

- [Orderly Trust for Business Central](README.md)
- [Clear backorders](backorders.md)
- [How to create or edit an order status and its conditions](../../how-to/orderly-trust/create-or-edit-order-status.md)
