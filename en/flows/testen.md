---
url: https://docs.apptivegrid.de/en/flows/testen.md
description: The testing options in the Flow editor and how to follow a run.
---

# Testing Flows

With a test you see within seconds whether your Flow does what it should: which steps run, which data they pass on and where something gets stuck. Test before the Flow reacts to real events.

::: warning A test run is not a dry run
A test **really** runs the Flow: e-mails go out, entries are created and changed, other systems are called.

Use your own e-mail address and test records when testing, not real customer data.
:::

## The "Test flow" button

At the bottom of the editor's canvas you find the **Test flow** button. What it offers depends on the Flow's trigger:

| Trigger | What "Test flow" does |
|---|---|
| **New row**, **Row updated**, **New row via form**, **Row changed via form** | starts a test run right away |
| **Webhook** | starts a test run right away; the arrow next to it opens a menu with further options |
| **Flow form** | the test begins with the first page of the Flow |
| **Schedule** | the Flow starts at its set times. The button shows the hint *A schedule cannot be started as a test yet.* |

Everyone who may edit the Flow sees the button. It becomes active once the trigger is set up. Until then it shows:

> *Set up the trigger first to test the flow.*

### Testing with the "Webhook" trigger

The arrow next to **Test flow** opens the menu with the ways to test the Flow:

| Entry | Description in the interface |
|---|---|
| **Test now** | *Starts the flow right away, without data.* |
| **Run with payload…** | *Send your own example data.* |
| **Run again** | *With the data of the last run.* |

**Run with payload…** opens a dialog. Enter an example under **JSON payload** and click **Send test request**. The payload is a JSON object or a list of objects; the dialog checks your input as you type.

**Run again** repeats the Flow with the data of the last run. Ideal when you change something in a step and want to send the same input through once more. If there has been no run yet, the editor reports:

> *No previous run found. Run the flow first.*

::: tip Switch the Flow on for webhook tests
Requests to the Request URL only start a Flow that is [switched on](/en/flows/was-ist-ein-flow#switching-on-and-off). That applies to tests as well.
:::

→ [Starting a Flow via webhook](/en/flows/webhook-trigger)

### Testing with the "Flow form" trigger

A Flow with this trigger begins with a page. The easiest way to check it is the way everyone will experience it later: switch the Flow on, open the first page from the trigger's settings with **Open page**, fill it in and submit it. The run then appears in the editor and on the **Runs** tab.

## Following the test run

While a test is running, the editor reports above the button:

> *Test run started. Waiting for it to finish…*

After that the canvas shows the run right on the steps: every step that ran carries a marker. A click on it opens the **Step result** with the step's output, or, if there was a problem, the message under **Step failed**.

Which run is shown is up to you, using the **Run** selector in the toolbar:

| Choice | Shows |
|---|---|
| **No run shown** | the Flow without the data of a run |
| **Latest run** | the most recent run |
| **Test run** | the run of your last test |
| a run from the list | exactly that run |

**Reload runs** refreshes the list.

![A Flow after a test run: check marks on the steps that ran](/screenshots/en/flows/testen/testlauf.webp)

## Viewing all runs

The **Runs** tab lists all executions of the Flow with **State**, **Started**, **Duration** and **Steps**. **Open run** shows the details.

| State | Meaning |
|---|---|
| **Created** | The run has been created |
| **Running** | The run is under way |
| **Waiting** | The run is waiting, for example for a page to be submitted |
| **Done** | Ran through completely |
| **Failed** | A step failed |

→ [Run history](/en/flows/durchlaufhistorie)

## Narrowing down errors

A tried-and-tested approach:

1. **Where does the run end?** The markers on the canvas show which steps ran and which one failed.
2. **What came in?** Open the step result of the last successful step and check whether the output is right.
3. **What did the failed step expect?** Often a value doesn't match the expected format.
4. **Change and repeat.** Start the test again and compare the runs.

## Common causes

| Symptom | Likely cause |
|---|---|
| **Test flow** cannot be clicked | The trigger still needs settings, such as the Grid or form |
| Flow doesn't start at all | Trigger points to a different Grid or form than intended |
| Flow suddenly stops starting | The Flow shows *Disabled*. ApptiveGrid can also flip the [switch](/en/flows/was-ist-ein-flow#switching-on-and-off) when runs [fail repeatedly](/en/flows/durchlaufhistorie#error-notifications) |
| Flow starts too often | *Row updated* with *Any field* instead of a condition on one field |
| Unexpectedly many runs | Check whether an action of the Flow changes entries in the Grid the trigger listens to |
| E-mail doesn't arrive | The value for the recipient was empty in the entry |
| Empty values in the message | Reference to a step that delivered nothing in this run |
| Only one entry instead of many | *List rows of a grid* without a following **For each item** |

::: tip When unexpectedly many runs appear
First switch the Flow off with the [switch](/en/flows/was-ist-ein-flow#switching-on-and-off). Then set a condition on the trigger for a field the Flow itself does not change, switch it back on and check on the **Runs** tab that only the expected runs appear. A run that is still waiting can be ended in its detail view with **Cancel run**.
:::

## Before going live

A short checklist:

* \[ ] Test run finished with the state *Done*
* \[ ] Tested a real submission, not just the test in the editor
* \[ ] Recipient addresses checked: no test addresses left
* \[ ] For *Row updated*: condition set on the field that matters
* \[ ] For the webhook trigger: Request URL stored only in the target system, access set appropriately
* \[ ] Test records removed from the Grid
* \[ ] Flow shows *Enabled*

## Next

* [Run history](/en/flows/durchlaufhistorie)
* [Data between steps](/en/flows/daten-zwischen-schritten)
* [Common error messages](/en/fehlerbehebung/haeufige-fehlermeldungen)
