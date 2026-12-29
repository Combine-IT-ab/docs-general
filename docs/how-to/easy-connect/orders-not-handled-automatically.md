---
title: "Orders are not synchronized between Business Central companies"
description: "An order in Easy Connect is not created in the other Business Central company. Check the job queue, the filter in Setup and the sync log, in that order."
lang: en
translation_key: easy-connect-orders-not-handled
product: easy-connect
last_reviewed: 2026-12-29
---
# Orders are not synchronized between Business Central companies

When Easy Connect does not create an order in the other Business Central company, the most common reason is that the job queue has stopped in the subsidiary. The field **Sync Qualified** on the document is then **No**. If the jobs are running, check the filter in Setup and the errors in the sync log.

## How an order is qualified

1. An order is created in the subsidiary.
2. The Easy Connect job queue evaluates the order.
3. If the order meets the conditions, the job sets **Sync Qualified** to **Yes**.
4. The order is synchronized to the central company.

If the job is not running, step 2 never happens and the order stays at **No**.

## 1. Check the job queues

1. Open **Job Queue Entries** in the subsidiary.
2. Check that [the Easy Connect jobs](../../products/easy-connect/job-queues.md) are there, that **Status** is Ready and that they are running.
3. Do the same in the central company. The jobs must run in both companies.
4. Restart the jobs that have stopped.

When the jobs are running again, waiting orders are evaluated and created in the central company.

## 2. Check the filter

If the jobs are running but the order is still **No**, compare the order with **Sync to Central Table View** in [Setup](../../products/easy-connect/setup.md). Only orders that match the filter are synchronized.

## 3. Check the log

Open [Sync Log Entries](../../products/easy-connect/sync-log-entries.md) and find the order.

| You see | Do this |
|---|---|
| **Sync Error** is ticked | Read **Message** and correct the error. |
| The order was synchronized, but a later change is missing in the central company | Check **Block Update Table View** in [Setup](../../products/easy-connect/setup.md). It stops changes, for example when the order is being picked. |
| The error remains after it was corrected | Check **Error Try Count** in [Setup](../../products/easy-connect/setup.md). It limits how many times the synchronization is tried. |

## Related

- [Job queues](../../products/easy-connect/job-queues.md)
- [Sync log](../../products/easy-connect/sync-log-entries.md)
- [Setup](../../products/easy-connect/setup.md)
