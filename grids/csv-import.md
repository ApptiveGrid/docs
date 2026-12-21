---
url: https://docs.apptivegrid.de/grids/csv-import.md
description: Daten aus einer CSV-Datei in ein Grid importieren.
---

# CSV-Import

Mit dem CSV-Import übernehmen Sie Daten aus einer Tabellenkalkulation oder einem anderen System in ein bestehendes Grid, etwa eine Kundenliste oder einen Artikelstamm. Ein Assistent führt durch die Schritte, prüft jede Zeile vor dem Schreiben und lässt Sie einzelne Werte direkt korrigieren.

Sie starten ihn im Menü der Ansicht (…) über **CSV importieren…**.

::: tip Neues Grid direkt aus einer Datei
Soll aus der Datei ein neues Grid entstehen, wählen Sie beim Anlegen eines Grids **Aus CSV-Datei**. → [Grid anlegen](/grids/grid-anlegen)
:::

## Dateiformat

Der Import kommt mit den üblichen Varianten einer CSV-Datei zurecht:

| Eigenschaft | Verhalten |
|---|---|
| **Kodierung** | Wird erkannt. Dateien aus Excel lassen sich ebenso einlesen wie UTF-8-Dateien, Umlaute bleiben erhalten. |
| **Trennzeichen** | Wird erkannt: **Komma (,)**, **Semikolon (;)** oder **Tabulator**. Sie können es im ersten Schritt umstellen. |
| **Kopfzeile** | Die Option **Erste Zeile enthält Spaltennamen** legt fest, ob die erste Zeile Namen oder bereits Daten enthält. |

Zu den Werten nennt der Assistent die Regeln:

> *Zahlen können Komma oder Punkt als Dezimaltrennzeichen haben. Datumswerte werden als TT.MM.JJJJ oder JJJJ-MM-TT gelesen. Mehrere Auswahlwerte trennst du mit einem Semikolon. Leere Zellen bleiben leer; der Server kann sie bei Pflichtfeldern trotzdem ablehnen.*

::: tip Mit der Vorlage beginnen
**Leere CSV mit den Spalten herunterladen** liefert eine Datei mit den passenden Spaltennamen. Tragen Sie Ihre Daten dort ein, dann ordnet der Import die Spalten von selbst zu.
:::

## Vorbereitung

::: warning Vor dem Import prüfen

1. **Zielfelder anlegen.** Der Import schreibt in die Felder, die die Ansicht zeigt. Legen Sie fehlende Felder mit dem [passenden Typ](/referenz/spaltentypen) vorher an und blenden Sie sie ein.
2. **Flows prüfen.** Hängt ein Flow mit dem Auslöser *Neuer Eintrag* an diesem Grid, startet er **für jede importierte Zeile**. Verschickt er E-Mails, geht für jede Zeile eine hinaus. Schalten Sie den Flow vorher ab oder importieren Sie in ein Zwischengrid.
3. **Eintragsgrenze beachten.** Die Anzahl der Einträge je Grid ist tarifabhängig.
4. **Sicherung ziehen.** Machen Sie bei einem Import in ein gefülltes Grid vorher einen [CSV-Export](/grids/csv-export).
   :::

## Ablauf

Der Assistent zeigt oben, wo Sie stehen, etwa *Schritt 2 von 5: Spalten zuordnen*. Mit **Zurück** und **Weiter** wechseln Sie zwischen den Schritten.

### 1 · Datei wählen

Ziehen Sie die Datei in das Feld oder klicken Sie darauf (*CSV-Datei hierher ziehen oder klicken, um eine auszuwählen*). ApptiveGrid zeigt, wie viele Zeilen gefunden wurden. Prüfen Sie hier **Erste Zeile enthält Spaltennamen** und das **Trennzeichen**.

Die Datei bleibt zunächst auf Ihrem Gerät: *Es wird erst etwas hochgeladen, wenn du den Import startest.*

### 2 · Spalten zuordnen

Wählen Sie für jedes Feld die passende Spalte der Datei. Die Tabelle hat zwei Spalten:

| Überschrift | Bedeutung |
|---|---|
| **Feld** | Das Zielfeld in ApptiveGrid |
| **Spalte in der Datei** | Die Quellspalte, mit einem Beispielwert |

Stimmen die Spaltennamen der Datei mit den Feldnamen überein, ist die Zuordnung bereits vorbelegt. Felder, die Sie nicht füllen wollen, setzen Sie auf **Nicht importieren**. Sie bleiben leer.

Unter *Diese Felder werden nicht importiert* führt der Assistent Felder auf, die sich nicht aus einer Datei füllen lassen: berechnete Felder und Typen wie *Eintrag verknüpfen*, *Dateien*, *Benutzer*, *Unterschrift*, *Interne Verknüpfung*, *Button*, *Adresse* und *Geolokalisierung*.

![Schritt 2 des CSV-Imports: jedem Feld eine Spalte der Datei zuordnen](/screenshots/de/grids/csv-import/import-zuordnung.webp)

### 3 · Zeilen prüfen

Die Vorschau zeigt, wie die Daten ankommen. Zeilen mit ungültigen Werten sind rot markiert, mit dem Grund an der Zelle, etwa *Kein Datum (nutze JJJJ-MM-TT oder TT.MM.JJJJ)*.

