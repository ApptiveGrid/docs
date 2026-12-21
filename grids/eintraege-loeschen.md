---
url: https://docs.apptivegrid.de/grids/eintraege-loeschen.md
description: Einzelne Einträge und mehrere Einträge auf einmal löschen.
---

# Einträge löschen

Was nicht mehr gebraucht wird, entfernen Sie mit wenigen Klicks: einen einzelnen Eintrag über sein Menü, viele Einträge auf einmal über die Mehrfachauswahl. Vor jedem Löschen fragt ApptiveGrid nach.

## Einzelnen Eintrag löschen

1. Öffnen Sie das Zeilenmenü (…) des Eintrags und wählen Sie **Eintrag löschen**. Denselben Punkt finden Sie in der Detailansicht unter **Weitere Aktionen für diesen Eintrag**.
2. Bestätigen Sie die Rückfrage *Diesen Eintrag löschen?* mit **Löschen**.

Die Rückfrage nennt den Eintrag, damit Sie sicher den richtigen treffen.

## Mehrere Einträge löschen

1. Fahren Sie in der Tabelle mit der Maus über die Zeilennummer und setzen Sie das Häkchen. Mit gedrückter Umschalttaste markieren Sie einen ganzen Bereich. Das Kästchen in der Kopfzeile wählt viele Einträge auf einmal aus.
2. Unter der Tabelle erscheint eine Leiste mit der Anzahl, etwa *12 Einträge ausgewählt*. Klicken Sie dort auf **Löschen**. **Auswahl aufheben** verwirft die Markierung.
3. Bestätigen Sie im Dialog *{Anzahl} Einträge löschen?* mit **Löschen**.

Während des Löschens zeigt ApptiveGrid den Fortschritt (*Lösche 3 von 12…*). Sie können den Vorgang anhalten. Einträge, die noch nicht gelöscht wurden oder sich nicht löschen ließen, bleiben ausgewählt und werden am Ende aufgeführt.

::: danger Löschen ist endgültig
Die Rückfrage sagt es deutlich: *Die Einträge werden für alle aus dem Grid entfernt. Das kannst du nicht rückgängig machen.* Der [Versionsverlauf](/grids/versionsverlauf) zeigt Änderungen an Feldwerten, holt aber keinen gelöschten Eintrag zurück.

Ziehen Sie bei größeren Löschaktionen vorher einen [CSV-Export](/grids/csv-export).
:::

## Wenn das Löschen nicht geht

ApptiveGrid meldet *Löschen nicht möglich* mit dem Grund:

> *Der Eintrag ist noch an einer anderen Stelle referenziert.*

Oder, mit Angabe der verweisenden Stelle:

> *Der Eintrag wird noch von {Name} referenziert.*

Der Eintrag ist über eine [Verknüpfung](/grids/verknuepfungen) mit einem anderen Eintrag verbunden. Lösen Sie zuerst diese Verweise.

::: tip Nennt die Meldung die Stelle, gehen Sie direkt dorthin
In der zweiten Variante steht, wer den Verweis hält. Das erspart die Suche.

Fehlt die Angabe, wechseln Sie in das verweisende Grid und filtern auf die Verknüpfungsspalte. Bei *Eintrag verknüpfen* führt ein Filter auf den betreffenden Wert direkt zu allen betroffenen Zeilen.

Dieser Schutz ist gewollt: Er verhindert Verweise ins Leere.
:::

## Vorsicht bei gefilterten Ansichten

::: warning Sie löschen echte Einträge, nicht Zeilen einer Ansicht
Eine Ansicht zeigt nur einen Ausschnitt. Löschen wirkt aber immer auf das **Grid**: Der Eintrag ist danach in allen Ansichten weg.

Vergewissern Sie sich vor einer Massenlöschung, dass der Filter genau das trifft, was Sie meinen. Ein Blick auf die Anzahl im Löschdialog hilft: Steht dort eine unerwartet hohe Zahl, stimmt die Auswahl nicht.
:::

## Löschen und Flows

::: warning Flows starten bei neuen und geänderten Einträgen
Die [Auslöser](/flows/trigger) eines Flows reagieren auf neue und geänderte Einträge. Das Löschen eines Eintrags startet keinen Flow.

Soll beim „Entfernen“ etwas passieren, arbeiten Sie mit einem Statusfeld: Setzen Sie den Eintrag auf `Storniert`, statt ihn zu löschen, und lassen Sie den Flow auf diese Änderung reagieren.
:::

## Alternativen zum Löschen

::: tip Oft ist Ausblenden besser
| Statt zu löschen … | Vorgehen |
|---|---|
| Alte Einträge stören die Übersicht | Ansicht filtern, etwa auf die letzten 12 Monate |
| Eintrag ist erledigt | Statusfeld auf `Erledigt`, Ansicht darauf filtern |
| Eintrag war ein Fehler | Löschen ist hier richtig |
| Daten müssen aufbewahrt werden | Nicht löschen, sondern filtern |

Gefilterte Einträge zählen weiterhin zur [tarifabhängigen Zahl an Einträgen je Grid](/grids/eintraege#grenzen). Wenn es darum geht, schafft Löschen Platz. Ziehen Sie vorher einen Export.
:::

## Grid statt Einträge löschen

Soll der gesamte Datenbestand weg, ist das Löschen des Grids der direktere Weg. Prüfen Sie vorher, ob Ansichten, Formulare, Flows oder [Seiten](/seiten/was-sind-seiten) darauf zugreifen.

## Weiter

* [Einträge anlegen und bearbeiten](/grids/eintraege)
* [Versionsverlauf](/grids/versionsverlauf)
* [CSV-Export](/grids/csv-export)
