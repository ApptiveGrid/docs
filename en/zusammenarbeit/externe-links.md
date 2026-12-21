---
url: https://docs.apptivegrid.de/en/zusammenarbeit/externe-links.md
description: See, copy, restrict, rename, and delete all links of a Space in one place.
---

# External links at a glance

Forms, pages, views, and Flows can be opened to the outside through links. To keep you on top of things, ApptiveGrid collects all links of a Space in one place: **Space settings → Links**.

> *All external links of this space: forms, pages, views and flows.*

::: tip One page for everything that goes outside
Links are created where you share something: on the form, the page, the view, or the trigger of a Flow. On the **Links** page they come together. You see at a glance what is shared and who can open it, and you can manage every link right there.
:::

The **Links** page is visible to people with the **Admin** role and to the **Owner**.

## Link types

The list is organised by type:

| Section | Meaning | Created in |
|---|---|---|
| **Form links** | link for filling in a form | [Sharing a form](/en/formulare/formular-teilen) |
| **Edit links** | link through which an existing entry is edited via a form | [Editing entries via form](/en/formulare/eintraege-bearbeiten) |
| **Page links** | link to a shared page | [Publishing a portal](/en/seiten/portal-veroeffentlichen) |
| **View links** | link to a shared view | [Sharing a view](/en/ansichten/ansicht-teilen) |
| **Flow triggers** | link that starts a Flow | [Triggers](/en/flows/trigger), [Starting a Flow via webhook](/en/flows/webhook-trigger) |

Each row shows the link's name, the badge for its [access](/en/zusammenarbeit/zugriff-beschraenken), and the address. Form links and edit links also show the Grid and the form. Links without a name appear as **Untitled**.

::: tip Name your links
If you create several links to the same form, give them descriptive names such as "Newsletter", "Trade fair booth", or "Website". That way you recognise every link later. You change the name on this page via **Rename**.
:::

## What you can do with a link

| Action | Effect | Available for |
|---|---|---|
| **Copy link** | copies the address to the clipboard | form, page, and view links, Flow triggers |
| **Open** | opens the link in a new tab | form, page, and view links, Flow triggers |
| **QR code** | shows the link as a QR code to scan or print | form, page, and view links, Flow triggers |
| **Embed** | provides the code to include the content in a website | form, page, and view links |
| **Prefill…** | creates an address that prefills fields of the form | form links |
| **Access** | decides who can open the link | all links |
| **Rename** | changes the link's name | all links |
| **Delete** | removes the link | all links |

About the QR code the application says: *Scan the code to open the link on a phone, or print it.* With **Download PNG** you save it as an image. For **Download SVG** this applies: *Downloading the QR code as SVG is part of the Plus plan and higher.*

→ [Prefilled links](/en/formulare/vorausgefuellte-links) · [Embedding a portal](/en/seiten/portal-einbetten)

### Edit links

An edit link has no address of its own, because every entry gets its own. The page explains the way:

> *Edit links get their address per entry: open an entry in the grid and choose “Share entry”.*

You manage access, name, and deletion for edit links here as well.

## Restricting access

If a link should stay but no longer be open to anyone, choose **Access**. The dialog **Who can open this link?** offers the same four options for every link:

| Option | Badge on the link |
|---|---|
| **Anyone** | *Anyone* |
| **Only signed-in users** | *Signed-in users* |
| **Only collaborators of this space** | *Collaborators* |
| **Username and password** | *Password* |

→ [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

## Deleting a link

Choose **Delete** and confirm with **Delete link**. The application asks first and points out the consequences:

> *Whatever uses this link stops working. This cannot be undone.*

::: warning Printed codes and embedded content
A QR code on a poster or a form embedded in a website no longer leads to its target after deletion. Check beforehand where a link is in circulation. For printed material, a dedicated, permanent link with a descriptive name is worthwhile.
:::

## Review regularly

A link stays in place until you delete it or change its access. A short review of the list keeps your Space tidy.

| Occasion | What to look for |
|---|---|
| **Project completed** | page and form links of the project |
| **Campaign ended** | the associated named form links |
| **Staffing change** | links set to *Anyone* and credentials the person knew |
| **External system shut down** | the associated *Flow triggers* |
| **Regularly, e.g. quarterly** | everything |

::: tip After a staffing change
Removing a person from the Space ends their share. Links are independent of that. For links with **Username and password**, set new credentials via **Access**.

→ [Inviting people](/en/zusammenarbeit/personen-einladen)
:::

## Good to know

* **The list applies to one Space.** If you work with several Spaces, each has its own **Links** page.
* **Duplicating a Space.** In the copy of a Space the links are created anew. The copy therefore has its own addresses. The links of the original Space remain unchanged.

## Number of links

::: tip Plan-dependent
How many links you can create per form, page, or entry depends on the plan. When the limit is reached, the application shows a note with the way to a higher plan.
:::

## Next

* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [Space settings](/en/spaces/einstellungen)
* [Inviting people](/en/zusammenarbeit/personen-einladen)
