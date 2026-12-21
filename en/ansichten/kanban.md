---
url: https://docs.apptivegrid.de/en/ansichten/kanban.md
description: >-
  Display entries as cards in lanes, move them by dragging and total a number
  per lane.
---

# Kanban

A **Kanban** board shows entries as cards in lanes. You see at a glance what is in which stage, and you simply drag a card on as soon as its status changes.

**Suited for:** workflows with clear stages, such as applications, tickets, tasks, sales opportunities or approvals.

## Requirement: a single-select field

The board needs a field of type **Single select** as its **State field**. The application puts it this way:

> *Each option of a single-select field becomes a lane.*

A state field with the options `New`, `In progress` and `Done` therefore gives you three lanes.

::: tip Options are the lanes, in this order
The lanes follow the order of the options in the field. If you want to arrange the lanes differently, change the order of the options in the field settings. This affects all views and forms that use this field.
:::

## Create a board

1. In the sidebar, click **Add view or form** below the Grid and choose the type **Kanban** under *Add view*.
2. In the **New view** dialog, enter a name and confirm with **Create view**.
3. The new view says *This view is not set up yet.* Choose the **State field** there.

If the Grid has no suitable field yet, you see the hint *Add a single-select field to the grid first.* With **Add a single-select field** you create the field including its options right there. The board then shows its lanes at once.

![Registrations as a Kanban board with one lane per status](/screenshots/en/ansichten/kanban/kanban.webp)

## Moving cards

Drag a card into another lane. The value of the state field changes immediately. Within a lane, you drag cards into the order you want.

You can do the same through the **…** menu of a card:

| Entry | Effect |
|---|---|
| **Move to…** | Puts the card into another lane |
| **Move up** / **Move down** | Changes the position within the lane |
| **Delete card** | Deletes the entry after a confirmation |

::: warning This changes real data
A moved card is a changed entry in the Grid. [Flows](/en/flows/trigger) that react to changes of entries run as with any other change. That is usually intended, for example for a notification when a card moves to `Done`.
:::

## Adding and opening cards

A click on a card opens the entry with all its fields.

You add new cards in three places:

* with **+** in the header of a lane (the card lands at the top),
* with **Add card** at the end of a lane,
* with the small **+** between two cards (the card lands exactly there).

In all three cases the **Create entry** dialog opens. The state of the lane is already filled in. The entry is only created when you confirm the dialog.

The **New** button in the toolbar creates an entry without a preselected lane.

## Cards without a state

Entries without a value in the state field belong to no lane. They collect in the **Unstacked** lane. This lane is hidden when you open the view. With **Show cards without state** in the toolbar you show and hide it.

::: tip The inbox of the board
Entries that come in through a [form](/en/formulare/formular-erstellen) often have no status yet. The *Unstacked* lane then works well as an inbox: everything in it has not been sorted in yet.
:::

## Settings

In the **…** menu of the view, open **Set up view…**. The **Set up view** dialog saves every change immediately (*Changes are saved right away.*). Close it with **Done**.

| Setting | Effect |
|---|---|
| **State field** | The single-select field whose options form the lanes |
| **Visible lanes** | Hides individual lanes, with **All** and **None** as shortcuts |
| **Show card count** | Shows the number of cards per lane |
| **Sum per lane** | Totals a number field per lane, **No sum** switches the display off |
| **Fields in this view** | Defines which fields the shared link, the CSV export and the entry dialog show |

**Set up view…** is available to everyone who may edit the view.

### Sum per lane

With **Sum per lane**, the total of a number field appears below each lane name, for example the order value of all opportunities in the `Quote` stage. You can choose fields with numbers: **Number**, **Decimal**, **Currency** as well as formulas and linked values that result in a number. The selection appears as soon as the Grid has such a field.

The sum follows the filter of the view: it counts the cards the board currently shows.

::: tip Hide what is finished
On long-lived boards, the `Done` lane keeps growing. Hide it with **Visible lanes**. The entries are kept and the board stays clear. Alternatively, filter the view to the last few weeks.

A very long lane first shows part of its cards and states how many there are in total. A filter brings the cards you are looking for to the front.
:::

## What's shown on a card

**Fields** in the toolbar opens the list **Fields on cards**. There you choose which fields appear on the cards and set their order. The selection only applies after **Save**.

The first field is the title of the card and appears in bold. The card leaves out fields without a value. An entry without a title is called **Unnamed entry**.

The **Display** section has three switches:

| Switch | Effect |
|---|---|
| **Show field names** | Shows the field name with each value |
| **Show field type icons** | Shows the icon of the field type next to the field name |
| **Show URLs as buttons** | Renders fields of type **Web link** as buttons |

::: tip Less is more
A board lives from being quick to grasp. Three or four fields per card are usually enough: title, responsibility, due date, perhaps a priority. You see everything else when you open the entry.
:::

## Filter

With **Filter** you narrow down the board. Filtered entries do not appear as cards. You set the order of the cards by hand, which is why the board offers no sorting.

::: tip One board per team
Instead of one overloaded board, several views with different filters pay off, such as "My board" and "This week". All of them work on the same data.
:::

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

## Next

* [What is a View](/en/ansichten/was-ist-eine-ansicht)
* [Column type reference](/en/referenz/spaltentypen)
* [Sharing a view](/en/ansichten/ansicht-teilen)
