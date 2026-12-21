---
url: https://docs.apptivegrid.de/flows/trigger.md
description: Die sieben Auslöser eines Flows in ApptiveGrid und wann welcher passt.
---

# Auslöser

Der **Auslöser** ist das Ereignis, das einen Flow startet: eine neue Anmeldung, ein geänderter Status, eine Anfrage aus einem anderen System oder ein fester Termin. Jeder Flow hat genau einen.

In einem neuen Flow wählen Sie ihn über **Schritt hinzufügen** in der Gruppe **Auslöser**. Danach richten Sie ihn in den Einstellungen des Schritts ein. Dort lässt er sich über das Feld **Ereignis** auch später wechseln.

::: warning Der Auslöser ist die wichtigste Entscheidung
Er bestimmt nicht nur *wann* der Flow läuft, sondern auch *welche Daten* allen folgenden Schritten zur Verfügung stehen. Prüfen Sie nach einem Wechsel die folgenden Schritte, denn sie greifen auf seine Daten zu.
:::

## Die sieben Auslöser

| Auslöser | Beschreibung in der Oberfläche |
|---|---|
| **Neuer Eintrag** | *Ein neuer Eintrag wurde hinzugefügt* |
| **Eintrag geändert** | *Ein bestehender Eintrag wurde geändert* |
| **Eintrag per Formular** | *Neuer Eintrag per Formular hinzugefügt* |
| **Eintrag per Formular geändert** | *Bestehender Eintrag per Formular geändert* |
| **Webhook** | *Ausgelöst durch eine externe Anfrage* |
| **Flow-Formular** | *Startet den Flow mit einer Seite* |
| **Zeitplan** | *Startet den Flow zu festen Zeiten.* |

***

![Die Auswahl des Auslösers beim ersten Schritt eines Flows](/screenshots/de/flows/trigger/ausloeser-waehlen.webp)

## Neuer Eintrag

Startet, sobald in dem gewählten Grid ein Eintrag entsteht.

**Einrichten:** **Grid** auswählen. Haben Sie mehrere Spaces, wählen Sie zuerst den **Space**: Der Auslöser kann auch auf ein Grid eines anderen Space hören.

**Geeignet für:** alles, was bei jedem neuen Datensatz eines Grids passieren soll, etwa eine Nachricht an das Team bei jeder neuen Bestellung.

