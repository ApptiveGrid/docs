---
url: https://docs.apptivegrid.de/ansichten/liste.md
description: Einträge kompakt untereinander darstellen, von Hand ordnen und abhaken.
---

# Liste

Die **Liste** stellt Einträge kompakt untereinander dar. Sie bringen die Einträge von Hand in die Reihenfolge, die für Sie zählt, und haken Erledigtes direkt ab. Auf schmalen Bildschirmen liest sie sich leichter als eine Tabelle.

**Geeignet für:** Aufgabenlisten, Checklisten, Prioritätenlisten, mobile Nutzung, eingebettete Übersichten in [Portalen](/seiten/portal-veroeffentlichen).

## Liste anlegen

1. Klicken Sie in der Seitenleiste unter dem Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Liste**.
2. Geben Sie im Dialog **Neue Ansicht** einen Namen ein und bestätigen Sie mit **Ansicht anlegen**.

Die Liste braucht kein besonderes Feld und zeigt Ihre Einträge sofort.

![Die Anmeldungen als Liste mit E-Mail, Personen und Status in jeder Zeile](/screenshots/de/ansichten/liste/liste.webp)

## Was eine Zeile zeigt

Über **Felder** in der Werkzeugleiste öffnen Sie die Liste **Felder in Zeilen**. Dort wählen Sie die Felder und ihre Reihenfolge. Die Auswahl gilt erst nach **Speichern**. Die Anwendung erklärt den Aufbau so:

> *Das erste sichtbare Textfeld ist der Titel, das zweite die Beschreibung.*

Im Abschnitt **Anzeige** blenden Sie mit **Feldtyp-Icons anzeigen** die Symbole der Feldtypen ein oder aus.

::: tip Kompakt bleiben
Die Liste lebt von wenigen Feldern je Zeile. Titel, eine kurze Beschreibung und ein oder zwei Angaben wie Fälligkeit oder Zuständigkeit reichen meist. Alles Weitere sehen Sie über **Zeile öffnen**.
:::

## Abhaken

Zeigt die Liste ein Feld vom Typ **Häkchen**, erscheint das erste davon als Kästchen vor dem Titel. Ein Klick hakt den Eintrag ab und speichert den Wert sofort. Abgehakte Zeilen treten optisch zurück, offene Punkte bleiben im Blick.

So wird aus einem Grid mit einem Feld `Erledigt` ohne weitere Einrichtung eine Checkliste.

## Manuelle Reihenfolge

Der wichtigste Unterschied zur Tabelle: Einträge lassen sich **von Hand** in eine Reihenfolge bringen. Die Ansicht merkt sich diese Reihenfolge.

> *Ziehe Zeilen, um sie umzusortieren, oder nutze das Menü einer Zeile (Alt+Pfeil hoch/runter).*

| Weg | So geht es |
|---|---|
| Ziehen | Zeile mit der Maus an die gewünschte Stelle ziehen |
| Menü der Zeile | **Ganz nach oben**, **Nach oben**, **Nach unten**, **Ganz nach unten** |
| Tastatur | Alt+Pfeil hoch oder Alt+Pfeil runter auf dem Menü der Zeile |

Die Reihenfolge ändern alle, die die Ansicht bearbeiten dürfen.

::: warning Sortierung und manuelle Reihenfolge
Solange eine Sortierung aktiv ist, bestimmt sie die Reihenfolge. Die Liste weist darauf hin:

> *Diese Ansicht hat eine gespeicherte Sortierung, deshalb behalten ihre Zeilen diese Reihenfolge und lassen sich nicht von Hand verschieben.*

Bei einer temporären Sortierung lautet der Hinweis:

> *Die Zeilen sind vorübergehend sortiert, deshalb behalten sie diese Reihenfolge und lassen sich nicht von Hand verschieben. Entferne die Sortierung, um Zeilen wieder zu verschieben.*

Wenn Sie von Hand ordnen möchten, entfernen Sie die Sortierung der Ansicht.
:::

::: tip Manuelle Reihenfolge oder Sortierung
Überlegen Sie, was für Ihren Fall trägt:

* **Manuelle Reihenfolge** für Prioritäten, Abläufe und alles, wo die Reihenfolge eine bewusste Entscheidung ist.
* **Sortierung** für alles, was sich aus den Daten ergibt, etwa Fälligkeit, Betrag oder Name.

Wenn Sie beides brauchen, legen Sie zwei Ansichten an: eine sortierte zum Auswerten und eine manuelle zum Priorisieren.
:::

## Einträge öffnen und anlegen

* **Zeile öffnen** an einer Zeile zeigt den Eintrag mit allen Feldern.
* **Neu** in der Werkzeugleiste öffnet den Dialog **Eintrag erstellen**.
* Bei vielen Einträgen lädt **Mehr laden** am Ende der Liste die nächsten Zeilen.

Welche Felder der geteilte Link, der CSV-Export und der Eintragsdialog zeigen, legen Sie im Menü **…** der Ansicht unter **Ansicht einrichten…** fest (**Felder in dieser Ansicht**).

## Filter und Sortierung

**Filter** und **Sortieren** wirken wie in jeder Ansicht. Das Gruppieren ist der [Tabelle](/ansichten/filtern-sortieren-gruppieren) vorbehalten.

::: tip Status im Blick ohne Gruppierung
Für eine Übersicht nach Status legen Sie je Status eine gefilterte Liste an, etwa „Offen“ und „In Arbeit“. Wenn die Stufen nebeneinander stehen sollen, passt das [Kanban-Board](/ansichten/kanban).
:::

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

## Liste in einer Seite einbetten

Die Liste eignet sich gut für [Seiten und Portale](/seiten/was-sind-seiten): Über den Block **Ansicht** binden Sie sie in eine Seite ein.

→ [Ansichten und Auswertungen einbetten](/seiten/auswertungen)

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Kanban](/ansichten/kanban)
* [Spalten verwalten](/ansichten/spalten-verwalten)
