---
url: https://docs.apptivegrid.de/en/seiten/seite-erstellen.md
description: Create pages, insert and arrange blocks, and use settings and the preview.
---

# Creating and editing a page

A page takes only a few steps: create it, start typing, add blocks. The editor feels like a text document. Everything beyond text comes from the block picker.

## Creating a page

1. In the sidebar, click **New page** in the **Pages** section.
2. Enter the name of the page under **Name**.
3. Under **Location**, choose where the page goes:

| Location | Meaning |
|---|---|
| **Top level** | *A page of its own in the sidebar* |
| **Under another page** | *A sub-page of a page you pick below*. You choose the **Parent page** for it. |

4. Confirm with **Create**.

The new page opens for editing right away.

::: tip A sub-page right where it belongs
In the menu of a page in the sidebar, **New sub-page…** creates a page directly under that page. In the editor, the **Sub-page** block inserts a nested page and shows it as a card that leads to the sub-page.
:::

## Inserting blocks

The placeholder of an empty line reads:

> *Type '/' for commands*

Three ways lead to content:

* **Just type.** The text becomes a text block. Press Enter to start the next one.
* **Type "/".** The block picker opens. The block you choose replaces the empty line.
* **Add block below.** The "+" next to a block opens the same picker and inserts the new block below it.

In the picker you filter with the field *Search block types…*. It is divided into five groups: **Basic**, **Layout**, **Data & cards**, **Special** and **Inputs**. After you pick them, some blocks ask for a view, a link or a flow.

The page ends in an empty line (*Write at the end*). A click on it puts the caret at the end.

::: tip Faster than the mouse
"/" plus two or three letters leads straight to the block you want: "tab" finds **Tabs**, "sum" the **Sum card**. The search also takes the name of the group into account.
:::

→ [Block overview](/en/seiten/bloecke)

![The page editor with the block picker open](/screenshots/en/seiten/seite-erstellen/seiten-editor.webp)

## Editing and moving blocks

When you hover over a block, two controls appear next to it: the "+" and a grip. The grip carries the hint *Click for options, drag to move*.

**Clicking** opens the **Block menu**. What it offers depends on the block:

| Entry | Effect |
|---|---|
| **Turn into** | turns a text into a heading and back, and some other blocks into a related form |
| **Align left**, **Align center**, **Align right**, **Justify** | alignment of text and headings |
| **Colours…** | text and background colour of the block |
| **Show when…** | rule for when the block is visible |
| **Move up**, **Move down** | change the order |
| **Move to page…** | put the block at the end of another page of the space |
| **Delete block** | remove the block |

On top of that come the settings of the block itself, for example **Layout settings…** for columns and rows.

**Dragging** the grip changes the order of the blocks.

### Settings next to the block

Settings open as a panel at the right edge. The block stays in view and the page stays usable. The panel closes with **Save** or **Cancel**. On a phone it appears over the lower part of the screen.

## Outline

For longer pages, **Outline** in the page header helps. It shows a list of all blocks next to the page (*Blocks of this page*), indented by their nesting in layouts, tabs and steps.

* A click on an entry jumps to the block.
* The button on an entry opens the block menu of its block.
* Entries can be dragged to change the order.

If a block sits in a tab that is not open at the moment, the outline says *… is not shown right now*.

::: tip When the outline pays off
You don't need it for simple text pages. As soon as you nest layouts, for example columns inside a tab, the outline shows at a glance which block sits inside which.
:::

## Preview

**Preview** in the page header shows the page as visitors of a link see it, at **Desktop** or **Mobile** width. No link needs to exist for it. In the preview you can fill in inputs and walk through steps. Another click on **Preview** takes you back to editing.

## Page settings

The **Page menu** in the page header gathers everything that concerns the page as a whole. You find the same entries in the menu of the page in the sidebar.

| Entry | Purpose |
|---|---|
| **Rename** | name of the page |
| **Icon…** | icon of the page in the sidebar and in the page header |
| **Header image** | image above the page content |
| **Page settings…** | *Appearance, navigation and behaviour of this page.* |
| **Lock page** / **Unlock page** | protect a finished page from changes |
| **Move to…** | put the page under another page |
| **Input keys…** | keys of all inputs of the page |
| **Visibility rules…** | all rules of the page at a glance |
| **Delete page** | remove the page |

The **Page settings** open as a panel next to the page. Every change shows on the page at once and is applied with **Save**:

| Setting | Choice |
|---|---|
| **Background colour** | colour of the page area or *No background (transparent)* |
| **Page layout** | **Centered page**, **Full-width page**, **Card view** |
| **Collapsible navigation** | fold sub-pages in the navigation of a shared page |
| **Show sub-pages as cards** | also show sub-pages as cards in the page |
| **Lock page** | protect the page from changes |
| **Used in flows** | **Verify signed-in account** and **Submit on load** for flow form pages |

→ [Page layout](/en/seiten/seitenlayout) explains each setting in detail.

## Moving a page

**Move to…** opens a list of the pages of the space. You choose the **New parent page**. The page becomes the last sub-page there. Its own sub-pages move with it.

## Conditional visibility

Blocks, tabs and steps can be shown and hidden depending on what is entered on the page. In the block menu, **Show when…** creates a rule. **Visibility rules…** in the page menu lists all rules of a page.

The interface says: *Visibility rules are available on the Pro plan and higher.*

→ [Conditional visibility](/en/seiten/sichtbarkeit)

## Renaming and deleting a page

Both through the page menu. Deleting asks for confirmation:

> *This deletes the page and everything on it. This can't be undone.*

::: danger Check before deleting
"Everything on it" includes the blocks and sub-pages of the page. Check beforehand whether a shared link or a [flow](/en/flows/seiten-in-flows) uses the page.
:::

## Next

* [Block overview](/en/seiten/bloecke)
* [Layout blocks](/en/seiten/layout-bloecke)
* [Publishing a Portal](/en/seiten/portal-veroeffentlichen)
