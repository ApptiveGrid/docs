---
url: https://docs.apptivegrid.de/en/ansichten/spalten-verwalten.md
description: >-
  Show, hide, arrange and lock fields in a view, and set row height and column
  width.
---

# Manage columns

Show in each view exactly the fields that matter for the task, in the order that makes reading easy. Which fields appear is set **per view**. Other views of the same Grid remain unaffected.

::: warning Hiding is not deleting
A hidden field is only invisible in this view. The data is fully retained and is there in every other view.

**Delete field**, by contrast, removes the values from **all** entries: *The field and all its values are removed from the grid. This cannot be undone.*
:::

## Hiding columns

1. Click **Fields** in the toolbar.
2. Under **Fields in this view**, clear the checkbox of the fields you want to hide. **Show all** and **Hide all** do this in one step.
3. Confirm with **Save**. Until then the note *Applied when you save.* applies, and **Discard** takes the selection back.

The list shows at the top how many fields are shown, for example *4 of 12 shown*. At least one field stays visible.

In the spreadsheet you can also hide a single field from the menu in the column header: **Hide in this view**.

The selection reaches beyond the table: hidden fields are also absent from the entry dialog, the shared link and the CSV export of this view.

::: tip Views for different tasks
Instead of scrolling in a wide table, several views with a matching selection each are worthwhile: "Editing" with all fields, "Overview" with four columns, "For export" with exactly the fields that should go into the CSV file.
:::

![The Fields menu with the visible fields, their order and the row height](/screenshots/en/ansichten/spalten-verwalten/felder-menue.webp)

## Reordering columns

Two ways lead to the order you want:

* Under **Fields**, move a field up or down with the arrows next to its name and confirm with **Save**.
* In the menu of the column header, **Move left** and **Move right** move the column by one place.

::: tip Important things to the left
The first two to three columns are what users see first, and on narrow screens sometimes the only ones. Put there what makes the entry recognizable.
:::

## Column width and row height

You change the **width** of a column by dragging the edge of the column header. Your browser remembers the width. So it applies to you and not to others.

You set the **Row height** under **Fields** in the **Display** section:

* **Compact**
* **Short**
* **Medium**
* **Tall**

The taller the row, the more text of a field can be read without opening the entry. The row height belongs to the view and applies to everyone who opens it.

## Locking columns

Via the menu in the column header: **Lock column in this view**. After that, the column header carries a lock with the note *Column is locked in this view*. With **Unlock column in this view** you undo it.

A locked column is visible but cannot be edited in this view. That applies to the cells of the table as well as to the entry dialog you open from this view.

::: tip What locking is good for
For views in which certain fields should be visible but protected against accidental changes, for example prices in a view for order processing.

The lock applies per view. In another view of the same Grid the field stays editable. Who may change what is governed by [Roles](/en/zusammenarbeit/rollen).
:::

## Editing fields from the column header

The menu in the column header of the spreadsheet bundles everything about a field:

| Action | Effect |
|---|---|
| **Edit field** | change name, type and settings of the field |
| **Insert field left** / **Insert field right** | create a new field at this position |
| **Move left** / **Move right** | move the column |
| **Hide in this view** | hide the field in this view |
| **Lock column in this view** | protect the field against changes in this view |
| **Delete field** | remove the field with all its values from the Grid |

Under **Edit field** you also find in the **Advanced settings** section:

* **Description:** an explanatory text for the field. *Shown as a tooltip on the column name.*
* **Key:** a readable identifier of the field. *For the API and form links.*

::: warning Name and type apply to the entire Grid
Unlike hiding and arranging, these changes take effect **everywhere**: in all views and forms of the Grid.

On changing the type the application says: *Changing the type converts the values where possible. If values would be lost, you decide what happens to them.* → [Creating and changing fields](/en/grids/felder)
:::

::: tip Descriptions save follow-up questions
One sentence on "What goes in here?" helps everyone who fills in the field. In the spreadsheet, the info button at the column name opens the description.
:::

## Customizing the empty view

Via **…** → **Empty state…** you set what the view shows while it has no entries: icon, title and subtitle.

::: tip Useful in shared views
A text like "There are no bookings for this period" tells visitors what to expect.
:::

→ [Customizing the empty state](/en/ansichten/leerzustand)

## What else belongs to the view

| Setting | Applies to |
|---|---|
| Shown fields, order, locks, row height | this view only |
| Empty state | this view only |
| Column width | your browser |
| Field name, type, description, key | the entire Grid |

## Next

* [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
* [Sharing a view](/en/ansichten/ansicht-teilen)
* [Column types reference](/en/referenz/spaltentypen)
