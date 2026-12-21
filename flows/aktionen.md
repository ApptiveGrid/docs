---
url: https://docs.apptivegrid.de/flows/aktionen.md
description: Alle Aktionen, die ein Flow in ApptiveGrid ausführen kann.
---

# Aktionen

**Aktionen** sind die Schritte, mit denen ein Flow etwas erledigt: einen Eintrag anlegen, eine E-Mail verschicken, eine Datei erzeugen, eine Person um eine Eingabe bitten. Ein Flow kann beliebig viele Aktionen enthalten, hintereinander oder verzweigt.

Im Editor öffnet **Schritt hinzufügen** die Schrittauswahl. Aktionen stehen dort in zwei Gruppen:

| Gruppe | Inhalt |
|---|---|
| **Aktionen** | Schritte, die mit Ihren Einträgen, E-Mails, Links und Seiten arbeiten |
| **Integrationen** | Fertige Schritte für andere Dienste und für Dateien |

Über **Schritte durchsuchen** finden Sie einen Schritt nach Name oder Beschreibung. Sie können einen Schritt auch aus der Auswahl auf die Zeichenfläche ziehen.

::: tip Mit „Pro" gekennzeichnete Schritte
Einige Integrationen tragen in der Schrittauswahl die Kennzeichnung **Pro** und sind tarifabhängig. In anderen Tarifen bleiben sie sichtbar. Die Anwendung zeigt dann den Hinweis *Upgrade deinen Tarif, um diesen Schritt zu nutzen.* Sie sind unten entsprechend markiert.
:::

***

![Die Schrittauswahl mit den Aktionen](/screenshots/de/flows/aktionen/aktionen-auswahl.webp)

## Mit eigenen Daten arbeiten

### Eintrag erstellen

> *Erstellt einen neuen Eintrag*

Legt einen Eintrag in einem Grid an. Die Feldwerte setzen Sie fest oder übernehmen sie aus vorherigen Schritten.

**Geeignet für:** Daten aus einem Formular in ein zweites Grid übernehmen, Protokolleinträge schreiben, Aufgaben erzeugen.

::: warning Auslöser und Ziel-Grid bewusst wählen
Schreibt eine Aktion in dasselbe Grid, auf das der Auslöser des Flows hört, ist das dort ein neues Ereignis. Schreiben Sie in ein anderes Grid oder grenzen Sie den Auslöser ein, damit der Flow nur dann startet, wenn Sie es möchten.
:::

### Eintrag aktualisieren

> *Aktualisiert einen Eintrag mit neuen Werten*

Ändert Felder eines bestehenden Eintrags, üblicherweise des Eintrags aus dem Auslöser.

**Geeignet für:** Status setzen, Bearbeitungszeitpunkt festhalten, Ergebnisse zurückschreiben.

Der Schritt schreibt nur die Felder, für die Sie einen Wert angeben:

| Im Schritt | Wirkung im Eintrag |
|---|---|
| Feld bleibt leer | Der bisherige Wert bleibt stehen |
| Feld enthält einen Wert | Der Wert wird geschrieben |
| Feld enthält **Kein Wert (leert das Feld)** | Das Feld wird geleert |

*Kein Wert (leert das Feld)* finden Sie in der Variablenauswahl unter **Globale Werte**. → [Daten zwischen Schritten](/flows/daten-zwischen-schritten)

### Einträge eines Grids laden

> *Lädt die Einträge eines Grids, auf Wunsch gefiltert*

Holt die Einträge eines Grids als Liste in den Flow. Unter **Filter** grenzen Sie ein, welche Einträge geladen werden, und sichern die Auswahl mit **Filter speichern**. Als Vergleichswert eignet sich auch ein Wert aus einem vorherigen Schritt.

Der Schritt liefert zwei Werte: **Gefundene Einträge** und **Anzahl gefundener Einträge**.

**Geeignet für:** Sammelauswertungen, Serienmails, regelmäßige Berichte.

