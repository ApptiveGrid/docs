---
url: https://docs.apptivegrid.de/integrationen/api-zugangsdaten.md
description: >-
  Zugangsdaten für die Programmierschnittstelle erzeugen, weitergeben und
  widerrufen.
---

# API-Zugangsdaten

Mit API-Zugangsdaten arbeitet eine eigene Anwendung mit Ihren Daten in ApptiveGrid: ein Skript, das nachts Bestellungen überträgt, eine Auswertung, die aktuelle Zahlen abholt, oder ein Shop, der neue Kundinnen und Kunden direkt in ein Grid schreibt.

Die Anwendung beschreibt sie so:

> *Schlüssel, mit denen andere Apps die ApptiveGrid-API in deinem Namen aufrufen.*

Sie finden die Zugangsdaten in den **Kontoeinstellungen**: Klicken Sie oben rechts auf Ihr Profilbild, wählen Sie im Kontomenü **Kontoeinstellungen** und öffnen Sie den Reiter **Profil & API-Schlüssel**. Dort liegt der Abschnitt **API-Zugangsdaten**.

::: warning In Ihrem Namen
Zugangsdaten gehören zu Ihrem Konto und handeln in Ihrem Namen. Geben Sie sie nur an Dienste und Anwendungen weiter, denen Sie vertrauen, und wählen Sie die kleinste Rolle, die für die Aufgabe genügt.
:::

## Zugangsdaten erstellen

1. Klicken Sie auf **Neue Zugangsdaten**. Es öffnet sich **Neue API-Zugangsdaten**.
2. Vergeben Sie einen **Namen**, an dem Sie die Anwendung später wiedererkennen.
3. Wählen Sie die **Rolle**.
4. Bestätigen Sie mit **Neue Zugangsdaten**.

![Die API-Zugangsdaten im Profil, noch ohne Schlüssel](/screenshots/de/integrationen/api-zugangsdaten/zugangsdaten.webp)

### Rolle

Zur Auswahl stehen **Leser**, **Bearbeiter** und **Admin**. Vorausgewählt ist **Leser**. Die Rolle legt fest, wie weit der Zugriff der Anwendung reicht. → [Rollen](/zusammenarbeit/rollen)

::: tip Im Zweifel „Leser"
Für Auswertungen, Berichte und Datenexporte genügt die Rolle **Leser**. Wählen Sie eine höhere Rolle nur, wenn die Anwendung tatsächlich schreiben muss.
:::

::: tip Je Anwendung eigene Zugangsdaten
Legen Sie für jede Anwendung eigene Zugangsdaten mit einem sprechenden Namen an, etwa „Shop-Abgleich" oder „Monatsbericht". Dann widerrufen Sie später gezielt einzelne, während alle anderen weiterlaufen.
:::

## Nur einmal sichtbar

Nach dem Erstellen zeigt der Dialog **Neue API-Zugangsdaten erstellt** die beiden Teile der Zugangsdaten: **Key** und **Secret**. Neben jedem Feld steht eine Schaltfläche zum Kopieren.

::: danger Secret sofort sicher ablegen

> **Wird nur einmal angezeigt**
>
> *Dies ist die einzige Anzeige des Secrets. Speichere es an einem sicheren Ort, bevor du diesen Dialog schließt.*

Legen Sie Key und Secret in einem Passwortmanager ab, bevor Sie mit **Fertig** schließen.
:::

Brauchen Sie das Secret später erneut, erstellen Sie neue Zugangsdaten, tragen sie in der Anwendung ein und widerrufen die bisherigen.

## Zugangsdaten widerrufen

Die Liste zeigt jede Anwendung mit Namen und Rolle. Mit **Widerrufen** entfernen Sie einen Eintrag. Die Anwendung fragt nach:

> *Apps, die diesen Schlüssel nutzen, verlieren sofort den Zugriff. Das lässt sich nicht rückgängig machen.*

::: tip Regelmäßig aufräumen
Gehen Sie die Liste von Zeit zu Zeit durch und widerrufen Sie, was nicht mehr gebraucht wird. So bleibt jederzeit klar, welche Anwendungen Zugriff haben.
:::

## Sicherheit

::: warning Wo Zugangsdaten gut aufgehoben sind

* **Im Passwortmanager oder im geschützten Speicher der Anwendung**, nicht in einer Textdatei.
* **Auf dem Server**, nicht in Code, der im Browser läuft. Was im Browser läuft, ist einsehbar.
* **Außerhalb öffentlicher Code-Ablagen**, Chats, Tickets, Folien und Screenshots.
  :::

## Woran Sie API-Zugriffe erkennen

Ein Feld vom Typ **Erstellt von** zeigt, woher ein Eintrag stammt. Bei Einträgen, die über die Schnittstelle entstanden sind, nennen die Details zum Feld **API-Zugangsdaten** als Herkunft, zusammen mit dem Namen, den Sie den Zugangsdaten gegeben haben.

::: tip Nützlich bei der Zuordnung
Mit sprechenden Namen je Anwendung sehen Sie am Eintrag sofort, welche Anbindung ihn angelegt hat.
:::

## Für die Entwicklung

| Sie brauchen | Wo Sie es finden |
|---|---|
| Key und Secret | Dialog **Neue API-Zugangsdaten erstellt**, siehe oben |
| Den Key eines Space | [Space-Einstellungen](/spaces/einstellungen), Reiter **Allgemein**, Feld **Key** |
| Die Schlüssel der Felder | Menü des Grids in der Seitenleiste, **Feldschlüssel bearbeiten…** → [Felder](/grids/felder) |

Zu den Feldschlüsseln sagt die Anwendung: *Schlüssel sind kurze Kennungen für die API und zum Vorbelegen von Formularen.*

::: tip Die vollständige Schnittstellenreferenz
Alle Endpunkte, Authentifizierung, Filter und Fehlercodes stehen in der [REST-API-Dokumentation](/api/uebersicht), samt maschinenlesbarer Beschreibung als [openapi.json](/openapi.json).
:::

## Braucht es wirklich die Schnittstelle?

::: tip Oft geht es einfacher
| Ziel | Einfacherer Weg |
|---|---|
| Daten aus einem System übernehmen | [CSV-Import](/grids/csv-import) |
| Daten an ein System übergeben | [CSV-Export](/grids/csv-export) oder [Webhook](/integrationen/webhooks) |
| Ein anderes System aufrufen | Flow-Schritt **HTTP-Anfrage** |
| Flow von außen starten | [Webhook-Auslöser](/flows/webhook-trigger) |
| Daten anzeigen | [Portal](/seiten/portal-veroeffentlichen) |

Die Schnittstelle lohnt sich, wenn eine eigene Anwendung dauerhaft und in beide Richtungen mit ApptiveGrid arbeitet.
:::

## Weiter

* [Die REST-API im Überblick](/api/uebersicht)
* [Überblick](/integrationen/ueberblick)
* [Webhooks](/integrationen/webhooks)
* [Konto und Anmeldung](/erste-schritte/konto-und-anmeldung)
