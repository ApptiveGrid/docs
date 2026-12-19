---
url: https://docs.apptivegrid.de/en/ansichten/filtern-sortieren-gruppieren.md
description: >-
  Filter, sort and group entries in a view, temporarily for yourself or saved
  for everyone.
---

# Filtering, Sorting, Grouping

With these three tools you see exactly the entries you need right now, in the order that suits the task. You try everything **temporarily** first, without changing the view for others. What proves useful, you save to the view.

All three apply **only to the current view**. Other views of the same Grid remain unaffected.

| Tool | Available in |
|---|---|
| **Filter** | all view types |
| **Sort** | spreadsheet, calendar, gallery, list, timeline |
| **Group** | spreadsheet |

## Filtering

A filter determines which entries are visible.

### Creating a filter

1. Click **Filter** in the toolbar.
2. Choose **Add condition**.
3. Choose **Field**, **Operator** and **Value**.

Example: `Status` `is` `Open`.

The filter takes effect right away while you type. The **Filter** button shows the number of conditions in effect. **Clear filter** removes all conditions at once.

![A table's filter with the condition status is Confirmed](/screenshots/en/ansichten/filtern-sortieren-gruppieren/filter.webp)

### Available conditions

Which conditions are available depends on the field type:

| Condition | Available for |
|---|---|
| is / is not | text, numbers, date, Checkmark, Single select, Link record, User, Group |
| contains / does not contain | text-like types |
| less than / greater than | Number, Decimal, Currency |
| before / after | Date, Date and time, Created at |
| has any of / has none of / has all of | Multiple select, Link multiple records, Groups |
| is empty / is not empty | all types |

The complete mapping is under [Filter conditions](/en/referenz/filterbedingungen).

### Relative values

For fields of type **Date** you choose under **Kind of value** what the field is compared with:

| Kind of value | Meaning |
|---|---|
| **Exact date** | a fixed date |
| **Today**, **Tomorrow**, **Yesterday** | the respective day, relative to the day the view is opened |
| **Days ago** | a **Number of days** before today |
| **Days from today** | a **Number of days** after today |

This way a view such as "Due this week" stays current every day without anyone adjusting the date.

For fields of type **User** and **Created by** the filter compares with **Logged-in user**, that is, with the person who is opening the view.

::: tip Personal views without copies
The condition `Responsible` `is` `Logged-in user` creates a view that shows each person their own entries. So you don't need a view per team member.
:::

For fields of type **Groups** there is correspondingly **Logged-in user’s groups**. → [Groups](/en/zusammenarbeit/gruppen#filtering-views-by-group)

### Filter groups

You combine multiple conditions with the selection at the top of the filter:

* *All conditions must match*
* *Any condition may match*

With **Add group** you form sub-groups with their own combination, and with them expressions like "A and (B or C)".

::: tip Up to three levels
*Groups can be nested three levels deep.* That is enough for rules like "A and (B or (C and D))" as well.
:::

### Incomplete conditions

A condition that still lacks its value stays in the filter and is skipped. The other conditions keep working. The note on this reads:

> *Conditions without a value have no effect and are not saved.*

### Saved and temporary filters

There are two kinds:

| Kind | Behavior |
|---|---|
| **Saved filter** | Part of the view. Applies to everyone who sees this view, including through shared links. |
| **Temporary filter** | Applies only to you, on top of the saved filter. It is not saved to the view. |

What you enter under **Filter** is a temporary filter at first. The note in the filter reads: *Temporary filters apply on top of the view’s saved filter and are not stored.*

The temporary filter is part of the address of the page. It is therefore kept when you reload the page or bookmark the address. When you switch to another view, that view starts without a temporary filter.

**Save filter to view** turns the temporary filter into the saved one. If the view already has a saved filter, ApptiveGrid asks:

| Choice | Effect |
|---|---|
| **Add to saved filter** | entries must match the saved filter and the new conditions, as shown right now |
| **Replace saved filter** | only the new conditions apply |

**Edit saved filter** loads the saved filter for changing, **Remove saved filter** takes it back.

Saving is available to everyone who may change the view. With the Reader role you filter and sort temporarily.

::: tip Try temporary first
If you are working in a view that colleagues also use, stay with the temporary filter. A saved filter changes the view for everyone.
:::

### New entries and the filter

If you create an entry in a filtered spreadsheet, it stays visible even if it does not match the filter. That way you can fill it in at your own pace. The spreadsheet marks it with the note *Not in the current filter* and counts it separately in the footer, for example *7 of 7 rows + 1 new*.

The entry is saved in any case. You will find it again in a view without this filter.

## Sorting

Sorting determines the order of entries.

1. Click **Sort**.
2. Choose **Add sorting**, then the field and the direction (**Ascending** or **Descending**).
3. Add further criteria if needed. Up to five are possible.

The order of the criteria is their priority: *The first criterion counts most; later ones order rows that are equal so far.*

Example: first by `Priority` descending, then by `Due on` ascending.

::: tip Faster in the spreadsheet
In the spreadsheet, a click on a column header sorts by that column. With the Shift key held down you add another column to the sorting.
:::

As with the filter, there is a temporary and a saved sorting:

> *A temporary sorting replaces the saved one until you clear it or save it to the view. It stays in the address of the page.*

**Save sorting to view** applies it for everyone. If the view already has a saved sorting, you choose between **Add to saved sorting** and **Replace saved sorting**. With **Edit saved sorting** and **Remove saved sorting** you change it later.

For a field of type **Geolocation** you can enter a location under **Distance to** and sort by the distance to it. This sorting is temporary.

In a **list** with a manual order: *Any sorting switches off the manual order of the rows.*

## Grouping

Grouping bundles the entries of a **spreadsheet** by the values of a field. Each group gets a header row with the value and the number of its entries and can be expanded and collapsed. Entries without a value are in the group **No value**.

1. Click **Group** in the toolbar.
2. Choose a field under **Group by**.
3. Set the **Order** of the groups: **Ascending** or **Descending**.

**Remove grouping** undoes it. The grouping is saved to the view and therefore applies to everyone who opens it.

Fields of type **Single select**, **Checkmark**, **User** and **Link record** are particularly well suited.

![Registrations grouped by status, with the number of rows per group](/screenshots/en/ansichten/filtern-sortieren-gruppieren/gruppiert.webp)

### Aggregates

In the footer of each group you can show a **Summary** per column:

| Summary | Meaning | Available for |
|---|---|---|
| **Sum** | Sum of all values | Number, Decimal, Currency |
| **Average** | Mean value | Number, Decimal, Currency |
| **Minimum** | smallest value | Number, Decimal, Currency |
| **Maximum** | largest value | Number, Decimal, Currency |
| **Filled** | Number of entries with a value | all types |
| **Empty** | Number of entries without a value | all types |
| **Checked** | Number of checked checkmarks | Checkmark |
| **Unchecked** | Number of unchecked checkmarks | Checkmark |
| **None** | no summary | all types |

You choose the summary **directly in the footer of a group** below the respective column.

::: tip A separate summary per column
The setting applies per column. In a spreadsheet grouped by customer, you can show the **Sum** of the amounts, the **Average** of the durations and, with **Filled**, the number of entries with a note at the same time.
:::

::: tip Analysis without a chart
Grouping with a sum is a quick way to an analysis: "Revenue per customer" is a grouping by customer with the sum of the amount field.
:::

## How they interact

The three tools work in this order:

1. **Filter** decides which entries are included at all.
2. **Grouping** bundles the remaining entries. For this, the spreadsheet orders them by the group field first.
3. **Sorting** orders within the groups.

Summaries always refer to the **filtered** set.

## Next

* [Search](/en/grids/suche): the difference between searching and filtering
* [Manage columns](/en/ansichten/spalten-verwalten)
* [Filter conditions](/en/referenz/filterbedingungen)
* [Sharing a view](/en/ansichten/ansicht-teilen)
