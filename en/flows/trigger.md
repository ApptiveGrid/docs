---
url: https://docs.apptivegrid.de/en/flows/trigger.md
description: The seven triggers of a Flow in ApptiveGrid and when each one fits.
---

# Trigger

The **trigger** is the event that starts a Flow: a new sign-up, a changed status, a request from another system or a set time. Every Flow has exactly one.

In a new Flow you choose it with **Add step**, in the **Triggers** group. After that you set it up in the step's settings. There you can also change it later, using the **Event** field.

::: warning The trigger is the most important decision
It determines not just *when* the Flow runs, but also *which data* is available to every step that follows. After changing it, check the following steps, because they use its data.
:::

## The seven triggers

| Trigger | Description in the interface |
|---|---|
| **New row** | *A new row was added* |
| **Row updated** | *An existing row was changed* |
| **New row via form** | *A form added a new row* |
| **Row changed via form** | *A form changed an existing row* |
| **Webhook** | *Started by an external request* |
| **Flow form** | *Starts the flow with a page* |
| **Schedule** | *Starts the flow at set times.* |

***

![Choosing the trigger as the first step of a Flow](/screenshots/en/flows/trigger/ausloeser-waehlen.webp)

## New row {#new-entry}

Starts as soon as an entry is created in the chosen Grid.

**Setup:** choose the **Grid**. If you have several Spaces, choose the **Space** first: the trigger can also listen to a Grid of another Space.

**Suited for:** anything that should happen for every new record of a Grid, such as a message to the team for every new order.