Sie haben zwei Möglichkeiten:

* **Korrigieren.** *Klicke eine Zelle an, um ihren Wert zu korrigieren. Korrekturen gelten nur für diesen Import, die Datei selbst bleibt unverändert.*
* **Überspringen.** Die Option **Die {Anzahl} Zeilen mit ungültigen Werten überspringen** importiert alle übrigen Zeilen.

Solange ungültige Zeilen weder korrigiert noch übersprungen sind, startet der Import nicht. So gelangt nichts Unvollständiges unbemerkt ins Grid.

::: tip Hier wirklich hinsehen
Prüfen Sie in der Vorschau besonders:

* **Umlaute**: Werden sie richtig dargestellt?
* **Datumsangaben**: Stehen sie im richtigen Feld und im erwarteten Format?
* **Zahlen**: Ist das Dezimaltrennzeichen richtig gelesen?
* **Auswahlfelder**: Passen die Werte zu den vorhandenen Optionen?
  :::

Mit **{Anzahl} Zeilen importieren** starten Sie.

### 4 · Importieren

Der Fortschritt wird angezeigt: *{Anzahl} von {Gesamt} Zeilen importiert*. Mit **Import stoppen** halten Sie den Vorgang an. Bereits importierte Zeilen bleiben im Grid.

### 5 · Ergebnis

Zum Abschluss meldet der Assistent, wie viele Zeilen importiert wurden. Konnten einzelne Zeilen nicht übernommen werden, listet er sie mit Zeilennummer und Grund auf.

::: tip Den Rest gezielt nachholen
Über **Die {Anzahl} nicht importierten Zeilen herunterladen** erhalten Sie genau die Zeilen als CSV-Datei, die nicht im Grid sind. Korrigieren Sie sie und importieren Sie diese Datei. So entstehen keine doppelten Einträge.
:::

## Typische Probleme

| Symptom | Ursache und Lösung |
|---|---|
| *Die Datei ist größer als 10 MB.* | Teilen Sie die Datei in mehrere kleinere Dateien und importieren Sie sie nacheinander. |
| *Die Datei enthält keine Zeilen.* oder *Die Datei konnte nicht gelesen werden.* | Prüfen Sie, ob es sich um eine CSV-Datei handelt. Speichern Sie Tabellen aus einer Tabellenkalkulation als CSV. |
| Alle Werte landen in einer Spalte | Das **Trennzeichen** im ersten Schritt passt nicht. Stellen Sie es um. |
| Die erste Datenzeile fehlt oder Spalten heißen *Spalte 1*, *Spalte 2* | Die Option **Erste Zeile enthält Spaltennamen** passt nicht zur Datei. |
| *"{Wert}" ist keine der Auswahlmöglichkeiten* | Der Wert entspricht keiner Option. Legen Sie die Option vorher an, korrigieren Sie die Zelle oder aktivieren Sie am Feld *Auch andere Werte zulassen*. |
| *Keine Zahl*, *Keine ganze Zahl* | Die Zelle enthält Text, wo das Feld eine Zahl erwartet. Korrigieren Sie die Zelle oder ordnen Sie die Spalte einem Textfeld zu. |
| *Keine Telefonnummer*, *Keine E-Mail-Adresse* | Der Wert hat nicht das erwartete Format. Telefonnummern beginnen am besten mit der Ländervorwahl, z. B. +49. |
| Ein Feld fehlt in der Zuordnung | Das Feld ist in der Ansicht ausgeblendet oder lässt sich nicht aus einer Datei füllen. |
| Plötzlich viele Flow-Läufe | Ein Flow mit *Neuer Eintrag* hängt am Grid. |

## Ein Testlauf lohnt sich

::: tip Erst zehn Zeilen
Bei größeren Datenmengen: Kopieren Sie die ersten zehn Zeilen in eine eigene Datei und importieren Sie zuerst diese. Stimmt das Ergebnis, importieren Sie den Rest.

Einträge aus einem Testlauf entfernen Sie über die [Mehrfachauswahl](/grids/eintraege-loeschen). Die zuletzt importierten Einträge finden Sie über eine Sortierung nach *Erstellt am*.
:::

## Was der Import abdeckt

Der Import legt **neue Einträge** an und füllt unter anderem Text-, Zahlen-, Datums-, Auswahl-, Häkchen-, E-Mail-, Telefon- und Weblink-Felder. Für alles Weitere gibt es eigene Wege:

* **Bestehende Einträge ändern.** Der Import legt immer neue Einträge an. Änderungen an vorhandenen Einträgen nehmen Sie in der Tabelle oder in der Detailansicht vor. → [Einträge anlegen und bearbeiten](/grids/eintraege)
* **Verknüpfungen herstellen.** Verweise auf andere Grids setzen Sie nach dem Import im Feld *Eintrag verknüpfen*. → [Grids verknüpfen](/grids/verknuepfungen)
* **Dateien übernehmen.** Anhänge laden Sie am Eintrag hoch.

## Weiter

* [CSV-Export](/grids/csv-export)
* [Spaltentypen-Referenz](/referenz/spaltentypen)
* [Häufige Fehlermeldungen](/fehlerbehebung/haeufige-fehlermeldungen)
