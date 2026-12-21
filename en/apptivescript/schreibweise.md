---
url: https://docs.apptivegrid.de/en/apptivescript/schreibweise.md
description: Dot, parentheses, quotation marks. The rules for ApptiveScript expressions.
---

# Syntax

ApptiveScript has few rules. This page lists all of them.

## Value, dot, function

Every expression starts with a value. After that, functions follow, each separated by a dot:

```
fieldValue('price').multiplyBy(1.19)
```

The result of a function is a value again — which means functions can be **chained**. It's read
left to right:

```
fieldValue('lastName').concat(fieldValue('firstName'), ', ').isNotEmpty()
```

Which functions are allowed depends on the type of the value to the left of the dot. A text value
can use `contains()`, a number can use `round()`. → [Function reference](/en/referenz/apptivescript-funktionen)

Spaces and line breaks between the parts are allowed. For longer chains, this is the more readable
form:

```
fieldValue('quantity')
  .multiplyBy(fieldValue('unitPrice'))
  .round(2)
```

## Functions always have parentheses

Even when they don't need an argument:

| Correct | Wrong |
|---|---|
| `today()` | `today` |
| `fieldValue('title').isEmpty()` | `fieldValue('title').isEmpty` |

The exception is **properties**. They appear without parentheses because they don't calculate
anything — they just name part of a value. In the function reference, they're listed with a
leading dot:

```
loggedInUser().email
```

`true` and `false` are also properties and appear without parentheses.

## Text, numbers, booleans

| Kind | Syntax | Example |
|---|---|---|
| Text | **single** quotation marks | `'Other'` |
| Whole number | no separator | `42`, `-7` |
| Decimal number | with a **dot** as the decimal separator | `1.19` |
| Boolean | no parentheses, lowercase | `true`, `false` |

::: warning Three typos that break an expression

* **Double quotation marks** (`"Other"`) aren't valid text. The editor reports an error.
* **A comma as decimal separator** (`1,19`) isn't read correctly. Always use `1.19`.
* **Capitalization matters**: `True` is not `true`, `IsEmpty()` is not `isEmpty()`. A misspelled
  name is treated as unknown — and an unknown name isn't an error, it's simply blank.
  :::

::: warning Write text values without an apostrophe
A text value sits between single quotation marks and itself contains neither `'` nor `\`. The Flow editor points this out:

> *A text value cannot contain ' or \ here: ApptiveScript has no way to write them. Compare with a part of the text without them, or use an expression.*

For a name like *Miller's shop*, compare with a part of the text instead, for example via `contains('shop')`.
:::

## Doing math

For numbers, both notations are available — operators and functions:

```
(fieldValue('net') + fieldValue('shipping')) * 1.19
fieldValue('net').plus(fieldValue('shipping')).multiplyBy(1.19)
```

| Operator | Function |
|---|---|
| `+` | `plus()` |
| `-` | `minus()` |
| `*` | `multiplyBy()` |
| `/` | `divideBy()` |

Parentheses group terms: `(2 + 3) * 4` gives 20.

::: tip When in doubt, use the function notation
In the **Functions** tab, the **Insert a variable** picker inserts functions rather than operators. Chains of
functions can also be extended without thinking about operator precedence. Operators are mainly
convenient for short formulas.
:::

## Combining conditions

For *and*, *or* and *not* there are functions on a boolean value:

```
formValues.get('age').greaterThan(17).logicalAnd(formValues.get('terms').isTrue())
```

| Meaning | Syntax |
|---|---|
| and | `condition.logicalAnd(otherCondition)` |
| or | `condition.logicalOr(otherCondition)` |
| not | `condition.isFalse()` |
| if/else | `condition.if(then, otherwise)` |

::: tip Mixing AND and OR
Chains are read from left to right. To mix, put the inner combination in as an argument:

```
a.logicalAnd(b.logicalOr(c))
```

This means: *a and (b or c)*. In the condition of a Flow connection you build the same without an expression via **Add group**. → [Building conditions](/en/apptivescript/bedingungen#flow-transitions)
:::

## Missing values

An empty field doesn't produce an error, but an empty value. Two functions handle that:

```
fieldValue('nickname').ifUndefined('unknown')
fieldValue('orderNumber').isNotEmpty()
```

`ifUndefined()` is available on every type. It matters most anywhere further calculation happens —
multiplying by an empty field doesn't produce a result, it produces nothing.

## What doesn't exist

| | |
|---|---|
| **Comments** | `// …` and `/* … */` are invalid |
| **Variables and intermediate steps** | an expression is a single line |
| **Multiple results** | an expression returns exactly one value |
| **German function names** | names are in English, even in the German interface |

## Editor error messages

If the editor cannot read an expression, it shows the message in red directly below the field. The messages are in English:

| Message | Meaning |
|---|---|
| *ASString class has no function named …* | This function doesn't exist for this type. The fitting ones are in the [function reference](/en/referenz/apptivescript-funktionen) |
| *function needs 1 arguments* | Too few or too many arguments in the parentheses |
| *Unexpected token …* | The expression is incomplete, e.g. a missing parenthesis or a trailing dot |
| *No field with id …* | The field being referenced no longer exists |

The message disappears as soon as the expression is readable again. The editor's suggestions help while writing: after a dot it offers the functions that are possible at that point. → [The expression editor](/en/apptivescript/editor)

## Next

* [Referencing values](/en/apptivescript/werte-referenzieren): what an expression starts with
* [Building conditions](/en/apptivescript/bedingungen): comparisons, AND/OR, branches
* [The expression editor](/en/apptivescript/editor): inserting values, suggestions, sample result
* [Function reference](/en/referenz/apptivescript-funktionen): all functions per type
* [What is ApptiveScript](/en/apptivescript/was-ist-apptivescript)
