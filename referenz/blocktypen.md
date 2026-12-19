---
url: https://docs.apptivegrid.de/referenz/blocktypen.md
description: >-
  Alle Blöcke, die in ApptiveGrid-Seiten zur Verfügung stehen, mit ihren
  wichtigsten Einstellungen.
---

# Blocktypen — Referenz

Aus Blöcken setzen Sie Seiten zusammen: ein Handbuch, ein Dashboard mit Kennzahlen, ein Portal für Kunden oder eine Eingabemaske für den Außendienst. Diese Referenz führt alle Blöcke auf, die die Blockauswahl anbietet, mit der Beschreibung aus der Auswahl und den wichtigsten Einstellungen.

Die Blockauswahl öffnen Sie im Editor mit „/“ in einer leeren Zeile oder über das „+“ neben einem Block. Über *Blocktypen durchsuchen…* finden Sie einen Block schnell. Die Auswahl ist in fünf Gruppen gegliedert, diese Referenz folgt derselben Reihenfolge:

| Gruppe | Wofür |
|---|---|
| [Grundlagen](#grundlagen) | Text, Überschriften, Unterseiten, Bilder |
| [Layout](#layout) | Blöcke anordnen, in Tabs oder Schritten |
| [Daten & Karten](#daten-karten) | Daten aus Ansichten anzeigen und auswerten |
| [Speziell](#speziell) | Externes einbetten, Links öffnen, eigenes HTML |
| [Eingaben](#eingaben) | Antworten einsammeln |

Die Einstellungen eines Blocks öffnen Sie über seinen Griff im **Blockmenü**. Dort finden Sie je nach Block auch **Farben…**, **Anzeigen wenn…** für die [bedingte Sichtbarkeit](/seiten/sichtbarkeit), das Verschieben und **Block löschen**. → [Seite erstellen und bearbeiten](/seiten/seite-erstellen)

***

## Grundlagen

| Block | Beschreibung in der Auswahl |
|---|---|
| **Text** | *Einfach lostippen* |
| **Überschrift 1** bis **Überschrift 4** | *Große, mittlere oder kleine Überschrift* |
| **Unterseite** | *Eine verschachtelte Seite* |
| **Bild** | *Bild per URL einbetten* |

### Text und Überschriften

Text und Überschriften richten Sie im Blockmenü aus: **Linksbündig**, **Zentriert**, **Rechtsbündig** oder **Blocksatz**. Über **Umwandeln in** wird aus einem Text eine Überschrift und umgekehrt.

### Unterseite

Fügt eine verschachtelte Seite ein und zeigt sie als Karte, die zur Unterseite führt. → [Was sind Seiten](/seiten/was-sind-seiten)

### Bild

Zeigt ein Bild aus dem Web. Über **Bild bearbeiten** tragen Sie die **Bild-URL** ein.

***

## Layout

| Block | Beschreibung in der Auswahl |
|---|---|
| **Spalten** | *Blöcke nebeneinander* |
| **Zeilen** | *Blöcke untereinander* |
| **Tabs** | *Unterseiten als Tabs zeigen* |
| **Schritte** | *Unterseiten Schritt für Schritt durchgehen* |

| Block | Wichtigste Einstellungen |
|---|---|
| **Spalten**, **Zeilen** | **Layout-Einstellungen…** mit **Horizontale Ausrichtung** und **Vertikale Ausrichtung**, bei Spalten zusätzlich **Inhalt umbrechen** |
| **Tabs** | Tabs hinzufügen, umbenennen, verschieben und löschen über **Tab-Optionen**, **Tab-Farbe** unter **Farben…** |
| **Schritte** | dasselbe über **Schritt-Optionen**, dazu die Schalter **Schritte der Reihe nach** und **Schritte untereinander** |

Über **Umwandeln in** wird aus Tabs ein Schritte-Block und umgekehrt. Einzelne Tabs und Schritte lassen sich mit **Anzeigen wenn…** an eine Bedingung knüpfen.

→ [Layout-Blöcke](/seiten/layout-bloecke)

***

## Daten & Karten

Diese Blöcke zeigen Daten aus Ihren Grids. Nach der Wahl des Blocks wählen Sie die Ansicht, bei Summenkarte, Ringdiagramm und Eintragsliste zusätzlich eine Spalte.

| Block | Beschreibung in der Auswahl |
|---|---|
| **Ansicht** | *Eine Ansicht mit ihren eigenen Bedienelementen zeigen* |
| **Zähler** | *Die Zeilen einer Ansicht zählen* |
| **Summenkarte** | *Eine Zahlenspalte einer Ansicht addieren* |
| **Ringdiagramm** | *Zeilen nach einer Einfachauswahl-Spalte aufteilen* |
| **Dateiliste** | *Alle Dateien der Zeilen einer Ansicht* |
| **Eintragsliste** | *Ein Element pro Zeile, aus einer Vorlage* |
| **Felder eines Grids** | *Ein Eingabefeld pro Feld einer Ansicht* |
| **Flow** | *Einen Flow zeigen und im Flow-Editor öffnen* |

### Ansicht

Bettet eine bestehende Ansicht in ihrem Ansichtstyp ein, mit gespeichertem Filter, Sortierung und sichtbaren Feldern. Der wichtigste Block für Portale und Dashboards.

**Ansichts-Einstellungen…** im Blockmenü:

| Einstellung | Wirkung |
|---|---|
| **Suche anzeigen** | Besucher können in den Einträgen suchen |
| **Filter anzeigen** | Besucher können für sich selbst temporär filtern |
| **CSV-Download anzeigen** | Besucher können die Einträge als Datei laden |
| **Einträge schreibgeschützt** | Einträge lassen sich im Block nicht ändern |
| **Detailansicht nicht öffnen** | Ein Klick auf einen Eintrag öffnet nichts |
| **Titel ausblenden** | Blendet den Titel über der Ansicht aus |
| **In voller Breite anzeigen** | Der Block nutzt die gesamte Seitenbreite |
| **Button-Farbe** | Farbe der Bedienelemente |

::: tip Reine Anzeige
Soll die Ansicht nur informieren, schalten Sie **Einträge schreibgeschützt** und **Detailansicht nicht öffnen** ein. Besucher einer geteilten Seite sehen die Ansicht ohnehin nur lesend.
:::

::: tip Eine eigene Ansicht für die Seite
Betten Sie nicht Ihre Arbeitsansicht ein. Legen Sie für die Seite eine eigene Ansicht an, die nur die gewünschten Felder und Einträge zeigt.
:::

→ [Ansichten und Auswertungen einbetten](/seiten/auswertungen#ansicht)

### Zähler, Summenkarte und Ringdiagramm

| Block | Zeigt | Hinweis der Anwendung, wenn ein passendes Feld fehlt |
|---|---|---|
| **Zähler** | die Anzahl der Zeilen einer Ansicht | – |
| **Summenkarte** | die Summe einer **Zahlenspalte zum Addieren** | *Diese Ansicht hat keine Zahlenspalte (Ganzzahl, Dezimalzahl oder Währung).* |
| **Ringdiagramm** | die Verteilung über eine **Einfachauswahl-Spalte fürs Diagramm** | *Diese Ansicht hat keine Einfachauswahl-Spalte.* |

Der Filter der Ansicht bestimmt, was gezählt oder addiert wird. Das Ringdiagramm stellen Sie über **Diagrammeinstellungen…** ein: **Überschrift**, **Legende anzeigen** und **Farben** je Option.

Bei sehr langen Ansichten addiert die Summenkarte die ersten Zeilen und sagt das mit einem Hinweis. Für Gesamtsummen über große Bestände eignet sich die [Gruppierung mit Aggregat](/ansichten/filtern-sortieren-gruppieren#aggregate) oder ein Feld vom Typ [Summe berechnen](/referenz/spaltentypen#summe-berechnen).

→ [Ansichten und Auswertungen einbetten](/seiten/auswertungen#zahler)

### Dateiliste

Listet alle Dateien aus den Zeilen einer Ansicht an einer Stelle auf, etwa die Unterlagen aller Aufträge.

### Eintragsliste

Zeigt für jeden Eintrag einer Ansicht ein Element, dessen Aussehen Sie mit einer HTML-Vorlage selbst bestimmen. Beim Einfügen wählen Sie eine **Textspalte für jedes Element**. Über **Listeneinstellungen…** gestalten Sie die **Eintragsvorlage (HTML)**.

→ [Eintragsliste](/seiten/auswertungen#eintragsliste)

### Felder eines Grids

Zeigt für jedes Feld einer Ansicht ein Eingabefeld. So entsteht eine Eingabemaske, ohne jede Eingabe einzeln einzufügen. → [Eingabeblöcke](/seiten/eingabebloecke#felder-eines-grids)

### Flow

Zeigt einen Flow auf der Seite und öffnet ihn im Flow-Editor. Beim Einfügen wählen Sie den Flow unter **Flow wählen**.

***

## Speziell

| Block | Beschreibung in der Auswahl |
|---|---|
| **Einbettung** | *Einen Link einbetten* |
| **Video** | *Eine URL oder ein hochgeladenes Video* |
| **Aktionsbutton** | *Öffnet einen Link in einem Dialog oder neuen Tab* |
| **QR-Code** | *Ein scanbarer Code für einen Link* |
| **HTML** | *Dein eigener HTML-Inhalt* |

### Einbettung

Zeigt eine Webseite, ein Video oder ein Dokument aus dem Web direkt auf der Seite. Über **Einbettung bearbeiten** tragen Sie die **Einbettungs-URL** ein. Die Höhe ändern Sie mit dem Griff unter dem Block.

### Video

Zeigt ein Video. Über **Video bearbeiten** geben Sie die **Video-URL** an. Mit **Muss bis zum Ende angesehen werden** im Blockmenü wird das Ansehen zur Voraussetzung. → [Eingabeblöcke](/seiten/eingabebloecke#video)

### Aktionsbutton und QR-Code

Beide führen zu einem Link, etwa zum Link eines Formulars. Beim Einfügen wählen Sie ihn unter **Link auswählen**.

| Block | Wichtigste Einstellungen |
|---|---|
| **Aktionsbutton** | **Button-Einstellungen…** mit **Beschriftung**, **Button-Farbe**, **Textfarbe**, **Link öffnen** (**In einem Dialog auf dieser Seite** oder **In einem neuen Tab**) und **Dialog schließen, wenn das Formular abgeschlossen ist**. Führt der Button zu einem Formular, belegen Sie es über **Formular vorbelegen…** vor. |
| **QR-Code** | die Farbe des Codes über **Farben…** |

Über **Umwandeln in** wird aus einem Aktionsbutton ein QR-Code und umgekehrt. Der QR-Code eignet sich für Aushänge und Ausdrucke.

→ [Aktionsbutton und QR-Code](/seiten/auswertungen#aktionsbutton-und-qr-code)

### HTML

Eigener HTML-Inhalt für eine Darstellung ganz nach Ihren Vorstellungen. Im Dialog **HTML bearbeiten** schreiben Sie den Code und sehen daneben die **Vorschau**. Dazu kommen **Breite**, **Höhe** und **Höhe an den Inhalt anpassen**. Zwischen doppelten geschweiften Klammern setzen Sie ApptiveScript-Ausdrücke ein, etwa {{ today().localeString() }}.

→ [HTML-Blöcke](/seiten/html-bloecke)

***

## Eingaben

Eingaben sammeln Antworten ein. Die meisten tragen in der Auswahl die Beschreibung *Eine Antwort einsammeln*.

| Zweck | Blöcke |
|---|---|
| Text | **Texteingabe**, **Mehrzeiliger Text**, **E-Mail**, **Telefon**, **URL**, **Adresse** |
| Zahlen | **Zahl**, **Dezimalzahl**, **Währung**, **Skala** |
| Datum | **Datum**, **Datum & Uhrzeit** |
| Auswahl | **Checkbox**, **Ja / Nein**, **Einzelauswahl**, **Einzelauswahl als Liste**, **Mehrfachauswahl** |
| Bezüge | **Person** (*Eine Person, zum Beispiel ein Bearbeiter*), **Verweis** (*Eine Zeile einer anderen Tabelle wählen*), **Verweise** (*Mehrere Zeilen einer anderen Tabelle wählen*), **Standort** |
| Dateien und Aufnahmen | **Anhang**, **Anhänge**, **Foto**, **Video-Upload**, **Sprachaufnahme**, **Unterschrift** |
| Codes | **Barcode-Scanner**, **Einmalcode** |
| Eigenes HTML | **HTML mit Formularfeldern** |

### Gemeinsame Einstellungen

| Eintrag im Blockmenü | Wirkung |
|---|---|
| **Pflichtfeld** | Die Eingabe muss ausgefüllt sein |
| **Nur lesbar** | Die Eingabe wird angezeigt, lässt sich aber nicht ändern |
| **Schlüssel…** | legt den **Eingabeschlüssel** fest, unter dem die Antwort gespeichert und weitergegeben wird |
| **Anzeigen wenn…** | blendet die Eingabe abhängig von anderen Antworten ein |

→ [Der Eingabeschlüssel](/seiten/eingabebloecke#der-eingabeschlussel)

### Einstellungen einzelner Eingaben

| Block | Einstellung im Blockmenü |
|---|---|
| **Einzelauswahl**, **Einzelauswahl als Liste**, **Mehrfachauswahl** | **Optionen…** |
| **Skala** | **Skaleneinstellungen…** mit den Stilen **NPS (0 bis 10)**, **Segmentierte Buttons**, **Sterne**, **Gesichter**, **Schieberegler** |
| **Checkbox** | **Muss angehakt sein** |
| **Ja / Nein** | **Ja/Nein-Beschriftungen…** |
| **Anhänge** | **Dateilimits…** mit **Maximale Anzahl Dateien**, **Erlaubte Dateitypen** und **Nur ergänzen** |
| **Foto** | **Foto-Einstellungen…** mit **Anweisung** und **Button-Farbe** |
| **Video-Upload** | **Video-Einstellungen…** mit **Anweisung** |
| **Barcode-Scanner** | **Scanner-Einstellungen…** mit **Textfeld anzeigen** und **Button-Farbe** |
| **Einmalcode** | **Codelänge…** |
| **Währung** | **Währung…** |
| **Verweis**, **Verweise** | **Verknüpfte Ansicht…** |

::: tip Sprachaufnahme mit Flows kombinieren
Eine Sprachaufnahme lässt sich im Flow mit dem Schritt **Sprache zu Text** in Text umwandeln. So werden aus gesprochenen Meldungen durchsuchbare Einträge. → [Aktionen](/flows/aktionen)
:::

### HTML mit Formularfeldern

Wie der HTML-Block, aber die Eingabefelder in Ihrem HTML senden ihre Werte mit der Seite ab. Jedes Feld, das übermittelt werden soll, braucht ein `name`- oder `id`-Attribut. Der Dialog zeigt unter **Das sendet dieser Block mit der Seite**, welche Werte ankommen. → [HTML-Blöcke](/seiten/html-bloecke#html-mit-formularfeldern)

→ [Eingabeblöcke](/seiten/eingabebloecke)

***

## Weiter

* [Blockübersicht](/seiten/bloecke)
* [Layout-Blöcke](/seiten/layout-bloecke)
* [Ansichten und Auswertungen einbetten](/seiten/auswertungen)
* [Eingabeblöcke](/seiten/eingabebloecke)
