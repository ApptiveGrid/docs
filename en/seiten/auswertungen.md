---
url: https://docs.apptivegrid.de/en/seiten/auswertungen.md
description: Show views, metrics, charts and entry lists on a page.
---

# Embedding views and evaluations

These blocks bring the data of your grids onto a page: as a complete view, as a metric, as a chart or as a freely designed list. A few blocks make a dashboard for the team or an overview for customers, always with the current data.

You find the blocks in the block picker in the **Data & cards** group. After choosing the block, you choose the view it refers to.

| Block | Shows |
|---|---|
| **View** | *Show a view with its own controls* |
| **Counter** | *Count the rows of a view* |
| **Sum card** | *Add up a number column of a view* |
| **Doughnut chart** | *Split the rows by a single-select column* |
| **Entry list** | *One item per row, from a template* |

![A page with a counter, a sum card and a doughnut chart of the registrations](/screenshots/en/seiten/auswertungen/auswertung.webp)

## View

The **View** block embeds an existing [view](/en/ansichten/was-ist-eine-ansicht), in its view type and with its saved filter, its sorting and its visible fields. Choose the block, then the view under **Choose a view**, and confirm with **Insert view**.

### Settings

**View settings…** in the block's menu decides *what visitors can do with this view on the page*:

| Setting | Effect |
|---|---|
| **Show search** | Visitors can search the entries |
| **Show filter** | Visitors can filter temporarily for themselves |
| **Show CSV download** | Visitors can download the entries as a file |
| **Entries read-only** | Entries cannot be changed in the block |
| **Disable opening details** | Clicking an entry opens nothing |
| **Hide title** | hides the title above the view |
| **Show full width** | The block uses the whole page width |
| **Button colour** | Colour of the controls, **Reset colour** returns to the default |

What visitors search or filter applies only to them and does not change the view.

### Height and full screen

In the editor you change the height of the block with the handle below the view (**Resize view height**). Whoever reads the page can also adjust the height for themselves, without changing the page.

With **Expand to full screen** on the block the view fills the whole window, **Exit full screen** leads back. That helps with wide tables and large kanban boards.

### Who can edit entries

Inside ApptiveGrid, collaborators of the space edit entries directly in the block if their [role](/en/zusammenarbeit/rollen) allows it and **Entries read-only** is off. Visitors of a [shared page](/en/seiten/portal-veroeffentlichen) always see the view read-only.

::: tip Display only
If the view should only inform, switch on **Entries read-only** and **Disable opening details**. Visitors then stay in the overview.
:::

::: warning Enable the CSV download deliberately
With **Show CSV download** visitors can download the entries of the view, not just look at them. For personal data, switch the option on only if that is intended.
:::

::: tip A view of its own for the page
Don't embed your working view. Create a copy, hide internal fields and filter down to what should be shown. The page then doesn't change along when you adjust your working view. → [Sharing a view](/en/ansichten/ansicht-teilen)
:::

## Counter

The **Counter** shows a single number: the number of rows of a view. The view's filter determines what is counted.

::: tip The filter makes the metric
A counter on an unfiltered view shows how many entries there are. It becomes meaningful with a filter: "open requests", "overdue tasks", "new this month". Create a separate, suitably filtered view for each metric.
:::

## Sum card

The **Sum card** adds up a number column of a view. After the view you choose the **Number column to add up**.

| Note in the application | Meaning |
|---|---|
| *This view has no number column (integer, decimal or currency).* | The view needs a field of one of these types |
| *No column selected.* | Choose the column again with **Choose another view…** |

For very long views the card sums over the first rows and says so with a note that starts with *Summed over the first*. For totals across large data sets, [grouping with an aggregate](/en/ansichten/filtern-sortieren-gruppieren) or a [calculated field](/en/grids/berechnete-felder) is a good fit. Alternatively, narrow the view down with a filter.

## Doughnut chart

The **Doughnut chart** shows how the rows of a view are distributed across the options of a single select, such as orders by status. After the view you choose the **Single-select column to chart**.

