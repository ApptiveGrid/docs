---
url: https://docs.apptivegrid.de/en/grids/suche.md
description: Find entries, Grids, and pages in ApptiveGrid, via search and via filters.
---

# Search

Search takes you straight to what you need: a customer, an order number, a Grid, or a page. You type a term, pick a result, and you're there.

## Search

In a Space, the search sits in the top bar (**Search space**, field *Search…*). **Ctrl+K** or **⌘K** opens it from anywhere in the Space.

The search finds *grids, pages and entries*:

| Result | What happens when you pick it |
|---|---|
| **Grids and pages** whose name contains the term | The Grid or the page opens |
| **Entries**, grouped by their Grid | The entry opens in the [detail view](/en/grids/eintraege#in-the-detail-view) while the current page stays behind it |

Use the arrow keys to choose a result and Enter to open it. If a Grid has more results than the overview shows, **Show all {count} in {grid}** leads to the full list for that Grid. There, **Load more ({shown} of {total})** fetches more.

With no results, *No results for "{term}"* appears.

## Search or filter?

Both lead to entries, but they do different things:

| | Search | [Filter](/en/ansichten/filtern-sortieren-gruppieren) |
|---|---|---|
| Purpose | Find something specific | Show a subset permanently |
| Duration | One-time | Part of the view |
| Applies to | You | everyone who sees the view |
| Precision | Free text | Condition per field |

::: tip Rule of thumb
**Search** when you're looking for a specific entry and know its name or a value.
**Filter** when you regularly work with the same subset.

If you only need a subset briefly without changing the view for others, use the **temporary filter**. The application explains it like this: *Temporary filters apply on top of the view’s saved filter and are not stored.*
:::

## Searching within a view

The toolbar of a view has its own **Search** button. It opens the same search, narrowed to the entries of this view. The view's saved filter still applies, so you search within the already narrowed set. From there, one step takes you back to searching the whole Space.

::: tip Proceed in two stages
First narrow down roughly with the filter, then search in the view. For large Grids, this is faster and more precise than a free-text search over everything.
:::

## Searching in portals

For a view embedded in a [page](/en/seiten/was-sind-seiten), you control via the block setting **Show search** whether visitors may search. Likewise **Show filter**.

::: tip Turn it on for portals with many entries
In a portal with many entries, visitors find what they need much faster with a search field. Neither option changes access rights: they only allow searching the data that's already visible.
:::

→ [Embedding views and analyses](/en/seiten/auswertungen)

## Finding an entry via its field

Fields of type **Link record** and **Link multiple records** have their own search in the entry picker. With no results, *No entries match your search.* appears.

::: warning The target view determines the selection
The picker shows the entries of the **view** that is stored with the link. If that view is filtered, only the entries that pass the filter are offered.

If a known entry doesn't appear, check the filter of the target view first. → [Linking Grids](/en/grids/verknuepfungen)
:::

## Searching Spaces

The Space overview has its own search (*Search spaces*), which searches Space names, not their contents. If no name matches, *No space matches "{term}".* appears.

→ [Creating a Space](/en/spaces/space-anlegen)

## Next

* [Filtering, sorting, grouping](/en/ansichten/filtern-sortieren-gruppieren)
* [Creating and editing entries](/en/grids/eintraege)
* [Linking Grids](/en/grids/verknuepfungen)
