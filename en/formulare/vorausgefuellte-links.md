---
url: https://docs.apptivegrid.de/en/formulare/vorausgefuellte-links.md
description: Generate and use form links with values already filled in.
---

# Prefilled links

A **prefilled link** opens a form in which certain fields are already filled in. People have less to type, and you learn more about the context: which channel a request comes from, which event a registration belongs to, at which location something was reported.

## Generating a link

1. Click **Share** in the form.
2. On a link labelled *Public form*, choose the action **Prefill…**.

The dialog *Prefilled link for "…"* opens with the fields of the form:

> *Fill in the values the form should open with. The address below carries them, so anyone who opens it finds the form already filled in.*

Enter the values you want. Only the fields you fill in here are prefilled. The finished address is shown under **Prefilled link**. You can:

| Action | Effect |
|---|---|
| **Copy link** | put the address on the clipboard |
| **Open form** | open the prefilled form to check it |
| **Download PNG** / **Download SVG** | download the address as a QR code, with a **Shape** and **Colour** of your choice |

The prefilled link is an address you pass on. If you need several variants, generate several addresses one after the other in the same dialog and keep each one where you use it.

::: tip Which fields can be prefilled
The dialog shows every field of the form that can be prefilled. Attachments, signatures, entries and people are not among them. If a form contains only such fields, the application says so: *This form has no fields that can be prefilled (attachments, signatures, entries and people cannot).*
:::

## Typical uses

### Tracking the source

Create a field `Source` in the Grid, add it to the form and set it to **Hidden** there. Then generate one address per channel with a different value: `Newsletter`, `Website`, `Trade fair`.

People filling in the form don't see the field. Later, in a view grouped by `Source`, you see how many answers came in through which channel.

::: tip A proven pattern
A hidden field together with a prefilled link keeps campaigns apart without asking people for anything extra.

Hidden fields depend on your plan. The note in the application: *Hidden fields are available on the Plus plan and higher.*
:::

### Prefilling recurring information

Location, department, event, contact person: anything that is the same for a group of people. Also set the fields to **Read-only** if the value should be fixed. This setting depends on your plan as well: *Read-only fields are available on the Plus plan and higher.*

→ [Configuring fields](/en/formulare/felder-konfigurieren)

### Sending it from a Flow

The Flow step **Prefilled form link** goes one step further: it *creates a link to a form prefilled with a row*. So the form opens an **existing** entry for editing.

This lets you build feedback loops: the Flow sends an email with the link, the person completes or corrects something, and the change goes straight into the existing entry.

→ [Editing entries via form](/en/formulare/eintraege-bearbeiten) · [Actions](/en/flows/aktionen)

### Submitting a form without a click

With the form setting **Submit automatically**, a completely prefilled form submits itself when it is opened. The application describes the setting like this:

> *The form is sent as soon as it opens, when every field has a valid value, for example from a prefilled link or default values. Otherwise the form is shown as usual.*

As a QR code on a notice, a single scan is then enough to create an entry and, for example, start a [Flow](/en/flows/trigger).

The setting depends on your plan: *Automatic submitting is available on the Pro plan and higher.*

::: warning Prefill every required value
For the form to submit itself, **all** required values must be set through the link or through a **Default value** of the fields. If a value is missing, the form is shown as usual and can be filled in by hand.
:::

## On Pages

An action button on a [Page](/en/seiten/was-sind-seiten) can also open a form prefilled. The setting for this is called **Prefill form…**: *The values the form opens with when someone clicks the button. Fields you leave empty stay empty.*

## Good to know

::: warning Prefilled values are part of the address
The values travel with the address and are therefore accessible to everyone who has the link. That also applies to fields set to **Hidden** in the form.

So use prefilled links for information such as channel, location or event. Personal or confidential data doesn't belong in a prefilled link. If someone should see and complete an existing entry, an [edit link](/en/formulare/eintraege-bearbeiten) is the right way.
:::

::: tip Check after changing the form
A prefilled link refers to the fields of the form. When you remove or rebuild fields, open the distributed addresses once to check them and generate new ones if needed.
:::

::: tip A separate link per channel
Use **Share** to create a separate, named link per channel and prefill it. That way you see in the Space settings under **Links** what each link is for, and you can restrict or delete individual ones. → [Overview of external links](/en/zusammenarbeit/externe-links)
:::

## Next

* [Sharing a form](/en/formulare/formular-teilen)
* [Configuring fields](/en/formulare/felder-konfigurieren)
* [Editing entries via form](/en/formulare/eintraege-bearbeiten)
