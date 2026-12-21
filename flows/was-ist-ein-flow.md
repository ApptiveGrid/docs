---
url: https://docs.apptivegrid.de/flows/was-ist-ein-flow.md
description: >-
  Automatisierte Abläufe in ApptiveGrid, aufgebaut aus Auslöser, Aktionen und
  Helfern.
---

# Was ist ein Flow

Ein **Flow** ist ein automatisierter Ablauf. Er reagiert auf ein Ereignis und führt danach eine Reihe von Schritten aus, ohne dass jemand eingreifen muss. So geht nach jeder Anmeldung eine Bestätigung raus, ein Statuswechsel benachrichtigt das Team, und jeden Montag kommt die Übersicht per E-Mail.

Die Anwendung fasst es so zusammen: *Flows reagieren auf Ereignisse in deinen Grids und Formularen und führen Aktionen wie E-Mails oder Anfragen aus.*

## Aufbau

Jeder Flow besteht aus **Schritten**, die durch Verbindungen verkettet sind. Über **Schritt hinzufügen** öffnen Sie im Editor die Auswahl. Sie ist in Gruppen gegliedert und lässt sich durchsuchen:

| Gruppe | Rolle |
|---|---|
| **Auslöser** | Das Ereignis, das den Flow startet |
| **Aktionen** | Was der Flow tut |
| **Helfer** | Steuern den Ablauf: verzweigen, wiederholen, zusammenführen |
| **Integrationen** | Fertige Schritte für andere Dienste und Dateiformate |

::: warning Genau ein Auslöser je Flow
Ein Flow hat immer genau einen Auslöser. Die Gruppe *Auslöser* erscheint in der Auswahl deshalb nur, solange der Flow noch keinen hat. Einen bestehenden Auslöser ändern Sie in seinen Einstellungen über das Feld **Ereignis**.

Soll derselbe Ablauf auf mehrere Ereignisse reagieren, legen Sie mehrere Flows an.
:::

![Ein Flow mit drei Schritten im Editor, daneben die Einstellungen des Auslösers](/screenshots/de/flows/was-ist-ein-flow/flow-editor.webp)

## Ein einfaches Beispiel

```
Auslöser: Eintrag per Formular
   ↓
Aktion:   E-Mail senden  →  Bestätigung an die anmeldende Person
   ↓
Aktion:   Eintrag aktualisieren  →  Status auf „Bestätigt" setzen
```

Sobald jemand das Anmeldeformular absendet, läuft der Flow los: Bestätigungsmail raus, Status im Grid setzen. Fertig.

## Was ein Flow auslösen kann

Sieben Auslöser stehen zur Verfügung:

| Auslöser | Startet, wenn … |
|---|---|
| **Neuer Eintrag** | ein Eintrag in einem Grid angelegt wird |
| **Eintrag geändert** | ein bestehender Eintrag geändert wird |
| **Eintrag per Formular** | ein Formular einen neuen Eintrag anlegt |
| **Eintrag per Formular geändert** | ein Formular einen Eintrag ändert |
| **Webhook** | ein anderes System eine Anfrage schickt |
| **Flow-Formular** | jemand die erste Seite des Flows ausfüllt und abschickt |
| **Zeitplan** | ein fester Zeitpunkt erreicht ist |

→ [Auslöser](/flows/trigger)

## Was ein Flow tun kann

Grob in vier Gruppen:

* **Mit eigenen Daten arbeiten:** Eintrag erstellen, Eintrag aktualisieren, Einträge eines Grids laden
* **Nach außen kommunizieren:** E-Mail senden, HTTP-Anfrage, dazu Integrationen wie Slack, Microsoft Teams oder HubSpot
* **Dateien und Inhalte erzeugen:** QR-Code, PDF zu Text, URL zu PDF, CSV-Datei einlesen, Kalendereintrag
* **Mit Menschen interagieren:** Flow-Formularseite, Link zur Seite erstellen, Vorausgefüllter Formularlink

→ [Aktionen](/flows/aktionen)

## Ablauf steuern

Die Gruppe **Helfer** enthält die Schritte, die den Weg durch den Flow bestimmen:

| Helfer | Beschreibung in der Oberfläche |
|---|---|
| **Verzweigung** | *Folgt genau einem Weg, je nach Bedingung* |
| **Mehrfachverzweigung** | *Folgt jedem Weg, dessen Bedingung zutrifft* |
| **Für jedes Element** | *Führt die folgenden Schritte für jedes Element einer Liste aus* |
| **Durchläufe zusammenführen** | *Wartet auf alle Durchläufe und führt den Flow dann fort* |
| **Ende** | *Beendet den Flow* |

Eine Pause legen Sie mit dem Schritt **Warten** aus der Gruppe *Integrationen* ein: *Pausiert den Flow für eine festgelegte Dauer*.

→ [Verzweigung, Für jedes Element und Warten](/flows/router-und-parallel)

## Daten fließen von Schritt zu Schritt

Jeder Schritt kann auf die Ergebnisse der vorherigen zugreifen. In den Einstellungen eines Schritts fügen Sie solche Werte über **Variable einfügen** ein.

