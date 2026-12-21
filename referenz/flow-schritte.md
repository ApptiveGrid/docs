---
url: https://docs.apptivegrid.de/referenz/flow-schritte.md
description: Alle Auslöser, Aktionen, Integrationen und Helfer eines Flows im Überblick.
---

# Flow-Schritte: Referenz

Alle Schritte, die die Schrittauswahl des Flow-Editors anbietet, mit Namen und Beschreibung aus der Oberfläche. Die Reihenfolge folgt den Gruppen der Schrittauswahl: **Auslöser**, **Aktionen**, **Helfer** und **Integrationen**.

**Pro** kennzeichnet tarifabhängige Schritte. In anderen Tarifen bleiben sie sichtbar, mit dem Hinweis *Upgrade deinen Tarif, um diesen Schritt zu nutzen.*

***

## Auslöser

Ein Flow hat genau einen. → [Auslöser](/flows/trigger)

| Auslöser | Beschreibung in der Oberfläche | Einstellung |
|---|---|---|
| **Neuer Eintrag** | *Ein neuer Eintrag wurde hinzugefügt* | Grid |
| **Eintrag geändert** | *Ein bestehender Eintrag wurde geändert* | Grid, auf Wunsch eine Bedingung |
| **Eintrag per Formular** | *Neuer Eintrag per Formular hinzugefügt* | Grid und Formular |
| **Eintrag per Formular geändert** | *Bestehender Eintrag per Formular geändert* | Grid und Formular |
| **Webhook** | *Ausgelöst durch eine externe Anfrage* | Der Auslöser zeigt die **Anfrage-URL** |
| **Flow-Formular** | *Startet den Flow mit einer Seite* | Seite im folgenden Schritt *Flow-Formularseite* |
| **Zeitplan** | *Startet den Flow zu festen Zeiten.* | Zeiten |

***

## Aktionen

### Mit eigenen Daten arbeiten

| Aktion | Beschreibung in der Oberfläche |
|---|---|
| **Eintrag erstellen** | *Erstellt einen neuen Eintrag* |
| **Eintrag aktualisieren** | *Aktualisiert einen Eintrag mit neuen Werten* |
| **Einträge eines Grids laden** | *Lädt die Einträge eines Grids, auf Wunsch gefiltert* |
| **Eintrag laden** | *Lädt einen Eintrag über seine ID oder seinen Link; nichts, wenn es ihn nicht mehr gibt* |
| **Einträge löschen** | *Löscht einen oder mehrere Einträge über ID oder Link; Einträge, die es nicht mehr gibt, werden übersprungen* |

### Kommunikation

| Aktion | Beschreibung in der Oberfläche |
|---|---|
| **E-Mail senden** | *Sendet eine E-Mail* |
| **HTTP-Anfrage** | *Sendet eine beliebige HTTP-Anfrage* |

### Interaktion mit Menschen

| Aktion | Beschreibung in der Oberfläche |
|---|---|
| **Flow-Formularseite** | *Zeigt eine Seite an, die jemand ausfüllt oder liest* |
| **Link zur Seite erstellen** | *Erstellt einen Link zu einer Seite im Flow* |
| **Vorausgefüllter Formularlink** | *Erstellt einen Formularlink, vorausgefüllt mit einem Eintrag* |

→ [Aktionen](/flows/aktionen) · [Seiten in Flows](/flows/seiten-in-flows)

***

## Helfer

| Helfer | Beschreibung in der Oberfläche | Einstellung |
|---|---|---|
| **Verzweigung** | *Folgt genau einem Weg, je nach Bedingung* | Bedingung am Wenn-Zweig |
| **Mehrfachverzweigung** | *Folgt jedem Weg, dessen Bedingung zutrifft* | Bedingung je Ausgang |
| **Für jedes Element** | *Führt die folgenden Schritte für jedes Element einer Liste aus* | Liste |
| **Durchläufe zusammenführen** | *Wartet auf alle Durchläufe und führt den Flow dann fort* | – |
| **Ende** | *Beendet den Flow* | – |

→ [Verzweigung, Für jedes Element und Warten](/flows/router-und-parallel)

### Operatoren in Bedingungen

