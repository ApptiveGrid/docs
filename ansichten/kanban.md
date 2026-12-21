---
url: https://docs.apptivegrid.de/ansichten/kanban.md
description: >-
  Einträge als Karten in Spalten darstellen, per Ziehen verschieben und je
  Spalte summieren.
---

# Kanban

Ein **Kanban**-Board zeigt Einträge als Karten in Spalten. Sie sehen auf einen Blick, was in welcher Stufe steht, und ziehen eine Karte einfach weiter, sobald sich ihr Status ändert.

**Geeignet für:** Abläufe mit klaren Stufen, etwa Bewerbungen, Tickets, Aufgaben, Vertriebschancen oder Freigaben.

## Voraussetzung: ein Einzelauswahl-Feld

Das Board braucht ein Feld vom Typ **Einzelauswahl** als **Statusfeld**. Die Anwendung beschreibt es so:

> *Jede Option eines Einzelauswahl-Felds wird eine Spalte.*

Ein Statusfeld mit den Optionen `Neu`, `In Arbeit` und `Erledigt` ergibt also drei Spalten.

::: tip Optionen sind die Spalten, in dieser Reihenfolge
Die Spalten folgen der Reihenfolge der Optionen im Feld. Wenn Sie die Spalten anders anordnen möchten, ändern Sie die Reihenfolge der Optionen in den Feldeinstellungen. Das wirkt sich auf alle Ansichten und Formulare aus, die dieses Feld nutzen.
:::

## Board anlegen

1. Klicken Sie in der Seitenleiste unter dem Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Kanban**.
2. Geben Sie im Dialog **Neue Ansicht** einen Namen ein und bestätigen Sie mit **Ansicht anlegen**.
3. Die neue Ansicht meldet *Diese Ansicht ist noch nicht eingerichtet.* Wählen Sie dort das **Statusfeld**.

Hat das Grid noch kein passendes Feld, erscheint der Hinweis *Leg zuerst ein Einzelauswahl-Feld im Grid an.* Über **Einzelauswahl-Feld anlegen** erstellen Sie das Feld samt Optionen direkt an dieser Stelle. Danach zeigt das Board sofort seine Spalten.

![Die Anmeldungen als Kanban-Board mit einer Spalte je Status](/screenshots/de/ansichten/kanban/kanban.webp)

## Karten verschieben

Ziehen Sie eine Karte in eine andere Spalte. Der Wert des Statusfelds ändert sich sofort. Innerhalb einer Spalte bringen Sie Karten durch Ziehen in die gewünschte Reihenfolge.

Dasselbe erreichen Sie über das Menü **…** einer Karte:

| Eintrag | Wirkung |
|---|---|
| **Verschieben nach…** | Legt die Karte in eine andere Spalte |
| **Nach oben** / **Nach unten** | Ändert die Position innerhalb der Spalte |
| **Karte löschen** | Löscht den Eintrag nach einer Rückfrage |

::: warning Das ändert echte Daten
Eine verschobene Karte ist ein geänderter Eintrag im Grid. [Flows](/flows/trigger), die auf Änderungen an Einträgen reagieren, laufen dabei wie bei jeder anderen Änderung. Das ist meist gewollt, etwa für eine Benachrichtigung beim Wechsel auf `Erledigt`.
:::

## Karten anlegen und öffnen

Ein Klick auf eine Karte öffnet den Eintrag mit allen Feldern.

Neue Karten legen Sie an drei Stellen an:

* über **+** im Kopf einer Spalte (die Karte landet oben),
* über **Karte hinzufügen** am Ende einer Spalte,
* über das kleine **+** zwischen zwei Karten (die Karte landet genau dort).

In allen drei Fällen öffnet sich der Dialog **Eintrag erstellen**. Der Status der Spalte ist bereits eingetragen. Der Eintrag entsteht erst, wenn Sie den Dialog bestätigen.

Die Schaltfläche **Neu** in der Werkzeugleiste legt einen Eintrag ohne vorgewählte Spalte an.

## Karten ohne Status

Einträge ohne Wert im Statusfeld gehören zu keiner Spalte. Sie sammeln sich in der Spalte **Ohne Status**. Diese Spalte ist beim Öffnen der Ansicht ausgeblendet. Mit **Karten ohne Status zeigen** in der Werkzeugleiste blenden Sie sie ein und wieder aus.

