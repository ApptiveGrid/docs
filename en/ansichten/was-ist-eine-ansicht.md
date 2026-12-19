---
url: https://docs.apptivegrid.de/en/ansichten/was-ist-eine-ansicht.md
description: >-
  Understanding views in ApptiveGrid. Seven view types show the same data the
  way each task needs it.
---

# What is a View

With **views** you show the same data the way each task needs it: as a spreadsheet for data maintenance, as a Kanban board for the workflow, as a calendar for appointments. A view determines which entries are visible, in what order they appear and which fields are shown.

**A view does not change the data.** It is a lens on the same Grid.

## Why this matters

Get the difference clear early on. It explains why you can create, rebuild and delete views freely:

| | Grid | View |
|---|---|---|
| Contains | the data | display rules only |
| When deleted | data is gone | data is retained |
| Number | one per dataset | as many as you like per Grid |

A Grid "Tasks" can have at the same time:

* a spreadsheet with all tasks,
* a filtered spreadsheet with only open tasks,
* a Kanban board by status,
* a calendar by due date.

Four views, one dataset. If someone changes a task in the Kanban board, the change shows in all other views as well.

The views of a Grid are listed in the sidebar directly below the Grid. A click opens the view.

## The seven view types

### Spreadsheet

The classic table: rows are entries, columns are fields. It is the starting point for everything else and the only view in which you can [group](/en/ansichten/filtern-sortieren-gruppieren#grouping) entries.

Suited for: data maintenance, editing many entries, a complete overview.

### Kanban

Cards in lanes that can be moved from lane to lane. The lanes come from the **State field**, a field of type **Single select**. The application puts it this way: *Each option of a single-select field becomes a lane.*

Suited for: workflows with clear stages such as job applications, tickets, sales opportunities.

→ [Kanban](/en/ansichten/kanban)

### Calendar

Entries on a calendar sheet. One date field sets the **Start**, a second one optionally the **End**.

Suited for: appointments, deadlines, bookings.

→ [Calendar](/en/ansichten/kalender)

### Map

Entries as markers on a map. The **Location field** is a field of type **Address** or **Geolocation**.

::: tip Addresses on the map
For an address to appear as a marker, it needs a position on the map. This depends on your plan. The note in the application reads: *Map pins for addresses need the Pro plan or higher.* For fields of type **Geolocation** you enter the coordinates directly.
:::

→ [Map](/en/ansichten/karte)

### Gallery

Entries as cards, optionally with the first image of the entry. You set image and card size per view.

Suited for: product catalogs, people directories, anything image-heavy.

→ [Gallery](/en/ansichten/galerie)

### List

A compact, stacked display that also reads well on narrow screens. The application explains the layout like this: *The first shown text field is the title, the second the description.*

→ [List](/en/ansichten/liste)

### Timeline

Entries as bars on a timeline. Suited for project planning and occupancy plans.

::: warning Two prerequisites

1. **A field of type *Link multiple records*.** It determines which linked entries appear as bars. If it is missing, the set-up says: *Add a field that links multiple records first.*
2. **Date fields in the linked Grid** for **Start** and **End**.

So the timeline is set up across two Grids.

It also depends on your plan. The note in the application: *The timeline view is part of the Pro plan. Upgrade to Pro to use it.*
:::

→ [Timeline](/en/ansichten/timeline)

## Create a view

1. Expand the Grid in the sidebar.
2. Below it, click **Add view or form** and choose the view type.
3. In the **New view** dialog, enter a name. You can still change the **Type** there.
4. Confirm with **Create view**.

Kanban, calendar, map and timeline need a field by which they arrange the entries. As long as it is missing, the view shows the note *This view is not set up yet.* and offers the selection right there. Later you change the settings via **…** → **Set up view…**.

![The menu for adding a view, with every view type and the form](/screenshots/en/ansichten/was-ist-eine-ansicht/ansicht-hinzufuegen.webp)

## The view menu

On the right of the toolbar, **…** opens the view menu. You see the items your role allows.

| Item | Effect |
|---|---|
| **Set up view…** | Settings of the view type, such as the state field of a Kanban board |
| **Rename** | a new name for the view |
| **Icon…** | a custom icon for the view in the sidebar |
| **Key…** | *The key is a readable identifier for this view. You can use it to connect the view to an app.* |
| **Empty state…** | what the view shows while it has no entries → [Customizing the empty state](/en/ansichten/leerzustand) |
| **Duplicate** | a copy of the view |
| **Move fields to a new grid…** | move selected fields into a Grid of their own, a link takes their place |
| **Download CSV** | the entries of the view as a file → [CSV Export](/en/grids/csv-export) |
| **Import CSV…** | take over entries from a file → [CSV Import](/en/grids/csv-import) |
| **Scheduled changes** | changes to entries of this Grid that are saved at a set time |
| **Copy link** | the address of the view for people who have access to the Space |
| **Delete** | removes the view |

::: tip Duplicating saves work
**Duplicate** creates a copy named "… (copy)". It takes over the type, fields, filter, sorting, icon and settings of the view. That is faster than building a similar view from scratch.
:::

::: warning Deleting a view
The confirmation when deleting reads: *The view is removed. The rows stay in the grid.*

Check beforehand whether you have shared the view through a link or embedded it in a page.
:::

## What belongs to the view and what belongs to the Grid

This distinction saves questions within the team:

| Setting | Applies to |
|---|---|
| Saved filter | **this view only** |
| Saved sorting | **this view only** |
| Grouping | **this view only** |
| Shown fields and their order | **this view only** |
| Locked columns | **this view only** |
| Row height | **this view only** |
| Empty state | **this view only** |
| Field name | **the entire Grid** |
| Field type | **the entire Grid** |
| Selection options | **the entire Grid** |
| Entries and values | **the entire Grid** |

In short: Everything that has to do with *presentation* belongs to the view. Everything that has to do with *structure and content* belongs to the Grid.

So if you change the name of a field, it changes everywhere. If you hide a field, that only affects this view.

## Sharing a view

Every view can be shared through a link, also with people without an ApptiveGrid account. Visitors see the view read-only, and only what the view shows. Filters and hidden fields therefore also act as a privacy screen.

::: warning Filters are not full-fledged access protection
For confidential data, don't rely solely on hiding it in a shared view. Also decide who may open the link. → [Restricting access](/en/ansichten/ansicht-teilen#restricting-access)
:::

→ [Sharing a view](/en/ansichten/ansicht-teilen)

## Next

* [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
* [Manage columns](/en/ansichten/spalten-verwalten)
* [Sharing a view](/en/ansichten/ansicht-teilen)
