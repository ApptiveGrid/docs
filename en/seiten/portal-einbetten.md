---
url: https://docs.apptivegrid.de/en/seiten/portal-einbetten.md
description: Embed a shared page in your own website, in the page flow or as a window.
---

# Embedding a Portal

A shared page can be embedded in your own website. Your visitors stay on your website: the order overview appears in the customer area, the feedback form opens from a button in the corner.

**Prerequisite:** a link to the page. → [Publishing a Portal](/en/seiten/portal-veroeffentlichen)

## Generating the embed code

1. Open the page and click **Share**.
2. Choose **Embed** on the link you want. The dialog explains: *Paste this code into a website to show the page there.*
3. Choose the **Embed type** and adjust the settings.
4. Take the **Embed code** with **Copy code** and paste it into your website.

## Embed type

| Type | Behavior |
|---|---|
| **Inline (in the page)** | The page sits firmly in the page flow, like an image or a video |
| **Window (bottom left)** | A button in the corner opens the page in a small window |
| **Window (bottom right)** | the same, placed on the right |

### Inline

For content that belongs to your website: an overview in the customer area, a registration on the event page, a price list.

| Setting | Effect |
|---|---|
| **Height (px)** | Height of the frame |
| **Fit height to the page** | *Adds a small script that resizes the frame to the page content.* |

::: tip Fit height to the page
With this switch the frame grows with the content, for example with tabs, steps or longer lists. Your visitors then scroll only your website and not the frame as well. That is especially pleasant on a phone.
:::

### Window

For everything that should be reachable at any time without dominating the website: feedback, support requests, issue reports. The application describes it like this:

> *The website shows a round button in the corner that opens the page in a small window of this size.*

| Setting | Effect |
|---|---|
| **Button label** | Text of the button, prefilled with *Feedback* |
| **Button colour** | Colour of the button |
| **Width (px)** / **Height (px)** | Size of the window |

The dialog shows the button right away as it appears on your website.

::: tip Choose the position by layout
Bottom right is the usual place for help and chat elements. Choose **Window (bottom left)** if another element already sits on the right, such as a chat or a back-to-top button.
:::

## What to keep in mind on your website

* **Design:** the embedded page keeps its own look. You design it in ApptiveGrid with the [page layout](/en/seiten/seitenlayout), independent of your website's styles.
* **Access:** the access of the link applies to the embedded page. For content that all visitors of your website should see, a link with the access **Anyone** is the right choice. → [Restricting access](/en/seiten/portal-veroeffentlichen#restricting-access)
* **A link of its own for the website:** create a separate, named link for the embed, such as `Website`. The embed then stays in place when you delete other links of the page.

::: warning Check your privacy notice
When embedding, content from ApptiveGrid is loaded into your website, and visitors may enter personal data there. Check whether your privacy policy covers this, especially for a window that appears on every page of your website.
:::

## When the embed doesn't look as expected

| Observation | Solution |
|---|---|
| **This page is not available** appears instead of the content | The link was deleted. Create a new link and replace the code |
| Visitors are asked to sign in or to enter credentials | The link is restricted. Check the **Access** of the link |
| A scrollbar of its own appears in the frame | Switch on **Fit height to the page** or increase **Height (px)** |
| An embedded view shows more than intended | Filter the view and hide fields → [Embedding views and evaluations](/en/seiten/auswertungen) |

## Embedding a form or a view instead of a page

Forms and views can be embedded directly as well. For pure data collection or a single list, that is the shorter way.

→ [Sharing a form](/en/formulare/formular-teilen#embedding-on-your-own-website) · [Sharing a view](/en/ansichten/ansicht-teilen#embedding-a-view-in-a-website)

## Next

* [Publishing a Portal](/en/seiten/portal-veroeffentlichen)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [Page layout](/en/seiten/seitenlayout)
