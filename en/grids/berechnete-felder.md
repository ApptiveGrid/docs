---
url: https://docs.apptivegrid.de/en/grids/berechnete-felder.md
description: Use linked value, calculate sum, and formula. Derived values in ApptiveGrid.
---

# Calculated Fields

Calculated fields keep information up to date without anyone maintaining it: the event date in every registration, the total of all line items of an invoice, the gross amount for a net price. Three column types calculate their value themselves:

| Type | From what |
|---|---|
| **Use linked value** | a linked entry |
| **Calculate sum** | several linked entries |
| **Formula** | an expression |

For all three, the field dialog shows the note *Values of this type are computed by ApptiveGrid.* The values therefore cannot be entered by hand and are not asked for in Forms.

::: tip Two build on a link
*Use linked value* and *Calculate sum* read from linked entries. So create the link first, see [Linking Grids](/en/grids/verknuepfungen). If it is missing, the dialog reminds you: *Add a link field to this grid first.*
:::

***

## Use linked value

Fetches a value from a linked entry into the current Grid.

**Example:** The Grid "Registrations" refers to "Events" via *Link record*. With *Use linked value* you fetch the event date straight into the registration.

**Settings:**

| Setting | Meaning |
|---|---|
| **Link field** | Which link field of the Grid is used |
| **Field of the linked grid** | Which field is fetched from the linked entry |

The value is read from the linked entry continuously. If the date changes in "Events", all registrations show the new date.

::: tip Use the value rather than copying it
Writing recurring values into both Grids means maintaining them twice. *Use linked value* shows the information everywhere, while it is maintained in only one place.
:::

::: tip Linked values can be filtered
A date fetched via *Link record* can be filtered like a normal date field. That lets you build a View "Registrations for upcoming events" without maintaining the date twice.
:::

***

## Calculate sum

Sums a number field across all linked entries.

**Example:** The Grid "Invoices" refers to "Line items" via *Link multiple records*. With *Calculate sum*, the total amount appears in the invoice automatically.

**Settings:**

| Setting | Meaning |
|---|---|
| **Link field (multiple records)** | A field of the type *Link multiple records* |
| **Field of the linked grid** | The field to sum, of the type *Number*, *Decimal* or *Currency* |

::: tip A sum needs the multi-link
The sum runs over a field of the type **Link multiple records**. For a single linked entry, **Use linked value** is the right type.

If the linked Grid has no number field, the dialog says so: *The linked grid has no number, decimal or currency field to add up.* Create such a field there first.
:::

Typical uses: invoice totals, project effort, order values.

***

## Formula

Calculates a value from an expression, for example the gross amount from a net price.

**Settings:**

| Setting | Meaning |
|---|---|
| **Expression** | The calculation, in ApptiveScript |
| **Result type** | What type the result has, such as *Text*, *Number*, *Decimal*, *Date*, *Checkmark* or *Currency* |

Below the input there is an example: *ApptiveScript, e.g.* `fieldValue('…') * 1.19`. The dialog supports you while writing:

* With **Insert a variable** next to the expression you pick a field of the Grid instead of typing its identifier. While you type, the editor also suggests fields and fitting functions.
* Fields appear in the expression with their name. The **Show field ids** switch shows the notation `fieldValue('<ID>')` instead.
* The **Result type** follows the expression: *Only the types that fit what the formula returns are offered.* With the result type *Currency* you also choose currency and decimal places.
* **Formula help** opens the documentation.

::: tip The result is a displayable value
A Formula column ends in a value a column can display, such as text, number, date or boolean. If an expression returns a composite result, append an accessor that picks out a single value:

| The expression ends in … | Append |
|---|---|
| `parseJSON()`, a collection of keys and values | `.get('<key>')` |
| `match()`, a list of all matches | `.at(1)` for the first match |

```
fieldValue('antwort').parseJSON().get('a')
fieldValue('kennung').match('[a-z]').at(1)
```

:::

How an expression is structured is covered under [Syntax](/en/apptivescript/schreibweise); how to address other fields, under [Referencing values](/en/apptivescript/werte-referenzieren). The full list of functions is in the [Function reference](/en/referenz/apptivescript-funktionen).

::: tip Develop step by step
Start with a single field and append one function after another. After each step, the result types on offer show what the expression returns.
:::

***

![A new formula field with the expression people times 45](/screenshots/en/grids/berechnete-felder/berechnetes-feld.webp)

## Calculated fields and Flows

A calculated value changes because its source changes: a line item is added, a date is moved. If a [Flow](/en/flows/trigger) should react to that, attach it to this source.

**Example:** Instead of "when the invoice total changes", build the Flow on "when a line item is added", that is with a trigger for new entries in the "Line items" Grid.

## Which type for which task

| You want to … | Type |
|---|---|
| Show information from a linked entry | **Use linked value** |
| Sum amounts across several linked entries | **Calculate sum** |
| Calculate with values within one entry | **Formula** |
| React to a change | [Flow](/en/flows/trigger), triggered at the source of the value |
| Build key figures across a whole View | [Grouping with aggregate](/en/ansichten/filtern-sortieren-gruppieren) |

::: tip Show or act
For derived values, a calculated field is usually the simplest solution: it is up to date without further effort and needs no Flow.

A Flow is worth it when something should **happen**, not when something should merely be **displayed**.
:::

## Next

* [Linking Grids](/en/grids/verknuepfungen)
* [Column type reference](/en/referenz/spaltentypen)
* [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
