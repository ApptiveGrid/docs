---
url: https://docs.apptivegrid.de/ansichten/was-ist-eine-ansicht.md
description: >-
  Ansichten in ApptiveGrid verstehen. Sieben Ansichtstypen zeigen dieselben
  Daten so, wie die jeweilige Aufgabe es braucht.
---

# Was ist eine Ansicht

Mit **Ansichten** zeigen Sie dieselben Daten so, wie die jeweilige Aufgabe es braucht: als Tabelle für die Datenpflege, als Kanban-Board für den Arbeitsablauf, als Kalender für Termine. Eine Ansicht legt fest, welche Einträge sichtbar sind, in welcher Reihenfolge sie stehen und welche Felder erscheinen.

**Eine Ansicht verändert die Daten nicht.** Sie ist eine Brille auf dasselbe Grid.

## Warum das wichtig ist

Machen Sie sich den Unterschied früh klar. Er erklärt, warum Sie Ansichten frei anlegen, umbauen und löschen können:

| | Grid | Ansicht |
|---|---|---|
| Enthält | die Daten | nur Anzeigeregeln |
| Beim Löschen | Daten sind weg | Daten bleiben erhalten |
| Anzahl | eines je Datenbestand | beliebig viele je Grid |

Ein Grid „Aufgaben“ kann gleichzeitig haben:

* eine Tabelle mit allen Aufgaben,
* eine gefilterte Tabelle nur mit offenen Aufgaben,
* ein Kanban-Board nach Status,
* einen Kalender nach Fälligkeitsdatum.

Vier Ansichten, ein Datenbestand. Ändert jemand eine Aufgabe im Kanban-Board, steht die Änderung auch in allen anderen Ansichten.

Die Ansichten eines Grids stehen in der Seitenleiste direkt unter dem Grid. Ein Klick öffnet die Ansicht.

## Die sieben Ansichtstypen

### Tabelle

