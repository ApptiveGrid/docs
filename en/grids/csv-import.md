---
url: https://docs.apptivegrid.de/en/grids/csv-import.md
description: Import data from a CSV file into a Grid.
---

# CSV Import

With the CSV import you bring data from a spreadsheet or another system into an existing Grid, for example a customer list or an item catalogue. A wizard guides you through the steps, checks every row before writing, and lets you correct individual values on the spot.

You start it in the view's menu (…) via **Import CSV…**.

::: tip A new Grid straight from a file
If the file should become a new Grid, choose **From CSV file** when creating a Grid. → [Creating a Grid](/en/grids/grid-anlegen)
:::

## File format

The import handles the usual variants of a CSV file:

| Property | Behavior |
|---|---|
| **Encoding** | Is detected. Files from Excel can be read just like UTF-8 files, and accented characters are preserved. |
| **Delimiter** | Is detected: **Comma (,)**, **Semicolon (;)**, or **Tab**. You can change it in the first step. |
| **Header row** | The option **First row contains column names** determines whether the first row holds names or already data. |

For the values, the wizard states the rules:

> *Numbers may use a comma or a point as decimal mark. Dates are read as DD.MM.YYYY or YYYY-MM-DD. Separate several choices with a semicolon. Empty cells stay empty; the server may still reject them for required fields.*

::: tip Start from the template
**Download an empty CSV with the columns** gives you a file with the matching column names. Enter your data there and the import matches the columns by itself.
:::

## Preparation

::: warning Check before importing

1. **Create target fields.** The import writes into the fields the view shows. Create missing fields with the [appropriate type](/en/referenz/spaltentypen) beforehand and show them in the view.
2. **Check flows.** If a flow with the *New row* trigger is attached to this Grid, it starts **for every imported row**. If it sends e-mails, one goes out per row. Turn the flow off beforehand or import into an intermediate Grid.
3. **Mind the entry limit.** The number of entries per Grid depends on your plan.
4. **Make a backup.** Before importing into a populated Grid, run a [CSV export](/en/grids/csv-export) first.
   :::

## Process

The wizard shows where you are at the top, for example *Step 2 of 5: Match columns*. Use **Back** and **Next** to move between the steps.

### 1 · Choose a file

Drop the file onto the field or click it (*Drop a CSV file here or click to choose one*). ApptiveGrid shows how many rows were found. Check **First row contains column names** and the **Delimiter** here.

The file stays on your device for now: *Nothing is uploaded until you start the import.*

### 2 · Match columns

Choose the matching column of the file for every field. The table has two columns:

| Heading | Meaning |
|---|---|
| **Field** | The target field in ApptiveGrid |
| **Column in the file** | The source column, with a sample value |

If the column names of the file match the field names, the assignment is already filled in. Set fields you don't want to fill to **Don't import**. They stay empty.

Under *These fields are not imported*, the wizard lists fields that can't be filled from a file: calculated fields and types such as *Link record*, *Files*, *User*, *Signature*, *Internal link*, *Button*, *Address*, and *Geolocation*.

![Step 2 of the CSV import: a column of the file for every field](/screenshots/en/grids/csv-import/import-zuordnung.webp)

### 3 · Check the rows

The preview shows how the data will arrive. Rows with invalid values are marked in red, with the reason on the cell, for example *Not a date (use YYYY-MM-DD or DD.MM.YYYY)*.

You have two options:

* **Correct.** *Click a cell to correct its value. Corrections apply to this import only; the file is not changed.*
* **Skip.** The option **Skip the {count} rows with invalid values** imports all other rows.

As long as invalid rows are neither corrected nor skipped, the import doesn't start. That way nothing incomplete ends up in the Grid unnoticed.

::: tip Really look here
In the preview, check in particular:

* **Accented characters**: are they displayed correctly?
* **Dates**: are they in the right field and in the expected format?
* **Numbers**: is the decimal mark read correctly?
* **Select fields**: do the values match the existing options?
  :::

Start with **Import {count} rows**.

### 4 · Import

The progress is displayed: *{count} of {total} rows imported*. **Stop import** halts the process. Rows already imported stay in the Grid.

### 5 · Result

At the end, the wizard reports how many rows were imported. If individual rows could not be imported, it lists them with row number and reason.

::: tip Catch up on the rest precisely
**Download the {count} rows that were not imported** gives you exactly the rows that are not in the Grid as a CSV file. Fix them and import that file. This avoids duplicate entries.
:::

## Common issues

| Symptom | Cause and solution |
|---|---|
| *The file is larger than 10 MB.* | Split the file into several smaller files and import them one after the other. |
| *The file has no rows.* or *The file could not be read.* | Check that it is a CSV file. Save tables from a spreadsheet application as CSV. |
| All values end up in one column | The **Delimiter** in the first step doesn't fit. Change it. |
| The first data row is missing, or columns are called *Column 1*, *Column 2* | The option **First row contains column names** doesn't match the file. |
| *"{value}" is not one of the options* | The value doesn't match any option. Create the option beforehand, correct the cell, or enable *Allow values outside the options* on the field. |
| *Not a number*, *Not a whole number* | The cell contains text where the field expects a number. Correct the cell or match the column to a text field. |
| *Not a phone number*, *Not an email address* | The value doesn't have the expected format. Phone numbers ideally start with the country code, e.g. +49. |
| A field is missing from the assignment | The field is hidden in the view or can't be filled from a file. |
| Suddenly many flow runs | A flow with *New row* is attached to the Grid. |

## A test run pays off

::: tip Ten rows first
For larger amounts of data: copy the first ten rows into a separate file and import those first. If the result is right, import the rest.

You remove entries from a test run via [multi-selection](/en/grids/eintraege-loeschen). You find the most recently imported entries by sorting on *Created at*.
:::

## What the import covers

The import creates **new entries** and fills, among others, text, number, date, select, checkmark, e-mail, phone, and web link fields. For everything else there are dedicated ways:

* **Changing existing entries.** The import always creates new entries. You change existing entries in the table or in the detail view. → [Creating and editing entries](/en/grids/eintraege)
* **Creating links.** You set references to other Grids after the import in the *Link record* field. → [Linking Grids](/en/grids/verknuepfungen)
* **Bringing files along.** You upload attachments on the entry.

## Next

* [CSV export](/en/grids/csv-export)
* [Column types reference](/en/referenz/spaltentypen)
* [Common error messages](/en/fehlerbehebung/haeufige-fehlermeldungen)
