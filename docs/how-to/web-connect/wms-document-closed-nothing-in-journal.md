# WMS document is closed but nothing is in the journal

## When to use this

Your warehouse system has reported a stock adjustment or a stock count. The [WMS document](../../products/web-connect/general/wms-documents.md) in Business Central is closed and shows no error, but you cannot find the line in the journal.

This applies to all warehouse systems connected through Web Connect.

## Steps

1. **Check that the item exists.** Compare the item number on the line of the WMS document with the item list in the same environment. If the item is missing, the document can be closed without an error.
2. **Check which field the item number is in.** If the number is in **Item SKU** and **Item No.** is empty, the integration looks for the item by SKU. If you do not use item variants, the [incoming mapping](../../products/web-connect/general/incoming-data/mapping.md) may need to write to **Item No.** instead.
3. **Check that you are looking in the right journal.** Open the [logistics setup](../../products/web-connect/general/logistics-setup.md) and find the section **Item Journals**. Stock adjustments go to one template and batch, and stock counts to another.
4. **Check the template and the batch.** The template must be one that you use in your Business Central, and the names differ between languages. The batch must exist under that template.
5. **Check for a difference.** A stock count line where both systems have the same quantity is removed if **Clear Phys. Inv. On Suggested Zero Change** is on. Test with an item where the quantities differ.
6. **Check if it is already posted.** With **Auto-Post Adjustment** or **Auto-Post Balance** on, the line is posted directly. Look in the item ledger entries.

Correct the cause and process the message again. First check that the line is not already in a journal, so that the same change is not posted twice.

## How to see that it worked

On a stock adjustment that has reached the journal, **Identified** is selected and **Applies-to Document No.** shows the document number of the journal line. If both are empty on a closed adjustment, the line never reached the journal.

## Related

- [Web Connect WMS Documents](../../products/web-connect/general/wms-documents.md)
- [Web Connect Logistics Setup](../../products/web-connect/general/logistics-setup.md)
- [Find out which part of an incoming message is failing](debug-why-an-incoming-record-fails.md)
- [Integrations not running](integration-not-running.md)
