---
url: https://docs.apptivegrid.de/en/seiten/was-sind-seiten.md
description: >-
  Pages in ApptiveGrid are interfaces built from blocks that you use internally
  or share with a link.
---

# What are pages

A **page** lets you build the interface that fits your task: a handbook for the team, a dashboard with key figures, a data entry screen or an overview for customers. You write a page like a document and compose it from **blocks**: headings, text, images, inputs, embedded views, key figures and layouts.

**Share** creates a link. Anyone who has it opens the page without signing in. This documentation calls a page shared this way a **Portal**. You can also embed it in your own website.

## What pages are good for

| Use | What you need for it |
|---|---|
| Internal documentation, notes, manuals | Text and headings |
| Dashboard with key figures | Counter, sum card, doughnut chart |
| Customer portal with a data overview | Embedded view |
| Custom-built data entry screen | Inputs, combined with text and layout |
| Entry point into a process | Action button or QR code that opens a link |
| Interface within a flow | A page that a flow step displays |

![An overview page with heading, text, counter and an embedded Kanban board](/screenshots/en/seiten/was-sind-seiten/beispielseite.webp)

## Page, form, or view?

Three tools that complement each other. The rule of thumb:

| You want to … | Use |
|---|---|
| Capture data quickly, with no design effort | [Form](/en/formulare/formular-erstellen) |
| Display and edit data in tabular form | [View](/en/ansichten/was-ist-eine-ansicht) |
| Combine several things: text, data, input, evaluation | **Page** |
| An interface with its own structure and layout | **Page** |

::: tip When a page complements the form
Pages offer inputs for text, numbers, selections, dates, files and signatures and combine them with layout, text, images and embedded data. If you want to design a data entry screen freely, a page is the next step.

For simple data capture, the form remains the fastest way: pick fields, share, done.
:::

## Pages and blocks

A page consists of blocks. Some blocks contain other blocks: **Columns** place blocks side by side, **Rows** below each other, **Tabs** and **Stepper** divide the content into sections.

The block picker has five groups:

| Group | Contents |
|---|---|
| **Basic** | Text, headings, sub-page, image |
| **Layout** | Columns, rows, tabs, stepper |
| **Data & cards** | Views, key figures, lists, flow |
| **Special** | Embed, video, action button, QR code, HTML |
| **Inputs** | Inputs that collect answers |

→ [Block overview](/en/seiten/bloecke) · [Block types reference](/en/referenz/blocktypen)

## Sub-pages

A page can contain **sub-pages**. This lets you build multi-level structures: a manual with chapters, a Portal with several areas. The sidebar shows pages and sub-pages as a tree. When you create one, the application shows the note *Sub-pages go four levels deep*.

Two layout blocks divide the content within a page:

* **Tabs**: *Show sub-pages as tabs*
* **Stepper**: *Walk through sub-pages step by step*

The stepper suits guided processes: visitors work through it with **Next** and **Back**.

→ [Layout blocks](/en/seiten/layout-bloecke)

## Editing and preview

Whoever may edit a page writes directly in it. There is no separate edit mode: you open the page and start typing. On touch devices you turn editing on with **Edit** and off again with **Done**. Readers see the page without any editing controls.

**Preview** in the page header lets you check the result at any time:

> *This is how visitors of a share link see the page.*

The preview shows the page at **Desktop** or **Mobile** width. No link needs to exist for it. Another click on **Preview** takes you back to editing.

::: tip Lock finished pages
Once a page is finished, **Lock page** in the page menu protects it from accidental changes. The page then appears as visitors see it. **Unlock page** makes it editable again. → [Page layout](/en/seiten/seitenlayout#editing-and-access)
:::

::: tip "Page" has three meanings
When reading the interface, pay attention to which one is meant:

1. **Page**: what this chapter is about.
2. **Form page**: a section within a multi-page [form](/en/formulare/mehrseitige-formulare).
3. **Flow form page**: a page that a [flow](/en/flows/seiten-in-flows) displays for someone to fill in or read. It is a page in the sense of 1, built into a process.
   :::

## From page to Portal

A page is initially visible only to people with access to the space. With **Share** in the page header you create a link with **New link**:

> *Anyone with a link can open the page without signing in.*

→ [Publishing a Portal](/en/seiten/portal-veroeffentlichen)

## Where pages live

Pages belong to a **space** and appear in the sidebar under **Pages**. Whether the navigation lists the grids or the pages first is set in the [space settings](/en/spaces/navigation).

## Next

* [Creating and editing a page](/en/seiten/seite-erstellen)
* [Block overview](/en/seiten/bloecke)
* [Publishing a Portal](/en/seiten/portal-veroeffentlichen)
