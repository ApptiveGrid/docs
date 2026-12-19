---
url: https://docs.apptivegrid.de/en/grids/eintraege-loeschen.md
description: Delete individual entries and multiple entries at once.
---

# Deleting entries

You remove what is no longer needed with a few clicks: a single entry via its menu, many entries at once via multi-selection. ApptiveGrid asks before every deletion.

## Deleting a single entry

1. Open the row menu (…) of the entry and choose **Delete row**. You find the same item in the detail view under **More actions for this entry**.
2. Confirm the question *Delete this row?* with **Delete**.

The question names the entry so you can be sure you have the right one.

## Deleting multiple entries

1. In the table, hover over the row number and tick the checkbox. Hold Shift to select a whole range. The checkbox in the header row selects many entries at once.
2. A bar with the count appears below the table, for example *12 rows selected*. Click **Delete** there. **Clear selection** drops the selection.
3. Confirm the dialog *Delete {count} entries?* with **Delete**.

While deleting, ApptiveGrid shows the progress (*Deleting 3 of 12…*). You can stop the process. Entries that were not deleted yet or could not be deleted stay selected and are listed at the end.

::: danger Deletion is permanent
The question says it clearly: *The rows are removed from the grid for everyone. This cannot be undone.* The [version history](/en/grids/versionsverlauf) shows changes to field values but doesn't bring back a deleted entry.

Before larger deletions, run a [CSV export](/en/grids/csv-export) first.
:::

## When deletion doesn't work

ApptiveGrid reports *Cannot delete* with the reason:

> *The entry is still referenced in another place.*

Or, naming the place that refers to it:

> *The entry is still referenced by {name}.*

The entry is connected to another entry via a [link](/en/grids/verknuepfungen). Remove those references first.

::: tip If the message names the place, go straight there
The second variant states who holds the reference. That saves you the search.

If it isn't stated, switch to the referencing Grid and filter on the link column. With *Link record*, a filter on the value in question leads directly to all affected rows.

This protection is intentional: it prevents references that point nowhere.
:::

## Be careful with filtered views

::: warning You delete real entries, not rows of a view
A view only shows a subset. But deletion always acts on the **Grid**: afterwards the entry is gone from all views.

Before a bulk deletion, make sure the filter matches exactly what you mean. A look at the number in the delete dialog helps: if it shows an unexpectedly high number, the selection isn't right.
:::

## Deletion and flows

::: warning Flows start on new and changed entries
The [triggers](/en/flows/trigger) of a flow respond to new and changed entries. Deleting an entry does not start a flow.

If something should happen on "removal", work with a status field: set the entry to `Cancelled` instead of deleting it, and let the flow respond to that change.
:::

## Alternatives to deleting

::: tip Hiding is often better
| Instead of deleting … | Approach |
|---|---|
| Old entries clutter the overview | Filter the view, e.g. to the last 12 months |
| Entry is done | Set the status field to `Done`, filter the view on it |
| Entry was a mistake | Deleting is right here |
| Data must be retained | Don't delete, filter |

Filtered entries still count towards the [plan-dependent number of entries per Grid](/en/grids/eintraege#limits). If that's the concern, deleting frees up room. Run an export first.
:::

## Deleting the Grid instead of entries

If the entire data set should go, deleting the Grid is the more direct way. First check whether views, forms, flows, or [pages](/en/seiten/was-sind-seiten) access it.

## Next

* [Creating and editing entries](/en/grids/eintraege)
* [Version history](/en/grids/versionsverlauf)
* [CSV export](/en/grids/csv-export)
