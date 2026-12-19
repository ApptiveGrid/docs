---
url: https://docs.apptivegrid.de/en/formulare/mehrseitige-formulare.md
description: Split long forms across several pages.
---

# Multi-page forms

Long forms feel lighter when they are split into steps. A form can therefore consist of several **form pages** that people work through one after another: contact details first, then the request, attachments at the end.

::: tip Form page and page
A *form page* is a section within a form. A [page](/en/seiten/was-sind-seiten) in the sense of portals is something else, even though both are called "page".
:::

## Adding a page

On the **Pages** tab of the form editor: **Add page**.

The pages are called *Page 1*, *Page 2* and so on. Each page shows how many items it contains. The arrow buttons change the order of the pages. Clicking a page shows it in the preview.

The remove icon on a page takes it out again.

::: tip Fields are kept
If you remove a page, its fields stay in the form. The note in the interface:

> *Fields of a removed page move to the previous page.*
> :::

![A form with two form pages, the preview shows step 2 of 2](/screenshots/en/formulare/mehrseitige-formulare/formularseiten.webp)

## Distributing fields across pages

The **Fields** tab lists every page with its fields and text blocks. There are three ways to bring an item onto another page:

* **Drag:** drag the entry by its grip onto the page you want. A page without items shows *Drop here* for that.
* **The "Page" select:** select the field or text block and set the target page under **Page** in its settings.
* **Create it there:** **Add field** and **Add text** are available on every page.

Within a page, reorder by dragging or with the arrow buttons.

## What people filling it out see

| Element | Label |
|---|---|
| To the next page | **Next** |
| To the previous page | **Back** |
| Progress | *Step 2 of 3* |
| On the last page | **Submit** |

The form is only submitted **at the end**. Until then, the input is not in the Grid.

::: tip Combine long forms with "Save for later"
Someone who can't fill out a long form in one go keeps the intermediate state in their own browser with **Save for later** and continues later on the same device. Turn the setting on for longer forms.

See [Save and continue later](/en/formulare/speichern-und-fortsetzen).
:::

## When multiple pages pay off

| Situation | Recommendation |
|---|---|
| Few fields | One page, structured with headings |
| Many fields | Several pages |
| Thematically separate areas | Several pages, one per topic |
| Form for mobile devices | Rather several short pages |

::: tip Split by topic, not by field count
Good splits follow the content: "Your contact details", "Your request", "Attachments". Things that belong together stay on one page, such as street and postal code.

A text block in the *Heading* style at the top of every page tells people where they are.
:::

## Interaction with other settings

**Multiple languages** apply across all form pages. See [Multilingual forms](/en/formulare/mehrsprachig).

**Embedded forms:** with **Fit the height to the form** in the **Embed** dialog, the frame grows with the form on every step. See [Sharing a form](/en/formulare/formular-teilen).

**Showing and hiding fields depending on input:** a [page](/en/seiten/was-sind-seiten) with [conditional visibility](/en/seiten/sichtbarkeit) is suited for that.

## Next

* [Creating a form](/en/formulare/formular-erstellen)
* [Save and continue later](/en/formulare/speichern-und-fortsetzen)
* [Configuring fields](/en/formulare/felder-konfigurieren)
