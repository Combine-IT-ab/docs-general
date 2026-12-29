---
title: "How to monitor and restart failed job queue entries in Business Central"
---
# How to monitor and restart failed job queue entries in Business Central

With Job Queue Monitor by CombineIT, a failed job queue entry in Business Central is restarted automatically and you get an e-mail about it. You turn on the monitor once, and then choose which entries to monitor.

## Before you start

- Job Queue Monitor is installed in the environment. Test and production are set up separately.
- The license is active. See **License** in **Background Monitor Setup**.
- E-mail is set up in Business Central, so that notifications can be sent.
- You are signed in as a licensed user who is allowed to start job queue entries. Delegated administrators, for example at a partner, can create entries but not run them.

## 1. Set up the monitor

1. Search for **Background Monitor Setup** and open it.
2. Fill in **E-mail Receipient List**.
3. Turn on **E-mail on Error**, **Daily E-Mail Summary** or both. For the summary, also fill in **Daily E-Mail Time**.
4. Set **Job Queue Max Tries** and **Job Queue General Runtime Max (min)**. All fields are described in [Background Monitor Setup](background-monitor-setup.md).
5. Choose **Send Test Mail** and check that the e-mail arrives.

## 2. Start the monitor

1. Turn on **Enabled**.
2. Choose **Start/Update Job Queue Monitor Schedule**. This creates the job queue entry that runs the monitor, as standard every 5 minutes.

## 3. Choose which jobs to monitor

1. Open **Job Queue Entries** and open the entry.
2. If the entry is running, choose **Set On Hold**. Otherwise it cannot be edited.
3. Turn on **Monitor Active** in the group **Job Queue Monitor**.
4. Turn on **Set to Ready** if the entry should be restarted automatically. If it is off, you only get the e-mail.
5. Choose **Set Status to Ready**.

> Do not turn on monitoring for the monitor's own entry, codeunit 12096570 *WCM Job Queue Monitor*.

If you use Web Connect, monitor its upload, download/update and logistics jobs. If they stop, no data moves in the integrations.

## 4. Check that it works

1. In **Job Queue Entries**, the entry for codeunit 12096570 is *Ready* or *In Process*.
2. In **Background Monitor Setup**, **Last Monitor Run** shows a time within the last few minutes.
3. When a monitored job fails, a row is added in the [Background Monitor Log](background-monitor-log.md).

## If the monitor has stopped

This is unusual, but the monitor does not restart itself. If **Last Monitor Run** is old:

1. Open **Job Queue Entries** and find the entry for codeunit 12096570.
2. If it is in *Error*, choose **Show Error** and read the message.
3. Choose **Set Status to Ready**. If the entry is missing, choose **Start/Update Job Queue Monitor Schedule** in **Background Monitor Setup**.

## Related

- [Background Monitor Setup](background-monitor-setup.md)
- [Table monitoring](table-monitoring.md)
- [Background Monitor Log](background-monitor-log.md)
- [Business Central job queue not running](../../how-to/job-queue-monitor/job-queue-not-running.md)
