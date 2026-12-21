---
url: https://docs.apptivegrid.de/grids/csv-export.md
description: Daten aus einer Ansicht als CSV-Datei herunterladen.
---

# CSV-Export

Mit dem CSV-Export nehmen Sie Ihre Daten mit: für eine Auswertung in der Tabellenkalkulation, die Übergabe an die Buchhaltung oder als Sicherung vor größeren Änderungen. Im Menü der Ansicht (…) laden Sie über **CSV herunterladen** die Daten der Ansicht als Tabellendatei herunter.

Die Datei trägt den Namen der Ansicht. Die erste Zeile enthält die Feldnamen.

## Was exportiert wird

::: warning Der Export folgt der Ansicht, nicht dem Grid
Exportiert wird, was die **Ansicht** festlegt:

* nur die Einträge, die der **gespeicherte Filter** durchlässt
* nur die **eingeblendeten** Felder, in der Reihenfolge der Ansicht
* in der **gespeicherten Sortierung**

Wollen Sie alles, wechseln Sie vorher in eine ungefilterte Ansicht mit allen Feldern.
:::

Ein temporärer Filter und eine temporäre Sortierung wirken sich auf den Export nicht aus. Soll die Datei genau diese Auswahl enthalten, speichern Sie Filter und Sortierung zuerst in der Ansicht. → [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

::: tip Eine Ansicht speziell für den Export
Wenn Sie regelmäßig exportieren, lohnt sich eine eigene Ansicht: genau die benötigten Felder, in der Reihenfolge, die das Zielsystem erwartet, mit passendem Filter. Dann ist der Export ein Klick.
:::

## Wofür der Export nützlich ist

| Zweck | Hinweis |
|---|---|
| **Sicherung vor größeren Änderungen** | Vor Typänderungen und Massenlöschungen |
| **Auswertung in einer Tabellenkalkulation** | Für Ad-hoc-Auswertungen und Pivot-Tabellen |
| **Übergabe an ein anderes System** | Buchhaltung, Serienbrief, Statistik |
| **Umzug in ein anderes Grid** | Export, dann [CSV-Import](/grids/csv-import) |

## Grenzen

::: warning Was die Datei enthält
Eine CSV-Datei enthält Text. Daraus ergibt sich:

* **Verknüpfungen** stehen als Anzeigetext in der Datei. Bei einem erneuten Import entsteht daraus keine Verknüpfung, Sie setzen sie anschließend im Feld.
* **Dateien** selbst sind nicht Teil der CSV-Datei.
* **Ausgeblendete Felder** fehlen. Blenden Sie sie vorher ein.
* **Der Aufbau** gehört nicht dazu: Ansichten, Formulare, Flows und Seiten bleiben in ApptiveGrid.
  :::

Der CSV-Export sichert also die Daten, nicht die Anwendung.

## Umlaute und Excel

::: tip Wenn die Tabellenkalkulation Umlaute falsch darstellt
Ein Doppelklick auf die CSV-Datei öffnet sie in manchen Programmen mit einer anderen Kodierung, als die Datei verwendet. Aus `Müller` wird dann eine Zeichenfolge wie `MÃ¼ller`.

Der zuverlässige Weg: Öffnen Sie die Datei über den Importdialog Ihrer Tabellenkalkulation (in Excel *Daten → Aus Text/CSV*) und wählen Sie dort die Kodierung, mit der die Vorschau die Umlaute richtig zeigt.
:::

## Berechtigung

Der Menüpunkt **CSV herunterladen** erscheint, wenn Sie die Ansicht exportieren dürfen. Fehlt er, prüfen Sie Ihre [Rolle](/zusammenarbeit/rollen).

In veröffentlichten [Portalen](/seiten/portal-veroeffentlichen) steuern Sie über die Blockeinstellung **CSV-Download anzeigen**, ob Besucher exportieren dürfen.

::: warning Export in Portalen bewusst freigeben
Ist *CSV-Download anzeigen* aktiv, können Besucher die Daten der Ansicht herunterladen, nicht nur ansehen. Für Portale mit personenbezogenen Daten lassen Sie die Option besser ausgeschaltet.
:::

## Weiter

* [CSV-Import](/grids/csv-import)
* [Spalten verwalten](/ansichten/spalten-verwalten)
* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
