---
url: https://docs.apptivegrid.de/en/flows/router-und-parallel.md
description: Branch, repeat, and delay the flow of execution within a Flow.
---

# Branch, For each item and Wait

With **helpers**, a Flow reacts to different cases: an order above a certain amount goes to approval, every item of a list gets its own email, a reminder follows some time later. Helpers control the process rather than doing something themselves.

In the step picker (**Add step**) they are in the **Helpers** group:

| Helper | Description in the interface |
|---|---|
| **Branch** | *Follows exactly one path, depending on a condition* |
| **Multiple branches** | *Follows every path whose condition holds* |
| **For each item** | *Runs the following steps for each item of a list* |
| **Join iterations** | *Waits for all iterations, then continues the flow* |
| **End** | *Ends the flow* |

The **Wait** step (*Pauses the flow for a set time*) is in the **Integrations** group.

***

## Branch

The Branch step is a simple if / otherwise. It has exactly two exits:

| Branch | Meaning in the interface |
|---|---|
| **If** | *Taken when its condition applies.* |
| **Otherwise** | *Taken when the condition does not apply.* |

**Typical uses:**

* By amount: from €1000 to approval, otherwise confirm directly
* By status: notify immediately for "Urgent", otherwise add to the daily overview
* By completeness: if a detail is missing send a follow-up question, otherwise carry on

To set up a branch:

1. Add the **Branch** step.
2. Attach a step to both exits. In the step picker, choose between **If** and **Otherwise** under **Connect to**.
3. Select the connection of the if branch and set the condition. As long as it is missing, the connection shows the hint **Condition missing**.

The step's settings show both paths with their condition and target under **Branches**.

::: tip Always connect the otherwise branch too
The application points it out: *No otherwise branch yet: when the condition does not apply, the run ends here.* Connect the otherwise branch so the remaining cases carry on as well.
:::

If you need more than two cases, attach another Branch step to the otherwise branch or use Multiple branches.

***

![A Flow with a branch: an email for confirmed registrations, otherwise update the entry](/screenshots/en/flows/router-und-parallel/verzweigung.webp)

## Multiple branches

The Multiple branches step has any number of exits, each with its own condition. The run follows **every** path whose condition holds. So several branches can run at the same time.

**Typical uses:**

* By category: route a request to the responsible team
* Several notifications: sales for large orders, accounting for orders from abroad, both for large orders from abroad

The connections are numbered on the canvas (1st, 2nd, 3rd) so you can tell the branches apart.

::: tip Think of every case
The run only follows the paths whose condition holds. With numbers and choice fields, it's easy to think only of the expected cases and forget empty values. Provide a path with *Is empty*, or phrase one condition so that it catches everything else.
:::

***

## Conditions

A condition belongs to a **connection** between two steps. Select the connection and it appears in the side panel. This works for every connection, not only after a branch.

| State | Display |
|---|---|
| Without a condition | *Always continues to the next step.* **Add condition** creates one. |
| With a condition | The editor sits under **Only continue if …**. **Remove condition** takes it away again. |

Apply changes with **Save** or take them back with **Discard changes**.

Every row of a condition has three parts:

| Part | Content |
|---|---|
| **Value to check** | A value from a previous step or an expression |
| **Operator** | The comparison |
| **Value** | What to compare with. Under **Kind of value** you choose **Fixed value** or **Variable or expression**. |

You pull the values from previous steps, see [Data between steps](/en/flows/daten-zwischen-schritten).

### Operators

| | |
|---|---|
| *Equals* | *Does not equal* |
| *Contains* | *Does not contain* |
| *Begins with* | *Ends with* |
| *Is greater than* | *Is less than* |
| *Is greater than or equal to* | *Is less than or equal to* |
| *Is before* | *Is after* |
| *Is empty* | *Is not empty* |
| *Is true* | *Is false* |
| *Has entries* | *Has no entries* |

::: tip Value first, then the operator
Which operators are offered depends on the kind of value you chose: text, number, date, yes/no or list. If the kind is not known, all operators appear.
:::

