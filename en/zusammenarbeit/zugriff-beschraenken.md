---
url: https://docs.apptivegrid.de/en/zusammenarbeit/zugriff-beschraenken.md
description: Decide who can open form, page, view, and Flow links.
---

# Access to shared content

With a link you bring in people who don't work in your Space: customers fill in a form, partners see a view, the team opens a page. For every link you decide who can open it: anyone, only signed-in people, only the members of your Space, or only those who know a username and password.

::: warning A new link is open to anyone
Without further settings, a link uses the **Anyone** option: *Anyone who has the link can open it.* This also holds when the link is forwarded or copied into a chat.

For content that is not meant for everyone, choose one of the other options.
:::

## One dialog for all links

The setting works the same for every link, whether it belongs to a form, a page, a view, or a Flow. Every link has the **Access** button. It opens the dialog **Who can open this link?**

You find the button wherever you manage links:

* under **Share** on the form, the page, and the view
* on the trigger of a Flow
* collected for the whole Space under **Space settings → Links** ([External links at a glance](/en/zusammenarbeit/externe-links))

## The four options

| Option | Explanation in the application | Suited for |
|---|---|---|
| **Anyone** | *Anyone who has the link can open it.* | public sign-ups, contact forms, surveys |
| **Only signed-in users** | *Only people signed in to ApptiveGrid can open the link.* | content you don't want to provide anonymously |
| **Only collaborators of this space** | *Only people who were added to this space can open the link.* | internal use: leave requests, incident reports, team pages |
| **Username and password** | *Visitors need the username and password you set below.* | customers and partners without an ApptiveGrid account |

Choose an option and confirm with **Save access**.

Afterwards a badge on the link shows what applies: *Anyone*, *Signed-in users*, *Collaborators*, or *Password*.

::: tip Any role is enough
For **Only collaborators of this space**, what counts is that the person was added to the Space. The *Reader* role is enough for that. So you don't have to give anyone editing rights just so they can fill in an internal form, and it takes up no [seat](/en/zusammenarbeit/sitzplaetze).
:::

::: tip Signed in does not mean invited
**Only signed-in users** requires an ApptiveGrid account, but no share of your Space. If only your team should get in, choose **Only collaborators of this space**.
:::

::: tip Narrowing access to individual teams
If your account belongs to an organisation (plans **Teams** and **Enterprise**), a link can additionally be restricted to the members of specific groups. → [Groups](/en/zusammenarbeit/gruppen#restricting-links-to-groups)
:::

![The access dialog of a link with its four options](/screenshots/en/zusammenarbeit/zugriff-beschraenken/zugriff.webp)

## Username and password {#views-and-portals-username-and-password}

With this option you assign a dedicated pair of **Username** and **Password** for exactly this link. Recipients don't need an ApptiveGrid account. The option is available for all links, including forms.

1. Open **Access** on the link.
2. Choose **Username and password**.
3. Enter **Username** and **Password**.
4. Confirm with **Save access**.

The application then shows the credentials once more, with buttons to copy them:

> **Save these credentials now**
>
> *The link now asks for this username and password.*

::: warning You will not see the password again
The application points this out explicitly:

> *For security reasons the password cannot be shown after you close this dialog. Copy it now and share it with care. You can set new credentials at any time.*

Note the credentials down in a safe place right away. You can set new credentials at any time via **Access**.
:::

::: tip Separate credentials per audience
Create several links for the same content and give each its own credentials, for example one link per partner company. That way you change the access of one audience without sending everyone else a new password. How many links are possible per form, page, or entry depends on the plan.
:::

## What visitors see

| Setting of the link | When opening |
|---|---|
| **Anyone** | The content opens directly. |
| **Only signed-in users**, **Only collaborators of this space** | Whoever is not signed in sees **Sign in required** with the text *This link is only available to signed-in users or to collaborators of the space.* and the **Sign in** button. |
| **Username and password** | The note **This link is protected** asks for the credentials: *Enter the username and password you received with the link.* In the dialog **Sign in to continue**, **Username** and **Password** are entered and confirmed with **Continue**. |

If the details don't match, the dialog reports: *The username or password is not correct.*

## What a shared view shows

Visitors of a shared view see the entries read-only. The application describes it like this:

> *Visitors only see what this view shows.*

So filters and the selection of fields determine what is visible to the outside. Create a separate view for each audience, for example *Open orders customer North*.

::: tip Keep confidential data separate
Combine a filtered view with an access restriction. Data that needs special protection is best kept in its own Grid or Space.
:::

## Choosing the right option

| Situation | Recommendation |
|---|---|
| Public sign-up form | Form link, **Anyone** |
| Customer feedback via QR code | Form link, **Anyone** |
| Internal form for the team | Form link, **Only collaborators of this space** |
| Status overview for a customer | View link, **Username and password** |
| Public information page | Page link, **Anyone** |
| Page only for partners | Page link, **Username and password** |
| Page only for one department | Page link, **Only collaborators of this space**, with [groups](/en/zusammenarbeit/gruppen#restricting-links-to-groups) if needed |
| Working on the data together | no link: [invite](/en/zusammenarbeit/personen-einladen) people to the Space |

## Links with the "Custom access" badge

If a link carries the **Custom access** badge, it has a setting outside the four options. The dialog says: *This link has a setting this dialog cannot show. Pick an option to replace it.* Choose one of the four options and save. After that, a clear setting applies.

## Check regularly

The page [External links at a glance](/en/zusammenarbeit/externe-links) lists the links of a Space in one place: form links, edit links, page links, view links, and Flow triggers. Each link shows the badge for its access.

::: tip Make it routine
Go through this list at regular intervals and delete what's no longer needed, especially after completed projects, finished campaigns, and staffing changes.
:::

## Next

* [External links at a glance](/en/zusammenarbeit/externe-links)
* [Groups](/en/zusammenarbeit/gruppen)
* [Inviting people](/en/zusammenarbeit/personen-einladen)
* [Roles](/en/zusammenarbeit/rollen)
* [Sharing a form](/en/formulare/formular-teilen)
