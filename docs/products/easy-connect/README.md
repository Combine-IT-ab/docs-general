---
title: "Business Central intercompany automation with Easy Connect"
description: "Easy Connect syncs orders, returns, shipments, internal prices and master data between Business Central companies in the same group. See what each flow covers."
summary: "Easy Connect by CombineIT is an app for Microsoft Dynamics 365 Business Central that automates intercompany flows between companies in the same group. It synchronizes sales orders and return orders from the selling company to the company that ships, sends shipments back, keeps internal price lists up to date and distributes master data such as items. It is installed in your own Business Central and configured there."
lang: en
translation_key: easy-connect-overview
product: easy-connect
type: product
appsource: "https://marketplace.microsoft.com/sv-se/product/dynamics-365-business-central/PUBID.martitab1633951001710%7CAID.easyconnect%7CPAPPID.d4c212b0-803b-407f-b70d-dd1d8526faea?tab=Overview"
keywords:
  - business central intercompany automation
  - business central intercompany order synchronization
  - business central intercompany setup
  - business central master data synchronization between companies
faq:
  - question: "Can Business Central synchronize sales orders between companies automatically?"
    answer: "Yes, with Easy Connect. A sales order created in the selling company is copied to the warehouse company with the same order number by a job queue. When the warehouse company posts the shipment, it is sent back to the selling company."
  - question: "What is the difference between Easy Connect and the standard intercompany flow in Business Central?"
    answer: "The standard flow starts with a purchase order that becomes a sales order in the other company, and it expects documents to be posted in order and to match line by line. Easy Connect keeps the same order number in both companies and lets the selling company invoice as soon as the shipment is registered, without matching the lines."
  - question: "Can items and price lists be maintained in one Business Central company and sent to the others?"
    answer: "Yes. Easy Connect sends the tables and fields you choose from one master data company to the other companies. Values can be replaced or translated on the way, for example when the companies use different codes."
  - question: "Does Easy Connect handle return orders?"
    answer: "Yes. Return orders are synchronized from the selling company to the warehouse company, and you can set which fields are mandatory on return orders separately from sales orders."
last_reviewed: 2026-12-29
---
# Business Central intercompany automation with Easy Connect

Easy Connect by CombineIT is an app for Microsoft Dynamics 365 Business Central that automates intercompany flows between companies in the same group. It synchronizes sales orders and return orders from the selling company to the company that ships, sends shipments back, keeps internal price lists up to date and distributes master data such as items. It is installed in your own Business Central and configured there.

## At a glance

