---
url: https://docs.apptivegrid.de/en/formulare/formular-erstellen.md
description: Add a form to a Grid, choose its fields, style it and share it.
---

# Your first form

A **Form** collects data straight into a Grid: sign-ups, requests, fault reports or feedback. You decide which fields it asks for, what the form looks like, and what happens after it's submitted.

Anyone with a form link can open and submit the form without signing in. You can restrict access where needed, see [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken).

## Creating a form

1. In the sidebar, expand the Grid the data should flow into.
2. Below the Grid, choose **Add view or form**, then **Add form**.
3. In the **New form** dialog, enter a name and confirm with **Create form**.

The form editor opens. A new form already contains every field of the Grid that a form can ask for, so you can share it right away. Remove what you don't want to ask for and put the remaining fields in the order you need.

::: tip A form always belongs to one Grid
A form writes to exactly one Grid. If data needs to flow into several Grids, create several forms or let a [Flow](/en/flows/aktionen) handle the distribution.
:::

## The form editor

Open an existing form from the sidebar and switch to the editor with **Edit form**. It has three tabs:

| Tab | Content |
|---|---|
| **Fields** | Fields and text blocks per form page: add, reorder, remove |
| **Pages** | Add, reorder and remove form pages |
| **Settings** | Title, description, header image, behaviour after submitting, languages and appearance |

Next to the tabs, the **Preview** shows the form the way people filling it out see it. It follows your changes immediately. Its note reads: *The preview does not send answers.*

Apply your changes with **Save**. While something is pending, the header shows *Unsaved changes*, afterwards *Saved*. **Cancel** takes you back to the form. If changes are still pending, the application asks first (*Discard changes?*).

![The form editor with the list of fields on the left and the preview on the right](/screenshots/en/formulare/formular-erstellen/formular-editor.webp)

## Adding fields

The **Fields** tab lists every form page with its fields and text blocks.

* **Add field** takes an existing field of the Grid into the form.
* **New field…** at the end of that list creates a *new* field in the Grid and adds it right away.
* **Add text** places a text block between the fields.

Once every field is included, it reads *Every field of the grid is already in the form.*

::: warning "New field…" changes the Grid
This entry creates a new field in the Grid, not just something in the form. The field stays part of the Grid, even if you take it out of the form again.
:::

To change the order, drag an entry by its grip, also onto another page, or use the arrow buttons. The remove icon takes a field out of the form. The field in the Grid and its data stay.

Calculated fields such as **Use linked value**, **Calculate sum**, **Formula**, **Created by** and **Created at** are filled in by ApptiveGrid itself. That is why forms don't ask for them. Details in the [column type reference](/en/referenz/spaltentypen).

## Field settings

Clicking a field on the **Fields** tab opens its settings. On wide screens they appear to the right of the preview.

| Setting | Effect |
|---|---|
| **Label** | Label in the form. Applies to this form only, the field name in the Grid stays. |
| **Help text** | Explanatory text for the field. |
| **Placeholder** | Sample text in the empty input, for text, number, e-mail, web link, phone and currency fields. |
| **Input** | How the field is shown, for example *Dropdown* or *Choice list* for a single select. |
| **Required** | The form can't be submitted without a value. |
| **Multiple lines** | For text fields: several lines instead of one. |
| **Barcode scanner** | Adds a scan button next to the input. |
| **Only add attachments** | For file fields: existing files stay, new ones can be added. |
| **Hidden** | The field isn't shown, but its value is submitted. |
| **Read-only** | The field is shown but can't be edited. |
| **Default value** | A value that is already filled in when the form opens. |

::: tip "Hidden" and "Default value" go together
A hidden field only becomes useful with a value. Example: a hidden field *Source* is filled with `Newsletter` through a [prefilled link](/en/formulare/vorausgefuellte-links). The person filling out the form sees none of it, but you know later where the sign-up came from.
:::

Some of these settings depend on your plan. Which ones, and all the details, are described in [Configuring fields](/en/formulare/felder-konfigurieren).

## Text and text blocks

The form's **Title** and **Description** are on the **Settings** tab. The **Internal name** there is the name the form has in the sidebar.

On the **Fields** tab, **Add text** places explanatory sections between the fields. For each text block, choose the **Style**, **Heading** or **Paragraph**, and enter the **Text**.

::: tip Structure long forms
Headings are the simplest way to keep a form easy to scan. With many fields, [several form pages](/en/formulare/mehrseitige-formulare) are worth it.
:::

## Appearance

On the **Settings** tab you define the look:

