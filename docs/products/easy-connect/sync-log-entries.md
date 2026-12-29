---
title: "Follow intercompany order synchronization in Business Central"
description: "Easy Connect Sync Log Entries shows which orders were synchronized between Business Central companies, what was shipped and why a synchronization failed."
lang: en
translation_key: easy-connect-sync-log-entries
product: easy-connect
last_reviewed: 2026-12-29
---
# Follow intercompany order synchronization in Business Central

Sync Log Entries shows the orders and order lines that Easy Connect synchronizes between the subsidiary and the central company. Start here when an order has not arrived in the other company or a shipment has not come back. The log is shared, so you see the same entries from any company in the environment.

> **BC view name:** Easy Connect Sync Log Entries

## Find out why an order is not synchronized

| You see | It means | Do this |
|---|---|---|
| **Synced to Central** is not ticked | The order did not meet the filter for synchronization | Check **Sync to Central Table View** in [Setup](setup.md). |
| **Sync Error** is ticked | The synchronization failed | Read **Message**. The technical details are in **Error Callstack**. |
| **Pending Post** is ticked | A document, such as a shipment, could not be posted automatically | Correct the cause and choose **Actions → Post Pending Lines**. |
| The message says that the order already exists on a posted document | A document with the same order number is already posted in the company named in the message | Open the posted document and check if the order should still be synchronized. |
| The order is not in the log | The job may not be running | Follow [Orders are not synchronized automatically](../../how-to/easy-connect/orders-not-handled-automatically.md). |

If an error e-mail address is set up, Easy Connect also sends an e-mail when an error occurs.

## The document

| Field | Description |
|---|---|
| **Document Type** | The type of document, for example Order. |
| **Document No.** | The document number. |
| **Line No.** | The line on the document. 0 is the header. |
| **Subsidiary Company** | The company where the original order was created. |
| **Central Company** | The company that ships the order. |
| **Deleted** | The record has been deleted. |

## The synchronization

| Field | Description |
|---|---|
| **Synced to Central** | The order met the filter in [Setup](setup.md) and was synchronized to the central company. |
| **Central Updated** | A change in the subsidiary updated the central company. |
| **Subsidiary Updated** | A change in the central company updated the subsidiary. |
| **Central Shipped Qty.** | The quantity shipped from the central company. |
| **Update Date Time** | When the synchronization was attempted. |
| **Pending Post** | Automatic posting failed and the document is waiting to be posted manually. |
| **Sync Error** | The synchronization failed. |
| **Message** | A short error message. |
| **Error Callstack** | The technical error message. |

## Related

- [Set up the companies](setup.md)
- [Map fields between the companies](sync-data-fields.md)
- [Job queues](job-queues.md)
