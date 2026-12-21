---
url: https://docs.apptivegrid.de/en/referenz/spaltentypen.md
description: All column types in ApptiveGrid, with settings, input and filter conditions.
---

# Column Types — Reference

The column type turns a table into a tool: a date field brings the calendar, a select field the fixed options for the Kanban board, a formula calculates on its own. Every field of a Grid has exactly one type. It determines which values the field takes, how they appear, which filter conditions exist and how the field is asked in forms.

You choose the type under **Type** when you create a field. → [Creating and changing fields](/en/grids/felder)

## Overview

| Column type | What for | Summable |
|---|---|:---:|
| [Text](#text) | Names, subject lines, short notes | – |
| [Rich text](#rich-text) | Text with bold, lists and headings | – |
| [Number](#number) | Whole numbers | ✓ |
| [Decimal](#decimal) | Numbers with decimal places | ✓ |
| [Currency](#currency) | Monetary amounts | ✓ |
| [Checkmark](#checkmark) | Yes or no | – |
| [Single select](#single-select) | One option from a list | – |
| [Multiple select](#multiple-select) | Several options from a list | – |
| [Date](#date) | A day | – |
| [Date and time](#date-and-time) | A point in time | – |
| [E-mail](#e-mail) | E-mail address | – |
| [Phone number](#phone-number) | Telephone number | – |
| [Web link](#weblink) | Web address | – |
| [Files](#files) | File and image attachments | – |
| [Signature](#signature) | Handwritten signature | – |
| [Geolocation](#geolocation) | Coordinates | – |
| [Address](#address) | Postal address | – |
| [Link record](#link-record) | Reference to one entry of another Grid | – |
| [Link multiple records](#link-multiple-records) | References to several entries | – |
| [User](#user) | A person | – |
| [Group](#group) | A group of the organisation | – |
| [Groups](#groups) | Several groups of the organisation | – |
| [Internal link](#internal-link) | Reference to a Grid, form, page or form link | – |
| [Button](#button) | Start a form or Flow for the entry | – |
| [Use linked value](#use-linked-value) | Value from a linked entry | – |
| [Calculate sum](#calculate-sum) | Sum over linked entries | – |
| [Formula](#formula) | Calculated value | – |
| [Created by](#created-by) | Who created the entry | – |
| [Created at](#created-at) | When the entry was created | – |

**Summable** means: in a [grouping](/en/ansichten/filtern-sortieren-gruppieren#aggregates) the field offers the evaluations **Sum**, **Average**, **Minimum** and **Maximum**. The same types are added up by the [sum card](/en/seiten/auswertungen#sum-card) and the [Calculate sum](#calculate-sum) field.

::: tip Not in forms
These types are not asked in forms: **Use linked value**, **Calculate sum**, **Formula**, **Created by**, **Created at**, **Group** and **Groups**. ApptiveGrid sets the first five itself; you maintain the two group types in the table or in the entry.
:::

::: tip Initial value for new rows
The settings of every field include an **Initial value** under **Advanced settings**, which every new row starts with, for example the status "Open". The exceptions are the types whose value ApptiveGrid sets itself: **Use linked value**, **Calculate sum**, **Formula**, **Created by** and **Created at**. → [Initial value](/en/grids/felder#initial-value)
:::

***

## Text-like types

### Text

Single-line text for names, subject lines and short notes.

* **Settings:** none
* **In the form:** **Text field**. With the field setting **Multiple lines** it becomes a field for longer text.
* **Filter:** is, is not, contains, does not contain, is empty, is not empty

### Rich text

Text with formatting such as bold, lists and headings. Suited for descriptions, minutes and instructions that need structure.

* **Settings:** none
* **Filter:** same as Text

***

## Numbers

### Number

Whole numbers for quantities, counts and positions.

* **Settings:** none
* **Filter:** is, is not, less than, greater than, is empty, is not empty
* **Summable**
* **Hint on invalid input:** *Enter a number, like 1234.5.*

### Decimal

Numbers with decimal places, such as weights or hours.

* **Settings:** none
* **Filter:** same as Number
* **Summable**

### Currency

Monetary amounts with a currency and a fixed number of decimal places.

* **Settings:**
  * **Currency**: required, from a searchable list (*Search currency or code*)
  * **Decimal places**: default **2**
* **Display:** according to the language of the app, in English for example `€1,234.56`
* **Filter:** same as Number
* **Summable**

***

## Selection

### Checkmark

A yes or no, such as "Paid" or "Documents complete".

* **Settings:** none
* **In the form:** a box to tick
* **Filter:** is, is not, is empty, is not empty
* **In groupings:** the evaluations **Checked** and **Unchecked**

### Single select

Exactly one option from a fixed list, such as a status or a category.

* **Settings:**
  * **Options**: at least one option. The arrows next to an option set the order.
  * **Allow values outside the options**: also permits a freely entered value
* **In the form:** **Dropdown** or **Choice list**
* **Filter:** is, is not, is empty, is not empty

This type is the basis for the columns of a [Kanban board](/en/ansichten/kanban) and for the [doughnut chart](/en/seiten/auswertungen#doughnut-chart) on pages.

### Multiple select

Any number of options from a list, such as tags or qualifications.

* **Settings:** same as Single select
* **In the form:** **Multi-select dropdown** or **Checkbox list**
* **Filter:** has any of, has none of, has all of, is empty, is not empty

***

## Dates and times

### Date

A day without a time, such as a due date.

* **Settings:** none
* **In the form:** **Date picker**
* **Filter:** is, is not, before, after, is empty, is not empty
* **Relative values in the filter:** under **Kind of value**, next to **Exact date** also **Today**, **Tomorrow**, **Yesterday**, **Days ago** and **Days from today**

### Date and time

An exact point in time, such as the start of an appointment.

* **Settings:** none
* **In the form:** **Date picker**
* **Filter:** same as Date, compared with a fixed point in time. Relative values are available for the *Date* type.

***

## Contact and location

### E-mail

* **Settings:** none
* **Hint on invalid input:** *Enter a valid e-mail address, like name@example.com.*
* **Filter:** same as Text

### Phone number

* **Settings:** none
* **Hints on invalid input:** *Start the phone number with its country code, like +49.* and *A phone number contains digits and may use spaces and + ( ) - . / as separators.*
* **Filter:** same as Text

::: tip Country code
Phone numbers start with the country code. In the form the hint reads *Enter a phone number with country code, e.g. +49…*. A short field description with an example helps people filling in the form as well.
:::

### Web link {#weblink}

A web address, such as a customer's website.

* **Settings:** none
* **Hint in the form on invalid input:** *Enter a valid web address*
* **Filter:** same as Text

### Address

A postal address made up of **Street**, **Address line 2**, **Postal code**, **City**, **State** and **Country**. The address can also carry a position on the map, so that it appears in a [Map](/en/ansichten/karte).

* **Settings:** none
* **Filter:** is empty, is not empty

::: tip Depends on your plan
The position of an address on the map depends on your plan. The hint in the app reads: *Map pins for addresses need the Pro plan or higher.*
:::

### Geolocation

A point on the map, given as **Latitude** and **Longitude**.

* **Settings:** none
* **Hint on invalid input:** *Enter a latitude between -90 and 90 and a longitude between -180 and 180.*
* **Filter:** is empty, is not empty
* **Sorting:** by the distance to a location, see [Sorting](/en/ansichten/filtern-sortieren-gruppieren#sorting)

***

## Files and signature

### Files

Any number of file and image attachments, such as photos, invoices or contracts.

* **Settings:** none on the field itself
* **In the form:** **File upload** or **Record video**. With **Only add attachments**, files that are already in the field cannot be removed in the form.
* **Filter:** is empty, is not empty

### Signature

A signature drawn with a mouse or a finger, for example for delivery notes or acceptance reports.

* **Settings:** none
* **Input:** a drawing area. **Clear** starts over.
* **Filter:** is empty, is not empty

***

## Links

### Link record

A reference to exactly one entry of another Grid, for example from an order to the customer.

* **Settings:** **Link to**: the view from which entries are linked
* **In the form:** **Record picker**
* **Filter:** is, is not (with an entry of the linked Grid), is empty, is not empty

::: warning Links have one level
If you link to a Grid that is already linked elsewhere, ApptiveGrid reports: *Links to grids that are already linked elsewhere are not possible yet.* How you still reach your goal is described under [Linking Grids](/en/grids/verknuepfungen#the-limit-no-nested-links).
:::

### Link multiple records

References to any number of entries of another Grid, for example from an invoice to its line items.

* **Settings:** same as *Link record*
* **Filter:** has any of, has none of, has all of (each with entries of the linked Grid), is empty, is not empty
* **Basis for:** [Calculate sum](#calculate-sum) and the [Timeline](/en/ansichten/timeline)

### Internal link

A reference to something within ApptiveGrid: a Grid, a form, a page or a form link.

* **Settings:** **Allowed targets**: **Grid**, **Form**, **Page**, **Form link**. New fields allow all four.
* **Filter:** is empty, is not empty

::: tip Form link as a button
If the field points to a link, such as the link of a form or the start link of a Flow, the value appears as a **button**. A click opens the target in a window and tells it which entry the click came from. This way you start an approval or a follow-up action for exactly this entry, right from its row.

For new buttons, use the [Button](#button) type.

→ [Start a Flow from an entry via a button](/en/grids/flow-button)
:::

### Button

A button in every row that starts a form or a Flow for exactly this entry, for example "Approve" on a leave request or "Report shipment" on an order.

* **Settings:** none. The field dialog explains: *Each cell holds a form link or a flow trigger of this space. Click the button in a cell to run it with that row.*
* **Input:** In an empty cell, you pick a link via **Choose action…**, grouped into **Forms** and **Flows**.
* **Display:** a button with the name of the link. A click opens the form or the Flow in a window and passes along which entry the click came from.
* **Filter:** is empty, is not empty

→ [Start a Flow from an entry via a button](/en/grids/flow-button)

***

## Person-related types

### User

A person, such as the colleague responsible.

* **Settings:** none
* **Filter:** is, is not, is empty, is not empty. Besides a fixed person, **Logged-in user** is available as a value.

### Group

A group of your organisation, for example the team responsible for the entry.

* **Settings:** none
* **Filter:** *is*, *is not*, *is empty*, *is not empty*
* **In forms:** not available

### Groups

Several groups of your organisation in one field.

* **Settings:** none
* **Filter:** *has any of*, *has none of*, *has all of*, *is empty*, *is not empty*, either with **Fixed groups** or with the **Logged-in user’s groups**
* **In forms:** not available

Both types belong to the organisation and therefore to the **Teams** and **Enterprise** plans. → [Groups](/en/zusammenarbeit/gruppen)

### Created by

Who created the entry. ApptiveGrid sets the value itself; it cannot be changed.

Besides people, the values **Form link** (the entry came in via a form) and **API credentials** (the entry came in via the API) also appear here.

* **Filter:** same as User, with **Logged-in user** as a value

### Created at

When the entry was created. ApptiveGrid sets the value itself; it cannot be changed.

* **Filter:** same as *Date and time*

***

## Calculated fields

These three types calculate their value themselves. The field dialog says *Values of this type are computed by ApptiveGrid.* They cannot be filled in by hand. → [Calculated fields](/en/grids/berechnete-felder)

### Use linked value

Pulls a value from a linked entry into the current Grid, for example the date of an event into every registration.

* **Settings:**
  * **Link field**: which link the value comes through
  * **Field of the linked grid**: which value is pulled
* **Filter:** same as the type of the pulled value. A pulled date is filtered like a date. If the value comes through *Link multiple records*, *is empty* and *is not empty* are available.

### Calculate sum

Adds up a number field over all linked entries, for example the amounts of all line items of an invoice.

* **Settings:**
  * **Link field (multiple records)**: a field of type *Link multiple records*
  * **Field of the linked grid**: the field of type *Number*, *Decimal* or *Currency* that is added up
* **Filter:** same as the type of the added-up field

### Formula

Calculates a value from an expression, for example the gross amount from a net price.

* **Settings:**
  * **Expression**: the calculation in ApptiveScript, see the [function reference](/en/referenz/apptivescript-funktionen)
  * **Result type**: which type the result has. *Only the types that fit what the formula returns are offered.*
* **Filter:** same as the result type. A formula with a number as result is filtered like a number.

::: tip Start Flows at the source
*Use linked value*, *Calculate sum*, *Formula*, *Created by* and *Created at* cannot be chosen as a condition in the [Row updated](/en/flows/trigger#entry-was-changed) trigger. Choose the field the value comes from instead.
:::

***

## Related pages

* [Creating and changing fields](/en/grids/felder)
* [Linking Grids](/en/grids/verknuepfungen)
* [Calculated fields](/en/grids/berechnete-felder)
* [Filter conditions](/en/referenz/filterbedingungen)