**Chart settings…** in the block's menu controls *the heading, the legend and the colours of this doughnut chart*:

| Setting | Effect |
|---|---|
| **Heading** | your own title. *Leave empty to show the name of the column.* |
| **Show legend** | labels for the segments |
| **Colours** | an own colour per option |

About the colours the application explains: *Without an own colour, an option takes the colour of an emoji in its text (🟢, 🔴, …), otherwise the next colour of the chart.*

If the view has no suitable field, *This view has no single-select column.* appears. As long as there are no values, the chart shows *No data for this column yet.*

::: tip Evaluating by category
The chart evaluates single select fields. If you want to evaluate by something else, create a single select field that represents the classification you need.
:::

## Changing a block

The blocks stay flexible:

* **Choose another view…** in the block's menu points it to another view: *The block shows the chosen view from now on; its other settings stay.*
* **Turn into** makes one block into another, for example a counter into a sum card. The application then asks for the column: *Choose the column of the view the block shows.*

## Entry list

The **Entry list** shows one item for every entry of a view, and you decide how it looks. That fits wherever a table would be too plain: job postings, events, product lists.

When adding the block you choose the view and a **Text column to show in each item**. That gives you a simple list right away. With **List settings…** in the block's menu you design it:

| Setting | Effect |
|---|---|
| **Item template (HTML)** | the HTML every entry is drawn with |
| **Insert a field** | puts the placeholder for a field of the view into the template |
| **Preview of the first entries** | shows the template with real entries |
| **A click opens the entry full screen** | Clicking an item shows it large |
| **View to list** | the view whose entries the list shows |

If you switch the view, the field placeholders of the previous view stay in the template. Adjust the template afterwards.

::: tip Table or list?
The **View** block is set up in a few clicks and brings search, filter and download along. The entry list pays off when design comes first. You write the template in HTML, as with the [HTML block](/en/seiten/html-bloecke).
:::

## Action button and QR code

Both blocks from the **Special** group lead to a link, for example the link of a [form](/en/formulare/formular-teilen). When adding the block you pick it under **Choose a link**. This adds the fitting next step to a dashboard: "Send a request", "Report an issue", "Book an appointment".

### Action button

**Button settings…** in the block's menu controls *label, colours and what happens when a visitor clicks the button*:

| Setting | Choice |
|---|---|
| **Label** | Text of the button. *Empty shows the name of the link.* |
| **Button colour** / **Text colour** | Colours of the button |
| **Open the link** | **In a dialog on this page** or **In a new tab** |
| **Close the dialog when the form is done** | **Never**, **After 3 seconds**, **After 5 seconds**. *Only applies when the link opens in a dialog.* |

If the button leads to a form, you prefill it with **Prefill form…**: *The values the form opens with when someone clicks the button. Fields you leave empty stay empty.* → [Prefilled links](/en/formulare/vorausgefuellte-links)

**Choose another link…** points the button to another link. A prefill for the previous form is removed in the process.

::: tip In a dialog, people stay on the page
With **In a dialog on this page** the form appears on top of the page. Together with **After 3 seconds** this makes a smooth sequence: click the button, fill in, submit, back to the page.
:::

### QR code

The **QR code** block shows the same link as *a scannable code*, for example for a page running on a screen at reception. You change the colour of the code with **Colours…** in the block's menu.

## Building a dashboard

```
Rows
├── Heading 1            "Order situation"
├── Columns
│   ├── Counter          View "Open orders"
│   ├── Sum card         View "Open orders", column "Amount"
│   └── Doughnut chart   View "All orders", column "Status"
└── View                 View "Open orders"
```

::: tip One view per metric
Every evaluation block refers to one view. For four metrics you may therefore need four differently filtered views. Give them meaningful names, and the dashboard stays easy to maintain.
:::

## Next

* [Layout blocks](/en/seiten/layout-bloecke)
* [Block types reference](/en/referenz/blocktypen)
* [Publishing a Portal](/en/seiten/portal-veroeffentlichen)
