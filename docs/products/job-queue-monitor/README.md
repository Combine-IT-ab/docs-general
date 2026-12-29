---
title: "Job Queue Monitor: job queue monitoring for Business Central"
description: "Job Queue Monitor by CombineIT monitors the job queue in Business Central, restarts entries that fail or run too long and sends an error notification by e-mail."
summary: "Job Queue Monitor by CombineIT is an extension for Microsoft Dynamics 365 Business Central that monitors the job queue. It finds job queue entries that fail or run too long, restarts them and sends e-mail notifications. It is installed in your own Business Central and configured there."
product: job-queue-monitor
type: product
appsource: "https://marketplace.microsoft.com/sv-se/product/dynamics-365-business-central/PUBID.martitab1633951001710%7CAID.jobqueuemonitor%7CPAPPID.6379bd31-0fe9-4350-967b-fcf704d6bf14?tab=Overview"
keywords:
  - business central job queue monitoring
  - business central job queue error notification
  - business central job queue not running
faq:
  - question: "Can Business Central restart a failed job queue entry automatically?"
    answer: "Business Central retries an entry up to its Maximum No. of Attempts. After that it stays in Error until someone restarts it. Job Queue Monitor sets the entry back to Ready automatically when Set to Ready is on."
  - question: "Can I get an e-mail when a job queue entry fails?"
    answer: "Yes. Turn on E-mail on Error in Background Monitor Setup and enter the recipients. You can also get a daily summary."
  - question: "Does Job Queue Monitor start entries that are On Hold?"
    answer: "No. An entry that someone has set On Hold stays On Hold."
  - question: "Is there a trial?"
    answer: "Contact CombineIT at info@combineit.se and we can set up a trial period."
---
# Job Queue Monitor: job queue monitoring for Business Central

Job Queue Monitor by CombineIT is an extension for Microsoft Dynamics 365 Business Central that monitors the job queue. It finds job queue entries that fail or run too long, restarts them and sends e-mail notifications. It is installed in your own Business Central and configured there.

## Why monitor the job queue?

When a job queue entry fails more times than its **Maximum No. of Attempts** allows, it stops with the status *Error* and does not run again until someone restarts it. Integrations, posting and other background jobs then stand still, often without anyone noticing.

## What it does

| Problem | What Job Queue Monitor does |
|---|---|
| A job queue entry stops with an error | Sets it back to *Ready*, if **Set to Ready** is on for the entry |
| A job runs longer than the time you allow | Treats it as an error and restarts it |
| Nobody knows that a job has failed | Sends an e-mail on error, a daily summary, or both |
| Too few or too many records are created, for example no new sales orders | Sends an alarm, see [Table monitoring](table-monitoring.md) |
| You need to see what happened afterwards | Saves each event in the [Background Monitor Log](background-monitor-log.md) |

## How it works

Job Queue Monitor is a job queue entry of its own, codeunit 12096570 *WCM Job Queue Monitor*. As standard it runs every 5 minutes and checks the entries where you have turned on **Monitor Active**. Everything runs inside Business Central. There is no external monitoring service to set up.

## Limitations

- Only entries with **Monitor Active** are monitored.
- Entries that are *On Hold* are not started.
- A restart does not correct the cause of the error. If the same job fails again and again, read the error message and correct the cause.
- The monitor needs the job queue to be running. If the monitor's own entry stops, start it again by hand.

## Frequently asked questions

### Can Business Central restart a failed job queue entry automatically?

Business Central retries an entry up to its **Maximum No. of Attempts**. After that it stays in *Error* until someone restarts it. Job Queue Monitor sets the entry back to *Ready* automatically when **Set to Ready** is on.

### Can I get an e-mail when a job queue entry fails?

Yes. Turn on **E-mail on Error** in [Background Monitor Setup](background-monitor-setup.md) and enter the recipients. You can also get a daily summary.

### Does Job Queue Monitor start entries that are On Hold?

No. An entry that someone has set *On Hold* stays *On Hold*.

### Is there a trial?

Contact CombineIT at [info@combineit.se](mailto:info@combineit.se) and we can set up a trial period.

## In this section

- [How to monitor and restart failed job queue entries](how-to-configure.md)
- [Background Monitor Setup](background-monitor-setup.md)
- [Table monitoring](table-monitoring.md)
- [Background Monitor Log](background-monitor-log.md)
- [Business Central job queue not running](../../how-to/job-queue-monitor/job-queue-not-running.md)
