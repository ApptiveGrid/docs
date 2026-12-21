---
url: https://docs.apptivegrid.de/en/seiten/layout-bloecke.md
description: >-
  Arrange blocks side by side, organize them into tabs, and guide visitors
  through steps.
---

# Layout blocks

Layout blocks turn a sequence of paragraphs into a designed interface: key figures sit side by side, areas live in tabs, an application leads to its goal step by step. Four blocks of the **Layout** group arrange other blocks.

| Block | Description in the picker |
|---|---|
| **Columns** | *Side-by-side blocks* |
| **Rows** | *Stacked blocks* |
| **Tabs** | *Show sub-pages as tabs* |
| **Stepper** | *Walk through sub-pages step by step* |

::: tip Work with the outline
As soon as you nest layouts, **Outline** in the page header shows which block sits inside which. → [Creating a page](/en/seiten/seite-erstellen#outline)
:::

***

## Columns and rows

**Columns** place blocks side by side, **Rows** below each other. You set the direction by choosing the block.

An empty layout shows **Add block**. After that you add more blocks with the "+" next to a contained block.

![A columns layout with a counter, a sum card and a doughnut chart side by side](/screenshots/en/seiten/layout-bloecke/spalten.webp)

### Arrangement

In the block menu of the layout, **Layout settings…** opens the alignment:

| Setting | Columns | Rows |
|---|---|---|
| **Horizontal alignment** | *Start*, *Center*, *End*, *Space between* | *Start*, *Center*, *End*, *Stretch* |
| **Vertical alignment** | *Top*, *Center*, *Bottom*, *Stretch* | *Top*, *Center*, *Bottom*, *Space between* |
| **Wrap content** | *Blocks that do not fit move to the next line.* | not available |

Columns are as wide as their content.

::: tip "Wrap content" for phones
With **Wrap content**, columns move below each other when there is little room and stay easy to read. Check the result in the **Preview** at **Mobile** width.
:::

::: tip Key figures as a row
Several counters and sum cards in **Columns** make a row of key figures, the usual foundation for dashboards.
:::

***

## Tabs

Tabs divide a page into areas that visitors switch between freely. A new block starts with two tabs. You fill each tab like a page: type, "/" for the block picker, move blocks.

| Action | Label |
|---|---|
| Create a tab | **Add tab** |
| Name a tab | **Rename tab** |
| Change the order | **Move tab left** / **Move tab right** |
| Show a tab only under a condition | **Show when…** |
| Remove a tab | **Delete tab** |
| Colour | **Colours…** in the block menu, there **Tab colour** |

The actions for the open tab are in the **Tab options** menu. Deleting asks first: *The tab and everything in it are deleted.*

If the block has no tabs, it says: *This block has no tabs yet. Add one to fill it with content.*

If a tab contains inputs that still need checking, the page marks it: *This tab has fields that need your attention.*

::: tip What tabs are good for
For areas that are **independent** of each other and viewed in any order: "Overview", "Details", "Documents".

For a process with an order, use the **Stepper** instead.
:::

***

## Stepper

A stepper leads visitors through the areas of a page one after the other, for example through an application or a checklist. A new block starts with two steps. You fill each step like a page.

| Action | Label |
|---|---|
| Create a step | **Add step** |
| Name a step | **Rename step** |
| Change the order | **Move step earlier** / **Move step later** |
| Show a step only under a condition | **Show when…** |
| Remove a step | **Delete step** |
| Colour | **Colours…** in the block menu, there **Step colour** |

The actions for the open step are in the **Step options** menu. Deleting asks first: *The step and everything in it are deleted.*

Visitors move with **Back** and **Next**. **Next** checks the inputs of the open step first. A step with open inputs is marked: *This step has fields that need your attention.*

### Two settings

The **Step options** menu holds two switches for the whole block:

| Setting | Effect |
|---|---|
| **Steps in order** | Visitors go through the steps in the given order and skip none. |
| **Steps listed vertically** | The list of steps stands beside the content instead of above it. |

In the editor you open every step in any order, even when **Steps in order** is on.

::: tip Order for processes
**Steps in order** suits applications, onboarding and anything where a later step builds on an earlier one.

Without the switch, visitors can jump between the steps. That is more pleasant when the steps only serve as structure.
:::

::: tip Swap tabs and stepper
**Turn into** in the block menu turns tabs into a stepper and back. The areas and their content stay.
:::

→ Rules for tabs and steps: [Conditional visibility](/en/seiten/sichtbarkeit#showing-and-hiding-entire-sections)

***

## Which layout for what

| Goal | Layout |
|---|---|
| Key figures side by side | **Columns** with *Wrap content* |
| Several independent areas | **Tabs** |
| Guided process with an order | **Stepper** with *Steps in order* |
| Structure with a free order | **Stepper** without *Steps in order* |
| Long text page | no layouts, just headings |

## Example: building a dashboard

```
Heading 1                    "Sales"
Columns                      (Wrap content on)
├── Counter                  open inquiries
├── Sum card                 order value
└── Doughnut chart           by status
View                         detail table
```

## Next

* [Block overview](/en/seiten/bloecke)
* [Page layout](/en/seiten/seitenlayout)
* [Embedding views and evaluations](/en/seiten/auswertungen)
