---
url: https://docs.apptivegrid.de/en/referenz/glossar.md
description: Every term from ApptiveGrid explained concisely.
---

# Glossary

The most important terms in ApptiveGrid in a sentence or two, each with the way to the detailed page. The names follow the interface of the application.

\[\[toc]]

***

## ApptiveScript

The expression language of ApptiveGrid. You find it in [Formula](/en/grids/berechnete-felder#formula) fields, in rules for conditional visibility, in Flow conditions, in HTML blocks between double curly braces and in the filter of the Flow step **List rows of a grid**. → [What is ApptiveScript](/en/apptivescript/was-ist-apptivescript)

## Block

A building block of a [Page](#page): text, heading, image, input, embedded view, evaluation or layout. Layout blocks such as columns, tabs and steppers contain other blocks.

→ [Block Types](/en/referenz/blocktypen)

## Brand

The branding of your [organisation](#organisation): logos, colours, contact details and the e-mails sent on its behalf. You find it under **Organisation settings** on the **Brand** tab. Part of the **Teams** and **Enterprise** plans.

→ [Brand](/en/zusammenarbeit/marke)

## Branch

A helper step in a [Flow](#flow), a simple if / otherwise: *Follows exactly one path, depending on a condition.* **Multiple branches** *follows every path whose condition holds*.

→ [Branch](/en/flows/router-und-parallel#branch)

## Column type

Determines which values a [field](#field) takes, how they are displayed and filtered and how the field is asked in forms.

Three types calculate their value themselves: *Use linked value*, *Calculate sum* and *Formula*.

→ [Column Types](/en/referenz/spaltentypen)

## Entry

A row in a [Grid](#grid), such as a customer, an order or a registration. Some hints in the application also call an entry a *row*.

→ [Creating and editing entries](/en/grids/eintraege)

## Field

A column of a [Grid](#grid). Every field has a [column type](#column-type). *Field* and *column* mean the same thing.

→ [Creating and changing fields](/en/grids/felder)

## Field key

A short, readable identifier of a [field](#field), independent of its name. The hint in the field dialog: *For the API and form links.* You enter it under **Advanced settings** as **Key**; you maintain all keys of a Grid with **Edit field keys…**.

Not to be confused with the [input key](#input-key) on pages.

→ [Field key](/en/grids/felder#field-key)

## Filter

A rule in a [View](#view) that determines which entries are visible. A condition consists of field, operator and value. Several conditions can be combined in groups, up to three levels deep.

A **temporary filter** applies only to you, on top of the saved filter, and is not saved in the view. A **saved filter** belongs to the view and applies to everyone who opens it.

→ [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren) · [Filter Conditions](/en/referenz/filterbedingungen)

## Flow

An automated process made up of [steps](#step). It starts with exactly one [trigger](#trigger), followed by actions and helpers. Every execution is a [run](#run).

→ [What is a Flow](/en/flows/was-ist-ein-flow)

## For each item

A helper step in a [Flow](#flow): *Runs the following steps for each item of a list.* This way a Flow sends its own e-mail for each listed entry, for example. **Join iterations** continues together afterwards.

→ [For each item](/en/flows/router-und-parallel#for-each-item)

## Form

An input form for a [Grid](#grid). It creates new entries or edits existing ones. People filling it in don't need an ApptiveGrid account unless access is restricted.

→ [Creating a Form](/en/formulare/formular-erstellen)

## Grid

A table with structured data, the data store of a [Space](#space). Every field has a fixed type.

Not to be confused with the [View](#view), which only determines the display.

→ [Your first Grid](/en/grids/grid-anlegen)

## Group

A team of your [organisation](#organisation), such as *Field service* or *Warehouse*. Groups assign entries to a team through the field types *Group* and *Groups*, filter views by the groups of the signed-in person and restrict links to certain teams.

Not to be confused with the [grouping](#grouping) of a view and the condition groups of a filter.

→ [Groups](/en/zusammenarbeit/gruppen)

## Grouping

Bundles the entries of a spreadsheet by the values of a field. In the footer of each group you can show one evaluation per column: **Sum**, **Average**, **Minimum**, **Maximum**, **Filled**, **Empty**, **Checked**, **Unchecked**.

→ [Grouping](/en/ansichten/filtern-sortieren-gruppieren#grouping)

## Input key

The name under which the answer of an input on a [page](#page) is stored and passed on. Rules for conditional visibility and [Flows](#flow) address an input by it. You set it in the input's block menu with **Key…**; **Input keys…** in the page menu shows all keys of a page.

Not to be confused with the [key of a field](#field-key).

→ [The input key](/en/seiten/eingabebloecke#the-input-key)

## Link

An address through which people outside a Space open a form, a page, a view or a Flow. The **Links** tab in the Space settings shows *all external links of this space*.

→ [External links overview](/en/zusammenarbeit/externe-links)

## Link (relationship)

A connection between entries of two [Grids](#grid). Two types: *Link record* (one target) and *Link multiple records* (several targets). Links have one level. How you still bring data together across several Grids is described under [The limit: no nested links](/en/grids/verknuepfungen#the-limit-no-nested-links).

→ [Linking Grids](/en/grids/verknuepfungen)

## Organisation

Brings together the accounts of your company: members, admins, sign-in and [groups](#group). An organisation has its own address, such as `company.apptivegrid.de`. You find everything under **Organisation settings** on the **Organisation** tab. Part of the **Teams** and **Enterprise** plans.

→ [Manage your organisation](/en/zusammenarbeit/organisation)

## Page

An interface assembled from [blocks](#block), such as a manual, a dashboard or an input form. Shared through a link, it becomes a [Portal](#portal).

::: tip Three meanings
"Page" appears with three meanings:

1. **Page**: this entry
2. **Form page**: a section of a form with several pages
3. **Flow form page**: the Flow step that shows a page and waits for the input
   :::

→ [What are pages](/en/seiten/was-sind-seiten)

## Plan

The plan a [Space](#space) runs on. *A space always runs on the plan of its owner.* That is why only the owner changes the plan and the [seats](#seat). You see the plan of a Space in the Space settings, in the **Plan** section.

→ [Space settings](/en/spaces/einstellungen#plan)

## Portal

A [Page](#page) shared through a link. Visitors don't need an ApptiveGrid account and always see the current data. In the application this step is called **Share**.

→ [Publishing a Portal](/en/seiten/portal-veroeffentlichen)

## Role

Determines what a person may do in a [Space](#space). There are four roles: **Reader**, **Writer**, **Admin** and **Owner**. You assign the first three when sharing; the Owner is the person the Space belongs to.

*Reader* is free. People with editing rights take up a [seat](#seat).

→ [Roles](/en/zusammenarbeit/rollen)

## Run

A single execution of a [Flow](#flow). All runs are listed on the Flow's **Runs** tab. Every run has a state: *Created*, *Running*, *Waiting*, *Done* or *Failed*.

→ [Run history](/en/flows/durchlaufhistorie)

## Scheduled change

A change to an [entry](#entry) that ApptiveGrid saves only at a chosen time, such as a new price from the first of the month. You schedule it in the entry's detail view with **Schedule change…**. The **Scheduled changes** tab in the Space settings shows all scheduled changes of a [Space](#space).

The hint in the application: *Scheduled changes are part of the Pro plan. Upgrade to Pro to save changes at a later time.*

→ [Scheduling a change](/en/grids/eintraege#scheduling-a-change)

## Seat

A seat in the [plan](#plan) stands for one person with editing rights in a [Space](#space). The application sums it up: *Seats for people with editing rights. Reading is free.*

→ [Seats](/en/zusammenarbeit/sitzplaetze)

## Space

The top-level unit in ApptiveGrid. A Space contains Grids, pages and Flows. [Roles](#role) apply per Space, and every Space runs on the [plan](#plan) of its owner.

→ [Create a Space](/en/spaces/space-anlegen)

## Step

A single element of a [Flow](#flow). The **Add step** list is divided into **Triggers**, **Actions**, **Helpers** and **Integrations**.

→ [Actions](/en/flows/aktionen)

## Timeline

A view type that shows linked entries as bars on a time scale, one row per room, person or machine. The Timeline depends on your plan.

→ [Timeline](/en/ansichten/timeline)

## Trigger

The event that starts a [Flow](#flow), such as a new entry, a submitted form or a fixed time. Every Flow has exactly one trigger. → [Trigger](/en/flows/trigger)

## View

A specific presentation of a [Grid](#grid): which entries are visible (filter), in what order (sorting), how they are bundled (grouping) and which fields appear.

A view does not change the data. There are seven view types: Spreadsheet, Kanban, Calendar, Map, Gallery, List and [Timeline](#timeline).

→ [What is a View](/en/ansichten/was-ist-eine-ansicht)

## Webhook

Two meanings, depending on the direction:

* **Outgoing**: ApptiveGrid calls an address when something happens in a Grid. Set up in the Space settings on the **Webhooks** tab.
* **Incoming**: the Flow trigger **Webhook**, through which another system starts a Flow.

→ [Webhooks](/en/integrationen/webhooks) · [Start a Flow via Webhook](/en/flows/webhook-trigger)
