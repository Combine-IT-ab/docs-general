---
title: "Choose the master data company in Business Central"
description: "In Easy Connect Master Data Companies you choose which Business Central company owns items, prices and other master data, and which companies receive it."
lang: en
translation_key: easy-connect-master-data-companies
product: easy-connect
last_reviewed: 2026-12-29
---
# Choose the master data company in Business Central

In Master Data Companies you choose which Business Central company owns the shared master data, such as items and price lists. Easy Connect sends master data from that company to the others. The other companies only receive it and never overwrite it.

> **BC view name:** Easy Connect Master Data Companies

## Set up the companies

1. Open **Easy Connect Master Data Companies**.
2. Add every company that should send or receive master data.
3. Turn on **Master Data Company** for one company. It is usually the central company, which is also the warehouse company.
4. Continue with [the tables and fields to send](master-data-handling.md).

Only one company can be the master data company.

## Fields

| Field | Description |
|---|---|
| **Company Code** | An internal code for the company. |
| **Company** | The name of the company in Business Central. |
| **Master Data Company** | The company that owns the master data. Turned on for one company only. |
| **Currency Code** | The currency of the company, for information. |

## Related

- [Synchronize master data between companies](master-data-handling.md)
- [See which changes were detected](master-data-change-log.md)
