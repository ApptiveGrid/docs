---
url: https://docs.apptivegrid.de/seiten/bloecke.md
description: >-
  Die fünf Blockgruppen in ApptiveGrid-Seiten und wann Sie welchen Block
  brauchen.
---

# Blockübersicht

Blöcke sind die Bausteine einer Seite. Mit ihnen wird aus einem Textdokument ein Dashboard, ein Kundenportal oder eine Eingabemaske. Diese Seite ordnet die Blöcke ein. Die Liste mit den Einstellungen steht in der [Blocktypen-Referenz](/referenz/blocktypen).

Sie öffnen die Blockauswahl im Editor mit „/“ in einer leeren Zeile oder über das „+“ neben einem Block. → [Seite erstellen und bearbeiten](/seiten/seite-erstellen#blocke-einfugen)

## Die fünf Gruppen

Die Blockauswahl ist gegliedert in:

| Gruppe | Wofür |
|---|---|
| **Grundlagen** | Text, Überschriften, Unterseiten, Bilder |
| **Layout** | Blöcke nebeneinander, untereinander, in Tabs oder Schritten anordnen |
| **Daten & Karten** | Daten aus Ansichten anzeigen und auswerten |
| **Speziell** | Externes einbetten, Links öffnen, eigenes HTML |
| **Eingaben** | Antworten einsammeln |

## Grundlagen

Der Grundstock jeder Seite:

| Block | Beschreibung in der Auswahl |
|---|---|
| **Text** | *Einfach lostippen* |
| **Überschrift 1** bis **Überschrift 4** | *Große, mittlere oder kleine Überschrift* |
| **Unterseite** | *Eine verschachtelte Seite* |
| **Bild** | *Bild per URL einbetten* |

Damit bauen Sie Dokumentation, Handbücher und Notizen.

## Layout

| Block | Beschreibung in der Auswahl |
|---|---|
| **Spalten** | *Blöcke nebeneinander* |
| **Zeilen** | *Blöcke untereinander* |
| **Tabs** | *Unterseiten als Tabs zeigen* |
| **Schritte** | *Unterseiten Schritt für Schritt durchgehen* |

→ [Layout-Blöcke](/seiten/layout-bloecke)

## Daten & Karten

Hier liegt der eigentliche Unterschied zu einem Textdokument: Diese Blöcke zeigen Daten aus Ihren Grids. Nach der Auswahl wählen Sie die Ansicht, bei Summenkarte und Ringdiagramm zusätzlich die Spalte.

### Daten anzeigen

* **Ansicht**: *Eine Ansicht mit ihren eigenen Bedienelementen zeigen*. Der wichtigste Block für Portale.
* **Eintragsliste**: *Ein Element pro Zeile, aus einer Vorlage*
* **Dateiliste**: *Alle Dateien der Zeilen einer Ansicht*

### Auswerten

* **Zähler**: *Die Zeilen einer Ansicht zählen*
* **Summenkarte**: *Eine Zahlenspalte einer Ansicht addieren*
* **Ringdiagramm**: *Zeilen nach einer Einfachauswahl-Spalte aufteilen*

::: tip Ein Dashboard in fünf Minuten
Drei bis vier Auswertungsblöcke in **Spalten** ergeben eine Kennzahlenzeile. Darunter eine **Ansicht** mit den Details. Mehr braucht ein brauchbares Dashboard meist nicht.
:::

→ [Ansichten und Auswertungen einbetten](/seiten/auswertungen)

### Eingaben aus einem Grid und Flows

* **Felder eines Grids**: *Ein Eingabefeld pro Feld einer Ansicht*
* **Flow**: *Einen Flow zeigen und im Flow-Editor öffnen*

## Speziell

| Block | Beschreibung in der Auswahl |
|---|---|
| **Einbettung** | *Einen Link einbetten* |
| **Video** | *Eine URL oder ein hochgeladenes Video* |
| **Aktionsbutton** | *Öffnet einen Link in einem Dialog oder neuen Tab* |
| **QR-Code** | *Ein scanbarer Code für einen Link* |
| **HTML** | *Dein eigener HTML-Inhalt* |

Aktionsbutton und QR-Code führen zu einem geteilten Link, zum Beispiel zu einem Formular. Der QR-Code eignet sich für Aushänge und Ausdrucke.

→ [HTML-Blöcke](/seiten/html-bloecke)

## Eingaben

Eingaben sammeln Antworten ein. Sie lassen sich frei platzieren, mit Text und Layout kombinieren und über [bedingte Sichtbarkeit](/seiten/sichtbarkeit) ein- und ausblenden.

Grob nach Zweck:

| Zweck | Blöcke |
|---|---|
| Text | Texteingabe, Mehrzeiliger Text |
| Zahlen | Zahl, Dezimalzahl, Währung, Skala |
| Auswahl | Einzelauswahl, Einzelauswahl als Liste, Mehrfachauswahl, Checkbox, Ja / Nein |
| Zeit | Datum, Datum & Uhrzeit |
| Kontakt | E-Mail, Telefon, URL, Adresse |
| Ort | Standort |
| Verknüpfung | Verweis, Verweise |
| Dateien und Medien | Anhang, Anhänge, Foto, Video-Upload, Sprachaufnahme |
| Sonstiges | Unterschrift, Barcode-Scanner, HTML mit Formularfeldern |

→ [Eingabeblöcke](/seiten/eingabebloecke)

## Welcher Block für welche Aufgabe

| Sie wollen … | Block |
|---|---|
| Eine Tabelle im Portal zeigen | **Ansicht** |
| Eine Kennzahl hervorheben | **Zähler** oder **Summenkarte** |
| Eine Verteilung zeigen | **Ringdiagramm** |
| Ein Formular per Klick öffnen | **Aktionsbutton** |
| Etwas am Aushang scannbar machen | **QR-Code** |
| Dateien einsammeln | **Anhang** oder **Anhänge** |
| Dateien aus Einträgen auflisten | **Dateiliste** |
| Inhalte je Eintrag wiederholen | **Eintragsliste** |
| Etwas Externes zeigen | **Einbettung** |
| Volle gestalterische Freiheit | **HTML** |
| Mehrere Bereiche auf einer Seite | **Tabs** |
| Einen geführten Ablauf | **Schritte** |

## Blöcke umwandeln

Über **Umwandeln in** im Blockmenü wechseln Sie die Art eines Blocks, ohne ihn neu anzulegen. Text, enthaltene Tabs und die gewählte Ansicht oder der gewählte Link bleiben erhalten.

| Von | Nach |
|---|---|
| Text | Überschrift 1 bis 4 |
| Überschrift | Absatz |
| Tabs | Schritte, und umgekehrt |
| Aktionsbutton | QR-Code, und umgekehrt |
| Zähler | Summenkarte |

## Blöcke verschachteln

Layout-Blöcke enthalten andere Blöcke. Zwei Kennzahlen nebeneinander und darunter eine Tabelle bauen Sie so:

```
Spalten
├── Zähler
└── Summenkarte
Ansicht
```

Bei tieferer Verschachtelung hilft die [Gliederung](/seiten/seite-erstellen#gliederung): Sie zeigt, welcher Block in welchem liegt.

## Weiter

* [Blocktypen-Referenz](/referenz/blocktypen)
* [Layout-Blöcke](/seiten/layout-bloecke)
* [Ansichten und Auswertungen einbetten](/seiten/auswertungen)
* [Bedingte Sichtbarkeit](/seiten/sichtbarkeit)
