---
url: https://docs.apptivegrid.de/ansichten/karte.md
description: Einträge als Marker auf einer Landkarte darstellen, mit Eintragsliste daneben.
---

# Karte

Die **Karte** zeigt Einträge als Marker auf einer Landkarte, daneben steht die Liste aller Einträge. So sehen Sie, was wo liegt, und springen mit einem Klick vom Eintrag zum Ort und zurück.

**Geeignet für:** Filialen, Kunden, Einsatzorte, Objekte, Veranstaltungsorte, Außendienstplanung.

## Voraussetzung: ein Standortfeld

Die Position der Marker kommt aus einem Feld vom Typ **Geolokalisierung** oder **Adresse**. Die Ansicht nennt es **Standortfeld**.

* Bei **Geolokalisierung** stehen die Koordinaten direkt im Feld. Jeder Eintrag mit Wert erscheint als Marker.
* Bei **Adresse** erscheint ein Eintrag als Marker, sobald an seiner Adresse eine Position auf der Karte gesetzt ist.

::: tip Tarifabhängig: Position für Adressen
Die Position auf der Karte für Adressfelder ist tarifabhängig. Der Hinweis der Anwendung lautet: *Kartenpins für Adressen gibt es ab dem Pro-Tarif.* → [Tarif ändern](/spaces/einstellungen#tarif)

Felder vom Typ **Geolokalisierung** erscheinen unabhängig davon auf der Karte.
:::

## Karte anlegen

1. Klicken Sie in der Seitenleiste unter dem Grid auf **Ansicht oder Formular hinzufügen** und wählen Sie unter *Ansicht hinzufügen* den Typ **Karte**.
2. Geben Sie im Dialog **Neue Ansicht** einen Namen ein und bestätigen Sie mit **Ansicht anlegen**.
3. Die neue Ansicht meldet *Diese Ansicht ist noch nicht eingerichtet.* Wählen Sie dort das **Standortfeld**. Die Karte erscheint sofort.

Hat das Grid noch kein passendes Feld, erscheint der Hinweis *Leg zuerst ein Standort- oder Adressfeld im Grid an.*

Das Standortfeld ändern Sie später im Menü **…** der Ansicht über **Ansicht einrichten…**. Dort legen Sie unter **Felder in dieser Ansicht** auch fest, welche Felder der geteilte Link, der CSV-Export und der Eintragsdialog zeigen.

![Die Räume als Marker auf der Karte, daneben die Liste der Einträge](/screenshots/de/ansichten/karte/karte.webp)

## In der Karte arbeiten

### Auf der Karte

| Element | Funktion |
|---|---|
| **Marker** | Ein Eintrag. Ein Klick zeigt eine kleine Karte mit seinen Feldern, **Eintrag öffnen** führt zum ganzen Eintrag |
| **Liste einblenden** / **Liste ausblenden** | Zeigt oder verbirgt die Eintragsliste neben der Karte |
| **Alle Marker zeigen** | Wählt den Ausschnitt so, dass alle Marker sichtbar sind |
| **In diesem Bereich suchen** | Zeigt die Einträge, die der Kartenmitte am nächsten liegen. Verfügbar bei einem Standortfeld vom Typ **Geolokalisierung** |
| Statuszeile | Nennt die Zahl der Marker und der Einträge ohne Standort |

Nach **In diesem Bereich suchen** steht in der Statuszeile *Am nächsten zur Kartenmitte*. Mit **Alle Einträge zeigen** kehren Sie zur vollständigen Anzeige zurück.

Die Ansicht merkt sich Ausschnitt und Zoom, wenn Sie die Ansicht bearbeiten dürfen. Beim nächsten Öffnen steht die Karte wieder dort.

### Die Eintragsliste

Die Liste **Einträge** zeigt alle Einträge der Ansicht: zuerst die mit Marker, darunter die Gruppe **Ohne Standort**.

* Ein Klick auf eine Zeile öffnet den Eintrag.
* Die Schaltfläche *… auf der Karte zeigen* an einer Zeile führt die Karte zum Marker dieses Eintrags.

So finden Sie auch schnell die Einträge, denen noch ein Standort fehlt: Sie stehen gesammelt unter **Ohne Standort**.

Auf schmalen Bildschirmen teilen sich Karte und Liste den Platz. Eine Schaltfläche am unteren Rand wechselt zwischen **Liste** und **Karte**.

### Einträge anlegen

**Neu** in der Werkzeugleiste öffnet den Dialog **Eintrag erstellen**. Sobald der Eintrag einen Standort hat, erscheint er als Marker.

## Felder auf der kleinen Karte

Über **Felder** in der Werkzeugleiste öffnen Sie die Liste **Felder im Karten-Popup**. Dort wählen Sie, welche Felder die kleine Karte eines Markers zeigt. Im Abschnitt **Anzeige** blenden Sie mit **Feldnamen anzeigen** die Feldnamen ein oder aus und stellen mit **URLs als Buttons anzeigen** Felder vom Typ **Weblink** als Schaltflächen dar.

## Filter

Über **Filter** grenzen Sie die Karte ein, etwa auf eine Region oder einen Status. Eine Sortierung bietet die Karte nicht an.

::: tip Karten nach Zweck trennen
Statt aller Standorte auf einer Karte lohnen sich mehrere Ansichten: „Aktive Kunden“, „Offene Einsätze“, „Region Nord“. Mit vielen Markern liest sich eine gefilterte Karte deutlich leichter.
:::

→ [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)

## Weiter

* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht)
* [Spaltentypen-Referenz](/referenz/spaltentypen) mit Adresse und Geolokalisierung im Detail
* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
