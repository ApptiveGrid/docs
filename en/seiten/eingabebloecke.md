---
url: https://docs.apptivegrid.de/en/seiten/eingabebloecke.md
description: >-
  Collect answers on a page with input blocks and set up each input the way you
  need it.
---

# Input blocks

Input blocks let a page collect answers: feedback after an appointment, the confirmation of a safety briefing, the photo for a damage report. Unlike in a [form](/en/formulare/felder-konfigurieren), you place the inputs freely between text, images and [layouts](/en/seiten/layout-bloecke), and with [conditional visibility](/en/seiten/sichtbarkeit) you show them only where they are needed.

## Adding inputs

The block picker in the editor lists all inputs in the **Inputs** group:

| Purpose | Blocks |
|---|---|
| Text | **Text input**, **Multi-line text**, **Email**, **Phone**, **URL**, **Address** |
| Numbers | **Number**, **Decimal number**, **Currency**, **Scale** |
| Dates | **Date**, **Date & time** |
| Choices | **Checkbox**, **Yes / no**, **Single select**, **Single select as list**, **Multi select** |
| References | **Person**, **Reference**, **References**, **Location** |
| Files and recordings | **Attachment**, **Attachments**, **Photo**, **Video upload**, **Voice recording**, **Signature** |
| Codes | **Barcode scanner**, **One-time code** |
| Your own HTML | [**HTML with form fields**](/en/seiten/html-bloecke) |

Every input gets a label. Write the question you want to ask there.

![A page with the inputs text, scale and multi-line text](/screenshots/en/seiten/eingabebloecke/eingaben.webp)

## Shared settings

You find the settings of an input in the block's menu. The handle on the block carries the hint *Click for options*.

| Entry | Effect |
|---|---|
| **Required** | The input must be filled in. If it is missing, *This field is required.* appears |
| **Read-only** | The input is shown but cannot be changed |
| **Key…** | sets the input key |
| **Colours…** | adjusts the colours of the block, for a checkbox for example **Checkbox colour** |
| **Show when…** | shows the input depending on other answers → [Conditional visibility](/en/seiten/sichtbarkeit) |

Depending on the input, further entries are added. They are described in the sections below.

### The input key

::: tip The input key connects the input with rules and Flows
The application explains it like this: *The name this answer is stored and passed on under.*

You need it in two places:

* in [conditional visibility](/en/seiten/sichtbarkeit), when you write a rule as an expression, such as `formValues.get('age')`
* in [Flows](/en/flows/daten-zwischen-schritten), when the page hands answers to a process

**Key…** opens the **Input key** dialog. There the rule is: *Leave empty to use the label. Keys must be unique on the page.*

Assign meaningful keys such as `age` or `department` before you build rules and Flows on them. If you change a key later, adjust the rules that use it.
:::

In the page's menu, **Input keys…** shows all keys of a page at once. **Generate missing keys** fills in the keys that are still empty.

## Choices

**Single select**, **Single select as list** and **Multi select** offer fixed answers. With **Options…** in the block menu you maintain the choices: *Add, rename, remove or reorder them.*

The single select shows the options as a drop-down, the **as list** variant shows all options at the same time. That suits a few answers that should be visible at a glance.

## Scale

The **Scale** records a rating as a number. With **Scale settings…** you decide *how the scale looks and which numbers it offers*.

| Setting | Choice |
|---|---|
| **Style** | **NPS (0 to 10)**, **Segmented buttons**, **Stars**, **Faces**, **Slider** |
| **Minimum** / **Maximum** | Value range |
| **Step** | Distance between the values |
| **Label for the lowest value** / **Label for the highest value** | Text at both ends |
| **Colour** | Colour of the scale |

With the **NPS (0 to 10)** style the value range is fixed: *The NPS style always runs from 0 to 10.*

::: tip Choose the style by purpose

* **Stars**: familiar for product and service ratings
* **Faces**: low-threshold, good for quick feedback
* **NPS (0 to 10)**: the established layout for recommendation questions
* **Segmented buttons**: neutral, good with labels at the ends
* **Slider**: for larger value ranges

The labels at the ends are almost always worth it: "strongly disagree" to "strongly agree" turns numbers into an understandable question.
:::

## Checkbox

In addition to the shared settings, the block menu of the **Checkbox** offers the switch **Must be checked**. When it is on, the box has to be checked. Otherwise the hint *Please check this box.* appears.

::: tip For consent
For agreeing to terms of participation or privacy notices, **Must be checked** is the fitting setting: the page can then only be submitted with the box checked.
:::

## Yes / no

The **Yes / no** block shows a decision as two buttons. With **Yes/No labels…** you change *the words on the two buttons*:

