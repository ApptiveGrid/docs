---
url: https://docs.apptivegrid.de/en/formulare/eintraege-bearbeiten.md
description: Let people change existing entries via a form, without access to the Space.
---

# Editing entries via form

Forms don't only create new entries. With an **edit link**, a form opens an **existing** entry so that someone can complete or correct it. The person needs no access to the Space for this: they see exactly the form and exactly this one entry.

## What it's good for

| Use case | Flow |
|---|---|
| **Requesting a correction** | You send a link, the person corrects their information |
| **Getting a yes or no** | The entry exists, only the status is missing |
| **Submitting documents later** | A file field gets filled in |
| **Having data confirmed** | Annual review of master data |
| **Feedback from a Flow** | A [Flow](/en/flows/aktionen) sends the link automatically |

::: tip One entry, one case
The change goes into the existing entry, and no second one is created. So every case stays in one place, even when the person improves their information several times.
:::

## Sharing an entry for editing

1. Open the menu of the entry and choose **Share entry**.
2. Under **New edit link**, choose the **Form** through which the entry should be edited.
3. Give the link a **Name**, for example `Update details`, and click **Create edit link**.

The dialog explains what such a link does:

> **Share entry**
> *An edit link opens a form with the values of this entry. Whoever submits it changes the entry.*

Under **Edit links** you then find the new link with the name of its form and the address for this entry. These actions are available for each link:

| Action | Effect |
|---|---|
| **Copy address** | put the address of this entry on the clipboard |
| **Open** | open the form with the values of the entry |
| **QR code** | show the address as a code to scan and download it |
| **Access** | set who may open the link |

::: tip One edit link for all entries
You create an edit link once per form. After that, every entry of the Grid gets its own address via **Share entry**. The application describes it like this: *Edit links get their address per entry: open an entry in the grid and choose “Share entry”.*

You can also create edit links on the form: via **Share** → **Create edit link**. → [Sharing a form](/en/formulare/formular-teilen)
:::

::: warning A form is required
If the Grid has no form, this appears: *This grid has no form yet. Create a form first, then share entries through it.*

Create a [form](/en/formulare/formular-erstellen) first, ideally one that contains exactly the fields that may be changed.
:::

You see **Share entry** when your role in the Space allows sharing entries. How many edit links are possible depends on your plan.

## From a Flow

The Flow step **Prefilled form link** generates the address of an entry automatically: it *creates a link to a form prefilled with a row*.

This lets you build feedback loops without manual work:

```
Trigger: Row updated              (Status = "Needs review")
   ↓
Prefilled form link               → generates the edit link
   ↓
Send email                        → sends it to the person
```

When the person submits the form, the trigger **Row changed via form** fires. Another Flow can then process the feedback.

→ [Triggers](/en/flows/trigger) · [Actions](/en/flows/aktionen)

## Preparing a form for editing

An editing form is often leaner than a data-entry form. Create a separate form for it and show only what may be changed:

| Goal | Setting on the field |
|---|---|
| Show a field without allowing changes | **Read-only** |
| Don't show a field at all | **Hidden**, or remove the field from the form |
| Protect existing files | **Only add attachments** |

About **Only add attachments** the application explains: *Files that are already in the field when the form opens (an edit link, a default value) cannot be removed; new ones can still be added.*

**Read-only** and **Hidden** depend on your plan. The notes in the application: *Read-only fields are available on the Plus plan and higher.* and *Hidden fields are available on the Plus plan and higher.*

→ [Configuring fields](/en/formulare/felder-konfigurieren)

## Security

::: warning The link opens exactly this entry
Whoever may open the address sees the values of the entry that the form shows and can change them. A new edit link is set to **Anyone**: *Anyone who has the link can open it.*

Treat the address accordingly:

* Send it only to the person concerned.
* Use **Access** to set who may open the link if the entry is confidential.
* Delete the link as soon as it's no longer needed.
  :::

**Access** opens the dialog **Who can open this link?** with the options **Anyone**, **Only signed-in users**, **Only collaborators of this space** and **Username and password**. → [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

You can also narrow the audience to groups of your organisation. → [Restricting links to groups](/en/zusammenarbeit/gruppen#restricting-links-to-groups)

::: tip Account check for confidential cases
With the form setting **Show an account check to signed-in people**, signed-in people see which account they are working with: *Someone who is signed in when opening a public link sees which account that is, and can confirm it or switch to another one before filling in the form.* On shared devices this makes sure everyone confirms under their own name.
:::

## Removing a link

You delete an edit link on the form via **Share** → **Delete link** or in the Space settings under **Links**. → [Overview of external links](/en/zusammenarbeit/externe-links)

An edit link applies to all entries whose addresses were generated through it. So delete it only when none of these addresses is needed any more.

::: tip Keeping an overview
Give edit links descriptive names, for example after their purpose. That way you see at a glance in the Space settings under **Links** what each link is for.
:::

## Next

* [Sharing a form](/en/formulare/formular-teilen)
* [Prefilled links](/en/formulare/vorausgefuellte-links)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