| | |
|---|---|
| *Ist gleich* | *Ist nicht gleich* |
| *Enthält* | *Enthält nicht* |
| *Beginnt mit* | *Endet mit* |
| *Ist größer als* | *Ist kleiner als* |
| *Ist größer oder gleich* | *Ist kleiner oder gleich* |
| *Ist vor* | *Ist nach* |
| *Ist leer* | *Ist nicht leer* |
| *Ist wahr* | *Ist falsch* |
| *Hat Einträge* | *Hat keine Einträge* |

Mehrere Bedingungen verknüpfen Sie mit **Alle Bedingungen müssen zutreffen** oder **Mindestens eine Bedingung muss zutreffen**, auf Wunsch in Gruppen.

***

## Integrationen

### Nachrichten

| Integration | Beschreibung in der Oberfläche | Pro | Eigene Zugangsdaten |
|---|---|:---:|:---:|
| **Slack** | *Sendet eine Nachricht an einen Slack-Webhook* | – | ja |
| **Microsoft Teams** | *Sendet eine Nachricht an einen Teams-Webhook* | – | ja |
| **Firebase Cloud Messaging** | *Sendet eine Push-Nachricht über Firebase* | – | ja |
| **ApptiveTeams Push** | *Sendet eine Push-Nachricht an die ApptiveTeams-App* | – | – |
| **Magenta Business SMS** | *Sendet eine SMS* | **ja** | ja |
| **Magenta Business Verify** | *Sendet einen SMS-Code zur Bestätigung* | **ja** | ja |
| **Magenta Business Verify prüfen** | *Prüft den SMS-Code* | **ja** | ja |

### Dateien und Inhalte

| Integration | Beschreibung in der Oberfläche | Pro | Eigene Zugangsdaten |
|---|---|:---:|:---:|
| **QR-Code** | *Erstellt einen QR-Code* | – | – |
| **PDF zu Text** | *Liest den Text aus einem PDF* | **ja** | – |
| **URL zu PDF** | *Speichert eine Seite als PDF* | **ja** | – |
| **CSV-Datei einlesen** | *Liest eine CSV-Datei von einer URL* | – | – |
| **Sprache zu Text** | *Wandelt eine Audiodatei in Text* | **ja** | – |
| **Dokumentenanalyse** | *Liest ein Dokument mit KI* | **ja** | ja |
| **Kalendereintrag** | *Erstellt einen Kalendereintrag* | – | – |

### Andere Dienste

| Integration | Beschreibung in der Oberfläche | Pro | Eigene Zugangsdaten |
|---|---|:---:|:---:|
| **HubSpot** | *Legt einen Kontakt in HubSpot an* | – | ja |
| **DATEV Lohn und Gehalt** | *Erstellt eine DATEV-Importdatei* | **ja** | ja |
| **OpenAI** | *Fragt ein Chat-Modell* | **ja** | – |

### Ablauf und Code

| Integration | Beschreibung in der Oberfläche | Pro |
|---|---|:---:|
| **Warten** | *Pausiert den Flow für eine festgelegte Dauer* | – |
| **JavaScript** | *Führt ein Skript aus* | – |

„Eigene Zugangsdaten" heißt: Sie brauchen ein eigenes Konto beim jeweiligen Anbieter und tragen dessen Zugangsdaten im Schritt ein. → [Integrationen im Überblick](/integrationen/ueberblick)

***

## Schritte aus älteren Flows

In älteren Flows kann der Schritt **Einträge einer Ansicht laden** (*Lädt die Einträge einer Ansicht*) vorkommen. Er funktioniert weiter und lässt sich bearbeiten. Die Schrittauswahl bietet für neue Schritte **Einträge eines Grids laden** an.

***

## Gut zu wissen

| Wunsch | Weg dorthin |
|---|---|
| Auf gelöschte Einträge reagieren | Ein Statusfeld setzen, statt den Eintrag zu löschen, und auf *Eintrag geändert* reagieren |
| Zweige einer **Verzweigung** wieder zusammenführen | Jeden Zweig für sich zu Ende führen. *Durchläufe zusammenführen* schließt den Bereich von *Für jedes Element*. |

## Weiter

* [Was ist ein Flow](/flows/was-ist-ein-flow)
* [Auslöser](/flows/trigger)
* [Aktionen](/flows/aktionen)