| Setting | Effect |
|---|---|
| **Label for yes** | Text of the agreeing button |
| **Label for no** | Text of the declining button |

::: tip Clearer than a checkbox
For deliberate decisions such as "Confirm attendance" and "Decline", this block is clearer than a checkbox because both options are visible.
:::

## Attachments

**Attachment** takes one file, **Attachments** several. With **File limits…** in the block menu of **Attachments** you decide *how many files and which types this input accepts*.

| Setting | Effect |
|---|---|
| **Maximum number of files** | limits the number. Without a value, **Unlimited** applies |
| **Allowed file types** | **PDF**, **Images**, **PNG**, **JPEG**, **CSV**. *Nothing selected allows every type. Images includes PNG and JPEG.* |
| **Append only** | *Files that are already there stay; visitors can only add new ones.* |

::: tip Restricting types saves follow-up questions
If you need a PDF, choose **PDF**. The documents then arrive in the right format straight away.
:::

## Photo, video, voice recording and signature

These blocks record directly on the device:

| Block | What visitors do | Settings |
|---|---|---|
| **Photo** | contribute a photo with **Take photo** | **Photo settings…** with **Instruction**, **Show date and time in the photo** and **Button colour** |
| **Video upload** | record a video with **Record video** | **Video settings…** with **Instruction** |
| **Voice recording** | record a voice message with **Record** and **Stop** | |
| **Signature** | sign in the field, start over with **Clear** | |

The **Instruction** is a short text shown to the person while recording, for example "Please photograph the whole type plate".

### Date and time in the photo

If a photo should show when it was taken, turn on **Show date and time in the photo** in the **Photo settings…**. The application explains: *The server time is drawn into the corner of every photo.* So the timestamp doesn't come from the device's clock but from ApptiveGrid, and it stays in the picture for good.

Whoever fills in the page sees this hint while taking the photo: *Point the camera at what you want to show and press the button. The date and time are recorded in the picture.*

A photo with a timestamp is always taken live with the camera. An existing image can't be chosen for it. Two hints may appear:

| Hint | What to do |
|---|---|
| *This photo has to be taken with the camera, and this browser cannot open one here. Open the page on a device with a camera.* | Open the page on a smartphone or tablet |
| *The server time could not be loaded, so the photo cannot be stamped. Check your connection and try again.* | Check the connection and choose **Try again** |

::: tip Documentation you can trace
On a construction site, the site manager records the progress; the property management records the water damage in the basement; the field service records the meter reading at the customer's. With the date and time in the picture, every photo can be clearly placed even weeks later, without anyone noting the time by hand.
:::

If voice recording is not available in a browser, the hint *Voice recording is not supported in this browser.* appears.

## Video

The **Video** block from the **Special** group shows a video, *a URL or an uploaded video*. With the switch **Must be watched to the end** in the block menu, watching becomes a requirement. The hint for visitors then reads: *Please watch the video to the end.*

::: tip For briefings
Together with the [**Stepper**](/en/seiten/layout-bloecke) layout and a checkbox with **Must be checked** you build a simple briefing: watch the video, confirm, submit.
:::

## Barcode scanner

The **Barcode scanner** reads a code with the camera. Visitors choose **Scan a code** and see the hint *Hold the code in front of the camera.*

With **Scanner settings…** you set up the block:

| Setting | Effect |
|---|---|
| **Show text field** | additionally allows typing. *Off: the code can only be scanned, not typed.* |
| **Button colour** | Colour of the button |

::: tip Show text field
With **Show text field** the person can also type the number, for example in poor light or with a damaged label. If the camera cannot be started, *The camera could not be started.* appears.
:::

## One-time code

The **One-time code** shows one box per digit, as known from confirmation codes. With **Code length…** you decide *how many digits the code has*. If the code is incomplete, *Please enter the whole code.* appears.

## Currency, reference and person

* **Currency**: with **Currency…** you choose *the currency this input asks for and how many decimal places it shows*.
* **Reference** and **References**: visitors pick one or several rows of a grid. When adding the block you choose the view to pick rows from. With **Linked view…** you change it later.
* **Person**: picks a person, for example an assignee. Picking is available inside the application. Outside of it the block shows the hint *People can only be picked inside the app.*

## Fields of a grid

The block **Fields of a grid** from the **Data & cards** group saves you from adding single inputs: you choose a view, and the block shows *one input for every field of a view*. With **Choose view…** in the block menu you switch the view. The application points out: *Choosing a view replaces the inputs of this block with one input per field of that view.*

## Next

* [Block types reference](/en/referenz/blocktypen)
* [Conditional visibility](/en/seiten/sichtbarkeit)
* [Layout blocks](/en/seiten/layout-bloecke)
* [Pages in Flows](/en/flows/seiten-in-flows)
