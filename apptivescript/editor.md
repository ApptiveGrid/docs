---
url: https://docs.apptivegrid.de/apptivescript/editor.md
description: >-
  Werte einfügen, Namen statt IDs, Vorschläge und Beispielergebnis. So
  unterstützt ApptiveGrid beim Schreiben von Ausdrücken.
---

# Der Ausdruckseditor

Ausdrücke schreiben Sie nicht in ein leeres Textfeld, sondern in einen Editor, der mitdenkt: Er zeigt Feld- und Schrittnamen statt IDs, schlägt beim Tippen die passenden Funktionen vor und fügt Werte per Klick ein. So entsteht eine Formel oder Bedingung, ohne dass Sie eine ID abtippen.

## Wo er auftaucht

| Stelle | So kommen Sie hin |
|---|---|
| **Formel**-Feld | Im Dialog des Feldes unter **Ausdruck** |
| **Textfeld eines Flow-Schritts** | Auf einen eingefügten Wert klicken. Es öffnet sich **Ausdruck bearbeiten** |
| **Verbindung zwischen zwei Flow-Schritten** | Unter **Nur fortfahren, wenn …** über **Als Skript bearbeiten** |
| **Filter eines Flow-Schritts** | Unter **Art des Werts** die Auswahl **Variable oder Ausdruck** |
| **Sichtbarkeit** eines Blocks, Tabs oder Schritts einer Seite | Im Dialog **Sichtbarkeit** über **Als Ausdruck bearbeiten** |

## Namen statt IDs

Ein Verweis auf ein Feld oder auf das Ergebnis eines Schritts erscheint im Editor als farbiger Baustein mit dem Namen, also *Nettopreis* statt `fieldValue('64f2a1c0…')`. Gespeichert wird der Ausdruck mit der ID. Deshalb bleibt er gültig, wenn Sie ein Feld oder einen Schritt umbenennen.

Wer die Schreibweise sehen möchte, schaltet um:

| Schalter | Wo | Was Sie sehen |
|---|---|---|
| **Feld-IDs anzeigen** | Formel-Feld | `fieldValue('<ID>')` statt des Feldnamens |
| **ApptiveScript anzeigen** | **Ausdruck bearbeiten** im Flow | `step('<ID>').output.get('…')` statt des Schrittnamens |

::: tip Ausdrücke von woanders einfügen
Einen Ausdruck aus dieser Dokumentation oder aus einem anderen Grid fügen Sie einfach ein. Erkennt der Editor die Verweise, zeigt er sie sofort mit ihren Namen.
:::

## Werte und Funktionen einfügen

Neben dem Eingabefeld öffnet die Schaltfläche **Variable einfügen** die Auswahl. Oben steht das Suchfeld **Variablen durchsuchen**, darunter die Reiter:

| Reiter | Wo | Inhalt |
|---|---|---|
| **Schritte** | Flows | Die Schritte des Flows mit ihren Ausgaben. Ein Klick auf einen Wert fügt den passenden Ausdruck ein |
| **Felder** | Formel-Feld | Die anderen Felder des Grids mit ihrem Namen |
| **Formularwerte** | Sichtbarkeit einer Seite | Die Eingabeschlüssel der Seite |
| **Globale Werte** | überall | Werte ohne Bezug zu einem Eintrag oder Schritt, siehe unten |
| **Funktionen** | überall | Alle Funktionen, nach Typ gruppiert, mit Schreibweise und kurzer Beschreibung |

Ein Klick fügt den Eintrag an der Einfügemarke ein.

### Globale Werte

| Eintrag | Fügt ein |
|---|---|
| **Heutiges Datum** | `today()` |
| **Aktuelles Datum und Uhrzeit** | `now()` |
| **Angemeldete Person** | `loggedInUser()` |
| **Gruppen des angemeldeten Nutzers** | `loggedInUserGroups()` |
| **E-Mail des Space-Owners** · **Vorname des Space-Owners** · **Nachname des Space-Owners** | `owner.email` · `owner.firstName` · `owner.lastName` |
| **Wahr** · **Falsch** | einen festen Wahrheitswert |
| **Kein Wert (leert das Feld)** | `null`, nur in Flows |

