---
url: https://docs.apptivegrid.de/referenz/spaltentypen.md
description: >-
  Alle Spaltentypen in ApptiveGrid mit Einstellungen, Eingabe und
  Filterbedingungen.
---

# Spaltentypen — Referenz

Der Spaltentyp macht aus einer Tabelle ein Werkzeug: Ein Datumsfeld bringt den Kalender mit, ein Auswahlfeld die festen Optionen für das Kanban-Board, eine Formel rechnet von selbst. Jedes Feld eines Grids hat genau einen Typ. Er bestimmt, welche Werte das Feld aufnimmt, wie sie erscheinen, welche Filterbedingungen es gibt und wie das Feld in Formularen abgefragt wird.

Sie wählen den Typ beim Anlegen eines Feldes unter **Typ**. → [Felder anlegen und ändern](/grids/felder)

## Übersicht

| Spaltentyp | Wofür | Summierbar |
|---|---|:---:|
| [Text](#text) | Namen, Betreffzeilen, Kurzangaben | – |
| [Formatierter Text](#formatierter-text) | Text mit Fettdruck, Listen und Überschriften | – |
| [Zahl](#zahl) | Ganze Zahlen | ✓ |
| [Kommazahl](#kommazahl) | Zahlen mit Nachkommastellen | ✓ |
| [Währung](#wahrung) | Geldbeträge | ✓ |
| [Häkchen](#hakchen) | Ja oder nein | – |
| [Einzelauswahl](#einzelauswahl) | Eine Option aus einer Liste | – |
| [Mehrfachauswahl](#mehrfachauswahl) | Mehrere Optionen aus einer Liste | – |
| [Datum](#datum) | Ein Tag | – |
| [Datum und Uhrzeit](#datum-und-uhrzeit) | Ein Zeitpunkt | – |
| [E-Mail](#e-mail) | E-Mail-Adresse | – |
| [Telefon](#telefon) | Telefonnummer | – |
| [Weblink](#weblink) | Webadresse | – |
| [Dateien](#dateien) | Datei- und Bildanhänge | – |
| [Unterschrift](#unterschrift) | Handschriftliche Unterschrift | – |
| [Geolokalisierung](#geolokalisierung) | Koordinaten | – |
| [Adresse](#adresse) | Postanschrift | – |
| [Eintrag verknüpfen](#eintrag-verknupfen) | Verweis auf einen Eintrag eines anderen Grids | – |
| [Mehrere Einträge verknüpfen](#mehrere-eintrage-verknupfen) | Verweise auf mehrere Einträge | – |
| [Benutzer](#benutzer) | Eine Person | – |
| [Gruppe](#gruppe) | Eine Gruppe der Organisation | – |
| [Gruppen](#gruppen) | Mehrere Gruppen der Organisation | – |
| [Interne Verknüpfung](#interne-verknupfung) | Verweis auf ein Grid, Formular, eine Seite oder einen Formular-Link | – |
| [Button](#button) | Formular oder Flow für den Eintrag starten | – |
| [Wert übernehmen](#wert-ubernehmen) | Wert aus einem verknüpften Eintrag | – |
| [Summe berechnen](#summe-berechnen) | Summe über verknüpfte Einträge | – |
| [Formel](#formel) | Berechneter Wert | – |
| [Erstellt von](#erstellt-von) | Wer den Eintrag angelegt hat | – |
| [Erstellt am](#erstellt-am) | Wann der Eintrag angelegt wurde | – |

**Summierbar** heißt: In einer [Gruppierung](/ansichten/filtern-sortieren-gruppieren#aggregate) stehen für das Feld die Auswertungen **Summe**, **Durchschnitt**, **Minimum** und **Maximum** bereit. Dieselben Typen addieren die [Summenkarte](/seiten/auswertungen#summenkarte) und das Feld [Summe berechnen](#summe-berechnen).

::: tip Nicht in Formularen
Diese Typen werden in Formularen nicht abgefragt: **Wert übernehmen**, **Summe berechnen**, **Formel**, **Erstellt von**, **Erstellt am**, **Gruppe** und **Gruppen**. Die ersten fünf setzt ApptiveGrid selbst, die beiden Gruppentypen pflegen Sie in der Tabelle oder im Eintrag.
:::

::: tip Startwert für neue Zeilen
Zu den Einstellungen jedes Feldes gehört unter **Erweiterte Einstellungen** ein **Startwert**, mit dem jede neue Zeile beginnt, etwa der Status „Offen“. Ausgenommen sind die Typen, deren Wert ApptiveGrid selbst setzt: **Wert übernehmen**, **Summe berechnen**, **Formel**, **Erstellt von** und **Erstellt am**. → [Startwert](/grids/felder#startwert)
:::

***

## Textartige Typen

### Text

Einzeiliger Text für Namen, Betreffzeilen und Kurzangaben.

* **Einstellungen:** keine
* **Im Formular:** **Textfeld**. Mit der Feldeinstellung **Mehrzeilig** wird daraus ein Feld für längere Texte.
* **Filter:** ist, ist nicht, enthält, enthält nicht, ist leer, ist nicht leer

### Formatierter Text

Text mit Formatierungen wie Fettdruck, Listen und Überschriften. Geeignet für Beschreibungen, Protokolle und Anleitungen, die gegliedert sein sollen.

* **Einstellungen:** keine
* **Filter:** wie Text

***

## Zahlen

### Zahl

Ganze Zahlen für Mengen, Anzahlen und Positionen.

* **Einstellungen:** keine
* **Filter:** ist, ist nicht, kleiner als, größer als, ist leer, ist nicht leer
* **Summierbar**
* **Hinweis bei ungültiger Eingabe:** *Gib eine Zahl ein, z. B. 1234,5.*

### Kommazahl

Zahlen mit Nachkommastellen, etwa Gewichte oder Stundenangaben.

* **Einstellungen:** keine
* **Filter:** wie Zahl
* **Summierbar**

### Währung

Geldbeträge mit Währung und fester Zahl von Nachkommastellen.

* **Einstellungen:**
  * **Währung**: Pflichtangabe, aus einer durchsuchbaren Liste (*Währung oder Code suchen*)
  * **Dezimalstellen**: Standard **2**
* **Darstellung:** passend zur Sprache der Anwendung, im Deutschen etwa `1.234,56 €`
* **Filter:** wie Zahl
* **Summierbar**

***

## Auswahl

### Häkchen

Ein Ja oder Nein, etwa „Bezahlt" oder „Unterlagen vollständig".

* **Einstellungen:** keine
* **Im Formular:** ein Häkchen zum Ankreuzen
* **Filter:** ist, ist nicht, ist leer, ist nicht leer
* **In Gruppierungen:** die Auswertungen **Angehakt** und **Nicht angehakt**

### Einzelauswahl

Genau eine Option aus einer festen Liste, etwa ein Status oder eine Kategorie.

* **Einstellungen:**
  * **Optionen**: mindestens eine Option. Mit den Pfeilen neben einer Option legen Sie die Reihenfolge fest.
  * **Auch andere Werte zulassen**: erlaubt zusätzlich einen frei eingegebenen Wert
* **Im Formular:** **Dropdown** oder **Auswahlliste**
* **Filter:** ist, ist nicht, ist leer, ist nicht leer

Dieser Typ ist die Grundlage für die Spalten eines [Kanban-Boards](/ansichten/kanban) und für das [Ringdiagramm](/seiten/auswertungen#ringdiagramm) auf Seiten.

### Mehrfachauswahl

Beliebig viele Optionen aus einer Liste, etwa Schlagwörter oder Qualifikationen.

* **Einstellungen:** wie Einzelauswahl
* **Im Formular:** **Mehrfach-Dropdown** oder **Häkchenliste**
* **Filter:** enthält eines von, enthält keines von, enthält alle von, ist leer, ist nicht leer

***

## Datum und Zeit

### Datum

Ein Tag ohne Uhrzeit, etwa ein Fälligkeitsdatum.

* **Einstellungen:** keine
* **Im Formular:** **Datumsauswahl**
* **Filter:** ist, ist nicht, vor, nach, ist leer, ist nicht leer
* **Relative Werte im Filter:** unter **Art des Werts** neben **Genaues Datum** auch **Heute**, **Morgen**, **Gestern**, **Tage her** und **Tage ab heute**

### Datum und Uhrzeit

Ein genauer Zeitpunkt, etwa der Beginn eines Termins.

* **Einstellungen:** keine
* **Im Formular:** **Datumsauswahl**
* **Filter:** wie Datum, verglichen mit einem festen Zeitpunkt. Relative Werte gibt es beim Typ *Datum*.

***

## Kontakt und Ort

### E-Mail

* **Einstellungen:** keine
* **Hinweis bei ungültiger Eingabe:** *Gib eine gültige E-Mail-Adresse ein, z. B. name@example.com.*
* **Filter:** wie Text

### Telefon

* **Einstellungen:** keine
* **Hinweise bei ungültiger Eingabe:** *Beginne die Telefonnummer mit der Ländervorwahl, z. B. +49.* und *Eine Telefonnummer besteht aus Ziffern und darf Leerzeichen und + ( ) - . / als Trenner enthalten.*
* **Filter:** wie Text

::: tip Ländervorwahl
Telefonnummern beginnen mit der Ländervorwahl. Im Formular lautet der Hinweis *Gib eine Telefonnummer mit Ländervorwahl ein, z. B. +49…*. Eine kurze Feldbeschreibung mit einem Beispiel hilft Ausfüllenden zusätzlich.
:::

### Weblink

Eine Webadresse, etwa die Website eines Kunden.

* **Einstellungen:** keine
* **Hinweis im Formular bei ungültiger Eingabe:** *Gib eine gültige Webadresse ein*
* **Filter:** wie Text

### Adresse

Eine Postanschrift aus **Straße**, **Adresszusatz**, **PLZ**, **Ort**, **Bundesland** und **Land**. Dazu kann die Adresse eine Position auf der Karte tragen, damit sie in einer [Karte](/ansichten/karte) erscheint.

* **Einstellungen:** keine
* **Filter:** ist leer, ist nicht leer

::: tip Tarifabhängig
Die Position einer Adresse auf der Karte ist tarifabhängig. Der Hinweis der Anwendung lautet: *Kartenpins für Adressen gibt es ab dem Pro-Tarif.*
:::

### Geolokalisierung

Ein Punkt auf der Karte, angegeben mit **Breitengrad** und **Längengrad**.

* **Einstellungen:** keine
* **Hinweis bei ungültiger Eingabe:** *Gib einen Breitengrad zwischen -90 und 90 und einen Längengrad zwischen -180 und 180 ein.*
* **Filter:** ist leer, ist nicht leer
* **Sortieren:** nach der Entfernung zu einem Ort, siehe [Sortieren](/ansichten/filtern-sortieren-gruppieren#sortieren)

***

## Dateien und Unterschrift

### Dateien

Beliebig viele Datei- und Bildanhänge, etwa Fotos, Rechnungen oder Verträge.

* **Einstellungen:** keine am Feld selbst
* **Im Formular:** **Datei-Upload** oder **Video aufnehmen**. Mit **Anhänge nur hinzufügen** lassen sich Dateien, die schon im Feld sind, im Formular nicht entfernen.
* **Filter:** ist leer, ist nicht leer

### Unterschrift

Eine mit Maus oder Finger gezeichnete Unterschrift, etwa für Lieferscheine oder Abnahmen.

* **Einstellungen:** keine
* **Eingabe:** eine Zeichenfläche. **Löschen** beginnt neu.
* **Filter:** ist leer, ist nicht leer

***

## Verknüpfungen

### Eintrag verknüpfen

Ein Verweis auf genau einen Eintrag eines anderen Grids, etwa vom Auftrag auf den Kunden.

* **Einstellungen:** **Verknüpfen mit**: die Ansicht, aus der Einträge verknüpft werden
* **Im Formular:** **Eintragsauswahl**
* **Filter:** ist, ist nicht (mit einem Eintrag des verknüpften Grids), ist leer, ist nicht leer

::: warning Verknüpfungen sind einstufig
Verweisen Sie auf ein Grid, das seinerseits schon anderswo verknüpft ist, meldet ApptiveGrid: *Links auf Grids, die bereits an einer anderen Stelle verlinkt sind, sind noch nicht möglich.* Wie Sie trotzdem zum Ziel kommen, steht unter [Grids verknüpfen](/grids/verknuepfungen#die-grenze-keine-verschachtelten-verknupfungen).
:::

### Mehrere Einträge verknüpfen

Verweise auf beliebig viele Einträge eines anderen Grids, etwa von einer Rechnung auf ihre Positionen.

* **Einstellungen:** wie *Eintrag verknüpfen*
* **Filter:** enthält eines von, enthält keines von, enthält alle von (jeweils mit Einträgen des verknüpften Grids), ist leer, ist nicht leer
* **Grundlage für:** [Summe berechnen](#summe-berechnen) und die [Zeitleiste](/ansichten/timeline)

### Interne Verknüpfung

Ein Verweis auf etwas innerhalb von ApptiveGrid: ein Grid, ein Formular, eine Seite oder einen Formular-Link.

* **Einstellungen:** **Erlaubte Ziele**: **Grid**, **Formular**, **Seite**, **Formular-Link**. Neue Felder erlauben alle vier.
* **Filter:** ist leer, ist nicht leer

::: tip Formular-Link als Button
Zeigt das Feld auf einen Link, etwa den Link eines Formulars oder den Start-Link eines Flows, erscheint der Wert als **Button**. Ein Klick öffnet das Ziel in einem Fenster und gibt ihm mit, von welchem Eintrag der Klick ausging. So stoßen Sie aus einer Zeile heraus eine Freigabe oder eine Folgeaktion für genau diesen Eintrag an.

Für neue Buttons nutzen Sie den Typ [Button](#button).

→ [Flow per Button aus einem Eintrag starten](/grids/flow-button)
:::

### Button

Ein Button in jeder Zeile, der ein Formular oder einen Flow für genau diesen Eintrag startet, etwa „Freigeben“ an einer Urlaubsanfrage oder „Versand melden“ an einer Bestellung.

* **Einstellungen:** keine. Der Felddialog erklärt: *Jede Zelle hält einen Formular-Link oder einen Flow-Trigger dieses Spaces. Ein Klick auf den Button führt ihn mit dieser Zeile aus.*
* **Eingabe:** In einer leeren Zelle wählen Sie über **Aktion wählen…** einen Link aus, gegliedert nach **Formulare** und **Flows**.
* **Darstellung:** ein Button mit dem Namen des Links. Ein Klick öffnet das Formular oder den Flow in einem Fenster und gibt mit, von welchem Eintrag der Klick ausging.
* **Filter:** ist leer, ist nicht leer

→ [Flow per Button aus einem Eintrag starten](/grids/flow-button)

***

## Personenbezogene Typen

### Benutzer

Eine Person, etwa die zuständige Kollegin.

* **Einstellungen:** keine
* **Filter:** ist, ist nicht, ist leer, ist nicht leer. Als Wert steht neben einer festen Person **Angemeldeter Nutzer** bereit.

### Gruppe

Eine Gruppe Ihrer Organisation, etwa das Team, das für den Eintrag zuständig ist.

* **Einstellungen:** keine
* **Filter:** *ist*, *ist nicht*, *ist leer*, *ist nicht leer*
* **In Formularen:** nicht verfügbar

### Gruppen

Mehrere Gruppen Ihrer Organisation in einem Feld.

* **Einstellungen:** keine
* **Filter:** *enthält eines von*, *enthält keines von*, *enthält alle von*, *ist leer*, *ist nicht leer*, wahlweise mit **Feste Gruppen** oder mit den **Gruppen des angemeldeten Nutzers**
* **In Formularen:** nicht verfügbar

Beide Typen gehören zur Organisation und damit zu den Tarifen **Teams** und **Enterprise**. → [Gruppen](/zusammenarbeit/gruppen)

### Erstellt von

Wer den Eintrag angelegt hat. ApptiveGrid setzt den Wert selbst, er lässt sich nicht ändern.

Neben Personen erscheinen hier auch **Formular-Link** (der Eintrag kam über ein Formular) und **API-Zugangsdaten** (der Eintrag kam über die Programmierschnittstelle).

* **Filter:** wie Benutzer, mit **Angemeldeter Nutzer** als Wert

### Erstellt am

Wann der Eintrag angelegt wurde. ApptiveGrid setzt den Wert selbst, er lässt sich nicht ändern.

* **Filter:** wie *Datum und Uhrzeit*

***

## Berechnete Felder

Die drei Typen berechnen ihren Wert selbst. Im Felddialog steht dazu *Werte dieses Typs berechnet ApptiveGrid.* Sie lassen sich nicht von Hand ausfüllen. → [Berechnete Felder](/grids/berechnete-felder)

### Wert übernehmen

Holt einen Wert aus einem verknüpften Eintrag in das aktuelle Grid, etwa das Datum einer Veranstaltung in jede Anmeldung.

* **Einstellungen:**
  * **Verknüpfungsfeld**: über welche Verknüpfung der Wert geholt wird
  * **Feld des verknüpften Grids**: welcher Wert geholt wird
* **Filter:** wie der Typ des übernommenen Werts. Ein übernommenes Datum filtern Sie also wie ein Datum. Kommt der Wert über *Mehrere Einträge verknüpfen*, gibt es *ist leer* und *ist nicht leer*.

### Summe berechnen

Addiert ein Zahlenfeld über alle verknüpften Einträge, etwa die Beträge aller Positionen einer Rechnung.

* **Einstellungen:**
  * **Verknüpfungsfeld (mehrere Einträge)**: ein Feld vom Typ *Mehrere Einträge verknüpfen*
  * **Feld des verknüpften Grids**: das Feld vom Typ *Zahl*, *Kommazahl* oder *Währung*, das addiert wird
* **Filter:** wie der Typ des addierten Felds

### Formel

Berechnet einen Wert aus einem Ausdruck, etwa den Bruttobetrag aus einem Nettopreis.

* **Einstellungen:**
  * **Ausdruck**: die Berechnung in ApptiveScript, siehe [Funktionsreferenz](/referenz/apptivescript-funktionen)
  * **Ergebnistyp**: welchen Typ das Ergebnis hat. *Angeboten werden nur die Typen, die zum Ergebnis der Formel passen.*
* **Filter:** wie der Ergebnistyp. Eine Formel mit Zahl als Ergebnis filtern Sie wie eine Zahl.

::: tip Flows an der Quelle ansetzen
*Wert übernehmen*, *Summe berechnen*, *Formel*, *Erstellt von* und *Erstellt am* stehen im Auslöser [Eintrag geändert](/flows/trigger#eintrag-wurde-geandert) nicht als Bedingung zur Wahl. Wählen Sie dort das Feld, aus dem sich der Wert ergibt.
:::

***

## Verwandte Seiten

* [Felder anlegen und ändern](/grids/felder)
* [Grids verknüpfen](/grids/verknuepfungen)
* [Berechnete Felder](/grids/berechnete-felder)
* [Filterbedingungen](/referenz/filterbedingungen)
