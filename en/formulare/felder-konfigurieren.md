---
url: https://docs.apptivegrid.de/en/formulare/felder-konfigurieren.md
description: Label form fields, make them required, prefill them and hide them.
---

# Configuring fields

Field settings turn a list of Grid fields into a form that is easy to fill out: clear questions, helpful hints, fitting inputs and sensible defaults.

Open the form with **Edit form** and click a field on the **Fields** tab. Its settings appear next to it, on wide screens to the right of the preview. The preview shows every change immediately.

![The settings of the email field with label, help text and required](/screenshots/en/formulare/felder-konfigurieren/feld-einstellungen.webp)

## Label and help text

| Setting | Effect |
|---|---|
| **Label** | Label in the form. If it stays empty, the field name is used. |
| **Help text** | Explanatory text for the field |
| **Placeholder** | Sample text in the empty input. Available for text, number, e-mail, web link, phone and currency fields. |

::: tip The label only applies to this form
The field name in the Grid stays unchanged. The field can be called `status_customer` internally while the form asks *How satisfied are you?*

Make use of this: internal field names are often hard to interpret for people filling out a form.
:::

For address fields you can also label the first two lines yourself: **Label of address line 1** and **Label of address line 2**. This turns *Street* into *Delivery address*, for example.

## Required field

**Required** prevents submitting as long as the field is empty. The message reads *This field is required*. In the editor's field list the field carries the badge *required*.

::: tip Use deliberately
The fewer required fields, the more likely a form is filled out to the end. Ask yourself for each one: can I handle the request without this information?
:::

## Input behavior

### Multi-line

**Multiple lines**, for text fields: several lines instead of one. For comments, descriptions and notes.

### Component type

The **Input** setting defines how the field is shown:

| Field type | Choice |
|---|---|
| Single select | *Dropdown* or *Choice list* |
| Multiple select | *Multi-select dropdown* or *Checkbox list* |
| Files | *File upload* or *Record video* |

::: tip Dropdown or list?
A **Choice list** or **Checkbox list** shows all options at once. That fits a few options and a choice that should be made deliberately.

A **Dropdown** saves space. That fits many options and mobile devices.
:::

With *Record video*, people record a video right in the form, for example for a damage report on site.

### Allow adding files only

For file fields, the setting is called **Only add attachments**. The application's note:

> *Files that are already in the field when the form opens (an edit link, a default value) cannot be removed; new ones can still be added.*

::: tip Important for editing forms
When a form edits an **existing** entry, documents that were already uploaded are reliably kept this way.
:::

### Enable barcode scanner

The **Barcode scanner** switch is available for single-line text, number, currency, web link, e-mail and phone fields. Handy for item numbers, serial numbers and inventory tags. The application's note:

> *Adds a scan button next to the input, where the browser can read barcodes with the camera. Not for multi-line fields.*

## Prefilling and hiding

Three settings that belong together:

| Setting | Effect |
|---|---|
| **Default value** | A value is already in the field when the form opens. You enter it with the same input the form shows. |
| **Read-only** | The field is shown but can't be edited. Available for fields that are not required. |
| **Hidden** | The field isn't shown. *Hidden fields are submitted with their default value.* In the field list it carries the badge *hidden*. |

### Typical combinations

| Goal | Settings |
|---|---|
| Record the source without anyone seeing it | *Hidden* + value through a [prefilled link](/en/formulare/vorausgefuellte-links) |
| Send a fixed value along | *Hidden* + *Default value* |
| Show context but keep it fixed | *Default value* + *Read-only* |
| Make a suggestion, allow changes | *Default value* only |
| Show existing data without editing | *Read-only* |

::: warning Hidden required fields need a value
If a hidden field is also required, its value has to come from the default value or from the link. If it is missing, the form can't be submitted and names the fields concerned.
:::

::: danger "Hidden" is not confidential
The field is hidden in the interface. With a prefilled link, the value is part of the address and readable for everyone who has the link.

Don't put personal or confidential data there.
:::

## Plan-dependent settings

Four settings depend on your plan. The application says so right at the setting:

| Setting | The application's note |
|---|---|
| **Hidden** | *Hidden fields are available on the Plus plan and higher.* |
| **Read-only** | *Read-only fields are available on the Plus plan and higher.* |
| **Default value** | *Default values are available on the Plus plan and higher.* |
| **Barcode scanner** | *The barcode scanner is available on the Plus plan and higher.* |

Next to the note, **Upgrade plan** takes you to the plan overview.

::: tip After changing your plan
Settings that the current plan doesn't include stay visible in the editor with their stored state. They can be changed again on a plan that includes them. Check your forms after changing your plan.
:::

## Removing a field

On the **Fields** tab, the remove icon on a field's entry takes it out of the **form**. The field in the Grid and its data stay. **Add field** brings it back at any time.

If the form has several pages, move a field to another page with the **Page** select in its settings.

## Changing the field in the Grid

Above the settings of the selected field, **Field settings…** opens the field in the Grid itself, for example to change its name. That change applies to the whole Grid, not just to the form.

## Which fields can't be collected

Calculated fields are filled in by ApptiveGrid itself. That is why they are not offered under **Add field**:

| Type | Reason |
|---|---|
| **Use linked value** | calculated |
| **Calculate sum** | calculated |
| **Formula** | calculated |
| **Created by** | set automatically |
| **Created at** | set automatically |

## Validation

ApptiveGrid checks input according to the field type and shows the message right at the field, for example:

| Field type | Message |
|---|---|
| E-mail | *Enter a valid e-mail address* |
| Web link | *Enter a valid web address* |
| Phone number | *Enter a phone number with country code, e.g. +49…* |
| Number, Decimal | *Enter a number* |

::: tip Mention expected formats in the help text
For phone numbers, dates and coordinates you avoid follow-up questions when the help text or the placeholder contains an example.
:::

## Next

* [Creating a form](/en/formulare/formular-erstellen)
* [Design](/en/formulare/gestaltung)
* [Prefilled links](/en/formulare/vorausgefuellte-links)