::: tip Fast immer mit „Für jedes Element" kombiniert
Eine Liste allein führt die folgenden Schritte nur einmal aus. Erst der Helfer [Für jedes Element](/flows/router-und-parallel#fur-jedes-element) führt sie für jeden Eintrag einzeln aus.
:::

### Eintrag laden

> *Lädt einen Eintrag über seine ID oder seinen Link; nichts, wenn es ihn nicht mehr gibt*

Holt genau einen Eintrag mit seinen aktuellen Werten in den Flow. Damit arbeiten die folgenden Schritte mit dem Eintrag, auf den ein vorheriger Schritt verweist, auch wenn er in einem anderen Grid steht.

**Beispiel:** Eine Reklamation kommt per Webhook herein und nennt die ID des betroffenen Auftrags. Der Schritt lädt den Auftrag aus dem Grid der Aufträge, und die folgende E-Mail nennt Kunde und Liefertermin daraus.

| Einstellung | Bedeutung |
|---|---|
| Grid | Optional. Nötig, wenn Sie nur die ID eines Eintrags angeben. Mit gewähltem Grid zeigt die Variablenauswahl die Felder des geladenen Eintrags mit ihren Namen. |
| Eintrag | Pflichtangabe. Die ID oder der Link des Eintrags oder ein ganzer Eintrag aus einem vorherigen Schritt, eingefügt über **Variable einfügen**. |

Der Schritt liefert den geladenen Eintrag mit seinen Feldern. Gibt es den Eintrag nicht mehr, liefert er keinen Eintrag. Mit einer [Verzweigung](/flows/router-und-parallel) danach behandeln Sie diesen Fall eigens, etwa mit einer Nachricht an das Team.

**Geeignet für:** verknüpfte Daten nachladen, den aktuellen Stand eines Eintrags später im Ablauf prüfen, Daten aus Webhooks einem Eintrag zuordnen.

### Einträge löschen

Räumt Einträge automatisch auf. Sie übergeben dem Schritt einen Eintrag. Sollen mehrere Einträge gelöscht werden, setzen Sie den Schritt in den Helfer [Für jedes Element](/flows/router-und-parallel#fur-jedes-element), der ihn für jeden Eintrag einzeln ausführt.

**Beispiel:** Ein Flow mit dem Auslöser **Zeitplan** lädt jeden Montag mit [Einträge eines Grids laden](#eintrage-eines-grids-laden) alle Termine, deren Datum vorbei ist. *Für jedes Element* geht die Liste durch, und **Einträge löschen** entfernt jeweils den aktuellen Termin.

| Einstellung | Bedeutung |
|---|---|
| Grid | Optional. Nötig, wenn Sie nur eine ID angeben. Ist ein Grid gewählt, muss der Eintrag zu diesem Grid gehören. |
| Einträge | Pflichtangabe. Der Eintrag, der gelöscht wird, eingefügt über **Variable einfügen**: etwa der Eintrag aus dem Auslöser oder das aktuelle Element einer Schleife. |

Der Schritt liefert die ID des gelöschten Eintrags. Einen Eintrag, den es schon nicht mehr gibt, überspringt er.

**Geeignet für:** abgelaufene Einträge entfernen, erledigte Vorgänge aufräumen, Testdaten zurücksetzen.

::: danger Löschen ist endgültig
Gelöschte Einträge lassen sich nicht wiederherstellen, auch nicht über den [Versionsverlauf](/grids/versionsverlauf). Das gilt auch für Testläufe mit **Flow testen**. Prüfen Sie deshalb vorher den Filter des Ladeschritts: Lassen Sie den Flow zunächst ohne **Einträge löschen** laufen und sehen Sie sich in der [Durchlaufhistorie](/flows/durchlaufhistorie) an, welche Einträge der Ladeschritt findet. Testen Sie mit Testdatensätzen.
:::

***

## Nach außen kommunizieren

### E-Mail senden

> *Sendet eine E-Mail*

Empfänger, Betreff und Text setzen Sie frei zusammen, aus festen Texten und Werten aus vorherigen Schritten.

**Geeignet für:** Bestätigungen, Benachrichtigungen, Erinnerungen, Weiterleitungen.

### HTTP-Anfrage

> *Sendet eine beliebige HTTP-Anfrage*

Die allgemeine Aktion für alles, wofür es keine fertige Integration gibt. Adresse, Methode, Kopfzeilen und Inhalt geben Sie selbst an.

**Geeignet für:** eigene Systeme, Werkzeuge mit offener Schnittstelle, Automatisierungsdienste.

### Slack · MS Teams · Firebase Cloud Messaging

Fertige Schritte zum Versand einer Nachricht:

| Schritt | Beschreibung in der Oberfläche |
|---|---|
| **Slack** | *Sendet eine Nachricht an einen Slack-Webhook* |
| **Microsoft Teams** | *Sendet eine Nachricht an einen Teams-Webhook* |
| **Firebase Cloud Messaging** | *Sendet eine Push-Nachricht über Firebase* |

### HubSpot

> *Legt einen Kontakt in HubSpot an*

### Magenta Business SMS · Verify · Verify prüfen (**Pro**)

SMS versenden und Telefonnummern per SMS-Code bestätigen:

| Schritt | Beschreibung in der Oberfläche |
|---|---|
| **Magenta Business SMS** | *Sendet eine SMS* |
| **Magenta Business Verify** | *Sendet einen SMS-Code zur Bestätigung* |
| **Magenta Business Verify prüfen** | *Prüft den SMS-Code* |

**Geeignet für:** Bestätigung einer Telefonnummer, Terminerinnerungen per SMS.

### ApptiveTeams Push

> *Sendet eine Push-Nachricht an die ApptiveTeams-App*

::: warning Diese Dienste verlangen eigene Zugangsdaten
Für Slack, Microsoft Teams, Firebase, HubSpot, Magenta Business, DATEV und die Dokumentenanalyse brauchen Sie ein **eigenes Konto** beim jeweiligen Anbieter. Die Zugangsdaten tragen Sie im Schritt selbst ein: bei Slack und Microsoft Teams eine Webhook-Adresse, bei den übrigen Diensten Schlüssel oder Token des Anbieters.

Besorgen Sie diese, **bevor** Sie den Flow bauen. → [Integrationen im Überblick](/integrationen/ueberblick)
:::

***

## Dateien und Inhalte erzeugen

### QR-Code

> *Erstellt einen QR-Code*

Erzeugt einen QR-Code aus einem übergebenen Text.

### PDF zu Text (**Pro**)

> *Liest den Text aus einem PDF*

**Geeignet für:** eingehende Rechnungen oder Formulare maschinell auswerten.

### URL zu PDF (**Pro**)

> *Speichert eine Seite als PDF*

Erzeugt aus einer Webadresse ein PDF.

::: tip Belege und Bestätigungen erzeugen
In Kombination mit einer veröffentlichten [Seite](/seiten/was-sind-seiten) entstehen so Bestätigungen und Belege als PDF: Seite mit den Eintragsdaten aufrufen, in ein PDF umwandeln, per E-Mail versenden.
:::

### CSV-Datei einlesen

> *Liest eine CSV-Datei von einer URL*

Liest eine CSV-Datei von einer Adresse ein und stellt die Zeilen im Flow bereit. Trennzeichen, Kopfzeile und Kodierung stellen Sie im Schritt ein.

### Sprache zu Text (**Pro**)

> *Wandelt eine Audiodatei in Text*

Wandelt eine Audioaufnahme in Text um, etwa aus einer Sprachaufnahme in einem Formular.

### Dokumentenanalyse (**Pro**)

> *Liest ein Dokument mit KI*

Wertet ein Dokument aus, zum Beispiel eine Rechnung, einen Beleg oder eine Visitenkarte. Die Art des Dokuments wählen Sie im Schritt.

### Kalendereintrag

> *Erstellt einen Kalendereintrag*

Erzeugt einen Kalendereintrag aus Titel, Beschreibung, Ort, Beginn und Ende. Teilnehmende lassen sich angeben.

### DATEV Lohn und Gehalt (**Pro**)

> *Erstellt eine DATEV-Importdatei*

Erzeugt aus einem Eintrag eine Importdatei für DATEV Lohn und Gehalt.

::: warning Zugangsdaten erforderlich
Dieser Schritt verlangt die Zugangsdaten Ihres DATEV-Zugangs. Halten Sie diese bereit und behandeln Sie sie vertraulich.
:::

***

## Mit KI arbeiten

### OpenAI (**Pro**)

> *Fragt ein Chat-Modell*

Schickt eine Anfrage an ein Chat-Modell und liefert die Antwort an die folgenden Schritte. Sie geben die Anfrage an und auf Wunsch zusätzliche Anweisungen für das Modell.

**Geeignet für:** Texte zusammenfassen, Rückmeldungen einordnen, Antwortentwürfe erzeugen.

::: tip Kein eigener Zugang nötig
Für diesen Schritt tragen Sie keine Zugangsdaten ein. Er ist einsatzbereit, sobald Ihr Tarif ihn enthält.
:::

::: danger Prüfen Sie, welche Daten Sie übergeben
Der Inhalt einer Anfrage verlässt ApptiveGrid und wird an einen externen Dienst gesendet. Übergeben Sie keine personenbezogenen oder vertraulichen Daten ohne vorherige datenschutzrechtliche Prüfung.
:::

***

## Eigenen Code ausführen

### JavaScript

> *Führt ein Skript aus*

Führt eigenen Code aus, wenn keine der fertigen Aktionen passt. Das Feld **Skript** startet mit einer Vorlage:

```javascript
// Output of the previous step
const data = input

data.status = 'processed'

return data
```

* `input` enthält die Ausgabe des vorherigen Schritts, `return` gibt das Ergebnis weiter.
* Ein Wert aus der Variablenauswahl wird an der Cursorposition als Variable angelegt.
* Das Skript wird gespeichert, sobald Sie den Editor verlassen.
* **Vorherige Version wiederherstellen** holt den zuletzt gespeicherten Stand zurück.

**Geeignet für:** Werte umrechnen, Listen umformen, Daten in das Format eines anderen Systems bringen.

***

## Mit Menschen interagieren

### Flow-Formularseite

> *Zeigt eine Seite an, die jemand ausfüllt oder liest*

Zeigt einer Person eine [Seite](/seiten/was-sind-seiten). Der Lauf wartet an dieser Stelle und geht weiter, sobald die Seite abgeschickt wurde.

**Geeignet für:** Genehmigungen, Rückfragen, mehrstufige Erfassung.

| Einstellung | Bedeutung |
|---|---|
| **Seite** | *Diese Seite sehen Nutzer, sobald der Flow diesen Schritt erreicht.* Mit **Neue Seite** legen Sie eine an, mit **Seite bearbeiten** gestalten Sie die gewählte Seite. |
| **Als Formular anzeigen** | *Nutzer füllen die Seite aus und setzen den Flow mit dem Button fort.* |
| **Button-Beschriftung** | Text des Buttons, mit dem die Seite abgeschickt wird |
| **Vorbelegung** | *Werte, mit denen die Eingabefelder der Seite starten. Sie dürfen Ausdrücke enthalten.* |

→ [Seiten in Flows](/flows/seiten-in-flows)

### Link zur Seite erstellen

> *Erstellt einen Link zu einer Seite im Flow*

Erzeugt einen Link auf die Seite, an der der Lauf später wartet. Diesen Link verschicken Sie zum Beispiel per E-Mail, damit jemand die Seite öffnet, wann es passt.

Unter **Verknüpfter Schritt** wählen Sie bei *Öffnet die Seite von* die Flow-Formularseite, die der Link öffnen soll. Zur Auswahl stehen die Flow-Formularseiten, die der Lauf **nach** diesem Schritt erreicht.

::: tip Der Weg zu Prozessen über mehrere Tage
*Link zur Seite erstellen* in Kombination mit *E-Mail senden* funktioniert auch, wenn die Person erst morgen Zeit hat: Sie bekommt den Link zugeschickt und öffnet ihn, wann es passt.
:::

### Vorausgefüllter Formularlink

> *Erstellt einen Formularlink, vorausgefüllt mit einem Eintrag*

Erzeugt einen Link auf ein Formular, das einen Eintrag bereits vorausgefüllt zur Bearbeitung öffnet.

**Geeignet für:** Korrekturaufforderungen, Zu- und Absagen, Datenpflege durch Externe.

***

## Nichts Passendes gefunden?

Mit **HTTP-Anfrage** binden Sie die meisten Dienste an, die eine offene Schnittstelle haben. Für Umformungen dazwischen eignet sich der Schritt **JavaScript**.

## Weiter

* [Flow-Schritte](/referenz/flow-schritte): Kurzreferenz aller Schritte
* [Verzweigung, Für jedes Element und Warten](/flows/router-und-parallel)
* [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
* [Flows testen](/flows/testen)
* [Integrationen im Überblick](/integrationen/ueberblick)
