---
url: https://docs.apptivegrid.de/en/formulare/formular-teilen.md
description: >-
  Share forms via links, hand them out as a QR code, embed them in your own
  website and set who has access.
---

# Sharing a form

A link brings your form to everyone who should fill it in, even without an ApptiveGrid account: the event registration in your newsletter, the damage report as a QR code on a vehicle, the contact request on your website. Every submitted answer arrives as an entry in your Grid.

## Creating a link

Click **Share** at the top of the form or in the form editor. The list of links opens with this note:

> *Anyone with a link can open and submit the form without signing in.*

1. Enter a name for the link under **Name**, for example `Newsletter` or `Trade fair`.
2. Click **Create**.

The new link appears in the list with the label *Public form* and its address. Use the pencil to rename it later.

::: tip The name is also a button label
The application points this out: *The name is also the label of the button a page’s action button or an internal link field shows for this link.* So pick a name that also reads well on a button, for example `Submit request`.
:::

These actions are available for each link:

| Action | Effect |
|---|---|
| **Access** | set who may open the link |
| **Copy link** | put the address on the clipboard |
| **Embed** | generate code for your own website |
| **QR code** | show the link as a code to scan |
| **Prefill…** | generate a link that opens the form already filled in |
| **Open form** | open the form the way people filling it in see it |
| **Delete link** | remove the link |

You see the **Share** button when your role in the Space allows creating links.

::: warning Set access before distributing
A new link is set to **Anyone**: *Anyone who has the link can open it.* If it is forwarded, it works there too.

So decide **before** distributing who may open the link. → [Restricting access](#restricting-access)
:::

![The share dialog with a public link and its actions](/screenshots/en/formulare/formular-teilen/formular-teilen.webp)

### Multiple links to the same form

A form can have several named links. Each link can be restricted and deleted on its own. That lets you separate channels: one link for the newsletter, one for the website, one for the trade fair booth. When a campaign ends, you delete only that one link and the others stay valid.

How many links a form can have depends on your plan. Once the limit is reached, the application says so at the **Create** button and offers **Upgrade plan**.

All links of a Space are collected in the Space settings under **Links**. → [Overview of external links](/en/zusammenarbeit/externe-links)

## Restricting access

**Access** on a link opens the dialog **Who can open this link?** with four options:

| Option | Meaning |
|---|---|
| **Anyone** | *Anyone who has the link can open it.* |
| **Only signed-in users** | *Only people signed in to ApptiveGrid can open the link.* |
| **Only collaborators of this space** | *Only people who were added to this space can open the link.* |
| **Username and password** | *Visitors need the username and password you set below.* |

Confirm with **Save access**. A label on the link then shows the chosen level, for example *Collaborators* or *Password*.

Access applies per link. So you can offer the same form through an open link on your website and through a second one to your team only.

You can also narrow the audience to groups of your organisation. → [Restricting links to groups](/en/zusammenarbeit/gruppen#restricting-links-to-groups)

All details on the levels: → [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

## QR code

**QR code** shows the link as a code: *Scan it to open the form on a phone, or print it.* This suits notices, labels, displays or presentations.

In the dialog you choose the **Shape** (**Squares**, **Dots**, **Rounded squares**) and the **Colour** of the code and download it with **Download PNG** or **Download SVG**. With a very light colour the application reminds you to keep the code easy to scan: *This colour is too light against the white background; the code may not scan.*

::: tip PNG or SVG?
PNG is enough for screens and email. For print on posters, displays or packaging, SVG is the better fit: the format stays sharp at any size.

Downloading as SVG depends on your plan. The note in the application: *Downloading the QR code as SVG is part of the Plus plan and higher.*
:::

::: warning QR codes on printed material
A printed QR code belongs to its link for good. Create a separate, named link for printed material and keep it permanently. That way the code stays valid even when you delete other links of the form.
:::

## Embedding on your own website

**Embed** on a link generates the code for your website: *Paste this code into a website to show the form there.*

1. Set the **Height (px)** of the frame.
2. Turn on **Fit the height to the form** if needed. The frame then becomes as tall as the form on every step, and the height you entered is the start. Without the switch the frame keeps its height and a longer form scrolls inside it.
3. Check the result in the **Preview**, in the width **Desktop** or **Phone**.
4. Take the **Embed code** with **Copy code** and paste it into your website.

::: tip Let the height adapt for multi-page forms
Multi-page forms and forms with validation hints change their height while being filled in. With **Fit the height to the form** the frame grows along, and your visitors scroll only the page, not the form as well.
:::

## Prefilled links

**Prefill…** on a link opens a dialog with the fields of the form. You enter the values the form should open with and get an address that carries them. The application explains:

> *Fill in the values the form should open with. The address below carries them, so anyone who opens it finds the form already filled in.*

Typical uses:

* Telling campaigns apart, for example with a hidden field `Source`
* Prefilling recurring information (location, department, event)

→ [Prefilled links](/en/formulare/vorausgefuellte-links)

## Sharing a single entry for editing

Forms don't only create new entries. With an **edit link**, a form opens an **existing** entry so that someone can complete or correct it.

You create an edit link in the same list: enter a name and choose **Create edit link**. It gets its address per entry. The application points this out:

> *Edit links get their address per entry: open an entry in the grid and choose “Share entry”.*

→ [Editing entries via form](/en/formulare/eintraege-bearbeiten)

## Removing a link

**Delete link** removes a link after a confirmation. The application names the consequence: *Pages using this link stop working.* The same goes for people who saved the address, for printed QR codes and for websites the link is embedded in. Entries that were already submitted are kept.

You can also delete links in the Space settings under **Links**. → [Overview of external links](/en/zusammenarbeit/externe-links)

::: tip Restrict instead of deleting
If a link should be open to a smaller audience only for a while, change its **Access**. The address stays the same, and you can widen the audience again later.
:::

## When a form isn't reachable

When someone opens an address whose link was deleted, this message appears:

> **This form is not available**
> *The link is invalid or the form was removed.*

In that case, create a new link via **Share** and pass it on.

## Next

* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [Prefilled links](/en/formulare/vorausgefuellte-links)
* [Editing entries via form](/en/formulare/eintraege-bearbeiten)
* [Overview of external links](/en/zusammenarbeit/externe-links)
