---
url: https://docs.apptivegrid.de/en/integrationen/ueberblick.md
description: The four ways to connect ApptiveGrid with other systems.
---

# Integrations at a glance

ApptiveGrid works together with the systems you already use: a new order shows up as a message in the team chat, a contact is created in the CRM, the inventory system learns about every change. There are four ways to do that.

| Way | Direction | Set up in |
|---|---|---|
| **Integration steps in a Flow** | ApptiveGrid → other system | [Flow editor](/en/flows/aktionen) |
| **Webhooks** | ApptiveGrid → other system | [Space settings](/en/integrationen/webhooks) |
| **Webhook trigger** | other system → ApptiveGrid | [Flow editor](/en/flows/webhook-trigger) |
| **Programming interface (API)** | both directions | [API credentials](/en/integrationen/api-zugangsdaten) |

***

## Which way for what

| Goal | Way |
|---|---|
| Send a message to Slack or Microsoft Teams | **Integration step** |
| Create a contact in HubSpot | **Integration step** |
| Call any system | **HTTP request** step |
| Tell another system about changes | **Webhook** |
| Start a Flow from outside | **Webhook trigger** |
| Your own application that reads and writes data | **API** |

::: tip First check whether a Flow is enough
For most connections, a Flow with a ready-made integration step or the **HTTP request** step is enough, without any code of your own. The API pays off when your own application works with ApptiveGrid permanently.
:::

***

## Integration steps in a Flow

In the Flow editor, the ready-made steps are listed under **Add a step** in the **Integrations** section. Each step says in one line what it does.

| Step | What it does |
|---|---|
| **Slack** | *Sends a message to a Slack webhook* |
| **Microsoft Teams** | *Sends a message to a Teams webhook* |
| **Firebase Cloud Messaging** | *Sends a push notification via Firebase* |
| **ApptiveTeams Push** | *Sends a push notification to the ApptiveTeams app* |
| **HubSpot** | *Adds a contact to HubSpot* |
| **Magenta Business SMS** | *Sends an SMS* |
| **Magenta Business Verify** · **Magenta Business Verify check** | *Sends an SMS verification code* · *Checks the SMS code* |
| **DATEV payroll** | *Creates a DATEV import file* |
| **OpenAI** | *Asks a chat model* |
| **Document analyzer** | *Reads a document with AI* |
| **PDF to text** | *Reads the text of a PDF* |
| **URL to PDF** | *Saves a page as a PDF* |
| **Speech to text** | *Transcribes an audio file* |
| **CSV parser** | *Reads a CSV file from a URL* |
| **QR code** | *Creates a QR code* |
| **Calendar event** | *Creates a calendar event* |
| **Wait** | *Pauses the flow for a set time* |
| **JavaScript** | *Runs a script* |

::: tip Depends on your plan
Some steps carry the **Pro** label in the picker. The application points this out: *Upgrade your plan to use this step.*
:::

→ [Actions](/en/flows/aktionen)

***

## Credentials for integration steps

The steps differ in whether you need your own account with the respective service.

### With your own credentials

For these steps you enter details from your account with the respective service in the step's settings:

| Step | You need |
|---|---|
| **Slack** | the webhook address of your Slack channel |
| **Microsoft Teams** | the webhook address of your Teams channel |
| **Firebase Cloud Messaging** | the key of your Firebase project |
| **HubSpot** | an access token of your HubSpot account |
| **Magenta Business SMS** · **Magenta Business Verify** | the credentials of your contract |
| **DATEV payroll** | your DATEV credentials |
| **Document analyzer** | your own key for the service |

::: tip Get the credentials before you build
Clarify early who in your organization issues the Slack webhook or the HubSpot token. Then the Flow is ready to use on the day you build it.
:::

::: warning Credentials are part of the Flow
The keys you enter belong to the step's settings. Create Flows with credentials in a Space whose membership you deliberately keep small, and use keys with restricted permissions wherever possible.
:::

### Without your own credentials

You use all other steps in the list above without your own account with another service. That includes **OpenAI**: you choose a model and enter your question, optionally with an instruction.

::: warning Check which data you pass along
What you hand to a step such as **OpenAI**, **Document analyzer** or **Speech to text** is sent to the respective service for processing. Pass along personal or confidential data only after a data protection review.
:::

***

## When no ready-made step fits

The **HTTP request** step calls any system. The application describes it like this: *Sends any HTTP request*. You decide where the request goes, with which method, which headers and which content. In all of these you can insert values from earlier steps.

::: tip The way to almost any service
Anything with an open interface can be connected this way. That includes automation platforms that in turn reach many more services.
:::

→ [Data between steps](/en/flows/daten-zwischen-schritten)

## Next

* [Actions](/en/flows/aktionen): all steps in detail
* [Webhooks](/en/integrationen/webhooks)
* [API credentials](/en/integrationen/api-zugangsdaten)
