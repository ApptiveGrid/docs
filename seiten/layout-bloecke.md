---
url: https://docs.apptivegrid.de/seiten/layout-bloecke.md
description: Blöcke nebeneinander anordnen, in Tabs gliedern und als Schritte führen.
---

# Layout-Blöcke

Mit Layout-Blöcken wird aus einer Folge von Absätzen eine gestaltete Oberfläche: Kennzahlen stehen nebeneinander, Bereiche liegen in Tabs, ein Antrag führt Schritt für Schritt zum Ziel. Vier Blöcke der Gruppe **Layout** ordnen andere Blöcke an.

| Block | Beschreibung in der Auswahl |
|---|---|
| **Spalten** | *Blöcke nebeneinander* |
| **Zeilen** | *Blöcke untereinander* |
| **Tabs** | *Unterseiten als Tabs zeigen* |
| **Schritte** | *Unterseiten Schritt für Schritt durchgehen* |

::: tip Mit der Gliederung arbeiten
Sobald Sie Layouts verschachteln, zeigt die **Gliederung** im Seitenkopf, welcher Block in welchem liegt. → [Seite erstellen](/seiten/seite-erstellen#gliederung)
:::

***

## Spalten und Zeilen

**Spalten** stellen Blöcke nebeneinander, **Zeilen** untereinander. Die Richtung legen Sie mit der Wahl des Blocks fest.

Ein leeres Layout zeigt **Block hinzufügen**. Danach ergänzen Sie weitere Blöcke über das „+“ neben einem enthaltenen Block.

![Ein Spalten-Layout mit Zähler, Summenkarte und Ringdiagramm nebeneinander](/screenshots/de/seiten/layout-bloecke/spalten.webp)

### Anordnung

Im Blockmenü des Layouts öffnet **Layout-Einstellungen…** die Ausrichtung:

| Einstellung | Spalten | Zeilen |
|---|---|---|
| **Horizontale Ausrichtung** | *Anfang*, *Mitte*, *Ende*, *Abstand dazwischen* | *Anfang*, *Mitte*, *Ende*, *Strecken* |
| **Vertikale Ausrichtung** | *Oben*, *Mitte*, *Unten*, *Strecken* | *Oben*, *Mitte*, *Unten*, *Abstand dazwischen* |
| **Inhalt umbrechen** | *Blöcke, die nicht mehr passen, rutschen in die nächste Zeile.* | nicht vorhanden |

Spalten sind so breit wie ihr Inhalt.

::: tip „Inhalt umbrechen“ für Smartphones
Mit **Inhalt umbrechen** rutschen Spalten bei wenig Platz untereinander und bleiben gut lesbar. Prüfen Sie das Ergebnis in der **Vorschau** in der Breite **Mobil**.
:::

::: tip Kennzahlen als Zeile
Mehrere Zähler und Summenkarten in **Spalten** ergeben eine Kennzahlenzeile, die übliche Grundlage für Dashboards.
:::

***

## Tabs

Tabs gliedern eine Seite in Bereiche, zwischen denen Besucher frei wechseln. Ein neuer Block beginnt mit zwei Tabs. Jeden Tab füllen Sie wie eine Seite: tippen, „/“ für die Blockauswahl, Blöcke verschieben.

| Aktion | Beschriftung |
|---|---|
| Tab anlegen | **Tab hinzufügen** |
| Tab benennen | **Tab umbenennen** |
| Reihenfolge ändern | **Tab nach links verschieben** / **Tab nach rechts verschieben** |
| Tab nur unter einer Bedingung zeigen | **Anzeigen wenn…** |
| Tab entfernen | **Tab löschen** |
| Farbe | **Farben…** im Blockmenü, dort **Tab-Farbe** |

Die Aktionen zum geöffneten Tab stehen im Menü **Tab-Optionen**. Das Löschen fragt nach: *Der Tab und alles darin werden gelöscht.*

Hat der Block keine Tabs, steht dort: *Dieser Block hat noch keine Tabs. Füge einen hinzu, um ihn mit Inhalt zu füllen.*

Enthält ein Tab Eingaben, die noch zu prüfen sind, markiert die Seite ihn: *Dieser Tab hat Felder, die du noch prüfen musst.*

::: tip Wofür Tabs taugen
Für Bereiche, die **unabhängig** voneinander sind und in beliebiger Reihenfolge angesehen werden: „Übersicht“, „Details“, „Dokumente“.

Für einen Ablauf mit Reihenfolge nehmen Sie stattdessen **Schritte**.
:::

***

## Schritte

Schritte führen Besucher nacheinander durch die Bereiche einer Seite, zum Beispiel durch einen Antrag oder eine Checkliste. Ein neuer Block beginnt mit zwei Schritten. Jeden Schritt füllen Sie wie eine Seite.

| Aktion | Beschriftung |
|---|---|
| Schritt anlegen | **Schritt hinzufügen** |
| Schritt benennen | **Schritt umbenennen** |
| Reihenfolge ändern | **Schritt nach vorn verschieben** / **Schritt nach hinten verschieben** |
| Schritt nur unter einer Bedingung zeigen | **Anzeigen wenn…** |
| Schritt entfernen | **Schritt löschen** |
| Farbe | **Farben…** im Blockmenü, dort **Schrittfarbe** |

Die Aktionen zum geöffneten Schritt stehen im Menü **Schritt-Optionen**. Das Löschen fragt nach: *Der Schritt und alles darin werden gelöscht.*

Besucher wechseln mit **Zurück** und **Weiter**. **Weiter** prüft zuerst die Eingaben des geöffneten Schritts. Ein Schritt mit offenen Eingaben wird markiert: *Dieser Schritt hat Felder, die du noch prüfen musst.*

### Zwei Einstellungen

Im Menü **Schritt-Optionen** stehen zwei Schalter für den ganzen Block:

| Einstellung | Wirkung |
|---|---|
| **Schritte der Reihe nach** | Besucher gehen die Schritte in der vorgegebenen Reihenfolge durch und überspringen keinen. |
| **Schritte untereinander** | Die Liste der Schritte steht neben dem Inhalt statt darüber. |

Im Editor öffnen Sie jeden Schritt in beliebiger Reihenfolge, auch wenn **Schritte der Reihe nach** eingeschaltet ist.

::: tip Reihenfolge für Prozesse
**Schritte der Reihe nach** passt zu Anträgen, Onboarding und allem, wo ein späterer Schritt auf einem früheren aufbaut.

Ohne den Schalter können Besucher zwischen den Schritten springen. Das ist angenehmer, wenn die Schritte nur der Gliederung dienen.
:::

::: tip Tabs und Schritte tauschen
Über **Umwandeln in** im Blockmenü wird aus Tabs ein Schritte-Block und umgekehrt. Die Bereiche und ihr Inhalt bleiben erhalten.
:::

→ Regeln für Tabs und Schritte: [Bedingte Sichtbarkeit](/seiten/sichtbarkeit#ganze-bereiche-ein-und-ausblenden)

***

## Welches Layout wofür

| Ziel | Layout |
|---|---|
| Kennzahlen nebeneinander | **Spalten** mit *Inhalt umbrechen* |
| Mehrere unabhängige Bereiche | **Tabs** |
| Geführter Ablauf mit Reihenfolge | **Schritte** mit *Schritte der Reihe nach* |
| Gliederung mit freier Reihenfolge | **Schritte** ohne *Schritte der Reihe nach* |
| Lange Textseite | keine Layouts, nur Überschriften |

## Beispiel: Dashboard-Aufbau

```
Überschrift 1                „Vertrieb“
Spalten                      (Inhalt umbrechen aktiv)
├── Zähler                   offene Anfragen
├── Summenkarte              Auftragswert
└── Ringdiagramm             nach Status
Ansicht                      Detailtabelle
```

## Weiter

* [Blockübersicht](/seiten/bloecke)
* [Seitenlayout](/seiten/seitenlayout)
* [Ansichten und Auswertungen einbetten](/seiten/auswertungen)
