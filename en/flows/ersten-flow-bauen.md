---
url: https://docs.apptivegrid.de/en/flows/ersten-flow-bauen.md
description: Create, set up, test, and go live with a Flow step by step.
---

# Building your first Flow

This guide builds a complete Flow: as soon as someone submits a sign-up form, a confirmation e-mail goes out and the status in the Grid is set.

**Prerequisite:** a Grid with a field of type *E-mail* and a field of type *Single select* (say, `Status` with the options `New` and `Confirmed`), plus a [form](/en/formulare/formular-erstellen) on top of it.

## 1 · Create the Flow

1. Open the **Flows** area in the sidebar.
2. Click **New flow**.
3. Give the Flow a name, such as "Confirm sign-up", and click **Create flow**. A descriptive name pays off quickly once you have several Flows.

You land in the **Editor**, an empty canvas.

::: tip Faster with a template
A Space without Flows offers ready-made examples under *Or start from a template*; later you reach them with **From template**: *Get notified about form submissions* and *Get notified about new rows*. You only choose the form or Grid and the address the e-mail goes to.
:::

## 2 · Choose a trigger

1. Click **Add step**.
2. In the **Triggers** group, choose **New row via form**: *A form added a new row*.
3. Select the step on the canvas and set **Grid** and **Form** in its settings.

::: tip The trigger determines which data is available
Your choice of trigger decides what all the following steps can work with. *New row via form* supplies the newly created entry. That's the foundation for everything that follows.

If you change the trigger later, check the following steps: they use its data. So think it through first.
:::

## 3 · First action: send email

1. Keep the trigger selected and click **Add step**.
2. In the **Actions** group, choose **Send email**. It is added after the selected step and connected to it.
3. Select the new step to set it up.

For the recipient you don't want a fixed address, you want the one from the entry. Use **Insert a variable** and pick the e-mail field from the trigger's step.

Fill in the subject and body the same way. Fixed text and values from the entry can be mixed.

## 4 · Second action: update the entry

1. Select the e-mail step and click **Add step**.
2. Choose **Update row**.
3. In its settings, choose the Grid and, as the entry, the one from the trigger.
4. Set the `Status` field to `Confirmed`.

The Flow is built.

![The finished Flow: new row via form, send email, update row](/screenshots/en/flows/ersten-flow-bauen/erster-flow.webp)

## 5 · Test it

**Test before the Flow reacts to real submissions.** A Flow that reacts to real form submissions with the wrong settings writes to real people.

At the bottom of the canvas you find the **Test flow** button. One click starts a test run. Afterward, markers on the steps show what ran; a click on a marker opens the step's result.

All runs are listed on the **Runs** tab. There you see whether a run has the state *Done* or *Failed*, and you open it for the details.

→ [Testing Flows](/en/flows/testen)

## 6 · Go live

If the test runs cleanly, the Flow is ready for use. Check at the top, next to the name, that it shows **Enabled**; otherwise switch it on with the switch. It then reacts to every form submission.

::: tip Check with a real submission
Submit the form once yourself, using your own address. That way you see the process exactly as everyone will experience it later, including the e-mail in your inbox.
:::

With the [switch](/en/flows/was-ist-ein-flow#switching-on-and-off) you can take the Flow out of operation at any time without deleting it.

## Working in the editor

The tools on the canvas:

| Tool | Purpose |
|---|---|
| **Zoom in** / **Zoom out** | Changes the visible section |
| **Fit view** | Brings all steps into view |
| **Rearrange** | Tidies up the layout |
| **Show or hide the map** | Overview for large Flows |
| **Cards** / **Round** | Switches the node style of the steps |

A right click on a step opens its menu with **Configure**, **Rename**, **Add step after** and **Delete**. A double click opens the settings directly.

::: tip Rename your steps
Default names like "Send email" say little once you have five e-mail steps. Name steps after their job: "Confirmation to participant", "Notify team". That pays off as soon as you want to follow a run.
:::

## Typical stumbling blocks

| Symptom | Cause |
|---|---|
| **Test flow** cannot be clicked | The trigger still needs its settings: *Set up the trigger first to test the flow.* |
| Flow doesn't start | The Flow shows *Disabled*, or the trigger points to a different Grid or form |
| Flow starts but does nothing | The steps aren't connected to each other |
| E-mail goes to no one | The recipient is a fixed text instead of a value from the entry |
| Update doesn't take effect | The step isn't updating the entry from the trigger |

## Next

* [Triggers](/en/flows/trigger)
* [Actions](/en/flows/aktionen)
* [Data between steps](/en/flows/daten-zwischen-schritten)
* [Testing Flows](/en/flows/testen)
