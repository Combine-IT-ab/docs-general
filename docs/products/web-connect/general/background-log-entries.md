# Web Connect Background Log Entries

> **BC view name:** Web Connect Background Log Entries

## Overview

Web Connect Background Log Entries shows what the Web Connect jobs are doing right now, step by step, and which runs never finished. Use it when a job queue entry is *In Process* for a long time and you want to know if it is working or stuck.

The log covers the upload, download/update and logistics jobs. A job is logged in the same way when the job queue runs it and when a user starts it manually.

To open it, search for **Web Connect Background Log Entries** in Business Central. The log is available from Web Connect version 1.0.220.0.

## How to read the list

Each run of a job is one session, and all its rows have the same **Session Id**. Entry number 1, shown in bold, is the run itself and has no function. The rows after it are the steps in the run, in the order they started.

The latest row that is still running shows what the job is doing now. Compare **Processed Count** with **To Process Count** to see how far it has come.

## Fields

| Field | Description |
|---|---|
| **Session Id** | The Business Central session that runs the job. The same for all rows in one run. |
| **Entry No.** | The order of the rows within the session. |
| **Codeunit Name** | The job or part of Web Connect that runs the step, for example the upload job or the download/update job. |
| **Function** | The step that runs, for example `CreateWebEntriesFromOutgoingData` or `ProcessContents`. For some steps the object is shown as well. |
| **Start Date Time** | When the step started. |
| **End Date Time** | When the step finished. Blank while it is running. |
| **Duration** | How long the step took. |
| **Processed Count** | The number of records processed so far. |
| **To Process Count** | The number of records to process, counted by the job. |
| **Save** | Tick it on the bold row (entry number 1) to keep the run in the log. The run is then not deleted. |
| **Background Session** | The job runs in the background and was not started by a user in the client. |
| **Session Running** | The step has started and has not reported that it is finished. |
| **Job Failed** | The run stopped with an error. |
| **Modified At** | When the row was last updated. Shows if a running step is still moving. |

## Actions

| Action | Description |
|---|---|
| **Delete older Entries than 2 Weeks** | Clears old rows from the log. |
| **Open Job Queue Log Entries** | Opens the job queue log in Business Central, where the error message of a failed run is shown. |

## How entries are created and removed

1. When a job starts, it creates a row with **Session Running** ticked.
2. Each step gets its own row, which is updated while the step works.
3. When the whole run finishes, its rows are removed, unless **Save** is ticked on the bold row.
4. If the run stops with an error, **Job Failed** is ticked and the rows stay in the log.

A healthy log is therefore short. It holds the runs in progress and the runs that never finished. You can choose to keep all entries in the Web Connect settings.

## Is the job working or stuck?

| You see | It usually means | Do this |
|---|---|---|
| **Session Running** is ticked and **Modified At** is recent | The job is working | Wait. A large number of records takes time. |
| **Session Running** is ticked, but **Modified At** is old and a newer session has started for the same job | The old session ended without finishing and was not marked as failed | Note which **Function** it stopped in, then choose **Open Job Queue Log Entries** and read the error message. |
| Several old sessions stopped in the same **Function** | The job stops in the same step again and again | Correct the error in that step. The later steps in the job may not be reached. |
| **Job Failed** is ticked | The run stopped with an error | Read the error message in the job queue log. |
| **To Process Count** is much higher than normal | A backlog, or an object that creates more data than intended | Check the [object](objects.md) and its triggers. |

## Monitor the log

The log is also available as an API, so an external monitoring tool can read it. A growing number of old rows with **Session Running** ticked is a good signal to alert on. To restart stopped jobs and get an e-mail when it happens, use [Job Queue Monitor](../../job-queue-monitor/README.md).

## Related

- [Integrations or automation not running](../../../how-to/web-connect/integration-not-running.md)
- [Web Connect General Setup](general-setup.md)
- [Web Connect Entries](entries.md)
