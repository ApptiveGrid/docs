---
url: https://docs.apptivegrid.de/ansichten/kalender.md
description: >-
  Einträge auf einem Kalenderblatt darstellen, verschieben und direkt im
  Kalender anlegen.
---

# Kalender

Die **Kalender**-Ansicht zeigt Einträge auf einem Kalenderblatt. Sie sehen, was wann ansteht, verschieben Termine mit der Maus und legen neue direkt am richtigen Tag an.

**Geeignet für:** Termine, Fristen, Belegungen, Urlaubsplanung, Redaktionspläne.

## Voraussetzung: ein Datumsfeld

Der Kalender platziert Einträge über ein Datumsfeld. Geeignet sind die Feldtypen **Datum** und **Datum und Uhrzeit**.

## Kalender anlegen

1. Klicken Sie in der Seitenleiste unter dem Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Kalender**.
2. Geben Sie im Dialog **Neue Ansicht** einen Namen ein und bestätigen Sie mit **Ansicht anlegen**.
3. Die neue Ansicht meldet *Diese Ansicht ist noch nicht eingerichtet.* Wählen Sie dort unter **Beginn** das Datumsfeld.

Hat das Grid noch kein Datumsfeld, erscheint der Hinweis *Leg zuerst ein Datumsfeld im Grid an.* Über **Datumsfeld anlegen** erstellen Sie es direkt an dieser Stelle.

![Die Buchungen einer Veranstaltungswoche in der Monatsansicht des Kalenders](/screenshots/de/ansichten/kalender/kalender.webp)

## Zeitraum statt einzelnem Termin

Öffnen Sie im Menü **…** der Ansicht den Eintrag **Ansicht einrichten…**. Der Dialog speichert jede Änderung sofort und kennt zwei Felder:

| Feld | Bedeutung |
|---|---|
| **Beginn** | Das Datumsfeld, das die Position bestimmt |
| **Ende (optional)** | Ein zweites Datumsfeld, das aus dem Termin einen Zeitraum macht. **Kein Endfeld** schaltet es wieder ab |

Ohne Endfeld erscheint ein Eintrag als einzelner Termin. Mit Endfeld zieht er sich als durchgehender Balken über mehrere Tage, auch über den Wochenwechsel hinweg.

::: tip Zwei Felder für Zeiträume anlegen
Für Urlaube, Projektphasen oder Buchungen brauchen Sie zwei Datumsfelder im Grid, etwa `Beginn` und `Ende`. Legen Sie beide an, dann steht das zweite unter **Ende (optional)** zur Auswahl.
:::

## Darstellung wechseln

Drei Darstellungen stehen zur Wahl:

* **Monat**
* **Woche**
* **Tag**

Mit den Pfeilen blättern Sie weiter, **Heute** springt zum aktuellen Datum. Ein Klick auf den angezeigten Zeitraum öffnet eine Datumsauswahl (*Zu einem Datum springen…*), mit der Sie auch weit entfernte Termine schnell erreichen. In der Monats- und Wochendarstellung führt ein Klick auf die Tageszahl in die Tagesansicht dieses Tages.

Stehen an einem Tag mehr Einträge, als Platz ist, zeigt der Kalender **+n weitere**. Ein Klick darauf listet alle Einträge des Tages.

::: tip Welche Darstellung wofür
*Monat* für die Gesamtübersicht. *Woche* für die laufende Planung. *Tag* für Termine mit Uhrzeit: Dort zahlt sich der Feldtyp **Datum und Uhrzeit** aus, weil die Einträge nach Tageszeit angeordnet sind. Einträge ohne Uhrzeit stehen in der Zeile **Ganztägig**.
:::

## Termin anlegen

Sie haben drei Wege:

* **Neu** in der Werkzeugleiste: Der heutige Tag ist vorgeschlagen.
* Ein Klick auf einen leeren Tag: Das Datum ist bereits eingetragen.
* In der Wochen- und Tagesdarstellung mit Uhrzeiten: Ziehen Sie mit der Maus über den gewünschten Zeitraum.

Es öffnet sich ein kleines Fenster mit dem Datum und, wenn ein Endfeld eingerichtet ist, mit **Enddatum** und **Endzeit**. Mit **Hinzufügen** entsteht der Eintrag, danach öffnet er sich zum Ausfüllen der übrigen Felder.

Der Eintrag entsteht im zugrunde liegenden Grid, mit allen Feldern.

## Termin ansehen und verschieben

Ein Klick auf einen Termin zeigt seine Felder. Von dort öffnen Sie über **Zeile öffnen** den ganzen Eintrag.

Zum Verschieben gibt es mehrere Wege:

| Weg | Wirkung |
|---|---|
| Termin auf einen anderen Tag ziehen | Ändert das Datum, ein Zeitraum behält seine Länge |
| Termin in der Wochen- oder Tagesdarstellung auf eine andere Uhrzeit ziehen | Ändert Datum und Uhrzeit |
| Am unteren Rand eines Termins ziehen | Ändert das Ende, wenn ein Endfeld eingerichtet ist |
| **Verschieben…** im Fenster des Termins | **Datum** und **Uhrzeit** eintragen und mit **Übernehmen** bestätigen |

Jede Verschiebung ändert die Datumsfelder des Eintrags im Grid.

## Felder im Termin

Über **Felder** in der Werkzeugleiste öffnen Sie die Liste **Felder in Einträgen**. Dort legen Sie fest, welche Felder das Fenster eines Termins zeigt.

## Filter und mehrere Kalender

Über **Filter** grenzen Sie den Kalender ein, wie in jeder Ansicht.

::: tip Mehrere Kalender auf denselben Daten
Statt eines überladenen Kalenders legen Sie mehrere Ansichten an: „Meine Termine“, „Nur bestätigt“ mit einem Statusfilter, „Abgabetermine“ auf einem anderen Datumsfeld.

Jede Ansicht kann ein anderes Datumsfeld verwenden. Dasselbe Grid lässt sich so nach Beginn und nach Fälligkeit betrachten.
:::

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Zeitleiste](/ansichten/timeline) für Zeiträume je Raum, Person oder Maschine
* [Spaltentypen-Referenz](/referenz/spaltentypen)
