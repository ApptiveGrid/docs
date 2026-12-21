---
url: https://docs.apptivegrid.de/en/ansichten/leerzustand.md
description: Change the icon, title and subtitle a view shows while it has no entries.
---

# Customizing the empty state

A view without entries does not have to feel empty. With your own icon, title and subtitle you explain what will appear here, or that there is nothing to do right now.

Without your own settings the view shows a default text. In the spreadsheet it reads:

> **No rows yet**
> *This grid has fields, but nothing has been added. Add the first row here, through a form or the API.*

Gallery, list and timeline show *No entries*.

## Changing it

In the toolbar, open **…** → **Empty state…**. The dialog explains: *What this view shows while it has no rows. Parts you leave empty keep the default.*

| Field | Effect |
|---|---|
| **Icon** | The symbol above the text. **Choose icon…** opens the picker, **Use default icon** restores the symbol of the view type. |
| **Title** | The heading |
| **Subtitle** | The explanatory text below it |

You can also change only one part, for example just the title.

The setting applies **per view**. Other views of the same Grid remain unaffected. Everyone who opens the view sees the empty state.

A custom empty state is available for **spreadsheet**, **gallery**, **list** and **timeline**. Kanban, calendar and map show their lanes, their calendar sheet or their map even without entries.

## When it's worth doing

::: tip Especially in shared views
"No rows yet" is clear to you. Someone who opens a [shared view](/en/ansichten/ansicht-teilen) or a [portal](/en/seiten/portal-veroeffentlichen) appreciates an explanation.

For example: "There are no bookings for this period." or "Your requests will appear here once they have been processed."
:::

Other cases:

| Situation | Possible text |
|---|---|
| Task view, everything done | *All done, nothing to do.* |
| Filtered view "Overdue" | *No overdue items.* |
| New Grid under construction | *Create the first entry here.* |
| Shared view for customers | *As soon as documents are available, they will appear here.* |

::: tip An empty state can be good news
With filtered views, "no entries" often means there is nothing to do. Phrase the text accordingly.
:::

## Empty doesn't always mean empty

Before you adjust the text, it is worth looking at the cause:

| Cause | Recognizable by |
|---|---|
| The Grid has no entries | Views without a filter are empty too |
| The **saved filter** of the view lets no entry through at the moment | The **Filter** button shows the number of conditions, **Edit saved filter** shows them in detail |
| A **temporary filter** is active | The view reports *No rows match the filter* and offers **Clear filter** |

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren#saved-and-temporary-filters)

## Next

* [What is a view](/en/ansichten/was-ist-eine-ansicht)
* [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
* [Publishing a portal](/en/seiten/portal-veroeffentlichen)
