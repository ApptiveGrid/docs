---
url: https://docs.apptivegrid.de/en/flows/aktionen.md
description: All the actions a Flow can perform in ApptiveGrid.
---

# Actions

**Actions** are the steps a Flow uses to get something done: add an entry, send an email, create a file, ask a person for input. A Flow can contain any number of actions, one after another or branched.

In the editor, **Add step** opens the step picker. Actions appear there in two groups:

| Group | Content |
|---|---|
| **Actions** | Steps that work with your entries, emails, links and pages |
| **Integrations** | Ready-made steps for other services and for files |

Use **Search steps** to find a step by name or description. You can also drag a step from the picker onto the canvas.

::: tip Steps marked "Pro"
Some integrations carry the **Pro** label in the step picker and depend on your plan. On other plans they stay visible. The application then shows the hint *Upgrade your plan to use this step.* They're marked accordingly below.
:::

***

![The step picker with the actions](/screenshots/en/flows/aktionen/aktionen-auswahl.webp)

## Working with your own data

### Add row {#create-entry}

> *Creates a new row*

Adds an entry to a grid. You set the field values to fixed values or take them from previous steps.

**Good for:** copying data from a form into a second grid, writing log entries, creating tasks.

::: warning Choose trigger and target grid deliberately
If an action writes to the same grid the Flow's trigger listens to, that is a new event in that grid. Write to a different grid or narrow the trigger down so the Flow only starts when you want it to.
:::

### Update row

> *Updates a row with new values*

Changes fields of an existing entry, usually the entry from the trigger.

**Good for:** setting a status, recording a processing time, writing results back.

The step only writes the fields you give a value for:

| In the step | Effect on the entry |
|---|---|
| Field stays empty | The current value is kept |
| Field holds a value | The value is written |
| Field holds **No value (empties the field)** | The field is emptied |

You find *No value (empties the field)* in the variable picker under **Globals**. → [Data between steps](/en/flows/daten-zwischen-schritten)

### List rows of a grid

> *Loads the rows of a grid, optionally filtered*

Brings a grid's entries into the Flow as a list. Under **Filter** you narrow down which entries are loaded, and keep the selection with **Save filter**. A value from a previous step also works as the value to compare with.

The step delivers two values: **Rows found** and **Number of rows found**.

**Good for:** batch evaluations, mail merges, regular reports.

