---
url: https://docs.apptivegrid.de/flows/ersten-flow-bauen.md
description: >-
  Schritt für Schritt einen Flow anlegen, einrichten, testen und in Betrieb
  nehmen.
---

# Ersten Flow bauen

Diese Anleitung baut einen vollständigen Flow: Sobald jemand ein Anmeldeformular absendet, geht eine Bestätigungsmail raus und der Status im Grid wird gesetzt.

**Voraussetzung:** ein Grid mit einem Feld vom Typ *E-Mail* und einem Feld vom Typ *Einzelauswahl* (etwa `Status` mit den Optionen `Neu` und `Bestätigt`), dazu ein [Formular](/formulare/formular-erstellen) darauf.

## 1 · Flow anlegen

1. Öffnen Sie in der Seitenleiste den Bereich **Flows**.
2. Klicken Sie auf **Neuer Flow**.
3. Geben Sie dem Flow einen Namen, etwa „Anmeldung bestätigen", und klicken Sie auf **Flow anlegen**. Ein sprechender Name zahlt sich bei mehreren Flows schnell aus.

Sie landen im **Editor**, einer leeren Zeichenfläche.

::: tip Schneller mit einer Vorlage
Ein Space ohne Flows bietet unter *Oder starte mit einer Vorlage* fertige Beispiele an, später erreichen Sie sie über **Aus Vorlage**: *Bei Formulareingaben benachrichtigt werden* und *Bei neuen Zeilen benachrichtigt werden*. Sie wählen nur noch Formular oder Grid und die Adresse, an die die E-Mail geht.
:::

## 2 · Auslöser wählen

1. Klicken Sie auf **Schritt hinzufügen**.
2. Wählen Sie in der Gruppe **Auslöser** den Eintrag **Eintrag per Formular**: *Neuer Eintrag per Formular hinzugefügt*.
3. Wählen Sie den Schritt auf der Zeichenfläche aus und legen Sie in seinen Einstellungen **Grid** und **Formular** fest.

::: tip Auslöser bestimmt, welche Daten zur Verfügung stehen
Die Wahl des Auslösers entscheidet, womit alle folgenden Schritte arbeiten können. *Eintrag per Formular* liefert den neu angelegten Eintrag. Das ist die Grundlage für alles Weitere.

Wechseln Sie den Auslöser später, prüfen Sie die folgenden Schritte: Sie greifen auf seine Daten zu. Überlegen Sie ihn sich also zuerst.
:::

## 3 · Erste Aktion: E-Mail senden

1. Lassen Sie den Auslöser ausgewählt und klicken Sie auf **Schritt hinzufügen**.
2. Wählen Sie in der Gruppe **Aktionen** den Schritt **E-Mail senden**. Er wird hinter dem ausgewählten Schritt angefügt und mit ihm verbunden.
3. Wählen Sie den neuen Schritt aus, um ihn einzurichten.

Als Empfänger wollen Sie keine feste Adresse, sondern die aus dem Eintrag. Nutzen Sie dafür **Variable einfügen** und wählen Sie das E-Mail-Feld aus dem Schritt des Auslösers.

Betreff und Text füllen Sie genauso. Feste Texte und Werte aus dem Eintrag lassen sich mischen.

## 4 · Zweite Aktion: Eintrag aktualisieren

1. Wählen Sie den E-Mail-Schritt aus und klicken Sie auf **Schritt hinzufügen**.
2. Wählen Sie **Eintrag aktualisieren**.
3. Wählen Sie in seinen Einstellungen das Grid und als Eintrag den aus dem Auslöser.
4. Setzen Sie das Feld `Status` auf `Bestätigt`.

Der Flow steht.

![Der fertige Flow: Eintrag per Formular, E-Mail senden, Eintrag aktualisieren](/screenshots/de/flows/ersten-flow-bauen/erster-flow.webp)

## 5 · Testen

**Testen Sie, bevor der Flow auf echte Eingaben reagiert.** Ein Flow, der mit falschen Einstellungen auf echte Formulareingaben reagiert, schreibt echten Menschen.

Unten auf der Zeichenfläche steht die Schaltfläche **Flow testen**. Ein Klick startet einen Testlauf. Danach zeigen Markierungen an den Schritten, was gelaufen ist; ein Klick auf eine Markierung öffnet das Ergebnis des Schritts.

Alle Läufe stehen im Reiter **Läufe**. Dort sehen Sie, ob ein Lauf den Status *Fertig* oder *Fehlgeschlagen* hat, und öffnen ihn für die Einzelheiten.

→ [Flows testen](/flows/testen)

## 6 · In Betrieb nehmen

Läuft der Test sauber durch, ist der Flow einsatzbereit. Prüfen Sie oben neben dem Namen, dass er auf **Aktiv** steht, und schalten Sie ihn sonst über den Schalter ein. Er reagiert dann auf jede Formulareingabe.

::: tip Mit einer echten Eingabe prüfen
Senden Sie das Formular einmal selbst ab, mit Ihrer eigenen Adresse. So sehen Sie den Ablauf genau so, wie ihn später alle erleben, einschließlich der E-Mail in Ihrem Postfach.
:::

Über den [Schalter](/flows/was-ist-ein-flow#ein-und-ausschalten) nehmen Sie den Flow jederzeit wieder aus dem Betrieb, ohne ihn zu löschen.

## Arbeiten im Editor

Die Werkzeuge an der Zeichenfläche:

| Werkzeug | Zweck |
|---|---|
| **Vergrößern** / **Verkleinern** | Ändert den Ausschnitt |
| **Ansicht einpassen** | Holt alle Schritte ins Bild |
| **Anordnen** | Räumt die Anordnung auf |
| **Übersichtskarte ein- oder ausblenden** | Übersicht bei großen Flows |
| **Karten** / **Rund** | Wechselt den Knotenstil der Schritte |

Ein Rechtsklick auf einen Schritt öffnet sein Menü mit **Konfigurieren**, **Umbenennen**, **Schritt danach einfügen** und **Löschen**. Ein Doppelklick öffnet die Einstellungen direkt.

::: tip Schritte umbenennen
Standardnamen wie „E-Mail senden" sagen bei fünf Mail-Schritten wenig. Benennen Sie Schritte nach ihrer Aufgabe: „Bestätigung an Teilnehmer", „Info an Team". Das zahlt sich aus, sobald Sie einen Lauf nachvollziehen wollen.
:::

## Typische Stolpersteine

| Symptom | Ursache |
|---|---|
| **Flow testen** ist nicht anklickbar | Der Auslöser braucht noch seine Einstellungen: *Richte zuerst den Auslöser ein, um den Flow zu testen.* |
| Flow startet nicht | Der Flow steht auf *Inaktiv*, oder der Auslöser zeigt auf ein anderes Grid oder Formular |
| Flow startet, tut aber nichts | Die Schritte sind nicht miteinander verbunden |
| E-Mail geht an niemanden | Als Empfänger steht ein fester Text statt eines Werts aus dem Eintrag |
| Aktualisierung greift nicht | Der Schritt aktualisiert nicht den Eintrag aus dem Auslöser |

## Weiter

* [Auslöser](/flows/trigger)
* [Aktionen](/flows/aktionen)
* [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
* [Flows testen](/flows/testen)