* the **Header image** above the form
* under **Appearance**, the **Colours**: *Accent colour*, *Button colour*, *Header colour*, *Page background*, *Card background*
* the **Logo** with *Logo width*
* **Remove card shadow**

The logo depends on your plan. The application's note: *The form logo is available on the Pro plan and higher.* All details in [Design](/en/formulare/gestaltung).

## What happens after submitting

The **After submitting** section on the **Settings** tab defines what the person sees afterwards.

By default, *Thank you!* appears with the text *Your answer has reached us.* Change both with **Success title** and **Success message**.

Under **Then** you choose what follows:

| Choice | Behaviour |
|---|---|
| **Offer another answer** | The form can be filled out again, for several entries in a row. |
| **Redirect to a website** | Redirects to a **Website** you specify. |
| **Nothing** | The success message stays. |

For the first two you also set the **Trigger**: **Button** or **Automatically**, optionally with a **Delay (seconds)**.

The redirect depends on your plan. The application's note: *Redirecting after submitting is available on the Plus plan and higher.* All details in [Success page and redirect](/en/formulare/erfolgsseite).

## Hiding the product notice

The ApptiveGrid logo is shown under a public form. **Hide "Made in ApptiveGrid"** in the **After submitting** section removes it. The application's note: *Hiding the ApptiveGrid logo is available on the Plus plan and higher.*

## More settings

Also on the **Settings** tab:

| Setting | Purpose |
|---|---|
| **Hide the submit button** | *For forms that are submitted by an embedding page.* |
| **Submit automatically** | The form is sent as soon as it opens, when every field has a valid value, for example to start a Flow by scanning a QR code. |
| **Show an account check to signed-in people** | Someone who is signed in when opening the link sees which account that is and can confirm it or switch. Useful on shared devices. |
| **Save for later** | People can pause and continue later. See [Save and continue later](/en/formulare/speichern-und-fortsetzen). |
| **Languages** | **Translate this form** offers the form in more than one language. See [Multilingual forms](/en/formulare/mehrsprachig). |

Three of them depend on your plan. The application's notes:

* *Automatic submitting is available on the Pro plan and higher.*
* *Save for later is available on the Plus plan and higher.*
* *Translations are available on the Pro plan and higher.*

::: tip Submitting automatically needs complete values
The form is only sent automatically when every field has a valid value, for example from a [prefilled link](/en/formulare/vorausgefuellte-links) or a **Default value**. If something is missing, the form is shown as usual. Nothing is sent automatically in the preview or when you open the form inside the application.
:::

## Preview and publishing

The **Preview** in the editor shows the form the way people filling it out see it and sends no answers.

To distribute the form, open **Share** and create a form link with **Create link**. All the ways to do that are described in [Sharing a form](/en/formulare/formular-teilen).

## Rename, duplicate, delete

The **…** menu of a form is available on the form itself and on its entry in the sidebar:

| Entry | Effect |
|---|---|
| **Rename** | Changes the name of the form. |
| **Duplicate** | Creates a copy with fields, pages, texts and settings. The suggested name ends in *(copy)*. Links are not copied, so share the copy with a link of its own. |
| **Delete** | The confirmation reads: *The form and its links are removed. Answers already in the grid stay.* |

::: tip Create variants quickly
If you need the same form for two occasions, such as a registration for two events, duplicate it and adjust only the title and texts.
:::

## What people filling it out see

For orientation, the labels in the finished form:

| Element | Text |
|---|---|
| Submit | *Submit* |
| Next form page | *Next* |
| Previous form page | *Back* |
| Progress with several pages | *Step 1 of 3* |
| After submitting | *Thank you!* / *Your answer has reached us.* |
| Another answer | *Submit more answers* |
| Missing required field | *This field is required* |

Change the text of the submit button in the **After submitting** section under **Submit button**.

![The registration form as attendees open and fill it in](/screenshots/en/formulare/formular-erstellen/formular-vorschau.webp)

## Security

Every public form carries the note *Never submit passwords through forms.*

::: danger Never collect passwords or payment details
Never use forms to ask for passwords, credentials or complete payment details. ApptiveGrid explicitly tells people filling out forms not to enter such data. Suspicious forms get a warning or are blocked.

Abusive forms can be reported with **Report form**. Contact: `abuse@apptivegrid.com`.
:::

## Next

* [Configuring fields](/en/formulare/felder-konfigurieren)
* [Multi-page forms](/en/formulare/mehrseitige-formulare)
* [Sharing a form](/en/formulare/formular-teilen)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
