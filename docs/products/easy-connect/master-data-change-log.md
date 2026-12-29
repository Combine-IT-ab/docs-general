---
title: "Track master data changes in Business Central"
description: "Easy Connect Master Data Change Log shows which items, prices and other master data records have changed in Business Central and are ready to be sent on."
lang: en
translation_key: easy-connect-master-data-change-log
product: easy-connect
last_reviewed: 2026-12-29
---
# Track master data changes in Business Central

The Master Data Change Log shows which master data records Easy Connect has detected as changed in the master data company. Use it to check that a changed item or price list has been picked up. The log only tracks changes. The job **WCM Job Queue Master Data** reads it and sends the data to the other companies.

> **BC view name:** Easy Connect Master Data Change Log

## Fields

| Field | Description |
|---|---|
| **Table ID** | The table where the change was made, for example Price List Header. |
| **Record ID** | The record that was changed. |
| **Date/Time** | When Easy Connect detected the change. |
| **Rec. Timestamp** | The record's own time stamp in Business Central, used to decide if it has changed. |

## A change has not reached the other company

| You see | It means | Do this |
|---|---|---|
| The record is not in the log | The change is not included in the synchronization | Check that the change was made in the [master data company](master-data-companies.md) and that the table is active in [Master Data Handling](master-data-handling.md). |
| The record is in the log but has not been updated in the other company | The change is detected but has not been sent, or the run failed | Check that the [job](job-queues.md) is running, and read **Syn. Message** on the table in [Master Data Handling](master-data-handling.md). |

The log cannot be edited. What is synchronized is set in Master Data Handling and Master Data Companies.

## Related

- [Synchronize master data between companies](master-data-handling.md)
- [Choose the master data company](master-data-companies.md)
- [Job queues](job-queues.md)
