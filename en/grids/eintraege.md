---
url: https://docs.apptivegrid.de/en/grids/eintraege.md
description: Capture, change, share, and print entries in a Grid.
---

# Creating and editing entries

An **entry** is a row in a Grid: a customer, an order, a device. You capture entries directly in the table or in a clear detail view that lists all fields one below the other.

## Creating

Several paths lead to a new entry:

| Path | When it makes sense |
|---|---|
| **New** in the view's toolbar | When several fields need to be filled in. The **Create entry** dialog lists the fields one below the other; the entry is only created with **Create entry**. |
| **Add row** at the bottom of the table | For quick additions. An empty row appears right away and you fill it in directly. |
| Via a [form](/en/formulare/formular-erstellen) | When other people supply data |
| Via a [flow](/en/flows/aktionen) | When entries are created automatically |
| Via the [CSV import](/en/grids/csv-import) | When the data already exists in a file |

::: tip Faster with the keyboard
In the **Create entry** dialog: *Ctrl/⌘+Enter creates the entry*.
:::

An entry you create in the table stays visible there, even if it doesn't match the view's filter. That way you can fill it in without hurry. The table marks it with *Not in the current filter*.

::: warning New entries trigger flows
If a flow with the *New row* trigger is attached to this Grid, it starts for **every** new entry, regardless of how it was created.

This also applies to [CSV import](/en/grids/csv-import): every imported row is a new entry.
:::

## Editing

### In the table

Double-clicking a cell makes it editable. The keyboard works just as well. The table names the keys at its bottom edge:

> *Enter or F2 edits, Escape cancels, Tab and Enter save*

In text and number fields you can also simply start typing. Changes are saved immediately, so the table needs no separate save button.

For longer texts, **Shift+Enter** opens a larger input field. There, Enter adds a line and Ctrl+Enter or ⌘+Enter saves.

::: tip Bringing back earlier values
If you have overwritten a cell, the [version history](/en/grids/versionsverlauf) shows the earlier value and restores it on request.
:::

### In the detail view

The detail view shows one entry with its fields one below the other. You open it via **Open**, which appears when you hover over a row, or via the row menu (…) with **Edit row**.

The title is the name of the entry. Here you apply changes with **Save**; **Cancel** closes without saving. Calculated fields such as formulas are shown with their current value.

| Function | How it works |
|---|---|
| Step through entries | **Previous entry** and **Next entry** at the bottom left, or Alt+PageUp and Alt+PageDown. The display *{position} of {total}* shows where you are. |
| More room | **Enter fullscreen** |
| Keep the table in view | **Show as side panel** places the entry at the right edge while the view behind it stays usable. **Show as dialog** switches back. The side panel is available in sufficiently wide windows. |
| See the history | **History**, see [version history](/en/grids/versionsverlauf) |
| Share, print, copy link, delete | Menu **More actions for this entry** |

If you move to another entry while changes are not yet saved, ApptiveGrid asks first (*Unsaved changes*). You can choose **Keep editing**, **Discard changes**, or **Save and continue**.

::: tip The detail view shows the fields of the view
Fields that are hidden in the view do not appear in the detail view either. They still exist. To edit such a field, show it again via **Fields** or switch to a view that shows it. → [Managing columns](/en/ansichten/spalten-verwalten)
:::

![An entry in the detail view with all of its fields](/screenshots/en/grids/eintraege/eintrag-oeffnen.webp)

### Acting directly from a field

In the detail view, some fields offer matching actions next to their name:

| Field type | Action |
|---|---|
| E-mail | Write an e-mail |
| Phone number | Call |
| Web link | Open link, show QR code |
| Address, Geolocation | Show on map |
| all of the above | Copy the value |

This lets you call a contact straight from the entry, for example, or open the delivery address in your device's map application.

## Customising the entry layout

At first, an entry shows its fields in the order of the Grid. With a layout of your own, you arrange them the way your team works: in an "Orders" Grid, for example, customer and contact person at the top in two columns, below them a heading "Appointment" with date and status, and at the end a short text with notes on data entry. Whoever opens an entry finds what they need right away. The application describes it like this:

> *Arrange how an entry looks: sections, text, columns and the fields. Changes are saved as you make them.*

The layout applies to the entries of the Grid in the detail view and when adding them in the **Create entry** dialog. Fields that a view hides stay hidden there, even with your own layout.

::: tip Who customises the layout
The Owner and Admins of the Space see the menu item **Customise entry layout…**. Readers and Writers work with the layout but don't change it. → [Roles](/en/zusammenarbeit/rollen)
:::

### Opening the layout

1. Open an entry in the detail view and choose **Customise entry layout…** in the menu **More actions for this entry**. You find the same item in the Grid's menu (…) in the sidebar.
2. The first time, ApptiveGrid asks (*Customise the entry layout?*) and explains: *The layout no longer follows the fields. A field you add later shows in an entry once you add it to the layout, with “Add field” below the entry.* Confirm with **Customise**.
3. **Entry layout** opens at the right edge. **Done** closes it again. By then everything is already saved.

### Designing the layout

You design the layout with the same editor as a [page](/en/seiten/seite-erstellen):

| Goal | How it works |
|---|---|
| Arrange fields | Drag fields to where you want them, also side by side in [columns](/en/seiten/layout-bloecke) |
| Structure and explain | Insert headings, text and columns with the "+" next to a block → [Block overview](/en/seiten/bloecke) |
| Bring a field back | In the block picker, the fields missing from the layout are at the top in the group **Fields** |
| Change a label | Type directly into the label above the field |
| Make a field required | **Required** in the block's menu, as with [input blocks](/en/seiten/eingabebloecke#shared-settings) |
| Check the result | **Preview**, either **Desktop** or **Mobile** |
| More room | **Fullscreen** |

