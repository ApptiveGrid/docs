---
url: https://docs.apptivegrid.de/formulare/felder-konfigurieren.md
description: Formularfelder beschriften, als Pflichtfeld setzen, vorbelegen und verstecken.
---

# Felder konfigurieren

Mit den Feldeinstellungen machen Sie aus einer Liste von Grid-Feldern ein Formular, das sich leicht ausfüllen lässt: verständliche Fragen, hilfreiche Hinweise, passende Eingabeformen und sinnvolle Vorgaben.

Öffnen Sie das Formular mit **Formular bearbeiten** und klicken Sie im Reiter **Felder** auf ein Feld. Seine Einstellungen erscheinen daneben, auf breiten Bildschirmen rechts von der Vorschau. Die Vorschau zeigt jede Änderung sofort.

![Die Einstellungen des Feldes E-Mail mit Beschriftung, Hilfetext und Pflichtfeld](/screenshots/de/formulare/felder-konfigurieren/feld-einstellungen.webp)

## Beschriftung und Hilfetext

| Einstellung | Wirkung |
|---|---|
| **Beschriftung** | Beschriftung im Formular. Bleibt sie leer, gilt der Feldname. |
| **Hilfetext** | Erklärender Text zum Feld |
| **Platzhalter** | Beispieltext im leeren Eingabefeld. Verfügbar bei Text-, Zahlen-, E-Mail-, Weblink-, Telefon- und Währungsfeldern. |

::: tip Die Beschriftung gilt nur für dieses Formular
Der Feldname im Grid bleibt unverändert. Das Feld kann also intern `status_kunde` heißen, während das Formular *Wie zufrieden sind Sie?* fragt.

Nutzen Sie das: Interne Feldnamen sind für Ausfüllende oft schwer zu deuten.
:::

Bei Adressfeldern beschriften Sie zusätzlich die ersten beiden Zeilen selbst: **Beschriftung von Adresszeile 1** und **Beschriftung von Adresszeile 2**. So wird aus *Straße* zum Beispiel *Lieferadresse*.

## Pflichtfeld

**Pflichtfeld** verhindert das Absenden, solange das Feld leer ist. Die Meldung lautet *Dieses Feld ist erforderlich*. In der Feldliste des Editors trägt das Feld die Markierung *Pflicht*.

::: tip Gezielt einsetzen
Je weniger Pflichtfelder, desto eher wird ein Formular bis zum Ende ausgefüllt. Fragen Sie sich bei jedem: Kann ich den Vorgang ohne diese Angabe bearbeiten?
:::

## Eingabeverhalten

### Mehrzeilig

Bei Textfeldern: mehrere Zeilen statt einer. Für Kommentare, Beschreibungen und Anmerkungen.

### Komponententyp

Die Einstellung **Eingabe** bestimmt, wie das Feld dargestellt wird:

| Feldtyp | Auswahl |
|---|---|
| Einzelauswahl | *Dropdown* oder *Auswahlliste* |
| Mehrfachauswahl | *Mehrfach-Dropdown* oder *Häkchenliste* |
| Dateien | *Datei-Upload* oder *Video aufnehmen* |

::: tip Dropdown oder Liste?
Eine **Auswahlliste** oder **Häkchenliste** zeigt alle Optionen sofort. Das passt bei wenigen Optionen und wenn die Auswahl bewusst getroffen werden soll.

Ein **Dropdown** spart Platz. Das passt bei vielen Optionen und auf Mobilgeräten.
:::

Mit *Video aufnehmen* nehmen Ausfüllende ein Video direkt im Formular auf, zum Beispiel für eine Schadensmeldung vor Ort.

### Nur Hinzufügen von Dateien erlauben

Bei Dateifeldern heißt die Einstellung **Anhänge nur hinzufügen**. Der Hinweis der Anwendung:

> *Dateien, die beim Öffnen des Formulars schon im Feld sind (Bearbeitungslink, Standardwert), lassen sich nicht entfernen; neue können weiter hinzugefügt werden.*

::: tip Wichtig bei Bearbeitungs-Formularen
Wenn ein Formular einen **bestehenden** Eintrag bearbeitet, bleiben bereits hochgeladene Dokumente so sicher erhalten.
:::

### Barcode-Scanner aktivieren

Der Schalter **Barcode-Scanner** steht bei einzeiligen Text-, Zahlen-, Währungs-, Weblink-, E-Mail- und Telefonfeldern zur Verfügung. Praktisch für Artikelnummern, Seriennummern und Inventarkennzeichen. Der Hinweis der Anwendung:

> *Fügt neben dem Eingabefeld eine Scan-Schaltfläche hinzu, wo der Browser Barcodes mit der Kamera lesen kann. Nicht für mehrzeilige Felder.*

## Vorbelegen und verbergen

Drei Einstellungen, die zusammen gedacht werden wollen:

