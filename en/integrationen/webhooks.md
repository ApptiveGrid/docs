---
url: https://docs.apptivegrid.de/en/integrationen/webhooks.md
description: Automatically notify other systems about changes in a Grid.
---

# Webhooks

With a **webhook**, another system learns right away when something happens in a Grid: the inventory system receives every new order, the ticket system every status change, without anyone transferring data by hand.

The application describes it like this:

> *A webhook calls a URL when something happens in a grid of this space.*

::: tip Two directions, two places
| Direction | Set up in |
|---|---|
| **ApptiveGrid → other system** | Space settings, **Webhooks** tab: this page |
| **Other system → ApptiveGrid** | [Flow trigger *Webhook*](/en/flows/webhook-trigger) |

Both are called "webhook", but they work in opposite directions.
:::

## Creating a webhook

1. Open the [Space settings](/en/spaces/einstellungen) and there the **Webhooks** tab.
2. Click **Add webhook**.
3. Enter a **Name**. The field asks: *What this webhook is for*.
4. Choose the **Event** and the **Grid**. For the form events, also choose the **Form**.
5. Under **URL**, enter the address of the target system. It starts with `http://` or `https://`.
6. Confirm with **Add webhook**.

The list shows every webhook with its name, event, Grid and URL. Below are the actions:

| Action | Effect |
|---|---|
| **Edit** | Opens the webhook with all its details for changing |
| **Test** | Triggers a test call. The application confirms with *Test sent* |
| **Delete** | Removes the webhook. The application points out: *The URL stops being called.* |

::: tip Name them descriptively
Name webhooks after target and purpose, for example "Inventory: new order". That keeps the list clear even with several webhooks.
:::

![The Add webhook dialog with name, event, grid and URL](/screenshots/en/integrationen/webhooks/webhooks.webp)

## Events

| Event | The webhook calls the URL when | Also choose |
|---|---|---|
| **Row added** | an entry is created in the Grid | Grid |
| **Row updated** | an entry of the Grid is changed | Grid, optionally a condition |
| **Row deleted** | an entry of the Grid is deleted | Grid |
| **Form submitted (new row)** | a form creates a new entry | Grid, form |
| **Form submitted (row edited)** | a form changes an existing entry | Grid, form, optionally a condition |

For the form events, the selection shows the forms of the chosen Grid.

If an older webhook carries an event that is marked *deprecated* in the selection, choose one of the events from the table when you revise it.

## Firing only on certain changes

For **Row updated** and **Form submitted (row edited)** you narrow the webhook down to one field with a **Condition**:

> *Only fire when this field changes. Leave it on any field to fire on every update.*

| Setting | Choice |
|---|---|
| **When this field has changed** | **Any field** or a field of the Grid |
| **From** | the value before the change, **Any value** or **No value** |
| **To** | the value after the change, **Any value** or **No value** |

**Example:** The target system should only learn when an order has been shipped. Choose the *Status* field and the value *Shipped* under **To**. Other changes to the order then do not fire the webhook.

Choose the Grid first, then its fields are available. If you change the event or the Grid, set the condition again.

A condition that was set up elsewhere and goes beyond this selection is shown in the dialog with the note *This condition was set up elsewhere and is kept as it is.* **Remove condition** takes it back.

## Webhook or Flow?

Both react to events in a Grid. The difference:

| | Webhook | [Flow](/en/flows/was-ist-ein-flow) |
|---|---|---|
| Purpose | inform another system | do something |
| Logic | a condition on one field | conditions, branches, multiple steps |
| Recipient | one URL | any number of actions |
| Tracing | test call via **Test** | every run with its steps |

::: tip How to choose
A webhook is the direct way when a system should simply hear about every change, or every change of a certain field.

If you want to **enrich** data first, **filter** by several criteria or trigger **several things**, build a Flow. There the **HTTP request** step calls the other system, with any logic before it. Afterwards you see every run in the [run history](/en/flows/durchlaufhistorie).
:::

## Depends on your plan

::: tip Number per Space
How many webhooks a Space can have depends on your plan. Once the number is reached, the application shows a note at the **Add webhook** button with the link **Upgrade plan**.
:::

## Security

::: warning The target URL receives data from your Space
The webhook transmits data to the address you entered. Check:

* Is the address correct and current?
* Is it transmitted over HTTPS?
* Is the recipient allowed to receive this data?

For personal data, this needs a data protection review.
:::

::: tip Remove webhooks you no longer need
Go through the list from time to time, especially after switching systems, and delete webhooks whose target system is no longer in operation.
:::

## Next

* [Overview](/en/integrationen/ueberblick)
* [Starting a Flow via webhook](/en/flows/webhook-trigger)
* [Actions](/en/flows/aktionen)
* [Space settings](/en/spaces/einstellungen)
