---
url: https://docs.apptivegrid.de/en/formulare/speichern-und-fortsetzen.md
description: Let people filling out a form pause and resume it later.
---

# Save and continue later

With this feature, people can pause a form and continue later without typing their answers again. That helps with anything that takes a while: the application that still lacks a document, the inventory that comes together over the day, the questionnaire started on the phone on the go.

The description in the interface:

> **Save for later**
>
> *Visitors can keep their unfinished answers in their browser and continue later on the same device. Nothing is sent to ApptiveGrid until they submit.*

## Turning it on

Open the form via **Edit form** and turn on the **Save for later** switch on the **Settings** tab. Save the form.

::: tip Depends on your plan
The note in the application: *Save for later is available on the Plus plan and higher.* → [Change plan](/en/spaces/einstellungen#plan)
:::

## What people filling it out see

As soon as someone has entered something, the **Save for later** button appears next to the submit button. A click keeps the current state, and the button briefly shows **Saved** as confirmation.

When the person opens the form again later in the same browser, the area **Continue where you left off** appears above the form with this note:

> *These answers are saved in this browser only. Choose one to fill in the form again.*

| Element | Effect |
|---|---|
| Saved state with date and time | fills the form with these answers |
| Bin next to a state | deletes this one state |
| **Delete all** | discards all saved states |
| **Close** | hides the area |
| **Show saved answers** | shows the area again |

A form can have several saved states, with the newest at the top. For each state the list shows a short preview of the answers. When the form is submitted, the application removes the state it was filled in from.

### Multi-page forms

The answers of all pages are saved. When continuing, the form opens on the first page, and the answers are filled in again on every page. With **Next**, people move to the place where they want to carry on.

## Why it's worth it

A form becomes an entry when it is submitted. Anyone interrupted before that can keep the state with **Save for later** and carry on at their own pace. That reduces drop-offs and leads to more complete answers.

Especially useful for:

* [multi-page forms](/en/formulare/mehrseitige-formulare)
* forms with many fields
* forms that require looking up documents
* forms that are mostly filled in on mobile

## Important characteristics

::: warning A saved state is not an entry yet
Until the form is submitted, there is **no entry in the Grid**. The state lives in the browser of the person filling in the form and is transferred only on submit.

A Flow with the trigger **New row via form** therefore starts on submit.
:::

::: warning The state belongs to the device and browser
Whoever saves on the phone continues on the phone. Mention this in the form description if your audience switches between devices.
:::

## Distinguishing it from similar features

| Feature | Purpose |
|---|---|
| **Save for later** | People pause and continue on their own |
| [Prefilled link](/en/formulare/vorausgefuellte-links) | **You** preset values before someone fills the form out |
| [Editing entries via form](/en/formulare/eintraege-bearbeiten) | An **existing** entry gets changed |

::: tip For feedback loops: edit link
If you want to see the interim state yourself and have someone add to it later, have the entry created right away. A [Flow](/en/flows/aktionen) then sends a link with the step **Prefilled form link**, through which the person completes the same entry.
:::

## Next

* [Multi-page forms](/en/formulare/mehrseitige-formulare)
* [Prefilled links](/en/formulare/vorausgefuellte-links)
* [Creating a form](/en/formulare/formular-erstellen)
