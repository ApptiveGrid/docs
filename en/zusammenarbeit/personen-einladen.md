---
url: https://docs.apptivegrid.de/en/zusammenarbeit/personen-einladen.md
description: Share a Space with colleagues, manage invitations, and revoke access again.
---

# Inviting people

Work on the same data together: share a Space with your team, and everyone sees the same state. The [role](/en/zusammenarbeit/rollen) decides for each person whether they read along, edit entries, or help shape the Space.

In ApptiveGrid you always share a whole **Space**, not a single Grid or form.

::: warning A share applies to the whole Space
Whoever has access to a Space sees its content within the limits of their role.

If certain people should only see a subset, there are two ways:

1. Put the data in a **separate Space**.
2. Instead of a share, provide a [link to a view, a page, or a form](/en/zusammenarbeit/zugriff-beschraenken).
   :::

## Where to find sharing

Sharing is a tab of the Space settings: **Space settings → Sharing**. The application describes it like this:

> *Who has access to this space, and invitations still pending.*

A faster way is **Share space** in the Space's sidebar. The button takes you straight to this tab. At the top right of the Space, the application also shows the **People with access** and offers **Share space** there as well.

The tab is visible to people with the **Admin** role and to the **Owner**.

## Sharing a Space

In the **Share with** section:

1. Enter the person's **E-mail** address.
2. Choose the **Role**: *Reader*, *Writer*, or *Admin*.
3. Decide how the person gets access (see the table).

| Way | Button | What happens |
|---|---|---|
| Share directly | **Share** | *They get access right away, without a notification.* |
| **Share by invitation** (box ticked) | **Invite** | *They get an e-mail and must accept the invitation before they have access.* |

For choosing the role, the application gives this guidance:

> *Reader sees everything, writer edits rows, admin also changes structure and settings.*

::: tip Shared directly? Let them know
When you share directly, ApptiveGrid sends no message. Give the person a quick heads-up. They will find the Space in their Space overview under **Shared with me**.
:::

![The Sharing tab with an address entered and the role reader](/screenshots/en/zusammenarbeit/personen-einladen/einladen.webp)

### When there is no account for the address yet

Sharing directly requires an ApptiveGrid account. If none exists for the address yet, the application offers the fitting way right away:

> *No account exists yet for {email}. Send an invitation instead?*

With **Send invitation**, the invitation goes to this address by e-mail.

## Managing shares and invitations

The tab shows two lists:

| List | Content | What you do there |
|---|---|---|
| **People with access** | everyone the Space is shared with, with their role | change the role, remove the person |
| **Pending invitations** | invitations that were sent and not yet accepted | withdraw the invitation |

You change a person's role right in the list. The change is saved when you select it.

### Withdrawing an invitation

Choose **Withdraw** next to the invitation and confirm. The application points out:

> *The invitation link stops working.*

## Revoking access

Remove the person in the **People with access** list and confirm with **Remove**.

> *They lose access to this space right away.*

::: warning Check shared links separately
Removing a person ends their share of the Space. Links to forms, views, and pages are independent of that: a link set to **Anyone** can still be opened by every person who has it.

After a staffing change, go through the [links of the Space](/en/zusammenarbeit/externe-links).
:::

## Notes while sharing

| Note from the application | Meaning |
|---|---|
| *This space is already shared with this person.* | The person already has access. Change their role in the *People with access* list instead. |
| *You cannot share a space with yourself.* | You entered your own address. |
| *No account exists yet for {email}. Send an invitation instead?* | There is no account for the address yet. Check the spelling or choose **Send invitation**. |

## When seats aren't enough

People with the *Writer* and *Admin* roles take up a **seat** in the Owner's plan. When all seats are taken, sharing as *Reader* remains possible. For the *Writer* and *Admin* roles the button is then locked, and the application explains:

> *All seats of your plan for people who can edit are taken. Upgrade to add more. Readers are free.*

Often the *Reader* role is already the solution: whoever only needs to look at data doesn't need a seat.

→ [Seats](/en/zusammenarbeit/sitzplaetze)

## Accepting an invitation

Whoever is added by invitation gets an e-mail and has access as soon as the invitation is accepted. For that, the person needs an [ApptiveGrid account](/en/erste-schritte/konto-und-anmeldung#creating-an-account). Shared Spaces are listed in the Space overview under **Shared with me**.

## Leaving a share

If you no longer need a Space that was shared with you, take it off your list yourself: in the Space overview, open the Space's menu and choose **Leave share**.

> *The space disappears from your list. The owner's space and its data are not deleted, and you can only open it again if you are invited again.*

## Next

* [Roles](/en/zusammenarbeit/rollen)
* [Seats](/en/zusammenarbeit/sitzplaetze)
* [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)
* [Groups](/en/zusammenarbeit/gruppen)
