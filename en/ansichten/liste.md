---
url: https://docs.apptivegrid.de/en/ansichten/liste.md
description: >-
  Display entries compactly one below the other, order them by hand and tick
  them off.
---

# List

The **List** displays entries compactly one below the other. You put the entries into the order that matters to you by hand, and you tick off what is done right in the list. On narrow screens it is easier to read than a table.

**Suited for:** task lists, checklists, priority lists, mobile use, embedded overviews in [portals](/en/seiten/portal-veroeffentlichen).

## Create a list

1. In the sidebar, click **Add view or form** below the Grid and choose the type **List** under *Add view*.
2. In the **New view** dialog, enter a name and confirm with **Create view**.

The list needs no special field and shows your entries right away.

![Registrations as a list with email, people and status in each row](/screenshots/en/ansichten/liste/liste.webp)

## What a row shows

**Fields** in the toolbar opens the list **Fields in rows**. There you choose the fields and their order. The selection only applies after **Save**. The application explains the structure like this:

> *The first shown text field is the title, the second the description.*

In the **Display** section, **Show field type icons** shows or hides the icons of the field types.

::: tip Stay compact
The list lives from few fields per row. A title, a short description and one or two details such as due date or responsibility are usually enough. You see everything else with **Open row**.
:::

## Ticking off

If the list shows a field of type **Checkmark**, the first of them appears as a box in front of the title. A click ticks the entry off and saves the value immediately. Ticked rows step back visually, open items stay in view.

This turns a Grid with a `Done` field into a checklist without any further setup.

## Manual order

The most important difference to the table: entries can be put into an order **by hand**. The view remembers this order.

> *Drag rows to reorder them, or use the menu of a row (Alt+Arrow up/down).*

| Way | How it works |
|---|---|
| Dragging | Drag the row to the place you want with the mouse |
| Menu of the row | **Move to top**, **Move up**, **Move down**, **Move to bottom** |
| Keyboard | Alt+Arrow up or Alt+Arrow down on the menu of the row |

Everyone who may edit the view can change the order.

::: warning Sorting and manual order
While a sorting is active, it determines the order. The list points this out:

> *This view has a saved sorting, so its rows keep that order and cannot be moved by hand.*

With a temporary sorting, the hint reads:

> *The rows are sorted temporarily, so they keep that order and cannot be moved by hand. Clear the sorting to move rows again.*

If you want to order by hand, remove the sorting of the view.
:::

::: tip Manual order or sorting
Consider what works for your case:

* **Manual order** for priorities, workflows and everything where the order is a conscious decision.
* **Sorting** for everything that follows from the data, such as due date, amount or name.

If you need both, create two views: a sorted one for analysis and a manual one for prioritizing.
:::

## Opening and creating entries

* **Open row** on a row shows the entry with all its fields.
* **New** in the toolbar opens the **Create entry** dialog.
* With many entries, **Load more** at the end of the list loads the next rows.

Which fields the shared link, the CSV export and the entry dialog show is defined in the **…** menu of the view under **Set up view…** (**Fields in this view**).

## Filter and sort

**Filter** and **Sort** work as in every view. Grouping is reserved for the [spreadsheet](/en/ansichten/filtern-sortieren-gruppieren).

::: tip Status at a glance without grouping
For an overview by status, create one filtered list per status, such as "Open" and "In progress". If the stages should stand side by side, the [Kanban board](/en/ansichten/kanban) fits.
:::

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

## Embedding a list in a page

The list is well suited for [pages and portals](/en/seiten/was-sind-seiten): with the **View** block you embed it in a page.

→ [Embedding views and reports](/en/seiten/auswertungen)

## Next

* [What is a View](/en/ansichten/was-ist-eine-ansicht)
* [Kanban](/en/ansichten/kanban)
* [Manage columns](/en/ansichten/spalten-verwalten)