Das ist das Grundprinzip: Der Auslöser liefert einen Eintrag, die erste Aktion arbeitet damit, die zweite nutzt deren Ergebnis, und so weiter.

→ [Daten zwischen Schritten](/flows/daten-zwischen-schritten)

## Flow und Lauf

Zwei Begriffe, die leicht durcheinandergehen:

* Der **Flow** ist der Bauplan. Ihn bearbeiten Sie im Editor.
* Ein **Lauf** ist eine einzelne Ausführung. Alle Läufe eines Flows stehen im Reiter **Läufe**.

Jeder Lauf hat einen Status (*Angelegt*, *Läuft*, *Wartet*, *Fertig*, *Fehlgeschlagen*), einen Startzeitpunkt, eine Dauer und eine Anzahl von Schritten.

→ [Durchlaufhistorie](/flows/durchlaufhistorie)

## Wo Flows liegen

Flows gehören zu einem **Space**, nicht zu einem einzelnen Grid, auch wenn ihr Auslöser sich auf ein Grid bezieht. Sie finden sie in der Seitenleiste unter **Flows**. Die Liste lässt sich durchsuchen und nach *Alle*, *Aktiv* und *Inaktiv* filtern.

Ein geöffneter Flow hat zwei Reiter: **Editor** zum Bauen und **Läufe** für die bisherigen Ausführungen.

::: warning Anzahl der Flows ist tarifabhängig
Wie viele Flows ein Space enthalten darf, hängt vom Tarif ab. Ist die Grenze erreicht, zeigt **Neuer Flow** einen Hinweis mit dem Weg zum Upgrade. Einige Schritte sind in der Auswahl außerdem mit **Pro** gekennzeichnet: *Upgrade deinen Tarif, um diesen Schritt zu nutzen.*
:::

## Ein- und ausschalten

Jeder Flow hat einen **Schalter**. Ist der Flow ausgeschaltet, bleibt er mit allen Schritten erhalten, reagiert aber auf kein Ereignis. Ob ein Flow eingeschaltet ist, zeigt die Marke **Aktiv** oder **Inaktiv**.

Sie finden den Schalter an zwei Stellen:

* in der Liste unter **Flows** an jedem Flow
* im geöffneten Flow oben neben dem Namen

Im Menü eines Flows stehen dafür außerdem **Aktivieren** und **Deaktivieren**, neben **Umbenennen** und **Löschen**.

::: tip Ausschalten ist die sanfte Bremse
Vor einem größeren [CSV-Import](/grids/csv-import) oder beim Aufräumen eines [Kanban-Boards](/ansichten/kanban) müssen Sie den Auslöser nicht umbauen. Schalten Sie den betroffenen Flow kurz aus und danach wieder ein.

Auch beim Umbau eines produktiven Flows sinnvoll: Solange er aus ist, laufen keine halbfertigen Einstellungen gegen echte Daten.
:::

Den Schalter bedienen Personen mit der Rolle **Admin** und der **Eigentümer**. Wer den Flow nicht ändern darf, sieht in der Liste keinen Schalter; im geöffneten Flow ist er dann nicht bedienbar.

ApptiveGrid schaltet einen Flow auch selbst aus, wenn seine Läufe wiederholt fehlschlagen. → [Durchlaufhistorie](/flows/durchlaufhistorie#benachrichtigung-bei-fehlern)

## Wann ein Flow das richtige Werkzeug ist

| Aufgabe | Besser geeignet |
|---|---|
| Nach jeder Anmeldung eine Bestätigung senden | **Flow** |
| Einen Wert aus einem verknüpften Eintrag anzeigen | Spaltentyp [Wert übernehmen](/referenz/spaltentypen) |
| Eine Summe über verknüpfte Einträge bilden | Spaltentyp [Summe berechnen](/referenz/spaltentypen) |
| Nur bestimmte Einträge anzeigen | [Filter in einer Ansicht](/ansichten/filtern-sortieren-gruppieren) |
| Daten an ein anderes System melden | **Flow** oder [Webhook](/integrationen/webhooks) |
| Jeden Montag eine Übersicht verschicken | **Flow** mit dem Auslöser *Zeitplan* |
| Mehrstufigen Genehmigungsprozess abbilden | **Flow** mit *Flow-Formularseite* |

::: tip Berechnung ist kein Flow
Für abgeleitete Werte innerhalb eines Eintrags sind die berechneten Spaltentypen fast immer die bessere Wahl: Sie gehören zum Eintrag selbst und brauchen keinen eigenen Ablauf.

Ein Flow lohnt sich, wenn etwas **passieren** soll, nicht, wenn etwas nur **angezeigt** werden soll.
:::

## Weiter

* [Ersten Flow bauen](/flows/ersten-flow-bauen)
* [Flow-Schritte](/referenz/flow-schritte): alle Schritte im Überblick
* [Auslöser](/flows/trigger)
* [Aktionen](/flows/aktionen)
* [Flows testen](/flows/testen)
