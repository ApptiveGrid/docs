---
url: https://docs.apptivegrid.de/grids/flow-button.md
description: >-
  Über ein Feld vom Typ „Button“ an jedem Eintrag einen Button anzeigen, der ein
  Formular oder einen Flow mit Bezug zum Eintrag öffnet.
---

# Flow per Button aus einem Eintrag starten

Mit einem Button direkt am Eintrag stoßen Sie den nächsten Schritt dort an, wo die Daten stehen: eine Freigabe, eine Rückmeldung, einen geführten Ablauf. Niemand muss erst den passenden Link heraussuchen.

Die Grundlage ist ein Feld vom Typ **Button**. Jede Zelle dieses Feldes hält einen **Link**: den Freigabelink eines Formulars oder den Link, mit dem ein Flow startet. Die Zelle zeigt ihn als **Button**. Klickt jemand darauf, öffnet sich das Ziel in einem Fenster und erfährt dabei, **von welchem Eintrag** der Klick ausging.

Ein Beispiel: In einem Grid mit Bestellungen steht in jeder Zeile der Button „Versand melden“. Ein Klick öffnet die erste Seite eines Flows, dort tragen Sie die Sendungsnummer ein, und der Flow aktualisiert genau diese Bestellung.

Das unterscheidet diesen Weg von einem einfachen [Weblink-Feld](/referenz/spaltentypen#weblink): Ein Weblink öffnet die gespeicherte Adresse. Der Button übergibt zusätzlich den Bezug zum Eintrag.

## Voraussetzung

Ein Flow mit dem Auslöser **Flow-Formular**. Dieser Auslöser stellt den Link bereit, der die erste Seite des Flows öffnet. Sobald jemand die Seite abschickt, startet der Flow.

→ [Trigger](/flows/trigger#seite-anzeigen)

::: tip Der Name des Links ist die Beschriftung des Buttons
Geben Sie dem Link am Auslöser einen sprechenden Namen, etwa „Freigeben“. Die Anwendung erklärt dazu: *Der Name ist auch die Beschriftung des Buttons, den ein Aktionsbutton auf einer Seite oder ein Feld „Interne Verknüpfung“ für diesen Link anzeigt.* Ein Feld vom Typ **Button** zeigt den Namen genauso. Hat der Link keinen Namen, steht auf dem Button *Ohne Titel*.
:::

::: tip Auch für Formulare
Genauso funktioniert es mit dem [Freigabelink eines Formulars](/formulare/formular-teilen). Der Button ist also nicht auf Flows beschränkt.
:::

## Einrichten

1. Legen Sie im Grid ein Feld vom Typ **Button** an. Der Felddialog erklärt dazu: *Jede Zelle hält einen Formular-Link oder einen Flow-Trigger dieses Spaces. Ein Klick auf den Button führt ihn mit dieser Zeile aus.*
2. Klicken Sie in der gewünschten Zeile auf **Aktion wählen…**.
3. Wählen Sie den Link aus der Liste. Sie ist nach **Formulare** und **Flows** gegliedert.

Die Zelle zeigt jetzt einen Button mit dem Namen des Links. Jede Zeile kann einen anderen Link halten, etwa „Freigeben“ bei offenen und „Archivieren“ bei erledigten Vorgängen.

**Aktion wählen…** sehen nur Personen, die den Eintrag bearbeiten dürfen. Für alle anderen bleibt eine Zelle ohne Link leer.

::: tip Bestehende Felder vom Typ „Interne Verknüpfung“
Ein Feld vom Typ **Interne Verknüpfung**, in dem ein Formular-Link ausgewählt ist, zeigt diesen ebenfalls als Button und übergibt den Bezug zum Eintrag. Solche Felder arbeiten unverändert weiter. Für neue Buttons ist der Typ **Button** der direkte Weg: Er bietet die Formular-Links und Flows des Spaces zur Auswahl.
:::

## Was beim Klick übergeben wird

ApptiveGrid öffnet das Ziel in einem Fenster über der Ansicht und gibt ihm zwei Angaben zur Zeile mit:

| Parameter | Inhalt |
|---|---|
| `entityUri` | die Adresse des Eintrags |
| `entityId` | die ID des Eintrags |

Damit kann das Ziel, ein Flow oder ein Formular, auf genau diesen Eintrag Bezug nehmen.

::: warning Bezug zum Eintrag, keine vorausgefüllten Werte
`entityUri` und `entityId` identifizieren den Eintrag, sie füllen keine Felder aus. Sollen in einem Formular bereits Werte stehen, nutzen Sie [vorausgefüllte Links](/formulare/vorausgefuellte-links).
:::

### Als QR-Code

In der [Detailansicht](/grids/eintraege#in-der-detailansicht) des Eintrags bietet das Feld für einen solchen Link zusätzlich einen QR-Code an. So öffnen Sie das Ziel am Smartphone oder drucken den Code aus, etwa als Aufkleber an einem Gerät. Unter **Erweiterte Einstellungen** legen Sie mit **Zeile mitgeben** fest, ob der Code die **Zeilen-ID (entityId)** und die **Zeilen-Adresse (entityUri)** enthält.

## Typische Anwendungen

| Anwendung | Ablauf |
|---|---|
| Freigabeprozess anstoßen | Button „Freigeben“ am Eintrag startet einen Flow, der den Status setzt |
| Folgeaktion für genau diese Zeile | Ein Flow verarbeitet, aktualisiert oder verschickt etwas bezogen auf den Eintrag |
| Geführten Prozess mit Bezug zum Datensatz starten | Der Flow beginnt mit einer Seite, die weiß, von welchem Eintrag sie aufgerufen wurde |

## Auch in geteilten Ansichten

Der Button erscheint ebenso in einer [geteilten Ansicht](/ansichten/ansicht-teilen). Damit können auch Personen ohne ApptiveGrid-Konto eine Aktion zu einem bestimmten Eintrag auslösen, etwa eine externe Person, die eine Anfrage bestätigt.

::: warning Wer den Button sieht, kann ihn klicken
Überlegen Sie vor dem Teilen, wer die Aktion ausführen soll. Bei Bedarf sichern Sie den Flow oder das Formular zusätzlich ab, etwa mit einer Bestätigung oder einer Prüfung im Ablauf.
:::

## Weiter

* [Spaltentypen-Referenz](/referenz/spaltentypen#button)
* [Trigger](/flows/trigger)
* [Formular teilen](/formulare/formular-teilen)
* [Grids verknüpfen](/grids/verknuepfungen)
