---
url: https://docs.apptivegrid.de/spaces/space-anlegen.md
description: Einen Space erstellen, duplizieren, umbenennen und sinnvoll zuschneiden.
---

# Space anlegen

Ein **Space** bündelt alles, was zu einem Vorhaben gehört: Grids, Formulare, Seiten und Flows. Sie teilen ihn mit Ihrem Team und behalten so Daten und Abläufe an einem Ort.

## Die Space-Übersicht

Nach der Anmeldung begrüßt Sie die Übersicht mit *Willkommen, {Name}* und zeigt alle Spaces, die Ihnen gehören oder mit Ihnen geteilt sind. Geteilte Spaces tragen die Kennzeichnung *Geteilt*.

| Element | Funktion |
|---|---|
| **Spaces suchen** | Filtert die Liste nach dem Namen |
| **Als Kacheln anzeigen** / **Als Liste anzeigen** | Wechselt die Darstellung. Die Wahl bleibt in Ihrem Browser erhalten |
| Ziehen einer Kachel oder Zeile | Ändert die Reihenfolge |
| **Nach vorne** / **Nach hinten** im Menü (…) | Ändert die Reihenfolge per Menü oder Tastatur |
| Menü (…) an jedem Space | Einstellungen, Umbenennen, Icon, Duplizieren, Löschen |

Die Reihenfolge ändern Sie in der vollständigen Liste. Leeren Sie dazu das Suchfeld.

## Space erstellen

1. Öffnen Sie die Space-Übersicht.
2. Klicken Sie auf **Neuer Space**.
3. Wählen Sie, wie Sie starten möchten:

| Weg | Schaltfläche | Ergebnis |
|---|---|---|
| **Vorlage verwenden**: *Mit einer fertigen Lösung direkt loslegen.* | **Vorlagen ansehen** | Ein Space mit fertigem Aufbau, siehe [Mit einer Vorlage starten](/erste-schritte/vorlagen) |
| **Selbst erstellen**: *Mit einem leeren Space anfangen.* | **Leer starten** | Ein leerer Space, den Sie selbst aufbauen |

Für einen leeren Space:

1. Klicken Sie auf **Leer starten**.
2. Geben Sie unter **Name** einen Namen ein.
3. Klicken Sie auf **Space anlegen**.

Mit **Zurück** kehren Sie zur Auswahl zurück.

Haben Sie noch keinen Space, stehen beide Wege direkt auf der Übersicht. **Neuer Space** finden Sie außerdem in der Space-Auswahl der Seitenleiste.

### Regeln für den Namen

* Jeder Name kommt nur einmal vor. Bei einem vergebenen Namen erscheint *Einen Space mit diesem Namen gibt es schon.*
* Namen haben eine Höchstlänge. Das Eingabefeld zeigt sie an, sobald ein Name zu lang ist.

### Der erste Inhalt

Der neue Space öffnet sich sofort. Ein leerer Space zeigt *Dieser Space ist leer* und bietet drei Einstiege:

| Schaltfläche | Wofür |
|---|---|
| **Neues Grid** | Eine Tabelle für Ihre Daten, siehe [Grid anlegen](/grids/grid-anlegen) |
| **Aus CSV-Datei** | Vorhandene Daten übernehmen, siehe [CSV-Import](/grids/csv-import) |
| **Neue Seite** | Eine erste Seite schreiben, siehe [Seite erstellen und bearbeiten](/seiten/seite-erstellen) |

![Der Dialog Neuer Space mit seinen Wegen](/screenshots/de/spaces/space-anlegen/space-anlegen.webp)

## Wie Sie Spaces zuschneiden

Diese Entscheidung prägt die spätere Arbeit. Es lohnt sich, sie vor dem Anlegen kurz zu durchdenken.

::: warning Ein Space ist die Grenze für den Zugriff
Wer Zugriff auf einen Space hat, sieht **alles** darin, im Rahmen seiner [Rolle](/zusammenarbeit/rollen). Die Rolle gilt für den ganzen Space.

Ein Space läuft im Plan seines Eigentümers. Plan und verfügbare [Plätze](/zusammenarbeit/sitzplaetze) sehen Sie in den [Space-Einstellungen](/spaces/einstellungen).
:::

Daraus folgt die Faustregel:

| Situation | Empfehlung |
|---|---|
| Ein Team arbeitet an mehreren Themen | **Ein** Space, mehrere Grids |
| Verschiedene Personenkreise, getrennte Daten | **Mehrere** Spaces |
| Kundendaten, die Kunden nicht gegenseitig sehen dürfen | **Mehrere** Spaces, oder ein [Portal](/seiten/portal-veroeffentlichen) statt Einladung |
| Personalbezogene Daten neben allgemeinen | **Eigener** Space |
| Ausprobieren und Testen | **Eigener** Space |

::: tip Nach Zugriff teilen, nicht nach Thema
Was fachlich zusammengehört, liegt am besten in einem Space. So lassen sich Grids miteinander [verknüpfen](/grids/verknuepfungen), und alle Beteiligten finden alles an einem Ort.
:::

## Mit einer Vorlage starten

Über **Vorlagen ansehen** im Dialog **Neuer Space** legen Sie einen Space mit fertigen Grids und Einträgen an. Sie vergeben optional einen Namen und klicken auf eine Vorlage.

→ [Mit einer Vorlage starten](/erste-schritte/vorlagen)

## Space duplizieren

Ein bewährter Aufbau lässt sich wiederverwenden, etwa für ein neues Projekt oder als Kopie zum Ausprobieren.

1. Öffnen Sie das Menü (…) des Space.
2. Wählen Sie **Duplizieren**.
3. Passen Sie im Dialog **Space duplizieren** den Namen an. Vorgeschlagen wird *{Name} (Kopie)*.
4. Entscheiden Sie mit **Einträge mitkopieren**, ob die Kopie auch die Daten enthält.
5. Klicken Sie auf **Space duplizieren**.

Die Kopie öffnet sich danach direkt.

| **Einträge mitkopieren** | Ergebnis |
|---|---|
| eingeschaltet | Aufbau und Einträge, etwa als Stand zum Testen |
| ausgeschaltet | Nur der Aufbau, etwa als Ausgangspunkt für ein neues Projekt |

Die Kopie ist ein eigener, vollständiger Space: Grids, Ansichten, Formulare, Seiten, Flows, Freigaben und Links werden übernommen.

::: tip Links der Kopie haben eigene Adressen
Die Links werden für die Kopie neu erstellt. Sie haben damit eigene Adressen und eigene QR-Codes; die Links des ursprünglichen Space bleiben unverändert. Geben Sie für die Kopie also die neuen Links und QR-Codes weiter.
:::

## Space umbenennen

1. Öffnen Sie das Menü (…) des Space.
2. Wählen Sie **Umbenennen**.
3. Geben Sie im Dialog **Space umbenennen** den neuen Namen ein und klicken Sie auf **Speichern**.

Alternativ ändern Sie den Namen in den [Space-Einstellungen](/spaces/einstellungen) unter **Allgemein**.

Umbenennen und Icon stehen Eigentümern und Admins zur Verfügung. Fehlt ein Menüpunkt, sehen Sie unter [Rollen](/zusammenarbeit/rollen) nach.

## Weiter

* [Symbol, Farbe und Kategorie](/spaces/symbol-und-farbe)
* [Navigation einrichten](/spaces/navigation)
* [Space-Einstellungen](/spaces/einstellungen)
* [Personen einladen](/zusammenarbeit/personen-einladen)
* [Space löschen](/spaces/space-loeschen)
