---
url: https://docs.apptivegrid.de/en/referenz/flow-schritte.md
description: All triggers, actions, integrations, and helpers of a Flow at a glance.
---

# Flow Steps: Reference

All the steps the Flow editor's step picker offers, with name and description from the interface. The order follows the groups of the step picker: **Triggers**, **Actions**, **Helpers** and **Integrations**.

**Pro** marks steps that depend on your plan. On other plans they stay visible, with the hint *Upgrade your plan to use this step.*

***

## Triggers

A Flow has exactly one. → [Triggers](/en/flows/trigger)

| Trigger | Description in the interface | Setting |
|---|---|---|
| **New row** | *A new row was added* | Grid |
| **Row updated** | *An existing row was changed* | Grid, optionally a condition |
| **New row via form** | *A form added a new row* | Grid and form |
| **Row changed via form** | *A form changed an existing row* | Grid and form |
| **Webhook** | *Started by an external request* | The trigger shows the **Request URL** |
| **Flow form** | *Starts the flow with a page* | Page in the following *Flow form page* step |
| **Schedule** | *Starts the flow at set times.* | Times |

***

## Actions

### Working with your own data

| Action | Description in the interface |
|---|---|
| **Add row** | *Creates a new row* |
| **Update row** | *Updates a row with new values* |
| **List rows of a grid** | *Loads the rows of a grid, optionally filtered* |
| **Load a row** | *Loads one row by its id or link; nothing when it no longer exists* |
| **Delete rows** | *Deletes one row or several by id or link; rows that no longer exist are skipped* |

### Communication

| Action | Description in the interface |
|---|---|
| **Send email** | *Sends an email* |
| **HTTP request** | *Sends any HTTP request* |

### Interacting with people

| Action | Description in the interface |
|---|---|
| **Flow form page** | *Shows a page for someone to fill in or read* |
| **Create link to page** | *Creates a link to a page in the flow* |
| **Prefilled form link** | *Creates a link to a form prefilled with a row* |

→ [Actions](/en/flows/aktionen) · [Pages in Flows](/en/flows/seiten-in-flows)

***

## Helpers

| Helper | Description in the interface | Setting |
|---|---|---|
| **Branch** | *Follows exactly one path, depending on a condition* | Condition on the if branch |
| **Multiple branches** | *Follows every path whose condition holds* | Condition per exit |
| **For each item** | *Runs the following steps for each item of a list* | List |
| **Join iterations** | *Waits for all iterations, then continues the flow* | – |
| **End** | *Ends the flow* | – |

→ [Branch, For each item and Wait](/en/flows/router-und-parallel)

### Operators in conditions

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

You join several conditions with **All conditions must match** or **Any condition may match**, in groups if you like.

***

## Integrations

### Messages

| Integration | Description in the interface | Pro | Own credentials |
|---|---|:---:|:---:|
| **Slack** | *Sends a message to a Slack webhook* | – | yes |
| **Microsoft Teams** | *Sends a message to a Teams webhook* | – | yes |
| **Firebase Cloud Messaging** | *Sends a push notification via Firebase* | – | yes |
| **ApptiveTeams Push** | *Sends a push notification to the ApptiveTeams app* | – | – |
| **Magenta Business SMS** | *Sends an SMS* | **yes** | yes |
| **Magenta Business Verify** | *Sends an SMS verification code* | **yes** | yes |
| **Magenta Business Verify check** | *Checks the SMS code* | **yes** | yes |

### Files and content

| Integration | Description in the interface | Pro | Own credentials |
|---|---|:---:|:---:|
| **QR code** | *Creates a QR code* | – | – |
| **PDF to text** | *Reads the text of a PDF* | **yes** | – |
| **URL to PDF** | *Saves a page as a PDF* | **yes** | – |
| **CSV parser** | *Reads a CSV file from a URL* | – | – |
| **Speech to text** | *Transcribes an audio file* | **yes** | – |
| **Document analyzer** | *Reads a document with AI* | **yes** | yes |
| **Calendar event** | *Creates a calendar event* | – | – |

### Other services

| Integration | Description in the interface | Pro | Own credentials |
|---|---|:---:|:---:|
| **HubSpot** | *Adds a contact to HubSpot* | – | yes |
| **DATEV payroll** | *Creates a DATEV import file* | **yes** | yes |
| **OpenAI** | *Asks a chat model* | **yes** | – |

### Process and code

| Integration | Description in the interface | Pro |
|---|---|:---:|
| **Wait** | *Pauses the flow for a set time* | – |
| **JavaScript** | *Runs a script* | – |

"Own credentials" means: you need your own account with the respective provider and enter its credentials in the step. → [Integrations overview](/en/integrationen/ueberblick)

***

## Steps from older Flows

Older Flows may contain the step **List rows of a view** (*Loads the rows of a view*). It keeps working and can be edited. For new steps, the step picker offers **List rows of a grid**.

***

## Good to know

| Goal | How to get there |
|---|---|
| React to deleted entries | Set a status field instead of deleting the entry, and react to *Row updated* |
| Join the branches of a **Branch** step again | Run each branch to its own end. *Join iterations* closes the region of *For each item*. |

## Next

* [What is a Flow](/en/flows/was-ist-ein-flow)
* [Triggers](/en/flows/trigger)
* [Actions](/en/flows/aktionen)
