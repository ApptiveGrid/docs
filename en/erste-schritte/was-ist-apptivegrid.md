---
url: https://docs.apptivegrid.de/en/erste-schritte/was-ist-apptivegrid.md
description: >-
  The core concepts of ApptiveGrid — Space, Grid, Entry, Field, View, Form,
  Page, and Flow.
---

# What is ApptiveGrid

ApptiveGrid is a platform that lets you work without writing code. You manage structured data, capture it through forms, automate workflows, and deliver the result as a portal or embedded application.

This page explains the terms that recur throughout the documentation and the interface. If you're new, read it first — every other page assumes you know these terms.

## The basic model in four steps

ApptiveGrid follows one continuous flow:

1. **Data** lives in a **Grid** — a table.
2. **Capture** happens through **Forms**, which write to a Grid.
3. **Automation** is handled by **Flows**, which react to events.
4. **Delivery** happens through **Pages**, which you publish as a **Portal**.

All of this lives inside a **Space**.

## The terms in detail

### Space

A Space is the top-level organizational unit. It contains Grids, Pages, and Flows.

The Space is also the unit that access rights are tied to. When you invite someone, you invite them into a Space, not into a single Grid. A Space runs on the plan of the person who owns it.

Typical breakdown: one Space per team, per project, or per client.

![The overview of a Space with its Grids, a page and a Flow](/screenshots/en/erste-schritte/was-ist-apptivegrid/ueberblick.webp)

### Grid

A Grid is a table of structured data. It's what you know from a spreadsheet — except that every column has a fixed type.

A Space can contain any number of Grids, and Grids can be linked to one another.

### Entry

An Entry is a row in a Grid. In the German interface it's called *Eintrag*.

::: tip Terms that mean the same thing
In many places the interface says *row* instead of "Entry", for example in *Add row* or *Group rows*. It also uses *record*, for example in the field type *Link record*. It always means the same thing: a row in a Grid.
:::

### Field

A Field is a column of a Grid. Every Field has a **Column type**, which determines which values are allowed and how they're displayed, filtered, and sorted.

There are column types for text, numbers, dates, select lists, files, addresses, signatures, links to other Grids, and calculated values. You'll find the full list in the [Column types reference](/en/referenz/spaltentypen).

**Column** means the same thing as Field. The interface uses both.

### View

A View is a specific representation of a Grid. It determines:

* which Entries are visible (filter),
* what order they appear in (sorting),
* how they're bundled (grouping),
* which columns are visible and in what order.

Crucially: **a View doesn't change the data.** It's a lens on the same Grid. Multiple Views on one Grid show the same Entries in different ways.

There are seven View types: Spreadsheet, Kanban, Calendar, Map, Gallery, List, and Timeline. Details under [What is a View](/en/ansichten/was-ist-eine-ansicht).

::: warning Don't confuse Grid and View
This is the most common point of confusion in ApptiveGrid.

* The **Grid** holds the data. Delete it, and the data is gone.
* A **View** holds only display rules. Delete it, and the data remains.

The interface says so explicitly when you delete. For a View: *The view is removed. The rows stay in the grid.* For a Grid: *The grid with all its rows, views and forms is deleted. This cannot be undone.*
:::

### Form

A Form is an input mask for a Grid. You choose which fields to ask for, design its appearance, and share the Form as a link, QR code, or embedded on your website.

Forms can create new Entries or edit existing ones.

People who fill out a Form need **no ApptiveGrid account** — unless you've explicitly restricted access.

### Page and Block

A **Page** is a freely composed interface. You build it from **Blocks**: headings, text paragraphs, images, input fields, embedded views, reports, layout containers.

Publish a Page, and you get a **Portal** — a standalone web page you can share or embed in your website.

::: tip "Page" has three meanings
Watch for this as you read the interface:

1. **Page (Portal)** — an interface built from Blocks. This is what the chapter [Pages and Portals](/en/seiten/was-sind-seiten) covers.
2. **Form page** — a section within a multi-page Form.
3. **Flow page** — a page that a Flow shows to a person for input.

This documentation always names them explicitly.
:::

### Flow

A Flow is an automated workflow. It's made up of **Steps** that run one after another.

Every Flow starts with a **Trigger**, the triggering event. For example: a new Entry was created, a Form was submitted, or an external system made a call.

**Actions** follow: send an email, update an Entry, call another system. **Helpers** such as *Branch*, *For each item*, and *Join all* control the flow.

A single execution of a Flow is called a **Run**. You find all runs in the *Runs* tab of the Flow.

### Link

A Link is an externally shareable address. ApptiveGrid generates Links for Forms, Views, Pages (Portals), Flow starts, and invitations.

All Links of a Space are visible in one place — see [External links at a glance](/en/zusammenarbeit/externe-links). This is the most important page when you want to check what's reachable from outside.

## How the pieces fit together

A typical setup looks like this:

```
Space "Events"
│
├── Grid "Registrations"
│   ├── View "All registrations"       (Spreadsheet)
│   ├── View "Open"                    (Spreadsheet, filtered)
│   ├── View "By date"                 (Calendar)
│   └── Form "Registration"            → writes new entries
│
├── Grid "Events"
│   └── linked with "Registrations"
│
├── Flow "Send confirmation"
│   ├── Trigger: New row via form
│   └── Action:  Email to the registering person
│
└── Page "Attendee portal"             → published as a portal
    └── Block: embedded "Open" view
```

The registration comes in through the Form, lands as an Entry in the Grid, triggers the Flow, and shows up in the Portal. All within the same Space.

## What to do next

* [The interface at a glance](/en/erste-schritte/oberflaeche) — where to find what
* [Your first app in 15 minutes](/en/erste-schritte/schnellstart) — a full walkthrough example
* [Your first Grid](/en/grids/grid-anlegen) — if you'd rather dive straight into data

All the terms again in one place: [Glossary](/en/referenz/glossar).
