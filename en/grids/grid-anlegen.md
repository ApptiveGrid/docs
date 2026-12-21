---
url: https://docs.apptivegrid.de/en/grids/grid-anlegen.md
description: Create a Grid, add entries, and configure fields with the right column type.
---

# Your first Grid

A **Grid** is a table of structured data. It's the starting point for everything else: Forms write into a Grid, Views display a Grid, Flows react to changes in a Grid.

## Create a Grid

1. Open the Space where the Grid should live.
2. On the Space overview, choose **Add grid**. Alternatively, click **+** next to **Grids** in the sidebar and choose **New grid**.
3. In the **New grid** dialog, enter a **Name** and confirm with **Create grid**.

ApptiveGrid creates a first View of the type **Spreadsheet** right away and opens it. So you always work in a View of the Grid, see [What is a View](/en/ansichten/was-ist-eine-ansicht).

::: tip Start with existing data
If your data already exists as a table, choose **From CSV file** in the same place. The **New grid from a CSV file** dialog describes what happens:

> *Creates a new grid with a column for every column of the file and a row for every line.*

The Grid is named after the file, and the columns arrive as text fields. Afterwards you set the right column type for each field, see [Changing the type](/en/grids/felder#changing-the-type).
:::

::: tip Change names later
You can rename a Grid at any time: in the sidebar, open the **…** menu in the Grid's row and choose **Rename**. The same menu offers **Icon**, **Key**, **Edit field keys…**, **Copy link** and **Delete**.
:::

![The New grid dialog with a name entered](/screenshots/en/grids/grid-anlegen/grid-anlegen.webp)

## Create entries

An **entry** is a row. There are four ways to create one:

| Way | When it makes sense |
|---|---|
| Directly in the table with **Add row** | While building and for quick additions |
| With **New** and the **Create entry** dialog | When many fields need filling in |
| Via a [Form](/en/formulare/formular-erstellen) | When other people are supplying the data |
| Via a [Flow](/en/flows/aktionen) | When entries should be created automatically |

More under [Creating and editing entries](/en/grids/eintraege).

::: warning Entry limit per Grid
The number of entries per Grid depends on your plan. Once it is reached, ApptiveGrid shows a notice:

> *Your plan allows {limit} entries per grid and this grid has reached that. Upgrade to add more.*
> :::

## Create fields

A **field** is a column. Every field has a **column type** that determines:

* which values are allowed,
* how the value is displayed,
* which filter conditions are available,
* whether and how it can be asked for in Forms.

To create a field:

1. Click **+** (**Add field**) at the right-hand end of the column headers.
2. Enter a **Name**.
3. Choose the **Type**.
4. Configure the type if it has settings (such as options or a currency).
5. Confirm with **Add field**.

All the details are under [Creating and changing fields](/en/grids/felder).

### Choosing the right column type

The type is the most important decision when creating a field. A rough guide:

| You want to record … | Column type |
|---|---|
| Short text, names, subject lines | **Text** |
| Longer, formatted text | **Rich text** |
| Whole number (quantity, count) | **Number** |
| Number with decimal places | **Decimal** |
| Amount of money | **Currency** |
| Date without time | **Date** |
| Date with time | **Date and time** |
| Yes/No | **Checkmark** |
| One option from a fixed list | **Single select** |
| Several options from a list | **Multiple select** |
| Reference to an entry in another Grid | **Link record** |
| References to several entries | **Link multiple records** |
| A person from your team | **User** |
| One or several groups of your organization | **Group**, **Groups** |
| Files and images | **Files** |
| Postal address | **Address** |
| Geographic coordinates | **Geolocation** |
| Email address | **E-mail** |
| Phone number | **Phone number** |
| Web address | **Web link** |
| Signature | **Signature** |

The full list with all settings is in the [Column type reference](/en/referenz/spaltentypen).

### Automatically filled fields

ApptiveGrid fills in two types itself. They record when and by whom an entry was created:

* **Created at**: the time of creation
* **Created by**: who created the entry

The **User** field also refers to a person, but you fill it in yourself: you choose the person in the entry.

::: tip "Created by" doesn't only show people
If an entry was created via a Form, it says *Form link* there. If it came in via the API, it says *API credentials*. That helps when you're wondering where a record came from.
:::

### Calculated fields

Three types calculate their value from other data. The dialog says so: *Values of this type are computed by ApptiveGrid.*

* **Use linked value**: fetches a value from a linked entry
* **Calculate sum**: sums values across several linked entries
* **Formula**: calculates a value from an expression

**Use linked value** and **Calculate sum** build on a link, so create that first. Details under [Calculated Fields](/en/grids/berechnete-felder).

## Change a field

In the column header menu, **Edit field** opens the dialog for name, type and description.

::: tip Type changes ask first
When you change a field's type, ApptiveGrid converts the existing values where possible. If values don't fit the new type, ApptiveGrid asks before the change what should happen to them. For big changes, a [CSV export](/en/grids/csv-export) additionally keeps the old state. More under [Changing the type](/en/grids/felder#changing-the-type).
:::

These are the two messages you are most likely to see here:

**"Change not possible: a filter uses this field."**
A filter in a View refers to this field. Remove the filter, then change the field.

**"A field with this name already exists."**
Field names are unique within a Grid. Choose another name.

## Delete a field

**Delete field** in the column header menu asks before anything happens:

> *The field and all its values are removed from the grid. This cannot be undone.*

Check beforehand whether any Forms, Views, filters or Flows use this field. If the values should be kept, choose **Hide in this view** instead.

## Next

* [Link Grids](/en/grids/verknuepfungen): spread data across multiple Grids
* [What is a View](/en/ansichten/was-ist-eine-ansicht): display data in different ways
* [Create a Form](/en/formulare/formular-erstellen): let others submit data
* [Column type reference](/en/referenz/spaltentypen): all types in detail
