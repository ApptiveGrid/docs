---
url: https://docs.apptivegrid.de/en/erste-schritte/konto-und-anmeldung.md
description: >-
  Creating an account, signing in, resetting your password, account settings
  with profile, API keys and plan, help, and deleting your account.
---

# Account and sign-in

## Creating an account

Open [app.apptivegrid.de](https://app.apptivegrid.de). If you're not signed in, you land on the login page, where **Sign up** next to *Don't have a account?* takes you further:

> **Create an account**
> *Sign up - no credit card needed.*

There are two routes:

**With an existing account** — **Sign up with Google**, **Sign up with Apple**, or **Sign up with Microsoft**. You don't set a password of your own.

**With email and password** — enter your **Email**, add **First name**, **Last Name**, and **Password**, and confirm with **Sign up**.

Validation reports *Required*, *Min 3 characters*, *Use at least 8 characters*, and *Please enter a valid email*. If account creation fails:

> *We were unable to create an account with the email and password you entered. Please check your email and password and try again.*

The message doesn't name the reason. So also check whether an **account already exists** for that address — in which case [Forgot password](#forgot-password) is the way forward.

::: tip What the password has to meet
At least 8 characters and at most 128 — otherwise the form reports *Use at least 8 characters* or *Use at most 128 characters*. Capitals, digits, and symbols aren't required; length protects better than a forced mix. Still pick one you use nowhere else — every Space you build will hang off this account.
:::

Creating the account means accepting the contract terms:

> *By clicking "Sign up", you agree to ApptiveGrid's Terms of Service, Privacy Policy and Vendor Data Processing Addendum.*

### Confirming your email

After you submit:

> **Account created!**
> *Please check your email. You will receive an email with a confirmation link.*

The link in that email activates the account:

> **Welcome to ApptiveGrid**
> *Your account is ready.*

**Open ApptiveGrid** takes you to the sign-in page.

::: tip No email arriving?
Check your spam folder. The Google, Apple, and Microsoft routes skip this step — there, the provider confirms the address.
:::

::: warning You can't link to the sign-up page
It's part of a single sign-in process and can't be passed around as an address of its own. Anyone who should register gets pointed to **app.apptivegrid.de** and clicks **Sign up** there.

If people are meant to join a particular Space, an [invitation](/en/zusammenarbeit/personen-einladen) is the better route: the link in the invitation email leads through registration and straight into the Space.
:::

## Signing in

Sign-in happens on its own page, not inside the application:

> **Login to your account**
> *Welcome back!*

Either through **Continue with Google**, **Continue with Apple**, and **Continue with Microsoft** — or with **Email** and **Password**.

If the details are wrong:

> **Login failed**
> *We were unable to log you in. Please check your email address and password.*

::: tip Always take the same route
An account created through Google, Apple, or Microsoft has no password of its own at ApptiveGrid. Sign in later using the same button you used to create the account.
:::

::: tip No account needed for forms
Anyone who's just filling out a [form](/en/formulare/formular-erstellen) or viewing a [portal](/en/seiten/portal-veroeffentlichen) needs **no** ApptiveGrid account — unless access has been explicitly restricted.

You only need an account once you want to build Grids, Forms, Flows, or Pages yourself.
:::

### Signing in with Microsoft

For work and school accounts, your own organization's IT decides which external applications may sign people in. If that is restricted, **Continue with Microsoft** may stop with *Approval required*. Nothing is wrong with your account — an approval is missing in Microsoft Entra.

A page of its own, [Signing in with Microsoft](/en/erste-schritte/anmeldung-mit-microsoft), covers both sides: what you do yourself, and what your IT department has to clear. It's written to be passed on.

### Session expired

> **Session expired**
> *Your sign-in has expired or could not be completed.*

The login page belongs to one single sign-in process. The message appears in two cases:

* The page was **opened directly**, for instance from a bookmark pointing at the login page itself.
* The page sat **open for more than half an hour**.

**Sign in again** restarts the process.

::: tip Bookmark app.apptivegrid.de
Not the login page. A bookmark on the login page carries an expired process along with it and leads to exactly this message.
:::

If sign-in fails for a different reason, ApptiveGrid gives the same recommendation and points to **support@apptivegrid.de**. That address sits at the bottom left of every page of the sign-in flow.

## Forgot password

On the login page, **Forgot password** takes you further:

> **Forgot password**
> *No worries, we'll send you instructions.*

You enter your **Email** and confirm with **Reset Password**. Then:

> **Check your email**
> *We sent a password reset link.*

If nothing arrives, *Didn't receive the email?* → **Resend email** helps. **Back to login** returns to sign-in.

The link in the email leads to:

> **Set Password**
> *Choose a new password*

The same limits apply as when signing up: at least 8 characters, at most 128.

**Set password** saves it:

> **Updated your Password**
> *Your are ready to log in.*

::: danger Don't forward that link
It carries a token that lets anyone set the password without further checks. Whoever holds the link gets into your account.
:::

::: warning This doesn't apply to password-protected links
The username and password of a protected [view or page](/en/zusammenarbeit/zugriff-beschraenken#views-and-portals-username-and-password) aren't ApptiveGrid accounts. They can't be reset here — only reissued by whoever created the link.
:::

## On first launch

After you sign in, the Space overview greets you with *Welcome, {name}*. If you don't have a Space yet, it offers a direct start: **Browse templates** for a ready-made solution or **Start empty** to build your own.

→ [The interface at a glance](/en/erste-schritte/oberflaeche) · [Your first app in 15 minutes](/en/erste-schritte/schnellstart)

## Checking who's signed in

On shared devices, someone else may still be signed in. Forms can therefore show which account is currently signed in before anyone fills them in:

> *You are signed in as {email}.*
> *Please only continue if this is your own account.*

Confirm with **Yes, I am {name} – continue**, or switch with **Use a different account**.

::: tip Can be switched on for Forms and Flow pages
For [Forms](/en/formulare/formular-erstellen) the setting is called *Show an account check to signed-in people*, for [Pages](/en/seiten/seitenlayout) *Verify signed-in account*.

This pays off for apps on workshop, reception, or training computers. Every entry then ends up under the right name.
:::

## Account settings

Everything that belongs to you personally is in one place. Click your profile picture at the top right and choose **Account settings** in the account menu. The area has up to three tabs:

| Tab | Content |
|---|---|
| **Profile & API keys** | Name, email address, profile picture, API credentials, deleting the account |
| **Plan & billing** | Your plan, available seats, managing your subscription |
| **Activity** | What happened in your Spaces, newest first. Only administrators of the account see this tab. |

In the same menu you set the interface to **Deutsch** or **English** under **Language** and choose between **System**, **Light**, and **Dark** under **Appearance**. **Sign out** ends the session.

Settings for your whole organisation are under **Organisation settings**: → [Brand](/en/zusammenarbeit/marke), [Organisation](/en/zusammenarbeit/organisation), [Groups](/en/zusammenarbeit/gruppen).

## Profile

The **Profile & API keys** tab shows your profile at the top:

| Detail | |
|---|---|
| **Profile picture** | Your picture, which others see next to your name |
| **Name** | The name shown to others |
| **E-mail** | Your address |
| **Plan** | Your current plan with a link to **Plan & billing** |

Name and email address are displayed:

> *Your name and e-mail address belong to your account and cannot be changed here.*

Your name appears in the **Created by** column and in the [version history](/en/grids/versionsverlauf). That way, other people in the Space can see who created or changed something.

### Profile picture

With a picture, colleagues recognize you at a glance, for example in the list of people with access to a Space.

1. Click **Change picture** in your profile. The **Change profile picture** dialog opens.
2. Choose **Take a selfie** to take a photo with your device's camera, or **Choose a file** for an existing picture.
3. Move the picture and set the section with **Zoom**.
4. Confirm with **Save**.

> *Take a selfie or choose a picture. It is cropped square and saved as a JPEG.*

So there is no need to crop or convert the picture beforehand. Without a picture, ApptiveGrid shows your initials.

::: tip If the camera doesn't start
If the browser blocks camera access, you see *Camera access is blocked. Allow it in your browser settings or choose a file instead.* The route through **Choose a file** is always open.
:::

## Account settings vs. Space settings

::: warning Two separate areas
| Area | Applies to |
|---|---|
| **Account settings** | You personally: profile, API credentials, plan and billing |
| **Space settings** | One Space: for example sharing, webhooks, links |

A Space always runs on the plan of the person who owns it. That is why you change plan and seats in your account settings.
:::

→ [Space settings](/en/spaces/einstellungen)

## Billing

The **Plan & billing** tab shows under **Your plan**:

| Detail | |
|---|---|
| **Current plan** | The plan of your account |
| **Available writer seats** | *Seats for people with editing rights. Reading is free.* |

The **Manage subscription** button opens the management of your subscription in a new tab. There you change plan and seats.

→ [Seats](/en/zusammenarbeit/sitzplaetze)

## API Credentials

With API credentials, other applications access ApptiveGrid on your behalf, for example a script that transfers orders overnight. You find them in the **Profile & API keys** tab under **API credentials**.

1. Click **New credentials**.
2. Enter a **Name** and choose the **Role**: **Reader**, **Writer**, or **Admin**.
3. Copy the **Key** and the **Secret**.

::: danger The secret is shown only once

> *This is the only time the secret is shown. Store it somewhere safe before closing this dialog.*

Share credentials only with services and applications you trust, and choose the smallest Role that is enough for the task.
:::

You remove credentials you no longer need with **Revoke**. Applications using them lose access immediately.

→ [API Credentials](/en/integrationen/api-zugangsdaten)

## Help

**Help and support** is at the foot of the sidebar:

| Entry | Purpose |
|---|---|
| **Help center** | This documentation |
| **What's new?** | What changed in recent versions |
| **Send feedback** | Feedback to the ApptiveGrid team: **Report a bug** or **Share an idea** |
| **E-mail support** | Opens an email to support |

In the **Send feedback** dialog you describe your request and can add an email address for the reply. Your browser and the app version are sent along. That saves follow-up questions.

When a new version is ready, the note *A new version is available. Reload to get the latest updates.* appears with the **Reload** button.

## Deleting your account

In the **Profile & API keys** tab, at the very bottom: **Delete account**.

::: danger Permanent

> *Your account and all data will be irrevocably deleted. Type DELETE in the text box to continue.*

You have to type `DELETE` to confirm, in capital letters. There is no way to restore the account.

**Check first:** Do you own Spaces that others still need? Back up the data with a [CSV export](/en/grids/csv-export) beforehand and coordinate with the people involved.
:::

## Next

* [What is ApptiveGrid](/en/erste-schritte/was-ist-apptivegrid)
* [The interface at a glance](/en/erste-schritte/oberflaeche)
* [Roles](/en/zusammenarbeit/rollen)
