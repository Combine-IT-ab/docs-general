---
title: "Job queues for intercompany synchronization in Business Central"
description: "Easy Connect uses three job queues in Business Central: for orders between companies, internal prices and master data. See where each one runs."
lang: en
translation_key: easy-connect-job-queues
product: easy-connect
last_reviewed: 2026-12-29
---
# Job queues for intercompany synchronization in Business Central

Easy Connect uses three job queues in Business Central: one for orders, one for internal price lists and one for master data. The order job must run in both the subsidiary and the central company. Without the job queues, nothing is synchronized automatically.

| Job | What it does | Company | How often |
|---|---|---|---|
| **WCM Run Document Sync** | Synchronizes sales orders, and updates such as shipments, invoicing and status changes | Both the subsidiary and the central company | Every few minutes |
| **WCM EasyConnect PriceList Job** | Creates and updates internal price lists, when prices are based on the central company | See [Internal prices](setup.md#internal-prices) | Usually once a day |
| **WCM Job Queue Master Data** | Sends items, price lists and other tables chosen in [Master Data Handling](master-data-handling.md) | Only the central company | Once a day is recommended |

## Check that the jobs are running

1. Open **Job Queue Entries** in the subsidiary.
2. Check that the jobs are there and that **Status** is Ready.
3. Do the same in the central company.
4. Restart a job that has stopped.

To restart stopped jobs automatically and get an e-mail when it happens, use [Job Queue Monitor](../job-queue-monitor/README.md).

## Related

- [Orders are not synchronized automatically](../../how-to/easy-connect/orders-not-handled-automatically.md)
- [Set up the companies](setup.md)
- [Synchronize master data between companies](master-data-handling.md)
