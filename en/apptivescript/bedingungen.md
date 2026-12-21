---
url: https://docs.apptivegrid.de/en/apptivescript/bedingungen.md
description: Comparisons, AND/OR and branches. Expressions that return a boolean.
---

# Building conditions

With a condition, ApptiveGrid decides for you: an extra field appears only for "Other", a Flow sends a reminder only for overdue entries. A **condition** is an expression that ultimately evaluates to
true or false. Three places expect one: a block's [visibility](/en/seiten/sichtbarkeit), the connection between
two Flow steps, and the filter.

In all three places you click the condition together. This page shows what comes out of that and how to go beyond it.

## Comparing

| Condition | Example |
|---|---|
| equal · not equal | `fieldValue('status').isEqualTo('Open')` |
| greater · less | `fieldValue('quantity').greaterThan(10)` |
| greater/less than or equal | `fieldValue('quantity').greaterThanOrEqual(10)` |
| contains | `fieldValue('title').contains('Invoice')` |
| begins with · ends with | `fieldValue('number').beginsWith('INV-')` |
| empty · not empty | `fieldValue('orderNumber').isNotEmpty()` |
| true · false | `formValues.get('terms').isTrue()` |
| before · after (date) | `fieldValue('deadline').before(today())` |
| list contains | `fieldValue('tags').includesAnyOf('urgent')` |

Which condition is allowed depends on the type of the value on the left — the full list by type is
in the [function reference](/en/referenz/apptivescript-funktionen).

## Combining multiple conditions

*And* and *or* are functions layered on top of a condition:

```
formValues.get('age').greaterThan(17).logicalAnd(formValues.get('terms').isTrue())
```

For more than two conditions, you keep chaining:

```
a.logicalAnd(b).logicalAnd(c)
```

| Meaning | Syntax |
|---|---|
| and | `.logicalAnd(…)` |
| or | `.logicalOr(…)` |
| not | `.isFalse()` |

::: tip Mixing AND and OR
To mix, put the inner combination in as an argument: `a.logicalAnd(b.logicalOr(c))` means *a and (b or c)*. In a Flow connection you build that without an expression via **Add group**. For visibility rules, one combination applies to all rules of a block; there you write a mix via **Edit as expression**.
:::

## Branching with `if`

`if` is the language's only branch. It sits **after** the condition and returns one of two values:

```
fieldValue('quantity').smallerThan(5).if('reorder', 'ok')
```

That makes `if` well suited to formula fields, for example for a traffic-light status as text. For
visibility and Flow transitions you don't need it: the condition alone is enough there.

## Conditional visibility of blocks

In the **Visibility** dialog (the block's menu, **Show when…**) you choose **Field**, **Condition** and **Value** for each rule. This produces an expression over the page's input keys:

| Condition | Expression |
|---|---|
| is empty · is not empty | `formValues.get('key').isEmpty()` · `.isNotEmpty()` |
| is true · is false | `.isTrue()` · `.isFalse()` |
| is · is not | `.isEqualTo('value')` · `.isNotEqualTo('value')` |
| contains | `.contains('value')` |
| is greater than · is less than | `.greaterThan(5)` · `.smallerThan(5)` |

Which conditions are offered depends on the kind of input. You combine several rules with **all of these rules apply** or **any of these rules applies**.

**Edit as expression** switches to the expression, where you keep writing, for example a mix of AND and OR. **Back to rules** returns to the selection as long as the expression can be shown as rules. If it goes beyond that, the dialog says: *This expression is more than the rules can show; it stays as written.*

::: tip Try it out in the editor
For the rules, the dialog shows what they currently do: *With the current inputs this block is shown.* or *… hidden.* Enter test values in the editor and open the rule again. That way you check both cases without publishing the page.
:::

::: tip Depends on your plan
The interface says: *Visibility rules are available on the Pro plan and higher.*
:::

→ [Conditional visibility](/en/seiten/sichtbarkeit)

## Flow transitions

Clicking the connection between two steps opens its settings. Without a condition it says: *Always continues to the next step.* With **Add condition** you define under **Only continue if …** when the Flow takes this path.

Each condition is a row:

| Setting | Content |
|---|---|
| **Value to check** | A value from an earlier step. You pick it via **Insert a variable** |
| **Operator** | The comparison, for example **Equals**, **Contains**, **Is greater than**, **Is before**, **Is empty** or **Has entries** |
| **Value** | The comparison value. Under **Kind of value** you choose **Fixed value** or **Variable or expression** |

This is how you build several conditions:

1. **Add another condition** adds a row.
2. Under **Join the conditions** you choose **All conditions must match** or **Any condition may match**.
3. **Add group** combines rows into a group with its own combination. That is how you mix AND and OR, for example *Status is Open* and (*Amount is greater than 1000* or *Priority is High*).
4. **Save** applies the condition.

::: tip First the value, then the operator
The list of operators depends on the **value to check**. Choose it first, then the fitting comparisons remain, for a date for example **Is after** and **Is before**.
:::

For a **fixed value** you set **no** quotation marks: the editor adds them itself for text and dates. A row in which something is still missing is marked: *Unfinished – this row is left out of the condition.*

### Feedback with test data

Once the Flow has run, the editor checks the condition with the data of the latest run:

| Display | Meaning |
|---|---|
| *Passes with test data* | With the data of the latest run, the Flow would take this path |
| *Does not pass with test data* | With this data it would not |
| *Uses contains or is empty: checked only when the flow runs.* | The Flow evaluates these comparisons when it runs. Check them in a test run |

→ [Testing Flows](/en/flows/testen)

### Edit as script

**Edit as script** shows the condition as an expression. There you write what goes beyond the rows, and there the normal syntax rules apply, including quotation marks. **Edit as conditions** returns to the rows.

If an expression cannot be shown as rows, it stays a script, and the editor says: *This script is no condition the editor can show; it is saved as it is.*

→ [Branch, For each item and Wait](/en/flows/router-und-parallel)

## Filter

In a **view**, you build filters through the interface: field, condition, value.
ApptiveGrid translates that into an expression itself. → [Filtering, sorting, grouping](/en/ansichten/filtern-sortieren-gruppieren)

In a **Flow step with a filter**, **Kind of value** additionally offers **Variable or expression**.
That lets you compare a field against a computed value, for example the result of a previous step. Via **Edit as script** you can write the whole filter as an expression here too; **Save filter** applies it.

::: tip A condition without a result filters the entry out
If a filter expression produces no result, or something other than a boolean, the entry
is treated as **not matching** and does not appear. If a list stays unexpectedly empty, it is worth looking at the expression first.
:::

## Common conditions

| Goal | Condition |
|---|---|
| Extra field only for "Other" | `formValues.get('category').isEqualTo('Other')` |
| Range from age 18 | `formValues.get('age').greaterThan(17)` |
| Continue only with consent | `formValues.get('terms').isTrue()` |
| Two conditions at once | `formValues.get('age').greaterThan(17).logicalAnd(formValues.get('terms').isTrue())` |
| Only when a field is filled in | `step('<step id>').output.get('email').isNotEmpty()` |
| Overdue entries | `fieldValue('<deadline>').before(today())` |
| Everything except one status | `fieldValue('<status>').isNotEqualTo('Done')` |

## Next

* [The expression editor](/en/apptivescript/editor): inserting values, suggestions, sample result
* [Referencing values](/en/apptivescript/werte-referenzieren): what an expression starts with
* [Function reference](/en/referenz/apptivescript-funktionen): all functions per type
* [Filter conditions](/en/referenz/filterbedingungen): the interface's conditions at a glance
