---
url: https://docs.apptivegrid.de/en/apptivescript/editor.md
description: >-
  Inserting values, names instead of ids, suggestions and the sample result. How
  ApptiveGrid supports you when writing expressions.
---

# The expression editor

You don't write expressions into an empty text field but into an editor that thinks along: it shows field and step names instead of ids, suggests the fitting functions as you type and inserts values with a click. That way a formula or condition comes together without you ever typing an id.

## Where it shows up

| Place | How to get there |
|---|---|
| **Formula** field | In the field's dialog under **Expression** |
| **Text field of a Flow step** | Click an inserted value. **Edit expression** opens |
| **Connection between two Flow steps** | Under **Only continue if …** via **Edit as script** |
| **Filter of a Flow step** | Under **Kind of value**, the choice **Variable or expression** |
| **Visibility** of a block, tab or step on a page | In the **Visibility** dialog via **Edit as expression** |

## Names instead of ids

A reference to a field or to the result of a step appears in the editor as a colored pill with the name, so *Net price* instead of `fieldValue('64f2a1c0…')`. The expression is stored with the id. That is why it stays valid when you rename a field or a step.

If you want to see the notation, switch over:

| Switch | Where | What you see |
|---|---|---|
| **Show field ids** | Formula field | `fieldValue('<id>')` instead of the field name |
| **Show ApptiveScript** | **Edit expression** in a Flow | `step('<id>').output.get('…')` instead of the step name |

::: tip Pasting expressions from elsewhere
Simply paste an expression from this documentation or from another Grid. If the editor recognizes the references, it shows them with their names right away.
:::

## Inserting values and functions

Next to the input field, the **Insert a variable** button opens the picker. At the top is the search field **Search variables**, below it the tabs:

| Tab | Where | Content |
|---|---|---|
| **Steps** | Flows | The steps of the Flow with their outputs. Clicking a value inserts the matching expression |
| **Fields** | Formula field | The other fields of the Grid by name |
| **Form values** | Visibility on a page | The input keys of the page |
| **Globals** | everywhere | Values without reference to an entry or step, see below |
| **Functions** | everywhere | All functions, grouped by type, with notation and a short description |

A click inserts the entry at the cursor.

### Globals

| Entry | Inserts |
|---|---|
| **Today's date** | `today()` |
| **Current date and time** | `now()` |
| **Signed-in user** | `loggedInUser()` |
| **Groups of the signed-in user** | `loggedInUserGroups()` |
| **Owner's email** · **Owner's first name** · **Owner's last name** | `owner.email` · `owner.firstName` · `owner.lastName` |
| **True** · **False** | a fixed boolean |
| **No value (empties the field)** | `null`, in Flows only |

**Signed-in user** and **Groups of the signed-in user** are offered in formulas and Flows. In Flows, the **Central values** group follows below with the [Space's central values](/en/apptivescript/werte-referenzieren#the-space-s-central-values).

### Steps of a Flow

The **Steps** tab shows what each step puts out. The values come from the Flow's latest run. If a step has not run yet, it carries the **Example** label, and the picker explains: *No run yet: the values show what this step will put out.* So you can build a Flow before it has run for the first time.

After a test run you work with real values. → [Testing Flows](/en/flows/testen)

### Functions in a formula

In a formula field, the **Functions** tab lists the functions that fit the result of the formula so far first, under the heading **For the result (…)**. If the formula returns a number, you see the number functions first.

## Suggestions while typing

While you write, the editor suggests what fits at the cursor:

* After a **dot**, the functions of the value in front of it appear. After a text these are the text functions, after a comparison those of a boolean.
* In a **formula field**, the Grid's fields appear as soon as you type the beginning of their name. Choosing one inserts the field as a pill.

::: tip The suggestions show the type
If a function does not appear in the suggestions, the expression usually returns a different type at that point than expected. Which function belongs to which type is listed in the [function reference](/en/referenz/apptivescript-funktionen).
:::

![The expression editor suggests fields and functions](/screenshots/en/apptivescript/editor/ausdruckseditor.webp)

## Sample result and feedback

What the editor shows about the result depends on the place:

| Place | Feedback |
|---|---|
| **Edit expression** in a Flow | A collapsible **Sample result** with *Type: …* and the value |
| **Formula** field | The **Result type** offers only fitting types |
| **Connection** in a Flow | *Passes with test data* or *Does not pass with test data* |
| **Visibility** | While you work with rules: *With the current inputs this block is shown.* or *… hidden.* |

### Sample result in a Flow

Below the input field of **Edit expression** you find **Sample result**. Expanded, it shows the expression worked out with the data of the latest run: first the type, for example *Type: String*, then the value. An empty result appears as *(empty)*.

Two notes can appear in its place:

| Note | Meaning |
|---|---|
| *Uses contains or is empty: the result shows only when the flow runs.* | The Flow evaluates these checks when it runs. Check the result in a test run |
| *Cannot be worked out with the test data: …* | With the data of the latest run the expression yields no value. The message behind it names the reason |

The sample result is available once the Flow has run. → [Testing Flows](/en/flows/testen)

### Result type in the formula field

The dialog of a formula field shows no sample result. There the **Result type** gives the feedback: *Only the types that fit what the formula returns are offered.* If only one type remains, it is already selected. You see the result itself in the Grid's entries after saving. → [Computed fields](/en/grids/berechnete-felder)

## Applying and errors

In **Edit expression**, the expression is applied as soon as you press Enter or click outside. Formula, condition and visibility are saved with their respective dialog.

If the editor cannot read an expression, the message appears in red directly below the field. Which messages exist and what they mean is listed under [Syntax](/en/apptivescript/schreibweise#editor-error-messages).

## Values in the JavaScript step {#grid-fields-in-the-html-block-and-the-javascript-step}

The Flow step **JavaScript** has a code editor for the **Script** instead of the expression editor. **Insert a variable** is available there too. The editor explains:

> *A value from the variable picker is declared as a variable at the cursor.*

That way you work with the values of earlier steps in the script without knowing their ids. → [Actions](/en/flows/aktionen)

## Next

* [Building conditions](/en/apptivescript/bedingungen): comparisons, AND/OR, branches
* [Referencing values](/en/apptivescript/werte-referenzieren): what an expression starts with
* [Function reference](/en/referenz/apptivescript-funktionen): all functions per type
* [Computed fields](/en/grids/berechnete-felder) · [Data between steps](/en/flows/daten-zwischen-schritten)
