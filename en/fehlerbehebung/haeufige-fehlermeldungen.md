---
url: https://docs.apptivegrid.de/en/fehlerbehebung/haeufige-fehlermeldungen.md
description: ApptiveGrid error messages and notices verbatim, with cause and solution.
---

# Common Error Messages

Most messages have a simple cause that you can fix in a few clicks. The messages are listed here **verbatim**, so you can search for them directly.

\[\[toc]]

## Data and entries

### Cannot delete

Below it, the message names the reason, for example:

> *The entry is still referenced in another place.*

> *The entry is still referenced by {names}.*

The entry is connected to another entry through a link. The second version also names **who** references it, so you can go straight there. The same message exists for fields (*The field is still referenced in another place.*) and for Grids (*The grid is still referenced in another place.*), each also with names.

**Solution:** First remove the links that point to this entry. If the message names nobody, a filtered view in the referencing Grid helps you find all affected entries.

This is a safeguard: no reference ends up pointing at nothing. → [Deleting entries with links](/en/grids/verknuepfungen#deleting-entries-with-links) · [Delete a field](/en/grids/felder#delete-a-field)

### Change not possible: a filter uses this field.

You want to change a field that a filter points to. The message appears under the heading *Request failed*.

**Solution:** Remove the condition from the filter of the view concerned, change the field, then set the condition again. The filter can be in **any** view of the Grid, not just the one currently open.

### Links to grids that are already linked elsewhere are not possible yet.

You want to link to a Grid that is itself already linked somewhere else. Links are single-level.

**Solution:** Keep the data model flatter, link directly to the target Grid, or bring the value over with a [calculated field](/en/grids/berechnete-felder). → [The limit: no nested links](/en/grids/verknuepfungen#the-limit-no-nested-links)

### A field with this name already exists.

Field names are unique within a Grid. Choose another name, for example with an addition such as "Delivery date (planned)". → [Fields](/en/grids/felder)

For Spaces the message reads *A space with this name already exists.* → [Creating a Space](/en/spaces/space-anlegen)

### At most {max} characters.

The name is too long. The number in the notice is the allowed length. Shorten the name and use the field's description for explanations.

### No entries match your search.

The selection for a link field finds no match.

**Common cause:** The selection shows the entries of the view chosen on the field under **Link to**. If that view is filtered, entries that don't match the filter are missing. Check your search term and the filter of that view. → [Linking Grids](/en/grids/verknuepfungen)

### Not in the current filter

Not an error, but a notice: in a filtered table, you created an entry that doesn't match the filter. It stays visible so you can fill it in at your own pace. The footer counts it separately, for example *7 of 7 rows + 1 new*.

Once you reload the view, it only appears in views whose filter it matches. It is **not** deleted. → [New entries and the filter](/en/ansichten/filtern-sortieren-gruppieren#new-entries-and-the-filter) · [When an entry disappears](/en/grids/eintraege#when-an-entry-disappears)

### No rows match the filter

A temporary filter hides all entries. Change or clear the filter and the entries show up again. → [Customizing the empty state](/en/ansichten/leerzustand)

***

## Input in the table and the entry

When you edit a cell or an entry, ApptiveGrid checks the value against the field type. The message appears right at the field, and the value is only saved once it fits.

| Message | Field type | Solution |
|---|---|---|
| *Enter a number, like 1234.5.* | **Number**, **Decimal**, **Currency** | Enter only digits and a decimal separator, no letters or units |
| *Enter a valid e-mail address, like name@example.com.* | **E-mail** | Enter the full address with `@` and domain |
| *A phone number contains digits and may use spaces and + ( ) - . / as separators.* | **Phone number** | Remove letters and other characters |
| *Start the phone number with its country code, like +49.* | **Phone number** | Start the number with `+` and the country code |
| *Enter a latitude between -90 and 90 and a longitude between -180 and 180.* | **Address**, when entering coordinates | Check latitude and longitude, they are often swapped. Or set the pin on the map |

::: tip Name the expected format in the description
If several people maintain a field, a short note in the field's description helps, for example "Please include the country code, e.g. +49 …". → [Fields](/en/grids/felder#description)
:::

***

## Forms: what people filling them out see

### Messages at the field

On submission, the form checks the input and shows the message right at the field:

| Message | Meaning |
|---|---|
| *This field is required* | A required field is empty |
| *Enter a valid e-mail address* | The input isn't a complete e-mail address |
| *Enter a valid web address* | The input isn't a web address |
| *Enter a phone number with country code, e.g. +49…* | Phone numbers start with `+` and the country code |
| *Enter a number* | The field expects a number |

**Tip for form creators:** Name the expected format in the field's help text. That saves follow-up questions. → [Configuring fields](/en/formulare/felder-konfigurieren#validation)

### Your answer could not be sent

Submitting didn't work, for example because the connection dropped briefly. A more specific reason appears below. **Back to form** takes you back to your input, and you can send it again after a moment.

The same message appears on the pages of a Flow. If you are responsible for the Flow, check its runs. → [What end users see](/en/flows/durchlaufhistorie#what-end-users-see)

### This form cannot be submitted: the following hidden required fields have no value: …

A required field is hidden in the form and received no value. The message names the fields concerned.

**Solution for form creators:** Prefill these fields through the link or a default value, or remove the required setting. → [Prefilled links](/en/formulare/vorausgefuellte-links)

### This form is not available

The link is invalid or the form was removed. For shared views and pages, the message reads *This view is not available* or *This page is not available*.

**Solution:** Check that the address was copied completely. As the creator, create a new link via **Share** and pass it on. → [When a form isn't reachable](/en/formulare/formular-teilen#when-a-form-isn-t-reachable)

### Sign in required

> *This link is only available to signed-in users or to collaborators of the space.*

The link is restricted to signed-in people or to members of the Space. **Sign in** gets you further. If you still have no access afterwards, ask the person who sent you the link. → [What visitors see](/en/zusammenarbeit/zugriff-beschraenken#what-visitors-see)

### The username or password is not correct.

The link is protected with a username and password, and the details don't match. These are the credentials passed on with the link, not those of an ApptiveGrid account. Only the person who created the link can set new ones. → [Username and password](/en/zusammenarbeit/zugriff-beschraenken#views-and-portals-username-and-password)

### Never submit passwords through forms.

Not an error, but a security notice below every public form. Never enter passwords or credentials in forms. → [Security](/en/formulare/formular-erstellen#security)

***

## CSV import

When checking the rows, the import marks values that don't fit the field, for example:

| Message | Solution |
|---|---|
| *Not a date (use YYYY-MM-DD or DD.MM.YYYY)* | Write the date in one of the two formats |
| *Not a number*, *Not a whole number* | The cell contains text where the field expects a number |
| *"{value}" is not one of the options* | Create the option first or correct the cell |

All import messages with their solutions: → [Common issues with CSV import](/en/grids/csv-import#common-issues)

***

## Filters

### Conditions without a value have no effect and are not saved.

Not an error, but a notice: a filter condition doesn't have a value yet. Add one or remove the condition. → [Incomplete conditions](/en/ansichten/filtern-sortieren-gruppieren#incomplete-conditions)

### Groups can be nested three levels deep.

You've reached the deepest level for filter groups. That is enough even for rules like "A and (B or (C and D))".

**Solution for even more complex rules:** Create a field of type **Formula** that captures the condition, and filter on it. → [Filter groups](/en/ansichten/filtern-sortieren-gruppieren#filter-groups)

***

## Expressions and formulas

The expression editor's messages are in English and name internal type names such as *ASString*.

### ASString class has no function named …

This function doesn't exist for this value type. Most common cause: the expression yields a different type than expected at this point, for example a boolean instead of text after `.isEmpty()`.

**Solution:** Check the type, in a Flow for example in the expanded **Sample result** (*Type: …*), and use the functions for that type. → [Function reference](/en/referenz/apptivescript-funktionen) · [Sample result and feedback](/en/apptivescript/editor#sample-result-and-feedback)

### function needs 1 arguments

The parentheses contain too few or too many values. The number required per function is listed in the [function reference](/en/referenz/apptivescript-funktionen).

### Unexpected token …

The expression is incomplete or written incorrectly: a missing parenthesis, a trailing period, double quotes instead of single ones, or a comma used as a decimal separator. → [Syntax](/en/apptivescript/schreibweise)

### No field with id …

The expression refers to a field that no longer exists. Re-insert the field using **Insert a variable**.

### No message, but no result either

The most common case doesn't produce an error message at all: an unknown name, such as a mistyped key or a misspelled function name, is treated as an empty value.

| Observation | Likely cause |
|---|---|
| Formula column stays empty | Expression reaches into nothing, or an involved field is empty |
| Block **never** appears | Wrong key in the visibility rule |
| Block **always** appears | Faulty expression: if it can't be evaluated, the block stays visible |
| Filter returns nothing | Condition doesn't evaluate to a boolean |
| Placeholder in Flow text stays empty | The path to the value is wrong |

→ [Referencing values](/en/apptivescript/werte-referenzieren)

***

## Sign-in and registration

These messages appear on the login page, before the application has even loaded.

### Login failed

> *We were unable to log you in. Please check your email address and password.*

The email or password is wrong.

**Solution:** Check what you entered; otherwise [reset your password](/en/erste-schritte/konto-und-anmeldung#forgot-password). If the account was created through Google, Apple, or Microsoft, there is no password. Then the matching button gets you in.

### Session expired

> *Your sign-in has expired or could not be completed.*

The login page was opened directly, from a bookmark for instance, or sat open for more than half an hour.

**Solution:** Choose **Sign in again**. The bookmark belongs on `app.apptivegrid.de`, not on the login page. → [Session expired](/en/erste-schritte/konto-und-anmeldung#session-expired)

### Approval required

This message comes from Microsoft, not from ApptiveGrid: your organization doesn't allow external applications to sign people in without administrator consent.

**Solution:** Send the request to your administrator from the dialog, if it offers that. ApptiveGrid is cleared once in Microsoft Entra. → [Signing in with Microsoft](/en/erste-schritte/anmeldung-mit-microsoft)

### We were unable to create an account with the email and password you entered.

Registration failed. The message doesn't name the reason, so also check whether an account already exists for that address.

**Solution:** Check the details. If the account already exists, sign in or reset the password instead. → [Creating an account](/en/erste-schritte/konto-und-anmeldung#creating-an-account)

### We could not reset the password.

The reset link didn't work, or the password wasn't accepted.

**Solution:** Trigger the reset again and use the link from the most recent email. → [Forgot password](/en/erste-schritte/konto-und-anmeldung#forgot-password)

### Required · Min 3 characters · Use at least 8 characters · Please enter a valid email

Validation on the sign-up form. First and last name need at least 3 characters; the password needs at least 8 and at most 128. Beyond that the form reports *Use at most 128 characters*. The same password check applies when resetting it.

***

## Access and sharing

### No access · Not found

> *You do not have permission to view this.*

> *This resource does not exist or was removed.*

You are opening something that was deleted or that your [role](/en/zusammenarbeit/rollen) doesn't cover, for example through an old link or a bookmark.

**Solution:** Check the link. If you need access, ask the Owner or an Admin of the Space to share it with you. → [Inviting people](/en/zusammenarbeit/personen-einladen)

### Page not found

> *The page you are looking for does not exist.*

The address doesn't exist in ApptiveGrid, often because a link was copied incompletely. **Go to spaces** takes you back to the overview.

### This shared space is no longer available

> *The owner deleted the space, or your access to it was removed. The share stays in your list until you leave it.*

**Solution:** If needed, contact the person who shared the Space. **Leave share** tidies up your list. → [What invited people see](/en/spaces/space-loeschen#what-invited-people-see)

### This space is already shared with this person.

The person already has access. Change their role instead, in the *People with access* list. → [Notes while sharing](/en/zusammenarbeit/personen-einladen#notes-while-sharing)

### You cannot share a space with yourself.

You entered your own address.

### No account exists yet for {email}. Send an invitation instead?

There's no ApptiveGrid account for this address yet. Check the spelling or choose **Send invitation**. The person then receives an email. → [When there is no account for the address yet](/en/zusammenarbeit/personen-einladen#when-there-is-no-account-for-the-address-yet)

### All seats of your plan for people who can edit are taken.

No seat is left for the *Writer* and *Admin* roles. Sharing with the *Reader* role remains possible; Readers are free.

**Solution:** Assign the *Reader* role, or, as the Owner, book more seats. → [When all seats are taken](/en/zusammenarbeit/sitzplaetze#when-all-seats-are-taken)

### Exceeding the licensed seats in your plan

More people with editing rights work in the Space than there are seats. The Owner sees this notice when opening the Space.

**Solution:** Change roles to *Reader*, which is free, or book more seats. → [When seats aren't enough](/en/zusammenarbeit/sitzplaetze#when-seats-aren-t-enough)

***

## Flows

### No previous run found. Run the flow first.

You want to repeat a Flow with **Run again**, but there hasn't been a run yet.

**Solution:** Test it normally first. → [Testing with the "Webhook" trigger](/en/flows/testen#testing-with-the-webhook-trigger)

### The last run has no data that can be repeated.

The last run didn't bring any input data that could be sent again. Start a test run with **Run with payload…** and your own sample data. → [Testing Flows](/en/flows/testen)

### Set up the trigger first to test the flow.

**Test flow** becomes active once the trigger is fully set up, for example with a Grid or form. → [Common causes](/en/flows/testen#common-causes)

### Failed

A run or step carries this status. The run in the **Runs** tab shows which step failed and why. A failed step offers **Run again** there. → [Tracing errors](/en/flows/durchlaufhistorie#tracing-errors)

***

## Pages and portals

### This view has no number column (integer, decimal or currency).

The **Sum card** needs a field of type **Number**, **Decimal**, or **Currency** in the chosen view.

**Common cause:** The field exists but is hidden in this view. → [Sum card](/en/seiten/auswertungen#sum-card)

### No column selected.

No column is chosen for the Sum card. Choose it again via **Choose another view…**. → [Sum card](/en/seiten/auswertungen#sum-card)

### Summed over the first {rows} rows.

Not an error, but important: the displayed sum doesn't cover all entries.

**Solution:** For reliable totals, use a [grouping with an aggregate](/en/ansichten/filtern-sortieren-gruppieren#aggregates) or a [calculated field](/en/grids/berechnete-felder), or narrow the view down with a filter.

### {n} input has no name or id and is not sent.

Applies to HTML blocks with form fields. Without a `name` or `id` attribute, the value isn't passed on. → [Checking what is sent](/en/seiten/html-bloecke#checking-what-is-sent)

### {n} files could not be uploaded

The **File list** couldn't take on all files. Try the affected files again one by one. If it persists, report it via **Help and support**. → [Help and support](/en/erste-schritte/oberflaeche#help-and-support)

***

## General messages

### Something went wrong · Request failed

Some content couldn't be loaded, or a change couldn't be saved. Under *Request failed* there is often a more specific reason.

**Solution:** Choose **Try again**. If the message comes back, let the ApptiveGrid team know directly via **Report problem**. The error details are sent along. → [Cross-cutting elements](/en/erste-schritte/oberflaeche#cross-cutting-elements)

### Could not reach the sign-in service

> *Your session is still saved. Check your connection and try again.*

The application couldn't confirm your sign-in just now, usually because of an interrupted connection. You stay signed in.

**Solution:** Check your connection and choose **Try again**.

### Maintenance in progress

> *ApptiveGrid is being maintained right now. This page continues by itself as soon as it is done, and what you have entered stays.*

Instead of the usual content, this notice appears over the whole application. ApptiveGrid is undergoing brief maintenance. The open page stays underneath, and so do open dialogs and anything you have started to enter.

If you were just saving something, the dialog stays open with your input and names the reason:

> *Maintenance in progress*
>
> *The database is being maintained. Try again in a few minutes.*

**Solution:** Leave the page open. As soon as the maintenance is over, the notice disappears by itself and the content loads again. **Check now** lets you see right away whether you can continue. If a change wasn't saved during the maintenance, simply save it again afterwards.

### A new version is available. Reload to get the latest updates.

Not an error: ApptiveGrid has been updated. **Reload** lets you work with the current version right away.

***

## No message, but still a problem

Some things show up without any error message:

| Observation | Cause |
|---|---|
| A button is missing | Missing permission → [I don't see a button](/en/fehlerbehebung/fehlende-schaltflaechen) |
| A Flow doesn't start | The trigger points to a different Grid or form, or the Flow is switched off → [Common causes](/en/flows/testen#common-causes) |
| A Flow starts very often | An action of the Flow changes entries in the Grid the trigger listens to |
| An entry has disappeared | It no longer matches the view's filter → [When an entry disappears](/en/grids/eintraege#when-an-entry-disappears) |
| A field is missing from the form | ApptiveGrid fills calculated fields itself, so they can't be collected → [Which fields can't be collected](/en/formulare/felder-konfigurieren#which-fields-can-t-be-collected) |
| A portal shows too much data | The embedded view isn't sufficiently filtered |
| A formula column stays empty | Typo in the expression → [Expressions and formulas](#expressions-and-formulas) |

## Next

* [I don't see a button](/en/fehlerbehebung/fehlende-schaltflaechen)
* [Roles](/en/zusammenarbeit/rollen)
* [Help and support](/en/erste-schritte/oberflaeche#help-and-support)
* [Glossary](/en/referenz/glossar)
