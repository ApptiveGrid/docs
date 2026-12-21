---
url: https://docs.apptivegrid.de/en/referenz/blocktypen.md
description: All blocks available in ApptiveGrid pages, with their most important settings.
---

# Block Types — Reference

You build pages from blocks: a manual, a dashboard with key figures, a Portal for customers or an input form for the field team. This reference lists every block the block picker offers, with the description from the picker and the most important settings.

You open the block picker in the editor with "/" in an empty line or with the "+" next to a block. *Search block types…* finds a block quickly. The picker is divided into five groups, and this reference follows the same order:

| Group | What for |
|---|---|
| [Basic](#basic) | Text, headings, sub-pages, images |
| [Layout](#layout) | Arrange blocks, in tabs or steps |
| [Data & cards](#data-cards) | Display and evaluate data from views |
| [Special](#special) | Embed external content, open links, your own HTML |
| [Inputs](#inputs) | Collect answers |

You open the settings of a block from its handle in the **block menu**. Depending on the block, you also find **Colours…**, **Show when…** for [conditional visibility](/en/seiten/sichtbarkeit), moving and **Delete block** there. → [Creating and editing a page](/en/seiten/seite-erstellen)

***

## Basic

| Block | Description in the picker |
|---|---|
| **Text** | *Just start writing* |
| **Heading 1** to **Heading 4** | *Big, medium or small heading* |
| **Sub-page** | *A nested page* |
| **Image** | *Embed an image from a URL* |

### Text and headings

You align text and headings in the block menu: **Align left**, **Align center**, **Align right** or **Justify**. **Turn into** turns a text into a heading and back.

### Sub-page

Inserts a nested page and shows it as a card that leads to the sub-page. → [What are pages](/en/seiten/was-sind-seiten)

### Image

Shows an image from the web. With **Edit image** you enter the **Image URL**.

***

## Layout

| Block | Description in the picker |
|---|---|
| **Columns** | *Side-by-side blocks* |
| **Rows** | *Stacked blocks* |
| **Tabs** | *Show sub-pages as tabs* |
| **Stepper** | *Walk through sub-pages step by step* |

| Block | Most important settings |
|---|---|
| **Columns**, **Rows** | **Layout settings…** with **Horizontal alignment** and **Vertical alignment**, for columns also **Wrap content** |
| **Tabs** | add, rename, move and delete tabs in **Tab options**, **Tab colour** under **Colours…** |
| **Stepper** | the same in **Step options**, plus the switches **Steps in order** and **Steps listed vertically** |

**Turn into** makes a stepper out of tabs and back. Single tabs and steps can be tied to a condition with **Show when…**.

→ [Layout blocks](/en/seiten/layout-bloecke)

***

## Data & cards

These blocks show data from your grids. After choosing the block you choose the view, and for the sum card, the doughnut chart and the entry list also a column.

| Block | Description in the picker |
|---|---|
| **View** | *Show a view with its own controls* |
| **Counter** | *Count the rows of a view* |
| **Sum card** | *Add up a number column of a view* |
| **Doughnut chart** | *Split the rows by a single-select column* |
| **File list** | *All files of a view's rows* |
| **Entry list** | *One item per row, from a template* |
| **Fields of a grid** | *One input per field of a view* |
| **Flow** | *Show a flow and open it in the flow editor* |

### View

Embeds an existing view in its view type, with its saved filter, sorting and visible fields. The most important block for Portals and dashboards.

**View settings…** in the block menu:

| Setting | Effect |
|---|---|
| **Show search** | Visitors can search the entries |
| **Show filter** | Visitors can filter temporarily for themselves |
| **Show CSV download** | Visitors can download the entries as a file |
| **Entries read-only** | Entries cannot be changed in the block |
| **Disable opening details** | A click on an entry opens nothing |
| **Hide title** | Hides the title above the view |
| **Show full width** | The block uses the full page width |
| **Button colour** | Colour of the controls |

::: tip Display only
If the view is only meant to inform, switch on **Entries read-only** and **Disable opening details**. Visitors of a shared page see the view read-only anyway.
:::

::: tip A view of its own for the page
Don't embed your working view. Create a view for the page that shows only the fields and entries you want to show.
:::

→ [Embedding views and evaluations](/en/seiten/auswertungen#view)

### Counter, sum card and doughnut chart

| Block | Shows | Hint in the app when a suitable field is missing |
|---|---|---|
| **Counter** | the number of rows of a view | – |
| **Sum card** | the sum of a **Number column to add up** | *This view has no number column (integer, decimal or currency).* |
| **Doughnut chart** | the distribution over a **Single-select column to chart** | *This view has no single-select column.* |

The filter of the view determines what is counted or added up. You set up the doughnut chart with **Chart settings…**: **Heading**, **Show legend** and **Colours** per option.

For very long views the sum card adds up the first rows and says so in a hint. For totals across large data sets, use a [grouping with an aggregate](/en/ansichten/filtern-sortieren-gruppieren#aggregates) or a field of type [Calculate sum](/en/referenz/spaltentypen#calculate-sum).

→ [Embedding views and evaluations](/en/seiten/auswertungen#counter)

### File list

Lists all files from the rows of a view in one place, for example the documents of all orders.

### Entry list

Shows one item for each entry of a view, whose look you define yourself with an HTML template. When inserting it you choose a **Text column to show in each item**. With **List settings…** you design the **Item template (HTML)**.

→ [Entry list](/en/seiten/auswertungen#entry-list)

### Fields of a grid

Shows one input for each field of a view. This gives you an input form without inserting each input on its own. → [Input blocks](/en/seiten/eingabebloecke#fields-of-a-grid)

### Flow

Shows a Flow on the page and opens it in the flow editor. When inserting it you pick the Flow under **Choose a flow**.

***

## Special

| Block | Description in the picker |
|---|---|
| **Embed** | *Embed a link* |
| **Video** | *A URL or an uploaded video* |
| **Action button** | *Open a link in a dialog or new tab* |
| **QR code** | *A scannable code for a link* |
| **HTML** | *Your own HTML content* |

### Embed

Shows a web page, a video or a document from the web right on the page. With **Edit embed** you enter the **Embed URL**. You change the height with the handle below the block.

### Video

Shows a video. With **Edit video** you enter the **Video URL**. With **Must be watched to the end** in the block menu, watching becomes a requirement. → [Input blocks](/en/seiten/eingabebloecke#video)

### Action button and QR code

Both lead to a link, for example the link of a form. When inserting them you pick it under **Choose a link**.

| Block | Most important settings |
|---|---|
| **Action button** | **Button settings…** with **Label**, **Button colour**, **Text colour**, **Open the link** (**In a dialog on this page** or **In a new tab**) and **Close the dialog when the form is done**. If the button leads to a form, you prefill it with **Prefill form…**. |
| **QR code** | the colour of the code under **Colours…** |

**Turn into** makes a QR code out of an action button and back. The QR code suits notices and printouts.

→ [Action button and QR code](/en/seiten/auswertungen#action-button-and-qr-code)

### HTML

Your own HTML content for a look exactly as you want it. In the **Edit HTML** dialog you write the code and see the **Preview** next to it. Add to that **Width**, **Height** and **Fit the height to the content**. Between double curly braces you insert ApptiveScript expressions, for example {{ today().localeString() }}.

→ [HTML blocks](/en/seiten/html-bloecke)

***

## Inputs

Inputs collect answers. Most of them carry the description *Collect an answer* in the picker.

| Purpose | Blocks |
|---|---|
| Text | **Text input**, **Multi-line text**, **Email**, **Phone**, **URL**, **Address** |
| Numbers | **Number**, **Decimal number**, **Currency**, **Scale** |
| Date | **Date**, **Date & time** |
| Selection | **Checkbox**, **Yes / no**, **Single select**, **Single select as list**, **Multi select** |
| References | **Person** (*A person, for example an assignee*), **Reference** (*Pick one row of another grid*), **References** (*Pick several rows of another grid*), **Location** |
| Files and recordings | **Attachment**, **Attachments**, **Photo**, **Video upload**, **Voice recording**, **Signature** |
| Codes | **Barcode scanner**, **One-time code** |
| Your own HTML | **HTML with form fields** |

### Shared settings

| Entry in the block menu | Effect |
|---|---|
| **Required** | The input must be filled in |
| **Read-only** | The input is shown but cannot be changed |
| **Key…** | sets the **input key** under which the answer is saved and passed on |
| **Show when…** | shows the input depending on other answers |

→ [The input key](/en/seiten/eingabebloecke#the-input-key)

### Settings of single inputs

| Block | Setting in the block menu |
|---|---|
| **Single select**, **Single select as list**, **Multi select** | **Options…** |
| **Scale** | **Scale settings…** with the styles **NPS (0 to 10)**, **Segmented buttons**, **Stars**, **Faces**, **Slider** |
| **Checkbox** | **Must be checked** |
| **Yes / no** | **Yes/No labels…** |
| **Attachments** | **File limits…** with **Maximum number of files**, **Allowed file types** and **Append only** |
| **Photo** | **Photo settings…** with **Instruction** and **Button colour** |
| **Video upload** | **Video settings…** with **Instruction** |
| **Barcode scanner** | **Scanner settings…** with **Show text field** and **Button colour** |
| **One-time code** | **Code length…** |
| **Currency** | **Currency…** |
| **Reference**, **References** | **Linked view…** |

::: tip Combine voice recordings with Flows
In a Flow, the step **Speech to text** turns a voice recording into text. Spoken reports become searchable entries. → [Actions](/en/flows/aktionen)
:::

### HTML with form fields

Like the HTML block, but the input fields in your HTML send their values with the page. Every field that should be submitted needs a `name` or `id` attribute. Under **What this block sends with the page**, the dialog shows which values arrive. → [HTML blocks](/en/seiten/html-bloecke#html-with-form-fields)

→ [Input blocks](/en/seiten/eingabebloecke)

***

## Next

* [Block overview](/en/seiten/bloecke)
* [Layout blocks](/en/seiten/layout-bloecke)
* [Embedding views and evaluations](/en/seiten/auswertungen)
* [Input blocks](/en/seiten/eingabebloecke)
