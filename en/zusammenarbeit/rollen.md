---
url: https://docs.apptivegrid.de/en/zusammenarbeit/rollen.md
description: The four roles in an ApptiveGrid Space and what they allow.
---

# Roles

With roles you give every person exactly as much room as their work needs: management reads along, the team maintains the entries, and whoever builds the Space also shapes its structure. Every person in a Space has exactly one **role**.

When [sharing a Space](/en/zusammenarbeit/personen-einladen) you choose the role. The application sums up the choice like this:

> *Reader sees everything, writer edits rows, admin also changes structure and settings.*

## The four roles

| Role | What for |
|---|---|
| **Owner** | the person the Space belongs to. The Space runs on their plan |
| **Admin** | edits content, changes the structure, and manages the Space's settings |
| **Writer** | edits entries, but does not create fields, Grids, views, Flows, or links |
| **Reader** | sees the content without changing it |

You assign *Reader*, *Writer*, and *Admin* when sharing. The *Owner* is the person whose account holds the Space.

::: tip Admin in a Space, Admin for API credentials
[API Credentials](/en/integrationen/api-zugangsdaten) also have a level called *Admin*. These are two separate things: roles apply to people within a Space, API credentials to technical access to your Spaces.
:::

## What the roles allow

The dividing line runs between **content** and **structure**:

* **Content** is the entries in the Grids.
* **Structure** is how the Space is built: Grids, fields, views, forms, pages, Flows, and links.

| | Reader | Writer | Admin | Owner |
|---|:---:|:---:|:---:|:---:|
| See the content of the Space | ✓ | ✓ | ✓ | ✓ |
| Edit entries | – | ✓ | ✓ | ✓ |
| Change the structure, for example create fields, Grids, views, forms, Flows, and links | – | – | ✓ | ✓ |
| Manage the Space settings: sharing, links, webhooks, central values | – | – | ✓ | ✓ |
| Delete the Space | – | – | – | ✓ |
| Change plan and seats | – | – | – | ✓ |

For plan and seats the application says so explicitly: *Only the owner can change the plan and seats of this space.*

::: tip Writer: maintain data without changing the structure
The *Writer* role is meant for everyone who works with the data day to day and edits entries. Fields, Grids, views, Flows, and links are still created by an *Admin*. That keeps the structure of the Space stable, even when many people contribute.
:::

::: tip Readers and forms
The forms of a Grid are part of the structure and do not appear in the sidebar for *Readers*. If a person with the *Reader* role should fill in a form, give them the [form's link](/en/formulare/formular-teilen).
:::

## When a button is missing

As a rule, ApptiveGrid only shows functions that the role allows. This keeps the interface clear: a *Reader*, for example, finds no **Space settings** entry.

In some places an area stays visible and is open for reading only. The application then says so, for example on a Flow step: *You can look at this step but not change it.*

If things look different for a colleague than for you, check the role first.

→ [I can't see a button](/en/fehlerbehebung/fehlende-schaltflaechen)

## Role and cost

The **Reader** role is free. People with editing rights take up a seat in the Owner's plan.

> *Seats for people with editing rights. Reading is free.*

::: tip When in doubt, start with "Reader"
Grant editing rights where they are needed. Whoever should only read data takes up no seat. You can raise the role at any time later.
:::

→ [Seats](/en/zusammenarbeit/sitzplaetze)

## Changing a role

Open **Space settings → Sharing** and change the role in the **People with access** list. The change is saved when you select it.

Whoever gets the *Reader* role no longer takes up a seat.

## Keeping an eye on roles

At the top right of the Space, Admins and the Owner open the **People with access** list. It names every person with e-mail address and role. From there, **Share space** leads to the sharing settings.

## Roles and groups

If your company works with an organisation (plans **Teams** and **Enterprise**), groups come on top. Roles govern what a person may do in the Space. With groups you assign entries to teams, filter views, and restrict links to certain teams. → [Groups](/en/zusammenarbeit/gruppen)

## Next

* [Inviting people](/en/zusammenarbeit/personen-einladen)
* [Seats](/en/zusammenarbeit/sitzplaetze)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
