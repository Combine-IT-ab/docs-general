---
title: "Map order fields between Business Central companies"
description: "In Sync Data Fields you choose which order fields Easy Connect copies between two Business Central companies, in which direction and with which value."
lang: en
translation_key: easy-connect-sync-data-fields
product: easy-connect
last_reviewed: 2026-12-29
---
# Map order fields between Business Central companies

In Sync Data Fields you choose which fields on sales orders and return orders Easy Connect copies between the selling company and the warehouse company. For each field you set the direction, and whether the value is copied as it is or replaced. Each row is one field in a Business Central table, for example on the sales header or the sales line.

> **BC view name:** Sync Data Fields. Open it from **Easy Connect Setup → Actions → Field Mappings**.

## Examples

| You want to | Direction | Set |
|---|---|---|
| Copy items, quantities, dimensions and descriptions to the warehouse company | Subsidiary → Central | **Active** for Subsidiary → Central |
| Use one fixed customer number in the warehouse company | Subsidiary → Central | **Substitute Value Type** = Fixed Text and **Substitute Value** = the customer number, for example `IC-1000` |
| Send the tracking number back to the selling company | Central → Subsidiary | **Active** for Central → Subsidiary |

In the second example the customer number in the subsidiary is ignored. The order in the central company always gets `IC-1000`.

## The field

| Field | Description |
|---|---|
| **Subsidiary Company Name** | The subsidiary the row applies to. Shown only when the setup has several subsidiaries. |
| **Table Name** | The Business Central table, for example Sales Header or Sales Line. |
| **Field No.** | The number of the field in the table. |
| **Field Caption** | The name of the field, for example Sell-to Customer No. |

## Direction

| Field | Description |
|---|---|
| **Active – Subsidiary → Central** | The field is copied from the subsidiary to the central company. On for most fields. |
| **Active – Central → Subsidiary** | The field is copied from the central company to the subsidiary. Normally off, except for values such as tracking numbers. |

## Validation and conditions

| Field | Description |
|---|---|
| **OnField Validate** | Must be on for the field to be included in the synchronization. If it is off, Easy Connect ignores the field. |
| **Subsidiary Field Mandatory (SO)** | The field is required on sales orders in the subsidiary. |
| **Subsidiary Field Mandatory (RO)** | The field is required on return orders in the subsidiary. |
| **Condition Code** | An optional condition that decides when the field is used. The logic is the same as in the [Web Connect condition list](../web-connect/general/condition-list.md). |
| **Validation Order** | The order in which fields in the same table are validated. 0 is the standard order. |

## Replace a value

| Field | Description |
|---|---|
| **Substitute Value Type** | Where the new value comes from: Fixed Text or Field Value. |
| **Substitute Value** | The value used instead of the original. Common for customer number, prices and posting groups. |

## Related

- [Set up the companies](setup.md)
- [Follow the synchronization in the log](sync-log-entries.md)
- [Easy Connect overview](README.md)
