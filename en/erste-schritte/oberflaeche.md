---
url: https://docs.apptivegrid.de/en/erste-schritte/oberflaeche.md
description: >-
  The layout of the ApptiveGrid interface. Space overview, sidebar, top bar,
  account menu, and help.
---

# The interface at a glance

You work faster when you know where things are. ApptiveGrid has the same layout throughout: a **sidebar** for navigation on the left, a **top bar** with the path and the account menu, and the **content area** next to it. What the sidebar shows depends on where you are.

## The Space overview

After signing in, you land on the overview of your Spaces. It greets you with *Welcome, {name}* and shows each Space as a card.

| Element | Function |
|---|---|
| **All spaces** | All Spaces you have access to |
| **My spaces** | Only your own Spaces |
| **Shared with me** | Only Spaces that others have shared with you. They carry the label *Shared*. |
| **New space** | Opens the dialog for creating a Space |
| **Search spaces** | Filters the overview by name as you type |
| **Show as cards** / **Show as list** | Switches between cards and a compact list |

The three filters *All spaces*, *My spaces*, and *Shared with me* are in the sidebar. Search and layout sit above the Spaces.

::: tip Cards or list
With a few Spaces, cards give a clear picture. If you look after many Spaces, for example one per customer project, the list gets you to the right one faster. Your choice is kept in this browser.
:::

### Changing the order

The Spaces you need every day belong at the front. Drag a card or row to the position you want. Alternatively, move a Space through its menu with **Move earlier** and **Move later**. While a search term is entered, the order stays fixed. Empty the search box with **Clear search** first.

### Your first Space

If you don't have a Space yet, the overview asks *What do you want to build today?* and offers a direct start:

* **Use a template** with the **Browse templates** button: *Start straight away with a ready-made solution.*
* **Build it yourself** with the **Start empty** button: *Start with an empty space.*

→ [Create a Space](/en/spaces/space-anlegen) · [Start with a template](/en/erste-schritte/vorlagen)

## Inside a Space

When you open a Space, the sidebar switches to the Space navigation. The name of the Space is at the very top. Clicking it opens **Switch space**: you search for another Space, jump to **All spaces**, or create another one with **New space**.

Below that, the sidebar is divided into three areas:

![The sidebar inside a Space with the Grids, Pages, and Flows areas](/screenshots/en/erste-schritte/oberflaeche/space-navigation.webp)

A new Space first shows the note *This space is empty* with the buttons **New grid**, **From CSV file**, and **New page**.

### Grids

Your data tables. Clicking the arrow in front of a Grid expands its **Views** and **Forms**.

* The **+** next to the *Grids* heading creates a **New grid** or one **From CSV file**.
* **Add view or form** below an expanded Grid offers the View types under *Add view* and, below them, **Add form**.
* Through the menu of a View you rename it, duplicate it, or move it with **Move up** and **Move down**. Grids and Views can also be reordered by dragging.

You collapse and expand the *Grids* and *Pages* sections by their headings.

::: tip Long Grid lists
If a Space contains many Grids, the sidebar shows only some of them at first. **Show all {n} grids** reveals the rest, **Show fewer grids** shortens the list again. You set how many Grids are visible right away in the [Space settings](/en/spaces/navigation).
:::

### Pages

All Pages of the Space, which you use as a portal or as internal documentation. The **+** creates a **New page**. Pages can have sub-pages, which you expand and collapse with the arrow.

### Flows

The **Flows** entry leads to all automations of the Space.

::: tip Adjusting the order
Whether Grids come before Pages or Pages before Grids is set in the [Space settings](/en/spaces/navigation). If your team mainly works with portals, Pages in first place is usually more practical.
:::

### The foot of the sidebar

At the bottom of the sidebar you find, depending on your Role in the Space:

