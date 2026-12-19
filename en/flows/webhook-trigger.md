---
url: https://docs.apptivegrid.de/en/flows/webhook-trigger.md
description: Trigger a Flow from another system.
---

# Starting a Flow via webhook

The **Webhook** trigger starts a Flow when another system sends a request. This lets you connect ApptiveGrid to any other tool: an order in the shop creates an entry, an alert from monitoring notifies the team.

::: tip Don't confuse this with outgoing webhooks
| Direction | Where it's set up |
|---|---|
| **Other system → ApptiveGrid** | Flow trigger *Webhook*, this page |
| **ApptiveGrid → other system** | [Webhooks](/en/integrationen/webhooks) in the Space settings |
:::

## Setting it up

1. Create a new Flow.
2. Click **Add step** and choose **Webhook** in the **Triggers** group: *Started by an external request*.
3. Select the step. Its settings show the address.

| Element | Purpose |
|---|---|
| **Link name** | a name under which you find the link again |
| **Request URL** | the address of the Flow |
| **Copy URL** | copies the address to the clipboard |
| **Access** | defines who may use the link |

Below it you find the hint: *Requests to this URL start the flow.*

## Passing data along

The other system sends its data in JSON format with a POST request to the Request URL, for example:

```json
{
  "orderNumber": "B-1042",
  "customer": "Sample Ltd",
  "amount": 129.5
}
```

The data you pass is available to all following steps. → [Data between steps](/en/flows/daten-zwischen-schritten)

## Registering it in another system

Copy the address with **Copy URL** and enter it wherever a service asks for a "webhook URL": form services, shop systems, payment providers, automation platforms, monitoring tools. The Flow then starts every time the service fires the webhook.

For this the Flow has to be [switched on](/en/flows/was-ist-ein-flow#switching-on-and-off).

## Testing

At the bottom of the canvas you find the **Test flow** button. The arrow next to it opens further options:

| Entry | Description in the interface |
|---|---|
| **Test now** | *Starts the flow right away, without data.* |
| **Run with payload…** | *Send your own example data.* |
| **Run again** | *With the data of the last run.* |

For **Run with payload…**, enter an example under **JSON payload** and click **Send test request**. The payload is a JSON object or a list of objects.

::: tip Test with real data
As the example, use as closely as possible what the other system actually sends. Many services show a sample in their interface. Copy it here, then the following steps match the real structure from the start.
:::

→ [Testing Flows](/en/flows/testen)

## Access and security

::: warning The Request URL is an access point
Anyone who knows the address can start the Flow. Handle it like a key:

* store it only in the target system
* don't put it in chats, on slides or in publicly visible files
  :::

With **Access** you define who may use the link. The dialog *Who can open this link?* offers **Anyone**, **Only signed-in users**, **Only collaborators of this space** and **Username and password**. The chosen setting then appears as a badge next to the button. → [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

::: tip Consider what the Flow does
A Flow that creates entries or sends e-mails does so on every call. Check the [Runs](/en/flows/durchlaufhistorie) tab regularly to see whether the number of runs matches what you expect.
:::

All links of a Space are listed under [External links at a glance](/en/zusammenarbeit/externe-links). The type there is called **Flow triggers**.

::: tip Tidy up webhooks you no longer need
Go through the links overview regularly. When a connected system is shut down, switch the related Flow off or delete it.
:::

## Typical uses

| Use case | Flow |
|---|---|
| Pick up an order from a shop | Shop calls the webhook, Flow creates an entry |
| Process a form of another service | Service calls the webhook, Flow distributes the data |
| Incident report from a monitoring system | System calls the webhook, Flow notifies and logs |
| Import from another system | Script calls the webhook with data |

::: tip Running regularly? Use the schedule
If a Flow should run "every day at 8am", you need neither a webhook nor an external system: the **Schedule** trigger starts it at set times. → [Triggers: Schedule](/en/flows/trigger#schedule)
:::

## Next

* [Triggers](/en/flows/trigger)
* [Data between steps](/en/flows/daten-zwischen-schritten)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [External links at a glance](/en/zusammenarbeit/externe-links)
