---
url: https://docs.apptivegrid.de/en/ansichten/kalender.md
description: >-
  Display entries on a calendar sheet, move them and create them right in the
  calendar.
---

# Calendar

The **Calendar** view shows entries on a calendar sheet. You see what is due when, move appointments with the mouse and create new ones right on the correct day.

**Suited for:** appointments, deadlines, occupancy, vacation planning, editorial calendars.

## Requirement: a date field

The calendar places entries using a date field. Suitable field types are **Date** and **Date and time**.

## Create a calendar

1. In the sidebar, click **Add view or form** below the Grid and choose the type **Calendar** under *Add view*.
2. In the **New view** dialog, enter a name and confirm with **Create view**.
3. The new view says *This view is not set up yet.* Choose the date field under **Start** there.

If the Grid has no date field yet, you see the hint *Add a date field to the grid first.* With **Add a date field** you create it right there.

![The bookings of an event week in the calendar's month view](/screenshots/en/ansichten/kalender/kalender.webp)

## A period instead of a single date

In the **…** menu of the view, open **Set up view…**. The dialog saves every change immediately and has two fields:

| Field | Meaning |
|---|---|
| **Start** | The date field that determines the position |
| **End (optional)** | A second date field that turns the appointment into a period. **No end field** switches it off again |

Without an end field, an entry appears as a single appointment. With an end field, it runs as one continuous bar across several days, also across the change of week.

::: tip Create two fields for periods
For vacations, project phases or bookings you need two date fields in the Grid, such as `Start` and `End`. Create both, and the second one is available under **End (optional)**.
:::

## Switching the display

There are three displays to choose from:

* **Month**
* **Week**
* **Day**

The arrows take you forward and back, **Today** jumps to the current date. A click on the displayed range opens a date picker (*Go to date…*) that also takes you to far-away dates quickly. In the month and week displays, a click on the day number leads to the day view of that day.

If a day has more entries than there is room for, the calendar shows **+n more**. A click on it lists all entries of the day.

::: tip Which display for what
*Month* for the overall picture. *Week* for ongoing planning. *Day* for appointments with a time: this is where the **Date and time** field type pays off, because the entries are arranged by time of day. Entries without a time are in the **All day** row.
:::

## Creating an appointment

You have three ways:

* **New** in the toolbar: today is suggested.
* A click on an empty day: the date is already filled in.
* In the week and day displays with times: drag with the mouse across the period you want.

A small window opens with the date and, if an end field is set up, with **End date** and **End time**. **Add** creates the entry, and it then opens so you can fill in the remaining fields.

The entry is created in the underlying Grid, with all its fields.

## Viewing and moving an appointment

A click on an appointment shows its fields. From there, **Open row** opens the whole entry.

There are several ways to move it:

| Way | Effect |
|---|---|
| Drag the appointment to another day | Changes the date, a period keeps its length |
| Drag the appointment to another time in the week or day display | Changes date and time |
| Drag the bottom edge of an appointment | Changes the end, if an end field is set up |
| **Move…** in the window of the appointment | Enter **Date** and **Time** and confirm with **Apply** |

Every move changes the date fields of the entry in the Grid.

## Fields in the appointment

**Fields** in the toolbar opens the list **Fields in entries**. There you define which fields the window of an appointment shows.

## Filters and multiple calendars

With **Filter** you narrow down the calendar, as in every view.

::: tip Multiple calendars on the same data
Instead of one overloaded calendar, create several views: "My appointments", "Confirmed only" with a status filter, "Submission deadlines" on a different date field.

Each view can use a different date field. The same Grid can thus be viewed by start and by due date.
:::

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

## Next

* [What is a View](/en/ansichten/was-ist-eine-ansicht)
* [Timeline](/en/ansichten/timeline) for periods per room, person or machine
* [Column type reference](/en/referenz/spaltentypen)
