---
url: https://docs.apptivegrid.de/en/apptivescript/was-ist-apptivescript.md
description: >-
  ApptiveGrid's expression language. Where it appears, what it does and which
  other tools take over.
---

# What is ApptiveScript

With **ApptiveScript**, ApptiveGrid does the calculating for you: net price and quantity become a gross amount, an extra field appears only when needed, a Flow continues only for overdue entries. ApptiveScript is the expression language behind that. An expression is a single calculation,
combination, or condition: it takes values, does something with them, and produces a result.

You've very likely already used ApptiveScript without noticing.

## From filter to expression {#every-filter-is-already-an-expression}

A filter condition such as *Status is Open* can also be written as an expression:

```
fieldValue('<Status>').isEqualTo('Open')
```

For each condition from the filter dialog there is a function of the language:

| Condition in the interface | Function |
|---|---|
| is · is not | `isEqualTo` · `isNotEqualTo` |
| contains | `contains` |
| greater than · less than | `greaterThan` · `smallerThan` |
| is empty · is not empty | `isEmpty` · `isNotEmpty` |
| has any of · has none of · has all of | `includesAnyOf` · `includesNoneOf` · `includesAllOf` |
| before · after | `before` · `after` |
| AND · OR | `logicalAnd` · `logicalOr` |

The same goes for relative date values: *today* is `today()`, *yesterday* is
`today().subtractDays(1)`.

::: tip The interface writes along with you
If you want to write an expression by hand, the fastest way is to click it together first and then look at what comes out. In a Flow, **Edit as script** shows the conditions of a connection as an expression; on a page, **Edit as expression** shows the visibility rules. Selection and expression are two views of the same thing.
:::

## Where you can write your own expressions

| Place | What for | Result must be |
|---|---|---|
| **Formula** field in a Grid | Calculate with values within an entry | the chosen **Result type** |
| **Visibility** of a block, tab or step on a page, via **Edit as expression** | Show content depending on inputs | a boolean |
| **Connection between two Flow steps**, via **Edit as script** | Continue a branch only under conditions | a boolean |
| **Text fields in Flow steps** | Insert values into subject, text or address | text |
| **Filter in a Flow step**, via **Variable or expression** | Compare with a calculated value | the field's type |

The syntax is the same everywhere. The only difference is **what an expression may start with**.
That depends on which values are available at that place.
→ [Referencing values](/en/apptivescript/werte-referenzieren)

## What ApptiveScript is and what other tools take over

::: tip One line, one value
An expression is one line that yields one value. Variables of your own, loops and intermediate steps are not part of the language. If you need several steps, a
[Flow](/en/flows/was-ist-ein-flow) is the right tool.
:::

::: tip The JavaScript step is something else
In the Flow step **JavaScript**, a script runs with multiple lines, variables and a return value. ApptiveScript is the small language for single expressions in fields.
→ [Actions](/en/flows/aktionen)
:::

::: warning Visibility is not access protection
A visibility rule decides what is **displayed**. To make content accessible to certain people only, use
[access restrictions](/en/zusammenarbeit/zugriff-beschraenken).
:::

## When something isn't right

If the editor cannot read an expression, it shows the message directly below the field. → [Syntax](/en/apptivescript/schreibweise#editor-error-messages)

An expression that is readable but has no result with the given values simply returns nothing. What happens then depends on the place:

| Place | Behavior for an expression without a result |
|---|---|
| **Filter** | The entry counts as *not matching* and does not appear |
| **Visibility** | With an *empty result* the block is hidden. If the expression cannot be evaluated, the block stays visible |
| **Text field in a Flow** | Nothing is inserted, the text stays empty at that spot |
| **Formula** | The field stays empty |

This gives the most important rule for troubleshooting: **a field that stays unexpectedly empty, or a block
that never appears, usually points to a name in the expression that doesn't exist as written**, not to missing permissions.

A name that doesn't exist leads to an empty result. `formValues.get('alter')`
returns nothing if the input key is actually `age`. So: don't type ids and keys, pick them via **Insert a variable**. → [Referencing values](/en/apptivescript/werte-referenzieren)

## Next

* [Syntax](/en/apptivescript/schreibweise): dot, parentheses, quotation marks
* [Referencing values](/en/apptivescript/werte-referenzieren): what an expression starts with
* [Building conditions](/en/apptivescript/bedingungen): comparisons, AND/OR, branches
* [The expression editor](/en/apptivescript/editor): inserting values, suggestions, sample result
* [Function reference](/en/referenz/apptivescript-funktionen): all functions per type
* [Computed fields](/en/grids/berechnete-felder) · [Conditional visibility](/en/seiten/sichtbarkeit) · [Passing data between steps](/en/flows/daten-zwischen-schritten)
