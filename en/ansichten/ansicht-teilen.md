---
url: https://docs.apptivegrid.de/en/ansichten/ansicht-teilen.md
description: >-
  Share a view through links, pass it on as a QR code, embed it in a website and
  decide who has access.
---

# Sharing a view

With a link you show a view to people who have no ApptiveGrid account as well: the customer the status of their orders, the club the occupancy plan, the website a list of open positions. Visitors see the view read-only and always with the current data.

## Creating a link

Click **Share** above the view. Under **Share this view** you read what a link does:

> *Anyone with a link sees the rows of this view, read-only, without signing in. Visitors only see what this view shows.*

**New link** creates a link. A view can have several links, for example one per customer or channel. With the pencil you give each link its own name. This way each link can be restricted and deleted on its own.

These actions are available for each link:

| Action | Effect |
|---|---|
| **Access** | decide who may open the link |
| **Copy link** | put the address on the clipboard |
| **QR code** | show the link as a code to scan |
| **Embed** | create code for your own website |
| **Open view** | open the shared view the way visitors see it |
| **Delete link** | remove the link |

You see the **Share** button when your role in the Space allows creating links.

::: warning Decide on access before distributing
A new link is set to **Anyone**: *Anyone who has the link can open it.* If it is forwarded, it works there too.

So decide **before** distributing who may open the link. → [Restricting access](#restricting-access)
:::

![The dialog for sharing a view, with a link and its actions](/screenshots/en/ansichten/ansicht-teilen/ansicht-teilen.webp)

## What recipients see

**Exactly what the view shows**, in the view type of the view: with its saved filter, its sorting and the shown fields. The shared view is read-only.

In it, visitors can:

* open an entry and read its fields,
* look for entries with **Search**,
* filter temporarily for themselves with **Filter**,
* sort a spreadsheet by its column headers,
* load the entries as a file with **Download CSV**.

What visitors filter or sort applies only to them and does not change the view.

::: warning Filters are a privacy screen, not access protection
Hidden fields and filters reduce what arrives. For confidential data, don't rely on that alone: also restrict access to the link, or keep confidential data in a Grid of its own.
:::

::: tip A dedicated view for sharing
Don't share your working view. Create a copy via **…** → **Duplicate**, hide everything internal, filter to what's necessary, and share that one. This way what's shared doesn't change along when you adjust your working view.
:::

## Allowing new entries via the view

Under **Form for visitors** you connect the shared view with a form:

> *Optionally choose a form so visitors of the shared view can add new entries.*

Visitors then see the **Add entry** button, which opens the form. With **No form** the view stays without this button.

You can choose from the forms of the Grid that have a link. If there is none, the application points this out: *This grid has no form with a link yet. Create a link for a form first.* → [Your first form](/en/formulare/formular-erstellen)

::: tip Editing together
If others should edit existing entries, invite them to the Space and give them a suitable role. → [Inviting people](/en/zusammenarbeit/personen-einladen) · [Roles](/en/zusammenarbeit/rollen)
:::

## QR code

**QR code** shows the link as a code: *Scan it to open the shared view.* This is useful for notices, labels or presentations.

In the dialog you choose the **Shape** (**Squares**, **Dots**, **Rounded squares**) and the **Colour** of the code and load it with **Download PNG** or **Download SVG**.

The download as SVG depends on your plan. The note in the application: *Downloading the QR code as SVG is part of the Plus plan and higher.*

## Restricting access

**Access** on a link opens the dialog **Who can open this link?** with four options:

| Option | Meaning |
|---|---|
| **Anyone** | *Anyone who has the link can open it.* |
| **Only signed-in users** | *Only people signed in to ApptiveGrid can open the link.* |
| **Only collaborators of this space** | *Only people who were added to this space can open the link.* |
| **Username and password** | *Visitors need the username and password you set below.* |

Confirm with **Save access**. A badge on the link then shows the chosen level, for example *Collaborators* or *Password*.

With **Only signed-in users** and **Only collaborators of this space** you can additionally narrow the circle to groups of your organization. → [Restricting links to groups](/en/zusammenarbeit/gruppen#restricting-links-to-groups)

::: danger Password visible only once
After saving, the dialog shows the username and password for copying and points out:

> *For security reasons the password cannot be shown after you close this dialog. Copy it now and share it with care. You can set new credentials at any time.*

Note down both immediately.
:::

Visitors of a restricted link are asked to sign in or to enter the credentials when they open it.

Access applies per link. So you can give the same data to a customer through a link with a password and through a second one only to collaborators of the Space.

→ [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

## Embedding a view in a website

**Embed** on a link creates the code for your website: *Paste this code into a website to show the view there, read-only.*

1. Set the **Height (px)** of the frame. The view scrolls inside the frame.
2. Check the result in the **Preview**, in **Desktop** or **Phone** width.
3. Take the **Embed code** with **Copy code**.

The access of the link applies to the embedded view.

## Sharing a single entry

Instead of the entire view, you can also share a **single entry**: with **Share entry** in the menu of the entry. The application explains: *An edit link opens a form with the values of this entry. Whoever submits it changes the entry.*

→ [Editing entries via form](/en/formulare/eintraege-bearbeiten)

## Embedding a view in a page

Within ApptiveGrid, you embed a view in a [page](/en/seiten/was-sind-seiten) with the **View** block. In the **View settings…** of the block you control what visitors of the page can do there, among other things **Show search**, **Show filter**, **Show CSV download**, **Entries read-only** and **Disable opening details**.

For a portal this is often the fitting way: you combine text, explanations and several views on one page.

→ [Embedding views and evaluations](/en/seiten/auswertungen)

## Removing a link

**Delete link** removes a link after a confirmation: *Anyone using this link loses access to the view.* This also applies to people who have saved the address and to websites in which the link is embedded.

All links of a Space, including the **View links**, are collected in the Space settings under **Links**. → [External links at a glance](/en/zusammenarbeit/externe-links)

::: tip Links from earlier versions
Older share links still show the view. They carry the note: *This is an old share link: entries cannot be opened here. Ask the owner of the view for a new link.* In that case create a new link via **Share** → **New link** and pass it on.
:::

## Next

* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [External links at a glance](/en/zusammenarbeit/externe-links)
* [Manage columns](/en/ansichten/spalten-verwalten)