| Einstellung | Wirkung |
|---|---|
| **Vorbelegung** | Ein Wert steht beim Öffnen bereits im Feld. Sie tragen ihn mit derselben Eingabe ein, die auch das Formular zeigt. |
| **Nur lesen** | Das Feld wird angezeigt, lässt sich aber nicht bearbeiten. Verfügbar für Felder, die kein Pflichtfeld sind. |
| **Versteckt** | Das Feld wird nicht angezeigt. *Versteckte Felder werden mit ihrer Vorbelegung gesendet.* In der Feldliste trägt es die Markierung *versteckt*. |

### Typische Kombinationen

| Ziel | Einstellungen |
|---|---|
| Herkunft mitschreiben, ohne dass es jemand sieht | *Versteckt* + Wert über [vorausgefüllten Link](/formulare/vorausgefuellte-links) |
| Festen Wert mitsenden | *Versteckt* + *Vorbelegung* |
| Kontext anzeigen, aber festhalten | *Vorbelegung* + *Nur lesen* |
| Vorschlag machen, Änderung erlauben | nur *Vorbelegung* |
| Bestehende Daten zeigen, ohne Bearbeitung | *Nur lesen* |

::: warning Versteckte Pflichtfelder brauchen einen Wert
Ist ein verstecktes Feld zugleich Pflichtfeld, muss sein Wert aus der Vorbelegung oder aus dem Link kommen. Fehlt er, lässt sich das Formular nicht absenden und nennt die betroffenen Felder.
:::

::: danger „Versteckt“ ist nicht vertraulich
Das Feld wird in der Oberfläche ausgeblendet. Bei einem vorausgefüllten Link steht der Wert in der Adresse und ist für alle lesbar, die den Link haben.

Legen Sie dort keine personenbezogenen oder vertraulichen Daten hinein.
:::

## Tarifabhängige Einstellungen

Vier Einstellungen sind tarifabhängig. Die Anwendung weist direkt an der Einstellung darauf hin:

| Einstellung | Hinweis der Anwendung |
|---|---|
| **Versteckt** | *Versteckte Felder gibt es ab dem Plus-Tarif.* |
| **Nur lesen** | *Schreibgeschützte Felder gibt es ab dem Plus-Tarif.* |
| **Vorbelegung** | *Standardwerte gibt es ab dem Plus-Tarif.* |
| **Barcode-Scanner** | *Den Barcode-Scanner gibt es ab dem Plus-Tarif.* |

Neben dem Hinweis führt **Plan upgraden** zur Tarifübersicht.

::: tip Nach einem Tarifwechsel
Einstellungen, die der aktuelle Tarif nicht enthält, bleiben im Editor mit ihrem gespeicherten Stand sichtbar. Ändern lassen sie sich wieder im passenden Tarif. Prüfen Sie Ihre Formulare nach einem Tarifwechsel.
:::

## Feld entfernen

Im Reiter **Felder** nehmen Sie ein Feld über das Entfernen-Symbol an seinem Eintrag aus dem **Formular**. Das Feld im Grid und seine Daten bleiben erhalten. Über **Feld hinzufügen** holen Sie es jederzeit zurück.

Sind mehrere Formularseiten angelegt, verschieben Sie ein Feld über die Auswahl **Seite** in seinen Einstellungen auf eine andere Seite.

## Feld im Grid ändern

Über den Einstellungen des gewählten Felds öffnet **Feldeinstellungen…** das Feld im Grid selbst, etwa um seinen Namen zu ändern. Diese Änderung gilt dann für das ganze Grid, nicht nur für das Formular.

## Welche Felder nicht abgefragt werden können

Berechnete Felder füllt ApptiveGrid selbst. Sie stehen deshalb unter **Feld hinzufügen** nicht zur Auswahl:

| Typ | Grund |
|---|---|
| **Wert übernehmen** | berechnet |
| **Summe berechnen** | berechnet |
| **Formel** | berechnet |
| **Erstellt von** | wird automatisch gesetzt |
| **Erstellt am** | wird automatisch gesetzt |

## Validierung

ApptiveGrid prüft Eingaben passend zum Feldtyp und zeigt die Meldung direkt am Feld, zum Beispiel:

| Feldtyp | Meldung |
|---|---|
| E-Mail | *Gib eine gültige E-Mail-Adresse ein* |
| Weblink | *Gib eine gültige Webadresse ein* |
| Telefon | *Gib eine Telefonnummer mit Ländervorwahl ein, z. B. +49…* |
| Zahl, Kommazahl | *Gib eine Zahl ein* |

::: tip Erwartete Formate im Hilfetext nennen
Bei Telefonnummern, Datumsangaben und Koordinaten vermeiden Sie Rückfragen, wenn der Hilfetext oder der Platzhalter ein Beispiel enthält.
:::

## Weiter

* [Formular erstellen](/formulare/formular-erstellen)
* [Gestaltung](/formulare/gestaltung)
* [Vorausgefüllte Links](/formulare/vorausgefuellte-links)
