---
title: "Background Monitor Setup: job queue restart and error notification settings"
---
# Background Monitor Setup: job queue restart and error notification settings

> **BC view name:** Background Monitor Setup

Background Monitor Setup holds the general settings for Job Queue Monitor in Business Central: how many times a failed job is restarted, how long a job may run and who gets an e-mail. Which jobs are monitored is set on each job queue entry.

To set up the monitor from the start, follow [How to monitor and restart failed job queue entries](how-to-configure.md).

## General

The field names are written as they are shown in Business Central.

| Field | Description |
|---|---|
| **Enabled** | Turns the monitor on or off. |
| **Job Queue Max Tries** | The maximum number of times a job is restarted. 0 means no limit. |
| **Job Queue General Runtime Max (min)** | How many minutes a job may run before it is treated as an error and restarted. 0 turns the check off. |
| **E-mail Receipient List** | The e-mail addresses that get the notifications. Separate several addresses with `;` or `,`. |
| **E-mail on Error** | Sends an e-mail when an error occurs. If it is off, only the daily summary is sent. |
| **E-mail Re Occurence (Minuts)** | How often the e-mail is repeated while the error remains. The default is 15 minutes. |
| **Daily E-Mail Summary** | Sends a summary once a day. |
| **Daily E-Mail Time** | The time of day when the summary is sent. |

## General Table Monitor Entries

Rules that send an alarm when too few or too many records are created in a table. See [Table monitoring](table-monitoring.md).

## License

Shows the license model and how long the license is valid. Contact [info@combineit.se](mailto:info@combineit.se) for a license or a trial period.

## Last Monitor Run

**Last Monitor Run** at the bottom of the page shows when the monitor last ran. As standard it runs every 5 minutes, so an older time means that the monitor has stopped. See [If the monitor has stopped](how-to-configure.md#if-the-monitor-has-stopped).

## Actions

| Action | Description |
|---|---|
| **Send Test Mail** | Sends a test e-mail, so you can check that notifications arrive. |
| **Start/Update Job Queue Monitor Schedule** | Creates or updates the job queue entry that runs the monitor. |
| **Run Monitor Entries** | Runs the table monitor entries. |

## Settings on each job queue entry

Open the entry in **Job Queue Entries**. The settings are in the group **Job Queue Monitor**.

| Field | Description |
|---|---|
| **Monitor Active** | The entry is monitored. |
| **Monitor Max Runtime (min)** | The maximum runtime in minutes for this entry. If it is 0, **Job Queue General Runtime Max (min)** applies. |
| **E-mail Receipient List** | E-mail addresses for this entry. They replace the general list in **Background Monitor Setup**. |
| **Set to Ready** | A failed entry is set back to *Ready* automatically. If it is off, you only get the e-mail. |

## Related

- [How to monitor and restart failed job queue entries](how-to-configure.md)
- [Table monitoring](table-monitoring.md)
- [Background Monitor Log](background-monitor-log.md)
