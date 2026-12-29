---
title: "Background Monitor Log: failed and restarted job queue entries"
---
# Background Monitor Log: failed and restarted job queue entries

> **BC view name:** Background Monitor Log

The Background Monitor Log shows every event that Job Queue Monitor has handled in Business Central: which job queue entry failed, when, and with which error message. Use it to find jobs that fail again and again.

## Fields

| Field | Description |
|---|---|
| **Entry No.** | The number of the log entry. |
| **Created DateTime** | When the monitor found the problem. |
| **Record ID Text** | The record that the event is about, for example the job queue entry. |
| **Job Name** | The name of the job, for example *WCM Upload Job*. |
| **Job Status** | The status of the job when the monitor found it, usually *Error*. |
| **Error Message** | The error message from the job. |
| **Successful** | The result of the monitor's action. *Action Applied* means that the monitor has handled the event. |
| **Successful DateTime** | When the action was done. |

## How to read the log

| You see | It usually means | Do this |
|---|---|---|
| Single rows now and then, with different errors | Temporary errors, for example two jobs that updated the same record | Nothing, as long as the job runs again. |
| The same job and the same error message many times | The cause remains, and a restart does not help | Correct what the error message describes. |
| No new rows, although a job has failed | The entry is not monitored, or the monitor has stopped | Check **Monitor Active** on the entry and **Last Monitor Run** in [Background Monitor Setup](background-monitor-setup.md). |

*Action Applied* does not mean that the cause of the error is corrected. Check the status of the entry in **Job Queue Entries**.

## Not the same as Web Connect Background Log Entries

| Log | Belongs to | Shows |
|---|---|---|
| **Background Monitor Log** | Job Queue Monitor | Jobs that failed and that the monitor handled, for all monitored job queue entries |
| [Web Connect Background Log Entries](../web-connect/general/background-log-entries.md) | Web Connect | What the Web Connect jobs are doing right now, step by step |

## Related

- [How to monitor and restart failed job queue entries](how-to-configure.md)
- [Background Monitor Setup](background-monitor-setup.md)
- [Business Central job queue not running](../../how-to/job-queue-monitor/job-queue-not-running.md)