You don't enter values here. The layout only describes how every entry looks.

::: tip Required fields in the layout
If you mark a field as **Required** in the layout, the detail view only saves an entry once this field is filled in. Otherwise *This field is required.* appears. That way, no order is missing its appointment any more.
:::

### Adding new fields to the layout

A customised layout no longer follows the fields automatically. You add a field that you create later yourself. For this, **Add field** below the entry opens a menu:

| Item | Effect |
|---|---|
| **Not in the layout** | lists the fields missing from the layout. One click places the field at the end of the layout. If none is missing, it says *Every field is in the layout.* |
| **New field…** | creates a new field and adds it to the layout right away |
| **Customise entry layout…** | opens the layout so you can drag the field to the right place |

### Resetting to standard

In the **Layout menu** (…) at the top of the layout, choose **Reset to standard**. ApptiveGrid asks (*Reset the entry layout?*): *Your layout is deleted. Entries show every field in the order of the grid again.* Confirm with **Reset**.

## Scheduling a change

Some changes should only take effect later: a new price from the first of the month, a status change at project start, a new owner from next week. Instead of remembering the date, you enter the values today and let ApptiveGrid save them at the time you want.

1. Open the entry in the detail view and change the fields you want.

2. Open the menu next to **Save** (**More options**) and choose **Schedule change…**.

3. Set the time under **When?**. You can pick a preset or a time of your own:

   | Preset | Meaning |
   |---|---|
   | **Tomorrow** | the following day |
   | **Next Monday** | the start of the coming week |
   | **1st of next month** | the turn of the month |
   | **Custom time** | Choose date and time freely. The time must be in the future. |

4. Under **These fields will be changed**, check what is being scheduled and confirm with **Schedule**.

The dialog sums it up like this:

> *The changes are saved at the time you choose. Until then the entry stays as it is.*

### Viewing and taking back scheduled changes

An entry with scheduled changes shows a notice above its fields in the detail view, for example *2 scheduled changes*. Expanded, it names the time of each change, who scheduled it, and which fields get which value.

**Take back** cancels a scheduled change. ApptiveGrid asks first (*Take back this change?*) and explains: *The scheduled change will not be saved. The entry stays as it is.*

For an overview of all scheduled changes of a Grid, open the view's menu (…) and choose **Scheduled changes**. For the whole Space there is the **Scheduled changes** tab in the [Space settings](/en/spaces/einstellungen#scheduled-changes).

::: warning Depends on your plan
The application tells you: *Scheduled changes are part of the Pro plan. Upgrade to Pro to save changes at a later time.*
:::

## Emoticon shortcuts

In text fields and in fields of type **Rich text**, some character sequences are automatically replaced with a symbol as you type:

| Input | Becomes |
|---|---|
| `(/)` | ✅ |
| `(x)` or `(×)` | ❌ |
| `(!)` | ❗ |
| `(?)` | ❓ |
| `(Y)` or `(y)` | 👍 |
| `(N)` or `(n)` | 👎 |

The replacement only applies when the shortcut is **at the beginning or after a space** and is followed by a space, a line break, or the end of the input. Text such as `Version(x)` therefore stays unchanged.

::: tip Useful for status columns
For short notes such as done, open, or follow-up, the symbols can be grasped at a glance and don't need a separate select column.

For states you want to evaluate, a field of type **Single select** or **Checkmark** is the better choice: you can filter and group by it.
:::

## Locked and read-only fields

Some fields can't be edited:

| Reason | How to recognize it |
|---|---|
| **Calculated type**: Use linked value, Calculate sum, Formula | The value is calculated by ApptiveGrid and only displayed |
| **Automatic field**: Created at, Created by | The value is set on creation and only displayed |
| **Locked in this view** | Notice *Column is locked in this view* |
| **Role without write access** | As a Reader you see the values without changing them. → [Roles](/en/zusammenarbeit/rollen) |

## When an entry disappears

A view only shows the entries that match its filter. If you change an entry so that it no longer meets the condition, it is no longer part of that view.

::: tip The entry isn't gone
It just no longer meets the filter condition. It's still there in an unfiltered view. This typically happens when you set the status to `Done` in an "Open tasks" view.
:::

## Sharing an entry

Via **Share entry** in the row menu or in the detail view, you create an edit link that lets a person edit **exactly this** entry. The application describes it like this:

> *An edit link opens a form with the values of this entry. Whoever submits it changes the entry.*

1. Under **New edit link**, choose the form and give the link a name.
2. Click **Create edit link**.
3. Pass on the address: **Copy address**, **Open**, or as a **QR code**.

This requires a form on this Grid. If it's missing, the dialog says so: *This grid has no form yet. Create a form first, then share entries through it.* How many links you can create depends on your plan.

::: tip Collect feedback without granting access
This lets external people add to or correct a single record without [inviting them to the Space](/en/zusammenarbeit/personen-einladen) and without them seeing other entries.
:::

→ [Editing entries via form](/en/formulare/eintraege-bearbeiten)

For colleagues with access to the Space, **Copy link** is enough: the link opens the entry directly in ApptiveGrid.

## Printing an entry

**Print entry** in the row menu or in the detail view opens the entry in a print view in a new tab. It lists the fields of the view one below the other, with images and signatures as pictures. The browser's print dialog opens by itself.

## Limits

::: warning The number of entries per Grid depends on your plan
When the limit is reached, **Add row** is locked and ApptiveGrid tells you: *Entry limit per grid reached. Upgrade to add more.*
:::

## Next

* [Search](/en/grids/suche): find entries again
* [Deleting entries](/en/grids/eintraege-loeschen)
* [Version history](/en/grids/versionsverlauf)
* [Creating and changing fields](/en/grids/felder)
