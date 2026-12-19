---
url: https://docs.apptivegrid.de/en/ansichten/karte.md
description: Display entries as markers on a map, with the list of entries next to it.
---

# Map

The **Map** shows entries as markers on a map, with the list of all entries next to it. You see what is where, and one click takes you from the entry to the place and back.

**Suited for:** branches, customers, job sites, properties, event venues, field service planning.

## Requirement: a location field

The position of the markers comes from a field of type **Geolocation** or **Address**. The view calls it the **Location field**.

* With **Geolocation**, the coordinates are stored directly in the field. Every entry with a value appears as a marker.
* With **Address**, an entry appears as a marker as soon as a position on the map is set for its address.

::: tip Plan-dependent: position for addresses
The position on the map for address fields depends on your plan. The hint in the application reads: *Map pins for addresses need the Pro plan or higher.* → [Change plan](/en/spaces/einstellungen#plan)

Fields of type **Geolocation** appear on the map regardless of this.
:::

## Create a map

1. In the sidebar, click **Add view or form** below the Grid and choose the type **Map** under *Add view*.
2. In the **New view** dialog, enter a name and confirm with **Create view**.
3. The new view says *This view is not set up yet.* Choose the **Location field** there. The map appears at once.

If the Grid has no suitable field yet, you see the hint *Add a location or address field to the grid first.*

You change the location field later in the **…** menu of the view with **Set up view…**. Under **Fields in this view** you also define there which fields the shared link, the CSV export and the entry dialog show.

![The rooms as markers on the map, with the list of entries beside it](/screenshots/en/ansichten/karte/karte.webp)

## Working with the map

### On the map

| Element | Function |
|---|---|
| **Marker** | One entry. A click shows a small card with its fields, **Open entry** leads to the whole entry |
| **Show list** / **Hide list** | Shows or hides the list of entries next to the map |
| **Show all markers** | Chooses the section so that all markers are visible |
| **Search this area** | Shows the entries nearest to the centre of the map. Available with a location field of type **Geolocation** |
| Status line | States the number of markers and of entries without a location |

After **Search this area**, the status line reads *Nearest to the map centre*. With **Show all entries** you return to the full display.

The view remembers section and zoom if you may edit the view. The next time you open it, the map is back there.

### The list of entries

The **Entries** list shows all entries of the view: first those with a marker, below them the group **Without location**.

* A click on a row opens the entry.
* The button *Show … on the map* on a row takes the map to the marker of that entry.

This is also a quick way to find the entries that still lack a location: they are collected under **Without location**.

On narrow screens, map and list share the space. A button at the bottom switches between **List** and **Map**.

### Creating entries

**New** in the toolbar opens the **Create entry** dialog. As soon as the entry has a location, it appears as a marker.

## Fields on the map card

**Fields** in the toolbar opens the list **Fields on the map card**. There you choose which fields the small card of a marker shows. In the **Display** section, **Show field names** shows or hides the field names, and **Show URLs as buttons** renders fields of type **Web link** as buttons.

## Filter

With **Filter** you narrow down the map, for example to a region or a status. The map offers no sorting.

::: tip Separate maps by purpose
Instead of all locations on one map, several views pay off: "Active customers", "Open jobs", "Northern region". With many markers, a filtered map is much easier to read.
:::

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

## Next

* [What is a View](/en/ansichten/was-ist-eine-ansicht)
* [Column type reference](/en/referenz/spaltentypen) with Address and Geolocation in detail
* [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