**Angemeldete Person** und **Gruppen des angemeldeten Nutzers** stehen in Formeln und Flows zur Auswahl. In Flows folgt darunter die Gruppe **Zentrale Werte** mit den [zentralen Werten des Space](/apptivescript/werte-referenzieren#zentrale-werte-des-space).

### Schritte eines Flows

Der Reiter **Schritte** zeigt zu jedem Schritt, was er ausgibt. Die Werte stammen aus dem letzten Lauf des Flows. Ist ein Schritt noch nicht gelaufen, trägt er die Kennzeichnung **Beispiel**, und die Auswahl erklärt: *Noch kein Lauf: Die Werte zeigen, was dieser Schritt ausgeben wird.* Sie können einen Flow also aufbauen, bevor er das erste Mal gelaufen ist.

Mit echten Werten arbeiten Sie nach einem Testlauf. → [Flows testen](/flows/testen)

### Funktionen in einer Formel

In einem Formel-Feld stehen im Reiter **Funktionen** die Funktionen zuerst, die zum Ergebnis der bisherigen Formel passen, unter der Überschrift **Für das Ergebnis (…)**. Liefert die Formel eine Zahl, sehen Sie dort also zuerst die Zahl-Funktionen.

## Vorschläge beim Tippen

Der Editor schlägt beim Schreiben vor, was an der Einfügemarke passt:

* Nach einem **Punkt** erscheinen die Funktionen des Wertes, der davor steht. Nach einem Text sind das die Text-Funktionen, nach einem Vergleich die eines Wahrheitswerts.
* In einem **Formel-Feld** erscheinen die Felder des Grids, sobald Sie den Anfang ihres Namens tippen. Die Auswahl fügt das Feld als Baustein ein.

::: tip Die Vorschläge zeigen den Typ
Taucht eine Funktion in den Vorschlägen nicht auf, liefert der Ausdruck an dieser Stelle meist einen anderen Typ als erwartet. Welche Funktion zu welchem Typ gehört, steht in der [Funktionsreferenz](/referenz/apptivescript-funktionen).
:::

![Der Ausdruckseditor schlägt Felder und Funktionen vor](/screenshots/de/apptivescript/editor/ausdruckseditor.webp)

## Beispielergebnis und Rückmeldung

Was der Editor über das Ergebnis zeigt, hängt von der Stelle ab:

| Stelle | Rückmeldung |
|---|---|
| **Ausdruck bearbeiten** im Flow | **Beispielergebnis** zum Aufklappen, mit *Typ: …* und dem Wert |
| **Formel**-Feld | Der **Ergebnistyp** bietet nur passende Typen an |
| **Verbindung** im Flow | *Trifft mit Testdaten zu* oder *Trifft mit Testdaten nicht zu* |
| **Sichtbarkeit** | Solange Sie mit Regeln arbeiten: *Mit den aktuellen Eingaben wird dieser Block gezeigt.* oder *… ausgeblendet.* |

### Beispielergebnis im Flow

Unter dem Eingabefeld von **Ausdruck bearbeiten** steht **Beispielergebnis**. Aufgeklappt zeigt es den Ausdruck, ausgerechnet mit den Daten des letzten Laufs: zuerst den Typ, etwa *Typ: String*, darunter den Wert. Ein leeres Ergebnis erscheint als *(leer)*.

Zwei Hinweise können an seiner Stelle stehen:

| Hinweis | Bedeutung |
|---|---|
| *Enthält „enthält“ oder „ist leer“: Das Ergebnis zeigt sich erst beim Lauf.* | Diese Prüfungen wertet der Flow beim Lauf aus. Prüfen Sie das Ergebnis in einem Testlauf |
| *Mit den Testdaten nicht berechenbar: …* | Mit den Daten des letzten Laufs ergibt der Ausdruck keinen Wert. Die Meldung dahinter nennt den Grund |

Das Beispielergebnis gibt es, sobald der Flow einmal gelaufen ist. → [Flows testen](/flows/testen)

### Ergebnistyp im Formel-Feld

Der Dialog eines Formel-Feldes zeigt kein Beispielergebnis. Die Rückmeldung gibt dort der **Ergebnistyp**: *Angeboten werden nur die Typen, die zum Ergebnis der Formel passen.* Bleibt nur ein Typ übrig, ist er bereits gewählt. Das Ergebnis selbst sehen Sie nach dem Speichern in den Einträgen des Grids. → [Berechnete Felder](/grids/berechnete-felder)

## Übernehmen und Fehler

In **Ausdruck bearbeiten** wird der Ausdruck übernommen, sobald Sie die Eingabetaste drücken oder außerhalb klicken. Formel, Bedingung und Sichtbarkeit speichern Sie mit dem jeweiligen Dialog.

Kann der Editor einen Ausdruck nicht lesen, erscheint die Meldung in Rot direkt unter dem Feld. Welche Meldungen es gibt und was sie bedeuten, steht unter [Schreibweise](/apptivescript/schreibweise#fehlermeldungen-des-editors).

## Werte im JavaScript-Schritt {#grid-felder-im-html-block-und-im-javascript-schritt}

Der Flow-Schritt **JavaScript** hat statt des Ausdruckseditors einen Code-Editor für das **Skript**. Auch dort gibt es **Variable einfügen**. Der Editor erklärt:

> *Ein Wert aus der Variablenauswahl wird an der Cursorposition als Variable angelegt.*

So arbeiten Sie im Skript mit den Werten früherer Schritte, ohne deren IDs zu kennen. → [Aktionen](/flows/aktionen)

## Weiter

* [Bedingungen bauen](/apptivescript/bedingungen): Vergleiche, UND/ODER, Verzweigungen
* [Werte referenzieren](/apptivescript/werte-referenzieren): womit ein Ausdruck anfängt
* [Funktionsreferenz](/referenz/apptivescript-funktionen): alle Funktionen je Typ
* [Berechnete Felder](/grids/berechnete-felder) · [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
