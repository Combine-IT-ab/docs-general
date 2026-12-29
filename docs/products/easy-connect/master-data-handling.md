---
title: "Business Central master data synchronization between companies"
description: "Easy Connect sends items, price lists and other master data from one Business Central company to the others. Choose tables, filters and fields yourself."
lang: en
translation_key: easy-connect-master-data-handling
product: easy-connect
last_reviewed: 2026-12-29
---
# Business Central master data synchronization between companies

With Master Data Handling in Easy Connect you maintain items, price lists and other master data in one Business Central company and send them to the others. You choose which tables and records each company gets, and whether a value is copied, replaced or translated. Data always goes from the central company to the subsidiaries.

> **BC view name:** Easy Connect Master Data Handling

## What you can use it for

| You want to | How |
|---|---|
| Maintain items once and use them in all companies | Send the item tables to each subsidiary |
| Send an internal price list to one company only | Set a filter on the price list, for example Field1 = `INTERN-UK` |
| Give the subsidiary the central company as vendor on every item | Replace the vendor number with a fixed value |
| Use different codes in different companies | Translate the value with a translation table |

## Set up master data synchronization

1. Choose the master company in [Master Data Companies](master-data-companies.md).
2. Open **Easy Connect Master Data Handling** and add a row for each table and receiving company.
3. Set **Filter String** if only some of the records should be sent.
4. Open **Fields** and choose what happens with each field.
5. Turn on **Active**.
6. Schedule the job **WCM Job Queue Master Data** in the central company. Once a day is recommended. See [Job Queues](job-queues.md).

## Tables

| Field | Description |
|---|---|
| **Company Name** | The company that receives the data. |
| **Table ID** | The number of the Business Central table, for example 7001 for Price List Line. |
| **Table Name** | The name of the table. |
| **Active** | Turns the synchronization of the table on or off. |
| **Filter String** | Decides which records are sent. |
| **Last Timestamp** | The time stamp of the latest successful synchronization. |
| **Syn. Message** | The result of the latest run, success or error. |

## Fields

Open them from **Easy Connect Master Data Handling → Fields**.

| Field | Description |
|---|---|
| **Table ID** and **Table Name** | The table the field belongs to. |
| **Field No.** and **Field Caption** | The number and name of the field. |
| **Const. To Company Curr.** | Converts the value to the currency of the receiving company. |
| **Sync. Field Only** | Synchronizes only this field, regardless of other settings. |
| **Substitute Value Type** | Where a replacement value comes from: Fixed Text or Field Value. |
| **Substitute Value** | The fixed value, for example a currency code that should always be `SEK`. |
| **Substitute Field No.** | The field the replacement value is taken from. |
| **Translation Table ID**, **Name** and **Field No.** | The table and field used to look up a translated value, for example language or country codes. |
| **Translation Type** | How the translation is applied, for example Language. |
| **Formula Type** and **Formula Value** | Changes the value with a formula. Rarely needed. |

## Related

- [Choose the master data company](master-data-companies.md)
- [See which changes were detected](master-data-change-log.md)
- [Job queues](job-queues.md)
