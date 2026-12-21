---
url: https://docs.apptivegrid.de/en/grids/flow-button.md
description: >-
  Use a field of type "Button" to show a button on every entry that opens a form
  or a flow tied to the entry.
---

# Starting a flow via a button from an entry

With a button right on the entry, you kick off the next step where the data lives: an approval, a response, a guided process. Nobody has to look up the right link first.

The basis is a field of type **Button**. Every cell of this field holds a **link**: the share link of a form or the link that starts a flow. The cell displays it as a **button**. When someone clicks it, the target opens in a window and learns **which entry** the click came from.

An example: in a Grid of orders, every row has the button "Report shipment". A click opens the first page of a flow, you enter the tracking number there, and the flow updates exactly this order.

This distinguishes it from a simple [Web link field](/en/referenz/spaltentypen#weblink): a web link opens the stored address. The button additionally passes the reference to the entry.

## Requirement

A flow with the **Flow form** trigger. This trigger provides the link that opens the first page of the flow. As soon as someone submits the page, the flow starts.

→ [Triggers](/en/flows/trigger#show-page)

::: tip The link's name is the button's label
Give the link a descriptive name on the trigger, for example "Approve". The app explains: *The name is also the label of the button a page’s action button or an internal link field shows for this link.* A field of type **Button** shows the name in the same way. If the link has no name, the button reads *Untitled*.
:::

::: tip Also for forms
It works the same way with the [share link of a form](/en/formulare/formular-teilen). So the button isn't limited to flows.
:::

## Setting it up

1. Create a field of type **Button** in the Grid. The field dialog explains: *Each cell holds a form link or a flow trigger of this space. Click the button in a cell to run it with that row.*
2. In the desired row, click **Choose action…**.
3. Pick the link from the list. It is grouped into **Forms** and **Flows**.

The cell now shows a button with the name of the link. Each row can hold a different link, for example "Approve" for open cases and "Archive" for completed ones.

Only people who may edit the entry see **Choose action…**. For everyone else, a cell without a link stays empty.

::: tip Existing fields of type "Internal link"
A field of type **Internal link** in which a form link is selected also shows it as a button and passes the reference to the entry. Such fields keep working unchanged. For new buttons, the **Button** type is the direct way: it offers the form links and flows of the space to choose from.
:::

## What gets passed on click

ApptiveGrid opens the target in a window above the view and passes it two details about the row:

| Parameter | Content |
|---|---|
| `entityUri` | the address of the entry |
| `entityId` | the ID of the entry |

This lets the target, a flow or a form, refer to exactly this entry.

::: warning A reference to the entry, not prefilled values
`entityUri` and `entityId` identify the entry; they don't fill in any fields. If a form should already contain values, use [prefilled links](/en/formulare/vorausgefuellte-links).
:::

### As a QR code

In the [detail view](/en/grids/eintraege#in-the-detail-view) of the entry, the field also offers a QR code for such a link. This lets you open the target on a phone or print the code, for example as a sticker on a device. Under **Advanced settings**, **Pass the row** determines whether the code contains the **Row ID (entityId)** and the **Row address (entityUri)**.

## Typical applications

| Application | Flow |
|---|---|
| Kick off an approval process | An "Approve" button on the entry starts a flow that sets the status |
| Follow-up action for exactly this row | A flow processes, updates, or sends something related to the entry |
| Start a guided process tied to the record | The flow begins with a page that knows which entry it was called from |

## Also works in shared views

The button also appears in a [shared view](/en/ansichten/ansicht-teilen). This lets people without an ApptiveGrid account trigger an action for a specific entry, for example an external person confirming a request.

::: warning Whoever sees the button can click it
Before sharing, consider who should perform the action. If needed, add a safeguard to the flow or the form, for example a confirmation or a check in the process.
:::

## Next

* [Column types reference](/en/referenz/spaltentypen#button)
* [Triggers](/en/flows/trigger)
* [Sharing a form](/en/formulare/formular-teilen)
* [Linking Grids](/en/grids/verknuepfungen)
