---
url: https://docs.apptivegrid.de/en/zusammenarbeit/gruppen.md
description: >-
  Use your organisation's groups to assign entries, filter views and restrict
  links to specific teams.
---

# Groups

**Groups** mirror the teams of your organisation in ApptiveGrid — for example *Field service*, *Warehouse* or *HR*. Once they exist, you can use groups in three places:

* **Assign entries:** A field of type *Group* records which team is responsible for an entry.
* **Filter views:** In the same view, each person sees only the entries of their own groups.
* **Restrict links:** A form, a page or a view can be opened only by the members of certain groups.

You maintain responsibilities in one place instead of rebuilding them in every Space.

::: tip Included in the Teams and Enterprise plans
Groups belong to an **organisation**, which is part of the **Teams** and **Enterprise** plans. They are available when you sign in at [your organisation's address](/en/zusammenarbeit/organisation#your-organisation-s-own-address) — for example `company.apptivegrid.de` instead of `app.apptivegrid.de`. The note in the interface:

> *Organisation groups are available once you sign in through your organisation’s login.*
> :::

## Viewing groups

Open **Organisation settings** in the account menu and go to the **Organisation** tab. The **Groups** section lists all groups of your organisation with name and origin. Groups you belong to are marked **Member**.

Your profile also shows which groups you are in, under **Organisation groups**; **Go to organisation** takes you to the list.

### Origin of a group

| Origin | Meaning |
|---|---|
| **ApptiveGrid** | Created in ApptiveGrid. Organisation admins maintain its name and members here. |
| **SCIM · identity provider** | Taken over from your organisation's directory. These groups carry a lock and are maintained there. |

About groups that are taken over, the interface says:

> *Groups with a lock are maintained by the organisation’s identity provider via SCIM and can only be viewed here.*

→ [Sign in with Microsoft](/en/erste-schritte/anmeldung-mit-microsoft)

## Creating and maintaining groups

**Organisation admins** can create and change groups.

1. Open **Organisation settings** → **Organisation**.
2. In the **Groups** section, choose **Create group**.
3. Enter a name and confirm with **Create**.

Clicking the name opens the group. There you find:

* **Add a member** — search by name or e-mail and pick the person. You choose from the accounts of your organisation.
* **Remove** in the member list — the person leaves the group; their account stays.
* **Rename group**
* **Delete group** — the confirmation reads:

> *“{name}” and all its memberships will be deleted. The members keep their accounts.*

If you are not an organisation admin, you see the groups and their names, but not their members:

> *Only organisation admins can see and change the members of this group.*

## Assigning entries to a group

Two field types hold groups in a Grid:

| Field type | Holds |
|---|---|
| **Group** | exactly one group — for example the responsible team |
| **Groups** | several groups — for example all teams that should see an entry |

Add the field like any other and pick the group from the list in the entry. → [Fields](/en/grids/felder)

Group fields are available in Grids and views; forms don't ask for them.

## Filtering views by group

Group fields can be filtered like other fields:

| Field type | Conditions |
|---|---|
| **Group** | *is*, *is not*, *is empty*, *is not empty* |
| **Groups** | *has any of*, *has none of*, *has all of*, *is empty*, *is not empty* |

For a field of type **Groups** you also choose what to compare with:

* **Fixed groups** — you pick the groups.
* **Logged-in user’s groups** — the filter follows the person who is opening the view.

::: tip One view for every team
With *has any of* and **Logged-in user’s groups**, a single saved view is enough: field service sees its entries in it, the warehouse its own. You don't need to maintain a separate view per team.
:::

→ [Filter, sort, group](/en/ansichten/filtern-sortieren-gruppieren) · [Filter conditions](/en/referenz/filterbedingungen)

## Restricting links to groups

For shared links you set who may open them under **Access** (*Who can open this link?*). With two of the options you can narrow the audience further to groups:

* **Only signed-in users**
* **Only collaborators of this space**

Under **Only members of these groups**, pick one or more groups and confirm with **Save access**. The explanation in the interface:

> *Leave empty to let in everyone who passes this check. With groups, only members of one of them can open the link.*

Afterwards a badge on the link shows who it is for — for example *Users of group Field service*.

The options **Anyone** and **Username and password** can't be combined with groups, because groups require a sign-in.

→ [Access to shared content](/en/zusammenarbeit/zugriff-beschraenken)

## Groups in expressions

In expressions, `loggedInUserGroups()` returns the groups of the signed-in person. → [Referencing values](/en/apptivescript/werte-referenzieren)

## Next

* [Manage your organisation](/en/zusammenarbeit/organisation)
* [Roles](/en/zusammenarbeit/rollen)
* [Invite people](/en/zusammenarbeit/personen-einladen)
