---
url: https://docs.apptivegrid.de/grids/grid-anlegen.md
description: >-
  Ein Grid anlegen, Einträge erfassen und Felder mit dem passenden Spaltentyp
  konfigurieren.
---

# Ihr erstes Grid

Ein **Grid** ist eine Tabelle mit strukturierten Daten. Es ist der Ausgangspunkt für alles Weitere: Formulare schreiben in ein Grid, Ansichten zeigen ein Grid, Flows reagieren auf Änderungen in einem Grid.

## Grid anlegen

1. Öffnen Sie den Space, in dem das Grid entstehen soll.
2. Wählen Sie in der Übersicht des Space **Grid hinzufügen**. Alternativ klicken Sie in der Seitenleiste neben **Grids** auf **+** und wählen **Neues Grid**.
3. Geben Sie im Dialog **Neues Grid** einen **Name** ein und bestätigen Sie mit **Grid anlegen**.

ApptiveGrid legt gleich eine erste Ansicht vom Typ **Tabelle** an und öffnet sie. Sie arbeiten also immer in einer Ansicht auf das Grid, siehe [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht).

::: tip Mit vorhandenen Daten starten
Liegen Ihre Daten schon als Tabelle vor, wählen Sie an derselben Stelle **Aus CSV-Datei**. Der Dialog **Neues Grid aus einer CSV-Datei** beschreibt, was passiert:

> *Erstellt ein neues Grid mit einer Spalte für jede Spalte der Datei und einer Zeile für jede Zeile.*