### Joining several conditions

**Add another condition** adds a row. Under **Join the conditions** you decide how the rows work together:

* **All conditions must match**
* **Any condition may match**

**Add group** bundles rows. Every group has its own way of joining. That gives you, for example: amount from 1000 **and** (country is not Germany **or** customer is new).

For cases that can't be expressed in rows, switch to the condition as an expression with **Edit as script**. **Edit as conditions** leads back. → [Building conditions](/en/apptivescript/bedingungen#flow-transitions)

### Checking conditions

If there already is a run, the side panel shows how the condition turns out with its data: *Passes with test data* or *Does not pass with test data*.

On the canvas, the connection shows your description or, without one, the condition in words. So you can read the process without opening every connection.

::: warning Check conditions before the Flow goes live
A condition that is set differently than intended sends cases down another branch without raising an error. Test each branch individually with matching test data. → [Testing Flows](/en/flows/testen)
:::

***

## For each item

**For each item** is the loop: the step takes a **list** and runs the following steps **individually for each item**.

Almost always, a step that delivers a list comes before it:

```
Trigger
   ↓
List rows of a grid          →  delivers a list
   ↓
For each item                →  once per item
   ↓
Send email                   →  runs per entry
```

In the step you specify the list. Under **Lists of previous steps** the application suggests fitting lists.

**Typical uses:**

* Mail merge to all entries of a grid
* Create a case for each line item of an invoice
* Process the rows of a CSV file one by one

On the canvas, the steps that run per item lie on a colored band. So you see at a glance where the loop begins and ends.

::: tip Without "For each item" it only happens once
*List rows of a grid* delivers a list. A following email is then sent once, not per entry. Only **For each item** turns it into individual iterations.
:::

::: warning Be careful with large lists
If *For each item* runs over an unfiltered grid with a great many entries, the following steps are executed that often, including emails and calls to other systems.

Set a **Filter** in the *List rows of a grid* step to what should really be processed, and test with a small batch.
:::

***

## Join iterations

> *Waits for all iterations, then continues the flow*

**For each item** opens a region in which the following steps run individually per list item. **Join iterations** closes this region again: the Flow waits until **all** iterations are finished, then continues exactly once.

```
List rows of a grid          →  list
   ↓
For each item                →  from here on, per item
   ↓
Send email                   →  runs per entry
   ↓
Join iterations              →  waits for all
   ↓
Update row                   →  runs only once again
```

::: tip What you need it for
As soon as you want to do something **once** after the loop, you need this step:

* send a summary after all individual emails have gone out
* set an overall status after all line items have been processed
* close the case once all rows of a file are done
  :::

::: tip Nesting is possible
Every *For each item* opens a level, every *Join iterations* closes one. This lets you nest loops inside one another, for example per invoice over its line items. Make sure the pairs match up.
:::

***

## Wait

**Wait** pauses the Flow for a set time and then continues it. You enter the time in seconds.

**Typical uses:**

* A short pause between two calls to another system
* Giving another system time before the Flow fetches the result

::: tip For fixed times there is the schedule
*Wait* measures from the moment the step is reached. If a Flow should start at set times, such as every Monday at 9 a.m., use the **Schedule** trigger. → [Triggers](/en/flows/trigger)
:::

***

## Joining: lists yes, branches no

The two kinds behave differently:

| | Gets joined again |
|---|---|
| **For each item**: repetition over a list | **yes**, via *Join iterations* |
| **Branch** and **Multiple branches**: paths by conditions | **no** |

::: warning Branches run to their end separately
A step normally has exactly one incoming transition. For a second one the application says: *This step already has an incoming transition.* So build processes in a way that each branch ends on its own.

If the same thing is needed at the end of several branches, add the step in each branch.
:::

## Next

* [Actions](/en/flows/aktionen)
* [Data between steps](/en/flows/daten-zwischen-schritten)
* [Testing Flows](/en/flows/testen)
