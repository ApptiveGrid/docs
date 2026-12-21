---
url: https://docs.apptivegrid.de/en/flows/durchlaufhistorie.md
description: View the runs of a Flow, continue waiting runs and trace errors.
---

# Run history

Every execution of a Flow is a **run**. The **Runs** tab in a Flow shows what the Flow did: when it started, how far it got and what each step put out. This is how you check after a change that everything works as intended, and how you find the point where a run stopped.

## The list

A Flow has two tabs: **Editor** and **Runs**. The list of runs starts with the newest.

| Column | Meaning |
|---|---|
| **State** | Where the run stands |
| **Started** | Date and time of the start |
| **Duration** | How long the run took |
| **Steps** | Number of steps executed |

The arrow at the end of a row opens the run (**Open run**). With many runs, page through them with **Previous** and **Next**.

If a Flow has never run, the tab says: *This flow has not run yet.*

![The list of a Flow's runs with status, start, duration and steps](/screenshots/en/flows/durchlaufhistorie/durchlaeufe.webp)

## Status

| State | Meaning |
|---|---|
| **Created** | The run is set up and has not begun yet |
| **Running** | The run is in progress |
| **Waiting** | The run waits, for example for a page no one has submitted yet |
| **Done** | Ran through fully |
| **Failed** | Stopped at a step |

::: tip "Waiting" is part of the process
This state occurs by design when a Flow waits for a [page](/en/flows/seiten-in-flows) that no one has submitted yet.

If waiting runs pile up, check whether the associated links reached the right people.
:::

## Viewing a run

An opened run shows state, start time and duration at the top. Below are the steps in the order they ran, each with name, kind of step, state and time.

For every step you can expand these sections:

| Section | Shows |
|---|---|
| **Output** | What the step passed on to the following steps. Without output it says: *This step produced no output.* |
| **Metadata** | Additional details about the step, if there are any |
| **Events** | What happened during the step |

::: tip Real values instead of guesses
The **Output** shows what actually went through the Flow, not the settings. This is the fastest way to understand why a Flow behaved the way it did.
:::

## Continuing or cancelling waiting runs

A run that has not ended offers two actions:

| Action | Effect |
|---|---|
| **Open page** | Opens the page the run waits at in a new tab. Available when the Flow contains a flow form page. The action is in the list of runs and in the opened run. |
| **Cancel run** | Ends a run in the state *Created* or *Waiting*. |

Before cancelling, the application asks:

> **Cancel this run?**
>
> *The run stops where it is. Steps that already finished are not undone.*

**Good for:** handling an approval yourself when the responsible person can't be reached, or tidying up test runs nobody will complete.

## Runs in the editor

The editor shows runs too, right on the canvas. With the **Run** selector you decide which run is shown:

| Choice | Shows |
|---|---|
| **No run shown** | Only the structure of the Flow |
| **Latest run** | Always the newest run |
| **Test run** | The run you last started with **Test flow** |
| A single run | One of the earlier runs. Each entry names the number of steps and the steps the run took. |

**Reload runs** refreshes the selection.

The steps of the chosen run carry a marker. Clicking it shows the **Step result** or, after an error, **Step failed** with the error message. In a step's context menu, **Show step in run** leads there as well. For a step that loads entries, the marker names the number of entries found.

If the shown run waits at a page, the **Open page** button appears next to **Test flow**:

> *The page this run waits at. Fill it in and send it, then the run goes on.*

::: tip The chosen run also supplies the values
The variable picker in the step settings shows the outputs of the run you chose here. → [Data between steps](/en/flows/daten-zwischen-schritten)
:::

## Tracing errors

A tried-and-tested approach:

1. **Where does it break off?** The step in the state *Failed* marks the spot. The *Steps* column shows how far the run got.
2. **What came in?** Check the **Output** of the last successful step.
3. **What was expected?** Often a format doesn't match.
4. **Correct and repeat.** In the opened run, a failed step offers **Run again**.

If a step recorded no error message, it says: *The step failed, but no error message was recorded.*

## What end users see

Someone filling in a page of a Flow sees only what they need of the process behind it:

| Situation | Display |
|---|---|
| No further page follows for this person | **Thanks, you're done** with the text *There are no further steps for you in this flow.* |
| Submitting does not succeed | **Your answer could not be sent** |

::: tip This message is your cue
If someone reports that a page can't be submitted, look at the **Runs** tab of the affected Flow. The most recent run is at the very top, along with the step it stands at.
:::

## Error notifications

When a run fails, ApptiveGrid sends an email. It names the Flow, the Space, and the error message of the step at which the run ended. That way the people responsible learn about a problem without having to check themselves.

**Recipients** are everyone with the **Admin** role in the Space.

The email tells you which case applies:

| The email says | Meaning |
|---|---|
| An error occurred | A single failed run, the Flow keeps running |
| The Flow was stopped | The Flow is switched off and only runs again once switched back on |

::: warning The same error repeatedly switches the Flow off
If three runs in a row fail with the same error message, ApptiveGrid switches the Flow off. The [switch](/en/flows/was-ist-ein-flow#switching-on-and-off) is then set to *off*, and no new runs start until you switch the Flow back on. A successful run in between restarts the count.

Check in the **Runs** tab at which step the last runs failed, and fix the cause before you switch it back on.
:::

::: tip Who receives the email
People with the **Writer** or **Reader** role don't receive error notifications. Whoever is responsible for a live Flow needs the [Admin](/en/zusammenarbeit/rollen) role.
:::

## Check in regularly

Check the **Runs** tab of live Flows regularly, especially in the first few days after a change. A Flow that runs too often or with unexpected values has the state *Done* and only stands out there.

::: tip Many runs are a finding too
If the list grows faster than expected, take a look at the trigger:

* *Row updated* without a condition starts on every change
* An action that writes to the triggering grid is a new event there
  :::

## Next

* [Testing Flows](/en/flows/testen)
* [Triggers](/en/flows/trigger)
* [Common error messages](/en/fehlerbehebung/haeufige-fehlermeldungen)