Das Grid heißt wie die Datei, die Spalten kommen als Textfelder an. Den passenden Spaltentyp stellen Sie danach je Feld ein, siehe [Typ ändern](/grids/felder#typ-andern).
:::

::: tip Namen später ändern
Ein Grid benennen Sie jederzeit um: Öffnen Sie in der Seitenleiste das Menü **…** in der Zeile des Grids und wählen Sie **Umbenennen**. Im selben Menü finden Sie **Icon**, **Key**, **Feldschlüssel bearbeiten…**, **Link kopieren** und **Löschen**.
:::

![Der Dialog Neues Grid mit eingetragenem Namen](/screenshots/de/grids/grid-anlegen/grid-anlegen.webp)

## Einträge anlegen

Ein **Eintrag** ist eine Zeile. Sie legen ihn auf vier Wegen an:

| Weg | Wann sinnvoll |
|---|---|
| Direkt in der Tabelle über **Eintrag hinzufügen** | Beim Aufbau und für schnelle Ergänzungen |
| Über **Neu** und den Dialog **Eintrag erstellen** | Wenn viele Felder zu füllen sind |
| Über ein [Formular](/formulare/formular-erstellen) | Wenn andere Personen Daten liefern sollen |
| Über einen [Flow](/flows/aktionen) | Wenn Einträge automatisch entstehen sollen |

Mehr dazu unter [Einträge anlegen und bearbeiten](/grids/eintraege).

::: warning Grenze für Einträge je Grid
Die Anzahl der Einträge pro Grid ist tarifabhängig. Ist sie erreicht, zeigt ApptiveGrid einen Hinweis:

> *Dein Plan erlaubt {limit} Einträge pro Grid, und dieses Grid hat das Limit erreicht. Wechsle in einen höheren Plan, um weitere hinzuzufügen.*
> :::

## Felder anlegen

Ein **Feld** ist eine Spalte. Jedes Feld hat einen **Spaltentyp**, der bestimmt:

* welche Werte zulässig sind,
* wie der Wert dargestellt wird,
* welche Filterbedingungen zur Verfügung stehen,
* ob und wie er in Formularen abgefragt werden kann.

So legen Sie ein Feld an:

1. Klicken Sie am rechten Ende der Spaltenköpfe auf **+** (**Feld hinzufügen**).
2. Vergeben Sie einen **Name**.
3. Wählen Sie den **Typ**.
4. Konfigurieren Sie den Typ, falls er Einstellungen hat (etwa Optionen oder eine Währung).
5. Bestätigen Sie mit **Feld hinzufügen**.

Alle Einzelheiten stehen unter [Felder anlegen und ändern](/grids/felder).

### Den richtigen Spaltentyp wählen

Der Typ ist die wichtigste Entscheidung beim Anlegen eines Feldes. Eine grobe Orientierung:

| Sie wollen erfassen … | Spaltentyp |
|---|---|
| Kurzen Text, Namen, Betreff | **Text** |
| Längeren, formatierten Text | **Formatierter Text** |
| Ganze Zahl (Menge, Anzahl) | **Zahl** |
| Zahl mit Nachkommastellen | **Kommazahl** |
| Geldbetrag | **Währung** |
| Datum ohne Uhrzeit | **Datum** |
| Datum mit Uhrzeit | **Datum und Uhrzeit** |
| Ja/Nein | **Häkchen** |
| Eine Option aus einer festen Liste | **Einzelauswahl** |
| Mehrere Optionen aus einer Liste | **Mehrfachauswahl** |
| Verweis auf einen Eintrag in einem anderen Grid | **Eintrag verknüpfen** |
| Verweise auf mehrere Einträge | **Mehrere Einträge verknüpfen** |
| Eine Person aus Ihrem Team | **Benutzer** |
| Eine oder mehrere Gruppen Ihrer Organisation | **Gruppe**, **Gruppen** |
| Dateien und Bilder | **Dateien** |
| Postanschrift | **Adresse** |
| Geokoordinaten | **Geolokalisierung** |
| E-Mail-Adresse | **E-Mail** |
| Telefonnummer | **Telefon** |
| Webadresse | **Weblink** |
| Unterschrift | **Unterschrift** |

Die vollständige Liste mit allen Einstellungen steht in der [Spaltentypen-Referenz](/referenz/spaltentypen).

### Automatisch gefüllte Felder

Zwei Typen befüllt ApptiveGrid selbst. Sie halten fest, wann und durch wen ein Eintrag entstanden ist:

* **Erstellt am**: Zeitpunkt der Anlage
* **Erstellt von**: wer den Eintrag angelegt hat

Das Feld **Benutzer** verweist ebenfalls auf eine Person, wird aber von Ihnen gefüllt: Sie wählen die Person im Eintrag aus.

::: tip „Erstellt von" zeigt nicht nur Menschen
Wurde ein Eintrag über ein Formular angelegt, steht dort *Formular-Link*. Kam er über die Programmierschnittstelle, steht dort *API-Zugangsdaten*. Das hilft bei der Frage, woher ein Datensatz stammt.
:::

### Berechnete Felder

Drei Typen berechnen ihren Wert aus anderen Daten. Im Dialog steht dazu der Hinweis *Werte dieses Typs berechnet ApptiveGrid.*

* **Wert übernehmen**: holt einen Wert aus einem verknüpften Eintrag
* **Summe berechnen**: summiert Werte über mehrere verknüpfte Einträge
* **Formel**: berechnet einen Wert aus einem Ausdruck

**Wert übernehmen** und **Summe berechnen** bauen auf einer Verknüpfung auf, legen Sie diese also zuerst an. Details unter [Berechnete Felder](/grids/berechnete-felder).

## Feld ändern

Über das Menü im Spaltenkopf öffnen Sie mit **Feld bearbeiten** den Dialog für Name, Typ und Beschreibung.

::: tip Typänderung mit Rückfrage
Ändern Sie den Typ eines Feldes, wandelt ApptiveGrid die vorhandenen Werte um, wo das möglich ist. Passen Werte nicht zum neuen Typ, fragt ApptiveGrid vor der Änderung nach, was mit ihnen geschehen soll. Bei großen Umstellungen hält ein [CSV-Export](/grids/csv-export) den alten Stand zusätzlich fest. Mehr unter [Typ ändern](/grids/felder#typ-andern).
:::

Zwei Meldungen begegnen Ihnen hier am ehesten:

**„Änderung nicht möglich: Ein Filter verwendet dieses Feld."**
Ein Filter in einer Ansicht verweist auf dieses Feld. Entfernen Sie den Filter, dann ändern Sie das Feld.

**„Ein Feld mit diesem Namen gibt es schon."**
Feldnamen sind innerhalb eines Grids eindeutig. Wählen Sie einen anderen Namen.

## Feld löschen

**Feld löschen** im Menü des Spaltenkopfs fragt nach, bevor etwas geschieht:

> *Das Feld und alle seine Werte werden aus dem Grid entfernt. Das lässt sich nicht rückgängig machen.*

Prüfen Sie vorher, ob Formulare, Ansichten, Filter oder Flows dieses Feld verwenden. Sollen die Werte erhalten bleiben, wählen Sie stattdessen **In dieser Ansicht ausblenden**.

## Weiter

* [Grids verknüpfen](/grids/verknuepfungen): Daten über mehrere Grids verteilen
* [Was ist eine Ansicht](/ansichten/was-ist-eine-ansicht): Daten unterschiedlich darstellen
* [Formular erstellen](/formulare/formular-erstellen): Daten von anderen erfassen lassen
* [Spaltentypen-Referenz](/referenz/spaltentypen): alle Typen im Detail
