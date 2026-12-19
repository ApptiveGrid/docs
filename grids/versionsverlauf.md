---
url: https://docs.apptivegrid.de/grids/versionsverlauf.md
description: Änderungen an einem Eintrag nachvollziehen und frühere Werte wiederherstellen.
---

# Versionsverlauf

Der Versionsverlauf zeigt, **wer wann was** an einem Eintrag geändert hat, und erlaubt, frühere Werte zurückzuholen. So klären Sie Rückfragen schnell und machen eine versehentliche Änderung mit zwei Klicks ungeschehen.

In der Oberfläche heißt der Bereich **Verlauf**.

## Verlauf öffnen

Öffnen Sie einen Eintrag in der [Detailansicht](/grids/eintraege#in-der-detailansicht) und klicken Sie oben auf **Verlauf**. In schmalen Fenstern finden Sie den Punkt im Menü **Weitere Aktionen für diesen Eintrag**. Der Verlauf erscheint neben den Feldern, die neueste Änderung steht oben.

Sie sehen je Änderung:

| Angabe | Beispiel |
|---|---|
| Wer | *{Name} hat 2 Felder geändert* |
| Wann | Zeitpunkt |
| Was | Feldname mit **Vorher:** und **Nachher:** |

Die Anlage erscheint als *{Name} hat diesen Eintrag erstellt*.

Bei Textfeldern markiert der Verlauf, welche Zeichen entfernt und welche hinzugefügt wurden. Bei Dateien steht dabei, ob sie *hinzugefügt*, *entfernt* oder *unverändert* sind.

Ein Klick auf die Zeitangabe wechselt zwischen relativer und absoluter Darstellung. Ältere Änderungen lädt **Weitere Änderungen laden** nach, **Verlauf aktualisieren** holt den neuesten Stand.

Leere Werte erscheinen als **(leer)**. Wurde ein Feld inzwischen gelöscht, steht dort der Name, den es zum Zeitpunkt der Änderung hatte, oder *Unbekanntes Feld*. Lässt sich eine Person nicht mehr zuordnen, steht dort *Unbekannter Nutzer*.

::: tip Der schnellste Weg zur Ursache
Wenn ein Wert unerwartet anders ist, klärt der Verlauf die Frage meist sofort: Sie sehen, wer ihn wann geändert hat und was vorher dort stand.
:::

![Ein Eintrag mit geöffnetem Verlauf: wer wann welches Feld geändert hat](/screenshots/de/grids/versionsverlauf/verlauf.webp)

## Wert zurücksetzen

Neben einem geänderten Feld holt die Schaltfläche *Alten Wert von {Feld} wiederherstellen* den früheren Wert zurück. ApptiveGrid fragt nach (**Wiederherstellen?**), Sie bestätigen mit **Wiederherstellen**.

Wiederherstellen lässt sich ein Wert, wenn Sie den Eintrag bearbeiten dürfen und das Feld noch besteht und bearbeitbar ist.

::: warning Das Wiederherstellen legt eine neue Änderung an

> *Das löscht den Eintrag im Verlauf nicht. Der alte Wert wird als neue Änderung geschrieben.*

Der Verlauf wird also **nicht** zurückgespult. Es kommt ein weiterer Schritt hinzu, der den alten Wert erneut setzt. Die Historie bleibt vollständig.

Diese neue Änderung ist eine Änderung wie jede andere und kann einen [Flow](/flows/trigger) mit dem Auslöser *Eintrag geändert* starten.
:::

## Aufbewahrungsdauer

Wie weit der Verlauf zurückreicht, hängt vom Tarif ab. Die Anwendung zeigt es im Verlauf an, etwa:

> *Dein Tarif speichert den Verlauf des letzten Tages.*

Je nach Tarif nennt der Hinweis eine längere Spanne oder lautet *Dein Tarif speichert den vollständigen Verlauf.* Der Link **Längerer Verlauf** führt zu den Tarifen.

::: warning Der Verlauf reicht so weit zurück wie der Tarif
Änderungen, die älter sind als die Aufbewahrungsdauer, zeigt der Verlauf nicht mehr an.

Brauchen Sie langfristige Nachvollziehbarkeit, etwa aus rechtlichen Gründen, legen Sie Änderungen bewusst als Daten ab: ein zusätzliches Grid „Protokoll“, in das ein [Flow](/flows/aktionen) bei jeder relevanten Änderung schreibt.
:::

Ist nichts vorhanden, erscheint *Es wurden noch keine Änderungen aufgezeichnet.*

## Was der Verlauf nicht abdeckt

::: danger Gelöschte Einträge sind nicht wiederherstellbar
Der Versionsverlauf protokolliert Änderungen an **Feldwerten** eines bestehenden Eintrags. Einen gelöschten Eintrag holt er nicht zurück.

Ziehen Sie vor größeren Löschaktionen deshalb einen [CSV-Export](/grids/csv-export). → [Einträge löschen](/grids/eintraege-loeschen)
:::

Der Verlauf gehört zum einzelnen Eintrag. Änderungen am Aufbau, also an Feldern, Ansichten, Formularen und Flows, sind nicht Teil davon.

## Weiter

* [Einträge anlegen und bearbeiten](/grids/eintraege)
* [Einträge löschen](/grids/eintraege-loeschen)
* [CSV-Export](/grids/csv-export): Daten sichern
