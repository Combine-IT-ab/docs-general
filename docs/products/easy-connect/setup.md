---
title: "Set up intercompany order synchronization in Business Central"
description: "In Easy Connect Setup you choose which Business Central companies share orders, which orders are synchronized, how internal prices are set and what is posted."
lang: en
translation_key: easy-connect-setup
product: easy-connect
last_reviewed: 2026-12-29
---
# Set up intercompany order synchronization in Business Central

In Easy Connect Setup you connect a selling company to the warehouse company that ships its orders. You also choose which orders are synchronized, how internal prices are calculated and which purchase documents are posted automatically. Do this before you set up any other part of Easy Connect.

> **BC view name:** Easy Connect Setup

## Set up a company pair

1. Search for **Easy Connect Setup** in Business Central.
2. Enter the selling company in **Subsidiary Company Name** and the warehouse company in **Central Company**.
3. Enter the **Location Code** used in the subsidiary for orders that the central company ships.
4. Set the filter in **Sync to Central Table View**, so that only the right orders are synchronized.
5. Set the filter in **Block Update Table View**, so that an order cannot be changed once the central company has started working on it.
6. Fill in the price fields if Easy Connect should calculate internal prices.
7. Open **Actions → Field Mappings** and [map the fields](sync-data-fields.md).
8. [Start the job queues](job-queues.md) in both companies.

## Companies and filters

| Field | Description |
|---|---|
| **Subsidiary Company Name** | The selling company, where the sales orders are created. |
| **Central Company** | The warehouse company that ships the goods on behalf of the subsidiary. |
| **Location Code** | The location in the subsidiary where Easy Connect orders are created. |
| **Sync to Central Table View** | A filter that decides which sales orders in the subsidiary are synchronized to the central company. |
| **Block Update Table View** | A filter that stops updates from the subsidiary when a condition in the central company is met, for example when the order is being picked. |

## Order lines

| Field | Description |
|---|---|
| **Auto Ship Service-Only Lines** | Service lines, such as freight, are shipped automatically when the first physical item is shipped from the central company. |
| **Allow New Lines from Central** | The central company can add lines to the subsidiary's order, such as freight or fees. |

## Internal prices

| Field | Description |
|---|---|
| **Central Price List** | The price list used to calculate the internal price from the central company to the subsidiary. |
| **Central Cust. Price Group** | A customer price group used to set the price between the companies. |
| **Central Cust. Currency Code** | The currency, when prices to the subsidiary are not in the central company's own currency. |

The prices are updated by the job [WCM EasyConnect PriceList Job](job-queues.md).

## Posting and retries

| Field | Description |
|---|---|
| **Auto-Post Purchase Invoices** | Purchase invoices from the central company are posted automatically in the subsidiary. |
| **Auto-Post Purchase Cr. Memo** | Purchase credit memos from the central company are posted automatically in the subsidiary. |
| **Error Try Count** | How many times a failed synchronization is tried again. 0 means no limit. |

## Related

- [Easy Connect overview](README.md)
- [Map fields between the companies](sync-data-fields.md)
- [Job queues](job-queues.md)
- [Orders are not synchronized automatically](../../how-to/easy-connect/orders-not-handled-automatically.md)
