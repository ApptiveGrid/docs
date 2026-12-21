---
url: https://docs.apptivegrid.de/en/integrationen/api-zugangsdaten.md
description: Create, hand out and revoke credentials for the programming interface.
---

# API credentials

With API credentials, your own application works with your data in ApptiveGrid: a script that transfers orders at night, a report that fetches current figures, or a shop that writes new customers straight into a Grid.

The application describes them like this:

> *Keys other apps use to call the ApptiveGrid API on your behalf.*

You find the credentials in the **Account settings**: click your profile picture at the top right, choose **Account settings** in the account menu and open the **Profile & API keys** tab. The **API credentials** section is there.

::: warning On your behalf
Credentials belong to your account and act on your behalf. Only hand them to services and applications you trust, and choose the smallest role that is enough for the job.
:::

## Creating credentials

1. Click **New credentials**. **New API credentials** opens.
2. Enter a **Name** by which you will recognize the application later.
3. Choose the **Role**.
4. Confirm with **New credentials**.

![The API credentials in the profile, without a key yet](/screenshots/en/integrationen/api-zugangsdaten/zugangsdaten.webp)

### Role

You can choose **Reader**, **Writer** or **Admin**. **Reader** is preselected. The role determines how far the application's access reaches. → [Roles](/en/zusammenarbeit/rollen)

::: tip When in doubt, "Reader"
For analyses, reports and data exports the **Reader** role is enough. Choose a higher role only when the application really has to write.
:::

::: tip Separate credentials per application
Create separate credentials with a descriptive name for each application, for example "Shop sync" or "Monthly report". Later you can revoke individual ones while all others keep running.
:::

## Visible only once

After creation, the **New API credentials created** dialog shows the two parts of the credentials: **Key** and **Secret**. Next to each field there is a button for copying.

::: danger Store the secret safely right away

> **Shown only once**
>
> *This is the only time the secret is shown. Store it somewhere safe before closing this dialog.*

Put key and secret into a password manager before you close with **Done**.
:::

If you need the secret again later, create new credentials, enter them in the application and revoke the previous ones.

## Revoking credentials

The list shows every application with its name and role. **Revoke** removes an entry. The application asks first:

> *Apps using this key immediately lose access. This cannot be undone.*

::: tip Tidy up regularly
Go through the list from time to time and revoke what is no longer needed. That way it is always clear which applications have access.
:::

## Security

::: warning Where credentials are in good hands

* **In a password manager or the application's protected storage**, not in a text file.
* **On the server**, not in code that runs in the browser. Whatever runs in the browser can be inspected.
* **Outside public code repositories**, chats, tickets, slides and screenshots.
  :::

## How to recognize API access

A field of the type **Created by** shows where an entry comes from. For entries created through the API, the field's details name **API credentials** as the origin, together with the name you gave the credentials.

::: tip Useful for tracing
With descriptive names per application, you see right on the entry which connection created it.
:::

## For development

| You need | Where to find it |
|---|---|
| Key and secret | The **New API credentials created** dialog, see above |
| The key of a Space | [Space settings](/en/spaces/einstellungen), **General** tab, **Key** field |
| The keys of the fields | The Grid's menu in the sidebar, **Edit field keys…** → [Fields](/en/grids/felder) |

About field keys the application says: *Keys are short identifiers for the API and for pre-filling forms.*

::: tip The full API reference
Every endpoint, authentication, filters, and error codes are documented in the [REST API reference](/api/uebersicht), along with a machine-readable [openapi.json](/openapi.json). The API reference is currently available in German only.
:::

## Do you really need the API?

::: tip Often there's an easier way
| Goal | Easier way |
|---|---|
| Bring in data from a system | [CSV import](/en/grids/csv-import) |
| Hand data to a system | [CSV export](/en/grids/csv-export) or [Webhook](/en/integrationen/webhooks) |
| Call another system | Flow step **HTTP request** |
| Start a Flow from outside | [Webhook trigger](/en/flows/webhook-trigger) |
| Display data | [Portal](/en/seiten/portal-veroeffentlichen) |

The API pays off when your own application works with ApptiveGrid permanently and in both directions.
:::

## Next

* [The REST API at a glance](/api/uebersicht)
* [Overview](/en/integrationen/ueberblick)
* [Webhooks](/en/integrationen/webhooks)
* [Account and sign-in](/en/erste-schritte/konto-und-anmeldung)