::: tip Vor einem größeren Import
Prüfen Sie vor einem größeren [CSV-Import](/grids/csv-import), welche Flows an dem Grid hängen, und schalten Sie sie bei Bedarf vorübergehend [aus](/flows/was-ist-ein-flow#ein-und-ausschalten). So gehen nur die Benachrichtigungen raus, die Sie wirklich wollen.
:::

***

## Eintrag geändert {#eintrag-wurde-geandert}

Startet, wenn ein bestehender Eintrag des gewählten Grids geändert wird.

**Einrichten:** **Grid** auswählen und unter **Bedingung** festlegen, welche Änderung zählt:

| Feld | Bedeutung |
|---|---|
| **Wenn dieses Feld geändert wurde** | das Feld, auf das der Flow achtet. Mit *Ein beliebiges Feld* startet er bei jeder Änderung. |
| **Von** | der Wert vor der Änderung, oder *Beliebiger Wert* |
| **Auf** | der Wert nach der Änderung, oder *Beliebiger Wert* |

Mit **Bedingung speichern** gilt die Einstellung.

So startet ein Flow zum Beispiel genau dann, wenn `Status` von `Offen` auf `Erledigt` wechselt.

::: tip Legen Sie ein Feld fest
Mit *Ein beliebiges Feld* startet der Flow bei jeder Änderung an jedem Feld, auch bei einer korrigierten Schreibweise im Namensfeld. Achtet er nur auf das Feld, um das es wirklich geht, etwa `Status`, bleiben die Läufe übersichtlich.
:::

### Welche Felder sich als Bedingung eignen

| Feldtyp | Als Bedingung |
|---|---|
| Text, Zahl, Datum, Einzelauswahl, Währung, Häkchen und weitere | mit Wertvergleich über *Von* und *Auf* |
| Dateien, Adresse, Geolokalisierung, Unterschrift, Interne Verknüpfung, Button | mit *Beliebiger Wert* oder *Kein Wert* |
| Wert übernehmen, Summe berechnen, Formel, Erstellt von, Erstellt am | stehen in der Feldauswahl nicht zur Verfügung |

::: tip Auf ein berechnetes Ergebnis reagieren
Felder vom Typ *Wert übernehmen*, *Summe berechnen* und *Formel* ergeben sich aus anderen Feldern. Wählen Sie als Bedingung das Feld, aus dem sich das Ergebnis ergibt.
:::

***

## Eintrag per Formular

Startet, wenn ein bestimmtes **Formular** einen neuen Eintrag anlegt.

**Einrichten:** **Grid** und **Formular** auswählen.

**Unterschied zu „Neuer Eintrag":** Dieser Auslöser gehört zu einem Formular, nicht zum ganzen Grid. Er reagiert nur auf Einträge, die über das gewählte Formular entstehen.

::: tip Der übliche Auslöser für Anmeldungen
Für Bestätigungsmails, Benachrichtigungen und Genehmigungsprozesse ist das fast immer der richtige Auslöser. Er ist genauer als *Neuer Eintrag*, weil er sich auf ein Formular beschränkt.
:::

***

## Eintrag per Formular geändert

Wie oben, aber für Formulare, die einen **bestehenden** Eintrag bearbeiten. Auch hier können Sie unter **Bedingung** festlegen, dass nur die Änderung eines bestimmten Felds zählt.

**Geeignet für:** Rückmeldungen auf einen [vorausgefüllten Formularlink](/formulare/vorausgefuellte-links), etwa eine Zu- oder Absage.

***

## Webhook

Startet, wenn ein anderes System eine Anfrage schickt. Damit binden Sie ApptiveGrid an beliebige andere Werkzeuge an: den Shop, das Buchungssystem, ein eigenes Skript.

Sobald Sie den Auslöser wählen, entsteht sein Link. In den Einstellungen des Schritts finden Sie:

| Element | Zweck |
|---|---|
| **Name des Links** | ein Name, unter dem Sie den Link wiederfinden |
| **Anfrage-URL** | die Adresse: *Anfragen an diese URL starten den Flow.* |
| **URL kopieren** | kopiert die Adresse in die Zwischenablage |
| **Zugriff** | legt fest, wer den Link nutzen darf |

Das andere System schickt seine Daten im JSON-Format per POST-Anfrage an die Anfrage-URL. Die Daten stehen den folgenden Schritten zur Verfügung.

::: warning Die Anfrage-URL ist ein Zugang
Wer die URL kennt, kann den Flow starten. Geben Sie sie nur an das System weiter, das den Flow starten soll, und beschränken Sie den Link bei Bedarf über **Zugriff**. → [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

Alle Links eines Space sehen Sie unter [Externe Links im Überblick](/zusammenarbeit/externe-links).
:::

→ [Flow per Webhook starten](/flows/webhook-trigger)

***

## Flow-Formular {#seite-anzeigen}

Startet, wenn jemand die erste **Seite** des Flows ausfüllt und abschickt. Damit beginnt ein Flow mit einer Eingabemaske statt mit einem Datenereignis.

Mit der Wahl dieses Auslösers kommt der Schritt **Flow-Formularseite** in den Flow. In ihm legen Sie fest, welche Seite erscheint. Die Einstellungen des Auslösers erklären:

> *Teile diesen Link, um die erste Seite des Flows zu öffnen. Sobald jemand die Seite abschickt, startet der Flow.*

Dort finden Sie:

| Element | Zweck |
|---|---|
| **Name des Links** | der Name des Links. Er ist auch die Beschriftung des Buttons, den ein Aktionsbutton auf einer Seite oder ein Feld vom Typ „Button“ oder „Interne Verknüpfung“ für diesen Link anzeigt. |
| **Link zur Seite** | die Adresse der ersten Seite, mit **Link kopieren** und **Seite öffnen** |
| **QR-Code** | der Link als QR-Code |
| **Zugriff** | legt fest, wer die Seite öffnen darf → [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken) |

Die Anwendung nennt drei Wege, den Link weiterzugeben: *als QR-Code zum Scannen*, *auf deiner Website oder im Intranet*, *in einer E-Mail oder Chat-Nachricht*.

**Geeignet für:** geführte Abläufe, bei denen zu Beginn eine Eingabemaske steht, etwa Störungsmeldungen, Bestellungen oder mehrstufige Anträge.

::: tip Auslöser und Aktion
Der **Auslöser** *Flow-Formular* startet einen Flow mit einer Seite. Die **Aktion** *Flow-Formularseite* zeigt mitten im Flow eine Seite an, die jemand ausfüllt oder liest. → [Aktionen](/flows/aktionen)
:::

***

## Zeitplan

Startet den Flow **zu festen Zeiten** — ohne dass jemand etwas eintragen oder ein anderes System ihn anstoßen muss. Damit erledigen Sie wiederkehrende Aufgaben: die tägliche Übersicht per E-Mail, die wöchentliche Erinnerung an offene Vorgänge, den Monatsabschluss.

Wählen Sie im Auslöser **Zeitplan festlegen**. Der Dialog fragt *Wann soll der Flow laufen?* und bietet Vorlagen:

| Vorlage | Läuft |
|---|---|
| **Täglich** | jeden Tag zur gewählten Uhrzeit |
| **Werktags** | an Werktagen zur gewählten Uhrzeit |
| **Wöchentlich** | an den gewählten Wochentagen |
| **Monatlich** | an einem Tag im Monat, auch am letzten |
| **Stündlich** | in festem Abstand über den Tag |
| **Eigener Rhythmus** | in einem Abstand, den Sie selbst festlegen |

Unter **Die nächsten Läufe** sehen Sie vor dem Speichern, wann der Flow tatsächlich starten würde. Mit **Zeitplan übernehmen** gilt die Einstellung; der Auslöser zeigt danach *Nächster Lauf* mit dem kommenden Termin. Über **Zeitplan bearbeiten** ändern Sie ihn.

::: tip Stündlich und eigener Rhythmus sind tarifabhängig

> *Stündlich und eigener Rhythmus gibt es ab dem Pro-Tarif.*
> :::

::: warning Der Flow muss eingeschaltet sein
Ein Zeitplan startet nur einen eingeschalteten Flow. Sonst meldet der Auslöser:

> *Der Flow ist ausgeschaltet. Läufe werden übersprungen, bis du ihn einschaltest.*
> :::

Ein Flow mit Zeitplan startet ohne Eintrag und ohne übergebene Daten. Die Daten, mit denen er arbeiten soll, lädt er in seinen Schritten selbst. → [Aktionen](/flows/aktionen)

***

## Auslöser wechseln oder löschen

Einen anderen Auslöser wählen Sie in den Einstellungen des Schritts über **Ereignis**. Die Auslöser für Einträge und Formulare sowie der Zeitplan lassen sich dort außerdem mit **Auslöser löschen** entfernen. Die Anwendung fragt vorher nach:

> *Der Flow startet nicht mehr von selbst, bis du einen neuen Auslöser wählst.*

## Welcher Auslöser passt?

| Ziel | Auslöser |
|---|---|
| Reagieren auf Anmeldungen über ein bestimmtes Formular | **Eintrag per Formular** |
| Reagieren auf jeden neuen Datensatz eines Grids | **Neuer Eintrag** |
| Reagieren auf einen Statuswechsel | **Eintrag geändert** mit Bedingung |
| Anbindung an ein anderes System | **Webhook** |
| Ablauf mit Eingabemaske am Anfang | **Flow-Formular** |
| Regelmäßige Aufgabe zu festen Zeiten | **Zeitplan** |
| Rückmeldung auf einen verschickten Link | **Eintrag per Formular geändert** |

## Weiter

* [Aktionen](/flows/aktionen)
* [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
* [Flows testen](/flows/testen)
* [Flow per Button aus einem Eintrag starten](/grids/flow-button)
