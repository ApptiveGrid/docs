---
url: https://docs.apptivegrid.de/en/fehlerbehebung/fehlende-schaltflaechen.md
description: >-
  Why controls can be missing or locked in ApptiveGrid, and how to find the
  cause.
---

# I Don't See a Button

"It looks different on my screen than on yours" is one of the most common questions about ApptiveGrid. The cause is almost always found quickly: the role, the plan, or a prerequisite that is still missing.

::: tip The basic principle
As a rule, ApptiveGrid shows a function **only if your role allows it**. This keeps the interface clear.

If a function depends on the plan, it usually stays **visible but locked**. A note then explains which plan unlocks it.
:::

## The four most common causes

### 1 · Your role in the Space

The most common reason. Your [role](/en/zusammenarbeit/rollen) decides what you see. The application sums up the roles like this:

> *Reader sees everything, writer edits rows, admin also changes structure and settings.*

| Role | Not offered are functions for … |
|---|---|
| **Reader** | editing entries, changing the structure, managing the Space settings |
| **Writer** | changing the structure, managing the Space settings |
| **Admin** | deleting the Space, changing plan and seats |

**How to clarify it:** Admins and the Owner manage the roles under **Space settings → Sharing**. There, and at the top right of the Space under **People with access**, they see every person with their role. If you work as a *Reader* or *Writer*, ask an Admin or the Owner to look up your role and adjust it if needed. Who shared a Space with you is shown on the Space's card in the Space overview: *Shared with you by {name}*.

In some places an area stays visible and is open for reading only. The application then says so, for example:

* on a Flow step: *You can look at this step but not change it.*
* on the central values: *You can see the values, but only admins of this space can change them.*

### 2 · The plan

Some functions belong to a particular plan. They are then visible but locked, and a note gives the reason. Examples:

| You want to … | Note from the application |
|---|---|
| add another person with editing rights | *All seats of your plan for people who can edit are taken. Upgrade to add more. Readers are free.* |
| use custom colours for a Space | *Custom colours are available on the Plus plan and higher.* |
| download the QR code as SVG | *Downloading the QR code as SVG is part of the Plus plan and higher.* |

Such notes lead to *Plan & billing* via **Upgrade plan** or **Upgrade now**.

::: tip In a shared Space, the Owner's plan counts
A Space always runs on the plan of its Owner. In a Space that was shared with you, your own plan therefore does not apply. The Space settings say: *Only the owner can change the plan and seats of this space. Your own plan does not apply here.*
:::

### 3 · A prerequisite is still missing

Some functions build on something that must already exist in the Grid. The application then names the next step:

| You want to … | Note from the application |
|---|---|
| set up a field of type **Use linked value** or **Calculate sum** | *Add a link field to this grid first.* |
| set up a Kanban view | *Add a single-select field to the grid first.* |
| set up a calendar view | *Add a date field to the grid first.* |
| set up a map view | *Add a location or address field to the grid first.* |
| set up a timeline view | *Add a field that links multiple records first.* |
| pass on an entry via **Share entry** | *This grid has no form yet. Create a form first, then share entries through it.* |

→ [Linking Grids](/en/grids/verknuepfungen)

### 4 · The view doesn't show everything

If columns or entries are missing, the view itself is often the reason:

| You're missing … | Check |
|---|---|
| columns in a view | Are they hidden in this view? |
| entries | Is the view filtering them out? |

→ [Manage columns](/en/ansichten/spalten-verwalten) · [Filtering, Sorting, Grouping](/en/ansichten/filtern-sortieren-gruppieren)

## Steps to narrow it down

1. **Does a colleague with the Admin role see the function?** Then it's the role.
2. **Is the function visible but locked, and does a note name a plan?** Then it's the plan.
3. **Does the application name a next step, such as a missing field?** Then a prerequisite is missing.
4. **Are you in the right view, and is nothing hidden or filtered there?**

## Typical cases

**"I can't add a column."**
Fields are part of the structure. You need the *Admin* role for that.

**"I can't find the Space settings."**
The Space settings with sharing, links, and webhooks are open to Admins and the Owner. They are not offered to *Readers*.

**"I don't see the switch for turning a Flow on and off."**
The application shows the [switch](/en/flows/was-ist-ein-flow#switching-on-and-off) only if your role allows changing the Flow.

**"There are no forms below the Grid for me."**
For *Readers*, the forms of a Grid do not appear in the sidebar. To fill one in, the [form's link](/en/formulare/formular-teilen) is enough.

**"The Share button is locked in the sharing settings."**
All seats for people with editing rights are taken. Share with the *Reader* role or have the Owner book seats. → [Seats](/en/zusammenarbeit/sitzplaetze)

**"I can't change the plan."**
Only the Owner of the Space can do that: *Only the owner can change the plan and seats of this space.*

**"My colleague sees more columns than I do."**
You're working in different views, or columns are hidden in your view. Hidden columns apply per view, not per person.

## If none of this applies

Support is happy to help. Open **Help and support** in the application; there you find the ways to reach support. → [Help and support](/en/erste-schritte/oberflaeche#help-and-support)

## Next

* [Roles](/en/zusammenarbeit/rollen)
* [Common Error Messages](/en/fehlerbehebung/haeufige-fehlermeldungen)
* [Manage columns](/en/ansichten/spalten-verwalten): hidden columns
