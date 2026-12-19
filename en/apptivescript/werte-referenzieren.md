---
url: https://docs.apptivegrid.de/en/apptivescript/werte-referenzieren.md
description: >-
  What an ApptiveScript expression starts with. Field values, inputs on a page,
  step results and central values.
---

# Referencing values

An expression works with the values available at its place: the fields of an entry, the inputs on a page or the results of earlier Flow steps. The syntax is the same everywhere. What differs is the **starting point**, the first value an expression begins with.

| Starting point | Represents | The picker offers it in |
|---|---|---|
| `fieldValue('<field id>')` | a field of the current entry | formula fields |
| `formValues.get('<input key>')` | an input on a page | visibility rules |
| `step('<step id>')` | an earlier step of a Flow | Flows |
| `today()` · `now()` | today's date · the current moment | everywhere |
| `true` · `false` | fixed boolean values | everywhere |
| `owner` | the Space's owner | everywhere |
| `loggedInUser()` | the signed-in person | formula fields, Flows |
| `loggedInUserGroups()` | the signed-in person's organization groups | formula fields, Flows |
| `space` | the Space with its central values | Flows |

The right column says where **Insert a variable** offers the starting point. → [The expression editor](/en/apptivescript/editor)

::: warning Check the starting point first
A starting point that doesn't exist at a place returns an empty result and no message. `fieldValue('…')` in a visibility rule therefore has no effect. If a result stays unexpectedly empty, check the starting point first, then the function. The safest way is to insert values via **Insert a variable**.
:::

## Fields of an entry: `fieldValue`

In a **formula field**, you access the other fields of the same entry:

```
fieldValue('64f2a1c0b53ff00c6bdf1234').multiplyBy(1.19)
```

The value in the parentheses is the field's **id**, not its name.

::: tip Never type it, always insert it
In the dialog of the formula field, **Insert a variable** lists the other fields of the Grid by name in the **Fields** tab. A click inserts `fieldValue('…')` with the correct id and displays it as a colored pill showing the field name. You get the same by typing the beginning of the field name and accepting the suggestion.

So the expression shows you the name, while the id is what gets stored. The **Show field ids** switch shows the stored notation.
:::

Storing the id has an upside: **a formula stays valid when you rename the field.** If you delete a field that is used in a formula, adjust the formula.

## Inputs on a page: `formValues`

In a block's [conditional visibility](/en/seiten/sichtbarkeit), the values come from the input
blocks on the same page:

```
formValues.get('age').greaterThan(17)
```

Access happens via the input block's **input key**, not its label. You can see all keys of a page in the page's menu via **Input keys…**. In the **Visibility** dialog, **Insert a variable** offers them in the **Form values** tab. → [Input blocks](/en/seiten/eingabebloecke)

::: warning Key and rule have to match
If the key is `age` and the rule asks for `formValues.get('alter')`, the condition is never met and the block stays hidden. The same applies if the key is changed later.

Settle on meaningful keys **before** you build conditions on top of them, and insert them via the picker.
:::

If a hand-written expression cannot be evaluated, the block stays visible. So a block that always appears points to the syntax; a block that never appears points to the key.

## Results of earlier steps: `step`

In a [Flow](/en/flows/was-ist-ein-flow), every step produces a result that later steps can access:

```
step('66f13d06b53ff00c6bdf2769').output.get('email')
```

| Part | Meaning |
|---|---|
| `step('…')` | the step, identified by its id |
| `.output` | the result of that step |
| `.get('…')` | a single field from it |

Here too, nobody types ids by hand: **Insert a variable** shows the Flow's steps with their outputs in the **Steps** tab, and a click inserts the matching expression. The values come from the latest run. If a step has not run yet, the picker shows example values:

> *No run yet: the values show what this step will put out.*

→ [Testing Flows](/en/flows/testen) · [Passing data between steps](/en/flows/daten-zwischen-schritten)

