---
title: "Business Central and Ongoing WMS: returns"
description: "Web Connect sends sales return orders from Business Central to Ongoing WMS, linked to the original order, and posts the return receipt when the goods arrive."
summary: "A customer return is registered as a sales return order in Business Central, copied from the posted shipment or invoice. Web Connect sends it to Ongoing WMS, either as a return order linked to the original Ongoing order or as an inbound order. When the warehouse has received the goods, the return receipt is posted in Business Central, so refund, VAT and stock follow the original sale."
slug: integrations/business-central-ongoing/returns
lang: en
translation_key: integration-ongoing-returns
product: web-connect
type: integration-flow
system: "Ongoing WMS"
system_category: "warehouse (WMS)"
keywords:
  - business central ongoing returns
  - ongoing wms return order business central
faq:
  - question: "Should returns be sent as return orders or as inbound orders in Ongoing?"
    answer: "Both are CombineIT standards. Inbound orders are the default and work wherever the original order was shipped from. Return orders are the standard when you want real returns in Ongoing, linked to the original order and its lines. Ongoing only accepts a return order when the original order was shipped from Ongoing, so if some orders ship from another warehouse or are drop shipped, send returns as inbound orders instead."
last_reviewed: 2026-12-01
---

# Business Central and Ongoing WMS: returns

A customer return is registered as a sales return order in Business Central, copied from the posted shipment or invoice. Web Connect sends it to Ongoing WMS, either as a return order linked to the original Ongoing order or as an inbound order. When the warehouse has received the goods, the return receipt is posted in Business Central, so refund, VAT and stock follow the original sale.

| | |
|---|---|
| **Direction** | Business Central → Ongoing WMS, and back |
| **Trigger** | The sales return order is released in Business Central. The receipt comes back with a webhook from Ongoing |
| **Result** | A return order or inbound order in Ongoing, and a posted return receipt in Business Central |
| **Part of** | [Business Central and Ongoing WMS integration](../overview.md) |

## Step by step

1. Customer service creates a sales return order from the posted shipment or invoice, with a return reason on each line (Business Central).
2. The return order is released and sent to Ongoing (Web Connect).
   - **As a return order:** sent to `returnorders/` with the Ongoing ID of the original order and of each original order line.
   - **As an inbound order:** sent the same way as a purchase order.
3. The warehouse receives the goods (Ongoing).
4. Ongoing reports the received quantities, the same way as for a purchase order (Ongoing, Web Connect).
5. The return receipt is posted if posting of returns is on in the logistics setup. The credit memo is then handled in Business Central (Business Central).

**Return orders need the original shipment.** The original order must have gone to Ongoing through the integration, and its shipment must have come back and been posted in Business Central. The Ongoing order ID and line IDs are stored on that posted shipment, and the return order fetches them from there. Each return line is matched to the line it was copied from on the same shipment, never to a line on another order.

```mermaid
sequenceDiagram
    participant BC as 🔄 Business Central
    participant WC as ⚙️ Web Connect
    participant OG as 📦 Ongoing WMS

    BC-->>WC: Sales return order released
    alt Original order shipped from Ongoing
        WC->>OG: Return order linked to the original order
    else Otherwise
        WC->>OG: Inbound order
    end
    OG-->>WC: Webhook: received
    WC->>OG: GET status and quantities
    OG-->>WC: Received quantities
    WC->>BC: Post return receipt
```

## Data mapping

Return order in Ongoing:

| Ongoing field | Business Central source | Note |
|---|---|---|
| `returnOrderNumber` | Return order number | |
| `customerOrder.orderId` | Ongoing order ID of the original order | Fetched from the posted shipment of the original order |
| `returnOrderLines.returnOrderRowNumber` | Line number | |
| `returnOrderLines.customerOrderLine.orderLineId` | Ongoing line ID of the original order line | Fetched from the matching line on the same shipment |
| `returnOrderLines.toBeReturnedNumberOfItems` | Quantity | |
| `returnOrderLines.returnCause` | Return reason | Mapped with [WMS return reason codes](../../../general/wms-return-reason-codes.md) |
| `tracking.waybill`, `tracking.trackingUrl` | Waybill number and tracking link of the return | |

Inbound order in Ongoing: the same fields as a [purchase order](purchase-order.md), with the return reason code from the return line on each line.

## Web Connect objects

| Object | Role |
|---|---|
| `ONGOING-RETURNORDER` | Sends the return as a return order linked to the original order. This is the standard when returns should be return orders in Ongoing |
| `ONGOING-CUSTOMERORDER` | Fetches the Ongoing order ID from the posted shipment of the original order |
| `ONGOING-RETURNORDERLINES`, `ONGOING-CUSTOMERORDERLINE`, `ONGOING-RETURNCAUSE` | Return lines, original order line and return reason |
| `ONGOING-TRACKING1` | Waybill and tracking link of the return |
| `ONGOING-PURCHASEORDER` | Sends the return as an inbound order. This is CombineIT's standard, used when no return object is chosen in the logistics setup |
| `ONGOING-INSTATUSCHANGE`, `ONGOING-INSTATUS` | Receive and fetch the status of the received goods |

## Error handling

| Situation | What happens | What to do |
|---|---|---|
| A return order refers to an order that did not ship from Ongoing | Ongoing rejects it | Send returns as inbound orders, or handle that return outside the integration |
| The return order was not copied from a posted shipment or invoice | The link to the original Ongoing order is missing | Create the return order with Copy Document from the posted document |
| The original shipment never came back through the integration, so no Ongoing order ID is stored | The return order is sent without `customerOrder`, and Ongoing answers `Unknown error` | Check that the original order went to Ongoing and that its shipment was posted by the integration. Otherwise send the return as an inbound order |
| A return line has no matching line on the original shipment in Ongoing, for example freight or another service line | Ongoing rejects the line with `OrderRowNotFound` | Remove the line from the return order. Only item lines are returned through Ongoing |

## Frequently asked questions

### Should returns be sent as return orders or as inbound orders in Ongoing?

Both are CombineIT standards. Inbound orders are the default and work wherever the original order was shipped from. Return orders are the standard when you want real returns in Ongoing, linked to the original order and its lines. Ongoing only accepts a return order when the original order was shipped from Ongoing, so if some orders ship from another warehouse or are drop shipped, send returns as inbound orders instead.

## Related

- [Business Central and Ongoing WMS integration](../overview.md)
- [Receipts](receipt.md) · [Shipments](shipment.md) · [Purchase orders](purchase-order.md)
- [WMS return reason codes](../../../general/wms-return-reason-codes.md)