| Element | Function |
|---|---|
| **Share space** | Opens the sharing settings of the Space. → [Inviting people](/en/zusammenarbeit/personen-einladen) |
| **Help and support** | The [help menu](#help-and-support) |
| **Space settings** | → [Space settings](/en/spaces/einstellungen) |

### Adjusting the sidebar

With the button on the left of the top bar you collapse and expand the sidebar (**Collapse sidebar** / **Expand sidebar**). This leaves more room for wide tables. You change the width by dragging the right edge of the sidebar. On narrow screens you open the navigation with **Open navigation**.

## The top bar

The bar above the content shows where you are and leads to your account.

### Breadcrumbs

On the left is the path to the current place, for example Space, Grid, and View. Each level is also a switcher: with **Switch space**, **Switch grid**, and **Switch view** you jump straight to a neighbor without going through the sidebar. A search box in the switcher helps with long lists.

### People with access

Inside a Space, the top bar shows the profile pictures of the people the Space is shared with. A click opens **People with access** with each person's email address and Role. Anyone who may share the Space also finds **Share space** there.

→ [Roles](/en/zusammenarbeit/rollen)

### The account menu

Your profile picture is on the far right. A click opens the account menu:

| Entry | Function |
|---|---|
| **Account settings** | Profile, API keys, plan and billing. → [Account and sign-in](/en/erste-schritte/konto-und-anmeldung#profile) |
| **Organisation settings** | → [Brand](/en/zusammenarbeit/marke), [Organisation](/en/zusammenarbeit/organisation), [Groups](/en/zusammenarbeit/gruppen) |
| **Language** | Sets the interface to **Deutsch** or **English** |
| **Appearance** | **System**, **Light**, or **Dark** |
| **What's new?** | Shows what changed in recent versions |
| **Sign out** | Ends the session |

::: tip Light, dark, or like your device
With **System**, ApptiveGrid follows the setting of your device. If you work in the evening or show a dashboard on a wall screen, choose **Dark**.
:::

## The Grid area

When you open a Grid, you always see a specific **View** of it. You switch between Views through the sidebar or the breadcrumbs.

![The Grid area with sidebar, toolbar, and table](/screenshots/en/erste-schritte/oberflaeche/grid-bereich.webp)

The tools above the table:

![The toolbar above the table](/screenshots/en/erste-schritte/oberflaeche/grid-werkzeugleiste.webp)

| Tool | Purpose |
|---|---|
| **Filter** | Determines which entries are visible |
| **Sort** | Determines the order |
| **Group** | Bundles entries by a field |
| **Fields** | Determines which fields the View shows |
| **Search** | Searches the entries of the View |
| **Share** | Creates a link to the View, also as a QR code |
| Menu of the View | Among others **Download CSV**, **Import CSV…**, **Duplicate**, **Set up view…**, and **Empty state…** |

In the table, **Add field** creates a new column and **Add row** a new row. **Open** on a row shows the entry with all its fields.

→ [Filter, sort, group](/en/ansichten/filtern-sortieren-gruppieren) · [Entries](/en/grids/eintraege)

::: warning If a button is missing
ApptiveGrid shows only the features your Role in the Space allows. If an expected button is missing, check your Role. See [I can't find a button](/en/fehlerbehebung/fehlende-schaltflaechen).
:::

## The Form area

You open a Form in the sidebar below its Grid. **Edit form** leads to the editor. It has three tabs:

* **Fields**: add, arrange, and configure fields and text blocks
* **Pages**: spread the Form over several pages
* **Settings**: title, description, design, and behavior of the Form

Next to them, the **Preview** shows the Form the way respondents see it. With **Share** you manage the links of the Form.

→ [Create a Form](/en/formulare/formular-erstellen)

## The Page area

You put Pages together from blocks: text, images, input fields, embedded Views, and summaries. You open a Page in the sidebar in the *Pages* section.

→ [What are Pages](/en/seiten/was-sind-seiten) · [Create a Page](/en/seiten/seite-erstellen)

## The Flow area

The Flow editor is a canvas with steps and connections. You pick new steps from the groups **Triggers**, **Actions**, and **Helpers**. Every Flow has two tabs: **Editor** for building and **Runs** with the executions so far.

→ [What is a Flow](/en/flows/was-ist-ein-flow) · [Build your first Flow](/en/flows/ersten-flow-bauen)

## Settings

There are two separate settings areas. One belongs to you, the other to a Space.

### Account settings

Apply to **you personally**. You open them in the account menu with **Account settings**:

* **Profile & API keys**: name, email address, profile picture, API credentials, deleting the account
* **Plan & billing**: your plan and the management of your subscription
* **Activity**: what happened in your Spaces. Only administrators of the account see this tab.

→ [Account and sign-in](/en/erste-schritte/konto-und-anmeldung#profile)

### Space settings

Apply to **one Space**. You open them with **Space settings** at the foot of the sidebar. There you find, among other things, the sharing settings, the webhooks, and the links of the Space.

→ [Space settings](/en/spaces/einstellungen) · [External links at a glance](/en/zusammenarbeit/externe-links)

## Help and support

**Help and support** at the foot of the sidebar gathers the ways to get answers:

| Entry | Purpose |
|---|---|
| **Help center** | Opens this documentation in a new tab |
| **What's new?** | Shows what changed in recent versions |
| **Send feedback** | Feedback to the ApptiveGrid team: **Report a bug** or **Share an idea** |
| **E-mail support** | Opens an email to support |
| **Legal** | Legal documents such as **Privacy policy**, **Terms and conditions**, and **Data processing agreement**, where provided |

## Cross-cutting elements

When a new version of ApptiveGrid is ready, the note *A new version is available. Reload to get the latest updates.* appears. With **Reload** you continue on the current version right away.

If some content cannot be loaded, a message with **Try again** appears in its place. With **Report problem** you let the ApptiveGrid team know directly.
