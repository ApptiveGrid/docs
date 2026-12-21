---
url: https://docs.apptivegrid.de/en/erste-schritte/schnellstart.md
description: >-
  A complete walkthrough. From an empty Space through Grid, entries, and Form to
  an overview for your team.
---

# Your first app in 15 minutes

This guide builds a complete, small application: an **event registration**. At the end, people can sign up through a link, and you see the status at a glance.

Along the way you get to know the building blocks you will later use for any application of your own: Space, Grid, entries, Form, and View. It closes with a look ahead at the automatic confirmation by Flow.

***

## 1 · Create a Space and Grid (2 minutes)

1. In the Space overview, click **New space** and choose the **Start empty** button under *Build it yourself*. If it is your first Space, **Start empty** is right on the overview.
2. Enter `Events` as the **Name** and confirm with **Create space**.
3. The new Space opens with the note *This space is empty*. Click **New grid**, name it `Registrations`, and confirm with **Create grid**.

![The New space dialog with a name entered and the Create space button](/screenshots/en/erste-schritte/schnellstart/schritt-1-space-anlegen.webp)

The Grid opens in its first View, a **Spreadsheet**.

::: tip Prefer to start with a ready-made solution?
In the **New space** dialog, **Browse templates** leads to ready-made Spaces you can adapt. → [Start with a template](/en/erste-schritte/vorlagen)
:::

→ [Create a Space](/en/spaces/space-anlegen) · [Your first Grid](/en/grids/grid-anlegen)

## 2 · Create fields (3 minutes)

The first field should be called `Name`. If the new Grid already shows a field, open its menu, choose **Edit field**, and rename it.

Then use **Add field** at the right end of the column headers to create these fields:

| Name | Type |
|---|---|
| `Email` | E-mail |
| `People` | Number |
| `Status` | Single select with the options `New`, `Confirmed`, `Cancelled` |

You choose the type while creating the field. For the single select, you enter the options with **Add option**.

![Choosing the column type when creating a field](/screenshots/en/erste-schritte/schnellstart/schritt-2-spaltentyp-waehlen.webp)

The Grid then stands with its fields in place:

![The registrations Grid with its four fields](/screenshots/en/erste-schritte/schnellstart/schritt-2-grid-mit-feldern.webp)

::: tip The type is the most important decision
An e-mail field is made for addresses, a number field lets you calculate, and a single select later becomes the columns of a Kanban board. So choose the type to match the content.

→ [Column types reference](/en/referenz/spaltentypen)
:::

## 3 · Capture your first entries (2 minutes)

Enter two or three test registrations so that you have something to look at in the next steps.

1. Click **Add row** below the table.
2. Type the values straight into the cells, for example `Kim Example`, `kim@example.com`, `2`, and the status `New`.
3. **Open** on a row shows the entry with all its fields at a glance.

→ [Entries](/en/grids/eintraege)

## 4 · Create a Form (3 minutes)

With a Form, guests enter their own details. You no longer type in any registration yourself.

1. In the sidebar, click **Add view or form** below the `Registrations` Grid and choose **Add form**. Name it `Registration` and confirm with **Create form**.
2. The Form opens in the editor. At first it contains all fields of the Grid.
3. In the **Fields** tab, remove the `Status` field.
4. Select `Name` and switch on **Required**. Repeat this for `Email`.
5. In the **Settings** tab, enter a **Title**, such as `Summer party registration`.
6. Save your work with **Save**.

The **Preview** next to the tabs shows the Form the way your guests see it. It does not send answers.

::: tip Status doesn't belong in the Form
The status is an internal detail that you assign, not the person signing up. Whatever the Form doesn't ask for, you fill in later in the Grid.
:::

→ [Create a Form](/en/formulare/formular-erstellen)

## 5 · Share the Form (1 minute)

1. Click **Share** in the editor or in the opened Form.
2. Give the link a name, such as `Summer party`, and confirm with **Create**.
3. Pass the link on with **Copy link** or use the **QR code**, for example on a notice board.
4. Test the Form yourself with **Open form**.

::: danger The link is public
*Anyone with a link can open and submit the form without signing in.* For a summer party, that's intended. For internal or sensitive Forms, restrict access before you pass the link on.

→ [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
:::

Submit the Form once with your own address. The entry appears in the Grid.

::: tip Depends on your plan
How many Forms and links you can create depends on your plan. The application points this out at the relevant place.
:::

→ [Share a Form](/en/formulare/formular-teilen)

## 6 · Get an overview (3 minutes)

Add two more [Views](/en/ansichten/was-ist-eine-ansicht) on the same Grid. Each one answers a different question.

**Kanban "By status"** shows where each registration stands.

1. In the sidebar, click **Add view or form** below the Grid and choose the type **Kanban** under *Add view*.
2. Enter `By status` as the **Name** and confirm with **Create view**.
3. Choose the `Status` field as the **State field**. Each option becomes a lane: `New`, `Confirmed`, `Cancelled`. You drag the cards from one lane to the next.
4. Open **Set up view…** in the menu of the View and choose the `People` field for **Sum per lane**. Now you know how many people are confirmed.

**Spreadsheet "Open"** shows only what is still to be done.

1. In the same way, add another View of the type **Spreadsheet** with the name `Open`.
2. Open **Filter**, choose **Add condition**, and filter the `Status` field for the value `New`.
3. Keep it with **Save filter to view**.

::: tip All Views show the same data
You're not creating copies. Change an entry in the Kanban board, and the change applies to all Views.
:::

→ [Kanban](/en/ansichten/kanban) · [Filter, sort, group](/en/ansichten/filtern-sortieren-gruppieren)

## 7 · Looking ahead: automate the confirmation

With a Flow, every person automatically receives an email after signing up. You create it in the **Flows** area of the Space with **New flow**. The matching trigger is called **New row via form**, the matching action **Send email**. With **Test flow** you try out the sequence before it applies to everyone.

→ [Build your first Flow](/en/flows/ersten-flow-bauen)

***

## What you have now

```
Space "Events"
│
└── Grid "Registrations"
    ├── View "Spreadsheet"          (Spreadsheet)
    ├── View "Open"                 (Spreadsheet, filtered)
    ├── View "By status"            (Kanban)
    └── Form "Registration"         → shared by link
```

A working application: capture through a Form and an overview for your team.

## Natural next steps

| Goal | Path |
|---|---|
| Send the confirmation automatically | [Build your first Flow](/en/flows/ersten-flow-bauen) |
| Link registrations to an event | Second Grid `Events`, [linked](/en/grids/verknuepfungen) |
| Publish an attendee list | [Page with an embedded View](/en/seiten/auswertungen) |
| Bring colleagues on board | [Invite people](/en/zusammenarbeit/personen-einladen) |
| React to changes, such as cancellations | [Triggers of a Flow](/en/flows/trigger) |
| Confirm only after review | [Pages in flows](/en/flows/seiten-in-flows) |

## Next

* [What is ApptiveGrid](/en/erste-schritte/was-ist-apptivegrid): the terms in context
* [The interface at a glance](/en/erste-schritte/oberflaeche)
* [Start with a template](/en/erste-schritte/vorlagen)
