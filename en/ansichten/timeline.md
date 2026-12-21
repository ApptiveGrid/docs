---
url: https://docs.apptivegrid.de/en/ansichten/timeline.md
description: >-
  Display linked entries as bars on a time scale, one row per room, person or
  machine.
---

# Timeline

The **Timeline** shows what is occupied when and where: one row per room, person or machine, and in it the related bookings or assignments as bars on a time scale. You see free times and overlaps at a glance.

**Suited for:** project planning, occupancy schedules, resource overviews, staff scheduling.

::: tip Plan-dependent
The Timeline depends on your plan. The hint in the application reads: *The timeline view is part of the Pro plan. Upgrade to Pro to use it.* → [Change plan](/en/spaces/einstellungen#plan)

Rows your plan does not include appear dimmed with a lock (*Locked on your plan*). A click on them shows the hint with the way to change the plan.
:::

## Requirements

The Timeline works with **two linked Grids**. That makes it the right tool for occupancy.

::: tip Why two Grids
A time scale needs **rows** and **bars**, and those are two different things: rooms and bookings, employees and assignments, machines and orders.

So plan your data model with two Grids from the start if you want to use a Timeline.
:::

Two things must be in place:

1. **A field of type _Link multiple records_** in the Grid the view is based on. If it is missing, the view says: *Add a field that links multiple records first.*
2. **A date field in the linked Grid** (type **Date** or **Date and time**) for the start, ideally a second one for the end.

→ [Linking Grids](/en/grids/verknuepfungen)

## The structure

An example for a booking schedule:

```
Grid "Rooms"                    Grid "Bookings"
├── Name                        ├── Title
└── Bookings   ────────────────►├── From   (Date)
    (Link multiple              └── To     (Date)
     records)
```

The Timeline is based on **"Rooms"**:

* Each room becomes a **row** of the time scale.
* The linked **bookings** appear as bars in it.
* Their start and end determine position and length.

::: tip The mental model
The Grid with the Timeline provides the **rows**, the linked Grid the **bars**.

So build the data model from the question: *What should stand one below the other?* Rooms, employees, machines, projects. That is the Grid the view is based on.
:::

## Setting it up

1. Create both Grids and link them with a field of type **Link multiple records**.
2. Make sure the linked Grid has date fields for start and end.
3. In the sidebar, click **Add view or form** below the first Grid and choose the type **Timeline** under *Add view*. Enter a name and confirm with **Create view**.
4. The new view says *This view is not set up yet.* First choose **Linked records** there, then **Start (linked grid)**.

You add the end in the **…** menu of the view with **Set up view…**. The dialog saves every change immediately (*Changes are saved right away.*), and you close it with **Done**.

| Setting | Meaning |
|---|---|
| **Linked records** | The link field the bars come from |
| **Start (linked grid)** | Date field in the linked Grid |
| **End (linked grid)** | Second date field in the linked Grid. **No end field** shows the bars with their start only |

![Room occupancy as a timeline: one row per room, the bookings as bars](/screenshots/en/ansichten/timeline/zeitleiste.webp)

## Working in the timeline

| Element | Function |
|---|---|
| **Scale** | *Day*, *Week*, *Month*, *Year* |
| **Today** and the arrows | Jump to the current date and page through the time range |
| Month in the year scale | A click on a month switches to the month scale of that month |
| **Now** line | Marks the current moment if it lies in the range shown |
| Name of the row | A click opens the entry of the row, such as the room |
| Bar | A click opens the linked entry, such as the booking |

If bars of a row overlap, they are placed one below the other. Double bookings stand out immediately. A linked entry without a name appears as **Untitled**.

**New** in the toolbar creates a new row, that is an entry in the Grid of the view. With **Fields** you define under **Fields in entries** which fields appear when an entry is opened. **Filter** and **Sort** apply to the rows.

::: tip Scale by planning horizon

* **Day** for day planning with times
* **Week** for ongoing scheduling
* **Month** for project phases
* **Year** for annual planning and utilization
  :::

## Timeline or Calendar?

Both display time but answer different questions:

| | [Calendar](/en/ansichten/kalender) | Timeline |
|---|---|---|
| Basis | a date field in its own Grid | a link plus date fields in the linked Grid |
| Structure | one Grid | **two Grids** |
| Display | calendar sheet | time scale with rows |
| Scales | day, week, month | day, week, month, **year** |
| Strength | appointments | **utilization and overlaps** |

::: tip When the Timeline pays off
If you only want to see appointments, use the Calendar. It is set up in a minute.

The Timeline pays off when you want to compare **occupancy side by side**: Which room is free? Which machine is double-booked? Who has capacity when?
:::

## When nothing appears

| Symptom | Cause and solution |
|---|---|
| *Add a field that links multiple records first.* | The Grid of the view has no field of type **Link multiple records**. Create it in the Grid |
| *This view is not set up yet.* | **Linked records** or **Start (linked grid)** has not been chosen yet |
| *No linked records with dates in this range.* | There are no bars in the range shown. Page on or choose a larger **Scale** |
| Rows without bars | The entries have no link, or the start field of the linked entries is empty |
| Dimmed rows with a lock | The rows are not included in your plan, see the hint above |

::: tip Finding data gaps
A filter `From` *is empty* in a spreadsheet view of the linked Grid shows all entries that get no bar on the Timeline. → [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
:::

## Next

* [What is a View](/en/ansichten/was-ist-eine-ansicht)
* [Calendar](/en/ansichten/kalender)
* [Linking Grids](/en/grids/verknuepfungen)
