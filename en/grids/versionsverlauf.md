---
url: https://docs.apptivegrid.de/en/grids/versionsverlauf.md
description: Trace changes to an entry and restore earlier values.
---

# Version History

The version history shows **who changed what and when** on an entry, and lets you bring back earlier values. This way you settle questions quickly and undo an accidental change with two clicks.

In the interface, the area is called **History**.

## Opening the history

Open an entry in the [detail view](/en/grids/eintraege#in-the-detail-view) and click **History** at the top. In narrow windows you find the item in the menu **More actions for this entry**. The history appears next to the fields, with the newest change at the top.

For each change you see:

| Detail | Example |
|---|---|
| Who | *{Name} changed 2 fields* |
| When | Time |
| What | Field name with **Before:** and **After:** |

The creation appears as *{Name} created this entry*.

For text fields, the history marks which characters were removed and which were added. For files, it states whether they were *added*, *removed*, or are *unchanged*.

Clicking the time switches between relative and absolute display. **Load more changes** fetches older changes, **Refresh history** gets the latest state.

Empty values appear as **(empty)**. If a field has since been deleted, you see the name it had at the time of the change, or *Unknown field*. If a person can no longer be identified, you see *Unknown user*.

::: tip The fastest way to the cause
If a value is unexpectedly different, the history usually answers the question right away: you see who changed it when, and what was there before.
:::

![An entry with its history open: who changed which field when](/screenshots/en/grids/versionsverlauf/verlauf.webp)

## Restoring a value

Next to a changed field, the button *Restore the old value of {field}* brings back the earlier value. ApptiveGrid asks first (**Restore?**), and you confirm with **Restore**.

A value can be restored when you are allowed to edit the entry and the field still exists and is editable.

::: warning Restoring creates a new change

> *This does not delete the history entry. It writes the old value as a new change.*

So the history is **not** rewound. Another step is added that sets the old value again. The history stays complete.

This new change is a change like any other and can start a [flow](/en/flows/trigger) with the *Row updated* trigger.
:::

## Retention period

How far back the history goes depends on your plan. The application shows it in the history, for example:

> *Your plan keeps the history of the last day.*

Depending on the plan, the notice names a longer period or reads *Your plan keeps the complete history.* The **Longer history** link leads to the plans.

::: warning The history goes back as far as the plan
Changes older than the retention period are no longer shown in the history.

If you need long-term traceability, for example for legal reasons, deliberately store changes as data: an additional "Log" Grid that a [flow](/en/flows/aktionen) writes to on every relevant change.
:::

If there's nothing there, *No changes recorded yet.* appears.

## What the history doesn't cover

::: danger Deleted entries can't be restored
The version history logs changes to **field values** of an existing entry. It doesn't bring back a deleted entry.

So before larger deletions, run a [CSV export](/en/grids/csv-export). → [Deleting entries](/en/grids/eintraege-loeschen)
:::

The history belongs to the individual entry. Changes to the structure, that is to fields, views, forms, and flows, are not part of it.

## Next

* [Creating and editing entries](/en/grids/eintraege)
* [Deleting entries](/en/grids/eintraege-loeschen)
* [CSV export](/en/grids/csv-export): back up data
