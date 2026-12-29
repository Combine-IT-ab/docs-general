---
title: "Table monitoring: alarm when too few or too many records are created in Business Central"
---
# Table monitoring: alarm when too few or too many records are created in Business Central

> **BC view name:** General Table Monitor Entries, in Background Monitor Setup

Table monitoring in Job Queue Monitor counts the records in a Business Central table and sends an alarm when there are fewer or more than you expect. It finds problems that never give an error message, for example when no new orders arrive from the web shop.

## When to use it

- **No new orders:** fewer sales orders than normal during the day.
- **Too much data:** far more records than normal, for example when an integration creates duplicates.
- **An integration that has gone quiet:** the jobs run without errors, but nothing comes in.

## Set up a rule

1. Open **Background Monitor Setup** and go to **General Table Monitor Entries**.
2. Choose **New**. The rule opens on its own page, **WCM Monitor Entry**.
3. Enter a **Code**, a **Description** and the **Table No.**, for example 36 for sales orders (Sales Header).
4. If you only want to count some of the records, set a filter in **Table View**.
5. Choose the weekdays, **Monitor Start Time** and **Monitor End Time**.
6. Enter the length of the interval in **Interval Minuts**, for example 60.
7. Turn on **Count Inserted Records**, **Count Modified Records** or both.
8. Enter the normal minimum and maximum number of records during one interval.
9. Turn on **Send E-mail** and **Enabled**.
10. Choose **Test Monitor Now** to test the rule.

The monitor must be started, see [How to monitor and restart failed job queue entries](how-to-configure.md).

## Example: sales orders

Order inflow is different at different times of the day and on different weekdays. Use one rule for each period, with its own minimum.

| Code | Days | Time | Interval Minuts | Minimum | Maximum |
|---|---|---|---|---|---|
| ORDERS-DAY | Monday to Friday | 08:01 to 17:00 | 60 | 2 | 9999 |
| ORDERS-EVENING | Monday to Friday | 17:01 to 23:59 | 60 | 1 | 9999 |

With ORDERS-DAY you get an alarm if fewer than 2 orders are created in 60 minutes during working hours. The maximum 9999 is high enough that the rule in practice only gives an alarm for too few orders.

## Fields

| Field | Description |
|---|---|
| **Enabled** | The rule is active. |
| **Code** | A unique code for the rule. |
| **Description** | What the rule monitors. |
| **Table No.** | The number of the table that is monitored. |
| **Table View** | A filter for the records that are counted. |
| **Mondays** to **Sundays** | The weekdays when the rule is active. |
| **Monitor Start Time** | The time of day when monitoring starts. |
| **Monitor End Time** | The time of day when monitoring ends. |
| **Interval Minuts** | The length of the interval in minutes. The minimum and maximum apply to one interval. |
| **Count Inserted Records** | Counts new records. |
| **Count Modified Records** | Counts changed records. |
| **Last Alarm Type** | The type of the latest alarm, for example *Less Records Created than expected*. |
| **Last Alarm Date Time** | When the latest alarm was triggered. |
| **Normal Minimum Count Entries during Interval** | An alarm is triggered if there are fewer records than this. 0 turns the check off. |
| **Normal Maximum Count Entries during Interval** | An alarm is triggered if there are more records than this. Enter a high number if you only want to monitor the minimum. |
| **Send E-mail** | Sends an e-mail when there is an alarm. |
| **Repeat Alarm Interval (Min)** | How many minutes pass before the alarm is repeated. |

## Related

- [Background Monitor Setup](background-monitor-setup.md)
- [Background Monitor Log](background-monitor-log.md)
- [Job Queue Monitor](README.md)
