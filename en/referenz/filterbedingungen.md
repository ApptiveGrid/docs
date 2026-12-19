---
url: https://docs.apptivegrid.de/en/referenz/filterbedingungen.md
description: Which filter conditions are available for which column type.
---

# Filter Conditions — Reference

With the right condition a view shows exactly what matters right now: overdue tasks, the orders of one customer, your own entries. Which conditions a filter offers depends on the **column type** of the field. This reference maps the two to each other.

A condition consists of **Field**, **Operator** and **Value**, for example `Status` `is` `Open`. You add it in the filter of a view with **Add condition**.

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

***

## All conditions

| Operator | Meaning |
|---|---|
| **is** | The value matches exactly |
| **is not** | Anything except this value |
| **contains** | The text occurs in the value |
| **does not contain** | The text does not occur in the value |
| **less than** | Numeric comparison |
| **greater than** | Numeric comparison |
| **before** | Chronological comparison |
| **after** | Chronological comparison |
| **has any of** | At least one of the chosen values is present |
| **has none of** | None of the chosen values is present |
| **has all of** | All chosen values are present |
| **is empty** | No value present |
| **is not empty** | Some value present |

**is empty** and **is not empty** need no value. All other operators compare with the value you enter in the third selection.

## The same conditions as an expression

In [ApptiveScript](/en/apptivescript/was-ist-apptivescript) the conditions are called:

| Operator | Function |
|---|---|
| is · is not | `isEqualTo` · `isNotEqualTo` |
| contains | `contains` |
| does not contain | `contains`, negated with `isFalse` |
| less than · greater than | `smallerThan` · `greaterThan` |
| before · after | `before` · `after` |
| has any of · none of · all of | `includesAnyOf` · `includesNoneOf` · `includesAllOf` |
| is empty · is not empty | `isEmpty` · `isNotEmpty` |
| all · any condition | `logicalAnd` · `logicalOr` |

You don't need this to filter a view. The names help with the filter of the Flow step **List rows of a grid**, when reading a [Formula](/en/grids/berechnete-felder#formula) and when writing a [condition](/en/apptivescript/bedingungen) for a block's visibility or a branch in a Flow.

***

## Mapping by column type

### Text and text-like types

**Text**, **Rich text**, **E-mail**, **Phone number**, **Web link**

| Operators | |
|---|---|
| contains | does not contain |
| is | is not |
| is empty | is not empty |

### Numbers

**Number**, **Decimal**, **Currency**

| Operators | |
|---|---|
| is | is not |
| less than | greater than |
| is empty | is not empty |

### Date

**Date**, **Date and time**, **Created at**

| Operators | |
|---|---|
| is | is not |
| before | after |
| is empty | is not empty |

For fields of type *Date* you choose under **Kind of value** what the field is compared with. For *Date and time* and *Created at* you enter a fixed point in time.

| Kind of value | Meaning |
|---|---|
| **Exact date** | A fixed day |
| **Today** | The day the view is opened |
| **Tomorrow** / **Yesterday** | The day after or before |
| **Days ago** | A **Number of days** before today |
| **Days from today** | A **Number of days** after today |

::: tip Relative filters stay current
A filter `Due on` *before* *Today* shows the overdue entries every day, without anyone having to update it. A fixed date would already be wrong tomorrow.

This way you set up a view once and can rely on it afterwards.
:::

### Checkmark

| Operators | |
|---|---|
| is | is not |
| is empty | is not empty |

### Single select

| Operators | |
|---|---|
| is | is not |
| is empty | is not empty |

### Multiple select

| Operators | |
|---|---|
| has any of | has none of |
| has all of | |
| is empty | is not empty |

::: tip The difference matters

* **has any of**: at least one of the chosen options is set
* **has all of**: all chosen options are set
* **has none of**: none of them is set

For tags, *has any of* is usually what you mean. *has all of* is narrower and returns fewer matches accordingly.
:::

### Links

**Link record**

| Operators | |
|---|---|
| is | is not |
| is empty | is not empty |

For *is* and *is not* you pick an entry of the linked Grid with **Choose entry**.

**Link multiple records**

| Operators | |
|---|---|
| has any of | has none of |
| has all of | |
| is empty | is not empty |

You pick the entries of the linked Grid with **Choose entries**.

::: tip Find data gaps
`Customer` *is empty* shows all entries without an assignment. That is the fastest way to incomplete records, especially after a [CSV import](/en/grids/csv-import), after which you set the links.
:::

### Person-related types

**User**, **Created by**

| Operators | |
|---|---|
| is | is not |
| is empty | is not empty |

Besides fixed people, **Logged-in user** is available as a value, that is, the person who is opening the view.

::: tip One view for everyone
`Responsible` *is* *Logged-in user* creates a view that shows each person their own entries. You don't need a separate view per team member.
:::

For **Created by**, the values also include *Form link* and *API credentials*, for entries that came in via a form or the API.

### Groups of the organisation

| Column type | Operators |
|---|---|
| **Group** | *is*, *is not*, *is empty*, *is not empty* |
| **Groups** | *has any of*, *has none of*, *has all of*, *is empty*, *is not empty* |

For the **Groups** type you compare either with **Fixed groups** or with the **Logged-in user’s groups**. With the second option a saved view shows each person the entries of their own teams. → [Groups](/en/zusammenarbeit/gruppen#filtering-views-by-group)

Groups are available to choose when you sign in via your [organisation's own address](/en/zusammenarbeit/organisation#your-organisation-s-own-address).

### Other types

**Files**, **Signature**, **Address**, **Geolocation**, **Internal link**, **Button**

| Operators | |
|---|---|
| is empty | is not empty |

### Calculated types

**Use linked value**, **Calculate sum**, **Formula**

You filter these types like the type of their value:

| Column type | Filtered like |
|---|---|
| **Use linked value** | the pulled field. If the value comes through *Link multiple records*, *is empty* and *is not empty* are available. |
| **Calculate sum** | the added-up number field |
| **Formula** | the **Result type**. A formula with a number as result behaves like a number. |

::: tip Start Flows at the source
Calculated fields can be filtered. As the condition of the *Row updated* Flow trigger, however, you choose the field the value comes from. → [Trigger](/en/flows/trigger#entry-was-changed)
:::

***

## Filter groups

You combine multiple conditions with the selection at the top of the filter:

* *All conditions must match*
* *Any condition may match*

With **Add group** you form sub-groups with their own combination, for example for "A and (B or C)".

::: tip Up to three levels
*Groups can be nested three levels deep.* If you need more, add a field of type **Formula** that calculates the condition, and filter on it.
:::

A condition without a value stays in place but is skipped. The hint reads:

> *Conditions without a value have no effect and are not saved.*

***

## Next

* [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)
* [Column Types](/en/referenz/spaltentypen)
* [What is a View](/en/ansichten/was-ist-eine-ansicht)