::: tip Nested data with multiple `get`s
Webhook data and JSON responses are often nested. In that case, chain `get()` calls:
`step('…').output.get('customer').get('email')`. Each `get()` goes one level deeper.
:::

## Date, person, Space

These starting points don't need a reference to an entry or step:

| Expression | Result |
|---|---|
| `today()` | today's date, without a time |
| `now()` | the current moment, with time |
| `loggedInUser()` | the signed-in person, with `.email`, `.firstName`, `.lastName`, `.id` |
| `owner` | the Space's owner, with `.email`, `.firstName`, `.lastName` |
| `space` | the Space with its central values, see below |
| `loggedInUserGroups()` | the signed-in person's organization groups, as a list |
| `true` · `false` | fixed boolean values |

```
fieldValue('deadline').before(today())
loggedInUser().email.isEqualTo(fieldValue('assignee'))
```

::: tip Where the picker offers these values
**Insert a variable** lists them in the **Globals** tab: **Today's date**, **Current date and time**, **Signed-in user**, **Groups of the signed-in user**, **True** and **False**, and for the owner **Owner's email**, **Owner's first name** and **Owner's last name**. The signed-in person and their groups are offered in formula fields and Flows.
:::

### The Space's central values

Values a Space needs in several places, such as a sender address or a tax rate, you define once in the [Space settings](/en/spaces/einstellungen#central-values) in the **Central values** tab. Every value has a **Key**.

For Flows, the application shows the ready-made expression in two places:

* In the **Central values** tab of the Space settings, **Use in flows** lists the expression for each value, with **Copy** next to it. The application explains: *A flow reads the values with these expressions. Copy an expression into a field of a flow step.*
* In the Flow editor, **Insert a variable** lists the values in the **Globals** tab in the **Central values** group, each by its name.

The expression has this form:

```
space.variables.get('sender')
```

::: tip Depends on your plan
The application points this out: *Adding central values is part of the Pro plan. Existing values stay editable.*
:::

### The signed-in person's groups

`loggedInUserGroups()` returns the organization groups the signed-in person belongs to, as a list. A
group has an `.id`; it carries no name in an expression. The groups come from the organization: they
are created in its organisation settings or taken over from the organization's directory. Someone who
belongs to no organization gets an empty list. → [Groups](/en/zusammenarbeit/gruppen)

```
loggedInUserGroups().isNotEmpty()
loggedInUserGroups().size()
```

::: tip Who's signed in during a Flow?
`loggedInUser()` is the person who triggered the action. If a Flow runs via a
[webhook](/en/flows/webhook-trigger) or a public form, that's not necessarily a member of the
Space. For attribution, an explicitly filled-in field is more reliable than the signed-in user.
:::

## Which type comes out

In a **formula field**, you choose under **Result type** how the result is presented. The application explains: *Only the types that fit what the formula returns are offered.*

| Expression returns | Selectable result types |
|---|---|
| Boolean | Checkmark |
| Number | Number, Decimal, Currency |
| Decimal | Decimal, Currency |
| Text | Text |
| Date | Date, Date and time, Created at |
| Date and time | Date and time, Created at |

::: tip Why the selection sometimes shrinks to one entry
If only one result type remains, the dialog selects it itself. If the selection shows all types instead, the type of the expression is not yet known, for example because the formula is still incomplete.
:::

The type also decides which functions are possible next. After a dot, the editor suggests the fitting ones.
→ [Function reference](/en/referenz/apptivescript-funktionen)

## Next

* [Syntax](/en/apptivescript/schreibweise): dot, parentheses, quotation marks
* [Building conditions](/en/apptivescript/bedingungen): comparisons, AND/OR, branches
* [The expression editor](/en/apptivescript/editor): inserting values, suggestions, sample result
* [Function reference](/en/referenz/apptivescript-funktionen): all functions per type
* [Computed fields](/en/grids/berechnete-felder) · [Conditional visibility](/en/seiten/sichtbarkeit) · [Input blocks](/en/seiten/eingabebloecke)
