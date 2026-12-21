---
url: https://docs.apptivegrid.de/en/seiten/seitenlayout.md
description: >-
  Set the width, background, header image, icon and navigation of a page and
  lock finished pages.
---

# Page layout

A few settings adapt a page to its purpose: narrow and calm for text, wide for dashboards, as a card for a short data entry screen. The settings apply to the page in the application and to the shared page, the [Portal](/en/seiten/portal-veroeffentlichen).

You reach them through the **Page menu** in the page header or the menu of the page in the sidebar, entry **Page settings…**. The application describes them like this: *Appearance, navigation and behaviour of this page.*

::: tip See changes at once
The page settings open as a panel next to the page. Layout and background show on the page as soon as you pick them. **Save** applies them, **Cancel** discards them.

How visitors see the page is shown by **Preview** in the page header, at **Desktop** or **Mobile** width.
:::

## Setting the page layout

**Page layout** offers three options:

| Layout | Appearance |
|---|---|
| **Centered page** | Content in a limited width, centered |
| **Full-width page** | Content uses the whole width |
| **Card view** | Content as a set-off card |

::: tip Which one for what

* **Centered page** for text-heavy content: documentation, manuals, explanatory pages. A limited line length reads better.
* **Full-width page** for dashboards and embedded tables. A [view](/en/seiten/auswertungen) needs room.
* **Card view** for short, self-contained pages: sign-ups, feedback, single data entry screens.
  :::

## Appearance

| Setting | Where | Effect |
|---|---|---|
| **Background colour** | Page settings | Colour of the page area. *No background (transparent)* resets it. In the card view the card stays set off on the coloured area. |
| **Icon…** | Page menu | Icon of the page in the sidebar and in the page header |
| **Header image** | Page menu | Image above the page content |

### Header image

The **Header image** dialog offers three ways to an image:

| Tab | Contents |
|---|---|
| **Images** | a selection of ready-made images |
| **URL** | address of an image on the web (**Image URL**) |
| **Upload** | an image file of your own |

With **Reposition** you move the visible section (*Drag the image to reposition*) and confirm with **Save position**. **Remove image** takes the header image away again.

::: tip Use a header image with care
A header image pushes the actual content down. On phones, visitors then see the image first. For pages with one clear task, such as filling in a data entry screen or checking a status, a page without a header image gets them there faster.
:::

## Collapsible navigation

A shared page with sub-pages shows visitors a navigation. Two switches control it:

| Switch | Description in the interface |
|---|---|
| **Collapsible navigation** | *In the navigation of a shared page, this page's sub-pages are folded until opened. The first level below the shared page is always listed. Off shows them all.* |
| **Show sub-pages as cards** | *A shared page with a navigation lists its sub-pages there, not in the page. On shows them in the page as cards too.* |

**Show sub-pages as cards** appears as soon as the page has sub-pages.

::: tip Turn it on when there are many sub-pages
A folded navigation stays clear even for a Portal with many areas. Cards in the page suit start pages that act as a signpost.
:::

## Editing and access

### Lock page

Whoever may edit a page writes directly in it. Once the page is finished, **Lock page** protects it from changes. You find the entry in the page menu and as a switch in the page settings.

A locked page appears as visitors see it: without the editor's controls, with usable inputs. The page menu stays available. **Unlock page** makes the page editable again.

::: tip Recommended for pages in use
As soon as a page is in use, the lock keeps anyone working with the page from moving a block or overwriting text. It can be lifted again at any time.
:::

## Used in flows

The section **Used in flows** holds two switches for pages that a [flow](/en/flows/seiten-in-flows) displays as a flow form page. They have no effect on other pages.

| Switch | Description in the interface |
|---|---|
| **Verify signed-in account** | *A flow form page shows a notice that lets signed-in people confirm they use the right account. Has no effect on other pages.* |
| **Submit on load** | *A flow form page submits itself as soon as it opens, when everything is valid. Has no effect on other pages.* |

### Verify signed-in account

::: tip On shared devices
Useful wherever several people use the same device: workshop, reception, training room. This way everyone submits under their own account.
:::

### Submit on load

::: warning Needs complete, valid values
The page submits itself only when everything is valid on opening. Required inputs therefore already need a value.

A typical use is a page whose opening continues the flow without further input, such as a confirmation by link.
:::

→ [Pages in Flows](/en/flows/seiten-in-flows)

## Next

* [Publishing a Portal](/en/seiten/portal-veroeffentlichen)
* [Embedding a Portal](/en/seiten/portal-einbetten)
* [Creating and editing a page](/en/seiten/seite-erstellen)
