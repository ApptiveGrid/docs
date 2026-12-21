---
url: https://docs.apptivegrid.de/en/ansichten/galerie.md
description: Display entries as cards, with an image if you like.
---

# Gallery

The **Gallery** shows entries as cards, with an image if you like. This lets you take in products, people or objects at a glance instead of reading row by row.

**Suited for:** product catalogs, people directories, real estate, materials, portfolios. In short, everything where the image says more than the table row.

## Create a gallery

1. In the sidebar, click **Add view or form** below the Grid and choose the type **Gallery** under *Add view*.
2. In the **New view** dialog, enter a name and confirm with **Create view**.

The gallery needs no special field and shows your entries right away. For cards with an image, the Grid needs a field of type **Files**.

![The rooms as cards with seats, equipment, location and bookings](/screenshots/en/ansichten/galerie/galerie.webp)

## Settings

In the **…** menu of the view, open **Set up view…**. The dialog saves every change immediately (*Changes are saved right away.*). Close it with **Done**.

| Setting | Choice | Effect |
|---|---|---|
| **Image** | *No image* / *First image* | Whether an image appears on the card |
| **Card size** | *Small* / *Medium* / *Large* | Size of the cards and thus their number per row |
| **Fields in this view** | Field list | Which fields the shared link, the CSV export and the entry dialog show |

### Image

**First image** takes the first image from the **Files** field of the view. All cards then keep the same image area. If an entry has no image, the area shows a placeholder so the grid stays calm.

**No image** shows pure text cards. This is useful when there are no images but the card display is clearer than a table. A new gallery starts with this setting.

::: tip Images belong up front
The gallery takes the **first** image of the files field. If you want to control which one that is, create a separate "Cover image" field that contains only one image.
:::

### Card size

*Small* shows many entries at a glance, *Large* puts the image in the foreground. *Medium* lies in between.

::: tip Choose size by use
For a [portal](/en/seiten/portal-veroeffentlichen) that shows customers a catalog, *Large* usually fits. For internal maintenance of many entries, *Small* is more practical.
:::

## Which fields appear on the card

**Fields** in the toolbar opens the list **Fields on cards**. There you choose which fields appear on the cards and set their order. The selection only applies after **Save**.

The **Display** section has three switches:

| Switch | Effect |
|---|---|
| **Show field names** | Shows the field name with each value |
| **Show field type icons** | Shows the icon of the field type next to the field name |
| **Show URLs as buttons** | Renders fields of type **Web link** as buttons, labelled with the field name |

**Show URLs as buttons** is handy for fields such as "To the shop", "Data sheet" or "Learn more". A click on the button opens the link in a new tab.

::: tip Tidy cards for portals
Without field names and icons, a published gallery looks calmer. Also hide everything that is not needed at first glance: a card with fifteen fields reads like a narrow table.
:::

## Working in the gallery

* A click on a card opens the entry with all its fields.
* **New** in the toolbar opens the **Create entry** dialog.
* With many entries, **Load more** at the end of the gallery loads the next cards.

## Filter and sort

**Filter** and **Sort** work as in every view. The sorting determines the order of the cards.

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

## Next

* [What is a View](/en/ansichten/was-ist-eine-ansicht)
* [Manage columns](/en/ansichten/spalten-verwalten)
* [Publishing a portal](/en/seiten/portal-veroeffentlichen)
