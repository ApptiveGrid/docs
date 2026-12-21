---
url: https://docs.apptivegrid.de/formulare/mehrseitige-formulare.md
description: Lange Formulare auf mehrere Seiten aufteilen.
---

# Mehrseitige Formulare

Lange Formulare wirken leichter, wenn sie in Schritte geteilt sind. Ein Formular kann deshalb aus mehreren **Formularseiten** bestehen, die Ausfüllende nacheinander durchgehen: erst die Kontaktdaten, dann das Anliegen, zum Schluss die Anhänge.

::: tip Formularseite und Seite
Eine *Formularseite* ist ein Abschnitt innerhalb eines Formulars. Eine [Seite](/seiten/was-sind-seiten) im Sinne von Portalen ist etwas anderes, auch wenn beide „Seite“ heißen.
:::

## Seite hinzufügen

Im Reiter **Seiten** des Formular-Editors: **Seite hinzufügen**.

Die Seiten heißen *Seite 1*, *Seite 2* und so weiter. An jeder Seite steht, wie viele Elemente sie enthält. Mit den Pfeil-Buttons ändern Sie die Reihenfolge der Seiten. Ein Klick auf eine Seite zeigt sie in der Vorschau.

Über das Entfernen-Symbol an einer Seite nehmen Sie sie wieder heraus.

::: tip Felder bleiben erhalten
Entfernen Sie eine Seite, bleiben ihre Felder im Formular. Der Hinweis in der Oberfläche:

> *Felder einer entfernten Seite wandern auf die vorherige Seite.*
> :::

![Ein Formular mit zwei Formularseiten, die Vorschau zeigt Schritt 2 von 2](/screenshots/de/formulare/mehrseitige-formulare/formularseiten.webp)

## Felder auf Seiten verteilen

Im Reiter **Felder** steht jede Seite mit ihren Feldern und Textblöcken. Es gibt drei Wege, ein Element auf eine andere Seite zu bringen:

* **Ziehen:** Ziehen Sie den Eintrag am Griff auf die gewünschte Seite. Eine Seite ohne Elemente zeigt dafür *Hier ablegen*.
* **Auswahl „Seite“:** Wählen Sie das Feld oder den Textblock aus und stellen Sie in seinen Einstellungen unter **Seite** die Zielseite ein.
* **Direkt dort anlegen:** **Feld hinzufügen** und **Text hinzufügen** gibt es an jeder Seite.

Innerhalb einer Seite sortieren Sie per Ziehen oder mit den Pfeil-Buttons.

## Was Ausfüllende sehen

| Element | Beschriftung |
|---|---|
| Zur nächsten Seite | **Weiter** |
| Zur vorherigen Seite | **Zurück** |
| Fortschritt | *Schritt 2 von 3* |
| Auf der letzten Seite | **Absenden** |

Abgeschickt wird **erst am Ende**. Bis dahin sind die Eingaben nicht im Grid.

::: tip Lange Formulare mit „Für später speichern“ kombinieren
Wer ein langes Formular nicht in einem Zug ausfüllen kann, sichert mit **Für später speichern** den Zwischenstand im eigenen Browser und macht später auf demselben Gerät weiter. Schalten Sie die Einstellung bei längeren Formularen ein.

Siehe [Speichern und später fortsetzen](/formulare/speichern-und-fortsetzen).
:::

## Wann sich mehrere Seiten lohnen

| Situation | Empfehlung |
|---|---|
| Wenige Felder | Eine Seite, gegliedert mit Überschriften |
| Viele Felder | Mehrere Seiten |
| Thematisch getrennte Bereiche | Mehrere Seiten, eine je Thema |
| Formular für Mobilgeräte | Eher mehrere kurze Seiten |

::: tip Nach Themen schneiden, nicht nach Feldanzahl
Gute Schnitte sind inhaltlich: „Ihre Kontaktdaten“, „Ihr Anliegen“, „Anhänge“. Zusammengehöriges bleibt auf einer Seite, etwa Straße und Postleitzahl.

Ein Textblock im Stil *Überschrift* oben auf jeder Seite sagt Ausfüllenden, wo sie gerade sind.
:::

## Zusammenspiel mit anderen Einstellungen

**Mehrsprachigkeit** wirkt über alle Formularseiten hinweg. Siehe [Mehrsprachige Formulare](/formulare/mehrsprachig).

**Eingebettete Formulare:** Mit **Höhe an das Formular anpassen** im Dialog **Einbetten** wächst der Rahmen bei jedem Schritt mit dem Formular. Siehe [Formular teilen](/formulare/formular-teilen).

**Felder abhängig von Eingaben ein- und ausblenden:** Dafür eignet sich eine [Seite](/seiten/was-sind-seiten) mit [bedingter Sichtbarkeit](/seiten/sichtbarkeit).

## Weiter

* [Formular erstellen](/formulare/formular-erstellen)
* [Speichern und später fortsetzen](/formulare/speichern-und-fortsetzen)
* [Felder konfigurieren](/formulare/felder-konfigurieren)
