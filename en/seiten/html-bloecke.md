---
url: https://docs.apptivegrid.de/en/seiten/html-bloecke.md
description: Embed your own HTML on a page, with and without form fields.
---

# HTML blocks

With HTML blocks you design parts of a page exactly the way you want: a metric tile in your company look, a price table, a notice banner or a small form of your own. You write the HTML, the page displays it.

| Block | Group in the block picker | Purpose |
|---|---|---|
| **HTML** | **Special** | *Your own HTML content*: your own presentation without inputs |
| **HTML with form fields** | **Inputs** | your own HTML whose input fields submit their values with the page |

::: tip First check whether a ready-made block is enough
The ready-made blocks can be maintained by everyone on the team without HTML knowledge. For styled text, columns and spacing, the [layout blocks](/en/seiten/layout-bloecke) are often enough, for data collection the [input blocks](/en/seiten/eingabebloecke). HTML blocks show their strength when you need a presentation that is entirely your own.
:::

## Editing HTML

In the block's menu, choose **Edit HTML…**. The **Edit HTML** dialog shows the code and the preview next to it:

> *Write the page content in HTML. The preview shows it as the page will.*

| Area | Effect |
|---|---|
| **HTML** | the code editor. *Tab indents. Press Escape, then Tab, to leave the editor.* |
| **Preview** | shows the result while you write |
| **Width** / **Height** | size of the block on the page, for example `300px`, `50%` or `20rem` |
| **Fit the height to the content** | The block becomes as tall as its content |
| **Fullscreen** | enlarges the dialog to the whole window, **Exit fullscreen** shrinks it again |

About the sizes the application explains: *Leave a size empty for the default. With a fitted height the height field is not used.* For a value that is not a size, *Enter a size such as 300px, 50% or 20rem.* appears.

::: tip Fit the height to the content
With this switch the block grows with its content. It is the convenient choice for content whose length changes, and it looks right on a phone as well.
:::

## What you can write

The block displays your HTML in a frame of its own. You can use HTML elements, your own styles and your own scripts in it. The design comes with your code.

### Inserting values

Between double curly braces you insert [ApptiveScript](/en/apptivescript/was-ist-apptivescript) expressions. When the page is shown, the result appears in that place. This example shows today's date:

```html
<p>As of: {{ today().localeString() }}</p>
```

The preview in the dialog shows the code as you wrote it. You see the result of the expressions on the page after saving.

## HTML with form fields

This block works like the HTML block. In addition, the input fields in your HTML submit their values with the page, just like the [input blocks](/en/seiten/eingabebloecke). This lets you build inputs that look exactly the way you want.

### Naming fields

Give every input field that should be submitted a `name` or an `id` attribute. The value arrives under that name.

```html
<label for="orderNumber">Order number</label>
<input id="orderNumber" name="orderNumber" required pattern="[A-Z]{2}-[0-9]{4}">
```

### Checking what is sent

Under **What this block sends with the page**, the dialog shows which values the block hands over. The display follows the preview: enter sample values there and you see immediately what arrives.

If an input field has neither `name` nor `id`, the dialog says so, for example: *1 input has no name or id and is not sent.*

::: tip Check before you go live
A look at this display is enough to make sure all fields arrive. If a field is missing, add its `name` or `id` attribute.
:::

### Required fields and formats

The page respects the checks you define in the HTML:

* A field with `required` must be filled in.
* A field with a constraint such as `pattern`, `type` or `min` must match it.

If one of these conditions is open, the hint *Some fields above are missing or invalid.* appears at the block, and the page is only submitted once everything is right.

## Good to know

* **Visibility applies to the whole block.** [Conditional visibility](/en/seiten/sichtbarkeit) shows or hides the block as a whole. If individual parts should appear separately, spread them across several blocks.
* **Keep narrow screens in mind.** Use relative widths such as `100%` instead of fixed pixel values so the content also fits on a phone.

::: warning No confidential data in the code
The HTML code is delivered to everyone who opens the page and can be viewed in the browser. Do not store credentials or keys there.
:::

## Which block for what

| Goal | Block |
|---|---|
| Styled text, columns, spacing | [Layout blocks](/en/seiten/layout-bloecke) |
| Embedding external content | **Embed** |
| Your own presentation without input | **HTML** |
| Your own presentation with input fields | **HTML with form fields** |
| Data collection with ready-made fields | [Input blocks](/en/seiten/eingabebloecke) |
| One designed item per entry | [Entry list](/en/seiten/auswertungen#entry-list) |

## Next

* [Block overview](/en/seiten/bloecke)
* [Input blocks](/en/seiten/eingabebloecke)
* [Conditional visibility](/en/seiten/sichtbarkeit)
