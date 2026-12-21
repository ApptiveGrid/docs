---
url: https://docs.apptivegrid.de/en/seiten/portal-veroeffentlichen.md
description: >-
  Share a page through links, pass it on as a QR code and decide who can open
  it.
---

# Publishing a Portal

A link turns a page into a Portal: customers see the status of their orders, partners hand in documents, the team opens its dashboard on the office screen. Visitors need no ApptiveGrid account for this, and they always see the current data.

In the application this step is called **Share**. In this documentation, a page shared through a link is called a Portal.

## Preview

Before you share a page, check it with **Preview** in the page header. The application explains:

> *This is how visitors of a share link see the page.*

With **Preview width** you switch between **Desktop** and **Mobile**. Another click on **Preview** leads back to the editor. You don't need a link for the preview.

::: tip Check both widths
Many visitors open a Portal on a phone. A look at **Mobile** shows whether blocks and evaluations placed side by side are easy to read there as well.
:::

## Creating a link

1. Open the page.
2. Click **Share** in the page header. The list of links opens with the note: *Anyone with a link can open the page without signing in.*
3. Click **New link**.

The new link appears in the list with its name, its address and a badge for the access. With the pencil (**Rename**) you give it a name of its own, such as `Customer Northwind` or `Intranet`.

These actions are available for every link:

| Action | Effect |
|---|---|
| **Access** | decide who can open the link |
| **Copy link** | put the address on the clipboard |
| **Embed** | generate code for your own website → [Embedding a Portal](/en/seiten/portal-einbetten) |
| **QR code** | show the link as a code to scan |
| **Open page** | open the page the way visitors see it |
| **Delete link** | remove the link |

You see the **Share** button if your role in the space allows creating links.

::: warning Set the access before distributing
A new link is set to **Anyone**: *Anyone who has the link can open it.* If it is forwarded, it works there too.

So decide **before** distributing who can open the link. → [Restricting access](#restricting-access)
:::

![The share dialog of a page with a link and its actions](/screenshots/en/seiten/portal-veroeffentlichen/veroeffentlichen.webp)

## Restricting access

**Access** on a link opens the dialog **Who can open this link?** with four options:

| Option | Meaning |
|---|---|
| **Anyone** | *Anyone who has the link can open it.* |
| **Only signed-in users** | *Only people signed in to ApptiveGrid can open the link.* |
| **Only collaborators of this space** | *Only people who were added to this space can open the link.* |
| **Username and password** | *Visitors need the username and password you set below.* |

Confirm with **Save access**. A badge on the link then shows the chosen level, such as *Collaborators* or *Password*.

With **Username and password** you assign credentials of their own for exactly this link. The recipients need no ApptiveGrid account for it.

::: danger Password visible only once
After saving, the dialog shows username and password for copying and points out:

> *For security reasons the password cannot be shown after you close this dialog. Copy it now and share it with care. You can set new credentials at any time.*

Note both down right away. → [Username and password](/en/zusammenarbeit/zugriff-beschraenken#views-and-portals-username-and-password)
:::

With **Only signed-in users** and **Only collaborators of this space** you can additionally narrow the circle to groups of your organization. → [Restricting links to groups](/en/zusammenarbeit/gruppen#restricting-links-to-groups)

The access applies per link. Pages, forms and views use the same dialog. All details on the levels: → [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

## Multiple links to the same Portal

A page can have several named links. Each link can be restricted and deleted individually.

::: tip Keep accesses separate
Create one link per group of recipients: one for customer A, one for customer B, one for the intranet. When a collaboration ends, delete only that link. All others stay valid, and nobody needs a new password.
:::

How many links a page can have depends on your plan. Once the limit is reached, the application says so at the **New link** button and offers **Upgrade plan**.

You find all links of a space collected in the space settings under **Links**. → [External links at a glance](/en/zusammenarbeit/externe-links)

## QR code

**QR code** shows the link as a code: *Scan it to open the shared page on a phone, or print it.* That suits notices, displays and printed material.

In the dialog you choose the **Shape** (**Squares**, **Dots**, **Rounded squares**) and the **Colour** of the code and download it with **Download PNG** or **Download SVG**.

Downloading as SVG depends on your plan. The note in the application: *Downloading the QR code as SVG is part of the Plus plan and higher.*

::: warning QR codes on printed material
A printed QR code belongs firmly to its link. Create a separate, named link for printed material and keep it permanently. The code then stays valid even if you delete other links of the page.
:::

## What visitors see

Visitors see the page the way the **Preview** shows it, in the configured [page layout](/en/seiten/seitenlayout).

* **Sub-pages:** if the page has sub-pages, visitors get a navigation with the entry **Home** and the sub-pages. It can be shown and hidden.
* **Inputs:** [input blocks](/en/seiten/eingabebloecke) can be filled in in the Portal as well.
* **Views:** embedded views are read-only for visitors. Whether visitors can search, filter, open entries or download them as CSV is decided in the **View settings…** of the block. → [Embedding views and evaluations](/en/seiten/auswertungen)
* **Access:** with a restricted link, visitors are asked to sign in or to enter the credentials when opening it. → [What visitors see](/en/zusammenarbeit/zugriff-beschraenken#what-visitors-see)

::: tip Check with the visitors' eyes
Open the link with **Open page** in a private browser window, that is, without your sign-in. You then see exactly what outsiders see and can tell whether an embedded view shows the intended fields.
:::

::: warning Filters are a screen, not access protection
Hidden fields and filters of an embedded view reduce what arrives. Don't rely on them alone for confidential data: also restrict the access to the link, or keep confidential data in a grid of its own.
:::

## Removing a link

**Delete link** removes a link after a confirmation. The application names the consequence: *Anyone using this link loses access to the page.* The same goes for people who saved the address, for printed QR codes and for websites the link is embedded in. The page itself stays.

Whoever opens an address whose link was deleted sees the message **This page is not available**. In that case, create a new link with **Share** → **New link** and pass it on.

You can also delete links in the space settings under **Links**. → [External links at a glance](/en/zusammenarbeit/externe-links)

::: tip Restrict instead of deleting
If a link should only temporarily be open to a smaller circle, change its **Access**. The address stays the same, and you can open up the circle again later.
:::

## Next

* [Embedding a Portal](/en/seiten/portal-einbetten)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [External links at a glance](/en/zusammenarbeit/externe-links)
