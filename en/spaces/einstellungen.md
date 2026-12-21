---
url: https://docs.apptivegrid.de/en/spaces/einstellungen.md
description: Name, key, icon, plan, navigation, and other settings for a Space.
---

# Space settings

In a Space's settings you decide what the Space is called, how its sidebar is laid out, and who has access. You also see which plan the Space runs on and how many seats are free. Everything that concerns the Space as a whole is in one place.

You can reach the settings in two ways:

* in a Space's sidebar, at the very bottom, via **Space settings**
* on the Space's overview page via **Settings**

The page is titled **Settings** and is organized into tabs:

| Tab | Content |
|---|---|
| **General** | Name, key, icon, plan, navigation, deleting the Space |
| **Sharing** | Who has access to the Space, and pending invitations |
| **Central values** | Values you use in several places in the Space |
| **Webhooks** | Calls to other systems when something happens in a Grid |
| **Scheduled changes** | Changes to rows that are saved at a later time |
| **Links** | All external links of the Space |

Which tabs you see depends on your role in the Space. → [Who can change what](#who-can-change-what)

::: tip Don't confuse this with account settings
Space settings apply to *one Space*. **Account settings** apply to *you personally*. That's where **Profile & API keys** and **Plan & billing** live.

A Space always runs on the plan of its owner. The plan is therefore changed in the owner's account, not in the Space.
:::

## General

The **General** tab is divided into sections. Changes to the name, key, and navigation are saved as soon as you leave the field or press Enter.

### Name, key, and icon

| Field | Meaning |
|---|---|
| **Name** | The name of the Space as shown in the overview and in the sidebar |
| **Key** | A readable identifier for the Space, see below |
| **Icon** | The Space's icon. **Choose icon** opens the picker |

A Space's name is unique among your Spaces. If it is already taken, the application says: *A space with this name already exists.*

About the key, the application says:

> *The key is a readable identifier for this space. You can use it to connect the space to an app.*

You don't need the key for everyday work in the Space. If you leave the field empty, the Space has no key.

→ [Icon, color, and category](/en/spaces/symbol-und-farbe)

![The Space settings on the General tab with name, key and icon](/screenshots/en/spaces/einstellungen/space-einstellungen.webp)

### Plan

The **Plan** section shows who owns the Space and which plan it runs on:

| Field | Meaning |
|---|---|
| **Owner** | Name and email address of the person the Space belongs to, plus their **User ID**, ready to copy |
| **Current plan** | The plan the Space runs on. In a shared Space this field is called **Owner's plan** |
| **Created …** | When the Space was created |

What you can change there depends on whether the Space is yours.

**Your own Space.** The application says: *This space runs on your plan. Change the plan and seats under Plan & billing.* Below that are two buttons:

| Button | Function |
|---|---|
| **Adjust plan and seats** | Opens your subscription management in a new tab |
| **Plan & billing** | Takes you to the plan overview of your account |

**A Space shared with you.** Here you see the information, without the buttons. The application explains why:

> *A space always runs on the plan of its owner. Only the owner can change the plan and seats of this space. Your own plan does not apply here.*

If the application knows the owner's name, it names them in this note. If you need more seats or a different plan in a shared Space, contact the owner.

### Seats

The **Plan** section also shows **Available seats**, the number of seats that are still free:

> *Seats for people with editing rights. Reading is free.*

The owner changes the number of seats via **Adjust plan and seats**.

→ [Seats](/en/zusammenarbeit/sitzplaetze)

### Navigation

Here you decide how many Grids the sidebar shows and whether Grids or Pages come first:

| Setting | Meaning |
|---|---|
| **Grids in the sidebar** | Number of Grids that are visible before the rest are collapsed |
| **Section order** | **Grids before pages** or **Pages before grids** |

→ [Set up navigation](/en/spaces/navigation)

### Danger zone

**Delete space** removes the Space permanently. The application asks for confirmation first and points out the consequences:

> *Deleting this space removes its grids, views, forms and rows. This cannot be undone.*

The section only appears if you are allowed to delete the Space.

→ [Delete a Space](/en/spaces/space-loeschen)

## Sharing

The tab shows *who has access to this space, and invitations still pending*. Here you share the Space with more people and set their role: Reader, Writer, or Admin.

The **Share space** button at the bottom of the sidebar opens the same tab.

→ [Invite people](/en/zusammenarbeit/personen-einladen)

## Central values

Some information is needed in several places in a Space, for example a sender address or a tax rate. As a central value, you maintain it in a single place:

> *Store information you want to use in several places in this space. When you change a value here, it is updated automatically everywhere it is used.*

**Add value** creates a new value. You change existing values on the **Values** tab and confirm with **Save values**.

::: tip Depends on the plan
Adding new values depends on the plan. The application points this out: *Adding central values is part of the Pro plan. Existing values stay editable.*
:::

→ [Use central values in expressions](/en/apptivescript/werte-referenzieren#the-space-s-central-values)

## Webhooks

> *A webhook calls a URL when something happens in a grid of this space.*

This lets you notify another system as soon as entries of a Grid are added, changed, or deleted. **Add webhook** creates a new webhook.

→ [Webhooks](/en/integrationen/webhooks)

## Links

The tab collects the external links of the whole Space:

> *All external links of this space: forms, pages, views and flows.*

::: tip The page for the overview
Here you see in one list which entry points of a Space are open to the outside. Review the list regularly, especially after finished projects, ended campaigns, and staff changes.
:::

→ [External links at a glance](/en/zusammenarbeit/externe-links)

## Scheduled changes

Some changes should only apply later: a new price from the start of the month, a status from Monday. You prepare such changes on the entry, and ApptiveGrid saves them at the chosen time. The tab shows all scheduled changes of the Space in one place:

> *Changes to rows that are saved automatically at a set time.*

**Open grid** takes you to the Grid concerned, **Take back** discards a scheduled change. If nothing is scheduled, the tab explains the way: *To schedule a change, edit a row and choose "Schedule change…" in the menu next to Save.*

::: tip Depends on your plan
*Scheduled changes are part of the Pro plan. Upgrade to Pro to save changes at a later time.*
:::

→ [Scheduling a change](/en/grids/eintraege#scheduling-a-change)

## Who can change what

The application only shows what your role allows. Tabs and buttons you may not use do not appear.

| Role | Space settings |
|---|---|
| **Owner** | All settings, plus plan and seats |
| **Admin** | Settings of the Space. Only the owner changes plan and seats |
| **Reader** | The settings are not offered |

The application sums up the roles like this: *Reader sees everything, writer edits rows, admin also changes structure and settings.*

If a tab or button is missing, check your role first. → [I can't see a button](/en/fehlerbehebung/fehlende-schaltflaechen)

## Next

* [Set up navigation](/en/spaces/navigation)
* [Seats](/en/zusammenarbeit/sitzplaetze)
* [Delete a Space](/en/spaces/space-loeschen)