| | |
|---|---|
| **Product** | Easy Connect for Microsoft Dynamics 365 Business Central |
| **Used for** | Orders, returns, shipments, internal prices and master data between companies in the same group |
| **Runs in** | Your own Business Central environment, as an app. Job queues in Business Central run the synchronization. |
| **Configured by** | You, in Business Central: which orders, fields, tables and prices are synchronized |
| **Business Central editions** | Essentials and Premium |
| **Available on** | [Easy Connect on Microsoft AppSource](https://marketplace.microsoft.com/sv-se/product/dynamics-365-business-central/PUBID.martitab1633951001710%7CAID.easyconnect%7CPAPPID.d4c212b0-803b-407f-b70d-dd1d8526faea?tab=Overview) |

## The two company roles

The same two names are used on all Easy Connect pages and in the app.

| Role | What it does |
|---|---|
| **Subsidiary Company** | The selling company. Sales orders and return orders are created here. |
| **Central Company** | The warehouse company. It ships the goods on behalf of the subsidiary. |

A central company can serve several subsidiaries.

## What Easy Connect synchronizes

Easy Connect covers six flows.

| Flow | Direction | What happens |
|---|---|---|
| **Sales orders** | Subsidiary → Central | The order is copied to the central company with the same order number. A filter decides which orders are included. |
| **Return orders** | Subsidiary → Central | The return order is copied to the central company in the same way. |
| **Shipments and order updates** | Central → Subsidiary | The posted shipment is sent back. Fields you choose, such as the tracking number, can be sent back too. |
| **Purchase invoices and credit memos** | Central → Subsidiary | Purchase invoices and purchase credit memos from the central company can be posted automatically in the subsidiary. |
| **Internal prices** | Central → Subsidiary | Internal price lists are created and updated by a job, from a price list or customer price group in the central company. |
| **Master data** | Central → Subsidiary | Items, price lists and other tables you choose are sent to the subsidiaries. See [master data](master-data-handling.md). |

## Who it is for

Easy Connect suits groups that run several companies in Business Central and where:

- one company sells and another company holds the stock and ships
- several selling companies share the same warehouse company
- items and prices are maintained in one company and used in all of them
- the invoice between the companies often arrives before the shipment is posted

## How an order flows

```mermaid
graph LR
    A["🛒 Subsidiary Company<br/>(sells)"]
    B["⚙️ Easy Connect"]
    C["📦 Central Company<br/>(ships)"]

    A -->|"Sales order"| B
    B -->|"Same order number"| C
    C -->|"Posted shipment"| B
    B -->|"Shipment and tracking number"| A
```

1. A sales order is created in the subsidiary.
2. Easy Connect copies the order to the central company. The order number is the same, and customer, location and prices are set by your configuration.
3. The central company posts the shipment.
4. Easy Connect sends the shipment back to the subsidiary.
5. The subsidiary invoices the customer as soon as the shipment is registered.

## How it differs from standard intercompany

| | Standard intercompany in Business Central | Easy Connect |
|---|---|---|
| **Starts with** | A purchase order that becomes a sales order in the other company | The sales order in the selling company |
| **Order number** | Each company has its own | The same in both companies |
| **Order of events** | The shipment is posted before the invoice | The invoice can arrive before the shipment |
| **Matching** | Documents are matched line by line | No matching line by line |

## Configure it yourself in Business Central

| What you can change | Where | Example |
|---|---|---|
| Which orders are synchronized | [Setup](setup.md) | Only orders from a certain location |
| When an order can no longer be changed | [Setup](setup.md) | Block updates once picking has started |
| Which fields are copied, and in which direction | [Sync Data Fields](sync-data-fields.md) | Send the tracking number back to the subsidiary |
| Which master data is sent | [Master Data Handling](master-data-handling.md) | Items to all companies, one price list to one company |
| How often it runs | [Job Queues](job-queues.md) | Orders every few minutes, prices once a day |

## Limitations

- **Master data goes one way.** It is sent from one company to the others and never back.
- **Only the fields you map are synchronized.** A field that is not set up is ignored.
- **The job queues must run in both companies.** If the job stops in one of them, orders are not synchronized.
- **Companies in different environments need more setup.** They can be connected, but not with the steps on these pages alone. [Contact CombineIT](https://www.combineit.se/contact/) first.

## Get started

1. [Set up the companies](setup.md) and decide which orders are synchronized.
2. [Map the fields](sync-data-fields.md) for sales orders and return orders.
3. [Choose the master data company](master-data-companies.md) and [the tables to send](master-data-handling.md), if you use master data.
4. [Start the job queues](job-queues.md) in both companies.
5. Test with an order and follow it in the [sync log](sync-log-entries.md).

## Frequently asked questions

### Can Business Central synchronize sales orders between companies automatically?

Yes, with Easy Connect. A sales order created in the selling company is copied to the warehouse company with the same order number by a job queue. When the warehouse company posts the shipment, it is sent back to the selling company.

### What is the difference between Easy Connect and the standard intercompany flow in Business Central?

The standard flow starts with a purchase order that becomes a sales order in the other company, and it expects documents to be posted in order and to match line by line. Easy Connect keeps the same order number in both companies and lets the selling company invoice as soon as the shipment is registered, without matching the lines.

### Can items and price lists be maintained in one Business Central company and sent to the others?

Yes. Easy Connect sends the tables and fields you choose from one master data company to the other companies. Values can be replaced or translated on the way, for example when the companies use different codes.

### Does Easy Connect handle return orders?

Yes. Return orders are synchronized from the selling company to the warehouse company, and you can set which fields are mandatory on return orders separately from sales orders.

## Related

- [Setup](setup.md) · [Sync Data Fields](sync-data-fields.md) · [Sync Log Entries](sync-log-entries.md) · [Job Queues](job-queues.md)
- [Master Data Handling](master-data-handling.md) · [Master Data Companies](master-data-companies.md) · [Master Data Change Log](master-data-change-log.md)
- [Orders are not synchronized automatically](../../how-to/easy-connect/orders-not-handled-automatically.md)
