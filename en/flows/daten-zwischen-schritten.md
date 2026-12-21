---
url: https://docs.apptivegrid.de/en/flows/daten-zwischen-schritten.md
description: Use the results of previous steps in later steps of a Flow.
---

# Data between steps

Each step of a Flow can access the results of the ones before it. That turns single steps into a process: the [trigger](/en/flows/trigger) delivers data, the first action works with it, the second uses that action's result.

An example: a registration comes in through a form. The confirmation email names the person and the chosen event from the entry, without anyone retyping anything.

## Inserting values

In a step's settings, **Insert a variable** next to an input opens the variable picker. It has several tabs:

| Tab | Content |
|---|---|
| **Steps** | The outputs of the previous steps |
| **Globals** | For example *Today's date*, *Current date and time*, *True*, *False* and *No value (empties the field)* |
| **Functions** | Functions for processing a value further |

Use **Search variables** to find a value by name.

An inserted value appears as a colored token in the field. Clicking it opens the [expression editor](/en/apptivescript/editor). There you can process the value further, for example convert it or give it a fallback value.

::: tip Mix fixed text and values
You don't have to choose. An email subject can read: `Your registration for ` followed by the `Event` field from the trigger. This applies to recipient, subject, body and most other input fields.
:::

### Values before the first run

The variable picker shows the outputs of a run. Which run that is, you decide in the editor with the **Run** selector. → [Run history](/en/flows/durchlaufhistorie#runs-in-the-editor)

If there is no run yet, the picker shows values marked **Example** for the steps:

> *No run yet: the values show what this step will put out.*

So you can set up a Flow completely before it runs for the first time.

## What the trigger delivers

| Trigger | Available data |
|---|---|
| **New row** | The newly created entry with its fields |
| **Row updated** | The changed entry with its fields |
| **New row via form** | The created entry |
| **Row changed via form** | The changed entry |
| **Webhook** | The data passed with the request |
| **Flow form** | The inputs of the first page. You find them at the **Flow form page** step right after the trigger. |

## What actions deliver

Every action passes on a result that later steps can use:

| Action | Result |
|---|---|
| **Add row** | The created entry |
| **Update row** | The entry with its fields |
| **List rows of a grid** | **Rows found** and **Number of rows found** |
| **Load a row** | The loaded entry with its fields, no entry if it no longer exists |
| **Delete rows** | The id of the deleted entry |
| **For each item** | The current item of the list |
| **Flow form page** | The inputs of the page |
| **Create link to page** | A link to the page the run waits at |
| **Prefilled form link** | An edit link |
| **JavaScript** | The script's return value |

Integrations such as **QR code**, **PDF to text** or **CSV parser** also pass their result on to the following steps. What a step actually put out in a run, you see in the [run history](/en/flows/durchlaufhistorie).

## Lists need "For each item"

::: warning A list is not yet a repetition
If a step delivers a **list**, such as *List rows of a grid*, the following steps still run only **once**.

Only the helper **For each item** turns it into individual iterations per item. → [For each item](/en/flows/router-und-parallel#for-each-item)
:::

```
List rows of a grid      →  list
   ↓
For each item            →  once per item
   ↓
Send email               →  a single entry is available here
```

Inside *For each item* you refer to the **current item**, no longer to the whole list.

**Join iterations** ends this region: after it the Flow runs once again, and you no longer refer to a single item. → [Join iterations](/en/flows/router-und-parallel#join-iterations)

## Values from the JavaScript step

The [JavaScript step](/en/flows/aktionen#javascript) receives the previous step's output as `input` and passes on with `return`:

```javascript
const data = input
data.status = 'processed'
return data
```

In the script you also insert values through the variable picker: *A value from the variable picker is declared as a variable at the cursor.*

::: tip For transformations no step covers
When another system expects a specific format or values need converting, this is the way to get there.
:::

## Data from pages

When a Flow shows a [page](/en/flows/seiten-in-flows), the values entered there are available afterwards at the **Flow form page** step. Each input is found under its **input key**. The application describes it like this: *The name this answer is stored and passed on under.*

::: warning Set the key before you reference it
A reference in the Flow names the key. If you change the key later, also adjust the places in the Flow that use it. → [Input blocks](/en/seiten/eingabebloecke#the-input-key)
:::

## When values arrive empty

| Observation | Cause |
|---|---|
| Empty value in the email | The field wasn't filled in the entry |
| A step is missing in the variable picker | Only previous steps are available |
| Hint *Did not run in this run* | The step was on a branch this run did not take |
| Empty value after a page | The input key doesn't match or was changed |

::: tip Look instead of guessing
In the **Runs** tab you see the actual **Output** of every step of a run. That answers almost every "why is this empty" question faster than thinking it through.

→ [Run history](/en/flows/durchlaufhistorie) · [Testing Flows](/en/flows/testen)
:::

## Next

* [Actions](/en/flows/aktionen)
* [Branch, For each item and Wait](/en/flows/router-und-parallel)
* [Testing Flows](/en/flows/testen)
