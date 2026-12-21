---
url: https://docs.apptivegrid.de/en/grids/csv-export.md
description: Download the data of a view as a CSV file.
---

# CSV Export

With the CSV export you take your data with you: for an analysis in a spreadsheet, for handing over to accounting, or as a backup before larger changes. In the view's menu (…), **Download CSV** downloads the data of the view as a spreadsheet file.

The file is named after the view. The first row contains the field names.

## What gets exported

::: warning The export follows the view, not the Grid
What gets exported is defined by the **view**:

* only the entries that pass the **saved filter**
* only the **visible** fields, in the order of the view
* in the **saved sorting**

If you want everything, switch to an unfiltered view with all fields first.
:::

A temporary filter and a temporary sorting do not affect the export. If the file should contain exactly that selection, save filter and sorting to the view first. → [Filtering, sorting, grouping](/en/ansichten/filtern-sortieren-gruppieren)

::: tip A view just for exporting
If you export regularly, a dedicated view is worthwhile: exactly the fields you need, in the order the target system expects, with a suitable filter. Then the export is one click.
:::

## What the export is useful for

| Purpose | Note |
|---|---|
| **Backup before larger changes** | Before type changes and bulk deletions |
| **Analysis in a spreadsheet** | For ad hoc analyses and pivot tables |
| **Handover to another system** | Accounting, mail merge, statistics |
| **Moving to another Grid** | Export, then [CSV import](/en/grids/csv-import) |

## Limits

::: warning What the file contains
A CSV file contains text. This means:

* **Links** are in the file as display text. Importing the file again does not create a link from it; you set it in the field afterwards.
* **Files** themselves are not part of the CSV file.
* **Hidden fields** are missing. Show them first.
* **The structure** is not included: views, forms, flows, and pages stay in ApptiveGrid.
  :::

So the CSV export backs up the data, not the application.

## Accented characters and Excel

::: tip When the spreadsheet shows accented characters incorrectly
Double-clicking the CSV file opens it in some programs with a different encoding than the file uses. `Müller` then becomes a character sequence such as `MÃ¼ller`.

The reliable way: open the file via your spreadsheet's import dialog (in Excel *Data → From Text/CSV*) and choose the encoding with which the preview shows the characters correctly.
:::

## Permission

The menu item **Download CSV** appears when you are allowed to export the view. If it's missing, check your [role](/en/zusammenarbeit/rollen).

In published [portals](/en/seiten/portal-veroeffentlichen), you control via the block setting **Show CSV download** whether visitors may export.

::: warning Enable export in portals deliberately
If *Show CSV download* is active, visitors can download the data of the view, not just look at it. For portals with personal data, it is better to leave the option turned off.
:::

## Next

* [CSV import](/en/grids/csv-import)
* [Managing columns](/en/ansichten/spalten-verwalten)
* [Filtering, sorting, grouping](/en/ansichten/filtern-sortieren-gruppieren)
