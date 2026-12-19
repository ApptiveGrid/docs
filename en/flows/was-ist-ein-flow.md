---
url: https://docs.apptivegrid.de/en/flows/was-ist-ein-flow.md
description: >-
  Automated processes in ApptiveGrid, built from a trigger, actions, and
  helpers.
---

# What is a Flow

A **Flow** is an automated process. It reacts to an event and then runs through a series of steps, without anyone having to step in. A confirmation goes out after every sign-up, a status change notifies the team, and every Monday the overview arrives by e-mail.

The application sums it up like this: *Flows react to events in your grids and forms and run actions such as emails or requests.*

## Structure

Every Flow is made up of **steps**, chained together by connections. **Add step** opens the step list in the editor. It is organized in groups and can be searched:

| Group | Role |
|---|---|
| **Triggers** | The event that starts the Flow |
| **Actions** | What the Flow does |
| **Helpers** | Control the flow of execution: branch, repeat, join |
| **Integrations** | Ready-made steps for other services and file formats |

::: warning Exactly one trigger per Flow
A Flow always has exactly one trigger. That is why the *Triggers* group only appears in the list as long as the Flow has none. You change an existing trigger in its settings, using the **Event** field.

If the same process needs to react to several events, create several Flows.
:::

![A Flow with three steps in the editor, with the trigger's settings beside it](/screenshots/en/flows/was-ist-ein-flow/flow-editor.webp)

## A simple example

```
Trigger: New row via form
   ↓
Action:  Send email  →  Confirmation to the person who signed up
   ↓
Action:  Update row  →  Set status to "Confirmed"
```

As soon as someone submits the sign-up form, the Flow kicks off: confirmation e-mail goes out, status gets set in the Grid. Done.

## What can trigger a Flow

Seven triggers are available:

| Trigger | Starts when … |
|---|---|
| **New row** | an entry is created in a Grid |
| **Row updated** | an existing entry is changed |
| **New row via form** | a form creates a new entry |
| **Row changed via form** | a form changes an entry |
| **Webhook** | another system sends a request |
| **Flow form** | someone fills in and submits the first page of the Flow |
| **Schedule** | a set time is reached |

→ [Triggers](/en/flows/trigger)

## What a Flow can do

Roughly four groups:

* **Work with your own data:** Add row, Update row, List rows of a grid
* **Communicate outward:** Send email, HTTP request, plus integrations such as Slack, Microsoft Teams or HubSpot
* **Generate files and content:** QR code, PDF to text, URL to PDF, CSV parser, Calendar event
* **Interact with people:** Flow form page, Create link to page, Prefilled form link

→ [Actions](/en/flows/aktionen)

## Controlling the flow of execution

The **Helpers** group contains the steps that decide the path through the Flow:

| Helper | Description in the interface |
|---|---|
| **Branch** | *Follows exactly one path, depending on a condition* |
| **Multiple branches** | *Follows every path whose condition holds* |
| **For each item** | *Runs the following steps for each item of a list* |
| **Join iterations** | *Waits for all iterations, then continues the flow* |
| **End** | *Ends the flow* |

For a pause, use the **Wait** step from the *Integrations* group: *Pauses the flow for a set time*.

→ [Branch, For each item and Wait](/en/flows/router-und-parallel)

## Data flows from step to step

Every step can access the results of the previous ones. In a step's settings you insert such values with **Insert a variable**.

That's the basic principle: the trigger supplies an entry, the first action works with it, the second uses that action's result, and so on.

→ [Data between steps](/en/flows/daten-zwischen-schritten)

## Flow and run

Two terms that are easy to mix up:

* The **Flow** is the blueprint. You edit it in the editor.
* A **run** is a single execution. All runs of a Flow are listed on the **Runs** tab.

Every run has a state (*Created*, *Running*, *Waiting*, *Done*, *Failed*), a start time, a duration, and a number of steps.

→ [Run history](/en/flows/durchlaufhistorie)

## Where Flows live

Flows belong to a **Space**, not to a single Grid, even if their trigger refers to a Grid. You find them in the sidebar under **Flows**. The list can be searched and filtered by *All*, *Active* and *Inactive*.

An open Flow has two tabs: **Editor** for building and **Runs** for the executions so far.

::: warning The number of Flows depends on your plan
How many Flows a Space can contain depends on the plan. Once the limit is reached, **New flow** shows a hint with the way to upgrade. Some steps in the list are also marked **Pro**: *Upgrade your plan to use this step.*
:::

## Switching on and off

Every Flow has a **switch**. While the Flow is switched off, it stays in place with all its steps but reacts to no event. The badge **Enabled** or **Disabled** shows whether a Flow is switched on.

You find the switch in two places:

* in the list under **Flows**, on every Flow
* in the open Flow, at the top next to its name

The menu of a Flow also offers **Enable** and **Disable**, next to **Rename** and **Delete**.

::: tip Switching off is the gentle brake
Before a larger [CSV import](/en/grids/csv-import) or when tidying up a [Kanban board](/en/ansichten/kanban), you don't need to rebuild the trigger. Switch the affected Flow off briefly and back on afterward.

Also useful when reworking a Flow that's in production: as long as it's off, no half-finished settings run against real data.
:::

The switch is operated by people with the **Admin** role and by the **Owner**. Anyone who may not change the Flow sees no switch in the list; in the open Flow it cannot be operated then.

ApptiveGrid also switches a Flow off itself when its runs fail repeatedly. → [Run history](/en/flows/durchlaufhistorie#error-notifications)

## When a Flow is the right tool

| Task | Better suited |
|---|---|
| Send a confirmation after every sign-up | **Flow** |
| Show a value from a linked entry | Column type [Use linked value](/en/referenz/spaltentypen) |
| Sum up values across linked entries | Column type [Calculate sum](/en/referenz/spaltentypen) |
| Show only certain entries | [Filter in a view](/en/ansichten/filtern-sortieren-gruppieren) |
| Report data to another system | **Flow** or [Webhook](/en/integrationen/webhooks) |
| Send an overview every Monday | **Flow** with the *Schedule* trigger |
| Model a multi-stage approval process | **Flow** with *Flow form page* |

::: tip A calculation is not a Flow
For derived values within an entry, the calculated column types are almost always the better choice: they belong to the entry itself and need no process of their own.

A Flow is worth it when something should **happen**, not when something should merely be **displayed**.
:::

## Next

* [Building your first Flow](/en/flows/ersten-flow-bauen)
* [Flow steps](/en/referenz/flow-schritte): all steps at a glance
* [Triggers](/en/flows/trigger)
* [Actions](/en/flows/aktionen)
* [Testing Flows](/en/flows/testen)
