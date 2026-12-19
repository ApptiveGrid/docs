---
url: https://docs.apptivegrid.de/en/grids/felder.md
description: Create fields in a Grid, rename them, change their type, and delete them.
---

# Creating and changing fields

Fields define what a Grid records: the name of a customer, the date of an event, the status of a task. A **field** is a column in a Grid. Unlike filters or sorting, it belongs to the **whole Grid**: name, type and values are the same in all Views, Forms and Flows.

## Create a field

1. Click **+** (**Add field**) at the right-hand end of the column headers. You find the same button in the View's **Fields** menu.
2. Enter a **Name**.
3. Choose the **Type**.
4. Configure the type if it has settings.
5. Confirm with **Add field**.

As long as you don't type a name of your own, ApptiveGrid suggests one: the label of the chosen type or, for a link, the name of the target Grid.

If the field should sit in a particular place, open the menu of a column header and choose **Insert field left** or **Insert field right**.

::: tip New field in other Views
The new field appears in the View where you create it. In the other Views of the Grid, show it via **Fields** when you need it, see [Manage columns](/en/ansichten/spalten-verwalten).
:::

→ [Column type reference](/en/referenz/spaltentypen)

## Types with settings

Some types ask for more details right below the type selection:

| Type | Setting |
|---|---|
| **Single select**, **Multiple select** | **Options**, plus **Allow values outside the options** |
| **Currency** | **Currency** and **Decimal places** |
| **Link record**, **Link multiple records** | **Link to**: the View from which entries are linked |
| **Internal link** | **Allowed targets**: *Grid*, *Form*, *Page*, *Form link* |
| **Button** | nothing to choose; the dialog explains what the cells hold |
| **Use linked value** | **Link field** and **Field of the linked grid** |
| **Calculate sum** | **Link field (multiple records)** and **Field of the linked grid** |
| **Formula** | **Expression** and **Result type** |

You pick the currency from a searchable list (*Search currency or code*).

With the **Button** type, every row gets a button that starts a form or a Flow for exactly this entry, for example "Approve" on an order. The dialog explains: *Each cell holds a form link or a flow trigger of this space. Click the button in a cell to run it with that row.* → [Starting a flow via a button from an entry](/en/grids/flow-button)

More about links under [Linking Grids](/en/grids/verknuepfungen), about the three calculating types under [Calculated Fields](/en/grids/berechnete-felder).

### Select options

Under **Options** you enter the choices, one per row. **Add option** adds another one. Use the arrows next to an option to move it up or down.

**Allow values outside the options** additionally permits a freely typed value. When entering data, the field *Other input* then appears.

With longer lists there is no need to scroll when filling in: the selection then offers a search field (*Search options*).

::: tip Set the order deliberately
The options appear everywhere in the order you set here. So arrange them along your process, such as "Open", "In progress", "Done", rather than alphabetically. In the [Kanban board](/en/ansichten/kanban), each option of a single-select field becomes a lane.
:::

## Edit a field

The column header menu offers:

| Action | Effect |
|---|---|
| **Edit field** | Opens the dialog with name, type and the advanced settings |
| **Insert field left**, **Insert field right** | Creates a new field next to this column |
| **Move left**, **Move right** | Moves the column in this View |
| **Hide in this view** | Hides the column, the values are kept |
| **Delete field** | Removes the field with all its values |

Everything optional sits in the dialog under **Advanced settings**: **Description**, **Initial value** and **Key**, and when editing also the field's **Technical ID**. The heading of the area shows how many of these are set.

![The Edit field dialog for a single select with its options](/screenshots/en/grids/felder/feld-bearbeiten.webp)

### Renaming

Change the **Name** in the dialog and save. Views, Forms and Flows keep working with the renamed field.

If the name is already taken in the Grid, the dialog says: *A field with this name already exists.* For names that are too long: *At most {max} characters.*

### Description

The **Description** explains what belongs in the field. The dialog says where it appears: *Shown as a tooltip on the column name.*

::: tip One sentence saves many follow-up questions
Especially for fields that several people maintain, a short explanation helps: "Please include the country code, e.g. +49…".
:::

### Initial value

With an **initial value**, every new row starts with a preset value in this field. Nobody has to pick the status "Open" for every new task or type the usual quantity into every order. New entries are complete right away, and filters such as "Status is Open" apply from the first moment.

