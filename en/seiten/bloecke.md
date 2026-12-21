---
url: https://docs.apptivegrid.de/en/seiten/bloecke.md
description: The five block groups in ApptiveGrid pages and when you need which block.
---

# Block overview

Blocks are the building blocks of a page. They turn a text document into a dashboard, a customer portal or a data entry screen. This page puts the blocks into context. The list with the settings is in the [block types reference](/en/referenz/blocktypen).

You open the block picker in the editor with "/" in an empty line or with the "+" next to a block. → [Creating and editing a page](/en/seiten/seite-erstellen#inserting-blocks)

## The five groups

The block picker is divided into:

| Group | What for |
|---|---|
| **Basic** | Text, headings, sub-pages, images |
| **Layout** | Arrange blocks side by side, below each other, in tabs or steps |
| **Data & cards** | Display and evaluate data from views |
| **Special** | Embed external content, open links, your own HTML |
| **Inputs** | Collect answers |

## Basic

The foundation of every page:

| Block | Description in the picker |
|---|---|
| **Text** | *Just start writing* |
| **Heading 1** to **Heading 4** | *Big, medium or small heading* |
| **Sub-page** | *A nested page* |
| **Image** | *Embed an image from a URL* |

With these you build documentation, manuals and notes.

## Layout

| Block | Description in the picker |
|---|---|
| **Columns** | *Side-by-side blocks* |
| **Rows** | *Stacked blocks* |
| **Tabs** | *Show sub-pages as tabs* |
| **Stepper** | *Walk through sub-pages step by step* |

→ [Layout blocks](/en/seiten/layout-bloecke)

## Data & cards

This is where the real difference from a text document lies: these blocks show data from your grids. After picking one you choose the view, and for the sum card and the doughnut chart the column as well.

### Displaying data

* **View**: *Show a view with its own controls*. The most important block for Portals.
* **Entry list**: *One item per row, from a template*
* **File list**: *All files of a view's rows*

### Evaluating

* **Counter**: *Count the rows of a view*
* **Sum card**: *Add up a number column of a view*
* **Doughnut chart**: *Split the rows by a single-select column*

::: tip A dashboard in five minutes
Three or four evaluation blocks in **Columns** make a row of key figures. Below that, a **View** with the details. A useful dashboard rarely needs more.
:::

→ [Embedding views and evaluations](/en/seiten/auswertungen)

### Inputs from a grid and flows

* **Fields of a grid**: *One input per field of a view*
* **Flow**: *Show a flow and open it in the flow editor*

## Special

| Block | Description in the picker |
|---|---|
| **Embed** | *Embed a link* |
| **Video** | *A URL or an uploaded video* |
| **Action button** | *Open a link in a dialog or new tab* |
| **QR code** | *A scannable code for a link* |
| **HTML** | *Your own HTML content* |

Action button and QR code lead to a shared link, for example to a form. The QR code suits notices and printouts.

→ [HTML blocks](/en/seiten/html-bloecke)

## Inputs

Inputs collect answers. You can place them freely, combine them with text and layout, and show or hide them with [conditional visibility](/en/seiten/sichtbarkeit).

Roughly by purpose:

| Purpose | Blocks |
|---|---|
| Text | Text input, Multi-line text |
| Numbers | Number, Decimal number, Currency, Scale |
| Selection | Single select, Single select as list, Multi select, Checkbox, Yes / no |
| Time | Date, Date & time |
| Contact | Email, Phone, URL, Address |
| Place | Location |
| Link | Reference, References |
| Files and media | Attachment, Attachments, Photo, Video upload, Voice recording |
| Other | Signature, Barcode scanner, HTML with form fields |

→ [Input blocks](/en/seiten/eingabebloecke)

## Which block for which task

| You want to … | Block |
|---|---|
| Show a table in the Portal | **View** |
| Highlight a key figure | **Counter** or **Sum card** |
| Show a distribution | **Doughnut chart** |
| Open a form with one click | **Action button** |
| Make something scannable on a notice | **QR code** |
| Collect files | **Attachment** or **Attachments** |
| List the files of entries | **File list** |
| Repeat content per entry | **Entry list** |
| Show something external | **Embed** |
| Full creative freedom | **HTML** |
| Several areas on one page | **Tabs** |
| A guided process | **Stepper** |

## Turning blocks into others

**Turn into** in the block menu changes the kind of a block without creating it again. Text, contained tabs and the chosen view or link stay.

| From | To |
|---|---|
| Text | Heading 1 to 4 |
| Heading | Paragraph |
| Tabs | Stepper, and back |
| Action button | QR code, and back |
| Counter | Sum card |

## Nesting blocks

Layout blocks contain other blocks. Two key figures side by side with a table below are built like this:

```
Columns
├── Counter
└── Sum card
View
```

With deeper nesting the [outline](/en/seiten/seite-erstellen#outline) helps: it shows which block sits inside which.

## Next

* [Block types reference](/en/referenz/blocktypen)
* [Layout blocks](/en/seiten/layout-bloecke)
* [Embedding views and evaluations](/en/seiten/auswertungen)
* [Conditional visibility](/en/seiten/sichtbarkeit)
