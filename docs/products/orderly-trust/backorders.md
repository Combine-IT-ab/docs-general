---
title: "Business Central backorders: clear what will not be delivered"
description: "Clear backorders in Business Central with Orderly Trust. Partly shipped sales orders are adjusted to the shipped quantity and cancelled lines are saved."
summary: "Orderly Trust by CombineIT clears backorders in Business Central. Sales orders with the shipping advice Partial no Backorder are adjusted to the quantity that was shipped, and the lines that could not be delivered are saved as cancelled order lines. Orders that will not be delivered at all are marked for cancellation and deleted by a separate report."
lang: en
translation_key: orderly-trust-backorders
product: orderly-trust
type: feature
keywords:
  - business central backorders
  - cancel backorder
  - cancel sales order
faq:
  - question: "How do I clear backorders in Business Central?"
    answer: "With Orderly Trust, set the shipping advice Partial no Backorder on the sales order and run the report WCM Clear Back Order. When the order has been partly shipped and invoiced, the report changes the quantity on each line to the shipped quantity, so no backorder remains."
  - question: "What happens to an order where nothing can be delivered?"
    answer: "If the order meets the condition in Orderly Trust Setup, the report WCM Clear Back Order sets the field Mark for Cancel. A separate Orderly Trust report then deletes the order."
  - question: "Can the web shop be told which lines were cancelled?"
    answer: "Yes. The lines that could not be delivered are saved in a table for cancelled order lines, and Web Connect can send them to the e-commerce platform."
last_reviewed: 2026-12-29
---
# Business Central backorders: clear what will not be delivered

Orderly Trust by CombineIT clears backorders in Business Central. Sales orders with the shipping advice **Partial no Backorder** are adjusted to the quantity that was shipped, and the lines that could not be delivered are saved as cancelled order lines. Orders that will not be delivered at all are marked for cancellation and deleted by a separate report.

## When to use it

In standard Business Central, a sales order has the shipping advice Partial or Complete. With Partial, the quantity that was not shipped stays on the order as a backorder until someone handles it.

Orderly Trust adds a third option, **Partial no Backorder**: ship what is available and do not keep the rest. It is useful when you do not deliver backorders, for example for web shop orders.

## What is handled

| Situation | What Orderly Trust does | How the order is removed |
|---|---|---|
| The order is partly shipped | Changes the quantity on the lines to the shipped quantity | The standard report **Delete Invoiced Sales Orders** (299) |
| Nothing on the order will be delivered | Marks the order for cancellation | The Orderly Trust report that deletes sales orders |

Backorder management also supports transfer orders. If a sales order was created by an intercompany flow from another company's purchase order, the purchase order is updated with the new quantities too.

## Fields, setup and reports

| Name | Type | Purpose |
|---|---|---|
| **Shipping Advice** = **Partial no Backorder** | Field on the sales order | Required for the order to be handled when backorders are cleared. |
| **WCM Mark for Cancel** | Field on the sales order | Shows that the whole order is cancelled. Set by the report **WCM Clear Back Order**. |
| Table view for automatic cancellation of sales orders | Setting in **Orderly Trust Setup** | The condition that decides which orders will not be delivered at all. It is usually based on an external WMS status. |
| **WCM Clear Back Order** (12096900) | Report | Adjusts partly shipped orders and marks orders for cancellation. |
| Delete sales orders | Report in Orderly Trust | Deletes orders that are marked for cancellation. |
| Cancelled order lines | Table in Orderly Trust | Holds the order lines that could not be delivered. |

## Partly shipped order

1. The order is released, has the shipping advice **Partial no Backorder**, and is partly shipped and invoiced.
2. The report **WCM Clear Back Order** changes the quantity on each line to the shipped quantity. The original quantity is saved on the line as the initial quantity.
3. The adjusted lines are saved as cancelled order lines. An integration can send them to the e-commerce platform.
4. The order is now completely shipped. The standard report **Delete Invoiced Sales Orders** (299) removes it.

## Order that will not be delivered at all

1. The order meets the condition for automatic cancellation in **Orderly Trust Setup**.
2. The report **WCM Clear Back Order** sets **WCM Mark for Cancel** on the order.
3. An integration can read the mark and tell the e-commerce platform that the order is cancelled.
4. The Orderly Trust report for deleting sales orders deletes the order. A separate report is needed because the order is never invoiced, so the standard report never removes it.

> ⚠️ Set the filters on the report that deletes sales orders with care. Use the same filter as the condition in Orderly Trust Setup, together with **WCM Mark for Cancel** = Yes. Otherwise orders that should be kept can be deleted.

> ⚠️ If an integration sends the cancellation to another system, schedule the deletion so that the integration has time to run first.

## Orders in two companies with Easy Connect

When [Easy Connect](../easy-connect/README.md) syncs the sales order between a selling company and a central company, the order has to be cleared in both.

- **Partly shipped order:** the steps are the same as above and are done in both companies.
- **Order that will not be delivered at all:** the condition is met in the central company, and Easy Connect syncs **WCM Mark for Cancel** to the selling company. The report that deletes sales orders is run in both companies.

The information to the e-commerce platform can be sent from either company.

## Frequently asked questions

### How do I clear backorders in Business Central?

With Orderly Trust, set the shipping advice Partial no Backorder on the sales order and run the report WCM Clear Back Order. When the order has been partly shipped and invoiced, the report changes the quantity on each line to the shipped quantity, so no backorder remains.

### What happens to an order where nothing can be delivered?

If the order meets the condition in Orderly Trust Setup, the report WCM Clear Back Order sets the field Mark for Cancel. A separate Orderly Trust report then deletes the order.

### Can the web shop be told which lines were cancelled?

Yes. The lines that could not be delivered are saved in a table for cancelled order lines, and [Web Connect](../web-connect/README.md) can send them to the e-commerce platform.

## Related

- [Orderly Trust for Business Central](README.md)
- [Order status](order-status.md)
- [Easy Connect Sync Data Fields](../easy-connect/sync-data-fields.md)
