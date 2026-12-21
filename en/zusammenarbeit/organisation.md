---
url: https://docs.apptivegrid.de/en/zusammenarbeit/organisation.md
description: >-
  Manage the members, admins, sign-in and groups of your organisation in one
  place.
---

# Manage your organisation

The **organisation** brings together the accounts of your company. In one place you see who belongs to it, who may manage it and how your colleagues sign in — regardless of which Spaces they work in.

You find everything in the account menu under **Organisation settings**, on the **Organisation** tab:

| Section | What it is for |
|---|---|
| **Admins** | who may manage the organisation |
| **Members** | the accounts that belong to the organisation |
| **Sign-in** | how the accounts sign in and whether new accounts can be created |
| **SCIM provisioning** | take over accounts and groups from your company's directory |
| **Groups** | the teams of the organisation → [Groups](/en/zusammenarbeit/gruppen) |

::: tip Included in the Teams and Enterprise plans
The organisation with its own address, member management, sign-in settings and groups is part of the **Teams** and **Enterprise** plans.
:::

## Your organisation's own address

An organisation gets its own address. Your colleagues then no longer sign in at `app.apptivegrid.de` but under your company's name — for example `company.apptivegrid.de`. Your organisation's sign-in settings apply there, and your [brand](/en/zusammenarbeit/marke) appears there.

The **Organisation** tab appears when you are signed in through this address. Otherwise the note reads:

> *You are not signed in for an organisation*

In that case, sign in at your organisation's address.

## Who sees what

* **All members** see the name of the organisation and its groups.
* **Organisation admins** also see admins, members, sign-in and SCIM provisioning, and maintain members and groups.
* Some settings are reserved for **tenant admins** — the people who set up your organisation. The interface says so in the relevant place, for example with *Only tenant admins can change these settings.* In that case, turn to your contact person or to **support@apptivegrid.de**.

## Name of the organisation

Organisation admins change the name with **Rename organisation**. Below the name is [your organisation's address](#your-organisation-s-own-address); **Copy hostname** puts it on the clipboard — handy for sending it to new colleagues.

## Admins

The **Admins** section lists the accounts with the admin role. Your own account is marked **You**.

**Add an admin by e-mail** makes an account of the organisation an admin; **Remove** takes the role away again. The confirmation reads:

> *{name} stays in the organisation but can no longer manage it.*

Naming and removing admins is reserved for tenant admins:

> *Only tenant admins can name or remove organisation admins.*

## Members

The **Members** section shows the accounts that belong to the organisation, with name and e-mail. Admins are marked **Admin**.

**Remove** takes an account out of the organisation:

> *{name} loses the membership in this organisation and in its groups. The account itself stays.*

ApptiveGrid protects two cases:

* The last admin can't be removed: *This account is the last admin of the organisation. Name another admin first.*
* Accounts from your company's directory are managed there: *This account came through the identity provider (SCIM) and can only be removed there.*

A tenant admin adds new accounts with **Add an account**. If the accounts are managed via SCIM, they are created automatically:

> *The accounts of this organisation are managed by the identity provider (SCIM). They cannot be added here.*

## Sign-in

The **Sign-in** section defines *how the accounts of this organisation sign in and whether new accounts can be created*:

| Setting | Meaning |
|---|---|
| **Allow new accounts** | *People can register, or get an account on their first sign-in through a provider.* |
| **Allow sign-in with password** | *Accounts can sign in with their e-mail address and password.* |
| **Sign-in providers** | sign-in through **Microsoft**, **Google** or **Apple** |

For Microsoft and Google, sign-in can be narrowed to your company:

* **Entra tenant ID (optional)** — *Only accounts of this Microsoft Entra tenant can sign in. Personal Microsoft accounts are refused.*
* **Google Workspace domain (optional)** — *Only accounts of this Google Workspace can sign in. Gmail accounts are refused.*

This makes sure only accounts of your company get access.

ApptiveGrid takes care that nobody locks themselves out. A setting with which nobody could sign in can't be saved (*Nobody could sign in*), and before password sign-in is switched off there is a note:

> *Accounts that sign in with a password can no longer sign in once you save, yours too if you do.*

Organisation admins see the settings; tenant admins can change them.

→ [Sign in with Microsoft](/en/erste-schritte/anmeldung-mit-microsoft)

## SCIM provisioning

With SCIM, your company's directory creates accounts and groups in ApptiveGrid itself and keeps them current. New colleagues have their account as soon as they are in the directory, and whoever leaves the company loses access there.

The section shows the **SCIM endpoint** and the state: **No SCIM yet.** or **SCIM active**. Setup happens together with us — enquiries to **support@apptivegrid.de**.

→ [Sign in with Microsoft](/en/erste-schritte/anmeldung-mit-microsoft)

## Next

* [Groups](/en/zusammenarbeit/gruppen)
* [Brand](/en/zusammenarbeit/marke)
* [Roles](/en/zusammenarbeit/rollen)
