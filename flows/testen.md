---
url: https://docs.apptivegrid.de/flows/testen.md
description: Die Testmöglichkeiten im Flow-Editor und wie Sie einen Lauf nachvollziehen.
---

# Flows testen

Mit einem Test sehen Sie in wenigen Sekunden, ob Ihr Flow tut, was er soll: welche Schritte laufen, welche Daten sie weitergeben und wo etwas hakt. Testen Sie, bevor der Flow auf echte Ereignisse reagiert.

::: warning Ein Testlauf ist kein Trockenlauf
Ein Test führt den Flow **wirklich** aus: E-Mails gehen raus, Einträge werden angelegt und geändert, andere Systeme werden aufgerufen.

Verwenden Sie beim Testen Ihre eigene E-Mail-Adresse und Testdatensätze, keine echten Kundendaten.
:::

## Die Schaltfläche „Flow testen"

Unten auf der Zeichenfläche des Editors steht die Schaltfläche **Flow testen**. Was sie anbietet, richtet sich nach dem Auslöser des Flows:

| Auslöser | Was „Flow testen" tut |
|---|---|
| **Neuer Eintrag**, **Eintrag geändert**, **Eintrag per Formular**, **Eintrag per Formular geändert** | startet sofort einen Testlauf |
| **Webhook** | startet sofort einen Testlauf; der Pfeil daneben öffnet ein Menü mit weiteren Möglichkeiten |
| **Flow-Formular** | der Test beginnt mit der ersten Seite des Flows |
| **Zeitplan** | der Flow startet zu seinen Terminen. Die Schaltfläche zeigt den Hinweis *Ein Zeitplan lässt sich noch nicht testweise starten.* |

Die Schaltfläche sehen alle, die den Flow bearbeiten dürfen. Sie wird aktiv, sobald der Auslöser eingerichtet ist. Bis dahin zeigt sie:

> *Richte zuerst den Auslöser ein, um den Flow zu testen.*

### Testen mit dem Auslöser „Webhook“ {#testen-mit-dem-ausloser-webhook}

Der Pfeil neben **Flow testen** öffnet das Menü mit den Möglichkeiten, den Flow zu testen:

| Eintrag | Beschreibung in der Oberfläche |
|---|---|
| **Jetzt testen** | *Startet den Flow sofort, ohne Daten.* |
| **Mit Test-Daten starten…** | *Sende eigene Beispiel-Daten.* |
| **Erneut starten** | *Mit den Daten des letzten Laufs.* |

**Mit Test-Daten starten…** öffnet einen Dialog. Tragen Sie unter **JSON-Daten** ein Beispiel ein und klicken Sie auf **Test-Anfrage senden**. Die Daten sind ein JSON-Objekt oder eine Liste von Objekten; der Dialog prüft die Eingabe schon beim Tippen.

**Erneut starten** wiederholt den Flow mit den Daten des letzten Laufs. Ideal, wenn Sie an einem Schritt etwas ändern und dieselben Eingabedaten noch einmal durchlaufen lassen wollen. Gab es noch keinen Lauf, meldet der Editor:

> *Es wurde kein früherer Lauf gefunden. Starte den Flow zuerst.*

