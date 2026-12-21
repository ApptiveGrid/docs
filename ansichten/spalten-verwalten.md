---
url: https://docs.apptivegrid.de/ansichten/spalten-verwalten.md
description: >-
  Felder in einer Ansicht ein- und ausblenden, anordnen und sperren, Zeilenhöhe
  und Spaltenbreite einstellen.
---

# Spalten verwalten

Zeigen Sie in jeder Ansicht genau die Felder, die für die Aufgabe zählen, in der Reihenfolge, die das Lesen leicht macht. Welche Felder erscheinen, legen Sie **je Ansicht** fest. Andere Ansichten desselben Grids bleiben unberührt.

::: warning Ausblenden ist nicht Löschen
Ein ausgeblendetes Feld ist nur in dieser Ansicht unsichtbar. Die Daten bleiben vollständig erhalten und sind in jeder anderen Ansicht da.

**Feld löschen** entfernt dagegen die Werte aus **allen** Einträgen: *Das Feld und alle seine Werte werden aus dem Grid entfernt. Das lässt sich nicht rückgängig machen.*
:::

## Spalten ausblenden

1. Klicken Sie in der Werkzeugleiste auf **Felder**.
2. Entfernen Sie unter **Felder in dieser Ansicht** das Häkchen bei den Feldern, die Sie ausblenden möchten. **Alle anzeigen** und **Alle ausblenden** erledigen das in einem Schritt.
3. Bestätigen Sie mit **Speichern**. Bis dahin gilt der Hinweis *Gilt erst nach dem Speichern.*, und **Verwerfen** nimmt die Auswahl zurück.

Die Liste zeigt oben, wie viele Felder sichtbar sind, etwa *4 von 12 sichtbar*. Mindestens ein Feld bleibt sichtbar.

Ein einzelnes Feld blenden Sie in der Tabelle auch über das Menü im Spaltenkopf aus: **In dieser Ansicht ausblenden**.

Die Auswahl wirkt über die Tabelle hinaus: Ausgeblendete Felder fehlen auch im Eintragsdialog, im geteilten Link und im CSV-Export dieser Ansicht.

::: tip Ansichten für unterschiedliche Aufgaben
Statt in einer breiten Tabelle zu scrollen, lohnen sich mehrere Ansichten mit je passender Auswahl: „Bearbeitung“ mit allen Feldern, „Übersicht“ mit vier Spalten, „Für den Export“ mit genau den Feldern, die in die CSV-Datei sollen.
:::

![Das Menü Felder mit den sichtbaren Feldern, ihrer Reihenfolge und der Zeilenhöhe](/screenshots/de/ansichten/spalten-verwalten/felder-menue.webp)

## Spalten umsortieren

Zwei Wege führen zur gewünschten Reihenfolge:

* Unter **Felder** verschieben Sie ein Feld mit den Pfeilen neben seinem Namen nach oben oder unten und bestätigen mit **Speichern**.
* Im Menü des Spaltenkopfs verschieben **Nach links** und **Nach rechts** die Spalte um eine Stelle.

::: tip Wichtiges nach links
Die ersten zwei bis drei Spalten sehen Nutzer zuerst, auf schmalen Bildschirmen manchmal nur diese. Stellen Sie dorthin, was den Eintrag erkennbar macht.
:::

## Spaltenbreite und Zeilenhöhe

Die **Breite** einer Spalte ändern Sie, indem Sie den Rand des Spaltenkopfs ziehen. Die Breite merkt sich Ihr Browser. Sie gilt also für Sie und nicht für andere.

Die **Zeilenhöhe** stellen Sie unter **Felder** im Abschnitt **Anzeige** ein:

* **Kompakt**
* **Kurz**
* **Mittel**
* **Hoch**

Je höher die Zeile, desto mehr Text eines Felds ist ohne Öffnen des Eintrags lesbar. Die Zeilenhöhe gehört zur Ansicht und gilt für alle, die sie öffnen.

