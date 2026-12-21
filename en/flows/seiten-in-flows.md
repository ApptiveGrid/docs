---
url: https://docs.apptivegrid.de/en/flows/seiten-in-flows.md
description: Show pages as a user interface inside a Flow.
---

# Pages in Flows

A Flow can show a [page](/en/seiten/was-sind-seiten) and wait for input. This turns automations into guided processes with people in them: approvals, follow-up questions, multi-step data capture.

## The three steps involved

| Step | Kind | Description in the interface |
|---|---|---|
| **Flow form** | Trigger | *Starts the flow with a page* |
| **Flow form page** | Action | *Shows a page for someone to fill in or read* |
| **Create link to page** | Action | *Creates a link to a page in the flow* |

## A page as the entry point

The **Flow form** trigger starts the Flow as soon as someone submits the first page. When you choose this trigger, the editor adds a **Flow form page** step right after it. There you choose the page.

The trigger shows the link to the first page and explains:

> *Share this link to open the first page of the flow. The flow starts as soon as someone submits that page.*

**Copy link** copies the link, **Open page** lets you look at the page. The link is also shown as a QR code. The application names three ways to share it:

* *as a QR code that people can scan*
* *on your website or intranet*
* *in an email or a chat message*

**Good for:** fault reports, orders, applications. Anything that starts with an input form.

## A page in the middle of a process

The **Flow form page** action shows a page and makes the run wait there. It goes on as soon as someone submits the page.

```
Trigger: Flow form           →  capture a request
   ↓
Flow form page               →  first page: the details
   ↓
Add row                      →  save the request
   ↓
Flow form page               →  second page: confirm the summary
   ↓
Send email                   →  send the confirmation
```

Whoever submits a page sees the next page of the same run right away, as soon as the Flow reaches it. If no further page follows for this person, they see: **Thanks, you're done**.

As long as a run waits at a page, it has the state **Waiting** in the [Runs](/en/flows/durchlaufhistorie) tab.

### Settings of the flow form page

| Setting | Meaning |
|---|---|
| **Page** | *The page people see when this step is reached.* |
| **Show as form** | *People fill in the page and continue the flow with the button.* |
| **Button text** | Text of the button that submits the page |
| **Prefill** | *Values the inputs of the page start with. They can contain expressions.* |

::: tip Save people work with prefill
Prefill inputs with values from previous steps, for example name and amount from the request. The person then only checks and adds what is missing. → [Data between steps](/en/flows/daten-zwischen-schritten)
:::

## Continuing later via a link

If another person should fill in the page, or the same person at a later time, they need a link. **Create link to page** creates it. You send it by email, and the person opens it whenever it suits them.

```
Trigger: Row updated               (status is "Approval needed")
   ↓
Create link to page                →  link to the approval page
   ↓
Send email                         →  sends the link
   ↓
Flow form page                     →  run waits for the approval
   ↓
Update row                         →  set the status
```

In the *Create link to page* step you choose under **Linked step** which page the link opens:

> *The link opens the page of a flow form step that the run reaches after this step; a form before it or on another branch is never reached.*

So add the flow form page first, then choose it in the link step.

::: tip The way to real approval processes
This combination turns an automation into a process that works over days: the supervisor gets an email, clicks the link, sees the data, decides. Then the Flow carries on.
:::

::: tip Open waiting runs yourself
In the **Runs** tab, **Open page** opens the page a run waits at. This way you handle a step yourself when the responsible person can't be reached. → [Run history](/en/flows/durchlaufhistorie#continuing-or-cancelling-waiting-runs)
:::

## Preparing a page

A page for a Flow has one clear job: guide a person through exactly one step.

::: tip Only show what matters

* **Show context**: what needs to be decided? Show the relevant details on the page.
* **Capture the decision**: a **Yes / no** input is clearer for an approval than a free text field.
* **Show follow-up questions conditionally**: a reason field on rejection, via [conditional visibility](/en/seiten/sichtbarkeit).
* **Assign input keys**: you use the entered values later in the Flow through the **input key** of each input.
  :::

→ [Input blocks](/en/seiten/eingabebloecke) · [Data between steps](/en/flows/daten-zwischen-schritten)

## Editing the page

In the settings of the flow form page, two buttons sit below the chosen page:

| Button | Effect |
|---|---|
| **New page** | Creates a new page and selects it for the step |
| **Edit page** | Opens the chosen page for designing |

Conversely, the page settings show under **Used in flows** which Flows show a page.

::: warning Check before deleting a page
Before deleting a page, check the **Used in flows** section. A Flow that shows the page needs another page afterwards.
:::

## Testing

Try a Flow with pages out completely once before you share the link: open the first page through the trigger's link, fill it in and follow the run in the **Runs** tab. This also reveals things in the page itself, such as an input key that doesn't match or a required field in the wrong place.

→ [Testing Flows](/en/flows/testen)

## Next

* [Triggers](/en/flows/trigger)
* [Actions](/en/flows/aktionen)
* [What are pages](/en/seiten/was-sind-seiten)
