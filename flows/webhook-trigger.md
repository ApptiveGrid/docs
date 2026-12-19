---
url: https://docs.apptivegrid.de/flows/webhook-trigger.md
description: Einen Flow von einem anderen System aus auslösen.
---

# Flow per Webhook starten

Der Auslöser **Webhook** startet einen Flow, wenn ein anderes System eine Anfrage schickt. Damit binden Sie ApptiveGrid an beliebige andere Werkzeuge an: Eine Bestellung im Shop legt einen Eintrag an, eine Meldung aus der Überwachung benachrichtigt das Team.

::: tip Nicht mit ausgehenden Webhooks verwechseln
| Richtung | Wo eingerichtet |
|---|---|
| **Anderes System → ApptiveGrid** | Flow-Auslöser *Webhook*, diese Seite |
| **ApptiveGrid → anderes System** | [Webhooks](/integrationen/webhooks) in den Space-Einstellungen |
:::

## Einrichten

1. Legen Sie einen neuen Flow an.
2. Klicken Sie auf **Schritt hinzufügen** und wählen Sie in der Gruppe **Auslöser** den Eintrag **Webhook**: *Ausgelöst durch eine externe Anfrage*.
3. Wählen Sie den Schritt aus. In seinen Einstellungen steht die Adresse.

| Element | Zweck |
|---|---|
| **Name des Links** | ein Name, unter dem Sie den Link wiederfinden |
| **Anfrage-URL** | die Adresse des Flows |
| **URL kopieren** | kopiert die Adresse in die Zwischenablage |
| **Zugriff** | legt fest, wer den Link nutzen darf |

Darunter steht der Hinweis: *Anfragen an diese URL starten den Flow.*

## Daten übergeben

Das andere System schickt seine Daten im JSON-Format per POST-Anfrage an die Anfrage-URL, zum Beispiel:

```json
{
  "bestellnummer": "B-1042",
  "kunde": "Muster GmbH",
  "betrag": 129.5
}
```

Die übergebenen Daten stehen allen folgenden Schritten zur Verfügung. → [Daten zwischen Schritten](/flows/daten-zwischen-schritten)

## In einem anderen System eintragen

Kopieren Sie die Adresse mit **URL kopieren** und tragen Sie sie überall dort ein, wo ein Dienst nach einer „Webhook-URL" fragt: Formulardienste, Shopsysteme, Zahlungsanbieter, Automatisierungsplattformen, Überwachungswerkzeuge. Der Flow startet dann jedes Mal, wenn der Dienst den Webhook auslöst.

Der Flow muss dafür [eingeschaltet](/flows/was-ist-ein-flow#ein-und-ausschalten) sein.

## Testen

Unten auf der Zeichenfläche steht die Schaltfläche **Flow testen**. Der Pfeil daneben öffnet weitere Möglichkeiten:

| Eintrag | Beschreibung in der Oberfläche |
|---|---|
| **Jetzt testen** | *Startet den Flow sofort, ohne Daten.* |
| **Mit Test-Daten starten…** | *Sende eigene Beispiel-Daten.* |
| **Erneut starten** | *Mit den Daten des letzten Laufs.* |

Für **Mit Test-Daten starten…** tragen Sie unter **JSON-Daten** ein Beispiel ein und klicken auf **Test-Anfrage senden**. Die Daten sind ein JSON-Objekt oder eine Liste von Objekten.

::: tip Mit echten Daten testen
Nehmen Sie als Beispiel möglichst genau das, was das andere System tatsächlich schickt. Viele Dienste zeigen in ihrer Oberfläche ein Beispiel. Kopieren Sie es hierher, dann passen die folgenden Schritte von Anfang an zur echten Struktur.
:::

→ [Flows testen](/flows/testen)

## Zugriff und Sicherheit

::: warning Die Anfrage-URL ist ein Zugang
Wer die Adresse kennt, kann den Flow starten. Gehen Sie mit ihr um wie mit einem Schlüssel:

* nur im Zielsystem hinterlegen
* nicht in Chats, auf Folien oder in öffentlich einsehbaren Dateien ablegen
  :::

Über **Zugriff** legen Sie fest, wer den Link nutzen darf. Der Dialog *Wer darf diesen Link öffnen?* bietet **Alle**, **Nur angemeldete Nutzer**, **Nur Mitglieder dieses Spaces** und **Benutzername und Passwort**. Die gewählte Einstellung steht danach als Kennzeichen neben der Schaltfläche. → [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)

::: tip Bedenken Sie, was der Flow tut
Ein Flow, der Einträge anlegt oder E-Mails verschickt, tut das bei jedem Aufruf. Prüfen Sie im Reiter [Läufe](/flows/durchlaufhistorie) regelmäßig, ob die Anzahl der Läufe zu dem passt, was Sie erwarten.
:::

Alle Links eines Space stehen unter [Externe Links im Überblick](/zusammenarbeit/externe-links). Der Typ heißt dort **Flow-Auslöser**.

::: tip Nicht mehr benötigte Webhooks aufräumen
Gehen Sie die Links-Übersicht regelmäßig durch. Wird ein angebundenes System abgeschaltet, schalten Sie den zugehörigen Flow aus oder löschen Sie ihn.
:::

## Typische Anwendungen

| Anwendung | Ablauf |
|---|---|
| Bestellung aus einem Shop übernehmen | Shop ruft Webhook, Flow legt Eintrag an |
| Formular eines anderen Dienstes verarbeiten | Dienst ruft Webhook, Flow verteilt die Daten |
| Störungsmeldung aus einem Überwachungssystem | System ruft Webhook, Flow benachrichtigt und protokolliert |
| Import aus einem anderen System | Skript ruft Webhook mit Daten |

::: tip Regelmäßig starten? Dafür gibt es den Zeitplan
Soll ein Flow „jeden Tag um 8 Uhr" laufen, brauchen Sie keinen Webhook und kein externes System: Der Auslöser **Zeitplan** startet ihn zu festen Zeiten. → [Auslöser: Zeitplan](/flows/trigger#zeitplan)
:::

## Weiter

* [Auslöser](/flows/trigger)
* [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
* [Zugriff auf geteilte Inhalte](/zusammenarbeit/zugriff-beschraenken)
* [Externe Links im Überblick](/zusammenarbeit/externe-links)
