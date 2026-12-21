---
url: https://docs.apptivegrid.de/seiten/seitenlayout.md
description: >-
  Breite, Hintergrund, Kopfbild, Icon und Navigation einer Seite festlegen und
  fertige Seiten sperren.
---

# Seitenlayout

Mit wenigen Einstellungen passen Sie eine Seite an ihren Zweck an: schmal und ruhig für Texte, breit für Dashboards, als Karte für eine kurze Eingabemaske. Die Einstellungen gelten für die Seite in der Anwendung und für die geteilte Seite, das [Portal](/seiten/portal-veroeffentlichen).

Sie erreichen sie über das **Seitenmenü** im Seitenkopf oder über das Menü der Seite in der Seitenleiste, Eintrag **Seiteneinstellungen…**. Die Anwendung beschreibt sie so: *Aussehen, Navigation und Verhalten dieser Seite.*

::: tip Änderungen sofort sehen
Die Seiteneinstellungen öffnen sich als Panel neben der Seite. Layout und Hintergrund sind schon beim Auswählen an der Seite zu sehen. **Speichern** übernimmt sie, **Abbrechen** verwirft sie.

Wie Besucher die Seite sehen, zeigt die **Vorschau** im Seitenkopf, wahlweise in der Breite **Desktop** oder **Mobil**.
:::

## Seitenlayout festlegen

Unter **Seitenlayout** stehen drei Möglichkeiten zur Wahl:

| Layout | Darstellung |
|---|---|
| **Zentrierte Seite** | Inhalt in begrenzter Breite, mittig |
| **Seite in voller Breite** | Inhalt nutzt die gesamte Breite |
| **Kartenansicht** | Inhalt als abgesetzte Karte |

::: tip Welches wofür

* **Zentrierte Seite** für Textlastiges: Dokumentation, Handbücher, Erklärseiten. Begrenzte Zeilenlänge liest sich besser.
* **Seite in voller Breite** für Dashboards und eingebettete Tabellen. Eine [Ansicht](/seiten/auswertungen) braucht Platz.
* **Kartenansicht** für kurze, in sich geschlossene Seiten: Anmeldungen, Rückmeldungen, einzelne Eingabemasken.
  :::

## Aussehen

| Einstellung | Wo | Wirkung |
|---|---|---|
| **Hintergrundfarbe** | Seiteneinstellungen | Farbe der Seitenfläche. *Kein Hintergrund (transparent)* setzt sie zurück. In der Kartenansicht bleibt die Karte auf der Farbfläche abgesetzt. |
| **Icon…** | Seitenmenü | Symbol der Seite in der Seitenleiste und im Seitenkopf |
| **Kopfbild** | Seitenmenü | Bild über dem Seiteninhalt |

### Kopfbild

Der Dialog **Kopfbild** bietet drei Wege zum Bild:

| Reiter | Inhalt |
|---|---|
| **Bilder** | eine Auswahl fertiger Bilder |
| **URL** | Adresse eines Bildes im Web (**Bild-URL**) |
| **Hochladen** | eine eigene Bilddatei |

Über **Position ändern** verschieben Sie den sichtbaren Ausschnitt (*Ziehe das Bild, um es zu verschieben*) und bestätigen mit **Position speichern**. **Bild entfernen** nimmt das Kopfbild wieder weg.

::: tip Kopfbild mit Bedacht
Ein Kopfbild schiebt den eigentlichen Inhalt nach unten. Auf Smartphones sehen Besucher dann zuerst das Bild. Für Seiten mit einer klaren Aufgabe, etwa eine Eingabemaske ausfüllen oder einen Status ansehen, führt eine Seite ohne Kopfbild schneller zum Ziel.
:::

## Navigation einklappbar

Eine geteilte Seite mit Unterseiten zeigt Besuchern eine Navigation. Zwei Schalter steuern sie:

| Schalter | Beschreibung in der Oberfläche |
|---|---|
| **Navigation einklappbar** | *In der Navigation einer geteilten Seite sind die Unterseiten dieser Seite eingeklappt, bis du sie öffnest. Die erste Ebene unter der geteilten Seite ist immer zu sehen. Aus zeigt alle.* |
| **Unterseiten als Karten zeigen** | *Eine geteilte Seite mit Navigation listet ihre Unterseiten dort, nicht in der Seite. An zeigt sie zusätzlich als Karten in der Seite.* |

**Unterseiten als Karten zeigen** erscheint, sobald die Seite Unterseiten hat.

::: tip Bei vielen Unterseiten einschalten
Eine eingeklappte Navigation bleibt auch bei einem Portal mit vielen Bereichen übersichtlich. Karten in der Seite eignen sich für Startseiten, die als Wegweiser dienen.
:::

## Bearbeitung und Zugriff

### Seite sperren

Wer eine Seite bearbeiten darf, schreibt direkt in ihr. Ist die Seite fertig, schützt **Seite sperren** sie vor Änderungen. Sie finden den Eintrag im Seitenmenü und als Schalter in den Seiteneinstellungen.

Eine gesperrte Seite erscheint so, wie Besucher sie sehen: ohne Bedienelemente des Editors, mit benutzbaren Eingaben. Das Seitenmenü bleibt erreichbar. **Seite entsperren** macht die Seite wieder bearbeitbar.

::: tip Für produktive Seiten empfehlenswert
Sobald eine Seite im Einsatz ist, verhindert die Sperre, dass jemand beim Arbeiten mit der Seite einen Block verschiebt oder Text überschreibt. Sie lässt sich jederzeit wieder aufheben.
:::

## Verwendung in Flows

Der Abschnitt **Verwendung in Flows** enthält zwei Schalter für Seiten, die ein [Flow](/flows/seiten-in-flows) als Flow-Formularseite anzeigt. Auf andere Seiten haben sie keine Wirkung.

| Schalter | Beschreibung in der Oberfläche |
|---|---|
| **Angemeldetes Konto bestätigen** | *Eine Flow-Formularseite zeigt angemeldeten Personen einen Hinweis, mit dem sie bestätigen, dass sie das richtige Konto nutzen. Hat auf andere Seiten keine Wirkung.* |
| **Beim Laden absenden** | *Eine Flow-Formularseite sendet sich selbst ab, sobald sie geöffnet wird und alles gültig ist. Hat auf andere Seiten keine Wirkung.* |

### Angemeldetes Konto bestätigen

::: tip An geteilten Geräten
Sinnvoll überall dort, wo mehrere Personen dasselbe Gerät nutzen: Werkstatt, Empfang, Schulungsraum. So sendet jede Person unter dem eigenen Konto ab.
:::

### Beim Laden absenden

::: warning Braucht vollständige, gültige Werte
Die Seite sendet sich nur dann selbst ab, wenn beim Öffnen alles gültig ist. Pflichteingaben brauchen also bereits einen Wert.

Ein typischer Einsatz ist eine Seite, deren Aufruf den Flow ohne weitere Eingabe fortsetzt, etwa eine Bestätigung per Link.
:::

→ [Seiten in Flows](/flows/seiten-in-flows)

## Weiter

* [Portal veröffentlichen](/seiten/portal-veroeffentlichen)
* [Portal einbetten](/seiten/portal-einbetten)
* [Seite erstellen und bearbeiten](/seiten/seite-erstellen)