::: tip Der Posteingang des Boards
Einträge, die über ein [Formular](/formulare/formular-erstellen) hereinkommen, haben oft noch keinen Status. Die Spalte *Ohne Status* eignet sich dann als Eingangskorb: Alles, was dort liegt, wurde noch nicht eingeordnet.
:::

## Einstellungen

Öffnen Sie im Menü **…** der Ansicht den Eintrag **Ansicht einrichten…**. Der Dialog **Ansicht einrichten** speichert jede Änderung sofort (*Änderungen werden sofort gespeichert.*). Mit **Fertig** schließen Sie ihn.

| Einstellung | Wirkung |
|---|---|
| **Statusfeld** | Das Einzelauswahl-Feld, dessen Optionen die Spalten bilden |
| **Sichtbare Spalten** | Blendet einzelne Spalten aus, mit **Alle** und **Keine** als Kurzwahl |
| **Kartenanzahl anzeigen** | Zeigt je Spalte die Anzahl der Karten |
| **Summe pro Spalte** | Summiert ein Zahlenfeld je Spalte, **Keine Summe** schaltet die Anzeige ab |
| **Felder in dieser Ansicht** | Legt fest, welche Felder der geteilte Link, der CSV-Export und der Eintragsdialog zeigen |

Der Eintrag **Ansicht einrichten…** steht allen zur Verfügung, die die Ansicht bearbeiten dürfen.

### Summe pro Spalte

Mit **Summe pro Spalte** steht unter jedem Spaltennamen die Summe eines Zahlenfelds, zum Beispiel der Auftragswert aller Chancen in der Stufe `Angebot`. Zur Auswahl stehen Felder mit Zahlen: **Zahl**, **Kommazahl**, **Währung** sowie Formeln und übernommene Werte, die eine Zahl ergeben. Die Auswahl erscheint, sobald das Grid ein solches Feld hat.

Die Summe folgt dem Filter der Ansicht: Sie zählt die Karten, die das Board gerade zeigt.

::: tip Abgeschlossenes ausblenden
Bei langlebigen Boards wächst die Spalte `Erledigt` stetig. Blenden Sie sie über **Sichtbare Spalten** aus. Die Einträge bleiben erhalten, das Board bleibt übersichtlich. Alternativ filtern Sie die Ansicht auf die letzten Wochen.

Eine sehr lange Spalte zeigt zunächst einen Teil ihrer Karten und nennt dazu, wie viele es insgesamt sind. Ein Filter bringt die gesuchten Karten nach vorn.
:::

## Was auf einer Karte steht

Über **Felder** in der Werkzeugleiste öffnen Sie die Liste **Felder auf Karten**. Dort wählen Sie, welche Felder auf den Karten erscheinen, und bestimmen ihre Reihenfolge. Die Auswahl gilt erst nach **Speichern**.

Das erste Feld ist der Titel der Karte und erscheint fett. Felder ohne Wert lässt die Karte weg. Ein Eintrag ohne Titel heißt **Unbenannter Eintrag**.

Im Abschnitt **Anzeige** stehen drei Schalter:

| Schalter | Wirkung |
|---|---|
| **Feldnamen anzeigen** | Zeigt den Feldnamen zu jedem Wert |
| **Feldtyp-Icons anzeigen** | Zeigt das Symbol des Feldtyps neben dem Feldnamen |
| **URLs als Buttons anzeigen** | Stellt Felder vom Typ **Weblink** als Schaltflächen dar |

::: tip Weniger ist mehr
Ein Board lebt von der schnellen Erfassbarkeit. Drei bis vier Felder je Karte reichen meist: Titel, Zuständigkeit, Fälligkeit, vielleicht eine Priorität. Alles Weitere sehen Sie beim Öffnen des Eintrags.
:::

## Filter

Über **Filter** grenzen Sie das Board ein. Gefilterte Einträge erscheinen nicht als Karten. Die Reihenfolge der Karten legen Sie von Hand fest, eine Sortierung bietet das Board deshalb nicht an.

::: tip Ein Board je Team
Statt eines überladenen Boards lohnen sich mehrere Ansichten mit unterschiedlichen Filtern, etwa „Mein Board“ und „Diese Woche“. Alle greifen auf dieselben Daten zu.
:::

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Spaltentypen-Referenz](/referenz/spaltentypen)
* [Ansicht teilen](/ansichten/ansicht-teilen)