::: tip Almost always combined with "For each item"
A list alone runs the following steps only once. Only the helper [For each item](/en/flows/router-und-parallel#for-each-item) runs them for each entry individually.
:::

### Load a row

> *Loads one row by its id or link; nothing when it no longer exists*

Brings exactly one entry with its current values into the Flow. This way the following steps work with the entry a previous step points to, even if it sits in another grid.

**Example:** A complaint comes in through a webhook and names the id of the order concerned. The step loads the order from the orders grid, and the following email names the customer and delivery date from it.

| Setting | Meaning |
|---|---|
| Grid | Optional. Needed when you only give an entry's id. With a grid chosen, the variable picker shows the fields of the loaded entry with their names. |
| Entry | Required. The id or link of the entry, or a whole entry from a previous step, inserted with **Insert a variable**. |

The step delivers the loaded entry with its fields. If the entry no longer exists, it delivers no entry. With a [Branch](/en/flows/router-und-parallel) after it you handle this case separately, for example with a message to the team.

**Good for:** loading linked data, checking an entry's current state later in the process, matching webhook data to an entry.

### Delete rows

Cleans up entries automatically. You pass one entry to the step. To delete several entries, place the step inside the [For each item](/en/flows/router-und-parallel#for-each-item) helper, which runs it once per entry.

**Example:** A Flow with the **Schedule** trigger uses [List rows of a grid](#list-rows-of-a-grid) every Monday to load all appointments whose date has passed. *For each item* walks through the list, and **Delete rows** removes the current appointment each time.

| Setting | Meaning |
|---|---|
| Grid | Optional. Needed when you only give an id. With a grid chosen, the entry must belong to that grid. |
| Entries | Required. The entry to delete, inserted with **Insert a variable**: for example the entry from the trigger or the current item of a loop. |

The step delivers the id of the deleted entry. An entry that no longer exists is skipped.

**Good for:** removing expired entries, cleaning up completed cases, resetting test data.

::: danger Deletion is permanent
Deleted entries cannot be restored, not even through the [version history](/en/grids/versionsverlauf). This also applies to test runs with **Test flow**. So check the list step's filter first: let the Flow run without **Delete rows** at first and look in the [run history](/en/flows/durchlaufhistorie) at which entries the list step finds. Test with test records.
:::

***

## Communicating outward

### Send email

> *Sends an email*

You compose recipient, subject and body freely, from fixed text and values from previous steps.

**Good for:** confirmations, notifications, reminders, forwarding.

### HTTP request

> *Sends any HTTP request*

The general-purpose action for anything without a ready-made integration. You specify address, method, headers and body yourself.

**Good for:** your own systems, tools with an open API, automation services.

### Slack · MS Teams · Firebase Cloud Messaging

Ready-made steps for sending a message:

| Step | Description in the interface |
|---|---|
| **Slack** | *Sends a message to a Slack webhook* |
| **Microsoft Teams** | *Sends a message to a Teams webhook* |
| **Firebase Cloud Messaging** | *Sends a push notification via Firebase* |

### HubSpot

> *Adds a contact to HubSpot*

### Magenta Business SMS · Verify · Verify check (**Pro**)

Send SMS and confirm phone numbers by SMS code:

| Step | Description in the interface |
|---|---|
| **Magenta Business SMS** | *Sends an SMS* |
| **Magenta Business Verify** | *Sends an SMS verification code* |
| **Magenta Business Verify check** | *Checks the SMS code* |

**Good for:** confirming a phone number, appointment reminders by SMS.

### ApptiveTeams Push

> *Sends a push notification to the ApptiveTeams app*

::: warning These services require their own credentials
For Slack, Microsoft Teams, Firebase, HubSpot, Magenta Business, DATEV and the document analyzer you need your **own account** with the respective provider. You enter the credentials in the step itself: a webhook address for Slack and Microsoft Teams, the provider's key or token for the other services.

Get these **before** you build the Flow. → [Integrations overview](/en/integrationen/ueberblick)
:::

***

## Generating files and content

### QR code

> *Creates a QR code*

Generates a QR code from a text you pass in.

### PDF to text (**Pro**)

> *Reads the text of a PDF*

**Good for:** processing incoming invoices or forms automatically.

### URL to PDF (**Pro**)

> *Saves a page as a PDF*

Generates a PDF from a web address.

::: tip Generating receipts and confirmations
Combined with a published [page](/en/seiten/was-sind-seiten), this gives you confirmations and receipts as PDFs: open the page with the entry data, convert it to a PDF, send it by email.
:::

### CSV parser

> *Reads a CSV file from a URL*

Reads a CSV file from an address and makes its rows available in the Flow. You set delimiter, header row and encoding in the step.

### Speech to text (**Pro**)

> *Transcribes an audio file*

Turns an audio recording into text, for example from a voice recording in a form.

### Document analyzer (**Pro**)

> *Reads a document with AI*

Evaluates a document, for example an invoice, a receipt or a business card. You choose the kind of document in the step.

### Calendar event

> *Creates a calendar event*

Creates a calendar event from title, description, location, start and end. Attendees can be added.

### DATEV payroll (**Pro**)

> *Creates a DATEV import file*

Generates an import file for DATEV payroll from an entry.

::: warning Credentials required
This step requires the credentials of your DATEV access. Have them ready and treat them confidentially.
:::

***

## Working with AI

### OpenAI (**Pro**)

> *Asks a chat model*

Sends a request to a chat model and passes the answer on to the following steps. You enter the request and, if you like, additional instructions for the model.

**Good for:** summarizing text, classifying feedback, drafting replies.

::: tip No account of your own needed
You enter no credentials for this step. It's ready to use as soon as your plan includes it.
:::

::: danger Check what data you're passing in
The content of a request leaves ApptiveGrid and is sent to an external service. Don't pass in personal or confidential data without a prior data protection review.
:::

***

## Running your own code

### JavaScript

> *Runs a script*

Runs your own code when none of the ready-made actions fits. The **Script** field starts with a template:

```javascript
// Output of the previous step
const data = input

data.status = 'processed'

return data
```

* `input` holds the output of the previous step, `return` passes the result on.
* A value from the variable picker is declared as a variable at the cursor.
* The script is saved as soon as you leave the editor.
* **Restore previous version** brings back the last saved state.

**Good for:** converting values, reshaping lists, bringing data into the format another system expects.

***

## Interacting with people

### Flow form page

> *Shows a page for someone to fill in or read*

Shows a [page](/en/seiten/was-sind-seiten) to a person. The run waits at this point and goes on as soon as the page has been submitted.

**Good for:** approvals, follow-up questions, multi-step data capture.

| Setting | Meaning |
|---|---|
| **Page** | *The page people see when this step is reached.* **New page** creates one, **Edit page** lets you design the chosen page. |
| **Show as form** | *People fill in the page and continue the flow with the button.* |
| **Button text** | Text of the button that submits the page |
| **Prefill** | *Values the inputs of the page start with. They can contain expressions.* |

→ [Pages in Flows](/en/flows/seiten-in-flows)

### Create link to page

> *Creates a link to a page in the flow*

Creates a link to the page the run waits at later. You send this link by email, for example, so someone opens the page whenever it suits them.

Under **Linked step**, at *Opens the page of*, you choose the flow form page the link should open. You can pick from the flow form pages the run reaches **after** this step.

::: tip The way to processes that span several days
*Create link to page* combined with *Send email* also works when the person doesn't have time until tomorrow: they receive the link and open it whenever it suits them.
:::

### Prefilled form link

> *Creates a link to a form prefilled with a row*

Creates a link to a form that opens an entry already prefilled for editing.

**Good for:** correction requests, acceptances and rejections, data maintenance by external parties.

***

## Nothing that fits?

With **HTTP request** you can connect most services that have an open API. For reshaping data in between, use the **JavaScript** step.

## Next

* [Flow steps](/en/referenz/flow-schritte): quick reference for all steps
* [Branch, For each item and Wait](/en/flows/router-und-parallel)
* [Data between steps](/en/flows/daten-zwischen-schritten)
* [Testing Flows](/en/flows/testen)
* [Integrations overview](/en/integrationen/ueberblick)
