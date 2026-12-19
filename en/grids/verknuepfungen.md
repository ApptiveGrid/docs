---
url: https://docs.apptivegrid.de/en/grids/verknuepfungen.md
description: Link entries between Grids and spread data sensibly across multiple tables.
---

# Linking Grids

A **link** connects an entry with one or more entries of another Grid. That way you maintain every piece of information in exactly one place and use it wherever it is needed.

## When it pays off

When values repeat, they belong in their own Grid.

An example: you record registrations for events. Without a link, every registration repeats the event name, the date, and the location. If the location changes, you'd have to update it everywhere.

With a link:

```
Grid "Events"                  Grid "Registrations"
├── Title                      ├── Name
├── Date           ←───────────┤ Event         (Link record)
├── Location                   ├── Email
└── Price                      └── Status
```

The location is stored **once**. Every registration points to it.

::: tip The rule of thumb
If a value appears identically in multiple rows, it belongs in its own Grid. This applies to customers, products, locations, projects, categories.
:::

## The two link types

| Column type | Refers to |
|---|---|
| **Link record** | exactly one entry |
| **Link multiple records** | any number of entries |

**Link record** is the standard case: a registration belongs to one event, an invoice to one customer.

**Link multiple records** is used when several things belong together: a project has multiple participants, an invoice has multiple line items.

## Create a link

1. Create a new field in the Grid (**Add field**).
2. As the **Type**, choose **Link record** or **Link multiple records**.
3. Under **Link to**, choose the View from which entries are linked (*Choose a view*). The list shows the Views of the other Grids of this Space, grouped by Grid.
4. Confirm with **Add field**.

If you haven't given the field a name of your own yet, ApptiveGrid suggests the name of the target Grid.

::: tip Create the target Grid along the way
If the target Grid doesn't exist yet, choose **Create a new grid** below the selection, enter a name and confirm with **Create**. The new Grid is available as the target right away. You add its fields afterwards.
:::

::: tip You choose a View
The selection happens via a **View** of the target Grid. It is a good idea to create a clearly named View of its own for the link, such as "All events". That keeps it easy to see what the field refers to.
:::

## Using a link

In the entry, **Select** opens the list of entries of the target Grid. You search for the entry you want and select it. With **Change** you swap the selection later. If nothing matches the search, ApptiveGrid reports *No entries match your search.*

With **Link multiple records**, the field shows how many entries are linked. **Remove all** removes all links at once. The confirmation makes clear: *Only the links are removed. The entries stay in their grid.*

Link fields can also be asked for in [Forms](/en/formulare/felder-konfigurieren).

![Choosing the linked bookings of a room](/screenshots/en/grids/verknuepfungen/verknuepfung-waehlen.webp)

## Move existing columns into a Grid of their own

If the repeated values already sit in your Grid, such as venue and address in every registration, you turn them into a linked Grid in one step:

1. In the View, open the **…** menu and choose **Move fields to a new grid…**.
2. Under **Fields to move**, tick the fields.
3. Enter the **Name of the new grid** and confirm with **Move to new grid**.

The dialog describes the result:

> *Select the fields you want to move to a new grid. A reference to the new grid takes their place in the original grid.*

The new Grid gets one entry per distinct combination of values, and every row of the original Grid is linked to its entry. The fields on offer are the ones that can be moved. Links and calculated fields are not among them.

## The limit: no nested links

::: warning Links are single-level
If you refer to a Grid that is itself already linked elsewhere, ApptiveGrid may report:

> *Links to grids that are already linked elsewhere are not possible yet.*

You therefore build a chain like `Registration → Event → Venue` in one of the following ways.
:::

**How to get there:**

* **Keep the data model flat.** Store location and date directly in "Events" instead of building another reference.
* **Link directly.** Additionally refer from "Registrations" straight to "Venues".
* **Use linked value.** Fetch the value you need via a [calculated field](/en/grids/berechnete-felder) instead of creating another link.

Plan your data model with this property in mind from the start. That saves restructuring later.

## Deleting entries with links

::: warning Linked entries are protected
If an entry is referenced elsewhere, ApptiveGrid reports *Cannot delete* together with:

> *The entry is still referenced in another place.*

Or, when the referring entries can be named:

> *The entry is still referenced by {names}.*

First remove the links pointing to this entry. This is a safeguard: no reference points to nothing.
:::

With many references, a filtered View in the referring Grid helps you find all affected entries.

## Filtering by links

Link fields support the conditions *is empty* and *is not empty*. For **Link record** you can additionally compare with *is* and *is not* against a chosen entry. For **Link multiple records**, *has any of*, *has none of* and *has all of* are added.

::: tip Find incomplete records
A filter `Event` `is empty` shows all registrations without an assigned event. That is the fastest way to find data gaps after an import.
:::

## What becomes possible afterward

Two calculated field types build on a link:

* **Use linked value**: fetches a value from the linked entry, such as the event date into the registration
* **Calculate sum**: sums across several linked entries, such as the line items of an invoice

→ [Calculated Fields](/en/grids/berechnete-felder)

## Next

* [Calculated Fields](/en/grids/berechnete-felder)
* [Column type reference](/en/referenz/spaltentypen)
* [Creating and changing fields](/en/grids/felder)
* [Start a flow via a button from an entry](/en/grids/flow-button)