Die klassische Tabelle: Zeilen sind Einträge, Spalten sind Felder. Sie ist der Ausgangspunkt für alles Weitere und die einzige Ansicht, in der Sie Einträge [gruppieren](/ansichten/filtern-sortieren-gruppieren#gruppieren) können.

Geeignet für: Datenpflege, Bearbeitung vieler Einträge, vollständige Übersicht.

### Kanban

Karten in Spalten, die sich von Spalte zu Spalte verschieben lassen. Die Spalten entstehen aus dem **Statusfeld**, einem Feld vom Typ **Einzelauswahl**. Die Anwendung sagt dazu: *Jede Option eines Einzelauswahl-Felds wird eine Spalte.*

Geeignet für: Arbeitsabläufe mit klaren Stufen wie Bewerbungen, Tickets, Vertriebschancen.

→ [Kanban](/ansichten/kanban)

### Kalender

Einträge auf einem Kalenderblatt. Ein Datumsfeld bestimmt den **Beginn**, ein zweites optional das **Ende**.

Geeignet für: Termine, Fristen, Belegungen.

→ [Kalender](/ansichten/kalender)

### Karte

Einträge als Markierungen auf einer Landkarte. Das **Standortfeld** ist ein Feld vom Typ **Adresse** oder **Geolokalisierung**.

::: tip Adressen auf der Karte
Damit eine Adresse als Markierung erscheint, braucht sie eine Position auf der Karte. Das ist tarifabhängig. Der Hinweis in der Anwendung lautet: *Kartenpins für Adressen gibt es ab dem Pro-Tarif.* Bei Feldern vom Typ **Geolokalisierung** tragen Sie die Koordinaten direkt ein.
:::

→ [Karte](/ansichten/karte)

### Galerie

Einträge als Karten, auf Wunsch mit dem ersten Bild des Eintrags. Bild und Kartengröße stellen Sie je Ansicht ein.

Geeignet für: Produktkataloge, Personenverzeichnisse, alles Bildlastige.

→ [Galerie](/ansichten/galerie)

### Liste

Eine kompakte, untereinander stehende Darstellung, die auch auf schmalen Bildschirmen gut lesbar ist. Die Anwendung erklärt den Aufbau so: *Das erste sichtbare Textfeld ist der Titel, das zweite die Beschreibung.*

→ [Liste](/ansichten/liste)

### Zeitleiste

Einträge als Balken auf einem Zeitstrahl. Geeignet für Projektplanung und Belegungspläne.

::: warning Zwei Voraussetzungen

1. **Ein Feld vom Typ *Mehrere Einträge verknüpfen*.** Es bestimmt, welche verknüpften Einträge als Balken erscheinen. Fehlt es, steht in der Einrichtung: *Leg zuerst ein Feld an, das mehrere Einträge verknüpft.*
2. **Datumsfelder im verknüpften Grid** für **Beginn** und **Ende**.

Die Zeitleiste wird also über zwei Grids hinweg eingerichtet.

Sie ist außerdem tarifabhängig. Der Hinweis in der Anwendung: *Die Timeline-Ansicht gehört zum Pro-Plan. Wechsle auf Pro, um sie zu nutzen.*
:::

→ [Zeitleiste](/ansichten/timeline)

## Ansicht anlegen

1. Klappen Sie in der Seitenleiste das Grid auf.
2. Klicken Sie darunter auf **Ansicht oder Formular hinzufügen** und wählen Sie den Ansichtstyp.
3. Vergeben Sie im Dialog **Neue Ansicht** einen Namen. Den **Typ** können Sie dort noch ändern.
4. Bestätigen Sie mit **Ansicht anlegen**.

Kanban, Kalender, Karte und Zeitleiste brauchen ein Feld, nach dem sie die Einträge anordnen. Solange es fehlt, zeigt die Ansicht den Hinweis *Diese Ansicht ist noch nicht eingerichtet.* und bietet die Auswahl direkt an. Später ändern Sie die Einstellungen über **…** → **Ansicht einrichten…**.

![Das Menü zum Hinzufügen einer Ansicht mit allen Ansichtstypen und dem Formular](/screenshots/de/ansichten/was-ist-eine-ansicht/ansicht-hinzufuegen.webp)

## Das Menü der Ansicht

Rechts in der Werkzeugleiste öffnet **…** das Menü der Ansicht. Sie sehen die Einträge, die Ihre Rolle erlaubt.

| Eintrag | Wirkung |
|---|---|
| **Ansicht einrichten…** | Einstellungen des Ansichtstyps, etwa das Statusfeld eines Kanban-Boards |
| **Umbenennen** | neuer Name für die Ansicht |
| **Icon…** | eigenes Symbol für die Ansicht in der Seitenleiste |
| **Key…** | *Der Key ist ein lesbarer Name für diese Ansicht. Damit verbindest du sie mit einer App.* |
| **Leerer Zustand…** | was die Ansicht zeigt, solange sie keine Einträge hat → [Leerzustand anpassen](/ansichten/leerzustand) |
| **Duplizieren** | eine Kopie der Ansicht |
| **Felder in ein neues Grid verschieben…** | ausgewählte Felder in ein eigenes Grid auslagern, eine Verknüpfung tritt an ihre Stelle |
| **CSV herunterladen** | die Einträge der Ansicht als Datei → [CSV-Export](/grids/csv-export) |
| **CSV importieren…** | Einträge aus einer Datei übernehmen → [CSV-Import](/grids/csv-import) |
| **Geplante Änderungen** | Änderungen an Einträgen dieses Grids, die zu einem festgelegten Zeitpunkt gespeichert werden |
| **Link kopieren** | die Adresse der Ansicht für Personen, die Zugriff auf den Space haben |
| **Löschen** | entfernt die Ansicht |

::: tip Duplizieren spart Arbeit
**Duplizieren** legt eine Kopie mit dem Namen „… (Kopie)“ an. Sie übernimmt Typ, Felder, Filter, Sortierung, Icon und Einstellungen der Ansicht. Das ist schneller, als eine ähnliche Ansicht neu aufzubauen.
:::

::: warning Ansicht löschen
Die Rückfrage beim Löschen lautet: *Die Ansicht wird entfernt. Die Zeilen bleiben im Grid.*

Prüfen Sie vorher, ob Sie die Ansicht über einen Link geteilt oder in eine Seite eingebettet haben.
:::

## Was zur Ansicht gehört und was zum Grid

Diese Unterscheidung erspart Rückfragen im Team:

| Einstellung | Gilt für |
|---|---|
| Gespeicherter Filter | **nur diese Ansicht** |
| Gespeicherte Sortierung | **nur diese Ansicht** |
| Gruppierung | **nur diese Ansicht** |
| Sichtbare Felder und ihre Reihenfolge | **nur diese Ansicht** |
| Gesperrte Spalten | **nur diese Ansicht** |
| Zeilenhöhe | **nur diese Ansicht** |
| Leerer Zustand | **nur diese Ansicht** |
| Feldname | **das ganze Grid** |
| Feldtyp | **das ganze Grid** |
| Auswahloptionen | **das ganze Grid** |
| Einträge und Werte | **das ganze Grid** |

Kurz: Alles, was mit *Darstellung* zu tun hat, gehört zur Ansicht. Alles, was mit *Struktur und Inhalt* zu tun hat, gehört zum Grid.

Ändern Sie also den Namen eines Felds, ändert er sich überall. Blenden Sie ein Feld aus, betrifft das nur diese Ansicht.

## Ansicht teilen

Jede Ansicht lässt sich über einen Link teilen, auch mit Personen ohne ApptiveGrid-Konto. Besucher sehen die Ansicht nur lesend und nur das, was die Ansicht zeigt. Filter und ausgeblendete Felder wirken also auch als Sichtschutz.

::: warning Filter sind kein vollwertiger Zugriffsschutz
Verlassen Sie sich bei vertraulichen Daten nicht allein darauf, sie in einer geteilten Ansicht auszublenden. Legen Sie zusätzlich fest, wer den Link öffnen darf. → [Zugriff beschränken](/ansichten/ansicht-teilen#zugriff-beschranken)
:::

→ [Ansicht teilen](/ansichten/ansicht-teilen)

## Weiter

* [Filtern, Sortieren, Gruppieren](/ansichten/filtern-sortieren-gruppieren)
* [Spalten verwalten](/ansichten/spalten-verwalten)
* [Ansicht teilen](/ansichten/ansicht-teilen)
