# A trigger on insert never creates outgoing data: the object's table view filters on a FlowField

> ⚠️ Changes to Web Connect in a production environment are sensitive and may cause integrations to stop working if configured incorrectly. We strongly recommend testing all changes in a test/sandbox environment first. If you are unsure, contact us before making changes.

## Symptom

An outgoing message that should be sent when a record is created never appears in [Web Connect Outgoing Data](../../products/web-connect/general/outgoing-mapping/outgoing-data-web.md). Nothing is logged and there is no error. Messages from the same object that are triggered later in the flow are sent as expected.

A typical example is an order status sent to an external system, such as a marketing or e-mail platform:

- The object sends the sales order (table 36) with its latest status.
- The [outgoing sync trigger](../../products/web-connect/general/outgoing-mapping/outgoing-sync-triggers.md) listens to **Trigger on Insert** on a status log table, with a **Relation Code** from the log entry to the sales order.
- The **Outgoing Sync Table View** on the object filters on a field on the sales order that shows the latest status. That field is a FlowField calculated from the status log table.
- The first status, which is set when the order is created, is never sent. Later statuses, such as shipped, are sent.

The trigger setup looks correct, the user has the right permissions, and if you change the status entry manually afterwards, the message goes out.

## Cause

The trigger fires during the insert of the log entry. At that moment the new entry is not yet visible to the FlowField on the related record, so the FlowField still shows the previous value, or blank for a new order. Web Connect then checks the record against the object's **Outgoing Sync Table View**, the record is outside the filter, and no outgoing data is created.

The value the filter is waiting for is only there after the insert is complete, when the trigger has already run. Statuses that are set later work, because by then the earlier entries are committed and the FlowField has a value that passes the filter.

The same thing happens with any field in the **Outgoing Sync Table View** that is filled in after the record that fires the trigger is inserted: FlowFields, fields set by a later event subscriber, or fields set by a job.

## Fix

### Filter on the watched table instead (recommended)

Move the filter from the object to the trigger:

1. On the outgoing sync trigger that listens to the log table, set **Trigger By Table View** on the field in the log table itself, for example the status code of the new entry. That value is there at the moment of the insert.
2. Remove the field from the **Outgoing Sync Table View** on the object. Keep only filters on fields that are already set when the trigger fires, for example a dimension or a source code on the order.

The trigger then fires only for the statuses you want to send, and the record is no longer stopped by a value that does not exist yet.

### Use Upload Condition Code only for something that will be met later

**Upload Condition Code** on the object is checked each time the upload job runs, so it can wait for a value that arrives later, for example an external ID from another integration. Do not use it to filter out statuses that should never be sent. Those rows stay in Outgoing Data and are checked again on every run, and the upload job gets slower over time.

A condition line can also not hold a filter with several values, such as `CONFIRMED|SHIPPED`.

### Trigger later in the flow

If the value cannot be read from the watched table, trigger on a later event instead, for example when the order is released, or use **Trigger on Job Queue** with a table view that picks up records that have the status but have not been sent.

## How to check if this is your problem

1. Find a record that should have been sent and confirm there is no row in Outgoing Data for it.
2. Open the object and read the **Outgoing Sync Table View**. Look for FlowFields, or fields that are filled in after the record that fires the trigger is inserted.
3. If the trigger also fires on modify, make a small manual change on the watched record, for example the date and time on the log entry, and leave the record. If the message is now created, the filter was not met at the time of the insert.

## Related

- [Web Connect Outgoing Sync Triggers](../../products/web-connect/general/outgoing-mapping/outgoing-sync-triggers.md)
- [Web Connect Objects](../../products/web-connect/general/objects.md)
- [Outgoing triggers do not fire: no entry in Outgoing Data](outgoing-triggers-missing-permission.md)
- [How do I stop a record from syncing before it is complete?](stop-a-record-from-syncing-before-it-is-complete.md)
- [How do I resend an outgoing message from Web Connect Outgoing Data?](resend-outgoing-message.md)