::: tip Before a larger import
Before a larger [CSV import](/en/grids/csv-import), check which Flows are attached to the Grid and switch them [off](/en/flows/was-ist-ein-flow#switching-on-and-off) for a moment if needed. That way only the notifications you really want go out.
:::

***

## Row updated {#entry-was-changed}

Starts when an existing entry of the chosen Grid is changed.

**Setup:** choose the **Grid** and define under **Condition** which change counts:

| Field | Meaning |
|---|---|
| **When this field has changed** | the field the Flow watches. With *Any field* it starts on every change. |
| **From** | the value before the change, or *Any value* |
| **To** | the value after the change, or *Any value* |

**Save condition** puts the setting into effect.

This way a Flow starts, for example, exactly when `Status` changes from `Open` to `Done`.

::: tip Choose a field
With *Any field* the Flow starts on every change to every field, even a corrected spelling in the name field. If it only watches the field that actually matters, say `Status`, the runs stay easy to follow.
:::

### Which fields work as a condition

| Field type | As a condition |
|---|---|
| Text, Number, Date, Single select, Currency, Checkmark and more | with a value comparison using *From* and *To* |
| Files, Address, Geolocation, Signature, Internal link, Button | with *Any value* or *No value* |
| Use linked value, Calculate sum, Formula, Created by, Created at | are not offered in the field list |

::: tip Reacting to a calculated result
Fields of type *Use linked value*, *Calculate sum* and *Formula* result from other fields. As the condition, choose the field the result comes from.
:::

***

## New row via form {#entry-via-form}

Starts when a specific **form** creates a new entry.

**Setup:** choose the **Grid** and the **Form**.

**Difference from "New row":** this trigger belongs to one form, not to the whole Grid. It reacts only to entries created through the chosen form.

::: tip The usual trigger for sign-ups
For confirmation e-mails, notifications, and approval processes, this is almost always the right trigger. It's more precise than *New row* because it is limited to one form.
:::

***

## Row changed via form {#entry-changed-via-form}

Same as above, but for forms that edit an **existing** entry. Here too you can define under **Condition** that only the change of a certain field counts.

**Suited for:** responses to a [prefilled form link](/en/formulare/vorausgefuellte-links), such as an acceptance or a decline.

***

## Webhook

Starts when another system sends a request. This lets you connect ApptiveGrid to any other tool: the shop, the booking system, a script of your own.

As soon as you choose the trigger, its link is created. In the step's settings you find:

| Element | Purpose |
|---|---|
| **Link name** | a name under which you find the link again |
| **Request URL** | the address: *Requests to this URL start the flow.* |
| **Copy URL** | copies the address to the clipboard |
| **Access** | defines who may use the link |

The other system sends its data in JSON format with a POST request to the Request URL. The data is available to the following steps.

::: warning The Request URL is an access point
Anyone who knows the URL can start the Flow. Pass it only to the system that should start the Flow, and restrict the link with **Access** if needed. → [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

You can see all links of a Space under [External links at a glance](/en/zusammenarbeit/externe-links).
:::

→ [Starting a Flow via webhook](/en/flows/webhook-trigger)

***

## Flow form {#show-page}

Starts when someone fills in and submits the first **page** of the Flow. This is how a Flow begins with an input form instead of a data event.

Choosing this trigger adds the step **Flow form page** to the Flow. In it you define which page appears. The trigger's settings explain:

> *Share this link to open the first page of the flow. The flow starts as soon as someone submits that page.*

There you find:

| Element | Purpose |
|---|---|
| **Link name** | the name of the link. It is also the label of the button that an action button on a page or a field of type "Button" or "Internal link" shows for this link. |
| **Link to the page** | the address of the first page, with **Copy link** and **Open page** |
| **QR code** | the link as a QR code |
| **Access** | defines who may open the page → [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken) |

The application names three ways to share the link: *as a QR code that people can scan*, *on your website or intranet*, *in an email or a chat message*.

**Suited for:** guided processes that begin with an input form, such as incident reports, orders or multi-stage applications.

::: tip Trigger and action
The **trigger** *Flow form* starts a Flow with a page. The **action** *Flow form page* shows a page in the middle of a Flow for someone to fill in or read. → [Actions](/en/flows/aktionen)
:::

***

## Schedule

Starts the Flow **at set times** — without anyone entering something or another system kicking it off. This covers recurring tasks: the daily overview by e-mail, the weekly reminder about open items, the month-end routine.

In the trigger, choose **Set schedule**. The dialog asks *When should the flow run?* and offers presets:

| Preset | Runs |
|---|---|
| **Daily** | every day at the chosen time |
| **Workdays** | on workdays at the chosen time |
| **Weekly** | on the chosen days of the week |
| **Monthly** | on one day of the month, including the last |
| **Hourly** | at a fixed interval through the day |
| **Custom rhythm** | at an interval you define yourself |

Under **The next runs** you see, before saving, when the Flow would actually start. **Apply schedule** puts the setting into effect; the trigger then shows *Next run* with the upcoming time. Use **Edit schedule** to change it.

::: tip Hourly and custom rhythms depend on your plan

> *Hourly and custom rhythms are available on the Pro plan and higher.*
> :::

::: warning The Flow must be switched on
A schedule only starts a Flow that is switched on. Otherwise the trigger reports:

> *The flow is switched off. Runs are skipped until you switch it on.*
> :::

A Flow with a schedule starts without an entry and without data handed in. It loads the data it should work with in its own steps. → [Actions](/en/flows/aktionen)

***

## Changing or deleting the trigger

You choose a different trigger in the step's settings, using **Event**. The triggers for rows and forms as well as the schedule can also be removed there with **Delete trigger**. The application asks first:

> *The flow no longer starts on its own until you choose a new trigger.*

## Which trigger fits?

| Goal | Trigger |
|---|---|
| React to sign-ups through a specific form | **New row via form** |
| React to every new record of a Grid | **New row** |
| React to a status change | **Row updated** with a condition |
| Connect to another system | **Webhook** |
| Process with an input form at the start | **Flow form** |
| Recurring task at set times | **Schedule** |
| Response to a link you sent out | **Row changed via form** |

## Next

* [Actions](/en/flows/aktionen)
* [Data between steps](/en/flows/daten-zwischen-schritten)
* [Testing Flows](/en/flows/testen)
* [Starting a Flow with a button from an entry](/en/grids/flow-button)
