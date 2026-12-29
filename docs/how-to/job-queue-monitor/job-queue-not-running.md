---
title: "Business Central job queue not running: causes and how to restart it"
faq:
  - question: "Why is my job queue entry in Business Central not running?"
    answer: "Usually because its status is Error or On Hold. An entry in Error does not run again until it is restarted, and an entry On Hold waits until someone chooses Set Status to Ready."
  - question: "How do I restart a job queue entry that has failed?"
    answer: "Open Job Queue Entries, choose Show Error and correct the cause. Then choose Set Status to Ready."
---
# Business Central job queue not running: causes and how to restart it

A job queue entry in Business Central that is not running usually has the status *Error* or *On Hold*. An entry in *Error* does not run again until it is restarted. Check the status first, correct the cause and then choose **Set Status to Ready**.

## 1. Check the status

Open **Job Queue Entries** and find the entry.

| Status | Meaning | Do this |
|---|---|---|
| *Error* | The job failed and has stopped | Go to step 2. |
| *On Hold* | New entries start as *On Hold*, and a user can also have stopped it | Find out if it was stopped on purpose. If not, choose **Set Status to Ready**. |
| *On Hold Due to Inactivity* | Used mainly for entries that synchronize with another app, such as Dataverse | Choose **Set Status to Ready**. |
| *Waiting* | Another entry with the same job queue category is running | Wait. If it takes a long time, check the entry that is running. |
| *In Process* | The job is running now | Wait. If it runs much longer than normal, go to step 4. |
| *Ready* | The entry waits for its next start time | Go to step 3. |

## 2. Read the error and restart the entry

1. Choose **Show Error** on the entry, or **Log Entries** to see earlier runs.
2. Correct what the message describes.
3. Choose **Set Status to Ready**.

If the entry fails again at once, the cause remains.

## 3. The status is Ready, but the job does not start

- **Start time:** check **Earliest Start Date/Time**. The entry does not start before that. It can also start later if there are many scheduled tasks in the environment.
- **User:** a delegated administrator, for example at a partner, can create an entry but not run it. Let a licensed user choose **Set Status to Ready**.
- **Copied environment:** when an environment is copied, all scheduled tasks stop in the copy. Restart the entries you need there.

## 4. The job is In Process for a long time

It can be working with a large amount of data, or it can be stuck. If it is a Web Connect job, [Web Connect Background Log Entries](../../products/web-connect/general/background-log-entries.md) shows which step it is in and if it is still moving.

## Prevent it from happening again

**Settings in Business Central**

- **Maximum No. of Attempts** and **Rerun Delay (sec.)** on the entry let Business Central try again after a temporary error. When the attempts are used up, the entry stays in *Error*.
- The assisted setup guide **Set Up Job Queue Notifications** gives a notification in Business Central or starts a Power Automate flow when an entry fails.

**Automatic restart with Job Queue Monitor**

[Job Queue Monitor](../../products/job-queue-monitor/README.md) by CombineIT sets failed entries back to *Ready*, restarts jobs that run too long and sends an e-mail. See [how to set it up](../../products/job-queue-monitor/how-to-configure.md).

## Related

- [Integrations or automation not running](../web-connect/integration-not-running.md)
- [Calls fail with 401 Unauthorized after a job queue stopped](../web-connect/unauthorized-after-job-queue-stopped.md)
- [Microsoft: Use job queues to schedule tasks](https://learn.microsoft.com/en-us/dynamics365/business-central/admin-job-queues-schedule-tasks)
