---
url: https://docs.apptivegrid.de/en/spaces/space-loeschen.md
description: Deleting a Space or leaving a share, and what to check beforehand.
---

# Delete a Space

A finished project or a test Space can be removed in a few clicks. That keeps your Space overview tidy.

::: danger A deleted Space takes everything with it
The app points this out before you delete:

> *All grids, views, forms and rows in this space are deleted. This cannot be undone.*

So check the points below before you delete.
:::

## Check beforehand

### 1 · Back up your data

Pull a [CSV export](/en/grids/csv-export) from every Grid whose data you want to keep. A CSV file contains the entries of one Grid. Views, forms, flows, and pages are not part of it.

::: tip Keep the structure
If you want to reuse the structure, [duplicate](/en/spaces/space-anlegen#duplicating-a-space) the Space first. Without **Include rows** you get an empty copy as a starting point for the next project.
:::

### 2 · Check external links

Open the **Links** tab in the [Space settings](/en/spaces/einstellungen). It shows which access points are open to the outside.

The links of a Space end with it:

| Link type | Consequence |
|---|---|
| Form links | Distributed forms can no longer be opened |
| View links | Shared views no longer show data |
| Portals | Embedded pages on your website stay blank |

::: warning Printed QR codes and embedded portals
A QR code on a notice or a portal embedded in your website stays in circulation. Before you delete, check where such links are used and replace them in good time.
:::

→ [External links at a glance](/en/zusammenarbeit/externe-links)

### 3 · Inform people

The **Sharing** tab of the Space settings shows who has access. Let these people know beforehand. After the deletion they see the notice ["This shared space is no longer available"](#what-invited-people-see) when they open the Space.

## Deleting

There are two ways.

**Through the menu of the Space:**

1. Open the menu (…) of the Space, in the Space overview or inside the Space.
2. Choose **Delete**.
3. Confirm the dialog *Delete space "{name}"?* with **Delete space**.

**Through the settings:**

1. Open the [Space settings](/en/spaces/einstellungen), **General** tab.
2. Go to the **Danger zone** section.
3. Click **Delete space** and confirm the dialog.

Afterwards you are taken back to the Space overview.

## Who can delete

Only the **owner** can delete a Space. For all other [roles](/en/zusammenarbeit/rollen), the **Delete** menu item and the **Danger zone** don't appear.

If a Space is shared with you, you can [leave the share](#leaving-a-share) instead.

## Alternatives to deleting

::: tip Keeping is often the better choice
| Instead of deleting … | What to do |
|---|---|
| The Space isn't needed right now | Rename it, for example with the addition "Archive", and use **Move later** in the overview to put it at the end |
| Nobody should write to it anymore | Set all roles to **Reader** under **Sharing** |
| Only the links should go | Remove individual links in the **Links** tab, keep the Space |

That way the data stays available in case something is needed after all. About seats, the app says: *Seats for people with editing rights. Reading is free.*
:::

## Leaving a share

You can remove a Space that was shared with you from your own list without changing anything for others.

1. In the Space overview, open the menu (…) of the shared Space.
2. Choose **Leave share**.
3. Confirm the dialog *Leave "{name}"?* with **Leave share**.

The dialog explains the consequences:

> *The space disappears from your list. The owner's space and its data are not deleted, and you can only open it again if you are invited again.*

## What invited people see

If someone opens a shared Space that the owner has deleted or to which access was removed, they see:

> **This shared space is no longer available**
>
> *The owner deleted the space, or your access to it was removed. The share stays in your list until you leave it.*

From there, **Leave share** tidies up their own list and **Back to spaces** leads to the overview.

## Next

* [CSV Export](/en/grids/csv-export)
* [External links at a glance](/en/zusammenarbeit/externe-links)
* [Seats](/en/zusammenarbeit/sitzplaetze)