You set the initial value in the field dialog under **Advanced settings**, both when you create a field and when you edit it. It only applies to new rows. The dialog says so each time:

| Situation | Hint in the dialog |
|---|---|
| New field | *For new rows. Existing rows stay empty.* |
| Existing field | *For new rows. Existing values stay as they are.* |

Every new row gets the initial value, whether it is created in a View, through a form or by a Flow. When you create an entry yourself, the initial value is already in the field, and you can change or clear it for this entry. With **Remove initial value**, new rows start empty again.

* Calculated types (**Use linked value**, **Calculate sum**, **Formula**) as well as **Created by** and **Created at** have no initial value, because ApptiveGrid sets their value itself.
* For **Files** and **Signature**, you set the initial value once the field exists: open it with **Edit field**.
* If you change a field's type, ApptiveGrid takes the initial value along. The dialog explains: *The initial value is converted to the new type. You can change it once the type is saved.*

### Field key

A **key** is an additional, readable identifier for a field, independent of its name. You enter it in the field dialog under **Advanced settings**, as **Key**. The hint there reads *For the API and form links.*

It's needed wherever something outside the Grid has to address a specific field without relying on its name: in the [API](/en/integrationen/api-zugangsdaten), when pre-filling Forms, and in [ApptiveTeams](/en/apptiveteams/team-space).

You can maintain all keys of a Grid in one step: in the sidebar, open the **…** menu in the Grid's row and choose **Edit field keys…**. The dialog explains:

> *Keys are short identifiers for the API and for pre-filling forms. Leave a key empty to remove it.*

**Generate missing keys** fills the empty rows with suggestions. Each key is unique within the Grid, otherwise the dialog says: *Another field uses this key.*

The **Technical ID** in the field dialog is the field's fixed identifier. You can copy it with one click, for example for a [formula](/en/grids/berechnete-felder#formula) that addresses fields by their ID.

::: tip Names are for people, keys are for systems
Because name and key are separate, you can rename a column at any time while a connected app or integration keeps working unchanged. So assign keys deliberately and keep them stable afterwards.
:::

### Changing the type

When you change the type, ApptiveGrid converts the existing values where possible. The note in the dialog reads:

> *Changing the type converts the values where possible. If values would be lost, you decide what happens to them.*

If values don't fit the new type, ApptiveGrid asks before making the change and tells you how many values are affected:

> *{n} values do not fit the new type. What should happen to them?*

You then choose how these values are handled, depending on the type for example **Leave out the entries that do not fit**, **Keep the number at the beginning of the text** or **Clear the values**, and confirm with **Change type**. When text becomes a number or the other way round, you also set the **Decimal separator**.

::: tip A backup for big changes
If you fundamentally restructure a populated column, take a [CSV export](/en/grids/csv-export) first. That keeps the old state at hand.
:::

Typical cases:

| Change | Result |
|---|---|
| Text → Number | ApptiveGrid asks about non-numeric values |
| Text → Single select | ApptiveGrid asks about values without a matching option |
| Number → Text | The numbers are written as text |
| Anything → Link | The values generally don't fit; ApptiveGrid asks |

If a filter uses the field, ApptiveGrid reports:

> *Change not possible: a filter uses this field.*

Remove the filter, then change the type. The filter can be in **any** View of the Grid, not just the one that's open.

## Delete a field

Choose **Delete field** in the column header menu. ApptiveGrid asks first (*Delete field "{field}"?*) and explains the consequence:

> *The field and all its values are removed from the grid. This cannot be undone.*

::: warning Check before deleting
Check whether the field is still needed:

* in **filters, sorting, grouping** of a View
* in **Forms**
* in **Flows**
* in **calculated fields** that take their value from this field
* in **Pages**

If something still accesses the field, ApptiveGrid may answer with *Cannot delete* and name where the field is referenced. Resolve that reference first.
:::

## Hide a field instead of deleting it

::: tip The safer alternative
If a field is no longer needed but the old values should be kept, choose **Hide in this view** in the column header menu instead of deleting it. The data stays available, and the table is still tidy.

→ [Manage columns](/en/ansichten/spalten-verwalten)
:::

## Next

* [Column type reference](/en/referenz/spaltentypen)
* [Link Grids](/en/grids/verknuepfungen)
* [Calculated Fields](/en/grids/berechnete-felder)
