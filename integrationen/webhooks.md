---
url: https://docs.apptivegrid.de/integrationen/webhooks.md
description: Andere Systeme automatisch über Änderungen in einem Grid informieren.
---

# Webhooks

Mit einem **Webhook** erfährt ein anderes System sofort, wenn in einem Grid etwas passiert: Die Warenwirtschaft bekommt jede neue Bestellung, das Ticketsystem jede Statusänderung, ganz ohne manuelles Übertragen.

Die Anwendung beschreibt es so:

> *Ein Webhook ruft eine URL auf, wenn in einem Grid dieses Space etwas passiert.*

::: tip Zwei Richtungen, zwei Orte
| Richtung | Wo eingerichtet |
|---|---|
| **ApptiveGrid → anderes System** | Space-Einstellungen, Reiter **Webhooks**: diese Seite |
| **Anderes System → ApptiveGrid** | [Flow-Auslöser *Webhook*](/flows/webhook-trigger) |

Beide heißen „Webhook", arbeiten aber in entgegengesetzte Richtungen.
:::

## Webhook anlegen

1. Öffnen Sie die [Space-Einstellungen](/spaces/einstellungen) und dort den Reiter **Webhooks**.
2. Klicken Sie auf **Webhook hinzufügen**.
3. Vergeben Sie einen **Namen**. Das Feld fragt: *Wofür dieser Webhook ist*.
4. Wählen Sie das **Ereignis** und das **Grid**. Bei den Formular-Ereignissen wählen Sie zusätzlich das **Formular**.
5. Tragen Sie unter **URL** die Adresse des Zielsystems ein. Sie beginnt mit `http://` oder `https://`.
6. Bestätigen Sie mit **Webhook hinzufügen**.

Die Liste zeigt jeden Webhook mit Name, Ereignis, Grid und URL. Darunter stehen die Aktionen:

| Aktion | Wirkung |
|---|---|
| **Bearbeiten** | Öffnet den Webhook mit allen Angaben zum Ändern |
| **Testen** | Löst einen Testaufruf aus. Die Anwendung bestätigt mit *Test gesendet* |
| **Löschen** | Entfernt den Webhook. Die Anwendung weist darauf hin: *Die URL wird dann nicht mehr aufgerufen.* |

::: tip Sprechend benennen
Benennen Sie Webhooks nach Ziel und Zweck, etwa „Warenwirtschaft: neue Bestellung". So bleibt die Liste auch mit mehreren Webhooks übersichtlich.
:::

![Der Dialog Webhook hinzufügen mit Name, Ereignis, Grid und URL](/screenshots/de/integrationen/webhooks/webhooks.webp)

## Ereignisse

| Ereignis | Der Webhook ruft die URL auf, wenn | Zusätzlich wählen |
|---|---|---|
| **Eintrag angelegt** | im Grid ein Eintrag entsteht | Grid |
| **Eintrag geändert** | ein Eintrag des Grids geändert wird | Grid, optional eine Bedingung |
| **Eintrag gelöscht** | ein Eintrag des Grids gelöscht wird | Grid |
| **Formular abgeschickt (neuer Eintrag)** | ein Formular einen neuen Eintrag anlegt | Grid, Formular |
| **Formular abgeschickt (Eintrag bearbeitet)** | ein Formular einen bestehenden Eintrag ändert | Grid, Formular, optional eine Bedingung |

Bei den Formular-Ereignissen zeigt die Auswahl die Formulare des gewählten Grids.

Trägt ein älterer Webhook ein Ereignis, das in der Auswahl mit *veraltet* gekennzeichnet ist, wählen Sie beim Überarbeiten eines der Ereignisse aus der Tabelle.

## Nur bei bestimmten Änderungen auslösen

Bei **Eintrag geändert** und **Formular abgeschickt (Eintrag bearbeitet)** grenzen Sie den Webhook mit einer **Bedingung** auf ein Feld ein:

> *Nur auslösen, wenn sich dieses Feld ändert. Bei „Ein beliebiges Feld“ löst der Webhook bei jeder Änderung aus.*

| Angabe | Auswahl |
|---|---|
| **Wenn dieses Feld geändert wurde** | **Ein beliebiges Feld** oder ein Feld des Grids |
| **Von** | der Wert vor der Änderung, **Beliebiger Wert** oder **Kein Wert** |
| **Auf** | der Wert nach der Änderung, **Beliebiger Wert** oder **Kein Wert** |

**Beispiel:** Das Zielsystem soll nur erfahren, wenn eine Bestellung versandt wurde. Wählen Sie das Feld *Status* und unter **Auf** den Wert *Versandt*. Andere Änderungen an der Bestellung lösen den Webhook dann nicht aus.

Wählen Sie zuerst das Grid, dann stehen seine Felder zur Auswahl. Wechseln Sie Ereignis oder Grid, legen Sie die Bedingung neu fest.

Eine Bedingung, die anderswo eingerichtet wurde und über diese Auswahl hinausgeht, zeigt der Dialog mit dem Hinweis *Diese Bedingung wurde anderswo eingerichtet und bleibt unverändert.* Mit **Bedingung entfernen** nehmen Sie sie zurück.

## Webhook oder Flow?

Beide reagieren auf Ereignisse in einem Grid. Der Unterschied:

| | Webhook | [Flow](/flows/was-ist-ein-flow) |
|---|---|---|
| Zweck | ein anderes System informieren | etwas tun |
| Logik | eine Bedingung auf ein Feld | Bedingungen, Verzweigungen, mehrere Schritte |
| Empfänger | eine URL | beliebig viele Aktionen |
| Nachvollziehen | Testaufruf über **Testen** | jeder Lauf mit seinen Schritten |

::: tip So wählen Sie
Ein Webhook ist der direkte Weg, wenn ein System schlicht jede Änderung oder jede Änderung eines bestimmten Feldes mitbekommen soll.

Wollen Sie Daten vorher **anreichern**, nach mehreren Kriterien **filtern** oder **mehrere Dinge** auslösen, bauen Sie einen Flow. Dort ruft der Schritt **HTTP-Anfrage** das andere System auf, mit beliebiger Logik davor. Jeden Lauf sehen Sie anschließend in der [Durchlaufhistorie](/flows/durchlaufhistorie).
:::

## Tarifabhängig

::: tip Anzahl je Space
Wie viele Webhooks ein Space haben kann, hängt vom Tarif ab. Ist die Anzahl erreicht, zeigt die Anwendung an der Schaltfläche **Webhook hinzufügen** einen Hinweis mit dem Verweis **Plan upgraden**.
:::

## Sicherheit

::: warning Die Ziel-URL bekommt Daten aus Ihrem Space
Der Webhook übermittelt Daten an die eingetragene Adresse. Prüfen Sie:

* Ist die Adresse korrekt und aktuell?
* Wird über HTTPS übertragen?
* Darf der Empfänger diese Daten erhalten?

Bei personenbezogenen Daten gehört das datenschutzrechtlich geprüft.
:::

::: tip Nicht mehr benötigte Webhooks entfernen
Sehen Sie die Liste von Zeit zu Zeit durch, besonders nach einem Systemwechsel, und löschen Sie Webhooks, deren Zielsystem nicht mehr in Betrieb ist.
:::

## Weiter

* [Überblick](/integrationen/ueberblick)
* [Flow per Webhook starten](/flows/webhook-trigger)
* [Aktionen](/flows/aktionen)
* [Space-Einstellungen](/spaces/einstellungen)