## Spalten sperren

Über das Menü im Spaltenkopf: **Spalte in dieser Ansicht sperren**. Danach trägt der Spaltenkopf ein Schloss mit dem Hinweis *Spalte ist in dieser Ansicht gesperrt*. Über **Spalte in dieser Ansicht entsperren** nehmen Sie es zurück.

Eine gesperrte Spalte ist sichtbar, lässt sich in dieser Ansicht aber nicht bearbeiten. Das gilt für die Zellen der Tabelle ebenso wie für den Eintragsdialog, den Sie aus dieser Ansicht öffnen.

::: tip Wofür sich das Sperren eignet
Für Ansichten, in denen bestimmte Felder sichtbar, aber vor versehentlichen Änderungen geschützt sein sollen, etwa Preise in einer Ansicht für die Auftragsbearbeitung.

Die Sperre gilt je Ansicht. In einer anderen Ansicht desselben Grids bleibt das Feld bearbeitbar. Wer was ändern darf, regeln Sie über [Rollen](/zusammenarbeit/rollen).
:::

## Felder über den Spaltenkopf bearbeiten

Das Menü im Spaltenkopf der Tabelle bündelt alles rund um ein Feld:

| Aktion | Wirkung |
|---|---|
| **Feld bearbeiten** | Name, Typ und Einstellungen des Felds ändern |
| **Feld links einfügen** / **Feld rechts einfügen** | ein neues Feld an dieser Stelle anlegen |
| **Nach links** / **Nach rechts** | die Spalte verschieben |
| **In dieser Ansicht ausblenden** | das Feld in dieser Ansicht ausblenden |
| **Spalte in dieser Ansicht sperren** | das Feld in dieser Ansicht vor Änderungen schützen |
| **Feld löschen** | das Feld mit allen Werten aus dem Grid entfernen |

Unter **Feld bearbeiten** finden Sie im Abschnitt **Erweiterte Einstellungen** außerdem:

* **Beschreibung:** ein erklärender Text zum Feld. *Wird als Tooltip am Spaltennamen angezeigt.*
* **Schlüssel:** ein lesbarer Bezeichner des Felds. *Für API und Formularlinks.*

::: warning Name und Typ gelten für das ganze Grid
Anders als Ausblenden und Anordnen wirken diese Änderungen **überall**: in allen Ansichten und Formularen des Grids.

Zum Typwechsel sagt die Anwendung: *Beim Typwechsel werden die Werte umgewandelt, wo das möglich ist. Gingen dabei Werte verloren, entscheidest du, was mit ihnen passiert.* → [Felder anlegen und ändern](/grids/felder)
:::

::: tip Beschreibungen sparen Rückfragen
Ein Satz zu „Was gehört hier hinein?“ hilft allen, die das Feld ausfüllen. In der Tabelle öffnet der Info-Knopf am Spaltennamen die Beschreibung.
:::

## Leere Ansicht anpassen

Über **…** → **Leerer Zustand…** legen Sie fest, was die Ansicht zeigt, solange sie keine Einträge hat: Icon, Titel und Untertitel.

::: tip Nützlich in geteilten Ansichten
Ein Text wie „Für diesen Zeitraum liegen keine Buchungen vor“ erklärt Besuchern, was sie erwartet.
:::

→ [Leerzustand anpassen](/ansichten/leerzustand)

## Was noch zur Ansicht gehört

| Einstellung | Gilt für |
|---|---|
| Sichtbare Felder, Reihenfolge, Sperren, Zeilenhöhe | nur diese Ansicht |
| Leerer Zustand | nur diese Ansicht |
| Spaltenbreite | Ihren Browser |
| Feldname, Typ, Beschreibung, Schlüssel | das ganze Grid |

## Weiter

* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
* [Ansicht teilen](/ansichten/ansicht-teilen)
* [Spaltentypen-Referenz](/referenz/spaltentypen)
