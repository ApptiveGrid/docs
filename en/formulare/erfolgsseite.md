---
url: https://docs.apptivegrid.de/en/formulare/erfolgsseite.md
description: Define what happens after a form is submitted.
---

# Success page and redirect

After submitting, people want to know that everything arrived and what happens next. The **After submitting** section on the **Settings** tab of the form editor defines what they see then: a confirmation, the option to send another answer, or a redirect to your website.

## Confirmation text

| Setting | Default |
|---|---|
| **Success title** | *Thank you!* |
| **Success message** | *Your answer has reached us.* |

::: tip Say what happens next
The default confirms receipt. Even more helpful is what happens next: "We'll get back to you within two business days." or "You'll receive a confirmation by e-mail shortly."

This answers many follow-up questions in advance, especially when a [Flow](/en/flows/was-ist-ein-flow) sends a confirmation e-mail in the background.
:::

![The confirmation after submitting, with its own title and message](/screenshots/en/formulare/erfolgsseite/erfolgsseite.webp)

## Action after submitting

Under **Then** you choose what follows the confirmation:

| Choice | Behaviour |
|---|---|
| **Offer another answer** | The form can be filled out once more |
| **Redirect to a website** | Redirects to a **Website** you specify |
| **Nothing** | The success message stays |

### Fill out again

**Offer another answer** fits when the same person makes several entries in a row: stocktaking, recording several items, registering several people.

For people filling out the form, the button reads *Submit more answers* by default. Enter a text of your own under **Button label**.

### Redirect to website

**Redirect to a website** leads to an address of your choice, such as your website, a thank-you page or an appointment booking. Enter the address in the **Website** field.

This button reads *Continue* by default. Rename it with **Button label** as well.

::: tip Plan-dependent
The application's note: *Redirecting after submitting is available on the Plus plan and higher.*
:::

## Trigger

For *Offer another answer* and *Redirect to a website* you also set the **Trigger**:

| Choice | Behaviour |
|---|---|
| **Button** | The person decides and clicks the button below the success message |
| **Automatically** | It continues by itself, after the **Delay (seconds)** you set |

With a delay, the success message stays visible for that long. For a redirect, the line *You will be redirected in … seconds…* appears below it.

::: tip Give the confirmation a moment
Without a delay it continues immediately, and the success message is hardly visible. A few seconds are enough for the confirmation to be read. The redirect still happens automatically.
:::

::: tip The button text says where it leads
With the *Button* trigger, you can choose the label freely. "To appointment booking" is more helpful than "Continue", because the person knows what to expect.
:::

## Product notice

**Hide "Made in ApptiveGrid"** removes the ApptiveGrid logo under the public form. Plan-dependent. The application's note: *Hiding the ApptiveGrid logo is available on the Plus plan and higher.*

## Interaction with other settings

| Setting | Interaction |
|---|---|
| **Submit button** | Your own label for the submit button, in the same section |
| **Hide the submit button** | *For forms that are submitted by an embedding page.* |
| **Submit automatically** | When all values are present, the form is sent as it opens and the success page appears right away. If you choose the *Automatically* trigger here, the application turns *Submit automatically* off. |
| [Save for later](/en/formulare/speichern-und-fortsetzen) | Nothing is sent until the form is submitted. Only then does the success page appear. |
| [Multiple languages](/en/formulare/mehrsprachig) | Title, message and button texts after submitting can be translated |

## What else people filling it out see

| Element | Text |
|---|---|
| Submit | *Submit* |
| While sending | *Submitting…* |
| If sending doesn't work | *Your answer could not be sent* with the *Back to form* button |

## Next

* [Creating a form](/en/formulare/formular-erstellen)
* [Save and continue later](/en/formulare/speichern-und-fortsetzen)
* [Design](/en/formulare/gestaltung)
