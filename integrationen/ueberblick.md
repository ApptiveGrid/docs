---
url: https://docs.apptivegrid.de/integrationen/ueberblick.md
description: Die vier Wege, ApptiveGrid mit anderen Systemen zu verbinden.
---

# Integrationen im Überblick

ApptiveGrid arbeitet mit den Systemen zusammen, die Sie bereits nutzen: Eine neue Bestellung landet als Nachricht im Team-Chat, ein Kontakt wird im CRM angelegt, die Warenwirtschaft erfährt von jeder Änderung. Dafür gibt es vier Wege.

| Weg | Richtung | Eingerichtet in |
|---|---|---|
| **Integrationsschritte im Flow** | ApptiveGrid → anderes System | [Flow-Editor](/flows/aktionen) |
| **Webhooks** | ApptiveGrid → anderes System | [Space-Einstellungen](/integrationen/webhooks) |
| **Webhook-Auslöser** | anderes System → ApptiveGrid | [Flow-Editor](/flows/webhook-trigger) |
| **Programmierschnittstelle** | beide Richtungen | [API-Zugangsdaten](/integrationen/api-zugangsdaten) |

***

## Welcher Weg wofür

| Ziel | Weg |
|---|---|
| Nachricht an Slack oder Microsoft Teams schicken | **Integrationsschritt** |
| Kontakt in HubSpot anlegen | **Integrationsschritt** |
| Ein beliebiges System aufrufen | Schritt **HTTP-Anfrage** |
| Anderes System über Änderungen informieren | **Webhook** |
| Flow von außen starten | **Webhook-Auslöser** |
| Eigene Anwendung, die Daten liest und schreibt | **Programmierschnittstelle** |

::: tip Erst prüfen, ob ein Flow reicht
Für die meisten Anbindungen genügt ein Flow mit einem fertigen Integrationsschritt oder dem Schritt **HTTP-Anfrage**, ganz ohne eigenen Code. Die Programmierschnittstelle lohnt sich, wenn eine eigene Anwendung dauerhaft mit ApptiveGrid arbeitet.
:::

***

## Integrationsschritte im Flow

Im Flow-Editor stehen die fertigen Schritte unter **Schritt hinzufügen** im Bereich **Integrationen**. Jeder Schritt sagt in einer Zeile, was er tut.

| Schritt | Was er tut |
|---|---|
| **Slack** | *Sendet eine Nachricht an einen Slack-Webhook* |
| **Microsoft Teams** | *Sendet eine Nachricht an einen Teams-Webhook* |
| **Firebase Cloud Messaging** | *Sendet eine Push-Nachricht über Firebase* |
| **ApptiveTeams Push** | *Sendet eine Push-Nachricht an die ApptiveTeams-App* |
| **HubSpot** | *Legt einen Kontakt in HubSpot an* |
| **Magenta Business SMS** | *Sendet eine SMS* |
| **Magenta Business Verify** · **Magenta Business Verify prüfen** | *Sendet einen SMS-Code zur Bestätigung* · *Prüft den SMS-Code* |
| **DATEV Lohn und Gehalt** | *Erstellt eine DATEV-Importdatei* |
| **OpenAI** | *Fragt ein Chat-Modell* |
| **Dokumentenanalyse** | *Liest ein Dokument mit KI* |
| **PDF zu Text** | *Liest den Text aus einem PDF* |
| **URL zu PDF** | *Speichert eine Seite als PDF* |
| **Sprache zu Text** | *Wandelt eine Audiodatei in Text* |
| **CSV-Datei einlesen** | *Liest eine CSV-Datei von einer URL* |
| **QR-Code** | *Erstellt einen QR-Code* |
| **Kalendereintrag** | *Erstellt einen Kalendereintrag* |
| **Warten** | *Pausiert den Flow für eine festgelegte Dauer* |
| **JavaScript** | *Führt ein Skript aus* |

::: tip Tarifabhängig
Einige Schritte tragen in der Auswahl die Kennzeichnung **Pro**. Die Anwendung weist darauf hin: *Upgrade deinen Tarif, um diesen Schritt zu nutzen.*
:::

→ [Aktionen](/flows/aktionen)

***

## Zugangsdaten der Integrationsschritte

Die Schritte unterscheiden sich darin, ob Sie ein eigenes Konto beim jeweiligen Dienst brauchen.

### Mit eigenen Zugangsdaten

Bei diesen Schritten tragen Sie Angaben aus Ihrem Konto beim jeweiligen Dienst in den Einstellungen des Schritts ein:

| Schritt | Sie brauchen |
|---|---|
| **Slack** | die Webhook-Adresse Ihres Slack-Kanals |
| **Microsoft Teams** | die Webhook-Adresse Ihres Teams-Kanals |
| **Firebase Cloud Messaging** | den Schlüssel Ihres Firebase-Projekts |
| **HubSpot** | ein Zugriffstoken Ihres HubSpot-Kontos |
| **Magenta Business SMS** · **Magenta Business Verify** | die Zugangsdaten Ihres Vertrags |
| **DATEV Lohn und Gehalt** | Ihre DATEV-Zugangsdaten |
| **Dokumentenanalyse** | einen eigenen Schlüssel für den Dienst |

::: tip Vor dem Aufbau die Zugangsdaten besorgen
Klären Sie früh, wer in Ihrer Organisation den Slack-Webhook oder das HubSpot-Token ausstellt. Dann ist der Flow am selben Tag einsatzbereit, an dem Sie ihn bauen.
:::

::: warning Zugangsdaten sind Teil des Flows
Die eingetragenen Schlüssel gehören zu den Einstellungen des Schritts. Legen Sie Flows mit Zugangsdaten in einem Space an, dessen Mitgliederkreis Sie bewusst klein halten, und verwenden Sie, wo möglich, Schlüssel mit eingeschränkten Rechten.
:::

### Ohne eigene Zugangsdaten

Alle übrigen Schritte der Liste oben nutzen Sie ohne eigenes Konto bei einem anderen Dienst. Das gilt auch für **OpenAI**: Sie wählen ein Modell und geben Ihre Frage ein, optional mit einer Anweisung.

::: warning Prüfen Sie, welche Daten Sie übergeben
Was Sie einem Schritt wie **OpenAI**, **Dokumentenanalyse** oder **Sprache zu Text** übergeben, wird zur Verarbeitung an den jeweiligen Dienst gesendet. Übergeben Sie personenbezogene oder vertrauliche Daten erst nach einer datenschutzrechtlichen Prüfung.
:::

***

## Wenn kein fertiger Schritt passt

Der Schritt **HTTP-Anfrage** ruft beliebige Systeme auf. Die Anwendung beschreibt ihn so: *Sendet eine beliebige HTTP-Anfrage*. Sie legen selbst fest, wohin die Anfrage geht, mit welcher Methode, mit welchen Kopfzeilen und mit welchem Inhalt. In alle Angaben setzen Sie Werte aus vorherigen Schritten ein.

::: tip Der Weg zu fast jedem Dienst
Alles, was eine offene Schnittstelle hat, lässt sich damit anbinden. Dazu zählen auch Automatisierungsplattformen, die ihrerseits viele weitere Dienste erreichen.
:::

→ [Daten zwischen Schritten](/flows/daten-zwischen-schritten)

## Weiter

* [Aktionen](/flows/aktionen): alle Schritte im Detail
* [Webhooks](/integrationen/webhooks)
* [API-Zugangsdaten](/integrationen/api-zugangsdaten)