::: tip Flow für Webhook-Tests einschalten
Anfragen an die Anfrage-URL starten nur einen [eingeschalteten](/flows/was-ist-ein-flow#ein-und-ausschalten) Flow. Das gilt auch für Tests.
:::

→ [Flow per Webhook starten](/flows/webhook-trigger)

### Testen mit dem Auslöser „Flow-Formular“ {#testen-mit-dem-ausloser-flow-formular}

Ein Flow mit diesem Auslöser beginnt mit einer Seite. Am einfachsten prüfen Sie ihn so, wie ihn später alle erleben: Schalten Sie den Flow ein, öffnen Sie in den Einstellungen des Auslösers die erste Seite mit **Seite öffnen**, füllen Sie sie aus und schicken Sie sie ab. Der Lauf erscheint danach im Editor und im Reiter **Läufe**.

## Den Testlauf verfolgen

Während ein Test läuft, meldet der Editor über der Schaltfläche:

> *Testlauf gestartet. Warte, bis er fertig ist…*

Danach zeigt die Zeichenfläche den Lauf direkt an den Schritten: Jeder Schritt, der gelaufen ist, trägt eine Markierung. Ein Klick darauf öffnet das **Schritt-Ergebnis** mit der Ausgabe des Schritts, bei einem Problem die Meldung unter **Schritt fehlgeschlagen**.

Welcher Lauf angezeigt wird, bestimmen Sie über die Auswahl **Lauf** in der Werkzeugleiste:

| Auswahl | Zeigt |
|---|---|
| **Kein Lauf angezeigt** | den Flow ohne Daten eines Laufs |
| **Letzter Lauf** | den jüngsten Lauf |
| **Testlauf** | den Lauf Ihres letzten Tests |
| ein Lauf aus der Liste | genau diesen Lauf |

Mit **Läufe neu laden** aktualisieren Sie die Liste.

![Ein Flow nach dem Testlauf: Häkchen an den Schritten, die gelaufen sind](/screenshots/de/flows/testen/testlauf.webp)

## Alle Läufe ansehen

Der Reiter **Läufe** listet alle Ausführungen des Flows mit **Status**, **Gestartet**, **Dauer** und **Schritte**. Über **Lauf öffnen** sehen Sie die Einzelheiten.

| Status | Bedeutung |
|---|---|
| **Angelegt** | Der Lauf ist angelegt |
| **Läuft** | Der Lauf ist unterwegs |
| **Wartet** | Der Lauf wartet, etwa auf eine Seiteneingabe |
| **Fertig** | Vollständig durchgelaufen |
| **Fehlgeschlagen** | Ein Schritt ist gescheitert |

→ [Durchlaufhistorie](/flows/durchlaufhistorie)

## Fehler eingrenzen

Ein bewährtes Vorgehen:

1. **Wo endet der Lauf?** Die Markierungen auf der Zeichenfläche zeigen, welche Schritte gelaufen sind und welcher gescheitert ist.
2. **Was kam an?** Öffnen Sie das Schritt-Ergebnis des letzten erfolgreichen Schritts und prüfen Sie, ob die Ausgabe stimmt.
3. **Was hat der gescheiterte Schritt erwartet?** Häufig passt ein Wert nicht zum erwarteten Format.
4. **Ändern und wiederholen.** Starten Sie den Test erneut und vergleichen Sie die Läufe.

## Häufige Ursachen

| Symptom | Wahrscheinliche Ursache |
|---|---|
| **Flow testen** ist nicht anklickbar | Dem Auslöser fehlen noch Einstellungen, etwa Grid oder Formular |
| Flow startet gar nicht | Auslöser zeigt auf ein anderes Grid oder Formular als gedacht |
| Flow startet plötzlich nicht mehr | Der Flow steht auf *Inaktiv*. Den [Schalter](/flows/was-ist-ein-flow#ein-und-ausschalten) kann auch ApptiveGrid umlegen, wenn Läufe [wiederholt fehlschlagen](/flows/durchlaufhistorie#benachrichtigung-bei-fehlern) |
| Flow startet zu oft | *Eintrag geändert* mit *Ein beliebiges Feld* statt einer Bedingung auf ein Feld |
| Unerwartet viele Läufe | Prüfen Sie, ob eine Aktion des Flows Einträge in dem Grid ändert, auf das der Auslöser hört |
| E-Mail kommt nicht an | Der Wert für den Empfänger war im Eintrag leer |
| Leere Werte in der Nachricht | Verweis auf einen Schritt, der in diesem Lauf nichts geliefert hat |
| Nur ein Eintrag statt vieler | *Einträge eines Grids laden* ohne nachfolgendes **Für jedes Element** |

::: tip Wenn unerwartet viele Läufe entstehen
Schalten Sie den Flow zuerst über den [Schalter](/flows/was-ist-ein-flow#ein-und-ausschalten) aus. Legen Sie danach am Auslöser eine Bedingung auf ein Feld fest, das der Flow selbst nicht ändert, schalten Sie wieder ein und prüfen Sie im Reiter **Läufe**, ob nur noch die erwarteten Läufe entstehen. Einen Lauf, der noch wartet, beenden Sie in seiner Detailansicht mit **Lauf abbrechen**.
:::

## Vor dem Produktivbetrieb

Eine kurze Prüfliste:

* \[ ] Testlauf mit Status *Fertig* durchgelaufen
* \[ ] Eine echte Eingabe getestet, nicht nur den Test im Editor
* \[ ] Empfängeradressen geprüft: keine Testadressen mehr
* \[ ] Bei *Eintrag geändert*: Bedingung auf das Feld gesetzt, um das es geht
* \[ ] Bei Webhook-Auslöser: Anfrage-URL nur im Zielsystem hinterlegt, Zugriff passend eingestellt
* \[ ] Testdatensätze aus dem Grid entfernt
* \[ ] Flow steht auf *Aktiv*

## Weiter

* [Durchlaufhistorie](/flows/durchlaufhistorie)
* [Daten zwischen Schritten](/flows/daten-zwischen-schritten)
* [Häufige Fehlermeldungen](/fehlerbehebung/haeufige-fehlermeldungen)
