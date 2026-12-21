---
url: https://docs.apptivegrid.de/en/formulare/mehrsprachig.md
description: Maintain form text in multiple languages.
---

# Multilingual forms

A form can carry its text in several languages. International guests register in their own language, colleagues at different locations fill in the same report, and all answers end up in the same Grid.

The description in the interface:

> *Offer the form in more than one language. Visitors see it in their browser's language when you provide it and can switch in the header.*

::: tip Depends on your plan
The note in the application: *Translations are available on the Pro plan and higher.* → [Change plan](/en/spaces/einstellungen#plan)
:::

## Turning it on

Open the form via **Edit form**. On the **Settings** tab you find the **Languages** section. Turn on **Translate this form** there.

## Default language

Under **Language of the form's own texts** you choose the language in which you built the form:

> *The texts you write in the builder are in this language.*

This is the language shown to all visitors whose browser language has no translation.

::: tip Maintain your own texts in the editor
You change the texts of this language in the form editor as usual: title, labels, help texts and text blocks. Build the form completely in one language first and translate afterwards.
:::

## Adding more languages

Under **Additional languages**, use **Add a language** to add the languages you want to translate into. The list is extensive and can be searched by name. Every added language appears as an item that you can remove again.

## Entering translations

**Edit translations…** opens the **Translations** dialog:

> *Translate the texts of the form. An empty input shows the form's own text.*

At the top, under **Language**, choose the language you want to edit. Every input shows the form's own text as a template. The translations are saved together with the form via **Save**.

## What gets translated

### Form texts

| Field | Corresponds to |
|---|---|
| **Title** | Title of the form |
| **Description** | Description of the form |
| **Submit button** | Label of the submit button |
| **Success title** | Title of the [success page](/en/formulare/erfolgsseite) |
| **Success message** | Message on the success page |
| **Button after submitting** | Label of the button on the success page |

### Fields

**Label** and **Help text** of every field.

### Text blocks

All text blocks of the form.

::: tip Empty inputs are fine
If you leave a translation empty, the form shows its own text in that place. So you can translate step by step and deliberately leave proper names unchanged, for example.
:::

## What people filling it out see

The form opens in the browser's language when you provide that language, otherwise in the language of the form's own texts. With the **Language** selection at the top of the form, visitors can switch at any time.

In an [embedded form](/en/formulare/formular-teilen#embedding-on-your-own-website) there is no selection. There the browser's language alone decides.

## What doesn't get translated

::: warning Data stays as it is
The **texts of the form** are translated, not the content from the Grid:

* **Choice options** of a single or multi-select appear as they are stored in the Grid.
* **Linked entries** appear with their value from the target Grid.

With two languages, a bilingual spelling works well for choice options, for example `Rechnung / Invoice`.
:::

## Working with it in practice

::: tip Finish first, then translate
If you later change a label or a text block, update the translations as well. So settle the content of the form first and translate it at the end.
:::

::: tip Start with a second language
Two languages are easy to maintain. With every further language, the effort for each change grows. Check which languages your audience actually needs.
:::

## Alternative: multiple forms

Instead of one multilingual form, you can create **a separate form per language** on the same Grid and distribute the matching link.

| | One multilingual form | Multiple forms |
|---|---|---|
| Maintenance | one form, one set of texts per language | a complete form per language |
| Changing structure | once | in every form |
| Links | one link for all languages | one link per language |

::: tip When multiple forms are better
If the forms should differ by language anyway, for example with different required fields per country, separate forms are the clearer solution.
:::

## Next

* [Creating a form](/en/formulare/formular-erstellen)
* [Success page and redirect](/en/formulare/erfolgsseite)
* [Sharing a form](/en/formulare/formular-teilen)
